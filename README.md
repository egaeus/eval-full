# Eval

Practice app for ICFES-style questions (Colombia), university exams, and other types of assessments.

## Overview

Users answer questions. If the database has questions the user hasn’t answered yet, one is chosen from that set; otherwise an external AI service is used to generate a new question.

## Repository structure

This repo is a **parent workspace** that brings together two independent projects as **Git submodules**. Each subproject has its own repository, history, and Cursor configuration (rules, skills, commands).

- **Backend** (`eval-back/`): API and business logic — [eval-backend](https://github.com/egaeus/eval-backend) (Java 24, Spring Boot). → [Backend README](eval-back/README.md)
- **Frontend** (`eval-front/`): Web app, mobile-first — [eval-frontend](https://github.com/egaeus/eval-frontend) (Vite, React). → [Frontend README](eval-front/README.md)

## Getting started

### Clone with submodules

```bash
git clone --recurse-submodules git@github.com:egaeus/eval.git
cd eval
```

If you already cloned without submodules:

```bash
git submodule update --init --recursive
```

### Run backend

See [eval-back/README.md](eval-back/README.md). From the repo root:

```bash
cd eval-back
# follow backend README (e.g. Maven/Spring Boot)
```

### Run frontend

See [eval-front/README.md](eval-front/README.md). From the repo root:

```bash
cd eval-front
npm install
npm run dev
```

## Working with submodules

- Commit and push **inside** each subfolder (`eval-back/` or `eval-front/`) for code changes in that project.
- Commit in the **parent** repo when you want to update the **submodule reference** (the commit each submodule points to).
- Each subproject uses its own Cursor rules; use `eval-back/.cursor/` for backend work and `eval-front/.cursor/` for frontend work.

## License

See each subproject for its own license and terms.
