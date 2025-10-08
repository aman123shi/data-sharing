# GitLab Runner - Complete Beginner's Guide

## Table of Contents

1. [What is a Runner?](#what-is-a-runner)
2. [Runner Types](#runner-types)
3. [Installation & Registration](#installation--registration)
4. [Configuration](#configuration)
5. [Tags & Execution](#tags--execution)
6. [Docker Executor](#docker-executor)
7. [Shell Executor](#shell-executor)
8. [Best Practices](#best-practices)
9. [Troubleshooting](#troubleshooting)

---

## 🤖 What is a Runner?

A **GitLab Runner** is a lightweight, highly scalable agent that runs your CI/CD jobs and sends the results back to GitLab.

### Simple Analogy:

```
GitLab.com (Brain) → GitLab Runner (Worker)
    ↑                       ↓
  Plans work             Executes work
  Stores results         Does actual building/testing
```

### Real-World Example:

```yaml
# GitLab CI file (the plan)
build-job:
  script:
    - echo "Building..."
    - npm run build
# GitLab Runner (the worker that executes this plan)
```

---

## 🏷️ Runner Types

### 1. Shared Runners (GitLab.com)

- **Provided by GitLab**
- **Free for public projects**, limited for private
- **Multi-tenant** (shared with other users)
- **Auto-scaling**

### 2. Specific Runners

- **Dedicated to your project**
- **More control** over environment
- **Better for private dependencies**
- **You maintain them**

### 3. Group Runners

- **Shared across project group**
- **Good for organization standards**

---

## 🚀 Installation & Registration

### Step 1: Install Runner

```bash
# Linux
curl -L "https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh" | sudo bash
sudo apt-get install gitlab-runner

# macOS
brew install gitlab-runner

# Windows
# Download from https://gitlab.com/gitlab-org/gitlab-runner
```

### Step 2: Register Runner

```bash
sudo gitlab-runner register
```

**You'll need:**

- GitLab instance URL: `https://gitlab.com`
- Registration token:
  - Project → Settings → CI/CD → Runners → "Set up a specific runner manually"
- Description: `my-awesome-runner`
- Tags: `docker, nodejs, production`
- Executor: `docker`

### Registration Example:

```bash
$ sudo gitlab-runner register
Runtime platform arch=amd64 os=linux pid=1234 revision=abc123 version=15.0.0
Running in system-mode.

Enter the GitLab instance URL:
https://gitlab.com

Enter the registration token:
gr1342hAp5pCxampLerEgjdD

Enter a description for the runner:
[hostname]: my-first-runner

Enter tags for the runner:
docker,nodejs

Enter optional maintenance note for the runner:

Registering runner... succeeded runner=gr1342hA
Enter an executor: docker, ssh, virtualbox, docker-ssh, shell:
docker

Enter the default Docker image:
node:16

Runner registered successfully.
```

---

## ⚙️ Configuration

### Config File Location:

- Linux: `/etc/gitlab-runner/config.toml`
- Windows: `C:\GitLab-Runner\config.toml`

### Sample Config:

```toml
concurrent = 4
check_interval = 0

[session_server]
  listen_address = ":8093"
  advertise_address = "runner-host-name.tld:8093"

[[runners]]
  name = "my-docker-runner"
  url = "https://gitlab.com"
  token = "PROJECT_REGISTRATION_TOKEN"
  executor = "docker"
  [runners.docker]
    tls_verify = false
    image = "node:16"
    privileged = false
    disable_entrypoint_overwrite = false
    oom_kill_disable = false
    disable_cache = false
    volumes = ["/cache"]
    shm_size = 0
  [runners.cache]
    [runners.cache.s3]
    [runners.cache.gcs]
```

---

## 🏷️ Tags & Execution

### What are Tags?

**Tags** are labels that help route jobs to specific runners with required capabilities.

### Tag Examples:

```yaml
# .gitlab-ci.yml
build-backend:
  tags:
    - docker
    - java
  script: mvn package

build-frontend:
  tags:
    - docker
    - nodejs
  script: npm run build

deploy-production:
  tags:
    - production
    - shell
  script: ./deploy.sh
```

### Runner Tagging Strategy:

```toml
# Runner 1 - Frontend specialist
[[runners]]
  name = "frontend-runner"
  tags = ["docker", "nodejs", "frontend"]

# Runner 2 - Backend specialist
[[runners]]
  name = "backend-runner"
  tags = ["docker", "java", "backend"]

# Runner 3 - Production deployer
[[runners]]
  name = "prod-runner"
  tags = ["shell", "production", "deploy"]
```

### Tag Matching Rules:

```yaml
# Job requires ALL specified tags
deploy-job:
  tags:
    - production # Runner must have ALL these tags
    - aws
    - deploy

# Job runs on ANY runner with matching tags
test-job:
  tags:
    - docker # Runner needs at least ONE of these
    - shell
```

---

## 🐳 Docker Executor

### Most Common Executor - Runs jobs in Docker containers

#### Basic Docker Configuration:

```toml
[[runners]]
  name = "docker-runner"
  executor = "docker"
  [runners.docker]
    image = "node:16"  # Default image
    volumes = ["/cache", "/host/path:/container/path"]
```

#### CI File Example:

```yaml
test-node-app:
  script:
    - node --version
    - npm test
  # Uses node:16 image from runner config

test-python-app:
  image: python:3.9 # Override default image
  script:
    - python --version
    - pytest
```

### Advanced Docker Features:

#### 1. Service Containers (Database, Redis, etc.)

```yaml
test-with-database:
  image: node:16
  services:
    - postgres:13
    - redis:alpine
  variables:
    POSTGRES_DB: myapp_test
    POSTGRES_USER: runner
    POSTGRES_PASSWORD: ""
  script:
    - npm run test:integration
```

#### 2. Volume Mounting

```toml
# In config.toml
[runners.docker]
  volumes = [
    "/cache",
    "/home/user/m2:/root/.m2",  # Maven cache
    "/var/run/docker.sock:/var/run/docker.sock"  # Docker-in-Docker
  ]
```

#### 3. Custom Networks

```toml
[runners.docker]
  network_mode = "bridge"
  # or
  network_mode = "my-custom-network"
```

---

## 💻 Shell Executor

### Runs jobs directly on the runner machine

#### Configuration:

```toml
[[runners]]
  name = "shell-runner"
  executor = "shell"
```

#### Use Cases:

- **Deployment jobs** (needs server access)
- **Performance testing** (needs real hardware)
- **Docker building** (Docker-in-Docker scenarios)

#### Example:

```yaml
deploy-production:
  tags:
    - shell
    - production
  script:
    - cd /var/www/myapp
    - git pull origin main
    - npm install
    - pm2 restart myapp
```

### Shell Executor Types:

- **Bash** (Linux/macOS)
- **PowerShell** (Windows)
- **Cmd** (Windows)

---

## 🔧 Runner Management Commands

### Common Commands:

```bash
# Start/stop runner
sudo gitlab-runner start
sudo gitlab-runner stop
sudo gitlab-runner restart

# Check status
sudo gitlab-runner status

# List runners
sudo gitlab-runner list

# Verify runner
sudo gitlab-runner verify

# Unregister runner
sudo gitlab-runner unregister --name "runner-name"

# View logs (Linux)
sudo journalctl -u gitlab-runner -f
```

### Monitoring Runners:

```bash
# Check if runner is active
sudo gitlab-runner verify

# See running jobs
sudo gitlab-runner run --debug

# Check version
gitlab-runner --version
```

---

## 🎯 Practical Examples

### Example 1: Multi-Project Runner Setup

```toml
# /etc/gitlab-runner/config.toml
concurrent = 3

[[runners]]
  name = "frontend-runner"
  url = "https://gitlab.com"
  token = "frontend-project-token"
  executor = "docker"
  [runners.docker]
    image = "node:16"
  tags = ["nodejs", "frontend"]

[[runners]]
  name = "backend-runner"
  url = "https://gitlab.com"
  token = "backend-project-token"
  executor = "docker"
  [runners.docker]
    image = "openjdk:11"
  tags = ["java", "backend"]

[[runners]]
  name = "deploy-runner"
  url = "https://gitlab.com"
  token = "deploy-project-token"
  executor = "shell"
  tags = ["shell", "production"]
```

### Example 2: Docker-in-Docker (DinD) Setup

```toml
[[runners]]
  name = "dind-runner"
  executor = "docker"
  [runners.docker]
    image = "docker:20.10"
    privileged = true
    volumes = [
      "/cache",
      "/var/run/docker.sock:/var/run/docker.sock"
    ]
```

```yaml
# .gitlab-ci.yml
build-docker-image:
  tags:
    - dind
  script:
    - docker build -t myapp:latest .
    - docker run myapp:latest npm test
```

### Example 3: Caching Strategy

```toml
[[runners]]
  name = "caching-runner"
  executor = "docker"
  [runners.docker]
    image = "node:16"
    volumes = [
      "/cache",
      "/home/gitlab-runner/.npm:/root/.npm"  # npm cache
    ]
```

```yaml
# .gitlab-ci.yml
cache:
  key: ${CI_COMMIT_REF_SLUG}
  paths:
    - node_modules/
    - .next/cache/

install-dependencies:
  script:
    - npm ci --cache .npm --prefer-offline
```

---

## 🚀 Best Practices

### 1. Security

```toml
# DON'T run in privileged mode unless necessary
privileged = false

# Use read-only root filesystem when possible
read_only = true

# Limit system access
extra_hosts = []
```

### 2. Resource Management

```toml
# Limit concurrent jobs based on machine specs
concurrent = 4

# Set memory limits
[runners.docker]
  memory = "2g"
  memory_swap = "4g"
  memory_reservation = "1g"
```

### 3. Tagging Strategy

```toml
# Be specific with tags
tags = ["aws-us-east", "docker", "large-memory", "gpu"]

# Use consistent naming
tags = ["env-production", "role-deploy", "os-ubuntu"]
```

### 4. Monitoring & Maintenance

```bash
# Regular health checks
sudo gitlab-runner verify --delete

# Update regularly
sudo gitlab-runner stop
sudo apt-get update && sudo apt-get install gitlab-runner
sudo gitlab-runner start

# Clean up cache
sudo rm -rf /cache/*
```

---

## 🔍 Troubleshooting Common Issues

### Problem: "No runners available"

**Solution:**

```bash
# Check if runner is registered and running
sudo gitlab-runner list
sudo gitlab-runner verify

# Check tags match between job and runner
```

### Problem: "Job is stuck"

**Solution:**

```bash
# Restart runner service
sudo gitlab-runner restart

# Check for dead processes
ps aux | grep gitlab-runner

# Increase check_interval in config.toml
check_interval = 0
```

### Problem: Docker permission denied

**Solution:**

```bash
# Add gitlab-runner user to docker group
sudo usermod -aG docker gitlab-runner

# Restart services
sudo systemctl restart docker
sudo gitlab-runner restart
```

### Problem: Cache not working

**Solution:**

```toml
# Ensure cache volume is mounted
[runners.docker]
  volumes = ["/cache"]
```

### Debug Mode:

```bash
# Run in debug mode to see detailed logs
sudo gitlab-runner run --debug
```

---

## 📊 Runner Monitoring

### Health Metrics to Watch:

- **CPU/Memory usage**
- **Disk space** (especially cache directory)
- **Network connectivity** to GitLab
- **Job queue times**

### Log Files:

```bash
# Linux systemd
journalctl -u gitlab-runner -f

# Linux sysvinit
tail -f /var/log/gitlab-runner/*

# Windows
Get-EventLog -LogName Application -Source "gitlab-runner"
```

---

## 🎓 Learning Path

### Week 1: Basic Setup

1. Install GitLab Runner on local machine
2. Register with a test project
3. Run simple "hello world" job

### Week 2: Docker Executor

1. Set up Docker executor
2. Experiment with different base images
3. Add service containers

### Week 3: Advanced Configuration

1. Implement caching strategy
2. Set up multiple runners with tags
3. Configure volumes and networks

### Week 4: Production Ready

1. Security hardening
2. Monitoring setup
3. Backup and recovery procedures

---

## 📝 Quick Reference

### Common Config Patterns:

```toml
# Simple Docker runner
[[runners]]
  name = "basic-docker"
  executor = "docker"
  [runners.docker]
    image = "alpine:latest"

# Shell runner for deployments
[[runners]]
  name = "deploy-runner"
  executor = "shell"

# Cached Docker runner
[[runners]]
  name = "cached-runner"
  executor = "docker"
  [runners.docker]
    image = "node:16"
    volumes = ["/cache", "/home/runner/.npm:/root/.npm"]
```

### Useful Variables:

```yaml
# Available in jobs on shell executors
- $CI_RUNNER_DESCRIPTION
- $CI_RUNNER_TAGS
- $CI_SERVER_HOST
```

---

## 🚀 Next Steps

1. **Practice**: Set up a runner for your personal projects
2. **Experiment**: Try different executors and configurations
3. **Monitor**: Set up logging and monitoring
4. **Scale**: Learn about auto-scaling with Docker Machine

Remember: Runners are the **workhorses** of your CI/CD pipeline. A well-configured runner setup can dramatically improve your development workflow! 🎯

**Pro Tip**: Start with one runner and gradually add more as you understand your pipeline's needs. Don't overcomplicate from the beginning!
