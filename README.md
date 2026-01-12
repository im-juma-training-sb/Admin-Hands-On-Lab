# GitHub Administration - Hands-On Labs

**Training Duration:** 8-9 hours  
**Target Audience:** GitHub Enterprise Cloud (GHEC) with Enterprise Managed Users (EMU) Administrators  
**Prerequisites:** GitHub Enterprise Cloud with EMU access, Enterprise or Organization owner permissions

---

## Lab Overview

This comprehensive hands-on training covers essential GitHub Enterprise Cloud (EMU) administration tasks through 11 progressive labs:

### Lab 1: Organization Policies and Security Settings (45 minutes)
**File:** [lab-01-organization-policies.md](lab-01-organization-policies.md)

Configure organization-wide security policies, member permissions, and compliance settings as foundational security controls.

**Topics Covered:**
- Member privileges and repository permissions
- Two-factor authentication enforcement
- IP allow lists
- Security managers
- Code security and analysis (Dependabot, CodeQL, secret scanning)

**EMU Compatibility:** ✓ Fully compatible - Enhanced with EMU's centralized identity management

---

### Lab 2: Advanced Team and Permission Management (45 minutes)
**File:** [lab-02-advanced-team-permissions.md](lab-02-advanced-team-permissions.md)

Configure advanced team synchronization with IdP, custom repository roles, and automated access reviews.

**Topics Covered:**
- IdP group sync (Azure AD/Okta)
- Custom repository roles
- Permission matrices and access patterns
- Automated access reviews

**EMU Compatibility:** ✓ Fully compatible - IdP sync is core to EMU architecture

---

### Lab 3: Repository Management and Templates (45 minutes)
**File:** [lab-03-repository-management-templates.md](lab-03-repository-management-templates.md)

Implement repository templates, standardize settings, and establish default community health files.

**Topics Covered:**
- Repository templates creation
- Repository settings configuration
- Collaborator and team access management
- Archiving policies
- Default community health files (.github repository)

**EMU Compatibility:** ✓ Fully compatible - Templates work seamlessly with EMU

---

### Lab 4: Branch Protection and Push Protection Rules (60 minutes)
**File:** [lab-04-branch-protection.md](lab-04-branch-protection.md)

Configure comprehensive branch protection rules and push protection to prevent secrets exposure and enforce code quality standards.

**Topics Covered:**
- Basic branch protection rules
- Push protection (secret scanning)
- Rulesets (organization and repository level)
- Tag protection
- Custom secret patterns

**EMU Compatibility:** ✓ Fully compatible - Enhanced enforcement with EMU's identity controls

---

### Lab 5: GitHub Actions Policies and Security (60 minutes)
**File:** [lab-05-github-actions-security.md](lab-05-github-actions-security.md)

Configure GitHub Actions security policies, workflow permissions, runner management, and Actions usage controls.

**Topics Covered:**
- Actions general policies and allowed actions
- Self-hosted runners security
- Secrets management (organization, environment, OIDC)
- Workflow security best practices
- Required workflows (EMU feature)

**EMU Compatibility:** ✓ Fully compatible - Required workflows available in EMU

---

### Lab 6: GitHub App Installation and Configuration (45 minutes)
**File:** [lab-06-github-app-installation.md](lab-06-github-app-installation.md)

Install and configure GitHub Apps for organization automation, CI/CD integration, and security scanning.

**Topics Covered:**
- Install public GitHub Apps
- Create custom GitHub Apps
- Manage app permissions and access
- Configure app access restrictions

**EMU Compatibility:** ✓ Compatible with considerations - Some apps may require additional EMU permissions

---

### Lab 7: Copilot Enterprise Administration (45 minutes)
**File:** [lab-07-copilot-enterprise-administration.md](lab-07-copilot-enterprise-administration.md)

Configure and manage GitHub Copilot Enterprise, including seat assignments, content exclusions, and usage analytics.

**Topics Covered:**
- Enable Copilot Enterprise
- Seat assignments (team and individual)
- Content exclusions (sensitive repositories)
- Usage analytics and acceptance rates

**EMU Compatibility:** ✓ Fully compatible - Copilot Enterprise designed for EMU environments

---

### Lab 8: Monitoring, Tracking, and Cost Optimization (60 minutes)
**File:** [lab-08-monitoring-cost-optimization.md](lab-08-monitoring-cost-optimization.md)

Implement comprehensive monitoring of GitHub usage, track metrics, set budgets, and optimize spending.

**Topics Covered:**
- GitHub Actions and storage usage monitoring
- Setting budgets and spending limits
- Cost optimization strategies
- Analytics dashboards and reporting
- Automated cost tracking

**EMU Compatibility:** ✓ Fully compatible - Enterprise billing applies to all EMU organizations

---

