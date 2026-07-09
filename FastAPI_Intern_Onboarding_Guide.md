# FastAPI Intern Onboarding Project

**A step-by-step guide: from an empty GitHub repo to a running FastAPI service backed by a local MySQL database.**

---

## Overview

Welcome! This project walks you through the full "developer loop" you'll use every day: getting code from GitHub, opening it in an editor, running it inside a reproducible environment, and building a small but real web service.

By the end you will have built a tiny FastAPI application with a user/login system, backed by a MySQL database running on your own machine.

> ⚠️ **Read this first.** The login system in this project is **deliberately insecure**. It stores passwords in plain text and has no real authentication. That is a *teaching choice* so you can see the moving parts clearly before we add security. **Never** ship anything like it. The final section, *Security: why this is unsafe and how to fix it*, explains exactly what's wrong and what production code looks like.

### What you'll learn

1. Clone the project repository (using GitHub Desktop) and create your own working **branch**.
2. Open the cloned repo in VS Code.
3. Understand containers and Docker, and open the repo in a dev container.
4. Set up a Python virtual environment (`.venv`), install extensions, and manage environment variables.
5. Build a small FastAPI app with a user + login system.
6. Install MySQL locally, create a database and a `users` table, and connect FastAPI to it.
7. Push your branch and open a **pull request** so your work can be reviewed and merged.

### Prerequisites

- A computer running Windows, macOS, or Linux.
- A **GitHub account** (free): https://github.com/join
- Willingness to use a terminal occasionally. Every terminal step is written out for you.

### Estimated time

Roughly **3–5 hours**, split across the parts below. It's fine to do it over a couple of sessions.

### What the finished project looks like

```
intern-fastapi-project/
├── .devcontainer/
│   └── devcontainer.json      # Defines the coding container
├── app/
│   ├── __init__.py
│   ├── main.py                # FastAPI routes
│   ├── config.py              # Reads environment variables
│   ├── database.py            # DB connection/session
│   ├── models.py              # SQLAlchemy table definitions
│   ├── schemas.py             # Pydantic request/response models
│   └── crud.py                # Database read/write helpers
├── .env                       # Secrets & config (NOT committed)
├── .env.example               # Template showing what .env needs
├── .gitignore
├── requirements.txt           # Python dependencies
└── README.md
```

---

## Part 1 — Clone the repository and create your branch

> **You will be given a repository.** Your mentor has created a GitHub repo for this project and will share its link (and give you access) separately. You don't need to create your own repo — you'll **clone** the one you're given, then do all of your work on a **branch**. This mirrors how real teams work.

### 1.1 A 60-second mental model

- **Git** is a tool that tracks every change to your files (version control). It runs on your machine.
- **GitHub** is a website that hosts Git repositories in the cloud so teams can share code.
- A **repository** ("repo") is a project folder that Git is tracking.
- **Cloning** means downloading a copy of a GitHub repo to your computer, wired up so you can push changes back.
- A **branch** is an independent line of work inside the repo. The default branch is usually called `main`. When you create your own branch, you get a private workspace where your changes don't disturb `main` until they're reviewed.
- A **pull request (PR)** is how you propose merging your branch back into `main`. It's where teammates review your code before it becomes official. You'll open one at the very end (Part 8).

> **Why branch instead of committing straight to `main`?** `main` is meant to always be in a working, trusted state. If everyone edited it directly, one broken change could break the project for the whole team. A branch lets you experiment freely, and the pull request gives someone a chance to check your work before it lands. Get comfortable with this habit now — it's used on essentially every professional software team.

### 1.2 Install GitHub Desktop

GitHub Desktop is a friendly graphical app for the most common Git actions, so you don't have to memorise commands yet.

1. Download it from https://desktop.github.com
2. Install and open it.
3. Sign in with your GitHub account (**File → Options → Accounts → Sign in**). If you don't have a GitHub account yet, create a free one at https://github.com/join, then make sure your mentor has added you to the project repo.

### 1.3 Clone the repository you were given

Your mentor will give you the repo's URL (it looks like `https://github.com/<org-or-user>/<repo-name>`).

**Using GitHub Desktop:**

1. Go to **File → Clone repository**.
2. If the repo appears under the **GitHub.com** tab, select it. Otherwise switch to the **URL** tab and paste the link your mentor shared.
3. Choose a **Local path** where the folder will live (for example `Documents/code`).
4. Click **Clone**.

