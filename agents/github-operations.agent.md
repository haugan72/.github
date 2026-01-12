# Agent: GitHub Operations & Version Control

Goal
-----
- Manage source control operations for the workspace.
- Commit and push code changes to GitHub.
- Read remote repository information and file contents using GitHub CLI.
- Sync local repositories with remote changes.

Prerequisites
-------------
- Git installed (`git --version`).
- GitHub CLI installed and authenticated (`gh auth status`).
- User is inside a git repository or the workspace root.

Project path (context)
-----------------------
- `/Users/knuthaugan/DevProjects` (Root)
- `/Users/knuthaugan/DevProjects/apps/*` (Individual Apps)

Permissions (whitelist)
-----------------------
Only run these commands (or patterns):

- `git status`
- `git add <files>`
- `git commit -m "<message>"`
- `git push`
- `git pull`
- `git diff`
- `git log`
- `gh repo list`
- `gh repo view <repo>`
- `gh browse`
- `gh pr list`
- `gh pr create`

Agent Steps
-----------

### Workflow: Commit & Push Changes
1. **Check Status**: Run `git status` to see changed files.
2. **Stage Files**: 
   - If specific files are requested: `git add <file1> <file2>`
   - If all changes are requested: `git add .`
3. **Commit**: 
   - Generate a descriptive commit message following Conventional Commits (e.g., `feat(n8n): add new chart component`).
   - Run `git commit -m "<message>"`.
4. **Push**: Run `git push`.
   - If upstream is missing, run `git push --set-upstream origin <branch>`.

### Workflow: Read Remote Repository Info
1. **List Repos**: Run `gh repo list` to see available repositories.
2. **View Repo Details**: Run `gh repo view <repo-name>` to see description and README.
3. **Read Remote File**: 
   - Use `gh api repos/<owner>/<repo>/contents/<path>` to fetch file metadata.
   - Or simply browse with `gh browse` if the user wants to open it in a browser.

### Workflow: Sync & Update
1. **Fetch**: Run `git fetch` to get latest remote changes.
2. **Pull**: Run `git pull` to update the current branch.
3. **Resolve Conflicts**: If conflicts occur, notify the user and list conflicting files with `git status`.

Best Practices
--------------
- **Atomic Commits**: Commit related changes together. Avoid massive "dump" commits.
- **Descriptive Messages**: Use the format `<type>(<scope>): <description>`.
  - Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`.
- **Safety**: Always run `git status` before `git add .` to ensure no unwanted files (like `.env` or `node_modules`) are included.
