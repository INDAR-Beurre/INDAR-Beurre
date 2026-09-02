<div align="center">
  <h1>⚡ Alexandre Gake</h1>
  <p>
    <strong>Systems &amp; AI Product Engineer</strong> · <em>Privacy-First Native Apps &amp; On-Device Intelligence</em>
  </p>
  <p>
    <a href="https://alexandre-portfolio-951.netlify.app"><img src="https://img.shields.io/badge/🌐_Portfolio-alexandre--portfolio-0077B6?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Portfolio"/></a>
    <a href="https://github.com/INDAR-Beurre?tab=repositories"><img src="https://img.shields.io/badge/🐙_Repositories-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Repos"/></a>
    <img src="https://img.shields.io/badge/🐧_OS-Arch_Linux-1793D1?style=for-the-badge&logo=archlinux&logoColor=white" alt="Arch Linux"/>
  </p>
</div>

---

### 💡 Core Engineering Philosophy

> *"Software should run on the user's hardware, respect their attention, and never leak their data."*

- 🔒 **Local-First & Zero-Trust**: Building tools where raw audio, private documents, and keystrokes never leave localhost.
- 🦀 **Native Muscle**: Designing in **Rust + Tauri 2** for sub-millisecond responsiveness, low memory ceilings, and zero Electron bloat.
- 🧠 **On-Device AI Workflows**: Integrating `whisper.cpp` speech engines, quantized local model pipelines, and clean OpenAI-compatible gateway services.
- 🐧 **Linux-First Daily Driver**: Development anchored on Arch Linux (Wayland, CachyOS, KDE Plasma 6) with cross-compilation targeting macOS & Windows.

---

### 🔭 What I'm Shipping Right Now

```yaml
active_initiatives:
  - project: "VoxForge"
    status: "Active Iteration"
    focus: "Universal push-to-talk on-device Whisper transcription via whisper.cpp + Rust daemon"
  - project: "ForgeRoom"
    status: "v0.1.0 Released"
    focus: "Desktop AI developer workspace built with Tauri 2, SvelteKit & agentic runtime"
  - project: "qwen-bridge"
    status: "Maintained"
    focus: "Zero-scraping OpenAI-compatible bridge to official Qwen CLI & Alibaba Model Studio"
  - research:
    - "Streaming token dispatch via Server-Sent Events (SSE) on edge runtimes"
    - "Low-latency system-level text injection across macOS Accessibility APIs & Wayland protocols"
```

---

### 🚀 Selected Projects

