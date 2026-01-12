# GitHub Administration - Hands-On Labs

**Training Duration:** 4-5 hours  
**Target Audience:** GitHub Organization Administrators  
**Prerequisites:** GitHub Enterprise Cloud access, Admin permissions, Okta admin access

---

## Lab Overview

This hands-on training covers essential GitHub Enterprise administration tasks:

1. **Lab 1:** Okta SCIM Provisioning (45 minutes)
2. **Lab 2:** GitHub App Installation and Configuration (45 minutes)
3. **Lab 3:** Branch Protection and Push Protection Rules (60 minutes)
4. **Lab 4:** Organization Policies and Security Settings (45 minutes)
5. **Lab 5:** GitHub Actions Policies and Security (60 minutes)

---

## Lab 1: Okta SCIM Provisioning (45 minutes)

### Objective
Configure SCIM (System for Cross-domain Identity Management) provisioning between Okta and GitHub Enterprise Cloud to automate user and team management.

### Official Documentation
- **GitHub SCIM Provisioning:** https://docs.github.com/en/enterprise-cloud@latest/admin/identity-and-access-management/using-saml-for-enterprise-iam/configuring-user-provisioning-with-scim-for-your-enterprise
- **Okta GitHub Integration:** https://help.okta.com/en-us/content/topics/apps/apps_app_integration_wizard_scim.htm
- **SCIM Protocol Standard:** https://scim.cloud/

### Prerequisites
- GitHub Enterprise Cloud organization with SAML SSO enabled
- Okta administrator access
- Organization owner permissions in GitHub

### Part 1: Generate GitHub Personal Access Token for SCIM (10 minutes)

>**Latest Documentation:** As of 2025, GitHub supports both classic PATs and fine-grained tokens for SCIM. For enhanced security, fine-grained tokens are recommended.

**Step 1.1:** Navigate to GitHub SCIM Configuration
1. Log into GitHub.com
2. Navigate to your organization: `https://github.com/organizations/[YOUR-ORG]/settings/profile`
3. In the left sidebar, click **"Organization security"**
4. Scroll to **"SCIM personal access token"** section

**Step 1.2:** Create SCIM Token
1. Click **"Create a SCIM token"**
2. Add a note: `Okta SCIM Provisioning - [Date]`
3. Click **"Generate token"**
4. **CRITICAL:** Copy the token immediately (format: `ghp_xxxxxxxxxxxx`)
5. Store securely (1Password, HashiCorp Vault, Azure Key Vault, or AWS Secrets Manager)

>**Security Note:** This token will not be shown again. It has organization admin permissions for user/team management. Treat it like a password.

**Step 1.3:** Document Token Details
Record in your admin documentation:
- Token creation date
- Token purpose
- Token owner/creator
- Rotation schedule (recommended: every 90 days)

---

### Part 2: Configure GitHub App in Okta (20 minutes)

**Step 2.1:** Add GitHub Enterprise Cloud Application
1. Log into Okta Admin Console
2. Navigate to **Applications** → **Applications**
3. Click **"Browse App Catalog"**
4. Search for **"GitHub Enterprise Cloud - Organization"**
5. Click **"Add Integration"**

**Step 2.2:** Configure General Settings
1. **Application label:** `GitHub Enterprise - [YOUR-ORG-NAME]`
2. Click **"Next"**

**Step 2.3:** Configure Sign-On Settings
1. **GitHub Organization:** Enter your GitHub org name (e.g., `acme-corp`)
2. **Application username format:** Select `Okta username`
3. **Update application username on:** Select `Create and update`
4. Click **"Done"**

**Step 2.4:** Enable SCIM Provisioning
1. In the GitHub app, navigate to the **"Provisioning"** tab
2. Click **"Configure API Integration"**
3. Check **"Enable API integration"**
4. **Base URL:** `https://api.github.com/scim/v2/organizations/[YOUR-ORG-NAME]`
   - Replace `[YOUR-ORG-NAME]` with your actual GitHub organization name
5. **API Token:** Paste the SCIM token from Step 1.2
6. Click **"Test API Credentials"**
   - Should show: **"Verification successful"
7. Click **"Save"**

**Step 2.5:** Configure Provisioning Settings
1. Navigate to **Provisioning** → **To App**
2. Click **"Edit"** for provisioning settings
3. Enable the following:
   - **Create Users:** Automatically provision users to GitHub
   - **Update User Attributes:** Sync attribute changes
   - **Deactivate Users:** Remove GitHub access when deactivated in Okta
4. Click **"Save"**

**Step 2.6:** Attribute Mapping (Advanced)
1. Navigate to **Provisioning** → **To App** → **Attribute Mappings**
2. Verify default mappings:
   ```
   Okta Attribute          → GitHub Attribute
   ------------------------------------------------
   user.userName           → userName
   user.email              → emails[0].value
   user.firstName          → name.givenName
   user.lastName           → name.familyName
   user.displayName        → displayName
   ```
3. Click **"Save Mappings"**

---

### Part 3: Assign Users and Test Provisioning (15 minutes)

**Step 3.1:** Assign Test User
1. In Okta GitHub app, navigate to **"Assignments"** tab
2. Click **"Assign"** → **"Assign to People"**
3. Find a test user (ideally yourself or a designated test account)
4. Click **"Assign"**
5. Review user attributes, click **"Save and Go Back"**
6. Click **"Done"**

