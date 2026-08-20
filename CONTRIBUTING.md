# Contributing to OpenCrawl

First off, thank you for considering contributing to OpenCrawl! We welcome
contributions that help make web crawling more **ethical** and **efficient** —
those are the two pillars this project is built on.

Please take a moment to read this guide before opening a pull request. It keeps
the review process fast and friendly for everyone.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
- [Development Setup](#development-setup)
- [Coding Standards](#coding-standards)
- [Testing](#testing)
- [Commit Messages](#commit-messages)
- [Opening a Pull Request](#opening-a-pull-request)
- [Changelog](#changelog)
- [Security](#security)

## Code of Conduct

Be respectful and constructive. OpenCrawl is a community project — treat every
contributor the way you would like to be treated. Harassment and offensive
behavior of any kind are not tolerated.

## How Can I Contribute?

- **Report bugs** by opening a GitHub issue with a clear description, the
  expected vs. actual behavior, and (if possible) a minimal reproduction.
- **Suggest features** by opening a GitHub issue and describing the problem you
  are trying to solve.
- **Fix issues and improve the codebase** by opening a pull request. Small,
  focused PRs are reviewed and merged much faster than large ones.

## Development Setup

OpenCrawl targets **Python 3.8+**.

1. **Fork** the repository on GitHub and clone your fork:

   ```bash
   git clone https://github.com/janhq/OpenCrawl.git
   cd OpenCrawl
   git remote add upstream https://github.com/janhq/OpenCrawl.git
   ```

2. **Install the package in development mode** with the dev dependencies:

   ```bash
   pip install -e ".[dev]"
   ```

3. **Start the required services** (PostgreSQL and Kafka):

   ```bash
   docker-compose up -d
   ```

   Alternatively, run the provided setup script, which handles both steps:

   ```bash
   ./setup-dev.sh
   ```

4. **Verify the installation**:

   ```bash
   python -c "from opencrawl import OpenCrawl; print('OK')"
   ./run-demo.sh
   ```

## Coding Standards

Please keep the code style consistent with the rest of the project. The dev
dependencies include the tools the project relies on:

- **[black](https://black.readthedocs.io/)** for code formatting
- **[isort](https://pycqa.github.io/isort/)** for import sorting
- **[mypy](https://mypy.readthedocs.io/)** for static type checking

Run them on your changes before pushing:

```bash
black opencrawl tests
isort opencrawl tests
mypy opencrawl
```

Rules of thumb:

- Follow [PEP 8](https://peps.python.org/pep-0008/) and keep functions small
  and focused.
- Use type hints on public functions and methods.
- Write clear docstrings for anything non-obvious.
- Prefer `async/await` — the library is asynchronous at its core.

## Testing

Tests use [pytest](https://docs.pytest.org/):

```bash
pytest
```

If you add or change behavior, add or update tests to cover it. Tests that
touch the network should not be part of the default test run — use mock
fixtures or mark them appropriately so the suite stays fast and hermetic.

## Commit Messages

Write clear, descriptive commit messages that explain **why** a change was
made:

```
docs: add contributing guide and fix stale repository links

- Add CONTRIBUTING.md (README previously linked to a non-existent file)
- Point the README clone URL and the setup.py project URL at the
  canonical repository
```

Use a `type` prefix when it helps (`feat:`, `fix:`, `docs:`, `refactor:`,
`test:`, `ci:`, `chore:`).

## Opening a Pull Request

1. Create a feature branch from the latest `main`:

   ```bash
   git checkout main
   git pull upstream main
   git checkout -b feat/your-feature-name
   ```

2. Make your changes, run the checks above, and commit them.

3. Push the branch to **your fork** and open the pull request against
   `janhq/OpenCrawl` `main`:

   ```bash
   git push -u origin HEAD
   ```

4. In the PR description, briefly explain:
   - **What** the change does,
   - **Why** it is needed (link the issue it fixes, if any),
   - **How** it was tested.

Keep PRs small and focused on a single concern — this makes them easier to
review and much more likely to be merged quickly.

## Changelog

The changelog follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)
and the project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
If your change is user-visible, add an entry under the `[Unreleased]` section
with the appropriate heading (`Added`, `Changed`, `Fixed`, etc.).

## Security

Never include credentials, API keys, or other secrets in code, examples, or
issues. If you discover a security vulnerability, **do not open a public
issue** — report it privately as described in [SECURITY.md](SECURITY.md).

## A Note on Ethical Crawling

OpenCrawl crawls only websites that explicitly allow it via `robots.txt` and
always respects rate limits. When you contribute crawler behavior, keep this
promise intact:

- Never bypass `robots.txt` or access controls.
- Keep default rate limits conservative.
- Document any new crawling options that affect politeness.

Thank you for helping make the web a better place — one respectful crawl at a
time!
