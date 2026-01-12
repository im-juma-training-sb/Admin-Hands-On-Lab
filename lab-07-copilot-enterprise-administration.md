## Lab 7: GitHub Copilot Enterprise Administration (45 minutes)

### Objective
Enable and configure GitHub Copilot for your organization, manage seats and assignments, configure content exclusions, and monitor usage analytics.

### Official Documentation
- **GitHub Copilot Enterprise:** https://docs.github.com/en/enterprise-cloud@latest/copilot/github-copilot-enterprise/overview
- **Managing Copilot:** https://docs.github.com/en/enterprise-cloud@latest/copilot/managing-copilot/managing-github-copilot-in-your-organization
- **Copilot Policies:** https://docs.github.com/en/enterprise-cloud@latest/copilot/managing-copilot/managing-policies-for-copilot-in-your-organization
- **Content Exclusions:** https://docs.github.com/en/enterprise-cloud@latest/copilot/managing-copilot/managing-github-copilot-in-your-organization/configuring-content-exclusions-for-github-copilot

### Prerequisites
- Organization owner permissions
- GitHub Copilot Enterprise subscription
- Understanding of intellectual property policies
- Compliance requirements knowledge

### Part 1: Enable GitHub Copilot for Organization (10 minutes)

**Step 1.1:** Access Copilot Settings
1. Navigate to: `https://github.com/organizations/[YOUR-ORG]/settings/copilot`
2. Review available Copilot plans:
   - **Copilot Business:** Code completion, chat in IDE
   - **Copilot Enterprise:** Everything in Business + chat in GitHub.com, docs chat, PR summaries, knowledge bases

**Step 1.2:** Enable Copilot Enterprise
1. Click **"Enable GitHub Copilot"**
2. Select plan: **"Copilot Enterprise"**
3. Review pricing: $39/user/month (as of 2026)
4. Click **"Confirm and enable"**

**Step 1.3:** Configure Organization-Wide Policies
1. **Allow GitHub Copilot to use content:**
   - **Allow suggestions matching public code:** (Enabled/Disabled)
   - Recommendation: **Disable** for organizations with strict IP policies
   - When disabled: Copilot won't suggest code that matches public repositories

2. **GitHub Copilot Chat in the IDE:**
   - **Enable** (allows Copilot chat in VS Code, Visual Studio, etc.)

3. **GitHub Copilot Chat in GitHub.com:**
   - **Enable** (Enterprise feature - chat in pull requests, discussions)

4. **GitHub Copilot Pull Request Summaries:**
   - **Enable** (auto-generates PR descriptions)

5. Click **"Save"**

---

### Part 2: Manage Copilot Seat Assignments (10 minutes)

**Step 2.1:** Assign Seats to Users
1. Navigate to: `https://github.com/organizations/[YOUR-ORG]/settings/copilot/seat_management`
2. **Assignment methods:**
   - **Individual users:** Assign to specific users
   - **Teams:** Assign to entire teams (recommended)
   - **Organization-wide:** Enable for all members

**Step 2.2:** Assign by Team (Recommended)
1. Click **"Add teams"**
2. Select teams to enable:
   - `engineering`
   - `platform-team`
   - `security-team`
3. Click **"Add teams to Copilot"**

**Step 2.3:** Assign Individual Users
1. Click **"Add users"**
2. Search for users:
   - Add managers who need Copilot but aren't on engineering teams
   - Add contractors with temporary access
3. Click **"Add users to Copilot"**

**Step 2.4:** Review Seat Usage
1. View current assignments:
   - **Total seats purchased:** 100
   - **Seats assigned:** 85
   - **Available seats:** 15
2. Monitor usage for budget planning

**Step 2.5:** Remove Seat Assignments
1. To remove access:
   - Select user or team
   - Click **"Remove access"**
   - Confirm removal
2. User will lose Copilot access within 24 hours

---

### Part 3: Configure Content Exclusions (15 minutes)

Content exclusions prevent Copilot from accessing specific files/repositories when generating suggestions.

**Step 3.1:** Navigate to Content Exclusions
1. Go to: `https://github.com/organizations/[YOUR-ORG]/settings/copilot/content_exclusion`
2. Click **"New exclusion"**

**Step 3.2:** Exclude Sensitive Repositories
1. **Exclusion type:** Repository
2. **Select repositories:**
   - `security-credentials` (contains secrets/keys)
   - `customer-data` (contains PII)
   - `legal-documents` (contains confidential agreements)
3. **Effect:** Copilot won't read these repositories when generating suggestions
4. Click **"Save exclusion"**

**Step 3.3:** Exclude by File Path Pattern
1. Click **"New exclusion"**
2. **Exclusion type:** File path pattern
3. **Pattern examples:**
   ```
   **/secrets/**
   **/config/production/**
   **/*.env
   **/*.pem
   **/*.key
   **/customer-data/**
   ```
4. **Scope:** All repositories or specific repositories
5. Click **"Save exclusion"**

**Step 3.4:** Exclude Third-Party Code
1. Common exclusions for vendor code:
   ```
   **/node_modules/**
   **/vendor/**
   **/third-party/**
   **/lib/external/**
   ```
2. Prevents Copilot from learning from dependencies

**Step 3.5:** Test Content Exclusions
1. Open excluded file in IDE
2. Attempt to use Copilot
3. Expected behavior: Copilot shows message "Content excluded by organization policy"
4. Verify exclusions are working correctly

---

### Part 4: Monitor Usage and Analytics (10 minutes)

