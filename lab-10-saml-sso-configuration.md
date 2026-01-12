## Lab 10: SAML/SSO Configuration (60 minutes)

### Objective
Configure SAML single sign-on for your organization, test authentication flow, manage SSO sessions and policies, configure recovery mechanisms, and troubleshoot common SSO issues.

### Official Documentation
- **SAML SSO Overview:** https://docs.github.com/en/enterprise-cloud@latest/organizations/managing-saml-single-sign-on-for-your-organization/about-saml-single-sign-on
- **Configuring SAML:** https://docs.github.com/en/enterprise-cloud@latest/organizations/managing-saml-single-sign-on-for-your-organization/configuring-saml-single-sign-on-and-scim-using-okta
- **SAML Troubleshooting:** https://docs.github.com/en/enterprise-cloud@latest/organizations/managing-saml-single-sign-on-for-your-organization/troubleshooting-identity-and-access-management-for-your-organization
- **SCIM with SAML:** https://docs.github.com/en/enterprise-cloud@latest/admin/identity-and-access-management/using-saml-for-enterprise-iam/configuring-user-provisioning-with-scim-for-your-enterprise

### Prerequisites
- Organization owner permissions
- GitHub Enterprise Cloud subscription
- Identity Provider (IdP) administrator access (Okta, Azure AD, or OneLogin)
- Understanding of SAML 2.0 protocol
- Test users for validation

### Part 1: Configure SAML SSO with Okta (20 minutes)

**Step 1.1:** Prepare GitHub Organization
1. Navigate to: `https://github.com/organizations/[YOUR-ORG]/settings/security`
2. Scroll to **"SAML single sign-on"**
3. Note current status: **Not enabled**
4. Review requirements:
   - Enterprise Cloud subscription
   - At least 2 organization owners
   - Recovery codes configured

**Step 1.2:** Create GitHub App in Okta
1. Log into Okta Admin Console
2. Navigate to **Applications** → **Applications**
3. Click **"Browse App Catalog"**
4. Search for **"GitHub Enterprise Cloud - Organization"**
5. Click **"Add Integration"**

**Step 1.3:** Configure Okta Application
1. **Application label:** `GitHub Enterprise - [YOUR-ORG]`
2. **GitHub Organization:** Enter your org name (exact match, case-sensitive)
3. Click **"Done"**

**Step 1.4:** Retrieve SAML Metadata from Okta
1. In GitHub app, navigate to **"Sign On"** tab
2. Click **"View SAML setup instructions"**
3. Copy the following:
   - **Sign-on URL:** `https://[your-okta-domain].okta.com/app/[app-id]/sso/saml`
   - **Issuer:** `http://www.okta.com/[app-id]`
   - **Certificate:** Full X.509 certificate (including BEGIN/END lines)

Alternatively, download metadata XML:
4. Right-click **"Identity Provider metadata"** → **"Save link as"**
5. Save as: `okta-github-metadata.xml`

**Step 1.5:** Configure SAML in GitHub
1. Return to GitHub: `https://github.com/organizations/[YOUR-ORG]/settings/security`
2. Under SAML SSO, click **"Enable SAML authentication"**
3. Enter SAML configuration:
   - **Sign on URL:** Paste from Okta
   - **Issuer:** Paste from Okta
   - **Public certificate:** Paste certificate (entire block)

**Step 1.6:** Test SAML Configuration
1. Click **"Test SAML configuration"**
2. You'll be redirected to Okta
3. Log in with your Okta credentials
4. Expected: Redirect back to GitHub with success message
5. If successful, you'll see: "SAML authentication test successful"

**Step 1.7:** Enable SAML SSO
1. After successful test, click **"Enable SAML"**
2. **Warning:** This will require all members to authenticate via SSO
3. Click **"Enable SAML authentication"**
4. Status changes to: **SAML enabled**

>**Important:** Organization members have 7 days to authorize their accounts via SSO or they'll be removed from the organization.

---

### Part 2: Test SSO Authentication Flow (15 minutes)

**Step 2.1:** Test as Organization Member
1. Open incognito/private browser window
2. Navigate to: `https://github.com/[YOUR-ORG]`
3. You'll be redirected to Okta login page
4. Enter Okta credentials
5. After authentication, redirect back to GitHub organization

**Step 2.2:** Authorize Personal Account
1. As a member, go to: `https://github.com/orgs/[YOUR-ORG]/sso`
2. Click **"Authorize"**
3. Authenticate with Okta
4. Link Okta identity to GitHub account
5. Verification: Green checkmark "Authorized"

**Step 2.3:** Test Repository Access
1. Attempt to clone private repository:
   ```bash
   git clone https://github.com/[YOUR-ORG]/[PRIVATE-REPO].git
   ```