**Step 3.2:** Monitor Provisioning
1. Navigate to **Dashboard** → **Tasks**
2. Watch for provisioning tasks:
   - "Create user in GitHub Enterprise Cloud"
   - Should complete within 1-2 minutes
3. Check for errors (if any, click task for details)

**Step 3.3:** Verify in GitHub
1. Go to GitHub organization: `https://github.com/orgs/[YOUR-ORG]/people`
2. Search for the test user
3. Verify:
   - **User appears in organization
   - **Name and email match Okta
   - **Role is "Member" (default)

**Step 3.4:** Test Deprovisioning (Optional)
1. In Okta, unassign the test user from GitHub app
2. Wait 1-2 minutes
3. Verify user is removed from GitHub organization
4. Re-assign user to test reprovisioning

---

### Part 4: Team Synchronization (Advanced - 10 minutes)

**Step 4.1:** Create Okta Group
1. In Okta, navigate to **Directory** → **Groups**
2. Click **"Add Group"**
3. **Name:** `github-platform-team`
4. **Description:** `Platform Engineering Team - Auto-synced to GitHub`
5. Click **"Save"**

**Step 4.2:** Assign Group to GitHub App
1. In GitHub app, navigate to **"Assignments"** tab
2. Click **"Assign"** → **"Assign to Groups"**
3. Find `github-platform-team`
4. Click **"Assign"**
5. **Push Groups:** Select `Push groups` from dropdown
6. Click **"Save and Go Back"**
7. Click **"Done"**

**Step 4.3:** Configure Group Push
1. Navigate to **"Push Groups"** tab
2. Click **"Push Groups"** → **"Find groups by name"**
3. Search for `github-platform-team`
4. Select the group
5. **Match result & push action:** Select `Create Group`
6. Click **"Save"**

**Step 4.4:** Verify Team in GitHub
1. Go to `https://github.com/orgs/[YOUR-ORG]/teams`
2. Find team: `github-platform-team`
3. Verify:
   - **Team created
   - **Members match Okta group membership
   - **Team is marked as "Synchronized with Okta"

**Step 4.5:** Test Team Sync
1. Add a user to Okta group `github-platform-team`
2. Wait 1-2 minutes for sync
3. Verify user appears in GitHub team
4. Remove user from Okta group
5. Verify user is removed from GitHub team

---

### Lab 1 Validation Checklist

- [ ] SCIM token created and securely stored
- [ ] GitHub app added and configured in Okta
- [ ] API integration tested successfully
- [ ] User provisioning enabled (Create, Update, Deactivate)
- [ ] Test user provisioned to GitHub successfully
- [ ] User attributes synced correctly (name, email)
- [ ] Deprovisioning tested (optional)
- [ ] Team synchronization configured (advanced)
- [ ] Group push tested successfully (advanced)

### Common Troubleshooting

>**Reference:** Troubleshooting SCIM - https://docs.github.com/en/enterprise-cloud@latest/admin/identity-and-access-management/using-saml-for-enterprise-iam/troubleshooting-identity-and-access-management-for-your-enterprise#troubleshooting-user-provisioning-with-scim

**Issue:** API credential test fails  
**Solution:** 
- Verify SCIM token is correct (no extra spaces)
- Ensure token hasn't expired
- Verify organization name in Base URL is exact (case-sensitive)
- Check token creator still has org owner permissions
- Review GitHub status: https://www.githubstatus.com/

**Issue:** Users not provisioning  
**Solution:**
- Check Okta Dashboard → Tasks for error details
- Verify user has valid email in Okta
- Ensure GitHub organization seats available
- Check provisioning is enabled (To App settings)

**Issue:** Team sync not working  
**Solution:**
- Verify "Push Groups" is enabled in assignments
- Check group name doesn't conflict with existing GitHub team
- Ensure users are assigned to GitHub app individually first
- Wait up to 5 minutes for initial sync

---

## Lab 2: GitHub App Installation and Configuration (45 minutes)

### Objective
Install and configure GitHub Apps for organization automation, CI/CD integration, and security scanning.

### Official Documentation
- **About GitHub Apps:** https://docs.github.com/en/apps/creating-github-apps/about-creating-github-apps/about-creating-github-apps
- **Installing GitHub Apps:** https://docs.github.com/en/apps/using-github-apps/installing-your-own-github-app
- **GitHub App Permissions:** https://docs.github.com/en/apps/creating-github-apps/setting-up-a-github-app/choosing-permissions-for-a-github-app
- **Authenticating with GitHub Apps:** https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/about-authentication-with-a-github-app
- **GitHub Marketplace:** https://github.com/marketplace

### Prerequisites
- GitHub organization owner permissions
- Understanding of OAuth vs GitHub Apps
- Basic knowledge of webhooks and API scopes

### Part 1: Install a Public GitHub App (15 minutes)

We'll install **Dependabot** as an example public GitHub App. Dependabot is a verified GitHub-native tool.

