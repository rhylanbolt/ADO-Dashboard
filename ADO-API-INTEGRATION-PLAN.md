# ADO Dashboard API Integration Plan

## Executive Summary

This document outlines approaches for transforming the current CSV-based dashboard into a dynamic, real-time dashboard powered by the Azure DevOps REST API. We analyze three architectural approaches, detail security considerations, and provide implementation guidance.

---

## Current State Analysis

### How the Dashboard Works Today

The current `index.html` is a **single-page static application** that:

1. **Data Ingestion**: Users manually export CSV files from Azure DevOps queries and upload them via file input
2. **Client-Side Processing**: JavaScript parses CSV data and computes all metrics locally
3. **Visualization**: Charts, stats, and tables are rendered based on parsed data
4. **No Persistence**: Data exists only for the session; refreshing loses everything

### Data Fields Currently Used

| Field | Purpose |
|-------|---------|
| `ID` | Work item identifier |
| `Work Item Type` | Epic, Feature, User Story, Task, Bug |
| `Title` | Work item title |
| `State` | New, Active, In Progress, Closed, Done, etc. |
| `Assigned To` | Owner (includes email in brackets) |
| `Area Path` | Team/area hierarchy |
| `Iteration Path` | Sprint/iteration assignment |
| `Created Date` | When item was created |
| `Changed Date` | Last modification date |
| `Closed Date` | When item was completed |
| `Tags` | Comma-separated labels |
| `Comment Count` | Discussion activity |
| `Affected Customers` | Customer impact tracking |
| `Story Points` | Effort estimation |
| `Priority` | Item priority |
| `Parent` | Parent work item ID |

---

## Architectural Approaches

### Approach 1: Client-Side Direct API Access (SPA)

```
┌──────────────────────────────────────────────────────────┐
│                      Browser                              │
│  ┌─────────────────────────────────────────────────────┐ │
│  │               Dashboard (JavaScript)                 │ │
│  │  ┌───────────┐  ┌────────────┐  ┌───────────────┐  │ │
│  │  │  Auth     │  │  API       │  │  Rendering    │  │ │
│  │  │  Handler  │  │  Client    │  │  Engine       │  │ │
│  │  └─────┬─────┘  └─────┬──────┘  └───────────────┘  │ │
│  └────────┼──────────────┼────────────────────────────┘ │
└───────────┼──────────────┼──────────────────────────────┘
            │              │
            ▼              ▼
    ┌───────────────────────────────────────┐
    │       Azure DevOps REST API           │
    │   (dev.azure.com/{org}/_apis/...)     │
    └───────────────────────────────────────┘
```

**How it works:**
- User authenticates directly with Azure DevOps (OAuth 2.0 or PAT)
- JavaScript makes direct API calls to ADO REST endpoints
- All processing happens in the browser

**Pros:**
- Simplest architecture, no backend required
- Low operational cost (static hosting only)
- User sees only data they have access to (inherits ADO permissions)

**Cons:**
- **Critical Security Risk**: PAT tokens exposed in browser
- CORS issues require Azure DevOps app registration
- Limited to user's individual permissions
- No caching, repeated API calls on each visit
- Rate limiting impacts user experience

**Best for:** Personal dashboards, small teams, rapid prototyping

---

### Approach 2: Backend Proxy with User Auth Passthrough

```
┌──────────────────────────────────────────────────────────┐
│                       Browser                             │
│  ┌─────────────────────────────────────────────────────┐ │
│  │                Dashboard (JavaScript)                │ │
│  └─────────────────────────┬───────────────────────────┘ │
└────────────────────────────┼────────────────────────────┘
                             │ HTTPS
                             ▼
┌──────────────────────────────────────────────────────────┐
│                    Backend Server                         │
│  ┌──────────┐  ┌───────────┐  ┌──────────┐  ┌────────┐  │
│  │  Auth    │  │  Request  │  │  Cache   │  │  Rate  │  │
│  │  Proxy   │  │  Handler  │  │  Layer   │  │ Limiter│  │
│  └────┬─────┘  └─────┬─────┘  └────┬─────┘  └────────┘  │
└───────┼──────────────┼─────────────┼────────────────────┘
        │              │             │
        ▼              ▼             ▼
┌───────────────────────────────────────┐  ┌──────────────┐
│       Azure DevOps REST API           │  │    Redis/    │
│   (dev.azure.com/{org}/_apis/...)     │  │  Memcached   │
└───────────────────────────────────────┘  └──────────────┘
```

