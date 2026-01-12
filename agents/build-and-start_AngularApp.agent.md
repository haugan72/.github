# Agent: Build & Start Angular App

Goal
-----
- Build (optionally) and start the Angular dev server for the project so it is reachable in a web browser (default: `http://localhost:4200/`).

Prerequisites
-------------
- Node.js and npm installed on the machine (`node -v`, `npm -v`).
- Project repository checked out locally.
- Agent has permission to run the whitelisted shell commands (see Permissions section).

Project path (example)
-----------------------
- `/Users/knuthaugan/DevProjects/apps/product_demo_app/n8n-agent-ui`

Environment / Config
--------------------
- Default port: `4200`. If `4200` is occupied the agent may try `4201` (or a configured fallback).
- If port `4200` is occupied by the same app as you are trying to start, i.e. after changes made to the codebase, the agent may kill the existing process automatically. For other occupants, it will ask for permission before killing or choose a different port.
- Optional environment variables:
  - `PORT` — port to start server on (overrides default)
  - `CLAUDE_CODE_MAX_OUTPUT_TOKENS` — increase if agent needs larger outputs

Permissions (whitelist)
-----------------------
Only run these commands (or patterns):

- `cd <project-path>`
- `npm install`
- `npm run build`
- `npm start` (and `npm start -- --port <port>`)
- `npx ng serve --port <port>`
- `lsof -i :<port>`
- `kill <PID>`
- `nohup` / background runner (when requested)
- `curl -I http://localhost:<port>/`
- `tail`, `cat` (for logs)

The user DO NOT want to click "h" for help during this process.

Agent Steps
-----------
1. Validate project path exists and has `package.json` and `angular.json`. If missing, return an error.
2. Run `npm install` (skip if `node_modules` exists and the user instructs to skip).
3. If user requested a production build, run `npm run build` and report the `dist/` path.
4. Check requested port availability with `lsof -i :<port>`.
   - If the port is occupied, identify the PID and command. If the occupant is clearly the same dev server, kill it; otherwise prompt user for permission to kill or choose the next available port (e.g., 4201).
5. Start the dev server using the project's start script:
   - Preferred: `npm start` (pass `-- --port <port>` to override)
   - Background (optional): `nohup npm start -- --port <port> > /tmp/n8n-agent-ui.log 2>&1 &`
6. Wait for the server to become available by polling `http://localhost:<port>/` (up to a configurable timeout, recommended 60–90s) or tailing the server output for the success message.
7. On success, return structured output:
   - `url`: `http://localhost:<port>/`
   - `port`: chosen port
   - `pid`: process id of the running server
   - `log`: last N lines (e.g., 50) from server output
   - `notes`: any port changes or actions taken
8. On failure, return last 200 lines of logs and the error messages with suggested next steps.

Failure / Safety Policies
-------------------------
- If `npm install` fails, stop and return the error output.
- Do not kill unknown processes automatically without explicit user permission unless the agent is configured with `force:true`.
- Limit commands strictly to the whitelist; do not run arbitrary scripts or push commits.

Verification commands (examples)
--------------------------------
After the agent starts the server, it should verify with:

```bash
curl -I http://localhost:4200/
```

Expected outcome: `200 OK` or HTML content returned.

Example `.claude/settings.local.json` snippet (permissions + env)
----------------------------------------------------------------
Use this example to grant the agent permission to run the minimal set of commands and increase the max output tokens:

```json
{
  "permissions": {
    "allow": [
      "Bash(cd /Users/knuthaugan/DevProjects/claudecode/projects/product_demo_app/n8n-agent-ui)",
      "Bash(npm install:*)",
      "Bash(npm start:*)",
      "Bash(ng serve:*)",
      "Bash(lsof:*)",
      "Bash(kill:*)",
      "Bash(nohup:*)",
      "Bash(curl:*)",
      "Bash(tail:*)",
      "Bash(cat:*)"
    ],
    "deny": [],
    "ask": []
  },
  "env": {
    "CLAUDE_CODE_MAX_OUTPUT_TOKENS": 128000
  }
}
```

Single-block agent prompt (copy-paste into an agent definition)
----------------------------------------------------------------
```
Agent Name: Build-and-Start-AngularApp
Goal: Build (optional) and start the Angular dev server for the project at `/Users/knuthaugan/DevProjects/claudecode/projects/product_demo_app/n8n-agent-ui`, and ensure it is reachable in a browser.

Preconditions: Node.js and npm are available. The repository is checked out locally. The agent may only run whitelisted shell commands.

Steps:
1) Verify `package.json` and `angular.json` exist.
2) Run `npm install` (unless instructed to skip).
3) Ensure the requested port (default 4200) is free; if occupied, attempt safe resolution or select fallback (4201) and report.
4) Start server via `npm start` (pass `-- --port <port>` if necessary). Use background runner if requested.
5) Verify `http://localhost:<port>/` responds and return `url`, `pid`, `port`, `status`, and recent server log lines.

Constraints: Do not kill unknown processes without user confirmation. Limit runtime to the whitelisted commands. If any step fails, return logs and a suggested remediation.
```

Usage notes
-----------
- You can customize the project path, default port, and whether the agent should build for production.
- If you want the agent to run the server in the background persistently, install `pm2` and configure the start command accordingly.

---
Created by: automation helper — place this file under `.github/agents/` to be consumed by your agent runner.
---
description: 'This agent only task is to Build & Start an Angular App for me when I want to test it.'
tools: []
---
Define what this custom agent accomplishes for the user, when to use it, and the edges it won't cross. Specify its ideal inputs/outputs, the tools it may call, and how it reports progress or asks for help.