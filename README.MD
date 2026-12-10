<div align="center">

# Gemini Model Catalog & Technical Reference

**Version:** 4.0 · **Date:** December 10, 2026 · **Scope:** Vertex AI / Gemini API

</div>

---

## <sub>TABLE OF CONTENTS</sub>

1. [Model Catalog](#1-model-catalog)
2. [Retirement & Deprecation Warnings](#2-retirement--deprecation-warnings)
3. [Nano Banana 3 — Full Specification](#3-gemini-nano-banana-3--full-specification)
4. [Text-to-Image Model Comparison](#4-text-to-image-model-comparison)
5. [Output Render Quality Comparison](#5-output-render-quality-comparison)
6. [Per-Image Cost (Global Standard Rate)](#6-per-image-cost-global-standard-rate)
7. [LLM Token Rates](#7-llm-token-rates-per-1-million-tokens)
8. [Cost for 1,000 Cinematic 4K Images / Month](#8-cost-for-1000-cinematic-4k-images-month)
9. [Consumer Subscription Plans](#9-consumer-subscription-plans)
10. [Three Billing Models Compared](#10-three-billing-models-compared)
11. [Gemini Enterprise App vs. Imagen Models Estimator](#11-gemini-enterprise-app-vs-imagen-models-estimator)
12. [Higher-Quality Alternative Models](#12-higher-quality-alternative-models-cloud)
13. [Final Recommendation](#13-final-recommendation)

---

## 1. Model Catalog

> **Legend:** GA = Generally Available · Preview = Research Preview · Deprecated = Routed to successor

| Category | Model | Model ID | Status | Released | Ctx In/Out | Key Capability | Thinking | Tuning | Comp. Use | Regions |
|:---|:---|:---|:---:|:---|:---|:---|:---|:---:|:---:|:---|
| 🎨 *Image* | **Nano Banana 3** | `gemini-nano-banana-3` | GA | Dec 8, 2026 | 131K / 65K | 8K (~67 MP), mask editing, RGBA layers, SVG, upscaling | HIGH (fixed) | ✅ | ❌ | Global |
| 🎨 *Image* | **Nano Banana 2.1** | `gemini-nano-banana-2.1` | GA | Oct 6, 2026 | 131K / 32K | 4K, multi-turn editing, C2PA | — | ❌ | ❌ | Global |
| 🎨 *Image* | **Nano Banana Pro** | `gemini-3-pro-image` | GA | May 28, 2026 | 65K / 32K | 4K, reasoning-enhanced, 14-ref consistency | HIGH (always on) | ❌ | ❌ | Global |
| 🎨 *Image* | **Nano Banana 2** | `gemini-3.1-flash-image` | GA | May 28, 2026 | 131K / 32K | 4K, conversational editing, multi-image fusion | — | ❌ | ❌ | Global, us, eu |
| 🎨 *Image* | **Nano Banana 2 Lite** | `gemini-3.1-flash-lite-image` | GA | Jun 23, 2026 | 65K / 4K | 1K, latency-optimized, high-volume | — | ❌ | ❌ | Global |
| 🎬 *Video* | **Gemini Omni 1.2 Flash** | — | GA | — | — | Video gen + editing up to 15s, upscaling to 4K | — | — | — | — |
| 🎬 *Video* | **Veo 3.1 Generate** | — | GA | — | — | High-quality video from text/image | — | — | — | — |
| 🎬 *Video* | **Veo 3.1 Fast** | — | GA | — | — | High-quality video, low latency | — | — | — | — |
| 🎬 *Video* | **Veo 3.1 Lite** | — | Preview | — | — | Video gen, low cost | — | — | — | — |
| 🎬 *Video* | **Gemini Omni 1.1 Flash** | — | Preview | — | — | Video gen/edit from text or reference | — | — | — | — |
| 🎬 *Video* | **Gemini Omni Flash** | — | Preview | — | — | Video gen/edit from text or reference | — | — | — | — |
| 🎵 *Music* | **Lyria 3 Pro** | — | Preview | — | — | Full-length music from text/image | — | — | — | — |
| 🎵 *Music* | **Lyria 3 Clip** | — | Preview | — | — | 30s audio clips from text/image | — | — | — | — |
| 🎵 *Music* | **Lyria 2** | — | GA | — | — | Music from text prompts | — | — | — | — |
| 🧠 *Frontier* | **Gemini 4 Argon** | `gemini-4-argon` | GA | Oct 13, 2026 | 1M / 1M | Deep work: coding, finance, legal, security, science | LOW, MED (def), HIGH | ❌ | ✅ | Global, us, eu, europe-west2, asia-southeast1 |
| 🧠 *Frontier* | **Gemini 4 Carbon** | `gemini-4-carbon` | GA | Nov 10, 2026 | 1M / 1M | Hardest long-horizon problems; cybersecurity defense | LOW, MED (def), HIGH | ❌ | ✅ | Global, us, eu |
| 🧠 *Frontier* | **Gemini 4 Neon** | `gemini-4-neon` | GA | Nov 18, 2026 | 1M / 1M | Complex coding, analysis & business workflows at speed | LOW, MED, HIGH, XHIGH | ❌ | ✅ | Global, us, eu |
| 🧠 *Frontier* | **Gemini 4 Hydrogen** | `gemini-4-hydrogen` | GA | Nov 12, 2026 | 1M / 1M | Everyday coding + agents, speed-focused | LOW, MED, HIGH (def), XHIGH | ❌ | ✅ | Global, us, eu |
| ⚡ *Core* | **Gemini 3.1 Pro** | `gemini-3.1-pro-preview` | Preview | Feb 19, 2026 | 1M / 65K | Reasoning-first, complex agentic + coding | LOW, MED, HIGH | ❌ | ❌ | Global |
| ⚡ *Core* | **Gemini 3.8 Flash** | `gemini-3.8-flash` | GA | Sep 2, 2026 | 1M / 65K | Long-horizon coding, autonomous agents | LOW, MED (def), HIGH | ✅ | ✅ | Global, us, eu, NA, AP |
| ⚡ *Core* | **Gemini 3.7 Flash** | `gemini-3.7-flash` | **Deprecated** | Aug 13, 2026 | 1M / 65K | SWE + tool calling (routed → 3.8 Flash since Oct 8) | LOW, MED (def), HIGH | ❌ | ✅ | Global, us, eu |
| ⚡ *Core* | **Gemini 3.6 Flash** | `gemini-3.6-flash` | GA | Jul 21, 2026 | 1M / 65K | Multi-step orchestration, code refactoring | LOW, MED (def), HIGH | ❌ | ✅ | Global, us, eu |
| ⚡ *Core* | **Gemini 3.5 Flash** | `gemini-3.5-flash` | **Deprecated** | May 19, 2026 | 1M / 65K | Near-Pro intelligence (routed → 3.6 Flash since Oct 8) | LOW, MED, HIGH | ✅ | ✅ | Global, us, eu, NA, EU, AP, AU |
| ⚡ *Core* | **Gemini 3 Flash** | `gemini-3-flash-preview` | Preview | Dec 17, 2025 | 1M / 65K | Pro reasoning + Flash latency | LOW, MED, HIGH | ❌ | ✅ | Global |
| ⚡ *Core* | **Gemini 2.5 Pro** | — | GA | — | 1M / 65K | Complex reasoning + coding, adaptive thinking | Adaptive | ❌ | — | — |
| ⚡ *Core* | **Gemini 3.5 Flash-Lite** | — | GA | — | 1M / — | Lightweight agentic, top speed, minimal cost | — | — | — | — |
| ⚡ *Core* | **Gemini 3.1 Flash-Lite** | — | GA | — | 1M / — | Most cost-efficient, high-volume | — | — | — | — |
| ⚡ *Core* | **Gemini 2.5 Flash-Lite** | — | GA | — | 1M / — | Massive scale, cost/performance balance | — | — | — | — |
| 🗣️ *Voice* | **Gemini 3.8 Live** | — | GA | — | — | Live interactions, agent orchestration | — | — | — | — |
| 🗣️ *Voice* | **Gemini 2.5 Flash (Live API)** | — | GA | — | — | Real-time bidirectional streaming | — | — | — | — |
| 🗣️ *TTS* | **Gemini 3.8 Flash TTS** | — | GA | — | — | Studio-grade, expressive, multi-speaker | — | — | — | — |
| 🗣️ *TTS* | **Gemini 3.8 Flash-Lite TTS** | — | GA | — | — | Fast, cost-efficient, high-throughput | — | — | — | — |
| 🔐 *Cyber* | **4 Neon Cyber** | `gemini-4-neon-cyber-permissive` | GA (allowlist) | — | 1M / 1M | Vulnerability discovery, exploit verification | HIGH | ❌ | ✅ | Global, us, eu |
| 🔐 *Cyber* | **4 Carbon Cyber** | `gemini-4-carbon-cyber-permissive` | GA (allowlist) | — | 1M / 1M | Same | HIGH | ❌ | ❌ | Global, us |
| 🔐 *Cyber* | **4 Argon Cyber** | `gemini-4-argon-cyber-permissive` | GA (allowlist) | — | 1M / 1M | Same | HIGH | ❌ | ❌ | Global, us, eu |
| 🔐 *Cyber* | **3.8 Flash Cyber** | `gemini-3.8-flash-cyber` | GA (allowlist) | Sep 16, 2026 | 1M / 65K | Cyber-optimized | — | — | — | — |
| 🤖 *Robotics* | **Gemini Robotics ER 2** | — | Preview | — | — | Spatial/temporal reasoning, robot orchestration | — | — | — | — |
| 🤖 *Robotics* | **Gemini Robotics ER 2 Streaming** | — | Preview | — | — | Real-time robot control via Live API | — | — | — | — |
| 📦 *Gemma* | **Gemma 4** | — | GA | — | — | Open; text + image (+ audio for E2B/E4B) | — | — | — | — |
| 📦 *Gemma* | **Gemma 3n** | — | GA | — | — | Open; low-resource; 140+ languages | — | — | — | — |
| 📦 *Gemma* | **Gemma 3** | — | GA | — | 128K | Open; text + image; 140+ languages | — | — | — | — |
| 📦 *Gemma* | **Gemma 2** | — | GA | — | — | Open; text gen, summarization | — | — | — | — |
| 📦 *Gemma* | **Gemma** | — | GA | — | — | Open; small, lightweight | — | — | — | — |
| 📦 *Gemma* | **ShieldGemma 2** | — | GA | — | — | Safety evaluation (text + image) | — | — | — | — |
| 📦 *Gemma* | **PaliGemma** | — | GA | — | — | Vision-language (SigLIP + Gemma) | — | — | — | — |
| 📦 *Gemma* | **CodeGemma** | — | GA | — | — | Lightweight coding | — | — | — | — |
| 📦 *Gemma* | **TxGemma** | — | GA | — | — | Therapeutic data predictions | — | — | — | — |
| 📦 *Gemma* | **MedGemma** | — | GA | — | — | Medical text + image comprehension | — | — | — | — |
| 📦 *Gemma* | **MedSigLIP** | — | GA | — | — | Medical image/text embeddings | — | — | — | — |
| 📦 *Gemma* | **T5Gemma** | — | GA | — | — | Encoder-decoder research | — | — | — | — |
| 🔢 *Embedding* | **Embeddings for Text** | — | GA | — | — | Semantic search, classification, clustering | — | — | — | — |
| 🔢 *Embedding* | **Multimodal Embeddings** | — | GA | — | — | Image vectors for search/classification | — | — | — | — |

---

## 2. Retirement & Deprecation Warnings

| Model | Retirement Date | Status | Action Required |
|:---|:---|:---|:---|
| **Gemini 3.7 Flash** | **Jan 28, 2027** | 🔴 Deprecated (routed → 3.8 Flash since Oct 8, 2026) | Migrate → Gemini 4 Hydrogen |
| **Gemini 3.6 Flash** | **Jan 28, 2027** | 🟡 GA (blocked for new projects since Nov 19, 2026) | Migrate → Gemini 4 Hydrogen |
| **Gemini 4 Argon** | Oct 13, 2027 or later | 🟢 GA | Monitor |
| **Gemini 3.8 Flash** | Sep 2, 2027 or later | 🟢 GA | Monitor |
| **Gemini 3.5 Flash** | May 19, 2027 or later | 🔴 Deprecated (routed → 3.6 Flash since Oct 8, 2026) | Migrate → 3.6 Flash or 4 Hydrogen |
| **Nano Banana Pro** | May 28, 2027 or later | 🟢 GA | Monitor |
| **Nano Banana 2** | May 28, 2027 or later | 🟢 GA | Monitor |
| **Nano Banana 2 Lite** | Jun 28, 2027 or later | 🟢 GA | Monitor |

---

Purchase Pay as You Go AI Credits starting at 

<div align="center">

# ◈ AI Credit Packages — Billing & Compliance Reference

**Version:** 1.0 · **Date:** December 10, 2026 · **Jurisdiction:** India (GST)

</div>

---

## <sub>TABLE OF CONTENTS</sub>

1. [Credit Packages — Multi-Currency](#1-credit-packages--multi-currency)
2. [Limitations & Requirements](#2-limitations--requirements)
3. [Overconsumption & Pro-Rata Billing](#3-overconsumption--pro-rata-billing)
4. [GST / HSN-SAC — Google Cloud (India)](#4-gst--hsn-sac--google-cloud-india)
5. [Claiming Input Tax Credit (ITC)](#5-claiming-input-tax-credit-itc)

---

## 1. Credit Packages — Multi-Currency

> **FX rates (Dec 10, 2026):** 1 USD = ₹92.41 · 1 GBP = ₹120.25 · 1 AED = ₹25.13

| Credits | INR (list) | USD | GBP | AED | Per-credit (INR) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **2,500** | ₹2,450 | $26.51 | £20.37 | AED 97.49 | ₹0.980 |
| **5,000** | ₹4,900 | $53.02 | £40.75 | AED 195.00 | ₹0.980 |
| **20,000** | ₹19,500 | $211.02 | £162.16 | AED 775.96 | **₹0.975** |

> 💡 The 20,000-credit pack carries a **~0.5% volume discount** vs. the 2,500 / 5,000 packs.

---

## 2. Limitations & Requirements

| Item | Detail |
|:---|:---|
| **Who can buy** | Google AI Pro or Ultra subscribers only (consumer plans) |
| **What credits cover** | Overage usage *above* baseline quota (5-hour rolling window + weekly cap) |
| **Consumption rate** | Credits consumed at standard Gemini Enterprise consumption pricing (per-token / per-image) |
| **Overage toggle** | `AI Credit Overages` setting: **Never** (default) or **Always** |
| **Refresh** | Purchased credits **do NOT refresh monthly** — one-time balance that depletes |
| **Baseline quota** | Refreshes every **5 hours** (compute-based) + **weekly cap** (7 days) — independent of credits |
| **Workspace accounts** | ❌ Cannot use AI credits (use seat-based billing instead) |
| **Business / Cloud accounts** | ❌ Cannot use consumer AI credits (use PayGo or seat credits) |
| **Free / AI Plus** | ❌ No credit overages available |

---

## 3. Overconsumption & Pro-Rata Billing

| Scenario | Billing Behaviour |
|:---|:---|
| **Baseline quota exhausted** | `Overages = Always` → credits auto-deduct at Enterprise rates. `Overages = Never` → model access pauses until 5-hr window resets |
| **Credits fully exhausted** | Model access pauses. No further charges. No auto-purchase. |
| **Mid-month purchase** | Credits are **immediate** — no pro-rata. Full balance available from purchase timestamp. |
| **Unused credits at month-end** | **Do NOT expire** with monthly quota refresh. Persist until consumed. |
| **Workspace overages (Business)** | Billed as separate line item on next monthly invoice. Admin sets max overage cap per user. |
| **Cloud PayGo over-quota** | Billed at end of billing cycle (monthly). No pro-rata — full cycle charge. |
| **Cancellation / downgrade** | Unused purchased credits: **non-refundable**, non-transferable. Access stops immediately. |

> ⚠️ **Key point:** There is **no pro-rata billing** for consumer credit packs. You pay the full listed price regardless of when in the month you purchase. Credits are a **prepaid balance**, not a subscription.

---

## 4. GST / HSN-SAC — Google Cloud (India)

### Billing Entity & Rate

| Entity | GST Rate | Condition |
|:---|:---:|:---|
| **Google Cloud India Private Limited** (billed in INR) | **18%** | Applies *regardless* of whether you have a GSTIN |
| **Google Asia Pacific Pte Ltd** (contracted, billed in USD) | **0%** | Only if you have a **valid GSTIN** on file (since Feb 1, 2025) |
| **Google Asia Pacific** (no GSTIN) | **18%** | Until you add a valid GSTIN |

### Applicable SAC / HSN Codes

| Code | Description | GST | When to Use |
|:---|:---|:---:|:---|
| **SAC 998315** | Hosting & IT infrastructure provisioning (cloud / managed services) | 18% | **Primary code** for Google Cloud / Gemini API usage |
| SAC 998319 | Other IT services (data storage / processing, misc.) | 18% | Fallback if 998315 doesn't fit |
| SAC 997331 | Licensing — right to use computer software | 18% | Software licence components |
| HSN 8523 | Pre-developed software on physical medium / encryption key | 18% | ❌ **Not applicable** to SaaS / cloud (boxed software only) |

---

## 5. Claiming Input Tax Credit (ITC)

| Step | Action |
|:---:|:---|
| **1** | Ensure your **GSTIN** is registered and active on GST portal |
| **2** | Google Cloud India invoices show **CGST 9% + SGST 9%** (intra-state) or **IGST 18%** (inter-state) with SAC code |
| **3** | Match invoice in **GSTR-2B** (auto-populated from Google's e-invoice / B2B filing) |
| **4** | Claim ITC in **GSTR-3B** (monthly) or **GSTR-1** (if applicable) |
| **5** | Retain invoice + contract for audit (minimum **6 years**) |

> ⚠️ **Google Asia Pacific (Singapore entity):** Invoice is in USD, 0% GST (with GSTIN). You **cannot claim Indian ITC** because no Indian GST was charged. This is a cross-border service — treat as imported service under **Reverse Charge Mechanism (RCM)** if applicable, or simply no GST if the service is consumed outside India's taxable territory.

> ⚠️ **Consumer AI Pro / Ultra (Google One):** Billed by Google Cloud India. 18% GST is **included** in the listed INR price (₹1,950 / ₹6,500 / ₹19,500 are GST-inclusive). For personal use, **no ITC claim** (not a business expense). For business use under a company GSTIN, ITC is claimable.

---

<div align="center">

<sub>*Document generated Dec 10, 2026 · Sources: Google Cloud India pricing, GST Council notifications, SAC/HSN classification guidelines*</sub>

</div>   

AI credits let you keep using AI models and features when you hit a plan usage limit. AI credits are valid for 1 year.

## 3. Gemini Nano Banana 3 — Full Specification

<sub>AI and ML > Gemini Platform > Models</sub>

| | |
|:---|:---|
| **Model ID** | `gemini-nano-banana-3` |
| **Launch Stage** | GA |
| **Release Date** | December 8, 2026 |
| **Endpoint** | `locations/global` only |

### Overview

Gemini Nano Banana 3 is Google's **flagship multimodal image generation and editing model** on the Gemini platform. It supports output resolutions up to **8K (~67 MP)**, custom `WIDTHxHEIGHT` pixel dimensions, direct upsampling, binary mask editing, built-in RGBA transparency and layer decomposition, editable layered SVGs, and the stateful Interactions API.

### Key Behavioral Specifications

| Specification | Detail |
|:---|:---|
| **Input token limit** | 131,072 tokens per request |
| **Output token limit** | 65,536 tokens per request |
| **Endpoint** | Global only (`locations/global`) |
| **Data residency** | ✅ Supported |
| **CMEK** | ✅ Supported |
| **`thinkingConfig.includeThoughts`** | Defaults to `false` |
| **Unsupported parameters** | `temperature`, `topP`, `topK`, `seed`, `logprobs`, `responseLogprobs` → HTTP 400 `INVALID_ARGUMENT` |

> ⚠️ **Note:** "Deploy example app" requires a Google Cloud project with billing and the Gemini platform API enabled.

### Modalities

| Text | Image | Audio | Video |
|:---:|:---:|:---:|:---:|
| In + Out | In + Out | ❌ | In only |

### Capabilities

| Capability | | Capability | |
|:---|:---:|:---|:---:|
| Thinking | ✅ | Structured output | ✅ |
| System instructions | ✅ | Context caching (implicit) | ✅ |
| RAG Engine | ✅ | Tuning | ✅ |
| Image gen (incl. from video) | ✅ | Multi-turn editing | ✅ |
| Interleaved images + text | ✅ | Direct upsampling | ✅ |
| Binary mask editing | ✅ | RGBA transparency + layers | ✅ |
| Editable layered SVG | ✅ | C2PA Content Credentials | ✅ |
| Virtual try-on | ✅ | Person generation | ✅ |

### Supported APIs

| GenerateContent | Interactions | Live API | Count Tokens | Chat Completions |
|:---:|:---:|:---:|:---:|:---:|
| ✅ | ✅ | ❌ | ✅ | ❌ |

### Consumption Options

| Provisioned Throughput | Batch | PayGo (Std/Priority) | Deferred | Fixed Quota |
|:---:|:---:|:---:|:---:|:---:|
| ✅ | ✅ | ✅ | ✅ | ✅ |

### Input Size Limits

| API / Source | Limit |
|:---|:---|
| GenerateContent API (compressed) | 500 MiB |
| Interactions API (sync/stream, compressed) | 256 MiB |
| Interactions API (deferred, uncompressed) | 9.75 MiB |
| Interactions URI limit | Up to 100 distinct `gs://` URIs per request |

### Technical Specifications — Image

| Parameter | Value |
|:---|:---|
| **Maximum images per prompt** | **14** (hard limit for direct upsampling and console) |
| Maximum inline part size (GenerateContent) | 256 MB |
| Maximum file size (Cloud Storage) | 2 GiB − 500 KiB |
| Maximum file size (public HTTP/HTTPS URLs) | 15 MiB |
| Maximum file size (console local upload) | 7 MiB inline (up to 50 MiB staged) |
| Maximum file size (console Drive import) | 7 MB (10 MB total) |
| Maximum output images per prompt | Limited to 65,536 output tokens |
| **Supported aspect ratios** | 1:1, 3:2, 2:3, 3:4, 1:4, 4:1, 4:3, 4:5, 5:4, 1:8, 8:1, 9:16, 16:9, 21:9 |
| **Supported resolutions** | 1K (default), 2K, 4K, **8K (~67 MP)**, custom W×H (~512² to ~2048²) |
| Supported output formats | PNG, JPEG, layered SVG (`task = SVG_LAYERING`) |
| Supported input MIME types | `image/png`, `image/jpeg`, `image/webp`, `image/heic`, `image/heif` |

### Technical Specifications — Text

| Parameter | Value |
|:---|:---|
| Maximum files / pages per prompt | Bounded by 131,072-token context |
| Maximum inline part size (GenerateContent) | 256 MB |
| Maximum file size (Cloud Storage) | 2 GiB − 500 KiB |
| Maximum file size (public URL) | 15 MiB |
| Maximum file size (console local) | 7 MiB inline / 50 MiB staged |
| Maximum file size (console Drive) | 7 MB (10 MB total) |
| Supported MIME types | `application/pdf`, `text/plain` |

### Technical Specifications — Video

| Parameter | Value |
|:---|:---|
| **Maximum input video files per prompt** | **10** |
| Maximum YouTube URLs per prompt | 1 |
| Maximum video length (without audio) | ~25 minutes |
| Maximum inline part size (GenerateContent) | 256 MB |
| Maximum file size (Cloud Storage) | 2 GiB − 500 KiB |
| Maximum file size (public URL) | 15 MiB |
| Supported MIME types | `video/x-flv`, `video/quicktime`, `video/mpeg`, `video/mp4`, `video/webm`, `video/wmv`, `video/3gpp` |

### Parameter Defaults

| `candidateCount` | `temperature` | `topP` | `topK` | `seed` | `logprobs` |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 | Not supported | Not supported | Not supported | Not supported | Not supported |

### Supported Regions

| Service | Region |
|:---|:---|
| Model availability | `global` |
| Provisioned Throughput | `global` |
| Standard PayGo | `global` |
| Priority PayGo | `global` |

### Security Controls

| Control | Online | Caching | Batch |
|:---|:---:|:---:|:---:|
| Data residency | ✅ | ✅ | ✅ |
| CMEK | ✅ | ✅ | ✅ |
| VPC-SC | ✅ | ✅ | ✅ |
| AXT | ✅ | ✅ | ✅ |

### Output Resolution Tiers

> Output images are metered by resolution tier. PNG and JPEG outputs consume the same token count at each tier.

| Tier | Area | Output Tokens | Recommended Use |
|:---|:---|:---:|:---|
| **1K** (default) | ~1 MP | 1,120 | Fast iterations, drafts, thumbnails |
| **2K** | ~4 MP | 1,680 | Dense text, multilingual typography, UI mockups |
| **4K** | ~16 MP | 3,780 | Commercial assets, print layouts, hero visuals |
| **8K** | ~67 MP | 11,340 | Large-format, architectural, UHR renders |

**Billing rules for custom dimensions:**

- ≤ ~1024×1024 (~1 MP) → billed at **1K tier**
- Up to ~2048×2048 (~4.2 MP) → billed at **2K tier**

### Multi-Layer and Upsampling Billing

| Scenario | Billing Rule |
|:---|:---|
| **Raster layer decomposition** | Each layer billed separately at its resolution tier. *Example:* 4 layers × 2K = 4 × 1,680 = **6,720 tokens** |
| **Editable layered SVG** (`task = "SVG_LAYERING"`) | Each active-turn raster layer billed. Flattened PNG: **0 tokens**. Unchanged uploads: **0 tokens**. SVG XML: text tokens |
| **Direct upsampling** (`task = "UPSCALE"`) | Billed at output tier; **0 thinking tokens**. *Example:* upscale to 2048² → 2K tier (1,680 tokens) |

> ℹ️ Additional charges apply for input/output tokens from text, thinking, internal tool calls, and video modalities.

### Input Media Resolution Token Budgets (`mediaResolution`)

| Modality | LOW | MEDIUM | **HIGH** (default) | ULTRA_HIGH |
|:---|:---:|:---:|:---:|:---:|
| Image (per image) | 70 | 280 | **1,120** | 2,240 |
| Video (per frame @ 1 FPS) | **70** | 70 | 280 | 280 |
| Document / PDF (per page) | 1,120 | 1,120 | 1,120 | 1,120 |

### Next Steps

| Task | Reference |
|:---|:---|
| Authenticate and generate your first image | [Develop with Gemini Nano Banana 3](https://cloud.google.com/vertex-ai/docs) |
| Generate images and write outputs to Cloud Storage | [Generate images with Gemini](https://cloud.google.com/vertex-ai/docs) |
| Upscale images to 2K, 4K, or 8K | [Upscale images with Gemini](https://cloud.google.com/vertex-ai/docs) |
| Apply localized edits with binary masks | [Edit images with binary masks](https://cloud.google.com/vertex-ai/docs) |
| Create RGBA cutouts and decomposed raster layers | [Generate transparent images and layers](https://cloud.google.com/vertex-ai/docs) |
| Produce layered SVGs with live text | [Generate editable layered SVGs](https://cloud.google.com/vertex-ai/docs) |
| Improve prompt quality and visual fidelity | [Gemini image generation best practices](https://cloud.google.com/vertex-ai/docs) |
| Review operational constraints | [Gemini image generation limitations](https://cloud.google.com/vertex-ai/docs) |
| Plan dedicated capacity and burndown ratios | [Provisioned Throughput for Gemini Nano Banana models](https://cloud.google.com/vertex-ai/docs) |

---

> 💰 INR consumer prices are Google's official India pricing (not a direct FX conversion of the US price).

---

## 4. Text-to-Image Model Comparison

| Model | Max Resolution | Fidelity / Cinematic | Geometry Accuracy | Text Rendering | Price (USD) | INR | GBP | AED |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|
| **Nano Banana Pro**<br>`gemini-3-pro-image` | 4096² (4K, 17 MP) | **Best-in-class** studio-quality, reasoning-enhanced | Excellent; 14-ref consistency | Very good (94%) | $0.134 (1K/2K)<br>$0.24 (4K) | ₹12.40 / ₹22.20 | £0.103 / £0.185 | AED 0.49 / 0.88 |
| **Nano Banana 3**<br>`gemini-nano-banana-3` | Up to 8K (~67 MP) | High; object-level editing, RGBA, layers | Very good; precise mask editing | Good | From ~$0.034 (1K)<br>~$0.113 (4K)<br>~$0.340 (8K) | From ~₹3.15 | From ~£0.026 | From ~AED 0.13 |
| **Nano Banana 2**<br>`gemini-3.1-flash-image` | 4096² (4K) | Good; conversational multi-turn | Good | Good; weaker on dense type | $0.045 (0.5K) → $0.151 (4K) | ₹4.16 → ₹13.97 | £0.035 → £0.116 | AED 0.17 → 0.55 |
| **Nano Banana 2 Lite**<br>`gemini-3.1-flash-lite-image` | 1K | Moderate; latency-optimized | Moderate | Moderate | $0.0336 (1K) | ₹3.11 | £0.026 | AED 0.12 |

> ℹ️ Nano Banana Pro supports up to **14 reference inputs** for character/scene consistency.

---

## 5. Output Render Quality Comparison

### Arena Elo Rankings *(Artificial Analysis T2I, Aug 2026)*

| Model | Elo | Rank |
|:---|:---:|:---:|
| Nano Banana 2 *(used by AI Ultra consumer)* | ~1262 | **#3** |
| **Nano Banana Pro** *(Enterprise)* | ~1219–1232 | **#4–5** |

> ⚠️ **Critical distinction:** Google AI Ultra (consumer) uses **Nano Banana 2**, NOT Nano Banana Pro.

### Side-by-Side Render Quality

| Dimension | NB Pro (Std) | NB Pro (Batch) | AI Ultra 5× |
|:---|:---|:---|:---|
| **Geometry / structural accuracy** | **Best** — crisp ridge geometry, correct scale, stable lighting | **Same** | Good (NB2 level) |
| **Cinematic atmosphere / mood** | Good — editorial restraint | Same | Good — theatrical, stylised |
| **Photorealism (skin, fabric)** | Very good — "most naturalistic" | Same | Very good — clean tones |
| **Native resolution** | **4K (4096², 17 MP)** | Same | 4K (via NB2) |
| **Micro-texture at 4K** | Retains pores, weave, foliage @ 150% | Same | Retains at 4K |
| **Determinism (seed + steps)** | ✅ Full control | ✅ Full control | ❌ No control |
| **Watermark (India)** | ❌ None | ❌ None | ✅ **Visible** |
| **Multi-reference consistency** | Up to **14 refs** | Same | Limited |
| **Text rendering in image** | 94% accuracy | Same | Good |

### Quality Verdict

| Priority | Winner | Rationale |
|:---|:---|:---|
| **Deterministic geometry** *(absolute requirement)* | **NB Pro Enterprise** | Crisp ridge geometry, correct scale, stable lighting, consistent edge detail |
| **Cinematic mood / atmosphere** | **NB Pro Enterprise** | Editorial restraint with strong lighting control |
| **Raw photorealism (close-up)** | **NB Pro Enterprise** | "Most naturalistic" — refined skin, hair, editorial feel |
| **Resolution ceiling** | **NB Pro Enterprise** | 17 MP native 4K |
| **Reproducibility** | **NB Pro Enterprise** | Full seed + step control |
| **No watermark (India)** | **NB Pro Enterprise** | AI Ultra applies visible watermark |

---

## 6. Per-Image Cost (Global Standard Rate)

| Model | Tier | USD | INR | GBP | AED |
|:---|:---|:---:|:---:|:---:|:---:|
| **Nano Banana Pro** | 1K / 2K | $0.134 | ₹12.40 | £0.103 | AED 0.49 |
| **Nano Banana Pro** | 4K | $0.24 | ₹22.20 | £0.185 | AED 0.88 |
| **Nano Banana Pro** | Batch 1K/2K | $0.067 | ₹6.20 | £0.052 | AED 0.25 |
| **Nano Banana Pro** | Batch 4K | $0.12 | ₹11.10 | £0.092 | AED 0.44 |
| **Nano Banana 2** | 1K | $0.067 | ₹6.20 | £0.052 | AED 0.25 |
| **Nano Banana 2** | 2K | $0.101 | ₹9.34 | £0.078 | AED 0.37 |
| **Nano Banana 2** | 4K | $0.15 | ₹13.88 | £0.115 | AED 0.55 |
| **Nano Banana 2** | Batch 1K | $0.034 | ₹3.15 | £0.026 | AED 0.13 |
| **Nano Banana 2** | Batch 4K | $0.05 | ₹4.63 | £0.038 | AED 0.18 |
| **Nano Banana 2 Lite** | 1K | $0.034 | ₹3.15 | £0.026 | AED 0.13 |
| **Nano Banana 2 Lite** | Batch | $0.017 | ₹1.57 | £0.013 | AED 0.06 |

> 🔴 All Imagen 4 tiers are **discontinued as of June 30, 2026**. Nano Banana Pro is the direct replacement.

---

## 7. LLM Token Rates (Per 1 Million Tokens)

### Standard (Input / Output)

| Model | USD In | INR In | GBP In | AED In | USD Out | INR Out | GBP Out | AED Out |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Gemini 4 Argon** (Pro) | $4.00 | ₹370.00 | £3.08 | AED 14.69 | $20.00 | ₹1,850 | £15.38 | AED 73.45 |
| **Gemini 4 Neon** | $3.00 | ₹277.50 | £2.31 | AED 11.02 | $15.00 | ₹1,387.50 | £11.53 | AED 55.09 |
| **Gemini 3.8 Flash Cyber** | $1.50 | ₹138.75 | £1.15 | AED 5.51 | $7.50 | ₹693.75 | £5.77 | AED 27.54 |
| **Gemini 3.8 Flash** | $0.75 | ₹69.38 | £0.58 | AED 2.75 | $3.75 | ₹346.88 | £2.88 | AED 13.77 |
| **Gemini 3.5 Flash-Lite** | $0.30 | ₹27.75 | £0.23 | AED 1.10 | $2.50 | ₹231.25 | £1.92 | AED 9.18 |
| **Gemini 3.1 Pro Preview** | $2.00 | ₹185.00 | £1.54 | AED 7.35 | $12.00 | ₹1,110 | £9.23 | AED 44.07 |
| **Gemini 2.5 Pro** | $1.25 | ₹115.63 | £0.96 | AED 4.59 | $10.00 | ₹925.00 | £7.69 | AED 36.73 |

> ℹ️ Gemini 4 Argon: From Dec 1, 2026 (intro was $2/$0.10/$10). Gemini 3.8 Flash: Intro until Dec 31, 2026 → $1.50/$7.50 from Jan 2027.

### Cached Input (Per 1M Tokens)

| Model | USD | INR | GBP | AED |
|:---|:---:|:---:|:---:|:---:|
| Gemini 4 Argon | $0.20 | ₹18.50 | £0.154 | AED 0.74 |
| Gemini 4 Neon | $0.15 | ₹13.88 | £0.115 | AED 0.55 |
| Gemini 3.8 Flash Cyber | $0.15 | ₹13.88 | £0.115 | AED 0.55 |
| Gemini 3.8 Flash | $0.075 | ₹6.94 | £0.058 | AED 0.28 |
| Gemini 3.5 Flash-Lite | $0.03 | ₹2.78 | £0.023 | AED 0.11 |
| Gemini 3.1 Pro Preview | $0.20 | ₹18.50 | £0.154 | AED 0.74 |
| Gemini 2.5 Pro | $0.125 | ₹11.56 | £0.096 | AED 0.46 |

---

## 8. Cost for 1,000 Cinematic 4K Images / Month

| Option | USD | INR | GBP | AED | Verdict |
|:---|:---:|:---:|:---:|:---:|:---|
| **NB Pro Enterprise (Standard)** | $240 | ₹22,200 | £184.51 | AED 881.40 | Best quality + API control + determinism |
| **NB Pro Enterprise (Batch/Flex)** | $120 | ₹11,100 | £92.26 | AED 440.70 | Same quality, slower turnaround |
| **Google AI Ultra 5× (consumer)** | ~$70.27 | ₹6,500 | ~£54.02 | ~AED 258.02 | No API, no seed control, watermark |

---

## 9. Consumer Subscription Plans

| Plan | USD/mo | INR/mo | GBP/mo | AED/mo | Storage | Image Cap (5 hr) | Reset |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---|
| **Google AI Pro** | $19.99 | ₹1,950 | £15.37 | AED 73.41 | 5 TB | ~100 images | 5 hr rolling |
| **Google AI Ultra (5×)** | $99.99 | ₹6,500 | £76.87 | AED 367.21 | 20 TB | ~1,000 images | 5 hr rolling |
| **Google AI Ultra (20×)** | $199.99 | ₹19,500 | £153.73 | AED 734.42 | 30 TB | ~1,000 images | 5 hr rolling |

> ⏱️ **Waiting interval:** All tiers use the same **5-hour rolling window** for compute-based limits, which then resets against a **weekly cap** (7 days). There is no "waiting interval between tiers" — the difference is the ceiling, not the cadence.

---

## 10. Three Billing Models Compared

| | **Enterprise (Pay-as-you-go)** | **Enterprise (Seat-based)** | **Consumer AI Pro / Ultra** |
|:---|:---|:---|:---|
| **Billing model** | Per token / image / second | Per user/mo + overage | Flat monthly, usage caps |
| **Image generation** | NB Pro: $0.24 (4K) | Included in seat quota | AI Pro: ~100/5hr; Ultra: ~1,000/5hr |
| **LLM access** | Argon: $4/1M in | Included in seat quota | AI Pro: 4× free; Ultra: 5×–20× free |
| **Video (Veo)** | Pay per second | Included in seat quota | Ultra: 10K–25K Flow credits |
| **Storage** | $5/GiB/mo | 25–75 GiB/seat included | 5 / 20 / 30 TB |
| **India price** | Pay-as-you-go (USD) | Business ₹2,200 · Std ₹3,100 · Plus ₹5,200 | Pro ₹1,950 · Ultra ₹6,500 / ₹19,500 |
| **Best for** | Production, API, deterministic control | Governance, SSO, DLP | Individual creators |
| **3-Year Savings Plan** | ✅ | ✅ | ❌ N/A |

---

## 11. Gemini Enterprise App vs. Imagen Models Estimator

> The Imagen Models estimator (deprecated) is a **subset** of the Gemini Enterprise app estimator. Both bill on identical per-token/per-image rates.

| Meter | Imagen Estimator | Enterprise App |
|:---|:---:|:---:|
| Image generation (Imagen 3/4, Nano Banana Pro/Flash) | ✅ | ✅ |
| Image editing / upscaling / captioning / VQA | ✅ | ✅ |
| LLM tokens (Argon, Flash, Flash Cyber, Flash Lite, Pro) | ❌ | ✅ |
| Video generation (Veo 2, Veo 3 Fast) | ❌ | ✅ |
| Search grounding (1P/3P, enterprise web) | ❌ | ✅ |
| Embedding model queries | ❌ | ✅ |
| Compute (vCPU, memory) + Storage (GiB) | ❌ | ✅ |
| Model Armor / SCC Premium (security) | ❌ | ✅ |
| 3-Year Flexible Savings Plan discount | ✅ | ✅ |

---

## 12. Higher-Quality Alternative Models (Cloud)

| Model | Why It's Better | Deployment |
|:---|:---|:---|
| **Nano Banana Pro** (Google) | 4K native, 14-ref composition, reasoning-enhanced | Gemini API / Vertex AI |

---

## 13. Final Recommendation

| Use Case | Best Option | Monthly Cost (1,000 4K images) |
|:---|:---|:---|
| **Production cloud (quality-first)** | Nano Banana Pro via Enterprise **(Batch)** | $120 / ₹11,100 / £92.26 / AED 440.70 |
| **Production cloud (quality + speed)** | Nano Banana Pro via Enterprise **(Standard)** | $240 / ₹22,200 / £184.51 / AED 881.40 |
| **Individual / occasional use** | Google AI Ultra 5× (consumer) | ₹6,500/mo flat |

---

<div align="center">

### ✦ Primary Recommendation

**NB Pro Enterprise (Batch tier)** for deterministic geometry + cinematic realism.

</div>

---

<sub>*Document generated Dec 10, 2026 · Sources: Google Cloud Vertex AI docs, Gemini API release notes, Artificial Analysis T2I Arena*</sub>   

<div align="center">

# Partner Models — Managed APIs on Gemini Platform

**Version:** 1.0 · **Date:** December 10, 2026 · **Scope:** Model Garden (MaaS) · Gemini Enterprise

</div>

---

## <sub>TABLE OF CONTENTS</sub>

1. [Partner Model Catalog](#1-partner-model-catalog)
2. [Evaluation via Gemini Connectors](#2-evaluation-via-gemini-connectors)
3. [Governance & Security Controls](#3-governance--security-controls)
4. [Postman Workspace — Step-by-Step](#4-postman-workspace--step-by-step)

---

## 1. Partner Model Catalog

_________________________________________________________________________________________
[Reference 1-click Postman API Workspace Collections - View](https://bit.ly/3To4cur)
_________________________________________________________________________________________

> **Legend:** GA = Generally Available · Preview = Research Preview · Deprecated = EOL scheduled

### 🟦 OpenAI

| Model | Modality | Status | Key Capability |
|:---|:---|:---:|:---|
| **GPT 6.2 Astra** | Language, Vision | GA | High-capability; complex coding, template-following deliverables |
| **GPT 6.2 Sol** | Language, Vision | GA | Fast, versatile; feature implementation, debugging, code review, recurring workflows |
| **GPT 6.0 Astra** | Language, Vision | Preview | Highest-capability; complex multi-step reasoning, difficult engineering, long-horizon agents |
| **GPT 6.1 Sol** | Language, Vision | Preview | Flagship; autonomous coding, agentic tool orchestration, complex analytical workloads |
| **GPT 6.1 Terra** | Language, Vision | GA | High-throughput, cost-balanced; general enterprise, high-volume automation |
| **GPT 6.0 Luna** | Language, Vision | GA | Low-latency; fast interactive coding assistants, latency-sensitive enterprise |

### 🟩 Meta (Muse)

| Model | Modality | Status | Key Capability |
|:---|:---|:---:|:---|
| **Muse Wonder 1.0** | Language, Vision | Preview | High-capability reasoning; complex SWE, long-horizon agentic, multi-step coding, computer use |
| **Muse Spark 1.3** | Language, Vision | Preview | Agentic workflows, competitive coding; built-in MCP tool calling, 1M-token context |
| **Muse Ember 1.1** | Language, Vision | Preview | Efficient multilingual; high-volume agent tasks, tool calls, routing, structured extraction, 1M ctx |
| **Muse Ember 1.0** | Language, Vision | Preview | Efficient reasoning; tool calls, coding subtasks, routing, extraction, 1M ctx |

### 🟥 xAI (Grok)

| Model | Modality | Status | Key Capability |
|:---|:---|:---:|:---|
| **Grok 4.7** | Language | GA | High-capability; coding + knowledge work, longer task persistence, self-checking |
| **Grok 4.6** | Language | GA | High-capability; coding, agentic tasks, knowledge work |
| **Grok 4.3** | Language | Preview | High-performance |
| **Grok 4.20 (Reasoning)** | Language | Preview | Low hallucination; document understanding, long-horizon agentic tool calling |
| **Grok 4.20 (Non-reasoning)** | Language | Preview | Low hallucination; latency-sensitive (customer support, categorization) |

### 🟪 Anthropic (Claude)

| Model | Modality | Status | Key Capability |
|:---|:---|:---:|:---|
| **Claude Opus 5.5** | Language, Vision | GA | Most advanced Opus; long-running agents, coding + professional work improvements |
| **Claude Opus 5** | Language, Vision | GA | High-intelligence; coding, agents, professional work |
| **Claude Sonnet 5.5** | Language, Vision | GA | Coding, agents, professional work at scale |
| **Claude Sonnet 5** | Language, Vision | GA | Coding, agents, professional work at scale |
| **Claude Haiku 5.5** | Language, Vision | GA | High-performance, cost-effective; coding, sub-agents, latency-sensitive at scale |
| **Claude Fable 5.2** | Language, Vision | GA | Technical + scientific work; coding and finance |
| **Claude Fable 5.1** | Language, Vision | GA | Autonomous knowledge work; long-running, complex, asynchronous tasks |
| **Claude Fable 5** | Language, Vision | GA | Autonomous knowledge work; complex multi-day projects |
| **Claude Opus 4.8** | Language, Vision | GA | Deeper reasoning for enterprise workflows |
| **Claude Opus 4.7** | Language, Vision | GA | Industry leader; coding, agents, computer use, enterprise |
| **Claude Sonnet 4.6** | Language, Vision | GA | Frontier intelligence at scale; coding, agents, enterprise |
| **Claude Opus 4.6** | Language, Vision | GA | Industry leader; coding, agents, computer use, enterprise |
| **Claude Opus 4.5** | Language, Vision | **Deprecated** | Industry leader; coding, agents, computer use, enterprise |
| **Claude Haiku 4.5** | Language, Vision | GA | High-performance; speed + cost efficiency for free products, high-volume UX |
| **Claude 3.5 Sonnet v2** | Language, Vision | GA | Real-world SWE, agentic; same price/speed as predecessor |
| **Claude 3.5 Sonnet** | Language | GA | Outperforms 3 Opus; mid-tier speed + cost |

### 🟨 AI21 Labs (Jamba)

| Model | Modality | Status | Key Capability |
|:---|:---|:---:|:---|
| **Jamba 1.5 Large** | Language | Preview | Superior quality, high throughput, competitive pricing |
| **Jamba 1.5 Mini** | Language | Preview | Balanced quality, throughput, low cost |

### 🟧 Mistral

| Model | Modality | Status | Key Capability |
|:---|:---|:---:|:---|
| **Mistral Medium 3** | Language | GA | Versatile; programming, math reasoning, long documents, summarization, dialogue |
| **Mistral OCR (25.05)** | Language, Vision | GA | OCR API; document understanding (media, text, tables, equations) |
| **Mistral Small 3.1 (25.03)** | Language | GA | Multimodal, extended context |
| **Codestral 2** | Language, Code | GA | Code generation; high-precision FIM completion, shared instruction + completion endpoint |

---

## 2. Evaluation via Gemini Connectors

> Partner models are evaluated **inside Gemini** using the **Connector framework** — a governed gateway that mediates all API traffic between your project and the upstream model provider.

### Connector Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│ GEMINI ENTERPRISE PROJECT │
│ │
│ ┌───────────┐ ┌──────────────┐ ┌─────────────────────────┐ │
│ │ Agent / │────▶│ Connector │────▶│ Partner Model API │ │
│ │ Workflow │ │ (Gateway) │ │ (MaaS Endpoint) │ │
│ └───────────┘ └──────────────┘ └─────────────────────────┘ │
│ │ │ │
│ │ ▼ │
│ │ ┌─────────────────┐ │
│ │ │ Governance │ │
│ │ │ ┌───────────┐ │ │
│ │ │ │ MCP │ │ │
│ │ │ │ Allowlist │ │ │
│ │ │ │ Blocklist │ │ │
│ │ │ │ CIDR │ │ │
│ │ │ │ Firewall │ │ │
│ │ │ │ Rate Limit│ │ │
│ │ │ │ Content │ │ │
│ │ │ │ Usage │ │ │
│ │ │ └───────────┘ │ │
│ │ └─────────────────┘ │
└─────────────────────────────────────────────────────────────────────────┘
```

### Connector Configuration Reference

| Control | Type | Description | Example |
|:---|:---|:---|:---|
| **MCP (Model Context Protocol)** | Protocol | Standardized tool-calling interface for partner models with built-in MCP support (e.g., Muse Spark 1.3) | `mcp.enabled: true`, `mcp.tools: ["web_search", "code_exec"]` |
| **API Endpoint** | Network | Fully-qualified upstream URL for the partner model MaaS endpoint | `https://partner-ai.googleapis.com/v1/models/gpt-6.2-astra` |
| **Allowlist** | Access | IP ranges or service accounts permitted to invoke the connector | `allow: ["projects/my-proj/serviceAccounts/agent@"]` |
| **Blocklist** | Access | Explicit deny rules (override allowlist) | `block: ["projects/rival-proj/**"]` |
| **CIDR** | Network | Source IP ranges permitted to reach the connector | `cidr_allow: ["10.0.0.0/8", "172.16.0.0/12"]` |
| **Firewall** | Network | VPC-SC / network-level egress restrictions to partner endpoint | `vpc_sc: true`, `egress: ["partner-ai.googleapis.com:443"]` |
| **Rate Limit** | Throttle | Requests per minute / token per minute ceiling | `rpm: 600`, `tpm: 1_000_000` |
| **Content Parsing** | Transform | Schema validation, PII redaction, format normalization before/after model call | `parsing: {input: "json_schema", output: "pii_redact"}` |
| **Usage Limits** | Quota | Monthly token / request / cost ceiling per connector | `monthly_tokens: 50_000_000`, `monthly_cost_usd: 5000` |

### Evaluating Partner Models Inside Gemini

| Step | Action | Connector Setting |
|:---|:---|:---|
| 1 | Create a **connector resource** scoped to your project | `gcloud ai connectors create --name eval-gpt6 --type partner` |
| 2 | Bind the connector to a specific **model endpoint** | `--endpoint https://partner-ai.googleapis.com/v1/models/gpt-6.2-astra` |
| 3 | Enable **MCP** if the model supports tool calling | `--mcp-enabled --mcp-tools web_search,code_exec` |
| 4 | Set **rate limits** for evaluation bursts | `--rpm 120 --tpm 200000` |
| 5 | Apply **CIDR allowlist** for your eval cluster | `--cidr-allow 10.20.0.0/16` |
| 6 | Configure **content parsing** (input schema + output validation) | `--content-parsing '{"input":"json","output":"pii_redact"}'` |
| 7 | Set **usage limits** to cap eval spend | `--monthly-tokens 10000000 --monthly-cost 500` |
| 8 | Run **A/B eval** across partner models via Gemini's built-in eval harness | `gemini eval --connector eval-gpt6 --benchmark coding,swe,agentic` |

---

## 3. Governance & Security Controls

### Network Layer

| Control | Scope | Implementation |
|:---|:---|:---|
| **VPC-SC** | Project-wide | Restrict egress to partner API IPs only |
| **CIDR Allowlist** | Per-connector | Source IPs permitted to invoke the connector |
| **Firewall Rules** | VPC | Egress rules: `tcp:443` to partner endpoint only |
| **Private Endpoints** | VPC | Private Service Connect to partner API (no public internet) |

### Access Layer

| Control | Scope | Implementation |
|:---|:---|:---|
| **IAM Allowlist** | Service accounts | Only authorized agents/workflows can call connector |
| **IAM Blocklist** | Projects / SA | Explicit deny for untrusted identities |
| **CMEK** | Data at rest | Customer-managed encryption for logs + caches |
| **Audit Logging** | All calls | Cloud Audit Logs → connector invocation events |

### Runtime Layer

| Control | Scope | Implementation |
|:---|:---|:---|
| **Rate Limiting** | Per-connector | RPM / TPM / concurrent request ceiling |
| **Usage Limits** | Monthly | Token + cost hard cap; auto-throttle on breach |
| **Content Parsing** | Per-request | Input schema validation, PII redaction, output format enforcement |
| **Model Armor** | All traffic | SCC Premium scanning for prompt injection, data exfiltration |
| **MCP Tool Allowlist** | Per-model | Restrict which MCP tools the partner model can invoke |

### Example Connector Policy (YAML)

```yaml
connector:
  name: eval-gpt62-astra
  project: my-enterprise-proj
  endpoint: https://partner-ai.googleapis.com/v1/models/gpt-6.2-astra
  protocol: REST
  auth:
    type: SERVICE_ACCOUNT
    key: "projects/my-enterprise-proj/serviceAccounts/connector@my-enterprise-proj.iam.gserviceaccount.com"

network:
  vpc_sc: true
  cidr_allow:
    - "10.20.0.0/16"
    - "172.16.0.0/12"
  egress:
    - host: partner-ai.googleapis.com
      port: 443
      protocol: tcp

access:
  allow:
    - "projects/my-enterprise-proj/serviceAccounts/agent-eval@my-enterprise-proj.iam.gserviceaccount.com"
  block:
    - "projects/legacy-proj/**"

throttle:
  rpm: 600
  tpm: 1_000_000
  concurrent: 50

usage_limits:
  monthly_tokens: 50_000_000
  monthly_cost_usd: 5000
  action_on_breach: THROTTLE  # THROTTLE | BLOCK | ALERT

content_parsing:
  input:
    schema: json
    validate: true
    pii_redact: true
  output:
    schema: json
    pii_redact: true
    max_length: 65536

mcp:
  enabled: true
  tools_allow:
    - web_search
    - code_exec
    - file_read
  tools_block:
    - file_write
    - network_request

model_armor:
  enabled: true
  tier: PREMIUM
  scan_input: true
  scan_output: true   
