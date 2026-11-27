# Security Policy

This policy explains how to report security vulnerabilities in repositories owned by [BPC Software](https://github.com/BPCSoftware). It applies to every repository in the organization unless the repository provides its own security policy.

## Reporting a vulnerability

**Do not report security vulnerabilities through public issues, pull requests, or discussions.**

Report vulnerabilities privately through GitHub's private vulnerability reporting. From the affected repository's security tab, select **Report a vulnerability**. For details, see [Privately reporting a security vulnerability](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/report-privately).

If private vulnerability reporting is not available for the repository, open an issue asking the maintainers for a private way to share a security report. Do not include any details about the vulnerability in the issue.

## What to include

- The affected repository, and the version, branch, or commit.
- A description of the vulnerability and its potential impact.
- Steps to reproduce the issue, or a proof of concept.
- Any known workarounds or mitigations.

Only test against systems and data that you own or are authorized to test. Use test data in your report, and do not include real credentials or personal data.

## What to expect

We will acknowledge your report, investigate it, and keep you informed of our progress. Please allow reasonable time for a fix before disclosing the vulnerability publicly. With your permission, we will credit you when the vulnerability is disclosed.

## Supported versions

Unless a repository states otherwise, security fixes are made only to the latest version on its default branch.

## Out of scope

- Vulnerabilities in Microsoft products and services. Report these to the [Microsoft Security Response Center](https://msrc.microsoft.com/).
- Vulnerabilities in third-party dependencies. Report these to the maintainers of the dependency. If one of our repositories is affected, you can also tell us by following the process above.
