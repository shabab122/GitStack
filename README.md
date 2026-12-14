# GitStack

GitStack is an interactive Git learning and collaboration platform for software engineering students. Students practise real Git commands inside isolated Docker workspaces, follow ordered missions, and receive automatic assessment based on the actual state of their repository. Instructors can create and publish their own missions, assign work to students or teams, and give private feedback. Team collaboration runs on a real Gitea server with branches, issues, pull requests and reviews, so students learn a realistic workflow instead of only reading theory.

> **Learning path:** Learn Git → Practise Safely → Work in Teams → Follow a Real Workflow → Receive Automatic Assessment

---

## Table of Contents

1. [Flow Diagram](#flow-diagram)
2. [How to Run](#how-to-run)
3. [Project Files](#project-files)
4. [Technologies Used](#technologies-used)
5. [Feature Overview](#feature-overview)
6. [Configuration Notes](#configuration-notes)
7. [Testing and Verification](#testing-and-verification)
8. [Security](#security)
9. [Troubleshooting](#troubleshooting)
10. [Documentation](#documentation)
11. [References](#references)

---

## Flow Diagram

### Class diagram: roles and system components

```mermaid
classDiagram
    direction LR

    class Student {
        +learnGitLessons()
        +startMission()
        +useTerminal()
        +buyHint()
        +earnXP()
        +requestWorkReview()
        +playFlowLabAndHangman()
    }
    class Instructor {
        +createMission()
        +publishMission()
        +assignToStudentOrTeam()
        +manageTeamsAndRepos()
        +giveReviewFeedback()
        +viewAnalytics()
    }
    class FeatureDeveloper {
        +createFeatureBranch()
        +openIssueLinkedPR()
        +applyRequestedChanges()
    }
    class TestDeveloper {
        +addTestEvidence()
        +openTestPR()
        +resolveConflict()
    }
    class CodeReviewer {
        +reviewPR()
        +requestChanges()
        +approveAndMerge()
    }
    class WebClient {
        +StudentDashboard
        +InstructorDashboard
        +XtermTerminal
    }
    class ExpressAPI {
        +AuthAndRoleChecks
        +MissionRuntime
        +RepositoryValidator
        +HintAndXPEngine
        +CollaborationAssessment
        +WorkReviewAndNotifications
    }
    class TerminalGateway {
        +authenticatedWebSocket
        +commandGate
    }
    class DockerSandbox {
        +nonRootUser
        +GitAndBash
        +resourceLimits
        +autoCleanup
    }
    class GitStackPostgreSQL {
        +users
        +missions
        +attempts
        +hintsAndXP
        +assignments
        +reviews
        +notifications
    }
    class Gitea {
        +orgRepositories
        +branches
        +issues
        +pullRequests
        +signedWebhooks
    }

    Student --> WebClient : uses
    Instructor --> WebClient : uses
    FeatureDeveloper --|> Student : team role
    TestDeveloper --|> Student : team role
    CodeReviewer --|> Student : team role
    WebClient --> ExpressAPI : REST (HTTP)
    WebClient --> TerminalGateway : WebSocket
    TerminalGateway --> DockerSandbox : PTY session
    ExpressAPI --> GitStackPostgreSQL : Prisma
    ExpressAPI --> Gitea : REST API
    Gitea --> ExpressAPI : signed webhook
    ExpressAPI --> DockerSandbox : prepare and validate repo
```

### Individual mission lifecycle

```mermaid
flowchart LR
    A[Instructor creates mission<br/>or built-in mission is used] --> B[Automatic publication checks]
    B --> C[Mission contract]
    C --> D[Student starts attempt]
    D --> E[Docker workspace prepared<br/>timer starts]
    E --> F[Student runs Git commands<br/>in browser terminal]
    F --> G{Active step<br/>state valid?}
    G -- No --> H[Optional 3-layer hint<br/>Clue, Guidance, Answer]
    H --> F
    G -- Yes --> I[Next step]
    I --> J{Last step?}
    J -- No --> F
    J -- Yes --> K[Final repository assessment<br/>XP awarded]
```

### Team collaboration workflow

```mermaid
flowchart LR
    A[Team assignment] --> B[Gitea repository provisioned]
    B --> C[Role branches, issue<br/>and prepared files]
    C --> D[Feature work]
    D --> E[Pull request]
    E --> F[Review or requested changes]
    F --> G[Test work]
    G --> H[Conflict resolution]
    H --> I[Testing evidence]
    I --> J[Final review and merge]
    J --> K[Automatic assessment<br/>70 individual + 30 team points]
```

---

## How to Run

### Requirements

- Ubuntu/Linux host (the documented local environment)
- **Node.js 20 or newer** and npm
- **Docker Engine** and **Docker Compose**, with permission to run Docker commands
- A Gitea administrator account and access token (created in step 3 below)

Default ports:

| Service | Port |
| --- | ---: |
| GitStack | `3000` |
| Gitea HTTP | `3002` |
| Gitea SSH | `2222` |
| GitStack PostgreSQL | `5432` |

### Quick start (fresh installation)

Use these steps for a **new installation with no existing GitStack database**. Open a terminal in the project folder (the one that contains `package.json`).

```bash
unset DOCKER_HOST
unset DOCKER_CONTEXT
docker context use default
sudo systemctl enable --now docker

npm ci
cp .env.example .env
npm run setup -- --rebuild
```

| Command | What it does |
| --- | --- |
| `docker context use default` | Makes sure Docker talks to the local engine, not another one |
| `npm ci` | Installs the exact dependency versions from `package-lock.json` (the archive has no `node_modules`) |
| `cp .env.example .env` | Creates your local configuration file |
| `npm run setup -- --rebuild` | Validates the source, builds the sandbox image, starts PostgreSQL and Gitea, generates Prisma, deploys migrations and seeds the built-in missions |

### Configure Gitea (one time)

1. Open <http://localhost:3002> and complete Gitea's one-time setup.
2. Create an administrator account.
3. Create an access token with administration, organization, repository, issue and user-read permissions.
4. Add the token and owner information to `.env`:

```env
GITEA_BASE_URL=http://localhost:3002
GITEA_INTERNAL_BASE_URL=http://gitstack-gitea:3000
GITEA_ADMIN_TOKEN=your_token
GITEA_OWNER=your_gitea_admin
GITEA_ORGANIZATION=gitstack
GITEA_WEBHOOK_SECRET=your_webhook_secret
GITEA_WEBHOOK_TARGET_URL=http://host.docker.internal:3000/api/gitea/webhook
```

5. Verify the connection:

```bash
npm run gitea:doctor
```

### Start the application

```bash
npm run dev
```

Then open:

| Destination | URL |
| --- | --- |
| GitStack | <http://localhost:3000> |
| Student dashboard | <http://localhost:3000/student-dashboard.html> |
| Instructor dashboard | <http://localhost:3000/instructor-dashboard.html> |
| Instructor Gitea page | <http://localhost:3000/instructor-gitea.html> |
| Gitea | <http://localhost:3002> |
| API health check | <http://localhost:3000/api/health> |

### Daily development

For an already configured installation:

```bash
npm run dev            # runs preflight checks, then starts the Node server
npm run project:start  # alternative: also checks Docker context, volumes, PostgreSQL/Gitea and the sandbox image
```

### Upgrading an existing installation

Preserve your existing databases, Docker volumes and `.env`. The most important value is `DATA_ENCRYPTION_KEY`: changing it can make existing encrypted profile data unreadable.

From the new project directory:

```bash
unset DOCKER_HOST
unset DOCKER_CONTEXT
docker context use default

npm ci
docker compose up -d postgres gitea-db gitea

npm run db:validate
npm run db:generate
npm run db:deploy

npm run verify
npm run dev
```

**Do not** run these during a normal upgrade:

- `docker compose down -v` removes named volumes and can destroy the local database state.
- `npm run db:seed` is only for a fresh setup or an intentional restoration of built-in mission templates.

### Operational rules

1. **Check the Docker context** (`docker ps` after the reset commands above) if Docker seems to point to another engine.
2. **Preserve volumes and `.env`** whenever existing data must survive.
3. **Use `npm ci`** after extracting a clean project archive. Never copy `node_modules` between machines.
4. **Apply migrations before starting upgraded code** (`db:validate`, `db:generate`, `db:deploy`).
5. **Run host commands in the host terminal.** Commands such as `npm ci`, `docker ps` and `npm run db:deploy` do not belong in the student's browser mission terminal.

---

## Project Files

Important files and what each one does:

```text
GitStack-main/
├── package.json                      # Scripts and dependencies
├── package-lock.json                 # Exact dependency versions (used by npm ci)
├── docker-compose.yml                # GitStack PostgreSQL, Gitea database and Gitea
├── Dockerfile                        # Student sandbox image (Git, Bash, non-root user)
├── .env.example                      # Template for local configuration (copy to .env)
├── RUN_COMMANDS.md                   # Setup, upgrade and operational command sequences
│
├── public/                           # Frontend (HTML, CSS, vanilla JavaScript)
│   ├── student-*.html / .js          # Student dashboard, missions, reviews, notifications
│   ├── instructor-*.html / .js       # Instructor dashboard, mission authoring, Gitea tools
│   ├── sandbox-terminal.*            # Browser terminal (xterm.js) connected by WebSocket
│   ├── git-command-visualizer.*      # Git Flow Lab (visual simulator, no XP)
│   ├── git-hangman.*                 # Git Hangman vocabulary game
│   ├── theme.*                       # Light/dark theme
│   └── language.js                   # English/Bangla language controls
│
├── routes/                           # Express route handlers
│   ├── student-routes.js             # Student missions, hints, XP, progress
│   ├── instructor-routes.js          # Mission authoring, assignments, analytics
│   ├── sandbox-routes.js             # Sandbox lifecycle endpoints
│   ├── gitea-routes.js               # Team and repository management through Gitea
│   ├── gitea-webhook-routes.js       # Receives and verifies signed Gitea webhooks
│   └── work-review-routes.js         # Private work reviews and notifications
│
├── services/                         # Business logic
│   ├── student/
│   │   ├── mission-setup-service.js      # Prepares the starting repository for a mission
│   │   ├── mission-step-engine.js        # Enforces ordered step execution
│   │   ├── mission-terminal-policy.js    # Command gate for the active step
│   │   ├── mission-validator-service.js  # Validates repository state
│   │   ├── published-mission-contract.js # Compiles instructor missions into runtime contracts
│   │   ├── mission-hint-service.js       # Three-layer state-aware hints
│   │   └── mission-hint-xp.js            # Deterministic XP budgets and hint costs
│   ├── sandbox/
│   │   ├── sandbox-service.js            # Sandbox orchestration
│   │   ├── container-service.js          # Docker container creation and limits
│   │   ├── terminal-manager.js           # PTY session management
│   │   ├── terminal-gateway.js           # Authenticated WebSocket gateway
│   │   └── cleanup-service.js            # Expiration and cleanup of sandboxes
│   ├── collaboration/                # Team workflow and collaboration assessment
│   ├── gitea/                        # Gitea REST API client and repository provisioning
│   ├── reviews/                      # Work reviews and notifications
│   ├── leaderboard/                  # XP, levels, badges and leaderboard
│   └── security/                     # Hashing, encryption, HMAC verification
│
├── prisma/
│   ├── schema.prisma                 # Database schema
│   ├── seed.js                       # Built-in mission templates
│   └── migrations/                   # Database migrations
│
├── scripts/
│   ├── setup-project.js              # npm run setup
│   ├── start-project.js              # npm run project:start
│   ├── final-acceptance.js           # npm run acceptance:host
│   ├── gitea-doctor.js               # Checks Gitea connection and token
│   ├── sandbox-doctor.js             # Checks Docker sandbox configuration
│   └── test-*.js                     # Regression and runtime tests
│
└── docs/                             # Detailed subsystem documentation
    ├── architecture.md
    ├── api-documentation.md
    ├── deployment-guide.md
    ├── mission-design.md
    └── ...
```

---

## Technologies Used

- **HTML, CSS and vanilla JavaScript:** Lightweight student and instructor dashboards with English/Bangla controls and light/dark themes, without a heavy frontend framework.
- **xterm.js + WebSocket:** A real browser terminal connected through an authenticated WebSocket to the student's own isolated Docker workspace.
- **Node.js 20+ and Express 5:** One server provides the REST API, WebSocket gateway, mission orchestration, assessment and Gitea integration.
- **Zod:** Validates API input and mission definitions, together with repository-state validation, before data reaches services or the database.
- **JWT + HttpOnly cookie:** Session authentication that keeps the token away from browser JavaScript, with ownership and role checks on protected endpoints.
- **Argon2id:** Modern password hashing, so stored passwords remain hard to crack even if the database is leaked.
- **PostgreSQL 17 + Prisma 6:** Stores users, missions, attempts, hints, XP, assignments, reviews and notifications with typed queries and migrations.
- **Docker:** Gives each student a temporary, non-root sandbox with Git and Bash, resource limits, no host mount, no Docker socket and automatic cleanup.
- **Docker Compose:** Starts GitStack PostgreSQL, Gitea's own PostgreSQL and Gitea together with persistent volumes in one command.
- **Gitea 1.24:** Self-hosted Git server for private team repositories, branches, issues, pull requests and reviews in the collaboration workflow.
- **Signed webhooks (HMAC):** Gitea activity reaches GitStack only if its HMAC signature is valid, so repository evidence cannot be forged.
- **AES-256-GCM-compatible encryption:** Selected profile fields are encrypted in the database using the key stored in `DATA_ENCRYPTION_KEY`.
- **Git:** The subject being taught; the mission engine reads real repository state instead of simulating commands.
- **npm test scripts:** Regression, runtime and end-to-end checks for missions, hints, XP, sandbox, collaboration, reviews and Gitea.

---

## Feature Overview

| Area | What it includes |
| --- | --- |
| **Student learning** | Git lessons, individual missions, ordered steps, live terminal, progress, XP, levels, leaderboard, badges, assessment and feedback |
| **Mission runtime** | Built-in and instructor-published missions, repository preparation, command gating, repository-state validation, progress tracking |
| **Mission authoring** | 1–12 ordered steps, XP reward, estimated duration, automatic validation rules, optional instructor Clues |
| **Hints** | Three-layer, state-aware hints: Clue → Guidance → Answer |
| **XP** | Deterministic step budgets and hint costs; unused mission reward is preserved |
| **Git Flow Lab** | Visual simulation of ten Git commands with replay, before/after states and optional sound (no XP) |
| **Git Hangman** | Git vocabulary game (does not affect mission progress or XP) |
| **Team collaboration** | Three-person, role-based workflow on Gitea with automatic assessment |
| **Work reviews** | Private contribution-review requests with repository evidence and instructor feedback |
| **Notifications** | Dashboard bell, unread state, mark-all-read, assignment and review notifications |
| **UI** | Responsive student/instructor dashboards, English/Bangla controls, light/dark themes |

### Mission system

An individual mission has 1–12 ordered steps, an XP reward, an estimated duration, repository-state validation rules and optional instructor Clues. Steps are completed strictly in order. The engine checks **repository state**, so a student can use any valid command that produces the required state unless the mission defines an exact command contract.

Typical validation targets: repository initialization, required and tracked files, commits and commit messages, branch names or prefixes, the final branch and a clean working tree.

**Timer:** the mission's estimated duration (default 30 minutes) becomes the attempt countdown, and the linked sandbox uses the same deadline. Resetting an attempt does not extend it.

### Instructor-created missions

Instructors can publish new missions without writing new code. Good practice:

- Write **one observable Git action per step** and keep steps in execution order.
- Define a required filename or branch prefix when the exact name matters.
- Use automatic validation rules for repository-state requirements.
- Make sure every published step has a runnable action.

```text
1. Inspect repository status
2. Create README.md
3. Stage README.md
4. Commit the change
5. Verify the working tree is clean
```

The starting repository depends on the first required action: a mission beginning with `git init` starts empty; one beginning with inspection or a feature branch starts with a prepared `main` branch and a starter commit; one needing pending changes receives a starter file. Missions that need a remote (clone, push, pull) should use the collaboration workflow.

### Hints and dynamic XP

| Layer | Purpose |
| --- | --- |
| **1 – Clue** | A simple indication of the next action (can be written by the instructor) |
| **2 – Guidance** | More specific operation and target |
| **3 – Answer** | The verified command or command sequence |

Layers unlock in order. The server checks the current step, the live repository state and the command gate, and **does not charge** for a hint if it cannot reliably determine a valid answer.

Mission XP is split across steps (later steps get larger budgets), and each step budget is split across the three layers in the ratio **1 : 2 : 3**. Rounding preserves the exact mission reward. Example for a 14-XP step: Layer 1 = 2, Layer 2 = 5, Layer 3 = 7 (total 14). Using hints only reduces the XP available from that attempt; purchased hints stay available after reloads and resets, and reopening them is free.

### Git Flow Lab

An interactive visual simulator for ten commands: `git init -b main`, `git clone`, `git status`, `git add`, `git commit`, `git push origin main`, `git pull --ff-only origin main`, `git branch`, `git checkout` and `git merge`. It shows working files, staging, commits, branches, `HEAD`, remote-tracking references and before/after states, with replay, speed, sound and volume controls. It is a **simulation only**: it does not run commands in a sandbox and does not award XP.

### Team collaboration

Each team has exactly three roles:

| Role | Main responsibility |
| --- | --- |
| **Feature Developer** | Feature branch, commits, issue-linked pull request, requested changes |
| **Test Developer** | Test evidence, test branch, pull request, deterministic conflict resolution |
| **Code Reviewer** | Review, requested changes, verification, final approval and merge |

GitStack provisions (or repairs) a private organization repository in Gitea for each active team assignment. The workflow uses real branches, commits, issues, pull requests, reviews and signed webhooks. Approval and merge actions are **not simulated**.

**Scoring:** 70 individual role points + 30 shared team workflow points = 100. The workflow must be complete and the score must be at least **70** to pass.

### Work reviews and notifications

Students push work to the team repository, open **Work reviews**, choose the repository and optional assignment, describe their contribution, select a branch, commit SHA or pull request number (optionally with specific files) and submit. Instructors inspect the saved Git snapshot, open changes in Gitea and mark the review **Reviewed**, **Approved** or **Changes requested** with written feedback. Reviews are private to the student and instructor. Notifications never change mission XP, mission assessment, Gitea files or collaboration scores.

---

## Configuration Notes

- **`.env` is essential.** Keep it out of version control. For an existing database, restore the `.env` from the previous working installation before starting a new version.
- **Gitea token permissions:** a 403 response usually means the token lacks required scopes; a 401 means it is invalid, expired or mistyped in `.env`.
- **Webhook target:** `GITEA_WEBHOOK_TARGET_URL` must be reachable from the Gitea container (the default uses `host.docker.internal`).
- **Sandbox networking:** individual mission sandboxes have **no network access**. Collaboration sandboxes use a restricted network that can reach Gitea only.
- **Seeding:** run `npm run db:seed` only for a fresh setup or to intentionally restore built-in mission templates.

---

## Testing and Verification

```bash
npm run verify
```

This main check covers source syntax, startup behaviour, UI, student and instructor dashboards, mission assignments, collaboration and its synchronization, sandbox/terminal behaviour, hints, XP, mission timers, Git Flow Lab, instructor Clues, work reviews and notifications.

| Area | Commands |
| --- | --- |
| Published mission runtime | `npm run published-runtime:test` |
| Mission lifecycle | `npm run mission-lifecycle:test`, `npm run cross-mission:e2e` |
| Command behaviour | `npm run command-behavior:e2e`, `npm run runtime-mission:test`, `npm run runtime-completion:test`, `npm run universal-mission:test` |
| Terminal and synchronization | `npm run mission-terminal-wiring:test`, `npm run mission-prompt:test`, `npm run live-ui-sync:test`, `npm run branching-reset:test`, `npm run branching-cwd:test` |
| Hints and XP | `npm run mission-hints:test`, `npm run hint-xp:test` |
| Git Flow Lab / Hangman | `npm run flow-lab:test`, `npm run hangman:test` |
| Work reviews | `npm run reviews:test` |
| Docker sandbox | `npm run sandbox:doctor`, `npm run sandbox:test`, `npm run terminal:test` |
| Gitea | `npm run gitea:doctor` |
| Full host acceptance | `npm run acceptance:host` |

`acceptance:host` is an environment-level check. It requires a correctly configured `.env`, Docker, PostgreSQL, Gitea and the sandbox image.

---

## Security

- **Authentication:** Argon2id password hashing, JWT sessions in HttpOnly cookies, and role/ownership validation on protected endpoints.
- **Profile data:** selected fields are encrypted with `DATA_ENCRYPTION_KEY`. **Preserve this key when upgrading an existing database.**
- **Sandbox isolation:** non-root user, temporary workspace, resource, process, time and size limits, no host-project mount, no Docker socket, isolated network profile, automatic expiration and cleanup.
- **Gitea webhooks:** accepted only with a valid HMAC signature.
- **Never commit** `.env`, `GITEA_ADMIN_TOKEN`, `JWT_SECRET`, `GITEA_WEBHOOK_SECRET` or `DATA_ENCRYPTION_KEY`.

---

## Troubleshooting

| Problem | Solution |
| --- | --- |
| `nodemon: Permission denied` | Run `rm -rf node_modules && npm ci && npm run dev`. Do not copy `node_modules` from another machine or OS. |
| Prisma executable or `.wasm` errors | Run `rm -rf node_modules && npm ci && npm run db:generate && npm run db:validate`. This does not delete PostgreSQL data. |
| Docker uses the wrong context | Run `unset DOCKER_HOST`, `unset DOCKER_CONTEXT`, `docker context use default`, `sudo systemctl enable --now docker`, then `docker ps`. Do not delete containers or volumes because of a wrong context. |
| Gitea returns 401 | Token is invalid, expired or wrong in `.env`. Run `npm run gitea:doctor`. |
| Gitea returns 403 | Token lacks required permissions. Check its scopes, then restart GitStack. |
| GitStack refuses to start: volume missing | This is intentional: it will not silently create an empty database. Run `docker context use default` and `docker volume ls`, and do not create a new database blindly. |

---

## Documentation

| Document | Purpose |
| --- | --- |
| [`RUN_COMMANDS.md`](RUN_COMMANDS.md) | Setup, upgrade and operational command sequences |
| [`docs/architecture.md`](docs/architecture.md) | System architecture and data flow |
| [`docs/deployment-guide.md`](docs/deployment-guide.md) | Deployment and environment guidance |
| [`docs/api-documentation.md`](docs/api-documentation.md) | API reference |
| [`docs/mission-design.md`](docs/mission-design.md) | Mission authoring and validation model |
| [`docs/PUBLISHED_MISSION_RUNTIME_V33.md`](docs/PUBLISHED_MISSION_RUNTIME_V33.md) | Instructor-published mission runtime and authoring rules |
| [`docs/THREE_LAYER_HINTS_AND_FLOW_LAB.md`](docs/THREE_LAYER_HINTS_AND_FLOW_LAB.md) | Three-layer hints, XP and Git Flow Lab |
| [`docs/WORK_REVIEWS_AND_NOTIFICATIONS.md`](docs/WORK_REVIEWS_AND_NOTIFICATIONS.md) | Work reviews and notifications |
| [`docs/COLLABORATION_COMPLETE.md`](docs/COLLABORATION_COMPLETE.md) | Gitea collaboration workflow |
| [`docs/GIT_HANGMAN_V36.md`](docs/GIT_HANGMAN_V36.md) | Git Hangman |
| [`docs/DOCKER_SANDBOX_COMPLETE.md`](docs/DOCKER_SANDBOX_COMPLETE.md) | Docker sandbox architecture |
| [`docs/SYSTEM_COMMAND_HINTS_V35.md`](docs/SYSTEM_COMMAND_HINTS_V35.md) | Hint system implementation and upgrade notes |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Contribution workflow |

---

## References

- [Node.js](https://nodejs.org/en/download)
- [Express](https://expressjs.com/)
- [Prisma](https://www.prisma.io/docs)
- [PostgreSQL](https://www.postgresql.org/docs/)
- [Docker Engine](https://docs.docker.com/engine/) and [Docker Compose](https://docs.docker.com/compose/)
- [Gitea](https://docs.gitea.com/)
- [xterm.js](https://xtermjs.org/)
- [Zod](https://zod.dev/)
- [Git documentation](https://git-scm.com/doc)
