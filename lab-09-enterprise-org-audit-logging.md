## Lab 9: Enterprise and Organization Audit Logging (60 minutes)

### Objective
Master audit log access and analysis at both enterprise and organization levels, implement audit log streaming to SIEM systems, configure compliance reporting, and set up alerts for security events.

### Official Documentation
- **Audit Log Overview:** https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/about-the-audit-log-for-your-enterprise
- **Audit Log Events:** https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/audit-log-events-for-your-enterprise
- **Audit Log Streaming:** https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/streaming-the-audit-log-for-your-enterprise
- **Audit Log API:** https://docs.github.com/en/rest/orgs/orgs#get-the-audit-log-for-an-organization

### Prerequisites
- Enterprise owner or organization owner permissions
- GitHub Enterprise Cloud subscription
- Understanding of security and compliance requirements
- Access to SIEM system (Splunk, Datadog, etc.) for streaming

### Part 1: Organization-Level Audit Log Access (15 minutes)

**Step 1.1:** Access Organization Audit Log
1. Navigate to: `https://github.com/organizations/[YOUR-ORG]/settings/audit-log`
2. Review audit log interface:
   - **Search bar:** Filter by event types
   - **Date range:** Default last 90 days
   - **Export:** Download as CSV or JSON
   - **Events:** Real-time activity stream

**Step 1.2:** Understand Audit Log Events
Common event categories:
```
Authentication & Access:
- oauth_authorization.create/destroy
- org.add_member / org.remove_member
- org.invite_member / org.cancel_invitation
- team.add_member / team.remove_member

Repository Management:
- repo.create / repo.destroy / repo.archive
- repo.transfer / repo.rename
- repo.access / repo.config

Security Events:
- protected_branch.create / protected_branch.destroy
- secret_scanning.alert
- secret_scanning_alert.resolved
- advanced_security.enable / advanced_security.disable

SAML/SSO:
- sso.signin / sso.signout
- sso.link / sso.unlink

GitHub Actions:
- workflows.approve_workflow_job
- workflows.cancel_workflow_run
- self_hosted_runner.create / self_hosted_runner.destroy

Admin Actions:
- org.update_member
- org_credential_authorization.grant / revoke
- integration_installation.create / destroy
```

**Step 1.3:** Search and Filter Audit Logs
1. **Search by action:**
   ```
   action:repo.destroy
   ```

2. **Search by actor (user):**
   ```
   actor:johndoe
   ```

3. **Search by repository:**
   ```
   repo:my-org/my-repo
   ```

4. **Combine filters:**
   ```
   action:org.remove_member actor:admin-user created:2026-01-01..2026-01-12
   ```

5. **Search for security events:**
   ```
   action:protected_branch.destroy OR action:secret_scanning.alert
   ```

**Step 1.4:** Export Audit Log Data
1. Set date range: Last 30 days
2. Apply filters (if needed)
3. Click **"Export"**
4. Select format:
   - **CSV:** For Excel/spreadsheet analysis
   - **JSON:** For programmatic analysis
5. Download completes → Save to secure location

**Step 1.5:** Analyze Common Audit Patterns
Review and investigate:

1. **Unexpected member removals:**
   ```
   action:org.remove_member
   ```
   - Who was removed?
   - Who performed the action?
   - Was it during business hours?

2. **Repository deletions:**
   ```
   action:repo.destroy
   ```
   - Which repo was deleted?
   - Was backup created?
   - Was it authorized?

3. **Permission changes:**
   ```
   action:org.update_member_repository_permission
   ```
   - What permissions changed?
   - From what to what?
   - Business justification?

4. **Failed authentication attempts:**
   ```
   action:sso.signin_failed
   ```
   - Multiple failures from same user?
   - Potential credential compromise?
   - Geographic anomaly?

---

### Part 2: Enterprise-Level Audit Log Access (15 minutes)

**Step 2.1:** Access Enterprise Audit Log
1. Navigate to: `https://github.com/enterprises/[YOUR-ENTERPRISE]/settings/audit-log`
2. **Note:** Enterprise audit log includes:
   - All events from all organizations in enterprise
   - Enterprise-level management actions
   - Cross-organization activities
   - Enterprise billing events