**Step 1.1:** Browse GitHub Marketplace
1. Navigate to: `https://github.com/marketplace`
2. Search for **"Dependabot"**
3. Click on **"Dependabot"** app
4. Verify the app shows **Verified** badge (published by GitHub)
5. Review:
   - Permissions requested
   - Webhook events subscribed
   - Pricing (free for public repos, paid for private)

>**Reference:** Dependabot Documentation - https://docs.github.com/en/code-security/dependabot

**Step 1.2:** Install Dependabot
1. Click **"Set up a plan"**
2. Select **"Install it for free"** (or choose paid plan)
3. Click **"Complete order and begin installation"**
4. **Install on:** Select your organization
5. **Repository access:** Choose one:
   - Option A: **All repositories** (recommended for org-wide security)
   - Option B: **Only select repositories** (choose 2-3 test repos)
6. Review permissions requested:
   - Read access to code
   - Write access to pull requests
   - Read access to metadata
7. Click **"Install"**

**Step 1.3:** Verify Installation
1. Navigate to: `https://github.com/organizations/[YOUR-ORG]/settings/installations`
2. Find **Dependabot** in installed apps list
3. Click **"Configure"**
4. Review:
   - Installation date
   - Repository access
   - Permissions granted

**Step 1.4:** Test Dependabot Functionality
1. Choose a repository with dependencies (e.g., Node.js with `package.json`)
2. Navigate to **"Security"** tab → **"Dependabot alerts"**
3. Enable Dependabot alerts if not already enabled
4. Wait 5-10 minutes for Dependabot to scan
5. Review any security alerts or dependency updates

---

### Part 2: Create a Custom GitHub App (20 minutes)

Create a custom GitHub App for automated repository management.

**Step 2.1:** Navigate to App Creation
1. Go to: `https://github.com/organizations/[YOUR-ORG]/settings/apps`
2. Click **"New GitHub App"**

**Step 2.2:** Configure Basic Information
1. **GitHub App name:** `repo-automation-bot-[YOUR-ORG]`
   - Must be unique across GitHub
2. **Description:** `Automated repository management for organization standards`
3. **Homepage URL:** `https://github.com/[YOUR-ORG]`
4. **Webhook URL (optional):** Leave blank for now (or use `https://example.com/webhook` as placeholder)
5. **Webhook secret:** Leave blank for now

**Step 2.3:** Set Repository Permissions
Configure permissions for repository automation:

| Permission | Access Level | Purpose |
|------------|-------------|---------|
| Contents | Read & Write | Read/write repository files |
| Issues | Read & Write | Create/manage issues |
| Metadata | Read-only | Access basic repo info |
| Pull requests | Read & Write | Create/manage PRs |
| Administration | Read-only | Read repo settings |

**Step 2.4:** Set Organization Permissions
| Permission | Access Level | Purpose |
|------------|-------------|---------|
| Members | Read-only | Read org membership |
| Organization administration | Read-only | Read org settings |

**Step 2.5:** Subscribe to Webhook Events (Optional)
If you plan to use webhooks, subscribe to:
- [ ] Push
- [ ] Pull request
- [ ] Issues
- [ ] Repository
- [ ] Member

**Step 2.6:** Configure Installation Settings
1. **Where can this GitHub App be installed?**
   - Select: **Only on this account**
   - This restricts app to your organization only
2. Click **"Create GitHub App"**

**Step 2.7:** Generate Private Key
1. After creation, scroll to **"Private keys"** section
2. Click **"Generate a private key"**
3. A `.pem` file will download automatically
4. **CRITICAL:** Store this securely (encrypted secrets manager)
5. Note the file format:
   ```
   -----BEGIN RSA PRIVATE KEY-----
   [Base64 encoded key content]
   -----END RSA PRIVATE KEY-----
   ```

**Step 2.8:** Record App Credentials
Document in secure location:
- **App ID:** Found at top of app settings (e.g., `123456`)
- **Client ID:** Found in "About" section (e.g., `Iv1.abc123def456`)
- **Private key:** Stored securely (`.pem` file)
- **Installation ID:** Will get after installation

**Step 2.9:** Install Your Custom App
1. In app settings, click **"Install App"** in left sidebar
2. Select your organization
3. **Repository access:**
   - Select: **Only select repositories**
   - Choose 1-2 test repositories
4. Click **"Install"**

**Step 2.10:** Get Installation ID
1. After installation, look at URL:
   ```
   https://github.com/organizations/[ORG]/settings/installations/12345678
   ```
2. The number `12345678` is your **Installation ID**
3. Record this in your documentation

---

### Part 3: Configure App Permissions and Access (10 minutes)

**Step 3.1:** Review Installed Apps
1. Navigate to: `https://github.com/organizations/[YOUR-ORG]/settings/installations`
2. Review all installed apps:
   - Public apps (Dependabot, etc.)
   - Custom apps (your automation bot)
   - Third-party apps with access

**Step 3.2:** Audit App Permissions
For each installed app:
1. Click **"Configure"**
2. Review:
   - **Repository access:** All repos or selected?
   - **Permissions:** What can it access?
   - **Events:** What triggers it?
3. Adjust if necessary

**Step 3.3:** Set App Access Restrictions (Organization Policy)
1. Navigate to: `https://github.com/organizations/[YOUR-ORG]/settings/oauth_application_policy`
2. **GitHub App access restrictions:**
   - **No restrictions** (any app can be installed)
   - **Restrict to approved apps** (recommended for enterprise)
