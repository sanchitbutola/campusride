# CampusRide — Development Learning Log

**Developer:** Sanchit Butola  
**Project:** CampusRide — A Full-Stack Campus Carpooling Platform  
**Current Phase:** Phase 0 — Development Environment and Project Setup  
**Started:** December 2026

---

# Days 1–2 — Development Environment and Project Foundation

## 1. Development Environment Setup

### Tasks completed

- Verified Node.js installation.
- Verified npm installation.
- Verified Git installation.
- Installed Docker Desktop.
- Configured WSL 2 and Ubuntu.
- Verified Docker and Docker Compose installations.
- Set up the CampusRide workspace in VS Code.

### Installed tools

| Tool | Version |
|---|---|
| Node.js | v22.19.0 |
| npm | 10.9.3 |
| Git | 2.51.0 |
| Docker | 29.10.1 |
| Docker Compose | v5.8.1 |

### Commands learned

```powershell
node -v
npm -v
git --version
docker --version
docker compose version
```

## 2. Command Line Fundamentals

Learned how to interact with the operating system using the terminal instead of relying entirely on the graphical interface.

| Command | Purpose |
|---|---|
| `cd` | Change directory |
| `ls` | List files and folders |
| `mkdir` | Create a directory |
| `New-Item` | Create a file or directory in PowerShell |
| `pwd` | Display current directory |
| `Get-Content` | Read file contents |
| `Get-ChildItem` | List directory contents |

## 3. Docker Fundamentals

### What is Docker?

Docker is a platform that allows applications and their dependencies to run inside isolated environments called containers.

It helps maintain a consistent development environment across different machines.

### Important concepts

**Docker Image**

A reusable template containing the software, dependencies and configuration required to create a container.

**Docker Container**

A running or stopped instance of an image. When running, it executes the application and performs operations.

**Docker Volume**

Persistent storage managed separately from the container's writable layer. It allows important data to survive container removal.

**Docker Network**

Allows containers to communicate with one another.

**Docker Compose**

A tool used to define and manage multiple containers using a single YAML configuration file.

### Commands practiced

```powershell
docker run hello-world
docker images
docker ps
docker ps -a
docker rm happy_gates
```

### Key learning

- An image is a template.
- A container executes the software.
- A volume stores persistent data.
- Multiple containers can be created from the same image.
- Stopped containers can be restarted.
- Removing a container does not automatically remove its image.

## 4. CampusRide Project Structure

Created the project workspace at:

```text
D:\Full Stack Project\CampusRide
```

Created the initial directory structure:

```text
CampusRide/
├── client/
├── server/
├── docs/
│   └── Learning_logs.md
├── .gitignore
├── README.md
└── docker-compose.yml
```

### Directory responsibilities

| Directory/File | Responsibility |
|---|---|
| client | Frontend application |
| server | Backend application |
| docs | Documentation and learning logs |
| README.md | Project introduction and instructions |
| .gitignore | Files and directories Git should ignore |
| docker-compose.yml | Infrastructure and service configuration |

## 5. Git Initialization

Initialized a local Git repository.

```powershell
git init
```

### What is Git?

Git is a distributed version control system that tracks changes in source code and maintains project history.

### What is GitHub?

GitHub is a platform for hosting Git repositories, collaborating with developers and managing software projects.

Git and GitHub are different tools.

- Git manages version control.
- GitHub hosts repositories remotely.

## 6. Gitignore Configuration

Created a `.gitignore` file to prevent unnecessary and sensitive files from being tracked.

Configured exclusions for:

```text
node_modules/
.env
.env.*
!.env.example
dist/
build/
*.log
coverage/
.DS_Store
Thumbs.db
```

### Key learning

- Dependencies can be installed again and do not need to be committed.
- Environment files may contain sensitive credentials.
- Build files and testing reports should generally not be committed.
- `.gitignore` does not automatically remove files that Git is already tracking.
- Secrets should never be committed in any tracked file.

## 7. Docker Compose Configuration

Created `docker-compose.yml` to manage PostgreSQL and Redis.

### Services configured

| Service | Image | Host Port | Purpose |
|---|---|---|---|
| db | postgres:16 | 5432 | Development database |
| db_test | postgres:16 | 5433 | Testing database |
| redis | redis:7 | 6379 | Caching and temporary data |

