# CLAUDE.md — AI Assistant Guide for generative-ai-for-beginners

This file provides guidance for AI assistants (Claude, Copilot, etc.) working in this repository.

## Project Overview

**Generative AI for Beginners (v2)** is a Microsoft-authored open-source curriculum of 19 lessons teaching the fundamentals of building Generative AI applications. It is primarily an _educational content repository_, not a software application. The main artifacts are Markdown lesson files, Jupyter notebooks, and small TypeScript/Python code samples.

## Repository Layout

```
generative-ai-for-beginners/
├── 00-course-setup/          # Lesson 0 – environment setup
├── 01-introduction-to-genai/ # Lessons 01-18 follow the same pattern
├── ...
├── 18-fine-tuning/
├── .devcontainer/            # GitHub Codespaces / dev container config
├── .github/workflows/        # CI workflows (content validation only)
├── docs/                     # Docsify site assets
├── images/                   # Top-level repo images / metadata
├── presentations/            # PowerPoint & PDF slide decks
├── translations/             # Community translations (cn, es-mx, ja-jp, ko, pt-br)
├── .env.copy                 # Template for API key environment variables
├── requirements.txt          # Python dependencies
├── package.json              # Node.js dependencies + PDF conversion script
└── docsifytopdf.js           # Utility: convert Markdown curriculum to PDF
```

### Lesson directory pattern

Every numbered lesson follows this structure:

```
NN-lesson-name/
├── README.md               # Lesson content (learning goals, concepts, exercises)
├── images/                 # Diagrams and screenshots for this lesson
├── python/                 # Python code samples and Jupyter notebooks
│   ├── aoai-*.ipynb        # Azure OpenAI variant
│   └── oai-*.ipynb         # OpenAI API variant
├── typescript/             # TypeScript / Node.js samples
│   └── <project>/
│       ├── src/
│       ├── package.json
│       └── tsconfig.json
├── dotnet/                 # C# dotnet-interactive notebooks (selected lessons)
│   └── *.dib
└── translations/           # Per-lesson translated READMEs
    ├── cn/, es-mx/, ja-jp/, ko/, pt-br/
```

**Lesson types:**
- **Learn lessons** (01-05, 12-14, 16, 18): Conceptual — no mandatory coding
- **Build lessons** (06-11, 15, 17): Practical — Python and/or TypeScript code samples

## Languages & Technologies

| Layer | Tech |
|---|---|
| Lesson code (primary) | Python 3, Jupyter notebooks (`.ipynb`) |
| Lesson code (secondary) | TypeScript / Node.js |
| Lesson code (tertiary) | C# dotnet-interactive (`.dib`) |
| AI APIs | OpenAI SDK, Azure OpenAI SDK |
| Data science support | numpy, pandas, matplotlib, tiktoken |
| Notebook tooling | ipywidgets, tqdm |
| Node build tooling | ts-node, nodemon, rimraf |
| Site generation | Docsify + docsify-to-pdf |

## Environment Setup

### Python

```bash
pip install -r requirements.txt
```

Key packages: `openai>=0.28.0`, `python-dotenv`, `tiktoken`, `ipywidgets`, `numpy`, `pandas`, `matplotlib`, `tqdm`.

### Node.js / TypeScript

Root-level install (PDF conversion only):
```bash
npm install
```

Per-lesson TypeScript apps have their own `package.json` and must be installed separately:
```bash
cd NN-lesson-name/typescript/<project>/
npm install
npm run build    # compile TypeScript
npm start        # run
```

### API Keys

Copy `.env.copy` to `.env` and fill in the required values:

```
OPENAI_API_KEY=...
AZURE_OPENAI_ENDPOINT=...
AZURE_OPENAI_API_KEY=...
AZURE_OPENAI_DEPLOYMENT_NAME=...
AZURE_OPENAI_EMBEDDINGS_DEPLOYMENT_NAME=...
HUGGING_FACE_API_KEY=...
```

The current pinned Azure OpenAI API version in samples is `2024-02-01`.

### GitHub Codespaces / Dev Container

