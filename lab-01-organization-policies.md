## Lab 1: Organization Policies and Security Settings (45 minutes)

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

### Lab 1 Validation Checklist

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