### Docker Compose configuration

```yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_USER: campus
      POSTGRES_PASSWORD: campus
      POSTGRES_DB: campusride
    ports:
      - "127.0.0.1:5432:5432"
    volumes:
      - dbdata:/var/lib/postgresql/data

  db_test:
    image: postgres:16
    environment:
      POSTGRES_USER: campus
      POSTGRES_PASSWORD: campus
      POSTGRES_DB: campusride_test
    ports:
      - "127.0.0.1:5433:5432"

  redis:
    image: redis:7
    ports:
      - "127.0.0.1:6379:6379"

volumes:
  dbdata:
```

### Important concepts learned

- YAML uses indentation to represent structure.
- Services represent applications managed by Docker Compose.
- Environment variables provide configuration to applications.
- Port mapping connects host ports to container ports.
- Named volumes provide persistent storage.
- Development and testing databases should remain separate.
- Binding ports to `127.0.0.1` limits access to the local machine.

The database credentials used here are intended only for local development and must not be reused in production.

### Configuration validation

```powershell
docker compose config
```

Successfully validated the Docker Compose configuration.

## 8. Problem encountered and resolved

**Problem:** Docker commands were not recognized in the VS Code terminal after installation.

**Solution:** Restarted VS Code so that the terminal could recognize the updated environment and PATH variables.

**Learning:** Applications may need to be restarted after installing new command-line tools.

---

# Day 3 — Database Infrastructure and Redis

**Date:** 12 December 2026

## 1. Starting Docker Compose Services

Executed:

```powershell
docker compose up -d
```

Docker performed the following operations:

- Downloaded PostgreSQL and Redis images.
- Created the CampusRide Docker network.
- Created the persistent development database volume.
- Created and started three containers.

### Resources created

```text
campusride-db-1
campusride-db_test-1
campusride-redis-1
campusride_default
campusride_dbdata
```

### Verified running containers

```powershell
docker compose ps
```

Successfully verified that all three services were running.

## 2. PostgreSQL Fundamentals

PostgreSQL is a relational database management system used to store structured and persistent application data.

### Planned CampusRide use cases

- Student accounts
- User profiles
- Ride listings
- Ride bookings
- Driver information
- Reviews and ratings
- Transaction records

PostgreSQL will act as the primary source of truth for the application.

## 3. Development Database Verification

Connected to the PostgreSQL development database through the terminal.

```powershell
docker compose exec db psql -U campus -d campusride
```

### Command explanation

| Component | Purpose |
|---|---|
| docker compose | Manage Compose services |
| exec | Execute a command inside a running container |
| db | Target service |
| psql | PostgreSQL command-line client |
| -U campus | Database username |
| -d campusride | Database name |

Executed:

```sql
SELECT current_database(), current_user;
```

Result:

```text
current_database | current_user
-----------------+-------------
campusride       | campus
```

Successfully verified the development database.

Exited PostgreSQL using:

```text
\q
```

## 4. Testing Database Verification

Connected to the separate testing database.

```powershell
docker compose exec db_test psql -U campus -d campusride_test
```

Executed:

```sql
SELECT current_database(), current_user;
```

Successfully verified:

```text
Database: campusride_test
User: campus
```

### Why use a separate testing database?

Automated tests may insert, modify or delete records.

A separate database prevents testing operations from accidentally affecting development data.

## 5. Redis Fundamentals

Redis is a fast, primarily in-memory data store that supports key-value storage and other data structures.

### Planned CampusRide use cases

- Caching frequently accessed ride information.
- Temporary OTP storage.
- Session management.
- Rate limiting.
- Frequently accessed application data.

### PostgreSQL vs Redis

| PostgreSQL | Redis |
|---|---|
| Relational database | In-memory data store |
| Primary application data | Fast-access and temporary data |
| SQL queries | Redis commands |
| Structured relationships | Keys and supported data structures |
| Persistent source of truth | Can support caching and expiration |

Redis supports persistence, but CampusRide will not rely on Redis as the primary database.

## 6. Redis Practical Exercises

Verified Redis connectivity:

```powershell
docker compose exec redis redis-cli ping
```

Output:

```text
PONG
```

