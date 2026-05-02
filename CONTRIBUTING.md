# Contributing

Thanks for your interest in this project.

## Ways to contribute

- **Report a bug** — open an issue using the Bug Report template. Please include the reproduction steps, your environment, and the full traceback.
- **Propose a feature** — open an issue using the Feature Request template. Describe the motivation, the expected behavior, and any alternatives considered.
- **Submit a pull request** — see the workflow below.

## Development setup

```bash
git clone https://github.com/NamrathaP1999/Duplicate_Question_Detection_On_Quora_Using_Advanced_NLP_Techniques.git
cd Duplicate_Question_Detection_On_Quora_Using_Advanced_NLP_Techniques

python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
pip install ruff
```

Run the linter locally before opening a pull request:

```bash
ruff check .
ruff format --check .
```

## Pull request workflow

1. Fork the repository and create a feature branch off `main`. Use a descriptive branch name:
   - `feat/<short-description>` for new features
   - `fix/<short-description>` for bug fixes
   - `docs/<short-description>` for documentation changes
   - `chore/<short-description>` for maintenance, tooling, and CI
2. Keep pull requests focused — one logical change per PR. Large rewrites should be broken into smaller, reviewable chunks.
3. Write a clear pull request description. Link any relevant issues with `Closes #<number>`.
4. Make sure CI is green. The Ruff lint workflow runs on every pull request and must pass before merge.
5. Commit messages should follow [Conventional Commits](https://www.conventionalcommits.org/) — for example `feat(models): add ResNet152 variant` or `fix(app): handle empty image upload`.

## Coding standards

- Python code targets 3.10+.
- Formatting and linting are enforced by Ruff. Run `ruff format .` to auto-format, `ruff check --fix .` to auto-fix safe issues.
- Keep line length under 100 characters.
- Notebooks live in `notebooks/` and should clear output before commit when practical.

## Licensing

By contributing, you agree that your contributions will be licensed under the [MIT License](./LICENSE).
