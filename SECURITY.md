# Security and privacy

Song Study processes text, structured input and generated documents. Some optional integrations communicate with external services.

- Keep API keys, access tokens and local integration configuration outside the repository. The optional Feishu sender reads credentials from local cc-connect configuration.
- Use non-sensitive example data for bug reports, previews and shared logs. Redact credentials, identifiers and personal study materials before sharing.
- Treat downloaded song data, images and files as untrusted inputs. Review third-party dependencies and source permissions before running or redistributing material.
- Only send generated files through external integrations when the destination and content are intended for sharing.

## Reporting a vulnerability

If GitHub private vulnerability reporting is available for this repository, use the Security tab to send a private report. Otherwise, open an issue requesting a private contact route without publishing the exploit, credentials or private data.

Include affected files or versions, a minimal reproduction and the potential impact. There is currently no stated guaranteed response time or support window.
