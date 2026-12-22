# Data sources (draft)

Checked 2026-12-22 from public pages. No API has been called yet. Items marked "verify" were not confirmed on the vendor's own page.

## Finding

No single source reviewed is confirmed to cover everything. Metadata and "where to watch now" can be bought or licensed. **Upcoming dates on regional Indian platforms are the gap**, and they are the core of a release calendar.

## Comparison

| | TMDB | Streaming Availability API (Movie of the Night) | Watchmode | JustWatch partner API |
|---|---|---|---|---|
| Best for | Titles, posters, cast, original language | Deep links, new, upcoming and expiring titles | Release dates and leaving dates | Broadest India provider list |
| Free tier | Non-commercial, with attribution | 1,000 requests/month, commercial use allowed | 2,500 credits/month, non-commercial, up to 3 countries, no release dates | None found |
| Paid | Commercial agreement needed; $149/month reported by third parties (verify) | $59 (20k requests), $99 (100k), $299 (500k) per month. Other pages show $49 for 25k (verify) | $349 (40k credits), $599 (100k) per month | By contract |
| Upcoming dates | Not a streaming calendar | Up to 31 days ahead, on Netflix, Prime Video, Apple TV, Disney+, Max and Mubi only | Paid plans; India coverage not confirmed | Site shows upcoming titles; API not confirmed |
| Storage | Up to 6 months | As long as needed | Paid: while subscribed. Free: 30 days | By contract |
| Attribution | Required | Required for public data | Not on paid plans, per pricing page | Branded links required |

Images: Watchmode does not license posters, so they must come from elsewhere.

## India platform coverage

| Platform | Movie of the Night | Watchmode | JustWatch India site |
|---|---|---|---|
| Netflix, Prime Video | Yes | Yes | Yes |
| JioHotstar | Yes | Yes, as "Hotstar" | Yes |
| ZEE5, SonyLIV | Yes | Yes | Yes |
| Sun NXT | **No** | Yes | Yes |
| Lionsgate Play | No | Prime add-on "Lionsgate+" only | Yes |
| Hoichoi | No | Not found | Yes |
| aha | No | Not found | Not confirmed |
| ManoramaMAX | No | Not found | Not confirmed |
| ETV Win, Saina Play | Not checked | Not found | Not confirmed |

TMDB's watch-provider data comes from JustWatch, so TMDB may be the cheapest route to Sun NXT and similar services. That is the first thing to test.

## Decision

2026-12-22: everything must be free and the site will show ads, so v1 uses **Movie of the Night's free plan plus our own release-date table**. TMDB is free only for non-commercial use, so it is out, as are paid plans. Upcoming titles in Movie of the Night cover only Netflix, Prime Video, Apple TV, Disney+, Max and Mubi. The [build plan](build-plan.md) replaces the recommendation below where they differ.

## Earlier recommendation

1. **TMDB** for metadata, posters and current availability.
2. **Our own daily snapshot** of availability. Comparing days tells us what was newly added. Stored TMDB data must respect the 6-month limit.
3. **Our own release-date table** for upcoming titles. A person approves each entry, with a link to the platform announcement or report.
4. **Movie of the Night** as an optional add-on for deep links and upcoming titles on the big platforms.

Hold off on Watchmode's $349 plan unless the test shows its India release dates are strong.

Do not scrape JustWatch or use its unofficial API: its published notice prohibits commercial use.

## Coverage test

About 50 titles: 8 each in Tamil, Telugu, Hindi, Malayalam, Kannada and English, plus 2 regional exclusives. Mix movies and series, recent and upcoming, large and regional platforms.

For each source, record for US and India: title found, platform correct, date present and correct, original and audio languages correct.

| Measure | Proposed pass mark |
|---|---|
| Title found | 95% |
| Current platform correct | 90% |
| Upcoming date present and correct | 70%; below this, the hand-checked table is essential |

Needed: a free Movie of the Night key, created by the owner. The other sources are no longer part of the test.

## Questions for vendors (only if the budget changes)

- TMDB: commercial price, and whether watch-provider data is included.
- Watchmode: do release dates cover India, and how far ahead?

## Sources

- TMDB: [FAQ](https://developer.themoviedb.org/docs/faq), [terms](https://themoviedb.org/api-terms-of-use) (read as a search extract only), [provider data origin](https://www.themoviedb.org/talk/633e6e73fb8346007936fb52), [reported commercial price](https://api.market/blog/sleeyax/entertainment/best-movie-apis)
- Movie of the Night: [pricing](https://www.movieofthenight.com/about/api/pricing), [countries and services](https://docs.movieofthenight.com/guide/countries-and-services)
- Watchmode: [plans](https://api.watchmode.com/), [service list](https://api.watchmode.com/llms-full.txt), [terms](https://api.watchmode.com/tc)
- JustWatch: [partner docs](https://apis.justwatch.com/docs/api), [India movies](https://www.justwatch.com/in/movies), [unofficial API notice](https://github.com/dewey/api)
