# Architecture

A high-level overview of Slackroid Tools 3.0, which is in pre-release. Source code, security settings and infrastructure details are private.

## Components

| Component | Role |
|---|---|
| Popup | Shows page checks, keywords, everyday tools and account details |
| Full-page tools | Provide more space for website audits, Google indexing and profile editing |
| Service worker | Handles sign-in, background requests and saved results |
| Content scripts | Work with supported pages for features such as search badges and profile sync |
| Slackroid API | Handles accounts, monthly limits and optional top-ups |

## How a website audit works

```mermaid
sequenceDiagram
  participant U as User
  participant E as Extension
  participant A as Slackroid API
  participant S as Website
  U->>E: Starts an audit
  E->>A: Sends the domain for the monthly limit
  A-->>E: Returns the account's limit and usage
  E->>S: Reads robots.txt and sitemaps
  E->>S: Opens pages and follows internal links
  S-->>E: Returns the pages
  E->>E: Checks each page and compares pages
  E-->>U: Shows the score, issues and CSV options
```

This diagram shows an audit within the monthly limit. The page contents are checked in the browser.

## How the authority score works

```mermaid
flowchart LR
  D[Domain] --> T[Tranco<br/>global rank]
  D --> R[RDAP<br/>domain age]
  D --> W[Wayback Machine<br/>archive history]
  T --> S[Score from 0 to 100]
  R --> S
  W --> S
```

A domain without a Tranco rank can still get a score from the other data. This is an estimate and does not measure a site's full backlink profile.

## Design decisions

**Browser first.** Crawling and page checks happen on the user's device. This avoids running separate crawling servers.

**A small server role.** Accounts, limits and payments use the server because they need shared records.

**One count per website.** The server records a domain once per account each month. Checking it again that month does not use more of the limit.

**Optional access to all websites.** The extension has built-in access to the services it uses and to sites supported by profile sync. Access to all other websites is a separate, optional Chrome permission.

## Data and privacy

- The Slackroid server stores the Google account details needed for sign-in, the domains counted towards the monthly limit, and limit requests and top-up payment records when used.
- Keyword searches go from the browser to the search services. Authority checks send the domain to public data services.
- Google indexing works with the Search Console account signed in to Chrome.
- The profile sync profile is saved in the browser. Its details are added to the supported sites the user chooses to update. Users should check them before saving. Automatic saving is optional.
- The server stores Slackroid access tokens as hashes.

---

© 2026 Gaurav Bansal / Slackroid. All rights reserved. See [LICENSE](LICENSE).
