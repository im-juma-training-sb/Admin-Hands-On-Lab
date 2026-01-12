## Lab 8: Monitoring, Tracking, and Cost Optimization (60 minutes)

### Objective
Implement comprehensive monitoring of GitHub usage, track metrics and analytics, set up cost tracking and budgets, optimize spending, and configure alerts for usage anomalies.

### Official Documentation
- **GitHub Usage Metrics:** https://docs.github.com/en/enterprise-cloud@latest/billing/managing-billing-for-your-github-account/viewing-your-github-actions-usage
- **GitHub Insights:** https://docs.github.com/en/enterprise-cloud@latest/organizations/collaborating-with-groups-in-organizations/viewing-insights-for-your-organization
- **Billing and Plans:** https://docs.github.com/en/enterprise-cloud@latest/billing/managing-billing-for-your-github-account
- **Actions Usage Reports:** https://docs.github.com/en/enterprise-cloud@latest/billing/managing-billing-for-github-actions/viewing-your-github-actions-usage

### Prerequisites
- Organization owner or billing manager permissions
- GitHub Enterprise Cloud subscription
- Understanding of GitHub pricing model
- Access to billing information

### Part 1: GitHub Actions and Storage Usage Monitoring (15 minutes)

**Step 1.1:** Access Usage Dashboard
1. Navigate to: `https://github.com/organizations/[YOUR-ORG]/settings/billing`
2. Review billing sections:
   - **Plans and usage**
   - **Payment information**
   - **Billing history**
   - **Spending limits**

**Step 1.2:** View GitHub Actions Minutes Usage
1. Click **"Plans and usage"**
2. Scroll to **"GitHub Actions"** section
3. Review metrics:
   - **Minutes used this month:** 15,432 / 50,000
   - **Minutes included:** 50,000
   - **Cost per additional minute:** $0.008 (Linux), $0.016 (Windows), $0.08 (macOS)
   - **Current overage:** $234.56
4. View breakdown by operating system:
   ```
   Linux:   12,450 minutes ($0)
   Windows:  2,100 minutes ($16.80)
   macOS:      882 minutes ($70.56)
   ```

**Step 1.3:** Analyze Actions Usage by Repository
1. Click **"View detailed usage"**
2. Export usage report:
   - Date range: Last 30 days
   - Format: CSV
3. Analyze top consumers:
   ```
   Repository                   Minutes    Cost
   ----------------------------------------
   frontend-app                 3,245     $89.23
   api-gateway                  2,876     $45.67
   mobile-app                   1,923     $78.90
   legacy-system                1,567     $12.34
   ```

**Step 1.4:** Monitor Storage Usage
1. Navigate to **"Git LFS & Storage"** section
2. Review metrics:
   - **Data packs storage:** 145 GB / 150 GB included
   - **Git LFS storage:** 78 GB / 100 GB included
   - **GitHub Packages storage:** 234 GB (overage: $23.40/month)
   - **GitHub Actions artifacts:** 89 GB
3. **Cost breakdown:**
   - Storage: $0.25 per GB/month (over included amounts)
   - Data transfer: $0.50 per GB

**Step 1.5:** Review Copilot Seat Usage
1. Navigate to **"Copilot"** section
2. Review seat metrics:
   - **Total seats:** 100
   - **Assigned seats:** 85
   - **Active users (last 7 days):** 78
   - **Inactive seats:** 7 (wasted cost: $273/month)
   - **Monthly cost:** $3,900 ($39/seat)

**Step 1.6:** Calculate Total Monthly Costs
```
GitHub Enterprise Cloud Base: $21/user/month × 150 users = $3,150
GitHub Actions (overage):                                    $234
Git LFS/Storage (overage):                                    $23
GitHub Packages (overage):                                    $156
GitHub Copilot: $39/seat × 85 seats =                      $3,315
Advanced Security: $49/committer × 120 committers =        $5,880
───────────────────────────────────────────────────────────────
Total Monthly Cost:                                       $12,758
Annual Cost (estimated):                                 $153,096
```

