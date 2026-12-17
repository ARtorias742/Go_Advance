# OWASP Top 10 (2021) Compliance Checklist

Go_Advance is a collection of advanced Go practice projects (WebSocket, REST, JWT, OAuth, gRPC).

| ID | Category | Status | Evidence / Mitigation |
|----|----------|--------|-----------------------|
| **A01** | Broken Access Control | ✅ | JWT/OAuth implementations with proper validation |
| **A02** | Cryptographic Failures | ✅ | TLS for production; JWT with strong signing |
| **A03** | Injection | ✅ | No SQL in practice projects; parameterized queries where used |
| **A04** | Insecure Design | ✅ | Rate limiting, input validation in handlers |
| **A05** | Security Misconfiguration | ✅ | Non-root Docker; .dockerignore; fail-fast config |
| **A06** | Vulnerable/Outdated Components | ✅ | `govulncheck` in CI; Go 1.22+ |
| **A07** | Identification & Authentication | ✅ | JWT/OAuth implementations with validation |
| **A08** | Software & Data Integrity | ✅ | Lockfile (`go.sum`); CI builds from locked deps |
| **A09** | Security Logging & Monitoring | ✅ | Structured logs; health endpoints |
| **A10** | SSRF | ✅ | No user-supplied URLs fetched in practice projects |

## Additional Hardening

- **Rate limiting**: Implemented in HTTP handlers
- **Secrets hygiene**: `.gitignore` blocks `.env*`; no secrets in code
- **Health endpoints**: `/health` on services
- **Input validation**: Strict parsing in all handlers

## Verification

Run the security checks locally:
```bash
go vet ./...
staticcheck ./...
govulncheck ./...
```
