# Security policy

Do not include credentials, private feed payloads, or sensitive customer data in public issues.

URL input is intentionally available for local/CI developer workflows and supports HTTP/HTTPS only, with timeout, redirect and size limits. Consumers embedding URL loading in multi-tenant services must apply their own SSRF/network policy appropriate to that server environment.

## Reporting a vulnerability

If you discover a security vulnerability, please report it privately to `security@metasearch.dev` or open a private security advisory on GitHub (`github.com/metasearchdev/feed-validator`) instead of opening a public issue. See also `https://metasearch.dev/.well-known/security.txt`.
