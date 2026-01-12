## Lab 3: Repository Management and Templates (45 minutes)

### Objective
Master repository template creation, configure repository settings and features, manage collaborators and teams effectively, implement archiving and deletion policies, and configure default community health files.

### Official Documentation
- **Creating Template Repositories:** https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-template-repository
- **Repository Settings:** https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features
- **Managing Access:** https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/managing-repository-settings/managing-teams-and-people-with-access-to-your-repository
- **Archiving Repositories:** https://docs.github.com/en/repositories/archiving-a-github-repository/archiving-repositories
- **Default Community Health Files:** https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file

### Prerequisites
- Organization owner or admin permissions
- Understanding of repository best practices
- Knowledge of development workflows
- Access to create repositories

### Part 1: Creating Repository Templates (15 minutes)

**Step 1.1:** Create Base Template Repository
1. Navigate to: `https://github.com/organizations/[YOUR-ORG]/repositories/new`
2. **Repository name:** `template-service-api`
3. **Description:** `Template for microservice API projects`
4. **Visibility:** Internal (visible to org members only)
5. **Initialize with:**
   - **README.md**
   - **.gitignore:** Node (or your tech stack)
   - **License:** MIT (or your org standard)
6. Click **"Create repository"**

**Step 1.2:** Add Template Structure
```bash
# Clone the repository
git clone https://github.com/[YOUR-ORG]/template-service-api.git
cd template-service-api

# Create standard directory structure
mkdir -p src/{controllers,models,services,middleware,utils}
mkdir -p tests/{unit,integration,e2e}
mkdir -p config
mkdir -p docs
mkdir -p .github/{workflows,ISSUE_TEMPLATE,PULL_REQUEST_TEMPLATE}

# Create standard files
touch src/index.js
touch config/default.json
touch config/production.json
touch .env.example
touch .dockerignore
touch Dockerfile
touch docker-compose.yml
```

**Step 1.3:** Add Template Configuration Files

Create `package.json`:
```json
{
  "name": "template-service-api",
  "version": "1.0.0",
  "description": "Microservice API Template",
  "main": "src/index.js",
  "scripts": {
    "start": "node src/index.js",
    "dev": "nodemon src/index.js",
    "test": "jest",
    "test:coverage": "jest --coverage",
    "lint": "eslint src/",
    "lint:fix": "eslint src/ --fix"
  },
  "dependencies": {
    "express": "^4.18.0"
  },
  "devDependencies": {
    "jest": "^29.0.0",
    "eslint": "^8.0.0",
    "nodemon": "^2.0.0"
  }
}
```

Create `.github/workflows/ci.yml`:
```yaml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npm test
      - run: npm run lint
```

Create `README.md`:
```markdown
# Service Name

## Description
Brief description of this service

## Prerequisites
- Node.js 20+
- Docker
- PostgreSQL 14+

## Getting Started

### Installation
\`\`\`bash
npm install
cp .env.example .env
# Edit .env with your configuration
\`\`\`

### Running Locally
\`\`\`bash
npm run dev
\`\`\`

### Running Tests
\`\`\`bash
npm test
\`\`\`

## API Documentation
See [docs/API.md](docs/API.md)

## Contributing
See [CONTRIBUTING.md](CONTRIBUTING.md)

## License
MIT
```

**Step 1.4:** Configure as Template Repository
1. Navigate to repository settings
2. Scroll to **"Template repository"**
3. Check **"Template repository"**
4. Click **"Save"**

**Step 1.5:** Create Additional Templates

Create specialized templates:
- `template-frontend-react` - React/TypeScript frontend
- `template-python-api` - Python FastAPI service
- `template-infrastructure` - Terraform infrastructure
- `template-library` - Shared library/package

**Step 1.6:** Test Template Usage
1. Go to template repository
2. Click **"Use this template"**
3. **Repository name:** `test-service-api`
4. **Visibility:** Private
5. Click **"Create repository from template"**
6. Verify all files copied correctly
7. Verify GitHub Actions workflows present

