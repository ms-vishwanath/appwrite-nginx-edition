# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in this project, please report it privately.

**Do not open a public GitHub issue.**

Email: `security@your-domain.com`  *(update this in your fork)*

We will acknowledge receipt within 48 hours and work on a fix before disclosing it publicly.

## Best Practices

When deploying this stack:

1. **Always change default secrets.** Generate unique values for `_APP_OPENSSL_KEY_V1`, `_APP_EXECUTOR_SECRET`, `_APP_DB_PASS`, and `_APP_REDIS_PASS`.
2. **Use strong passwords.** At least 20 characters with mixed case, numbers, and symbols.
3. **Restrict network access.** Use firewalls to limit access to MongoDB and Redis ports. They should not be publicly reachable.
4. **Keep images updated.** Pull the latest Appwrite images regularly for security patches.
5. **Enable HTTPS.** Nginx Proxy Manager should force SSL (port 443) and redirect all HTTP traffic.
6. **Monitor logs.** Enable `_APP_LOGGING_CONFIG` and ship logs to a centralized system.
7. **Back up volumes.** The named volumes (`appwrite-uploads`, `appwrite-config`, etc.) contain all your data.
