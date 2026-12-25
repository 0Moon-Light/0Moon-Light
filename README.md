<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0a0a0c,100:141418&height=140&section=header&text=0Moon-Light&fontSize=44&fontColor=f5f5f7&fontAlignY=44&desc=Founder%20%40%20Collider%20Labs%20%C2%B7%20Looped%20Hybrid%20LLMs%20%26%20RLVR&descSize=16&descAlignY=68&descColor=a1a1aa" width="100%" />

</div>

<p align="center">
  <b>16-year-old independent AI researcher & systems builder in Poland.</b><br/>
  Building <b>Collider Labs</b> — dynamic-loop hybrid LLMs, minimal KV-cache architectures,<br/>
  and verifiable RLVR environments for fast, local-first models (<code>&le; 4B</code>).
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Focus-Looped%20Hybrid%20LLMs-111113?style=flat-square&labelColor=0a0a0c&color=27272a" />
  <img src="https://img.shields.io/badge/Research-RLVR%20%26%20Latent%20Reasoning-111113?style=flat-square&labelColor=0a0a0c&color=27272a" />
  <img src="https://img.shields.io/badge/Hardware-1%C3%97%20RTX%205060%20Ti%20(16GB)-111113?style=flat-square&labelColor=0a0a0c&color=27272a" />
  <img src="https://img.shields.io/badge/Open%20to-Grants%20%26%20Collabs-111113?style=flat-square&labelColor=0a0a0c&color=27272a" />
</p>

---

### Active Research — Collider Labs

| Project | Summary | Verified Signal |
|---|---|---|
| **`EIDOS-R-2B`** | Zero-loss looped adaptation of `Qwen3.5-2B` (`U-MoLT-CT1` + `H-LPT` shared `1×` KV-cache + `LoRA` + `RLVR`) | `0.0` BF16 parity at `K=1`; **`PoLEMOS v4`: `0.150 → 0.2875` (`+13.75 pp`)** after `CT1 50M` (`K=2`) |
| **`EIDOS-Pure v7 / v8 Lite`** | From-scratch looped hybrid (`Gated DeltaNet + MLA + Engram`) trained on a single consumer GPU | **`5.65×` smaller KV-cache** at `100M` (`2.67×` at `30M`); `H-LPT` kept, `LoopMTP`/`J_k`/`NorMuon`/`AttnRes` killed in `50M A/B` |
| **`PoLEMOS v4`** | Procedural verifiable RLVR gym (`python3 -I` sandbox, adaptive frontier, `13-gram` decontamination) | Built to push small reasoning & multi-turn code-repair agents; `verifiers.v1`-ready |

> **Research discipline:** one variable per A/B · CPU/toy screening before GPU · publish both wins *and* killed hypotheses · fixed eval shapes & `13-gram` decontamination.

---

### Selected Public Repositories

- **[`kl-budget-arbitrator`](https://github.com/0Moon-Light/kl-budget-arbitrator)** — Probabilistic ensemble framework weighting experts via risk-aware metrics and KL-divergence consensus to curb overconfident hallucinations.
- **[`Residual-Feedback-LZ-NN`](https://github.com/0Moon-Light/Residual-Feedback-LZ-NN)** — Experimental neural architecture exploring residual feedback loops in Python.

---

### Stack

<p>
  <img src="https://img.shields.io/badge/Python-18181b?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/PyTorch-18181b?style=flat-square&logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/Triton%20%2F%20CUDA-18181b?style=flat-square&logo=nvidia&logoColor=white" />
  <img src="https://img.shields.io/badge/Rust-18181b?style=flat-square&logo=rust&logoColor=white" />
  <img src="https://img.shields.io/badge/C%20%2F%20C++-18181b?style=flat-square&logo=cplusplus&logoColor=white" />
  <img src="https://img.shields.io/badge/Go-18181b?style=flat-square&logo=go&logoColor=white" />
  <img src="https://img.shields.io/badge/Linux%20(Arch%2FCachyOS)-18181b?style=flat-square&logo=archlinux&logoColor=white" />
  <img src="https://img.shields.io/badge/Ghidra%20%2F%20GDB-18181b?style=flat-square&logo=gnu&logoColor=white" />
</p>

---

### GitHub Activity

<div align="center">
  <img height="155" src="https://github-readme-stats.vercel.app/api?username=0Moon-Light&show_icons=true&hide_border=true&bg_color=0d1117&title_color=f5f5f7&text_color=a1a1aa&icon_color=d4d4d8" />
  <img height="155" src="https://github-readme-stats.vercel.app/api/top-langs/?username=0Moon-Light&layout=compact&hide_border=true&bg_color=0d1117&title_color=f5f5f7&text_color=a1a1aa" />
</div>

<br/>

<div align="center">
  <sub><i>"Understand it down to the gradients and cache lines, or don't claim to understand it."</i></sub>
</div>
