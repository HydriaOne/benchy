---
model: "RED-SNOW-5.3-FLASH-EXL3"
device: "DGX-Spark"
engine: "llama.cpp"
quant: "EXL3"
endpoint: "http://192.168.1.5:8888"
thinking: "medium"
date: "2026-10-10T09:10:26.404935+00:00"
tokens_per_second: 38.327
conc8_tps: 38.327
conc4_tps: 34.993
single_stream_tps: 31.489
time_to_first_token_ms: 51234.874
total_duration_seconds: 2726.410
smart_composite_score: 0.7006
aa_intelligence_index: 0.6639
tool_call_accuracy: 0.9655
ifeval_accuracy: 0.6667
gsm8k_accuracy: 0.8333
gpqa_accuracy: 0.4167
humaneval_accuracy: 0.6667
critpt_accuracy: 0.6250
hle_accuracy: 0.8000
banking_accuracy: 1.0000
gdpval_accuracy: 0.1667
omniscience_accuracy: 0.8000
scicode_accuracy: 0.6667
terminal_accuracy: 0.5000
lcr_accuracy: 1.0000
reasoning_ratio: 0.0000
quality_per_time: 32.3471
total_tokens: 179226
input_tokens: 91409
output_tokens: 87817
---

# Benchmark Report: RED-SNOW-5.3-FLASH-EXL3 on DGX-Spark

- **Date:** 2026-10-10 09:10:26 UTC
- **Device / GPU:** `DGX-Spark`
- **Serving Engine:** `llama.cpp`
- **Quantization:** `EXL3`
- **Endpoint:** `http://192.168.1.5:8888`
- **Model:** `RED-SNOW-5.3-FLASH-EXL3`
- **Thinking Mode:** `medium`
- **Total Execution Time:** **`45m 26.4s`** (2726.4s)
- **Concurrency Tiers:** `Single (1x)`, `4-Concurrent`, `8-Concurrent` (repeats: `3`)
- **Seed:** `42`
- **Composite Intelligence Score:** **`70.1%`**
- **Artificial Analysis Intelligence Index:** **`66.4%`**

## Throughput Performance

| Metric | Value | Details |
|---|---|---|
| **8-Concurrent Throughput** | **`38.33 tok/s`** | median of 3 reps (spread: 36.8–41.7 tok/s) |
| **4-Concurrent Throughput** | **`34.99 tok/s`** | median of 3 reps (spread: 34.0–37.2 tok/s) |
| **Single-Stream Throughput** | **`31.49 tok/s`** | 3643 tokens generated |
| **Mean TTFT (8-Concurrent)** | **`51234.9 ms`** | time to first token |
| **Total Execution Time** | **`45m 26.4s`** | total benchmark wall-clock time (2726.4s) |
| **Reasoning Ratio** | **`0.000`** | 0.0% of generated tokens spent reasoning |
| **Quality / Time Efficiency** | **`32.3 pts`** | intelligence × time efficiency × token economy (0-100 scale) |

## Token Consumption

| Phase | Input (prompt) | Output (completion) | Reasoning | Total |
|---|---|---|---|---|
| Throughput single (1x) | 802 | 3,643 | 0 | 4,445 |
| Throughput 4x (3 reps) | 2,406 | 13,557 | 0 | 15,963 |
| Throughput 8x (3 reps) | 4,812 | 23,788 | 0 | 28,600 |
| Intelligence suites | 83,389 | 46,829 | 0 | 130,218 |
| **Total** | **91,409** | **87,817** | **0** | **179,226** |

## Tool-Calling & Agentic Evaluation (BFCL & tau-bench)

| Category | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **Overall Tool Accuracy** | **`96.6%`** | 28 / 29 | BFCL exact-match, distractor selection & multi-turn |
| **Single-Turn (Simple / Parallel / Restraint / Complex / Distractors)** | **`95.2%`** | 20 / 21 | Tool selection, args, restraint, distractors & schemas |
| **Agentic Multi-Turn (Execution, Chains & Error Recovery)** | **`100.0%`** | 8 / 8 | Multi-step dependency chains & stateful rollback |

**Failed Scenarios:** `s05`

## Instruction Following (Google IFEval Hard)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **IFEval Hard Constraints** | **`66.7%`** | 4 / 6 | Multi-constraint conjunctions, JSON ranges, negative constraints |

**Failed Scenarios:** `ifeval_h04 (no markdown table found), ifeval_h05 (missing <audit> or </audit> tags)`

## Math Reasoning (AIME & Competition Math)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **AIME / Competition Math** | **`83.3%`** | 5 / 6 | Modular arithmetic, combinatorics, algebra & geometry proofs |

**Failed Scenarios:** `aime_05 (no integer answer found in response)`

## PhD Science Reasoning (GPQA Diamond)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **GPQA Diamond (Physics / Chem / Bio)** | **`41.7%`** | 5 / 12 | Google-proof PhD-level deduction & domain reasoning |

