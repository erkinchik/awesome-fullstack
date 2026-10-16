> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 CI-CD и Docker]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# CI/CD & Code Quality — Interview Prep

> [!important]
> CI/CD knowledge is expected at mid+ level. These questions assess whether you understand the full software delivery lifecycle, not just writing code.

---

## Table of Contents

| # | Topic | Difficulty |
|---|-------|-----------|
| 1 | [[#CI vs CD]] | 🔴 High priority |
| 2 | [[#GitHub Actions & GitLab CI]] | 🟡 Medium |
| 3 | [[#Docker]] | 🔴 High priority |
| 4 | [[#Docker Compose]] | 🟡 Medium |
| 5 | [[#Kubernetes Basics]] | 🟡 Medium |
| 6 | [[#Environment Variables Management]] | 🟡 Medium |
| 7 | [[#Linting and Formatting]] | 🟢 Easy |
| 8 | [[#Code Review Best Practices]] | 🟡 Medium |
| 9 | [[#Semantic Versioning]] | 🟢 Easy |
| 10 | [[#Blue-Green and Canary Deployments]] | 🔴 High priority |
| 11 | [[#Monitoring and Alerting Basics]] | 🔴 High priority |

---

## CI vs CD
🔴 High priority

**The question:** What is the difference between Continuous Integration, Continuous Delivery, and Continuous Deployment?

### Continuous Integration (CI)
Developers integrate code into the shared main branch **frequently** (multiple times per day). Each integration is automatically verified by:
- Building the application
- Running automated tests (unit, integration)
- Linting / static analysis

Goal: Find integration issues early. "Always have a working build."

### Continuous Delivery (CD — Delivery)
Every change that passes CI is **automatically prepared** for release to production. The actual deployment to production is a manual, one-click decision.

Goal: Always be in a deployable state. Reduce release risk through small, frequent changes.

### Continuous Deployment (CD — Deployment)
Every change that passes the full pipeline is **automatically deployed to production** — no human approval needed.

Goal: Maximum speed. Used by teams with mature test coverage and feature flag systems.

```
Code Commit
     │
     ▼
[Build + Unit Tests]    ← CI
     │
     ▼
[Integration Tests]
     │
     ▼
[Deploy to Staging]
     │
     ▼
[Acceptance Tests]
     │
     ▼
[Manual Approval] ←── Continuous Delivery stops here
     │
     ▼
[Deploy to Production] ←── Continuous Deployment goes all the way
```

**Trade-offs:**
- CI: small investment, high return. Should always be done.
- Continuous Delivery: requires good test coverage and staging environment.
- Continuous Deployment: requires very high test confidence, feature flags, and good monitoring.

> [!tip]
> Most companies do Continuous Delivery (not Deployment) — they still want a human to approve production releases. The distinction matters in interviews. Saying "we do CD" when you mean Delivery is technically correct but imprecise.

---

## GitHub Actions & GitLab CI
🟡 Medium

**The question:** How do you set up a CI/CD pipeline with GitHub Actions or GitLab CI?

### GitHub Actions
Configured via YAML in `.github/workflows/`. Key concepts: workflows, jobs, steps, runners.

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest

    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_DB: testdb
          POSTGRES_USER: user
          POSTGRES_PASSWORD: password
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run linter
        run: npm run lint

      - name: Run type check
        run: npm run type-check

      - name: Run tests
        run: npm test
        env:
          DATABASE_URL: postgresql://user:password@localhost:5432/testdb

  deploy:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - name: Deploy to production
        run: echo "Deploying..."
```

### GitLab CI
Configured via `.gitlab-ci.yml`. Similar concepts: stages, jobs, pipelines.

```yaml
# .gitlab-ci.yml
stages:
  - test
  - build
  - deploy

test:
  stage: test
  image: node:20
  cache:
    key: ${CI_COMMIT_REF_SLUG}
    paths:
      - node_modules/
  script:
    - npm ci
    - npm run lint
    - npm test
  only:
    - merge_requests
    - main

build:
  stage: build
  script:
    - docker build -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA .
    - docker push $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
  only:
    - main
```

**Key differences:**
- GitHub Actions: uses marketplace actions, runs on GitHub-hosted runners or self-hosted
- GitLab CI: tighter integration with GitLab repos, built-in container registry, Auto DevOps

> [!tip]
> Always use `npm ci` (not `npm install`) in CI. `ci` installs from `package-lock.json` exactly, is faster, and fails if the lockfile is out of sync with `package.json`.

---

## Docker
🔴 High priority

**The question:** Explain Docker. What is the difference between containers and VMs? What are Dockerfile best practices?

### Containers vs VMs

**Virtual Machines:**
- Full OS per VM (GBs of disk, seconds to start)
- Hypervisor virtualizes hardware
- Strong isolation (separate kernel)
- Slower to start, heavier

**Containers:**
- Share the host OS kernel
- Isolated process with its own filesystem, network, and process space (via Linux namespaces and cgroups)
- MBs of overhead, milliseconds to start
- Less isolation than VMs (same kernel), but suitable for most use cases

**Docker specifically:** Packages an application with all its dependencies (code, runtime, libraries, config) into an image. Images are portable and run identically anywhere Docker runs.

### Dockerfile Best Practices

```dockerfile
# 1. Use specific base image versions (not 'latest')
FROM node:20-alpine

# 2. Set working directory
WORKDIR /app

# 3. Copy package files BEFORE source code (layer caching)
#    If source changes but dependencies don't, this layer is cached
COPY package.json package-lock.json ./
RUN npm ci --omit=dev

# 4. Copy source code
COPY . .

# 5. Build if needed
RUN npm run build

# 6. Run as non-root user
USER node

# 7. Document the port
EXPOSE 3000

# 8. Use exec form for CMD (proper signal handling)
CMD ["node", "dist/main.js"]
```

### Multi-Stage Builds
Reduce final image size by using separate stages for build and runtime:

```dockerfile
# Stage 1: Build
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: Production image (no dev deps, no source code)
FROM node:20-alpine AS runner
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY --from=builder /app/dist ./dist
USER node
EXPOSE 3000
CMD ["node", "dist/main.js"]
```

Result: final image contains only the production build, not TypeScript, dev tools, or source. Significantly smaller (often 200MB → 50MB).

**Best practices summary:**
- Pin base image version
- Order layers from least to most frequently changed (leverage caching)
- Use `.dockerignore` (exclude `node_modules`, `.git`, test files)
- Use multi-stage builds for compiled languages/TypeScript
- Run as non-root user
- Use `CMD` with exec form, not shell form (proper PID 1 and signal handling)
- Don't store secrets in the image — use environment variables or secret management

> [!warning]
> Never put `.env` files or credentials in Docker images. `ARG` and `ENV` values persist in image metadata (`docker history`), so never pass secrets through them — use BuildKit secret mounts (`RUN --mount=type=secret,id=...`) for build-time secrets and runtime environment variables (`-e`, orchestrator secrets) for runtime config.

---

## Docker Compose
🟡 Medium

**The question:** What is Docker Compose and when do you use it?

Docker Compose defines and manages multi-container applications via a `docker-compose.yml` file. It orchestrates starting, networking, and tearing down multiple containers together.

```yaml
# docker-compose.yml (top-level `version` key is obsolete — ignored by Compose v2)
services:
  api:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=development
      - DATABASE_URL=postgresql://user:pass@db:5432/mydb
      - REDIS_URL=redis://cache:6379
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_started
    volumes:
      - .:/app                        # Mount source for hot reload
      - /app/node_modules             # Don't override node_modules

  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: mydb
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "user"]
      interval: 5s
      timeout: 5s
      retries: 5

  cache:
    image: redis:7-alpine
    ports:
      - "6379:6379"

volumes:
  postgres_data:
```

**Common commands:**
```bash
docker compose up -d          # Start in background
docker compose down           # Stop and remove containers
docker compose down -v        # Also remove volumes
docker compose logs -f api    # Follow logs for a service
docker compose exec api sh    # Shell into running container
docker compose build          # Rebuild images
```

**Use cases:**
- Local development environment (replaces manually running multiple services)
- Running integration tests with real databases in CI
- Simple multi-container deployments (not Kubernetes scale)

---

## Kubernetes Basics
🟡 Medium

**The question:** Explain the core Kubernetes concepts: pods, services, deployments, ingress.

Kubernetes (K8s) is a container orchestration platform that automates deployment, scaling, and management of containerized applications.

**Pod** — The smallest deployable unit. A pod wraps one or more containers that share network and storage. Containers in a pod communicate via `localhost`. Pods are ephemeral — they can be killed and replaced.

**Deployment** — Manages a desired state for Pods. Ensures N replicas of a pod are running. Handles rolling updates and rollbacks.
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
      - name: api
        image: myapp:v1.2.3
        ports:
        - containerPort: 3000
        resources:
          requests:
            cpu: "100m"
            memory: "128Mi"
          limits:
            cpu: "500m"
            memory: "512Mi"
```

**Service** — Stable network endpoint for a set of pods. Pods come and go, but the Service IP/DNS stays constant. Types:
- `ClusterIP` — Internal cluster access only (default)
- `NodePort` — Exposes service on each node's IP at a static port
- `LoadBalancer` — Provisions a cloud load balancer
- `ExternalName` — Maps to an external DNS name

**Ingress** — HTTP/HTTPS routing rules that expose services externally. Acts as a reverse proxy — routes based on hostname or path. Requires an Ingress Controller (Nginx, Traefik, etc.).
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api-ingress
spec:
  rules:
  - host: api.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 3000
```

**Other important concepts:**
- **ConfigMap** — Inject non-sensitive config into pods
- **Secret** — Inject sensitive data (base64-encoded, not encrypted by default)
- **HPA (Horizontal Pod Autoscaler)** — Auto-scale pods based on CPU/memory metrics
- **Namespace** — Virtual cluster for resource isolation (dev, staging, prod in same cluster)

> [!tip]
> For interviews: "Kubernetes solves the problems of running containers at scale — where do they run, how are they updated without downtime, how do they find each other, how do they scale with load?"

---

## Environment Variables Management
🟡 Medium

**The question:** How do you manage environment variables and secrets across environments?

**Principles:**
- Never hardcode secrets in code or Docker images
- Never commit `.env` files containing real secrets to git
- Different environments (dev, staging, prod) have different values

**Development:**
```bash
# .env file (in .gitignore)
DATABASE_URL=postgresql://user:pass@localhost:5432/mydb
JWT_SECRET=dev-only-secret
STRIPE_KEY=sk_test_...

# .env.example (committed to git — shows structure, not values)
DATABASE_URL=
JWT_SECRET=
STRIPE_KEY=
```

```typescript
// In Node.js (using dotenv or built-in Node 20+)
import 'dotenv/config';
// or
import { config } from 'dotenv';
config();

const dbUrl = process.env.DATABASE_URL;
if (!dbUrl) throw new Error('DATABASE_URL is required');
```

**Production approaches:**

1. **Cloud provider secret managers:** AWS Secrets Manager, GCP Secret Manager, Azure Key Vault. Secrets are stored encrypted, accessed via SDK or injected at runtime.

2. **Kubernetes Secrets:**
```bash
kubectl create secret generic api-secrets \
  --from-literal=JWT_SECRET=supersecret \
  --from-literal=DB_PASSWORD=dbpass
```
Then reference in deployment YAML. Note: K8s Secrets are base64, not encrypted at rest by default — enable etcd encryption or use external secrets operator.

3. **HashiCorp Vault:** Full secrets management with access policies, rotation, auditing.

4. **CI/CD pipeline secrets:** GitHub Actions Secrets, GitLab CI Variables — encrypted at rest, masked in logs.

**Validation on startup:**
```typescript
import { z } from 'zod';

const envSchema = z.object({
  NODE_ENV: z.enum(['development', 'production', 'test']),
  DATABASE_URL: z.string().url(),
  JWT_SECRET: z.string().min(32),
  PORT: z.string().transform(Number).default('3000'),
});

const env = envSchema.parse(process.env);
export { env };
```

> [!important]
> Validate all env vars at startup with a schema. This causes the app to fail fast with a clear error rather than crashing halfway through a request because a variable was undefined.

---

## Linting and Formatting
🟢 Easy

**The question:** What are ESLint and Prettier, and how do you configure them together?

**ESLint** — Static analysis tool that finds and fixes code problems. Checks for:
- Code quality issues (unused variables, unreachable code)
- Potential bugs (no-floating-promises, no-unsafe-any)
- Enforcing best practices and patterns

**Prettier** — Opinionated code formatter. Enforces consistent style (indentation, quotes, semicolons, line length). Has minimal configuration by design.

**The split:** ESLint = code quality. Prettier = formatting. They complement each other but shouldn't overlap — use `eslint-config-prettier` to disable ESLint rules that conflict with Prettier.

**Config:**
```javascript
// eslint.config.js (ESLint v9 flat config)
import eslint from '@eslint/js';
import tseslint from 'typescript-eslint';
import prettierConfig from 'eslint-config-prettier';

export default tseslint.config(
  eslint.configs.recommended,
  ...tseslint.configs.strictTypeChecked,
  prettierConfig, // Must be last — disables formatting rules
  {
    rules: {
      '@typescript-eslint/no-unused-vars': ['error', { argsIgnorePattern: '^_' }],
      '@typescript-eslint/no-floating-promises': 'error',
      'no-console': ['warn', { allow: ['warn', 'error'] }],
    },
  }
);
```

```json
// .prettierrc
{
  "semi": true,
  "singleQuote": true,
  "trailingComma": "all",
  "printWidth": 100,
  "tabWidth": 2
}
```

**Integration:**
```json
// package.json scripts
{
  "scripts": {
    "lint": "eslint src",
    "lint:fix": "eslint src --fix",
    "format": "prettier --write src",
    "format:check": "prettier --check src"
  }
}
```

Run in CI + on pre-commit hooks (lint-staged) for maximum coverage.

---

## Code Review Best Practices
🟡 Medium

**The question:** What makes a good code review?

**As a reviewer:**
- Review the **intent** (does the code do what it should?) before the implementation
- Ask questions rather than demand changes: "What do you think about...?" vs "You must do X"
- Distinguish blocking issues from suggestions — label them: `[blocking]`, `[nit]`, `[suggestion]`
- Praise good work — code review shouldn't only be criticism
- Focus on: correctness, maintainability, security, performance, tests
- Keep reviews focused on the code, not the author
- Aim to review within 24 hours — slow reviews block the team

**As an author:**
- Keep PRs small (< 400 lines changed ideally) — large PRs get rubber-stamped
- Write a clear PR description: what changed, why, how to test
- Link to the relevant issue/ticket
- Self-review before requesting review — read your own diff
- Respond to every comment (even if "done", "agreed", or "won't fix + reason")
- Don't take feedback personally

**PR size:**
```
< 100 lines: thorough review in 10 minutes
100-400 lines: 20-30 minutes, still manageable
> 400 lines: reviewers start skimming, bugs get missed
> 800 lines: effectively unreviable — split it up
```

**Automated review helpers:**
- Linting and formatting (ESLint, Prettier) — automated style discussion prevention
- PR templates — ensure authors fill in context
- CODEOWNERS — auto-assign reviewers based on file paths

> [!tip]
> The best answer to "how do you do code reviews?" shows both sides: how you give reviews (constructive, specific, timely) and how you handle receiving reviews (not defensive, ask questions when unclear).

---

## Semantic Versioning
🟢 Easy

**The question:** What is semantic versioning?

**SemVer** format: `MAJOR.MINOR.PATCH` (e.g., `2.3.1`)

- **MAJOR** — Incompatible API changes (breaking changes). Users need to update code.
- **MINOR** — New backward-compatible functionality. Users can upgrade safely.
- **PATCH** — Backward-compatible bug fixes. Always safe to upgrade.

**Pre-release and build metadata:**
```
1.0.0-alpha.1   # alpha release
1.0.0-beta.2    # beta release
1.0.0-rc.1      # release candidate
1.0.0+build.123 # build metadata (ignored in version comparison)
```

**In npm (package.json ranges):**
```json
{
  "express": "^4.18.0",   // ^ = compatible with: >=4.18.0 <5.0.0 (same MAJOR)
  "lodash": "~4.17.21",   // ~ = approximately: >=4.17.21 <4.18.0 (same MINOR)
  "exact": "1.2.3",        // exact version only
  "any": "*"               // any version (dangerous in production)
}
```

**Automated SemVer with Conventional Commits:**
Tools like `semantic-release` parse commit messages and automatically:
- Determine the next version (feat → minor bump, fix → patch bump, BREAKING CHANGE → major bump)
- Create git tags
- Generate changelogs
- Publish to npm

> [!important]
> Key interview point: a `^` range in `package.json` won't automatically bump the MAJOR version, which is the safety guarantee of SemVer. Libraries should be careful about what constitutes a breaking change — even non-obvious things like changing default behavior can be breaking.

---

## Blue-Green and Canary Deployments
🔴 High priority

**The question:** What are blue-green deployments and canary releases?

Both are **zero-downtime deployment** strategies that reduce risk when releasing new versions.

### Blue-Green Deployment
Maintain two identical production environments: **Blue** (current) and **Green** (new version).

```
Users → Load Balancer → [Blue: v1.0]  (traffic = 100%)
                        [Green: v1.1] (traffic = 0%, warming up)

After testing Green:
Users → Load Balancer → [Blue: v1.0]  (traffic = 0%, on standby)
                        [Green: v1.1] (traffic = 100%)

If Green fails: flip back to Blue instantly
```

**Benefits:**
- Near-instant rollback (just flip the switch)
- New version tested in prod-like environment before receiving traffic
- Zero downtime

**Costs:**
- Requires double the infrastructure (briefly)
- Database migrations must be backward-compatible (both versions running simultaneously)

### Canary Release
Gradually roll out the new version to a small subset of users, then increase the percentage as confidence grows.

```
v1.0 → 100% of traffic
v1.1 → 5% of traffic (canary)
      ↓ (monitor metrics: error rates, latency)
v1.1 → 25% of traffic
      ↓ (monitor)
v1.1 → 100% of traffic
v1.0 → retired
```

**Benefits:**
- Real user traffic tests the new version with limited blast radius
- Can target specific user segments (e.g., internal users, specific region)
- Gradual confidence building

**Implementation:** Nginx/Envoy traffic splitting, Kubernetes with Argo Rollouts or Flagger, AWS CodeDeploy canary.

**When to use which:**
- Blue-green: When you want clean, instant switchover with easy rollback
- Canary: When you want to gradually validate with real traffic and can't afford duplicating full environment

> [!tip]
> Both strategies require **feature flags** for truly safe deployments when database migrations are involved. Never deploy a migration that breaks the old version before the new version has rolled out.

---

## Monitoring and Alerting Basics
🔴 High priority

**The question:** What should you monitor in a backend service? What are the key observability pillars?

**The Three Pillars of Observability:**

**1. Metrics** — Numerical measurements over time. Use for: dashboards, alerting, capacity planning.
- **RED method** (for services): Rate (requests/sec), Errors (error rate), Duration (latency)
- **USE method** (for resources): Utilization, Saturation, Errors
- Tools: Prometheus (scrapes metrics), Grafana (dashboards), Datadog, CloudWatch

**2. Logs** — Immutable, timestamped records of discrete events. Use for: debugging, audit trails.
- Use structured logging (JSON, not plain text): `logger.info({ userId, orderId }, 'Order created')`
- Include correlation IDs (trace IDs) so you can follow a request across services
- Log levels: DEBUG, INFO, WARN, ERROR — don't log DEBUG in production
- Tools: ELK Stack (Elasticsearch + Logstash + Kibana), Loki + Grafana, Datadog Logs

**3. Traces** — Distributed tracing tracks a request as it flows across multiple services. Use for: performance bottleneck identification, understanding service dependencies.
- Each request gets a `traceId`. Each operation gets a `spanId`.
- Tools: Jaeger, Zipkin, OpenTelemetry (vendor-neutral SDK), Datadog APM

**Key metrics to alert on:**
```
Error rate:       > 1% of requests → WARNING, > 5% → CRITICAL
P99 latency:      > 500ms → WARNING, > 2000ms → CRITICAL
CPU utilization:  > 70% → WARNING, > 90% → CRITICAL
Memory:           > 80% → WARNING, > 95% → CRITICAL
DB connections:   > 80% pool utilization
Queue depth:      > X messages (tune per workload)
```

**SLI / SLO / SLA:**
- **SLI** (Service Level Indicator) — A measurable metric: availability, latency, error rate
- **SLO** (Service Level Objective) — A target for an SLI: "99.9% of requests succeed in < 200ms"
- **SLA** (Service Level Agreement) — A contractual commitment with penalties if SLOs are breached

**Health check endpoints:**
```typescript
// Liveness probe: is the process running?
app.get('/health/live', (req, res) => res.json({ status: 'ok' }));

// Readiness probe: is the service ready to receive traffic?
app.get('/health/ready', async (req, res) => {
  const dbOk = await checkDatabaseConnection();
  const redisOk = await checkRedisConnection();
  const status = dbOk && redisOk ? 200 : 503;
  res.status(status).json({ db: dbOk, redis: redisOk });
});
```

> [!important]
> Kubernetes uses liveness and readiness probes. Liveness: restart container if it fails. Readiness: remove from load balancer rotation if it fails. They serve different purposes and should be separate endpoints.
