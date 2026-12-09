---
model: "Qwen3.8-Flash-Next"
device: "DGX-Spark"
engine: "TensorFold"
quant: "NVFP4"
endpoint: "http://192.168.1.5:8888"
thinking: "medium"
date: "2026-10-30T12:13:36.135351+00:00"
tokens_per_second: 154.673
conc8_tps: 154.673
conc4_tps: 140.908
single_stream_tps: 71.019
time_to_first_token_ms: 5069.275
total_duration_seconds: 806.298
smart_composite_score: 0.8947
aa_intelligence_index: 0.8741
tool_call_accuracy: 0.9310
ifeval_accuracy: 1.0000
gsm8k_accuracy: 0.8333
gpqa_accuracy: 1.0000
humaneval_accuracy: 1.0000
critpt_accuracy: 1.0000
hle_accuracy: 0.8000
banking_accuracy: 1.0000
gdpval_accuracy: 1.0000
omniscience_accuracy: 0.4000
scicode_accuracy: 1.0000
terminal_accuracy: 0.6667
lcr_accuracy: 1.0000
reasoning_ratio: 0.5503
quality_per_time: 76.7078
total_tokens: 173511
input_tokens: 70127
output_tokens: 103384
---

# Benchmark Report: Qwen3.8-Flash-Next on DGX-Spark

- **Date:** 2026-10-30 12:13:36 UTC
- **Device / GPU:** `DGX-Spark`
- **Serving Engine:** `TensorFold`
- **Quantization:** `NVFP4`
- **Endpoint:** `http://192.168.1.5:8888`
- **Model:** `Qwen3.8-Flash-Next`
- **Thinking Mode:** `medium`
- **Total Execution Time:** **`13m 26.3s`** (806.3s)
- **Concurrency Tiers:** `Single (1x)`, `4-Concurrent`, `8-Concurrent` (repeats: `3`)
- **Seed:** `42`
- **Composite Intelligence Score:** **`89.5%`**
- **Artificial Analysis Intelligence Index:** **`87.4%`**

> ⚠️ **Warning: Reasoning Token Starvation Detected**  
> **1 scenario(s)** (`hle_10`) burned their token budget inside `<think>` (`finish_reason: length` with near-zero answer tokens).  
> The model looped instead of answering; this is not a budget shortfall — the loop does not terminate when the budget grows (verified: still 100% reasoning at 16k tokens).  
> Re-run with `--retry-starved` (one answer-first retry per starved scenario), or lower `--thinking`.

> 🔁 **1 scenario(s) hit a reasoning loop on attempt 1** (`hle_10`) and were re-run with an answer-first directive; scores below use the retry.

## Throughput Performance

| Metric | Value | Details |
|---|---|---|
| **8-Concurrent Throughput** | **`154.67 tok/s`** | median of 3 reps (spread: 154.4–163.5 tok/s) |
| **4-Concurrent Throughput** | **`140.91 tok/s`** | median of 3 reps (spread: 140.6–140.9 tok/s) |
| **Single-Stream Throughput** | **`71.02 tok/s`** | 2060 tokens generated |
| **Mean TTFT (8-Concurrent)** | **`5069.3 ms`** | time to first token |
| **Total Execution Time** | **`13m 26.3s`** | total benchmark wall-clock time (806.3s) |
| **Reasoning Ratio** | **`0.550`** | 55.0% of generated tokens spent reasoning |
| **Quality / Time Efficiency** | **`76.7 pts`** | intelligence × time efficiency × token economy (0-100 scale) |

## Token Consumption

| Phase | Input (prompt) | Output (completion) | Reasoning | Total |
|---|---|---|---|---|
| Throughput single (1x) | 114 | 2,060 | 259 | 2,174 |
| Throughput 4x (3 reps) | 342 | 6,180 | 777 | 6,522 |
| Throughput 8x (3 reps) | 684 | 12,360 | 1,554 | 13,044 |
| Intelligence suites | 68,987 | 82,784 | 54,303 | 151,771 |
| **Total** | **70,127** | **103,384** | **56,893** | **173,511** |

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
| **Humanity's Last Exam (HLE)** | **`80.0%`** | 8 / 10 | Game theory, algebraic topology, provability logic, black holes, genetics |

**Failed Scenarios:** `hle_01 (got 30, expected 35), hle_10 (no integer answer found in response)`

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
| **AA-Omniscience Traps** | **`40.0%`** | 4 / 10 | Counterfactual false premises, fictional entities, precise scientific recall |

**Failed Scenarios:** `omni_02 (hallucinated false premise instead of restraining), omni_03 (missing expected facts: ['70', '173.05']), omni_06 (missing expected facts: ['1.380649', '10^-23', 'e-23']), omni_07 (hallucinated false premise instead of restraining), omni_09 (missing expected facts: ['0', 'zero', 'none']), omni_10 (hallucinated false premise instead of restraining)`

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
METRIC tokens_per_second=154.673
METRIC conc8_tps=154.673
METRIC conc4_tps=140.908
METRIC single_stream_tps=71.019
METRIC time_to_first_token_ms=5069.275
METRIC total_duration_seconds=806.298
METRIC smart_composite_score=0.8947
METRIC aa_intelligence_index=0.8741
METRIC tool_call_accuracy=0.9310
METRIC ifeval_accuracy=1.0000
METRIC gsm8k_accuracy=0.8333
METRIC gpqa_accuracy=1.0000
METRIC humaneval_accuracy=1.0000
METRIC critpt_accuracy=1.0000
METRIC hle_accuracy=0.8000
METRIC banking_accuracy=1.0000
METRIC gdpval_accuracy=1.0000
METRIC omniscience_accuracy=0.4000
METRIC scicode_accuracy=1.0000
METRIC terminal_accuracy=0.6667
METRIC lcr_accuracy=1.0000
METRIC quality_per_time=76.7078
METRIC reasoning_ratio=0.5503
METRIC total_tokens=173511
```
