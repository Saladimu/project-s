# Project S - Scholarship Task Manager

A mobile-first web app for entering and managing scholarship task data backed by a Google Sheet.
Runs entirely as a static site (no build step) - open `index.html` in any browser.
Responsive layout: optimised for **mobile**, **tablet** and **desktop** screens.

## Structure

```
project-s/
  index.html            App shell (4 views: Dashboard, Tasks, Organizations, Settings)
  css/styles.css        Mobile-first styling
  js/cache.js           In-memory + localStorage cache (cache-first, stale-while-revalidate)
  js/api.js             API client: Apps Script (read/write), live sheet (read), demo
  js/app.js             UI logic, rendering, formatting
  apps script/Code.gs   Google Apps Script backend (paste into your sheet)
  sw.js                 Service worker - caches static assets for fast loading
  icon.svg              Scholarship cap mark - header logo and favicon (vector source)
  favicon.png           32px favicon fallback
  icon-192.png          PWA icon (192px)
  icon-512.png          PWA icon (512px)
  icon-maskable-512.png PWA maskable icon (Android adaptive icons)
  apple-touch-icon.png  iOS home-screen icon (180px, full bleed)
  manifest.webmanifest  PWA install metadata (name, colours, icons)
  nbpicon.png           About-section logo (Settings)
```

## Sheet structure the app expects

The task sheet columns (from the provided spreadsheet):

```
No | Task-ID | Task name | Task Relate | Purpose | PIC | Organization | Date | Due Date | Value | Note | Internal | Duration | Status
```

The **Organization** sheet supplies the `Name` column used for the organisation lookup, plus an
optional `Description` column shown under each organisation in the Organizations view.

## Two connection modes

### 1. Live sheet (read-only, out of the box)

The app ships with your spreadsheet URL preconfigured, so it connects to the live
sheet immediately (view mode). Because the sheet is publicly viewable, the app reads it
directly in the browser via Google's data endpoint.

### 2. Apps Script backend (add / edit / delete)

To enable writes, deploy the included backend:

1. Open your sheet: **Extensions > Apps Script**.
2. Replace the default code with the contents of `apps script/Code.gs`, then **Save**.
3. **Deploy > New deployment > Web app**:
   - Description: `Project S API`
   - Execute as: **Me** (authorises access to the private sheet)
   - Who has access: **Anyone**
4. Copy the `.../exec` URL.
5. In the app, open **Settings**, paste the URL, tap **Test Connection**.

The backend reads the **current dropdown (data validation)** options for Purpose, PIC and
Status straight from the sheet, looks up organisations from the **Organization** sheet's
**Name** column, and performs add / update / delete on the task sheet.

Clearing both URLs in Settings switches the app to **demo mode** (sample data).

## Features

- **Responsive layout** - mobile-first, with dedicated breakpoints so the app adapts to
  **tablets (>= 768px)** and **desktop (>= 1024px)**: wider content column, the status list in
  up to 3 columns, task and organisation lists in 2 columns, the task form in 3 columns, the
  Settings page in a 2-column grid, a centered (content-width) bottom nav, and a centered modal
  with full rounded corners on larger screens.
- **Dashboard** - total task count plus per-status counts. The hero also shows the
  **Total Value** (SUM of the `Value` column, in **IDR**) on the right side in a smaller
  font with a "Total Value" label below it. A single **Status Distribution** list merges the
  per-status count, that status's SUM of `Value`, and a share-of-total bar into one tappable
  row (statuses with no value hide the amount pill). Tap a row to jump straight to the
  filtered task list.
- **Value Filter** - a **Filter** button on the dashboard opens filter chips for **Purpose**,
  **PIC** and **Organization**; the **Total Value** (SUM of the `Value` column, in **IDR**)
  updates live
  based on the selected filters. The chip values are **dynamic**, pulled from the Google Sheet
  (merged from the sheet's dropdown options and the unique values actually present in the task
  data), so nothing is hard-coded.
- **Organization Breakdown** - a dashboard card groups tasks by **Organization** with a
  **Purpose** filter (default **All Purposes**) and an organization sort selector
  (**Total Value**, **Task Count**, **Name A-Z**). Each organization header shows its task
  count and summed **Value** in **IDR**; its task rows show a compact **Date** tag
  (`dd/mm` in parentheses) before the **Task name**, plus the formatted **Value**. Tasks
  are ordered by task **Date** ascending (undated tasks last). Tasks that
  are **not done** carry a status-colored remark (e.g. **In-Progress**, **Not Started**).
  The card is collapsible, and its open/closed state is remembered. Tap a task row to open
  and highlight it in the Tasks view.
- **Header** - shows the scholarship mark (`icon.svg`) with the **Project S** wordmark and a
  **Scholarship Tasks** descriptor; the browser tab shows the same mark (`icon.svg`, with
  `favicon.png` as the PNG fallback). A **refresh button**
  (spinning icon) on the right manually re-fetches the
  latest data from the sheet.
