<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1b27,100:f74c00&height=200&section=header&text=Vasyl%20Trefilov&fontSize=52&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Systems%20%E2%80%A2%20Graphics%20%E2%80%A2%20AI%20%E2%80%A2%20Fullstack&descAlignY=58&descSize=18" width="100%" alt="Vasyl Trefilov">

<a href="https://github.com/Vasyl-Trefilov">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=F74C00&center=true&vCenter=true&width=700&lines=I+build+engines+from+scratch+in+Rust;Vulkan+%E2%80%A2+CUDA+%E2%80%A2+GLSL+%E2%80%A2+SystemVerilog;Faster+than+llama.cpp+on+a+12+GB+3060;Founder+of+RustingStudio;And+yes%2C+I+use+Arch+BTW" alt="Typing intro">
</a>

[![RustingStudio](https://img.shields.io/badge/org-RustingStudio-f74c00?style=flat-square&logo=rust&logoColor=white)](https://github.com/RustingStudio)
[![Website](https://img.shields.io/badge/web-rustingstudio.github.io-1a1b27?style=flat-square&logo=githubpages&logoColor=white)](https://rustingstudio.github.io/)

</div>

## About me

Self-taught developer, 4+ years in systems programming, custom engines and AI infrastructure. I like building the thing everyone else imports: game engines, deep-learning frameworks, inference runtimes, even a processor. Then I benchmark it against the big names on my own desktop (RTX 3060 12 GB, Ryzen 5 7600X) and write down the conditions.

**Open to remote contract work and jobs** in GPU programming, ML inference and Rust systems.

- Writing almost everything in **Rust** these days, from GPU kernels to web backends
- Graphics: **Vulkan** engine, **GLSL** shaders, **Three.js** scenes, OpenGL for fun
- AI: training and inference engines, **RAG / LoRA** microservices, game-playing bots
- Low level: **SystemVerilog** CPU design, x86-64 assembly, Rust ↔ C FFI
- Fullstack: **React**, **TypeScript**, **Node.js**, Axum, Postgres, Docker
- Arch Linux, of course

## Core stack

![Arch Linux](https://img.shields.io/badge/OS-ArchLinux-blue?style=for-the-badge&logo=archlinux&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-Daily-orange?style=for-the-badge&logo=rust&logoColor=white)
![Vulkan](https://img.shields.io/badge/Vulkan-Engine-red?style=for-the-badge&logo=vulkan&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-NVRTC-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
![GLSL](https://img.shields.io/badge/GLSL-Shaders-5586A4?style=for-the-badge&logo=opengl&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Backends-green?style=for-the-badge&logo=node.js&logoColor=white)
![React](https://img.shields.io/badge/React-Frontends-blue?style=for-the-badge&logo=react&logoColor=white)
![ML](https://img.shields.io/badge/ML-Training_%26_inference-lightgrey?style=for-the-badge&logo=tensorflow&logoColor=white)

<p align="center">
  <a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=rust,cpp,c,ts,js,python,go,java,nodejs,react,threejs,postgres,mysql&theme=dark" alt="Languages and frameworks"></a>
  <br>
  <a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=arch,linux,vscode,git,github,docker,redis,vercel,html,css,tailwind,wasm,tensorflow&theme=dark" alt="Tools and infrastructure"></a>
</p>

## Current focus

### [RustingStudio](https://github.com/RustingStudio)

My org for rethinking old things with Rust and GPUs. Pure Rust (or GLSL), no C++ build step, every number measured and written down.

| Project | What it is | Headline |
| :--- | :--- | :--- |
| [**RustingStrata**](https://github.com/RustingStudio/RustingStrata) | Pure-Rust GGUF inference for MoE models bigger than VRAM, CUDA and Vulkan | Qwen3.6-35B-A3B at **80.5 tok/s** vs 64.4 for llama.cpp on a 12 GB card |
| [**RustingBrain**](https://github.com/RustingStudio/RustingBrain) | Deep-learning library with NVRTC CUDA kernels, XOR to a 300M-param transformer | Ties or beats PyTorch `torch.compile` training a 101.7M model |
| [**RustingFrame**](https://github.com/RustingStudio/RustingFrame) | HTTP server for image and video diffusion (FLUX.2, SANA, Wan 2.2) on RustingBrain | 1024² SANA-Sprint image in **1.88 s**, Wan VAE decode **2.9x** faster than diffusers |
| [**RustingEngine**](https://github.com/RustingStudio/RustingEngine) | Vulkan game engine for huge GPU physics scenes, with an editor | 10,000 orbiting cubes at **2,191 FPS** at 1080p |
| [**RustingPU**](https://github.com/RustingStudio/RustingPU) | 8x8 INT8 systolic array in SystemVerilog, driven from Rust through Verilator | Bit-exact, **97.25%** on MNIST |
| [**RustingShader**](https://github.com/RustingStudio/RustingShader) | Cinematic Iris shader pack for Minecraft | A gravitationally lensed black hole in the End |

All numbers are measured on an RTX 3060 12 GB and a Ryzen 5 7600X; each repo says how.

## Gallery

<p align="center">
  <a href="https://github.com/RustingStudio/RustingEngine"><img src="https://raw.githubusercontent.com/RustingStudio/RustingEngine/main/docs/images/spaceCubes.jpg" alt="10,000 cubes orbiting a planet at 2,191 FPS" width="49%"></a>
  <a href="https://github.com/RustingStudio/RustingEngine"><img src="https://raw.githubusercontent.com/RustingStudio/RustingEngine/main/docs/images/BHv1.jpg" alt="A black hole with a 60,000-particle accretion disk at 65 FPS" width="49%"></a>
</p>
<p align="center">
  <a href="https://github.com/RustingStudio/RustingShader"><img src="https://raw.githubusercontent.com/RustingStudio/RustingShader/main/docs/images/end.png" alt="RustingShader: a black hole in Minecraft's End" width="98%"></a>
</p>
<p align="center"><sub>RustingEngine: 10,000 cubes around a planet at 2,191 FPS · black hole with a 60,000-particle disk at 65 FPS · RustingShader: the End in Minecraft</sub></p>

## More things I built

| Project | What it is | Stack |
| :--- | :--- | :--- |
| [**RustingMedia**](https://github.com/Vasyl-Trefilov/RustingMedia) | Image-to-3D: one picture to a textured GLB, trained from scratch on one RTX 3060 | Rust, CUDA |
| [**minecraftAIs**](https://github.com/Vasyl-Trefilov/minecraftAIs) | Minecraft bots that learn from screen recordings (behaviour cloning, CoordConv) | Python, TensorFlow |
| [**NoctiVpn**](https://github.com/Vasyl-Trefilov/NoctiVpn) | VPN service: control plane, proxy agents and a Telegram bot | Rust, Docker, Postgres |
| [**quellwerke-ai**](https://github.com/Vasyl-Trefilov/quellwerke-ai) | GPT + RAG chatbot with a fine-tuned LoRA model and a Rust crawler | Node.js, FastAPI, Qdrant, Rust |
| [**geowasm**](https://github.com/Vasyl-Trefilov/geowasm) | GeoGebra-style geometry engine compiled to WebAssembly | Rust, WASM, React |
| [**PolicyTablet**](https://github.com/Vasyl-Trefilov/PolicyTablet) | Forge 1.20.1 mod for zone-capture games: zones, income and a live map | Java |
| [**react-axum-messenger**](https://github.com/Vasyl-Trefilov/react-axum-messenger) | Messenger with an Axum backend and React frontend | Rust, TypeScript |
| [**threejs-backgrounds**](https://github.com/Vasyl-Trefilov/threejs-backgrounds) | Math-driven animated Three.js backgrounds | JavaScript, Three.js |
| [**assemblyCube**](https://github.com/Vasyl-Trefilov/assemblyCube) | ASCII square drawn by x86-64 assembly with ANSI escapes | Assembly |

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
  <a href="https://rustingstudio.github.io/"><img src="https://img.shields.io/badge/Website-1a1b27?style=for-the-badge&logo=githubpages&logoColor=white" alt="Website"></a>
</p>

<p align="center"><i>Always up for a challenge, a side project, or some good dev talk.</i></p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:f74c00,100:1a1b27&height=120&section=footer" width="100%" alt="">
