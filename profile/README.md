# Kith Precision Services

**Open weights. Open source. Yours to keep.**

We build toward intelligence that works beside people and lifts them, in the open. We post-train and custom-mix
open models, and build the inference and interfaces around them.

## New, open weights: Tetractys Nano

Our decision model. She reads text, images, audio, video and PDFs, and answers with calibrated probabilities in one
forward pass.

| 85.75% | +6.9 | 5 | 3.89 GB |
|:---:|:---:|:---:|:---:|
| DecideBench v1 accuracy | points of accuracy over stock, DecideBench v2 | modalities, one pass | GPU memory on Apple Silicon |

Built on Google's Gemma 4 E2B (not made or endorsed by Google), Apache-2.0 like her base. Both benchmarks are public,
run on the shipped weights in Annul; stock Gemma 4 E2B scored 56.44% on DecideBench v2 to her 63.33%, our own run. She
runs on [Annul](https://github.com/Kith-Precision-Services/annul) in C++ and
[Kith Incubator](https://github.com/Kith-Precision-Services/kith-incubator) in Rust.

[Try her free on OnPremModels](https://onpremmodels.com/models/tetractys-nano) · [Weights on Hugging Face](https://huggingface.co/nbKPS/Tetractys-Nano)

## The models

We train and tune open models and build the engine that runs them.

| Model | Measured | What it is |
|---|---|---|
| [gpt-oss-120b Loomed](https://huggingface.co/nbKPS/gpt-oss-120b-Loomed-GGUF) · [OnPremModels](https://onpremmodels.com/models/gpt-oss-120b-loomed-gguf) | **896/904**, our internal suite, before the last merge | OpenAI's gpt-oss-120b with a gated loop that thinks a little longer. |
| [gpt-oss-20b Loomed](https://huggingface.co/nbKPS/gpt-oss-20b-Loomed-GGUF) · [OnPremModels](https://onpremmodels.com/models/gpt-oss-20b-loomed-gguf) | **85.4%** IFEval prompt-strict, capped; stock 76.0% | The same loop at small size; on IFEval, about half of stock's output tokens. |
| [Inkling 2 Small Lean](https://huggingface.co/nbKPS/Inkling-2-Small-Lean-GGUF) · [OnPremModels](https://onpremmodels.com/models/inkling-2-small-inkwell) | **902/904**, our internal suite | Inkwell: 594B trimmed to 326.8B, for 128 GB machines. |
| Inkling 2 Mini Lean ([GGUF](https://huggingface.co/nbKPS/Inkling-2-Mini-Lean-GGUF), [MLX](https://huggingface.co/nbKPS/Inkling-2-Mini-Lean-MLX)) · [OnPremModels](https://onpremmodels.com/models/inkling-2-mini-lean-gguf) | **24 GB**: one GPU or Mac runs her whole | Every expert kept, small enough for one card. |
| [Vellum v3](https://huggingface.co/nbKPS/Vellum-v3-GGUF) | **898/904**, our internal suite | Inkling 2 Mini, post-trained in Kith Incubator. |
| [Inkling-Small REAP192](https://huggingface.co/nbKPS/Inkling-Small-REAP192-Refit-BF16) · [OnPremModels](https://onpremmodels.com/models/inkling-small-reap192-refit-bf16) | **192** of 256 experts a layer | Cut with REAP and refit: weights to build from. |

## The engines beneath them

Open source, like the weights.

- **[Annul](https://github.com/Kith-Precision-Services/annul)**, our inference engine, in C++. Runs our models on AMD,
  NVIDIA and Apple machines, Tetractys Nano among them.
  [Annul Cerebras](https://github.com/Kith-Precision-Services/annul-cerebras) brings it to Cerebras, and our llama.cpp
  patches ship with the models they serve. Apache-2.0.
- **[Kith Incubator](https://github.com/Kith-Precision-Services/kith-incubator)**, our trainer, in Rust. Fine-tunes and
  post-trains on Metal, Vulkan or CPU. Vellum v3 was made in it, and it serves Tetractys Nano too. Apache-2.0.
- **Vesica**, where people will work beside these models. In the making, and open like the rest when it lands.

## Built for ownership, not dependency

No subscription. No license key. No kill switch. The weights, the code and the method are yours.

## Support the work

Monthly sponsors on GitHub keep models training and code shipping in the open.

[Sponsor Kith Precision Services](https://github.com/sponsors/Kith-Precision-Services)

Find us: [Hugging Face](https://huggingface.co/nbKPS) · [OnPremModels](https://onpremmodels.com/u/nbkps) · [X](https://x.com/Neil_KPS) · Website: [kithps.com](https://kithps.com) · [info@kithps.com](mailto:info@kithps.com)