**How it works:**
- Users authenticate via Azure AD/OAuth 2.0
- Backend receives and validates user tokens
- Backend makes ADO API calls on user's behalf
- Optional caching layer for performance

**Pros:**
- Tokens never exposed to browser
- Can add caching, aggregation, rate limiting
- Audit logging and monitoring possible
- Still respects individual user permissions

**Cons:**
- Requires backend infrastructure
- More complex deployment
- Additional latency (extra hop)
- Need to handle token refresh

**Best for:** Team dashboards, medium organizations, production deployments

---

### Approach 3: Service Account with Backend (Recommended for Enterprise)

```
┌──────────────────────────────────────────────────────────┐
│                       Browser                             │
│  ┌─────────────────────────────────────────────────────┐ │
│  │                Dashboard (JavaScript)                │ │
│  └─────────────────────────┬───────────────────────────┘ │
└────────────────────────────┼────────────────────────────┘
                             │ HTTPS + JWT/Session
                             ▼
┌──────────────────────────────────────────────────────────┐
│                    Backend Server                         │
│  ┌──────────┐  ┌───────────┐  ┌──────────┐  ┌────────┐  │
│  │  AuthZ   │  │  Data     │  │  Sync    │  │ Custom │  │
│  │  Layer   │  │  Service  │  │  Worker  │  │ Metrics│  │
│  └────┬─────┘  └─────┬─────┘  └────┬─────┘  └────────┘  │
└───────┼──────────────┼─────────────┼────────────────────┘
        │              │             │
        ▼              ▼             ▼
┌───────────────┐  ┌─────────────────────┐  ┌──────────────┐
│   Azure AD    │  │  Azure DevOps API   │  │   Database   │
│   (User Auth) │  │  (Service Account)  │  │  (Postgres)  │
└───────────────┘  └─────────────────────┘  └──────────────┘
```

**How it works:**
- Users authenticate via Azure AD (SSO)
- Backend uses a dedicated service principal/PAT for ADO access
- Data is synced periodically to a local database
- Backend implements custom authorization rules
- Dashboard queries backend API (not ADO directly)

**Pros:**
- Best performance (pre-aggregated data)
- Single credential to manage for ADO
- Custom access control beyond ADO permissions
- Historical data and trending analysis
- Works offline if sync is delayed
- Can enrich data with custom metrics

**Cons:**
- Most complex architecture
- Service account sees all permitted data (authorization must be implemented)
- Sync latency (data not real-time)
- Database maintenance required

**Best for:** Large organizations, compliance requirements, advanced analytics

---

## Azure DevOps API Reference

### Relevant Endpoints

| Endpoint | Purpose | Method |
|----------|---------|--------|
| `/_apis/wit/wiql` | Execute WIQL queries | POST |
| `/_apis/wit/workitems` | Get work item details | GET |
| `/_apis/wit/workitems?ids={ids}&$expand=all` | Batch get items | GET |
| `/_apis/work/teamsettings/iterations` | Get sprints/iterations | GET |
| `/_apis/wit/reporting/workitemrevisions` | Get work item history | GET |
| `/_apis/projects` | List projects | GET |
| `/_apis/teams` | List teams | GET |

### WIQL Query Example

```sql
SELECT [System.Id], [System.Title], [System.State],
       [System.AssignedTo], [System.IterationPath],
       [System.CreatedDate], [System.ChangedDate],
       [Microsoft.VSTS.Common.ClosedDate]
FROM WorkItems
WHERE [System.TeamProject] = @project
  AND [System.AreaPath] UNDER 'ProjectName\TeamName'
  AND [System.State] <> 'Removed'
ORDER BY [System.ChangedDate] DESC
```

### API Response Mapping

