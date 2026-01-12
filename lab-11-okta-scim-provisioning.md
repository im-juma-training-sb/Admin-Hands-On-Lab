## Lab 11: Okta SCIM Provisioning (45 minutes)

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

### Lab 11 Validation Checklist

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

