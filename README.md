# T5

Author: Patrick Stingley

---

## Overview

**T5** is a Python utility script designed to easily create a new GitHub repository from the current local folder, handle large files gracefully, and auto-generate a professional README for your project using OpenAI's GPT-4 model. It streamlines the initial setup of new repositories, saving time and reducing manual errors.

---

## What This Does

- **Initializes** a GitHub repository from the current directory with minimal user input.
- **Detects and manages large files**, automatically adding those over 100MB to `.gitignore` and warning about files over 50MB.
- **Auto-generates a professional README** using OpenAI's GPT-4, summarizing your project's Python files.
- **Handles authentication** for GitHub via the GitHub CLI (`gh`).
- **Links or creates** the GitHub repo as needed, setting up remote and pushing the initial commit.

---

## Simple Explanation

You run the script in a project folder. It checks your GitHub login, scans for large files, creates a new repository both locally and on GitHub (or links to an existing one), generates a README using AI, and pushes all contents to GitHub—handling most details automatically.

---

## Usage Idea

- Quickly bootstrap a new GitHub repository from any local project.
- Useful for courses, prototyping, or migrating existing code to GitHub with proper setup.
- Ensures large files are not accidentally committed.
- Instantly obtain a presentable README for project documentation, powered by AI.

---

## How to Use

1. **Install requirements:**  
   Ensure you have [GitHub CLI](https://cli.github.com), Python 3, and pip available.
2. **Install OpenAI Python package:**  
   The script will attempt to install it automatically if not found.
3. **GitHub Authentication:**  
   The script leverages `gh auth login` if you're not authenticated.
4. **Run the script** in your project directory:
   ```bash
   python create_github_repo.py
   ```
5. **Follow prompts** for repository name and visibility.
6. **Result:**  
   Your project is initialized as a git repo, large files are handled, an AI-generated README is added, and everything is pushed to GitHub.

---

## File List

### create_github_repo.py

```python
# (Large script - see repo file for full code)

- Verifies and installs the `openai` Python package if missing.
- Checks for GitHub CLI and authentication.
- Scans for files ≥50MB and ≥100MB; auto-ignores >100MB files in .gitignore.
- Auto-generates README.md using OpenAI GPT-4, summarizing code files found.
- Sets up a git repository (initializes if needed).
- Links or creates a remote GitHub repository using `gh repo create`.
- Handles first commit and `git push`.
- Gracefully handles existing repository situations.
```

---

## Notes

- **Python-only:** Only single script is provided.
- **Requires an OpenAI API key** (available via standard OpenAI Python SDK environment variable or config).
- **Assumes username `pstingley` in the output URL**; adjust as needed for your own GitHub username.
- **Intelligent handling of large files** prevents GitHub push errors.

---

## License

This project is provided as-is by Patrick Stingley for utility and learning purposes.

---

## Contact

For any questions, reach out to Patrick Stingley.

---

Enjoy easier project bootstrapping with T5!