3. If restricting, select **"Setup application access restrictions"**
4. Click **"Enable"**

**Step 3.4:** Approve Apps (If Restrictions Enabled)
1. Navigate to: `https://github.com/organizations/[YOUR-ORG]/settings/apps/authorizations`
2. For each app requiring approval:
   - Review app details
   - Click **"Review"**
   - Click **"Grant access"** or **"Deny"**

---

### Lab 2 Validation Checklist

- [ ] Dependabot (or another public app) installed successfully
- [ ] Public app permissions reviewed and appropriate
- [ ] Custom GitHub App created with appropriate name
- [ ] Repository and organization permissions configured correctly
- [ ] Private key generated and stored securely
- [ ] App ID, Client ID, and Installation ID documented
- [ ] Custom app installed to test repositories
- [ ] App access restrictions configured (if applicable)
- [ ] All installed apps audited for permissions

### Common Troubleshooting

**Issue:** App installation fails  
**Solution:**
- Verify organization owner permissions
- Check repository access isn't blocked by organization policy
- Ensure app name is unique across GitHub

**Issue:** Private key download doesn't work  
**Solution:**
- Check browser download settings/pop-up blocker
- Try different browser
- Generate new key if lost (previous keys remain valid)

**Issue:** Can't find Installation ID  
**Solution:**
- Go to org settings → Installations
- Click "Configure" on your app
- Installation ID is in the URL

---

## Lab 3: Branch Protection and Push Protection Rules (60 minutes)

### Objective
Configure comprehensive branch protection rules and push protection to prevent secrets exposure and enforce code quality standards.

### Official Documentation
- **About Protected Branches:** https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches
- **Managing Branch Protection Rules:** https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/managing-a-branch-protection-rule
- **About Rulesets:** https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets
- **Secret Scanning:** https://docs.github.com/en/code-security/secret-scanning/about-secret-scanning
- **Push Protection:** https://docs.github.com/en/code-security/secret-scanning/push-protection-for-repositories-and-organizations
- **GitHub Advanced Security:** https://docs.github.com/en/get-started/learning-about-github/about-github-advanced-security

### Prerequisites
- Repository admin permissions
- Test repository with at least 2 branches
- GitHub Advanced Security enabled (for push protection)

### Part 1: Basic Branch Protection Rules (20 minutes)

**Step 1.1:** Create Test Repository
1. Create new repository: `branch-protection-demo`
2. Initialize with README
3. Create a branch: `develop`

>**Git Reference:** https://git-scm.com/doc  
>**GitHub CLI:** https://cli.github.com/manual/

   ```bash
   # Clone repository
   git clone https://github.com/[YOUR-ORG]/branch-protection-demo.git
   cd branch-protection-demo
   
   # Create and switch to develop branch
   git checkout -b develop
   echo "# Develop Branch" >> DEVELOP.md
   git add DEVELOP.md
   git commit -m "Add develop branch"
   git push origin develop
   ```

**Step 1.2:** Navigate to Branch Protection Settings
1. Go to repository settings
2. Click **"Branches"** in left sidebar
3. Under **"Branch protection rules"**, click **"Add rule"**

**Step 1.3:** Configure Protection for `main` Branch
1. **Branch name pattern:** `main`
2. Enable the following rules:

   **Require Pull Request Reviews:**
   - **Require a pull request before merging**
   - **Require approvals:** Set to `2`
   - **Dismiss stale pull request approvals when new commits are pushed**
   - **Require review from Code Owners** (if CODEOWNERS file exists)
   - **Require approval of the most recent reviewable push** (advanced)

   **Require Status Checks:**
   - **Require status checks to pass before merging**
   - **Require branches to be up to date before merging**
   - Add status checks (if you have CI/CD):
     - `ci/test`
     - `ci/build`
     - `security/scan`

   **Require Merge Queue (Recommended for high-traffic repos):**
   - **Require merge queue** (available for GitHub Enterprise Cloud)
   - **Build concurrency:** Set to `5` (runs 5 PRs together)
   - **Merge method:** `Squash` or `Merge commit`
   - **Status checks timeout:** `60 minutes`
   
   >**Reference:** About Merge Queues - https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue

   **Require Conversation Resolution:**
   - **Require conversation resolution before merging**

   **Require Signed Commits:**
   - **Require signed commits** (recommended for security)

   **Require Linear History:**
   - **Require linear history** (prevents merge commits, enforces rebase/squash)

   **Require Deployments:**
   - **Leave unchecked (unless you have deployment environments)

   **Lock Branch:**
   - **Leave unchecked (would make branch read-only)

3. **Rules applied to administrators:**
   - **Do not allow bypassing the above settings** (recommended)
   - This ensures admins follow the same rules

4. **Restrict Pushes:**
   - **Restrict who can push to matching branches**
   - Add specific users/teams allowed to push (leave empty to prevent all direct pushes)

5. **Allow Force Pushes:**
   - **Do not allow force pushes** (recommended for protected branches)

6. **Allow Deletions:**
   - **Do not allow branch deletion** (recommended for main branch)

7. Click **"Create"** to save the rule

