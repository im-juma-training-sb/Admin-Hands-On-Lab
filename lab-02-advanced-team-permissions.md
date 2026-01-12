## Lab 2: Advanced Team and Permission Management (45 minutes)

### Objective
Master advanced team synchronization with IdP groups, create custom repository roles, configure organization-level permissions, and implement access reviews.

### Official Documentation
- **Managing Teams:** https://docs.github.com/en/organizations/organizing-members-into-teams/about-teams
- **Repository Roles:** https://docs.github.com/en/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/repository-roles-for-an-organization
- **Custom Roles:** https://docs.github.com/en/enterprise-cloud@latest/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/managing-custom-repository-roles-for-an-organization
- **Team Sync:** https://docs.github.com/en/enterprise-cloud@latest/organizations/managing-saml-single-sign-on-for-your-organization/managing-team-synchronization-for-your-organization

### Prerequisites
- Organization owner permissions
- SAML SSO configured (for team sync)
- Understanding of least privilege principles
- Identity Provider (IdP) administrator access

### Part 1: Team Synchronization with IdP Groups (15 minutes)

**Step 1.1:** Enable Team Synchronization
1. Navigate to: `https://github.com/organizations/[YOUR-ORG]/settings/security`
2. Scroll to **"Team synchronization"**
3. Click **"Enable team synchronization"**
4. Authorize GitHub to read IdP groups

>**Note:** Requires SAML SSO to be configured. Team sync works with Azure AD, Okta, and OneLogin.

**Step 1.2:** Connect Team to IdP Group
1. Navigate to: `https://github.com/orgs/[YOUR-ORG]/teams`
2. Select existing team or create new one
3. Click **"Synchronize team"**

**Step 1.3:** Map to IdP Group (Azure AD Example)
1. **Identity provider groups:** Click dropdown
2. Search for Azure AD group: `github-engineering`
3. Select the group
4. Click **"Connect group"**

**Step 1.4:** Configure Sync Settings
1. **Sync frequency:** Automatic (every 60 minutes)
2. **Sync behavior:**
   - **Add members from IdP:** Enabled
   - **Remove members not in IdP:** Enabled
3. **Maintainer preservation:** Keep existing team maintainers
4. Click **"Save"**

**Step 1.5:** Verify Synchronization
1. Check team members list
2. Compare with IdP group membership
3. Expected: Members should match exactly
4. Test: Add user to IdP group
5. Wait 60 minutes (or trigger manual sync)
6. Verify user appears in GitHub team

**Step 1.6:** Create Synchronized Team Structure
Create teams mapped to IdP groups:

```
Organization: acme-corp
├── engineering (synced: github-engineering)
│   ├── backend-team (synced: github-backend)
│   ├── frontend-team (synced: github-frontend)
│   └── platform-team (synced: github-platform)
├── security-team (synced: github-security)
├── data-team (synced: github-data)
└── managers (synced: github-managers)
```

---

### Part 2: Custom Repository Roles (15 minutes)

**Step 2.1:** Navigate to Custom Roles
1. Go to: `https://github.com/organizations/[YOUR-ORG]/settings/roles`
2. Review existing base roles:
   - **Read:** View code, open issues/PRs
   - **Triage:** Manage issues/PRs without write access
   - **Write:** Push to repository
   - **Maintain:** Manage repository without destructive actions
   - **Admin:** Full control

**Step 2.2:** Create Custom Role - "Release Manager"
1. Click **"Create a role"**
2. **Role name:** `Release Manager`
3. **Description:** `Can create releases and manage tags, but not merge to protected branches`
4. **Base role:** Start from `Write`
5. **Permissions to add:**
   - Create tags
   - Delete tags
   - Create releases
   - Edit releases
   - Delete releases
6. **Permissions to remove:**
   - Push to protected branches (if base includes it)
   - Bypass branch protections
7. Click **"Create role"**

**Step 2.3:** Create Custom Role - "Security Auditor"
1. Click **"Create a role"**
2. **Role name:** `Security Auditor`
3. **Description:** `Read-only access with security alerts visibility`
4. **Base role:** Start from `Read`
5. **Additional permissions:**
   - View security alerts (Dependabot, secret scanning, code scanning)
   - View security advisories
   - Read deployment protection rules
6. Click **"Create role"**