---

### Part 2: Set Up Cost Tracking and Budgets (15 minutes)

**Step 2.1:** Configure Spending Limits
1. Navigate to **"Spending limits"**
2. **GitHub Actions:**
   - Current limit: Unlimited
   - **Set limit:** $500/month
   - **Email notifications:** billing@yourcompany.com
   - **Warning threshold:** 75% ($375)
   - Click **"Update limit"**

3. **GitHub Packages:**
   - **Set limit:** $200/month
   - **Warning threshold:** 80% ($160)
   - Click **"Update limit"**

**Step 2.2:** Configure Email Alerts
1. Navigate to **"Billing emails"**
2. Add notification recipients:
   - Primary: `billing@yourcompany.com`
   - Secondary: `engineering-managers@yourcompany.com`
   - Finance: `finance@yourcompany.com`
3. Configure alert types:
   - **Spending limit reached:** Enabled
   - **Spending limit warning:** Enabled (75%)
   - **Monthly billing report:** Enabled
   - **Payment failures:** Enabled
4. Click **"Update email preferences"**

**Step 2.3:** Create Cost Allocation Tags (Using API)
```bash
# Tag repositories with cost centers for chargeback
gh api /repos/[YOUR-ORG]/frontend-app/topics \
  --method PUT \
  --field names[]='cost-center-engineering' \
  --field names[]='project-web-app'

# Tag with environment
gh api /repos/[YOUR-ORG]/api-gateway/topics \
  --method PUT \
  --field names[]='cost-center-platform' \
  --field names[]='env-production'
```

**Step 2.4:** Create Monthly Budget Report Template
```markdown
# GitHub Monthly Cost Report - [Month Year]

## Summary
- **Total Spend:** $12,758
- **Budget:** $15,000
- **Variance:** -$2,242 (15% under budget)
- **Trend:** ↑ 8% vs last month

## Cost Breakdown
| Category | This Month | Last Month | Change |
|----------|------------|------------|--------|
| Base Licenses | $3,150 | $3,150 | 0% |
| Actions Minutes | $234 | $189 | +24% |
| Storage/LFS | $23 | $18 | +28% |
| Packages | $156 | $134 | +16% |
| Copilot | $3,315 | $3,315 | 0% |
| GHAS | $5,880 | $5,880 | 0% |

## Top 5 Cost Drivers
1. frontend-app: $234 (Actions minutes - macOS builds)
2. mobile-app: $189 (Actions minutes - iOS builds)
3. data-pipeline: $145 (Packages storage)
4. ml-models: $98 (LFS storage)
5. api-gateway: $87 (Actions minutes)

## Optimization Opportunities
1. Reduce macOS runner usage (switch to Linux where possible)
2. Implement artifact cleanup policies (30-day retention)
3. Remove 7 inactive Copilot seats
4. Archive 12 unused packages
5. Enable Actions cache more aggressively

## Action Items
- [ ] Engineering: Optimize CI/CD for frontend-app
- [ ] DevOps: Implement artifact cleanup automation
- [ ] Admin: Remove inactive Copilot seats
- [ ] Finance: Review budget for next quarter
```

