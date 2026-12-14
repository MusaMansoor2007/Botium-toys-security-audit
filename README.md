# Botium Toys – Internal Security Audit

**Musa Mansoor** | Google Cybersecurity Professional Certificate portfolio project

Botium Toys is a fictional toy shop with a physical store and an online shop. This is a scenario-based internal audit from the Google Cybersecurity Professional Certificate. I looked at how the business handles customer information, and what would happen if it lost access to its systems or data.

📄 **Full audit report:** [Botium Toys Internal Security Audit.pdf](Botium%20Toys%20Internal%20Security%20Audit.pdf)

## How I did the audit

I started from the scope, goals and risk assessment report, which gave Botium Toys a risk score of **8 out of 10**. I then went through two checklists one row at a time, and used the report to decide whether each item was in place:

- **14 security controls**, covering administrative, technical and physical controls
- **12 compliance practices** across PCI DSS, GDPR and SOC type 1 / SOC type 2

"Yes" means the report gave evidence the control was in place. "No" means there was a gap or not enough evidence that it was fully in place.

## Results at a glance

| Area | In place | Missing |
|---|---|---|
| Security controls | 6 / 14 | 8 / 14 |
| PCI DSS | 0 / 4 | 4 / 4 |
| GDPR | 2 / 4 | 2 / 4 |
| SOC type 1 / SOC type 2 | 2 / 4 | 2 / 4 |

**In place:** password policies, firewall, antivirus software, locks, CCTV, fire detection and prevention.

**Missing:** least privilege, disaster recovery plans, separation of duties, intrusion detection system, backups, monitoring of legacy systems, encryption, password management system.

## What I found and what I'd fix first

**1. Customer and payment data was open to everyone.**

All staff could access internal data, which meant they could see payment details they didn't need for their jobs. None of the PCI DSS practices were met.

→ Give staff access based on their role (least privilege), separate approval from execution for sensitive tasks, and encrypt payment data whenever it is sent or stored.

**2. There was no way to recover.**

There were no backups of critical data and no disaster recovery plan.

→ Back up the most important data, write down the steps for getting systems running again, and do a test restore to check the backups work.

**3. The asset list wasn't good enough.**

If a system went down, the team wouldn't know who looks after it, what data it holds, or how quickly it needs to be back online.

→ Inventory and classify assets and data, assign owners, and rank systems by business impact.

**Also recommended:** strengthen the password policy and enforce it through a central password management system, deploy intrusion detection, and set up a maintenance schedule and escalation procedure for legacy systems.

## What I learned

The password question made me look more closely at what each row was actually asking. I ticked **Yes** for password policies because a policy existed. I still ticked **No** for password management, because the rules were weak and there was no central system to enforce them. A control existing on paper isn't the same as it working.

## Skills demonstrated

- Reviewing audit evidence against a risk assessment
- Assessing administrative, technical and physical security controls
- Checking compliance against PCI DSS, GDPR and SOC type 1 / SOC type 2
- Prioritising fixes by risk and business impact