**Step 2.4:** Create Custom Role - "CI/CD Bot"
1. **Role name:** `CI/CD Bot`
2. **Description:** `Automated deployment access without PR merge permissions`
3. **Base role:** Start from `Write`
4. **Permissions:**
   - Read and write repository contents
   - Read and write packages
   - Create deployment statuses
   - Create and update check runs
5. **Permissions to remove:**
   - Create pull requests
   - Merge pull requests
   - Modify repository settings
6. Click **"Create role"**

**Step 2.5:** Assign Custom Role to Team
1. Navigate to repository: `https://github.com/[YOUR-ORG]/[REPO]/settings/access`
2. Click **"Add teams"**
3. Select team: `release-team`
4. **Role:** Select `Release Manager` (custom role)
5. Click **"Add team"**
6. Verify team appears with custom role badge

**Step 2.6:** Assign Custom Role to User
1. In repository access settings
2. Click **"Add people"**
3. Search for user: `security-auditor-bot`
4. **Role:** Select `Security Auditor` (custom role)
5. Click **"Add user"**

---

### Part 3: Organization-Level Permissions Matrix (10 minutes)

**Step 3.1:** Document Current Permissions
Create permissions matrix spreadsheet:

| Team/User | Org Role | Repo Access | Custom Role | Justification |
|-----------|----------|-------------|-------------|---------------|
| engineering | Member | Write (all) | - | Development team |
| platform-team | Member | Admin (infra/*) | - | Infrastructure management |
| security-team | Member | Read (all) | Security Auditor | Security oversight |
| release-team | Member | - | Release Manager | Release management |
| contractors | Member | Read (specific) | - | Limited contractor access |
| managers | Member | Read (all) | - | Code review and oversight |

**Step 3.2:** Implement Least Privilege Review
1. **Audit current access:**
   ```bash
   # Use GitHub CLI to export org members and roles
   gh api /orgs/[YOUR-ORG]/members --paginate > members.json
   ```

2. **Review excessive permissions:**
   - Organization owners: Should be < 5 people
   - Admin access to repos: Only platform/DevOps teams
   - Write access: Only active contributors

**Step 3.3:** Configure Base Repository Permission
1. Navigate to: `https://github.com/organizations/[YOUR-ORG]/settings/member_privileges`
2. **Base permissions:** Set to `Read`
3. **Rationale:** Members must request write access explicitly
4. **Exception:** Can set to `None` for high-security orgs

**Step 3.4:** Configure Outside Collaborators Policy
1. **Outside collaborators:**
   - Contractors, vendors, external contributors
   - Not organization members
2. **Policy:** Require explicit approval for:
   - Write access
   - Access to private repositories
   - Access to internal repositories
3. **Review frequency:** Quarterly

---

### Part 4: Access Reviews and Auditing (5 minutes)

**Step 4.1:** Schedule Quarterly Access Review
1. Create access review process:
   ```
   Quarter: Q1 2026
   Review Date: March 31, 2026
   Owner: Security Team
   
   Process:
   1. Export all org members and roles
   2. Export all team memberships
   3. Export all repository collaborators
   4. Review with team managers
   5. Remove unnecessary access
   6. Document changes
   ```

**Step 4.2:** Export Current Access Data
1. **Organization members:**
   ```bash
   gh api /orgs/[YOUR-ORG]/members \
     --jq '.[] | {login, role}' > org-members.json
   ```

2. **Team memberships:**
   ```bash
   gh api /orgs/[YOUR-ORG]/teams/[TEAM]/members \
     --jq '.[] | {login}' > team-members.json
   ```

3. **Repository access:**
   ```bash
   gh api /repos/[YOUR-ORG]/[REPO]/collaborators \
     --jq '.[] | {login, permissions}' > repo-access.json
   ```

**Step 4.3:** Review and Remediate
1. **Identify stale accounts:**
   - No activity in 90 days
   - Former employees still in org
   - Contractors beyond engagement period

2. **Identify excessive permissions:**
   - Users with admin who don't need it
   - Write access to repositories user doesn't contribute to
   - Organization owners beyond 3-5 people

3. **Remediation actions:**
   - Remove stale accounts
   - Downgrade excessive permissions
   - Convert to outside collaborators where appropriate

**Step 4.4:** Implement Automated Access Reviews
1. Create GitHub Action workflow: `.github/workflows/access-review.yml`
   ```yaml
   name: Quarterly Access Review
   
   on:
     schedule:
       - cron: '0 0 1 */3 *'  # First day of quarter
   
   jobs:
     access-review:
       runs-on: ubuntu-latest
       steps:
         - name: Export organization members
           run: |
             gh api /orgs/${{ github.repository_owner }}/members \
               --jq '.[] | {login, role}' > members.json
         
         - name: Export team memberships
           run: |
             # Export all teams and members
             gh api /orgs/${{ github.repository_owner }}/teams \
               --jq '.[] | .slug' | while read team; do
               gh api /orgs/${{ github.repository_owner }}/teams/$team/members \
                 --jq '.[] | {login}' > team-$team.json
             done
         
         - name: Create access review issue
           run: |
             gh issue create \
               --title "Q$(date +%q) $(date +%Y) Access Review" \
               --body "Quarterly access review required. See attached data." \
               --label "security,access-review" \
               --assignee "@security-team"
         
         - name: Upload access data
           uses: actions/upload-artifact@v3
           with:
             name: access-review-data
             path: |
               members.json
               team-*.json
   ```

---

### Lab 2 Validation Checklist

**Team Synchronization:**
- [ ] Team sync enabled for organization
- [ ] At least 3 teams connected to IdP groups
- [ ] Sync frequency configured appropriately
- [ ] Manual sync tested successfully
- [ ] Sync behavior verified (add/remove members)

**Custom Repository Roles:**
- [ ] At least 2 custom roles created
- [ ] Roles assigned to appropriate teams/users
- [ ] Custom role permissions tested
- [ ] Role documentation created
- [ ] Base roles review completed

**Permissions Matrix:**
- [ ] Organization permissions matrix documented
- [ ] Base repository permission set to Read or None
- [ ] Outside collaborators policy defined
- [ ] Excessive permissions identified
- [ ] Least privilege principles applied

**Access Reviews:**
- [ ] Access review process documented
- [ ] Current access data exported
- [ ] Stale accounts identified
- [ ] Remediation plan created
- [ ] Automated review workflow configured

### Common Troubleshooting

**Issue:** Team sync not working  
**Solution:**
- Verify SAML SSO is configured and active
- Check IdP administrator has granted permissions
- Ensure IdP group name matches exactly (case-sensitive)
- Verify IdP group is not nested (GitHub doesn't support nested groups)
- Re-authorize GitHub app in IdP

**Issue:** Custom role not available in dropdown  
**Solution:**
- Verify you have organization owner permissions
- Check that custom roles are enabled for your plan (Enterprise Cloud required)
- Refresh browser cache
- Verify role was saved successfully

**Issue:** User has wrong permissions after team sync  
**Solution:**
- Check if user is in multiple teams with conflicting permissions (highest wins)
- Verify user's IdP group membership is correct
- Wait for sync cycle to complete (up to 60 minutes)
- Check if user was manually added (overrides sync)

**Issue:** Access review exports incomplete  
**Solution:**
- Verify GitHub CLI is authenticated correctly
- Check organization SSO requirements for API access
- Use `--paginate` flag for large orgs (>100 members)
- Verify token has `admin:org` scope

---

### Best Practices

**Team Structure:**
1. Mirror IdP groups for automatic sync
2. Use parent/child team hierarchy
3. Keep teams focused (< 50 members ideal)
4. Document team purpose and responsibilities
5. Assign team maintainers (not just org owners)

**Custom Roles:**
1. Start with base roles, add/remove as needed
2. Document role purpose and use cases
3. Review role usage quarterly
4. Limit number of custom roles (< 10)
5. Test roles in test repos before production

**Permission Management:**
1. Default to least privilege (Read or None)
2. Grant write access on request with justification
3. Time-bound access for contractors
4. Regular access reviews (quarterly minimum)
5. Automate where possible

**Audit and Compliance:**
1. Enable audit log streaming for real-time monitoring
2. Alert on permission changes (webhooks or Actions)
3. Document all permission exceptions
4. Maintain permissions matrix
5. Annual comprehensive audit

---

### Additional Resources

**Documentation:**
- Team Best Practices: https://docs.github.com/en/organizations/organizing-members-into-teams/best-practices-for-organizations
- Access Management: https://docs.github.com/en/organizations/managing-user-access-to-your-organizations-repositories
- Enterprise Managed Users: https://docs.github.com/en/enterprise-cloud@latest/admin/identity-and-access-management/using-enterprise-managed-users-for-iam

**Tools:**
- GitHub CLI: https://cli.github.com/
- Terraform GitHub Provider: https://registry.terraform.io/providers/integrations/github/latest/docs
- Access Management Scripts: https://github.com/github/platform-samples

---