Opened the Redis command-line interface:

```powershell
docker compose exec redis redis-cli
```

### Store a value

```redis
SET available_rides 15
```

### Retrieve a value

```redis
GET available_rides
```

Output:

```text
"15"
```

### Store a temporary OTP

```redis
SET verification_otp 123456 EX 60
```

The key automatically expires after 60 seconds.

### Check remaining expiration time

```redis
TTL verification_otp
```

### Delete a key

```redis
DEL available_rides
```

### Check a deleted or expired key

```redis
GET available_rides
```

Output:

```text
(nil)
```

### Redis commands learned

| Command | Purpose |
|---|---|
| PING | Check server connectivity |
| SET | Store a value |
| GET | Retrieve a value |
| EX | Specify expiration in seconds |
| TTL | Check remaining lifetime |
| DEL | Delete a key |
| exit | Exit Redis CLI |

### Key learning

Redis expiration allows temporary data to be removed automatically without manually deleting every expired record.

The OTP used in this exercise was only demonstration data.

## 7. DBeaver Installation

Installed DBeaver Community Edition 26.3.0.

DBeaver is a graphical database management client that allows developers to:

- Connect to databases.
- Execute SQL queries.
- View tables and records.
- Inspect database schemas.
- Manage database connections.

DBeaver is not a database server. PostgreSQL continues to run inside Docker.

## 8. PostgreSQL Connection Through DBeaver

Configured the development database connection.

| Setting | Value |
|---|---|
| Host | localhost |
| Port | 5432 |
| Database | campusride |
| Username | campus |
| Password | campus |

Downloaded the PostgreSQL JDBC driver.

### What is JDBC?

Java Database Connectivity is a Java API used by applications to communicate with databases through database drivers.

DBeaver uses a JDBC driver to communicate with PostgreSQL.

## 9. Problem encountered — PostgreSQL timezone error

Received the following error while connecting through DBeaver:

```text
FATAL: invalid value for parameter "TimeZone": "Asia/Calcutta"
```

### Investigation

Connected to PostgreSQL through the terminal and executed:

```sql
SELECT name
FROM pg_timezone_names
WHERE name IN ('Asia/Calcutta', 'Asia/Kolkata');
```

The database returned `Asia/Kolkata`.

### Solution

Located the DBeaver configuration file:

```text
C:\Users\ASPIRE\AppData\Local\DBeaver\dbeaver.ini
```

Added the following JVM configuration:

```text
-Duser.timezone=Asia/Kolkata
```

Restarted DBeaver and successfully connected to PostgreSQL.

### Learning

- Database clients and servers may have incompatible configuration values.
- Error messages should be investigated before changing settings.
- JVM configuration can affect Java-based applications.
- SQL queries can help diagnose database configuration problems.

## 10. Database Verification Through DBeaver

Opened a SQL editor and executed:

```sql
SELECT current_database(), current_user;
```

Successfully verified the development database connection.

## 11. Safe Docker Shutdown

Learned how to stop services without removing containers.

```powershell
docker compose stop
```

Verified stopped containers:

```powershell
docker compose ps -a
```

Learned how to resume development later:

```powershell
docker compose up -d
docker compose ps
```

### Key learning

It is not necessary to reinstall Docker, download images or recreate the entire project environment every time the laptop is restarted.

---

# Day 4 — Git, GitHub, SSH and Branch Protection

**Date:** 13 December 2026

## 1. Restarting Development Services

Restarted the existing CampusRide containers.

```powershell
docker compose up -d
docker compose ps
```

Successfully verified that PostgreSQL development, PostgreSQL testing and Redis services were running.

Docker reused the existing containers rather than downloading all the images again.

## 2. Docker Concepts Revision

Revised three important concepts:

- Persistent volumes.
- Host and container port mapping.
- Executing commands inside containers.

### Container lifecycle commands

| Command | Purpose |
|---|---|
| docker compose up | Start services in attached mode |
| docker compose up -d | Start services in the background |
| docker compose stop | Stop containers without removing them |
| docker compose start | Restart existing stopped containers |
| docker compose down | Stop and remove containers and Compose networks |
| docker compose down -v | Also remove associated Compose volumes |
| docker compose ps | Display running services |
| docker compose ps -a | Display running and stopped services |
| docker compose logs | Display service logs |
| docker compose config | Validate and display configuration |

