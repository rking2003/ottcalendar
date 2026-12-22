# Build plan: zero-cost version

Date: 2026-12-22. Status: proposed.

## The constraint

The owner decided the project must be built and must cost nothing. That settles three things:

1. **It is a non-commercial site.** TMDB is free only for non-commercial use. No ads, affiliate links, or paid features. Adding any of them later means a TMDB commercial agreement first.
2. **No paid data.** Watchmode's release dates and Movie of the Night's paid plans are out.
3. **No server or database to pay for.** The site is static files, rebuilt daily.

## Stack

| Part | Choice | Cost | Limit to respect |
|---|---|---|---|
| Titles, posters, availability | TMDB API (availability comes from JustWatch) | $0 | Non-commercial; credit TMDB and JustWatch; keep data no longer than 6 months |
| Upcoming dates | TMDB digital and TV dates, plus our own file, `data/releases.yaml` | $0 | Needs weekly review |
| Daily job | GitHub Actions, Python | $0 for public repos | Schedules pause after 60 days without repo activity |
| First-seen history | Small private repo, `ottcalendar-data` | $0 | Keeps TMDB-derived data out of the public repo; job writes with a deploy key |
| Website | Astro (static), TypeScript | $0 | None |
| Search | Pagefind, runs in the browser | $0 | Index counts toward site size |
| Hosting | GitHub Pages | $0 | 1 GB site, 100 GB traffic/month (soft), 10-minute deploy |
| Address | `rking2003.github.io/ottcalendar` | $0 | A custom domain would cost money, so none |

If the site outgrows Pages, move the same static files to another free host.

## How it works

1. Each night the job asks TMDB for titles in each language, for each country.
2. It compares availability with the previous day. A title newly on a platform gets a "first seen" date.
3. It merges in `data/releases.yaml`. A hand-checked date wins over a TMDB date.
4. It checks the data, builds the site and publishes it. If a check fails, yesterday's site stays up.

"First seen" is when we noticed a title, not always the official date. The site labels it that way. On day one there is no history, so "new this week" depends on known release dates until the job has run for a week.

## Data model

- **title**: TMDB id, movie or TV, name, original name, original language, production countries, year, overview, genres, poster path
- **season**: title, number, air date
- **availability**: title, country, platform, type (subscription, free, ads, rent, buy), first seen, last seen
- **release**: title or season, country, platform, date, audio languages, status (confirmed, reported, expected, released), source link, last checked

## Pages

| Page | Purpose |
|---|---|
| Home | This week, grouped by day, with language, country, platform and type filters |
| Upcoming | Next 60 days, plus "date not announced" |
| Browse | Full catalog with the same filters |
| Title | Details, where to watch by country, dates with sources |
| Language and platform | Shareable landing pages |
| About | Credits, how dates work, how to report a mistake |

Filter choices live in the URL and are remembered in the browser. No accounts. "Where to watch" links go to the title's TMDB watch page, because TMDB does not supply direct platform links.

## Upcoming dates for free

This is the weakest part of a zero-cost build, so it gets its own process:

1. Once a week, gather announced dates from platform announcements and news reports, recording the fact and a link, never article text.
2. Put them in a pull request against `data/releases.yaml`.
3. The owner reviews and merges it. The site updates on the next build.

Anyone can also report a date through a GitHub issue form.

## Milestones

Each one ends with something that can be checked.

| # | Milestone | Done when |
|---|---|---|
| 0 | Setup | TMDB key stored as an Actions secret; Pages switched on |
| 1 | Data proof | 50-title test run on US and India; results in `docs/coverage-results.md` |
| 2 | Design | Owner picks one of 2-3 home page directions, mobile first |
| 3 | Data job | Nightly run works for v1 languages, with tests and data checks |
| 4 | Site | All pages work on real data, on phone and desktop |
| 5 | Launch | Public link live; credits shown; accessibility and speed checked |
| 6 | Weekly dates | First reviewed batch merged |
| 7 | Expand | More languages and countries, within site-size limits |

Milestones 1 and 2 can run side by side. **Milestone 1 is a go/no-go gate:** if TMDB misses too many regional platforms, we change the scope before building the site.

## v1 size

US and India; Tamil, Telugu, Hindi, Malayalam, Kannada and English. Cap at about 10,000 titles, newest and most popular first. At an assumed 30 KB per page that is about 300 MB, inside the 1 GB limit; posters load from TMDB. "All movies, all platforms, all countries" is the direction, reached by adding languages and countries in milestone 7.

## Risks

| Risk | Response |
|---|---|
| Regional platforms missing (aha, ManoramaMAX, ETV Win) | Measure in milestone 1; fill new releases by hand |
| Upcoming dates thin or wrong | Weekly review, status label and source on every date |
| Dubbed languages missing from TMDB | Filter by original language in v1; record audio languages for hand-checked entries |
| Nightly job stops unnoticed | "Last updated" on every page; failure email from GitHub |
| TMDB changes its terms | Data source kept behind one module so it can be replaced |

## Needed from the owner

1. A free TMDB account and API key (choose non-commercial use), saved in this repo under Settings > Secrets and variables > Actions as `TMDB_TOKEN`. Never in chat or in a file.
2. GitHub Pages turned on, source set to GitHub Actions.
3. An empty private repo called `ottcalendar-data` (needed by milestone 3).
4. Requirements from the earlier request, if they differ from this plan.

## Sources

[GitHub Pages limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits), [Actions billing](https://docs.github.com/billing/managing-billing-for-your-products/managing-billing-for-github-actions), [Actions pricing 2026](https://resources.github.com/actions/2026-pricing-changes-for-github-actions/), [TMDB FAQ](https://developer.themoviedb.org/docs/faq), [TMDB release types](https://developer.themoviedb.org/reference/movie-release-dates), [TMDB watch providers](https://developer.themoviedb.org/reference/movie-watch-providers)