---

### Part 2: Configure Repository Settings (10 minutes)

**Step 2.1:** General Settings
1. Navigate to: `https://github.com/[YOUR-ORG]/[REPO]/settings`
2. **Repository name:** Keep descriptive and consistent
3. **Description:** Required for all repos
4. **Website:** Link to deployed application (if applicable)
5. **Topics:** Add relevant tags for discoverability
   - `microservice`, `api`, `nodejs`, `production`

**Step 2.2:** Features Configuration
1. **Wikis:** Disable (use docs/ folder instead)
2. **Issues:** Enable
3. **Sponsorships:** Disable (for internal repos)
4. **Projects:** Enable if using GitHub Projects
5. **Discussions:** Enable for community repos
6. **Pull requests:**
   - **Allow merge commits:** Disable
   - **Allow squash merging:** Enable
   - **Allow rebase merging:** Enable
   - **Automatically delete head branches:** Enable
   - **Suggest updating pull request branches:** Enable

**Step 2.3:** Pull Request Settings
1. **Default branch:** `main` (or `develop` for GitFlow)
2. **Branch protection:** Link to Lab 3
3. **Code review assignment:**
   - **Enable auto assignment:** Yes
   - **How many reviewers:** 2
   - **Assignment strategy:** Round robin

**Step 2.4:** Merge Options
1. Configure merge commit message:
   - **Title:** `Pull request title`
   - **Description:** `Pull request description`
2. **Allow auto-merge:** Enable
3. **Automatically delete head branches after merge:** Enable

**Step 2.5:** Configure CODEOWNERS
Create `.github/CODEOWNERS`:
```
# Default owners for everything
* @[YOUR-ORG]/platform-team

# Backend code
/src/backend/** @[YOUR-ORG]/backend-team

# Frontend code
/src/frontend/** @[YOUR-ORG]/frontend-team

# Infrastructure
/terraform/** @[YOUR-ORG]/platform-team
/k8s/** @[YOUR-ORG]/platform-team

# CI/CD
/.github/workflows/** @[YOUR-ORG]/platform-team @[YOUR-ORG]/security-team

# Security-sensitive
/config/** @[YOUR-ORG]/security-team
```

---

### Part 3: Manage Collaborators and Teams (10 minutes)

**Step 3.1:** Add Team Access
1. Navigate to: `https://github.com/[YOUR-ORG]/[REPO]/settings/access`
2. Click **"Add teams"**
3. Configure team access:
   ```
   backend-team: Write
   frontend-team: Write
   platform-team: Maintain
   security-team: Read (Security Auditor custom role)
   managers: Read
   ```
4. Click **"Add teams"**

**Step 3.2:** Add Outside Collaborators
1. Click **"Add people"**
2. Search for external contributor: `contractor-john`
3. **Role:** Write
4. **Expiration:** Set to `90 days` (contract period)
5. Click **"Add person"**

**Step 3.3:** Review Current Access
1. Navigate to **"Manage access"** tab
2. Audit current permissions:
   - Teams with access
   - Individual collaborators
   - Outside collaborators
3. Verify principle of least privilege

**Step 3.4:** Configure Deploy Keys (for CI/CD)
1. Navigate to **Settings** → **Deploy keys**
2. Click **"Add deploy key"**
3. **Title:** `CircleCI Deploy Key`
4. **Key:** Paste SSH public key from CI system
5. **Allow write access:** Only if needed for deployments
6. Click **"Add key"**

>**Security Note:** Deploy keys are repository-specific and more secure than personal access tokens.

**Step 3.5:** Configure Repository Secrets
1. Navigate to **Settings** → **Secrets and variables** → **Actions**
2. Click **"New repository secret"**
3. Add secrets for CI/CD:
   ```
   AWS_ACCESS_KEY_ID: AKIA...
   AWS_SECRET_ACCESS_KEY: xxx...
   DATABASE_URL: postgresql://...
   API_KEY: xxx...
   ```
