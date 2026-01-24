# ADO Dashboard API Integration Plan

## What This Document Covers

This plan explains how to upgrade the dashboard from a "manual upload" experience to a "live connection" with Azure DevOps. Instead of exporting a CSV file and uploading it, users will click a button, sign in, and see their data automatically.

**Think of it like this:** Currently, the dashboard is like a photo album—you take snapshots (CSV exports) and view them. After this upgrade, it becomes like a live video feed—always showing the current state of your work items.

---

## How the Dashboard Works Today

The current dashboard works in four steps:

1. **You export** a CSV file from Azure DevOps (manually)
2. **You upload** that file to the dashboard
3. **The browser processes** the data and shows charts/stats
4. **You lose everything** when you close the browser or refresh

**The problem:** Your data is only as fresh as your last export. If someone closes a bug right after you exported, you won't see it until you export again.

---

## Three Ways to Connect to Azure DevOps

### Option A: Direct Browser Connection (Simplest)

```
Your Browser  ──────►  Azure DevOps API
   │                        │
   │   "Hey ADO, show me    │
   │    my work items"      │
   │                        │
   │◄───────────────────────│
   │   "Here's 500 items"   │
```

**Analogy:** Like using your phone to check your bank balance directly through the banking app. Your phone talks straight to the bank.

**How it works:**
- You click "Connect to Azure DevOps"
- You sign in with your Microsoft account (same as when you log into ADO)
- The dashboard fetches your data directly from Azure DevOps
- Everything happens in your browser—no middleman

**Good because:**
- Simple to set up and run
- Works on localhost immediately
- You only see data you already have access to
- No server to maintain

**Watch out for:**
- Need to register an "app" in Azure (one-time setup, ~10 minutes)
- Each user makes their own API calls (could be slow for very large datasets)

**Best for:** Getting started, personal use, small teams

---

### Option B: Add a Helper Server (More Robust)

```
Your Browser  ──────►  Helper Server  ──────►  Azure DevOps API
   │                      │                        │
   │  "Show dashboard"    │   "Fetch data for     │
   │                      │    this user"          │
   │◄─────────────────────│◄───────────────────────│
   │  "Here's your data"  │   "Here's 500 items"  │
```

**Analogy:** Like using a travel agent to book flights. You tell the agent what you want, they talk to the airlines, and give you the results. The agent can also remember your preferences and check for deals.

**How it works:**
- A small server runs alongside the dashboard
- Users still sign in with their own accounts
- The server fetches data on their behalf and can cache results
- Dashboard talks to the helper server, not directly to Azure DevOps

**Good because:**
- Can cache data (faster repeat visits)
- Can add features like scheduled refreshes
- Better for teams (shared cache)
- Can log who accessed what (audit trail)

**Watch out for:**
- Need to run a server (even a simple one)
- Slightly more complex setup

**Best for:** Team dashboards, when you want caching/speed improvements

---

### Option C: Scheduled Sync with Database (Enterprise)

```
                    ┌──► Database ◄──┐
                    │                │
Your Browser ───►  Server          Background Sync ───► Azure DevOps
                    │                    │
              (reads from DB)      (updates every hour)
```

**Analogy:** Like a news website. Journalists gather stories throughout the day, editors publish them to the website, and you read the website. You're not talking to journalists directly—you're reading what's been prepared for you.

**How it works:**
- A background process syncs data from Azure DevOps to a database (e.g., every hour)
- Users sign in with their company accounts (Azure AD)
- The dashboard shows data from the database, not live from ADO
- Custom rules control who sees what

**Good because:**
- Fastest performance (data is local)
- Can store historical data for trends
- Works even if Azure DevOps is slow/down
- Full control over access permissions

**Watch out for:**
- Data is not real-time (updated on schedule)
- Requires database setup and maintenance
- Need to implement permission rules yourself

**Best for:** Large organizations, compliance requirements, advanced analytics

---

## Security: What You Need to Know

### The Big Picture

When you connect any application to Azure DevOps, you're giving it permission to read (and possibly modify) your work items. Security is about making sure:

1. **Only authorised users** can access the dashboard
2. **Credentials (passwords/tokens)** are never exposed
3. **Users see only what they should** see in Azure DevOps
4. **Someone can't trick the system** into showing them other people's data

### Two Ways to Authenticate (Prove Who You Are)

#### Personal Access Token (PAT) — Not Recommended for Browser Use

**What is it?** A special password you create in Azure DevOps that lets applications act as you.

**Analogy:** It's like giving someone a copy of your house key. They can come in anytime, and you can't tell when they did.

**The problem:** If you paste a PAT into a browser-based app:
- Browser extensions could steal it
- It could be saved in browser history
- Anyone with access to your computer could find it
- The PAT often has more permissions than needed

**Verdict:** Fine for personal scripts. **Not recommended** for this dashboard.

---

#### OAuth 2.0 (Microsoft Sign-In) — Recommended

**What is it?** The same "Sign in with Microsoft" you use for many websites.

**Analogy:** It's like a hotel key card. The hotel (Microsoft) controls access, the card only works for a short time, and they know exactly when you used it.

**How it works:**
1. You click "Sign in"
2. Microsoft's login page appears (not our dashboard)
3. You enter your password **on Microsoft's site** (we never see it)
4. Microsoft gives the dashboard a temporary pass (token)
5. The token expires after a short time and can be revoked

**Why it's better:**
- Dashboard never sees your password
- Tokens are temporary (usually 1 hour)
- Easy to revoke access if needed
- Works with your company's existing security policies (MFA, etc.)

---

### Security Risks and How We Handle Them

| Risk | What Could Happen | How We Prevent It |
|------|-------------------|-------------------|
| **Stolen login** | Someone uses your credentials | OAuth means we never see your password. Microsoft handles login. |
| **Malicious content** | A work item title contains code that runs in your browser | We sanitise (clean) all data before displaying it |
| **Session hijacking** | Someone takes over your session | Short-lived tokens, secure cookies |
| **Unauthorised access** | Someone sees work items they shouldn't | We use ADO's built-in permissions—you only see what ADO allows |

### Security Checklist (What We'll Implement)

- [ ] OAuth 2.0 with PKCE (secure browser authentication)
- [ ] Content Security Policy (prevents code injection)
- [ ] Data sanitisation (clean all work item content before display)
- [ ] HTTPS only (encrypted connections)
- [ ] No credential storage in browser (tokens kept in session only)

---

## Running on Localhost (Development Setup)

For initial development, you'll run everything on your own computer at `http://localhost:3000` (or similar).

### What You'll Need

1. **A web server for the HTML file** (even a simple one)
2. **Azure AD App Registration** (free, one-time setup)
3. **Your Azure DevOps organization URL**

### Localhost Setup Steps

#### Step 1: Register an Azure AD Application

This tells Microsoft "there's an app called 'ADO Dashboard' that users might want to sign into."