2. **Expected:** Prompt for credentials
3. Generate SSO-enabled personal access token:
   - Go to: https://github.com/settings/tokens
   - Click **"Generate new token (classic)"**
   - **Note:** `SSO-enabled token for [ORG]`
   - **Scopes:** `repo` (and others as needed)
   - Click **"Generate token"**
4. Copy token
5. Click **"Configure SSO"** next to token
6. Authorize token for your organization
7. Test clone again with token:
   ```bash
   git clone https://<TOKEN>@github.com/[YOUR-ORG]/[PRIVATE-REPO].git
   ```

**Step 2.4:** Test SSH Key Access
1. Navigate to: https://github.com/settings/keys
2. Find your SSH key
3. Click **"Configure SSO"** next to the key
4. Click **"Authorize"** for your organization
5. Test SSH clone:
   ```bash
   git clone git@github.com:[YOUR-ORG]/[PRIVATE-REPO].git
   ```

**Step 2.5:** Verify SSO Session
1. Navigate to: `https://github.com/settings/sessions`
2. View active SAML sessions
3. Check session details:
   - **Organization:** Your org name
   - **Last used:** Timestamp
   - **Expires:** Session timeout
4. Click **"See more"** for SAML attributes received

---

### Part 3: Manage SSO Sessions and Policies (15 minutes)

**Step 3.1:** Configure Session Timeout
1. In Okta Admin Console:
2. Navigate to **Security** → **Authentication Policies**
3. Find or create policy for GitHub app
4. **Session timeout:** Set to `4 hours` (recommended)
5. **Idle timeout:** Set to `30 minutes`
6. Click **"Save"**

**Step 3.2:** Configure Multi-Factor Authentication (MFA)
1. In Okta authentication policy:
2. **MFA requirement:** `Required`
3. **MFA methods allowed:**
   - Okta Verify (recommended)
   - Google Authenticator
   - SMS (backup only)
   - Hardware tokens (YubiKey)
4. **MFA lifetime:** `12 hours` (or `1 day`)
5. Click **"Save"**

**Step 3.3:** Configure Conditional Access (Advanced)
1. Create access policy rules:
   ```
   Rule 1: Corporate Network
   - Condition: Network zone = Corporate VPN
   - MFA: Not required (trusted network)
   
   Rule 2: External Access
   - Condition: Network zone = Any
   - MFA: Required
   - Risk: Monitor for anomalous behavior
   ```

**Step 3.4:** Monitor SSO Activity in GitHub
1. Navigate to: `https://github.com/organizations/[YOUR-ORG]/settings/audit-log`
2. Filter for SSO events:
   ```
   action:sso
   ```
3. Review events:
   - `sso.signin` - Successful SSO authentication
   - `sso.signout` - SSO session ended
   - `sso.link` - Account linked to SSO identity
   - `sso.unlink` - Account unlinked from SSO identity

**Step 3.5:** Review Unauthorized Members
1. Navigate to: `https://github.com/orgs/[YOUR-ORG]/people`
2. Filter: **"SSO status"** → **"Not authorized"**
3. Members shown:
   - Have not completed SSO authorization
   - 7-day grace period remaining
4. Actions:
   - Send reminder email
   - Manual follow-up for stragglers
   - Auto-removed after 7 days

---

### Part 4: Recovery Codes and Bypass Mechanisms (10 minutes)

**Step 4.1:** Generate Recovery Codes
1. Navigate to: `https://github.com/organizations/[YOUR-ORG]/settings/security`
2. Scroll to **"SAML single sign-on"**
3. Click **"Download recovery codes"**
4. **CRITICAL:** Store codes securely:
   - 1Password vault
   - Azure Key Vault
   - Hardware security module (HSM)
   - Physical safe
5. Format of codes: `xxxx-xxxx-xxxx-xxxx` (16 digits each)

**Step 4.2:** Test Recovery Code Access
1. Open incognito browser
2. Navigate to: `https://github.com/orgs/[YOUR-ORG]/sso/recovery`
3. Click **"Use a recovery code"**
4. Enter one of the downloaded codes
5. Expected: Bypass SSO and access organization
6. **Warning:** Each code is single-use only

**Step 4.3:** Configure Bypass for Emergency Users
1. **Recommendation:** Designate 2-3 "break-glass" accounts
2. These accounts:
   - Are organization owners
   - Have SSO recovery codes
   - Have alternative authentication method
   - Are monitored for usage
3. Document emergency access procedure

**Step 4.4:** Create Emergency Access Playbook
```markdown
# SSO Outage Emergency Access

## Scenario: Okta is down, team needs GitHub access

### Steps:
1. Verify Okta is actually down (status page)
2. Contact on-call security engineer
3. Security engineer uses recovery code
4. Security engineer grants temporary access
5. Document all actions in incident log
6. Revoke temporary access when Okta restored
7. Generate new recovery codes

### Recovery Code Holders:
- Primary: CTO (stored in 1Password)
- Secondary: CISO (stored in hardware safe)
- Tertiary: VP Engineering (stored in Azure Key Vault)

### Escalation:
If all holders unavailable, contact GitHub Support
Support ticket priority: Critical
Phone: [GitHub Enterprise Support Number]
```