| ADO API Field | Dashboard CSV Column |
|---------------|---------------------|
| `System.Id` | `ID` |
| `System.WorkItemType` | `Work Item Type` |
| `System.Title` | `Title` |
| `System.State` | `State` |
| `System.AssignedTo.displayName` | `Assigned To` |
| `System.AreaPath` | `Area Path` |
| `System.IterationPath` | `Iteration Path` |
| `System.CreatedDate` | `Created Date` |
| `System.ChangedDate` | `Changed Date` |
| `Microsoft.VSTS.Common.ClosedDate` | `Closed Date` |
| `System.Tags` | `Tags` |
| `System.CommentCount` | `Comment Count` |
| `Microsoft.VSTS.Scheduling.StoryPoints` | `Story Points` |
| `Microsoft.VSTS.Common.Priority` | `Priority` |
| `System.Parent` | `Parent` |

---

## Security Analysis

### Threat Model

```
┌─────────────────────────────────────────────────────────────────────┐
│                         THREAT LANDSCAPE                            │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────────────┐                      ┌──────────────────┐    │
│  │  EXTERNAL        │                      │  INTERNAL        │    │
│  │  THREATS         │                      │  THREATS         │    │
│  ├──────────────────┤                      ├──────────────────┤    │
│  │ • XSS attacks    │                      │ • Credential     │    │
│  │ • CSRF attacks   │                      │   theft by       │    │
│  │ • Token theft    │                      │   insider        │    │
│  │ • Man-in-middle  │                      │ • Unauthorized   │    │
│  │ • API abuse      │                      │   data access    │    │
│  │ • Injection      │                      │ • Privilege      │    │
│  └──────────────────┘                      │   escalation     │    │
│                                            └──────────────────┘    │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Risk Assessment Matrix

| Risk | Impact | Likelihood | Approach 1 | Approach 2 | Approach 3 |
|------|--------|------------|------------|------------|------------|
| **Token Exposure** | Critical | High | HIGH RISK | Low | Very Low |
| **XSS Leading to Token Theft** | Critical | Medium | HIGH RISK | Medium | Low |
| **Unauthorized Data Access** | High | Medium | Low* | Low* | Medium** |
| **API Rate Limit Exhaustion** | Medium | Medium | High | Low | Very Low |
| **Audit Trail Gaps** | Medium | High | HIGH RISK | Low | Very Low |
| **Session Hijacking** | High | Low | Medium | Low | Low |
| **CORS Bypass** | Medium | Low | Medium | Very Low | Very Low |

\* Inherits ADO permissions
\** Requires custom authorization implementation

### Security Risks by Approach

#### Approach 1 (Client-Side Direct) - Highest Risk

**CRITICAL RISKS:**

1. **Personal Access Token (PAT) Exposure**
   - PATs entered in browser are vulnerable to XSS attacks
   - Browser extensions can intercept tokens
   - Tokens may be logged in browser history/developer tools
   - No way to audit token usage

   *Mitigation:* Use OAuth 2.0 PKCE flow instead of PAT

2. **Cross-Site Scripting (XSS)**
   - Work item titles/descriptions may contain malicious content
   - Rendering untrusted HTML could execute attacker code
   - Stolen tokens grant full API access

   *Mitigation:* Strict Content Security Policy, sanitize all API data

3. **No Server-Side Validation**
   - All data processing in client can be manipulated
   - No audit logging of user actions
   - Rate limits apply per-user, affecting UX

   *Mitigation:* Accept these limitations or move to backend approach

**Implementation Security Checklist:**
```
□ Implement OAuth 2.0 PKCE flow (never store PATs in browser)
□ Register Azure AD application with minimal scopes
□ Set strict Content-Security-Policy headers
□ Sanitize all data before rendering (DOMPurify)
□ Use HTTPS only (HSTS headers)
□ Implement token auto-expiry and refresh
□ Never log tokens client-side
□ Add Subresource Integrity (SRI) for external scripts
```

#### Approach 2 (Backend Proxy) - Moderate Risk

**RISKS:**

1. **Token Storage on Backend**
   - User tokens must be stored temporarily for API calls
   - Server compromise exposes all active sessions

   *Mitigation:* Store tokens encrypted, use short-lived sessions

2. **Session Management**
   - Session hijacking could grant unauthorized access
   - Session fixation vulnerabilities

   *Mitigation:* Secure session management (HttpOnly, Secure, SameSite cookies)

3. **Backend Vulnerabilities**
   - SQL injection, command injection, SSRF
   - Server misconfigurations

   *Mitigation:* Input validation, parameterized queries, security headers

**Implementation Security Checklist:**
```
□ Use Azure AD OAuth 2.0 for user authentication
□ Store tokens encrypted at rest (AES-256)
□ Implement proper session management
   □ HttpOnly cookies
   □ Secure flag
   □ SameSite=Strict
   □ Short expiration (15-30 min)
