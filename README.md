

---

````markdown
# Roma Installer — Sentient

![Roma Installer Banner](./assets/banner.png)

> **Roma Installer** — a lightweight, opinionated installer and starter kit to bootstrap Sentient projects, agents, and node environments quickly and reliably.

---

## ✨ Project Overview

Roma Installer automates the environment setup, dependency installation, and local/cloud deployment steps required to run Sentient agents and Sentient node graphs.  
It helps developers and researchers get a working Sentient environment in minutes, not hours.

This README is intended for contributors and users who want a reliable, repeatable onboarding experience for Sentient-based projects.

---

## 🚀 Key Features

- **Zero-touch setup** — Install dependencies and configure runtimes with one command.  
- **Cross-platform** — Works on macOS, Linux, and Windows (WSL recommended).  
- **CLI convenience** — Create, start, stop, and inspect Sentient agents.  
- **Extensible examples** — Prebuilt templates to accelerate development.  
- **Safe defaults** — Secure configs and clear logs for debugging.

---

## 🧭 Architecture Overview

Roma Installer sits between developer intent and running Sentient environments.  
It orchestrates runtime setup, node provisioning, and optional deployment.

```mermaid
graph TD
  A[Developer] --> B[roma CLI]
  B --> C[Installer Engine]
  C --> D[Runtime (Docker / Host)]
  C --> E[Sentient Node Runtime]
  E --> F[Deployed Agent]
  D --> F
````

---

## 🧰 Prerequisites

* Node.js >= 18
* npm or yarn
* Python 3.10+
* Docker (optional but recommended)
* Git

> **Tip:** On Windows, use WSL2 for best compatibility.

---

## 📥 Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/sezaras85/roma-installer-eng.git
cd roma-installer-eng
```

Install Node dependencies:

```bash
npm install
# or
yarn install
```

Install Python dependencies (if applicable):

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
```

---

## ⚡ Quick Start

Initialize a new Sentient agent and start it locally:

```bash
# scaffold a new agent (interactive)
npm run roma -- create agent my-agent

# start the agent (runs runtime + node supervisor)
npm run roma -- start my-agent
```

Open the UI (if available):

```
http://localhost:3000
```

To stop the running agent:

```bash
npm run roma -- stop my-agent
```

---

## 🧪 Example Usage

### Create an example agent from a template

```bash
npm run roma -- create example hello-world
npm run roma -- start hello-world
```

### Run a one-off task

```bash
scripts/run_task.sh --agent hello-world --task "fetch-data"
```

---

## 📁 Directory Structure

```
roma-installer-eng/
├── src/                # Core CLI + installer engine
├── templates/          # Agent/graph templates
├── examples/           # Example projects
├── scripts/            # Utility scripts
├── docs/               # Documentation
├── assets/             # Images and diagrams
├── package.json        # Dependencies and scripts
└── README.md           # This file
```

---

## 🧩 Configuration

Configuration is read (in order) from:

1. `./config/default.json`
2. `~/.roma/config.json`
3. Environment variables (`ROMA_*`)

Example `config/default.json`:

```json
{
  "runtime": "docker",
  "port": 3000,
  "logLevel": "info",
  "agentsDir": "./agents"
}
```

---

## 🔌 Extending Templates

To add a new agent template:

1. Create a folder in `templates/` with name `your-template`.
2. Add `template.json` describing inputs and variables.
3. Provide a graph in `templates/your-template/graph/`.
4. Update the CLI registry in `src/cli/templates.ts`.

Example `template.json`:

```json
{
  "name": "your-template",
  "description": "A short description",
  "version": "0.1.0",
  "variables": {
    "agent_name": "string",
    "api_key": "string"
  }
}
```

---

## 🛠️ Troubleshooting

* **Dependency install fails** → Ensure correct Node/Python versions.
* **Docker runtime fails** → Verify Docker daemon is running.
* **Port conflicts** → Change `port` in config or `ROMA_PORT` env var.
* **Logs** → Found under `logs/roma.log` and `agents/<agent-name>/logs/`.

When opening an issue, include:

* Steps to reproduce
* OS + versions
* Relevant logs

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch:

   ```bash
   git checkout -b feat/your-improvement
   ```
3. Make changes and run tests
4. Commit and push
5. Open a Pull Request

Run linting before submitting:

```bash
npm run lint
npm run test
```

---

## ✅ Pull Request Template

```
# PR Title

What changed and why:

- Summary of changes
- Related issues

How to test:
1. Steps
2. Expected result

Notes:
- Any breaking changes
```

---

## 🔒 Security

* Do not commit secrets
* Store credentials in `~/.roma/config.json`
* For production, use a secrets manager

---

## 🪪 License

MIT License © 2025 Sentient Labs

---

## 👥 Credits

Developed by **Sentient Labs** and open-source contributors.

---

## 📬 Links

* Project: [https://github.com/sezaras85/roma-installer-eng](https://github.com/sezaras85/roma-installer-eng)
* Issues: [https://github.com/sezaras85/roma-installer-eng/issues](https://github.com/sezaras85/roma-installer-eng/issues)
* Docs: [https://sentient-spark-learn.lovable.app](https://sentient-spark-learn.lovable.app)

---

*Created with ❤️ for the Sentient ecosystem — feel free to adapt and submit as a docs PR.*

```

---