- **Local caching** - `js/cache.js` (`TaskCache`) holds the last successful payload in memory
  and persists it to `localStorage` asynchronously (5-minute TTL, keyed by connection mode/URL).
  Fresh cache is served immediately and **skips the Google Sheet / Apps Script request**. Stale
  cache still paints the UI first, then revalidates in the background. Duplicate in-flight reads
  are coalesced; add / edit / delete (and other writes) invalidate the cache so the next load
  hits the network. A **service worker** (`sw.js`) keeps the app fresh: navigations and the HTML
  shell are fetched **network-first** with a 2s cap, so a slow/flaky connection falls back to the
  cached shell instead of stalling (the request still completes and refreshes the cache in the
  background). Versioned CSS/JS and images are **cache-first**, so repeat visits load instantly with
  no network round-trip for assets. The worker script itself is registered with
  `updateViaCache: 'none'` so the browser never serves `sw.js` from its HTTP cache. When an updated
  worker is detected (on load, on `updatefound`, and again when the tab regains focus, throttled to
  once a minute), a
  persistent **"A new version is available"** banner appears at the top of the app with a
  **Hard Refresh** button that unregisters the worker, clears Cache Storage, and reloads through
  a one-time cache-busted URL. This bypasses a CDN-cached `sw.js` or HTML shell, so a deploy
  shows up after a single reload instead of being pinned to stale caches.
- **Tasks** - searchable list sorted by **date descending** (newest first), filter chips by
  status, an **Internal** filter (All / Internal / External), colour-coded status badges,
  overdue due dates highlighted. A collapsible **Task Links** submenu at the top groups related
  tasks.
- **Task Relate** - an optional per-task dropdown that links a task to an existing **Task-ID**
  (shown as `Task-XXX / task name`); a task cannot relate to itself. Cards display the link as
  a `Relates Task-XXX (task name)` tag, and search includes the relate value. A task **cannot be deleted**
  while it is involved in any relation - either it has a `Task Relate` value of its own, or other
  tasks point at its `Task-ID` (checked in the app, the demo layer, and `Code.gs`); the warning
  names every involved task as `Task-XXX - name` and stays on screen until you press a key or tap.
- **Task Links** - a collapsible submenu at the top of **Tasks** that groups only tasks with a
  `Task Relate` value (direct links and chains). Each group header is
  `N related tasks (XXX - task name)`.
  The dropdown and the grouped list below are both sorted by date descending (newest first).
  Task-IDs show as `Task-XXX (task name)`; tapping a row highlights that task's card in the
  list below. The names in each `(XXX - task name)` header are links that jump to the pointed
  record.
- **Add / Edit / Delete** - floating + button opens the form; each row has Edit and Delete.
  `No` is hidden in the form and auto-generated by the backend; `Task-ID` is **disabled**
  and auto-filled by the sheet's **array formula** in `B2` (the app never writes it, and the
  array formula is kept only in `B2` so it auto-fills the whole column).
- **Date & Due Date** - native calendar picker; displayed as `dd-mmm-yy` (e.g. 09-Aug-26),
  overdue due dates highlighted.
- **Value** - numeric, right-aligned, formatted with thousand separators.
- **Purpose / PIC / Status** - dropdowns synced live from the sheet's validation rules.
- **Organization** - a dropdown menu fed by the Organization sheet `Name` column (same style
  as the PIC dropdown).
- **Organizations view** - dedicated maintenance menu to **add / edit / delete** organisations
  (each with its own confirmation dialog). Names must be unique (case-insensitive), an
  organisation still referenced by one or more tasks cannot be deleted or **renamed** (checked
  in the app and again in the backend); its description can still be edited. Reassign the tasks
  first.
- **Duration** - display-only (read-only) field; the value is computed by the sheet's formula.
  When a new task is added, the `Duration` formula is copied down from the previous row (via
  `PASTE_FORMULA`, so relative references stay dynamic). After a wipe/restore the formula is
  re-applied to the first data row and propagated through every data row. In the task list it
  is shown bold **red** when the text contains "overdue", otherwise **blue**.
- **Dashboard colours** - status cards/bars are colour-coded; `Hold` renders brown and `Urgent`
  renders red.
- **Note / Internal** - full support for the remaining task columns.
- **Security** - Settings are locked by default with a **default password `00000`**. The
  **Google Sheets Connection** submenu (blue, bold title), the **Database** submenu, and the
  **Change Password** submenu are hidden until a valid password is entered - unlock Settings
  to reveal them. With the default password `00000`, the Spreadsheet / Apps Script URL fields
  stay **masked** (shown as a grey `**** Masked *****` value); setting a custom password
  reveals the real links. Unlocked Settings auto-lock after **5 minutes of inactivity**.
  Password changes live in a dedicated **Change Password** submenu (red background) after
  Database; the hash is stored locally.
- **About** - the Settings **About** section shows the `nbpicon.png` logo next to the app
  description.