1. Go to [Azure Portal](https://portal.azure.com) → Azure Active Directory → App registrations
2. Click "New registration"
3. Fill in:
   - Name: `ADO Dashboard (Dev)`
   - Supported account types: "Accounts in this organizational directory only"
   - Redirect URI: Select "Single-page application (SPA)" and enter `http://localhost:3000`
4. Click Register
5. Copy the **Application (client) ID** — you'll need this
6. Copy the **Directory (tenant) ID** — you'll need this too

#### Step 2: Grant API Permissions

Still in the Azure Portal:

1. Go to "API permissions" in your app
2. Click "Add a permission"
3. Select "Azure DevOps"
4. Check `user_impersonation` (allows the app to act as you)
5. Click "Add permissions"

#### Step 3: Run a Local Web Server

The simplest options:

**Using Python (if installed):**
```bash
cd /path/to/ADO-Dashboard
python -m http.server 3000
```

**Using Node.js (if installed):**
```bash
npx serve -l 3000
```

**Using VS Code:**
- Install "Live Server" extension
- Right-click `index.html` → "Open with Live Server"

#### Step 4: Test the Connection

Open `http://localhost:3000` in your browser. After we implement the OAuth code:
1. Click "Connect to Azure DevOps"
2. Sign in with your Microsoft account
3. Grant permission when prompted
4. See your live data!

### Localhost vs Production: What Changes?

| Aspect | Localhost | Production |
|--------|-----------|------------|
| URL | `http://localhost:3000` | `https://yourdomain.com` |
| HTTPS | Not required | **Required** |
| App Registration | Redirect to localhost | Redirect to production URL |
| Purpose | Development & testing | Real users |

You'll need to add the production URL to your App Registration's redirect URIs when you deploy.

---

## Implementation Plan

### Phase 1: Live Data Connection (Read-Only)

**What we'll build:**
- Replace "Upload CSV" with "Connect to Azure DevOps" button
- Add Microsoft sign-in flow (OAuth)
- Fetch work items directly from ADO API
- Display them using existing charts/tables
- Settings panel for organization/project
- Refresh button

**Effort estimate:** 3-4 hours

**Breakdown:**
| Task | Time |
|------|------|
| Add MSAL.js library for authentication | 15 min |
| Create auth configuration | 30 min |
| Build login/logout UI | 30 min |
| Create settings panel (org/project inputs) | 30 min |
| Create API client to fetch work items | 1 hour |
| Convert CSV field names to API field names | 30 min |
| Add loading states and error handling | 30 min |
| Testing and debugging | 30 min |

---

### Phase 2: Core Interactive Features

**What we'll build:**
- Quick status updates (dropdown in modal and table)
- Reassign work items
- Drag-and-drop on Kanban board
- Add comments to work items

**Effort estimate:** 5-6 hours

**Breakdown:**
| Task | Time |
|------|------|
| Add `vso.work_write` scope to auth | 15 min |
| Create generic "update work item" API function | 30 min |
| Status change dropdown in detail modal | 1 hour |
| Reassign dropdown in detail modal | 45 min |
| Drag-and-drop library setup for board | 1 hour |
| Connect drag-drop to status update API | 1 hour |
| Comments section - display existing | 45 min |
| Comments section - add new comment | 45 min |

---

### Phase 3: Advanced Editing

**What we'll build:**
- Inline editing for key fields (Priority, Story Points, Sprint)
- Sprint planning actions (move items between sprints)
- Quick create new work items
- Bulk operations (multi-select + action)

**Effort estimate:** 6-8 hours

**Breakdown:**
| Task | Time |
|------|------|
| Inline edit component (click-to-edit pattern) | 1 hour |
| Apply to Priority, Story Points, Tags | 1.5 hours |
| Sprint dropdown and move functionality | 1 hour |
| Quick create modal with minimal fields | 1.5 hours |
| Multi-select checkboxes in table | 1 hour |
| Bulk action bar (status, assign, tag) | 2 hours |

---

### Phase 4: Polish & Power Features

**What we could add:**
- Auto-refresh on a timer (every 5 minutes)
- Live change notifications
- Keyboard shortcuts
- Undo for recent actions
- Export current view to CSV
- Multiple project support

**Effort estimate:** 3-5 hours (depending on features chosen)

---

## Azure DevOps API Quick Reference

### The Main Endpoints We'll Use

| What | Endpoint | Purpose |
|------|----------|---------|
| Run a query | `POST /_apis/wit/wiql` | Get list of work item IDs |
| Get work items | `GET /_apis/wit/workitems?ids=1,2,3` | Get full details for items |
| Get iterations | `GET /_apis/work/teamsettings/iterations` | Get sprint information |

### How API Fields Map to CSV Columns

The API uses different names than the CSV export. Here's the translation:

| CSV Column | API Field |
|------------|-----------|
| ID | `System.Id` |
| Work Item Type | `System.WorkItemType` |
| Title | `System.Title` |
| State | `System.State` |
| Assigned To | `System.AssignedTo` (object with `displayName`) |
| Area Path | `System.AreaPath` |
| Iteration Path | `System.IterationPath` |
| Created Date | `System.CreatedDate` |
| Changed Date | `System.ChangedDate` |
| Closed Date | `Microsoft.VSTS.Common.ClosedDate` |
| Tags | `System.Tags` |
| Comment Count | `System.CommentCount` |
| Story Points | `Microsoft.VSTS.Scheduling.StoryPoints` |
| Priority | `Microsoft.VSTS.Common.Priority` |
| Parent | `System.Parent` |

### Example: Fetching All Work Items

```javascript
// 1. First, run a WIQL query to get IDs
const query = {
  query: `SELECT [System.Id] FROM WorkItems
          WHERE [System.TeamProject] = 'MyProject'
          ORDER BY [System.ChangedDate] DESC`
};

const queryResult = await fetch(
  `https://dev.azure.com/myorg/myproject/_apis/wit/wiql?api-version=7.0`,
  {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${accessToken}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify(query)
  }
);