**Step 2.2:** Enterprise-Specific Events
```
Enterprise Management:
- enterprise.create_organization
- enterprise.remove_organization
- enterprise.config.enable_saml
- enterprise.config.disable_saml

Enterprise Members:
- enterprise.add_billing_manager
- enterprise.remove_billing_manager
- enterprise_user.add_member
- enterprise_user.remove_member

Enterprise Policies:
- enterprise.enable_actions
- enterprise.disable_actions
- enterprise.update_actions_retention
- enterprise.update_actions_permissions

Licensing:
- enterprise.purchase_copilot_seat
- enterprise.cancel_copilot_seat
- enterprise.purchase_advanced_security_license

GitHub Connect (GHES):
- enterprise.github_connect_enabled
- enterprise.github_connect_disabled
```

**Step 2.3:** Cross-Organization Analysis
1. **Search across all orgs:**
   ```
   action:repo.destroy
   ```
   Shows all repository deletions across enterprise

2. **Identify policy violations:**
   ```
   action:protected_branch.destroy
   ```
   Find who's removing branch protections

3. **Track license usage:**
   ```
   action:enterprise.purchase_copilot_seat OR action:enterprise.cancel_copilot_seat
   ```

**Step 2.4:** Compliance Reporting Queries
Create saved searches for compliance:

1. **SOC 2 - Access Review:**
   ```
   action:org.add_member OR action:org.remove_member OR action:org.update_member
   created:>2025-12-01
   ```

2. **GDPR - Data Access:**
   ```
   action:user.* created:>2025-12-01
   ```

3. **PCI - Repository Access:**
   ```
   repo:payment-* action:repo.access created:>2025-12-01
   ```

4. **SOX - Privileged Actions:**
   ```
   action:org.update_member actor:admin-* created:>2025-12-01
   ```

---

### Part 3: Audit Log Streaming to SIEM (20 minutes)

**Step 3.1:** Configure Audit Log Streaming
1. Navigate to: `https://github.com/enterprises/[YOUR-ENTERPRISE]/settings/audit-log/stream`
2. Click **"New stream"**
3. Select streaming destination:
   - Amazon S3
   - Azure Event Hubs
   - Splunk
   - Datadog
   - Google Cloud Storage

**Step 3.2:** Set Up Splunk Stream (Example)
1. **Stream name:** `Enterprise Audit Logs - Splunk`
2. **Endpoint:** `https://http-inputs-[your-splunk].splunkcloud.com/services/collector/event`
3. **HEC Token:** Paste Splunk HTTP Event Collector token
4. **Verification:**
   - GitHub sends test event
   - Verify received in Splunk
5. Click **"Create stream"**

**Step 3.3:** Set Up Datadog Stream (Example)
1. **Stream name:** `Org Audit Logs - Datadog`
2. **API URL:** `https://http-intake.logs.datadoghq.com/api/v2/logs`
3. **API Key:** Paste Datadog API key
4. **Tags (optional):**
   ```json
   {
     "source": "github",
     "service": "audit-log",
     "env": "production"
   }
   ```
5. Click **"Create stream"**

**Step 3.4:** Set Up Amazon S3 Stream
1. **Stream name:** `Audit Logs - S3 Archive`
2. **S3 bucket:** `s3://github-audit-logs-[your-org]`
3. **AWS region:** `us-east-1`
4. **IAM role ARN:** `arn:aws:iam::123456789012:role/GitHubAuditLogStream`
5. **Prefix (optional):** `audit-logs/year=%Y/month=%m/day=%d/`
6. Click **"Create stream"**

