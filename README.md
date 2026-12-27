# Song Nguyệt

> 📖 **[HoloNeuralese Explained — scientific explainer EN/VI / Giải thích khoa học song ngữ](https://song-nguyet.github.io/holoneuralese/explained.html)**
> 📖 **[jko-neuralese Explained — EN/VI](https://song-nguyet.github.io/jko-neuralese-explained.html)**
> 📖 **[quantum-fisher-neuralese Explained — EN/VI](https://song-nguyet.github.io/quantum-fisher-neuralese-explained.html)**
> 📖 **[jepa-neuralese Explained — EN/VI](https://song-nguyet.github.io/jepa-neuralese-explained.html)**
> 📖 **[neuralese-pocket-lab Explained — EN/VI](https://song-nguyet.github.io/neuralese-pocket-lab-explained.html)**
> 📖 **[universal-cognitive-bus Explained — EN/VI](https://song-nguyet.github.io/universal-cognitive-bus-explained.html)**
> 📖 **[neuralese-sdk Explained — EN/VI](https://song-nguyet.github.io/neuralese-sdk-explained.html)**
> 📖 **[axiom-latentshark Explained — EN/VI](https://song-nguyet.github.io/axiom-latentshark-explained.html)**
> 📖 **[category-topos-neuralese Explained — EN/VI](https://song-nguyet.github.io/category-topos-neuralese-explained.html)**
> 📖 **[ads-cft-neuralese Explained — EN/VI](https://song-nguyet.github.io/ads-cft-neuralese-explained.html)**
> 📖 **[sheaf-neuralese Explained — EN/VI](https://song-nguyet.github.io/sheaf-neuralese-explained.html)**
> 📖 **[koopman-neuralese Explained — EN/VI](https://song-nguyet.github.io/koopman-neuralese-explained.html)**
> 📖 **[yang-mills-rg-neuralese Explained — EN/VI](https://song-nguyet.github.io/yang-mills-rg-neuralese-explained.html)**
> 📖 **[neuralese-stego-sspj Explained — EN/VI](https://song-nguyet.github.io/neuralese-stego-sspj-explained.html)**

Building AI agents that run on a phone, experimenting with neuralese — AI exchanging continuous vectors instead of text — and making AI films.

Xây dựng AI agent chạy trên điện thoại, thí nghiệm neuralese — AI trao đổi vector liên tục thay vì chữ — và làm phim bằng AI.

**[Live demo · Xem demo](https://song-nguyet.github.io/)** · **[Android APK · Cài APK](https://github.com/song-nguyet/neuralese-pocket-lab/releases/latest)** · **[Reproduce C01–C04 · Tái lập C01–C04](https://github.com/song-nguyet/song-nguyet.github.io/blob/v5.0.0/REPRO.md)**

Neuralese Baseline 2026 tests whether small language models can pass information through vectors instead of text. The [claims ledger](https://github.com/song-nguyet/song-nguyet.github.io/blob/main/CLAIMS.md) records methods, artifacts, and limits, including negative results. Synthetic models are not empirical evidence, and author reruns are not independent replications.

[What is actually measured](https://github.com/song-nguyet/song-nguyet.github.io/blob/main/MEASURED.md) · [Bản tiếng Việt](https://github.com/song-nguyet/song-nguyet.github.io/blob/main/MEASURED.vi.md) · [Call for independent reproductions](https://github.com/song-nguyet/song-nguyet.github.io/issues/2) · [Zenodo archives](https://github.com/song-nguyet/song-nguyet.github.io/blob/main/zenodo-dois.json)

## Research and tools

- **[song-nguyet.github.io](https://song-nguyet.github.io/)** — Live 8-mode 3D Neuralese observatory (`v6.0.0`), 5-act 1080p film, `NeuraleseBench-v2` leaderboard & real-LLM PWA arena.
- **[universal-cognitive-bus](https://github.com/song-nguyet/universal-cognitive-bus)** (`v1.0.0`) — Multi-slot (`K=3`) 3-LLM Cognitive Bus (`GPT-2 + Qwen2.5 → 30L SmolLM2`, `68.75%` Top-5 across 6 unseen `NeuraleseBench-v2` domains), `16×` MERA + Topos $\mathbf{Sh}_{\neg\neg}(\mathcal{C})$ memory, 30L Split Privacy (2026-12-24 isolated author reruns: `81.25% → 0.0%` raw direct-slot inversion vs. original `100.0% → 0.0%`, `Top-1: 68.75%` retained, `Top-5: 87.5% → 81.25%`; unresolved input-hash discrepancy, direct-slot probe limit — see [C15](https://github.com/song-nguyet/song-nguyet.github.io/blob/main/CLAIMS.md#c15--13-repo-cognitive-bus-k3-multi-slot)) & 3 standalone conference track PDFs.
- **[jko-neuralese](https://github.com/song-nguyet/jko-neuralese)** (`v5.0.0`) — Cross-family 30-layer `Qwen2.5-0.5B → SSPJ → SmolLM2-135M` continuous latent relay, 30L SmolLM2 Latent-CoT adapter, 3-LLM `.safetensors` bridge & Grand Decalogy monograph.
- **[neuralese-sdk](https://github.com/song-nguyet/neuralese-sdk)** (`v4.2.0`; Zenodo archive still `v4.1.0`) — `NTP` frames v0.1–v0.4 (`52`-byte MAC, `76`-byte `HMAC-SHA-256-128`, `76`-byte `ChaCha20-Poly1305` AEAD + `HKDF-SHA-256`, `76`-byte RFC 7748 `X25519` + directional AEAD + epoch ratchet), WebGPU WGSL `@compute` shader, zero-dependency Rust 10-layer CLI, pure-Python codecs/wheel, native `.safetensors` executor, SSPJ firewall proxy v1 (`:17890`) & MCP server.
- **[neuralese-pocket-lab](https://github.com/song-nguyet/neuralese-pocket-lab)** (`v4.0.2`; Zenodo archive still `v4.0.0`) — Offline signed Android APK ([download `v4.0.2`](https://github.com/song-nguyet/neuralese-pocket-lab/releases/download/v4.0.2/Neuralese_Pocket_Lab_v4.0.0.apk), CI-built/archive-inspected, not reinstalled on physical device): 8-mode 60 FPS 3D observatory, 5 embedded LLVM `wasm32` SIMD128 kernels, `NTP/2` + offline `NTP` v0.1–v0.4 frame inspector (pure JS + offline `X25519`, 15 crypto vectors), 30L Split Privacy inspector & local `127.0.0.1:17890` Ollama scanner.

**Roadmap 2027 →** [Neuralese 2027 — From Decalogy to Protocol](https://github.com/song-nguyet/song-nguyet.github.io/blob/main/ROADMAP.md)

## Also building

- **[nemro](https://github.com/song-nguyet/nemro)** — Free, open-source Flutter app for exploring the AI–brain loop without EEG hardware. Bilingual Vietnamese–English, local-first, no tracking.
- **[ai-lab-cockpit](https://github.com/song-nguyet/ai-lab-cockpit)** — One Android cockpit to control Hermes Agent, AI-Scientist-v2, Evolver, OpenHands and Ollama/vLLM from your phone.
- **[emrg](https://github.com/song-nguyet/emrg)** — EMRG, a self-evolving AI agent architecture (fork of [`argszero/emrg`](https://github.com/argszero/emrg)); my branches add Android companions with cryptographically locked pairing and on-phone Termux execution.
- **[voynich-lab](https://github.com/song-nguyet/voynich-lab)** — Reproducible research workbench for the Voynich Manuscript (Beinecke MS 408): frozen data manifest, transcription reconciliation, seeded nulls and pre-registered Phase 2 tests. **No decipherment claim** — `H05` supported, `H06` rejected, `H01`/`H02`/`H07` inconclusive, `H03` unstable, `H04`/`H08` deferred; `HYPOTHESES.md` was committed before the real-data run and raw downloads are not committed.

## The 13-repository Neuralese Ecosystem

<details>
<summary><b>All 13 repositories, 4 trained .safetensors weights, 17 PDFs &amp; benchmark results</b> — click to expand</summary>



Live 8-Mode 3D Observatory, 5-Act 1080p 3D Film, `NeuraleseBench-v2` Leaderboard & Real-LLM PWA Arena: **[song-nguyet.github.io](https://song-nguyet.github.io/)** · **[Signed Android APK (`v4.0.2`)](https://github.com/song-nguyet/neuralese-pocket-lab/releases/download/v4.0.2/Neuralese_Pocket_Lab_v4.0.0.apk)** · **[K=3 3-LLM Cognitive Bus (`.safetensors`)](https://github.com/song-nguyet/universal-cognitive-bus/releases/download/v1.0.0/multi_slot_3llm_cognitive_bus_v6.safetensors)** · **[Qwen2.5→SmolLM2 30L Relay (`.safetensors`)](https://github.com/song-nguyet/jko-neuralese/releases/download/v5.0.0/qwen_to_smollm2_30L_relay.safetensors)** · **[Track A ICLR/NeurIPS PDF](https://github.com/song-nguyet/universal-cognitive-bus/releases/download/v1.0.0/Track_A_ICLR_NeurIPS_Latent_Reasoning_v6.0.pdf)** · **[Track B IEEE S&P PDF](https://github.com/song-nguyet/universal-cognitive-bus/releases/download/v1.0.0/Track_B_IEEE_SP_Latent_Security_v6.0.pdf)** · **[Track C ACT/SIAM PDF](https://github.com/song-nguyet/universal-cognitive-bus/releases/download/v1.0.0/Track_C_ACT_SIAM_Categorical_Physics_v6.0.pdf)** · **[Grand Monograph PDF (`v5.0`)](https://github.com/song-nguyet/jko-neuralese/releases/download/v5.0.0/Post_Language_AI_Unified_Monograph_v5.0.pdf)**

- **[universal-cognitive-bus](https://github.com/song-nguyet/universal-cognitive-bus)** (`v1.0.0`) — Culminating 13th repository: multi-slot (`K=3`) 3-LLM Cognitive Bus (`GPT-2 768-D + Qwen2.5-0.5B 896-D → 30L SmolLM2-135M 576-D`, `31.25%` Top-1 / `68.75%` Top-5 across 6 unseen `NeuraleseBench-v2` domains vs. `0%` / `6.25%` unsupervised Procrustes), `16×` isometric MERA bulk memory gated by Grothendieck Topos $\mathbf{Sh}_{\neg\neg}(\mathcal{C})$ + $SO(3)$ Casimir invariance (`2.72e-16`), and 30-layer post-induction prefix-redacted split privacy (`L26`): original C15 run reported `100.0% → 0.0%` direct-slot inversion; two isolated author reruns on 2026-12-24 reproduced bus utility and checkpoint hash while measuring `81.25% → 0.0%` raw direct-slot inversion (`Top-1: 68.75%` retained, `Top-5: 87.5% → 81.25%`). Because the original report did not hash model/cache inputs, the raw-baseline discrepancy is unresolved, and zeroing the tested slot limits `0.0%` to that direct-slot probe (not a general privacy guarantee — see [C15](https://github.com/song-nguyet/song-nguyet.github.io/blob/main/CLAIMS.md#c15--13-repo-cognitive-bus-k3-multi-slot)).
- **[neuralese-pocket-lab](https://github.com/song-nguyet/neuralese-pocket-lab)** (`v4.0.2`; Zenodo archive still `v4.0.0` via `v4.0.1`) — Offline signed Android APK (zero tracking; `Neuralese_Pocket_Lab_v4.0.0.apk` filename retained under [Release `v4.0.2`](https://github.com/song-nguyet/neuralese-pocket-lab/releases/tag/v4.0.2), CI-built and archive-inspected, not reinstalled on physical device) bundling the 8-mode 60 FPS touch-orbit 3D observatory, 5 embedded LLVM `wasm32` SIMD128 kernels, `NTP/2` `52`-byte packet inspector, offline pure-JS `NTP` v0.1–v0.4 frame inspector (offline `X25519`, 15 crypto vectors, no WebCrypto needed), Kotlin ART bridge, and local `127.0.0.1:17890` proxy / Termux Ollama scanner.
- **[neuralese-sdk](https://github.com/song-nguyet/neuralese-sdk)** (`v4.2.0`; Zenodo archive still `v4.1.0`) — Four `NTP` binary frame versions: v0.1 (`52`-byte custom keyed MAC + `0x03FF` 10-layer witness), v0.2 (`76`-byte `HMAC-SHA-256-128` + `kid` + `basis_id` + 64-packet anti-replay), v0.3 (`76`-byte `ChaCha20-Poly1305` AEAD payload + `HKDF-SHA-256` subkeys + anti-replay), and v0.4 (`76`-byte ephemeral RFC 7748 `X25519` handshake + directional `C2S`/`S2C` AEAD + HKDF epoch ratchet + persistent counter/replay state; unauthenticated if `NEURALESE_PSK_HEX` is unset, not post-quantum; external third-party implementations: `0`). Also bundles in-browser WebGPU WGSL `@compute` shader, zero-dependency 10-Layer Rust CLI (`neuralese-cli`), pure-Python stdlib codecs/wheel, native pure-Rust `.safetensors` (`F32`/`BF16`) executor, SSPJ firewall proxy v1 (`127.0.0.1:17890` with `/v2/ntp2-pack`, `/v2/ntp02-pack`, `/v2/ntp03-pack`, `/v2/ntp03-verify-unpack`, `/v2/ntp04-handshake`, `/v2/ntp04-pack`, `/v2/ntp04-verify-unpack`, `/v2/ntp04-rotate`, `/v1/audit-sanitize`, `/v1/mera-compress`), and `stdio` MCP server. PyPI publication is pending one-time trusted-publisher setup (token fallback available; see [`PYPI.md`](https://github.com/song-nguyet/neuralese-sdk/blob/main/PYPI.md)); the [`v4.2.0` wheel](https://github.com/song-nguyet/neuralese-sdk/releases/download/v4.2.0/neuralese_sdk-4.2.0-py3-none-any.whl) is attached to the release.
- **[category-topos-neuralese](https://github.com/song-nguyet/category-topos-neuralese)** (`v1.0.0`) — Grothendieck presheaf topos subobject classifier $\Omega$ (`729/729` Heyting adjunction triples certified with `0` errors, `7` Boolean Excluded Middle failure witnesses, Lawvere–Tierney $\neg\neg$-sheafification) and simplicial Kan $\infty$-groupoid inner horn-filling ($\Lambda^3_1 \to \Delta^3$ defect `8.38e-16`, $\pi_2$ rogue sphere obstruction filtering).
- **[ads-cft-neuralese](https://github.com/song-nguyet/ads-cft-neuralese)** (`v1.0.0`) — Poincaré $\mathrm{AdS}_3/\mathrm{CFT}_2$ hyperbolic geometry (`PSU(1,1)` invariance `1e-15`), Ryu–Takayanagi geodesic entanglement entropy matching Calabrese–Cardy CFT (`1.37e-4` error), and exact Givens+Haar isometric MERA `16x` bulk KV compression (`8e-16` reconstruction error).
- **[yang-mills-rg-neuralese](https://github.com/song-nguyet/yang-mills-rg-neuralese)** (`v1.0.0`) — Non-Abelian $SO(3)$ lattice gauge theory (exact `0.0` local gauge invariance, Wilson plaquette Rodrigues flow) and 5-octave Kadanoff–Wilson Renormalization Group universality (`-99.9921%` UV stego decay).
- **[quantum-fisher-neuralese](https://github.com/song-nguyet/quantum-fisher-neuralese)** (`v1.0.0`) — Bell–CHSH multipartite entanglement witnesses, task-commuting GKSL Lindblad decoherence firewalls (`2.8284 -> 1.4142 <= 2.0` at `100.0000%` task fidelity), Amari Fisher–Rao geodesics & Helstrom–Holevo Quantum Cramér–Rao Bounds.
- **[koopman-neuralese](https://github.com/song-nguyet/koopman-neuralese)** (`v1.0.0`) — Infinite-dimensional Koopman operator linearization (`EDMD`, `2.97e10×` rollout precision over linear probes) and Lasry–Lions coupled HJB/Fokker–Planck Mean-Field Nash Games for `10,000+` agent swarms.
- **[jko-neuralese](https://github.com/song-nguyet/jko-neuralese)** (`v5.0.0`) — 1D/2D Maas–JKO Wasserstein-2 Kramers tunneling, **cross-family 30-layer `Qwen2.5-0.5B → SSPJ → SmolLM2-135M` continuous latent relay** (`8.33% -> 75.0%` unseen Top-5, `49.71%` stego wipe), **30-layer intra-model `SmolLM2` Latent-CoT adapter** (`50% -> 75%` Top-1, but tying the direct 0-hop readout), and `4.35M`-param 3-LLM `.safetensors` bridge (`99.75%` 2-hop Top-1). C17 corrects the linear baseline to strict Orthogonal Procrustes.
- **[sheaf-neuralese](https://github.com/song-nguyet/sheaf-neuralese)** (`v2.0.0`) — Cellular sheaf cohomology $H^1(\mathcal{K};\mathcal{F})$ in zero-dependency Rust + WASM SIMD128: Polar Procrustes $O(d)$ transport maps, real 3-LLM cycle holonomy discovery (`0.8924`), discrete Hodge decomposition & $\mathbb{F}_2$ persistent homology.
- **[axiom-latentshark](https://github.com/song-nguyet/axiom-latentshark)** (`v2.0.0`) — Zero-dependency Rust forensics & 3D observatory: `.npcap` BBP random-matrix wiretap radar, Sparse Crosscoder Causal GDB, dependent-type $\lambda C$ + inductive `Nat` proof kernel ($\forall n \in \mathbb{N}$), and symplectic PDE studio.
- **[holoneuralese](https://github.com/song-nguyet/holoneuralese)** (`v2.0.0`) — Agents exchanging continuous thought vectors on a universal unitary Fourier-phase torus (`Qwen2.5 + GPT-2 + SmolLM2`), Byzantine Riemannian consensus, zero-trust `ntp1-zk://`, resonator factorization, MCP server. Anchor fits measured on real embeddings; consensus tests on synthetic vectors.
- **[neuralese-stego-sspj](https://github.com/song-nguyet/neuralese-stego-sspj)** (`v2.0.0`) — Null-space steganography attacks and `SSPJ` spectral firewall verified on real `Qwen2.5-0.5B` $\leftrightarrow$ `SmolLM2-135M` Safetensors weights + dual compiled PDFs.

</details>

> **Satellite tool (outside the frozen 13-repo Decalogy baseline):** **[`jepa-neuralese` `v7.0.0`](https://github.com/song-nguyet/jepa-neuralese)** — pocket, zero-dependency Rust + forward-only WASM JEPA lab: CCA/Koopman spectral predictors (`SJ-1`–`SJ-3`), collapse spectra, video tube masking, and five-planner latent world models on deterministic synthetic tasks. No new Decalogy layer, no renumbering, and no new empirical `Cxx` claim — a **formal model on synthetic systems, not empirical neuralese evidence** (external independent reproductions: `0`). [Live Spectral Studio](https://song-nguyet.github.io/jepa-neuralese/) · [CLAIMS.md](https://github.com/song-nguyet/jepa-neuralese/blob/main/CLAIMS.md) (`SJ-1` verified, `SJ-4` refuted on 50 seeds, `SJ-5` not supported).

## What I explore

- **On-device AI** — local LLMs, agents and gateways running on an 8 GB Android phone
- **Neuralese** — latent communication between agents, and how to monitor or defend it
- **Self-evolving systems** — HERMES: coordinator + AI research loop + skill evolution, no test = no promotion
- **AI filmmaking** — procedural and shader-based film, Vietnamese voiceover, English subtitles

## Stack

Python · Dart/Flutter · Rust · WebAssembly/WebGPU · Kotlin · Termux · Ollama · ffmpeg · GLSL