- **Database (Settings)** - backup / restore / wipe for the TaskList sheet, available only
  after unlocking with the password:
  - **Backup** duplicates the task sheet as `TaskBAK-dd-mm-yy` (today's date). If that backup
    name already exists you get an alert with the option to continue (overwrite). The `Duration`
    formula from the first data row is propagated through every data row of the backup so it is
    fully formula-driven.
  - **Restore** lists all `TaskBAK-dd-mm-yy` sheets in **descending date order** (newest first),
    **6 per page** with Prev/Next paging, or shows "No backup TaskList" when none exist. Choosing
    a backup overwrites the current TaskList with the backup values,
    then brings back the `Task-ID` (B2) and `Duration` (L2) formulas: `Task-ID` stays a single
    array formula in `B2` and the `Duration` formula is propagated through all restored rows.
    Stale values pasted below the B2 array formula are cleared so it never shows `#REF!`.
  - **Wipe All Data** shows a continue/cancel alert, clears all data rows (from A2 to the end
    of the data range) and restores the sheet's formulas and formatting: the `Task-ID` (B2)
    array formula and the `Duration` (L2) formula are re-applied, and the background colours of
    the `Task-ID`, `Purpose`, `PIC`, `Duration` and `Status` columns are preserved.
  - After a wipe, the first record added lands on **row 2** (the first data row).

Clearing both URLs in Settings switches the app to **demo mode** (sample data).

## Backend API

The Apps Script exposes these actions (JSON):

| Action | Method | Parameters |
| ------ | ------ | ---------- |
| `init` | GET | - |
| `tasks` | GET | - |
| `add`  | POST | `{ action, fields }` |
| `update` | POST | `{ action, row, fields }` |
| `delete` | POST | `{ action, row }` |
| `ping` | GET | - |
| `orgs` | GET | - |
| `addOrg` | POST | `{ action, name }` |
| `updateOrg` | POST | `{ action, row, name }` |
| `deleteOrg` | POST | `{ action, row }` |
| `backup` | POST | `{ action, force? }` |
| `listBackups` | GET | - |
| `restore` | POST | `{ action, name, force? }` |
| `wipe` | POST | `{ action, force? }` |

Organisation records are `{ row, No, Name }` so maintenance can address exact sheet rows.

On `add`, the backend auto-generates `No` (max + 1) and writes the new record into the **first
empty data row** (so after a wipe the first record lands on row 2). It copies any per-row sheet
formulas (e.g. `Duration`) from the previous row into the new row with **relative references
adjusted** to the new row (via `copyTo` + `PASTE_FORMULA`). Array formulas (e.g. `Task-ID`) are
never copied - they live only in the first data row (`B2`) and auto-fill the column. `Task-ID`
and `Duration` are never written by the app.

Backup / restore / wipe always target the sheet literally named **`TaskList`** (or
`CONFIG.TASK_SHEET`) by exact name - never header auto-detection - so a backup copy can never be
mistaken for the live sheet.

## Local preview

To preview the app locally, serve the folder with a static HTTP server, for example:

```
python3 -m http.server 8000
```

Then open `http://localhost:8000/` in a browser.

## How it works

End-to-end flow of the static app, cache, Google Sheet, and Apps Script backend.

### Architecture

```mermaid
flowchart LR
    Browser["Browser: index.html"]
    App["js/app.js UI"]
    Api["js/api.js client"]
    Cache["js/cache.js TaskCache"]
    SW["sw.js service worker"]
    Gviz["docs.google.com gviz"]
    GAS["script.google.com Apps Script"]
    Sheet["Google Sheet TaskList + Organization"]

    Browser --> App
    Browser --> SW
    App --> Api
    Api --> Cache
    Api -->|"mode api"| GAS
    Api -->|"mode read"| Gviz
    Api -->|"mode demo"| Api
    GAS --> Sheet
    Gviz --> Sheet
```

### Connection mode

Mode is resolved from the Apps Script URL and spreadsheet URL in Settings. A bundled default sheet URL is used until the user clears it.

```mermaid
flowchart TD
    Start["loadConfig"] --> ApiUrl{"Apps Script URL set?"}
    ApiUrl -->|"yes"| ModeApi["mode = api read/write"]
    ApiUrl -->|"no"| SheetUrl{"Spreadsheet URL set?"}
    SheetUrl -->|"yes"| ModeRead["mode = read live gviz"]
    SheetUrl -->|"no"| ModeDemo["mode = demo in-memory sample"]
```

### App startup and data load

`App.init` locks Settings, binds UI, then `refresh()`. Fresh cache (5-minute TTL) paints immediately and skips the network. Stale cache paints first, then revalidates.

```mermaid
flowchart TD
    Init["App.init"] --> LoadCfg["ProjectS.loadConfig"]
    LoadCfg --> Lock["Lock Settings"]
    Lock --> Refresh["refresh"]
    Refresh --> Cached{"Cached payload ok?"}
    Cached -->|"yes"| Paint["applyData"]
    Paint --> Fresh{"Cache fresh 5 min TTL?"}
    Fresh -->|"yes"| Done["Skip network"]
    Fresh -->|"no"| InitCall["ProjectS.call init"]
    Cached -->|"no"| InitCall
    InitCall --> Mode{"Connection mode"}
    Mode -->|"demo"| Demo["In-memory demo data"]
    Mode -->|"api"| Gas["GET Apps Script action=init"]
    Mode -->|"read"| Gviz["gviz TaskList + Organization"]
    Demo --> Save["TaskCache.save"]
    Gas --> Save
    Gviz --> Save
    Save --> Paint2["applyData"]
    Paint2 --> Views["Render Dashboard Tasks Organizations"]
```

### Read vs write

Read actions (`init`, `tasks`, `options`, `orgs`) go through `TaskCache` and coalesce in-flight requests. Write actions clear the cache so the next load hits the network. Writes need `mode = api`.

```mermaid
flowchart TD
    Call["ProjectS.call action"] --> Write{"Write action?"}
    Write -->|"yes"| Clear["clearCached"]
    Clear --> Dispatch["dispatch"]
    Write -->|"no"| Read{"Read action?"}
    Read -->|"yes"| Hit{"Fresh cache?"}
    Hit -->|"yes"| ReturnCache["Return cached payload"]
    Hit -->|"no"| Inflight{"In-flight request?"}
    Inflight -->|"yes"| Reuse["Reuse in-flight promise"]
    Inflight -->|"no"| Dispatch
    Read -->|"no"| Dispatch
    Dispatch --> Mode{"mode"}
    Mode -->|"demo"| Demo["demo handler"]
    Mode -->|"api"| ApiCall["apiCall GET or POST"]
    Mode -->|"read"| ReadCall["readCall gviz or reject writes"]
```

### Task add / edit / delete

`No` and `Task-ID` are never written by the app. `Duration` is copied as a relative formula on add. A task cannot be deleted while it is involved in any `Task Relate` relation.

```mermaid
flowchart TD
    Form["Add or Edit form"] --> Guard{"canWrite api mode?"}
    Guard -->|"no"| ToastRO["Toast: view-only"]
    Guard -->|"yes"| Save["POST add or update"]
    Save --> Backend["Code.gs addTask_ / updateTask_"]
    Backend --> Formulas["Skip Task-ID and Duration writes"]
    Formulas --> AddRow{"New row?"}
    AddRow -->|"yes"| CopyDur["Copy Duration formula PASTE_FORMULA"]
    AddRow -->|"no"| Done["ok"]
    CopyDur --> Done

    Del["Delete task"] --> Relate{"Own Task Relate or others point at Task-ID?"}
    Relate -->|"yes"| Block["Sticky toast with linked Task-ID - name"]
    Relate -->|"no"| Confirm["Confirm dialog"]
    Confirm --> DelApi["POST delete"]
    DelApi --> DelGs["deleteTask_ same relate check"]
    DelGs --> Invalidate["clearCached then refresh"]
```

### Organization maintenance

Names must be unique (case-insensitive). An organisation still referenced by a task cannot be deleted or renamed; its description can still be edited.

```mermaid
flowchart TD
    OrgSave["Add or Edit organization"] --> NameReq{"Name filled?"}
    NameReq -->|"no"| ErrName["Name required"]
    NameReq -->|"yes"| Dup{"Name already exists?"}
    Dup -->|"yes"| ErrDup["Organization X already exists"]
    Dup -->|"no"| Rename{"Renaming an in-use org?"}
    Rename -->|"yes"| ErrRename["Cannot rename: N tasks use it"]
    Rename -->|"no"| OrgApi["POST addOrg or updateOrg"]

    OrgDel["Delete organization"] --> InUse{"Any task uses this Name?"}
    InUse -->|"yes"| ErrDel["Cannot delete: N tasks use it"]
    InUse -->|"no"| Confirm["Confirm dialog"]
    Confirm --> DelOrg["POST deleteOrg"]
```

### Settings lock and database tools

Settings start locked. Default password `00000` keeps spreadsheet / Apps Script URLs masked. Unlocked Settings auto-lock after 5 minutes idle. Backup / restore / wipe always target the sheet named `TaskList`.

```mermaid
flowchart TD
    Settings["Open Settings"] --> Locked{"Locked?"}
    Locked -->|"yes"| Unlock["Enter password"]
    Unlock --> Ok{"Valid hash?"}
    Ok -->|"no"| Stay["Stay locked"]
    Ok -->|"yes"| Reveal["Show Connection Database Change Password"]
    Reveal --> Default{"Password still 00000?"}
    Default -->|"yes"| Mask["Mask URLs"]
    Default -->|"no"| ShowUrls["Show real URLs"]
    Reveal --> Idle{"5 min idle or leave Settings?"}
    Idle -->|"yes"| Relock["Auto-lock"]

    DB["Database submenu"] --> Backup["Backup: TaskBAK-dd-mm-yy"]
    DB --> Restore["Restore: list newest first overwrite TaskList"]
    DB --> Wipe["Wipe: clear data rows restore formulas"]
    Backup --> TaskList["Exact sheet name TaskList"]
    Restore --> TaskList
    Wipe --> TaskList
```

### Service worker

Navigations and HTML are network-first with a 2s cap. Versioned CSS/JS and images are cache-first. Google origins are never intercepted. A new `CACHE_NAME` surfaces the in-app update banner.

```mermaid
flowchart TD
    Fetch["GET fetch"] --> Origin{"Same origin?"}
    Origin -->|"no"| Pass["Do not intercept"]
    Origin -->|"yes"| Google{"docs.google.com or script.google.com?"}
    Google -->|"yes"| Pass
    Google -->|"no"| Kind{"HTML or navigation?"}
    Kind -->|"yes"| NF["Network-first 2s cap"]
    NF --> Fast{"Network within 3s?"}
    Fast -->|"yes"| ServeNet["Serve network + update cache"]
    Fast -->|"no"| Shell["Serve cached shell; network refreshes cache"]
    Kind -->|"no"| CF["Cache-first CSS/JS/images"]
    CF --> Hit{"In cache?"}
    Hit -->|"yes"| ServeCache["Serve cache"]
    Hit -->|"no"| FetchAsset["Fetch once then cache"]
```

## Changelog

### 2026-12-18 - Organization Breakdown: date tag on task rows

- Each task row in the **Organization Breakdown** now shows a compact date tag in
  `(dd/mm)` format before the **Task name** (e.g. `(18/12)`). The tag uses the task
  **Date** field and is omitted when the task has no date.
- Bumped `js/app.js` to `?v=81`, `css/styles.css` to `?v=60`, and `CACHE_NAME` to
  `project-s-v42`.

### 2026-12-17 - Organization Breakdown: collapsible + non-done remarks

- The **Organization Breakdown** card is now collapsible from its header toggle. Its
  open/closed state is remembered across visits (it starts open).
- Task rows for tasks that are **not done** now show a small status-colored remark
  (e.g. **In-Progress**, **Not Started**) using the same per-status colours as the
  dashboard status list. Done/completed tasks show no remark.
- Organization names are now extra bold and use the violet accent colour, making
  each group easier to scan.
- Tasks inside each organization are now ordered by task **Date** ascending; tasks
  without a date are listed last.
- Bumped `js/app.js` to `?v=80` and `CACHE_NAME` to `project-s-v41`
  (`css/styles.css` remains `?v=59`).

### 2026-12-17 - Organization Breakdown on Dashboard

- **Organization Breakdown** card under the Value Filter: groups tasks by
  **Organization** (trimmed, case-insensitive, blank values shown as **Unassigned**)
  and shows each group's task count and summed **Value** in **IDR** (a zero total
  hides the amount pill, matching the status list). Every task row shows the
  **Task name** on the left and its formatted **Value** on the right, sorted by
  task **Date** ascending; tapping a row opens and highlights that task in the Tasks view.
