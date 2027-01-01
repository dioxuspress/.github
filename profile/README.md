<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dioxuspress/dioxuspress/main/assets/images/logo-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/dioxuspress/dioxuspress/main/assets/images/logo-light.png" />
    <img src="https://raw.githubusercontent.com/dioxuspress/dioxuspress/main/assets/images/logo-light.png" alt="DioxusPress" height="64" />
  </picture>
</p>

<h3 align="center">Pure-Rust Dioxus 0.7 UI Foundation, Fullstack Docs Framework &amp; Rust/AI Showcases</h3>

<p align="center">
  Centered around <strong><code>dioxus-ui</code></strong> (our base component library for Dioxus 0.7) and <strong><code>dioxuspress</code></strong> (the fullstack documentation &amp; community framework built on top of <code>dioxus-ui</code>), alongside standalone pure-Rust open-source case studies.
</p>

<p align="center">
  <a href="https://dxui.dev"><strong>dioxus-ui Showcase (100 Components)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://dioxuspress.dev"><strong>DioxusPress Docs</strong></a>
  &nbsp;·&nbsp;
  <a href="https://dxcraft.dev"><strong>DxCraft Pro Kit</strong></a>
  &nbsp;·&nbsp;
  <a href="https://rustineverything.app"><strong>Rust in Everything</strong></a>
  &nbsp;·&nbsp;
  <a href="https://crates.io/crates/dioxus-shadcn"><strong>crates.io</strong></a>
</p>

---

## Core Architecture

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dioxuspress/.github/main/profile/architecture.dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/dioxuspress/.github/main/profile/architecture.light.svg" />
    <img src="https://raw.githubusercontent.com/dioxuspress/.github/main/profile/architecture.light.svg" alt="DioxusPress and dioxus-ui Core Architecture" width="100%" />
  </picture>
</p>

---

## Core Stack

Our primary maintained libraries, fullstack framework, and zero-fork commercial UI kit:

