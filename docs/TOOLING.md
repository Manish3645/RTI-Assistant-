# Developer Tooling: Ruff, MyPy, and Git-Cliff

Ruff (linting/formatting)
- Lint: ruff check .
- Format check: ruff format --check .
- To fix formatting locally: ruff format .

MyPy (type checking)
- Run: mypy .

Git-Cliff (changelog generation)
- Git-cliff is written in Rust and is not a Python package. Install it via Cargo:

cargo install git-cliff --locked

- To generate/update the changelog locally, run:

git-cliff -o CHANGELOG.md

- CI: the .gitlab-ci.yml contains a changelog job that installs git-cliff via cargo and runs it.

Notes
- Python dev dependencies (Ruff, MyPy, etc.) are available in requirements.txt and are installed by CI jobs.
- If you prefer a binary release for git-cliff, download the appropriate release from the project releases and place it on your PATH.
