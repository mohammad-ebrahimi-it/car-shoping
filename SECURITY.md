# Security Notes

## Scope

This document records a source-level review of the repository. It is not a penetration test, and no claim is made that the application is production-ready.

## High-priority findings

### 1. Credentials committed to Git

The repository contains a tracked Docker environment file and configuration files with static credentials, including database, Redis, JWT, and observability settings.

**Required actions:**
- Treat every committed credential as compromised and rotate it.
- Store new values in a local, untracked `.env` file or a secrets manager.
- Do not assume deleting a file from the latest commit removes it from Git history.
- Consider a separately planned history cleanup only after credentials have been rotated and collaborators have been informed.

### 2. JWT signing configuration

The development configuration uses a fixed JWT signing secret, and the access-token and refresh-token secrets are configured identically.

**Required actions:**
- Generate independent, high-entropy secrets for access and refresh tokens.
- Load secrets from environment variables or a secret manager.
- Restrict token verification to the exact algorithm used for signing (currently HS256).
- Verify expiry and all required claims, and add tests for malformed, expired, and wrong-algorithm tokens.

### 3. Docker services and default credentials

The Compose configuration previously contained fixed database and administrative credentials and published service ports on all host interfaces.

**Remediation in this branch:**
- Compose now requires credentials to be supplied through environment variables.
- Published development ports are bound to loopback.
- Redis authentication is supplied at container startup instead of relying on a committed password in redis.conf.
- A non-secret `.env.example` template is provided.

### 4. CORS configuration

The application configuration currently allows all origins. This is too permissive for a deployed API.

**Required actions:**
- Configure an explicit allowlist of trusted frontend origins per environment.
- Do not combine wildcard origins with credentialed requests.
- Add tests for allowed and rejected origins.

## Remaining work before production

- Migrate application database, Redis, and JWT secrets out of tracked YAML files and into environment-based configuration. The current config loader does not yet provide a complete, verified environment-variable override path, so this branch deliberately does not pretend that this part is solved.
- Add startup validation that rejects missing or weak secrets.
- Review authentication middleware, authorization checks, rate limits, and OTP abuse controls.
- Add automated tests for JWT validation and authorization boundaries.
- Run dependency vulnerability scanning and update unsupported dependencies.
- Review Docker image pinning, container privileges, health checks, and resource limits.
- Review logs to ensure passwords, tokens, OTP values, and personal data are never emitted.

## Validation

The changes in this branch are documentation and Compose/configuration hardening. They still require a local review and execution of the project's Docker Compose stack and application tests before merge.