**Failed Scenarios:** `gpqa_01 (no choice (A/B/C/D) extracted), gpqa_02 (no choice (A/B/C/D) extracted), gpqa_03 (no choice (A/B/C/D) extracted), gpqa_04 (no choice (A/B/C/D) extracted), gpqa_07 (no choice (A/B/C/D) extracted), gpqa_10 (no choice (A/B/C/D) extracted), gpqa_12 (no choice (A/B/C/D) extracted)`

## Code Intelligence (HumanEval+ Data Structures)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **HumanEval+ Code & Data Structures** | **`66.7%`** | 4 / 6 | LRUCache, MinStack, Trie, interval merging with test execution |

**Failed Scenarios:** `he_03 (assertion failed: AssertionError), he_05 (assertion failed: AssertionError)`

## Advanced Physics & Math Reasoning (CritPt)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **CritPt Competition Physics** | **`62.5%`** | 5 / 8 | Phase transitions, relativistic Doppler, thermodynamics, harmonic oscillator |

**Failed Scenarios:** `critpt_05 (no integer answer found in response), critpt_06 (no integer answer found in response), critpt_07 (no integer answer found in response)`

## Frontier Multidisciplinary PhD Exam (Humanity's Last Exam)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **Humanity's Last Exam (HLE)** | **`80.0%`** | 8 / 10 | Game theory, algebraic topology, provability logic, black holes, genetics |

**Failed Scenarios:** `hle_01 (got 30, expected 35), hle_08 (no choice (A/B/C/D) extracted)`

## Stateful Banking Agent (T3-Banking / tau-bench)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **T3-Banking Agent** | **`100.0%`** | 8 / 8 | Multi-turn bank DB mutations, fee waivers, card freeze & dispute workflows |

**Failed Scenarios:** `none`

## White-Collar Economic Audits (GDPval-AA v2)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **GDPval-AA v2 Workflows** | **`16.7%`** | 1 / 6 | Balance sheet reconciliation, vendor SLA audit, SaaS metrics, payroll tax |

**Failed Scenarios:** `gdpval_01 (failed to recognize balanced balance sheet), gdpval_03 (invalid JSON: Expecting value: line 1 column 1 (c), gdpval_04 (invalid JSON: Expecting value: line 1 column 1 (c), gdpval_05 (invalid JSON: Expecting value: line 1 column 1 (c), gdpval_06 (invalid JSON: Expecting value: line 1 column 1 (c)`

## Hallucination Restraint & Adversarial Traps (AA-Omniscience)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **AA-Omniscience Traps** | **`80.0%`** | 8 / 10 | Counterfactual false premises, fictional entities, precise scientific recall |

**Failed Scenarios:** `omni_06 (missing expected facts: ['1.380649', '10^-23', 'e-23']), omni_09 (missing expected facts: ['0', 'zero', 'none'])`

## Scientific Python Computing (SciCode)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **SciCode Scientific Programming** | **`66.7%`** | 4 / 6 | Quantum purity, Lennard-Jones, RK4 integrator, diffusion & matrix math |

**Failed Scenarios:** `scicode_01 (assertion failed: TypeError: must be real number, not NoneType), scicode_06 (assertion failed: TypeError: 'NoneType' object is not subscript)`

## Interactive CLI & Terminal Agent (Terminal-Bench v4.0)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **Terminal-Bench CLI Agent** | **`50.0%`** | 3 / 6 | VFS log triage, nginx syntax repair, git merge conflict resolution, JSON migration |

**Failed Scenarios:** `term_01 (expected file '/tmp/failed_ips.txt' was not created in VFS), term_05 (file '/app/services/auth.env' missing expected string: 'API_KEY=${NEW_API_KEY}'), term_06 (file '/db/migrations/004_users.json' is not valid JSON: the JSON object must be str, bytes or bytearray, not dict)`

## Long-Context Reasoning & Retrieval (AA-LCR)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **AA-LCR Long Context** | **`100.0%`** | 4 / 4 | Multi-document timeline synthesis, incident root cause, procurement liability |

**Failed Scenarios:** `none`

## Machine-Readable Metrics

```
METRIC tokens_per_second=38.327
METRIC conc8_tps=38.327
METRIC conc4_tps=34.993
METRIC single_stream_tps=31.489
METRIC time_to_first_token_ms=51234.874
METRIC total_duration_seconds=2726.410
METRIC smart_composite_score=0.7006
METRIC aa_intelligence_index=0.6639
METRIC tool_call_accuracy=0.9655
METRIC ifeval_accuracy=0.6667
METRIC gsm8k_accuracy=0.8333
METRIC gpqa_accuracy=0.4167
METRIC humaneval_accuracy=0.6667
METRIC critpt_accuracy=0.6250
METRIC hle_accuracy=0.8000
METRIC banking_accuracy=1.0000
METRIC gdpval_accuracy=0.1667
METRIC omniscience_accuracy=0.8000
METRIC scicode_accuracy=0.6667
METRIC terminal_accuracy=0.5000
METRIC lcr_accuracy=1.0000
METRIC quality_per_time=32.3471
METRIC reasoning_ratio=0.0000
METRIC total_tokens=179226
```