- A **Purpose** dropdown (default **All Purposes**) filters the groups. Its options
  are dynamic - merged from the sheet's dropdown validation values and the unique
  purposes present in the task data - so nothing is hard-coded. An **Organization
  sort** selector orders groups by **Total Value (High → Low)**, **Task Count
  (High → Low)** or **Organization Name (A → Z)**.
- Bumped `js/app.js` to `?v=77`, `css/styles.css` to `?v=57`, and `CACHE_NAME` to
  `project-s-v37`.

### 2026-11-16 - UI/UX pass: totals clarity + merged status widget

- **One label for the total**: the dashboard hero label now reads **Total Value** (was
  "Total Amount"), matching the Value Filter block for the same figure, and both show an
  **IDR** unit hint so the amount is unambiguous.
- **Merged status widget**: the per-status cards grid and the separate "Status Distribution"
  bars block are combined into one tappable list. Each row shows the status, its task count,
  that status's SUM of `Value`, and a share-of-total bar - so the same status data is no
  longer rendered twice on one screen.
- **No zero pills**: a status with no value (`SUM = 0`) no longer shows a "0" amount pill.
- Bumped `js/app.js` to `?v=76`, `css/styles.css` to `?v=56`, and `CACHE_NAME` to
  `project-s-v36`.

