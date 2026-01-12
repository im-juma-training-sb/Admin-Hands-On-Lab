## Lab 4: Branch Protection and Push Protection Rules (60 minutes)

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

### Lab 4 Validation Checklist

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

