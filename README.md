# ESLint Practice (Node.js)

## Objective
Set up and configure ESLint in a Node.js project to enforce consistent code style and catch common issues.

---

## Setup Steps
1. Created a new project folder and initialized Node.js:
   - `npm init -y`
2. Installed and configured ESLint:
   - `npm init @eslint/config`
3. ESLint created a flat config file: `eslint.config.mjs`
4. Updated ESLint rules to match my style preferences:
   - `semi`: require semicolons
   - `quotes`: require double quotes
5. Created a test file (`yourfile.js`) with intentional lint issues.
6. Ran ESLint on the file:
   - `npx eslint yourfile.js`

---

## ESLint Rules Updated
The following rules were added/modified in `eslint.config.mjs`:
- `semi: ["error", "always"]`
- `quotes: ["error", "double"]`

---

## Linting Screenshot
Screenshot of running ESLint on `yourfile.js`:

![ESLint Output](screenshots/eslint-output.png)

---

## Issues Encountered & Fix
- ESLint generated `eslint.config.mjs` instead of `.eslintrc.*` (new ESLint flat config format).
- I updated the config to use Node globals and added the required `semi` and `quotes` rules.

---

## Observations
ESLint helps maintain code quality by enforcing consistent formatting and catching problems early (like missing semicolons, incorrect quotes, and other common mistakes). This makes code easier to read, reduces bugs, and helps teams follow the same style.

---

## How to Run
Run ESLint on the test file:
- `npx eslint yourfile.js`

Run ESLint on the whole project:
- `npm run lint`
