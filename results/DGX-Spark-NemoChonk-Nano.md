---
model: "NemoChonk-Nano"
device: "DGX-Spark"
engine: "NemoChonk-Engine"
quant: "MXFP8"
endpoint: "http://192.168.1.5:8888"
thinking: "medium"
date: "2026-12-30T18:42:39.035570+00:00"
tokens_per_second: 290.847
conc8_tps: 290.847
conc4_tps: 201.786
single_stream_tps: 91.133
time_to_first_token_ms: 248.088
total_duration_seconds: 633.126
smart_composite_score: 0.8756
aa_intelligence_index: 0.8611
tool_call_accuracy: 0.9655
ifeval_accuracy: 0.8333
gsm8k_accuracy: 0.8333
gpqa_accuracy: 1.0000
humaneval_accuracy: 1.0000
critpt_accuracy: 1.0000
hle_accuracy: 0.9000
banking_accuracy: 1.0000
gdpval_accuracy: 1.0000
omniscience_accuracy: 0.6000
scicode_accuracy: 0.8333
terminal_accuracy: 0.6667
lcr_accuracy: 0.7500
reasoning_ratio: 0.7927
quality_per_time: 89.8148
total_tokens: 142779
input_tokens: 49326
output_tokens: 93453
---

# Benchmark Report: NemoChonk-Nano on DGX-Spark

- **Date:** 2026-12-30 18:42:39 UTC
- **Device / GPU:** `DGX-Spark`
- **Serving Engine:** `NemoChonk-Engine`
- **Quantization:** `MXFP8`
- **Endpoint:** `http://192.168.1.5:8888`
- **Model:** `NemoChonk-Nano`
- **Thinking Mode:** `medium`
- **Total Execution Time:** **`10m 33.1s`** (633.1s)
- **Concurrency Tiers:** `Single (1x)`, `4-Concurrent`, `8-Concurrent` (repeats: `3`)
- **Seed:** `42`
- **Composite Intelligence Score:** **`87.6%`**
- **Artificial Analysis Intelligence Index:** **`86.1%`**

> 🔁 **1 scenario(s) hit a reasoning loop on attempt 1** (`gpqa_01`) and were re-run with an answer-first directive; scores below use the retry.

## Throughput Performance

| Metric | Value | Details |
|---|---|---|
| **8-Concurrent Throughput** | **`290.85 tok/s`** | median of 3 reps (spread: 262.5–296.6 tok/s) |
| **4-Concurrent Throughput** | **`201.79 tok/s`** | median of 3 reps (spread: 173.3–214.3 tok/s) |
| **Single-Stream Throughput** | **`91.13 tok/s`** | 2267 tokens generated |
| **Mean TTFT (8-Concurrent)** | **`248.1 ms`** | time to first token |
| **Total Execution Time** | **`10m 33.1s`** | total benchmark wall-clock time (633.1s) |
| **Reasoning Ratio** | **`0.793`** | 79.3% of generated tokens spent reasoning |
| **Quality / Time Efficiency** | **`89.8 pts`** | intelligence × time efficiency × token economy (0-100 scale) |

## Token Consumption

| Phase | Input (prompt) | Output (completion) | Reasoning | Total |
|---|---|---|---|---|
| Throughput single (1x) | 136 | 2,267 | 1,636 | 2,403 |
| Throughput 4x (3 reps) | 408 | 6,645 | 4,575 | 7,053 |
| Throughput 8x (3 reps) | 816 | 12,376 | 8,303 | 13,192 |
| Intelligence suites | 47,966 | 72,165 | 59,570 | 120,131 |
| **Total** | **49,326** | **93,453** | **74,084** | **142,779** |

## Tool-Calling & Agentic Evaluation (BFCL & tau-bench)

| Category | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **Overall Tool Accuracy** | **`96.6%`** | 28 / 29 | BFCL exact-match, distractor selection & multi-turn |
| **Single-Turn (Simple / Parallel / Restraint / Complex / Distractors)** | **`100.0%`** | 21 / 21 | Tool selection, args, restraint, distractors & schemas |
| **Agentic Multi-Turn (Execution, Chains & Error Recovery)** | **`87.5%`** | 7 / 8 | Multi-step dependency chains & stateful rollback |

**Failed Scenarios:** `m04`

## Instruction Following (Google IFEval Hard)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **IFEval Hard Constraints** | **`83.3%`** | 5 / 6 | Multi-constraint conjunctions, JSON ranges, negative constraints |

**Failed Scenarios:** `ifeval_h05 (section headers following tags are not in ALL CAPS)`

## Math Reasoning (AIME & Competition Math)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **AIME / Competition Math** | **`83.3%`** | 5 / 6 | Modular arithmetic, combinatorics, algebra & geometry proofs |

**Failed Scenarios:** `aime_05 (got 11, expected 154)`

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
| **AA-Omniscience Traps** | **`60.0%`** | 6 / 10 | Counterfactual false premises, fictional entities, precise scientific recall |

**Failed Scenarios:** `omni_03 (missing expected facts: ['70', '173.05']), omni_06 (missing expected facts: ['1.380649', '10^-23', 'e-23']), omni_07 (hallucinated false premise instead of restraining), omni_09 (missing expected facts: ['0', 'zero', 'none'])`

## Scientific Python Computing (SciCode)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **SciCode Scientific Programming** | **`83.3%`** | 5 / 6 | Quantum purity, Lennard-Jones, RK4 integrator, diffusion & matrix math |

**Failed Scenarios:** `scicode_01 (assertion failed: ModuleNotFoundError: No module named 'numpy')`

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
METRIC tokens_per_second=290.847
METRIC conc8_tps=290.847
METRIC conc4_tps=201.786
METRIC single_stream_tps=91.133
METRIC time_to_first_token_ms=248.088
METRIC total_duration_seconds=633.126
METRIC smart_composite_score=0.8756
METRIC aa_intelligence_index=0.8611
METRIC tool_call_accuracy=0.9655
METRIC ifeval_accuracy=0.8333
METRIC gsm8k_accuracy=0.8333
METRIC gpqa_accuracy=1.0000
METRIC humaneval_accuracy=1.0000
METRIC critpt_accuracy=1.0000
METRIC hle_accuracy=0.9000
METRIC banking_accuracy=1.0000
METRIC gdpval_accuracy=1.0000
METRIC omniscience_accuracy=0.6000
METRIC scicode_accuracy=0.8333
METRIC terminal_accuracy=0.6667
METRIC lcr_accuracy=0.7500
METRIC quality_per_time=89.8148
METRIC reasoning_ratio=0.7927
METRIC total_tokens=142779
```
