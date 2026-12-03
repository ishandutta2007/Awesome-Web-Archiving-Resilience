![Awesome Web Archiving & Resilience](assets/banner.svg)

<p align="left">
<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a><a href="https://github.com/ishandutta2007/Awesome-Web-Archiving-Resilience"><img src="https://img.shields.io/badge/Focus-Web%20Archiving-38bdf8?style=flat-square" alt="Focus"/></a><a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🗄️ Awesome-Web-Archiving-Resilience

## 🌐 Top Web Archiving & Resilience Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Web Preservation, Compliance Archiving & High-Fidelity Replay*  

**Last updated: March 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Web Archiving & Resilience**. These tools preserve web content for legal compliance, historical record, citation integrity, and disaster recovery—capturing websites as they appeared, maintaining immutable audit trails, and enabling replay even when the original site is gone or changed.



**Examples** include Cloudflare Internet Archive integration, Wayback Machine, Perma.cc, Pagefreezer, MirrorWeb, Archive-It, Hanzo, Smarsh, Global Relay, Webrecorder, and their open-source equivalents (the category leaders and notable projects).



**Open-source emphasis**: This category has a genuinely strong open-source ecosystem, led by the **Webrecorder** project (Browsertrix Crawler, ArchiveWeb.page, ReplayWeb.page) and **ArchiveBox**. These tools can capture complex, interactive sites with high fidelity, store data in durable WARC/WACZ formats, and operate fully self-hosted. The trade-off versus SaaS is that compliance-grade features (FedRAMP, legal hold, chain-of-custody workflows) are typically absent from open-source tools.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📋 Table of Contents

