<div align="center">
  <img src="https://raw.githubusercontent.com/lucide-icons/lucide/main/icons/cpu.svg" width="72" height="72" alt="Multi-Agent Workflow Studio CPU logo" />
  <h1>Multi-Agent Workflow Studio</h1>
  <p><strong>Design, connect, and run collaborative AI agent workflows.</strong></p>
  <img src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=24&duration=2600&pause=900&color=6366F1&center=true&vCenter=true&width=760&lines=Design+multi-agent+workflows;Connect+specialized+Gemini+agents;Run%2C+inspect%2C+and+iterate" alt="Animated tagline: design workflows, connect agents, run and iterate" />
  <br />
  <a href="https://github.com/saravanavel07/Multi-Agent-Workflow-Studio"><img src="https://img.shields.io/badge/Project-Multi--Agent_Workflow_Studio-6366f1?style=for-the-badge&logo=github&logoColor=white" alt="GitHub repository" /></a>
  <img src="https://img.shields.io/badge/AI-Google_Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Google Gemini" />
</div>

## Build with

<p align="center">
  <img src="https://skillicons.dev/icons?i=react,ts,vite,nodejs,express,tailwind,d3&perline=7&theme=light" height="88" alt="React, TypeScript, Vite, Node.js, Express, Tailwind CSS, and D3 logos" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Google_GenAI_SDK-4285F4?style=flat-square&logo=google&logoColor=white" alt="Google GenAI SDK" />
  <img src="https://img.shields.io/badge/Recharts-Visualization-8884d8?style=flat-square" alt="Recharts" />
  <img src="https://img.shields.io/badge/Motion-Animations-8b5cf6?style=flat-square" alt="Motion" />
  <img src="https://img.shields.io/badge/Lucide-Icons-f97316?style=flat-square" alt="Lucide icons" />
</p>

A visual, browser-based studio for building multi-agent AI pipelines. Create specialized agents, connect them into a workflow, run prompts through the pipeline, and inspect outputs, token usage, and estimated costs.

## What you can do

- **Build workflows visually** — create, reorder, clone, and configure agent nodes with role, instructions, model, and temperature.
- **Compose agent inputs** — pass the original prompt, a previous agent's output, or a custom blend of both.
- **Run and monitor pipelines** — track each step's status, output, duration, token counts, and estimated cost; pause and resume runs.
- **Try batch runs** — evaluate a workflow against multiple prompts.
- **Keep workflows portable** — import and export workflow JSON, and save or restore workflow versions.
- **Review run history** — explore previous executions and workflow analytics from the dashboard.

## How it works

```text
Prompt  →  Research Agent  →  Analysis Agent  →  Writing Agent  →  Result
                 Gemini-powered, configurable workflow steps
```

The React interface communicates with a small Express server for Gemini-powered requests. Workflow definitions and run history are stored in the browser for the interactive studio experience.

## Quick start

### Requirements

- Node.js 18 or newer
- npm
- A Google Gemini API key

### Install and configure

```bash
npm install
```

Create a `.env` file in the project root:

```env
GEMINI_API_KEY=your_google_gemini_api_key_here
```

Start the development server:

```bash
npm run dev
```

Then open the local URL printed by Vite/server in your terminal.

### Production build

```bash
npm run build
npm start
```

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Express server with the Vite development environment. |
| `npm run build` | Build the frontend and bundle the server. |
| `npm start` | Run the production server bundle. |
| `npm run lint` | Run the TypeScript check. |

## API

The server provides these application endpoints:

- `POST /api/run-agent` — run an agent using the supplied model and system instructions.
- `POST /api/suggest-prompt` — suggest a prompt based on an agent role and description.
- `GET /api/health` — check server health.

## Contributing

Issues and pull requests are welcome. If you have an idea for a workflow template, improvement, or fix, please open an issue or submit a pull request.

---

<div align="center">
  Made for experimenting with thoughtful, collaborative AI workflows.
</div>
