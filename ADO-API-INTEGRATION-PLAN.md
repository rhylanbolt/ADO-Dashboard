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

### Phase 1: Basic OAuth + Live Data

**What we'll build:**
- Replace "Upload CSV" with "Connect to Azure DevOps" button
- Add Microsoft sign-in flow
- Fetch work items directly from ADO API
- Display them using existing charts/tables

**Effort estimate:** 2-4 hours

**Breakdown:**
| Task | Time |
|------|------|
| Add MSAL.js library for authentication | 15 min |
| Create auth configuration | 30 min |
| Build login/logout UI | 30 min |
| Create API client to fetch work items | 1 hour |
| Convert CSV field names to API field names | 30 min |
| Testing and debugging | 1 hour |

---

### Phase 2: Configuration & Polish

**What we'll build:**
- Settings panel to enter organization/project
- Remember user's preferences (localStorage)
- Loading states and error handling
- Refresh button for manual updates
- Better logout experience

**Effort estimate:** 1-2 hours

---

### Phase 3: Optional Enhancements

**What we could add:**
- Auto-refresh on a timer (every 5 minutes)
- Multiple project support
- Caching to reduce API calls
- Offline indicator
- Export current data to CSV (reverse of what we have now!)

**Effort estimate:** 2-4 hours (depending on features chosen)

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

## Next Steps

1. **Register Azure AD app** (10 minutes) — Need your Azure Portal access
2. **Implement OAuth flow** — I'll add the authentication code
3. **Build API client** — I'll create functions to fetch ADO data
4. **Test on localhost** — Verify everything works
5. **Iterate** — Add polish and handle edge cases

---

*Document Version: 2.0*
*Last Updated: 2026-01-23*