### Lab 9: Enterprise and Organization Audit Logging (60 minutes)
**File:** [lab-09-enterprise-org-audit-logging.md](lab-09-enterprise-org-audit-logging.md)

Master audit log access at enterprise and organization levels, implement SIEM streaming, and configure compliance reporting.

**Topics Covered:**
- Organization and enterprise audit log access
- Audit log streaming to SIEM (Splunk, Datadog, S3)
- Security monitoring and alerts
- Compliance reporting
- Long-term retention strategies

**EMU Compatibility:** ✓ Fully compatible - Enhanced audit capabilities for EMU compliance

---

### Lab 10: SAML/SSO Configuration (60 minutes)
**File:** [lab-10-saml-sso-configuration.md](lab-10-saml-sso-configuration.md)

Configure SAML single sign-on with identity providers for enterprise authentication and session management.

**Topics Covered:**
- SAML configuration with Okta/Azure AD
- Authentication flow testing
- Session management and MFA
- Recovery codes and emergency access

**EMU Compatibility:** ⚠️ EMU-specific - SAML/OIDC required and managed at enterprise level only

---

### Lab 11: Okta SCIM Provisioning (45 minutes)
**File:** [lab-11-okta-scim-provisioning.md](lab-11-okta-scim-provisioning.md)

Configure SCIM (System for Cross-domain Identity Management) provisioning between Okta and GitHub Enterprise Cloud for automated user and team management.

**Topics Covered:**
- SCIM token generation
- Configure GitHub App in Okta
- User and team provisioning
- Deprovisioning and lifecycle management

**EMU Compatibility:** ⚠️ EMU-specific - SCIM required and configured at enterprise level, manages all EMU users

---

## EMU-Specific Considerations

**What is EMU (Enterprise Managed Users)?**
- Centralized identity and access management through your IdP (Azure AD, Okta, PingFederate)
- All users are managed accounts (username format: `username_shortcode`)
- Authentication exclusively through SAML SSO
- User provisioning and deprovisioning via SCIM
- Enhanced security and compliance controls

**Key Differences from Standard GHEC:**
1. **Authentication:** SAML/OIDC required (Labs 10-11 are foundational for EMU)
2. **User Management:** All users provisioned via SCIM (cannot invite external users)
3. **Repository Visibility:** Private by default, public repos require special approval
4. **External Collaborators:** Limited or disabled based on enterprise policy
5. **IP Allow Lists:** Often required for enhanced security posture
6. **Team Sync:** IdP group sync is the primary method for team management

**Lab Sequencing for EMU:**
- Labs 1-9: Core administration tasks applicable to all EMU environments
- Labs 10-11: EMU foundational requirements (SAML/SCIM) - typically configured once during initial setup

---

## Training Completion

### Final Validation

Complete all lab validation checklists:
- [ ] Lab 1: Organization Policies and Security Settings
- [ ] Lab 2: Advanced Team and Permission Management
- [ ] Lab 3: Repository Management and Templates
- [ ] Lab 4: Branch Protection and Push Protection
- [ ] Lab 5: GitHub Actions Policies and Security
- [ ] Lab 6: GitHub App Installation and Configuration
- [ ] Lab 7: Copilot Enterprise Administration
- [ ] Lab 8: Monitoring, Tracking, and Cost Optimization
- [ ] Lab 9: Enterprise and Organization Audit Logging
- [ ] Lab 10: SAML/SSO Configuration
- [ ] Lab 11: Okta SCIM Provisioning

### Post-Training Action Items

**Immediate (Week 1):**
1. Review and validate SAML/SCIM configuration (EMU requirement)
2. Enable 2FA requirement at enterprise level (EMU best practice)
3. Configure IP allow lists (if required for compliance)
4. Enable secret scanning and push protection across all repositories
5. Review organization member permissions and roles

**Short-term (Weeks 2-4):**
1. Implement custom repository roles for granular access control
2. Create repository templates for standardization
3. Configure organization-level rulesets for branch protection
4. Set up required workflows (EMU feature)
5. Configure Actions policies and approved actions list
6. Enable Copilot Enterprise and assign seats to teams
7. Set up audit log streaming to SIEM

**Long-term (Months 1-3):**
1. Deploy CodeQL across all active repositories
2. Implement cost tracking and optimization workflows
3. Establish quarterly access reviews using audit logs
4. Create compliance reporting dashboards
5. Regular security audits and policy reviews
6. Implement OIDC for cloud provider authentication
7. Optimize GitHub Actions usage and costs

---

## EMU Best Practices

**Identity and Access:**
- Use IdP groups for all team management (never manual)
- Implement least-privilege access with custom roles
- Regular access reviews via audit logs (quarterly minimum)
- Document role assignments and justifications

**Security:**
- Enable all GHAS features (CodeQL, secret scanning, Dependabot)
- Use IP allow lists for sensitive organizations
- Implement required workflows for compliance checks
- Regular security scanning and vulnerability remediation

