# Lecture 08 answers

## Exercise

<!-- Leave incomplete steps blank. -->

- STEP 1–3 decisions (pass / fail): STEP 1 fail (2 of 3 passed), STEP 2 fail (0 of 3, exit code 1), STEP 3 pass (3 of 3)

  | Run (MLflow) | `instructions_sha` | Changed since baseline | pytest | pass_rate | citation_rate | Decision |
  |---|---|---|---|---|---|---|
  | STEP 1 `15bfc93` | `28311a20723b` | Tools | 34 passed | 0.67 | 0.67 | 1 regression case failed |
  | STEP 2 `no-citations` | `189ff346c6ad` | Instructions, Tools | 34 passed | 0.00 | 0.00 | 3 regression cases failed (exit code 1) |
  | STEP 3 `restored` | `28311a20723b` | Tools | 34 passed | 1.00 | 1.00 | All regression cases passed |

  `tools_sha` (`17b627da61f6`), `index_sha` (`2cb6cb94c02c`) and `model` (`gemini-3.5-flash-lite`) were identical in all three runs. "Tools" differs from the baseline because of `make_quiz`, which I added in Lecture 06.

- Why STEP 2 failed, based on the runs and traces:
  - Comparing the runs in MLflow, the only parameter that changed was `instructions_sha` (`28311a20723b` → `189ff346c6ad`), caused by deleting the single "Cite the `citation` provided with each evidence item…" line. `citation_rate` dropped from 0.67 to 0.00.
  - All three cases still had `Search ✓` and `No search error ✓`. In the `no-citations` traces, the `search_materials` spans (5 calls across the 3 questions) returned `lecture`, `page` and ready-made `citation` labels such as `Lecture 2 · Japanese source p.52`.
  - The answers still named the lecture ("As described in Lecture 01…", "According to Lecture 02, LoRA…") but never gave a page, so the `Lecture N … p.N` rule failed (`Citation ✗`), and `Expected lecture ✗` failed with it. Retrieval worked. The failure was in answer generation: the model had the citations and did not write them.
  - The unit tests passed (34 passed) both with and without the line, because they use a deterministic test model. Only the gate, which runs the real model, caught the regression.

- Notes or questions:
  - My STEP 1 run failed one case before I changed anything. For `lec02-lora` the model wrote "Lecture 02 (slide 51 and slide 52)". The answer was grounded, but the gate only recognizes "p." or "page", not "slide". With the same configuration (same `instructions_sha`), STEP 3 passed 3 of 3. A single gate run on an LLM can produce a false failure, so I would want `--repeat` or a pass threshold before letting it block merges automatically.
  - Gemini returned `503` (model busy) in every run. The gate's automatic 30-second retry recovered each time, but one case took 84.5 s, and an earlier attempt hung with no response, so I stopped it (that run shows as `FAILED` in MLflow). A gate in CI would need a timeout as well as a retry.
  - Question: should the citation rule accept other harmless formats like "slide 52", or is it better to keep it strict and fix the instruction so the model always uses the supplied `citation` label?

## Homework

<!-- Complete one level. -->

- Level (Basic / Implementation / Advanced): Basic — evaluate the fallback model
- What you did: Kept the code and changed only the model with `AIE_MODEL=gemini-3.1-flash-lite`, then ran the gate with `--repeat 3 --name backup-model` (3 questions × 3 rounds = 9 answers). Stage 0 reported `Changed since baseline: Model, Tools`. "Model" is the intended change, and "Tools" is my Lecture 06 `make_quiz`, the same as in every run. `instructions_sha` stayed `28311a20723b`. I compared the run in MLflow with my STEP 1 run and with the STEP 3 `restored` run, which has the same main model and the same configuration.
- Results:

  | Metric (MLflow) | Main: STEP 1 `15bfc93` | Main: STEP 3 `restored` | Fallback: `backup-model` |
  |---|---|---|---|
  | `model_version` | gemini-3.5-flash-lite | gemini-3.5-flash-lite | gemini-3.1-flash-lite |
  | Answers (repeat) | 3 (1) | 3 (1) | 9 (3) |
  | `pass_rate` | 0.67 | 1.00 | 0.89 ± 0.19 |
  | `citation_rate` | 0.67 | 1.00 | 0.89 ± 0.19 |
  | `latency_sec` (mean) | 33.9 s | 7.0 s | 6.9 s |
  | `latency_sec_median` | 11.1 s | 5.8 s | 5.9 s |
  | `latency_sec_max` | 84.5 s | 10.2 s | 10.2 s |
  | `requests_per_question` | 2.33 | 2.33 | 2.00 |
  | `searches_per_question` | 1.33 | 1.33 | 1.00 |
  | `input_tokens` (total / per answer) | 10,432 / 3,477 | 10,432 / 3,477 | 22,000 / 2,444 |
  | `output_tokens` (total / per answer) | 559 / 186 | 559 / 186 | 2,027 / 225 |
  | `cost_usd` (total / per answer) | 0.005 / 0.0017 | 0.005 / 0.0017 | 0.009 / 0.0010 |
  | Decision | 1 failed | All passed | 1 failed |

  - The fallback failed only `lec02-lora` in round 1. In the trace, that answer ended with "Lecture 2, pages 51–52.", a correct, grounded citation that the gate's regex misses because it accepts `page` but not `pages`. The other two LoRA answers wrote "Lecture 2, page 52" and passed. The main model's STEP 1 failure was the same kind of false negative ("slide 51 and slide 52"). Neither failure was a missing citation.
  - The STEP 1 mean latency (33.9 s) comes from one 84.5 s outlier caused by a 503 retry. The medians (11.1 s, 5.8 s, 5.9 s) are a fairer comparison, and they put the fallback level with the main model's clean run.
  - The fallback hit a rate limit once (429) and recovered after the automatic 30-second retry. The main model's runs hit 503 (overloaded) instead.

  **Decision: suitable as a fallback, not yet as a replacement.**
  - For: the same grounding behavior (searched every time, no search errors, cited the expected lecture whenever the citation was recognized), the same median and maximum latency, fewer model requests and searches per question, and about 40% lower cost per answer. Rate limits are per model, so switching models also gives a separate quota when the main model is overloaded, which is when a fallback is needed.
  - Against: its `pass_rate` of 0.89 means the gate as written would block it. It also made fewer searches (1.0 vs 1.33 per question), so it may gather less evidence for multi-part questions, which these three cases don't test. Its answers were slightly longer (225 vs 186 output tokens).
  - Condition: before relying on it, I would fix the citation rule to accept `pages` (and decide about `slide`), then rerun both models with `--repeat 3` so both are measured on 9 answers. The main model was measured on only 3 answers per run.

- Notes or questions:
  - Repeating mattered. With a single run, the fallback would have scored either 0.67 or 1.00, depending on which round I happened to see. `pass_rate_std` (± 0.19) shows how much one run can mislead.
  - Both main-model runs recorded exactly the same token totals (10,432 / 559), even though their latencies and retries differed. I'm not sure whether that reflects identical answers or how usage is reported, so I compared per answer and did not draw conclusions from it.
  - Question: should a gate on an LLM require all cases to pass, or a threshold such as `pass_rate` ≥ 0.8 over several repeats, to avoid blocking changes for wording differences like "pages" or "slide"?
