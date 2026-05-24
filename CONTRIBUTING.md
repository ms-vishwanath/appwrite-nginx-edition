# Contributing

Thanks for your interest in contributing to Appwrite Self-Hosting Nginx Edition!

## How to Contribute

1. **Fork** the repository.
2. **Create a branch** for your change: `git checkout -b feat/my-feature` or `fix/my-bugfix`.
3. **Make your changes** — keep them focused and well-tested.
4. **Commit** with a clear, descriptive message.
5. **Push** and open a **Pull Request**.

## Guidelines

- **No credentials in code.** Never commit real domains, IPs, passwords, or API keys. Use `your-*` placeholders in `.env`.
- **Keep it production-ready.** This stack is meant to be deployed as-is. Avoid adding dev-only dependencies.
- **Document your changes.** Update the README or add inline comments where appropriate.
- **One change per PR.** If you have multiple unrelated improvements, open separate PRs.

## Reporting Issues

Use the [GitHub issue tracker](https://github.com/your-org/appwrite-self-hosting-nginx-version/issues). Include:
- A clear title and description
- Steps to reproduce (if a bug)
- Your `.env` values (with secrets redacted)
- Docker and OS versions

## Code of Conduct

Be respectful and constructive. We're all here to make self-hosting Appwrite better.