**Step 3.5:** Configure IAM Policy for S3 Streaming
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:PutObjectAcl"
      ],
      "Resource": "arn:aws:s3:::github-audit-logs-[your-org]/*"
    },
    {
      "Effect": "Allow",
      "Action": "s3:GetBucketLocation",
      "Resource": "arn:aws:s3:::github-audit-logs-[your-org]"
    }
  ]
}
```

Trust policy:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "audit-log.githubusercontent.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

**Step 3.6:** Verify Streaming
1. Perform test action in GitHub:
   ```bash
   # Create and delete a test repository
   gh repo create test-audit-stream --private
   gh repo delete test-audit-stream --yes
   ```

2. Check SIEM for events (may take 5-10 minutes):
   - Search for `action:repo.create` and `action:repo.destroy`
   - Verify all fields populated correctly
   - Check timestamp accuracy

---

### Part 4: Security Monitoring and Alerts (10 minutes)

**Step 4.1:** Create Security Alerts in SIEM (Splunk Example)
```spl
# Alert: Multiple failed authentication attempts
index=github_audit action="sso.signin_failed"
| stats count by actor
| where count > 5
| eval alert_message="Multiple failed login attempts detected for user: " . actor

# Alert: Repository deletion
index=github_audit action="repo.destroy"
| eval alert_message="Repository deleted: " . repo . " by " . actor

# Alert: Branch protection removal
index=github_audit action="protected_branch.destroy"
| eval alert_message="Branch protection removed from: " . repo . " by " . actor

# Alert: Organization member with admin permissions added
index=github_audit action="org.add_member" permission="admin"
| eval alert_message="Admin member added: " . user . " by " . actor

# Alert: Secrets scanning alert
index=github_audit action="secret_scanning.alert"
| eval alert_message="Secret detected in: " . repo . " - Type: " . secret_type
```

**Step 4.2:** Set Up GitHub Actions for Audit Monitoring
Create `.github/workflows/audit-monitor.yml`:
```yaml
name: Audit Log Monitor

on:
  schedule:
    - cron: '*/15 * * * *'  # Every 15 minutes
  workflow_dispatch:

jobs:
  check-audit-log:
    runs-on: ubuntu-latest
    steps:
      - name: Get recent audit events
        id: audit
        run: |
          # Get audit events from last 15 minutes
          EVENTS=$(gh api /orgs/${{ github.repository_owner }}/audit-log \
            --jq '.[] | select(.created_at > (now - 900))')
          echo "$EVENTS" > recent_events.json
        env:
          GH_TOKEN: ${{ secrets.ORG_ADMIN_TOKEN }}
      
      - name: Check for critical events
        run: |
          # Check for dangerous actions
          CRITICAL=$(jq -r '.[] | select(.action | 
            test("repo.destroy|protected_branch.destroy|org.remove_member"))' \
            recent_events.json)
          
          if [ ! -z "$CRITICAL" ]; then
            echo "::warning::Critical security events detected!"
            echo "$CRITICAL"
            # Send to Slack/PagerDuty
          fi
      
      - name: Alert on failed logins
        run: |
          FAILED=$(jq -r '[.[] | select(.action == "sso.signin_failed")] | length' \
            recent_events.json)
          
          if [ "$FAILED" -gt 5 ]; then
            echo "::error::Multiple failed login attempts: $FAILED"
            # Trigger incident response
          fi
```

**Step 4.3:** Create Compliance Dashboard
Build dashboard in SIEM showing:

```
Security Posture Dashboard
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Last 24 Hours Summary:
┌─────────────────────────────────────┐
│ Failed Logins: 23                   │
│ Repo Deletions: 2                   │
│ Member Changes: 8                   │
│ Secret Alerts: 5                    │
│ Policy Violations: 1                │
└─────────────────────────────────────┘

Top Actors (Last 7 Days):
admin-user: 234 actions
deploy-bot: 189 actions
security-team: 145 actions

High-Risk Events (Last 30 Days):
■ Branch protection removed: 3
■ Admin added: 2
■ Repository deleted: 5
■ SAML disabled: 0
■ IP allow list modified: 1