4. **Best Practice:** Use environment-specific secrets in environments instead

---

### Part 4: Archiving and Deletion Policies (5 minutes)

**Step 4.1:** Archive Inactive Repository
1. Identify repository for archiving:
   - No commits in 12+ months
   - Project completed
   - Deprecated in favor of newer solution
2. Navigate to repository settings
3. Scroll to **"Danger Zone"**
4. Click **"Archive this repository"**
5. **Warning:** Read-only after archiving
6. Type repository name to confirm
7. Click **"I understand, archive this repository"**

**Step 4.2:** Create Archival Documentation
Before archiving, create `ARCHIVAL_NOTICE.md`:
```markdown
# REPOSITORY ARCHIVED

**Archive Date:** 2026-01-12
**Reason:** Project completed, replaced by new-service-v2
**Replacement:** https://github.com/[YOUR-ORG]/new-service-v2

## Historical Context
This service was used from 2020-2025 for [purpose].

## Migration Guide
For migration to new service, see: [migration guide link]

## Data Retention
- Code: Retained indefinitely (archived)
- Documentation: Migrated to new repo
- Issues: Migrated to new repo
- Dependencies: Frozen at last commit

## Contact
Questions: @platform-team
```

**Step 4.3:** Repository Deletion Policy
```markdown
# Repository Deletion Policy

## When to Delete (vs Archive)

### DELETE if:
- Test/experimental repository with no production use
- Duplicate repository (accidental creation)
- Repository created in error
- Contains leaked secrets (after rotation)
- Legal/compliance requirement

### ARCHIVE if:
- Active production use (even if deprecated)
- Historical reference value
- Contains important documentation
- Dependencies from other projects
- Compliance/audit trail required

## Deletion Process
1. Export all issues and PRs
2. Notify stakeholders (2 weeks notice)
3. Update dependencies to remove references
4. Create backup (zip archive)
5. Store backup in secure location
6. Delete repository
7. Document deletion in changelog
```

**Step 4.4:** Delete Repository (if necessary)
1. Navigate to **Settings** → **Danger Zone**
2. Click **"Delete this repository"**
3. **CRITICAL:** This is permanent
4. Type repository name to confirm
5. Type your GitHub password
6. Click **"I understand the consequences, delete this repository"**

---

### Part 5: Default Community Health Files (5 minutes)

**Step 5.1:** Create `.github` Repository
1. Create special repository: `https://github.com/[YOUR-ORG]/.github`
2. **Description:** `Default community health files for organization`
3. **Visibility:** Internal
4. Files in this repo apply to all org repositories without these files

**Step 5.2:** Add Default Community Files

Create `CODE_OF_CONDUCT.md`:
```markdown
# Code of Conduct

## Our Pledge
We pledge to make participation in our community a harassment-free experience for everyone.

## Our Standards
- Be respectful and inclusive
- Accept constructive criticism
- Focus on what is best for the community
- Show empathy towards others

## Enforcement
Violations can be reported to: conduct@yourcompany.com
```

Create `CONTRIBUTING.md`:
```markdown
# Contributing

## Getting Started
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## Pull Request Process
1. Update README if needed
2. Add tests for new features
3. Ensure CI passes
4. Request review from 2 team members
5. Address feedback

## Coding Standards
- Follow ESLint configuration
- Write unit tests (coverage > 80%)
- Document public APIs
- Use conventional commits
```

Create `SECURITY.md`:
```markdown
# Security Policy

## Reporting Security Vulnerabilities

**DO NOT** open public issues for security vulnerabilities.

Report to: security@yourcompany.com
PGP Key: [link to public key]

## Response Time
- Acknowledgment: 24 hours
- Initial assessment: 72 hours
- Fix timeline: Based on severity

## Disclosure Policy
We follow coordinated disclosure.
```

Create `SUPPORT.md`:
```markdown
# Support

## Getting Help

### Internal Support
- Slack: #engineering-help
- Email: engineering@yourcompany.com
- Office Hours: Tuesdays 2-3 PM

### Documentation
- Internal Wiki: https://wiki.yourcompany.com
- API Docs: https://api-docs.yourcompany.com

### Bug Reports
Use GitHub Issues with template
```

