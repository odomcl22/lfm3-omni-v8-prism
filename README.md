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
