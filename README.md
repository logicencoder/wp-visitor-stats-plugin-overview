# WP Visitor Stats

![WP Visitor Stats dashboard in the dark admin theme with visit KPIs, visitor trends, new vs returning, traffic sources, top pages and a heat map of hours (lab copy, invented data)](assets/wp-visitor-stats-dashboard-desktop.png)

> **About the screenshots:** they come from a lab copy filled with invented data, because the real data is private. The plugin itself is fully working and deployed: it runs in production on logicencoder.com.

WP Visitor Stats is a WordPress analytics plugin for a site owner who wants visitor statistics inside wp-admin instead of a third-party analytics service. A small script on every public page records the visit, its source and the time spent on the page in the site's own database. Sixteen pages under **Visitor Stats** in the admin menu show traffic, geography, content, technology, campaigns, custom events, click heatmaps, short links, bot and AI-crawler activity, bans and settings. Every page is limited to administrators.

## Tech stack

| Layer | Technologies |
|---|---|
| Plugin | WordPress plugin in PHP; admin pages, AJAX handlers, WP-cron jobs and WP-CLI commands |
| Tracking | Inline JavaScript tracker; the exit beacon (`sendBeacon`) carries the time on page and the heatmap of the view; an optional server-side record of each page; visits go to WordPress directly, or over a WebSocket to an optional collector outside the web host that hands them to WordPress |
| Interface | JavaScript, Chart.js 3.9.1, DataTables 1.11.5 with Responsive 2.2.9, a world map built from world-atlas 2.0.2 (Natural Earth) as SVG paths, flag-icons 7.6.0; every library is served from the plugin itself, no CDN |
| Storage | MySQL tables in the WordPress database; visits kept 180 days by default, heatmaps 30 days, the crawler log 90 days before it moves to monthly compressed archives |
| Location | ip-api.com, or IPinfo over HTTPS when an IPinfo key is set; each address is looked up once per 7 days |
| Bot totals | Hourly Cloudflare totals of bot requests, imported with a WP-CLI command |

## Overview

The **Overview** page starts with ten tiles: Total Visits, Unique Browsers, Pages/Session, Avg. Session, Bounce Rate, New Browsers, Bot Visits, VPN Visits, Peak Hour and Countries. Below them are the Visitor Trends chart, New vs. Returning, a VPN and bot trend, Traffic Sources & Alerts, the top referrers, the top pages with their average time, and a heat map of visits by hour and day of the week. The date range applies to the whole page: today, yesterday, the last 24 hours, 3, 7 or 30 days, this month, last month, the last 2 or 6 months, or custom dates. Traffic Sources counts referrals from ChatGPT, Claude, Perplexity, Gemini and Copilot as AI referrals.

## Visitors

![WP Visitor Stats Visitors: page visits with address, time, country, page, referrer, browser, system and device (lab copy, invented data)](assets/wp-visitor-stats-visitors.png)

**Visitors** lists counted page visits with IP address, time, country, page, referrer, browser, operating system, device and a VPN flag. It filters by IP, country, VPN and dates, looks up the details of an address, opens the ban dialog for a row, and exports the filtered list to CSV (up to 50,000 rows).

## All Visitors

![WP Visitor Stats All Visitors: the raw request log with segment cards for browsers, bots and other requests (lab copy, invented data)](assets/wp-visitor-stats-all-visitors.png)

**All Visitors** is the raw log: segment cards for unverified browsers, bots, other requests and everything together, and a source filter for page activity, JavaScript, server-side, API or all requests.

## Live Visitors

![WP Visitor Stats Live Visitors: fourteen people on the site now with country, page, browser, system and device (lab copy, invented data)](assets/wp-visitor-stats-live-visitors.png)

**Live Visitors** shows the visitors active in the last 5 minutes, each with address, country and flag, the page being viewed, browser, operating system and device. With the visit collector the list arrives over a WebSocket: a visit appears the moment it happens, and people who still have the page open stand first. Without the collector the page asks WordPress every 10 seconds; 5, 30 or 60 seconds can be chosen, refreshing can be switched off, and **Refresh Now** reloads it at once.

## Geo Reports

![WP Visitor Stats Geo Reports: country tiles, a world map coloured by visits and the top countries (lab copy, invented data)](assets/wp-visitor-stats-geo-reports.png)

**Geo Reports** covers the last 24 hours, 7, 30 or 90 days, or 12 months. The tiles show the number of countries against the previous period, the top country, cities, the share of VPN or proxy visits and the visits without a known location. The world map colours countries by visits or by visitors and zooms to Europe, the Americas, Asia or Africa; a click on a country filters the city, region and language tables. A line chart follows the top five countries over time, and tables list cities, regions, browser languages and every country with visits, visitors, share, pages per visitor, VPN share, change and top city.

## Content Analysis

![WP Visitor Stats Content Analysis: sources, devices, browsers and the performance of twenty pages (lab copy, invented data)](assets/wp-visitor-stats-content-analysis.png)

**Content Analysis** shows total page views, unique pages, average time on page and average bounce rate, with charts of traffic sources, devices and browsers. The Page Performance table gives views, unique views, average time, bounce rate and exit rate for each page. It is followed by the top 10 entry and exit pages, the distribution of session durations and pages per session, and a collapsed list of 404 pages with hits and unique addresses.

## Technology

![WP Visitor Stats Technology: browser and device shares with tables of browsers, devices and operating systems (lab copy, invented data)](assets/wp-visitor-stats-technology.png)

**Technology** charts the browser and device split of the selected range and lists browsers, devices and operating systems with visits and percentage.

## Campaigns