### 2026-11-16 - UI/UX pass: read-only affordances, empty state, contrast, a11y

- **Read-only mode** (live sheet without the Apps Script backend) no longer shows write controls
  that cannot work: the FAB is hidden, and task/organization rows show a non-interactive
  **View only** chip instead of Edit / Delete. The **Add** button on Organizations is hidden too.
  Demo mode keeps its write controls (it edits in-memory sample data).
- The Tasks **empty state** is now context-aware: a search/filter that matches nothing shows
  "No tasks match your filters" with a **Clear filters** button, while a genuinely empty sheet
  shows the add-first-task copy.
- **Contrast**: status value pills and task status badges now use the darker per-status `fg`
  tone instead of the light `card` colour, meeting the 4.5:1 minimum (e.g. In-Progress was
  2.15:1).
- **Accessibility**: the dashboard status cards and Status Distribution bars are now real
  `<button>` elements with `aria-label`s, so they are reachable and operable by keyboard.
- Bumped `js/app.js` to `?v=75`, `css/styles.css` to `?v=55`, and `CACHE_NAME` to
  `project-s-v35`.

### 2026-10-28 - Restore backup pagination

- The **Restore** modal now shows at most **6 backups per page**, newest first, with **Prev** /
  **Next** controls and a `Page X of Y` label. The pager is hidden when there is only one page.
- Bumped `js/app.js` to `?v=72`, `css/styles.css` to `?v=54`, and `CACHE_NAME` to
  `project-s-v32`.

### 2026-10-23 - Task Links header names link to records

- The target names in each `N related tasks (...)` header are now clickable links: tapping one
  jumps to that task's record (same scroll-and-flash behaviour as the rows). Bumped
  `js/app.js` to `?v=71`, `css/styles.css` to `?v=53`, and `CACHE_NAME` to `project-s-v31`.

### 2026-10-23 - Task Links list sorted by date

- The **Task Links** grouped list below the dropdown is now sorted by **date descending**
  (newest first): rows within each group, and groups by their newest related task. Bumped
  `js/app.js` to `?v=70` and `CACHE_NAME` to `project-s-v30`.
- Fixed **read mode** (`gviz`): parsed sheet rows had no `row` identity, so every relation
  collapsed into one group and all cards shared a single relation colour. Task rows are now
  given a stable `row` on load (also covers older cached payloads).

### 2026-10-23 - Task Links dropdown sorted by date

- The **Task Links** Task-ID dropdown is now sorted by **date descending** (newest first), matching
  the Tasks list. Bumped `js/app.js` to `?v=69` and `CACHE_NAME` to `project-s-v29`.

### 2026-10-23 - Task Links submenu on Tasks

- Moved the Related Tasks panel off the Dashboard into a collapsible **Task Links** submenu at
  the top of **Tasks** (same toggle style as Settings). Tapping a row still highlights that
  task in the list. Bumped `js/app.js` to `?v=68`, `css/styles.css` to `?v=52`, and
  `CACHE_NAME` to `project-s-v28`.

### 2026-10-23 - Related Tasks group title uses Task Relate

- Each Related Tasks group header now shows unique **Task Relate** values as
  `XXX - task name` after the count, e.g. `2 related tasks (001 - Bootcamp)`.
  Bumped `js/app.js` to `?v=67` and `CACHE_NAME` to `project-s-v27`.

### 2026-10-23 - Task Relate values show Task name

- Task Relate is now shown as `Task-XXX (task name)` on task cards (`Relates ...`), Related Tasks
  rows, and the Related Tasks dropdown. Bumped `js/app.js` to `?v=64` and `CACHE_NAME` to
  `project-s-v24`.

### 2026-10-23 - Related Tasks group title shows Task name

- Each Related Tasks group header now appends unique **Task name** values in parentheses after
  the count, e.g. `2 related tasks (Formulir Binus, Online test BINUS)`. Bumped `js/app.js` to
  `?v=63`, `css/styles.css` to `?v=51`, and `CACHE_NAME` to `project-s-v23`.