Compliance Metrics:
Access Review Completion: 98%
2FA Enforcement: 100%
Branch Protection Coverage: 95%
Secret Scanning Coverage: 100%
```

---

### Part 5: Retention and Compliance (10 minutes)

**Step 5.1:** Understand Audit Log Retention
1. **Organization audit log:** 180 days (6 months)
2. **Enterprise audit log:** 180 days (6 months)
3. **Audit log streaming:** Unlimited (stored in your system)

**Step 5.2:** Implement Long-Term Retention
For compliance requiring >180 days:

1. **Enable audit log streaming to S3/Azure:**
   - Automatically archives all events
   - Retain for required period (7 years for SOX)
   - Encrypted at rest
   - Immutable storage option

2. **Create archival process:**
   ```bash
   # Monthly export script
   #!/bin/bash
   MONTH=$(date -d "last month" +%Y-%m)
   
   gh api "/orgs/[YOUR-ORG]/audit-log?per_page=100" \
     --paginate \
     --jq '.[] | select(.created_at | startswith("'$MONTH'"))' \
     > audit-log-$MONTH.json
   
   # Upload to long-term storage
   aws s3 cp audit-log-$MONTH.json \
     s3://compliance-archives/github/audit-logs/$MONTH/ \
     --storage-class GLACIER
   ```

**Step 5.3:** Configure S3 Lifecycle Policies
```json
{
  "Rules": [
    {
      "Id": "ArchiveAuditLogs",
      "Status": "Enabled",
      "Transitions": [
        {
          "Days": 90,
          "StorageClass": "STANDARD_IA"
        },
        {
          "Days": 365,
          "StorageClass": "GLACIER"
        },
        {
          "Days": 2555,
          "StorageClass": "DEEP_ARCHIVE"
        }
      ],
      "Expiration": {
        "Days": 2920
      }
    }
  ]
}
```

**Step 5.4:** Create Compliance Report Template
```markdown
# GitHub Audit Log Compliance Report
**Period:** Q4 2025  
**Prepared:** January 12, 2026  
**Prepared by:** Security Team

## Executive Summary
- Total events logged: 125,439
- Security incidents: 3 (all resolved)
- Policy violations: 7 (all addressed)
- Compliance status: ✓ Compliant

## Access Control Audit
| Metric | Count | Status |
|--------|-------|--------|
| Member additions | 23 | ✓ Approved |
| Member removals | 18 | ✓ Documented |
| Permission changes | 67 | ✓ Justified |
| Admin grants | 2 | ✓ Reviewed |

## Security Events
| Event | Count | Resolution |
|-------|-------|------------|
| Failed logins | 234 | Normal variance |
| Secret alerts | 45 | All resolved |
| Branch protection changes | 12 | Policy compliant |
| Repo deletions | 8 | Documented |

## Regulatory Compliance
- **SOC 2:** ✓ All access changes logged
- **GDPR:** ✓ Data access auditable
- **SOX:** ✓ Financial system access tracked
- **HIPAA:** ✓ PHI repository access logged

## Recommendations
1. Increase monitoring frequency for admin actions
2. Implement automated alerting for policy violations
3. Quarterly access review process formalized
4. Update incident response playbook

## Attestation
I certify that this audit log report accurately represents
GitHub activity for the specified period.

