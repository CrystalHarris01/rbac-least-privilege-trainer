# RBAC Least Privilege Access Trainer

**Live Demo:** https://access-control-trainer.replit.app  
**Portfolio Category:** Cybersecurity | GRC | IAM | RBAC | Least Privilege | Access Control

## Overview

RBAC Least Privilege Access Trainer is an interactive GRC-focused training simulator designed to help new hires, help desk technicians, junior system administrators, IAM analysts, and cybersecurity students understand the impact of access-control decisions before they make mistakes in a real environment.

The project simulates an Active Directory-style access management console using fictional users, departments, roles, access groups, scenarios, warnings, and audit logs. It is not connected to any real directory, identity provider, company system, or production environment.

The purpose of this project is to show how access governance can be taught through hands-on simulation instead of only through policy documents.

## Problem This Project Solves

Access-control mistakes can create serious security and compliance risk. A new administrator may accidentally:

- Over-provision a user
- Leave access active after termination
- Assign privileged access without justification
- Reset MFA without proper identity verification
- Grant access outside a user’s job function
- Forget to set expiration dates for contractors or temporary access
- Fail to document access changes for audit evidence

This simulator gives users a safe environment to practice those decisions before making changes in a real system.

## Core Concept

The app uses two modes:

### Training Mode

Training Mode displays safety prompts before sensitive or risky access changes are applied.

Example prompt:

> Are you sure you want to assign this user to Privileged Admins?

The prompt explains:

- What the action means
- What will happen if the change is applied
- Why the action may create risk
- How the action relates to least privilege
- What audit evidence should exist
- Common mistakes to avoid
- Safer recommended alternatives

### Regular Mode

Regular Mode simulates a normal administrative workflow with fewer training prompts. Audit logging still occurs so users can see that access changes should remain traceable even when warnings are minimized.

## Key Features

- Simulated Active Directory-style user directory
- 25 fictional default user accounts
- Ability to generate additional simulated users up to 100
- Custom user account creation
- Departments, roles, and access groups
- Role-Based Access Control training
- Least privilege decision guidance
- Training Mode confirmation prompts
- Regular Mode workflow
- Scenario-based access-control exercises
- Risk-based warnings for unsafe decisions
- Simulated audit logging
- CSV export for audit evidence review
- Policy reference section
- Quiz/checkpoint learning mode
- Dark cybersecurity/GRC visual design

## Example Scenarios

The simulator includes realistic access-management scenarios such as:

- Employee termination
- Employee transfer or promotion
- Vacation or temporary leave access changes
- Contractor access expiration
- Password reset
- Password policy update
- MFA reset
- Temporary privilege escalation
- IP lease renewal
- IP reservation
- IP allow/block rule
- VPN access request
- Shared drive access request
- Admin role assignment
- Break-glass emergency access review

## GRC and IAM Concepts Demonstrated

This project demonstrates understanding of:

- Role-Based Access Control (RBAC)
- Least Privilege
- Identity and Access Management (IAM)
- Joiner-Mover-Leaver workflows
- Access reviews
- Privileged Access Management (PAM)
- Separation of duties
- MFA governance
- Password policy controls
- Audit evidence
- Change documentation
- Risk-based access decisions
- Security awareness training

## Example Risky Actions Flagged

The app is designed to warn users about risky actions such as:

- Assigning privileged admin access to an intern
- Keeping a terminated employee account active
- Resetting MFA without verifying identity
- Giving Finance shared-drive access to unrelated departments
- Assigning permanent admin access instead of temporary access
- Leaving contractor access without an expiration date
- Disabling password requirements without policy justification

## Portfolio Value

This project supports cybersecurity, GRC, IAM, and cloud security portfolio development. It shows the ability to translate security governance principles into a practical training tool that can explain real-world access-control risk.

Rather than only describing RBAC and least privilege in theory, this project demonstrates how those principles can be operationalized through simulated workflows, decision prompts, and audit evidence.

## Technologies / Platform

- Replit
- Web application prototype
- Simulated local data
- Responsive UI concept
- Public live demo deployment

## Live Demo

View the project here:

https://access-control-trainer.replit.app

## Disclaimer

This is a training simulator. It does not connect to real Active Directory, LDAP, Okta, Microsoft Entra ID, production IAM systems, or live company data. All users, roles, departments, scenarios, and audit logs are fictional and created for educational purposes.

## Author

**Crystal Harris**  
Cybersecurity | GRC | Cloud Security | Risk | Compliance | Hands-on Technical Labs

- GitHub: https://github.com/CrystalHarris01
- LinkedIn: https://www.linkedin.com/in/crystal-harris-5033641a2