### 2026-10-23 - Related Tasks dropdown lists only related Task-IDs

- The **Related Tasks** dashboard dropdown now lists only **Task-IDs** of tasks that have a
  `Task Relate` value. Target-only tasks stay out of the menu. Bumped `js/app.js` to `?v=62`
  and `CACHE_NAME` to `project-s-v22`.

### 2026-10-22 - Related Tasks dashboard panel

- Added a **Related Tasks** panel below **Value Filter** on the Dashboard. It groups tasks that
  have their own `Task Relate` value, including transitive chains, and shows each group with a
  colour dot, related-task count, status badge, and `Relates Task-XXX` reference. Target-only tasks
  are not listed.
- Added a task dropdown to focus one task's connected group (default: all related tasks). Tapping a
  row jumps to the Tasks view with that task's card highlighted.
- Reused the relation grouping for the existing card tinting, now matching Task-IDs
  case-insensitively. Bumped `js/app.js` to `?v=61`, `css/styles.css` to `?v=50`, and
  `CACHE_NAME` to `project-s-v21`.

### 2026-10-20 - Network performance tuning

- **Apps Script init**: `initPayload_()` now reuses the task headers it already read, and
  `getDropdown_()` reads all data validations for a column in one `getDataValidations()` call
  instead of calling `getDataValidation()` once per row (up to 500 rows x 3 columns). This cuts
  backend sheet calls and init latency in API mode. **Redeploy `apps script/Code.gs`** to apply.
- **Service worker**: the cached-shell fallback timeout is now **2s** (was 3s), so slow or flaky
  connections paint the cached app sooner while the network request keeps refreshing in the
  background.
- **Update checks**: `registration.update()` is throttled to once per 60s. `focus` and
  `visibilitychange` often fire together, so the previous code could issue duplicate `sw.js`
  requests.
- **Hard Refresh**: now unregisters every service worker registration, clears Cache Storage, and
  reloads with a one-time `ps_refresh` query. The cache-busted navigation bypasses CDN/browser
  caches for the HTML shell, then the fresh page re-registers the worker. The temporary query is
  removed from the address bar after load. `js/app.js` bumped to `?v=58`.
- Bumped `CACHE_NAME` to `project-s-v18`.

### 2026-10-20 - Scholarship logo, icon and install metadata

- Added a new scholarship-specific vector mark (`icon.svg`): a white **graduation cap** with a
  soft lavender base, its **tassel** leading into a green **check medallion** - education plus
  task completion in one mark. It replaces the raster `pro-s.jpg` in the header and is now the
  favicon. The old standalone animated check badge next to the wordmark was removed.
- The header wordmark is now a lockup: the cap mark, **Project S**, and a **Scholarship Tasks**
  descriptor. The page title, meta description and install metadata use the same wording.
