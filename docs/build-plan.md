# Build plan: zero running cost, ready for ads

Date: 2026-12-22. Status: proposed. Replaces the earlier non-commercial version.

## The constraints

The owner decided that the site must be built, cost nothing, and be able to show ads. Ads make it a commercial site, which settles these things:

1. **TMDB is out.** Its free license is non-commercial only. Its data, posters and API are not used anywhere, including tests, so nothing has to be replaced later.
2. **Every source must allow commercial use for free.** Movie of the Night's free plan does.
3. **Hosting moves from GitHub Pages to Cloudflare Pages.** GitHub says Pages is not meant for running an online business. Cloudflare's free plan has unlimited bandwidth.
4. **A domain name is the one likely cost.** See Ads below. Nothing is bought without the owner's decision.

## Stack

| Part | Choice | Cost | Limit to respect |
|---|---|---|---|
| Titles, images, availability, direct links | Streaming Availability API by Movie of the Night | $0 | 1,000 requests/month; visible credit with link |
| Extra TV dates | TVmaze (optional) | $0 | Credit, and share-alike: data built on it must carry the same license |
| Upcoming dates for other platforms | Our own file, `data/releases.yaml` | $0 | Weekly review |
| Daily job | GitHub Actions, Python | $0 for public repos | Schedules pause after 60 days without repo activity |
| Stored data and history | Small private repo, `ottcalendar-data` | $0 | Job writes with a deploy key |
| Website | Astro (static), TypeScript | $0 | None |
| Search | One compact index file, searched in the browser | $0 | Keep small on mobile |
| Hosting | Cloudflare Pages, deployed from Actions | $0 | 20,000 files, 500 builds/month |
| Address | Free `*.pages.dev` address | $0 | Probably not accepted by AdSense |

## How it works

1. Each night the job asks for titles newly added and coming soon, for the US and India, and keeps those in our languages.
2. Leftover requests fill in the older catalog, one language and country at a time.
3. It merges in `data/releases.yaml`. A hand-checked date wins.
4. It checks the data, builds the site and publishes it. If a check fails, yesterday's site stays up.

**Request budget (estimate, to be measured in milestone 1)**

| Use | Requests/month |
|---|---|
| Daily new and upcoming, 2 countries, about 18 a day | 540 |
| Catalog fill, 20 titles per request | 360 (up to 7,200 results) |
| Reserve | 100 |

The job counts its requests and stops at 950. The free plan is one account; we do not open several to get around the limit.

## Data model

- **title**: source id, IMDb id, movie or TV, name, original name, original language, production countries, year, overview, genres, image links
- **season**: title, number, air date
- **availability**: title, country, platform, type (subscription, free, rent, buy), direct link, audio languages, first seen, last seen
- **release**: title or season, country, platform, date, audio languages, status (confirmed, reported, expected, released), source link, last checked

## Pages

| Page | Purpose |
|---|---|
| Home | This week, grouped by day, with language, country, platform and type filters |
| Upcoming | Next 60 days, plus "date not announced" |
| Browse | Full catalog with the same filters |
| Title | Details, where to watch by country, dates with sources |
| Language and platform | Shareable landing pages |
| Weekly picks | Short original write-up of the week, by a person |
| About, Contact, Privacy | Credits, how dates work, corrections, ad and cookie disclosure |

Filter choices live in the URL and are remembered in the browser. No accounts. "Where to watch" links open the title on the platform itself.

## Ads

**Built in from the start, switched off until approved.**

- One `ADS_ENABLED` setting and a publisher ID. Off means no ad code loads at all.
- Reserved spaces, so pages do not jump: one after the first day group on Home and Upcoming, one below "Where to watch" on title pages, one in long lists.
- No pop-ups, no ads beside platform buttons, and always more content than ads. Every space is labelled "Advertisement".
- `ads.txt`, a privacy page, and a Google-certified consent message for visitors in regions that require one.

**What approval depends on**

1. **Domain.** Google asks for a site you own or whose content you can change, so a free address is not ruled out in writing. In practice, a developer who was refused three times reports the same for other free subdomains, including `github.io`. `pages.dev` was not mentioned. Plan on buying a domain, typically $10-15 a year (estimate).
2. **Original value.** Google's policy bars ads on automatically generated content without manual review. A bare listing is at risk, so the reviewed release dates and the weekly write-up are part of the ads plan, not extras.
3. **Google's decision.** Approval and income are not guaranteed.

