# Security

Please tell us about a security problem in this package or in the ZuvoSign API privately, by email to
hello@zuvosign.com, with "Security" in the subject. Do not open a public issue for it. We answer within a few working
days.

- The key is sent only over https (plain http only to this computer), never printed, and redirects are not followed.
- Webhook signatures are compared in constant time, and old signatures are refused.
- This package is published from this repository by GitHub Actions without a stored token, with provenance.
