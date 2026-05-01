<<<<<<< HEAD
# Gito

A small Python CLI toolkit for initializing a local folder as a Git repository, connecting it to GitHub, and pushing updates with a CSV audit log.

<!-- Replace <owner>/<repo> with your actual GitHub repository path when available. -->
![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![Dependencies](https://img.shields.io/badge/dependencies-standard%20library-brightgreen)
![License](https://img.shields.io/badge/license-not%20specified-lightgrey)
[![CI](https://github.com/<owner>/<repo>/actions/workflows/ci.yml/badge.svg)](https://github.com/<owner>/<repo>/actions)

## Table of Contents

- [Overview](#overview)
- [Main Features](#main-features)
- [Tech Stack](#tech-stack)
- [Repository Structure](#repository-structure)
- [Architecture](#architecture)
- [Installation](#installation)
- [Environment Configuration](#environment-configuration)
- [Usage](#usage)
- [Testing](#testing)
- [Scripts and Common Tasks](#scripts-and-common-tasks)
- [Deployment](#deployment)
- [Roadmap](#roadmap)
- [Known Issues and Limitations](#known-issues-and-limitations)
- [Contributing](#contributing)
- [License](#license)
- [Contact and Author](#contact-and-author)
- [Screenshots and Demo](#screenshots-and-demo)

## Overview

Gito automates a simple Git and GitHub workflow for small projects. It can initialize a repository, configure the GitHub remote, commit local changes, pull remote history when needed, and push updates to the selected branch.

The project is designed for developers, students, and portfolio builders who want a repeatable command-line workflow without manually typing the same Git commands every time.

The `upload.py` workflow also records each update in a CSV file, making it easier to track which files changed, when the upload happened, and how many lines were added or removed.

## Main Features

- **Repository initialization:** Creates a Git repository when the current folder is not already initialized.
- **Remote management:** Adds or updates the configured Git remote, using `origin` by default.
- **Safe command execution:** Runs Git commands through argument lists instead of shell strings.
- **Smart commits:** Avoids creating empty commits when there are no staged changes.
- **Branch support:** Uses `main` by default and supports custom branch names.
- **Optional pull workflow:** Can pull remote changes before pushing when requested.
- **CSV upload history:** Records changed files, timestamps, Git status, additions, deletions, branch, remote, and commit message.
- **Local configuration file:** Saves the repository URL in `repo_url.txt`, which is ignored by Git.
- **Clear CLI errors:** Reports operational failures with readable error messages.

## Tech Stack

| Area | Technology |
| --- | --- |
| Language | Python 3.10+ |
| Version control | Git |
| Remote hosting target | GitHub |
| CLI parsing | Python standard library `argparse` |
| CSV logging | Python standard library `csv` |
| Process execution | Python standard library `subprocess` |
| Dependencies | No third-party Python packages |

## Repository Structure

```bash
gito/
├── .gitignore
├── README.md
├── github.py
├── git_utils.py
└── upload.py
```

- `github.py`: Initializes the repository, saves the GitHub repository URL, configures the remote, and performs the first push.
- `upload.py`: Commits and pushes local changes, optionally pulls first, and writes upload details to `upload_history.csv`.
- `git_utils.py`: Shared Git helper functions, command execution, remote handling, change detection, and CSV-ready file change models.
- `.gitignore`: Excludes Python cache files, local environment files, and `repo_url.txt`.
- `README.md`: Project documentation.

## Architecture

Gito is a small command-line application built around two user-facing scripts and one shared utility module.

```text
User
  |
  | runs github.py or upload.py
  v
CLI layer
  |
  | calls shared helpers
  v
git_utils.py
  |
  | executes Git commands safely
  v
Local Git repository <----> GitHub remote
```

The core design keeps workflow scripts thin and places reusable Git behavior in `git_utils.py`. This makes the code easier to maintain and prevents duplicated `subprocess` logic across scripts.

Key technical decisions:

- Git commands are executed with `subprocess.run([...])` instead of `shell=True`.
- Git failures are wrapped in a custom `GitError` exception.
- The upload history is written before committing, so `upload_history.csv` is included in the same commit as the project changes.
- `upload_history.csv` is excluded from its own change detection to avoid logging itself as a changed project file.

## Installation

### Prerequisites

- Python 3.10 or later.
- Git installed and available in `PATH`.
- A GitHub repository URL, for example:

```bash
https://github.com/your-username/your-repo.git
```

### Clone the repository

```bash
git clone https://github.com/<owner>/<repo>.git
cd gito
```

### Install dependencies

No third-party dependencies are required. The project uses only the Python standard library.

## Environment Configuration

This project does not require environment variables.

Local configuration is stored in:

```text
repo_url.txt
```

That file is used to remember the GitHub repository URL after the first setup. It is ignored by Git and should not be committed.

If you later add secrets, tokens, or deployment credentials, store them in a local `.env` file or a secure secret manager. Never commit secrets to the repository.

## Usage

### Show available options

```bash
python github.py --help
python upload.py --help
```

### First-time setup

Run this command from the project folder you want to publish:

```bash
python github.py https://github.com/your-username/your-repo.git
```

This will:

- Initialize Git if needed.
- Save the repository URL locally.
- Rename the current branch to `main` by default.
- Configure the Git remote.
- Pull existing remote history when the remote branch already exists.
- Commit and push local files.

Use a custom branch:

```bash
python github.py https://github.com/your-username/your-repo.git --branch develop
```

Skip pulling remote changes:

```bash
python github.py https://github.com/your-username/your-repo.git --skip-pull
```

### Upload project updates

```bash
python upload.py -m "Update project files"
```

This will:

- Detect changed project files.
- Write details to `upload_history.csv`.
- Stage all changes.
- Commit with the provided message.
- Push to the configured remote and branch.

Pull before pushing:

```bash
python upload.py -m "Update project files" --pull-first
```

Use a custom CSV log file:

```bash
python upload.py -m "Update project files" --log-file logs/upload_history.csv
```

Skip CSV logging:

```bash
python upload.py -m "Update project files" --no-log
```

### CSV upload log

By default, `upload.py` writes to:

```text
upload_history.csv
```

Each row represents one changed file and includes:

- Upload ID.
- Timestamp, date, time, timezone, and UTC offset.
- Branch and remote.
- Commit message.
- Whether `--pull-first` was used.
- Total changed files.
- Total additions and deletions.
- File path and old path for renames.
- Git status and readable change type.
- Binary file indicator.

## Testing

There is currently no formal automated test suite.

You can run basic syntax checks with:

```bash
python -B -m py_compile git_utils.py github.py upload.py
```

You can also verify the CLI interfaces with:

```bash
python -B github.py --help
python -B upload.py --help
```

_Note: Add unit tests for `git_utils.py` and integration tests with a temporary Git repository when the project grows._

## Scripts and Common Tasks

| Command | Description |
| --- | --- |
| `python github.py <repo-url>` | Initializes the local folder and pushes it to GitHub. |
| `python github.py --help` | Shows first-time setup options. |
| `python upload.py -m "Message"` | Records changed files, commits, and pushes updates. |
| `python upload.py --pull-first` | Pulls the remote branch before pushing. |
| `python upload.py --log-file logs/upload_history.csv` | Writes upload history to a custom CSV path. |
| `python upload.py --no-log` | Commits and pushes without CSV logging. |
| `python -B -m py_compile git_utils.py github.py upload.py` | Runs a basic Python syntax check. |

## Deployment

This is a local CLI utility, so it does not require a traditional application deployment.

Typical distribution options include:

- Keeping the scripts inside the repository where they are used.
- Publishing the project as a Python package in the future.
- Adding a wrapper command or shell alias for faster local usage.

_Note: Update this section if the project is later packaged, distributed through PyPI, or integrated into a larger automation workflow._

## Roadmap

- Add automated tests for Git workflow helpers.
- Add a `--dry-run` mode that previews actions without changing the repository.
- Add JSON logging as an alternative to CSV.
- Add better merge-conflict guidance when pulling remote changes.
- Add packaging support with `pyproject.toml`.
- Add optional configuration through a dedicated config file.

## Known Issues and Limitations

- The scripts assume Git is installed and available in `PATH`.
- Authentication depends on the user's Git/GitHub setup, such as HTTPS credentials, GitHub CLI, or SSH keys.
- Merge conflicts must be resolved manually.
- `upload.py` is intended for straightforward local workflows, not complex multi-remote release automation.
- No license has been defined yet.

## Contributing

Contributions are welcome if this project is opened to collaborators.

Basic workflow:

1. Fork the repository.
2. Create a feature branch.
3. Make focused changes.
4. Run the syntax checks.
5. Open a pull request with a clear description.

_Note: Add a dedicated `CONTRIBUTING.md` file if contribution rules become more detailed._

## License

License is not defined yet.

_Note: Update this section with the selected license, such as MIT, Apache-2.0, or GPL-3.0, before publishing the repository publicly._

## Contact and Author

_Note: Update this section with the author details you want to show._

- Author: Peter
- GitHub: `https://github.com/<your-username>`
- LinkedIn: `https://www.linkedin.com/in/<your-profile>`
- Email: `your-email@example.com`

## Screenshots and Demo

This project is a CLI utility, so screenshots are optional.

Example placeholders:

```md
![CLI output](./assets/cli-output.png)
![CSV upload history](./assets/upload-history.png)
```

Demo link:

```md
[Live demo or repository walkthrough](https://example.com)
```
=======
# Github-uploader
>>>>>>> 3511fa2459add3755a8da78b828563b4eaaeecfb
