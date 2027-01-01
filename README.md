---
license: other
license_name: lfm1.0
license_link: LICENSE
base_model: LiquidAI/LFM3-Omni-2B
tags: [gguf, lfm3]
---
# LFM3 Omni 2B V8 Prism

Christian Odom’s independent derivative of [LiquidAI/LFM3-Omni-2B](https://huggingface.co/LiquidAI/LFM3-Omni-2B). Modified weights, compact Q8_0 packaging and embedded chat template. V8 identifies cumulative round 08. The release adds attribution and a display name to the GGUF metadata.

[Download the GGUF](https://github.com/odomcl22/lfm3-omni-v8-prism/releases/tag/v8.0) and keep the [LFM Open License v1.0](LICENSE) with the model. See section 5 for commercial use limits.

Open the file in an LFM3-compatible GGUF runtime. Use the embedded template, temperature zero, thinking off and at least 2,048 tokens of context. The host provides tools and executes calls. Media input requires a compatible separate projector.

On 895 local development requests, round 08 scored 549 correct versus 540 for round 07. Both scored 68/122 on the new subset. These figures describe local testing and include previously used questions.

Source GGUF SHA-256 `be7873c0dcac213c90f423c4754fdd79f8711fd494258b29b8bdf7df4d6a9a29`. See SHA256SUMS for the distributed file.

## From V1 to V9

These retrospective names follow the numbered research rounds. Some rounds tested ideas on the same weights. Earlier standalone builds are retired from this distribution. We retained recovery data, including a verified way to reconstruct V7 from V8.

| Version | Experiment and result | Decision |
|---|---|---|
| V1 Origin | The prototype tied the reference at 11/27 on development and fell from 8/14 to 7/14 on held-out problems. | Kept the reference |
| V2 Trace | Letting the same model show its calculations raised numerical accuracy from 4/24 to 17/24. | Prompt experiment only |
| V3 Vector | A weight edit raised worked answers from 17/24 to 18/24 but tied 10/36 on fresh math and lost three earlier successes elsewhere. | Rejected |
| V4 Tempo | At 160 tokens math rose from 27/60 to 32/60. At 512 tokens both scored 42/60. | Adopted for efficiency |
| V5 Arc | Math at 512 tokens rose from 42/60 to 48/60. | Adopted |
| V6 Form | Strict instruction following rose from 9/18 to 12/18. | Adopted |
| V7 Focus | Strict instructions rose again to 14/18. | Superseded by Prism |
| V8 Prism | Edits to nine shared embedding rows lifted strict instructions to 15/18 and 512-token math from 74/96 to 76/96 on the expanded set. | This download |
| V9 Spectrum | A subsequent training and recovery project produced a 234/440 MLX checkpoint. | Separate experimental build |

We used targeted weight changes to improve math, instruction following and reasoning. Some development questions guided selection. The suites and token limits changed over time, so compare scores within each row. Rounds 09–12 explored additional changes, including attention and reasoning across layers. None earned promotion over Prism. The V9 name refers to the subsequent trained model.

## V9 Spectrum training record

We reconstructed a frozen MLX text base from Prism and ran five cumulative rounds of supervised LoRA fine-tuning with Soup. Each phase continued from the previous adapter. The data included 50,000 pairs of related problems across 152 families in ten domains, including deduction, math, general reasoning, coding and tool use. Training targeted assistant replies.

| Phase | New examples | Optimizer updates |
|---|---:|---:|
| 1 | 3,000 | 750 |
| 2 | 7,000 | 1,750 |
| 3 | 15,000 | 3,750 |
| 4 | 25,000 | 6,250 |
| 5 | 50,000 | 12,500 |
| Total | 100,000 | 25,000 |

The main cycle ran for about 50 hours across the five jobs. Separate recovery experiments followed. On a matched 440-question development panel, the MLX base scored 213 and the full Phase 5 adapter scored 168. Selective recovery reached 230. Further experiments reached 232, then 234 through combining adapter directions from different checkpoints. The final four-point gain included 14 wins and 10 losses. The highest-scoring checkpoint got 43/50 tool decisions and 24/60 short answers. None of the 13 consolidation candidates preserved every subject score. The 245/440 target remains open.

The V9 Q8_0 export received five smoke checks on a Mac and was installed for phone testing. Its full GGUF benchmark is pending. The V8 download predates this training cycle.

## Prism performance against the first standalone GGUF

On the same 253 local development requests, the first standalone GGUF scored 111/253 (43.87%), the first compact build scored 134/253 and Prism scored 162/253 (64.03%). That is 51 additional correct responses, **20.16 percentage points** or **45.95% relative improvement** from the standalone baseline. The starting GGUF already included an earlier tool-token edit. We lack an untouched LiquidAI baseline for this comparison.

| Selected measure | First standalone | V8 Prism |
|---|---:|---:|
| Tool decisions and arguments | 39/50 | 50/50 |
| Python repairs passing every check | 8/16 | 13/16 |
| Individual Python checks | 94/120 | 111/120 |
| Exact arithmetic with template assistance | 0/13 | 13/13 |
| Strict instructions | 4/18 | 15/18 |

The first compact build removed a redundant output projection, adjusted quantized token weights and revised the embedded chat template. Later rounds tested targeted changes under fixed generation limits, replayed earlier successes and checked fresh problems. The strict instruction series began at 9/18 after earlier changes. The table uses the earlier standalone reference. Python checks overlap with repairs. The model and its template were developed using these requests. On the 122 new requests shared by Focus and Prism, both scored 68. The measured gain applies to this local panel.

**In development — V9 Spectrum.** The next goal is to retain coding, reasoning and tool performance together on new tasks. The five-phase training results above use a different evaluation set.
