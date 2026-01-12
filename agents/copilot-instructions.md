# GitHub Copilot Instructions

This workspace contains multiple independent projects organized in the `apps/` directory. Always identify the active project context before suggesting commands or code changes.

## 📂 Workspace Structure & Architecture

- **`apps/kvalitools-website`**: 
  - **Stack**: Node.js, Express, Vanilla HTML/CSS/JS.
  - **Data**: Proxies data from Airtable via `server/index.js`. Uses in-memory caching.
  - **Key Files**: `server/index.js` (API & Proxy), `public/` (Static assets).
  - **Conventions**: Simple, no-build frontend. Backend handles API keys (never expose in client).

- **`apps/n8n-agent-ui`**:
  - **Stack**: Angular 20+, Tailwind CSS.
  - **Build**: Angular CLI (`ng`).
  - **Conventions**: `skipTests: true` is set in schematics (prototyping focus). Uses Standalone Components.
  - **Key Files**: `angular.json` (Config), `src/` (Source).

- **`apps/ai-business-controller`**:
  - **Stack**: Standalone HTML/JS tools for testing webhooks/integrations.

- **`shared/design-systems`**:
  - **Purpose**: Central repository for multiple design systems (e.g., `crm`, `modern-web`).
  - **Usage**: Reference these specs and components when building UI in `apps/`.

- **`scripts/webscrape.js`**: Standalone Node.js script for scraping.

## 🛠️ Developer Workflows

### General
- **Context Awareness**: Always check which folder you are in. Do not run `npm install` in the root unless specifically asked (root `package.json` is minimal).
- **Environment**: `.env` files are used in `kvalitools-website`.

### Kvalitools Website
- **Run**: `cd apps/kvalitools-website && npm run dev`
- **Backend**: Express server at `http://localhost:3000`.
- **Frontend**: Served statically by Express from `public/`.

### n8n-agent-ui (Angular)
- **Run**: `cd apps/n8n-agent-ui && npm start` (Runs on port 4200).
- **Generate**: Use `ng generate component <name>` (Angular CLI).
- **Style**: Use Tailwind utility classes.

## 🧩 Patterns & Conventions

- **Angular (v20+)**: 
  - Prefer **Standalone Components**.
  - Use **Signals** for state management where appropriate.
  - Avoid `NgModule` unless necessary for legacy integration.
  - **Testing**: Tests are skipped by default in schematics; only add if requested.

- **Airtable Integration (Kvalitools)**:
  - **Pattern**: Frontend fetches from local Express API (`/api/products`), NOT directly from Airtable.
  - **Mapping**: Use `mapRecord` helper in `server/index.js` to transform Airtable records to clean JSON objects.

- **HTML/CSS Projects**:
  - Keep it simple. Vanilla JS and CSS are preferred over adding bundlers for small tools like `ai-business-controller`.

## ⚠️ Critical Instructions
- **Never** hardcode Airtable API keys in frontend code.
- **Always** use relative paths or `path.join` in Node.js scripts to ensure cross-platform compatibility (though currently macOS).