**Step 1.4:** Test Branch Protection
1. Attempt to push directly to `main`:
   ```bash
   git checkout main
   echo "Direct push test" >> README.md
   git add README.md
   git commit -m "Test direct push"
   git push origin main
   ```
2. **Expected result:** **Push rejected with error:
   ```
   remote: error: GH006: Protected branch update failed
   ```

**Step 1.5:** Test PR Workflow
1. Create a feature branch:
   ```bash
   git checkout -b feature/test-protection
   echo "# Feature Test" >> FEATURE.md
   git add FEATURE.md
   git commit -m "Add feature test"
   git push origin feature/test-protection
   ```
2. Create pull request via GitHub UI:
   - Navigate to repository
   - Click **"Compare & pull request"**
   - **Base:** `main` ← **Compare:** `feature/test-protection`
   - Click **"Create pull request"**
3. Observe:
   - **Merging is blocked** (requires 2 approvals)
   - Status checks pending (if configured)
4. Request reviews from 2 team members
5. After approvals, merge should be enabled

---

### Part 2: Configure Push Protection (Secret Scanning) (20 minutes)

**Step 2.1:** Enable GitHub Advanced Security
1. Navigate to organization settings
2. Click **"Code security and analysis"**
3. Enable:
   - **Dependency graph** (should already be enabled)
   - **Dependabot alerts**
   - **Dependabot security updates**
   - **Secret scanning** (requires GitHub Advanced Security license)
   - **Push protection** (prevents secrets from being pushed)

**Step 2.2:** Configure Secret Scanning Alerts
1. Under **"Secret scanning"**, click **"Enable for all repositories"**
2. Configure **"Push protection":**
   - **Automatically enable for new repositories**
   - **Enable for all repositories**
3. Click **"Enable push protection"**

**Step 2.3:** Test Push Protection with a Secret

>**Reference:** Secret Scanning Patterns - https://docs.github.com/en/code-security/secret-scanning/secret-scanning-patterns

1. In your test repository, create a file with a fake AWS key:
   ```bash
   git checkout -b test/secret-push
   cat > aws-config.txt << 'EOF'
   AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE
   AWS_SECRET_ACCESS_KEY=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
   EOF
   git add aws-config.txt
   git commit -m "Add AWS config"
   git push origin test/secret-push
   ```

>**Note:** GitHub detects 200+ secret types including AWS, Azure, GCP, GitHub tokens, private keys, and database credentials. See full list: https://docs.github.com/en/code-security/secret-scanning/secret-scanning-patterns#supported-secrets

2. **Expected result:** **Push is blocked with message:
   ```
   remote: 
   remote: ——————————————————————————————————————————
   remote: GitHub Secret Scanning Push Protection
   remote: ——————————————————————————————————————————
   remote: 
   remote: Secret scanning found the following secrets:
   remote: 
   remote: aws-config.txt:1
   remote:   AWS Access Key ID
   remote: 
   remote: To push, remove the secret or visit:
   remote: https://github.com/[ORG]/[REPO]/security/secret-scanning/unblock?ref=...
   remote: 
   remote: Learn more at https://docs.github.com/secret-scanning
   ```

**Step 2.4:** Review Secret Scanning Alert
1. Follow the URL provided in the error message
2. Review the detected secret details
3. Options available:
   - **Remove the secret and retry** (recommended)
   - **It's used in tests** (mark as false positive)
   - **I'll fix it later** (create alert, allow push)

**Step 2.5:** Remediate and Retry
1. Remove the secret:
   ```bash
   git rm aws-config.txt
   git commit -m "Remove AWS credentials"
   git push origin test/secret-push
   ```
2. **Expected result:** **Push succeeds

**Step 2.6:** Configure Custom Secret Patterns (Advanced)
1. Navigate to organization settings → **"Code security and analysis"**
2. Scroll to **"Secret scanning"**
3. Click **"New pattern"**
4. Configure custom pattern:
   - **Pattern name:** `Internal API Key`
   - **Secret format:** `INTERNAL_API_[A-Z0-9]{32}`
   - **Test string:** `INTERNAL_API_ABCD1234EFGH5678IJKL9012MNOP3456`
   - Click **"Create pattern"**

5. Test custom pattern:
   ```bash
   echo "API_KEY=INTERNAL_API_ABCD1234EFGH5678IJKL9012MNOP3456" > config.env
   git add config.env
   git commit -m "Add API key"
   git push
   ```
6. Verify push is blocked for custom pattern

---

### Part 3: Rulesets (New Branch Protection) (20 minutes)

GitHub Rulesets are the new, more powerful approach to branch protection.

>**Official Documentation:**
> - About Rulesets: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets
> - Creating Rulesets: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/creating-rulesets-for-a-repository
> - Migrating to Rulesets: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/migrating-from-branch-protection-rules-to-rulesets

**Step 3.1:** Navigate to Rulesets
1. Go to repository settings (or organization settings for org-wide rules)
2. Click **"Rules"** → **"Rulesets"** in left sidebar
3. Click **"New ruleset"** → **"New branch ruleset"**

>**Tip:** Rulesets provide better targeting, inheritance, and can be applied at organization level to multiple repositories. They are the future of branch protection.

