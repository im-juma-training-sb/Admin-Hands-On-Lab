## Lab 5: GitHub Actions Policies and Security (60 minutes)

### Objective
Configure GitHub Actions security policies, workflow permissions, runner management, and Actions usage controls.

### Official Documentation
- **GitHub Actions Security Hardening:** https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions
- **Managing GitHub Actions Settings:** https://docs.github.com/en/organizations/managing-organization-settings/disabling-or-limiting-github-actions-for-your-organization
- **Self-Hosted Runners:** https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners/about-self-hosted-runners
- **Self-Hosted Runner Security:** https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners/about-self-hosted-runners#self-hosted-runner-security
- **Encrypted Secrets:** https://docs.github.com/en/actions/security-guides/encrypted-secrets
- **OpenID Connect (OIDC):** https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/about-security-hardening-with-openid-connect
- **Using Environments:** https://docs.github.com/en/actions/deployment/targeting-different-environments/using-environments-for-deployment

### Prerequisites
- Organization owner permissions
- GitHub Actions enabled
- Understanding of CI/CD security risks
- Test repository with workflows

### Part 1: Actions General Policies (20 minutes)

**Step 1.1:** Navigate to Actions Settings
1. Go to: `https://github.com/organizations/[YOUR-ORG]/settings/actions`

**Step 1.2:** Configure Actions Permissions
1. **Policies:**
   - **Actions permissions:** Select one:
     - **Disable all Actions** (for orgs not using Actions)
     - **Allow enterprise, and select non-enterprise, actions and reusable workflows**
     - **Allow all actions and reusable workflows** (least secure)
   
   **Recommended:** Select `Allow enterprise, and select non-enterprise, actions`

2. **Allow actions created by GitHub:**
   - **Enable (allows official GitHub actions)

3. **Allow actions by Marketplace verified creators:**
   - **Enable (allows verified publishers only)

4. **Allow specified actions and reusable workflows:**
   - Add allowed actions (verified creators only):
     ```
     actions/*,
     github/*,
     docker/*,
     azure/login@*,
     azure/webapps-deploy@*,
     aws-actions/*,
     google-github-actions/*,
     hashicorp/setup-terraform@*,
     hashicorp/vault-action@*,
     codecov/codecov-action@*,
     snyk/actions/*,
     aquasecurity/trivy-action@*,
     anchore/scan-action@*,
     step-security/harden-runner@*,
     ossf/scorecard-action@*
     ```
   - Format: `owner/repo@version` or `owner/*` for all repos by owner
   - Wildcards: `*` allows all versions (consider pinning to major versions: `@v4`)
   - **Important:** Only add verified creators from GitHub Marketplace

>**Reference:** Allowing Actions to Run - https://docs.github.com/en/organizations/managing-organization-settings/disabling-or-limiting-github-actions-for-your-organization#allowing-select-actions-and-reusable-workflows-to-run

**Verified Action Sources (Updated 2026):**
- `actions/*` - Official GitHub Actions (maintained by GitHub)
- `github/*` - GitHub-maintained utilities (CodeQL, dependency-review)
- `docker/*` - Official Docker actions (verified creator)
- `aws-actions/*` - AWS official actions (verified creator)
- `azure/*` - Microsoft Azure actions (verified creator)
- `google-github-actions/*` - Google Cloud actions (verified creator)
- `hashicorp/*` - HashiCorp actions (verified creator)
- `step-security/*` - StepSecurity security actions (verified creator)
- `ossf/*` - OpenSSF security tools (verified creator)

**Step 1.3:** Workflow Permissions (Default)
1. **Default workflow permissions:**
   - **Read repository contents and packages permissions** (recommended)
   - **Read and write permissions** (less secure)

2. **Allow GitHub Actions to create and approve pull requests:**
   - **Disabled** (recommended to prevent automated PR approval bypass)
   - **Enabled** (only if needed for release automation)

