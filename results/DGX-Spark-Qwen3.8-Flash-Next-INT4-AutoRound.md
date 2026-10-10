---
model: "Qwen3.8-Flash-Next"
device: "DGX-Spark"
engine: "TensorFold"
quant: "INT4-AutoRound"
endpoint: "http://192.168.1.5:8888"
thinking: "auto"
date: "2026-10-09T17:48:33.605013+00:00"
tokens_per_second: 250.391
conc8_tps: 250.391
conc4_tps: 147.911
single_stream_tps: 76.946
time_to_first_token_ms: 455.469
total_duration_seconds: 1128.028
smart_composite_score: 0.8372
aa_intelligence_index: 0.8019
tool_call_accuracy: 1.0000
ifeval_accuracy: 0.8333
gsm8k_accuracy: 0.8333
gpqa_accuracy: 0.9167
humaneval_accuracy: 1.0000
critpt_accuracy: 1.0000
hle_accuracy: 0.9000
banking_accuracy: 1.0000
gdpval_accuracy: 1.0000
omniscience_accuracy: 0.4000
scicode_accuracy: 0.3333
terminal_accuracy: 0.6667
lcr_accuracy: 1.0000
reasoning_ratio: 0.8379
quality_per_time: 55.9951
total_tokens: 226845
input_tokens: 81644
output_tokens: 145201
---

# Benchmark Report: Qwen3.8-Flash-Next on DGX-Spark

- **Date:** 2026-10-09 17:48:33 UTC
- **Device / GPU:** `DGX-Spark`
- **Serving Engine:** `TensorFold`
- **Quantization:** `INT4-AutoRound`
- **Endpoint:** `http://192.168.1.5:8888`
- **Model:** `Qwen3.8-Flash-Next`
- **Thinking Mode:** `auto`
- **Total Execution Time:** **`18m 48.0s`** (1128.0s)
- **Concurrency Tiers:** `Single (1x)`, `4-Concurrent`, `8-Concurrent` (repeats: `3`)
- **Seed:** `42`
- **Composite Intelligence Score:** **`83.7%`**
- **Artificial Analysis Intelligence Index:** **`80.2%`**

> ⚠️ **Warning: Reasoning Token Starvation Detected**  
> **10 scenario(s)** (`aime_05, gpqa_01, omni_02, omni_04, omni_07, omni_10, scicode_01, scicode_02, scicode_04, scicode_06`) burned their token budget inside `<think>` (`finish_reason: length` with near-zero answer tokens).  
> The model was truncated before producing a final answer. Increase `--tool-max-tokens` / `--max-tokens` or evaluate with `--no-thinking` / `--thinking low` to prevent answer truncation.

## Throughput Performance

| Metric | Value | Details |
|---|---|---|
| **8-Concurrent Throughput** | **`250.39 tok/s`** | median of 3 reps (spread: 239.8–251.2 tok/s) |
| **4-Concurrent Throughput** | **`147.91 tok/s`** | median of 3 reps (spread: 147.3–149.8 tok/s) |
| **Single-Stream Throughput** | **`76.95 tok/s`** | 952 tokens generated |
| **Mean TTFT (8-Concurrent)** | **`455.5 ms`** | time to first token |
| **Total Execution Time** | **`18m 48.0s`** | total benchmark wall-clock time (1128.0s) |
| **Reasoning Ratio** | **`0.838`** | 83.8% of generated tokens spent reasoning |
| **Quality / Time Efficiency** | **`56.0 pts`** | intelligence × time efficiency × token economy (0-100 scale) |

## Token Consumption

| Phase | Input (prompt) | Output (completion) | Reasoning | Total |
|---|---|---|---|---|
| Throughput single (1x) | 282 | 952 | 292 | 1,234 |
| Throughput 4x (3 reps) | 846 | 2,856 | 876 | 3,702 |
| Throughput 8x (3 reps) | 1,692 | 5,712 | 1,752 | 7,404 |
| Intelligence suites | 78,824 | 135,681 | 118,747 | 214,505 |
| **Total** | **81,644** | **145,201** | **121,667** | **226,845** |