**Step 3.2:** Configure Ruleset Basics
1. **Ruleset name:** `Production Branch Protection`
2. **Enforcement status:** `Active`
3. **Bypass list:** Add users/teams who can bypass (e.g., release managers)

**Step 3.3:** Define Target Branches
1. **Target branches:** Click **"Add target"**
2. Select: **"Include by pattern"**
3. **Pattern:** `main` or `release/**` or `production`
4. Click **"Add inclusion pattern"**

**Step 3.4:** Configure Branch Rules
Enable the following rules:

1. **Restrict deletions:** **Prevent branch deletion

2. **Require a pull request before merging:**
   - **Enable
   - **Required approvals:** `2`
   - **Dismiss stale pull request approvals when new commits are pushed
   - **Require review from Code Owners
   - **Require approval of the most recent reviewable push

3. **Require status checks to pass:**
   - **Enable
   - Add required checks: `test`, `build`, `security-scan`
   - **Require branches to be up to date before merging

4. **Require conversation resolution:** **Enable

5. **Require signed commits:** **Enable

6. **Require linear history:** **Enable

7. **Block force pushes:** **Enable

**Step 3.5:** Configure Metadata Restrictions (Advanced)
1. **Restrict commit metadata:**
   - **Require commit author email to match specified pattern**
   - Pattern: `*@[YOUR-COMPANY-DOMAIN].com`
   - This ensures commits are from company emails only

2. **Restrict commit message format:**
   - **Require commit messages to match pattern**
   - Pattern: `^(feat|fix|docs|style|refactor|test|chore)(\(.+\))?: .{1,72}`
   - Enforces conventional commit format

**Step 3.6:** Save and Test Ruleset
1. Click **"Create"**
2. Test by attempting to push to protected branch
3. Verify all rules are enforced

**Step 3.7:** Create Ruleset for Tag Protection
1. Create another ruleset: **"Tag Protection"**
2. **Target:** Tags matching `v*` (version tags)
3. Rules:
   - **Restrict deletions**
   - **Require signed commits** (tags must be signed)
4. This prevents deletion or tampering of release tags

---

### Lab 3 Validation Checklist

**Branch Protection:**
- [ ] Basic branch protection rule created for `main`
- [ ] Required reviewers set to 2
- [ ] Status checks configured (if applicable)
- [ ] Signed commits required
- [ ] Linear history enforced
- [ ] Force push blocked
- [ ] Branch deletion blocked
- [ ] Direct push to `main` blocked (tested)
- [ ] PR workflow works correctly (tested)

**Push Protection:**
- [ ] Secret scanning enabled organization-wide
- [ ] Push protection enabled
- [ ] Test secret push blocked successfully
- [ ] Secret scanning alert reviewed
- [ ] Custom secret pattern created (advanced)
- [ ] Custom pattern tested and working

**Rulesets:**
- [ ] Branch ruleset created with comprehensive rules
- [ ] Target branches configured correctly
- [ ] Bypass list defined appropriately
- [ ] Commit metadata restrictions configured (advanced)
- [ ] Tag protection ruleset created
- [ ] All rulesets tested and enforced

---

## Lab 4: Organization Policies and Security Settings (45 minutes)

### Objective
Configure organization-wide security policies, member permissions, and compliance settings.

### Official Documentation
- **Organization Security Settings:** https://docs.github.com/en/organizations/keeping-your-organization-secure
- **Managing Member Privileges:** https://docs.github.com/en/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/setting-base-permissions-for-an-organization
- **Requiring 2FA:** https://docs.github.com/en/organizations/keeping-your-organization-secure/managing-two-factor-authentication-for-your-organization/requiring-two-factor-authentication-in-your-organization
- **IP Allow Lists:** https://docs.github.com/en/enterprise-cloud@latest/admin/configuration/hardening-security-for-your-enterprise/restricting-network-traffic-to-your-enterprise-with-an-ip-allow-list
- **Security Managers:** https://docs.github.com/en/organizations/managing-peoples-access-to-your-organization-with-roles/managing-security-managers-in-your-organization
- **Dependabot:** https://docs.github.com/en/code-security/dependabot
- **Code Scanning:** https://docs.github.com/en/code-security/code-scanning

### Prerequisites
- Organization owner permissions
- Understanding of security baseline requirements
- Compliance framework knowledge (optional)

### Part 1: Member Privileges and Repository Permissions (15 minutes)

**Step 1.1:** Configure Base Permissions
1. Navigate to: `https://github.com/organizations/[YOUR-ORG]/settings/member_privileges`
2. **Base permissions:**
   - **Default repository permission:** Select `Read`
     - Rationale: Principle of least privilege; users request write access explicitly
   - Alternative: `None` for high-security environments

**Step 1.2:** Repository Creation Permissions
1. **Repository creation:**
   - **Public repositories** (disabled for enterprise)
   - **Private repositories** (allow members to create private repos)
   - **Internal repositories** (allow members to create internal repos)
   
   > **Note:** "Internal" is visible to all org members but not public

**Step 1.3:** Repository Forking
1. **Repository forking:**
   - **Allow forking of private and internal repositories**
   - Options:
     - `None` - No forking allowed (high security)
     - `Organization only` - Forks stay in org
     - `Everywhere` - Allow external forks
   - **Recommendation:** `Organization only` for enterprise