### Important flags

- `-d` in `docker compose up -d` means detached mode.
- `-v` in `docker compose down -v` means remove volumes.
- `-d` in `psql -d campusride` means database name.

The meaning of a command-line flag depends on the command being executed.

### Volume persistence

The development database uses a named volume called `dbdata`.

When a container is removed, its named volume can remain available.

A newly created PostgreSQL container can reuse that volume and access the existing database records.

Avoid running `docker compose down -v` unless intentionally deleting stored data.

The testing database and Redis do not currently have explicitly configured named volumes, so their data should not be relied upon after container removal.

### Port mapping

Example:

```yaml
ports:
  - "127.0.0.1:5433:5432"
```

- Host port: 5433
- Container port: 5432

Applications running on the laptop connect through port 5433.

PostgreSQL continues listening on port 5432 inside the container.

### Container execution

```powershell
docker compose exec redis redis-cli
```

This executes the Redis command-line client inside the existing Redis container.

It does not create a new container.

## 3. Testing Database Connection Through DBeaver

Created a second PostgreSQL connection.

| Setting | Value |
|---|---|
| Host | localhost |
| Port | 5433 |
| Database | campusride_test |
| Username | campus |
| Password | campus |

Verified using:

```sql
SELECT current_database(), current_user;
```

Both PostgreSQL database connections are now configured and verified.

## 4. Git Repository Status

Executed:

```powershell
git status
```

Learned how Git displays:

- Current branch.
- Untracked files.
- Modified files.
- Staged files.
- Working tree status.

### Git workflow

```text
Working Directory
       |
       | git add
       v
Staging Area
       |
       | git commit
       v
Local Repository
       |
       | git push
       v
Remote Repository
```

## 5. Git Identity Configuration

Verified Git username and email configuration.

```powershell
git config --global user.name
git config --global user.email
```

Git uses these details to identify commit authors.

## 6. Rename Default Branch

Renamed the local branch from `master` to `main`.

```powershell
git branch -M main
```

### What is a branch?

A branch is a movable reference to a commit that allows developers to work on different lines of development.

The `main` branch represents the primary development history of CampusRide.

## 7. Tracking Empty Directories

Learned that Git does not directly track empty directories.

Created placeholder files:

```powershell
New-Item client/.gitkeep
New-Item server/.gitkeep
```

`.gitkeep` is a naming convention used to preserve otherwise empty directories in Git repositories.

It is not a special built-in Git feature.

## 8. Updated Gitignore

Added:

```text
playwright-report/
```

This prevents generated Playwright testing reports from being committed.

## 9. First Git Commit

Staged the project files:

```powershell
git add .
```

Verified staged files:

```powershell
git status
```

Created the first commit:

```powershell
git commit -m "chore: project skeleton"
```

Successfully committed six files.

### Conventional commits

Learned the purpose of meaningful commit prefixes.

| Prefix | Purpose |
|---|---|
| feat | Introduce a feature |
| fix | Fix a bug |
| docs | Update documentation |
| chore | Maintenance and configuration |
| refactor | Restructure existing code |
| test | Add or modify tests |
| style | Formatting changes |

## 10. Git Commit History

Executed:

```powershell
git log
git log --oneline
```

### Concepts learned

**Commit:** A recorded snapshot of the project.

**Commit hash:** A unique identifier derived from the commit's contents and metadata.

**HEAD:** A reference indicating the currently checked-out branch or commit.

## 11. GitHub Repository Creation

Created a public GitHub repository named `campusride`.

Repository URL:

https://github.com/sanchitbutola/campusride

Created an empty repository because the README, Git configuration and project files already existed locally.

## 12. Git Email Privacy

Learned that Git commit metadata may expose the author's email address in a public repository.

Enabled GitHub email privacy and configured the GitHub-provided no-reply email globally.

```powershell
git config --global user.email "YOUR_GITHUB_NOREPLY_EMAIL"
```

Verified the effective configuration:

```powershell
git config user.email
```

### Updated the existing commit

```powershell
git commit --amend --reset-author --no-edit
```

### Command explanation