| Repository / Product | Layer | Highlights | Live / Package |
| :--- | :--- | :--- | :--- |
| [**`dioxus-ui`**](https://github.com/dioxuspress/dioxus-ui) | **Foundation** · MIT UI Library | **100** shadcn/ui-style components for Dioxus 0.7 — headless accessible primitives (`dioxus-shadcn-primitives`), Tailwind CSS v4 styling (`dioxus-shadcn`), and `dxui` source-copy CLI. Works in any Dioxus 0.7 project. | [dxui.dev](https://dxui.dev) · [crates.io](https://crates.io/crates/dioxus-shadcn) |
| [**`dioxuspress`**](https://github.com/dioxuspress/dioxuspress) | **Framework** · MIT Fullstack Engine | Pure-Rust fullstack documentation, blog, podcast &amp; community engine on Dioxus 0.7, Axum &amp; Tantivy. Run as a zero-database `basic` tier single container, or enable OAuth2/Email OTP, forums, annotations &amp; courses. Powers [Rust in Everything](https://rustineverything.app) (87 verified AI model architectures, 38 Rust crate source deep-dives, 12 open courses — 12/12 backed by 66-crate standalone pure-Rust flagships, 71 curated paper showcases &amp; podcasts, and the [`/aigc` Declarative AIGC Showcase](https://rustineverything.app/aigc?lang=en)). | [dioxuspress.dev](https://dioxuspress.dev) · [rustineverything.app](https://rustineverything.app) |
| [**`DxCraft`**](https://dxcraft.dev) | **Commercial Kit** · Zero-Fork over `dioxus-shadcn` | Arc/Linear-grade OKLCH hairline skin, CSS `linear()` springs, 10 AI/Ops components, 8 SaaS blocks, **5 Web WASM + Native Desktop flagship screens**, Fullstack SSR &amp; Desktop starters, plus free read-only Streamable HTTP MCP (`/api/mcp`) — **0 diffs** against crates.io `dioxus-shadcn 0.11.0`. | [dxcraft.dev](https://dxcraft.dev) · [llms.txt](https://dxcraft.dev/llms.txt) |

### Quick Start (`dioxus-ui`)

```bash
# Source-copy workflow via dxui CLI
cargo install dioxus-shadcn-cli
dxui init && dxui add button dialog command

# Or depend directly on the packaged crate
cargo add dioxus-shadcn
```

---

## Standalone Case Studies &amp; Companion Tools

The following repositories are **independent pure-Rust open-source case studies** (featured in the [Rust in Everything](https://rustineverything.app) portal). They are **not coupled to the `dioxuspress` framework** and can be built, run, or deployed on their own:

| Repository | Domain | Highlights | Live / Case Study |
| :--- | :--- | :--- | :--- |
| [**`rie-train`**](https://github.com/dioxuspress/rie-train) | Pure-Rust DL Training &amp; Fine-Tuning | 9-crate zero-`unwrap()` Burn `0.22.1` + Candle `0.11.0` training workspace (`v0.1`→`v1.0`): PyTorch numerical parity (`<= 1e-6`), `BalancedCheckpointing`, bit-exact atomic resume, `ConvNeXt` transfer, zero-overhead LLM `LoRA`/`DoRA`, custom `.metal` &amp; `CubeCL` fused RMSNorm/SwiGLU/RoPE kernels (`402.7 GB/s` Metal / `250.3 GB/s` L4), `Gated DeltaNet` WY (`1.46×` faster than PyTorch on L4), `BD3-LM`, Toggle-LoRA DPO/GRPO, `1.58-bit BitLinear` QAT &amp; `rie.weights.v1` `0.40 ms` hot-loading — 100% offline-verifiable CI with isolated `metal` / `burn-cuda` / `candle-cuda` features. | [Case Study](https://rustineverything.app/case/rie-train) · [Course](https://rustineverything.app/course/rust-dl-training) |
| [**`rie-agent`**](https://github.com/dioxuspress/rie-agent) | Pure-Rust AI Agent Runtime | 11-crate zero-`unwrap()` autonomous agent workspace (`v0.1`→`v1.0`): `175 MiB/s` single-byte-safe SSE/`<think>` FSM, `99.46%` prefix-stable atomic context, `-pgid` OS sandbox, SQLite WAL + Tantivy + Candle RRF memory, dual-transport MCP (`2025-03-26`), RAII `git worktree` swarm, `8.17 µs` Candle/Burn router, Mondrian conformal `Jev` guardrails &amp; `1.44 ms` BLAKE3 VCR replay — 100% offline-verifiable CI. | [Case Study](https://rustineverything.app/case/rie-agent) · [Course](https://rustineverything.app/course/rust-agent) |
| [**`rie-eval`**](https://github.com/dioxuspress/rie-eval) | Pure-Rust LLM/Agent Evaluation &amp; Guardrails | 3-crate zero-`unwrap()` evaluation &amp; conformal guardrail workspace (`rie-eval-core` zero-ML/async kernel + `rie-eval-jev` Candle `0.11` &amp; Burn `0.22.1 Flex` + `rie-eval` Tokio 4-tier cascade &amp; `5.94 MiB` 7-subcommand CLI): PyTorch L4 parity (`<= 1.49e-7` Jev / `<= 1.11e-16` stats), Mondrian conformal + MAP Platt, `Davidson-BT` (`164 µs`), `Pass@k`/`Pass^k` MVUE, Zhang-Shasha `TEDS`, `Krippendorff's α` &amp; `7.48×` cheaper 10k-item funnel — 100% offline CI. | [Case Study](https://rustineverything.app/case/rie-agent-eval) · [Course](https://rustineverything.app/course/ai-evaluation) |
| [**`rie-rl`**](https://github.com/dioxuspress/rie-rl) | Pure-Rust RL &amp; Hybrid Bridges | 13-crate Burn `0.22.1` + CubeCL `0.11` RL workspace (`v0.1`→`v1.0` DQN/PPO/SAC/AlphaZero/DreamerV3/GRPO/DAPO/Agentic RL, PyTorch parity `<= 1e-5`), plus an `88.6k items/s` Rust RLVR Verifier server (`verl`/`TRL`) and a PyTorch `.safetensors` → `#![no_std]`/`wasm32` edge policy compiler. | [Interactive RL Atlas](https://rustineverything.app/ai/rl?lang=en) · [Case Study](https://rustineverything.app/case/rie-rl) · [Course](https://rustineverything.app/course/rust-rl-burn) |
| [**`knowhub`**](https://github.com/dioxuspress/knowhub) | Production Rust Microservice &amp; Edge Gateway | 3-crate decoupled zero-`unwrap()` Axum `0.8` + Tower `0.5` + SQLx/SeaORM + Rustls `aws-lc-rs` + Tantivy `0.27` NRT + Dioxus `0.7` SSR + Pingora `0.9` edge gateway (`21 MiB` dual-role binary): `957.2 req/s` / P99 `68.09 ms` across 2,000 mixed requests (`0` failures), `1.23 ms` `/readyz` canary failover, `0` Tokio slow polls — 36/36 offline tests &amp; SLO benchmarks. | [Case Study](https://rustineverything.app/case/axum-production-gateway) · [Course](https://rustineverything.app/course/rust-web) |
| [**`ironkv`**](https://github.com/dioxuspress/ironkv) | Pure-Rust Systems &amp; LSM Storage Engine | 4-crate physical-boundary zero-`unwrap()` workspace (`ironkv-proto` `#![no_std]` zero-heap wire + `ironkv-engine` + `ironkv-ffi` `0.464 MiB` `cdylib` + `0.687 MiB` CLI): `24 B` SSO, `1 B` `TinyMutex` + `SeqLock` + `loom 0.7` weak-memory proofs, Chase-Lev compaction (`11.47 ms`), custom `mio` runtime (`0` task leaks), `2.62M ops/s` WAL group-commit, `99.7%` Bloom rejection, `0.405 µs` cached read, `14.65×` NEON/SSE2 SIMD, and `-99` C ABI panic firewall — 47/47 offline tests &amp; `ctypes` verified. | [Case Study](https://rustineverything.app/case/ironkv) · [Course](https://rustineverything.app/course/rust-systems) |
| [**`ferrite`**](https://github.com/dioxuspress/ferrite) | Pure-Rust Quantized LLM Inference Engine | 4-crate physical-boundary zero-`unwrap()` dual-engine workspace (`ferrite-core` zero-ML/async + isolated `ferrite-candle` `0.11` + isolated `ferrite-burn` `0.22.1 Flex` + `ferrite` `Tokio 1.49` `2.81 MiB` 7-subcommand CLI): 15-assertion cloud NVIDIA L4 PyTorch parity (`< 1e-5`, bit-exact `GGUF v3` `5.33×`, `Q4_K vec_dot = 0.0`, Platt `Jev = 3.73e-9`), online `O(d log d)` `FWHT` `QuaRot W4A4` (`+5.90 dB` SQNR, `35.7 µs`), physically compressed `SymmetricInt8KvCache` (`-52.3%`, `4,487 tok/s`), multi-tenant `FP32 LoRA`, lossless speculative rejection sampling (`23.79M draws/s`, `TVD 0.00342`) &amp; bounded multi-tenant serving — 12/12 offline tests in `0.37 s`. | [Case Study](https://rustineverything.app/case/ferrite) · [Course](https://rustineverything.app/course/model-quantization) |
| [**`tessera`**](https://github.com/dioxuspress/tessera) | Pure-Rust Block-Diffusion &amp; Hybrid MoE Engine | 4-crate physical-boundary zero-`unwrap()` dual-engine workspace (`tessera-core` zero-ML/async + isolated `tessera-candle` `0.11` + isolated `tessera-burn` `0.22.1 Flex` + `tessera` `Tokio 1.49` `3.77 MiB` 8-subcommand CLI): 12-metric cloud NVIDIA L4 PyTorch `IEEE-754 FP32` parity (`< 1e-5`, `0.0` prefix-cache drift, `0.0` `Jev` score err, `0` expert/token mismatches), `BD3-LM / Clover` `2L×2L` staircase mask, `Gated DeltaNet` `FP32` log-decay &amp; active-block `Right-Conv`, `BlockCoreset` MoE + hot-swappable `Expert-LoRA`, `LowConfidence` + `visible_close` anti-loop decoding, `Delta=64` `CoW` hybrid state pool (`-99.51%` on `Clover-35B` 16×16K) &amp; `Tokio` `Jev` self-healing gateway — 12/12 offline tests in `0.18 s`. | [Case Study](https://rustineverything.app/case/tessera) · [Course](https://rustineverything.app/course/frontier-arch-finetuning) |
| [**`kinesis`**](https://github.com/dioxuspress/kinesis) | Pure-Rust 5D Spatiotemporal Video Engine | 4-crate physical-boundary zero-`unwrap()` dual-engine workspace (`kinesis-core` zero-ML/async + isolated `kinesis-candle` `0.11` + isolated `kinesis-burn` `0.22.1 Flex` + `kinesis` `Tokio 1.49` `3.83 MiB` 7-subcommand CLI): 10-metric cloud NVIDIA L4 PyTorch `IEEE-754 FP32` parity (`< 1e-5`, `0.0` 3-chunk streaming `CausalConv3d` `conv_cache` drift vs `6.7099` dropped cache, `226.93 µs` Burn Flex native 5D `conv3d` `6.76×` faster than Candle), `4k+1` Causal 3D VAE frame rules, `Flow Shift`, `[T,H,W]` `3D Axial RoPE`, `AdaLN-Zero`, hot-swappable/pre-merged `DiT-LoRA`, `SageAttention` K/V mean-shift, 6D rank-folded 7D Tubelet Unpatchify &amp; `Tokio` bounded-backpressure calibrated `Jev` director — 12/12 offline tests in `0.37 s`. | [Case Study](https://rustineverything.app/case/kinesis) · [Course](https://rustineverything.app/course/video-gen-finetuning) |
| [**`prism`**](https://github.com/dioxuspress/prism) | Pure-Rust 4D Controllable Image Engine | 4-crate physical-boundary zero-`unwrap()` dual-engine workspace (`prism-core` zero-ML/async + isolated `prism-candle` `0.11` + isolated `prism-burn` `0.22.1 Flex` + `prism` `Tokio 1.49` `3.80 MiB` 7-subcommand CLI): 9-gate cloud NVIDIA L4 PyTorch `IEEE-754 FP32` parity (`< 5.1e-6`, `144.43 µs` Burn Flex `Batch=4` `1.72×` faster than Candle, reverse red-gate catching silent untransposed Burn square `Q/K/V/O` at `2.4692`), FLUX dynamic resolution `mu` shift (`1.15`), `ZSNR` (`24.87 dB` DC leak -> `0.0`, `v-pred` `2.22e-16`), 11-bucket `ARB` (`100% -> 0%` poster decapitation), `2D Axial RoPE` Outpaint offset (`2.27e-7` vs `0.3373` squash), `Dual-CFG (s_I, s_T)`, `AdaLN-Zero`, dynamic/pre-merged `DiT-LoRA`, `6D Unpatchify` &amp; `Tokio` calibrated `Jev` auto-resampling studio — 13/13 offline tests in `0.29 s`. | [Case Study](https://rustineverything.app/case/prism) · [Course](https://rustineverything.app/course/image-gen-finetuning) |
| [**`mdsite`**](https://github.com/dioxuspress/mdsite) | Pure-Rust Deterministic SSG &amp; Tokio Preview | 3-crate physical-boundary zero-`unwrap()` workspace (`mdsite-core` zero-`tokio`/`clap` + `mdsite-server` `Tokio` zero-`clap` + `mdsite` `1.73 MiB` 5-subcommand `clap` CLI): `Cow<'_, str>` zero-alloc HTML escaping (`99.0%` hit rate), raw-HTML XSS neutralization, Gregorian leap-year &amp; safe-segment validation, ordered multi-file `path:line` error aggregation, `Arc<TemplateCache>`, `Rayon` `IndexedParallelIterator` builds (`300` posts in `18 ms` / `1,000` posts in `64 ms` at `14,851 posts/s`, `2.22×` speedup, `1T == NT` SHA-256 identical), plus `Tokio` `select!` + `spawn_blocking` preview, `duplex` zero-port tests, `%2e%2e` (`400`) &amp; symlink escape (`403`) defenses — 25/25 offline tests. | [Case Study](https://rustineverything.app/case/mdsite) · [Course](https://rustineverything.app/course/rust-foundations) |
| [**`docmind`**](https://github.com/dioxuspress/docmind) | Pure-Rust Dual-Engine Fine-Tuning Bridge | 4-crate physical-boundary zero-`unwrap()` workspace (`docmind-core` zero-ML/Tokio + isolated `docmind-candle` `0.11` + isolated `docmind-burn` `0.22.1 Flex` + `docmind` `Tokio 1.49` `3.01 MiB` 7-subcommand CLI) completing the **12/12 full-curriculum flagship series (66 crates)**: SHA-256 locked L4 PyTorch `2.14.1` parity (`< 4.8e-6`, `14.22 µs` Burn Flex `Batch=8` `1.45×` faster than Candle, reverse red gates catching untransposed Burn square weights at `0.4293` and missing `lora_alpha/r` at `0.9508`), zero-pickle `74.0 KB` deterministic `.safetensors`, Ch01–Ch09 math audits (`NF4` `4.127 bpp`, `RRF` revoked-clause filter, `CTC`, Assistant-Only `-100`, `Qwen2.5-VL` `96` ViT collisions, `DPO/GRPO`, rank-preserving `T*`), and zero-leak calibrated `Jev` audit gateway — 11/11 offline tests in `0.12 s`. | [Case Study](https://rustineverything.app/case/docmind) · [Course](https://rustineverything.app/course/model-finetuning) |
| [**`dioxus-trace-viewer`**](https://github.com/dioxuspress/dioxus-trace-viewer) | Observability (WASM + Desktop) | Zero-backend Rust `tracing` JSONL &amp; training benchmark waterfall profiler with P50/P95/P99 histograms and anomaly triage. | [Live Profiler](https://dioxuspress.github.io/dioxus-trace-viewer/) · [Case Study](https://rustineverything.app/case/dioxus-trace-viewer) |
| [**`rust-tensor-lens`**](https://github.com/dioxuspress/rust-tensor-lens) | Interactive LLM Lab (WASM) | 100% client-side Rust/WASM lab for RoPE/YaRN extrapolation, INT8/INT4/NF4/1.58-bit quantization, Byte-Level BPE stepping &amp; LLM VRAM budgeting. | [Live Lab](https://dioxuspress.github.io/rust-tensor-lens/) · [Case Study](https://rustineverything.app/case/rust-tensor-lens) |
| [**`rie-grep`**](https://github.com/dioxuspress/rie-grep) | Local AI CLI | Single-binary offline hybrid code search engine: Tantivy 0.27 BM25 + Candle 0.11 (CPU / Apple Metal) dense vectors + RRF fusion, with JSON output for AI Agents &amp; MCP. | [Case Study](https://rustineverything.app/case/rie-grep) |
| [**`SpecDraw`**](https://github.com/specdraw/specdraw) | Pure-Rust Declarative Diagram Engine | 3-crate zero-`unwrap()` engine (`v1.0` + `4.84 MiB` zero-`eval` WASM + Dioxus 0.7 Studio + CLI/MCP): 9 engineering diagram kinds, 33 pure-SVG tech-stack icons, `cosmic-text` shaping (`<= 1.06px`), 8px A* orthogonal routing, 8 geometric lint gates, 3-tone Git semantic diffs &amp; native editable DrawingML `.pptx`/`.pdf`. | [AIGC Showcase](https://rustineverything.app/aigc?lang=en) · [Case Study](https://rustineverything.app/case/specdraw) · [specdraw.dev](https://specdraw.dev) |
| [**`CodeCard`**](https://github.com/yuxuetr/code-card) | Pure-Rust Code Card &amp; Animation Engine | 3-crate zero-`unwrap()` engine (`v0.8` + `3.98 MiB` WASM + Dioxus 0.7 Studio + 11-tool MCP): 199 grammars (`syntect` + `two-face`), 8 pure-vector data-structure docks, `trace.jsonl` zero-hallucination compiler, 32 KB zero-JS animated SVGs, 0-raster PDF, PPTX injection &amp; 60fps Alpha video. | [AIGC Showcase](https://rustineverything.app/aigc?lang=en) · [Case Study](https://rustineverything.app/case/codecard) · [Playground](https://yuxuetr.github.io/code-card/) |

---

## Shared Engineering Baseline

- **Pure-Rust First** — Rust Edition 2024 and Dioxus 0.7 with zero Python/Node runtime dependencies in production binaries.
- **Strict Security &amp; CSP** — Web and WASM apps run cleanly under strict Content-Security-Policy with zero `'unsafe-eval'`.
- **Reliability by Construction** — `cargo clippy --all-targets -- -D warnings` in CI with `unwrap_used` / `expect_used` denied in production code.
- **MIT &amp; Apache-2.0 Licensed** — Open, composable, and self-hostable.

## Community &amp; Governance

- **Contributing**: [Contributing Guide](https://github.com/dioxuspress/.github/blob/main/CONTRIBUTING.md)
- **Code of Conduct**: [Contributor Covenant v2.1](https://github.com/dioxuspress/.github/blob/main/CODE_OF_CONDUCT.md)
- **Security Disclosures**: [Security Policy](https://github.com/dioxuspress/.github/blob/main/SECURITY.md)