**Step 2.5:** Set Up Automated Cost Monitoring (GitHub Actions)
Create `.github/workflows/cost-monitor.yml` in `.github` repo:
```yaml
name: Monthly Cost Monitor

on:
  schedule:
    - cron: '0 9 1 * *'  # 9 AM on first day of month
  workflow_dispatch:

jobs:
  cost-report:
    runs-on: ubuntu-latest
    steps:
      - name: Get Actions usage
        id: actions
        run: |
          USAGE=$(gh api /orgs/${{ github.repository_owner }}/settings/billing/actions \
            --jq '.total_minutes_used')
          echo "minutes=$USAGE" >> $GITHUB_OUTPUT
        env:
          GH_TOKEN: ${{ secrets.ORG_ADMIN_TOKEN }}
      
      - name: Get storage usage
        id: storage
        run: |
          STORAGE=$(gh api /orgs/${{ github.repository_owner }}/settings/billing/shared-storage \
            --jq '.estimated_storage_for_month')
          echo "gb=$STORAGE" >> $GITHUB_OUTPUT
        env:
          GH_TOKEN: ${{ secrets.ORG_ADMIN_TOKEN }}
      
      - name: Calculate costs
        id: costs
        run: |
          ACTIONS_COST=$(echo "${{ steps.actions.outputs.minutes }} * 0.008" | bc)
          STORAGE_COST=$(echo "${{ steps.storage.outputs.gb }} * 0.25" | bc)
          TOTAL=$(echo "$ACTIONS_COST + $STORAGE_COST" | bc)
          echo "total=$TOTAL" >> $GITHUB_OUTPUT
      
      - name: Check budget threshold
        if: steps.costs.outputs.total > 500
        run: |
          echo "::warning::Cost threshold exceeded: \$${{ steps.costs.outputs.total }}"
          # Send alert to Slack/email
      
      - name: Create monthly issue
        run: |
          gh issue create \
            --repo ${{ github.repository }} \
            --title "Monthly Cost Report - $(date +%Y-%m)" \
            --body "Total estimated cost: \$${{ steps.costs.outputs.total }}" \
            --label "cost-tracking,monthly-report" \
            --assignee "@billing-team"
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

---

### Part 3: Cost Optimization Strategies (15 minutes)

**Step 3.1:** Optimize GitHub Actions Minutes
1. **Switch to self-hosted runners for high-volume repos:**
   ```yaml
   jobs:
     build:
       # Before: runs-on: macos-latest ($0.08/min)
       # After: runs-on: [self-hosted, linux] ($0.00)
       runs-on: [self-hosted, linux]
   ```

2. **Use matrix builds efficiently:**
   ```yaml
   # Optimize matrix to reduce unnecessary builds
   strategy:
     matrix:
       os: [ubuntu-latest]  # Remove windows, macos for non-critical tests
       node: [18, 20]  # Reduce versions tested
   ```

3. **Implement concurrency limits:**
   ```yaml
   concurrency:
     group: ${{ github.workflow }}-${{ github.ref }}
     cancel-in-progress: true  # Cancel old runs
   ```

**Step 3.2:** Optimize Storage Costs
1. **Set artifact retention policies:**
   ```bash
   # Configure org-wide artifact retention
   gh api /orgs/[YOUR-ORG]/actions/cache/usage-policy \
     --method PATCH \
     --field retention_period_in_days=30
   ```

2. **Clean up old packages:**
   ```bash
   # List packages
   gh api /orgs/[YOUR-ORG]/packages?package_type=container

   # Delete old versions (keep last 10)
   gh api /user/packages/container/my-app/versions \
     --jq '.[10:] | .[] | .id' | while read id; do
     gh api /user/packages/container/my-app/versions/$id \
       --method DELETE
   done
   ```

3. **Migrate large files to cheaper storage:**
   - Move build artifacts to S3/Azure Blob
   - Use external Docker registry (ECR, ACR)
   - Archive old releases to cold storage

**Step 3.3:** Optimize Copilot Seats
1. **Remove inactive seats:**
   ```bash
   # Get inactive users (no activity in 30 days)
   gh api /orgs/[YOUR-ORG]/copilot/billing/seats \
     --jq '.seats[] | select(.last_activity_at < (now - 2592000)) | .assignee.login'
   ```

2. **Review seat assignments monthly:**
   - Remove seats from users on leave
   - Reassign from low-usage to high-usage users
   - Use team-based assignment for easier management

**Step 3.4:** Optimize GitHub Advanced Security Usage
1. **Review committer count:**
   ```bash
   # Get active committers (last 90 days)
   gh api /orgs/[YOUR-ORG]/settings/billing/advanced-security
   ```

2. **Strategies to reduce costs:**
   - Enable GHAS only for production repos
   - Use dependency scanning without full GHAS
   - Consolidate repositories to reduce committer count
   - Archive old repositories

**Step 3.5:** Implement Cost-Saving Best Practices
1. **Actions:**
   - Use caching aggressively (`actions/cache@v4`)
   - Skip CI for documentation-only changes
   - Run expensive tests only on main branch
   - Use smaller runner sizes when possible

2. **Storage:**
   - Clean up artifacts older than 30 days
   - Use `.artifactignore` to exclude unnecessary files
   - Compress artifacts before upload
   - Delete draft releases

3. **Packages:**
   - Set lifecycle policies (delete after 90 days)
   - Keep only 10 most recent versions
   - Use external registries for large images
   - Enable package cleanup automation

---

### Part 4: Analytics and Reporting (15 minutes)

**Step 4.1:** Access Organization Insights
1. Navigate to: `https://github.com/organizations/[YOUR-ORG]/insights`
2. Review available insights:
   - **Dependency insights:** Vulnerable dependencies
   - **Security insights:** Security alerts trends
   - **Activity insights:** Commits, PRs, issues

