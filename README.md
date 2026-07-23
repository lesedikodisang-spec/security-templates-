# security-templates-
# Security Templates & Incident Response Playbooks

**Purpose**: A collection of reusable cybersecurity policy templates, incident response playbooks, 
and access control frameworks designed for small-to-medium businesses.

---

## 📚 Table of Contents
1. [Incident Response Plan](#-incident-response-plan)
2. [Access Control Policy](#-access-control-policy)
3. [How to Use These Templates](#-how-to-use-these-templates)
4. [Contributing](#-contributing)
5. [Disclaimer](#-disclaimer)

---

## 📄 Incident Response Plan

### Phase 1: Preparation
- Assign roles: Incident Commander, Communications Lead, Technical Lead.
- Establish communication channels (Slack, Signal, or email tree).
- Maintain an up-to-date asset inventory.

### Phase 2: Detection & Analysis
- Monitor SIEM alerts, EDR logs, and user reports.
- Categorize severity: P0 (Critical) to P3 (Low).
- Document all findings in a shared incident log.

### Phase 3: Containment
- **Short-term**: Isolate affected systems (network segmentation, firewall rules).
- **Long-term**: Apply patches, reset credentials, and update indicators of compromise (IoCs).

### Phase 4: Eradication
- Remove malware, backdoors, or unauthorized access points.
- Rebuild compromised systems from clean images.

### Phase 5: Recovery
- Restore data from verified backups.
- Monitor for recurrence for 30 days post-incident.

### Phase 6: Lessons Learned
- Conduct a post-incident review within 7 days.
- Update playbooks based on gaps identified.

---

## 🔒 Access Control Policy

### Core Principles
- **Least Privilege**: Users get minimum access needed for their role.
- **Separation of Duties**: No single person controls an entire critical process.
- **Mandatory MFA**: All admin accounts, remote access, and critical systems.

### Quarterly Reviews
- Audit user access lists every 3 months.
- Revoke access for terminated employees within 24 hours.
- Document all exceptions with manager approval.

---

## 📌 How to Use These Templates
1. Copy the content into your company's policy management system (e.g., Confluence, SharePoint).
2. Customize role names, contact details, and SLA times.
3. Review with legal and compliance teams before publishing.

---

## 🤝 Contributing
Have a template to share? Open a Pull Request or file an Issue with your suggestion.

---

## ⚠️ Disclaimer
These templates are for **educational and informational purposes only**. 
They do not constitute legal or professional advice. Always consult with your organization's legal and compliance teams.
