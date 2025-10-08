# GitLab CI/CD Complete Beginner's Guide

## Table of Contents
1. [Core Concepts](#core-concepts)
2. [.gitlab-ci.yml Structure](#gitlab-ciyml-structure)
3. [Job Configuration](#job-configuration)
4. [Pipeline Concepts](#pipeline-concepts)
5. [Practical Examples](#practical-examples)
6. [Best Practices](#best-practices)

---

## Core Concepts

### 🤖 What is GitLab CI/CD?
**CI/CD** stands for **Continuous Integration** and **Continuous Deployment/Delivery**. It's an automated process that helps you build, test, and deploy your code efficiently.

### 🔄 Pipeline
A **pipeline** is the entire automated process that runs when you push code to GitLab. It consists of multiple **stages** and **jobs**.

**Conceptual Example:**
```
Pipeline (Baking a Cake)
├── Stage 1: Prepare Ingredients
├── Stage 2: Mix Batter
├── Stage 3: Bake
└── Stage 4: Decorate
```

### 👷 Job
A **job** is the smallest unit of work in a pipeline. Each job:
- Has a specific task (build, test, deploy)
- Runs on a **runner**
- Can have scripts, dependencies, and rules

**Example:** `test-backend`, `build-frontend`, `deploy-production`

### 🏃 Runner
A **runner** is a machine/container that executes your jobs. Think of it as a **worker** that runs your automation tasks.

**Types:**
- **Shared runners** (provided by GitLab.com)
- **Specific runners** (you set up)
- **Group runners** (for a group of projects)

### 📋 Stage
A **stage** is a group of jobs that run in parallel. Stages run in sequence.

**Default Stages:**
```yaml
.build → .test → .deploy
```

---

## .gitlab-ci.yml Structure

### Basic File Structure
```yaml
# Define stages (execution order)
stages:
  - build
  - test
  - deploy

# Job definitions
build-job:
  stage: build
  script:
    - echo "Building the project..."

test-job:
  stage: test
  script:
    - echo "Running tests..."

deploy-job:
  stage: deploy
  script:
    - echo "Deploying to production..."
```

---

## Job Configuration Deep Dive

### Essential Job Blocks

#### 1. `script` (Required)
The commands to execute in the job:
```yaml
test-job:
  script:
    - echo "Starting tests"
    - npm test
    - echo "Tests completed"
```

#### 2. `stage`
Defines which stage the job belongs to:
```yaml
build-backend:
  stage: build
  script: 
    - mvn compile
```

#### 3. `image`
Specifies the Docker image to run the job in:
```yaml
node-test:
  image: node:16
  script:
    - node --version
```

#### 4. `before_script` and `after_script`
Run before/after the main script:
```yaml
setup-job:
  before_script:
    - echo "Setting up environment"
    - npm install
  script:
    - npm test
  after_script:
    - echo "Cleaning up"
```

#### 5. `artifacts`
Save files from one job to use in later jobs:
```yaml
build-app:
  stage: build
  script:
    - npm run build
  artifacts:
    paths:
      - dist/
      - build/
    expire_in: 1 week  # How long to keep artifacts
```

#### 6. `dependencies`
Control which artifacts to download:
```yaml
test-app:
  stage: test
  dependencies:
    - build-app  # Only download artifacts from build-app
  script:
    - npm test
```

#### 7. `cache`
Store files between pipeline runs (faster builds):
```yaml
build-job:
  cache:
    paths:
      - node_modules/
  script:
    - npm install
```

#### 8. `only`/`except` (or `rules`)
Control when jobs run:
```yaml
# Old way
deploy-prod:
  stage: deploy
  script: ./deploy.sh
  only:
    - main  # Only run on main branch

# New way (recommended)
deploy-prod:
  stage: deploy
  script: ./deploy.sh
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
```

#### 9. `variables`
Define environment variables:
```yaml
variables:
  NODE_ENV: "test"
  DATABASE_URL: "postgresql://user:pass@localhost/db"

test-job:
  variables:
    TEST_TYPE: "unit"  # Job-specific variable
  script:
    - echo "Testing in $NODE_ENV"
```

#### 10. `environment`
Track deployments:
```yaml
deploy-staging:
  stage: deploy
  script: ./deploy-to-staging.sh
  environment:
    name: staging
    url: https://staging.example.com
```

---

## Pipeline Concepts

### Pipeline Types

#### 1. Basic Pipeline
```yaml
stages: [build, test, deploy]

build:
  stage: build
  script: echo "Building"

test:
  stage: test  
  script: echo "Testing"

deploy:
  stage: deploy
  script: echo "Deploying"
```

#### 2. Branch-specific Pipeline
```yaml
build:
  stage: build
  script: echo "Building"
  rules:
    - if: $CI_COMMIT_BRANCH == "develop"

deploy-staging:
  stage: deploy
  script: echo "Deploy to staging"
  rules:
    - if: $CI_COMMIT_BRANCH == "develop"

deploy-prod:
  stage: deploy
  script: echo "Deploy to production"
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
```

### Pipeline Visualization
```
Push to GitLab
    │
    ▼
Pipeline Starts
    │
    ├── Stage 1: build
    │   ├── Job: build-frontend ✅
    │   └── Job: build-backend ✅
    │
    ├── Stage 2: test (waits for build to complete)
    │   ├── Job: unit-tests ✅
    │   ├── Job: integration-tests ✅
    │   └── Job: e2e-tests ✅
    │
    └── Stage 3: deploy (waits for tests to complete)
        └── Job: deploy-staging ✅
```

---

## Practical Examples

### Example 1: Simple Node.js Project
```yaml
# .gitlab-ci.yml
stages:
  - install
  - test
  - build
  - deploy

variables:
  NODE_VERSION: "16"

cache:
  paths:
    - node_modules/

install-dependencies:
  stage: install
  image: node:16
  script:
    - npm ci
  artifacts:
    paths:
      - node_modules/

unit-tests:
  stage: test
  image: node:16
  script:
    - npm test
  dependencies:
    - install-dependencies

build-app:
  stage: build
  image: node:16
  script:
    - npm run build
  artifacts:
    paths:
      - dist/
  dependencies:
    - install-dependencies

deploy-staging:
  stage: deploy
  image: node:16
  script:
    - echo "Deploying to staging..."
    - npm run deploy:staging
  environment:
    name: staging
    url: https://staging.myapp.com
  rules:
    - if: $CI_COMMIT_BRANCH == "develop"
```

### Example 2: Python Django Project
```yaml
stages:
  - test
  - security
  - deploy

.test-template: &test-setup
  image: python:3.9
  before_script:
    - pip install -r requirements.txt
    - python manage.py migrate

unit-tests:
  <<: *test-setup
  stage: test
  script:
    - python manage.py test

security-scan:
  stage: security
  image: python:3.9
  script:
    - pip install bandit
    - bandit -r .
  allow_failure: true  # Job can fail without failing pipeline

deploy-production:
  stage: deploy
  image: python:3.9
  script:
    - echo "Deploying to production"
    - ./deploy.sh
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
  environment:
    name: production
    url: https://myapp.com
```

### Example 3: Multi-language Project
```yaml
stages:
  - build
  - test

build-frontend:
  stage: build
  image: node:16
  script:
    - cd frontend && npm install && npm run build
  artifacts:
    paths:
      - frontend/dist/

build-backend:
  stage: build
  image: python:3.9
  script:
    - cd backend && pip install -r requirements.txt
  artifacts:
    paths:
      - backend/

test-frontend:
  stage: test
  image: node:16
  script:
    - cd frontend && npm test
  dependencies:
    - build-frontend

test-backend:
  stage: test
  image: python:3.9
  script:
    - cd backend && python -m pytest
  dependencies:
    - build-backend
```

---

## Advanced Concepts

### 1. Templates & Reusability
```yaml
.node-template: &node-config
  image: node:16
  cache:
    paths:
      - node_modules/
  before_script:
    - npm ci

.backend-template: &backend-config
  image: python:3.9
  before_script:
    - pip install -r requirements.txt

frontend-tests:
  <<: *node-config
  stage: test
  script:
    - npm test

backend-tests:
  <<: *backend-config
  stage: test
  script:
    - python -m pytest
```

### 2. Conditional Execution with `rules`
```yaml
deploy-job:
  stage: deploy
  script: ./deploy.sh
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
      when: manual  # Requires manual click to run
      allow_failure: false
    
    - if: $CI_COMMIT_BRANCH == "develop"
      when: on_success  # Auto-run if previous stages succeed
      
    - when: never  # Don't run on other branches
```

### 3. Parallel Jobs
```yaml
test-suite:
  stage: test
  script: ./run-tests.sh $TEST_SUITE
  parallel:
    matrix:
      - TEST_SUITE: ["unit", "integration", "e2e"]
```

---

## Best Practices for Beginners

### 1. Start Simple
```yaml
# Start with this basic template
stages:
  - test
  - deploy

hello-world:
  stage: test
  script:
    - echo "Hello, GitLab CI/CD!"
    - echo "This job is running on a runner"

deploy-demo:
  stage: deploy
  script:
    - echo "Pretend deployment happening..."
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
```

### 2. Use Cache Wisely
```yaml
cache:
  key: ${CI_COMMIT_REF_SLUG}
  paths:
    - node_modules/
    - .cache/
```

### 3. Handle Failures Gracefully
```yaml
security-scan:
  stage: test
  script:
    - ./security-check.sh
  allow_failure: true  # Pipeline continues even if this fails
```

### 4. Use Artifacts Between Jobs
```yaml
build:
  stage: build
  script: npm run build
  artifacts:
    paths:
      - dist/

test:
  stage: test
  script: npm test
  dependencies:
    - build  # Downloads dist/ from build job
```

### 5. Environment-specific Configuration
```yaml
.deploy-template: &deploy-base
  stage: deploy
  script:
    - echo "Deploying to $ENVIRONMENT"
    
deploy-staging:
  <<: *deploy-base
  variables:
    ENVIRONMENT: "staging"
  rules:
    - if: $CI_COMMIT_BRANCH == "develop"

deploy-production:
  <<: *deploy-base
  variables:
    ENVIRONMENT: "production"
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
```

---

## Learning Path

### Week 1: Basics
1. Create a simple `.gitlab-ci.yml` with one job
2. Push to GitLab and watch the pipeline run
3. Experiment with different `script` commands

### Week 2: Multi-stage Pipelines
1. Add multiple stages (build, test, deploy)
2. Use artifacts to pass files between jobs
3. Try cache to speed up builds

### Week 3: Conditional Logic
1. Use `rules` to control job execution
2. Set up branch-specific pipelines
3. Add manual deployment jobs

### Week 4: Advanced Features
1. Implement parallel testing
2. Set up environments
3. Use templates for reusability

---

## Common Pitfalls & Solutions

| Problem | Solution |
|---------|----------|
| "No runners available" | Use GitLab.com shared runners or set up your own |
| "Job hangs" | Check script commands, add timeout |
| "Artifacts not found" | Verify paths in artifacts block |
| "Cache not working" | Check cache key and paths |

---

## Next Steps

1. **Practice**: Create a test repository and experiment
2. **Explore Templates**: GitLab provides CI/CD templates for common frameworks
3. **Read Documentation**: [GitLab CI/CD Docs](https://docs.gitlab.com/ee/ci/)
4. **Join Community**: GitLab Forum and Stack Overflow

Remember: Start simple, test often, and gradually add complexity! 🚀

**Pro Tip**: Use the GitLab CI Lint tool (in your project → CI/CD → Pipeline Editor) to validate your `.gitlab-ci.yml` file before committing.
