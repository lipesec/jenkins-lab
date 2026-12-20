# Jenkins Lab

🇧🇷 [Versão em português](README.md)

A Jenkins study lab running on Docker, based on the **Jenkins 101** course by DevOps Journey ([video](https://www.youtube.com/watch?v=6YZvp2GwT0A) · [original repository](https://github.com/devopsjourney1/jenkins-101)).

The original course was recorded with old versions of Jenkins, its plugins and Python, and several parts no longer work. This repository brings the lab **up to date with the current LTS release** (December 2026), with every fix documented below.

## What was built

- Jenkins LTS (Java 21) on Docker, with Blue Ocean and up-to-date plugins.
- **Disposable Docker agents**: Jenkins starts a fresh container for every build, through a Docker cloud and socat.
- A generic **Alpine** agent and a custom **Python** agent (`agents/python/Dockerfile`).
- Simple (shell) jobs and Git-backed jobs.
- A **declarative pipeline** (`Jenkinsfile`) with Build, Test and Deliver stages, triggered automatically by **SCM polling**.

## What changed from the original

| Problem | Cause | Fix |
|---|---|---|
| `docker build` failed while installing plugins | Plugins pinned to old versions (`blueocean:1.25.3`, `docker-workflow:1.28`), incompatible with current Jenkins | Base image switched to `jenkins/jenkins:lts-jdk21` and plugin versions unpinned, so `jenkins-plugin-cli` installs compatible versions |
| Image shipped with Java 11 | The current Jenkins LTS is tested with Java 21 and 25 | Use `lts-jdk21` |
| "Unsatisfied dependencies" errors in Manage Jenkins | The `json-path-api` plugin (a Token Macro dependency) was missing, which took down GitHub, Favorite and Blue Ocean in cascade | `json-path-api` added to the plugin list in the Dockerfile |
| Docker agent would not connect | The `jenkins/agent:alpine-jdk11` image uses a Java version incompatible with the current controller | Agent switched to `jenkins/agent:alpine-jdk21` |
| socat IP changed on every restart | The container was created without a name, and Jenkins pointed to a fixed IP | Container created with `--name socat` and Docker Host URI `tcp://socat:2375` |
| The course's Python agent stayed **offline** (`All nodes of label 'docker-agent-python' are offline`) | The `devopsjourney1/myjenkinsagents:python` image uses an old Java and cannot connect to the current controller | Custom agent in `agents/python/Dockerfile`, based on `jenkins/agent:alpine-jdk21` |
| `pull access denied for myjenkins-agent-python` and the template got disabled ("Template provisioning failed") | Jenkins tried to pull from Docker Hub an image that only exists locally | **Pull strategy: Never pull** on the template. After an error, Jenkins disables the template for a few minutes |
| `error: externally-managed-environment` on `pip install` | Python on current Alpine is system-managed (PEP 668) and refuses a global `pip install` | Virtual environment (`python3 -m venv .venv`) in the pipeline stages |
| `ModuleNotFoundError: No module named 'pipes'` when running `hello.py` | `fire==0.4.0` uses the `pipes` module, removed in Python 3.13, and current Alpine ships Python 3.14 | `myapp/requirements.txt` updated to `fire>=0.7.0` |

> **Note:** Blue Ocean is *deprecated* (no longer under active development). It was kept to follow the course, and replacing it with **Pipeline Graph View** is planned.

## Installation

### 1. Build the Jenkins image

```
docker build -t myjenkins-blueocean:lts .
```

### 2. Create the `jenkins` network

```
docker network create jenkins
```

### 3. Run the container

**Windows (PowerShell)**
```powershell
docker run --name jenkins-blueocean --restart=on-failure --detach `
  --network jenkins --env DOCKER_HOST=tcp://docker:2376 `
  --env DOCKER_CERT_PATH=/certs/client --env DOCKER_TLS_VERIFY=1 `
  --volume jenkins-data:/var/jenkins_home `
  --volume jenkins-docker-certs:/certs/client:ro `
  --publish 8080:8080 --publish 50000:50000 myjenkins-blueocean:lts
```

**macOS / Linux**
```bash
docker run --name jenkins-blueocean --restart=on-failure --detach \
  --network jenkins --env DOCKER_HOST=tcp://docker:2376 \
  --env DOCKER_CERT_PATH=/certs/client --env DOCKER_TLS_VERIFY=1 \
  --volume jenkins-data:/var/jenkins_home \
  --volume jenkins-docker-certs:/certs/client:ro \
  --publish 8080:8080 --publish 50000:50000 myjenkins-blueocean:lts
```

### 4. Initial admin password

```
docker exec jenkins-blueocean cat /var/jenkins_home/secrets/initialAdminPassword
```

### 5. Open Jenkins

http://localhost:8080 (it's `http`, not `https`)

## Docker agents

### socat: bridge between Jenkins and Docker Desktop

The `alpine/socat` container exposes the host's Docker socket to the `jenkins` network, so Jenkins can start agent containers.

```
docker run -d --name socat --restart=always -p 127.0.0.1:2376:2375 --network jenkins -v /var/run/docker.sock:/var/run/docker.sock alpine/socat tcp-listen:2375,fork,reuseaddr unix-connect:/var/run/docker.sock
```

To see the container's IP (optional, since the name resolves inside the network):

```powershell
# PowerShell
docker inspect socat | Select-String IPAddress
```
```bash
# Linux / macOS
docker inspect socat | grep IPAddress
```

### Cloud configuration in Jenkins

*Manage Jenkins → Clouds → New cloud → Docker*

- **Docker Host URI:** `tcp://socat:2375`. Port 2375 is the internal network port; 2376 is only the one exposed to the host.
- **Enabled:** checked. Validate with **Test Connection**.

### Alpine agent template

| Field | Value |
|---|---|
| Labels / Name | `docker-agent-alpine` |
| Docker Image | `jenkins/agent:alpine-jdk21` |
| Remote File System Root | `/home/jenkins` |
| Instance Capacity | `2` |
| Connect method | Attach Docker container |

In the job, under **Restrict where this project can be run**, use the label `docker-agent-alpine`.

### Python agent template

The image is built from [`agents/python/Dockerfile`](agents/python/Dockerfile):

```
docker build -t myjenkins-agent-python:lts ./agents/python
```

| Field | Value |
|---|---|
| Labels / Name | `docker-agent-python` |
| Docker Image | `myjenkins-agent-python:lts` |
| Remote File System Root | `/home/jenkins` |
| Pull strategy | **Never pull** (the image is local and does not exist on Docker Hub) |
| Connect method | Attach Docker container |

## Pipeline from SCM

The [`Jenkinsfile`](Jenkinsfile) defines the pipeline as code, versioned alongside the application (`myapp/`):

```groovy
pipeline {
    agent { node { label 'docker-agent-python' } }
    triggers { pollSCM 'H/5 * * * *' }
    stages {
        stage('Build')   { /* create the venv and install dependencies */ }
        stage('Test')    { /* run hello.py */ }
        stage('Deliver') { /* delivery step (placeholder) */ }
    }
}
```

**Job configuration** (*New Item → Pipeline*), under **Pipeline**:

- **Definition:** Pipeline script from SCM
- **SCM:** Git, with this repository's URL
- **Branch Specifier:** `*/main`
- **Script Path:** `Jenkinsfile`

**How the trigger works:** `pollSCM 'H/5 * * * *'` makes Jenkins check the repository roughly every 5 minutes and run a build when there is a new commit (the log shows `Started by an SCM change`). The `H` lets Jenkins pick the exact minute, so many jobs don't fire at the same moment. The trigger is only registered after the **first manual build**, because that is when Jenkins reads the `Jenkinsfile`.

**Polling vs. webhook:** polling is the simple option for a local lab, since GitHub cannot reach `localhost`. In real environments the usual approach is a **webhook**, where GitHub notifies Jenkins the moment a push happens.

## Lessons learned

- **`$(VAR)` ≠ `${VAR}` in the shell.** `$( )` runs a command, `${ }` reads a variable. A build can finish with `SUCCESS` even with an error inside an `echo`, so always read the log.
- **`main` vs `master` branch.** In a Git-backed job, the Branch Specifier must match the repository's branch (`*/main`).
- **The job workspace is disposable.** Jenkins runs `git checkout -f` on every build. Edit code in the repository (local → push → GitHub), never inside the container.
- **PowerShell vs bash.** `grep` doesn't exist in PowerShell (use `Select-String`), and `<container_id>` in documentation is a placeholder, not a command.
- **Two different label messages.** `doesn't have label …` means no template serves that label (cloud disabled, template disabled after an error, or wrong label). `All nodes of label … are offline` means the agent exists but could not connect (for example, incompatible Java).
- **A provisioning error disables the template.** Jenkins shows the reason on the template itself, with an orange warning. Fix the cause and wait for it to be re-enabled.
- **UI trigger ≠ Jenkinsfile trigger.** The *Poll SCM* field on the job page only takes the cron expression. The `triggers { pollSCM '...' }` syntax belongs in the `Jenkinsfile`. Keeping the trigger in the `Jenkinsfile` keeps the configuration versioned (*pipeline as code*).
- **Every `sh` step is a new shell.** When using a venv, activate it (`. .venv/bin/activate`) in every `sh` block that needs it.
- **Old dependencies break on new language versions.** A project from a few years ago failed because the library didn't keep up with Python. Since the agent is disposable and always uses Alpine's newest Python, the fix was to update the dependency rather than pin an old version.

## Next steps

- [ ] Replace Blue Ocean with **Pipeline Graph View**.
- [ ] Switch from polling to a **webhook** (for example, with a tunnel that exposes the local Jenkins).
- [ ] Fill the *Deliver* stage with something real (for example, packaging the app or building a Docker image).
- [x] English version of the README.