**Step 1.4:** Fork Pull Request Workflows
1. **Fork pull request workflows from outside collaborators:**
   - **Require approval for first-time contributors** (recommended)
   - **Require approval for all outside collaborators**
   - **Require approval for first-time contributors who recently created their account**

   **Recommendation:** `Require approval for first-time contributors who recently created their account` (prevents new malicious accounts)

2. **Workflow run approval:**
   - **Require approval for fork pull request workflows**

**Step 1.5:** Artifact and Log Retention
1. **Artifact and log retention:**
   - Default: `90 days`
   - Set to: `30 days` (recommended for cost optimization)
   - Minimum: `1 day`
   - Maximum: `400 days` (Enterprise)

**Step 1.6:** Actions Cache Storage
1. **Actions cache storage:**
   - Default: `10 GB` per repository
   - Can be increased for specific repos if needed

---

### Part 2: Self-Hosted Runners Security (20 minutes)

**Step 2.1:** Self-Hosted Runner Groups
1. Navigate to: `https://github.com/organizations/[YOUR-ORG]/settings/actions/runner-groups`
2. Click **"New runner group"**

**Step 2.2:** Create Runner Group
1. **Name:** `production-runners`
2. **Description:** `Runners for production deployments - highly secured`
3. **Repository access:**
   - **All repositories** (least secure)
   - **Selected repositories** (recommended)
   - Choose specific repos: `production-app`, `infrastructure`
4. **Workflow access:**
   - **Allow specific workflows** (most secure)
   - Add allowed workflows:
     ```
     .github/workflows/deploy-production.yml
     .github/workflows/terraform-apply.yml
     ```
5. Click **"Create group"**

**Step 2.3:** Add Self-Hosted Runner (Linux Example)
1. In runner group, click **"New self-hosted runner"**
2. **Operating system:** Select `Linux`
3. **Architecture:** Select `x64`
4. Follow commands on server:

>**Reference:** Adding Self-Hosted Runners - https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners/adding-self-hosted-runners

   ```bash
   # Create a folder
   mkdir actions-runner && cd actions-runner
   
   # Download the latest runner package (check GitHub UI for current version)
   # Version shown is example - always use version from GitHub UI
   curl -o actions-runner-linux-x64-2.314.1.tar.gz -L \
     https://github.com/actions/runner/releases/download/v2.314.1/actions-runner-linux-x64-2.314.1.tar.gz
   
   # Extract the installer
   tar xzf ./actions-runner-linux-x64-2.314.1.tar.gz
   
   # Configure the runner
   ./config.sh --url https://github.com/[YOUR-ORG] \
     --token [TOKEN-FROM-UI] \
     --runnergroup production-runners \
     --name prod-runner-1 \
     --labels production,linux,x64
   
   # Install as service (recommended for production)
   sudo ./svc.sh install
   sudo ./svc.sh start
   
   # Verify service status
   sudo ./svc.sh status
   ```

>**Important:** Always download the runner version shown in the GitHub UI, as versions update frequently.

5. Verify runner appears in UI with status: **Idle**

**Step 2.4:** Secure Runner Environment

>**Security References:**
> - Self-Hosted Runner Security: https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners/about-self-hosted-runners#self-hosted-runner-security
> - Hardening Security: https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions#hardening-for-self-hosted-runners

1. **Harden the runner server:**
   - Run on isolated network/VPC
   - Restrict inbound traffic (SSH only from bastion)
   - No outbound internet except GitHub API (443)
   - Regularly patch OS and runner software
   - Implement disk encryption
   - Enable audit logging

>**Critical:** Never use self-hosted runners with public repositories. Public repos can run arbitrary code on your runners.

2. **Set runner labels:**
   - Use labels for workflow targeting:
     ```yaml
     runs-on: [self-hosted, production, linux]
     ```

