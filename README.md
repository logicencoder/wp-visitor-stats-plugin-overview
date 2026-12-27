# WP Visitor Stats

![WP Visitor Stats dashboard in the dark admin theme with visit KPIs, visitor trends, new vs returning, traffic sources, top pages and a heat map of hours (lab copy, invented data)](assets/wp-visitor-stats-dashboard-desktop.png)

The existing solutions for website statistics did not suit me, so I built my own, the way I want to look at my site. It has things that are usually paid features elsewhere, and some that I wanted on top of that.

WP Visitor Stats is a WordPress plugin, and the statistics stay with you, in wp-admin and in the site's own database, not with a third-party service. A small script on each public page notes the visit, where it came from and how long it lasted. Sixteen pages under **Visitor Stats** then show traffic, countries, content, technology, campaigns, your own events, click heatmaps, short links, bots and AI crawlers, bans and settings. Only administrators can see them.

> **About the screenshots:** they come from a lab copy filled with invented data, because the real data is private. The plugin itself is fully working and deployed: it runs in production on logicencoder.com.

## Tech stack

| Layer | Technologies |
|---|---|
| Plugin | WordPress plugin in PHP |
| Tracking | JavaScript |
| Interface | JavaScript, Chart.js, DataTables, SVG world map, flag-icons |
| Storage | MySQL |
| Location | ip-api.com or IPinfo |
| Bot totals | Cloudflare |

## Overview

The **Overview** page is for the first look. Ten tiles give you the main numbers: Total Visits, Unique Browsers, Pages/Session, Avg. Session, Bounce Rate, New Browsers, Bot Visits, VPN Visits, Peak Hour and Countries.

Below them you see how the visits went, New vs. Returning, how many came from VPNs and bots, Traffic Sources & Alerts, who sends you people, which pages they read and for how long, and a heat map of the hours and days of the week. You set the dates once for the whole page: today, yesterday, the last 24 hours, 3, 7 or 30 days, this month, last month, the last 2 or 6 months, or your own. People who came from ChatGPT, Claude, Perplexity, Gemini and Copilot are counted separately as AI referrals.

## Visitors

![WP Visitor Stats Visitors: page visits with address, time, country, page, referrer, browser, system and device (lab copy, invented data)](assets/wp-visitor-stats-visitors.png)

**Visitors** is the list of single page visits: IP address, time, country, page, where they came from, browser, system, device and whether it was a VPN. You can filter it by IP, country, VPN and dates, find out more about an address, or ban it right from the row. The filtered list exports to CSV, up to 50,000 rows.

## All Visitors

![WP Visitor Stats All Visitors: the raw request log with segment cards for browsers, bots and other requests (lab copy, invented data)](assets/wp-visitor-stats-all-visitors.png)

Not everything that comes to a site is a person. **All Visitors** is the raw log of it all. Cards at the top divide it into browsers that are not verified, bots, other requests and everything together, and you can look only at page activity, JavaScript, server-side, API or all requests.

## Live Visitors

![WP Visitor Stats Live Visitors: fourteen people on the site now with country, page, browser, system and device (lab copy, invented data)](assets/wp-visitor-stats-live-visitors.png)

Who is here now? **Live Visitors** shows everybody active in the last 5 minutes, with address, country and flag, the page they are reading, browser, system and device. A visit is there the moment it happens, and those who still have the page open are on top. You choose how often the list renews itself or switch it off, and **Refresh Now** does it at once.

## Geo Reports

![WP Visitor Stats Geo Reports: country tiles, a world map coloured by visits and the top countries (lab copy, invented data)](assets/wp-visitor-stats-geo-reports.png)

Here you see where in the world they come from, for the last 24 hours, 7, 30 or 90 days, or 12 months. The tiles of **Geo Reports** show how many countries there were against the period before, the strongest one, the cities, the share of VPN or proxy and the visits where the place is not known.

The map is coloured by visits or by visitors and can zoom to Europe, the Americas, Asia or Africa. Click a country and the tables of cities, regions and languages show only that one. A chart follows the top five countries over time, and a table lists all of them with visits, visitors, share, pages per visitor, VPN share, change and top city.

## Content Analysis

![WP Visitor Stats Content Analysis: sources, devices, browsers and the performance of twenty pages (lab copy, invented data)](assets/wp-visitor-stats-content-analysis.png)

What do people really read? **Content Analysis** has the total page views, the number of pages, the average time on a page and the average bounce rate, and charts of sources, devices and browsers. In Page Performance each page has its views, unique views, average time, bounce rate and exit rate.

After it come the 10 pages where people enter most and the 10 where they leave, how long the visits are and how many pages they have. A folded list shows the addresses that ended with 404, so you know what to fix.

## Technology

![WP Visitor Stats Technology: browser and device shares with tables of browsers, devices and operating systems (lab copy, invented data)](assets/wp-visitor-stats-technology.png)

**Technology** tells you what people look at your site with: browsers, devices and operating systems for the chosen dates, with visits and percent, and charts of browsers and devices.

## Campaigns

![WP Visitor Stats Campaigns: ten tagged campaigns with source, medium, visits and unique browsers (lab copy, invented data)](assets/wp-visitor-stats-campaigns.png)

