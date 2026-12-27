# AI Video Generation API Pricing

![Last verified](https://img.shields.io/badge/last%20verified-2026--12--28-2ea44f) ![Models covered](https://img.shields.io/badge/models%20covered-6%20families-blue) ![License: CC0](https://img.shields.io/badge/license-CC0-lightgrey)

An objective, source-linked pricing comparison for **AI video generation APIs** you can call from code, covering **Veo 3.1 (Standard / Fast / Lite)**, **Kling 4.5 / 4.0 / 3.0**, **Grok Imagine Video 1.5**, **Wan 3.0 (Standard / Prime)**, **Seedance 2.5 / 2.0**, and **Hailuo (MiniMax H3)**. Every rate is checked against the provider's own public pricing page or model docs, and converted to both per-second USD and an estimated 5-second clip cost so you can compare across token, credit, and per-second billing.

Only programmable HTTP APIs are listed here. Consumer web apps with free daily generations that cannot be called over an API are excluded. Providers often described as having a "free video API" that now require billing or prepaid credits are separated into their own section below.

Maintained by contributors from [APIKO](https://apiko.app/video-generation-api?utm_source=github&utm_medium=repo&utm_campaign=ai-video-api-pricing&utm_content=intro). APIKO appears in the comparison tables on the same terms as every other provider, with every price linked to its public pricing page. No affiliate links.

## Contents

- [Quick picks](#quick-picks)
- [Per-second and per-clip price comparison by model](#per-second-and-per-clip-price-comparison-by-model)
  - [Veo 3.1, Veo 3.1 Fast, and Veo 3.1 Lite](#veo-31-veo-31-fast-and-veo-31-lite)
  - [Kling 4.5 Preview, Kling 4.0, and Kling 3.0](#kling-45-preview-kling-40-and-kling-30)
  - [Grok Imagine Video 1.5](#grok-imagine-video-15)
  - [Wan 3.0 (Standard and Prime)](#wan-30-standard-and-prime)
  - [Seedance 2.5 and 2.0](#seedance-25-and-20)
  - [Hailuo / MiniMax H3](#hailuo--minimax-h3)
- [Often listed as "free video API", but not anymore](#often-listed-as-free-video-api-but-not-anymore)
- [Unified multi-model video APIs](#unified-multi-model-video-apis)
- [Minimal cURL quickstart](#minimal-curl-quickstart)
- [Machine-readable snapshot](#machine-readable-snapshot)
- [Contributing](#contributing)

## Quick picks

| Scenario | Best fit | Why |
|---|---|---|
| Lowest cost per clip for Veo 3.1 without GCP / Vertex AI setup | [APIKO (Veo 3.1 Lite)](https://apiko.app/models/veo-3.1-lite) or [Kie.ai (Veo 3.1 Fast)](https://kie.ai/veo-3-1) | APIKO bills Veo 3.1 Lite at $0.12 flat per 720p clip ($0.015/s for 8s) and Veo 3.1 Fast from $0.096/s (720p no audio); Kie.ai bills Veo 3.1 Fast at $0.30 per 8s clip (~$0.0375/s). |
| Lowest 1080p rate on Kling 4.5 Preview (no $500 pack) | [APIKO (Kling 4.5 Preview)](https://apiko.app/models/kling-4.5-preview) or [Kie.ai](https://kie.ai/kling-4-5) | APIKO is $0.145/s at 1080p (vs $0.197/s on Kling official, fal.ai, and Replicate) with pay-as-you-go billing; Kie.ai is lowest at 480p ($0.044/s). |
| Lowest per-second cost for bulk 480p/720p generation | [APIKO (Grok Imagine Video 1.5)](https://apiko.app/models/grok-imagine-video-1.5) or [Replicate (MiniMax H3 Lite)](https://replicate.com/minimax/h3-lite) | Grok Imagine Video 1.5 starts at $0.0156/s (480p) / $0.02925/s (720p) on APIKO (79% below xAI list); MiniMax H3 Lite starts at $0.02/s (768p) on Replicate. |
| Single API key for Veo + Kling + Wan + Seedance + Grok | [Unified multi-model video APIs](#unified-multi-model-video-apis) | [APIKO](https://apiko.app/video-generation-api), fal.ai, Kie.ai, WaveSpeedAI, and Replicate route multiple video model families behind one billing account. |
| Pass-through official lab pricing without per-request markup | [OpenRouter](https://openrouter.ai/pricing) | Passes through BytePlus and Alibaba list rates directly, charging a 5.5% card fee (5% crypto) when purchasing credits. |
| Small starter credit to test endpoints before adding a card | [Runware](https://runware.ai/pricing), [WaveSpeedAI](https://wavespeed.ai/), or [Kie.ai](https://kie.ai/pricing) | Runware ($2 developer credit), WaveSpeedAI ($1 trial credit, 2 concurrent tasks), and Kie.ai (80 credits, ~$0.40) let you run a few test clips. |
| Direct enterprise SLA and provisioned throughput | [Google Vertex AI](https://cloud.google.com/vertex-ai/generative-ai/pricing), [Alibaba Cloud](https://www.alibabacloud.com/help/en/model-studio/wan3-0-video), [BytePlus](https://docs.byteplus.com/en/docs/ModelArk/1544106) | Direct contracts, regional data residency, and higher dedicated quotas directly from the model labs. |

## Per-second and per-clip price comparison by model

All prices are in USD for text-to-video or image-to-video without reference-video input, verified through **2026-12-28** (cross-checked against live public pricing pages on **2026-12-17** to **2026-12-22**). Estimated 5-second clip costs equal `5 x per-second rate`, except where a provider bills a fixed clip duration (flagged in the notes).

### Veo 3.1, Veo 3.1 Fast, and Veo 3.1 Lite

Google's official Vertex AI / Gemini API rates include synchronized audio on Veo 3.1 Lite and offer audio on/off tiers on Veo 3.1 Standard and Fast.

#### Veo 3.1 & Veo 3.1 Fast

| Provider | Variant | 720p / sec | 1080p / sec | 4K / sec | Est. 5s clip (720p / 1080p) | Billing & notes | Source |
|---|---|---:|---:|---:|---|---|---|
| Google Vertex AI (Official) | Veo 3.1 Fast (no audio / audio) | $0.08 / $0.10 | $0.10 / $0.12 | $0.25 / $0.30 | $0.40-$0.50 / $0.50-$0.60 | Per second; requires billed GCP / Gemini API account. | [Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing) |
| Kie.ai | Veo 3.1 Fast | ~$0.0375* | ~$0.0375* | N/A | $0.30 / 8s clip* | 60 credits ($0.30) per 8s clip (~$0.0375/s effective). | [Kie.ai Veo 3.1](https://kie.ai/veo-3-1) |
| APIKO | Veo 3.1 Fast (no audio / audio) | $0.096 / $0.120 | $0.120 / $0.144 | $0.300 / $0.360 | $0.48-$0.60 / $0.60-$0.72 | Per output second (4/6/8s clips); pay-as-you-go, no GCP setup. | [APIKO Veo 3.1 Fast](https://apiko.app/models/veo-3.1-fast) |
| fal.ai | Veo 3.1 Fast (no audio / audio) | $0.10 / $0.15 | $0.10 / $0.15 | $0.30 / $0.35 | $0.50-$0.75 / $0.50-$0.75 | Per second; Standard Veo 3.1 is $0.40/s with audio ($0.20/s no audio). | [fal.ai Veo 3.1 Fast](https://fal.ai/models/fal-ai/veo3.1/fast) |
| Replicate | Veo 3.1 Fast (no audio / audio) | $0.10 / $0.15 | $0.10 / $0.15 | N/A | $0.50-$0.75 / $0.50-$0.75 | Per output second on official `google/veo-3.1-fast`. | [Replicate Veo 3.1 Fast](https://replicate.com/google/veo-3.1-fast) |
| WaveSpeedAI | Veo 3.1 Fast | $0.10 (no audio) / $0.15 | $0.15 | N/A | $0.50-$0.75 / $0.75 | 720p no audio $0.10/s; audio on or 1080p $0.15/s. | [WaveSpeedAI Veo 3.1 Fast](https://wavespeed.ai/models/google/veo-3.1-fast) |
| Runway Dev API | Veo 3.1 Fast (no audio / audio) | $0.10 / $0.15 | $0.10 / $0.15 | N/A | $0.50-$0.75 / $0.50-$0.75 | Credits ($0.01/credit); Standard Veo 3.1 is $0.20 / $0.40 per sec. | [Runway API pricing](https://docs.dev.runwayml.com/guides/pricing/) |
| Google Vertex AI (Official) | Veo 3.1 Standard (no audio / audio) | $0.20 / $0.40 | $0.20 / $0.40 | $0.40 / $0.60 | $1.00-$2.00 / $1.00-$2.00 | Per second; requires billed GCP project. | [Vertex AI pricing](https://cloud.google.com/vertex-ai/generative-ai/pricing) |

#### Veo 3.1 Lite

| Provider | 720p / sec | 1080p / sec | Est. clip cost (720p) | Billing & notes | Source |
|---|---:|---:|---|---|---|
| APIKO | $0.015-$0.030* | N/A | $0.12 flat (4/6/8s)* | $0.12 flat per 720p clip: $0.03/s (4s), $0.02/s (6s), $0.015/s (8s). | [APIKO Veo 3.1 Lite](https://apiko.app/models/veo-3.1-lite) |
| Google Gemini API (Official) | $0.050 | $0.080 | $0.20 (4s) / $0.40 (8s) | Official per-second list rate with audio. | [Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing) |
| fal.ai | $0.050 | $0.080 | $0.20 (4s) / $0.40 (8s) | Matches Google official per-second list rate. | [fal.ai Veo 3.1 Lite](https://fal.ai/models/fal-ai/veo3.1/lite) |
| Replicate | $0.050 | $0.080 | $0.20 (4s) / $0.40 (8s) | Matches Google official per-second list rate. | [Replicate Veo 3.1 Lite](https://replicate.com/google/veo-3.1-lite) |
| WaveSpeedAI | $0.050 | $0.080 | $0.20 (4s) / $0.40 (8s) | Matches Google official per-second list rate. | [WaveSpeedAI Veo 3.1 Lite](https://wavespeed.ai/models/google/veo-3.1-lite) |
| Runware | $0.050 | $0.080 | $0.20 (4s) / $0.48 (6s 1080p) | Published example outputs: $0.20 for 4s 720p, $0.48 for 6s 1080p. | [Runware Veo 3.1 Lite](https://runware.ai/models/google-veo-3-1-lite) |

### Kling 4.5 Preview, Kling 4.0, and Kling 3.0

Kling 4.5 Preview supports 480p draft and 1080p master with native audio always on (no 720p tier). Kling's official API bills prepaid resource packs (`units/s`), while third-party routers offer pay-as-you-go USD or credits.

#### Kling 4.5 Preview (Native Audio)

| Provider | 480p / sec | 1080p / sec | Est. 5s clip (480p / 1080p) | Billing & notes | Source |
|---|---:|---:|---|---|---|
| APIKO | $0.0529 | $0.145 | $0.265 / $0.725 | Pay-as-you-go per second, no $500 prepaid pack. | [APIKO Kling 4.5 Preview](https://apiko.app/models/kling-4.5-preview) |
| Kie.ai | $0.044 | $0.177 | $0.220 / $0.885 | Credits ($1 = 200 cr; 8.8 / 35.4 cr/s). | [Kie.ai Kling 4.5](https://kie.ai/kling-4-5) |
| Kling AI (Official) | $0.049 | $0.197 | $0.245 / $0.985 | Launch promo rate on prepaid resource packs. | [Kling API pricing](https://kling.ai/dev/pricing) |
| fal.ai | $0.049 | $0.197 | $0.245 / $0.985 | Matches Kling official launch promo. | [fal.ai Kling 4.5](https://fal.ai/models/fal-ai/kling-video/v4.5/text-to-video) |
| Replicate | $0.049 | $0.197 | $0.245 / $0.985 | Matches Kling official launch promo. | [Replicate Kling 4.5](https://replicate.com/kwaivgi/kling-v4.5-preview) |
| EvoLink | $0.060 | $0.222 | $0.300 / $1.110 | Standard pay-as-you-go rate. | [EvoLink Kling 4.5](https://evolink.ai/kling-4-5-preview) |
| WaveSpeedAI | $0.066 | $0.246 | $0.330 / $1.230 | Standard list rate. | [WaveSpeedAI Kling 4.5](https://wavespeed.ai/models/kwaivgi/kling-v4.5-preview/text-to-video) |
| Higgsfield | $0.098 | $0.381 | $0.490 / $1.905 | Effective rate on Plus ($59/mo, all 1,200 credits used). | [Higgsfield Kling 4.5](https://higgsfield.ai/kling-4.5) |

#### Kling 4.0 & Kling 3.0

| Provider | Model | 720p / sec | 1080p / sec | Est. 5s clip (720p / 1080p) | Billing & notes | Source |
|---|---|---:|---:|---|---|---|
| Kling AI (Official) | Kling 4.0 | ~$0.157 (1.0 unit/s) | ~$0.235 (1.5 units/s) | ~$0.785 / ~$1.175 | Prepaid resource packs; 4K is 3.5 units/s. Kling 4.0 Flash (720p) is 0.6 units/s (~$0.094/s). | [Kling API pricing](https://kling.ai/dev/pricing) |
| APIKO | Kling 4.0 | $0.156 | $0.234 | $0.78 / $1.17 | Per output second (without ref video). Kling 4.0 Flash (720p) is $0.1114/s. | [APIKO Kling 4.0](https://apiko.app/models/kling-4.0) |
| Runway Dev API | Kling 4.0 Flash | $0.094 (9.4 cr/s) | N/A | $0.47 / N/A | $0.01/credit; 29-credit minimum per generation. | [Runway API pricing](https://docs.dev.runwayml.com/guides/pricing/) |
| Runway Dev API | Kling 3.0 (Standard / Pro) | $0.09 (no audio) | $0.12 (no audio) / $0.17 (audio) | $0.45 / $0.60-$0.85 | Billed in credits ($0.01/credit); 4K is $0.43/s. | [Runway API pricing](https://docs.dev.runwayml.com/guides/pricing/) |
| Kie.ai | Kling 3.0 / O3 | $0.0755 (no audio) / $0.1135 (audio) | $0.101 (no audio) / $0.126-$0.151 (audio) | $0.378-$0.568 / $0.505-$0.755 | Credits (~10% below official baseline); native 4K is $0.3775/s. | [Kie.ai pricing](https://kie.ai/pricing) |
| fal.ai | Kling 2.6 / O3 (4K) | $0.07 (v2.6, no audio) | $0.14 (v2.6, audio) | $0.35 / $0.70 (v2.6) | Per output second; Kling O3 native 4K is $0.42/s. | [fal.ai models](https://fal.ai/models) |

### Grok Imagine Video 1.5

xAI's official API lists $0.08/s (480p), $0.14/s (720p), and $0.25/s (1080p) plus $0.01 per input image. Third-party providers offer significantly lower per-second rates.

| Provider | 480p / sec | 720p / sec | 1080p / sec | Est. 5s clip (480p / 720p) | Billing & notes | Source |
|---|---:|---:|---:|---|---|---|
| APIKO | $0.0156 | $0.02925 | $0.052 | $0.078 / $0.146 | Per output second (79% below xAI list on 480p/720p). | [APIKO Grok Imagine Video 1.5](https://apiko.app/models/grok-imagine-video-1.5) |
| Kie.ai | $0.024 | $0.045 | $0.080 | $0.120 / $0.225 | 2.4 / 4.5 / 8 credits per second. | [Kie.ai Grok Imagine Video](https://kie.ai/grok-imagine-video) |
| fal.ai | $0.050 | $0.070 | N/A | $0.250 / $0.350 | Per output second. | [fal.ai Grok Imagine Video](https://fal.ai/models/xai/grok-imagine-video/text-to-video) |
| WaveSpeedAI | $0.050 | $0.070 | N/A | $0.250 / $0.350 | Per output second. | [WaveSpeedAI Grok Imagine Video](https://wavespeed.ai/models/xai/grok-imagine-video) |
| xAI (Official) | $0.080 | $0.140 | $0.250 | $0.400 / $0.700 | Official xAI API list price (+$0.01 per input image). | [xAI models docs](https://docs.x.ai/docs/models) |

### Wan 3.0 (Standard and Prime)

Alibaba Cloud Model Studio is the official provider (Singapore / International list rates shown). When a reference video is supplied, providers that publish the rule bill the reference-video seconds as well.

| Provider | Edition | 480p / sec | 720p / sec | 1080p / sec | Est. 5s clip (720p / 1080p) | Billing & notes | Source |
|---|---|---:|---:|---:|---|---|---|
| APIKO | Wan 3.0 Standard | $0.030 | $0.060 | $0.120 | $0.30 / $0.60 | Per second; rates effective Dec 11, 2026. | [APIKO Wan 3.0](https://apiko.app/models/wan3.0-text-to-video) |
| EvoLink | Wan 3.0 Standard | $0.038 | $0.075 | $0.150 | $0.375 / $0.75 | Per second. | [EvoLink Wan 3.0](https://evolink.ai/wan-3-0) |
| Kie.ai | Wan 3.0 Standard | $0.040 | $0.080 | $0.160 | $0.40 / $0.80 | Credits (200 per $1); high-tier top-ups add 10%. | [Kie.ai Wan 3.0](https://kie.ai/wan3.0-video) |
| WaveSpeedAI | Wan 3.0 Standard | $0.045 | $0.090 | $0.180 | $0.45 / $0.90 | Includes 10% on-page promo (list $0.05 / $0.10 / $0.20). | [WaveSpeedAI Wan 3.0](https://wavespeed.ai/models/alibaba/wan-3.0/text-to-video) |
| Alibaba Cloud (Official) | Wan 3.0 Standard | $0.050 | $0.100 | $0.200 | $0.50 / $1.00 | Official International list price; per billed second. | [Alibaba Cloud docs](https://www.alibabacloud.com/help/en/model-studio/wan3-0-video) |
| fal.ai | Wan 3.0 Standard | $0.050 | $0.100 | $0.200 | $0.50 / $1.00 | Per second; matches official International list. | [fal.ai Wan 3.0](https://fal.ai/models/alibaba/wan-3.0/text-to-video) |
| OpenRouter | Wan 3.0 Standard | $0.050 | $0.100 | $0.200 | $0.50 / $1.00 | Pass-through list price; no reference-video input. | [OpenRouter Wan 3.0](https://openrouter.ai/alibaba/wan-3.0) |
| Runware | Wan 3.0 Standard | $0.050 | $0.100 | $0.200 | $0.50 / $1.00 | List rate; page banner periodically shows promo discounts. | [Runware pricing](https://runware.ai/pricing) |
| APIKO | Wan 3.0 Prime | $0.0544 | $0.112 | $0.224 | $0.56 / $1.12 | High-speed Prime edition; per second. | [APIKO Wan 3.0 Prime](https://apiko.app/models/wan3.0-prime-text-to-video) |
| EvoLink | Wan 3.0 Prime | $0.058 | $0.120 | $0.239 | $0.60 / $1.195 | High-speed Prime edition; per second. | [EvoLink Wan 3.0 Prime](https://evolink.ai/wan-3-0-prime) |
| Kie.ai | Wan 3.0 Prime | $0.0612 | $0.126 | $0.252 | $0.63 / $1.26 | Credits (200 per $1). | [Kie.ai Wan 3.0 Prime](https://kie.ai/wan3.0-video-prime) |
| Alibaba Cloud (Official) | Wan 3.0 Prime | $0.068 | $0.140 | $0.280 | $0.70 / $1.40 | Official International list; fal.ai, OpenRouter, and Runware match this rate. | [Alibaba Cloud Prime docs](https://www.alibabacloud.com/help/en/model-studio/wan3-0-video-prime) |

### Seedance 2.5 and 2.0

BytePlus ModelArk is the official international provider and bills by video tokens; token rates are converted to USD per output second below for direct comparison.

| Provider | Model | 480p / sec | 720p / sec | 1080p / sec | Est. 5s clip (720p / 1080p) | Billing & notes | Source |
|---|---|---:|---:|---:|---|---|---|
| APIKO | Seedance 2.5 | $0.116 | $0.215 | $0.495 | $1.075 / $2.475 | Per output second. | [APIKO Seedance 2.5](https://apiko.app/models/seedance-2.5) |
| BytePlus ModelArk (Official) | Seedance 2.5 | $0.1075 | $0.2311 | $0.5686 | $1.156 / $2.843 | Official token-based rate converted to per-second; enterprise-oriented account setup. | [BytePlus ModelArk docs](https://docs.byteplus.com/en/docs/ModelArk/1544106) |
| OpenRouter | Seedance 2.5 | $0.1075 | $0.2311 | $0.5686 | $1.156 / $2.843 | Per token, same list rate as BytePlus (+ credit top-up fee). | [OpenRouter Seedance 2.5](https://openrouter.ai/bytedance/seedance-2.5) |
| Replicate | Seedance 2.5 | $0.1028 | $0.2312 | N/A | $1.156 / N/A | Per second (4K listed at $1.10/s). | [Replicate Seedance 2.5](https://replicate.com/bytedance/seedance-2.5) |
| EvoLink | Seedance 2.5 | $0.138 | $0.296 | $0.739 | $1.48 / $3.695 | Per second (4K at $1.182/s). | [EvoLink Seedance 2.5](https://evolink.ai/seedance-2-5) |
| Kie.ai | Seedance 2.5 | $0.140 | $0.315 | $0.790 | $1.575 / $3.95 | Credits; top-ups include a 10% bonus. | [Kie.ai Seedance 2.5](https://kie.ai/seedance-2-5) |
| WaveSpeedAI | Seedance 2.5 | $0.162 | $0.324 | $0.810 | $1.62 / $4.05 | Includes 10% promo shown on page (list $0.36/s at 720p). | [WaveSpeedAI Seedance 2.5](https://wavespeed.ai/models/bytedance/seedance-2.5/text-to-video) |
| fal.ai | Seedance 2.5 | $0.2205 | $0.473 | $1.164 | $2.365 / $5.82 | Per second. | [fal.ai Seedance 2.5](https://fal.ai/models/bytedance/seedance-2.5/text-to-video) |
| APIKO | Seedance 2.0 | $0.080 | $0.141 | $0.328 | $0.705 / $1.64 | Per output second. Fast: $0.1019/s (720p); Mini: $0.0559/s (720p). | [APIKO Seedance 2.0](https://apiko.app/models/seedance-2.0) |
| BytePlus ModelArk (Official) | Seedance 2.0 | $0.0703 | $0.1512 | $0.3742 | $0.756 / $1.871 | Official token-based rate. OpenRouter matches this list rate. | [BytePlus ModelArk docs](https://docs.byteplus.com/en/docs/ModelArk/1544106) |
| Replicate | Seedance 2.0 | $0.080 | $0.180 | $0.450 | $0.90 / $2.25 | Per second (4K at $1.00/s). | [Replicate Seedance 2.0](https://replicate.com/bytedance/seedance-2.0) |
| Kie.ai | Seedance 2.0 | $0.095 | $0.205 | $0.510 | $1.025 / $2.55 | Credits (+10% top-up bonus); Mini is $0.041/s at 720p. | [Kie.ai Seedance 2.0](https://kie.ai/seedance-2-0) |
| EvoLink | Seedance 2.0 Mini | $0.019 | $0.040 | N/A | $0.200 / N/A | Includes 60% Mini promotion (cheapest reseller on Mini tier). | [EvoLink Seedance 2.0 Mini](https://evolink.ai/seedance-2-0-mini) |
| fal.ai | Seedance 2.0 | $0.1442 | $0.3034 | $0.682 | $1.517 / $3.41 | Billed at $0.014 per 1k tokens. | [fal.ai Seedance 2.0](https://fal.ai/models/bytedance/seedance-2.0/text-to-video) |

### Hailuo / MiniMax H3

MiniMax's current generation video line is branded **MiniMax H3** (successor to Hailuo 02 / 2.3), billed per second of output video.

| Provider | Model | 480p / sec | 768p / sec | 1080p / 2K / sec | Est. 5s clip (768p) | Billing & notes | Source |
|---|---|---:|---:|---:|---|---|---|
| MiniMax (Official) | MiniMax-H3 | N/A | $0.080 | $0.130 (2K) | $0.40 | Pay-as-you-go per second; first 5 ref images free, then $0.04/image. | [MiniMax pay-as-you-go](https://platform.minimax.io/docs/guides/pricing-paygo) |
| MiniMax (Official) | MiniMax-H3-Highspeed | $0.040 | $0.060 | N/A | $0.30 | Pay-as-you-go per second. H3-Lite is $0.025/s (480p) / $0.04/s (768p). | [MiniMax pay-as-you-go](https://platform.minimax.io/docs/guides/pricing-paygo) |
| Replicate | MiniMax H3 Lite / Highspeed | $0.0125 (Lite) | $0.020 (Lite) / $0.030 (Highspeed) | N/A | $0.10 / $0.15 | Promotional per-second rates on Replicate's official MiniMax endpoints. | [Replicate H3 Lite](https://replicate.com/minimax/h3-lite) |
| fal.ai | MiniMax H3 Max Turbo | $0.025 | $0.040 | N/A | $0.20 | Per second; standard H3 Max is $0.08/s (768p) / $0.16/s (1080p). | [fal.ai models](https://fal.ai/models) |
| APIKO | MiniMax H3 Max Turbo | $0.0375 | $0.060 | N/A | $0.30 | Per output second; 5-15s stereo audio included. | [APIKO MiniMax H3 Max Turbo](https://apiko.app/models/minimax-h3-max-turbo) |

For deeper interactive cost calculators (1x / 100x / 1,000x clip volume) and reference-video billing rules, see the dated provider comparisons on [Video Generation API Pricing](https://apiko.app/compare/video-generation-api-pricing), [Kling API Pricing](https://apiko.app/compare/kling-api-pricing), [Wan 3.0 API Pricing](https://apiko.app/compare/wan-api-pricing), and [Seedance API Pricing](https://apiko.app/compare/seedance-api-pricing).

## Often listed as "free video API", but not anymore

Older blog posts and awesome lists still label these as free video APIs. As of **2026-12-28**, their developer APIs require billing or prepaid credits:

| Provider | Current API status | Source |
|---|---|---|
| Google Gemini API / Vertex AI (Veo 3.1) | Veo 3.1 models have no ongoing free tier on the API and require a billed account. Google AI Studio's web interface offers limited free interactive runs, but programmatic API calls are paid. | [Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing), [Vertex AI pricing](https://cloud.google.com/vertex-ai/generative-ai/pricing) |
| fal.ai | Official pricing and FAQ list no free tier or guaranteed sign-up credit for individual accounts. New accounts start limited to 2 concurrent requests until credits are added. | [fal.ai pricing](https://fal.ai/pricing), [fal.ai FAQ](https://fal.ai/docs/documentation/model-apis/faq.md) |
| Replicate | No permanent free tier or monthly free video credits. Only a small set of models allow limited initial test runs; ongoing API use requires billing ($5 auto-reload threshold, $15 minimum reload). | [Replicate pricing](https://replicate.com/pricing) |
| Runway Dev API | Separate from consumer web plans (which include 125 one-time credits). Developer API projects start with 0 credits and require purchasing prepaid credits ($0.01/credit, $10 minimum initial purchase, plus per-job credit minimums on several models). | [Runway API pricing](https://docs.dev.runwayml.com/guides/pricing/) |
| Luma API (Ray 3.2) | Consumer web sign-up grants do not carry over to the developer API. Pay-as-you-go bills per video with no free API tier; Provisioned Throughput requires a 4-unit minimum commitment. | [Luma API pricing](https://lumalabs.ai/api/pricing) |
| Kling Official API | Developer API requires buying prepaid resource packs (trial packs start around $9-$10; production packs scale from $500+). No free API tier. | [Kling API pricing](https://kling.ai/dev/pricing) |

## Unified multi-model video APIs

If you want to call Veo, Kling, Grok, Wan, and Seedance from one balance and one codebase, these routers aggregate multiple video model families:

| Provider | API style | Pricing & top-up fee model | Sync / async polling | Starter credit / concurrency | Docs & pricing |
|---|---|---|---|---|---|
| OpenRouter | Unified REST (`POST /api/v1/videos`) | Pass-through provider list rate + 5.5% card fee ($0.80 min) or 5% crypto fee on credit purchase | Async job ID + status polling | No free video tier; pay-as-you-go credits | [openrouter.ai/pricing](https://openrouter.ai/pricing) |
| fal.ai | Per-model REST endpoints & Queue API | Per-second / per-unit model pricing; no extra top-up fee | Both sync (short jobs) and async queue + webhooks | No public free tier; starts at 2 concurrent requests (scales to 40 with spend) | [fal.ai/pricing](https://fal.ai/pricing) |
| Replicate | Unified Predictions API (`POST /v1/predictions`) | Per-second output or GPU-second billing; no top-up fee | Async prediction ID + polling / webhooks (`Prefer: wait` for short calls) | Limited test runs on select models; $15 min auto-reload | [replicate.com/pricing](https://replicate.com/pricing) |
| Kie.ai | Task API (`createTask` / `recordInfo`) | Prepaid credits (200 credits = $1); high-tier top-ups add 10% bonus | Async task ID + polling / callback URL | ~80 free credits (~$0.40) on sign-up; failed tasks not charged | [kie.ai/pricing](https://kie.ai/pricing) |
| WaveSpeedAI | Per-model REST API | Prepaid USD credits, per-second / per-task; periodic 10-20% promos | Async prediction ID + polling / webhooks | ~$1 trial credit; Bronze = 2 concurrent tasks, Silver (any top-up) = 300 | [wavespeed.ai](https://wavespeed.ai/) |
| Runware | Unified JSON task array (WebSocket & REST) | Prepaid USD balance, per-second output or serverless GPU ms | Both sync wait and async delivery / webhooks | ~$2 starter credit on eligible developer accounts; no min spend | [runware.ai/pricing](https://runware.ai/pricing) |
| APIKO | OpenAI-style REST (`POST /v1/videos`) | Prepaid USD balance, per-second or per-clip; no top-up surcharge | Async (`POST /v1/videos` -> poll `GET /v1/videos/{id}`) | Pay-as-you-go ($5 minimum top-up); no subscription | [apiko.app/video-generation-api](https://apiko.app/video-generation-api) |

## Minimal cURL quickstart

Video generation typically takes 20 to 180 seconds, so almost every production video API uses a two-step asynchronous flow: submit the generation request to receive a job ID, then poll until the status reaches `completed` or `succeeded` (or configure a webhook).

The example below uses the OpenAI-style `/v1/videos` contract supported by APIKO and similar routers. Providers like fal.ai (queue URLs) and Replicate (`/v1/predictions`) follow the same create-then-poll pattern with different paths.

```bash
# 1. Submit an async video generation job
TASK_ID=$(curl -sS -X POST "https://api.apiko.app/v1/videos" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "wan3.0-text-to-video",
    "prompt": "A slow aerial shot over a misty pine forest at sunrise, cinematic",
    "duration": 5,
    "resolution": "720p",
    "aspect_ratio": "16:9"
  }' | jq -r '.id')

echo "Submitted task: $TASK_ID"

# 2. Poll until completed or failed
while true; do
  RESP=$(curl -sS "https://api.apiko.app/v1/videos/$TASK_ID" \
    -H "Authorization: Bearer $API_KEY")
  STATUS=$(echo "$RESP" | jq -r '.status')
  echo "Status: $STATUS"
  if [ "$STATUS" = "completed" ] || [ "$STATUS" = "succeeded" ] || [ "$STATUS" = "failed" ]; then
    echo "$RESP" | jq .
    break
  fi
  sleep 5
done
```

## Machine-readable snapshot

All structured rates, currencies, billing units, and source URLs from the tables above are also available in [`data/prices.json`](data/prices.json) for scripts, cost calculators, and automated price checks.

## Contributing

Prices move frequently in video generation. Pull requests are welcome to:

- Update a stale rate or promotion (please update both `README.md` and `data/prices.json`, plus the `last verified` badge date).
- Add a newly launched video model family or a programmable HTTP API provider.
- Flag a provider whose free tier, concurrency cap, or minimum top-up has changed.

**Inclusion rules:**

1. Every price or free-tier claim must link directly to the provider's own public pricing page or official documentation.
2. No web-only apps without a documented HTTP API.
3. No affiliate links or referral codes.

## License

[CC0 1.0 Universal](LICENSE). You can copy, modify, and reuse the pricing tables and JSON data without asking for permission.