**Step 4.1:** Access Copilot Insights
1. Navigate to: `https://github.com/organizations/[YOUR-ORG]/settings/copilot/insights`
2. Available metrics (Enterprise only):
   - **Acceptance rate:** % of suggestions accepted
   - **Active users:** Users actively using Copilot
   - **Languages:** Most popular programming languages
   - **Time saved:** Estimated productivity gains

**Step 4.2:** Review Usage Metrics
1. **Acceptance Rate Dashboard:**
   - Overall acceptance rate: 35-45% is typical
   - By language: JavaScript (40%), Python (38%), Java (32%)
   - Trend over time

2. **Active Users:**
   - Daily active users: 45/85 assigned seats
   - Weekly active users: 78/85
   - Identify unused seats for reallocation

3. **Suggestions Metrics:**
   - Total suggestions shown: 12,450 (last 30 days)
   - Suggestions accepted: 4,823
   - Lines of code suggested: 89,342

**Step 4.3:** Export Usage Data
1. Click **"Export data"**
2. Select date range: Last 90 days
3. Format: CSV or JSON
4. Use for:
   - Budget justification
   - ROI analysis
   - Seat optimization

**Step 4.4:** Set Up Usage Alerts
1. Configure notifications:
   - Alert when seat usage > 90%
   - Alert when acceptance rate drops < 25%
   - Weekly usage summary emails
2. Recipients: Engineering managers, Finance

---

### Lab 7 Validation Checklist

**Copilot Enablement:**
- [ ] Copilot Enterprise enabled for organization
- [ ] Organization-wide policies configured
- [ ] Public code matching policy set appropriately
- [ ] Copilot Chat enabled (IDE and GitHub.com)
- [ ] PR summaries feature enabled

**Seat Management:**
- [ ] Teams assigned to Copilot
- [ ] Individual users assigned as needed
- [ ] Seat usage reviewed and optimized
- [ ] Process documented for adding/removing seats
- [ ] Budget tracking in place

**Content Exclusions:**
- [ ] Sensitive repositories excluded
- [ ] File path patterns configured for secrets
- [ ] Third-party code excluded (node_modules, vendor)
- [ ] Exclusions tested and verified working
- [ ] Exclusion policy documented

**Usage Monitoring:**
- [ ] Copilot Insights dashboard reviewed
- [ ] Acceptance rate metrics analyzed
- [ ] Active user statistics tracked
- [ ] Usage data exported for reporting
- [ ] Usage alerts configured

### Common Troubleshooting

**Issue:** Users can't access Copilot after seat assignment  
**Solution:**
- Verify user has accepted organization invitation
- Check user has installed Copilot extension in IDE
- Ensure user is logged into correct GitHub account
- Wait up to 24 hours for seat assignment to propagate
- Verify organization SSO requirements met

**Issue:** Copilot suggesting code from excluded repositories  
**Solution:**
- Verify exclusion pattern syntax is correct
- Check exclusion scope (all repos vs specific repos)
- Clear IDE cache and restart
- Wait up to 1 hour for exclusion changes to take effect
- Report to GitHub Support if persists

**Issue:** Low acceptance rate organization-wide  
**Solution:**
- Survey developers on Copilot usefulness
- Verify IDE extension is up to date
- Check if content exclusions are too broad
- Provide training on effective Copilot usage
- Review language support (some languages have lower rates)

**Issue:** High seat costs with low utilization  
**Solution:**
- Review active user metrics (last 30 days)
- Remove seats from inactive users
- Reassign seats to teams with higher demand
- Consider switching inactive users to Copilot Individual
- Implement seat rotation policy

---

### Best Practices

**Seat Management:**
1. Assign by teams, not individuals (easier to manage)
2. Review seat usage monthly
3. Remove inactive users after 30 days of no use
4. Keep 10-15% buffer for new hires
5. Track seat costs per team for chargeback

**Content Exclusions:**
1. Start with broad exclusions (secrets, credentials)
2. Gather developer feedback on over-blocking
3. Refine patterns based on feedback
4. Document all exclusions with rationale
5. Review exclusions quarterly

**Compliance and Security:**
1. Review Copilot's data usage: https://docs.github.com/en/copilot/overview-of-github-copilot/about-github-copilot-for-business#data-usage
2. Copilot does NOT store your code (with Business/Enterprise)
3. Suggestions are generated in real-time, not stored
4. Telemetry is pseudonymous and aggregated
5. Configure exclusions for regulated data (HIPAA, PCI, etc.)

**Adoption and Training:**
1. Provide onboarding sessions for new Copilot users
2. Share best practices (how to write good prompts)
3. Celebrate wins (code reviews showing Copilot usage)
4. Create internal champions program
5. Gather feedback regularly

---

### Additional Resources

**Documentation:**
- Copilot Trust Center: https://resources.github.com/copilot-trust-center/
- Copilot FAQ: https://github.com/features/copilot#faq
- Copilot for Business vs Enterprise: https://docs.github.com/en/copilot/about-github-copilot/subscription-plans-for-github-copilot

**Training:**
- GitHub Copilot Training: https://skills.github.com/collections/copilot
- Effective Prompting Guide: https://github.blog/developer-skills/github/how-to-write-better-prompts-for-github-copilot/
- Copilot in VS Code: https://code.visualstudio.com/docs/copilot/overview

**Community:**
- Copilot Discussions: https://github.com/orgs/community/discussions/categories/copilot
- Copilot Feedback: Provide feedback directly in IDE

---
