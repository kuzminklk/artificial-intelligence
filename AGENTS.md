# AGENTS.md — working rules for this repository

Scope: `kuzminklk/artificial-intelligence` (submodule of `kuzminklk/computer-science` at `artificial-intelligence`). Read [README.md](README.md) first.

## Repository layout

- Standalone projects under `web/` and `web/telegram/` are Git submodules (see `.gitmodules`).
- Non-repository directories (`bash/`, `git/`, `python/`, `solidity/`, `web/forest-gallery/`) are tracked directly in this repository.

## Submodule workflow

### Adding a new project repository

Never leave an untracked nested `.git` directory inside this repository.

1. Match the local folder name (`kebab-case`) to the GitHub repository name.
2. Create and push the standalone repository on GitHub (default branch `main`).
3. Register it as a submodule using SSH and the tracked branch:
   ```bash
   git submodule add -b main git@github.com:kuzminklk/<repo>.git <path>
   ```
4. Document in the project's `AGENTS.md` that it is a submodule of `kuzminklk/artificial-intelligence` at `<path>` and that pointer updates propagate up to `kuzminklk/computer-science`.
5. Ensure the child commit is pushed to `origin/main` first, then commit and push `.gitmodules` and `<path>` here, and finally bump the `artificial-intelligence` pointer in `kuzminklk/computer-science`.

### Renaming a project folder or repository

Keep local folder names aligned with their GitHub repository names.

1. Confirm clean working trees in the child repository and parent repositories.
2. Rename the GitHub repository and update `origin` inside the submodule (`git remote set-url origin git@github.com:kuzminklk/<new>.git`).
3. Move the submodule with `git mv <old-path> <new-path>`, update `.gitmodules` (`path` and `url`), run `git submodule sync`, and update paths in the child repository's `AGENTS.md` and `README.md`.
4. Commit and push child → `artificial-intelligence` → `computer-science`.
5. In Antigravity, re-open the project at the new path (`ConversationService` cannot change an existing project's directory path).

### Updating submodule pointers

- Before committing inside a submodule, verify it is on its tracked branch (`main`) rather than detached `HEAD`.
- Always push the child commit before pushing a parent commit that pins it, so gitlinks always resolve on GitHub.
- Commit each logical submodule pointer bump cleanly here, push `origin main`, and then update the `artificial-intelligence` pointer in `kuzminklk/computer-science`.
- Leave unrelated dirty or unbumped submodule pointers untouched unless the task asks to update them.

## Git and commit conventions

- Write code, documentation, and commit messages in English.
- Keep commits atomic and revertible. Never force-push or rewrite published history without explicit approval.
- Every AI-authored commit ends with two Git trailers after a blank line:
  ```text
  Agent: <harness name>
  Model: <model id>
  ```
  Put effort/tier and role qualifiers in parentheses (for example `(High)`, `(Max)`, `(XHigh)`, `(High, Orchestrator)`). `Orchestrator` is reserved for Antigravity plan/execute runs. Do not add trailers on behalf of a human author or duplicate them when amending.
