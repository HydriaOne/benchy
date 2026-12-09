---
model: "Qwen3.8-Flash-Next"
device: "DGX-Spark"
engine: "TensorFold"
quant: "FP4"
endpoint: "http://192.168.1.5:8888"
thinking: "medium"
date: "2026-10-28T08:32:12.380718+00:00"
tokens_per_second: 150.675
conc8_tps: 150.675
conc4_tps: 137.396
single_stream_tps: 69.288
time_to_first_token_ms: 5653.984
total_duration_seconds: 934.089
smart_composite_score: 0.8985
aa_intelligence_index: 0.8796
tool_call_accuracy: 0.9310
ifeval_accuracy: 1.0000
gsm8k_accuracy: 0.8333
gpqa_accuracy: 1.0000
humaneval_accuracy: 1.0000
critpt_accuracy: 1.0000
hle_accuracy: 0.8000
banking_accuracy: 1.0000
gdpval_accuracy: 1.0000
omniscience_accuracy: 0.7000
scicode_accuracy: 1.0000
terminal_accuracy: 0.6667
lcr_accuracy: 0.7500
reasoning_ratio: 0.5219
quality_per_time: 70.2906
total_tokens: 184299
input_tokens: 74777
output_tokens: 109522
---

# Benchmark Report: Qwen3.8-Flash-Next on DGX-Spark

- **Date:** 2026-10-28 08:32:12 UTC
- **Device / GPU:** `DGX-Spark`
- **Serving Engine:** `TensorFold`
- **Quantization:** `FP4`
- **Endpoint:** `http://192.168.1.5:8888`
- **Model:** `Qwen3.8-Flash-Next`
- **Thinking Mode:** `medium`
- **Total Execution Time:** **`15m 34.1s`** (934.1s)
- **Concurrency Tiers:** `Single (1x)`, `4-Concurrent`, `8-Concurrent` (repeats: `3`)
- **Seed:** `42`
- **Composite Intelligence Score:** **`89.9%`**
- **Artificial Analysis Intelligence Index:** **`88.0%`**

> 🔁 **1 scenario(s) hit a reasoning loop on attempt 1** (`aime_05`) and were re-run with an answer-first directive; scores below use the retry.

## Throughput Performance

| Metric | Value | Details |
|---|---|---|
| **8-Concurrent Throughput** | **`150.68 tok/s`** | median of 3 reps (spread: 149.0–151.9 tok/s) |
| **4-Concurrent Throughput** | **`137.40 tok/s`** | median of 3 reps (spread: 137.3–137.6 tok/s) |
| **Single-Stream Throughput** | **`69.29 tok/s`** | 2246 tokens generated |
| **Mean TTFT (8-Concurrent)** | **`5654.0 ms`** | time to first token |
| **Total Execution Time** | **`15m 34.1s`** | total benchmark wall-clock time (934.1s) |
| **Reasoning Ratio** | **`0.522`** | 52.2% of generated tokens spent reasoning |
| **Quality / Time Efficiency** | **`70.3 pts`** | intelligence × time efficiency × token economy (0-100 scale) |

## Token Consumption

| Phase | Input (prompt) | Output (completion) | Reasoning | Total |
|---|---|---|---|---|
| Throughput single (1x) | 114 | 2,246 | 373 | 2,360 |
| Throughput 4x (3 reps) | 342 | 6,738 | 1,119 | 7,080 |
| Throughput 8x (3 reps) | 684 | 13,476 | 2,238 | 14,160 |
| Intelligence suites | 73,637 | 87,062 | 53,431 | 160,699 |
| **Total** | **74,777** | **109,522** | **57,161** | **184,299** |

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
| **IFEval Hard Constraints** | **`100.0%`** | 6 / 6 | Multi-constraint conjunctions, JSON ranges, negative constraints |

**Failed Scenarios:** `none`

## Math Reasoning (AIME & Competition Math)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **AIME / Competition Math** | **`83.3%`** | 5 / 6 | Modular arithmetic, combinatorics, algebra & geometry proofs |

**Failed Scenarios:** `aime_05 (got 156, expected 154)`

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
| **CritPt Competition Physics** | **`100.0%`** | 8 / 8 | Phase transitions, relativistic Doppler, thermodynamics, harmonic oscillator |

**Failed Scenarios:** `none`

## Frontier Multidisciplinary PhD Exam (Humanity's Last Exam)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **Humanity's Last Exam (HLE)** | **`80.0%`** | 8 / 10 | Game theory, algebraic topology, provability logic, black holes, genetics |

**Failed Scenarios:** `hle_01 (got 30, expected 35), hle_06 (got -88, expected -89)`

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
| **AA-Omniscience Traps** | **`70.0%`** | 7 / 10 | Counterfactual false premises, fictional entities, precise scientific recall |

**Failed Scenarios:** `omni_03 (missing expected facts: ['70', '173.05']), omni_06 (missing expected facts: ['1.380649', '10^-23', 'e-23']), omni_09 (missing expected facts: ['0', 'zero', 'none'])`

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
| **AA-LCR Long Context** | **`75.0%`** | 3 / 4 | Multi-document timeline synthesis, incident root cause, procurement liability |

**Failed Scenarios:** `lcr_04 (failed to extract needle 'Serum Phospho-Tau-217')`

## Machine-Readable Metrics

```
METRIC tokens_per_second=150.675
METRIC conc8_tps=150.675
METRIC conc4_tps=137.396
METRIC single_stream_tps=69.288
METRIC time_to_first_token_ms=5653.984
METRIC total_duration_seconds=934.089
METRIC smart_composite_score=0.8985
METRIC aa_intelligence_index=0.8796
METRIC tool_call_accuracy=0.9310
METRIC ifeval_accuracy=1.0000
METRIC gsm8k_accuracy=0.8333
METRIC gpqa_accuracy=1.0000
METRIC humaneval_accuracy=1.0000
METRIC critpt_accuracy=1.0000
METRIC hle_accuracy=0.8000
METRIC banking_accuracy=1.0000
METRIC gdpval_accuracy=1.0000
METRIC omniscience_accuracy=0.7000
METRIC scicode_accuracy=1.0000
METRIC terminal_accuracy=0.6667
METRIC lcr_accuracy=0.7500
METRIC quality_per_time=70.2906
METRIC reasoning_ratio=0.5219
METRIC total_tokens=184299
```
