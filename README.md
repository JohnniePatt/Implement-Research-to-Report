<div align="center">

# ◈ Implement Research to Report UI

**From research papers to interactive visual reports.**

A lightweight, AI-assisted framework for communicating research through the web.

![Static Web](https://img.shields.io/badge/Architecture-Static_Web-18181b?style=flat-square)
![Tailwind CSS](https://img.shields.io/badge/UI-Tailwind_CSS-52525b?style=flat-square)
![JavaScript](https://img.shields.io/badge/Logic-JavaScript-71717a?style=flat-square)
![Data Integrity](https://img.shields.io/badge/Data-Verified_Only-18181b?style=flat-square)

*Less text. More insight. No fabricated data.*

</div>

---

## 🚀 Quick Start

Turn your research into an interactive web report using your preferred AI coding agent.

### 00 · 📥 Download the implementation plan

Download [`implement_plan.md`](./implement_plan.md) from this repository.

This file contains all the development requirements, design guidelines, and research integrity rules needed by your AI coding agent.

You do not need to clone the entire repository. Simply download this file and keep it in your research workspace.

### 01 · 🤖 Open your AI coding agent

Choose **Codex**, **Claude Code**, or **Antigravity**. Clone or download this repository, then open the project folder as your agent's workspace. Ensure the agent has access to the Report UI implementation requirements and your research files.

### 02 · 📄 Prepare your research materials

| Research status | Recommended input |
| :--- | :--- |
| 💡 Research in progress | Research idea, proposal, or methodology as a PDF. |
| ✅ Completed research | Full research manuscript as a PDF. |

Include any available datasets, experimental outputs, figures, and images in the workspace. Attach the relevant PDF to your agent's conversation, or provide its exact workspace path if attachments are not supported.

### 03 · 📋 Copy the implementation prompt

Use the copy button on the code block below in GitHub, then paste the prompt into your AI coding agent together with your research materials.

```text
Build an interactive Report UI for my research.

1. Read the attached research PDF and implementation plan.
2. Inspect the available files in the connected workspace.
3. Propose the report structure and visualizations for my approval.
4. Implement the report following the provided requirements.
5. Validate and deliver the final ReportUI.zip.

Do not fabricate data or make unsupported assumptions.
If anything is unclear, ask me before proceeding.
```

### 04 · 🧪 Review and approve

Review the proposed report structure, workflow, visualizations, and data sources. Resolve any questions raised by the agent before approving implementation.

### 05 · 📦 Open or deploy your report

Extract `ReportUI.zip` and open `index.html` in your browser, or publish the extracted contents using GitHub Pages. An internet connection is required for CDN-hosted resources.

> **No results yet? No problem.** Use Report UI to communicate your research idea and proposed methodology without inventing experimental findings.

---

## 🔎 Overview

**Report UI** is a development framework for transforming traditional research papers and experimental outputs into lightweight, interactive web-based reports.

Rather than reproducing a paper as a long webpage, it emphasizes visual storytelling, research workflows, statistical dashboards, and interactive demonstrations — while preserving scientific accuracy and data traceability.

Designed for researchers, academics, computational designers, and AI coding agents.

## 🎨 Design Philosophy

| Principle | Approach |
| :--- | :--- |
| Visual First | Communicate findings through charts, diagrams, and dashboards. |
| Research Driven | Follow the methodology and findings of the original paper. |
| Lightweight | No backend, database, or build process. |
| Interactive | Make research processes and results explorable. |
| Minimal | Grayscale interfaces powered by Tailwind CSS. |
| Evidence Based | Use verified research data, never fabricated results. |

## ⚡ Core Capabilities

- **Research-to-Web** — Organize report sections around the source research paper.
- **Workflow Visualization** — Illustrate research stages, inputs, processes, and outputs.
- **Statistical Dashboards** — Present metrics, distributions, comparisons, and trends.
- **Interactive Demonstrations** — Explore research through a `Before → Working → Result` sequence.
- **Raw Result Explorer** — Display selected experimental cases with traceable identifiers.
- **Portable Deployment** — Package the report as a minimal static website.

## 🔄 Development Workflow

```mermaid
flowchart TD
    A[Research Paper + Source Data] --> B[Data Verification]
    B --> C[Report Structure and Visual Planning]
    C --> D{User Confirmation}
    D -->|Clarification needed| C
    D -->|Approved| E[UI and Workflow Development]
    E --> F[Dashboards and Interactive Results]
    F --> G[Quality Assurance]
    G --> H[Static Report ZIP]
```

## 🛠️ Technical Architecture

| Layer | Technology |
| :--- | :--- |
| Structure | HTML5 |
| Styling | Tailwind CSS via CDN |
| Interaction | Vanilla JavaScript |
| Visualization | Chart.js, ECharts, or Plotly.js, as needed |
| Hosting | Static web hosting / GitHub Pages |
| Backend | Not required |
| Build process | Not required |

## 📁 Output Structure

Every generated report follows a strict two-component structure:

```text
ReportUI.zip
├── index.html
└── Images/
    └── ...
```

All application logic and report data are embedded in `index.html`. Local visual assets are stored in `Images/` and referenced using relative paths.

No separate CSS, JavaScript, JSON, or dependency directories are required.

> Report UI is a development specification, not a standalone PDF conversion engine.

## 📊 Sampling Policy

| Total experimental cases | Raw result presentation |
| :--- | :--- |
| 20 or fewer | Display individual cases as appropriate. |
| More than 20 | Display five representative cases. |

> **Sampling affects presentation only.** Statistical summaries and performance metrics must use the complete relevant dataset, not just the displayed samples.

Sampling criteria must be transparent, traceable, and free from cherry-picking.

## 🛡️ Research Integrity

Scientific accuracy takes priority over visual completeness.

- Never fabricate data, metrics, experimental images, or research findings.
- Never introduce unsupported assumptions or silently substitute missing data.
- Preserve source traceability, measurement units, and statistical meaning.
- Clearly distinguish illustrative animations from actual experimental outputs.
- Stop and request clarification whenever research information is incomplete, ambiguous, or inconsistent.

## ✅ Definition of Done

- [ ] Report structure follows the original research paper.
- [ ] Workflow accurately represents the research methodology.
- [ ] Dashboards use verified data and appropriate visualizations.
- [ ] Interactive components function correctly.
- [ ] Images and assets load through relative paths.
- [ ] Layout is responsive and free of runtime errors.
- [ ] Research accuracy and source traceability are verified.
- [ ] Final ZIP contains only `index.html` and `Images/`.

---

<div align="center">

**Research deserves more than a static PDF.**

Make it visual. Make it interactive. Keep it accurate.

</div>