The `.devcontainer/` folder configures a ready-to-use environment. Opening the repo in Codespaces automatically installs Python and Node.js AI SDK dependencies via `.devcontainer/post-create.sh`.

## Available Scripts

| Command | Purpose |
|---|---|
| `npm run convert` | Convert Markdown curriculum to PDF via `docsify-to-pdf` |

There are no top-level test, lint, or build scripts. Each TypeScript lesson project has its own scripts (`build`, `start`).

## CI/CD (GitHub Actions)

All workflows live in `.github/workflows/`. They run **only on pull requests targeting `main`** and validate **content quality**, not code correctness.

| Workflow | Purpose |
|---|---|
| `validate-markdown.yml` | Checks broken relative paths, tracking IDs on URLs, locale-free URLs, and broken external URLs |
| `welcome-pr.yml` | Posts a welcome comment on new PRs |
| `welcome-issue.yml` | Posts a welcome comment on new issues |
| `stale.yml` | Marks stale issues and PRs |
| `lock.yml` | Locks closed issue conversations |

**There is no automated code compilation, testing, or linting in CI.**

## Writing & Content Conventions

These rules are enforced by the `validate-markdown.yml` CI workflow.

### URL formatting

- All external links **must** include a Microsoft tracking query parameter:
  ```
  https://docs.microsoft.com/azure/...?wt.mc_id=academic-105485-koreyst
  ```
- URLs must **not** contain locale segments like `/en-us/`.

### Relative paths

- Use `./` or `../` prefixes for all relative links within the repo.
- Images live in a per-lesson `./images/` folder.
- Paths in translated files (under `translations/`) must account for the extra directory depth.

### Notebook naming

- `aoai-` prefix → Azure OpenAI variant
- `oai-` prefix → OpenAI API direct variant
- Suffix `-assignment.ipynb` for student work; `-solution.ipynb` for the answer key
- Suffix `-simple.ipynb` for introductory / minimal versions

### Translation

- Translations go in `translations/<locale>/README.md` inside each lesson folder.
- **Only human translation is accepted** — no machine-translated (e.g., Google Translate) contributions.

## Working with Code Samples

### Python notebooks

Notebooks use `python-dotenv` to load `.env`:

```python
from dotenv import load_dotenv
import os
load_dotenv()
api_key = os.environ["OPENAI_API_KEY"]
```

### TypeScript samples

TypeScript projects use ES2020 targets and `@azure/openai` or the `openai` npm package. The typical dev loop:

```bash
npm install
npm run build   # tsc compile
npm start       # node dist/...
```

## Contributing Guidance for AI Assistants

1. **Content first** — This is a teaching repo. Clarity, accuracy, and beginner-friendliness matter more than code elegance.
2. **Do not add machine translations.** Only contribute human-reviewed translation updates.
3. **Preserve tracking IDs** on every external URL you add or modify.
4. **Avoid locale segments** (`/en-us/`) in any URL.
5. **Keep relative paths correct** — pay attention to depth when working inside `translations/` subdirectories.
6. **No test infrastructure exists** — do not create test files or CI jobs for code compilation unless specifically requested.
7. **Lesson structure is intentional** — follow the existing `python/`, `typescript/`, `dotnet/`, `translations/` layout when adding content to a lesson.
8. **API key hygiene** — never commit real API keys. Use `.env` (gitignored) or `.env.copy` as the template.
9. **Notebook variants** — when adding new notebook examples, provide both `aoai-` and `oai-` variants unless only one API provider makes sense for the lesson.
10. **CLA required** — all human contributors must sign the Microsoft CLA; this is handled automatically via bot on PRs.

## Key Files Reference

| File | Purpose |
|---|---|
| `README.md` | Curriculum overview and lesson index |
| `CONTRIBUTING.md` | Contribution guidelines (URL conventions, translation rules, CLA) |
| `requirements.txt` | Python package dependencies |
| `package.json` | Node.js dependencies and `convert` script |
| `.env.copy` | Template for all required API key environment variables |
| `.devcontainer/devcontainer.json` | Codespaces environment definition |
| `.devcontainer/post-create.sh` | SDK installation script run after container creation |
| `docsifytopdf.js` | PDF export utility |