<table>
  <thead>
    <tr>
      <th>Project</th>
      <th>Category</th>
      <th>Key Highlights</th>
      <th>Stack</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><a href="https://github.com/INDAR-Beurre/voxforge"><strong>VoxForge</strong></a></td>
      <td>🎙️ On-Device AI</td>
      <td>Privacy-first macOS push-to-talk dictation. Instant on-device transcription with zero cloud roundtrips, floating overlay, and global text injection.</td>
      <td><code>Rust</code> <code>Tauri 2</code> <code>whisper.cpp</code></td>
    </tr>
    <tr>
      <td><a href="https://github.com/INDAR-Beurre/ForgeRoom"><strong>ForgeRoom</strong></a></td>
      <td>⚡ Developer Tooling</td>
      <td>Modern desktop dev workspace built for agentic AI workflows, contextual codebase interaction, and multi-model pairing.</td>
      <td><code>Tauri 2</code> <code>SvelteKit</code> <code>TypeScript</code></td>
    </tr>
    <tr>
      <td><a href="https://github.com/INDAR-Beurre/qwen-bridge"><strong>qwen-bridge</strong></a> <a href="https://qwen-bridge.netlify.app/"><em>[Live]</em></a></td>
      <td>🌉 AI Infrastructure</td>
      <td>Lightweight gateway exposing OpenAI-compliant endpoints for Qwen models via official CLI &amp; enterprise APIs. Strictly no brittle web scraping.</td>
      <td><code>Node.js</code> <code>OpenAI API</code> <code>SSE</code></td>
    </tr>
    <tr>
      <td><a href="https://github.com/INDAR-Beurre/modelbench"><strong>ModelBench</strong></a></td>
      <td>📊 Evaluation Hub</td>
      <td>Automated AI benchmark engine. Generates full-stack web apps across models and executes live LLM judge scoring on public leaderboards.</td>
      <td><code>TypeScript</code> <code>LLM Eval</code> <code>Vite</code></td>
    </tr>
    <tr>
      <td><a href="https://github.com/INDAR-Beurre/puter-ai-playground"><strong>Puter AI Playground</strong></a></td>
      <td>🧪 AI Sandbox</td>
      <td>Interactive multi-modal workbench featuring visual step-by-step reasoning streams, Qwen Image 2.0 generation, and an SSE completions backend.</td>
      <td><code>JavaScript</code> <code>Puter.js</code> <code>SSE</code></td>
    </tr>
    <tr>
      <td><a href="https://github.com/INDAR-Beurre/Opal"><strong>Opal</strong></a></td>
      <td>🎵 Native Audio</td>
      <td>Sleek, fluid YouTube Music client crafted with Flutter and a liquid-glass UI paradigm.</td>
      <td><code>Dart</code> <code>Flutter</code></td>
    </tr>
    <tr>
      <td><a href="https://github.com/INDAR-Beurre/portfolio"><strong>Portfolio</strong></a> <a href="https://alexandre-portfolio-951.netlify.app"><em>[Live]</em></a></td>
      <td>🌐 Web Experience</td>
      <td>Dark glassmorphic portfolio dynamically hydrating live repository metadata and stats via GitHub REST APIs.</td>
      <td><code>Next.js 16</code> <code>Tailwind 4</code> <code>Framer Motion</code></td>
    </tr>
    <tr>
      <td><a href="https://github.com/INDAR-Beurre/Banana"><strong>Banana Lux</strong></a> <a href="https://banana-eight-phi.vercel.app"><em>[Live]</em></a></td>
      <td>🛍️ E-Commerce</td>
      <td>Ultra-premium high-polish storefront with physics micro-interactions and atomic design token architecture.</td>
      <td><code>Next.js 15</code> <code>TypeScript</code> <code>Tailwind</code></td>
    </tr>
  </tbody>
</table>

---

### 🧰 Tech Arsenal

<div align="center">

| Domain | Technologies &amp; Frameworks |
|:---|:---|
| **Core Systems &amp; Languages** | ![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white) ![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white) ![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white) |
| **Native &amp; Desktop UI** | ![Tauri 2](https://img.shields.io/badge/Tauri_2-24C8DB?style=flat-square&logo=tauri&logoColor=white) ![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white) |
| **Frontend &amp; Full-Stack** | ![Next.js 16](https://img.shields.io/badge/Next.js_16-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![React 19](https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=black) ![SvelteKit](https://img.shields.io/badge/SvelteKit-FF3E00?style=flat-square&logo=svelte&logoColor=white) ![Tailwind CSS 4](https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) |
| **AI, Speech &amp; Backend** | ![whisper.cpp](https://img.shields.io/badge/whisper.cpp-black?style=flat-square&logo=openai&logoColor=white) ![Qwen](https://img.shields.io/badge/Qwen-624AFF?style=flat-square&logoColor=white) ![OpenAI Spec](https://img.shields.io/badge/OpenAI_API_Spec-412991?style=flat-square&logo=openai&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) |
| **Cloud, Edge &amp; Storage** | ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat-square&logo=cloudflareworkers&logoColor=white) ![Netlify](https://img.shields.io/badge/Netlify-00C7B7?style=flat-square&logo=netlify&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white) |
| **Operating Environments** | ![Arch Linux](https://img.shields.io/badge/Arch_Linux-1793D1?style=flat-square&logo=archlinux&logoColor=white) ![macOS](https://img.shields.io/badge/macOS-000000?style=flat-square&logo=apple&logoColor=white) ![Wayland](https://img.shields.io/badge/Wayland-FFAA00?style=flat-square&logoColor=black) |

</div>

---

### 📊 GitHub Activity &amp; Stats

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=INDAR-Beurre&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="GitHub Stats" height="165" />
  &nbsp;&nbsp;
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=INDAR-Beurre&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="Top Languages" height="165" />
</div>

---

<div align="center">
  <sub>Designed &amp; maintained by <strong>Alexandre Gake</strong> · <em>Built for speed, privacy, and zero fluff.</em></sub>
</div>