When you share a link somewhere, you want to know whether anybody came. Add `utm_source`, `utm_medium`, `utm_campaign`, `utm_term` and `utm_content` to it, and the whole visit belongs to that campaign. **Campaigns** then shows each one with its source, medium, visits and unique browsers. How to make such a link is explained right on the page.

## Custom Events

![WP Visitor Stats Custom Events: totals, events over time, by category and by name, and the table of events (lab copy, invented data)](assets/wp-visitor-stats-custom-events.png)

Some things are not page views, such as a click on a button or a download. Your page can report them with `wpVisitorStatsTrackEvent(name, category, label, value)`. **Custom Events** shows how many there were, how many names, categories and sessions and the total value, draws them over time, by category and by name, and lists each with its count, share, total value and when it was last seen.

## Heatmaps

![WP Visitor Stats Heatmaps: clicks drawn over the home page, with scroll reach and the most clicked elements (lab copy, invented data)](assets/wp-visitor-stats-heatmaps.png)

**Heatmaps** draws right over your page where people click, where they move the mouse and how far they scroll. You choose the last 24 hours, 7 or 30 days, and desktop, tablet or mobile. The tiles show page views, clicks, rage clicks (when somebody clicks quickly in one spot again and again), how far people scroll on average and how many got past the first screen. A table lists what is clicked most. A click is remembered with the element it belongs to, so it stays on the same button when the layout changes.

It leaves people their privacy. It never reads what somebody types or the values in forms, and visitors who send Do Not Track are not recorded.

## URL Shortener

![WP Visitor Stats URL Shortener: twelve short links with target, clicks, unique clicks and an on/off switch (lab copy, invented data)](assets/wp-visitor-stats-url-shortener.png)

You can make your own short links too, in the form `/go/slug`, with a title and a target. Browsers do not cache the 302 redirect, so every click is counted, with its country, city, referrer, device, browser and system. At the top of **URL Shortener** you see all clicks, clicks today, active links and links in total. A link can be copied, edited, switched off or deleted, and each has its own statistics of daily and unique clicks, countries, referrers and devices for 7, 30 or 90 days or a year.

## Bot Activity

![WP Visitor Stats Bot Activity: bot requests per day answered and refused, attacks, probes, crawlers and the paths they ask for (lab copy, invented data)](assets/wp-visitor-stats-bot-activity.png)

A big part of the traffic on any site are machines, and here you see which. **Bot Activity** covers 1, 3, 7, 14, 30 or 90 days. With the totals from Cloudflare you see the whole picture. The tiles count bot requests, refused requests, recorded visits, active crawlers, attack hits, attacking addresses, API probes and other bot hits, and the charts show the same day by day: what was answered or refused, the visits, and the attacks, probes, scripts and bots nobody knows.

In the tables you find every bot with its group, who runs it, requests, refused ones, pages, cached and recorded hits. Then there are the pages that were refused and answered, the paths that attacks try and the addresses behind them, the busiest sessions and a summary of each day.

## AI Visibility

![WP Visitor Stats AI Visibility: AI crawler hits and AI referrals per day, crawlers by operator and referral sources (lab copy, invented data)](assets/wp-visitor-stats-ai-visibility.png)

Do the AI assistants know about your site? **AI Visibility** shows it from both sides: how their crawlers read you, and how many people they send you. The tiles have AI crawler hits, active AI crawlers, URLs read by AI, AI referral visits and AI landing pages. The chart puts crawler hits and referrals next to each other day by day, for AI crawlers, search engines or both.

The tables list the crawlers with who runs them, what for (training a model, an AI search index, or because a user asked), hits, share and last visit. Then come the visits from each assistant, the parts of the site, single days, the URLs that AI reads most and the pages where its people land. Every table can be downloaded as CSV, without addresses.

## Ban List

![WP Visitor Stats Ban List: ban totals, addresses with the most 404 hits, the whitelist and the banned addresses and ranges (lab copy, invented data)](assets/wp-visitor-stats-ban-list.png)

When somebody is a nuisance, you can shut the door. **Ban List** blocks one IP address, a range or a whole country, and you can write down why. The page counts the bans, all and today, and for the last 7 days the attempts that ended with 404, the addresses behind them and the share of VPN, and shows who had the most of them. In the list you see the type, country, reason, who banned it and when, and you can take the ban back.

## Settings and maintenance

In **Settings** you choose what is measured: JavaScript tracking, server-side tracking, administrators and bots. There you also set the time zone and an optional IPinfo key. Data are kept for 180 days, or you change it to 30 or 90 days, 6 months, 1 or 2 years, or forever. Visitors whose browser sends Do Not Track are not tracked by default.

You probably do not want to count yourself, so you can exclude addresses, one by one, as CIDR or as a range with a dash. **Remove Excluded Visits** then also deletes what was stored about them before. Other buttons remove duplicate visits, download the tables of the plugin as an SQL backup, or delete all data and start again.

If something does not work, **Diagnostics** shows the versions of WordPress, PHP, MySQL and the plugin, the state of the tables with the number of visits and sessions, and the debug log, and it can test the tracking.

---

Private code: [wp-visitor-stats-plugin](https://github.com/logicencoder/wp-visitor-stats-plugin)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