□ Add CSRF protection (tokens)
□ Validate and sanitize all inputs
□ Implement rate limiting per user
□ Enable comprehensive audit logging
□ Regular dependency vulnerability scanning
□ TLS 1.3 for all connections
```

#### Approach 3 (Service Account) - Lowest Technical Risk, Requires Careful Design

**RISKS:**

1. **Service Account Over-Permission**
   - Service account has broad access to ADO data
   - Single credential compromise affects everyone

   *Mitigation:* Principle of least privilege, credential rotation

2. **Authorization Bypass**
   - Custom authorization logic may have flaws
   - Users may see data they shouldn't

   *Mitigation:* Comprehensive authorization testing, defense in depth

3. **Data Synchronization Issues**
   - Stale data could show incorrect permissions
   - Deleted items may persist

   *Mitigation:* Regular full syncs, soft-delete handling

**Implementation Security Checklist:**
```
□ Service principal with minimal required permissions
□ Store credentials in Azure Key Vault (never in code)
□ Implement credential rotation (90-day maximum)
□ Custom authorization layer
   □ Map Azure AD groups to ADO area paths
   □ Verify permissions on every request
   □ Default deny policy
□ Data classification and handling
   □ Identify sensitive fields
   □ Apply field-level security
□ Comprehensive audit logging
   □ Log all data access
   □ Log authorization decisions
   □ SIEM integration
