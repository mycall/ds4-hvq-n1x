# 1214 hVQ intelligence benchmarks on RTX Spark N1X

The default `ds41f` configuration uses **one pass with ExpertPager** for
flat hVQ. The full 854-case evaluation used the **opt-in step-60 LoopLoRA
adapter**. Only the 91 cases that twice reached the output limit were
replayed with the default configuration. These results cannot rank the
two configurations on the full suite.

## How much did a larger answer budget help?

With three passes over layers 24–35 and LoopCD 0.15, the model earned
full credit on 36 more problems when given a second attempt at twice
the output budget. Of the 129 retries, 91 reached the new limit and two
finished with incorrect answers.

| Task | Cases | 4,096 score | Hit 4,096 | Score after retries | Hit 8,192 |
|---|---:|---:|---:|---:|---:|
| MATH-500 | 500 | 92.00% | 29 | 93.80% | 19 |
| GPQA Diamond | 198 | 62.63% | 69 | 68.18% | 57 |
| LiveBench Reasoning | 150 | 78.92% | 31 | 89.58% | 15 |
| RULER variable tracking | 6 | 100% | 0 | 100% | 0 |
| **All cases** | **854** | **82.95%** | **129** | **87.16%** | **91** |

The retry column replaces each capped score with its new score and keeps
the other 725 original scores. The mean weights each case equally,
including partial credit on LiveBench. The two totals are 708.375 and
744.375 points out of 854. RULER covers two prompts each at 4K, 8K and
16K. It provides limited evidence about long-context retention.

## What happened without looping?

Single-pass hVQ solved **24 of the 91 previously capped cases (26.4%)**
at the same 8,192-token limit. Three more finished incorrectly. The
other 64 reached the limit, including 63 with no visible answer.

| Task | Replayed | Full credit | Incorrect finish | Hit 8,192 | Repetitive ending |
|---|---:|---:|---:|---:|---:|
| MATH-500 | 19 | 6 | 1 | 12 | 7 |
| GPQA Diamond | 57 | 12 | 2 | 43 | 19 |
| LiveBench Spatial | 10 | 4 | 0 | 6 | 2 |
| LiveBench Zebra Puzzle | 5 | 2 | 0 | 3 | 0 |
| **Total** | **91** | **24** | **3** | **64** | **28** |

All 28 repetitive endings occurred in capped reasoning. In each, at
least half the overlapping 16-unit windows in the final 512 units
were duplicates. A unit is a word, number or punctuation mark. Of those
28, 17 also had an exact cycle spanning at least 64 units. The other 36
capped replies met neither threshold. These [diagnostics](quality.md#investigate-capped-replies-at-the-same-budget)
detect repeated wording. They cannot establish whether the model kept
revisiting the same idea or why it ran out of tokens.

The original step-60 runs saved visible answers and token counts only.
A matched step-60 replay is needed for repetition comparisons. Even a
paired replay of these 91 cases cannot measure how often looping helps
on questions that single-pass hVQ misses. That requires an unfiltered
evaluation of both configurations.

## Reproduce the local results

Use the [Windows setup and pinned scorers](quality.md#quick-start-on-windows-arm64)
and a build listing `--replay-capped` and `--repetition`. The runs used
Windows ARM64, Baekpica 1214 hVQ, automatic DSpark, ExpertPager with six
layers, seed zero and greedy decoding. Reasoning used medium effort
except on RULER, which disabled it. No requests reported cached tokens.
The grader scores visible answers. Neither latency nor diagnostic flags
affect credit.

```powershell
$adapter = "$HOME\models\unpopulist\DS4.1-Flash-1214-LoopLoRA\v41-1214-step000060"
& $bench --suite all --prepare
.\ds4-n1x.ps1 start -Profile ds41f -LoopDir $adapter -LoopPasses 3 -LoopCD 0.15
& $bench --suite all --max-tokens 4096 --label step60 --out target/quality-4096
& $bench --suite all --max-tokens 8192 --retry-capped target/quality-4096 --label step60-retry --out target/retry-8192
.\ds4-n1x.ps1 stop -Profile ds41f

.\ds4-n1x.ps1 start -Profile ds41f
& $bench --suite all --max-tokens 8192 --replay-capped target/retry-8192 --repetition --label stock --out target/replay-stock
.\ds4-n1x.ps1 stop -Profile ds41f
```

A fresh run selects cases using its own finish reasons. To reproduce
the exact selection, keep the original result directories and verify
the plan hashes. Keep raw prompts, answers and grading references local.

| Artifact | SHA-256 |
|---|---|
| Server executable | `ea11196bbd02e25c3a286c5b6399ba7b1fc9e21ee7a31a2b874ed34d8f3a3306` |
| Full plan | `420e55cf72a8ec5ac4aa19ba4654cbaa4b93c7fcf306e316c5a2f8ec396e2937` |
| Retry plan | `8bd3fa7ce8f58cbe83692b2b7fd44b744b65845c083fd6c1360838b3ac6d996f` |
| Replay plan | `e87bdee93f6d29f0d38e2d1fb70d5deeb90315f778c87203849f27bb04423bb0` |

## Future comparisons with ISTA-DASLab

Use a separate protocol for cross-quantization comparisons. Start with
single-pass hVQ and ExpertPager. Keep the local greedy screen and its
selective retries separate from the published three-task average.

Follow the [GSQ-RCO evaluation guide](https://github.com/IST-DASLab/GSQ-RCO-eval)
for the harness and the [1214 model card](https://huggingface.co/ISTA-DASLab/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF#results)
for the checkpoint-specific settings. The guide uses a different example
model. For 1214 use reasoning effort 50, temperature 1.0 and top-p 1.0.
The guide allows 128,000 output tokens per completion and sets min-p to
zero for LightEval.

| Task | Protocol to reproduce |
|---|---|
| GPQA Diamond | LightEval, zero-shot, three independent samples per question, mean pass@1 |
| AIME 2025 | LightEval, zero-shot, average accuracy. The 1214 card reports 16 runs, while the guide shows 10 samples. Record which protocol was used. |
| LiveCodeBench v6 | Official runner, `v6` subset, three samples per problem, pass@1 |

Pin the evaluator versions, prompts, sampling settings and seeds. Verify
the server returns distinct samples and honors the requested budget.
Report per-task scores, uncertainty and truncations. Record the engine,
weight format and Engram precision for every configuration. DASLab used
vLLM for native weights and llama.cpp with BF16 Engram tables for its
quantized results. The distributed IQ4_NL Engram file changes that setup.
