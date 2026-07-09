# FastAPI Intern Project

A hands-on onboarding project. You'll build a small **FastAPI** web service with a simple user + login system, backed by a **MySQL** database running on your own machine — and you'll do it using the same workflow a real software team uses: clone, work on a branch, and open a pull request for review.

> 📄 **Follow the onboarding guide.** Your mentor has shared a step-by-step guide (`FastAPI_Intern_Onboarding_Guide.pdf`) that walks through every step in detail. This README is the quick reference; the guide is the full walkthrough. When in doubt, follow the guide.

---

## ⚠️ Important: this project is insecure *on purpose*

The login system you'll build stores passwords in plain text and has no real authentication. That is a **deliberate teaching choice** so the moving parts stay easy to see. **Never build a real login system this way.** The final section of the onboarding guide explains exactly what's wrong and what production-grade code looks like — read it.

---

## What you'll build

A small API with four endpoints:

| Method | Path | What it does |
|--------|------|--------------|
| `GET`  | `/` | Health check |
| `POST` | `/users` | Register a new user |
| `GET`  | `/users/{id}` | Fetch a user by id |
| `POST` | `/login` | Check username + password |

...plus a MySQL `users` table and a working database connection.

## Planned project structure

You'll create these files as you work through the guide:

```
.
├── .devcontainer/
│   └── devcontainer.json      # (optional) defines the coding container
├── app/
│   ├── __init__.py
│   ├── main.py                # FastAPI routes
│   ├── config.py              # reads environment variables
│   ├── database.py            # DB connection/session
│   ├── models.py              # SQLAlchemy table definitions
│   ├── schemas.py             # Pydantic request/response models
│   └── crud.py                # database read/write helpers
├── .env                       # secrets & config — NOT committed
├── .env.example               # template showing what .env needs
├── .gitignore
├── requirements.txt           # Python dependencies
└── README.md
```

## Prerequisites

- Python 3.12+
- A GitHub account (your mentor will add you to this repo)
- GitHub Desktop — https://desktop.github.com
- VS Code — https://code.visualstudio.com
- MySQL (installed locally) — see the onboarding guide, Part 6
- Docker Desktop (optional, for the dev container) — https://www.docker.com/products/docker-desktop

## Quick start

```bash
# 1. Clone (your mentor will give you the URL)
git clone <REPO_URL>
cd <repo-folder>

# 2. Create YOUR working branch — never commit straight to main
git checkout -b your-name/fastapi-project
git push -u origin your-name/fastapi-project

# 3. Set up Python
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\Activate.ps1
pip install -r requirements.txt

# 4. Configure your database connection
cp .env.example .env             # then edit .env with your MySQL details

# 5. Run it
uvicorn app.main:app --reload --port 8000
```

Then open **http://localhost:8000/docs** to try the API.

---

## How you work on this repo (please read)

This repo uses a **branch + pull request** workflow. You do **not** commit to `main` directly.

1. **Work on your own branch** (created in step 2 above). All your commits go here.
2. **Commit often** with clear messages — e.g. "Add database connection", "Add register endpoint".
3. **Push** your branch as you go (`git push`).
4. **When the project is finished**, open a **pull request** from your branch into `main`.

`main` is protected: it requires a review before anything can be merged. Because GitHub does not allow you to approve your own pull request, your mentor will be the one to review, approve, and merge your work. That's expected — it's how the review step is supposed to work.

## Submitting your work (the pull request)

When everything runs and all four endpoints work:

1. Make sure every change is committed and pushed to your branch.
2. Double-check that **`.env` is NOT committed** — only `.env.example` belongs in the repo.
3. Open a pull request from your branch into `main` (see the onboarding guide, Part 8).
4. Give it a clear title and a short description of what you built and how to run it.
5. Your mentor will review it, may request changes, and will merge it once it's approved.

If your reviewer requests changes, just make them on the **same branch** and push again — the pull request updates automatically.

---

## Getting help

- Full walkthrough: the onboarding guide your mentor shared.
- Stuck on an error? Check the **Troubleshooting** appendix in the guide first.
- Still stuck? Ask your mentor — asking early is encouraged.