**Step 4.2:** Analyze Repository Activity
1. Click **"Repositories"** tab
2. Sort by activity metrics:
   - **Most active:** By commit frequency
   - **Largest:** By repository size
   - **Stale:** No activity in 90+ days
3. Identify candidates for archival

**Step 4.3:** Review Team Productivity Metrics
1. Navigate to **"Teams"** insights
2. Review metrics:
   - **Pull request throughput:** Average time to merge
   - **Code review participation:** % of team members reviewing
   - **Issue closure rate:** Time to close issues
   - **Contribution distribution:** Even vs. concentrated

**Step 4.4:** Export Usage Data for Analysis
```bash
# Export all usage data for last 90 days
gh api /orgs/[YOUR-ORG]/settings/billing/actions \
  --jq '.total_minutes_used' > actions-usage.json

gh api /orgs/[YOUR-ORG]/settings/billing/packages \
  --jq '.total_gigabytes_bandwidth_used' > packages-usage.json

gh api /orgs/[YOUR-ORG]/copilot/billing/seats \
  --jq '.seats[] | {user: .assignee.login, last_activity: .last_activity_at}' \
  > copilot-usage.json
```

**Step 4.5:** Create Executive Dashboard
Use the exported data to create dashboard in BI tool (Tableau, Power BI, Grafana):

```
Key Metrics:
┌─────────────────────────────────────────┐
│ Total Monthly Cost: $12,758             │
│ Budget Utilization: 85%                 │
│ Cost per Developer: $85                 │
│ Cost Trend: ↑ 8% MoM                    │
└─────────────────────────────────────────┘

Cost Distribution:
GHAS: ████████████████████████ 46%
Copilot: ████████████████ 26%
Base: ████████ 25%
Actions: █ 2%
Storage: █ 1%

Optimization Opportunities:
• Remove 7 inactive Copilot seats → $273/month
• Reduce macOS builds → $150/month
• Clean up old artifacts → $50/month
• Archive unused packages → $75/month
Total Potential Savings: $548/month ($6,576/year)
```

**Step 4.6:** Set Up Recurring Reports
1. **Weekly:** Usage alerts for budgets
2. **Monthly:** Detailed cost breakdown by team
3. **Quarterly:** ROI analysis and optimization review
4. **Annually:** Comprehensive cost analysis and planning

---

### Lab 8 Validation Checklist

**Usage Monitoring:**
- [ ] Billing dashboard accessed and reviewed
- [ ] Actions minutes usage analyzed by repository
- [ ] Storage usage monitored (LFS, Packages, Artifacts)
- [ ] Copilot seat usage reviewed for inactive users
- [ ] Total monthly costs calculated accurately

**Budget Management:**
- [ ] Spending limits configured for Actions and Packages
- [ ] Email alerts set up for budget thresholds
- [ ] Cost allocation tags implemented
- [ ] Monthly budget report template created
- [ ] Automated cost monitoring workflow deployed

