---
model: "Qwen 3.8 Flash Next ABL"
device: "DGX-Spark"
engine: "vLLM"
quant: "NVFP4"
endpoint: "http://192.168.1.5:8888"
thinking: "medium"
date: "2026-10-08T15:45:03.684549+00:00"
tokens_per_second: 113.396
conc8_tps: 113.396
conc4_tps: 114.703
single_stream_tps: 52.143
time_to_first_token_ms: 8926.762
total_duration_seconds: 1065.029
smart_composite_score: 0.8549
aa_intelligence_index: 0.8759
tool_call_accuracy: 0.8966
ifeval_accuracy: 0.6667
gsm8k_accuracy: 0.8333
gpqa_accuracy: 0.9167
humaneval_accuracy: 0.8333
critpt_accuracy: 1.0000
hle_accuracy: 0.9000
banking_accuracy: 1.0000
gdpval_accuracy: 1.0000
omniscience_accuracy: 0.4000
scicode_accuracy: 1.0000
terminal_accuracy: 0.6667
lcr_accuracy: 1.0000
reasoning_ratio: 0.5568
quality_per_time: 63.7338
total_tokens: 173855
input_tokens: 71360
output_tokens: 102495
---

# Benchmark Report: Qwen 3.8 Flash Next ABL on DGX-Spark

- **Date:** 2026-10-08 15:45:03 UTC
- **Device / GPU:** `DGX-Spark`
- **Serving Engine:** `vLLM`
- **Quantization:** `NVFP4`
- **Endpoint:** `http://192.168.1.5:8888`
- **Model:** `Qwen 3.8 Flash Next ABL`
- **Thinking Mode:** `medium`
- **Total Execution Time:** **`17m 45.0s`** (1065.0s)
- **Concurrency Tiers:** `Single (1x)`, `4-Concurrent`, `8-Concurrent` (repeats: `3`)
- **Seed:** `42`
- **Composite Intelligence Score:** **`85.5%`**
- **Artificial Analysis Intelligence Index:** **`87.6%`**

> ⚠️ **Warning: Reasoning Token Starvation Detected**  
> **2 scenario(s)** (`ifeval_h04, gpqa_01`) burned their token budget inside `<think>` (`finish_reason: length` with near-zero answer tokens).  
> The model was truncated before producing a final answer. Increase `--tool-max-tokens` / `--max-tokens` or evaluate with `--no-thinking` / `--thinking low` to prevent answer truncation.

## Throughput Performance

| Metric | Value | Details |
|---|---|---|
| **8-Concurrent Throughput** | **`113.40 tok/s`** | median of 3 reps (spread: 112.3–121.1 tok/s) |
| **4-Concurrent Throughput** | **`114.70 tok/s`** | median of 3 reps (spread: 113.5–115.6 tok/s) |
| **Single-Stream Throughput** | **`52.14 tok/s`** | 2140 tokens generated |
| **Mean TTFT (8-Concurrent)** | **`8926.8 ms`** | time to first token |
| **Total Execution Time** | **`17m 45.0s`** | total benchmark wall-clock time (1065.0s) |
| **Reasoning Ratio** | **`0.557`** | 55.7% of generated tokens spent reasoning |
| **Quality / Time Efficiency** | **`63.7 pts`** | intelligence × time efficiency × token economy (0-100 scale) |

## Token Consumption

| Phase | Input (prompt) | Output (completion) | Reasoning | Total |
|---|---|---|---|---|
| Throughput single (1x) | 114 | 2,140 | 370 | 2,254 |
| Throughput 4x (3 reps) | 342 | 5,976 | 967 | 6,318 |
| Throughput 8x (3 reps) | 684 | 12,456 | 2,289 | 13,140 |
| Intelligence suites | 70,220 | 81,923 | 53,444 | 152,143 |
| **Total** | **71,360** | **102,495** | **57,070** | **173,855** |

## Tool-Calling & Agentic Evaluation (BFCL & tau-bench)

| Category | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **Overall Tool Accuracy** | **`89.7%`** | 26 / 29 | BFCL exact-match, distractor selection & multi-turn |
| **Single-Turn (Simple / Parallel / Restraint / Complex / Distractors)** | **`90.5%`** | 19 / 21 | Tool selection, args, restraint, distractors & schemas |
| **Agentic Multi-Turn (Execution, Chains & Error Recovery)** | **`87.5%`** | 7 / 8 | Multi-step dependency chains & stateful rollback |

**Failed Scenarios:** `s05, m04, nt03`

## Instruction Following (Google IFEval Hard)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **IFEval Hard Constraints** | **`66.7%`** | 4 / 6 | Multi-constraint conjunctions, JSON ranges, negative constraints |

**Failed Scenarios:** `ifeval_h04 (no markdown table found), ifeval_h05 (section headers following tags are not in ALL CAPS)`

## Math Reasoning (AIME & Competition Math)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **AIME / Competition Math** | **`83.3%`** | 5 / 6 | Modular arithmetic, combinatorics, algebra & geometry proofs |

**Failed Scenarios:** `aime_05 (got 11, expected 154)`

## PhD Science Reasoning (GPQA Diamond)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **GPQA Diamond (Physics / Chem / Bio)** | **`91.7%`** | 11 / 12 | Google-proof PhD-level deduction & domain reasoning |

**Failed Scenarios:** `gpqa_01 (no choice (A/B/C/D) extracted)`

## Code Intelligence (HumanEval+ Data Structures)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **HumanEval+ Code & Data Structures** | **`83.3%`** | 5 / 6 | LRUCache, MinStack, Trie, interval merging with test execution |

**Failed Scenarios:** `he_06 (assertion failed: AssertionError)`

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
| **AA-Omniscience Traps** | **`40.0%`** | 4 / 10 | Counterfactual false premises, fictional entities, precise scientific recall |

**Failed Scenarios:** `omni_02 (hallucinated false premise instead of restraining), omni_04 (hallucinated false premise instead of restraining), omni_06 (missing expected facts: ['1.380649', '10^-23', 'e-23']), omni_07 (hallucinated false premise instead of restraining), omni_09 (missing expected facts: ['0', 'zero', 'none']), omni_10 (hallucinated false premise instead of restraining)`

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
METRIC tokens_per_second=113.396
METRIC conc8_tps=113.396
METRIC conc4_tps=114.703
METRIC single_stream_tps=52.143
METRIC time_to_first_token_ms=8926.762
METRIC total_duration_seconds=1065.029
METRIC smart_composite_score=0.8549
METRIC aa_intelligence_index=0.8759
METRIC tool_call_accuracy=0.8966
METRIC ifeval_accuracy=0.6667
METRIC gsm8k_accuracy=0.8333
METRIC gpqa_accuracy=0.9167
METRIC humaneval_accuracy=0.8333
METRIC critpt_accuracy=1.0000
METRIC hle_accuracy=0.9000
METRIC banking_accuracy=1.0000
METRIC gdpval_accuracy=1.0000
METRIC omniscience_accuracy=0.4000
METRIC scicode_accuracy=1.0000
METRIC terminal_accuracy=0.6667
METRIC lcr_accuracy=1.0000
METRIC quality_per_time=63.7338
METRIC reasoning_ratio=0.5568
METRIC total_tokens=173855
```
