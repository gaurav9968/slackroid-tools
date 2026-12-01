<div align="center">

<img src="screenshots/banner.jpg" alt="Slackroid Tools: an SEO toolkit in your browser" width="100%">

# Slackroid Tools

**A Chrome extension for website audits, keyword research and everyday web tasks**

[![Platform](https://img.shields.io/badge/platform-Chrome-4285F4?logo=googlechrome&logoColor=white)](#tech-stack)
[![Manifest](https://img.shields.io/badge/manifest-V3-34A853)](#tech-stack)
[![Frontend](https://img.shields.io/badge/frontend-vanilla%20JavaScript-F7DF1E?logo=javascript&logoColor=black)](#tech-stack)
[![Backend](https://img.shields.io/badge/API-PHP%208%20%2B%20MySQL-777BB4?logo=php&logoColor=white)](#tech-stack)
[![Status](https://img.shields.io/badge/v3.0-pre--release-F59E0B)](#project-status)
[![License](https://img.shields.io/badge/license-proprietary-lightgrey)](LICENSE)

[Slackroid](https://slackroid.com) · [Extension guide](https://slackroid.com/blog/free-seo-chrome-extension-domain-authority) · [Architecture](ARCHITECTURE.md)

</div>

> **About this repository:** Slackroid Tools is a commercial product and its source code is proprietary.
> This is a portfolio showcase with a product overview, architecture notes and screenshots.
> **It contains no source code or extension download and is not open source.**

---

## The problem

Checking a website's SEO often means switching between a site crawler, a keyword tool, Google Search Console and page inspection tools. Many of these need a paid plan, which can be too much for a small business or freelancer.

## The solution

Slackroid Tools brings these tasks into one Chrome extension. Site crawling and page checks run in the user's browser. A small server handles sign-in, the monthly website limit and optional top-up payments.

## Project status

This showcase covers version 3.0, which is in pre-release. Features may change before launch. The linked extension guide may describe an earlier version.

## Features

| Area | Features |
|---|---|
| Website audit | Crawls up to 600 pages, gives a site health score and exports pages and issues as CSV |
| Page checks | Checks titles, descriptions, content, headings, links, images and structured data |
| Keywords | Finds ideas from 7 autocomplete sources, with a demand score, filters and CSV export |
| Rankings | Checks a site's position in search results, where the search engine allows it |
| Authority | Gives a 0-100 estimate from global rank, domain age and web archive history |
| Google indexing | Checks pages and requests indexing through the user's own Search Console account |
| Everyday tools | Makes QR codes, WhatsApp links and UPI QR codes, and counts words |
| Profile sync (beta) | Uses one saved profile to fill in supported job, freelance and portfolio sites |

The seven keyword sources are Google, Bing, Yandex, Yahoo, Brave, DuckDuckGo and YouTube.

**About the results:** the demand score shows how strongly autocomplete suggests a keyword, not its exact search volume. The authority score is an estimate made by Slackroid Tools, not Moz Domain Authority. Google's daily limits apply, and an indexing request does not guarantee that Google will index a page.

## Screenshots

### Whole-website audit

<img src="screenshots/website-audit.jpg" alt="Website audit with a health score and a list of issues" width="860">

### Page checks and keywords

<table>
<tr>
<td><img src="screenshots/page-checks.jpg" alt="SEO checks for a web page" width="420"></td>
<td><img src="screenshots/keywords.jpg" alt="Keyword ideas with demand scores" width="420"></td>
</tr>
</table>

### Everyday tools and profile sync

<table>
<tr>
<td><img src="screenshots/tools.jpg" alt="QR code maker in the extension" width="420"></td>
<td><img src="screenshots/profile-sync.jpg" alt="Profile sync beta in the extension" width="420"></td>
</tr>
</table>

These are promotional images from November 2026. Website results are from that time and may have changed. Google indexing is not shown because its reports contain private Search Console data.

## Architecture

```mermaid
flowchart LR
  U[User] --> UI[Popup and<br/>full-page tools]
  UI --> W[Background<br/>service worker]
  UI --> C[Site crawler]
  C --> S[Website being audited]
  W --> P[Search suggestions and<br/>public domain data]
  W --> API[Slackroid API<br/>PHP 8]
  API --> DB[(MySQL)]
  API <--> RZ[Razorpay]
  UI --> L[(Browser storage)]
  W --> L
```

Read more in **[ARCHITECTURE.md](ARCHITECTURE.md)**.

## Engineering highlights

- **The crawler runs in the browser.** It finds pages through `robots.txt`, sitemaps and internal links, so Slackroid does not need its own crawling servers.
- **Compressed sitemaps work too.** The crawler can read `.gz` sitemaps using the browser's built-in decompression.
- **Checks cover the whole site.** Comparing pages helps find problems such as duplicate titles, duplicate content and pages with no internal links.
- **The authority score uses public data.** It combines Tranco rank, domain age and web archive history. Saved results avoid repeated requests.
- **Repeat checks are not counted twice.** Each website counts once per account each month.
- **Payments are checked on the server.** Razorpay signatures are verified for checkout results and webhooks.
- **Access tokens are stored as hashes.** The server database does not store the original Slackroid access token.

## Tech stack

| Layer | Technologies |
|---|---|
| Extension | Chrome Manifest V3, service worker, content scripts |
| Interface | HTML, CSS, vanilla JavaScript |
| Backend | PHP 8, MySQL |
| Sign-in | Google |
| Payments | Razorpay |
| Domain data | Tranco, RDAP, Wayback Machine |

## About

Built by **Gaurav Bansal**, founder of [Slackroid](https://slackroid.com), Delhi, India.

[Portfolio](https://gauravbansal.slackroid.com/) · [GitHub](https://github.com/gaurav9968)

Related projects: [Updeshad](https://github.com/gaurav9968/updeshad) · [Slackroid Web](https://github.com/gaurav9968/slackroid-web) · [NumStock](https://github.com/gaurav9968/numstock) · [SlackPass](https://github.com/gaurav9968/slackpass) · [Slackroid Marketplace](https://github.com/gaurav9968/slackroid-marketplace) · [Slackway](https://github.com/gaurav9968/slackway)

## License

© 2026 Gaurav Bansal / Slackroid. **All rights reserved.** Published for portfolio and evaluation purposes only. See [LICENSE](LICENSE).

Slackroid Tools is an independent product. It is not affiliated with or endorsed by Google, Moz or the other services named here. Third-party names and logos belong to their owners.
