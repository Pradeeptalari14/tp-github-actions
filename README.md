# ⚡ GitHub Actions Workflow Studio
> **Generate high-level, production-ready CI/CD pipelines with integrated Snyk/Trivy scans and secure multi-platform container pushes.**

[![Studio](https://img.shields.io/badge/Developer_Studio-Live-brightgreen)](https://pradeeptalari.me/tools/github-actions/)
[![Category](https://img.shields.io/badge/Category-cicd-blue)]()
[![Ecosystem](https://img.shields.io/badge/Portfolio%20Ecosystem-341%20Studios-6366f1.svg)](https://pradeeptalari.me/projects/)
[![Architecture DAG](https://img.shields.io/badge/Architecture-DAG%20%26%20Course-10b981.svg)](https://pradeeptalari.me/tools/repo-learning/)

---

## 🎛️ Studio Options — What the UI Generates

The studio has multiple configurable options. Each combination produces different output files.
This repository contains **one working example per option variant** so you can learn by diffing.

### Output Tabs (files the studio generates)
| Tab | Description |
|-----|-------------|
| `ci-cd.yml` | Generated in studio Output tab |
| `test.yml` | Generated in studio Output tab |
| `scheduled.yml` | Generated in studio Output tab |
| `release.yml` | Generated in studio Output tab |
| `Flow Diagram` | Generated in studio Output tab |

### Configurable Options
| Option | Available Values |
|--------|-----------------|
| **Language** | `Node.js` / `Python` / `Go` / `Java` |
| **Registry** | `GHCR` / `Docker Hub` / `AWS ECR` / `Azure ACR` |
| **Deploy** | `Kubernetes` / `ECS` / `App Service` / `SSH` |
| **Extras** | `Trivy Scan` / `CodeQL SAST` / `Dependabot` / `Slack notify` |

---

## 🏗️ Architecture Flow Diagram

![SRE Architecture Flow](docs/sre_architecture_flow.png)

```mermaid
graph TD
  PR[🔀 Pull Request] --> LINT[🔍 Lint]
  PR --> TEST[✅ Tests + Coverage]
  PR --> SCAN[🛡️ Trivy + CodeQL]
  LINT & TEST & SCAN -->|all pass| GATE{Branch?}
  GATE -->|main| BUILD[🐳 Docker Build]
  BUILD -->|push| GHCR[📦 GHCR Registry]
  GHCR -->|deploy| K8S[☸️ Kubernetes]
  K8S --> SLACK[💬 Slack Notify]
  GATE -->|feature| BLOCK[🚫 No Deploy]
```

---

## 📁 Repository Structure

```
tp-github-actions/
├── README.md          ← This file — complete learning guide
├── Dockerfile
├── package.json
├── package-lock.json
├── index.js
├── deploy/deployment.yaml
├── deploy/service.yaml
├── .github/workflows/ci-cd.yml
├── .github/workflows/scheduled.yml
├── .github/dependabot.yml
├── scripts/           ← Deployment + validation helpers
└── docs/USAGE.md      ← Extended usage guide
```

---

## ⚡ Quick Start

### Step 1 — Generate files from the Studio
1. Open **[GitHub Actions Workflow Studio Studio](https://pradeeptalari.me/tools/github-actions/)**
2. Select your option values in the UI
3. Watch the output update live in the editor
4. Click **Download** or **Copy** for each tab

### Step 2 — Use the example files in this repo
```bash
git clone https://github.com/Pradeeptalari14/tp-github-actions.git
cd tp-github-actions
# Browse examples/ to find the variant matching your needs
# Copy the relevant files into your project
```

---

## 🔄 Complete Start-to-End Workflow

```mermaid
graph TD
  PR[🔀 Pull Request] --> LINT[🔍 Lint]
  PR --> TEST[✅ Tests + Coverage]
  PR --> SCAN[🛡️ Trivy + CodeQL]
  LINT & TEST & SCAN -->|all pass| GATE{Branch?}
  GATE -->|main| BUILD[🐳 Docker Build]
  BUILD -->|push| GHCR[📦 GHCR Registry]
  GHCR -->|deploy| K8S[☸️ Kubernetes]
  K8S --> SLACK[💬 Slack Notify]
  GATE -->|feature| BLOCK[🚫 No Deploy]
```

---

## 📖 How Each Option Changes the Output

### Language
- **`Node.js`** — see `examples/` folder for generated output
- **`Python`** — see `examples/` folder for generated output
- **`Go`** — see `examples/` folder for generated output
- **`Java`** — see `examples/` folder for generated output

### Registry
- **`GHCR`** — see `examples/` folder for generated output
- **`Docker Hub`** — see `examples/` folder for generated output
- **`AWS ECR`** — see `examples/` folder for generated output
- **`Azure ACR`** — see `examples/` folder for generated output

### Deploy
- **`Kubernetes`** — see `examples/` folder for generated output
- **`ECS`** — see `examples/` folder for generated output
- **`App Service`** — see `examples/` folder for generated output
- **`SSH`** — see `examples/` folder for generated output

### Extras
- **`Trivy Scan`** — see `examples/` folder for generated output
- **`CodeQL SAST`** — see `examples/` folder for generated output
- **`Dependabot`** — see `examples/` folder for generated output
- **`Slack notify`** — see `examples/` folder for generated output

---

## 💡 SRE Compliance & Best Practices

| SRE Compliance Pillar | ❌ Anti-Pattern | ✅ Production Best Practice |
|---|---|---|
| **Pipeline Secrets** | Outputting secrets or credentials in logs | Use masked runner environments and OIDC keyless authentication |
| **Vulnerability Gates** | Deploying builds directly without checks | Enforce automated SAST (SonarQube) and image vulnerability (Trivy) gates |
| **Performance Optimization**| Downloading dependencies from scratch on every run | Add build caching keys (`actions/cache` or Maven/NPM local mount folders) |

## 🔐 Security Standards

- ❌ Never commit credentials, API keys, or database passwords directly to Git repositories.
- ✅ Reference dynamic parameters using cloud Secret Managers (Vault, AWS SSM Parameter Store, Key Vault).
- ✅ Enforce branch protection rules: require peer pull request reviews and green status checks.

---

## 📖 Resources

| Resource | Link |
|----------|------|
| Interactive Studio | [Open →](https://pradeeptalari.me/tools/github-actions/) |
| All 91 Studios | [Dashboard →](https://pradeeptalari.me/tools/) |
| SRE Provisioning Guide | [Handbook →](https://github.com/Pradeeptalari14/portfolio/blob/main/GITHUB_PROVISIONING_GUIDE.md) |

---
*Synchronized with [GitHub Actions Workflow Studio Studio](https://pradeeptalari.me/tools/github-actions/) & [Repository Learning DAG](https://pradeeptalari.me/tools/repo-learning/) — [Talari Pradeep Portfolio](https://pradeeptalari.me)*
