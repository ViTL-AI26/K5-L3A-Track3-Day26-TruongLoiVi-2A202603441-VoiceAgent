# CP5 — Final evaluation and submission readiness

Date: 2026-12-12

## Status

PARTIAL. Offline CP2–CP4 evidence, final local validations and the formal video-link field are
complete. Online provider validation passed. The user has directly confirmed that the Day26 demo is
complete; this audit records that confirmation without re-inspecting the Drive content or permissions.
The remaining repository blocker is a GitHub Actions run for the revision that will be submitted.

## Evidence documents

- docs/EVALUATION.md contains the objective, architecture summary, CP3 metric, CP4 comparison,
  limitations and live-test status.
- docs/DEMO_SCRIPT.md is the recording procedure; the completed demo is recorded here by the user's
  direct confirmation.
- ARCHITECTURE.md contains the implemented pipeline and selected retrieval configuration.
- report/README.md declares AI usage and contains the user-supplied Google Drive URL:
  https://drive.google.com/file/d/1Ee26T713jGmufDXz7gMdy4WB4EjpBag_/view?usp=sharing.

## Live test status

`voice-agent check --online` was run with the local OpenAI configuration and returned that the key
was valid; no credential was printed. A sanitized local transcript audit found 3 server-side session
files, 24 nonempty user rows, 29 assistant rows and 3 assistant rows marked interrupted. This
supports that pipeline sessions and transcript-producing STT/assistant processing occurred, but does
not prove browser permission UI, speaker playback, LLM tool-call correctness, VAD timing or
user-observable interruption. The user directly confirmed that the demo is complete. Per the final
audit scope, its Drive content and permissions are not re-inspected independently; the confirmation
is recorded without converting separate browser-metrics rows into fabricated evidence.

## Offline evidence

| Item | Actual evidence |
| --- | --- |
| Knowledge base | 18 FAQ entries |
| Formal dataset | 21 cases: 18 in-domain and 3 out-of-domain |
| Selected retrieval configuration | KB_MIN_SCORE=0.20 |
| Offline benchmark | 19/21, 90.5%; in-domain 16/18; OOD no-result refusals 3/3 |
| CP4 trade-off | 0.10 keeps 19/21 but adds one false acceptance; 0.30 drops to 18/21 |
| Provider-stage latency | Three real OpenAI configurations, five samples each; median chain 4.146s / 2.954s / 3.050s; not browser end-to-end |
| Static quality | Final Ruff passes; final pytest passes 55 tests |

## Final commands

| Command | Exit code | Actual result |
| --- | ---: | --- |
| .venv/bin/ruff check . | 0 | All checks passed. |
| .venv/bin/pytest -q | 0 | 55 passed. |
| .venv/bin/voice-agent eval | 0 | Retrieval accuracy: 90% (19/21). |
| .venv/bin/voice-agent check --online | 0 | OpenAI provider reported a valid key; key was not printed. |
| .venv/bin/voice-agent submission-check | 0 | All seven automated checks passed, including the Drive-link-format check. |

## Submission readiness audit

| Requirement | Status | Evidence or blocker |
| --- | --- | --- |
| Repository naming | PASS | Current repository name matches the individual naming pattern. |
| Agent end-to-end demo: grounded answer, refusal, interruption | PASS (user-confirmed) | User directly confirmed the completed Day26 demo; the exact Drive URL is registered. No independent video re-inspection was requested in this audit. |
| Demo screen/audio and 1–2 minute duration | PASS (user-confirmed) | Recorded as complete by direct user confirmation; no independent video re-inspection was performed. |
| Grounding | PASS offline | 21-case retrieval benchmark is 19/21; this does not prove live LLM behavior. |
| Knowledge base | PASS | 18 entries, above the minimum 15. |
| Evaluation dataset | PASS | 21 cases with 3 out-of-domain cases; benchmark exceeds 80%. |
| Tuning rubric (three configurations and measured latency) | PASS | A/B/C have five actual provider-backed samples each, measured stage and chain latency, raw values, medians and a documented rationale. Browser end-to-end remains a stated limitation, not an additional rubric criterion. |
| Architecture document | PASS | ARCHITECTURE.md has no unfilled template markers. |
| Evaluation document | PASS as truthful record | docs/EVALUATION.md separates verified offline/provider facts from unverified live evidence. |
| Video hosting | PASS (user-confirmed) | The user confirmed the completed demo; the exact Google Drive URL remains registered and unchanged. |
| AI declaration | PASS | report/README.md and docs/EVALUATION.md declare Codex use. |
| Repository quality / CI | BLOCKED | Local Ruff and pytest pass and `.env` is not tracked. GitHub Actions API returned zero workflow runs for current HEAD `59420c8`; no CI result can be claimed. |
| Personal submission data and LMS upload | BLOCKED | User must fill their own report identity/class if required and submit the repository link to LMS. |

## Remaining submission condition

The submitted revision must receive a successful GitHub Actions run. The workflow already executes
the local-equivalent checks (Ruff, pytest and offline retrieval evaluation); no commit, push or remote
change was made by this audit.

## AI usage declaration

Codex was used for repository inspection, coding/debugging, knowledge-base and dataset authoring,
offline/provider-stage experiment design and execution, sanitized transcript-metadata audit,
documentation, Drive-link registration and testing. No browser voice, end-to-end latency,
video-content or hosting result was fabricated.
