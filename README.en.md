# AURORAL Mist

> The AURORAL series, tuned for anime / 2D illustration — better anime rendering, improved facial lighting, a much higher chance of even, full-face lighting.

[简体中文](README.md) ｜ English

**Free (v1.0)** — all four tiers are available below.

> ⚠️ **AURORAL Mist and AURORAL Nostalgia must not be used together** — do not load or stack both LoRAs; pick one by subject: anime / 2D → Mist, realistic / cinematic → Nostalgia.

## Download

| Tier | File (GitHub Release, ASCII name) | Size | SHA-256 |
| --- | --- | ---: | --- |
| r128 (full) | `krea2_auroraMist-AURORAL-1.0_r128.safetensors` | 872 MB | `F40201D93CFCC04D3736AEB0D6AD762CE19A9698AC7B0CFB1910B3906D67DC9E` |
| r64 | `krea2_auroraMist-AURORAL-1.0_r64.safetensors` | 436 MB | `021D50AE04BD5DBF4716E23E0B7300D2C9A8EC36D26D18B22D30F147350A876B` |
| r32 | `krea2_auroraMist-AURORAL-1.0_r32.safetensors` | 218 MB | `E0AA5ABE4FE643C04E434ABD09C352DC7D58ACE3A1340C8F243AA32B2B143AAA` |
| r16 | `krea2_auroraMist-AURORAL-1.0_r16.safetensors` | 109 MB | `14B28EAC7241201A43118447AFDC1CD7523D51F3FECA2FB59663F34717698B30` |

**r128 (full weights) is recommended for best quality; load exactly one file — do not stack them.**

Where to download:
- **GitHub Release** (ASCII filenames, same SHA-256 as above): <https://github.com/AURORAL793/AURORAL-Mist/releases/tag/v1.0>
- **Hugging Face** (original Chinese filenames): <https://huggingface.co/wangyunf/AURORAL-Mist> ｜ China mirror: <https://hf-mirror.com/wangyunf/AURORAL-Mist>
- **Civitai** (model page, 31 sample images): <https://civitai.com/models/3093360>

## What it is

AURORAL Mist is a Krea 2 LoRA tuned specifically for **anime / 2D illustration**: it performs better on anime-style rendering and improves **facial lighting** — a much higher chance of even, full-face lighting, with fewer half-face shadows.

Best for: anime / 2D illustrations, character art, atmospheric scenes; an "anime look + cinematic light" feel; when you want clean, even facial lighting.

## vs AURORAL Nostalgia

- **AURORAL Nostalgia**: cinematic / semi-realistic / realistic leaning, wide subject range.
- **AURORAL Mist**: the anime-tuned model of the AURORAL series — better anime rendering, steadier facial lighting.

Pick one by subject: Nostalgia for realistic/cinematic, Mist for anime/2D.

## Usage (Krea 2)

- Base model: Krea 2 Turbo `krea2_turbo_nvfp4` (or any Krea 2 base)
- Text encoder: `qwen3vl_4b` (`type=krea2`); VAE: `qwen_image_vae`
- LoRA node: `LoraLoaderModelOnly`, `strength_model = 1.0` (0.8–1.5)
- Sampler: euler / simple / 8–10 steps / CFG 1.0 / short side 1024
- Negative prompt: leave empty
- Prompt: six-block long-form (subject → shot → light → background → palette → style); no trigger words required
- Pure anime: write anime illustration / cel shading / clean lineart in the style block; avoid photographic words
- Optional even-light line: `soft even frontal fill light on the face, both eyes clearly lit and visible, no shadow crossing the face`

Beginner tutorial (Bilibili, Chinese, general workflow): [极光旧梦 1.1 使用教程](https://www.bilibili.com/video/BV15zk9zeEpU/)

## License

- **Allowed**: commercial renders, derivatives, merging/editing, client work
- **Not allowed**: reselling or redistributing the model files (or derived weights)
- No credit required for renders, but tagging the model name is appreciated

Full terms: [LICENSE.md](LICENSE.md).