- [SaaS/Hosted Platforms](#saas-hosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 📊 Sector Overview & Market Dynamics

The broader Enterprise Information Archiving (EIA) market—within which web archiving is a specialized compliance and data governance segment—is **moderately concentrated** at the top, with major vendors (such as Microsoft, Veritas, Barracuda, OpenText, and ZL Tech) controlling roughly 38%–44% of global revenue. While hyperscalers increasingly bundle native archiving, enterprise environments remain **highly fragmented** across legacy silos, driving strong demand for specialized, AI-driven, cloud-native compliance and web preservation platforms.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Cloudflare Internet Archive Integration (Always Online)](https://developers.cloudflare.com/cache/how-to/always-online/)** | Serves stale cached copies or falls back to the Wayback Machine when an origin server is unreachable. Crawl intervals range from 30 days (Free) to 5 days (Business/Enterprise). | **$20/mo** (Pro plan; Always Online included) | **$0/mo forever** (30-day crawl interval, unmetered DDoS, 100k Workers req/day) | **~$2.73B** TTM revenue / **~$110B–$120B** market cap (NYSE: NET) |
| **[Smarsh](https://www.smarsh.com/)** | Digital communications governance platform capturing 100+ channels (mobile, voice, email, AI, video, chat) with AI-powered surveillance. | **$12/user/mo** (Starter tier; enterprise minimums from ~$25,000/yr) | **No free tier or self-serve trial**; free consultations & custom PoC demos only | **~$180M–$320M** est. ARR / **~$1B–$1.3B** valuation |
| **[Global Relay](https://www.globalrelay.com/)** | Compliance archiving platform with unified capture, AI-driven surveillance, cross-channel search, and full chain of custody in private data centers. | **~$86,000/yr** avg. annual contract (custom enterprise-scoped) | **No free tier or free trial**; custom enterprise demos upon request | **~$189M** est. annual revenue (bootstrapped, private) |
| **[Hanzo](https://hanzo.co/)** | Enterprise website preservation (Chronicle) and discovery (Illuminate) platform for SEC/FINRA, FTC, and FDA compliance. SOC 2 Type 2 certified. | **Custom enterprise quote** (scaled by data volume & custodians) | **No free tier or free trial**; scheduled custom demos only | **~$37.7M** total venture funding (private, Fortune 500 focus) |
| **[Wayback Machine](https://archive.org/)** | Internet Archive's public web archive (865B+ pages) with free SavePageNow, Availability, and CDX APIs. Not for compliance-grade retention. | **$0/mo** (free public service) | **Free forever** for public web archiving & SavePageNow API (rate-limited) | **~$23M–$37M** annual operating budget (501(c)(3) non-profit) |
| **[Archive-It](https://archive-it.org/)** | Internet Archive's subscription service for organizations building curated web archive collections with full-text search and hosting. | **~$2,100/yr** (0.125 TB / 128 GB entry tier) | **15-day free trial** (up to **10 GB** crawl limit with Brozzler) | **~$23M–$37M** org budget (operated by Internet Archive) |
| **[MirrorWeb](https://www.mirrorweb.com/)** | Compliance archiving platform for websites, social media, email, and mobile messaging in WARC format with immutable audit trails. | **Custom B2B quote** (scaled by users & channels) | **No free tier or self-serve trial**; guided product demos only | **~$5.5M–$12.5M** est. ARR (**$63M** growth equity investment) |
| **[Pagefreezer](https://www.pagefreezer.com/)** | FedRAMP Authorized website and social media archiving SaaS with public-facing FOIA self-service portals. | **$1,500/yr** (~$300–$400/mo entry-level) | **No free tier or free trial**; scheduled product demos only | **~$10.5M–$15M** est. ARR (bootstrapped, ~$500k angel) |
| **[Perma.cc](https://perma.cc/)** | Permalink service by Harvard Law School Library for citation integrity, capturing WARC files and PNG screenshots. | **$10/mo** (Basic individual: 10 links/mo) | **10 free trial links** one-time (unlimited free for partner academic libraries & courts) | Academic non-profit project (Harvard Library Innovation Lab) |
| **[Webrecorder (Browsertrix Hosted)](https://webrecorder.net/browsertrix/)** | Commercial hosted version of Webrecorder's browser-based crawler for authenticated/paywalled sites with QA review and scheduled crawls. | **$30/mo** (Starter: 180 min, 100 GB, 2,000 pages/crawl) | **7-day free trial** (full feature suite) | Small non-profit/open-source-backed org (Webrecorder) |

## 🛠️ Open-Source GitHub Projects

- **[ArchiveBox](https://github.com/ArchiveBox/ArchiveBox)** [![GitHub Repo stars](https://img.shields.io/github/stars/ArchiveBox/ArchiveBox?style=social&color=white)](https://github.com/ArchiveBox/ArchiveBox/stargazers)  
  Self-hosted "internet archive" that saves URLs in multiple redundant formats: HTML, PDF, PNG, WARC, JSON, and TXT. Extracts media via yt-dlp, articles via readability, and Git repos via git clone. Supports scheduled imports from bookmarks, RSS, and browser history. Docker-deployable with a web UI and CLI. Saves to archive.org by default for redundancy (can be disabled for local-only mode).

- **[SingleFile](https://github.com/gildas-lormeau/SingleFile)** [![GitHub Repo stars](https://img.shields.io/github/stars/gildas-lormeau/SingleFile?style=social&color=white)](https://github.com/gildas-lormeau/SingleFile/stargazers)  
  Web extension and CLI tool for saving a complete web page (including CSS, images, fonts, and frames) into a single self-contained HTML file. Widely used for lightweight, high-fidelity personal web archiving.

- **[monolith](https://github.com/Y2Z/monolith)** [![GitHub Repo stars](https://img.shields.io/github/stars/Y2Z/monolith?style=social&color=white)](https://github.com/Y2Z/monolith/stargazers)  
  Rust-based CLI tool for saving complete web pages as a single HTML file, embedding CSS, images, and JavaScript assets inline. Fast, scriptable, and ideal for automated single-page snapshots.

- **[Heritrix](https://github.com/internetarchive/heritrix3)** [![GitHub Repo stars](https://img.shields.io/github/stars/internetarchive/heritrix3?style=social&color=white)](https://github.com/internetarchive/heritrix3/stargazers)  
  Internet Archive's archival crawler, the engine behind the Wayback Machine's bulk crawling. Powerful and extensible for large-scale crawls, though less effective at capturing client-side JavaScript than browser-based tools like Browsertrix.

- **[wayback (wabarc)](https://github.com/wabarc/wayback)** [![GitHub Repo stars](https://img.shields.io/github/stars/wabarc/wayback?style=social&color=white)](https://github.com/wabarc/wayback/stargazers)  
  Open-source CLI and daemon for archiving URLs to Internet Archive, archive.today, IPFS, and Telegraph. Supports batch archiving, Telegram/Discord/Matrix bot integration, and local file storage.

- **[pywb](https://github.com/webrecorder/pywb)** [![GitHub Repo stars](https://img.shields.io/github/stars/webrecorder/pywb?style=social&color=white)](https://github.com/webrecorder/pywb/stargazers)  
  Python-based web archive replay system (a "wayback machine" toolkit). Provides calendar-based exploration of WARC collections, recording mode, and proxy mode. Older and less actively developed than ReplayWeb.page but foundational to the Webrecorder ecosystem.

- **[ArchiveWeb.page](https://github.com/webrecorder/archiveweb.page)** [![GitHub Repo stars](https://img.shields.io/github/stars/webrecorder/archiveweb.page?style=social&color=white)](https://github.com/webrecorder/archiveweb.page/stargazers)  
  Free browser extension (Chromium-based) and standalone desktop app for manual, user-driven archiving. Records network traffic in the browser, exports to WARC or WACZ, and stores all data locally. Ideal for capturing interactive dashboards, maps, and social media feeds that automated crawlers miss. Integrates with Browsertrix for uploading captures.

- **[Browsertrix Crawler](https://github.com/webrecorder/browsertrix-crawler)** [![GitHub Repo stars](https://img.shields.io/github/stars/webrecorder/browsertrix-crawler?style=social&color=white)](https://github.com/webrecorder/browsertrix-crawler/stargazers)  
  Browser-based high-fidelity crawling system using Puppeteer with Brave Browser. Captures dynamic JavaScript content, supports browser profiles for authenticated crawls, custom behaviors (autoscroll, video autoplay), and outputs WARC/WACZ. Runs in a single Docker container. The core engine behind Webrecorder's hosted service.

- **[ReplayWeb.page](https://github.com/webrecorder/replayweb.page)** [![GitHub Repo stars](https://img.shields.io/github/stars/webrecorder/replayweb.page?style=social&color=white)](https://github.com/webrecorder/replayweb.page/stargazers)  
  Browser-based viewer for WARC and WACZ archives with full-text search and Flash support. Can run entirely offline once loaded and can be embedded as a web component in any page. Used for replaying captures from Browsertrix and ArchiveWeb.page.

- **[Brozzler](https://github.com/internetarchive/brozzler)** [![GitHub Repo stars](https://img.shields.io/github/stars/internetarchive/brozzler?style=social&color=white)](https://github.com/internetarchive/brozzler/stargazers)  
  Distributed web crawler built by the Internet Archive that uses a real headless browser (Chromium) to fetch pages, execute JavaScript, and record WARC files. Powers Archive-It's browser-based crawling.

- **Conifer (Rhizome)** — Historical hosted service from Rhizome based on early Webrecorder technology. No longer actively developed; existing collections remain accessible but users are encouraged to migrate to Webrecorder tools.



**Frameworks for building custom systems**: For **high-fidelity capture of complex, interactive sites**, **Browsertrix Crawler** is the strongest open-source option—it uses real browsers and handles JavaScript-heavy pages that simpler crawlers miss. For **manual, page-by-page archiving** of content behind logins or unusual interactions, **ArchiveWeb.page** is the right tool. For **set-and-forget archiving of URLs** with minimal configuration, **ArchiveBox** provides the lowest barrier to entry. For **replay**, **ReplayWeb.page** handles WARC/WACZ files in any browser. A complete self-hosted pipeline would combine Browsertrix Crawler (automated capture), ArchiveWeb.page (manual gap-filling), and ReplayWeb.page (access). None of these provide compliance-grade features like legal hold, chain-of-custody documentation, or FedRAMP authorization—those require SaaS platforms like Pagefreezer or Hanzo.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- **Critical distinction**: Open-source tools (Browsertrix, ArchiveBox, ArchiveWeb.page) capture and replay web content but do **not** provide compliance-grade features: no FedRAMP authorization, no legal hold workflows, no chain-of-custody documentation, no tamper-evident audit trails. Organizations with regulatory archiving obligations (SEC/FINRA, FOIA, litigation hold) should evaluate SaaS platforms like Pagefreezer, Hanzo, or Smarsh rather than assuming open-source tools meet compliance requirements.

- Cloudflare's Internet Archive integration is a **availability fallback**, not a preservation service. It only triggers on origin unreachability (not origin 5XX errors), cannot serve dynamic content, and relies on Internet Archive crawls that may be up to 30 days stale on free plans .

- Perma.cc is designed for **citation integrity**, not full-site archiving. It captures text-based pages well but struggles with multimedia and interactive content .

- Self-hosted archiving requires storage planning (WARC files grow quickly), ongoing maintenance of crawler dependencies, and a strategy for verifying capture fidelity. "Free" software still incurs infrastructure and operational costs.



## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Web-Archiving-Resilience&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Web-Archiving-Resilience&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-Web-Archiving-Resilience**! 🙏 If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing your favorite tools
- 📢 **Sharing** it with fellow archivists, compliance teams, and developers

If you'd like to support my work, you can buy me a coffee via my [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007) ☕

---

**Made for archivists, compliance officers, legal teams, librarians, and developers building transparent, self-hostable web preservation systems.**  

Let's make web archiving more open, high-fidelity, and accessible. 🚀
