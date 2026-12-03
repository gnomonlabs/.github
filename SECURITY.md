# Security Policy

At **Gnomon Labs**, we take the security and integrity of our core infrastructure, native drivers, and SDKs seriously. We appreciate the efforts of security researchers and the community in helping us keep our software safe.

## Supported Versions

Only the latest major and minor releases of our drivers and SDKs actively receive security updates and patches. Please ensure you are running an up-to-date version before reporting an issue.

| Version | Supported          |
| ------- | ------------------ |
| Latest  | :white_check_mark: |
| Older   | :x:                |

## Reporting a Vulnerability

**Please DO NOT report security vulnerabilities through public GitHub issues, discussions, or pull requests.**

If you discover a security vulnerability in any Gnomon Labs project (including memory safety issues, buffer overflows, privilege escalation, or cryptographic flaws), please report it privately to our security team:

* **Email:** [security@gnomonlabs.xyz](mailto:security@gnomonlabs.xyz) 

### What to Include in Your Report

To help us triage and resolve the issue quickly, please include as much of the following information as possible:

* **Target Repository & Version:** Which driver, SDK, or engine is affected, and the exact version/commit hash.
* **Environment Details:** Operating system, architecture (e.g., x86_64, ARM64), and compiler/runtime versions (Rust, C, Go, etc.).
* **Vulnerability Description:** A clear explanation of the flaw and its potential impact.
* **Steps to Reproduce:** A minimal proof-of-concept (PoC), code snippet, or step-by-step instructions to trigger the issue.

## Disclosure Process

1. **Acknowledgment:** We will acknowledge receipt of your vulnerability report within **48 hours**.
2. **Investigation & Fix:** Our engineering team will investigate, verify the issue, and develop a patch. We may reach out to you for additional context.
3. **Coordinated Disclosure:** Once a fix is tested and released, we will coordinate with you on a public security advisory and credit your discovery (unless you prefer to remain anonymous).

Thank you for helping keep Gnomon Labs and our users secure.
