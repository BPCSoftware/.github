# Security Policy

BPC Software takes the security of its applications, source code, integrations, and software components seriously.

This policy explains how to report a suspected security vulnerability affecting software developed or maintained by BPC Software.

## Scope

This policy applies to security vulnerabilities found in:

- Applications developed by BPC Software
- Source code published in BPC Software repositories
- APIs and integrations developed by BPC Software
- Automation and software components developed by BPC Software
- Configuration or deployment examples maintained by BPC Software
- Dependencies where their use creates a security issue in BPC Software software

Individual repositories may provide their own security policy. Where one exists, the repository-specific policy takes precedence.

## Reporting a vulnerability

**Do not report security vulnerabilities through public GitHub issues, pull requests, discussions, or other public channels.**

If the affected repository has GitHub Private Vulnerability Reporting enabled, use **Report a vulnerability** from the repository's **Security** tab.

If private vulnerability reporting is not available, open an issue requesting a private communication channel with the BPC Software maintainers.

**Do not include vulnerability details, credentials, proof-of-concept code, personal data, or other sensitive information in that public issue.**

## What to include

When reporting a vulnerability, please provide:

- The affected BPC Software application or repository
- The affected version, branch, or commit where applicable
- A clear description of the vulnerability
- The potential security impact
- Steps required to reproduce the issue
- Proof-of-concept information, if appropriate
- Known mitigations or workarounds, if any

Please use test data wherever possible and never include real credentials, access tokens, customer data, personal data, tenant information, or other confidential information.

## Responsible testing

Only perform security testing against systems, applications, accounts, environments, and data that you own or are explicitly authorized to test.

Do not perform testing that could:

- Access or modify data without authorization
- Disrupt services or availability
- Affect other users
- Expose credentials or personal information
- Cause damage to production systems

## What to expect

BPC Software will review reported vulnerabilities and determine whether the issue affects software maintained by BPC Software.

Where appropriate, we will investigate the issue, develop a remediation, and communicate relevant progress with the reporter.

Please allow reasonable time for investigation and remediation before publicly disclosing a vulnerability.

Where appropriate and with the reporter's permission, BPC Software may acknowledge the reporter after the vulnerability has been resolved.

## Supported versions

Unless stated otherwise in a repository-specific security policy, security fixes are applied to the latest supported version of the BPC Software application or software component.

## Third-party products and services

This policy does not cover vulnerabilities in products or services developed and maintained by third parties.

For example:

- Vulnerabilities in Microsoft products or services should be reported to the Microsoft Security Response Center.
- Vulnerabilities in GitHub should be reported through GitHub's security reporting process.
- Vulnerabilities in third-party libraries should normally be reported to the maintainers of those libraries.

If a third-party vulnerability creates a security issue specifically in a BPC Software application, it may also be reported to BPC Software using the process described above.

## Confidentiality

Please keep vulnerability information confidential until BPC Software has had a reasonable opportunity to investigate and remediate the issue.

Thank you for helping keep BPC Software applications and their users secure.