- `--amend`: Replace the most recent commit.
- `--reset-author`: Use the currently configured author identity.
- `--no-edit`: Preserve the existing commit message.

Verified the updated commit:

```powershell
git log -1
```

### Key learning

Changing commit metadata changes its commit hash.

Amending an unpublished local commit is generally safe. Rewriting commits already shared with other developers requires additional care.

## 13. Git Remote Configuration

Checked existing remote connections:

```powershell
git remote -v
```

Added the GitHub repository as a remote:

```powershell
git remote add origin git@github.com:sanchitbutola/campusride.git
```

Verified:

```powershell
git remote -v
```

### Concepts learned

- A remote represents a repository hosted elsewhere.
- `origin` is the conventional nickname for the primary remote.
- Fetch retrieves remote repository information.
- Push uploads local commits.
- Pull retrieves and integrates remote changes.

## 14. SSH Fundamentals

SSH stands for Secure Shell.

It provides secure network communication and supports cryptographic authentication.

### SSH key pair

| Component | Purpose |
|---|---|
| Public key | Registered with GitHub |
| Private key | Stored securely on the local machine |
| Passphrase | Optional protection for the private key |
| Fingerprint | Identifies a cryptographic key |
| known_hosts | Stores trusted server identities |

### Initial authentication attempt

```powershell
ssh -T git@github.com
```

GitHub's server fingerprint was displayed.

Verified the fingerprint against GitHub's official documentation before accepting it.

After accepting the server identity, received:

```text
Permission denied (publickey).
```

### Reason

GitHub could not authenticate the local machine using an SSH key.

## 15. SSH Key Generation

Checked for existing SSH keys:

```powershell
Get-ChildItem ~/.ssh
```

Generated an ED25519 SSH key pair:

```powershell
ssh-keygen -t ed25519 -C "YOUR_GITHUB_NOREPLY_EMAIL"
```

Verified the generated files:

```powershell
Get-ChildItem ~/.ssh
```

### SSH directory structure

```text
.ssh/
├── id_ed25519
├── id_ed25519.pub
└── known_hosts
```

### Security learning

- Never share the private key.
- Never commit private keys to GitHub.
- Public keys can be registered with services.
- A passphrase provides additional private-key protection.
- SSH agents can help manage unlocked keys.
- SSH authentication and commit signing are different concepts.

## 16. Registering SSH Public Key with GitHub

Copied the public key to the clipboard:

```powershell
Get-Content ~/.ssh/id_ed25519.pub | Set-Clipboard
```

Opened GitHub SSH settings:

https://github.com/settings/keys

Created a new authentication key and registered the public key.

### Authentication verification

```powershell
ssh -T git@github.com
```

Successfully authenticated:

```text
Hi sanchitbutola! You've successfully authenticated,
but GitHub does not provide shell access.
```

The local machine can now authenticate with GitHub through SSH.

## 17. First GitHub Push

Uploaded the local repository:

```powershell
git push -u origin main
```

### Command explanation

| Component | Purpose |
|---|---|
| git push | Upload local commits |
| -u | Configure upstream tracking |
| origin | Remote repository nickname |
| main | Branch being pushed |

Successfully pushed the main branch and configured upstream tracking.

Verified that all project files and folders were visible on GitHub.

### Upstream tracking

After configuring upstream tracking, future operations on the same branch can generally use:

```powershell
git push
git pull
```

## 18. GitHub Branch Protection

Created an active branch ruleset named:

```text
Protect Main Branch
```

### Ruleset configuration

| Setting | Configuration |
|---|---|
| Enforcement status | Active |
| Bypass list | Empty |
| Target branch | Default branch (main) |
| Restrict deletions | Enabled |
| Block force pushes | Enabled |
| Require pull request before merging | Enabled |
| Required approvals | 0 |
| Restrict creations | Disabled |
| Restrict updates | Disabled |
| Require linear history | Disabled |
| Automated status checks | Disabled |
| Required deployments | Disabled |
| Required signed commits | Disabled |

### Why protect the main branch?

- Prevent accidental branch deletion.
- Prevent force pushes.
- Protect the primary commit history.
- Encourage feature-based development.
- Practice professional pull request workflows.
- Review changes before merging.

### Why are required approvals set to zero?

