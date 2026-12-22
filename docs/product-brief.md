# Product brief (draft)

Date: 2026-12-22

## Goal (from the owner)

Catalog movies and TV shows across OTT providers, by language and country, so people can find what is releasing and which platform it is on.

## Proposed scope

Everything below is a proposal, not a confirmed requirement.

**Primary user:** someone who watches in more than one language, across several subscriptions, possibly outside the country the title comes from. Example: a Tamil and Telugu viewer in the US.

**Main jobs**

1. What is new this week in my languages, on my platforms?
2. What is coming, and on what date?
3. Where can I watch a given title in my country?

### In v1

- Release calendar: week and list views
- Filters: language, country, platform, movie or TV
- Title page: synopsis, languages, platforms by country, release date and its source
- Search
- Platform and language landing pages

### Not in v1

- Accounts, watchlists and alerts
- Reviews and ratings of our own
- Rent or buy price comparison
- Native mobile apps

## Rules the product needs

- **Availability is per country.** The same title can be on different platforms, on different dates, in the US and India.
- **Original language and audio language are separate fields.** Indian titles often stream in several dubbed languages. The language filter should say which one it matches.
- **Every date has a status:** confirmed, reported, expected or released, plus a source link and a last-checked time.
- **A series releases by season or episode,** not once.

## Decisions made

- 2026-12-22: The project will be built, and everything must be free of cost. See the [build plan](build-plan.md).
- 2026-12-22: The site must be able to show ads. That makes it commercial, so TMDB's free data cannot be used.

## Open decisions

| # | Decision | Working assumption |
|---|---|---|
| 1 | First countries | US and India |
| 2 | First languages | Tamil, Telugu, Hindi, Malayalam, Kannada, English |
| 3 | Lead with calendar or catalog? | Calendar first, searchable catalog behind it |
| 4 | Who approves upcoming dates each week? | Owner, by reviewing a pull request |
| 5 | Name | An iOS app called "OTT Calendar" already exists; see similar sites |

The owner has asked for this project before. That earlier request was not available when this was written, so any requirements in it still need to be added.