- Generated the raster set from the vector: `favicon.png` (32px), `icon-192.png`,
  `icon-512.png`, `apple-touch-icon.png` (180px, full bleed for iOS) and
  `icon-maskable-512.png` (extra padding for Android's adaptive mask).
- Added `manifest.webmanifest` (`display: standalone`, brand theme colours, all icon sizes) so
  the app can be installed to a home screen with the new branding.
- `sw.js` now precaches `icon.svg` and the manifest instead of the unused `pro-s.jpg`; bumped
  `css/styles.css` to `?v=49` and `CACHE_NAME` to `project-s-v17`.

### 2026-10-02 - Clickable related-task links in delete warning

- Each `Task-ID - name` entry in the sticky cannot-delete warning is now a **bulleted link**.
  Clicking a link jumps to the Tasks view, searches for that `Task-ID`, scrolls its card into
  view, and briefly highlights it (`task-flash`), so the blocking record can be inspected or
  edited.
- The warning text is now `Cannot delete "name".` / `This task is linked to:` / bulleted linked
  task entries / `Remove the relation(s) first.`. Values are `escapeHtml`-escaped before being
  embedded as HTML.
- Tapping a link no longer dismisses the toast (the dismiss handler ignores `pointerdown` on
  `.toast-link`); the toast is dismissed by the click handler after navigation. Task cards now
  carry `data-task-id` / `data-row` attributes for anchor lookups.
- The About card now shows a **`Version : N`** line, resolved from the active service worker
  `CACHE_NAME` (`project-s-vN` -> `N`) via `CacheStorage.keys()`, with a `sw.js` parse fallback
  when no worker is active.
- Bumped `css/styles.css` to `?v=47`, `js/api.js` to `?v=29`, `js/app.js` to `?v=57`, and
  `CACHE_NAME` to `project-s-v15`.

### 2026-10-01 - Multi-line delete-block message

- The **cannot-delete warning** for tasks involved in `Task Relate` relations is now formatted
  as a multi-line list - each related task on its own line, one per line:
  `Cannot delete "name".` / `This ID Task-XXX relate to:` / `Task-XXX - name` (one line per
  related task, including the task's own `Task Relate` target if set) / `Remove the relation first.`
- The toast renders the line breaks (escaped via `escapeHtml`, converted to `<br>`); the toast
  stays **sticky** (tap or press any key to dismiss). The same message format is used by the
  app pre-check, the demo layer, and `Code.gs` `deleteTask_` (live backend).
- Bumped `css/styles.css` to `?v=45`, `js/api.js` to `?v=28`, `js/app.js` to `?v=53`, and
  `CACHE_NAME` to `project-s-v11`.

### 2026-09-30 - Block deleting a related task

- A task **cannot be deleted while it is involved in any relation**: either its own `Task Relate`
  field has data (it links to a parent task) or other tasks point at its `Task-ID`. The check is
  case-insensitive and trimmed, ignores the row being deleted, and is enforced in the app before
  the confirm dialog (and again on confirm), in the demo data layer, and in `Code.gs`
  `deleteTask_`, so direct API calls are covered too.
- The warning names every involved task as `Task-ID - name`, e.g.
  `Cannot delete "Widia Scholarship": this task relates to Task-005 - Surat keterangan OSIS.
  Remove the relation first.` or
  `Cannot delete "Surat keterangan OSIS": 2 tasks relate to it (Task-015 - Visit to Binus
  for update student name; Task-016 - Widia Scholarship). Remove the relation first.`. The
  in-app toast is **sticky** - it stays on screen until you press any key or tap - so the list
  can be read; the same detail is returned by the demo layer and the backend.
- Added `tasksRelatingTo()` / `describeTaskRef()` / `describeTaskList()` (`js/app.js`),
  `listTasksRelatingTo_()` / `describeRelatedTasks_()` / `describeTaskRef_()` (`Code.gs`). Bumped
  `js/api.js` to `?v=27`, `js/app.js` to `?v=52`, and `CACHE_NAME` to `project-s-v10`.

### 2026-09-30 - Visible update banner with Hard Refresh

- Replaced the one-off "Update available" modal with a persistent **"A new version is
  available"** banner pinned below the header, shown whenever a new service worker is detected.
  It carries a **Hard Refresh** button that clears the Cache Storage, triggers a worker update
  check, then reloads - guaranteed to pull the latest build.
- Update detection is now more robust: it reacts to `controllerchange`, `updatefound` /
  `statechange` (installed/activated), and re-checks `registration.update()` whenever the tab
  regains focus or becomes visible, so long-open tabs still surface the prompt. First visits are
  excluded (no controller yet) so new users never see a false "update" prompt.
- Bumped `css/styles.css` to `?v=44`, `js/app.js` to `?v=48`, and `CACHE_NAME` to
  `project-s-v6`.

### 2026-09-13 - Network performance pass

- Added `preconnect` to `docs.google.com` (the gviz read endpoint, used by default) and
  `dns-prefetch` for `docs.google.com` / `script.google.com`, so the cross-origin Google
  connection (DNS + TLS) starts while the HTML is still parsing instead of after the first API
  call.
- The below-the-fold About image (`nbpicon.png`, ~38 KB) now uses `loading="lazy"` with explicit
  `width`/`height`, so it is only fetched when Settings is opened and cannot cause layout shift.
  The header logo uses `decoding="async"`.
- Verified: production serves gzip; gviz replies `no-store` (so the 5-minute `TaskCache` TTL is the
  only throttle and reads can never be served stale from the browser); asset timings ~0.4s.
- `manualRefresh` (`js/app.js`) no longer calls `window.location.reload()`. It already fetched the
  data and repainted via `applyData`, so the reload was a redundant full page navigation (the
  service worker was the old reason for it). The refresh spinner is now cleared on success, and the
  view scrolls to top to match the previous reload behavior. `js/app.js` bumped to `?v=47`.

### 2026-09-13 - Fresh deploys without cache-stale tricks

- Hard refreshes no longer leave an old build on screen. `sw.js` now serves navigations and the
  HTML shell **network-first** with a **3s cap** (cache as fallback, and the request keeps running
  to refresh the cache), while versioned CSS/JS and images stay **cache-first** for instant repeat
  loads. Cache bumped to `project-s-v5`.
- Removed the versioned CSS/JS from the install precache. They were stored under their unversioned
  URL while the page requests `?v=..`, so the install re-downloaded assets the page had already
  fetched. Only unversioned shell files (`./`, `index.html`, images) are precached now, and each
  `?v=` asset is cached once on first use.
- The worker is registered with `updateViaCache: 'none'` (`index.html`) so the browser can never
  serve `sw.js` from its HTTP cache (`max-age=600` on GitHub Pages, `max-age=14400` on the Cloudflare
  preview).
- When an updated worker activates, the app shows an **Update available / Reload** prompt instead of
  silently running the previous version. `js/app.js` bumped to `?v=46`.

### 2026-09-10 - Collapsible Settings submenus

- Google Sheets Connection, Database, and Change Password now each have a clean on/off toggle in
  their header to expand/collapse the panel. Toggles are collapsed by default and the open/closed
  state is remembered per section in `localStorage`. The Security card and lock behavior are
  unchanged; the submenus still hide entirely while Settings is locked. Bumped the service
  worker cache to `project-s-v3` so the new markup is picked up.

### 2026-09-10 - Block duplicate organisation names

- Adding an organisation now rejects a name that already exists (case-insensitive, trimmed) with
  `Organization "X" already exists.` The same check applies when renaming an existing
  organisation (excluding its own row). Enforced in the app, the demo data layer, and `Code.gs`
  (`addOrg_` / `updateOrg_`).

### 2026-09-10 - Lock in-use organisation names (rename protection)

- Editing an organisation that is referenced by one or more tasks now locks the **Name** field
  (read-only, with an inline hint saying how many tasks use it); the **Description** stays
  editable. If a rename is attempted anyway, it is blocked with a message. Enforced in the app,
  in the demo data layer, and in `Code.gs` `updateOrg_`.

### 2026-09-10 - Protect in-use organisations from deletion

- Deleting an organisation now checks whether any task still uses it (matching the task's
  `Organization` field, case-insensitive). If so, the delete is blocked with a message stating
  how many tasks reference it. Enforced in the app before the confirm dialog, in the demo data
  layer, and again in `Code.gs` `deleteOrg_` so direct API calls are covered too.

### 2026-09-10 - Timezone-safe date handling (GMT+7)

- All calendar-date logic now flows through a fixed **GMT+7** offset instead of the device
  timezone. Added `isoDate()` (normalises any date-ish value to a `YYYY-MM-DD` key) and rewrote
  `todayGMT7()`, `fmtDate()`, and `isOverdue()`. Overdue checks compare calendar-date keys, so a
  task is "Overdue" at the end of its due day in GMT+7 regardless of where the device is.
- Backend (`Code.gs`) no longer uses `Date.toISOString()` for sheet date cells (which shifts the
  day for non-UTC timezones); it formats in the spreadsheet timezone and parses `M/D/YYYY`
  strings by components. Writes build dates at local noon, and backup sheet names use the
  spreadsheet timezone. Demo backup names are generated in GMT+7.
- Verified identical results under `America/New_York`, `Asia/Jakarta`, and `Pacific/Kiritimati`.

### 2026-09-10 - Performance: batched reads and delegated events

- **Backend**: `Code.gs` reads whole ranges in one call instead of cell-by-cell in loops
  (`getOrganizations_`, `addOrg_` max-No scan, `firstEmptyDataRow_`, `nextNo_`). This removes
  the N+1 `getRange().getValue()` pattern that dominated latency on larger sheets.
- **Frontend**: task list, organisation list, and status filter chips now use a single delegated
  `click` listener each instead of re-binding a listener per button on every render. Search
  inputs (`Task` and `Organization`) are debounced 150 ms. Typing no longer rebuilds + rebinds
  listeners on every keystroke.

### 2026-09-08 - Organization description

- The Organizations view now supports an optional **Description** per organisation. The
  Add/Edit form gained a `Description` field, shown in small text under each organisation name
  in the list and searchable. Live sheets only need a `Description` column on the Organization
  sheet (or it is ignored); the backend maps by header.

### 2026-09-06 - Task Relate field

- **New `Task Relate` column** (optional) linking a task to an existing **Task-ID**. In the task
  form it is a dropdown built from the current task IDs, each shown as `Task-XXX / task name`;
  a task cannot be related to itself. The value is saved with add/edit, displayed on the task
  card as a `Relates Task-XXX` link tag, and included in search. Demo data ships with sample
  links. Add a `Task Relate` column to the live TaskList sheet to use it there - the backend
  maps by header, so no code change is needed.

### 2026-09-05 - Settings idle lock, password submenu, restore sort

- **Idle lock**: unlocked Settings auto-lock after 5 minutes with no activity (click, tap,
  key, or scroll). Leaving Settings also stops the timer.
- **Change Password**: moved out of Security into its own submenu after Database, with a red
  background. Hidden until Settings is unlocked.
- **Restore list**: backup files (`TaskBAK-dd-mm-yy`) are sorted by date descending (newest
  first), not alphabetically.

### 2026-09-05 - Faster cache-first data loading

- **`js/cache.js`**: in-memory first, deferred `localStorage` writes, no console-log overhead.
  Fresh data (5-minute TTL) is returned without a network round-trip; stale data still renders
  immediately while a background refresh runs.
- **`js/api.js`**: read actions (`init`, `tasks`, `options`, `orgs`) use `TaskCache`. Duplicate
  in-flight reads are coalesced. Write actions clear the cache so the next load fetches live data.
- **`js/app.js`**: if the cache is still fresh, `refresh()` applies it and returns without a
  network call.
- **`sw.js`**: includes `js/cache.js` in the static asset cache.

### 2026-08-22 - Status icons, mobile value filter, FAB visibility

- **Status icons**: each dashboard **status card** and **Status Distribution** bar row now shows a
  status-specific icon (check, clock, pause, alert, sparkle, x, dot) to the left of the label,
  tinted with the status colour. Unknown statuses fall back to a dot.
- **Mobile value filter**: on screens below 768px the Value Filter chips **wrap onto stacked
  lines** instead of a horizontal scroll strip.
- **FAB visibility**: the floating (+) button is now hidden on the **Settings** and
  **Organizations** views; the toolbar "Add" button (which has its own label) remains available.
- **Icons**: added `i-sun` / `i-moon` (theme toggle) and the `i-status-*` set to the SVG sprite.

### 2026-08-21 - Light / dark theme toggle

- **Theme toggle**: a sun/moon icon button in the header switches between **light** and **dark**
  themes. The choice is stored in `localStorage` and, on first visit, follows the OS
  `prefers-color-scheme` setting.
- **No flash on load**: an inline `<head>` script applies the saved theme before first paint.
- **Dark palette**: a `[data-theme="dark"]` variable set in `css/styles.css` drives the whole UI
  (surfaces, text, borders, accents, shadows); hard-coded light tints (value-sum row, about card,
  bottom nav, db block, demo banner, task-card hover) have explicit dark overrides.
- **Browser chrome**: the `theme-color` meta is updated to match the active theme.

### 2026-08-20 - HTML audit fixes

- **Fixed invalid HTML**: removed a stray duplicate `</script>` tag on the `js/app.js` include.
- **Icon sprite**: replaced the 16 duplicated inline SVG icons in `index.html` with a single hidden
  `<symbol>` sprite referenced via `<use href="#i-...">`. Each icon is now defined once (smaller
  file, DRY, easier to re-theme).
- **Accessibility**: added `aria-label` to icon-only buttons (FAB, modal close buttons) and
  `aria-hidden="true"` to decorative SVGs.
- **Security**: removed the hard-coded default password hint (`00000`) from the Settings UI text.
  The default is still enforced in `js/app.js` (`DEFAULT_PWD`) - change it before deploying.