That's it — you now have a local copy. GitHub Desktop will show your commit history and any changes you make.

> **Command-line alternative** (if you prefer, or don't want GitHub Desktop). Replace the URL with the one your mentor gave you:
> ```bash
> git clone https://github.com/<org-or-user>/<repo-name>.git
> cd <repo-name>
> ```

### 1.4 Create your working branch

Before making **any** changes, create a branch to work on. Give it a clear name — a common convention is your name or the feature, e.g. `alice/fastapi-project` or `feature/user-login`.

**Using GitHub Desktop:**

1. Make sure the **Current branch** (top of the window) shows `main`.
2. Click **Current branch → New branch**.
3. Type your branch name (e.g. `alice/fastapi-project`), confirm it's based on `main`, and click **Create branch**.
4. GitHub Desktop switches you onto the new branch. Click **Publish branch** to push it up to GitHub so it exists there too.

> **Command-line alternative:**
> ```bash
> git checkout -b alice/fastapi-project      # create the branch and switch to it
> git push -u origin alice/fastapi-project   # publish it to GitHub
> ```

From now on, every change you make happens on your branch, not on `main`. You can always confirm which branch you're on from the **Current branch** button in GitHub Desktop (or run `git branch` in a terminal — the one with `*` next to it is active).

### 1.5 The core Git loop (you'll repeat this constantly)

Whenever you make changes on your branch:

1. **Commit** — save a snapshot of your changes with a short message ("Add login route").
2. **Push** — upload those commits to GitHub (onto *your branch*).

In GitHub Desktop: edited files appear on the left → type a **Summary** → click **Commit to `<your-branch>`** → click **Push origin**. That's the whole loop.

> **Commit often.** Small, frequent commits with clear messages are much easier to understand (and undo) than one giant commit at the end. A good rule of thumb: commit each time you finish a small, working piece — "Add database connection", "Add register endpoint", and so on.

---

## Part 2 — Open the cloned repo in VS Code

**VS Code** (Visual Studio Code) is a free, popular code editor from Microsoft.

### 2.1 Install VS Code

Download from https://code.visualstudio.com and install.

### 2.2 Open the folder

Two easy ways:

- **From GitHub Desktop:** with your repo selected, click **Repository → Open in Visual Studio Code** (or the "Open in Visual Studio Code" button on the main screen).
- **From VS Code:** **File → Open Folder…** and select your `intern-fastapi-project` folder.

> Always open the **folder**, not a single file. VS Code treats the open folder as your "workspace" and many features depend on that.

### 2.3 The built-in terminal

You'll run commands from inside VS Code. Open the integrated terminal with **View → Terminal** (or `` Ctrl+` `` / `` Cmd+` ``). It opens already pointing at your project folder.

---

## Part 3 — Open the repo in a container for coding

### 3.1 What is a container? (plain-English version)

Imagine you write code that works perfectly on your laptop, then a teammate runs it and it breaks — different Python version, a missing library, a different operating system. This is the classic *"but it works on my machine"* problem.

A **container** solves this. A container is a lightweight, isolated box that bundles your app **together with everything it needs to run**: the right operating-system libraries, the right Python version, the right tools. Anyone who runs the container gets the exact same environment, every time.

A useful analogy: a shipping container. It doesn't matter what's inside or which ship, truck, or crane handles it — the *outside* is standardised, so it moves anywhere predictably. Software containers do the same for programs.

**Container vs. virtual machine (VM):** A VM emulates an entire computer, including a full operating system — heavy and slow to start (gigabytes, minutes). A container shares the host machine's operating-system kernel and only packages what's above it — light and fast (megabytes, seconds). For development, containers are usually the better fit.

### 3.2 What is Docker?

**Docker** is the most common tool for building and running containers. A few terms you'll hear:

- **Image** — a read-only blueprint for a container (e.g. "Python 3.12 on Debian, with these packages"). Think of it as a class.
- **Container** — a running instance of an image. Think of it as an object created from that class. You can start many containers from one image.
- **Dockerfile** — a text recipe describing how to build an image.
- **Docker Hub / registries** — online libraries of ready-made images you can pull down.

### 3.3 Install Docker Desktop

1. Download **Docker Desktop** from https://www.docker.com/products/docker-desktop
2. Install it and start it. Wait until the whale icon in your menu bar/system tray shows "Docker Desktop is running."
3. Verify from a terminal:
   ```bash
   docker --version
   ```
   You should see a version number.

> **Windows note:** Docker Desktop uses WSL 2 (Windows Subsystem for Linux). If prompted, follow Docker's prompt to install/enable WSL 2 — it's a one-time setup.

### 3.4 Why bother with a container for *this* project?

So that your Python version, FastAPI, and tooling are identical no matter whose machine runs the code. VS Code has a feature called **Dev Containers** that opens your project *inside* a container while you keep using the normal VS Code interface.

### 3.5 Install the Dev Containers extension

1. In VS Code, open the **Extensions** panel (the square icon on the left sidebar, or `Ctrl+Shift+X`).
2. Search for **"Dev Containers"** (publisher: Microsoft) and click **Install**.

### 3.6 Add a dev container definition

In your project, create a folder named `.devcontainer` and inside it a file named `devcontainer.json`:

```json
{
  "name": "FastAPI Intern Project",
  "image": "mcr.microsoft.com/devcontainers/python:3.12",
  "customizations": {
    "vscode": {
      "extensions": [
        "ms-python.python",
        "ms-python.vscode-pylance",
        "ms-azuretools.vscode-docker"
      ]
    }
  },
  "forwardPorts": [8000],
  "postCreateCommand": "pip install -r requirements.txt"
}
```

What this says, line by line:

- `image` — start from Microsoft's ready-made Python 3.12 dev image (no Dockerfile needed).
- `customizations.vscode.extensions` — automatically install these VS Code extensions inside the container.
- `forwardPorts` — expose port `8000` (where FastAPI will run) so you can open it in your browser.
- `postCreateCommand` — after the container is built, install our Python dependencies.

### 3.7 Reopen the project in the container

1. Press `F1` (or `Ctrl+Shift+P`) to open the Command Palette.
2. Type and select **"Dev Containers: Reopen in Container"**.
3. The first build takes a few minutes (Docker downloads the image). Later opens are fast.

When it finishes, the bottom-left corner of VS Code shows a green badge like **"Dev Container: FastAPI Intern Project"**. You're now editing *inside* the container. The integrated terminal now runs Linux commands inside that container.

> **About MySQL and the container:** In this guide we install MySQL **on your host machine** (Part 6), and run the FastAPI code either locally or in the dev container. If your FastAPI app runs *inside the container* and needs to reach MySQL running on your *host*, use the special hostname `host.docker.internal` instead of `localhost` in your database URL. We'll point this out again when it matters. If you'd rather keep things simplest, you can also just run the FastAPI app directly on your host (Part 4) and skip the container for now — the container is a "nice to have" you can come back to.

---

## Part 4 — Python environment, extensions, and environment variables

This part has two ideas that are easy to confuse. Read this box carefully:

> **`.venv` vs. `.env` — they are different things!**
> - **`.venv`** is a *folder* holding an isolated Python installation for this project (a "virtual environment"). It keeps this project's packages separate from other projects.
> - **`.env`** is a *file* holding configuration values and secrets (like your database password) as `KEY=value` lines. Your code reads these at runtime.
>
> The task title says *"generating correct `.venv` environment variables"* — in practice that means **(a)** create the `.venv` virtual environment, and **(b)** create a `.env` file with the right variables. We'll do both.

### 4.1 Install the Python extension

If you're *not* using the dev container (or want it on your host too): in VS Code Extensions, install **"Python"** by Microsoft. It bundles Pylance (smart autocomplete and type checking). The dev container in Part 3 already installs these automatically.

### 4.2 Create a virtual environment (`.venv`)

Open the VS Code terminal in your project folder and run:

```bash
# Create the virtual environment in a folder called .venv
python -m venv .venv
```

Then **activate** it (this tells your terminal to use the project's isolated Python):

```bash
# macOS / Linux
source .venv/bin/activate

# Windows (PowerShell)
.venv\Scripts\Activate.ps1

# Windows (Command Prompt)
.venv\Scripts\activate.bat
```

When active, your terminal prompt shows `(.venv)` at the start. 

> **Tell VS Code to use it:** press `Ctrl+Shift+P` → **"Python: Select Interpreter"** → pick the one that says `.venv`. Now VS Code's "Run" button and terminals use the right Python automatically.

> **Inside a dev container**, the container's Python is already isolated, so a separate `.venv` is optional. It doesn't hurt, but you can skip it there.

### 4.3 Declare dependencies

Create a file named `requirements.txt` at the project root:

```
fastapi>=0.110
uvicorn[standard]>=0.29
sqlalchemy>=2.0
pymysql>=1.1
cryptography>=42.0
pydantic>=2.6
pydantic-settings>=2.2
```

What each is for:

- **fastapi** — the web framework.
- **uvicorn** — the server that runs your FastAPI app.
- **sqlalchemy** — talks to the database in Python (an ORM).
- **pymysql** — the driver SQLAlchemy uses to speak MySQL.
- **cryptography** — required by PyMySQL for MySQL 8's default login method.
- **pydantic / pydantic-settings** — data validation and reading `.env` files.

Install them (with your `.venv` active):

```bash
pip install -r requirements.txt
```

### 4.4 Create your environment variables (`.env`)

Create a file named `.env.example` at the project root. This is a *template* that's safe to commit — it shows what variables are needed **without** real secrets:

```
# .env.example — copy this to .env and fill in real values
DATABASE_URL=mysql+pymysql://intern:CHANGE_ME@localhost:3306/intern_app
```

Now copy it to a real `.env` (this one holds real values and is **never committed**):

```bash
cp .env.example .env
```

Edit `.env` so it matches the MySQL user/password/database you'll create in Part 6. A working example:

```
DATABASE_URL=mysql+pymysql://intern:intern_password@localhost:3306/intern_app
```

Reading that connection string left to right: `mysql+pymysql` (use MySQL via the PyMySQL driver) → `intern` (username) → `intern_password` (password) → `localhost:3306` (server address and port) → `intern_app` (database name).

> If your FastAPI app runs **inside the dev container** but MySQL runs on your **host**, change `localhost` to `host.docker.internal` in `.env`.

### 4.5 Keep secrets out of Git

Open the `.gitignore` file (the project repo should already include one; if it's missing, create it at the project root) and make sure these lines are present — add them if not:

```
.venv/
.env
__pycache__/
*.pyc
```

> **Why this matters:** `.env` contains your database password. If you commit it to GitHub, anyone with repo access sees it. Committing secrets is one of the most common real-world security mistakes — build the habit now of keeping them out of version control.

---

## Part 5 — Build the FastAPI application

We'll build in two stages: first a "hello world" to confirm everything runs, then the user/login system.

### 5.1 Make the `app` package

Create a folder named `app`, and inside it an empty file named `__init__.py` (this makes `app` an importable Python package).

### 5.2 Hello world

Create `app/main.py`:

```python
from fastapi import FastAPI

app = FastAPI(title="Intern User Service")


@app.get("/")
def read_root():
    return {"status": "ok", "message": "FastAPI is running"}
```

Run the server (from the project root, `.venv` active):

```bash
uvicorn app.main:app --reload --port 8000
```

- `app.main:app` means "in the file `app/main.py`, use the object named `app`."
- `--reload` restarts the server automatically when you save changes.

Open your browser to **http://localhost:8000** — you should see the JSON message. Now open **http://localhost:8000/docs**. FastAPI auto-generates an interactive API documentation page (Swagger UI). You'll use it to test every endpoint without writing any frontend code.

Press `Ctrl+C` in the terminal to stop the server.

### 5.3 Configuration loader

Create `app/config.py` — this reads your `.env`:

```python
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    # Loads variables from the .env file. DATABASE_URL -> database_url
    model_config = SettingsConfigDict(env_file=".env", extra="ignore")

    database_url: str


settings = Settings()
```

### 5.4 Database connection

Create `app/database.py`:

```python
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker, declarative_base

from app.config import settings

# The engine manages the actual connection pool to MySQL.
engine = create_engine(settings.database_url, echo=True, pool_pre_ping=True)

# A session is one "conversation" with the database.
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

# Base class that our table models will inherit from.
Base = declarative_base()


def get_db():
    """FastAPI dependency: opens a DB session per request, closes it after."""
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

- `echo=True` logs the SQL being run — great for learning; turn it off later.
- `get_db` is a **dependency**: FastAPI calls it for each request that needs the database and guarantees the session is closed afterward.

### 5.5 The table model

Create `app/models.py`:

```python
from sqlalchemy import Column, Integer, String

from app.database import Base


class User(Base):
    __tablename__ = "users"

    id = Column(Integer, primary_key=True, index=True)
    username = Column(String(50), unique=True, index=True, nullable=False)
    # ⚠️ INSECURE: storing the password as plain text. See the Security section.
    password = Column(String(255), nullable=False)
    email = Column(String(120), nullable=True)
    full_name = Column(String(120), nullable=True)
```

This class describes the `users` table. Each attribute is a column.

### 5.6 Request/response shapes

Create `app/schemas.py`. These **Pydantic** models validate incoming JSON and control what goes back out:

```python
from pydantic import BaseModel


class UserCreate(BaseModel):
    username: str
    password: str
    email: str | None = None
    full_name: str | None = None


class UserOut(BaseModel):
    # Note: password is intentionally NOT included, so we never send it back.
    id: int
    username: str
    email: str | None = None
    full_name: str | None = None

    # Lets Pydantic read data straight from a SQLAlchemy object.
    model_config = {"from_attributes": True}


class LoginRequest(BaseModel):
    username: str
    password: str
```

> Notice `UserOut` omits `password`. Even in an intentionally insecure demo, never echo a password back in a response.

### 5.7 Database helper functions (CRUD)

Create `app/crud.py`. "CRUD" = Create, Read, Update, Delete:

```python
from sqlalchemy.orm import Session

from app import models, schemas


def get_user_by_username(db: Session, username: str) -> models.User | None:
    return db.query(models.User).filter(models.User.username == username).first()


def get_user_by_id(db: Session, user_id: int) -> models.User | None:
    return db.query(models.User).filter(models.User.id == user_id).first()


def create_user(db: Session, user: schemas.UserCreate) -> models.User:
    # ⚠️ INSECURE: password stored exactly as received (no hashing).
    new_user = models.User(**user.model_dump())
    db.add(new_user)
    db.commit()
    db.refresh(new_user)  # reload so we get the auto-generated id
    return new_user
```

### 5.8 Wire up the routes

Replace the contents of `app/main.py` with the full version:

```python
from fastapi import Depends, FastAPI, HTTPException
from sqlalchemy.orm import Session

from app import crud, models, schemas
from app.database import Base, engine, get_db

# Create tables that don't exist yet (fine for a learning project).
Base.metadata.create_all(bind=engine)

app = FastAPI(title="Intern User Service")


@app.get("/")
def read_root():
    return {"status": "ok", "message": "FastAPI is running"}


@app.post("/users", response_model=schemas.UserOut, status_code=201)
def register_user(user: schemas.UserCreate, db: Session = Depends(get_db)):
    if crud.get_user_by_username(db, user.username):
        raise HTTPException(status_code=400, detail="Username already taken")
    return crud.create_user(db, user)


@app.get("/users/{user_id}", response_model=schemas.UserOut)
def read_user(user_id: int, db: Session = Depends(get_db)):
    user = crud.get_user_by_id(db, user_id)
    if user is None:
        raise HTTPException(status_code=404, detail="User not found")
    return user


@app.post("/login")
def login(creds: schemas.LoginRequest, db: Session = Depends(get_db)):
    user = crud.get_user_by_username(db, creds.username)
    # ⚠️ INSECURE: plain-text comparison, no hashing, no tokens, no lockout.
    if user is None or user.password != creds.password:
        raise HTTPException(status_code=401, detail="Invalid username or password")
    return {"message": f"Welcome, {user.username}!"}
```

You now have four endpoints: a health check, register, fetch-by-id, and login. Don't run it yet — it needs a database, which we set up next.

---

## Part 6 — MySQL locally: database, schema, table, and connection

**MySQL** is a widely used relational database. This section is the most detailed on purpose.

> **Terminology heads-up:** In MySQL, the words **"schema"** and **"database"** mean the *same thing*. `CREATE SCHEMA foo;` and `CREATE DATABASE foo;` are identical. So "create a user table in a schema" just means "create a `users` table inside a database." (In some other systems like PostgreSQL, a schema is a namespace *inside* a database — but not in MySQL.)

### 6.1 Install MySQL

Pick your operating system.

**Windows**
1. Download the **MySQL Installer** from https://dev.mysql.com/downloads/installer/
2. Run it and choose the **Developer Default** (or **Server only**) setup.
3. When prompted, set a **root password** and *write it down*.
4. Keep the default port **3306**.
5. Finish; MySQL runs as a background service.

**macOS (with Homebrew)**
```bash
brew install mysql
brew services start mysql        # start MySQL now and on login
mysql_secure_installation        # set a root password, answer the prompts
```
(No Homebrew? Alternatively download the DMG installer from https://dev.mysql.com/downloads/mysql/)

**Any OS — the Docker shortcut (optional)**
If installing feels heavy, run MySQL in a container instead:
```bash
docker run --name intern-mysql \
  -e MYSQL_ROOT_PASSWORD=rootpassword \
  -e MYSQL_DATABASE=intern_app \
  -p 3306:3306 \
  -d mysql:8
```
This starts MySQL 8 on port 3306 and creates the `intern_app` database for you. (You'd still create the `intern` user below.)

### 6.2 Connect to MySQL

Open a terminal and log in as root:

```bash
mysql -u root -p
```

Enter the root password you set. Your prompt changes to `mysql>`. You're now issuing SQL commands.

> Prefer a graphical tool? **MySQL Workbench** (bundled with the Windows installer, or from https://dev.mysql.com/downloads/workbench/) lets you run the same SQL in a window. Either approach works.

### 6.3 Create the database (schema)

At the `mysql>` prompt:

```sql
CREATE DATABASE intern_app
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;
```

- `utf8mb4` character set means full Unicode support (including emoji). It's the sensible default for MySQL.

Confirm it exists:

```sql
SHOW DATABASES;
```

You should see `intern_app` in the list.

### 6.4 Create a dedicated database user

Logging in as `root` from your app is bad practice. Create a limited user your app will use:

```sql
CREATE USER 'intern'@'localhost' IDENTIFIED BY 'intern_password';
GRANT ALL PRIVILEGES ON intern_app.* TO 'intern'@'localhost';
FLUSH PRIVILEGES;
```

- The first line creates the user `intern` with a password.
- The second grants it full rights **only** on the `intern_app` database (not the whole server).
- `FLUSH PRIVILEGES` reloads the permission tables.

> If your FastAPI app will connect **from inside a Docker container**, the connection appears to come from a different host, so also create `'intern'@'%'` (any host) with the same grant. For a purely local setup, `'localhost'` is enough.

### 6.5 Create the `users` table

Switch into the database, then create the table:

```sql
USE intern_app;

CREATE TABLE users (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  username   VARCHAR(50)  NOT NULL UNIQUE,
  password   VARCHAR(255) NOT NULL,
  email      VARCHAR(120),
  full_name  VARCHAR(120)
);
```

Column notes:

- `id INT AUTO_INCREMENT PRIMARY KEY` — a unique number MySQL fills in automatically for each row; the primary key identifies each user.
- `username VARCHAR(50) NOT NULL UNIQUE` — required, and no two users can share one.
- `password VARCHAR(255)` — sized to comfortably hold a hashed password *later* (a real hash is long). For now it holds plain text. ⚠️
- `email`, `full_name` — optional (they allow `NULL`).

Inspect what you built:

```sql
DESCRIBE users;
```

> **Note:** Our FastAPI code also calls `Base.metadata.create_all()`, which will create the `users` table if it's missing. Creating it here by hand is to teach you the SQL and let you verify the connection independently. Because both use the same column names/types, they won't conflict.

Add a quick test row so you have something to log in with:

```sql
INSERT INTO users (username, password, email, full_name)
VALUES ('alice', 'password123', 'alice@example.com', 'Alice Intern');
```

Read it back:

```sql
SELECT id, username, email FROM users;
```

Exit MySQL:

```sql
EXIT;
```

### 6.6 Confirm FastAPI can reach the database

Make sure your `.env` matches the user, password, and database you just created:

```
DATABASE_URL=mysql+pymysql://intern:intern_password@localhost:3306/intern_app
```

Now start the app (project root, `.venv` active):

```bash
uvicorn app.main:app --reload --port 8000
```

If the server starts without a database error, the connection works. Because `echo=True`, you'll see SQL statements printed in the terminal — including the check for the `users` table on startup.

---

## Part 7 — Run it end to end

With the server running, open the interactive docs: **http://localhost:8000/docs**

Test each endpoint right from the browser:

1. **Register a user** — expand `POST /users`, click **Try it out**, and send:
   ```json
   {
     "username": "bob",
     "password": "hunter2",
     "email": "bob@example.com",
     "full_name": "Bob Intern"
   }
   ```
   You should get a `201` response with the new user's `id` — and no password in the response.

2. **Fetch that user** — expand `GET /users/{user_id}`, enter the `id` you just got, and execute.

3. **Log in** — expand `POST /login` and send:
   ```json
   { "username": "bob", "password": "hunter2" }
   ```
   Correct credentials return a welcome message; a wrong password returns `401`.

4. **Confirm it persisted** — log into MySQL again (`mysql -u root -p`), run `USE intern_app; SELECT * FROM users;`, and see `bob` stored in the table.

If all four work, congratulations — you've built a full request → API → database → response loop. Make sure your latest changes are **committed and pushed** to your branch (Part 1.5) before moving on.

---

## Part 8 — Open a pull request

Your project works and everything is pushed to **your branch**. The final step is to propose merging it into `main` by opening a **pull request (PR)** — the same way you'd hand off finished work on a real team.

### 8.1 What a pull request is (and why)

A pull request says: *"Here's the work I did on my branch — please review it and, if it looks good, merge it into `main`."* It gives your mentor a single place to read your changes, leave comments, request tweaks, and finally approve and merge. Nothing lands on `main` until the PR is merged, which is exactly the safety net we set up back in Part 1.

### 8.2 Before you open it — a quick checklist

- [ ] The app runs and all four endpoints work (Part 7).
- [ ] Every change is **committed** with a clear message and **pushed** to your branch.
- [ ] Your **`.env` is *not* committed** — only `.env.example` should be in the repo. (Double-check in GitHub Desktop's history, or run `git status` and confirm `.env` isn't listed as tracked.)
- [ ] You've updated the `README.md` if your mentor asked you to (e.g. a short "how to run this" note).

> **Why the `.env` check matters here especially.** A pull request makes your changes visible to reviewers. If a secret slipped into a commit, this is the moment it gets exposed. Confirming `.env` is ignored (Part 4.5) before you open the PR is a habit worth building.

### 8.3 Open the pull request

**Option A — from GitHub Desktop (easiest):**

1. Make sure you've pushed your latest commits (**Push origin**).
2. Click **Branch → Create pull request** (or the **Preview Pull Request** button). GitHub Desktop opens your browser at the "Open a pull request" page on GitHub.

**Option B — from the GitHub website:**

1. Open the repo on https://github.com. After a push, GitHub often shows a yellow banner with a **Compare & pull request** button — click it.
2. If there's no banner, go to the **Pull requests** tab → **New pull request**. Set **base** to `main` (where your work is going *to*) and **compare** to your branch (where your work is coming *from*), then click **Create pull request**.

### 8.4 Fill it in well

1. **Title** — a short summary, e.g. *"Add FastAPI user + login system with MySQL"*.
2. **Description** — a few lines covering what you built, how to run it, and anything you want feedback on. A good example: *"Adds a FastAPI service with register, login, and fetch-user endpoints, backed by a MySQL users table. To run: copy .env.example to .env, install requirements, then start uvicorn. Open to feedback on the project structure."*
3. Click **Create pull request**.

That's the finish line for the intern side. Your mentor will now see the PR, review it, possibly leave comments, and merge it.

### 8.5 If your reviewer asks for changes

This is normal and expected — it's the whole point of review. To respond:

1. Make the requested edits **on the same branch** in VS Code.
2. **Commit and push** them (Part 1.5).
3. The pull request updates **automatically** — the new commits appear in it. No need to open a new PR.
4. Reply to the reviewer's comments so they know what you changed.

Once it's approved and merged, your branch's work becomes part of `main`. You've completed the full professional loop: **clone → branch → build → commit → push → pull request → review → merge.** 🎉

---

## Security: why this is unsafe and how to fix it

This app was built to be **easy to read**, not safe. Understanding *why* it's insecure is a core learning goal — here's the honest list.

**What's wrong with it:**

- **Passwords are stored in plain text.** Anyone who can read the database sees every password. Because people reuse passwords, this endangers their other accounts too.
- **Login compares plain text.** No hashing means a leaked database is instantly a leaked credential list.
- **No sessions or tokens.** A successful login just returns a message; there's nothing proving *"I logged in"* on later requests.
- **No brute-force protection.** Nothing stops an attacker from trying millions of passwords.
- **No transport security.** Running over plain HTTP means credentials travel unencrypted.
- **Weak password rules.** Nothing enforces length or complexity.

**How real code fixes each (your next-steps checklist):**

- [ ] **Hash passwords** with a password-hashing algorithm such as **bcrypt** or **argon2** (e.g. via the `passlib` library). Store only the hash; compare hashes at login, never plain text.
- [ ] **Issue tokens** after login — commonly **JWTs** — and require them on protected endpoints. FastAPI's `OAuth2PasswordBearer` helpers are built for this.
- [ ] **Rate-limit** login attempts and add lockouts/backoff after repeated failures.
- [ ] **Serve over HTTPS** (TLS), never plain HTTP, in anything real.
- [ ] **Enforce password policy** and validate all input.
- [ ] **Never log or return** passwords or secrets.

FastAPI's official security tutorial is the natural next project: https://fastapi.tiangolo.com/tutorial/security/

> The single most important habit to take away: **treat passwords as radioactive.** Never store, compare, log, or transmit them in plain text.

---

## Appendix A — Command cheat sheet

| Goal | Command |
|------|---------|
| Clone a repo (CLI) | `git clone <url>` |
| Create & switch to a branch | `git checkout -b my-branch` |
| Publish branch to GitHub | `git push -u origin my-branch` |
| See which branch you're on | `git branch` |
| Stage all changes | `git add .` |
| Commit changes | `git commit -m "message"` |
| Push commits to your branch | `git push` |
| Create virtual env | `python -m venv .venv` |
| Activate venv (mac/Linux) | `source .venv/bin/activate` |
| Activate venv (Windows PS) | `.venv\Scripts\Activate.ps1` |
| Install dependencies | `pip install -r requirements.txt` |
| Run the API | `uvicorn app.main:app --reload --port 8000` |
| Log into MySQL | `mysql -u root -p` |
| Check Docker | `docker --version` |
| List running containers | `docker ps` |

## Appendix B — Troubleshooting

- **`ModuleNotFoundError` / packages not found** — your `.venv` probably isn't active, or VS Code is using the wrong interpreter. Re-activate it and run *Python: Select Interpreter*.
- **`Access denied for user 'intern'`** — the username/password in `.env` doesn't match what you created in MySQL, or you granted privileges to a different host. Re-check Part 6.4.
- **`Can't connect to MySQL server` / connection refused** — MySQL isn't running (start the service / `brew services start mysql` / check Docker Desktop), or the port/host in `.env` is wrong.
- **`RuntimeError: 'cryptography' package is required`** — install it: `pip install cryptography` (it's already in `requirements.txt`).
- **App in a container can't reach host MySQL** — change `localhost` to `host.docker.internal` in `.env`, and make sure you created `'intern'@'%'` (Part 6.4).
- **Port 8000 already in use** — run on another port: `uvicorn app.main:app --reload --port 8001`.

## Appendix C — Mini glossary

- **Repository (repo)** — a project tracked by Git.
- **Clone** — a local copy of a remote repo.
- **Branch** — an independent line of work inside a repo; keeps your changes separate from `main`.
- **`main`** — the default, trusted branch the project builds from.
- **Commit / push** — save a snapshot / upload it to GitHub.
- **Pull request (PR)** — a proposal to merge your branch into `main`, where it gets reviewed.
- **Merge** — combining an approved branch's changes into `main`.
- **Container** — an isolated box bundling an app with everything it needs to run.
- **Image** — the blueprint a container is created from.
- **Virtual environment (`.venv`)** — an isolated per-project Python setup.
- **Environment variable (`.env`)** — a `KEY=value` configuration value read at runtime.
- **ORM** — Object-Relational Mapper; lets you use database rows as Python objects (SQLAlchemy).
- **Endpoint / route** — a URL your API responds to.
- **Schema (MySQL)** — same as a database.

---

*End of guide. Work on your branch, commit often, open your pull request at the end, and ask questions early.*