3. **Runner security checklist:**
   - [ ] Dedicated service account (not root)
   - [ ] Minimal permissions (no sudo unless required)
   - [ ] Network segmentation
   - [ ] Secrets stored in runner environment (not workflow files)
   - [ ] Regular rotation of runner registration tokens
   - [ ] Monitoring and alerting enabled

**Step 2.5:** Configure Runner Policies
1. **Runner idle timeout:**
   - Navigate to runner group settings
   - Set timeout: `30 minutes` (auto-remove idle runners)

2. **Runner access:**
   - Review which repos can use this runner group
   - Restrict to production-only repositories

---

### Part 3: Actions Secrets Management (15 minutes)

**Step 3.1:** Organization Secrets
1. Navigate to: `https://github.com/organizations/[YOUR-ORG]/settings/secrets/actions`
2. Click **"New organization secret"**

**Step 3.2:** Create Production Secrets
1. **Example: AWS Credentials**
   - **Name:** `AWS_ACCESS_KEY_ID_PROD`
   - **Secret:** `AKIA...` (actual AWS key)
   - **Repository access:**
     - **All repositories** (not recommended)
     - **Private repositories** (better)
     - **Selected repositories** (best - choose production repos only)
   - Click **"Add secret"**

2. **Example: Docker Registry Token**
   - **Name:** `DOCKER_HUB_TOKEN`
   - **Secret:** `dckr_pat_...`
   - **Repository access:** Selected repositories
   - Click **"Add secret"**

3. **Example: API Keys**
   - **Name:** `DATADOG_API_KEY`
   - **Secret:** `xxx...`
   - **Repository access:** Selected repositories

**Step 3.3:** Environment Secrets (Repository-Level)

>**Reference:** Using Environments for Deployment - https://docs.github.com/en/actions/deployment/targeting-different-environments/using-environments-for-deployment

1. Navigate to a repository: `https://github.com/[YOUR-ORG]/[REPO]/settings/environments`
2. Click **"New environment"**
3. **Name:** `production`
4. **Deployment protection rules:**
   - **Required reviewers:** Add 2 reviewers
   - **Wait timer:** `5 minutes` (cooling-off period)
   - **Deployment branches:** `main` only
   - **Custom deployment protection rules** (Enterprise only - e.g., ServiceNow approval)
5. Click **"Configure environment"**
6. Add **Environment secrets:**
   - **Name:** `DATABASE_URL`
   - **Value:** `postgresql://...`
   - Click **"Add secret"**

**Step 3.4:** Use Secrets in Workflows Securely
Create example workflow: `.github/workflows/deploy.yml`

>**Reference:** Encrypted Secrets - https://docs.github.com/en/actions/security-guides/encrypted-secrets

```yaml
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production  # Requires approval
    
    permissions:
      contents: read
      id-token: write  # Required for OIDC
    
    steps:
      # **Verified action pinned to SHA (checkout v4.1.1 - verify current version)
      - name: Checkout code
        uses: actions/checkout@b4ffde65f46336ab88eb53be808477a3936bae11  # v4.1.1
      
      # **Verified action from AWS (v4.0.2 - verify current version)
      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@e3dd6a429d7300a6a4c196c26e071d42e0343502  # v4.0.2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID_PROD }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY_PROD }}
          aws-region: us-east-1
      
      - name: Deploy to ECS
        run: |
          # Secrets are masked in logs automatically
          echo "Deploying with credentials..."
          # Never echo secrets directly:
          # echo ${{ secrets.AWS_ACCESS_KEY_ID_PROD }}  # DON'T DO THIS
          
          aws ecs update-service \
            --cluster production \
            --service web-app \
            --force-new-deployment
```

>**Security Note:** Always pin actions to full commit SHA (not tags) for maximum security. Verify actions are from trusted sources.

**Step 3.5:** Secret Scanning in Workflows
1. **Automatic secret masking:**
   - GitHub automatically masks secrets in logs
   - Example log output: `***` instead of actual secret

