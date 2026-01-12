## Lab 6: GitHub App Installation and Configuration (45 minutes)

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

### Lab 6 Validation Checklist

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