**Order:** launch free on `pages.dev`, add several weeks of reviewed content, then buy a domain and apply.

## Upcoming dates for free

Movie of the Night covers upcoming titles up to 31 days ahead, but only on Netflix, Prime Video, Apple TV, Disney+, Max and Mubi. **JioHotstar, ZEE5, SonyLIV, Sun NXT, aha and other regional platforms return nothing**, so their dates come from our own list:

1. Once a week, gather announced dates from platform announcements and news reports, recording the fact and a link, never article text.
2. Put them in a pull request against `data/releases.yaml`.
3. The owner reviews and merges it. The site updates on the next build.

Anyone can also report a date through a GitHub issue form.

## Milestones

| # | Milestone | Done when |
|---|---|---|
| 0 | Setup | Accounts made; keys stored as Actions secrets |
| 1 | Data proof | 50-title test and one week's request count for US and India in `docs/coverage-results.md` |
| 2 | Design | Owner picks one of 2-3 home page directions, mobile first, ad spaces shown |
| 3 | Data job | Nightly run works within the request limit, with tests and data checks |
| 4 | Site | All pages work on real data; ad spaces tested on and off |
| 5 | Launch | Live on `pages.dev`; credits and privacy page shown; accessibility and speed checked |
| 6 | Weekly content | Several weeks of reviewed dates and write-ups |
| 7 | Ads | Domain connected, AdSense applied for, then switched on if approved |
| 8 | Expand | More languages and countries, within the request limit |

Milestones 1 and 2 can run side by side. **Milestone 1 is a go/no-go gate:** if coverage is too thin, we change the scope before building.

## v1 size

US and India; Tamil, Telugu, Hindi, Malayalam, Kannada and English. Recent titles first, growing to at most 10,000 titles because of the file limit. The catalog fills over the first months; the request limit makes "everything everywhere" on day one impossible for free.

## Risks

| Risk | Response |
|---|---|
| Sun NXT, aha, Hoichoi and other regional platforms missing from the API | Add their new releases by hand; measure the gap in milestone 1 |
| 1,000 requests is too few | Fewer catalog updates first; then fewer countries. Next plan was $59/month when checked |
| Image rights unclear | The vendor supplies images on the free plan, but the full terms page could not be read. Confirm before launch; the design must also work with no poster |
| AdSense refuses the site | Site still runs free; improve original content, then reapply |
| Vendor changes its free plan | Source kept behind one module |
| Nightly job stops unnoticed | "Last updated" on every page; failure email from GitHub |

## Needed from the owner

1. A free [Movie of the Night developer account](https://developers.movieofthenight.com/), with the key saved in this repo under Settings > Secrets and variables > Actions as `MOTN_API_KEY`. Never in chat or in a file. While there, read the terms for ads and image use.
2. By milestone 3: an empty private repo called `ottcalendar-data`.
3. By milestone 5: a free Cloudflare account.
4. By milestone 7: a decision on buying a domain, and an AdSense account in the owner's name.

A TMDB account is no longer needed.

## Sources

Movie of the Night [pricing](https://www.movieofthenight.com/about/api/pricing), [upcoming support](https://github.com/movieofthenight/streaming-availability-api/blob/main/openapi.yaml), [changes endpoint](https://docs.movieofthenight.com/resource/changes), [India services](https://docs.movieofthenight.com/guide/countries-and-services); [TVmaze license](https://www.tvmaze.com/api); [TMDB FAQ](https://developer.themoviedb.org/docs/faq); [GitHub Pages limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits); [Actions pricing](https://resources.github.com/actions/2026-pricing-changes-for-github-actions/); Cloudflare Pages [limits](https://developers.cloudflare.com/pages/platform/limits) and [plans](https://www.cloudflare.com/en-au/developer-platform/pages); AdSense [site check](https://support.google.com/adsense/answer/9130038?hl=en), [generated content policy](https://support.google.com/publisherpolicies/answer/11112688), [free subdomain report](https://dev.to/morinaga/why-google-adsense-will-not-approve-a-vercelapp-site-110b)