2. **Prevent secret exposure:**
   - Never echo secrets
   - Never write secrets to files committed to repo
   - Use environment variables, not hardcoded values
   - Rotate secrets regularly (every 90 days)

**Step 3.6:** OIDC for Secrets-less Authentication (Advanced)

>**Reference:** Security Hardening with OIDC - https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/about-security-hardening-with-openid-connect

1. Configure OIDC for AWS (example):
   ```yaml
   - name: Configure AWS Credentials (OIDC)
     # **Verified action from AWS pinned to SHA (v4.0.2 - verify current)
     uses: aws-actions/configure-aws-credentials@e3dd6a429d7300a6a4c196c26e071d42e0343502  # v4.0.2
     with:
       role-to-assume: arn:aws:iam::123456789012:role/GitHubActionsRole
       aws-region: us-east-1
   ```
   - No secrets stored in GitHub
   - AWS trusts GitHub OIDC token
   - More secure than static credentials
   - Token is short-lived and bound to specific workflow

**OIDC Provider Setup References:**
- **AWS:** https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services
- **Azure:** https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-azure
- **Google Cloud:** https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-google-cloud-platform
- **HashiCorp Vault:** https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-hashicorp-vault

>**Best Practice:** OIDC is now the recommended approach for cloud authentication. It eliminates the need to store long-lived credentials.

---

### Part 4: Workflow Security Best Practices (5 minutes)

**Step 4.1:** Secure Workflow Checklist

Create organization security checklist: `.github/WORKFLOW_SECURITY.md`