CampusRide is currently an individual development project.

Requiring another developer's approval could prevent me from merging my own pull requests.

Pull requests remain mandatory, but external approval is not required.

### Merge methods learned

**Merge:** Preserves individual commits and creates a merge commit.

**Squash:** Combines multiple commits into a single commit.

**Rebase:** Replays commits onto the target branch to maintain a linear history.

All three merge methods are currently allowed.

### Planned development workflow

```text
Create Feature Branch
        |
        v
Develop Feature
        |
        v
Test Changes
        |
        v
Stage and Commit
        |
        v
Push Feature Branch
        |
        v
Create Pull Request
        |
        v
Review Changes
        |
        v
Merge into Main
```

Automated testing, CI/CD, security scanning and deployment requirements will be introduced after their supporting infrastructure is configured.

The ruleset has been created successfully. Its practical enforcement will be verified during the first pull request workflow.

---

# Current CampusRide Infrastructure

```text
Developer Laptop
       |
       |-- VS Code
       |-- Git
       |-- Node.js
       |-- npm
       |-- DBeaver
       |
       |-- Docker Compose
       |      |
       |      |-- PostgreSQL Development
       |      |   Port: 5432
       |      |   Database: campusride
       |      |   Persistent Volume: dbdata
       |      |
       |      |-- PostgreSQL Testing
       |      |   Port: 5433
       |      |   Database: campusride_test
       |      |
       |      |-- Redis
       |          Port: 6379
       |
       |-- SSH Authentication
               |
               v
          GitHub Repository
               |
          Protected Main Branch
```

# Phase 0 — Progress Checklist

- [x] Install and verify Node.js and npm.
- [x] Install and verify Git.
- [x] Install Docker Desktop.
- [x] Configure WSL 2.
- [x] Understand Docker fundamentals.
- [x] Create project folder structure.
- [x] Initialize Git repository.
- [x] Create README.md.
- [x] Configure .gitignore.
- [x] Create Docker Compose configuration.
- [x] Configure PostgreSQL development database.
- [x] Configure PostgreSQL testing database.
- [x] Configure Redis.
- [x] Verify Docker services.
- [x] Practice PostgreSQL commands.
- [x] Practice Redis commands.
- [x] Install DBeaver.
- [x] Connect development database.
- [x] Connect testing database.
- [x] Resolve database timezone issue.
- [x] Understand persistent volumes and port mapping.
- [x] Create first Git commit.
- [x] Create public GitHub repository.
- [x] Configure Git email privacy.
- [x] Generate SSH keys.
- [x] Configure GitHub SSH authentication.
- [x] Push project to GitHub.
- [x] Create active main branch protection ruleset.
- [ ] Commit consolidated learning logs.
- [ ] Create and merge first pull request.
- [ ] Verify remaining VS Code extensions.
- [ ] Verify API testing tool installation.
- [ ] Complete final Phase 0 verification.

# Daily Development Startup Routine

1. Open Docker Desktop.
2. Wait for Docker Engine to start.
3. Open CampusRide in VS Code.
4. Start infrastructure services.

```powershell
docker compose up -d
docker compose ps
```

5. Open DBeaver if database access is required.
6. Check the current Git branch and working tree.

```powershell
git status
```

# Daily Development Shutdown Routine

1. Save all project files.
2. Check uncommitted changes.

```powershell
git status
```

3. Stop Docker services.

```powershell
docker compose stop
```

4. Verify stopped containers.

```powershell
docker compose ps -a
```

5. Close DBeaver and VS Code.
6. Quit Docker Desktop if no longer required.
7. Shut down the laptop.

# Personal Learning Reflection

During the initial phase of CampusRide, I focused on understanding the development infrastructure rather than immediately writing application code.

I learned how Docker containers, PostgreSQL, Redis, Git, GitHub and SSH work together in a software development environment.

I also practiced troubleshooting real configuration problems, including database timezone incompatibility and SSH authentication failure.

My objective is to understand the purpose of every technology and command instead of blindly copying instructions.

The next objective is to complete the first pull request workflow, finish the remaining environment verification and begin Phase 1 — Web Development Fundamentals.

---

**Current Status:** Phase 0 — Final verification pending.

**Last Updated:** 13 December 2026
