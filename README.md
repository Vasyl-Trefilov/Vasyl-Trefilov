<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1b27,100:f74c00&height=200&section=header&text=Vasyl%20Trefilov&fontSize=52&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Rust%20%E2%80%A2%20Machine%20Learning%20%E2%80%A2%20Graphics&descAlignY=58&descSize=18" width="100%" alt="Vasyl Trefilov">

<a href="https://github.com/Vasyl-Trefilov">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=F74C00&center=true&vCenter=true&width=700&lines=I+build+engines+from+scratch+in+Rust;Vulkan+%E2%80%A2+CUDA+%E2%80%A2+GLSL+%E2%80%A2+SystemVerilog;Training+Spark+on+one+RTX+3060;Co-founder+of+RustingStudio;And+yes%2C+I+use+Arch+BTW" alt="Typing intro">
</a>

[![RustingStudio](https://img.shields.io/badge/org-RustingStudio-f74c00?style=flat-square&logo=rust&logoColor=white)](https://github.com/RustingStudio)
[![Hugging Face](https://img.shields.io/badge/models-rusting--studio-ffcf44?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/rusting-studio)
[![Website](https://img.shields.io/badge/web-rustingstudio.com-1a1b27?style=flat-square&logo=githubpages&logoColor=white)](https://rustingstudio.com/)

</div>

I'm Vasyl, a self-taught developer and co-founder of [RustingStudio](https://rustingstudio.com/team/). I write mostly Rust, and I like building the tools I'd otherwise import.

**I built the Spark, Spark3D and Flare projects solo.** I train on my desktop with a Ryzen 5 7600X and a single RTX 3060 with 12 GB of VRAM. I wrote [RustingBrain](https://github.com/RustingStudio/RustingBrain) to train neural networks and [RustingStrata](https://github.com/RustingStudio/RustingStrata) to run language models locally. Spark is where I get to use both.

## Models I've built

### [Spark](https://github.com/RustingStudio/SparkTraining) · Small language models

I wanted to see how much English I could teach a model on one consumer GPU. I trained [SparkV1-10M-A7M](https://huggingface.co/rusting-studio/SparkV1-10M-A7M) from scratch and gave it a way to spend more compute on selected tokens by reusing the same transformer blocks.

For [SparkV1.1-50M](https://huggingface.co/rusting-studio/SparkV1.1-50M), I pretrained on **2.024 billion token positions** and fine-tuned on **95,957 examples**. The training steps took about 27.3 hours on that 3060. You can [run the GGUFs locally](https://huggingface.co/rusting-studio/SparkV1.1-50M#run-with-rustingstrata), [read the training code](https://github.com/RustingStudio/SparkTraining/tree/main/models/spark-v1.1-50m) or [inspect the individual benchmark answers](https://huggingface.co/rusting-studio/SparkV1.1-50M/resolve/main/items.csv).

### [Spark3D](https://huggingface.co/rusting-studio/Spark3D-v1) · One photo to a textured mesh

The fun part is the side you can't see. If the photo shows only three wheels of a toy fire engine, what color should the wheels on the other side be? And how do you keep the lettering from ending up backwards?

[![Spark3D demo showing the source photo and rotating fire engine meshes with and without texture](https://huggingface.co/rusting-studio/Spark3D-v1/resolve/main/media/turntable.gif)](https://huggingface.co/rusting-studio/Spark3D-v1)

I started with geometry in [v0.1](https://huggingface.co/rusting-studio/Spark3D-v0.1) and [v0.2](https://huggingface.co/rusting-studio/Spark3D-v0.2). For v1, I used [TripoSG](https://huggingface.co/VAST-AI/TripoSG) for the shape, trained a **14,068-parameter network** to fill in surface colors, and wrote the camera fitting, symmetry matching and Rust texture baker. [Download the fire engine](https://huggingface.co/rusting-studio/Spark3D-v1/resolve/main/samples/fire-engine.glb) and turn it around.

### On my desktop right now

- **[SparkV1.2-500M](https://huggingface.co/rusting-studio/SparkV1.2-500M)** — I'm pretraining a bilingual model from scratch and testing whether it gives consistent answers to the same question in English and German.
- **[FlareV1-4B](https://huggingface.co/rusting-studio/FlareV1-4B)** — I'm training a LoRA adapter for NVIDIA Dory 2.0 4B. One test I care about is whether the assistant catches a changed deadline in a document and knows when a date is still undecided.

Both projects are in development. I've published the model cards and early results. The weights aren't available yet.

## Engines, graphics and hardware

| Project | What I built and measured |
| :--- | :--- |
| [**RustingStrata**](https://github.com/RustingStudio/RustingStrata) | A Rust inference engine that splits large MoE models across CPU and GPU. On my 3060, Qwen3.6-35B-A3B UD-Q2_K_XL decoded at **113.4 tokens/s** after a 4K prompt. [Benchmark setup](https://rustingstudio.com/strata/docs/benchmarks/) |
| [**RustingBrain**](https://github.com/RustingStudio/RustingBrain) | My deep learning framework in Rust. I use it for everything from a two-layer XOR network to training Spark. [Training benchmarks](https://rustingstudio.com/brain/docs/measurements/) |
| [**RustingPU**](https://github.com/RustingStudio/RustingPU) | An INT8 systolic array in SystemVerilog with a Rust driver. In Verilator, it matched the CPU's quantized MNIST results bit for bit at **97.25% accuracy**. |
| [**RustingEngine**](https://github.com/RustingStudio/RustingEngine) | A Vulkan game engine and editor. My physics stress test ran **50,000 colliding cubes at 119 FPS** at 1080p on the RTX 3060. |
| [**RustingShader**](https://github.com/RustingStudio/RustingShader) | An Iris shader pack for Minecraft with volumetric clouds, water caustics and a black hole that bends light in the End. |

## Gallery

<p align="center">
  <a href="https://github.com/RustingStudio/RustingEngine"><img src="https://raw.githubusercontent.com/RustingStudio/RustingEngine/main/docs/images/spaceCubes.jpg" alt="10,000 cubes orbiting a planet at 2,191 FPS" width="49%"></a>
  <a href="https://github.com/RustingStudio/RustingEngine"><img src="https://raw.githubusercontent.com/RustingStudio/RustingEngine/main/docs/images/BHv1.jpg" alt="A black hole with a 60,000-particle accretion disk at 65 FPS" width="49%"></a>
</p>
<p align="center">
  <a href="https://github.com/RustingStudio/RustingShader"><img src="https://raw.githubusercontent.com/RustingStudio/RustingShader/main/docs/images/end.png" alt="RustingShader: a black hole in Minecraft's End" width="98%"></a>
</p>
<p align="center"><sub>RustingEngine: 10,000 cubes around a planet at 2,191 FPS · black hole with a 60,000-particle disk at 65 FPS · RustingShader: the End in Minecraft</sub></p>

## Tools I use

Most days I'm in Rust, CUDA, Vulkan and GLSL. I also work with SystemVerilog, x86-64 assembly, Python, TypeScript, React, Axum and Postgres. And yes, I use Arch BTW.

<details>
<summary><strong>More things I built</strong></summary>

| Project | What it is | Stack |
| :--- | :--- | :--- |
| [**NoctiVpn**](https://github.com/Vasyl-Trefilov/NoctiVpn) | VPN service: control plane, proxy agents and a Telegram bot | Rust, Docker, Postgres |
| [**quellwerke-ai**](https://github.com/Vasyl-Trefilov/quellwerke-ai) | GPT + RAG chatbot with a fine-tuned LoRA model and a Rust crawler | Node.js, FastAPI, Qdrant, Rust |
| [**qdrant-lora-microservices**](https://github.com/Vasyl-Trefilov/qdrant-lora-microservices) | AI microservices: Postgres + Qdrant vector search + LoRA inference | Node.js, Python, Docker |
| [**minecraftAIs**](https://github.com/Vasyl-Trefilov/minecraftAIs) | Minecraft bots that learn to chop trees and PvP from screen recordings and RL | Python |
| [**PolicyTablet**](https://github.com/Vasyl-Trefilov/PolicyTablet) | Forge 1.20.1 mod for zone-capture games: zones, income and a live map | Java |
| [**geowasm**](https://github.com/Vasyl-Trefilov/geowasm) | GeoGebra-style geometry engine compiled to WebAssembly | Rust, WASM, React |
| [**react-axum-messenger**](https://github.com/Vasyl-Trefilov/react-axum-messenger) | Messenger with an Axum backend and React frontend | Rust, TypeScript |
| [**threejs-backgrounds**](https://github.com/Vasyl-Trefilov/threejs-backgrounds) | Math-driven animated Three.js backgrounds | JavaScript, Three.js |
| [**assemblyCube**](https://github.com/Vasyl-Trefilov/assemblyCube) | ASCII square drawn by x86-64 assembly with ANSI escapes | Assembly |
| [**rusty_c**](https://github.com/Vasyl-Trefilov/rusty_c) | Calling a static C library from Rust over FFI | Rust, C |
| [**TensorFlow-Journey**](https://github.com/Vasyl-Trefilov/TensorFlow-Journey) | My path through TensorFlow, from basics up | Python |

</details>

## GitHub stats

<p align="center">
  <img src="https://github-stats-extended.vercel.app/api?username=Vasyl-Trefilov&show_icons=true&include_all_commits=true&count_private=true&theme=tokyonight&hide_border=true&title_color=f74c00&icon_color=f74c00" height="170" alt="GitHub stats">
  <img src="https://streak-stats.demolab.com?user=Vasyl-Trefilov&theme=tokyonight&hide_border=true&ring=f74c00&fire=f74c00&currStreakLabel=f74c00" height="170" alt="GitHub streak">
</p>
<p align="center">
  <img src="https://github-stats-extended.vercel.app/api/top-langs?username=Vasyl-Trefilov&layout=compact&langs_count=8&theme=tokyonight&hide_border=true&title_color=f74c00" height="170" alt="Top languages">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Vasyl-Trefilov&theme=tokyonight" height="170" alt="Contribution graph">
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Vasyl-Trefilov/Vasyl-Trefilov/output/github-snake-dark.svg">
    <img src="https://raw.githubusercontent.com/Vasyl-Trefilov/Vasyl-Trefilov/output/github-snake.svg" alt="Snake eating my contribution graph">
  </picture>
</p>

## Connect

<p align="center">
  <a href="https://www.linkedin.com/in/vasya-trefilov-223598317"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://t.me/VasilisaDotka"><img src="https://img.shields.io/badge/Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"></a>
  <a href="https://github.com/RustingStudio"><img src="https://img.shields.io/badge/RustingStudio-f74c00?style=for-the-badge&logo=rust&logoColor=white" alt="RustingStudio"></a>
  <a href="https://rustingstudio.com/"><img src="https://img.shields.io/badge/Website-1a1b27?style=for-the-badge&logo=githubpages&logoColor=white" alt="Website"></a>
</p>

<p align="center"><i>Always up for a challenge, a side project, or some good dev talk.</i></p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:f74c00,100:1a1b27&height=120&section=footer" width="100%" alt="">
