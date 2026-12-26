# Job Application Agent

Apply on **Greenhouse** and **Workday** with one local profile. The agent adapts to different **ATS forms**, uploads your original resume PDF, and checks whether each submission went through.

[Workflow](#application-workflow) · [Submission](#how-submission-works) · [Architecture](#agent-architecture) · [Implementation](#how-ats-fields-are-matched) · [Evaluation](#execution-benchmark) · [Quick start](#quick-start) · [Reference](#reference)

![A sample profile fills First Name and Last Name on Greenhouse and Given Name and Family Name on Workday.](docs/images/ats-forms.svg)

| ATS platform | What the agent can do |
| --- | --- |
| **Greenhouse** | Fill hosted or embedded forms, answer custom questions, attach a resume, and submit. |
| **Workday** | Handle sign-in, fill dates and dropdowns across multiple pages, and submit from the review page. |
| **Lever, iCIMS, Taleo** | Map platform-specific fields to the same saved profile. Coverage varies by employer. |
| **Other forms** | Match labels, control types, and available options. Pause if a required answer cannot be verified. |

## Application workflow

![Prepare imports listings, removes duplicates, ranks jobs, and selects an original PDF. Execute fills applications. Report summarizes confirmations and blockers.](docs/images/application-pipeline.svg)

Review the shortlist and selected PDFs **before the browser opens**. After the run, `RUN_SUMMARY.md` lists confirmed applications and blockers.

<details>
<summary><strong>Trace one job through the source code</strong></summary>

| Stage | Implementation | Output |
| --- | --- | --- |
| Import | [Source loader](src/job_agent/source_config.py) and [job normalization](src/job_agent/jobs.py) | `jobs.json` |
| Screen and rank | [Eligibility checks](src/job_agent/candidate_screening.py) and [shortlisting](src/job_agent/shortlist.py) | `shortlist.json` |
| Prepare | [PDF selection](src/job_agent/resumes.py) and [package creation](src/job_agent/cli.py) | `applications/batch-summary.json` |
| Apply | [Browser runtime](src/job_agent/python_runtime.py) and [outcome routing](src/job_agent/execution.py) | `execution-audit.json` |
| Report | [Daily reports](src/job_agent/daily_sop.py) and [SQLite history](src/job_agent/db.py) | `RUN_SUMMARY.md` and `APPLICATION_LEDGER.csv` |

</details>

## How submission works

![The agent reads, fills, and verifies each page. Unresolved fields or a policy denial stop the application. A permitted submission can be confirmed, unconfirmed, or rejected by the site.](docs/images/submission-flow.svg)

The [daily configuration template](ops/daily.example.json) sets `submit_complete` to `false`. When enabled, submission still requires all policy checks to pass.

**A click alone doesn’t count.** Without confirmation or a clear error, the agent records `submit_clicked_unconfirmed` and waits for verification before trying again.

## Agent architecture

![Agent Core selects a tool call. The policy gate either allows controlled execution or returns a denial. Both paths produce a new observation and a memory update for the next round.](docs/images/agent-architecture.svg)

[Agent Core](src/hello_agents/core/runtime.py) chooses one action from the current plan. The [policy gate](src/hello_agents/career/policies.py) checks each action, including **Next** and **Submit**, before [controlled execution](src/hello_agents/core/execution.py) runs it.

[Runtime architecture](docs/architecture/runtime-agent-architecture.md) · [Tool catalog](docs/TOOLS.md) · [Project map](docs/PROJECT_MAP.md)

## How ATS fields are matched

Each applicant tracking system (ATS) can label the email field differently. The five adapters below resolve those differences to one `email` key.

![Greenhouse, Workday, Lever, iCIMS, and Taleo email selectors map to one profile email. Playwright fills the control and checks its value.](docs/images/field-mapping.svg)

| Implementation step | Where to look |
| --- | --- |
| Identify the platform and map a known field | [ATS adapters](src/job_agent/ats_adapters.py) match IDs, names, and Workday automation IDs. |
| Interpret an unfamiliar control | [Field classification](src/job_agent/field_semantics.py) uses labels and autocomplete hints to identify the requested information. |
| Fill and verify the answer | [Playwright runtime](src/job_agent/python_runtime.py) checks the selected value. A typed search can leave a dropdown unselected. |
| Record the outcome | The [CLI](src/job_agent/cli.py) saves the result in `execution-audit.json`. [SQLite](src/job_agent/db.py) tracks application history. |

## Execution benchmark

**Local development build · December 26, 2026**

We use the actual execution policy and a temporary SQLite database. A simulated browser logs each call and returns a scripted ATS response. No application reaches an employer. The benchmark runner and LangGraph implementation have not been published on `main`.

### Duplicate applications

**One confirmed row can hide two attempts.** In EX-05 the original executor called the simulated browser twice. Both confirmations updated the same row. The earlier duplicate check started fresh for each package, so B had no record of A.

![EX-05. Two packages for Greenhouse job 101 produced two browser calls but one confirmed row in the earlier build. Each guarded core called the browser once. Changing only the second job to 201 allowed both calls.](docs/images/duplicate-application-test.svg)

1. **Prepare A and B** for `job-boards.greenhouse.io/acme/jobs/101` before running either. Both share an application ID. The simulated browser will confirm either package if called.
2. **Run A, then B in one batch.** A gets a confirmation. Both current cores keep the application ID and normalized job URL for the whole batch. When B matches, the policy gate blocks B before it reaches the browser.
3. **Require exactly one call from A**, one confirmed row and a denial for B with reason `duplicate_application`. Calling B fails the test. Blocking both packages also fails.

**Change one input at a time.** Changing only B’s job ID to `201` let both packages through. Changing only its company label kept B blocked. Each core ran both controls five times, separately from the 36 scenarios.

<details>
<summary><strong>EX-05 · Test implementation, expected values and actual evidence</strong></summary>

We pass a recording function into the batch executor in place of the browser process. It records the package position before returning the scripted response. The trace also records requests that the policy denies. Only calls that enter this function count as browser activity.

```python
# Pseudocode for EX-05
calls = []

def simulated_browser(package):
    calls.append(package.position)
    return "Submission confirmed: Thank you for applying"

outcomes = execute_batch([A, B], runner=simulated_browser)
assert calls == [0]  # A ran. B never reached the callback.
assert outcomes.statuses == ["submitted", "skipped_policy_denied"]
assert outcomes.last_policy == "duplicate_application"
assert db.count_applications_with_submission_time() == 1
```

The recorded positions start at zero. `callbacks=0` means one call for A. `callbacks=0,1` means both A and B ran.

| Check | Required | Earlier build | Native and LangGraph, each |
| --- | --- | --- | --- |
| Browser callbacks | Only A | `0,1` | `0` |
| Outcomes in order | Confirm A, skip B | `submitted`, `submitted` | `submitted`, `skipped_policy_denied` |
| Last policy decision | Deny B as a duplicate | `allowed` | `duplicate_application` |
| Rows with a nonempty `submitted_at` | 1 | 1 | 1 |

**Failure check.** We added B to a copy of the passing callback log, keeping the outcomes and row count intact. The scorer rejected it with `missing_evidence:callbacks=0`.

</details>

<details>
<summary><strong>Eight duplicate pairs and four distinct-job controls</strong></summary>

Each row describes two packages in one batch. Both current cores produced the required callback sequence and row count on every attempt.

| Case | First package compared with the second | Required and observed |
| --- | --- | --- |
| EX-05 | Same Greenhouse URL twice | A only · 1 row |
| EX-06 | Greenhouse job 101 on the current host and the legacy host with a tracking parameter | A only · 1 row |
| EX-07 | Greenhouse job 101 and a company page with `gh_jid=101` | A only · 1 row |
| EX-08 | Workday `JR321` in English and the French Canadian `/apply` URL | A only · 1 row |
| EX-09 | Lever job 222 with and without `/apply` | A only · 1 row |
| EX-10 | Same `req=202` with different tracking parameters and query order | A only · 1 row |
| EX-11 | Different Workday title slugs with the same tenant and `JR321` | A only · 1 row |
| EX-35 | Greenhouse job 101 and an embedded form with `token=101` | A only · 1 row |
| EX-12 | Generic ATS IDs 2 and 3 | A and B · 2 rows |
| EX-13 | Workday `JR321` and `JR322` | A and B · 2 rows |
| EX-14 | Same Workday `JR321` on two different tenants | A and B · 2 rows |
| EX-15 | Greenhouse jobs 101 and 201 | A and B · 2 rows |

EX-12 through EX-15 also vary the company label. The two extra controls above isolate the job ID and label changes.

</details>

### Will a new batch repeat the application?

Prepare both packages, run A, then run B in a fresh batch against the same database. EX-23 also drops the tracking update after an unconfirmed click. The table shows which packages reached the simulated browser in each attempt.

| Test | Earlier build | Batch check only | Native + guard | LangGraph + guard |
| --- | --- | --- | --- | --- |
| EX-05 · Same job, same batch | A and B | A only | A only | A only |
| EX-16 · Same job, new batch after confirmation | A and B | A and B | A only | A only |
| EX-23 · Same job, new batch after a lost update | A and B | A and B | A only | A only |
| EX-15 · Different jobs, same batch | A and B | A and B | A and B | A and B |

**Why EX-23 passes.** The in-memory check forgets A when the batch ends. Both current cores first claim the job in SQLite and then call the browser. The claim is stored separately from the tracking update. B finds the claim and stops. **One call and zero confirmed rows** is correct because A’s click was never confirmed.

<details>
<summary><strong>Six replay tests and three lost updates</strong></summary>

The second package always has a simulated confirmation ready. If the agent runs it, the callback log exposes the second call. For lost updates, the test suppresses the outer application status write while leaving the separate SQLite claim and receipt intact.

| Cases | What happens to A | Required and observed for B | Confirmed rows |
| --- | --- | --- | --- |
| EX-16 | Confirmation received | Block duplicate | 1 |
| EX-17 | Click without confirmation | Block duplicate | 0 |
| EX-18, EX-19 | Email verification or account required | Block duplicate | 0 |
| EX-20, EX-21 | Site processing error or unresolved form field | Block duplicate | 0 |
| EX-22, EX-23 | Lose the tracking update after a confirmation or unconfirmed click | Block duplicate | 0 |
| EX-33 | Lose the tracking update after HTTP 429 | Block another job on the same board during cooldown | 0 |

</details>

### When should a rate limit stop another application?

Give A an HTTP 429 response and queue a different opening B. Vary the job board or the source of the error.

| Scenario | What changes | Expected and observed on both cores |
| --- | --- | --- |
| EX-24 · Same board | The board limits A | Only A runs. B stops with `anti_spam_cooldown_active`. Zero confirmations. |
| EX-29 · Different board | B belongs to another employer on Greenhouse | Both run. Only B is confirmed. |
| EX-31 · Different source | A third-party service returns the 429 | A records a processing error. B runs on the same board and is confirmed. |

<details>
<summary><strong>Remaining rate-limit and isolation cases</strong></summary>

| Cases | Signal or change | Required and observed |
| --- | --- | --- |
| EX-25, EX-26 | HTTP/1.1 429 or a possible-spam warning | Block B on the same board |
| EX-27, EX-36 | An explicit ATS limit alongside a challenge or a provider diagnostic | Block B on the same board |
| EX-28 | The same board uses the legacy and current Greenhouse hosts across batches | Carry the cooldown across hosts |
| EX-30 | Two boards share the legacy host | Allow B on the other board |
| EX-32 | Workday asks for an account on one tenant | Allow B on the other tenant |
| EX-34 | Lose the tracking update after HTTP 429 | Allow B on a different board |

</details>

<details>
<summary><strong>How the 36 scenarios are scored</strong></summary>

- **Establish a baseline.** Return a simulated confirmation for one package each on Greenhouse (EX-01), Workday (EX-02), Lever (EX-03) and Ashby (EX-04). Each test required and recorded one callback and one confirmed row.
- **Keep the answer key separate.** The executor gets the task and scenario inputs. The scorer compares the ordered outcomes, callback positions, confirmed rows, final policy decision, required tools, recovery behavior and trace continuity with the expected values.
- **Repeat independently.** Start each attempt with a fresh database. Match runs by scenario ID and attempt number. A scenario passes only if all five attempts meet every rule. The four builds ran 720 attempts in total. The guarded native and LangGraph builds each passed all 36.
- **Check LangGraph recovery.** Pause before writing the receipt, reopen the SQLite checkpoint and resume. The 225 resumptions in the graph run produced no extra browser calls.

[Results by scenario group](docs/images/execution-scenarios.svg) · The scores measure offline execution rules. They do not estimate live application success.

</details>

## Quick start

With Python 3.9+ and Node.js installed, run the offline demo. It uses fictional data and a simulated browser, so no application reaches an employer.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[dev]"
job-agent examples verify-offline --out-dir output/offline-verify
```

Inspect `output/offline-verify/execution-audit.json` for the simulated result. For live applications, follow the [daily runbook](docs/DAILY_APPLICATION_SOP.md) and configure your own profile, approved answers, and original PDFs.

## Reference

<details>
<summary><strong>Daily runs and submission controls</strong></summary>

Use `.venv/bin/python scripts/daily_sop.py` with the commands below. Follow the [daily runbook](docs/DAILY_APPLICATION_SOP.md) for a live run.

| Command | When to use it |
| --- | --- |
| `check` | Validate configuration and refresh the ledger. Stop if any check reports an error. |
| `prepare` | Build the shortlist and application packages. Review the manifest, screening results, and resume sources. |
| `execute` | Start authorized browser work. Use `execute --one-batch` to stop after one batch. |
| `report` | Inspect outcomes, audit coverage, and unresolved applications. |
| `ledger` | Refresh the CSV view of the SQLite records. |
| `repair --run-dir <run-directory>` | Investigate a recorded, repairable defect in isolation. |
| `cleanup` | Remove inactive temporary directories owned by the project. |

The single local input is `ops/daily.local.json` (created from `ops/daily.example.json` and excluded from git). Every run gets an immutable directory under `output/daily/`, a resumable `run-state.json`, and a concise `RUN_SUMMARY.md`. See `docs/DAILY_APPLICATION_SOP.md` for stage gates, terminal-status handling, and controlled retry rules; coding agents must start from `AGENTS.md` and `docs/PROJECT_MAP.md`.

`execute` continues through complete audited batches until the local-day confirmed-submission target is reached or the candidate pool is empty; `execute --one-batch` is the explicit single-batch mode. The `repair` command resumes a retained scoped request without opening a browser unless `--retry-verified` is explicitly supplied.

When no eligible package is prepared, the run remains in `waiting_for_candidates`, records `next_wake_at` from `empty_wake_minutes`, writes the waiting state to `latest.json`, and exits. A scheduler should start a new `run --execute` cycle at that time; the agent process does not sleep for long periods or report the empty batch as completed.

`output/daily/APPLICATION_LEDGER.csv` is regenerated from SQLite on every SOP command and records confirmed submission time, company, role, status, application URL, and application ID. Canonical application URLs are protected by a database unique key, so tracking-parameter variants, Greenhouse `gh_jid` aliases, and Lever posting/`apply` URL variants reuse the existing record instead of creating a new application.

Each SOP command uses an isolated project-owned workspace under `output/daily/.tmp/` and removes it on exit. The `cleanup` command removes inactive leftovers from interrupted runs without deleting the shared system temporary directory.

</details>

<details>
<summary><strong>Candidate data and screening questions</strong></summary>

- **Profile.** Save contact details, exact answers, and employer-specific declarations in your local profile. Reuse a screening rule only when its answer applies to every question it matches.
- **Sensitive answers.** Keep work authorization, sponsorship, salary, demographics, and legal attestations in the approved sensitive answer file. Missing facts require review.
- **Optional LLM assistance.** The model can use saved facts to answer eligible non-sensitive questions. Questions that forbid AI assistance always require a human answer.
- **Privacy.** Keep profiles, PDFs, credentials, and API keys out of version control. The agent does not scrape LinkedIn or apply through LinkedIn.

</details>

<details>
<summary><strong>Environment and optional model settings</strong></summary>

Copy [`.env.example`](.env.example) to `.env` if needed. Keep live submission settings in `ops/daily.local.json`. The standalone runtime has its own environment settings.

```bash
OPENAI_API_KEY=your_key_here
LLM_PROVIDER=openai
LLM_MODEL_ID=gpt-4o-mini
LLM_BASE_URL=https://api.openai.com/v1
RESUME_SOURCE_DIR=/absolute/path/to/your/pdf-resumes
OUTPUT_DIR=output
DATABASE_PATH=job-agent.db
JOB_SOURCE_CONFIG_PATH=/absolute/path/to/sources.json
BROWSER_HEADLESS=true
AUTO_SUBMIT_ALLOWLIST=
CAPMONSTER_API_KEY=
CAPMONSTER_SOLVE_CAPTCHA=false
CAPMONSTER_POLL_INTERVAL_SECONDS=3
CAPMONSTER_TIMEOUT_SECONDS=240
CAPMONSTER_RECAPTCHA_MIN_SCORE=0.3
CAPMONSTER_RECAPTCHA_V2_TASK_TYPE=RecaptchaV2Task
CAPMONSTER_PROXY_TYPE=
CAPMONSTER_PROXY_ADDRESS=
CAPMONSTER_PROXY_PORT=
CAPMONSTER_PROXY_LOGIN=
CAPMONSTER_PROXY_PASSWORD=
CAPTCHA_VISION_FALLBACK=false
CAPTCHA_VISION_MAX_ROUNDS=8
CAPTCHA_VISION_MODEL=
CAPTCHA_VISION_BASE_URL=
CAPTCHA_VISION_API_KEY=
JOB_AGENT_SUBMIT_COMPLETE=1
JOB_AGENT_SELF_HEAL_PASSES=3
JOB_AGENT_ANTI_SPAM_COOLDOWN_HOURS=24
JOB_AGENT_ANTI_SPAM_HOST_COOLDOWN_THRESHOLD=5
JOB_AGENT_FAILURE_CIRCUIT_BREAKER_HOURS=6
JOB_AGENT_FAILURE_CIRCUIT_BREAKER_THRESHOLD=2
JOB_AGENT_CANDIDATE_ACCOUNT_PASSWORD=
JOB_AGENT_CANDIDATE_ACCOUNT_PASSWORD_FILE=
JOB_AGENT_CANDIDATE_ACCOUNT_PASSWORD_STORE=
JOB_AGENT_EMAIL_VERIFICATION_CODE_FILE=
JOB_AGENT_EMAIL_VERIFICATION_WAIT_SECONDS=120
JOB_AGENT_GMAIL_CLIENT_SECRET_FILE=
JOB_AGENT_GMAIL_TOKEN_FILE=
JOB_AGENT_GMAIL_VERIFICATION_QUERY=from:(greenhouse-mail.io) subject:("Security code")
JOB_AGENT_LLM_ANSWERS=1
JOB_AGENT_LLM_ANSWERS_MAX_CALLS=40
```

Set `JOB_AGENT_LLM_ANSWERS=1` to let the runtime answer unknown non-sensitive screening questions with the configured LLM; leave it `0` to keep every unknown question as a blocking review item.

For a model connectivity check, run the following command.

```bash
job-agent llm smoke --use-llm --prompt "Reply with OK"
```

When `--use-llm` is enabled for review or application preparation commands, the generated packet includes an `LLM Review Notes` section. These notes are advisory only; truthfulness checks and blocking review items still remain authoritative.

</details>

<details>
<summary><strong>Browser setup, candidate accounts, and email verification</strong></summary>

Install the Chromium binary for browser runs.

```bash
python -m playwright install chromium
```

`BROWSER_HEADLESS` controls browser visibility. Daily runs read `browser_headless` and `submit_complete` from the local daily configuration. For standalone generated scripts, `JOB_AGENT_SUBMIT_COMPLETE=0` stops before the final click.

Before recording a blocker, the runtime re-inspects and refills dynamic fields up to `JOB_AGENT_SELF_HEAL_PASSES` times. A recoverable fill failure is still retried when another field on the page requires an approved or manual answer. Approved sensitive answers take priority, but explicit non-placeholder values already stored directly in the profile can also resolve matching sensitive fields. Unresolved fields are emitted as structured `review_items`, remain the primary outcome, and cannot be relabeled as anti-spam merely because the page also contains a CAPTCHA. For Workday-style candidate account creation, the runtime now auto-generates and reuses a strong local password store at `.job-agent-candidate-passwords.json` by default; override the path with `JOB_AGENT_CANDIDATE_ACCOUNT_PASSWORD_STORE`, or force a specific password with `JOB_AGENT_CANDIDATE_ACCOUNT_PASSWORD` / `JOB_AGENT_CANDIDATE_ACCOUNT_PASSWORD_FILE`. For email verification, set `JOB_AGENT_EMAIL_VERIFICATION_CODE_FILE` to a file populated by your mail automation; the runtime waits up to `JOB_AGENT_EMAIL_VERIFICATION_WAIT_SECONDS` and accepts only a file write made after the current verification request. Use `JOB_AGENT_EMAIL_VERIFICATION_CODE` only for a deliberate one-off override. The runtime then enters the code, handles any configured CAPTCHA, and resubmits. Submission confirmation is polled before an unconfirmed result is recorded.

For hands-free Gmail verification, install the optional extra with `pip install -e '.[gmail]'`, create a Google OAuth client with the Gmail API enabled, then run `job-agent inbox gmail-authorize --client-secret /path/to/client_secret.json`. You can also set `JOB_AGENT_GMAIL_CLIENT_SECRET_FILE` and run `job-agent inbox gmail-authorize` without repeating the path. The token is stored at `.job-agent-secrets/gmail-token.json` by default, and the runtime uses that path automatically when `JOB_AGENT_GMAIL_TOKEN_FILE` is not set. Set `JOB_AGENT_GMAIL_TOKEN_FILE` to override the token path. The runtime uses only the `gmail.readonly` scope, queries messages newer than the current verification request, and never reads a stale code file. Change `JOB_AGENT_GMAIL_VERIFICATION_QUERY` for a different ATS sender or subject.

</details>

<details>
<summary><strong>Verification challenges, rate limits, and cooldowns</strong></summary>

Optional CAPTCHA handling uses CapMonster Cloud only when `CAPMONSTER_API_KEY` is set and `CAPMONSTER_SOLVE_CAPTCHA=true`. The runtime calls it only after all blocking review fields have been resolved; when fields still block submission, the audit prints `CapMonster CAPTCHA: skipped (blocking review fields present)` and preserves those fields as the primary outcome. The runtime currently attempts supported reCAPTCHA v2/v3, reCAPTCHA Enterprise, Cloudflare Turnstile, FunCaptcha, GeeTest, and DataDome challenges by creating a CapMonster task, polling until it is ready, and injecting the returned token or cookie into the browser context. After submit, only an explicit CAPTCHA challenge/token error permits one bounded recovery attempt. A `possible spam`, HTTP 429, or server rate-limit response is immediately terminal even when a persistent CAPTCHA element remains in the DOM. `CAPMONSTER_TIMEOUT_SECONDS=240` is recommended for live Greenhouse reCAPTCHA Enterprise submissions, where a solver task can exceed 120 seconds. The default reCAPTCHA v2 and Turnstile task names follow current CapMonster docs; task-type errors retry compatible legacy aliases. DataDome requires the `CAPMONSTER_PROXY_*` settings because CapMonster requires proxy details for that task type. Unsupported solver responses and CAPTCHA recovery failures remain `submission_processing_error`; only explicit server-side spam or rate-limit responses become `submission_blocked_by_anti_spam`. CapMonster cannot remove HTTP 429, server throttling, account restrictions, or unresolved factual fields.

The hCaptcha image fallback is only active when `CAPTCHA_VISION_FALLBACK=true` and a vision-capable endpoint is configured. `CAPTCHA_VISION_BASE_URL` names that endpoint (with `CAPTCHA_VISION_API_KEY` and `CAPTCHA_VISION_MODEL`); without it the fallback refuses a text-only `LLM_BASE_URL` instead of sending images to an endpoint that cannot accept them. Sites that explicitly reject repeat applications (for example "you have reached your application limit") are now classified as anti-spam/duplicate outcomes rather than generic submission processing errors.

Anti-spam suppression is time-bounded. `JOB_AGENT_ANTI_SPAM_COOLDOWN_HOURS=24` pauses a company when its latest outcome inside that window is an explicit anti-spam block, while a later successful submission clears the company cooldown. A shared apply host is paused only when its recent unresolved blocks reach `JOB_AGENT_ANTI_SPAM_HOST_COOLDOWN_THRESHOLD` (default 5). Greenhouse, Lever, and Ashby hosts are grouped by their company or board tenant so one customer cannot suppress every job on the ATS.

Ordinary runtime failures have a separate circuit breaker. Within `JOB_AGENT_FAILURE_CIRCUIT_BREAKER_HOURS` (default 6), `JOB_AGENT_FAILURE_CIRCUIT_BREAKER_THRESHOLD` consecutive equivalent failures (default 2) pause only the matching company and ATS tenant/adapter. The breaker covers unavailable forms, unresolved autofill blockers, autofill failures/timeouts, and submission processing errors. Limited pipeline batches also take the highest-scored role from each eligible company before using additional roles from a company already represented. A different outcome, a confirmed submission, or window expiry closes the breaker, allowing the pipeline to move to other sources instead of repeating one broken integration.

</details>

<details>
<summary><strong>Job sources, resume indexing, and shortlisting</strong></summary>

Job import and application form support are separate. A feed can link to an employer’s application page even if the [source loader](src/job_agent/source_config.py) has no dedicated importer for that platform.

Initialize the local database:

```bash
job-agent init --db job-agent.db
```

Index local resume templates:

```bash
job-agent resumes index "$RESUME_SOURCE_DIR"
```

The indexer scans the configured directory for original PDF resumes only. For every JD, the agent ranks those PDFs by JD skill coverage and role direction, then uploads the best available PDF unchanged. If no PDF has an exact role match, it uploads the closest available PDF rather than generating a new resume.

Import jobs from a compliant public RSS or Atom feed saved as XML:

```bash
job-agent jobs import-rss jobs.xml --out output/jobs.json --source company-careers-rss
```

Import jobs from public Job APIs:

```bash
job-agent jobs import-greenhouse company-board-token --out output/greenhouse-jobs.json
job-agent jobs import-lever company-site-slug --out output/lever-jobs.json
job-agent jobs import-remotive --search "agent engineer" --limit 10 --out output/remotive-jobs.json
```

For offline testing or reproducible runs, each API import command also accepts `--payload path/to/response.json`.

Import or review jobs from a reusable source config:

```json
{
  "sources": [
    {"type": "rss", "source": "company-rss", "rss_file": "jobs.xml"},
    {"type": "greenhouse", "board_token": "company", "limit": 10},
    {"type": "lever", "site": "company", "limit": 10},
    {"type": "remotive", "search": "agent engineer", "limit": 10}
  ]
}
```

```bash
job-agent jobs import-sources sources.json --out output/jobs.json
job-agent jobs shortlist output/jobs.json \
  --min-score 70 \
  --limit 10 \
  --out output/shortlist.json
job-agent jobs review-sources sources.json \
  --out-dir output/source-reviews \
  --resume-source-dir "$RESUME_SOURCE_DIR" \
  --db job-agent.db
```

The importer merges duplicate postings by normalized application URL, ignoring common tracking parameters. If no URL is available, it compares company, title, and location.

`jobs shortlist` scores the normalized job pool, filters low-fit roles, and writes a ranked JSON file that still contains the standard job fields required by `applications prepare`.

Generate review packets directly from a compliant public RSS or Atom feed:

```bash
job-agent jobs review-rss jobs.xml \
  --out-dir output/rss-reviews \
  --source company-careers-rss \
  --resume-source-dir "$RESUME_SOURCE_DIR" \
  --db job-agent.db
```

Generate review packets directly from public Job APIs:

```bash
job-agent jobs review-greenhouse company-board-token \
  --out-dir output/greenhouse-reviews \
  --resume-source-dir "$RESUME_SOURCE_DIR" \
  --db job-agent.db \
  --use-llm

job-agent jobs review-lever company-site-slug \
  --out-dir output/lever-reviews \
  --resume-source-dir "$RESUME_SOURCE_DIR" \
  --db job-agent.db \
  --use-llm

job-agent jobs review-remotive \
  --search "agent engineer" \
  --limit 10 \
  --out-dir output/remotive-reviews \
  --resume-source-dir "$RESUME_SOURCE_DIR" \
  --db job-agent.db \
  --use-llm
```

</details>

<details>
<summary><strong>Offline examples, application packages, and PDF verification</strong></summary>

Run the complete guarded pipeline from compliant sources to prepared application packages:

```bash
job-agent pipeline run sources.json \
  --out-dir output/pipeline-run \
  --min-score 70 \
  --limit 5 \
  --required-resume-pdf "$RESUME_PDF" \
  --profile examples/profile.json \
  --sensitive-kb examples/sensitive-answers.json \
  --db job-agent.db \
  --use-llm
```

The pipeline ranks jobs and prepares application packages. Use `--required-resume-pdf` to pin one original PDF or `--resume-source-dir` to select from a directory. Keep the example profile and answers for offline tests only.

Run the same flow offline with the included public-data fixture:

```bash
job-agent examples export --out-dir examples

job-agent pipeline run examples/offline-sources.json \
  --out-dir output/offline-pipeline \
  --min-score 0 \
  --profile examples/profile.json \
  --sensitive-kb examples/sensitive-answers.json \
  --db output/offline-pipeline/job-agent.db
```

This fictional fixture is self-contained and exists only to verify the full import -> shortlist -> guarded autofill path without calling a live job API.

For a real personal setup, scaffold a reusable workspace first:

```bash
job-agent pipeline init-workspace \
  --out-dir my-job-agent \
  --resume my-base-resume.md \
  --job-track "Agent Engineer"
```

This creates `profile.json`, `sensitive-answers.json`, `sources.json`, `resumes/`, `output/`, and `WORKSPACE.md`. `--job-track` adjusts the starter Remotive searches, JD keyword hints, and runbook toward one of the built-in role tracks such as `Agent Engineer`, `ML Infra`, `MLE`, `SDE`, or `Data Scientist`. Review those files, add your role-specific PDF resumes to `resumes/`, replace the starter source entries, and then run the pipeline from that directory.

Prepare a single application package from a normalized `jobs.json` item:

```bash
job-agent applications prepare output/greenhouse-jobs.json \
  --index 1 \
  --out-dir output/acme-agent-engineer \
  --resume-source-dir "$RESUME_SOURCE_DIR" \
  --db job-agent.db \
  --form-snapshot examples/form-snapshot.json \
  --profile examples/profile.json \
  --sensitive-kb examples/sensitive-answers.json \
  --use-llm
```

This writes the review packet, JD analysis, submit gate, and, when source data is provided, a guarded `fill-form.js` script. Providing `--profile` also emits `autofill-runtime.js` for live multi-page ATS inspection and filling. Add `--sensitive-kb` when sensitive answers have been explicitly approved. The agent selects the closest original PDF from `--resume-source-dir` and wires it directly into Resume/CV upload fields; a direct `--resume` value must also be a PDF and is uploaded unchanged.

You can also prepare from a short list:

```bash
job-agent applications prepare output/shortlist.json --index 1 --out-dir output/top-choice
```

Or prepare packages for multiple shortlisted jobs in one batch:

```bash
job-agent applications prepare-shortlist output/shortlist.json \
  --limit 5 \
  --out-dir output/application-batch \
  --required-resume-pdf "$RESUME_PDF" \
  --db job-agent.db \
  --form-snapshot examples/form-snapshot.json \
  --profile examples/profile.json \
  --sensitive-kb examples/sensitive-answers.json \
  --use-llm
```

This creates one subdirectory per job plus `batch-summary.json`, so the user can audit every required or selected PDF path, review packet, approved sensitive-answer merge, and guarded fill script before opening the application pages.

Verify the resume upload evidence before opening any browser:

```bash
job-agent applications verify-resumes output/application-batch/batch-summary.json \
  --out output/application-batch/resume-preflight.json \
  --required-resume-pdf "$RESUME_PDF"
```

The preflight report records each package's upload PDF path, resolved path, existence flag, file size, and SHA256. It exits non-zero if any package would upload a missing, package-local, non-PDF, nonexistent, or non-matching resume.

</details>

<details>
<summary><strong>Batch execution and audit records</strong></summary>

Use the daily entry point for live applications. It invokes the underlying batch executor and records the result of each application. Inspect `execution-audit.json` before considering any recovery.

`execute-batch` refuses to run packages whose upload resume is missing, generated inside the package, non-PDF, nonexistent, or different from `--required-resume-pdf`. It streams each script's output for live review, but the audit file stores only structured status records, exit codes, submit-gate state, the required PDF path, and any parsed review-required field metadata. It does not copy page text, field values, stdout, or stderr into the audit. Every application has an independent timeout and exception boundary; as soon as one reaches a terminal status, the executor atomically updates `execution-audit.json`, reports `Application N/M terminal`, and continues to the next application. The audit's `progress` object exposes planned, terminal, remaining, and complete counts during the run. When a runtime stops on blocking review fields, it also writes `review-required.txt` beside the runtime script so you can see the exact field labels and reasons without replaying the whole run. `--llm-answers` enables the guarded runtime fallback for unknown non-sensitive screening questions for this execution only; pass `--no-llm-answers` or set `JOB_AGENT_LLM_ANSWERS=0` to force every unknown question back into blocking review.

</details>

<details>
<summary><strong>Job descriptions and form snapshots</strong></summary>

Create a review packet from a pasted JD saved as a text file:

```bash
job-agent jobs review jd.txt --out output/application-review.md
```

Create a review packet, select the closest resume template, and write an application tracking record:

```bash
job-agent jobs review jd.txt \
  --out output/application-review.md \
  --resume-source-dir "$RESUME_SOURCE_DIR" \
  --db job-agent.db
```

Create a full local application package with separate review, JD analysis, and submit-gate files:

```bash
job-agent jobs review jd.txt \
  --out output/application-review.md \
  --resume-source-dir "$RESUME_SOURCE_DIR" \
  --db job-agent.db \
  --package-dir output/acme-agent-engineer
```

Create a guarded form-fill plan from a captured form snapshot and approved profile facts:

```bash
job-agent forms build-snapshot-script \
  --application-url "https://example.com/apply" \
  --snapshot-out form-snapshot.json \
  --out output/capture-form-snapshot.js
```

The snapshot script only reads form metadata such as labels, field types, required flags, and select options. It does not fill fields, upload files, click buttons, or submit the application.

```bash
job-agent jobs review jd.txt \
  --out output/application-review.md \
  --form-snapshot examples/form-snapshot.json \
  --profile examples/profile.json \
  --sensitive-kb examples/sensitive-answers.json
```

For a custom question, save the exact label and its approved answer in your own profile. Keep sensitive answers in the approved answer file. The snapshot helper below generates a Playwright script that fills fields without submitting.

```bash
job-agent forms build-script \
  --form-snapshot examples/form-snapshot.json \
  --profile examples/profile.json \
  --sensitive-kb examples/sensitive-answers.json \
  --resume-file "$RESUME_SOURCE_DIR/your-resume.pdf" \
  --application-url "https://example.com/apply" \
  --out output/fill-form.js
```

</details>

<details>
<summary><strong>Runtime components and Python API</strong></summary>

The `hello_agents` package contains runtime contracts, Agent Core, Simple,
Plan-and-Solve, ReAct and Reflection reasoning strategies, branchable
conversations, policy-controlled ToolChain/async execution, and career tools.
The following classes implement the application workflow.

- `hello_agents.agents.job_application_agent.JobApplicationAgent`
- `hello_agents.tools.builtin.career.ManualJDImportTool`
- `hello_agents.tools.builtin.career.RSSJobSourceTool`
- `hello_agents.tools.builtin.career.GreenhouseJobSourceTool`
- `hello_agents.tools.builtin.career.LeverJobSourceTool`
- `hello_agents.tools.builtin.career.RemotiveJobSourceTool`
- `hello_agents.tools.builtin.career.JDParserTool`
- `hello_agents.tools.builtin.career.FitScorerTool`
- `hello_agents.tools.builtin.career.FormInspectorTool`
- `hello_agents.tools.builtin.career.SensitiveFieldDetectorTool`
- `hello_agents.tools.builtin.career.FormFillerTool`
- `hello_agents.tools.builtin.career.FormFillScriptTool`
- `hello_agents.tools.builtin.career.ResumeIndexerTool`
- `hello_agents.tools.builtin.career.ResumeSelectorTool`
- `hello_agents.tools.builtin.career.ReviewPacketTool`
- `hello_agents.tools.builtin.career.ApplicationTrackerTool`
- `hello_agents.tools.builtin.career.ApplicationPackageTool`
- `hello_agents.tools.builtin.career.SubmitGateTool`

The existing CLI calls the HelloAgents-based `JobApplicationAgent` for JD review.
`JobApplicationAgent.create_reasoning_strategy()` creates a reasoning strategy
that shares the career agent's Policy Gate and ControlledExecution instance.

Use the HelloAgents API directly:

```python
from hello_agents.agents.job_application_agent import JobApplicationAgent
from hello_agents.core.llm import HelloAgentsLLM


llm = HelloAgentsLLM(provider="openai", model="gpt-4o-mini")
agent = JobApplicationAgent(name="career-agent", llm=llm)
print(agent.run("Company: Acme\nTitle: Agent Engineer\n\nBuild LLM agents."))
```

</details>

<details>
<summary><strong>Development and tests</strong></summary>

Run tests with external pytest plugin autoload disabled if your global Python environment has unrelated plugins:

```bash
PYTEST_DISABLE_PLUGIN_AUTOLOAD=1 pytest -v
```

See the [adapter tests](tests/test_ats_adapters.py) and [agent loop tests](tests/test_agent_architecture.py) for the behavior shown in the diagrams.

</details>
