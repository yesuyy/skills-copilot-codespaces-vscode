# CLAUDE.md

## Project Overview

This is a **GitHub Skills** interactive course repository that teaches developers how to use **GitHub Copilot** within GitHub Codespaces and VS Code. It is a template repository that learners fork and complete through guided, hands-on exercises with automated progression tracking.

The course walks through 5 steps (0-4) where learners create files and configurations, which are validated by GitHub Actions workflows that automatically advance the course.

## Repository Structure

```
.github/
  workflows/           # GitHub Actions for course step validation & progression
    0-welcome.yml      # Step 0: triggers on first commit, advances to step 1
    1-copilot-extension.yml  # Step 1: validates .devcontainer/devcontainer.json
    2-skills-javascript.yml  # Step 2: validates skills.js has calculateNumbers function
    3-copilot-hub.yml        # Step 3: validates member.js has skillsMember function
    4-copilot-comment.yml    # Step 4: validates comments.js has web server code
  steps/               # Markdown instructions for each course step
    -step.txt          # Current step tracker (plain text number)
    0-welcome.md
    1-copilot-extension.md
    2-skills-javascript.md
    3-copilot-hub.md
    4-copilot-comment.md
    X-finish.md
  dependabot.yml       # Monthly updates for GitHub Actions and devcontainers
README.md              # Main course page with Step 1 instructions
LICENSE                # MIT
```

## Tech Stack

- **GitHub Actions** — workflow automation and step validation
- **GitHub Codespaces / VS Code** — development environment
- **GitHub Copilot** — AI code suggestions (the subject being taught)
- **JavaScript** — language used in learning exercises
- **Dev Containers** — environment configuration via `.devcontainer/devcontainer.json`

No package.json, no build system, no test framework — this is a course template, not a production application.

## Course Progression Mechanism

All workflows follow the same pattern:

1. `get_current_step` job reads the step number from `.github/steps/-step.txt`
2. Main job runs only if the current step matches the expected step
3. `skills/action-check-file@v1` validates the learner's file for required content
4. `skills/action-update-step@v2` advances the step tracker on success

Workflows trigger on pushes to specific file paths (e.g., pushing `skills.js` triggers step 2 validation).

## Key Conventions

- **Workflow naming**: `<step-number>-<descriptive-name>.yml`
- **Step docs naming**: `<step-number>-<descriptive-name>.md` (plus `X-finish.md`)
- **Step tracking**: `.github/steps/-step.txt` contains a single number
- **Template guard**: All workflows check `github.event.repository.is_template == false` to skip execution on the template itself
- **Permissions**: All workflows require `contents: write` for updating the step tracker
- **Runner**: All workflows use `ubuntu-latest`
- **Checkout**: All workflows use `actions/checkout@v4`

## Files Created During the Course

These files do not exist in the initial template — learners create them as part of the exercises:

| File | Step | Required Content |
|------|------|-----------------|
| `.devcontainer/devcontainer.json` | 1 | Must include `"GitHub.copilot"` extension |
| `skills.js` | 2 | Must contain `function calculateNumbers` |
| `member.js` | 3 | Must contain `skillsMember` function |
| `comments.js` | 4 | Must contain "Create web server" comment/code |

## Commands

There are no build, test, or lint commands. The only relevant commands are standard git operations used by learners to trigger workflow validation:

```bash
git add <filename>
git commit -m "message"
git push
```

## Dependencies

Managed by Dependabot on a monthly schedule:
- `github-actions` ecosystem
- `devcontainers` ecosystem

External GitHub Actions used:
- `actions/checkout@v4`
- `skills/action-check-file@v1`
- `skills/action-update-step@v2`