---

### Lab 10 Validation Checklist

**SAML Configuration:**
- [ ] Okta GitHub app created and configured
- [ ] SAML metadata retrieved from Okta
- [ ] GitHub SAML configuration completed
- [ ] SAML test successful before enabling
- [ ] SAML SSO enabled for organization
- [ ] 7-day grace period notice sent to members

**Authentication Flow:**
- [ ] Member SSO authorization tested
- [ ] Repository access with SSO verified
- [ ] Personal access token configured for SSO
- [ ] SSH key authorized for SSO
- [ ] SSO session details reviewed

**Session Management:**
- [ ] Session timeout configured (4 hours)
- [ ] Idle timeout configured (30 minutes)
- [ ] MFA requirement enabled
- [ ] Conditional access rules defined
- [ ] SSO activity monitored in audit log

**Recovery and Bypass:**
- [ ] Recovery codes generated and stored securely
- [ ] Recovery code access tested
- [ ] Break-glass accounts designated
- [ ] Emergency access playbook created
- [ ] Recovery procedure documented

### Common Troubleshooting

**Issue:** SAML test fails with "Invalid certificate"  
**Solution:**
- Verify entire certificate copied (including BEGIN/END lines)
- Check for extra spaces or line breaks
- Ensure certificate hasn't expired
- Download fresh certificate from IdP
- Use metadata XML upload instead of manual entry

**Issue:** Members can't access after enabling SSO  
**Solution:**
- Verify members have completed SSO authorization
- Check 7-day grace period hasn't expired
- Ensure members are assigned to GitHub app in Okta
- Verify Okta user email matches GitHub email
- Check personal access tokens are SSO-authorized

**Issue:** "SAML response signature invalid"  
**Solution:**
- Verify certificate in GitHub matches Okta
- Check Okta signing algorithm (SHA-256 required)
- Ensure Okta app configuration hasn't changed
- Re-download metadata from Okta
- Verify system clocks are synchronized (NTP)

**Issue:** Git operations fail with "SSO required"  
**Solution:**
- Personal access token: Click "Configure SSO" and authorize
- SSH key: Go to settings/keys and authorize for org
- GitHub App token: Verify app installation has SSO access
- Use `gh auth login` for GitHub CLI SSO auth

**Issue:** User sees "User is not assigned to the application"  
**Solution:**
- In Okta, go to GitHub app → Assignments
- Verify user is assigned (individually or via group)
- If using group assignment, verify user is in group
- Wait up to 5 minutes for assignment to propagate
- User may need to re-authenticate

---

### Best Practices

**Security:**
1. Require MFA in addition to SSO (defense in depth)
2. Use short session timeouts (4 hours max)
3. Enable conditional access based on risk
4. Monitor SSO audit logs for anomalies
5. Rotate recovery codes annually

**User Experience:**
1. Communicate SSO changes 2 weeks in advance
2. Provide step-by-step authorization guide
3. Host office hours during rollout
4. Create FAQ document
5. Monitor support tickets for SSO issues

**Compliance:**
1. Document SSO configuration for auditors
2. Maintain access logs for compliance reporting
3. Regular access reviews (quarterly)
4. Ensure SSO aligns with corporate identity policy
5. Test disaster recovery annually

**Maintenance:**
1. Monitor certificate expiration (renew 30 days early)
2. Test SSO configuration quarterly
3. Review IdP integration for updates
4. Update emergency access procedures
5. Audit recovery code access

---

### Additional Resources

**Documentation:**
- SAML Authentication Spec: http://docs.oasis-open.org/security/saml/v2.0/
- SAML Debugging Tools: https://www.samltool.com/validate_response.php
- Azure AD SAML: https://learn.microsoft.com/en-us/azure/active-directory/saas-apps/github-tutorial
- OneLogin SAML: https://onelogin.service-now.com/support?id=kb_article&sys_id=93f95543db109700d5505eea4b96198f

**Testing:**
- SAML Tracer (Firefox/Chrome extension): https://addons.mozilla.org/en-US/firefox/addon/saml-tracer/
- SAML Response Decoder: https://www.samltool.com/decode.php

**Support:**
- GitHub Enterprise Support: https://support.github.com
- Okta Support: https://support.okta.com
- SAML Troubleshooting: https://docs.github.com/en/enterprise-cloud@latest/organizations/managing-saml-single-sign-on-for-your-organization/troubleshooting-saml-single-sign-on

---