Create `ISSUE_TEMPLATE/bug_report.md`:
```markdown
---
name: Bug Report
about: Report a bug
labels: bug
---

## Description
Brief description of the bug

## Steps to Reproduce
1. Step one
2. Step two
3. See error

## Expected Behavior
What should happen

## Actual Behavior
What actually happens

## Environment
- OS:
- Browser:
- Version:
```

Create `PULL_REQUEST_TEMPLATE.md`:
```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Checklist
- [ ] Tests added/updated
- [ ] Documentation updated
- [ ] CI passing
- [ ] Reviewed by team

## Related Issues
Closes #
```

---

### Lab 3 Validation Checklist

**Repository Templates:**
- [ ] At least 2 template repositories created
- [ ] Template structure includes all standard files
- [ ] Templates include CI/CD workflows
- [ ] Templates configured as template repositories
- [ ] Template usage tested successfully

**Repository Settings:**
- [ ] General settings configured per standards
- [ ] Features enabled/disabled appropriately
- [ ] Pull request settings optimized
- [ ] Merge options configured
- [ ] CODEOWNERS file created and tested

**Access Management:**
- [ ] Teams added with appropriate roles
- [ ] Outside collaborators added with expiration
- [ ] Access reviewed and audited
- [ ] Deploy keys configured for CI/CD
- [ ] Repository secrets configured securely

**Archival and Deletion:**
- [ ] Archival policy documented
- [ ] At least one test repository archived
- [ ] Archival notice created
- [ ] Deletion policy created
- [ ] Deletion process documented

**Community Health Files:**
- [ ] `.github` repository created
- [ ] CODE_OF_CONDUCT.md added
- [ ] CONTRIBUTING.md added
- [ ] SECURITY.md added
- [ ] Issue and PR templates created

### Common Troubleshooting

**Issue:** Template repository not showing "Use this template" button  
**Solution:**
- Verify "Template repository" checkbox is enabled in settings
- Refresh page
- Check organization visibility settings
- Ensure you have permissions to create repos from templates

**Issue:** CODEOWNERS not requesting reviews  
**Solution:**
- Verify file is at `.github/CODEOWNERS` or root
- Check team/user references are correct (case-sensitive)
- Ensure branch protection requires review from code owners
- File must be committed to default branch

**Issue:** Community health files not appearing in repositories  
**Solution:**
- Verify `.github` repository exists and is not empty
- Check file names match exactly (case-sensitive)
- Files must be in root of `.github` repo
- Repository must not have its own version of the file
- Wait up to 1 hour for changes to propagate

---

### Best Practices

**Templates:**
1. Maintain separate templates for different tech stacks
2. Include comprehensive README with setup instructions
3. Pre-configure CI/CD workflows
4. Include license and security policies
5. Update templates quarterly

**Repository Settings:**
1. Disable unused features to reduce clutter
2. Enable branch protection on default branch
3. Require squash or rebase (no merge commits)
4. Auto-delete branches after merge
5. Use CODEOWNERS for code review distribution

**Access:**
1. Grant minimum necessary permissions
2. Use teams instead of individual access
3. Set expiration dates for contractors
4. Review access quarterly
5. Use deploy keys over personal access tokens

**Archival:**
1. Archive rather than delete (unless required)
2. Document reason for archival
3. Notify stakeholders before archiving
4. Ensure dependencies are updated
5. Create archival README

---

### Additional Resources

**Documentation:**
- Repository Best Practices: https://docs.github.com/en/repositories/creating-and-managing-repositories/best-practices-for-repositories
- Managing Templates: https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-template-repository

**Tools:**
- Repository Settings Automation: Use Terraform GitHub provider
- Bulk Operations: Use GitHub CLI (`gh repo` commands)
- Template Generators: Cookiecutter, Yeoman

---