```markdown
# GitHub Actions Workflow Security Checklist

Reference:Official Reference:** https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions

## Required for All Workflows

- [ ] **Use only verified actions:**
  - Check for **Verified badge in GitHub Marketplace
  - Prefer actions from `actions/*`, `github/*`, or verified creators
  - Review action source code before first use

- [ ] **Pin actions to full commit SHA** (not tag or branch):
  ```yaml
  # **Bad: uses: actions/checkout@v4
  # **Bad: uses: actions/checkout@main
  # **Good:
  uses: actions/checkout@b4ffde65f46336ab88eb53be808477a3936bae11  # v4.1.1
  ```
  
  **How to find commit SHA:**
  1. Go to action repo releases page
  2. Click on tag (e.g., v4.1.1)
  3. Copy full commit SHA from URL or commit link
  4. Add comment with version for readability

- [ ] **Minimize workflow permissions:**
  ```yaml
  permissions:
    contents: read  # Only read access by default
    pull-requests: write  # Explicit write where needed
  ```

- [ ] **Use environment protection rules for production:**
  ```yaml
  jobs:
    deploy:
      environment: production  # Requires manual approval
  ```

- [ ] **Never log secrets:**
  ```yaml
  # Bad: run: echo ${{ secrets.API_KEY }}
  # Good: run: echo "Deploying with credentials..."
  ```

- [ ] **Validate external inputs:**
  ```yaml
  - name: Validate PR title
    run: |
      if [[ ! "${{ github.event.pull_request.title }}" =~ ^(feat|fix|docs): ]]; then
        echo "Invalid PR title format"
        exit 1
      fi
  ```

- [ ] **Use CodeQL or third-party security scanning:**
  ```yaml
  # **Official GitHub CodeQL action (verified) pinned to SHA
  - name: Initialize CodeQL
    uses: github/codeql-action/init@cdcdbb579706841c47f7063dda365e292e5cad7a  # v2.13.4
    with:
      languages: javascript, python
  
  - name: Perform CodeQL Analysis
    uses: github/codeql-action/analyze@cdcdbb579706841c47f7063dda365e292e5cad7a  # v2.13.4
  ```
  
  Reference:Reference:** Code Scanning with CodeQL - https://docs.github.com/en/code-security/code-scanning/automatically-scanning-your-code-for-vulnerabilities-and-errors/about-code-scanning-with-codeql

## Production Deployment Workflows

- [ ] **Require manual approval** (use environments)
- [ ] **Deploy only from protected branches** (main, release/*)
- [ ] **Use self-hosted runners in secure VPC**
- [ ] **Implement rollback mechanism**
- [ ] **Send deployment notifications** (Slack, email)
- [ ] **Tag releases** after successful deployment

## Third-Party Actions

- [ ] **Only use verified actions** (check marketplace badge)
- [ ] **Review action source code** before first use
- [ ] **Pin to commit SHA** (not tag or branch)
- [ ] **Monitor for vulnerabilities** (Dependabot for actions)

## Secrets Management

- [ ] **Use organization or environment secrets** (not repository secrets for sensitive data)
- [ ] **Scope secrets to specific repositories** (not "all repositories")
- [ ] **Rotate secrets every 90 days**
- [ ] **Use OIDC where possible** (AWS, Azure, GCP support it)
- [ ] **Never commit secrets to repository**

## Self-Hosted Runners

- [ ] **Isolate runners in secure network**
- [ ] **Use ephemeral runners** (auto-scale, auto-destroy)
- [ ] **Restrict runner group access** (specific repos only)
- [ ] **Harden runner OS** (minimal packages, patched, monitored)
- [ ] **Never use self-hosted runners for public repositories**
```

**Step 4.2:** Workflow Review Process
1. Require code review for all workflow changes
2. Add CODEOWNERS for `.github/workflows/`:
   ```
   # .github/CODEOWNERS
   .github/workflows/* @[YOUR-ORG]/security-team @[YOUR-ORG]/platform-team
   ```

3. Enable branch protection for workflow files:
   - Rulesets targeting `.github/workflows/*`
   - Require 2 approvals from security/platform teams

---

### Lab 5 Validation Checklist

**Actions Policies:**
- [ ] Actions permissions restricted to approved actions
- [ ] Verified creators allowed
- [ ] Specific allowed actions list configured
- [ ] Default workflow permissions set to read-only
- [ ] Fork PR workflows require approval
- [ ] Artifact retention optimized (30 days)

**Self-Hosted Runners:**
- [ ] Runner group created with restricted access
- [ ] Self-hosted runner registered and running
- [ ] Runner labels configured appropriately
- [ ] Runner security hardening implemented
- [ ] Runner network isolation verified
- [ ] Workflow access restricted to specific workflows

**Secrets Management:**
- [ ] Organization secrets created with scoped access
- [ ] Production environment created with protection rules
- [ ] Environment secrets configured
- [ ] Required reviewers configured for production
- [ ] Wait timer set for production deployments
- [ ] OIDC configured for cloud providers (advanced)

**Workflow Security:**
- [ ] Workflow security checklist created
- [ ] Actions pinned to commit SHA
- [ ] Workflow permissions minimized
- [ ] CODEOWNERS configured for workflows
- [ ] Workflow review process documented
- [ ] CodeQL or security scanning enabled

### Common Troubleshooting

**Issue:** Actions not running (permission denied)  
**Solution:**
- Check Actions permissions in org settings
- Verify action is in allowed list
- Check workflow file syntax
- Review repository Actions settings

**Issue:** Self-hosted runner offline  
**Solution:**
- Check runner service status: `sudo ./svc.sh status`
- Verify network connectivity to GitHub (port 443)
- Check runner logs: `tail -f _diag/Runner_*.log`
- Restart service: `sudo ./svc.sh restart`

**Issue:** Secrets not available in workflow  
**Solution:**
- Verify secret name matches exactly (case-sensitive)
- Check secret is scoped to repository/environment
- Ensure workflow has correct environment specified
- Review repository/environment access permissions

**Issue:** Workflow requires approval but none prompted  
**Solution:**
- Check environment protection rules are enabled
- Verify required reviewers are configured
- Ensure workflow specifies `environment: production`
- Check user has permissions to approve deployments

---

