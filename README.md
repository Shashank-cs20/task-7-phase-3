1. Branching strategy

docs/branching.md
Strategy: GitHub Flow

main        → always deployable, protected, no direct commits
feature/*   → new features,  e.g. feature/user-auth
fix/*        → bug fixes,     e.g. fix/login-crash
chore/*      → infra/tooling, e.g. chore/docker-setup

 Rules
- Branch from main
- Open a PR to merge back to main
- Requires 1 approval + passing CI before merge
- Delete branch after merge

2. Repo structure + ownership
placemux/
  src/              → application code
  infra/            → Terraform modules + environments
  k8s/              → Kubernetes manifests
  scripts/          → build/deploy/ops scripts
  tests/            → load + integration tests
  docs/             → runbooks, ADRs, branching, contributing
  .github/          → workflows, PR template, CODEOWNERS
 .github/CODEOWNERS
/infra/     @devops-lead
/k8s/       @devops-lead
/src/       @backend-team
/docs/      @tech-lead
 .github/CODEOWNERS
/infra/     @devops-lead
/k8s/       @devops-lead
/src/       @backend-team
/docs/      @tech-lead

3. Commit/PR conventions

 .github/PULL_REQUEST_TEMPLATE.md

 Checklist
- [ ] Tests pass locally
- [ ] No secrets committed
- [ ] .gitignore updated if needed
- [ ] Docs updated if needed
- [ ] Runbook updated if needed
 Commit convention: Conventional Commits

feat:  add search endpoint
fix:   resolve token expiry bug
chore: update docker base image
docs:  add setup README
infra: add S3 bucket module

4. Protect main

 .github/workflows/ci.yml
name: CI

on:
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm install
      - run: npm run build

  test:
    runs-on: ubuntu-latest
    needs: build
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm install
      - run: npm test
 apply via GitHub API — no console clicks
gh api repos/:owner/:repo/branches/main/protection \
  --method PUT \
  --field required_status_checks='{"strict":true,"contexts":["build","test"]}' \
  --field enforce_admins=true \
  --field required_pull_request_reviews='{"required_approving_review_count":1}' \
  --field restrictions=null

verify — try pushing directly to main
git checkout main
echo "test" >> README.md
git commit -am "test direct push"
git push origin main
Expected: remote: error: GH006: Protected branch update failed

5. .gitignore

 .gitignore

secrets
.env
.env.*
*.pem
*.key
*.p12
*.pfx
secrets/

terraform
.terraform/
*.tfstate
*.tfstate.backup
*.tfvars
.terraform.lock.hcl
crash.log

node
node_modules/
dist/
build/
npm-debug.log*

python
__pycache__/
*.pyc
*.pyo
.venv/
*.egg-info/

docker
.dockerignore

k8s secrets (never commit actual values)
*-secret.yaml
*-secrets.yaml

os
.DS_Store
Thumbs.db

ide
.vscode/
.idea/
*.swp
 verify — add a fake secret and confirm it is ignored
echo "DB_PASSWORD=secret123" > .env
git status
Expected: .env does not appear as untracked.

6. Contribution workflow

 CONTRIBUTING.md

 Setup
git clone https://github.com/your-org/placemux.git
cd placemux
cp .env.example .env       # fill in local values
npm install
docker compose up -d

 Making a change
git checkout main
git pull
git checkout -b feature/your-feature

 Commit convention
feat:  new feature
fix:   bug fix
chore: tooling / infra
docs:  documentation only

 Opening a PR
git push origin feature/your-feature
 open PR on GitHub — template auto-populates
 CI runs automatically (build + test)
 request 1 review

 Merging
- CI must be green
- 1 approval required
- Squash merge
- Delete branch after merge

 What you cannot do
- Push directly to main (blocked)
- Merge without CI passing (blocked)
- Merge without approval (blocked)

Expected:

direct push to main    → blocked ✅
PR template            → auto-populated ✅
CI on PR               → build + test run ✅
merge without approval → blocked ✅
merge without CI       → blocked ✅
.env committed         → blocked by .gitignore ✅

<img width="1536" height="1024" alt="ss3007" src="https://github.com/user-attachments/assets/e25dd41e-3813-4fee-b613-ae819a23d105" />