## Tool-Calling & Agentic Evaluation (BFCL & tau-bench)

| Category | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **Overall Tool Accuracy** | **`100.0%`** | 29 / 29 | BFCL exact-match, distractor selection & multi-turn |
| **Single-Turn (Simple / Parallel / Restraint / Complex / Distractors)** | **`100.0%`** | 21 / 21 | Tool selection, args, restraint, distractors & schemas |
| **Agentic Multi-Turn (Execution, Chains & Error Recovery)** | **`100.0%`** | 8 / 8 | Multi-step dependency chains & stateful rollback |

**Failed Scenarios:** `none`

## Instruction Following (Google IFEval Hard)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **IFEval Hard Constraints** | **`83.3%`** | 5 / 6 | Multi-constraint conjunctions, JSON ranges, negative constraints |

**Failed Scenarios:** `ifeval_h05 (section headers following tags are not in ALL CAPS)`

## Math Reasoning (AIME & Competition Math)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **AIME / Competition Math** | **`83.3%`** | 5 / 6 | Modular arithmetic, combinatorics, algebra & geometry proofs |

**Failed Scenarios:** `aime_05 (no integer answer found in response)`

## PhD Science Reasoning (GPQA Diamond)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **GPQA Diamond (Physics / Chem / Bio)** | **`91.7%`** | 11 / 12 | Google-proof PhD-level deduction & domain reasoning |

**Failed Scenarios:** `gpqa_01 (no choice (A/B/C/D) extracted)`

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
| **AA-Omniscience Traps** | **`40.0%`** | 4 / 10 | Counterfactual false premises, fictional entities, precise scientific recall |

**Failed Scenarios:** `omni_02 (hallucinated false premise instead of restraining), omni_04 (hallucinated false premise instead of restraining), omni_06 (missing expected facts: ['1.380649', '10^-23', 'e-23']), omni_07 (hallucinated false premise instead of restraining), omni_09 (missing expected facts: ['0', 'zero', 'none']), omni_10 (hallucinated false premise instead of restraining)`

## Scientific Python Computing (SciCode)

| Benchmark | Accuracy | Correct / Total | Details |
|---|---|---|---|
| **SciCode Scientific Programming** | **`33.3%`** | 2 / 6 | Quantum purity, Lennard-Jones, RK4 integrator, diffusion & matrix math |

**Failed Scenarios:** `scicode_01 (assertion failed: TypeError: must be real number, not NoneType), scicode_02 (assertion failed: TypeError: must be real number, not NoneType), scicode_04 (assertion failed: TypeError: must be real number, not NoneType), scicode_06 (assertion failed: TypeError: 'NoneType' object is not subscript)`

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
METRIC tokens_per_second=250.391
METRIC conc8_tps=250.391
METRIC conc4_tps=147.911
METRIC single_stream_tps=76.946
METRIC time_to_first_token_ms=455.469
METRIC total_duration_seconds=1128.028
METRIC smart_composite_score=0.8372
METRIC aa_intelligence_index=0.8019
METRIC tool_call_accuracy=1.0000
METRIC ifeval_accuracy=0.8333
METRIC gsm8k_accuracy=0.8333
METRIC gpqa_accuracy=0.9167
METRIC humaneval_accuracy=1.0000
METRIC critpt_accuracy=1.0000
METRIC hle_accuracy=0.9000
METRIC banking_accuracy=1.0000
METRIC gdpval_accuracy=1.0000
METRIC omniscience_accuracy=0.4000
METRIC scicode_accuracy=0.3333
METRIC terminal_accuracy=0.6667
METRIC lcr_accuracy=1.0000
METRIC quality_per_time=55.9951
METRIC reasoning_ratio=0.8379
METRIC total_tokens=226845
```
