# CP1 — Baseline execution evidence

Date: 2026-12-12

## Status legend

- PASS: command completed successfully with the recorded result.
- FAIL: command completed but the required behaviour was not observed.
- BLOCKED: required credentials or an external resource was unavailable.
- NOT TESTED: intentionally not run because a prerequisite was blocked.

## CP0 preflight

| Check | Status | Evidence |
| --- | --- | --- |
| Repository integrity | PASS | `main`, HEAD `59420c8`; working tree was clean before CP0 setup. |
| Python environment | PASS | Python 3.12.16 in `.venv`. |
| Dependency install | PASS | `python -m pip install -e ".[dev]"` completed. |
| Dependency consistency | PASS | `python -m pip check` reported `No broken requirements found.` |
| Configuration | BLOCKED | `.env` was created from `.env.example`; its OpenAI credential remains the documented placeholder, so `voice-agent check` exits 1 with a missing-key validation error. |
| Provider connectivity | BLOCKED | No non-placeholder configured provider credential; `voice-agent check --online` was not run. |
| Ruff | PASS | `ruff check .` exited 0: `All checks passed!` |
| Pytest | PASS | `pytest -q` exited 0: `53 passed in 5.27s`. |

Installed direct project versions during this run: `day26-voice-agent-qa 0.1.0`,
`pipecat-ai 1.18.0`, `python-dotenv 1.2.4`, `pytest 8.4.2`, `pytest-asyncio 1.5.0`,
and `ruff 0.17.7`.

## CLI verification

`voice-agent --help`, and `--help` for `check`, `ask`, `eval`, `run`, and
`submission-check`, each exited 0. Supported subcommands are `check`, `ask`, `eval`,
`run`, and `submission-check`.

## Baseline retrieval questions

These commands call the offline `search_knowledge` CLI adapter. They are retrieval evidence,
not evidence that an LLM or voice pipeline generated an answer.

| Question | Actual retrieval outcome | Grounded result? | Status |
| --- | --- | --- | --- |
| What is a voice agent? | `Voice agent là gì?` at 0.27; also returned `Function calling giúp gì cho voice agent?` and `Độ trễ latency trong voice agent là gì?`, each at 0.27. | Yes; all returned items are KB entries, but ranking is tied/noisy. | PASS |
| What is speech-to-text? | `Speech-to-Text STT là gì?` at 0.45; then pipeline at 0.27 and TTS at 0.25. | Yes; top result is relevant. | PASS |
| What is text-to-speech? | `Text-to-Speech TTS là gì?` at 0.45; then pipeline at 0.27 and STT at 0.25. | Yes; top result is relevant. | PASS |
| What is VAD and why is it needed? | `found=false`; no heading or score returned. | The refusal is grounded in tool output, but incorrect for this in-scope question. | FAIL |
| What is the difference between STT and TTS? | `found=false`; no heading or score returned. | The refusal is grounded in tool output, but incorrect for this in-scope comparison. | FAIL |
| What is the weather today? | `found=false`; no heading or score returned. | Correct refusal for an unsupported question. | PASS |

The two in-scope failures are consistent with lexical, mostly Vietnamese-oriented retrieval and
the configured `KB_MIN_SCORE=0.2`; no threshold or dataset was changed during CP1.

## Baseline evaluation

`voice-agent eval` exited 0 and reported:

```text
Retrieval accuracy: 100% (10/10)
```

The evaluation set contains 10 cases: 8 expected headings and 2 out-of-domain cases. Both
out-of-domain cases returned no result. This baseline dataset is below the CP3 submission
requirement and was not changed in CP1.

## Voice pipeline

| Capability | Status | Reason |
| --- | --- | --- |
| Browser connection | NOT TESTED | Provider prerequisite blocked. |
| Microphone access | NOT TESTED | Provider prerequisite blocked. |
| STT / LLM / TTS | NOT TESTED | No valid configured provider credential. |
| VAD end-of-turn | NOT TESTED | Requires live audio session. |
| User interruption | NOT TESTED | Requires live audio session. |

When a valid provider credential is added locally, run `voice-agent check --online`, then
`voice-agent run`, open `http://localhost:7860/client`, permit microphone access, and test an
in-scope question, an out-of-scope refusal, end-of-turn detection, and interruption.

## Known CP1 limitations

- Tool grounding is instructed by the system prompt rather than enforced as a hard runtime gate.
- Keyword retrieval can tie irrelevant KB entries and refuse paraphrased English questions.
- No live provider or browser/microphone verification is recorded because credentials are absent.