// 2. Then fetch the actual work items (in batches of 200)
const ids = queryResult.workItems.map(w => w.id).join(',');
const items = await fetch(
  `https://dev.azure.com/myorg/myproject/_apis/wit/workitems?ids=${ids}&$expand=all&api-version=7.0`,
  {
    headers: { 'Authorization': `Bearer ${accessToken}` }
  }
);
```

---

## What Changes When Powered by API

This is where it gets exciting. With live API access, the dashboard transforms from a "look at the data" tool into a "work with the data" tool. You can make changes directly without switching to Azure DevOps.

### Current Dashboard vs API-Powered Dashboard

| Feature | Today (CSV) | With API |
|---------|-------------|----------|
| View work items | Yes | Yes |
| See latest data | No (stale snapshot) | **Yes (live)** |
| Change item status | No | **Yes** |
| Reassign items | No | **Yes** |
| Update fields | No | **Yes** |
| Add comments | No | **Yes** |
| Move items between sprints | No | **Yes** |
| Create new items | No | **Yes** |
| Drag-and-drop on board | No | **Yes** |

---

### Feature 1: Quick Status Updates

**What it does:** Change a work item's state without leaving the dashboard.

**Where it appears:**
- In the ticket detail modal (popup)
- On the Kanban board view
- In the tickets table

**Example interaction:**

```
┌─────────────────────────────────────────────────┐
│  #12345 - Fix login button alignment            │
│                                                 │
│  Status: [Active ▼]                             │
│          ┌──────────────┐                       │
│          │ ○ New        │                       │
│          │ ● Active     │  ← Click to change    │
│          │ ○ Resolved   │                       │
│          │ ○ Closed     │                       │
│          └──────────────┘                       │
└─────────────────────────────────────────────────┘
```

**Analogy:** Like changing the status of an order on Amazon from "processing" to "shipped"—you pick from a dropdown and it updates immediately.

**API used:** `PATCH /_apis/wit/workitems/{id}`

**What happens behind the scenes:**
1. User selects new status
2. Dashboard shows a brief "Saving..." indicator
3. API call updates the work item in ADO
4. Dashboard refreshes that item's data
5. All charts/stats update to reflect the change

**Effort to implement:** ~1 hour

---

### Feature 2: Reassign Work Items

**What it does:** Change who's responsible for a work item.

**Where it appears:**
- Ticket detail modal
- Team view (drag between team members)
- Tickets table

**Example interaction:**

```
┌─────────────────────────────────────────────────┐
│  Assigned To: [Sarah Chen ▼]                    │
│               ┌─────────────────┐               │
│               │ 🔍 Search...    │               │
│               ├─────────────────┤               │
│               │ Sarah Chen      │               │
│               │ Mike Johnson  ← │               │
│               │ Alex Kim        │               │
│               │ Unassigned      │               │
│               └─────────────────┘               │
└─────────────────────────────────────────────────┘
```

**Why it's useful:** During standup, you notice an item should be reassigned. Instead of:
1. Opening Azure DevOps
2. Finding the item
3. Editing it
4. Saving

You just click the name and pick someone else.

**API used:** `PATCH /_apis/wit/workitems/{id}` with `System.AssignedTo` field

**Effort to implement:** ~1 hour

---

### Feature 3: Drag-and-Drop Kanban Board

**What it does:** Move items between columns (states) by dragging them.

**Current board view:** Shows items organized by state, but dragging does nothing.

**With API:** Dragging a card from "Active" to "Resolved" actually changes its state in ADO.

```
┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│    New      │  │   Active    │  │  Resolved   │
├─────────────┤  ├─────────────┤  ├─────────────┤
│ ┌─────────┐ │  │ ┌─────────┐ │  │             │
│ │ #123    │ │  │ │ #456    │─┼──┼──►          │
│ │ Task A  │ │  │ │ Task B  │ │  │  ┌─────────┐│
│ └─────────┘ │  │ └─────────┘ │  │  │ #456    ││
│             │  │             │  │  │ Task B  ││
│             │  │             │  │  └─────────┘│
└─────────────┘  └─────────────┘  └─────────────┘
        Drag #456 from Active to Resolved
