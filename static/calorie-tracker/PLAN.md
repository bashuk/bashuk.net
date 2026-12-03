# Calorie tracker — basic implementation plan

## Goal

Build a small responsive app at `/calorie-tracker/`, installable as an iOS PWA. Make everyday logging and checking today's calorie budget quick. Keep ChatGPT available for photo-based logging and more detailed requests.

## Architecture

- **Frontend:** static HTML, CSS, and JavaScript in this directory, following the existing Romanian app's PWA pattern. Publish through the site's existing Hugo/GitHub Pages workflow.
- **Backend:** Cloudflare Worker exposing a small authenticated API.
- **Database:** Google Sheets only. One shared log tab, with optional tabs for settings, frequent entries, and reporting views.
- **ChatGPT:** a separate authenticated MCP server backed by the same Worker operations.

## Records

Each log row contains:

- Entry ID
- Timestamp
- User ID
- Description
- Calories
- Optional protein, carbs, and fat
- Deleted flag

The description is free text for any entry: a dish, ingredients, an amount, or a workout. There is no structured ingredient model or fibre tracking. Workouts use negative calories and can leave macros blank.

New records append to the log. Edits modify the existing record by ID. Deletes mark it deleted; normal views exclude deleted records. Display entries in reverse chronological order.

“Log now” copies a record's user, description, calories, and macros into a new active record with a new ID and the current timestamp.

## Implementation sequence

### 1. Spreadsheet and Worker API

- Prepare the shared log tab and per-user daily targets in Sheets. Decide whether to import existing history before launch.
- Configure server-side Google Sheets access through a dedicated service account.
- Add simple login/logout and persistent cookie sessions. Keep password hashes, Google credentials, and other secrets in Worker secrets, outside public source files.
- Implement create, read by user/date range, update by ID, and soft delete by ID.
- Return daily totals and remaining targets using the spreadsheet data. Use one configured timezone for daily boundaries.
- Propagate Google Sheets error status codes and useful error messages to the client without exposing credentials. Report network failures explicitly too.

### 2. PWA

- Make today's log and remaining calorie budget the landing screen, with macros available when recorded.
- Add a quick form for description and calories, with optional macros and an editable timestamp.
- Provide quick actions for frequent entries and workouts, plus “Log now” on historical entries.
- Support simple record editing and deletion.
- Show API failures clearly in a banner or notification, preserve form input, and only indicate a successful save after API confirmation.
- Refresh on launch/resume and after changes. Add the manifest, icons, and a scoped service worker for installation and app-shell caching.

### 3. ChatGPT MCP integration

- Expose authenticated tools to read logs and targets, create entries, edit entries, and soft delete entries through the same backend operations.
- Make existing recipes available for ChatGPT to read from Sheets.
- Keep photo interpretation and nutrition research in ChatGPT; send the resulting description and nutrition values to the backend.
- Connect and verify the MCP server in the intended ChatGPT account and client.

### 4. Verify and launch

- Check login, daily totals, CRUD operations, workouts, and “Log now” against Sheets.
- Check that Sheets failures reach both PWA and MCP clients clearly.
- Verify responsive layout and installation on iPhone, then deploy the Worker and publish the frontend through the existing site workflow.

## First-version boundary

Keep the implementation small: ordinary spreadsheet records, explicit save/error feedback, and manual retry when needed. Leave offline write queues, advanced concurrency handling, and automatic retry coordination for later.