**Step 1.4:** Pages and Wikis
1. **GitHub Pages:**
   - **Public** (pages are publicly accessible)
   - **Private** (requires authentication, GHEC only)
   - **Recommendation:** `Private` for enterprise

2. **Repository projects:**
   - Allow members to create projects
   - Or disable if using external project management
   
   >**Note:** GitHub Projects (V2) is the current version with tables, boards, and roadmaps - https://docs.github.com/en/issues/planning-and-tracking-with-projects

3. **Repository discussions:**
   - Enable for community engagement
   - Or disable if using Slack/Teams

**Step 1.5:** Team Creation Permissions
1. **Team creation rules:**
   - **Allow members to create teams**
   - **Restrict team creation to organization owners**
   - **Recommendation:** Restrict to owners for large orgs

**Step 1.6:** Save Changes
1. Review all settings
2. Click **"Save"** at bottom of page

---

### Part 2: Security Policies (15 minutes)

**Step 2.1:** Two-Factor Authentication (2FA)

>**Reference:** Requiring 2FA - https://docs.github.com/en/organizations/keeping-your-organization-secure/managing-two-factor-authentication-for-your-organization/requiring-two-factor-authentication-in-your-organization

1. Navigate to: `https://github.com/organizations/[YOUR-ORG]/settings/security`
2. **Two-factor authentication:**
   - Click **"Require two-factor authentication"**
   - **Warning:** Members without 2FA will be removed in 7 days
   - **Recommendation:** Announce to org before enabling
   - Click **"Require two-factor authentication for everyone"

>**User Setup Guide:** Share with members - https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa/configuring-two-factor-authentication

**Step 2.2:** SSH and GPG Keys
1. **SSH certificate authorities:**
   - Click **"New CA"** to add SSH certificate authority
   - Useful for enterprises with existing SSH CA infrastructure
   - Add your SSH CA public key
   - Click **"Add certificate authority"**

2. **Verified domains:**
   - Navigate to **"Verified domains"**
   - Click **"Add a domain"**
   - Enter your company domain: `yourcompany.com`
   - Follow verification steps (add TXT record to DNS)
   - This enables commit verification for company emails

>**Reference:** Verifying Your Organization's Domain - https://docs.github.com/en/organizations/managing-organization-settings/verifying-or-approving-a-domain-for-your-organization

**Step 2.3:** IP Allow List (Enterprise Only)
1. **IP allow list:**
   - Navigate to **"IP allow list"**
   - Click **"Add IP address"**
   - Add your corporate network ranges:
     ```
     Name: Corporate Office VPN
     IP: 203.0.113.0/24
     ```
   - Click **"Add"**
   - Repeat for all trusted IP ranges
   - **Enable IP allow list**

**Step 2.4:** Security Managers
1. **Security managers:**
   - Navigate to **"Security managers"**
   - Click **"Add team"**
   - Select your security team
   - This grants:
     - Access to security alerts across all repos
     - Ability to manage security settings
     - Read access to all repos for security purposes
   - Click **"Add team as security manager"**

---

### Part 3: Code Security and Analysis (15 minutes)

**Step 3.1:** Enable Organization-Wide Security Features
1. Navigate to: `https://github.com/organizations/[YOUR-ORG]/settings/security_analysis`

2. **Dependency graph:**
   - **Automatically enable for new repositories**
   - Click **"Enable all"** for existing repositories

3. **Dependabot alerts:**
   - **Automatically enable for new repositories**
   - Click **"Enable all"** for existing repositories
   - This alerts on vulnerable dependencies

4. **Dependabot security updates:**
   - **Automatically enable for new repositories**
   - Click **"Enable all"** for existing repositories
   - This creates automatic PRs to fix vulnerabilities

5. **Dependabot version updates:**
   - Configure per repository via `dependabot.yml`

**Step 3.2:** GitHub Advanced Security (GHAS)
1. **Code scanning (CodeQL):**
   - **Automatically enable for new repositories**
   - Click **"Enable all"** for existing eligible repositories
   - **Note:** Supported languages (as of 2026): C/C++, C#, Go, Java/Kotlin, JavaScript/TypeScript, Python, Ruby, Swift
   
   >**Reference:** CodeQL Supported Languages - https://codeql.github.com/docs/codeql-overview/supported-languages-and-frameworks/

2. **Secret scanning:**
   - **Automatically enable for new repositories**
   - Click **"Enable all"** for existing repositories

3. **Push protection:**
   - **Automatically enable for new repositories**
   - Click **"Enable all"** for existing repositories
   - **Allow bypass requests** (members can request to bypass, admins approve)