![WP Visitor Stats Campaigns: ten tagged campaigns with source, medium, visits and unique browsers (lab copy, invented data)](assets/wp-visitor-stats-campaigns.png)

The tracker reads `utm_source`, `utm_medium`, `utm_campaign`, `utm_term` and `utm_content` from the page address and keeps them in the visitor's browser, so later pages of the visit carry the same campaign. **Campaigns** lists each campaign with its source, medium, visits and unique browsers, and the page explains how to build a tagged link.

## Custom Events

![WP Visitor Stats Custom Events: totals, events over time, by category and by name, and the table of events (lab copy, invented data)](assets/wp-visitor-stats-custom-events.png)

A page records its own events with `wpVisitorStatsTrackEvent(name, category, label, value)`, for example on a button click or a download. **Custom Events** shows total events, distinct names, categories, sessions and the total value, charts events over time, by category and by name, and lists every name, category and label with count, share, total value and last time seen.

## Heatmaps

![WP Visitor Stats Heatmaps: clicks drawn over the home page, with scroll reach and the most clicked elements (lab copy, invented data)](assets/wp-visitor-stats-heatmaps.png)

**Heatmaps** draws clicks, mouse movement or scroll reach over a live preview of a page, for the last 24 hours, 7 or 30 days and for desktop, tablet or mobile views. The tiles give page views, clicks, rage clicks (rapid repeated clicks in one spot), average scroll reach and the share of views that scrolled past the first screen. A table ranks the most clicked elements. Each click is stored with the element's structural path, so it stays on the same button when the layout changes. The collector caps the clicks and mouse positions it keeps per view, samples the mouse at a low rate, and sends the view once when it ends. It never reads text, class names, keystrokes or form values; input fields, text areas, editable areas and elements marked `data-wpvs-private` are skipped. Administrators, bots, excluded addresses and visitors who send Do Not Track are not recorded, and heatmap data is deleted after 30 days.

## URL Shortener

![WP Visitor Stats URL Shortener: twelve short links with target, clicks, unique clicks and an on/off switch (lab copy, invented data)](assets/wp-visitor-stats-url-shortener.png)

**URL Shortener** creates links of the form `/go/slug` with a title and a target address. A click is answered with a 302 redirect that browsers do not cache, so every click is counted, and it is logged with country, city, referrer, device, browser and operating system. The page shows total clicks, active links, clicks today and total links. Each link can be copied, edited, switched off or deleted, and its statistics show daily and unique clicks, countries, referrers and devices for 7, 30 or 90 days or a year.

## Bot Activity

![WP Visitor Stats Bot Activity: bot requests per day answered and refused, attacks, probes, crawlers and the paths they ask for (lab copy, invented data)](assets/wp-visitor-stats-bot-activity.png)

**Bot Activity** covers 1, 3, 7, 14, 30 or 90 days. The tiles count bot requests and refused requests from the Cloudflare totals, recorded visits, active crawlers, attack hits, attacking addresses, API probes and other bot hits. Charts show bot requests per day, answered or refused, recorded visits per day, and attacks, API probes, scripts and unidentified bots per day. Tables list every bot with group, operator, requests, refused requests, pages, cached and recorded hits; refused page requests; answered page requests; the paths that attacks ask for; the addresses behind them; the busiest bot sessions; and a per-day summary. The page warns when no new Cloudflare totals have arrived for two hours.

## AI Visibility

![WP Visitor Stats AI Visibility: AI crawler hits and AI referrals per day, crawlers by operator and referral sources (lab copy, invented data)](assets/wp-visitor-stats-ai-visibility.png)

**AI Visibility** shows how AI crawlers and AI assistants use the site over the same ranges. The tiles give AI crawler hits, active AI crawlers, URLs read by AI, AI referral visits and AI landing pages. A chart compares crawler hits with AI referrals per day, switchable between AI crawlers, search engines and both. Tables list crawlers with operator, purpose (model training, AI search index or user-triggered fetch), hits, share and last visit; referral visits per assistant; hits by site section; a per-day table; the URLs AI crawlers read most; and the pages AI referrals land on. Every table downloads as CSV without addresses. Crawlers are recognised by a list of names in **Settings** that the owner can edit.

## Ban List

![WP Visitor Stats Ban List: ban totals, addresses with the most 404 hits, the whitelist and the banned addresses and ranges (lab copy, invented data)](assets/wp-visitor-stats-ban-list.png)

**Ban List** blocks a single IP address, an IP range or a whole country, each with an optional reason; a banned visitor is refused. The page counts total bans, bans today, and over 7 days the 404 attempts, the addresses behind them and the VPN share, and lists the addresses with the most 404 hits. The banned list shows type, country, reason, who banned it and when, with an unban action. A whitelist holds addresses and ranges that are never banned. **Settings** adds optional automatic bans that expire after a set number of days.

## Settings and maintenance

**Settings** switches JavaScript tracking, server-side tracking, the tracking of administrators and the counting of bots, sets the display time zone, the optional IPinfo key, the auto-ban rules and the crawler list, and keeps visit data for 30 or 90 days, 6 months, 1 or 2 years, or forever (180 days by default). Excluded addresses accept single IPs, CIDR ranges and dash ranges; **Remove Excluded Visits** deletes every stored record of the excluded addresses from the plugin's tables. Maintenance buttons remove duplicate visits, download the plugin's tables as an SQL backup and reset all data. **Diagnostics** shows the WordPress, PHP, MySQL and plugin versions, the state of the main tables with total visits and sessions, runs a tracking test and shows the debug log. Visitors whose browser sends Do Not Track are not tracked by default.

---

Private code: [wp-visitor-stats-plugin](https://github.com/logicencoder/wp-visitor-stats-plugin)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
