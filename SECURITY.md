# 🔒 Security Policy

<p align="center">
  <img src="https://img.shields.io/badge/WHITECLIFFE-ARCHIVE-161B22?style=for-the-badge&logo=github&logoColor=white" alt="Whitecliffe Archive" />
  <img src="https://img.shields.io/badge/SECURITY-RESPONSIBLE_DISCLOSURE-B60205?style=for-the-badge" alt="Security Policy" />
</p>

## 📖 Overview

The **Whitecliffe Archive** is an independently maintained collection of academic coursework, software projects, technical demonstrations, and supporting documentation.

This policy establishes the approach to security vulnerabilities, responsible disclosure, and general security considerations across repositories maintained by this organisation.

The archive contains projects developed for educational, academic, experimental, and portfolio purposes. Consequently, individual repositories may differ considerably in their maintenance status, technical maturity, and security requirements.

Security support is provided on a reasonable-effort basis and is not guaranteed for every project.

---

## 📌 Supported Projects

Whitecliffe Archive contains projects at different stages of development and preservation.

The following classifications describe their general support expectations.

| Project Status | Description | Security Support |
|:--|:--|:--|
| 🟢 Active | Projects currently receiving development or maintenance. | Security concerns may be reviewed and addressed where practical. |
| 🟡 Completed | Projects with completed development or academic assessment. | No guaranteed ongoing maintenance. |
| ⚪ Archived | Historical projects retained for preservation and reference. | No ongoing security maintenance. |
| 🔵 Educational | Experimental implementations and technical demonstrations. | Provided primarily for educational purposes. |

**Important:** Repository availability does not imply that software is secure, production-ready, actively maintained, or suitable for deployment in operational environments.

<details>
<summary><strong>📋 Project Support Expectations</strong></summary>

Support decisions may depend on:

- The current maintenance status of the repository.
- The age and technical condition of the implementation.
- The availability of the original development environment.
- The severity and practical impact of the reported issue.
- Whether the affected component can reasonably be updated or replaced.

Completed academic assessments and archived implementations may be retained without modification to preserve their historical context.

Security improvements, where appropriate, may be documented separately from the original submitted implementation.

</details>

---

## 🚨 Reporting Security Vulnerabilities

If you identify a potential security vulnerability in a project maintained by Whitecliffe Archive, please report it responsibly.

**Do not publicly disclose exploitable vulnerabilities or publish sensitive information through GitHub Issues, pull requests, discussions, or public comments.**

### Reporting Methods

Where available, use GitHub's private vulnerability reporting functionality for the affected repository.

Alternatively, contact the organisation maintainer through an appropriate private communication channel.

### Information to Include

When submitting a report, please provide as much relevant information as possible:

- A clear description of the suspected vulnerability.
- The affected repository and relevant component.
- Steps to reproduce the issue, where possible.
- The potential impact and severity.
- Relevant versions, dependencies, or configurations.
- Supporting evidence that does not expose unnecessary sensitive information.

<details>
<summary><strong>🔍 Examples of Reportable Security Concerns</strong></summary>

Examples include:

- Exposed credentials, access tokens, or API keys.
- Authentication or authorisation weaknesses.
- Unintended exposure of sensitive information.
- Insecure handling of user-supplied data.
- Vulnerable third-party dependencies.
- Incorrect security configurations.
- Potential injection vulnerabilities.
- Unintended access to protected application functionality.

This list is illustrative and is not intended to cover every possible security vulnerability.

</details>

---

## 🔍 Review and Remediation

Security reports will be considered on a reasonable-effort basis.

Where appropriate, the maintainer may:

1. Review the submitted report.
2. Assess the affected repository and implementation.
3. Attempt to reproduce and verify the reported issue.
4. Determine its potential impact.
5. Consider an appropriate remediation or mitigation.
6. Document relevant changes where practical.

There is no guaranteed response time, remediation deadline, or commitment to provide ongoing vulnerability monitoring.

<details>
<summary><strong>🛠️ Remediation Considerations</strong></summary>

Potential remediation approaches may include:

- Correcting vulnerable source code.
- Updating affected dependencies.
- Modifying application or deployment configuration.
- Providing mitigation guidance.
- Documenting known limitations.
- Archiving or withdrawing an affected demonstration where appropriate.

Historical coursework may be preserved in its original form. Where a security issue is addressed, changes may be maintained separately to avoid misrepresenting the original academic submission.

</details>

---

## 🛡️ Security Best Practices

Users downloading, reviewing, executing, or adapting projects from Whitecliffe Archive should take appropriate precautions.

Recommended practices include:

- Review source code before executing unfamiliar software.
- Inspect dependencies for known vulnerabilities.
- Use isolated development environments where appropriate.
- Never commit passwords, API keys, access tokens, or private credentials.
- Use synthetic or anonymised data for demonstrations.
- Avoid including personal or confidential information in public repositories.
- Review third-party components and licensing requirements.
- Keep development environments and dependencies appropriately updated.
- Perform independent security testing before adapting educational projects for operational use.

<details>
<summary><strong>🔑 Credentials and Sensitive Information</strong></summary>

Repositories should not contain:

- Passwords or authentication credentials.
- API keys and access tokens.
- Private certificates or encryption keys.
- Database connection credentials.
- Confidential institutional or organisational information.
- Personally identifiable information that should not be publicly accessible.

Environment files containing sensitive values should be excluded from version control.

Where configuration examples are necessary, use placeholders or safe example files such as `.env.example`.

If credentials are accidentally exposed, revoke or rotate the affected credentials as soon as possible. Removing a file from the latest commit does not necessarily remove it from Git history.

</details>

---

## ⚖️ Disclaimer and Limitations

Whitecliffe Archive is an independently maintained educational archive. It is not an official Whitecliffe institution-operated security service, repository, or publication.

Projects are provided primarily for educational, historical, portfolio, and reference purposes.

Unless explicitly stated otherwise:

- Software is provided on an "as is" basis.
- No guarantee of security, reliability, or availability is provided.
- Archived projects may contain outdated dependencies or known limitations.
- No ongoing maintenance or security monitoring is guaranteed.
- Users are responsible for assessing the suitability of projects before deploying or modifying them.

These statements are subject to applicable law and the licence associated with each repository.

---

## 👤 Policy Maintainer

**Maintained by:** Riker Hoch  
**Organisation:** Whitecliffe Archive  
**Location:** New Zealand  
**Policy:** Security and Responsible Disclosure

For organisation information, visit the [Whitecliffe Archive GitHub organisation](https://github.com/Whitecliffe-Archive).

---

<p align="center">
  <strong>WHITECLIFFE ARCHIVE</strong><br />
  <sub>Academic Coursework · Technical Projects · Responsible Preservation</sub>
</p>