**Step 3.3:** Configure Security Policy Template
1. Create organization-wide security policy:
   - Navigate to: `https://github.com/[YOUR-ORG]/.github`
   - If `.github` repo doesn't exist, create it
   - Create file: `SECURITY.md`
   ```markdown
   # Security Policy

   ## Reporting a Vulnerability

   **DO NOT** open a public issue for security vulnerabilities.

   Instead, report security vulnerabilities to: security@yourcompany.com

   We will acknowledge receipt within 24 hours and provide a detailed response within 72 hours.

   ## Supported Versions

   | Version | Supported          |
   | ------- | ------------------ |
   | 2.x     | **Yes             |
   | 1.x     | **Security fixes only |
   | < 1.0   | **No              |

   ## Vulnerability Disclosure Process

   1. Report received via security@yourcompany.com
   2. Security team acknowledges within 24 hours
   3. Team investigates and validates (3-5 business days)
   4. Fix developed and tested
   5. Security advisory published (if public disclosure appropriate)
   6. CVE requested if applicable

   ## Security Best Practices

   - Enable 2FA for all accounts
   - Use SSH keys or personal access tokens (never passwords)
   - Rotate credentials every 90 days
   - Never commit secrets (use GitHub Secrets or environment variables)
   - Keep dependencies updated (Dependabot enabled)
   - Enable branch protection on default branch
   ```

2. This policy will appear in all org repositories' Security tab

**Step 3.4:** Private Vulnerability Reporting
1. Enable for organization:
   - Navigate to organization settings → **"Code security and analysis"**
   - **Enable private vulnerability reporting**
   - This allows external security researchers to privately report vulnerabilities

---

### Lab 4 Validation Checklist

**Member Privileges:**
- [ ] Base permissions set to "Read"
- [ ] Repository creation configured appropriately
- [ ] Forking restricted to organization only
- [ ] GitHub Pages set to private (if applicable)
- [ ] Team creation restricted (if applicable)

**Security Policies:**
- [ ] Two-factor authentication required organization-wide
- [ ] SSH CA configured (if applicable)
- [ ] Company domain verified
- [ ] IP allow list configured (enterprise)
- [ ] Security managers team assigned

**Code Security:**
- [ ] Dependency graph enabled for all repos
- [ ] Dependabot alerts enabled
- [ ] Dependabot security updates enabled
- [ ] Code scanning (CodeQL) enabled
- [ ] Secret scanning enabled
- [ ] Push protection enabled
- [ ] Security policy template created
- [ ] Private vulnerability reporting enabled

---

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

## Training Completion

### Final Validation

Complete all lab validation checklists:
- [ ] Lab 1: Okta SCIM Provisioning
- [ ] Lab 2: GitHub App Installation
- [ ] Lab 3: Branch Protection and Push Protection
- [ ] Lab 4: Organization Policies
- [ ] Lab 5: GitHub Actions Security

### Post-Training Action Items

**Immediate (Week 1):**
1. Enable 2FA requirement for organization
2. Configure basic branch protection for main branches
3. Enable secret scanning and push protection
4. Review and approve/deny installed GitHub Apps

**Short-term (Weeks 2-4):**
1. Audit organization member permissions
2. Implement IP allow list (if applicable)
3. Configure Actions policies and approved actions list
4. Create security policy template
5. Set up self-hosted runners with security hardening

**Long-term (Months 1-3):**
1. Implement SCIM provisioning with Okta
2. Deploy CodeQL across all repositories
3. Create comprehensive rulesets for all protected branches
4. Establish security manager team and processes
5. Implement OIDC for secrets-less authentication
6. Regular security audits (quarterly)

### Additional Resources

**Official GitHub Documentation:**
- GitHub Enterprise Admin Guide: https://docs.github.com/en/enterprise-cloud@latest/admin
- GitHub Security Best Practices: https://docs.github.com/en/code-security/getting-started/github-security-features
- GitHub Actions Security Hardening: https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions
- GitHub Advanced Security: https://docs.github.com/en/get-started/learning-about-github/about-github-advanced-security
- REST API Documentation: https://docs.github.com/en/rest
- GraphQL API Documentation: https://docs.github.com/en/graphql

**Learning Resources:**
- GitHub Skills (Interactive Learning): https://skills.github.com
- GitHub Training Manual: https://githubtraining.github.io/training-manual/
- GitHub Certification: https://examregistration.github.com/
- GitHub YouTube Channel: https://www.youtube.com/github

**Security Resources:**
- GitHub Security Lab: https://securitylab.github.com
- GitHub Security Advisories: https://github.com/advisories
- GitHub Security Blog: https://github.blog/category/security/
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- CIS Benchmarks: https://www.cisecurity.org/cis-benchmarks

**Third-Party Integration Documentation:**
- Okta Integration: https://help.okta.com/en-us/content/topics/apps/apps-about-saml.htm
- Azure AD SAML: https://learn.microsoft.com/en-us/azure/active-directory/saas-apps/github-tutorial
- AWS OIDC: https://aws.amazon.com/blogs/security/use-iam-roles-to-connect-github-actions-to-actions-in-aws/
- Terraform GitHub Provider: https://registry.terraform.io/providers/integrations/github/latest/docs
- GitHub CLI: https://cli.github.com/manual/

**Community and Support:**
- GitHub Community Forum: https://github.community
- GitHub Community Discussions: https://github.com/orgs/community/discussions
- GitHub Status: https://www.githubstatus.com/
- GitHub Changelog: https://github.blog/changelog/
- GitHub Support: https://support.github.com
- GitHub Premium Support (Enterprise): Contact your account team

### Feedback and Questions

For questions about this training, contact:
- **GitHub Admin Team:** github-admins@yourcompany.com
- **Security Team:** security@yourcompany.com
- **Internal Wiki:** https://wiki.yourcompany.com/github-administration

---

**End of Hands-On Labs**