□ Database encryption at rest
□ Network isolation (VNet, Private Endpoints)
□ Regular penetration testing
```

### Authentication Options Comparison

| Method | Security Level | User Experience | Complexity |
|--------|----------------|-----------------|------------|
| **Personal Access Token (PAT)** | LOW - tokens are long-lived, easily leaked | Poor - user must create/manage PAT | Low |
| **OAuth 2.0 Authorization Code** | HIGH - short-lived tokens, refresh flow | Good - standard SSO experience | Medium |
| **OAuth 2.0 + PKCE** | HIGHEST - no client secret needed | Good - works in SPA | Medium |
| **Managed Identity** | HIGHEST - no credentials to manage | N/A (backend only) | Low (Azure hosted) |

### Recommended Authentication Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│                    OAuth 2.0 + PKCE Flow                            │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────┐         ┌──────────┐         ┌──────────────────┐   │
│  │  Browser │         │  Azure   │         │  Azure DevOps    │   │
│  │          │         │  AD      │         │  API             │   │
│  └────┬─────┘         └────┬─────┘         └────────┬─────────┘   │
│       │                    │                        │              │
│       │ 1. Generate code_verifier + code_challenge  │              │
│       │────────────────────►                        │              │
│       │                    │                        │              │
│       │ 2. Redirect to /authorize                   │              │
│       │       (with code_challenge)                 │              │
│       │────────────────────►                        │              │
│       │                    │                        │              │
│       │ 3. User authenticates, consents             │              │
│       │◄────────────────────                        │              │
│       │                    │                        │              │
│       │ 4. Redirect back with authorization_code    │              │
│       │◄────────────────────                        │              │
│       │                    │                        │              │
│       │ 5. Exchange code for tokens                 │              │
│       │      (with code_verifier)                   │              │
│       │────────────────────►                        │              │
│       │                    │                        │              │
│       │ 6. Return access_token + refresh_token      │              │
│       │◄────────────────────                        │              │
│       │                    │                        │              │
│       │ 7. Call API with Bearer token               │              │
│       │─────────────────────────────────────────────►              │
│       │                    │                        │              │
│       │ 8. Return work items                        │              │
│       │◄─────────────────────────────────────────────              │
│       │                    │                        │              │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Implementation Roadmap

### Phase 1: Client-Side OAuth Integration (MVP)

**Goal:** Replace CSV upload with direct API access via OAuth

**Components:**

1. **Azure AD App Registration**
   - Register application in Azure Portal
   - Configure redirect URIs
   - Request `vso.work` scope (read work items)
   - Enable PKCE

2. **Authentication Module**
   ```javascript
   // Example structure
   class ADOAuthClient {
     constructor(clientId, organization, project) { }
     async login() { } // Initiate OAuth flow
     async getAccessToken() { } // Get/refresh token
     async logout() { } // Clear session
   }
   ```

3. **API Client Module**
   ```javascript
   class ADOApiClient {
     constructor(authClient) { }
     async getWorkItems(wiql) { } // Execute WIQL query
     async getIterations() { } // Get sprint data
     async getTeams() { } // Get team info
   }
   ```

4. **UI Changes**
   - Replace file upload with "Connect to Azure DevOps" button
   - Add organization/project configuration
   - Show connection status
   - Add refresh button

**Estimated Effort:** 2-3 weeks for experienced developer

---

### Phase 2: Backend Proxy Service

**Goal:** Add caching, security, and reliability

**Components:**

1. **API Gateway (Node.js/Express or Python/FastAPI)**
   ```
   /api/auth/login      - Initiate OAuth
   /api/auth/callback   - OAuth callback
   /api/auth/logout     - End session
   /api/workitems       - Get work items
   /api/iterations      - Get sprints
   /api/refresh         - Force data refresh
   ```

2. **Caching Layer (Redis)**
   - Cache work item data (5-15 min TTL)
   - Cache user sessions
   - Cache iteration/team data (longer TTL)

3. **Security Middleware**
   - CORS configuration
   - Rate limiting
   - Request validation
   - Audit logging

**Estimated Effort:** 3-4 weeks

---

### Phase 3: Advanced Features

**Goal:** Historical analysis, custom metrics, notifications

**Components:**

1. **Database (PostgreSQL)**
   - Work item snapshots for trending
   - Custom metrics storage
   - User preferences

2. **Background Sync Worker**
   - Periodic work item sync
   - Change detection
   - Historical snapshots

3. **Advanced Dashboard Features**
   - Trend charts (velocity over time)
   - Predictive analytics (completion forecasting)
   - Custom alerts/notifications
   - Export to PDF/Excel

**Estimated Effort:** 4-6 weeks

---

## Technology Recommendations

### Frontend
| Concern | Recommendation | Rationale |
|---------|----------------|-----------|
| Framework | Keep vanilla JS or migrate to React | Current codebase is vanilla; React adds structure for complexity |
| Auth Library | MSAL.js 2.x | Microsoft's official library for Azure AD auth |
| HTTP Client | Fetch API or Axios | Built-in or well-supported |
| Sanitization | DOMPurify | Prevent XSS from work item content |
| State Management | React Context or Zustand | Lightweight, sufficient for this scope |

### Backend (if needed)
| Concern | Recommendation | Rationale |
|---------|----------------|-----------|
| Runtime | Node.js 20+ or Python 3.11+ | Both have excellent Azure SDK support |
| Framework | Express.js or FastAPI | Lightweight, well-documented |
| Cache | Redis | Industry standard, Azure Cache available |
| Database | PostgreSQL | Robust, JSON support, Azure available |
| Hosting | Azure App Service or Azure Functions | Native Azure integration |

### Security Tools
| Concern | Tool |
|---------|------|
| Dependency Scanning | Dependabot, Snyk |
| Static Analysis | ESLint security plugin, Bandit (Python) |
| Secret Detection | git-secrets, truffleHog |
| Runtime Protection | Helmet.js (Node), Azure WAF |

---

## Configuration Requirements

### Azure AD App Registration

```json
{
  "displayName": "ADO Team Dashboard",
  "signInAudience": "AzureADMyOrg",
  "spa": {
    "redirectUris": [
      "https://yourdomain.com/auth/callback",
      "http://localhost:3000/auth/callback"
    ]
  },
  "requiredResourceAccess": [
    {
      "resourceAppId": "499b84ac-1321-427f-aa17-267ca6975798",
      "resourceAccess": [
        {
          "id": "ee69721e-6c3a-468f-a9ec-302d16a4c599",
          "type": "Scope"
        }
      ]
    }
  ]
}
```

Note: `499b84ac-1321-427f-aa17-267ca6975798` is Azure DevOps resource ID

### Required Scopes

| Scope | Purpose | Risk Level |
|-------|---------|------------|
| `vso.work` | Read work items | Low |
| `vso.work_write` | Update work items (if needed) | Medium |
| `vso.project` | Read project info | Low |

---

## Cost Considerations

### Approach 1 (Client-Side Only)
- **Hosting:** ~$0-5/month (static hosting, GitHub Pages, Netlify)
- **API Calls:** Free tier usually sufficient
- **Total:** Minimal

### Approach 2 (With Backend)
- **Hosting:** $20-100/month (Azure App Service, small instance)
- **Cache:** $15-50/month (Azure Cache for Redis)
- **Total:** $35-150/month

### Approach 3 (Full Enterprise)
- **Hosting:** $100-300/month (multiple instances, load balancing)
- **Database:** $50-200/month (Azure PostgreSQL)
- **Cache:** $50-100/month
- **Monitoring:** $20-50/month
- **Total:** $220-650/month

---

## Recommendation Summary

| Scenario | Recommended Approach |
|----------|---------------------|
| Personal use, single developer | Approach 1 with OAuth PKCE |
| Small team (5-20 people) | Approach 1 or 2 depending on security requirements |
| Medium organization | Approach 2 with proper security controls |
| Enterprise with compliance needs | Approach 3 with full audit logging |
| Organization with existing Azure investment | Approach 3, leverage Azure PaaS services |

### Minimum Viable Implementation

For a quick win, implement **Approach 1** with these security measures:

1. Azure AD app registration with OAuth 2.0 + PKCE
2. MSAL.js for authentication
3. Content Security Policy headers
4. DOMPurify for all rendered content
5. HTTPS-only hosting

This provides:
- No PAT exposure
- Proper authentication flow
- Real-time data access
- Minimal infrastructure

---

## Next Steps

1. **Decide on approach** based on security requirements and resources
2. **Register Azure AD application** (required for all approaches)
3. **Prototype OAuth flow** with MSAL.js
4. **Refactor data layer** to use API client instead of CSV parser
5. **Add security controls** appropriate to chosen approach
6. **Test thoroughly** including security testing
7. **Deploy** with proper monitoring

---

## Appendix: Sample Code Snippets

### OAuth Configuration (MSAL.js)

```javascript
const msalConfig = {
  auth: {
    clientId: "YOUR_CLIENT_ID",
    authority: "https://login.microsoftonline.com/YOUR_TENANT_ID",
    redirectUri: "https://yourdomain.com/auth/callback"
  },
  cache: {
    cacheLocation: "sessionStorage", // More secure than localStorage
    storeAuthStateInCookie: false
  }
};

