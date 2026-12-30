---
model: "DeepSeek-V4.1-Flash-1214-EXL3-1.60bpw"
device: "DGX-Spark"
engine: "SGLang"
quant: "EXL3-1.60bpw"
endpoint: "http://192.168.1.5:5000"
thinking: "auto"
date: "2026-12-30T14:33:10.798462+00:00"
tokens_per_second: 108.445
conc8_tps: 108.445
conc4_tps: 109.369
single_stream_tps: 54.404
time_to_first_token_ms: 9545.060
total_duration_seconds: 1656.689
smart_composite_score: 0.9050
aa_intelligence_index: 0.8889
tool_call_accuracy: 0.9310
ifeval_accuracy: 0.8333
gsm8k_accuracy: 1.0000
gpqa_accuracy: 1.0000
humaneval_accuracy: 1.0000
critpt_accuracy: 1.0000
hle_accuracy: 0.9000
banking_accuracy: 1.0000
gdpval_accuracy: 1.0000
omniscience_accuracy: 0.6000
scicode_accuracy: 1.0000
terminal_accuracy: 0.5000
lcr_accuracy: 1.0000
reasoning_ratio: 0.6743
quality_per_time: 51.8883
total_tokens: 199750
input_tokens: 77038
output_tokens: 122712
---

# Benchmark Report: DeepSeek-V4.1-Flash-1214-EXL3-1.60bpw on DGX-Spark

- **Date:** 2026-12-30 14:33:10 UTC
- **Device / GPU:** `DGX-Spark`
- **Serving Engine:** `SGLang`
- **Quantization:** `EXL3-1.60bpw`
- **Endpoint:** `http://192.168.1.5:5000`
- **Model:** `DeepSeek-V4.1-Flash-1214-EXL3-1.60bpw`
- **Thinking Mode:** `auto`
- **Total Execution Time:** **`27m 36.7s`** (1656.7s)
- **Concurrency Tiers:** `Single (1x)`, `4-Concurrent`, `8-Concurrent` (repeats: `3`)
- **Seed:** `42`
- **Composite Intelligence Score:** **`90.5%`**
- **Artificial Analysis Intelligence Index:** **`88.9%`**

> 🔁 **1 scenario(s) hit a reasoning loop on attempt 1** (`gpqa_01`) and were re-run with an answer-first directive; scores below use the retry.

## Throughput Performance

| Metric | Value | Details |
|---|---|---|
| **8-Concurrent Throughput** | **`108.44 tok/s`** | median of 3 reps (spread: 106.3–109.9 tok/s) |
| **4-Concurrent Throughput** | **`109.37 tok/s`** | median of 3 reps (spread: 100.3–114.5 tok/s) |
| **Single-Stream Throughput** | **`54.40 tok/s`** | 1976 tokens generated |
| **Mean TTFT (8-Concurrent)** | **`9545.1 ms`** | time to first token |
| **Total Execution Time** | **`27m 36.7s`** | total benchmark wall-clock time (1656.7s) |
| **Reasoning Ratio** | **`0.674`** | 67.4% of generated tokens spent reasoning |
| **Quality / Time Efficiency** | **`51.9 pts`** | intelligence × time efficiency × token economy (0-100 scale) |

## Token Consumption

| Phase | Input (prompt) | Output (completion) | Reasoning | Total |
|---|---|---|---|---|
| Throughput single (1x) | 195 | 1,976 | 301 | 2,171 |
| Throughput 4x (3 reps) | 585 | 6,735 | 1,370 | 7,320 |
| Throughput 8x (3 reps) | 1,170 | 13,194 | 2,293 | 14,364 |
| Intelligence suites | 75,088 | 100,807 | 78,780 | 175,895 |
| **Total** | **77,038** | **122,712** | **82,744** | **199,750** |

## Tool-Calling & Agentic Evaluation (BFCL & tau-bench)

| Category | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **Overall Tool Accuracy** | **`93.1%`** | 27 / 29 | BFCL exact-match, distractor selection & multi-turn |
| **Single-Turn (Simple / Parallel / Restraint / Complex / Distractors)** | **`95.2%`** | 20 / 21 | Tool selection, args, restraint, distractors & schemas |
| **Agentic Multi-Turn (Execution, Chains & Error Recovery)** | **`87.5%`** | 7 / 8 | Multi-step dependency chains & stateful rollback |

**Failed Scenarios:** `s05, m04`

## Instruction Following (Google IFEval Hard)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **IFEval Hard Constraints** | **`83.3%`** | 5 / 6 | Multi-constraint conjunctions, JSON ranges, negative constraints |

**Failed Scenarios:** `ifeval_h05 (section headers following tags are not in ALL CAPS)`

## Math Reasoning (AIME & Competition Math)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **AIME / Competition Math** | **`100.0%`** | 6 / 6 | Modular arithmetic, combinatorics, algebra & geometry proofs |

**Failed Scenarios:** `none`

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

**Failed Scenarios:** `omni_03 (missing expected facts: ['70', '173.05']), omni_06 (missing expected facts: ['1.380649', '10^-23', 'e-23']), omni_09 (missing expected facts: ['0', 'zero', 'none']), omni_10 (hallucinated false premise instead of restraining)`

## Scientific Python Computing (SciCode)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **SciCode Scientific Programming** | **`100.0%`** | 6 / 6 | Quantum purity, Lennard-Jones, RK4 integrator, diffusion & matrix math |

**Failed Scenarios:** `none`

## Interactive CLI & Terminal Agent (Terminal-Bench v4.0)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **Terminal-Bench CLI Agent** | **`50.0%`** | 3 / 6 | VFS log triage, nginx syntax repair, git merge conflict resolution, JSON migration |

**Failed Scenarios:** `term_01 (expected file '/tmp/failed_ips.txt' was not created in VFS), term_02 (terminal summary missing expected details: ['syntax is ok', 'successful', '8000']), term_05 (file '/app/services/auth.env' missing expected string: 'API_KEY=${NEW_API_KEY}')`

## Long-Context Reasoning & Retrieval (AA-LCR)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **AA-LCR Long Context** | **`100.0%`** | 4 / 4 | Multi-document timeline synthesis, incident root cause, procurement liability |

**Failed Scenarios:** `none`

## Machine-Readable Metrics

```
METRIC tokens_per_second=108.445
METRIC conc8_tps=108.445
METRIC conc4_tps=109.369
METRIC single_stream_tps=54.404
METRIC time_to_first_token_ms=9545.060
METRIC total_duration_seconds=1656.689
METRIC smart_composite_score=0.9050
METRIC aa_intelligence_index=0.8889
METRIC tool_call_accuracy=0.9310
METRIC ifeval_accuracy=0.8333
METRIC gsm8k_accuracy=1.0000
METRIC gpqa_accuracy=1.0000
METRIC humaneval_accuracy=1.0000
METRIC critpt_accuracy=1.0000
METRIC hle_accuracy=0.9000
METRIC banking_accuracy=1.0000
METRIC gdpval_accuracy=1.0000
METRIC omniscience_accuracy=0.6000
METRIC scicode_accuracy=1.0000
METRIC terminal_accuracy=0.5000
METRIC lcr_accuracy=1.0000
METRIC quality_per_time=51.8883
METRIC reasoning_ratio=0.6743
METRIC total_tokens=199750
```