```

**Analogy:** Like moving a card on a Trello board—drag it to a new column and it's done.

**API used:** `PATCH /_apis/wit/workitems/{id}` with `System.State` field

**Effort to implement:** ~2 hours (need drag-drop library + API integration)

---

### Feature 4: Inline Field Editing

**What it does:** Edit any field directly in the detail view.

**Fields that could be editable:**

| Field | Edit Type | Use Case |
|-------|-----------|----------|
| **Title** | Text input | Fix typos, clarify scope |
| **Priority** | Dropdown (1-4) | Reprioritise during planning |
| **Story Points** | Number input | Adjust estimates |
| **Sprint/Iteration** | Dropdown | Move to different sprint |
| **Tags** | Multi-select | Add/remove labels |
| **Description** | Rich text editor | Update requirements |
| **Area Path** | Dropdown | Move to different team |

**Example: Editing Priority**

```
Before click:     Priority: 2

After click:      Priority: [2 ▼]
                           ┌────┐
                           │ 1  │  ← Critical
                           │ 2  │  ← High
                           │ 3  │  ← Medium
                           │ 4  │  ← Low
                           └────┘

After selection:  Priority: 1  ✓ Saved
```

**Design principle:** Fields look like normal text until you click them, then they become editable. This keeps the interface clean.

**Effort to implement:** ~2-3 hours for core fields

---

### Feature 5: Add Comments

**What it does:** Add a comment/discussion to a work item without leaving the dashboard.

**Where it appears:** New "Comments" section in the ticket detail modal.

**Example:**

```
┌─────────────────────────────────────────────────┐
│  Comments (3)                                   │
├─────────────────────────────────────────────────┤
│  Sarah Chen • 2 hours ago                       │
│  Waiting on API team for endpoint specs.        │
│                                                 │
│  Mike Johnson • Yesterday                       │
│  Started work on this. ETA is Friday.           │
│                                                 │
│  ┌───────────────────────────────────────────┐ │
│  │ Type your comment here...                 │ │
│  │                                           │ │
│  └───────────────────────────────────────────┘ │
│                              [Add Comment]      │
└─────────────────────────────────────────────────┘
```

**Why it's useful:** Quick updates during standup or when reviewing items. "Blocked waiting for X" is a common comment that's faster to add here than in ADO.

**API used:** `POST /_apis/wit/workitems/{id}/comments`

**Effort to implement:** ~1-2 hours

---

### Feature 6: Sprint Planning Actions

**What it does:** Move items between sprints directly from the Sprint view.

**Current Sprint view:** Shows items grouped by sprint (read-only).

**With API:**
- Drag items between sprints
- Use a "Move to Sprint" button
- Bulk-move selected items

**Example:**

```
┌─────────────────────────────────────────────────────────┐
│  Sprint 45 (Current)                    [+ Add Items]   │
├─────────────────────────────────────────────────────────┤
│  ☐ #123 - User login feature          Sarah   Active    │
│  ☐ #124 - Password reset              Mike    New       │
│  ☑ #125 - Session timeout fix         Alex    Active    │
│  ☑ #126 - Remember me checkbox        Sarah   New       │
│                                                         │
│  Selected: 2 items    [Move to Sprint: [Sprint 46 ▼]]   │
└─────────────────────────────────────────────────────────┘
```

**API used:** `PATCH /_apis/wit/workitems/{id}` with `System.IterationPath` field

**Effort to implement:** ~2 hours

---

### Feature 7: Quick Create

**What it does:** Create new work items directly from the dashboard.

**Where it appears:**
- "+" button in header
- "Add Task" button under an Epic/Feature
- Quick-add row at bottom of board columns

**Minimal creation form:**

```
┌─────────────────────────────────────────────────┐
│  Create New Work Item                     [×]   │
├─────────────────────────────────────────────────┤
│                                                 │
│  Type:     [Task ▼]                             │
│                                                 │
│  Title:    [_________________________________]  │
│                                                 │
│  Sprint:   [Sprint 45 (Current) ▼]              │
│                                                 │
│  Assign:   [Unassigned ▼]                       │
│                                                 │
│              [Cancel]  [Create]                 │
└─────────────────────────────────────────────────┘
```

**Why it's useful:** Capture quick ideas or break down work without context-switching to ADO.

**API used:** `POST /_apis/wit/workitems/$Task` (or other work item type)

**Effort to implement:** ~2 hours

---

### Feature 8: Bulk Operations

**What it does:** Apply changes to multiple items at once.

**Examples:**
- Close all items tagged "Sprint45-Complete"
- Reassign all of Sarah's items to Mike (when someone is on leave)
- Move all "New" bugs to Sprint 46
- Add a tag to all selected items

**Interface:**

```
┌─────────────────────────────────────────────────────────┐
│  ☑ Select All (Filtered: 23 items)                      │
│                                                         │
│  ☑ #123 - Fix login button         Sarah    Active      │
│  ☑ #124 - Update header style      Mike     Active      │
│  ☐ #125 - Refactor API client      Alex     New         │
│  ☑ #126 - Add loading spinner      Sarah    Active      │
│                                                         │
│  3 selected   [Set Status ▼] [Assign To ▼] [Add Tag ▼]  │
└─────────────────────────────────────────────────────────┘
```

**API used:** Multiple `PATCH` calls (batched for efficiency)

**Effort to implement:** ~2-3 hours

---

### Feature 9: Live Notifications

**What it does:** Show when data has changed since you loaded the dashboard.

**Without this:** You might be looking at stale data and not know it.

**With this:**

```
┌─────────────────────────────────────────────────────────┐
│  Team Dashboard                    🔔 3 items changed   │
│                                    [Refresh Now]        │
└─────────────────────────────────────────────────────────┘
```

Or auto-refresh with visual indicator:

```
┌─────────────────────────────────────────────────────────┐
│  #456 - Task B                                          │
│                                    ● Updated just now   │
│  Status changed: Active → Resolved (by Mike)            │
└─────────────────────────────────────────────────────────┘
```

**Implementation options:**
1. **Polling:** Check for changes every 30-60 seconds
2. **Manual refresh:** User clicks refresh button
3. **Service Hooks:** ADO sends webhook when items change (requires backend)

**Effort to implement:**
- Polling: ~1 hour
- Webhooks: ~3-4 hours (needs backend)

---

### Feature 10: Contextual Actions Throughout Dashboard

**What it does:** Add action buttons wherever items are displayed.

**On the Overview tab (Key Tickets section):**

```
┌─────────────────────────────────────────────────┐
│  🕐 Oldest Open Ticket                          │
├─────────────────────────────────────────────────┤
│  #12001 - Legacy API migration                  │
│  142 days old • Assigned to: Sarah              │
│                                                 │
│  [View Details] [Change Status ▼] [Reassign ▼]  │
└─────────────────────────────────────────────────┘
```

**On the Team view (per person):**

```
┌─────────────────────────────────────────────────┐
│  Sarah Chen                              12     │
├─────────────────────────────────────────────────┤
│  ████████████░░░░  8 Active, 2 New, 2 Blocked   │
│                                                 │
│  [View Items] [Reassign All To...] [Email]      │
└─────────────────────────────────────────────────┘
```

**On stale items in Insights:**

```
┌─────────────────────────────────────────────────┐
│  ⚠️ Stale Items (5)                             │
├─────────────────────────────────────────────────┤
│  #123 - Old feature    32 days   [Ping Owner]   │
│  #124 - Stuck task     28 days   [Ping Owner]   │
│  #125 - Needs review   21 days   [Ping Owner]   │
└─────────────────────────────────────────────────┘
```

"Ping Owner" could add a comment mentioning them or send an email.

---

### Summary: Interactive Features by Priority

| Priority | Feature | Effort | Value |
|----------|---------|--------|-------|
| **P1** | Quick Status Updates | 1 hr | High - most common action |
| **P1** | Reassign Work Items | 1 hr | High - daily standup use |
| **P1** | Drag-and-Drop Board | 2 hrs | High - visual and intuitive |
| **P2** | Add Comments | 1-2 hrs | Medium - quick updates |
| **P2** | Sprint Move | 2 hrs | Medium - planning sessions |
| **P2** | Inline Field Editing | 2-3 hrs | Medium - reduces context switching |
| **P3** | Quick Create | 2 hrs | Medium - capture ideas |
| **P3** | Bulk Operations | 2-3 hrs | Medium - power user feature |
| **P3** | Live Notifications | 1-4 hrs | Low-Medium - nice to have |

**Total for all interactive features:** ~15-20 hours

---

### Required API Permissions for Write Operations

To enable editing, we need additional OAuth scopes:

| Current Scope | What It Allows |
|---------------|----------------|
| `vso.work` | Read work items only |

| New Scope Needed | What It Allows |
|------------------|----------------|
| `vso.work_write` | Create and update work items |

**Security note:** Users can only modify items they have permission to edit in ADO. The API respects existing permissions—if someone can't edit an item in ADO, they can't edit it through the dashboard either.

---

### UI/UX Principles for Editing

1. **Non-destructive by default:** Show confirmation for destructive actions (delete, close)

2. **Immediate feedback:** Show "Saving..." → "Saved ✓" or "Error ✗"

3. **Optimistic updates:** Update the UI immediately, revert if API fails

4. **Undo support:** "Item closed. [Undo]" for 5 seconds after action

5. **Keyboard shortcuts:**
   - `E` to edit selected item
   - `S` to save
   - `Esc` to cancel
   - `1-4` to set status (when item is selected)

6. **Visual indicators:**
   - Editable fields have subtle hover effect
   - Currently editing field is highlighted
   - Changed items pulse briefly after save

---

## Cost Summary

| Approach | Monthly Cost | Notes |
|----------|-------------|-------|
| Option A (browser only) | **$0** | Static hosting (GitHub Pages, Netlify, or local) |
| Option B (with helper server) | $5-20 | Small cloud server or Azure Function |
| Option C (with database) | $50-100+ | Server + database hosting |

For localhost development, all options are free.

---

## Recommendation

**Start with Option A** (Direct Browser Connection):

1. It's the simplest to implement
2. Works on localhost immediately
3. No infrastructure to manage
4. Can always add a backend later if needed

The main implementation work is ~2-4 hours to get a working prototype. We can then iterate based on what works well and what needs improvement.

---

## Recommendation

**Start with Phase 1** (Read-Only Live Data), then **immediately add Phase 2** (Core Interactive Features).

Why? The interactive features are what make this *useful* rather than just *convenient*. A read-only live view is marginally better than CSV upload. But being able to drag cards on a board and update status during standup? That's a game-changer.

**Suggested rollout:**

| Week | What's Done | User Value |
|------|-------------|------------|
| Day 1 | Phase 1 complete | Live data, no more CSV exports |
| Day 2-3 | Phase 2 complete | Can update status, reassign, comment |
| Day 4+ | Phase 3 as needed | Full editing capability |

---

## Next Steps

1. **You: Register Azure AD app** (10 minutes)
   - Follow the localhost setup steps above
   - Share the Client ID and Tenant ID with me

2. **I'll implement: Phase 1** (3-4 hours)
   - OAuth authentication
   - API client
   - Settings panel
   - Live data display

3. **Test together on localhost**
   - Make sure auth flow works
   - Verify data loads correctly

4. **I'll implement: Phase 2** (5-6 hours)
   - Status updates
   - Reassignment
   - Drag-and-drop board
   - Comments

5. **You: Test and provide feedback**
   - What works well?
   - What's confusing?
   - What's missing?

6. **Iterate based on feedback**

---

*Document Version: 3.0*
*Last Updated: 2026-01-24*
