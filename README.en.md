# JIRA Tasks Panel (DeepSeek Harness Plugin)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

[中文](README.md) · **English**

JIRA inside DeepSeek Harness: the **open / reopened** issues assigned to you show up **below the composer input**, and the **left sidebar** gains a **JIRA statistics** entry for project progress, version progress, and each version's issue list. Read-only — it never modifies JIRA.

<img width="1898" alt="JIRA tasks panel below the composer input" src="https://github.com/user-attachments/assets/d14d0bd4-4f9f-4aa8-9af8-b8a02a2b7296" />

---

## Quick start (3 steps)

1. **Install the plugin** (browser / web)

   ```bash
   dsh plugin --profile web add dsh-jira-tasks
   ```

   **Restart DSH** afterwards.

2. **Set the JIRA base URL and token**: Settings → **JIRA / Confluence** → fill in both → a **green** light means it works. For Confluence, fill in its URL and token in the same page; once configured, a **Confluence space** dropdown appears at the top of the JIRA statistics page so you can pick the publishing space for the workspace that owns the current project.

   <img width="1590" alt="Settings → JIRA / Confluence: address, token and connection light" src="https://github.com/user-attachments/assets/af5f11c6-aa9a-4c3b-84ca-cff6c0017b22" />

3. **Set the project key**: click **⚙** on the right of the panel header, enter the project key (e.g. `HCPFYH1`), save — it queries immediately.

---

## Interface

| Where | What | What you can do |
|---|---|---|
| Below the composer | My tasks panel | See your open / reopened issues, click one to open JIRA |
| Left sidebar "JIRA 统计" | Project statistics page | Switch projects, see totals and completion, track versions |
| Version list → version name | Version details | See that version's own statistics (total / done / in progress / to do / completion) plus all its issues, sort by header, your own first |
| Version issue row → right-click / ⋯ | Usage statistics | Pick workspace conversations, total tokens and approach, publish a Confluence page, and link the JIRA issue |

### 1. My tasks panel

Shown in both new and active sessions, **collapsed** by default into one header line with the issue count:

- Click the header to expand / collapse the list (newest update first, up to 50 issues)
- Each issue carries a **status badge** (new / in progress / other), priority and type labels
- Click **⟳** to refresh now; click an issue to open its JIRA detail in a **new tab**
- Click **⚙** to change the project key and JQL

<img width="1972" alt="Expanded issue list with status badges and labels" src="https://github.com/user-attachments/assets/9f543e04-a5ad-4b86-85c8-baa2de26f44e" />

### 2. Statistics page

Click **JIRA 统计** in the left sidebar. It is a global page, independent of session and workspace.

<img width="1400" alt="Statistics page: overview cards and the version-statistics list" src="https://raw.githubusercontent.com/liu3734/jira-tasks-dsh-plugin/main/docs/images/stats-overview.webp" />

- **One input box** at the top: its dropdown lists the project keys you already configured (labelled with their workspace), and you can type a project key and press Enter instead
- Once Confluence is configured, a **Confluence space** dropdown appears next to Refresh: pick the publishing space for the workspace that owns the current project key; leave it unset to keep publishing to the current user's Confluence personal space. The choice is stored per workspace in this browser (same config as the project key / JQL); when the same project key is configured in several workspaces, a workspace selector appears beside it
- **Overview cards**: total issues, done, in progress, todo, completion rate
- **Version statistics**: newest release date first, **10 versions per page** with Previous / Next; each row shows release state, release date, issue count, todo / in progress / done and completion
- **⟳ Refresh** updates in the background — no interruption, no full-page flash
- Switching back to a project you already viewed **renders the cache instantly**, then refreshes silently
- Remembers the last project you viewed and reopens on it

### 3. Version details

Click any version name: the top overview **switches to that version's scope** (replacing the project overview instead of stacking below it), followed by its issue list.

<img width="1400" alt="Version issue list: sortable headers, your own issues first" src="https://raw.githubusercontent.com/liu3734/jira-tasks-dsh-plugin/main/docs/images/version-tasks.webp" />

