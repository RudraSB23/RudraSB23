# Rudra 👋🏻

_AI systems builder and backend engineer — local inference tooling, MCP setups, terminal utilities, and custom engines in Rust and Python_

---

## 🧭 Engineering focus

I build **local-first AI runtimes**, terminal renderers, and bare-metal home lab tooling. Most of my work focuses on keeping inference, state, and automation fast, self-contained, and off external cloud dependencies.

```mermaid
flowchart LR
    accTitle: Rudra Engineering Focus and Project Map
    accDescr: Overview of Rudra's active focus areas across local AI inference, terminal engines, and hardware automation mapped to concrete repositories and projects

    core([🧠 Local-First Systems])

    subgraph ai_systems ["🧠 Local AI & Inference"]
        pare["🚀 **pare** USB AI runtime"]
        rag["📚 **rag** local PDF chat"]
        llm_200m["⚙️ **200M-LLM** PyTorch GPT"]
    end

    subgraph terminal_engines ["🖥️ Terminal & Engines"]
        ascii_vid["🎨 **ascii-vid-render** 24-bit CLI"]
        fotd_engine["🔧 **fotd-engine** Python TUI"]
    end

    subgraph automation ["🔌 Home Lab & Utilities"]
        hitl_mcp["🔌 **MCP** hardware-in-the-loop"]
        anti_afk["⚡ **anti-afk** desktop utility"]
    end

    core --> ai_systems
    core --> terminal_engines
    core --> automation

    classDef root fill:#ede9fe,stroke:#7c3aed,stroke-width:2px,color:#3b0764
    classDef ai fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a5f
    classDef engines fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    classDef utils fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12

    class core root
    class pare,rag,llm_200m ai
    class ascii_vid,fotd_engine engines
    class hitl_mcp,anti_afk utils
```

---

## 🚀 Featured projects

| Project | Stack | Overview |
| --- | --- | --- |
| **[pare](https://github.com/RudraSB23/pare)** | `Rust`, `Tauri v2`, `React`, `TypeScript` | Pendrive AI Runtime Engine — portable desktop runtime for private local LLMs, Vision models, and Stable Diffusion off a USB drive with zero host trace, native GGUF header parsing, and Windows Job Object supervision |
| **[ascii-vid-render](https://github.com/RudraSB23/ascii-vid-render)** | `Rust`, `FFmpeg` | Fast terminal CLI playing videos and live webcam feeds in 24-bit ANSI true color with live scaling, DEC synchronized output, and per-cell area averaging |
| **[fotd-engine](https://github.com/RudraSB23/fotd-engine)** | `Python`, `Textual`, `pygame-ce` | Custom Python console game engine with fixed-tick loop, scene stack, and bespoke rendering pipeline powering _Fragments of the Lattice_ |
| **[rag](https://github.com/RudraSB23/rag)** | `Python`, `Ollama`, `ChromaDB` | Local-only Retrieval-Augmented Generation CLI for indexing and chatting with PDFs offline |
| **200M-LLM** | `Python`, `PyTorch` | 200M-parameter GPT-style transformer built from scratch in PyTorch |
| **Hardware-in-the-Loop AI** | `MCP`, `Cloudflare`, `Raspberry Pi` | Model Context Protocol setups over Cloudflare tunnels connecting cloud LLMs to physical IoT hardware and local services |
| **[anti-afk](https://github.com/RudraSB23/anti-afk)** | `Python`, `pywebview` | Lightweight Windows desktop utility with activity profiles, global hotkeys, failsafe corner abort, and system tray controls |

---

## 🛠️ Tech stack

### Languages

<p>
  <img src="https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/-Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust" />
  <img src="https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/-Bash-4EAA25?style=flat-square&logo=gnu-bash&logoColor=white" alt="Bash" />
</p>

### AI and infrastructure

<p>
  <img src="https://img.shields.io/badge/-PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/-HuggingFace-F9AB00?style=flat-square&logo=huggingface&logoColor=white" alt="HuggingFace" />
  <img src="https://img.shields.io/badge/-Raspberry_Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white" alt="Raspberry Pi" />
  <img src="https://img.shields.io/badge/-Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare" />
  <img src="https://img.shields.io/badge/-n8n-FF6E4A?style=flat-square&logo=n8n&logoColor=white" alt="n8n" />
  <img src="https://img.shields.io/badge/-Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase" />
</p>

### Desktop and web

<p>
  <img src="https://img.shields.io/badge/-Tauri-24C8DB?style=flat-square&logo=tauri&logoColor=black" alt="Tauri" />
  <img src="https://img.shields.io/badge/-Next.js-000000?style=flat-square&logo=next.js&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/-React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/-Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
</p>

---

## ⚡ What I'm doing

- Building portable local inference runtimes and terminal systems tools in **Rust** and **Tauri**
- Designing local LLM pipelines, custom **MCP servers**, and zero-trace portable AI setups
- Tinkering with transformer architectures, custom rendering engines, and bare-metal home lab automation

---

## 🔗 Connect

- **Website:** [duggu.space](https://duggu.space)
- **LinkedIn:** [Rudra Singh Bhardwaj](https://www.linkedin.com/in/rudra-singh-bhardwaj/)
- **GitHub:** [@RudraSB23](https://github.com/RudraSB23)

---

## 🎲 Random facts

- Long study blocks > Pomodoro technique (fight me)
- I trust my makeshift home lab setup more than enterprise slop
- I spend more time building autonomous agents to manage my servers than I would just managing them myself

---

<p align="left">
  <sub><em>Code running on hopes and prayers.</em></sub>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=RudraSB23&color=blueviolet&style=flat-square" alt="Profile views" />
</p>