**Governance:**
- Repository templates for consistency
- Organization-level rulesets for enforcement
- Audit log streaming for compliance
- Cost allocation and optimization tracking

**Operations:**
- Monitor usage and costs monthly
- Automate user lifecycle with SCIM
- Document all configuration changes
- Regular backup of critical configurations

---

## Additional Resources

### Official GitHub Documentation
- [GitHub Enterprise Cloud with EMU](https://docs.github.com/en/enterprise-cloud@latest/admin/identity-and-access-management/using-enterprise-managed-users-for-iam/about-enterprise-managed-users)
- [GitHub Enterprise Admin Guide](https://docs.github.com/en/enterprise-cloud@latest/admin)
- [GitHub Security Best Practices](https://docs.github.com/en/code-security/getting-started/github-security-features)
- [GitHub Actions Security Hardening](https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions)
- [GitHub Advanced Security](https://docs.github.com/en/get-started/learning-about-github/about-github-advanced-security)
- [EMU SCIM Configuration](https://docs.github.com/en/enterprise-cloud@latest/admin/identity-and-access-management/using-enterprise-managed-users-for-iam/configuring-scim-provisioning-for-enterprise-managed-users)
- [REST API Documentation](https://docs.github.com/en/rest)
- [GraphQL API Documentation](https://docs.github.com/en/graphql)

### EMU-Specific Resources
- [EMU Migration Guide](https://docs.github.com/en/enterprise-cloud@latest/admin/identity-and-access-management/using-enterprise-managed-users-for-iam/migrating-your-enterprise-to-a-new-identity-provider-or-tenant)
- [EMU and SAML](https://docs.github.com/en/enterprise-cloud@latest/admin/identity-and-access-management/using-enterprise-managed-users-for-iam/configuring-saml-single-sign-on-for-enterprise-managed-users)
- [EMU Team Synchronization](https://docs.github.com/en/enterprise-cloud@latest/admin/identity-and-access-management/using-enterprise-managed-users-for-iam/managing-team-memberships-with-identity-provider-groups)
- [EMU and IP Allow Lists](https://docs.github.com/en/enterprise-cloud@latest/admin/configuration/configuring-your-enterprise/restricting-network-traffic-to-your-enterprise-with-an-ip-allow-list)

### Learning Resources
- [GitHub Skills (Interactive Learning)](https://skills.github.com)
- [GitHub Training Manual](https://githubtraining.github.io/training-manual/)
- [GitHub Certification](https://examregistration.github.com/)
- [GitHub YouTube Channel](https://www.youtube.com/github)
- [GitHub Enterprise Best Practices](https://resources.github.com/enterprise/best-practices/)

### Security Resources
- [GitHub Security Lab](https://securitylab.github.com)
- [GitHub Security Advisories](https://github.com/advisories)
- [GitHub Security Blog](https://github.blog/category/security/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)

### Third-Party Integration Documentation
- [Okta SCIM Integration](https://help.okta.com/en-us/content/topics/apps/apps-about-scim.htm)
- [Azure AD SAML](https://learn.microsoft.com/en-us/azure/active-directory/saas-apps/github-tutorial)
- [Azure AD SCIM](https://learn.microsoft.com/en-us/azure/active-directory/saas-apps/github-provisioning-tutorial)
- [AWS OIDC](https://aws.amazon.com/blogs/security/use-iam-roles-to-connect-github-actions-to-actions-in-aws/)
- [Terraform GitHub Provider](https://registry.terraform.io/providers/integrations/github/latest/docs)
- [GitHub CLI](https://cli.github.com/manual/)

### SIEM Integration Resources
- [Splunk GitHub App](https://splunkbase.splunk.com/)
- [Datadog GitHub Integration](https://docs.datadoghq.com/integrations/github/)
- [AWS Security Hub](https://aws.amazon.com/security-hub/)
- [Azure Sentinel](https://azure.microsoft.com/en-us/products/microsoft-sentinel/)

### Community and Support
- [GitHub Community Forum](https://github.community)
- [GitHub Community Discussions](https://github.com/orgs/community/discussions)
- [GitHub Status](https://www.githubstatus.com/)
- [GitHub Changelog](https://github.blog/changelog/)
- [GitHub Support](https://support.github.com)
- GitHub Premium Support (Enterprise): Contact your account team

---

## Feedback and Questions

For questions about this training, contact:
- **GitHub Admin Team:** github-admins@yourcompany.com
- **Security Team:** security@yourcompany.com
- **Identity Team:** identity@yourcompany.com
- **Internal Wiki:** https://wiki.yourcompany.com/github-emu-administration

---

**Training Materials Updated:** January 2026  
**Version:** 3.0 - EMU Edition
**Platform:** GitHub Enterprise Cloud with Enterprise Managed Users (EMU)
