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

- Level (Basic / Implementation / Advanced):
- What you did:
- Results:
- Notes or questions:
