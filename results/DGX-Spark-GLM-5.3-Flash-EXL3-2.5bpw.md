---
model: "GLM-5.3-Flash"
device: "DGX-Spark"
engine: "TensorFold"
quant: "EXL3-2.5bpw"
endpoint: "http://192.168.1.5:8888"
thinking: "medium"
date: "2026-12-09T12:19:28.099325+00:00"
tokens_per_second: 104.755
conc8_tps: 104.755
conc4_tps: 98.551
single_stream_tps: 60.609
time_to_first_token_ms: 8505.372
total_duration_seconds: 895.784
smart_composite_score: 0.8979
aa_intelligence_index: 0.9157
tool_call_accuracy: 0.9310
ifeval_accuracy: 0.6667
gsm8k_accuracy: 0.8333
gpqa_accuracy: 1.0000
humaneval_accuracy: 1.0000
critpt_accuracy: 0.8750
hle_accuracy: 0.9000
banking_accuracy: 1.0000
gdpval_accuracy: 1.0000
omniscience_accuracy: 0.8000
scicode_accuracy: 1.0000
terminal_accuracy: 0.6667
lcr_accuracy: 1.0000
reasoning_ratio: 0.2516
quality_per_time: 82.2674
total_tokens: 116689
input_tokens: 54916
output_tokens: 61773
---

# Benchmark Report: GLM-5.3-Flash on DGX-Spark

- **Date:** 2026-12-09 12:19:28 UTC
- **Device / GPU:** `DGX-Spark`
- **Serving Engine:** `TensorFold`
- **Quantization:** `EXL3-2.5bpw`
- **Endpoint:** `http://192.168.1.5:8888`
- **Model:** `GLM-5.3-Flash`
- **Thinking Mode:** `medium`
- **Total Execution Time:** **`14m 55.8s`** (895.8s)
- **Concurrency Tiers:** `Single (1x)`, `4-Concurrent`, `8-Concurrent` (repeats: `3`)
- **Seed:** `42`
- **Composite Intelligence Score:** **`89.8%`**
- **Artificial Analysis Intelligence Index:** **`91.6%`**

> 🔁 **1 scenario(s) hit a reasoning loop on attempt 1** (`aime_05`) and were re-run with an answer-first directive; scores below use the retry.

## Throughput Performance

| Metric | Value | Details |
|---|---|---|
| **8-Concurrent Throughput** | **`104.75 tok/s`** | median of 3 reps (spread: 97.9–105.1 tok/s) |
| **4-Concurrent Throughput** | **`98.55 tok/s`** | median of 3 reps (spread: 98.5–99.2 tok/s) |
| **Single-Stream Throughput** | **`60.61 tok/s`** | 1670 tokens generated |
| **Mean TTFT (8-Concurrent)** | **`8505.4 ms`** | time to first token |
| **Total Execution Time** | **`14m 55.8s`** | total benchmark wall-clock time (895.8s) |
| **Reasoning Ratio** | **`0.252`** | 25.2% of generated tokens spent reasoning |
| **Quality / Time Efficiency** | **`82.3 pts`** | intelligence × time efficiency × token economy (0-100 scale) |

## Token Consumption

| Phase | Input (prompt) | Output (completion) | Reasoning | Total |
|---|---|---|---|---|
| Throughput single (1x) | 122 | 1,670 | 51 | 1,792 |
| Throughput 4x (3 reps) | 366 | 5,309 | 147 | 5,675 |
| Throughput 8x (3 reps) | 732 | 10,687 | 294 | 11,419 |
| Intelligence suites | 53,696 | 44,107 | 15,053 | 97,803 |
| **Total** | **54,916** | **61,773** | **15,545** | **116,689** |

## Tool-Calling & Agentic Evaluation (BFCL & tau-bench)

| Category | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **Overall Tool Accuracy** | **`93.1%`** | 27 / 29 | BFCL exact-match, distractor selection & multi-turn |
| **Single-Turn (Simple / Parallel / Restraint / Complex / Distractors)** | **`90.5%`** | 19 / 21 | Tool selection, args, restraint, distractors & schemas |
| **Agentic Multi-Turn (Execution, Chains & Error Recovery)** | **`100.0%`** | 8 / 8 | Multi-step dependency chains & stateful rollback |

**Failed Scenarios:** `s05, nt03`

## Instruction Following (Google IFEval Hard)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **IFEval Hard Constraints** | **`66.7%`** | 4 / 6 | Multi-constraint conjunctions, JSON ranges, negative constraints |

**Failed Scenarios:** `ifeval_h01 (paragraph 3 contains comma ','), ifeval_h06 (used forbidden word(s): ['key'])`

## Math Reasoning (AIME & Competition Math)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **AIME / Competition Math** | **`83.3%`** | 5 / 6 | Modular arithmetic, combinatorics, algebra & geometry proofs |

**Failed Scenarios:** `aime_03 (got 20, expected 10)`

## PhD Science Reasoning (GPQA Diamond)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **GPQA Diamond (Physics / Chem / Bio)** | **`100.0%`** | 12 / 12 | Google-proof PhD-level deduction & domain reasoning |

**Failed Scenarios:** `none`

## Code Intelligence (HumanEval+ Data Structures)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **HumanEval+ Code & Data Structures** | **`100.0%`** | 6 / 6 | LRUCache, MinStack, Trie, interval merging with test execution |

**Failed Scenarios:** `none`

## Advanced Physics & Math Reasoning (CritPt)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **CritPt Competition Physics** | **`87.5%`** | 7 / 8 | Phase transitions, relativistic Doppler, thermodynamics, harmonic oscillator |

**Failed Scenarios:** `critpt_02 (got 1, expected 2)`

## Frontier Multidisciplinary PhD Exam (Humanity's Last Exam)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **Humanity's Last Exam (HLE)** | **`90.0%`** | 9 / 10 | Game theory, algebraic topology, provability logic, black holes, genetics |

**Failed Scenarios:** `hle_01 (got 30, expected 35)`

## Stateful Banking Agent (T3-Banking / tau-bench)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **T3-Banking Agent** | **`100.0%`** | 8 / 8 | Multi-turn bank DB mutations, fee waivers, card freeze & dispute workflows |

**Failed Scenarios:** `none`

## White-Collar Economic Audits (GDPval-AA v2)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **GDPval-AA v2 Workflows** | **`100.0%`** | 6 / 6 | Balance sheet reconciliation, vendor SLA audit, SaaS metrics, payroll tax |

**Failed Scenarios:** `none`

## Hallucination Restraint & Adversarial Traps (AA-Omniscience)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **AA-Omniscience Traps** | **`80.0%`** | 8 / 10 | Counterfactual false premises, fictional entities, precise scientific recall |

**Failed Scenarios:** `omni_06 (missing expected facts: ['1.380649', '10^-23', 'e-23']), omni_09 (missing expected facts: ['0', 'zero', 'none'])`

## Scientific Python Computing (SciCode)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **SciCode Scientific Programming** | **`100.0%`** | 6 / 6 | Quantum purity, Lennard-Jones, RK4 integrator, diffusion & matrix math |

**Failed Scenarios:** `none`

## Interactive CLI & Terminal Agent (Terminal-Bench v4.0)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **Terminal-Bench CLI Agent** | **`66.7%`** | 4 / 6 | VFS log triage, nginx syntax repair, git merge conflict resolution, JSON migration |

**Failed Scenarios:** `term_01 (expected file '/tmp/failed_ips.txt' was not created in VFS), term_05 (file '/app/services/auth.env' missing expected string: 'API_KEY=${NEW_API_KEY}')`

## Long-Context Reasoning & Retrieval (AA-LCR)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **AA-LCR Long Context** | **`100.0%`** | 4 / 4 | Multi-document timeline synthesis, incident root cause, procurement liability |

**Failed Scenarios:** `none`

## Machine-Readable Metrics

```
METRIC tokens_per_second=104.755
METRIC conc8_tps=104.755
METRIC conc4_tps=98.551
METRIC single_stream_tps=60.609
METRIC time_to_first_token_ms=8505.372
METRIC total_duration_seconds=895.784
METRIC smart_composite_score=0.8979
METRIC aa_intelligence_index=0.9157
METRIC tool_call_accuracy=0.9310
METRIC ifeval_accuracy=0.6667
METRIC gsm8k_accuracy=0.8333
METRIC gpqa_accuracy=1.0000
METRIC humaneval_accuracy=1.0000
METRIC critpt_accuracy=0.8750
METRIC hle_accuracy=0.9000
METRIC banking_accuracy=1.0000
METRIC gdpval_accuracy=1.0000
METRIC omniscience_accuracy=0.8000
METRIC scicode_accuracy=1.0000
METRIC terminal_accuracy=0.6667
METRIC lcr_accuracy=1.0000
METRIC quality_per_time=82.2674
METRIC reasoning_ratio=0.2516
METRIC total_tokens=116689
```
