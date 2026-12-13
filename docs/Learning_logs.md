
# CampusRide - Learning Logs

## Day 1 - 11 December 2026

### Phase 0: Project Setup

### Concepts Learned
- Basics of Docker and containerization.
- Difference between Docker images and containers.
- Docker Client, Docker Daemon and Docker Hub.
- Container lifecycle.
- Basics of WSL 2.
- Monorepo project structure.
- Git repository initialization.
- Markdown documentation.

### Commands Learned

| Command | Purpose |
|---|---|
| docker --version | Check Docker version |
| docker compose version | Check Docker Compose version |
| docker run hello-world | Create and run a test container |
| docker images | List locally stored images |
| docker ps | List running containers |
| docker ps -a | List all containers |
| docker rm | Remove a container |
| mkdir | Create a directory |
| cd | Change directory |
| ls | List files and directories |
| git init | Initialize a Git repository |
| New-Item | Create a file or directory in PowerShell |

### Problems Faced and Solutions

**Problem:** Docker command was not recognized in VS Code.

**Reason:** VS Code had not loaded the updated PATH environment variable.

**Solution:** Restarted VS Code and verified the Docker installation.

### Tasks Completed
- [x] Installed and verified development tools.
- [x] Successfully ran the first Docker container.
- [x] Created the project directory structure.
- [x] Initialized Git repository.
- [x] Created README.md.
- [x] Created learning log.

### Key Takeaways
- Docker images are blueprints for creating containers.
- A stopped container is not a deleted container.
- Removing a container does not remove its image.
- Git and GitHub are different tools.
- A monorepo keeps multiple project components in one repository.