- **Overview switches to the version**: total, done, in progress, to do, completion — counting only issues whose `fixVersion` is this version
- **Click a header to sort**: key / summary / status / priority / type / assignee / updated — click again to reverse
- **Your own issues are listed first** by default, the rest by newest update
- Issue keys are clickable and open JIRA in a new tab
- "← Back to versions" returns to the version list

### 4. Conversation usage statistics

**Right-click** any issue in the version list (or click `⋯` at the end of the row) → **Usage statistics**:

- **Pick a workspace**: defaults to the workspace configured with the current project key; switchable
- **Pick conversations**: lists the workspace's top-level sessions, 10 per page, searchable by title / session ID; up to 12 per run
- **Confluence (optional)**: the Confluence tree picker below the workspace selector fuzzy-searches page titles in that workspace's Confluence space and shows the matches as a **tree** — the ancestor nodes of each match are kept (expand / collapse), and clicking any node makes it the parent page of the new report page. Leave it unselected to place the report at the space root
- **Statistics and publish**: the Host reads each selected session's `assistant/message.usage` and reasoning blocks, producing token totals and approach excerpts
- Then it **creates a new session in that workspace** (using the **PTC preset** by default): the initial prompt only carries the JIRA/workspace context and session IDs; the session first calls `read_usage_sessions` to read the source conversations by ID, then writes a Chinese Markdown report focused on what they discussed and solved (token usage is only a small appendix; no tool-call details), and finally calls the plugin tool `publish_usage_report`, which:
  - creates a page in the Confluence **space** chosen for that workspace at the top of the statistics page (or in the user's **personal space** when none is set) — and, if a page was picked in the dialog, as a child of that page; its title matches the JIRA link text: `JIRA key · spend x.xM · N sessions · model info` (no date; title collisions get a numeric suffix such as `(2)`)
  - the body does not repeat the page title: the Host strips a leading Markdown H1 before publishing, so the page starts at "概览"
  - adds a JIRA remote link from the issue to that page, with relationship **spend on**, the Confluence icon, and hyperlink text `JIRA key · spend x.xM · N sessions · model info` (M tokens, i.e. millions, one decimal); reruns update the existing spend-on link instead of adding another
- The new session appears in the left sidebar; open it to watch the analysis. It replies with the Confluence page URL when done.

Prerequisites: JIRA and Confluence base URLs/tokens are configured under Settings → JIRA / Confluence; the Confluence token may create pages in the chosen space (without a chosen space, the account needs a personal space); the JIRA token may create links. The report is generated by the new session — review it in the conversation before relying on it.

> This feature needs the DSH session/workspace/query/tool services available since 0.2.x (0.3.x and 0.4.x keep the same services) (`sessionController` / `workspaceRegistry` / `sessionQuery` / `tools`). When they are absent, Usage statistics reports that it is unavailable; the JIRA panel, statistics page, and settings page are unaffected. Since DSH 0.4 a workspace's directory comes from its default environment (`Workspace.path` was removed); the plugin reads `environments.mainDirectory(defaultEnvironmentId)` and still falls back to `workspace.path` on older releases.

---

## Configuration

Everything lives in **Settings → JIRA / Confluence** (left navigation, below Agent presets). The same card in the Plugins panel is the same form — either entry point works.

### JIRA base URL and token

| Field | What to enter | Where it is stored |
|---|---|---|
| JIRA base URL | e.g. `http://jira.example.com/` | Plugin config, readable back in the form |
| Access token / PAT | Your JIRA personal access token | Credential store; the UI only shows "configured" |

- Auth is auto-detected: a token containing `:` uses Basic, otherwise Bearer
- Saving with the token left blank keeps the current value; click **Clear settings token** to fall back to the environment variable
- Saving with the address left blank removes the setting and falls back to `JIRA_BASE_URL` from the environment / credential file

**Connection light** (one per JIRA / Confluence group):

| Light | Meaning |
|---|---|
| 🟢 Green | Address and token work; the current user is shown |
| 🔴 Red | Unusable; the service's reason is shown (e.g. 401) |
| ⚪ Grey | Address or token not configured |

Opening the card auto-probes JIRA; Confluence is probed automatically once an address or token is configured. Saving re-probes both. Click **Test connection** next to each status light to verify **unsaved input** immediately.

### Confluence base URL and token (optional)

The same card has a **Confluence** group below JIRA, with the same fields:

| Field | What to enter | Where it is stored |
|---|---|---|
| Confluence base URL | e.g. `http://wiki.example.com/`; for Cloud include `/wiki` | Plugin config, readable back in the form |
| Confluence access token / PAT | Your Confluence personal access token | Credential store; the UI only shows "configured" |

- The test probes `GET /rest/api/user/current` and shows the current user on success
- Auth works like JIRA: a token containing `:` uses Basic, otherwise Bearer; the settings token wins over the environment
- Saving with the address left blank removes the setting and falls back to `CONFLUENCE_BASE_URL`

### Project key and JQL (saved per workspace)

- **Project key**: e.g. `HCPFYH1` — queried immediately after saving, auto-loaded by new sessions in that workspace
- **JQL**: leave empty for the default query, or write your own; `{projectKey}` / `{key}` is replaced with the project key

Default query (Chinese workflow status names):

```jql
project = "{projectKey}" AND status in ("开启", "重新开启") AND assignee = currentUser() ORDER BY updated DESC
```

> Teams using English statuses (Open / Reopened) just set a custom JQL in ⚙.

### Confluence space (saved per workspace)

Once the Confluence base URL and token are configured, the JIRA statistics page shows a **Confluence space** dropdown in the top bar (between Refresh and the update time):

- The options are the spaces visible to the current Confluence token (`/rest/api/space`, sorted by name); "不设置（发布到个人空间）" keeps the original personal-space behaviour
- With a space selected, a **Confluence** page tree appears below the workspace selector in the Usage statistics dialog: fuzzy-search page titles in that space; the results keep their **ancestor nodes**, can be expanded / collapsed, and a clicked node becomes the parent page. Leaving it unselected puts the report at the space root
- The choice is stored in that **workspace's** local config, alongside its project key / JQL; Usage statistics publishes the new report into that space, keeping the same JIRA link
- If the same project key is configured in several workspaces, a workspace dropdown appears so each can have its own space; the picked workspace is remembered per project key and is also the default for Usage statistics
- A manually typed project key that is not bound to a workspace shows "未绑定工作区"; set the project key for that workspace in the session panel's ⚙ first
- Saving the project key / JQL later in the ⚙ editor keeps the selected space

### Using environment variables (optional)

Instead of the settings card, you can use the launching environment or `~/.dsh/.credentials.yaml`:

```yaml
JIRA_BASE_URL: "http://jira.example.com/"
JIRA_API_TOKEN: "<PAT or user:token>"
CONFLUENCE_BASE_URL: "http://wiki.example.com/"
CONFLUENCE_API_TOKEN: "<PAT or user:token>"
```

Precedence:

- JIRA base URL: settings card > `JIRA_BASE_URL` > `JIRA_URL`
- JIRA token: settings card > `JIRA_API_TOKEN` > `JIRA_TOKEN`
- Confluence base URL: settings card > `CONFLUENCE_BASE_URL` > `CONFLUENCE_URL` > `WIKI_BASE` > `WIKI_URL`
- Confluence token: settings card > `CONFLUENCE_API_TOKEN` > `CONFLUENCE_TOKEN` > `WIKI_TOKEN`

> Existing wiki settings (`WIKI_BASE` / `WIKI_TOKEN`) are used as fallbacks automatically.

**The settings card wins over the environment**, so it can override an already-exported `JIRA_API_TOKEN` / `CONFLUENCE_API_TOKEN`.

---

## Desktop app (DeepSeek Harness.app)

The Desktop app uses its own `desktop` profile and only accepts the Desktop-provided `dsh` command (an npm-installed `dsh` refuses to operate on that profile):

1. Open the Desktop app once (to initialize the profile), then **quit it completely** (macOS: `Cmd+Q`; closing the window is not enough)
2. Menu → **Manage dsh Command** → Install, to put the Desktop's own `dsh` on your PATH
3. Install the plugin:

   ```bash
   dsh plugin --profile desktop add dsh-jira-tasks
   ```

4. Reopen the Desktop app

> The Desktop app and the browser **do not share configuration**: project key / JQL are stored per page origin, so configure each surface once. The JIRA / Confluence base URLs and tokens come from the same settings, so they need no duplication.

---

## Upgrade and uninstall

```bash
# upgrade
dsh plugin --profile web add dsh-jira-tasks@latest

# uninstall (browser / Desktop)
dsh plugin --profile web remove dsh-jira-tasks
dsh plugin --profile desktop remove dsh-jira-tasks
```

**Restart DSH** after upgrading.

---

## Troubleshooting

<details>
<summary>The panel does not appear after installing</summary>

- Make sure DSH was **restarted** (fully quit and reopen the Desktop app)
- Make sure `dsh.profile.bundles` in the profile lists `"dsh-jira-tasks"` (browser: `~/.dsh/profiles/web/package.json`; Desktop: `~/.dsh/profiles/desktop/package.json`). This is the most common cause of a silent no-show — add the entry by hand
- The DSH version must be within the `0.1.7` – `0.4.x` range (`engines.dsh: >=0.1.7-rc.2 <0.5.0-0`), otherwise the bundle is skipped
- The Desktop panel says "unconfigured" although you configured it: the Desktop and the browser keep separate project configurations, so configure both
</details>

<details>
<summary>The panel shows "query failed"</summary>

| Message | Fix |
|---|---|
| Project key not set | Click ⚙ on the header and enter the project key |
| JIRA base URL not configured | Fill in the address under Settings → JIRA / Confluence |
| JIRA token not configured | Fill in the token under Settings → JIRA / Confluence |
| 401 … | Invalid token or wrong auth scheme; re-enter the token and verify with **Test connection** |
| Cannot parse JIRA response | Network / proxy problem; check whether the machine can reach JIRA |
</details>

<details>
<summary>Clicking a version shows "interface returned an empty response (HTTP 405)"</summary>

The page was updated but the background process still runs the old plugin. **Fully quit and reopen DSH** (refreshing the page is not enough).
</details>

<details>
<summary>Confluence test returns 404</summary>

- For Confluence Cloud, include `/wiki` in the address (e.g. `https://your-site.atlassian.net/wiki`)
- Server / Data Center usually uses the root address (e.g. `http://wiki.example.com/`)
- The probe is `GET /rest/api/user/current`
</details>

<details>
<summary>Statistics differ from JIRA</summary>

- Status classification follows JIRA's `statusCategory`: any status a workflow maps to the done category counts as done
- Sub-tasks are included
- At most 20,000 issues are scanned per request; beyond that the page shows "only the first N issues" at the top
</details>

<details>
<summary>Manual install without npm</summary>

1. Copy this repository into the profile's `packages/dsh-jira-tasks/` (skip `.git/`)
2. Edit that profile's `package.json`: add `"dsh-jira-tasks": "file:./packages/dsh-jira-tasks"` to `dependencies` and `"dsh-jira-tasks"` to `dsh.profile.bundles`
3. Run `pnpm install` in the profile directory, then restart DSH
</details>

---

## Compatibility

| Dimension | Coverage |
|---|---|
| DSH versions | `0.1.7` – `0.4.x` (`engines.dsh: >=0.1.7-rc.2 <0.5.0-0`; verified on 0.3.0-rc.1 and 0.4.0-rc.1) |
| DSH 0.4 adaptation | Workspace directories come from the default environment (falling back to `Workspace.path` on older releases); Cordis associated service keys handle both `remote:<namespace>` (0.4+) and `remote.<namespace>` (0.3.x) |
| Surfaces | Browser (`dsh web`) and the Desktop app, DeepSeek Harness.app (Electron) |
| Theme | Adapts to light / dark themes |
| JIRA | Server / Data Center REST API v2, PAT (Bearer) or Basic auth |
| Confluence | Server / Data Center REST API; for Cloud include `/wiki` in the address |

## License

MIT