Signed: _________________  
Date: January 12, 2026
```

---

### Lab 9 Validation Checklist

**Organization Audit Logs:**
- [ ] Audit log accessed at organization level
- [ ] Common audit events understood
- [ ] Search and filter queries created
- [ ] Audit log data exported successfully
- [ ] Security patterns identified and analyzed

**Enterprise Audit Logs:**
- [ ] Audit log accessed at enterprise level
- [ ] Enterprise-specific events reviewed
- [ ] Cross-organization queries executed
- [ ] Compliance queries created and saved
- [ ] Enterprise-wide analysis performed

**Audit Log Streaming:**
- [ ] SIEM destination configured (S3/Splunk/Datadog)
- [ ] Stream created and verified
- [ ] IAM policies configured (if AWS)
- [ ] Test events successfully streamed
- [ ] Streaming monitored and confirmed working

**Security Monitoring:**
- [ ] Security alerts created in SIEM
- [ ] GitHub Actions monitoring workflow deployed
- [ ] Compliance dashboard created
- [ ] Alert thresholds configured
- [ ] Incident response procedures documented

**Retention and Compliance:**
- [ ] Retention requirements documented
- [ ] Long-term archival process implemented
- [ ] S3 lifecycle policies configured (if applicable)
- [ ] Compliance report template created
- [ ] Monthly/quarterly reporting scheduled

### Common Troubleshooting

**Issue:** Can't access audit log  
**Solution:**
- Verify organization owner or billing manager role
- Check enterprise member has enterprise owner role
- Ensure not using personal account
- Check organization/enterprise settings allow audit access

**Issue:** Audit log events missing  
**Solution:**
- Check date range filter
- Verify event type is supported (not all actions logged)
- Wait up to 24 hours for events to appear
- Check if event was at different scope (org vs. enterprise)
- Verify SAML/SSO session hasn't expired

**Issue:** Audit log streaming not working  
**Solution:**
- Verify endpoint URL is correct
- Check authentication credentials (API key, token)
- Ensure IAM role has correct permissions (S3)
- Test endpoint manually (curl/postman)
- Check network connectivity/firewall rules
- Review GitHub's IP ranges for allowlisting

**Issue:** API rate limiting when exporting large logs  
**Solution:**
- Use pagination properly (`--paginate` in gh CLI)
- Implement exponential backoff
- Split exports by smaller time ranges
- Use streaming instead of API exports
- Verify authenticated requests (higher rate limit)

---

### Best Practices

**Audit Log Management:**
1. Review audit logs daily for security events
2. Export monthly for long-term retention
3. Use streaming for real-time monitoring
4. Document all high-risk events
5. Maintain chain of custody for compliance

**Security Monitoring:**
1. Alert on critical events immediately
2. Establish baseline for normal activity
3. Investigate anomalies promptly
4. Automate common queries
5. Integrate with incident response process

**Compliance:**
1. Map audit events to compliance requirements
2. Maintain retention per regulatory needs (7+ years)
3. Regular access reviews using audit data
4. Document audit review processes
5. Annual audit of audit processes

**SIEM Integration:**
1. Stream all events, filter in SIEM
2. Enrich with context (IP geolocation, user roles)
3. Correlate with other security logs
4. Create dashboards for different audiences
5. Regular review of alert effectiveness

**Access Control:**
1. Limit audit log access to security team
2. Log all audit log access (meta-audit)
3. Use service accounts for streaming
4. Rotate streaming credentials quarterly
5. Review who has audit access monthly

---

### Audit Event Priority Matrix

**Critical (Immediate Alert):**
- `org.remove_billing_manager`
- `enterprise.config.disable_saml`
- `repo.destroy` (on production repos)
- `protected_branch.destroy`
- Multiple `sso.signin_failed` from same user

**High (Review within 24 hours):**
- `org.add_member` with admin
- `repo.transfer`
- `integration_installation.create`
- `org.update_member_repository_permission` (to admin)

**Medium (Review within week):**
- `org.add_member`
- `team.add_member`
- `repo.access` (unusual patterns)
- `workflow.approve_workflow_job`

**Low (Monthly review):**
- `repo.create`
- `team.create`
- Normal `sso.signin` events
- `pull_request.merge`

---

### Additional Resources

**Documentation:**
- Audit Log Events Reference: https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/audit-log-events-for-your-enterprise
- Audit Log API: https://docs.github.com/en/rest/orgs/orgs#get-the-audit-log-for-an-organization
- Streaming Setup Guides: https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/streaming-the-audit-log-for-your-enterprise

**Tools:**
- Audit Log Analysis Scripts: https://github.com/github/platform-samples
- SIEM Connectors: Check with your SIEM vendor
- gh CLI: `gh api /orgs/{org}/audit-log`

**Compliance Frameworks:**
- SOC 2: https://www.aicpa.org/soc4so
- ISO 27001: https://www.iso.org/isoiec-27001-information-security.html
- NIST: https://www.nist.gov/cyberframework

---
