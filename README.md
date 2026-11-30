# MageMonitor for Magento 2 / Adobe Commerce

**Know every problem in your store before your customers do.**

MageMonitor is a store health monitoring module that runs inside the Magento 2 admin. It scans your server, database, cron, cache, frontend, search and security settings on a schedule, gives the store a health score, and tells you exactly what is wrong and how to fix it, with the command or SQL to run.

[**Product page**](https://store.pointofcode.com/magento-2-magemonitor) · [**Documentation**](https://store.pointofcode.com/documentaion/magento2/magemonitor/magemonitor-documentation.html) · [**Video tour**](https://youtu.be/HJrkCNnSud8)

![MageMonitor store health dashboard](screenshots/dashboard.jpg)

> This repository describes MageMonitor. It does not contain the module's source code. MageMonitor is a commercial extension, available from the [product page](https://store.pointofcode.com/magento-2-magemonitor).

## Why MageMonitor

Most store problems don't throw an error. A cron job that stopped three days ago, order emails that are not being sent, a JavaScript error that only appears in customers' browsers, a database table that has grown to millions of rows. Everything looks fine on the server, and the first person to notice is a customer.

MageMonitor watches for these problems continuously and alerts you when they appear.

- **Actionable, not just alerts.** Every finding includes the cause and the exact CLI command or SQL query to fix it.
- **Every layer of the store** in one dashboard: server, Magento, database, cron, cache (Varnish, Redis, full page cache, OPcache), frontend, extensions, performance, security and search.
- **Private by design.** It runs entirely on your server and stores nothing with third parties. The only outbound calls are licence validation and the integrations you switch on (Slack, webhook, AWS, Cloudflare).

## What it checks

| Area | Examples |
|---|---|
| **Server** | PHP-FPM workers, OPcache, disk space, Redis, cron ownership, health check endpoint, admin brute force |
| **Magento** | Cache status, indexers stuck or invalid, asynchronous grid indexing, order emails not sending, risky configuration |
| **Database** | Live slow queries, missing indexes, largest tables, cleanup opportunities with safe SQL |
| **Cron Health** | Failing jobs, jobs running late, stopped cron, dead processes |
| **Cache Health** | Full page cache hit rate, Varnish, Redis memory and eviction, OPcache |
| **Frontend / JS** | JavaScript errors from real customer browsers, checkout errors, error spikes |
| **Extensions** | Module conflicts, disabled dependencies, known heavy extension combinations |
| **Performance** | Flat catalog, cache backends, Redis maxmemory, InnoDB settings |
| **Security** | 39 checks graded A to F: admin URL, 2FA, exposed files, file permissions, patches and more |
| **Search** | OpenSearch / Elasticsearch cluster health, searches returning zero results |

## Features

- **Health score (0–100)** recalculated on every scan, with a category status grid and all critical issues on the overview. Also shown as a widget on Magento's own admin dashboard.
- **10 detection tabs**, each with active findings at the top and analysis for that area below.
- **How to Fix** on every finding, plus **Mark as resolved** and **Move to backlog** for issues you plan to fix later.
- **Live server metrics**: CPU, load, memory, disk, PHP-FPM workers, OPcache, database connections and slow queries running right now.
- **Uptime monitoring** for the storefront, API and admin.
- **Health timeline** over 24 hours, 7 days and 30 days.
- **Quick Fixes**: one-click maintenance actions.
- **Alerts** by email, Slack or webhook, with repeat suppression so you are not flooded.
- **Scheduled health reports** by email.
- **Per-tab admin permissions** using Magento ACL.

## Screenshots

| | |
|---|---|
| ![Security Center](screenshots/security-center.jpg) **Security Center** | ![Live server metrics](screenshots/live-server.jpg) **Live server metrics** |
| ![Uptime monitoring](screenshots/uptime.jpg) **Uptime monitoring** | ![Health timeline](screenshots/health-timeline.jpg) **Health timeline** |
| ![Quick Fixes](screenshots/quick-fixes.jpg) **Quick Fixes** | ![Database monitoring](screenshots/database.jpg) **Database monitoring** |

## Requirements

| Component | Requirement |
|---|---|
| Magento | 2.4.x, Open Source and Adobe Commerce |
| PHP | 8.1 – 8.5 |
| Database | MySQL 5.7+ / MariaDB 10.4+ (InnoDB) |
| Cron | Magento cron configured, running as the web server user |
| Optional | Redis, Varnish, AWS SDK (for the matching integrations) |

Works on AWS, VPS, shared hosting and Docker.

## Installation (summary)

1. Upload the `MageMonitor` and `Core` folders to `app/code/PointOfCode/`.
2. Enable and deploy, as the web server user:
   ```bash
   bin/magento module:enable PointOfCode_Core PointOfCode_MageMonitor
   bin/magento setup:upgrade
   bin/magento setup:di:compile
   bin/magento setup:static-content:deploy -f
   bin/magento cache:flush
   ```
3. Enter your licence key under **Stores > Configuration > PointOfCode > MageMonitor**.
4. Open **PointOfCode > MageMonitor** in the admin.

Full steps are in the [documentation](https://store.pointofcode.com/documentaion/magento2/magemonitor/magemonitor-documentation.html).

## FAQ

**Does MageMonitor send my store data anywhere?**
No. Scans run on your server with read-only queries, and results are stored in MageMonitor's own tables. Outbound calls are limited to licence validation and the integrations you enable.

**Does it slow the store down?**
Scans run in the background on a schedule. The JavaScript error collector on the storefront is small and sends errors in batches.

**Is it an APM like New Relic?**
No. An APM traces code performance. MageMonitor checks the health of the store itself (cron, indexers, emails, database, cache, security and customer-side errors) and tells you how to fix what it finds. The two work well together.

**Which Magento versions are supported?**
Magento Open Source and Adobe Commerce 2.4.x on PHP 8.1 to 8.5.

## Learn more

- [MageMonitor product page](https://store.pointofcode.com/magento-2-magemonitor)
- [Documentation](https://store.pointofcode.com/documentaion/magento2/magemonitor/magemonitor-documentation.html)
- [Video tour](https://youtu.be/HJrkCNnSud8)
- [Magento fixes library](https://pointofcode.com/category/magento-fixes/): guides to common Magento problems, from cron and indexers to Redis and MySQL
- [Best Magento 2 monitoring tools compared](https://pointofcode.com/best-magento-2-monitoring-tools/)

---

MageMonitor is developed by [Point Of Code](https://pointofcode.com). Support: [support@pointofcode.com](mailto:support@pointofcode.com)
