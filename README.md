# Awesome-Web-Archiving-Resilience

# Top Web Archiving & Resilience Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Web Preservation, Compliance Archiving & High-Fidelity Replay*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Web Archiving & Resilience**. These tools preserve web content for legal compliance, historical record, citation integrity, and disaster recovery—capturing websites as they appeared, maintaining immutable audit trails, and enabling replay even when the original site is gone or changed.

**Examples** include Cloudflare Internet Archive integration, Wayback Machine, Perma.cc, Pagefreezer, MirrorWeb, Archive-It, Hanzo, Smarsh, Global Relay, Webrecorder, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a genuinely strong open-source ecosystem, led by the **Webrecorder** project (Browsertrix Crawler, ArchiveWeb.page, ReplayWeb.page) and **ArchiveBox**. These tools can capture complex, interactive sites with high fidelity, store data in durable WARC/WACZ formats, and operate fully self-hosted. The trade-off versus SaaS is that compliance-grade features (FedRAMP, legal hold, chain-of-custody workflows) are typically absent from open-source tools.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare Internet Archive Integration (Always Online)](https://developers.cloudflare.com/cache/how-to/always-online/)**  
  When an origin server is unreachable, Cloudflare serves a stale cached copy or falls back to the Internet Archive's Wayback Machine for static content. Crawl intervals range from every 30 days (Free) to every 5 days (Business/Enterprise). Does not activate on origin 5XX errors, cannot serve dynamic content, and relies on archive availability .

- **[Wayback Machine](https://archive.org/)**  
  The Internet Archive's public web archive, operational since 1996 with over 865 billion pages archived. Provides a free public API (SavePageNow, Availability, CDX) for programmatic capture and retrieval. Not designed for compliance-grade retention or legal defensibility .

- **[Perma.cc](https://perma.cc/)**  
  Permalink service developed by Harvard Law School Library for citation integrity. Captures both a WARC file and a PNG screenshot, provides short persistent URLs, and is free for academic libraries and courts. Trial accounts limited to 10 links; paid subscriptions for others. Built for text-based citation, not full-site compliance archiving .

- **[Pagefreezer](https://www.pagefreezer.com/)**  
  FedRAMP Authorized website and social media archiving SaaS. A U.S. federal agency case study reported reducing archive verification from 5–10 days to under 10 minutes and saving 800+ hours annually. Provides public-facing portals for FOIA self-service, reducing open records requests by 30% .

- **[MirrorWeb](https://www.mirrorweb.com/)**  
  Compliance archiving platform covering websites, social media, email, and mobile messaging. Captures dynamic web content in WARC format meeting NARA and ISO standards, with timestamped immutable audit trails. Targets government agencies and regulated financial firms for FOIA and open records compliance .

- **[Archive-It](https://archive-it.org/)**  
  Internet Archive's subscription service for organizations building curated web archive collections. Offers 10 capture frequencies, metadata cataloging, full-text search, and hosting. Used by 300+ partner organizations including university libraries and state archives. Collections remain accessible even if subscription lapses .

- **[Hanzo](https://hanzo.co/)**  
  Enterprise website preservation (Chronicle) and discovery (Illuminate) platform for SEC/FINRA, FTC, and FDA compliance. Captures dynamic elements like filters, pop-ups, and financial calculators in native format. SOC 2 Type 2 certified; customers include Deloitte, IBM, and Uber .

- **[Smarsh](https://www.smarsh.com/)**  
  Digital communications governance platform capturing 100+ channels including mobile, voice, email, AI, video, and chat. 2026 Gartner Magic Quadrant Leader for digital communications governance. Trusted by 18 of 20 largest financial institutions globally. AI-powered surveillance for insider trading and market manipulation detection .

- **[Global Relay](https://www.globalrelay.com/)**  
  Compliance archiving platform with unified capture across every communications channel. Provides AI-driven surveillance for sentiment and behavior analysis, cross-channel search, and audit-ready governance with full chain of custody. Operates its own private data centers; ISO 27001 and SOC 2 certified .

- **[Webrecorder (Browsertrix Hosted)](https://webrecorder.net/browsertrix/)**  
  Commercial hosted version of the Webrecorder toolchain. Browser-based crawling that captures content behind logins and paywalls, with collaborative curation, quality assurance review, and scheduled crawls. Free 7-day trial; paid tiers based on crawl minutes and storage .

## Open-Source GitHub Projects

- **[Browsertrix Crawler](https://github.com/webrecorder/browsertrix-crawler)**  
  Browser-based high-fidelity crawling system using Puppeteer with Brave Browser. Captures dynamic JavaScript content, supports browser profiles for authenticated crawls, custom behaviors (autoscroll, video autoplay), and outputs WARC/WACZ. Runs in a single Docker container. The core engine behind Webrecorder's hosted service .

- **[ArchiveWeb.page](https://github.com/webrecorder/archivewebpage)**  
  Free browser extension (Chromium-based) and standalone desktop app for manual, user-driven archiving. Records network traffic in the browser, exports to WARC or WACZ, and stores all data locally. Ideal for capturing interactive dashboards, maps, and social media feeds that automated crawlers miss. Integrates with Browsertrix for uploading captures .

- **[ReplayWeb.page](https://github.com/webrecorder/replayweb.page)**  
  Browser-based viewer for WARC and WACZ archives with full-text search and Flash support. Can run entirely offline once loaded and can be embedded as a web component in any page. Used for replaying captures from Browsertrix and ArchiveWeb.page .

- **[ArchiveBox](https://github.com/ArchiveBox/ArchiveBox)**  
  Self-hosted "internet archive" that saves URLs in multiple redundant formats: HTML, PDF, PNG, WARC, JSON, and TXT. Extracts media via yt-dlp, articles via readability, and Git repos via git clone. Supports scheduled imports from bookmarks, RSS, and browser history. Docker-deployable with a web UI and CLI. Saves to archive.org by default for redundancy (can be disabled for local-only mode) .

- **[pywb](https://github.com/webrecorder/pywb)**  
  Python-based web archive replay system (a "wayback machine" toolkit). Provides calendar-based exploration of WARC collections, recording mode, and proxy mode. Older and less actively developed than ReplayWeb.page but foundational to the Webrecorder ecosystem .

### Additional Strong Open-Source Options

- **wayback (wabarc)** — Open-source CLI and daemon for archiving URLs to Internet Archive, archive.today, IPFS, and Telegraph. Supports batch archiving, Telegram/Discord/Matrix bot integration, and local file storage. More of an automation wrapper than a preservation platform .
- **Conifer (Rhizome)** — Historical hosted service from Rhizome based on early Webrecorder technology. No longer actively developed; existing collections remain accessible but users are encouraged to migrate to Webrecorder tools .
- **Heritrix** — Internet Archive's archival crawler, the engine behind the Wayback Machine's bulk crawling. Powerful but complex; less effective at capturing client-side JavaScript than browser-based tools like Browsertrix .

**Frameworks for building custom systems**: For **high-fidelity capture of complex, interactive sites**, **Browsertrix Crawler** is the strongest open-source option—it uses real browsers and handles JavaScript-heavy pages that simpler crawlers miss. For **manual, page-by-page archiving** of content behind logins or unusual interactions, **ArchiveWeb.page** is the right tool. For **set-and-forget archiving of URLs** with minimal configuration, **ArchiveBox** provides the lowest barrier to entry. For **replay**, **ReplayWeb.page** handles WARC/WACZ files in any browser. A complete self-hosted pipeline would combine Browsertrix Crawler (automated capture), ArchiveWeb.page (manual gap-filling), and ReplayWeb.page (access). None of these provide compliance-grade features like legal hold, chain-of-custody documentation, or FedRAMP authorization—those require SaaS platforms like Pagefreezer or Hanzo.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Critical distinction**: Open-source tools (Browsertrix, ArchiveBox, ArchiveWeb.page) capture and replay web content but do **not** provide compliance-grade features: no FedRAMP authorization, no legal hold workflows, no chain-of-custody documentation, no tamper-evident audit trails. Organizations with regulatory archiving obligations (SEC/FINRA, FOIA, litigation hold) should evaluate SaaS platforms like Pagefreezer, Hanzo, or Smarsh rather than assuming open-source tools meet compliance requirements.
- Cloudflare's Internet Archive integration is a **availability fallback**, not a preservation service. It only triggers on origin unreachability (not origin 5XX errors), cannot serve dynamic content, and relies on Internet Archive crawls that may be up to 30 days stale on free plans .
- Perma.cc is designed for **citation integrity**, not full-site archiving. It captures text-based pages well but struggles with multimedia and interactive content .
- Self-hosted archiving requires storage planning (WARC files grow quickly), ongoing maintenance of crawler dependencies, and a strategy for verifying capture fidelity. "Free" software still incurs infrastructure and operational costs.

---

**Made for archivists, compliance officers, legal teams, librarians, and developers building transparent, self-hostable web preservation systems.**  
Let's make web archiving more open, high-fidelity, and accessible.