const loginRequest = {
  scopes: ["499b84ac-1321-427f-aa17-267ca6975798/.default"]
};
```

### WIQL Query for Dashboard Data

```javascript
async function fetchWorkItems(accessToken, organization, project) {
  const wiql = {
    query: `
      SELECT [System.Id]
      FROM WorkItems
      WHERE [System.TeamProject] = '${project}'
        AND [System.State] <> 'Removed'
      ORDER BY [System.ChangedDate] DESC
    `
  };

  const response = await fetch(
    `https://dev.azure.com/${organization}/${project}/_apis/wit/wiql?api-version=7.0`,
    {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${accessToken}`,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify(wiql)
    }
  );

  const data = await response.json();
  const ids = data.workItems.map(wi => wi.id);

  // Batch fetch details (max 200 per request)
  // ...
}
```

### Content Security Policy Header

```
Content-Security-Policy:
  default-src 'self';
  script-src 'self' https://alcdn.msauth.net;
  style-src 'self' 'unsafe-inline' https://fonts.googleapis.com;
  font-src 'self' https://fonts.gstatic.com;
  connect-src 'self' https://dev.azure.com https://login.microsoftonline.com;
  img-src 'self' data: https:;
  frame-src https://login.microsoftonline.com;
```

---

*Document Version: 1.0*
*Last Updated: 2026-01-23*