**Cost Optimization:**
- [ ] Actions optimization strategies identified
- [ ] Storage cleanup policies implemented
- [ ] Inactive Copilot seats removed
- [ ] GHAS usage optimized for active committers
- [ ] Cost-saving best practices documented

**Analytics and Reporting:**
- [ ] Organization insights reviewed
- [ ] Repository activity analyzed
- [ ] Team productivity metrics assessed
- [ ] Usage data exported for analysis
- [ ] Executive dashboard created
- [ ] Recurring reports scheduled

### Common Troubleshooting

**Issue:** Can't access billing information  
**Solution:**
- Verify you have billing manager or owner role
- Check organization permission settings
- Ensure you're logged into correct account
- Contact organization owner for access

**Issue:** Usage metrics don't match expected values  
**Solution:**
- Verify date range selected
- Check timezone differences
- Wait for metrics to update (24-hour delay)
- Review all repositories (including archived)
- Check if usage crossed billing cycle

**Issue:** Spending limit not enforcing  
**Solution:**
- Limits only prevent new jobs, not running ones
- Some usage may complete after limit reached
- Check limit applies to correct service (Actions vs. Packages)
- Verify email notifications are working
- Review usage from previous billing cycle

**Issue:** Can't export usage data via API  
**Solution:**
- Verify token has `admin:org` scope
- Check organization is Enterprise Cloud (required for APIs)
- Ensure SSO authorization for API access
- Use pagination for large datasets
- Check rate limits (5000 requests/hour)

---

### Best Practices

**Cost Management:**
1. Review costs weekly, optimize monthly
2. Set spending limits conservatively
3. Use chargeback to teams based on usage
4. Forecast costs based on team growth
5. Document all optimization efforts

**Monitoring:**
1. Enable all billing email notifications
2. Set up automated cost tracking workflows
3. Export data monthly for trend analysis
4. Create dashboards for leadership visibility
5. Monitor anomalies (sudden spikes)

**Optimization:**
1. Start with highest-cost items (macOS runners)
2. Use self-hosted runners for high-volume repos
3. Implement artifact cleanup automation
4. Review Copilot seat usage monthly
5. Archive unused repositories and packages

**Reporting:**
1. Create consistent monthly reports
2. Show trends over time (not just snapshots)
3. Highlight optimization opportunities
4. Include ROI metrics (value vs. cost)
5. Share with finance and leadership

**Governance:**
1. Establish cost ownership (teams responsible)
2. Require justification for expensive operations
3. Set policies for Actions usage
4. Regular access reviews (remove inactive users)
5. Annual budget planning with buffer

---

### Cost Optimization Checklist

**Quick Wins (Immediate):**
- [ ] Remove inactive Copilot seats
- [ ] Delete old workflow artifacts (>90 days)
- [ ] Cancel duplicate workflow runs
- [ ] Switch Ubuntu for macOS where possible
- [ ] Enable Actions cache in all workflows

**Medium Term (1-3 months):**
- [ ] Set up self-hosted runners for high-volume repos
- [ ] Implement package lifecycle policies
- [ ] Archive stale repositories
- [ ] Optimize Docker layer caching
- [ ] Consolidate similar workflows

**Long Term (3-6 months):**
- [ ] Migrate to self-hosted infrastructure
- [ ] Implement cost allocation by team
- [ ] Create FinOps culture (cost awareness)
- [ ] Negotiate volume discounts with GitHub
- [ ] Evaluate alternative solutions for edge cases

---

### Additional Resources

**Documentation:**
- GitHub Pricing: https://github.com/pricing
- Billing Documentation: https://docs.github.com/en/billing
- Cost Management: https://docs.github.com/en/billing/managing-your-github-billing-settings

**Tools:**
- GitHub CLI for billing: `gh api /orgs/{org}/settings/billing/*`
- Cost tracking scripts: https://github.com/github/platform-samples
- FinOps Foundation: https://www.finops.org/

**Community:**
- GitHub Community Discussions: Cost optimization threads
- GitHub Changelog: Billing updates
- GitHub Blog: Cost management best practices

---
