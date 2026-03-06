# Contributing

Thanks for contributing to this repository.

## Before you start

Please:

- Read the README and SECURITY policy
- Open an issue before making major changes
- Never commit real secrets, tokens, passwords, or production hostnames

## What kinds of contributions are welcome

- Documentation improvements
- Raspberry Pi compatibility fixes
- Docker Compose improvements
- n8n and Ollama integration examples
- Performance tuning notes for smaller ARM devices
- Backup, restore, and upgrade procedures

## Development guidelines

- Keep the stack simple and reproducible
- Prefer clear documentation over clever shortcuts
- Use descriptive commit messages
- Pin versions when recommending production changes
- Preserve secure defaults whenever possible

## Pull request checklist

Before submitting a pull request:

1. Confirm that no secrets were added to the repository
2. Update documentation if behavior changed
3. Keep changes focused and easy to review
4. Test Compose changes before opening the PR
5. Explain why the change is useful on Raspberry Pi hardware

## Reporting bugs

Open an issue with:

- Raspberry Pi model
- OS version
- Docker version
- Compose version
- Exact error message
- Steps to reproduce

## Feature requests

Please describe:

- The use case
- Why it belongs in this repository
- Whether it is intended for beginners, homelab users, or production-style setups

## Security issues

Do not open public issues for vulnerabilities. Follow the process in [SECURITY.md](SECURITY.md).
