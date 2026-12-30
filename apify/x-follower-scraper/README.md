**English** ·
[Español](https://github.com/Xquik-dev/x-twitter-scraper/blob/master/apify/x-follower-scraper/README.es.md)
·
[Türkçe](https://github.com/Xquik-dev/x-twitter-scraper/blob/master/apify/x-follower-scraper/README.tr.md)
·
[简体中文](https://github.com/Xquik-dev/x-twitter-scraper/blob/master/apify/x-follower-scraper/README.zh-CN.md)
·
[日本語](https://github.com/Xquik-dev/x-twitter-scraper/blob/master/apify/x-follower-scraper/README.ja.md)
·
[한국어](https://github.com/Xquik-dev/x-twitter-scraper/blob/master/apify/x-follower-scraper/README.ko.md)
·
[Deutsch](https://github.com/Xquik-dev/x-twitter-scraper/blob/master/apify/x-follower-scraper/README.de.md)
·
[Français](https://github.com/Xquik-dev/x-twitter-scraper/blob/master/apify/x-follower-scraper/README.fr.md)
·
[Italiano](https://github.com/Xquik-dev/x-twitter-scraper/blob/master/apify/x-follower-scraper/README.it.md)

Xquik requires a [paid Apify plan](https://apify.com/pricing). Free-plan runs
return only a notice and 0 scraped or generated items.

[![Framer connects Xquik MCP to coding agents](https://img.youtube.com/vi/4UOSpoOoC3Y/maxresdefault.jpg)](https://youtu.be/4UOSpoOoC3Y?t=367)\
[Watch how Framer uses Xquik scrapers](https://youtu.be/4UOSpoOoC3Y?t=367)
with Claude Code, Codex, Cursor & more, from 6:07.

Xquik is the world's fastest & cheapest X (Twitter) scraper service with the
most complete X data. Xquik's X (Twitter) Follower Scraper collects followers,
following, list members, subscribers & community members. Public benchmarks show
it is the cheapest & fastest of 5 follower Actors. Filtered by follower count,
it's 39 to 273 times cheaper per useful profile. Its full rows carry 1.6x the
median Actor's fields, as the [benchmark below](#benchmark) shows. Most other
Apify Actors charge before filtering or deduplicating. Xquik charges only for
delivered, unique, filter-matching results.

Export a Twitter followers list or any Twitter following list in bulk. Also
collect verified followers, List members, List subscribers & Community members.
Scrape Twitter followers **from $0.00015 per delivered profile**. Apify bills
platform usage separately. You need no X account, & Xquik adds no start or query
fee.

> Xquik is an independent third-party service. Not affiliated with X Corp.
> "Twitter" and "X" are trademarks of X Corp.

## What does X (Twitter) Follower Scraper do?

Xquik's X (Twitter) Follower Scraper returns available public profile data for
followers, following, Lists & Communities. Each row names its source target &
relation.

### Use cases

- Enrich leads & build research datasets from follower profiles.
- Export competitor followers for lead research.
- Compare audiences across your account, competitors & public figures.
- Filter by follower count & verification to find matching profiles.
- Export X Community members.
- Build public social-network datasets for research.
- Segment follower bases by bio keyword, location, or profile type.

## Why use X (Twitter) Follower Scraper?

- **Cheapest filtered follower lists.** The 2026-10-15 [benchmark](#benchmark)
  kept NASA followers with 1,000+ followers. The 4 other Actors billed every
  profile they read. They cost 39 to 273 times more per useful profile.
- **2.6x faster follower exports.** In the [benchmark](#benchmark), it read
  1,000 followers 2.6x faster than 4 other Actors.
- **1.6x the fields per profile.** Its median full row had 39 fields in the
  [benchmark](#benchmark). That is 1.6x the median of the other Actors.
- **See audience overlap.** Merge mode gives 1 row per profile, with each source
  it matched. Sort by `overlapCount` to find shared followers.
- **Check who follows whom.** List accounts in `followCheckSources` &
  `followCheckTargets`. Each row holds `isFollowing` & `isFollowedBy` for 1
  pair.
- **Every audience in 1 run.** Give handles, IDs, URLs or short paths. Read
  followers, following, List members, Community members, affiliates or
  subscriptions.
- **Find the right profiles.** Filter by followers, posts, account age,
  verification, bio, location & published email.

### Complete results

- Follower & following exports return full lists.
- Verified follower exports return full lists too.
- Each answer holds the fullest data X has for it.

### Accurate rows

- Every ID in a row stays exact.
- Verified badges match what `x.com` shows.
- Rows hold public data only.
- Ads & promoted entries never reach your rows.

### Fresh data

- Reads keep working when X ships changes.

### Speed

- One slow page doesn't hold up your run.
- Actors read many handles, posts & queries at once.
- Reads finish the moment their rows arrive.
- Stalled Actor calls recover on their own.

### Fair billing

- Bad input costs nothing & tells you what to fix.
- Actors charge only for delivered, unique, matching rows.
- A profile shared by several targets is billed once.
- A restarted run never charges twice.
- Runs stay within your spend cap & still write their diagnostics.
- Tweet, reply & follower run reports estimate what the run cost.
- Small runs end with a tip that cuts cost.

### Reliability

- A one-off error doesn't fail your run.
- A deadline returns the rows already found, with diagnostics.
- Actors ride out short Xquik outages.
- Actor runs survive restarts without repeats.
- One bad row doesn't sink a batch.
- Stopped runs keep their rows & their report.
- A run that can't start still explains itself.
- Support can see exactly what a request or run returned.

### Built for agents

- Actors accept input written for other Actors.
- Scraper datasets describe every field.
- Every run says why it ended & whether to retry.

### Rich data

- Short links resolve, & list rows can carry full profiles.

### Quality checks

- Every field X shows is served, left out on purpose or proven absent.
- Xquik tests every read live against X.

## What data can X (Twitter) Follower Scraper extract?

| Field                    | Description                                             |
| ------------------------ | ------------------------------------------------------- |
| `id`                     | Numeric X (Twitter) user ID                             |
| `username`               | Handle (without `@`)                                    |
| `name`                   | Display name                                            |
| `description`            | Bio text                                                |
| `followers`              | Follower count                                          |
| `following`              | Following count                                         |
| `statusesCount`          | Total tweets posted                                     |
| `mediaCount`             | Total media uploaded                                    |
| `favouritesCount`        | Total likes given                                       |
| `verified`               | Combined public Blue or legacy verified flag            |
| `verifiedType`           | `blue`, `business`, `government`, or `none`             |
| `location`               | Self-reported location                                  |
| `url`                    | Website URL from profile                                |
| `email`                  | First email the profile publishes                       |
| `contactInfo`            | Emails, phones & links the profile publishes            |
| `profilePicture`         | Avatar URL at 48 px                                     |
| `profilePictureOriginal` | The same avatar at full size, to download               |
| `coverPicture`           | Banner URL                                              |
| `createdAt`              | Account creation timestamp string from X                |
| `sourceTarget`           | Handle / ID you scraped this profile from               |
| `sourceRelation`         | Relation, such as `followers` or `list_members`         |
| `sourceUrl`              | Exact URL the profile was discovered on                 |
| `sourceTargets`          | All targets that matched this profile in merge mode     |
| `sourceRelations`        | All relations that matched this profile in merge mode   |
| `sourceUrls`             | All source URLs that matched this profile in merge mode |
| `overlapCount`           | Number of matching relation-target pairs in merge mode  |
| `resultType`             | Row type in full and raw output modes                   |
| `raw`                    | Safe source profile before Actor-specific formatting    |

Rows carry public profile fields for identity, counts, verification,
availability, affiliates, professional data & biographies. Source attribution,
entities & pinned tweet IDs remain available. See OpenAPI for the exact fields.

Set `outputMode: "raw"` or `includeRaw: true` to add a `raw` field. It holds a
safe copy of the source profile. Compact mode is the default.

Set `outputMode: "full"` for the most data per row. Rows also carry up to 13
extra profile fields that X sends in follower & following lists, such as
`listedCount`, `defaultProfileImage` & `advertiserAccountType`. Full rows put
them at the end. Compact rows stay smaller & cost less to store.

`verifiedOnly` accepts public Blue & legacy verified profiles. A profile counts
as verified when any of X's verification flags says so. `blueVerifiedOnly` keeps
the profiles X marks as blue verified. X marks many business & government
accounts blue too. Set `verifiedType` to keep 1 badge type.

Rows never include viewer-only state. Xquik removes follow, block, mute, DM,
notification & similar viewer flags. Raw output drops them too.

## How do I use X (Twitter) Follower Scraper to scrape follower data?

1. Open Xquik's X (Twitter) Follower Scraper in Apify Console.
2. Add profile, List or Community URLs, X (Twitter) handles or numeric IDs.
3. Pick a relation, such as `followers` or `verified_followers`.
4. Set `maxItems` & any profile filters.
5. Start the run.
6. Export the dataset as JSON, CSV, Excel or HTML.

Each input below is complete & covers a common job. Pick the one that fits your
data.

### Paste profile or list URLs

Paste profile, List or Community URLs. Each URL sets the relation to scrape.

```json
{
  "startUrls": [
    { "url": "https://x.com/nasa/followers" },
    { "url": "https://x.com/spacex/verified_followers" },
    { "url": "https://x.com/elonmusk/following" },
    { "url": "https://x.com/i/lists/1748648376080666720/members" },
    { "url": "https://x.com/i/communities/1493446837214187523/members" }
  ],
  "maxItems": 5000
}
```

### Bulk handles

`twitterHandles` is shorthand for many `/<handle>/followers` targets. Handles
work with or without `@`.

```json
{
  "twitterHandles": ["elonmusk", "nasa", "openai"],
  "relation": "followers",
  "maxItems": 1000
}
```

`relation` sets what to scrape for every handle. Use `followers`, `following` or
`verified_followers`.

Use `follower_ids` or `following_ids` when you need user IDs only. Each row
holds 1 user ID, its source target & its relation. Profile filters need profile
fields, so leave them empty for these 2 relations.

Use `affiliates` for the accounts an organization lists as its affiliates, such
as a company's staff & products. Each row is a full profile. An account without
affiliates returns no rows.

Use `subscriptions` for the creators an account subscribes to. An account that
hides its subscriptions returns no rows.

Use `similar` for the profiles X suggests as similar to an account. Each row is
a full profile. X returns a short set of accounts & can change it between runs.

The same input also accepts `username`, `usernames` & `user_names` as aliases.

### Multi-relation runs

Set `relations` to read several relations for the same handles.

```json
{
  "usernames": ["nasa"],
  "relations": ["followers", "following"],
  "maxItems": 1000
}
```

Booleans such as `getFollowers`, `getFollowing`, `getVerifiedFollowers`,
`getListMembers`, `getListFollowers` & `getCommunityMembers` also work.

### Scrape by numeric user, list, or community IDs

```json
{
  "userIds": ["44196397"],
  "listIds": ["1748648376080666720"],
  "communityIds": ["1493446837214187523"],
  "relation": "followers",
  "maxItemsPerTarget": 500,
  "maxItems": 1500
}
```

Numeric user IDs also accept the `twitterUserIds` & `user_ids` aliases.

`relation` applies to numeric user IDs. List IDs default to members. Community
IDs always use members. `maxItemsPerTarget` keeps the first large target from
using up `maxItems`.

### Filter before you pay

Add filters so only matching profiles enter your dataset.

```json
{
  "twitterHandles": ["openai"],
  "relation": "followers",
  "minFollowers": 1000,
  "verifiedOnly": true,
  "verifiedType": "business",
  "minStatuses": 100,
  "usernameContains": "ai",
  "bioContains": "founder, CEO",
  "locationContains": "San Francisco",
  "maxItems": 500
}
```

The Actor may inspect more profiles than it writes. You pay only for rows that
pass every filter & enter your dataset. The last status of a filtered run says
how many profiles it checked & how many passed. A filtered run stops at 100,000
scanned profiles a list by default. Set `maxScan` to read fewer or more.

Separate `bioContains` alternatives with commas or new lines. A profile passes
when its bio contains any supplied term. Matching ignores case.

### Find audience overlap

Use merge mode to compare competitors, lists, communities, or relation types.

```json
{
  "twitterHandles": ["openai", "anthropicai", "GoogleDeepMind"],
  "relation": "followers",
  "dedupeMode": "merge",
  "maxItemsPerTarget": 5000,
  "maxItems": 15000
}
```

The output has 1 row per unique profile. Shared profiles include
`sourceTargets`, `sourceRelations`, `sourceUrls`, `sourceTargetKeys` &
`overlapCount`. Sort by `overlapCount` or export the rows to CSV. Rows follow
your target order. Keep `maxItems` high enough for every target to add rows.
When `maxItems` ends a run early, the profiles it keeps can change between runs.
Use `maxItemsPerTarget` to set the depth for each account.

### Check who follows whom

List source & target accounts to check follows between them.

```json
{
  "followCheckSources": ["elonmusk", "@nasa"],
  "followCheckTargets": ["spacex", "https://x.com/i/user/11348282"]
}
```

The run checks each source against each target, so this input makes 4 checks.
Each check is 1 row & 1 result, at the profile price. A row holds `isFollowing`
(the source follows the target) & `isFollowedBy` (the target follows back), with
both accounts' `sourceUsername`, `sourceId`, `targetUsername` & `targetId`.
Accounts take user IDs, usernames with or without `@`, or profile URLs. A number
is a user ID. The Follow checks view lists these rows.

X's public follow lists do not settle every check. That can happen when an
account is protected or follows over about 10,000 others. Such a check gives no
row & no charge. The run reads the other checks, & the run status counts the
ones it skipped.

### Accepted URL shapes

| URL                                         | Relation                     |
| ------------------------------------------- | ---------------------------- |
| `https://x.com/<handle>/followers`          | `followers`                  |
| `https://x.com/<handle>/verified_followers` | `verified_followers`         |
| `https://x.com/<handle>/following`          | `following`                  |
| `https://x.com/<handle>/affiliates`         | `affiliates`                 |
| `https://x.com/<handle>`                    | `relation`, else `followers` |
| `https://x.com/i/lists/<id>/members`        | `list_members`               |
| `https://x.com/i/lists/<id>/followers`      | `list_followers`             |
| `https://x.com/i/lists/<id>`                | `list_members`               |
| `https://x.com/i/communities/<id>/members`  | `community_members`          |
| `https://x.com/i/communities/<id>`          | `community_members`          |
| `<handle>/followers`                        | `followers`                  |
| `<handle>/following`                        | `following`                  |
| `<handle>/verified_followers`               | `verified_followers`         |
| `<handle>/affiliates`                       | `affiliates`                 |
| `lists/<id>/members`                        | `list_members`               |
| `lists/<id>/followers`                      | `list_followers`             |
| `communities/<id>/members`                  | `community_members`          |

`twitter.com` & `mobile.twitter.com` URLs work everywhere too. URLs without
`https://`, such as `x.com/nasa`, also work.

## Task examples

Choose from 50 public tasks. Each has a bounded input & a matching dataset view.
Every task opens with a real audience or filter. Edit it before you run it.

- [Discover AI builders in OpenAI followers](https://apify.com/xquik/x-follower-scraper/examples/discover-ai-builders-in-openai-followers)
- [Build an X audience dataset for AI agents](https://apify.com/xquik/x-follower-scraper/examples/build-agent-ready-x-audience-dataset)
- [Collect X audience data for RAG](https://apify.com/xquik/x-follower-scraper/examples/collect-x-audience-data-for-rag)
- [Find AI SEO practitioners on X](https://apify.com/xquik/x-follower-scraper/examples/find-ai-seo-practitioners-on-x)
- [Check who follows who on Twitter](https://apify.com/xquik/x-follower-scraper/examples/check-who-follows-who-on-twitter)
- [Export Twitter followers to CSV](https://apify.com/xquik/x-follower-scraper/examples/export-twitter-followers-to-csv)
- [Analyze competitor follower overlap](https://apify.com/xquik/x-follower-scraper/examples/analyze-competitor-follower-overlap)
- [Find micro-influencers in Twitter followers](https://apify.com/xquik/x-follower-scraper/examples/find-micro-influencers-in-followers)
- [Export curated X (Twitter) list members](https://apify.com/xquik/x-follower-scraper/examples/export-curated-twitter-list-members)
- [Analyze public X Community members](https://apify.com/xquik/x-follower-scraper/examples/analyze-public-x-community-members)
- [Collect Community members for AI agents](https://apify.com/xquik/x-follower-scraper/examples/collect-community-members-for-ai-agents)
- [Create repeatable Twitter follower snapshots](https://apify.com/xquik/x-follower-scraper/examples/create-repeatable-follower-snapshots)

## How much does it cost to scrape Twitter followers?

Xquik's X (Twitter) Follower Scraper costs $0.00015 per delivered profile. Apify
bills your platform usage separately. Xquik applies one charge per delivered
data row. You need no separate Xquik subscription, & Xquik adds no start fee.
Starts, targets & relation selection add no separate query charge. A follow
check is 1 row at the same price.

For more volume, [pick an Apify plan](https://apify.com/pricing) with more
prepaid usage.

One run can read many targets. Filters & duplicate removal run before billing.
Caps, deduplication & billing stay exact across them.

- Filters run before a profile enters your dataset, so filtered rows cost
  nothing.
- Number filters are `minFollowers`, `maxFollowers`, `minFollowing`,
  `maxFollowing`, `minStatuses`, `maxStatuses` & `minAccountAgeDays`.
- Profile filters are `verifiedOnly`, `blueVerifiedOnly`, `verifiedType`,
  `bioContains`, `locationContains`, `usernameContains`, `hasWebsite` &
  `hasLocation`.
- Email filters are `hasEmail`, `businessEmailOnly` & `emailDomains`. They keep
  rows whose profile publishes an email.
- The Actor removes repeats across targets before writing. Set
  `dedupeAcrossTargets: false` to keep them.
- Xquik never bills rows the dataset rejects.
- Diagnostics are free in the `diagnostics` output.
- No-input, invalid-input & zero-output runs write 1 actionable record to the
  free `diagnostics` output.

A run that hits a problem, or a large run, also writes a `run-report` record.
Its `estimatedChargeUsd` uses the live pay-per-event price Apify exposes to the
Actor. A small run that goes well skips it & saves Apify usage. Turn on
`alwaysSaveRunRecords` to write it on every run.

## Benchmark

Xquik's X (Twitter) Follower Scraper beat 4 other follower Actors on cost &
speed. With a follower count filter, the others billed every profile they read.
They cost 39 to 273 times more per useful profile.

### Followers with a follower count filter

Every Actor read followers of NASA with 1,000+ followers each. Xquik's runs
asked for 100. The other Actors can't filter by follower count, so they read 500
followers. Their cost counts every row they billed. Xquik was 2.1x faster. A
useful profile is unique with 1,000+ followers.

- `xquik/x-follower-scraper` delivered 100 useful profiles at $0.000164 per
  useful profile, 1.8 per second & 42 fields per row.
  [View run](https://console.apify.com/view/runs/1fwV7snd3rgaoCZHk)
- `xquik/x-follower-scraper` delivered 100 useful profiles at $0.000163 per
  useful profile, 2.0 per second & 42 fields per row.
  [View run](https://console.apify.com/view/runs/XkqZiTmkhgkPH6327)
- `xquik/x-follower-scraper` delivered 100 useful profiles at $0.000165 per
  useful profile, 1.6 per second & 42 fields per row.
  [View run](https://console.apify.com/view/runs/ixl6hzcwfVxPM3sRu)
- `xquik/x-follower-scraper` delivered 100 useful profiles at $0.000163 per
  useful profile, 1.9 per second & 42 fields per row.
  [View run](https://console.apify.com/view/runs/5QFbBNlUpUP2pemWh)
- `api-ninja/x-twitter-followers-scraper` delivered 22 useful profiles at
  $0.006364 per useful profile, 0.3 per second & 8 fields per row.
  [View run](https://console.apify.com/view/runs/aes6bNAOWXiofbNSd)
- `altimis/scweet` delivered 22 useful profiles at $0.007091 per useful profile,
  0.1 per second & 21 fields per row.
  [View run](https://console.apify.com/view/runs/5OGUfY0cyLetRcTDC)
- `apidojo/twitter-user-scraper` delivered 23 useful profiles at $0.008330 per
  useful profile, 0.9 per second & 25 fields per row.
  [View run](https://console.apify.com/view/runs/IXmW8b1si3G31HOF6)
- `kaitoeasyapi/premium-x-follower-scraper-following-data` delivered 2 useful
  profiles at $0.045000 per useful profile, 0.2 per second & 48 fields per row.
  [View run](https://console.apify.com/view/runs/5PVHCt3uaoFfMY2KU)

### Followers of NASA, SpaceX & esa

Every Actor read 1,000 followers of NASA, SpaceX & esa. Xquik was 2.6x faster at
the lowest cost per useful profile. Its median full row had 39 fields, 1.6x the
median of the others. Runs at 18:17 & 20:20 UTC delivered 51.4 to 76.5 useful
profiles per second. Its September runs reached 77.9 & 100.0. A useful profile
is unique & 30+ days old. It has 1+ follower & 1+ post.

- `xquik/x-follower-scraper` delivered 1,000 useful profiles at $0.000155 per
  useful profile, 72.9 per second & 39 fields per row.
  [View run](https://console.apify.com/view/runs/tmCrNYIOtaFcP1QGw)
- `xquik/x-follower-scraper` delivered 1,000 useful profiles at $0.000155 per
  useful profile, 58.9 per second & 39 fields per row.
  [View run](https://console.apify.com/view/runs/ge6n1Bc3uDNITzTkL)
- `xquik/x-follower-scraper` delivered 1,000 useful profiles at $0.000155 per
  useful profile, 76.5 per second & 39 fields per row.
  [View run](https://console.apify.com/view/runs/MxjD0zdsTQm6FiBDR)
- `xquik/x-follower-scraper` delivered 1,000 useful profiles at $0.000155 per
  useful profile, 72.6 per second & 39 fields per row.
  [View run](https://console.apify.com/view/runs/3NTZsXGl5T8IVQz71)
- `xquik/x-follower-scraper` delivered 1,000 useful profiles at $0.000155 per
  useful profile, 73.1 per second & 39 fields per row.
  [View run](https://console.apify.com/view/runs/jQjw6MB3jAD9pMBh8)
- `xquik/x-follower-scraper` delivered 1,000 useful profiles at $0.000155 per
  useful profile, 62.8 per second & 39 fields per row.
  [View run](https://console.apify.com/view/runs/g1Z6Pm64Hra4Se7Ch)
- `xquik/x-follower-scraper` delivered 1,000 useful profiles at $0.000155 per
  useful profile, 51.4 per second & 39 fields per row.
  [View run](https://console.apify.com/view/runs/fBGDfoZAm1CamIY49)
- `xquik/x-follower-scraper` delivered 1,000 useful profiles at $0.000155 per
  useful profile, 57.0 per second & 39 fields per row.
  [View run](https://console.apify.com/view/runs/MQWzQabAX1dy6jYYr)
- `kaitoeasyapi/premium-x-follower-scraper-following-data` delivered 347 useful
  profiles at $0.000519 per useful profile, 25.6 per second & 48 fields per row.
  [View run](https://console.apify.com/view/runs/FAVT3YDzrb1ARJnKC)
- `kaitoeasyapi/premium-x-follower-scraper-following-data` delivered 337 useful
  profiles at $0.000534 per useful profile, 25.2 per second & 48 fields per row.
  [View run](https://console.apify.com/view/runs/N12VE79E0KPndwaX4)
- `api-ninja/x-twitter-followers-scraper` delivered 418 useful profiles at
  $0.000687 per useful profile, 5.5 per second & 8 fields per row.
  [View run](https://console.apify.com/view/runs/VubKrZpDJ7vTtaggf)
- `altimis/scweet` delivered 306 useful profiles at $0.001000 per useful
  profile, 15.9 per second & 21 fields per row.
  [View run](https://console.apify.com/view/runs/X5t2sCi6GOyKePkEG)
- `apidojo/twitter-user-scraper` delivered 314 useful profiles at $0.001194 per
  useful profile, 16.6 per second & 25 fields per row.
  [View run](https://console.apify.com/view/runs/tZaM1KGNutasbPJNE)

All runs took place on 2026-10-15 on the Bronze tier. Cost is the customer's
total spend per useful result. Ours includes the Apify usage our customers pay.
Fields per row is the median count of non-empty fields. That count includes
nested fields, & a list counts as 1. Open a run for its input, log & dataset.

## Input

The Input tab lists every option. Add at least 1 of `startUrls`,
`twitterHandles`, `userIds`, `listIds` or `communityIds`, or both
`followCheckSources` & `followCheckTargets`. Their documented aliases count too.
Every other field is optional.

Try these inputs.

- Add a competitor handle to `twitterHandles` with `relation: "followers"`.
- Paste `https://x.com/<handle>/verified_followers` into Start URLs for verified
  profiles.
- Paste a list URL into Start URLs to audit its members.
- Add 2+ handles. A shared profile appears once, under the target that returns
  it first. That target can change between runs. Use `dedupeMode: "merge"` for 1
  stable row with every matching target. Set `dedupeAcrossTargets: false` to
  keep 1 row per target.

### Console & API input

The Console form has these controls.

- The Start URLs field accepts URL strings or `{ "url": "..." }` objects. Its
  JSON editor keeps both API formats.
- Relation, Output Mode & Dedupe Mode are select lists with fixed choices.
- Relations is a multi-select list for multi-relation runs.
- Result limits accept whole numbers of 1 or more.
- Numeric profile filters accept whole numbers of 0 or more.

Use canonical fields in new integrations. Aliases still work in JSON, API, SDK,
automation & task inputs. `outputVariant` & `includeRaw` are Output Mode
aliases. `dedupeAcrossTargets` is a Dedupe Mode alias. The visual form hides
aliases that duplicate a canonical control. Existing JSON & saved task inputs
with aliases keep working. Saved inputs with `dedupeAcrossTargets: false` or
`dedupeMode: "none"` keep 1 row per target.

### Migrate from another follower Actor

Paste the input you already use. Xquik's X (Twitter) Follower Scraper reads the
field names other Twitter follower Actors use. It maps them to its own fields.
Canonical names stay the documented default. An alias never drops a field &
never changes what you pay.

Each line names the fields you already use, then the field they map to.

- `twitterHandles`, `usernames`, `user_names`, `handles`, `userNameList`,
  `screenNames` map to `twitterHandles`.
- `username`, `handle`, `screenName`, as one string, map to `twitterHandles`.
- `twitterUserIds`, `user_ids`, `userIdList` map to `userIds`.
- `user_id`, `userId`, as one string, map to `userIds`.
- `startUrls`, `urls`, `targets`, `profileUrls`, `accountUrls` map to
  `startUrls`.
- `profileUrl`, as one string, maps to `startUrls`.
- `getFollowers`, `getFollowing` map to `relations`.
- `type` with `followers` or `following` maps to `relation`.
- `relationship`, `relationshipType`, `listType`, `scrape_type` map to
  `relation`.
- `relationships` maps to `relations`.
- `mode` with `followers`, `following` or `both` maps to `relation` or
  `relations`.
- `category` with `followers`, `following` or `affiliates` maps to `relation`.
- `profile_urls` maps to `startUrls` for links, `twitterHandles` for handles.
- `maxResults`, `max_results`, `resultsLimit`, `count`, `max_items` map to
  `maxItems`.
- `per_profile_limit`, `maxItemsPerUser`, `maxUsersPerAccount`,
  `max_followers_per_user`, `max_following_per_user`, `follower_limit` map to
  `maxItemsPerTarget`. 0 sets no cap for each account. `max_following_per_user`
  also sets `relation` to `following`.
- `scrapeAllResults` sets no per-target cap.
- `minTweets` maps to `minStatuses`.
- `includeRawUser` maps to `includeRaw`.
- `outputVariant` maps to `outputMode`.
- `requireEmail` maps to `hasEmail`.
- `requireWebsite` maps to `hasWebsite`. It keeps a profile with any link in its
  website field, & the run status says so.
- `onlyVerified`, `blue_verified_only` map to `blueVerifiedOnly`. An input with
  `source_mode` leaves `blue_verified_only` without effect.
- In `verification`, `any_verified` sets `verifiedOnly`, `blue_verified` sets
  `blueVerifiedOnly`, `business` & `government` set `verifiedType`. `unverified`
  stops the run before any read or charge.
- `bioKeywords` maps to `bioContains`. Any 1 of its terms may match.
- `locationKeywords` with 1 value maps to `locationContains`. More values stop
  the run before any read or charge.
- `emailDomains` as a list maps to `emailDomains`.
- `outputEmail`, `resolveShortLinks` need no field. Every row carries its emails
  & X's full links.
- `findEmails`, `extractEmails` need no field. Rows carry the emails a profile
  publishes on X. The run status says the Actor reads no linked site.
- `validateEmails` needs no field. The run status says emails come as published,
  since the Actor checks no mailbox.

A pasted input behaves like this.

- A list named in other words reads as this Actor's name for it. `followings`,
  `Verified Followers` & `verifiedFollowers` read as `following` &
  `verified_followers`, in `relation` too.
- When you set an alias & its canonical field, the canonical value wins. The run
  log names the alias that lost.
- A list the Actor does not read, such as `mutuals`, stops the run before any
  read or charge.
- A mode that is another Actor's job stops the run the same way. `source_mode`
  does for `search` & `profiles`. `mode` does for `profiles` & `all`. `category`
  does for a job such as `tweets`, `user_info` or `replies`. The message names
  the Actor to use.

2 names mean something else here. In some Actors `maxFollowers` & `maxFollowing`
cap how many rows a run returns. In Xquik's X (Twitter) Follower Scraper they
filter profiles by their follower & following counts. Use `maxItems` to cap
rows. A run that sets `maxFollowers` & no row cap says in its log & last status
that it filtered accounts. The Actor has no page unit, so replace `maxPages`
with `maxItems`.

### Always use the latest build

Store runs use the `latest` build of Xquik's X (Twitter) Follower Scraper. In
API calls, omit the build override or pass `build=latest`. Update Tasks &
integrations that pin an older build. Pinned builds never move on their own.

## Output

Each profile is a JSON object. Compact mode returns normalized public fields,
schema version fields & source metadata when available.

The dataset & run-report schemas describe every returned field. Primitive fields
also carry examples for agents & generated integrations.

Sample values below are illustrative. Your rows carry live data at run time. A
compact row looks like this.

```json
{
  "schemaVersion": 1,
  "_schema_version": 1,
  "id": "44196397",
  "username": "elonmusk",
  "name": "Elon Musk",
  "description": "...",
  "followers": 180000000,
  "following": 500,
  "statusesCount": 42000,
  "mediaCount": 3200,
  "favouritesCount": 120000,
  "verified": true,
  "verifiedType": "blue",
  "location": "...",
  "url": "https://...",
  "profilePicture": "https://..._normal.jpg",
  "profilePictureOriginal": "https://....jpg",
  "coverPicture": "https://...",
  "createdAt": "Tue Jun 02 20:12:29 +0000 2009",
  "sourceTarget": "nasa",
  "sourceRelation": "followers",
  "sourceUrl": "https://x.com/nasa/followers"
}
```

Merge dedupe mode adds overlap fields.

```json
{
  "schemaVersion": 1,
  "_schema_version": 1,
  "id": "44196397",
  "username": "elonmusk",
  "sourceTargets": ["nasa", "spacex"],
  "sourceRelations": ["followers"],
  "sourceUrls": [
    "https://x.com/nasa/followers",
    "https://x.com/spacex/followers"
  ],
  "sourceTargetKeys": ["followers:nasa", "followers:spacex"],
  "overlapCount": 2
}
```

A follow check row looks like this.

```json
{
  "id": "followCheck:elonmusk:spacex",
  "resultType": "followCheck",
  "source": "elonmusk",
  "target": "spacex",
  "sourceId": "44196397",
  "sourceUsername": "elonmusk",
  "targetId": "34743251",
  "targetUsername": "spacex",
  "isFollowing": true,
  "isFollowedBy": false,
  "schemaVersion": 1
}
```

Export the Apify dataset as JSON, CSV, Excel or HTML.

## Output columns

8 inputs shape each row after the run reads it. They run no code & change no
price.

| Field               | What it does                                                |
| ------------------- | ----------------------------------------------------------- |
| `fields`            | Keep only these fields, in the order & spelling you write   |
| `omitFields`        | Drop these fields & keep the rest                           |
| `renameFields`      | Move a field to a column with a new name                    |
| `flatten`           | Turn each nested object into top-level columns              |
| `fillMissingFields` | Fill a kept field a row lacks with `null`. On by default    |
| `joinFields`        | Turn each of these lists into 1 text value                  |
| `joinSeparator`     | Text between joined items. The default is a comma & a space |
| `constantFields`    | Add a column with the same text on every row                |

- Use a dot for a field inside an object. Case & underscores do not matter.
- Every row keeps its `id`.
- With `fields`, a field a row lacks arrives as `null`. Every row then has the
  same columns.
- A wrong field name stops the run before it reads & charges nothing.
- If names cannot be checked, the run reads on & lists unseen names last.
- The run ignores a map function or jq filter written for another Actor.

## Run options

Set `maxTotalChargeUsd` in the Apify API to hard-cap spend. In Console, the same
limit is Max cost per run. Apify passes that limit to Xquik's X (Twitter)
Follower Scraper as `ACTOR_MAX_TOTAL_CHARGE_USD`. It stops before it accepts
rows beyond the limit. Leave `maxItems` empty to return as many profiles as the
spend cap allows. Set `maxItems` & `maxItemsPerTarget` only when you want fewer
profiles than the budget allows.

- Combine profile filters, such as `minFollowers`, `verifiedType` &
  `bioContains`, to narrow the billed dataset.
- By default, runs keep only unique profiles across targets. Set
  `dedupeAcrossTargets: false` to keep 1 row per target.
- Set `dedupeMode: "merge"` for 1 row per profile with every matching source
  target.
- Set `outputMode: "full"` for optional profile fields when available. These
  include pinned tweet IDs, entities & profile metadata.
- Set `outputMode: "raw"` or `includeRaw: true` to include a sanitized `raw`
  object beside normalized fields.
- Schedule repeat runs & store each dataset to compare profile IDs. Xquik
  monitors emit supported tweet & profile events, not follower-list changes.

## Empty, partial & stopped runs

Xquik's X (Twitter) Follower Scraper explains empty, partial & stopped runs with
free diagnostics. A successful Actor exit confirms delivery, not complete
extraction.

An interrupted run writes a free `partial` diagnostic. Results already delivered
stay in the dataset. Read `availableResults`, `failedTargets`, `retryable` &
`nextAction` before you retry.

The run status says why the run stopped. It also counts charged results, skipped
duplicates & targets read. The status names every cause of an early stop.
`stopCauses` lists each cause with its own `message`, `retryable` &
`nextAction`. The causes are `target_not_found`, `target_suspended`,
`target_protected`, `target_failed` & `deadline_reached`. `target_suspended`
names suspended accounts. A missing or suspended account joins the list only
when another cause stopped the run. The run is `retryable` when any cause is.

A follow check X's lists do not settle counts as `follow_check_unavailable`. It
joins the list only when another cause stopped the run.

X keeps the lists of a protected account private. That target gets
`target_protected` in 1 free diagnostic, & the run reads the other targets.

`failedTargets` counts targets that stopped after an error. These runs use
`completionReason: "partial_failure"`. Their delivered profiles stay billable
data rows.

The default Apify timeout is `0`, so runs have no time limit. The run continues
until it reaches the cap or runs out of profiles. You can still set a finite
timeout. Then `completionReason: "deadline_reached"` means that limit is near.
The run saves profiles & the report, then exits cleanly before the limit.
Delivered profiles bill once.

Runs with a problem always write `run-report`, including no-input and
invalid-input exits. `run-report` also has a `version` field with the exact
published Actor source version.

## Related Xquik Actors

Choose the Actor that returns the data you need.

- [X (Twitter) Tweet Scraper](https://apify.com/xquik/x-tweet-scraper) scrapes
  tweets from searches, profile timelines, Lists & tweet IDs with 50+ filters &
  flat exports. Use it when you need tweet data without analysis. From $0.00015
  per row.
- [X (Twitter) Profile Scraper](https://apify.com/xquik/x-profile-scraper)
  scrapes profiles plus their posts, replies, media & followers from handles,
  IDs or URLs. Use it when you start from accounts rather than searches. From
  $0.00015 per row.
- [X (Twitter) Reply Scraper](https://apify.com/xquik/x-reply-scraper) scrapes
  replies, comments & whole conversations under posts with 25+ filters. Use it
  when you need the discussion beneath tweets. From $0.00015 per row.
- [X (Twitter) Engagement Scraper](https://apify.com/xquik/x-engagement-scraper)
  scrapes replies, quotes, retweeters & threads for post URLs or IDs in bulk.
  Use it when you measure who engaged with posts. From $0.00015 per row.
- [X (Twitter) Quote Tweets Scraper](https://apify.com/xquik/x-quote-tweets-scraper)
  scrapes the quote tweets of posts with text, media, counts, authors & 11
  filters. Use it when you study who quoted posts & what they said. From
  $0.00015 per tweet.
- [X (Twitter) User Search Scraper](https://apify.com/xquik/x-user-search-scraper)
  searches users by handle, bio & location with follower, verification, age &
  location filters. Use it when you build account lists from search. From
  $0.00015 per profile.
- [X (Twitter) Account Location Scraper](https://apify.com/xquik/x-account-location-scraper)
  checks where accounts are based with X's "Account based in" label, "connected
  via" & username changes. Use it when you vet where accounts are based. From
  $0.00015 per account.
- [X (Twitter) Email Scraper](https://apify.com/xquik/x-email-scraper) gets the
  emails, phones & links accounts publish on their profiles, from handles,
  followers or user searches. Use it when you need the emails profiles publish.
  From $0.00015 per profile.
- [X (Twitter) List Scraper](https://apify.com/xquik/x-list-scraper) scrapes
  List posts, members & followers from List URLs or IDs. Use it when a curated
  List defines your sources. From $0.00015 per row.
- [X (Twitter) Community Scraper](https://apify.com/xquik/x-community-scraper)
  scrapes Community info, posts, searches, members & moderators. Use it when
  your sources are X Communities. From $0.00015 per row.
- [X (Twitter) Space Scraper](https://apify.com/xquik/x-space-scraper) finds
  Spaces by keyword & reads their titles, states, times, listener counts, hosts
  & speakers. It also reads broadcasts by URL or ID. Use it when you track live
  audio & video on X. From $0.00015 per Space or broadcast.
- [X (Twitter) Trends Scraper](https://apify.com/xquik/x-trends-scraper) scrapes
  real-time trends by location with rank, volume, query & WOEID. Use it when you
  track what is trending where. From $0.00015 per trend.
- [X (Twitter) Jobs Scraper](https://apify.com/xquik/x-job-scraper) scrapes X
  job listings by keyword, place, workplace, seniority & company, with salaries
  & apply links. Use it when you collect job openings posted on X. From $0.00015
  per job.
- [X (Twitter) Article Scraper](https://apify.com/xquik/x-article-scraper)
  scrapes long-form X Articles as Markdown & text with covers, authors, dates &
  metrics. Use it when you need article bodies, not tweets. From $0.00015 per
  article.
- [X (Twitter) Media Downloader](https://apify.com/xquik/x-media-downloader)
  extracts or stores photos, videos & GIFs from posts or profiles with MP4 &
  metadata options. Use it when you need the media files themselves. From
  $0.00015 per media row.
- [X (Twitter) Brand Monitoring with AI Analysis](https://apify.com/xquik/x-twitter-brand-monitoring)
  tracks brand mentions with AI relevance, sentiment & customer-experience
  answers & compares runs. Use it when you watch a brand over time. From $0.0003
  per analyzed tweet.
- [X (Twitter) Tweet Sentiment Analysis with AI](https://apify.com/xquik/x-tweet-sentiment-analysis)
  labels attitude, intensity & sarcasm probability for every tweet with AI. Use
  it when you need general sentiment on any topic. From $0.0003 per analyzed
  tweet.
- [X (Twitter) Stock & Crypto AI Trading Signals](https://apify.com/xquik/x-twitter-stock-crypto-signals)
  labels bullish, bearish, neutral or mixed stance, content type, conviction &
  asset relevance with AI. Use it when you follow stocks, crypto or trading
  talk. From $0.0003 per analyzed tweet.
- [X (Twitter) News Monitor with AI Analysis](https://apify.com/xquik/x-twitter-news-monitor)
  labels news posts by format, source attribution & topic relevance with AI. Use
  it when you separate reporting from commentary. From $0.0003 per analyzed
  tweet.
- [X (Twitter) Tweet Classifier with AI Analysis](https://apify.com/xquik/x-twitter-tweet-classifier)
  answers your own category, score & yes/no questions for every tweet with AI.
  Use it when the preset analyses do not fit your labels. From $0.0003 per
  analyzed tweet.
- [X (Twitter) Tweet Viral Score Analyzer with AI](https://apify.com/xquik/x-tweet-viral-score-analyzer)
  estimates a Viral Score from 0 to 100 & a verdict for every tweet from 8 AI
  trait answers. Use it when you study why tweets spread or flop. From $0.0003
  per analyzed tweet.
- [X (Twitter) Monitor](https://apify.com/xquik/x-twitter-monitor) catches new
  tweets, replies, quote tweets & reposts of watched accounts, usually within
  seconds, plus profile changes, keyword tweets & follows. Use it when you need
  alerts for new tweets and account activity. From $0.0045 per monitor-hour.
- [X (Twitter) to Discord Bot](https://apify.com/xquik/x-twitter-to-discord)
  sends every new tweet, reply, quote tweet & repost to a Discord channel via
  webhook, with no bot to host. Use it when you want an account's tweets in a
  Discord channel. From $0.0045 per monitor-hour.
- [X (Twitter) Crypto Tracker](https://apify.com/xquik/x-twitter-crypto-tracker)
  tracks the tweets, deleted tweets, profile changes & follows of crypto
  accounts & KOLs, plus cashtag tweets. Use it when you act on what crypto
  accounts post or follow. From $0.0045 per monitor-hour.
- [X (Twitter) Follower Tracker](https://apify.com/xquik/x-twitter-follower-tracker)
  tracks the new & lost followers of an account, & whom it follows or unfollows,
  with each account's full profile. Use it when you read an account's followers
  or follows as a signal. From $0.0045 per monitor-hour.
- [X (Twitter) Tweet Tracker](https://apify.com/xquik/x-twitter-post-tracker)
  records the views, likes, reposts, replies, quotes & bookmarks of chosen posts
  on each run, with the change since the last run. Use it when you track how
  posts perform over time. From $0.00015 per snapshot.

## FAQ

Answers to common questions, then where to get help.

### Do I need an X API key?

No. You need no X account or X API key.

### What limits a run?

Your item limit & your Apify spend limit stop the run. Apify account & platform
limits still apply.

### How fast is it?

The speed of Xquik's X (Twitter) Follower Scraper depends on target size,
filters & X availability. Its 8 [benchmark](#benchmark) runs delivered 51.4 to
76.5 useful profiles per second.

### Why does my run return fewer rows than my limit?

Filters such as `minFollowers`, `verifiedOnly` & `bioContains` apply before
writes. Relax them to return more results. A filtered run also stops at 100,000
scanned profiles a list unless you set `maxScan`. Xquik's X (Twitter) Follower
Scraper also removes repeats across targets.

### How many followers can I scrape from a single account?

As many as X shows for that account. The run continues until your cap, your
spend limit or the end of the list. `maxItemsPerTarget` caps each target only. A
filtered run stops at 100,000 scanned profiles a list unless you set `maxScan`.

### Does the Actor retry temporary failures?

Yes. It recovers from temporary Twitter errors on its own. After a hard failure,
the run keeps its partial results.

### What happens near the Apify run time limit?

Xquik's X (Twitter) Follower Scraper adds no shorter deadline of its own. Before
your limit, it saves profiles, writes the report & exits. Rows that never reach
the dataset cost nothing.

### Can I resume where I left off?

Not yet. A new run on the same target starts from the beginning.

### Can I use the Apify API to run this?

Yes. See the [API tab](https://apify.com/xquik/x-follower-scraper/api) for
Python, JavaScript & cURL examples.

### Can I schedule recurring scrapes?

Yes. Use Apify's built-in
[scheduling](https://docs.apify.com/platform/schedules) to run this Actor on a
cron. Compare stored datasets to find follower changes.

### Is it legal to scrape Twitter data?

Xquik's X (Twitter) Follower Scraper requests public X profile fields. Results
can contain personal data, including self-reported locations. Confirm a lawful
purpose & follow applicable privacy rules. Ask qualified counsel when uncertain.

### Where do I get help?

Open an issue in the
[Issues tab](https://apify.com/xquik/x-follower-scraper/issues) with the run ID.

### Where are the API docs?

The [API tab](https://apify.com/xquik/x-follower-scraper/api) has Python,
JavaScript & cURL examples for this Actor. Find Xquik's website on its
[Apify profile](https://apify.com/xquik).
