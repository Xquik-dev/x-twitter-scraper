**English** ·
[Español](https://github.com/Xquik-dev/x-twitter-scraper/blob/master/apify/x-tweet-scraper/README.es.md)
·
[Türkçe](https://github.com/Xquik-dev/x-twitter-scraper/blob/master/apify/x-tweet-scraper/README.tr.md)
·
[简体中文](https://github.com/Xquik-dev/x-twitter-scraper/blob/master/apify/x-tweet-scraper/README.zh-CN.md)
·
[日本語](https://github.com/Xquik-dev/x-twitter-scraper/blob/master/apify/x-tweet-scraper/README.ja.md)
·
[한국어](https://github.com/Xquik-dev/x-twitter-scraper/blob/master/apify/x-tweet-scraper/README.ko.md)
·
[Deutsch](https://github.com/Xquik-dev/x-twitter-scraper/blob/master/apify/x-tweet-scraper/README.de.md)
·
[Français](https://github.com/Xquik-dev/x-twitter-scraper/blob/master/apify/x-tweet-scraper/README.fr.md)
·
[Italiano](https://github.com/Xquik-dev/x-twitter-scraper/blob/master/apify/x-tweet-scraper/README.it.md)

Xquik requires a [paid Apify plan](https://apify.com/pricing). Free-plan runs
return only a notice and 0 scraped or generated items.

[![Framer connects Xquik MCP to coding agents](https://img.youtube.com/vi/4UOSpoOoC3Y/maxresdefault.jpg)](https://youtu.be/4UOSpoOoC3Y?t=367)\
[Watch how Framer uses Xquik scrapers](https://youtu.be/4UOSpoOoC3Y?t=367)
with Claude Code, Codex, Cursor & more, from 6:07.

Xquik is the world's fastest & cheapest X (Twitter) scraper service with the
most complete X data. Xquik's X (Twitter) Tweet Scraper collects tweets,
replies, profiles, lists & searches with 50+ filters. In public benchmarks, it
searches 13.6x faster than 4 other tweet Actors. It also costs the least per
useful tweet. Its rows carry 1.3x the median Actor's fields, as the
[benchmark below](#benchmark) shows. Most other Apify Actors charge before
filtering or deduplicating. Xquik charges only for delivered, unique,
filter-matching results.

Run this Twitter scraper & Twitter search scraper for Twitter scraping. Pay
**from $0.00015 per delivered result**. Use this X (Twitter) API alternative for
Twitter advanced search & tweet search. Apify bills platform usage separately.
You need no X account, & you pay no start or query fee. Built by Xquik.

> Xquik is an independent third-party service. Not affiliated with X Corp.
> "Twitter" and "X" are trademarks of X Corp.

## What does X (Twitter) Tweet Scraper do?

Xquik's X (Twitter) Tweet Scraper returns tweets, engagement metrics, public
author profiles & media. It accepts URLs, handles, List IDs, Tweet IDs & search
queries with 50+ filters.

### Use cases

- Feed tweet text, authors, media & metrics into research, enrichment, analytics
  & AI training.
- Track brand sentiment across tweets.
- Monitor competitor posts & industry terms.
- Find prospects in public conversations.
- Collect public datasets for research.
- Find tweets with high public engagement.

## Why use X (Twitter) Tweet Scraper?

- **13.6x faster search.** Keyword search ran 13.6x faster than the fastest of 4
  other tweet Actors. Filtered search ran 4.3x faster, & a user timeline about
  3x. The [benchmark](#benchmark) ran on 2026-10-15 & 2026-10-16.
- **Lowest cost per useful tweet.** It cost the least per useful tweet in all 3
  [benchmark](#benchmark) tests.
- **More fields per tweet.** Its median keyword search row had 67 fields. That
  is 1.3x the median of the other Actors in the [benchmark](#benchmark).
- **Every source in 1 run.** Mix Tweet IDs, handles, Lists, searches & URLs in 1
  input. Set `mode` for replies, quotes, threads, mentions, retweeters or
  articles.
- **Find X's top tweets.** `mode: "topTweets"` returns the tweets X ranks
  highest for 1 metric, such as views. Narrow them to a day, week or month & a
  country.
- **Embed code for each tweet.** `mode: "embed"` returns the HTML that shows a
  tweet on your site.
- **No cap on Tweet IDs.** Look up any number of Tweet IDs in 1 run. Rows come
  back in your input order. Posts that load late can come at the end. Your spend
  limit & timeout still apply.
- **Latest & Top in 1 run.** Set `queryType` to `Latest + Top` for both search
  orders. You pay for each tweet once.

### Complete results

- Large date ranges come back whole & fast.
- Searches return every match, whatever operators you combine.
- Account history comes back complete, old posts included.
- Profile exports keep every post of the author's own threads.
- Profile reads include the pinned post, flagged as pinned.
- Top tweet lists come back reliably.
- Filtered pages come back full until the results run out.
- Each answer holds the fullest data X has for it.

### Accurate rows

- Search results hold every post that matches your query & nothing else.
- Word & phrase matching works in every language & script.
- Language filters work for every language X tags.
- A post is called missing only when it's gone.
- Protected accounts & private Lists get a clear answer, not an empty page.
- Reposts carry the full original text.
- Every ID in a row stays exact.
- Mentions, links, hashtags & highlights line up with the text.
- A count that isn't known is listed in `unknownCounts`, never shown as 0.
- Verified badges match what `x.com` shows.
- Rows hold public data only.
- Quote searches return every real quote & nothing else.
- Reply exports hold only direct replies, in a proven order.
- Newest-first results come back in date order.
- Searches accept queries as you'd type them on X.
- Place searches work with names in 6 languages.
- A search that can't run fails at once & says how to fix it.
- A date means one thing in any common form.
- Searches accept `since_id` & `max_id` bounds.
- Ads & promoted entries never reach your rows.

### Fresh data

- Reads keep working when X ships changes.

### Speed

- One slow page doesn't hold up your run.
- Searches stay fast on busy topics.
- Each next page arrives fast.
- Actors read many handles, posts & queries at once.
- Reads finish the moment their rows arrive.
- Stalled Actor calls recover on their own.

### Fair billing

- Bad input costs nothing & tells you what to fix.
- A post ID listed twice in a batch is billed once.
- Actors charge only for delivered, unique, matching rows.
- A restarted run never charges twice.
- Runs stay within your spend cap & still write their diagnostics.
- Tweet, reply & follower run reports estimate what the run cost.
- Small runs end with a tip that cuts cost.

### Reliability

- A one-off error doesn't fail your run.
- Paging stays consistent from one page to the next.
- Paging never loops forever.
- A deadline returns the rows already found, with diagnostics.
- Actors ride out short Xquik outages.
- Actor runs survive restarts without repeats.
- One bad row doesn't sink a batch.
- Stopped runs keep their rows & their report.
- A run that can't start still explains itself.
- `stopCauses`, `failedSubtargets` & `unavailableTargets` spell out partial
  failures.
- Support can see exactly what a request or run returned.

### Built for agents

- Actors accept input written for other Actors.
- Output is ready for spreadsheets, with flat columns & engagement totals.
- Scraper datasets describe every field.
- Every run says why it ended & whether to retry.

### Rich data

- Posts carry note text, edits, Community Notes, reach labels, reply controls &
  live events.
- Rows carry source apps, media counts & professional account data.
- Media comes with variants, alt text, sizes & availability reasons.
- You see when each account reposted a post.
- Posts & bios can be translated into your language.

### Quality checks

- Every field X shows is served, left out on purpose or proven absent.
- Xquik tests every read live against X.

## What data can X (Twitter) Tweet Scraper extract?

| Field                  | Description                                            |
| ---------------------- | ------------------------------------------------------ |
| `id`                   | Tweet ID                                               |
| `text`                 | Full text, including Note Tweets up to 25k chars       |
| `createdAt`            | X native timestamp string                              |
| `likeCount`            | Number of likes                                        |
| `retweetCount`         | Number of retweets                                     |
| `replyCount`           | Number of replies                                      |
| `quoteCount`           | Number of quote tweets                                 |
| `viewCount`            | Number of views                                        |
| `bookmarkCount`        | Number of bookmarks                                    |
| `lang`                 | Tweet language                                         |
| `url`                  | Direct link to tweet                                   |
| `tweetUrl`             | Flat output tweet URL alias                            |
| `twitterUrl`           | Flat output `twitter.com` URL                          |
| `author`               | Author username, bio, website & counts                 |
| `authorUsername`       | Flat output author handle                              |
| `authorFollowers`      | Flat output author follower count                      |
| `authorUrl`            | Flat output author website when available              |
| `authorDescription`    | Flat output author bio text                            |
| `authorCoverPicture`   | Flat output author banner image URL                    |
| `authorPinnedTweetIds` | Flat output author pinned tweet IDs                    |
| `media`                | Attached images, videos, GIFs                          |
| `mediaUrls`            | Flat output media URLs                                 |
| `imageUrls`            | Flat output image URLs                                 |
| `videoUrls`            | Flat output video URLs                                 |
| `entities`             | Hashtags, URLs, mentions, and video timestamps         |
| `displayTextRange`     | X display text range when available                    |
| `contentDisclosure`    | Disclosure metadata when available                     |
| `conversationControl`  | Reply policy and public conversation owner             |
| `reactionContext`      | Public post and user referenced by a reaction          |
| `liveEventContext`     | Live event the post belongs to, such as an election    |
| `subscriberBadge`      | The creator the reply's author subscribes to           |
| `limitedActions`       | Public interaction restrictions and prompts            |
| `isLimitedReply`       | Whether replies are limited                            |
| `isNoteTweet`          | Whether this is a Note Tweet (long-form post)          |
| `isQuoteStatus`        | Whether this tweet quotes another tweet                |
| `isRetweet`            | Whether this row is a retweet, original attached       |
| `isPinned`             | Whether the author pinned this post. Only in flat rows |
| `isReply`              | Whether this tweet is a reply                          |
| `quoted_tweet`         | Quoted tweet object (if quote tweet)                   |
| `conversationId`       | Thread/conversation ID                                 |
| `resultType`           | Row type for rich, engagement & diagnostic rows        |
| `sourceTweetId`        | Source tweet ID for article and engagement modes       |
| `article`              | Structured article data in `mode: "article"`           |
| `translation`          | X's translation in `mode: "translation"`               |
| `embed`                | Embed HTML & link in `mode: "embed"`                   |

Optional tweet metadata includes `authorUnavailable`, `card`,
`cashtagAttachments`, `communityId`, `communityName`, `communityNote`, `edit`,
`exclusiveContent`, `noteTweet` & `postCta`. `isTranslatable`, `place`,
`possiblySensitive` & `viewState` keep other public context. `previousCounts`
keeps pre-edit engagement. `tombstone` keeps visibility notices.
`softIntervention` keeps the label X shows on a tweet whose reach it limits.
`unmentionedUserIds` lists users who left the conversation. See OpenAPI for the
exact fields.

Set `outputVariant: "rich"` for the most data per row. Rich rows add
`hasCommunityNotes`, `quotedTweetPermalink`, `unavailableAuthorId` & media
`sourceUser` at the end. Legacy rows stay unchanged.

Nested `author` objects carry public profile fields. They cover identity,
counts, verification, availability, professional data & profile biographies.

Retweet rows set `isRetweet` to `true`. Their `text` carries the original post
in full. `retweeted_tweet` holds the original post with its author & counts.

Tweet rows also keep `type`, `source`, `inReplyToId`, `inReplyToUserId`,
`inReplyToUsername` & `retweeted_tweet`. Quoted & reposted tweets carry the same
fields at every nesting level.

Media carries availability, geometry, tags & video variants. It also carries the
`watchNowUrl` & `visitSiteUrl` actions.

Rows never include viewer-only state. The Actor removes follow, block, mute,
bookmark, like, repost, edit-permission & similar viewer flags. Raw output drops
them too.

## How do I use X (Twitter) Tweet Scraper to scrape tweet data?

Follow these steps in Apify Console.

1. Open a [task example](#task-examples) or the Input tab.
2. Add URLs, handles, Tweet IDs or search terms.
3. Set `maxItems` & any filters you need.
4. Click Start & wait for the run to finish.
5. Export the dataset as JSON, CSV, Excel or HTML.

Each recipe below is a complete input for 1 source. Pick the one that fits your
data.

### Paste URLs

Paste any mix of tweet, profile, search or List URLs.

```json
{
  "startUrls": [
    { "url": "https://x.com/jack/status/20" },
    { "url": "https://x.com/nasa" },
    { "url": "https://x.com/search?q=AI%20lang%3Aen" },
    { "url": "https://x.com/i/lists/1748648376080666720" }
  ],
  "maxItems": 500
}
```

Tweet URLs return those tweets, unique & in your input order. Posts that load
late can come at the end. Profile URLs return the account's posts. Search URLs
run their query. List URLs return the List's posts. `maxItems` caps results
across all pasted URLs.

### Scrape many handles

Handles return the posts of many accounts in 1 run.

```json
{ "twitterHandles": ["elonmusk", "nasa", "openai"], "maxItems": 100 }
```

Each handle returns that account's posts. The Actor removes duplicate rows
before output & billing. You can add usernames with or without `@`. Handles &
profile URLs keep reposts, even with dates or filters. Set
`tweetTypes.excludeRetweets` to drop them.

Each row's `input` holds the link or username you entered for it. Each input
with no posts gets 1 free entry in the Input status output,
[described below](#input-status).

### Search tweets

Put 1 or more queries in the Search terms field.

```json
{
  "searchTerms": ["from:elonmusk AI", "#bitcoin lang:en"],
  "maxItems": 1000,
  "queryType": "Latest"
}
```

With `mode` set to `tweet` or `tweets` & no Tweet IDs, queries run as Search.
Valid `searchTerms` then never return an empty lookup.

Account backfills with date windows work too, such as
`from:elonmusk since:2026-01-01 until:2026-01-02`. Each term keeps its own
`searchTerm` attribution. `maxItems` caps results across all search terms. The
Actor checks every returned tweet against `since:`, `until:` & Unix-time
windows. Filtered searches keep reading until they find matches or X has no more
results.

A `from:` search term returns what Twitter search returns, so it leaves out
reposts. Add `include:nativeretweets` to keep them, or `filter:nativeretweets`
for reposts only.

### Look up tweets by ID

```json
{ "tweetIds": ["20", "2082577277246972300"], "maxItems": 100 }
```

Results keep your input order, drop duplicates & include only the tweets you
asked for. Posts that load late can come at the end. The lookup also accepts
`tweetId`, `tweetIDs`, `tweets`, `postIds`, `lookupPostIds`, `tweetUrls` &
`postUrls`.

Each entry is a tweet ID or a tweet URL. The run skips any other entry at no
charge & reads the rest. Its status counts the skipped entries & its log lists
them.

Put all your IDs in 1 run. Each run pays Apify the same start cost. With 1 ID
per run, Apify usage adds about $0.00008 to each tweet. With 188 IDs in 1 run,
it adds about $0.000005. A run of fewer than 5 IDs ends with this tip.

### Engagement, thread & article modes

Set `mode` to pick what the run reads, whatever other fields the input holds.

```json
{ "mode": "replies", "replyTweetIds": ["2082577277246972300"], "maxItems": 100 }
```

Tweet & search modes are `tweet`, `tweets` & `search`. Profile modes are
`profileTweets`, `profileReplies`, `profileMedia`, `profileLikes` &
`profileMentions`. `listTweets` reads List posts, & `article` reads the X
article in a post. Modes for a single post are `replies`, `quotes`, `thread`,
`retweeters`, `favoriters`, `translation` & `embed`.

`profileMentions` returns the posts that mention each handle, newest first.

```json
{ "mode": "profileMentions", "twitterHandles": ["nasa"], "maxItems": 100 }
```

`profileTweets` returns the account's posts, reposts & replies to its own posts.
Rows come in date order. The Actor drops replies to other accounts before
billing. It also drops conversation context from other authors.

For original posts only, exclude the types you do not want.

```json
{
  "mode": "profileTweets",
  "twitterHandles": ["apify"],
  "tweetTypes": { "excludeReplies": true, "excludeRetweets": true },
  "maxItems": 100
}
```

`tweetTypes.excludeReplies`, `excludeRetweets` & `excludeQuotes` work on every
source. Excluded rows never reach the dataset, so you never pay for them. They
never count toward `maxItems` either.

`profileReplies` returns the account's own posts & replies. The Actor excludes
conversation context from other authors. Use `filter:replies` or a `to:` search
for reply-only results.

Search & paginated Tweet modes support `time.since`, `time.until`, Unix
timestamps & `lang`. These include profile Posts, With Replies, Media, Likes,
Lists, replies, quotes & threads. Matching flat date operators work too. The
Actor verifies each row before billing. The lower date bound is inclusive. The
upper bound is exclusive. Date filters exclude rows without usable dates.
Language filters exclude missing or mismatched languages. Filtered rows never
use up your result limit.

The same date for `since` & `until` gives an empty window. Set `until` to the
next day to get 1 full day. List runs with a date window reach older days
quickly. They end once they pass your lower bound. Windows far back in a List
can miss a few replies. Tweet filters do not apply to user lists or direct Tweet
or article lookups.

`time.withinTime` & `within_time` work in the same modes. A value of `7d` keeps
the last 7 days before the run starts reading. A window reaching back before
2006 keeps every post.

`mode: "replies"` is stricter. Every tweet row has `inReplyToId` equal to the
requested tweet ID. Nested conversation replies never count as direct replies.
If X shows fewer replies than it reports, the Actor keeps the rows it found. It
adds 1 `replies-incomplete` record to `diagnostics` when your limit is not
reached. The run stays partial until it reaches your limit or X has no more
replies. `replyCoverage` reports reply counts & coverage details. Set `maxItems`
to the total you want, even above 25,000 for 1 reply target.

Article rows include `resultType: "article"`, `sourceTweetId`, `article` &
optional `author`. Engagement user rows include `resultType: "user"`,
`sourceTweetId` & `engagementMode`.

Retweeters work as a normal public engagement mode. Favoriters are best effort.
X may show likers only on eligible or owner-visible posts. Profile likes are
best effort too, since X shows them only to their owner. If X shows no users or
liked tweets, the run's status says so. Tweet rows can carry bookmark counts. X
does not show which accounts bookmarked a post.

### Translate tweets & get embed HTML

`mode: "translation"` returns X's translation of each tweet. Set `translateTo`
to a language code such as `en`, `es`, `pt-br` or `zh-tw`. It defaults to `en`.

```json
{
  "mode": "translation",
  "tweetIds": ["2082577277246972300"],
  "translateTo": "es"
}
```

Each row has `resultType: "translation"`, `sourceTweetId` & `translation`. That
object holds `language`, `sourceLanguage`, `text` & `entities`.

`mode: "embed"` returns the HTML that embeds each tweet on a website.

```json
{ "mode": "embed", "tweetIds": ["2082577277246972300"], "embedTheme": "dark" }
```

Each row has `resultType: "embed"`, `sourceTweetId` & `embed`. That object holds
`url`, `authorName`, `authorUrl`, `html` & `width`. `embedHideMedia`,
`embedHideThread` & `embedOmitScript` leave media, the parent tweet or the
widget script out.

Both modes take tweet IDs or tweet URLs in `tweetIds`. `startUrls` takes tweet
URLs too. Each tweet gives 1 row at the usual row price. A tweet X does not have
gives no row & no charge.

### Get the top tweets on X

`mode: "topTweets"` returns the tweets X ranks highest by 1 metric.

```json
{
  "mode": "topTweets",
  "topMetric": "views",
  "topWindow": "week",
  "topCountry": "US",
  "maxItems": 100
}
```

`topMetric` is `likes`, `replies`, `quotes`, `bookmarks`, `shares` or `views`.
It defaults to `likes`. `topWindow` is `day`, `week` or `month`, & defaults to
`day`. X returns up to 100 tweets for each choice. Leave `topCountry` empty for
all of X. Set `lang` to keep 1 language. With both set, you get that country's
tweets in that language. Each row has `engagementMode: "topTweets"` & costs 1
result, like any tweet.

### Export flat CSV rows

Keep the default nested JSON fields, or add spreadsheet-friendly columns.

```json
{ "searchTerms": ["from:nasa moon"], "maxItems": 100, "outputPreset": "flat" }
```

Flat output keeps `author` & `media` unchanged. It adds top-level fields such as
`authorUsername`, `authorName`, `authorFollowers`, `tweetUrl`, `twitterUrl`,
`mediaUrls`, `imageUrls` & `videoUrls`.

Every flat tweet row carries `media`. A tweet without media has an empty list.
Each row then has the same keys in a spreadsheet or typed pipeline.

### Choose field names

Legacy field names are the default. Pick a style for rich or raw results.

```json
{
  "searchTerms": ["from:nasa moon"],
  "maxItems": 100,
  "outputVariant": "rich",
  "fieldStyle": "snake_case"
}
```

Use `camelCase` or `snake_case` for top-level & nested result fields. Flat snake
case output includes fields such as `author_username` & `media_urls`. Safe
source snapshots under `raw` keep their original source keys. Conflicting source
names also stay unchanged to prevent data loss.

Legacy diagnostics use `resultType`, `actorVersion` & `replyCoverage`. Rich &
raw output apply `fieldStyle` at every nesting level. For example, snake case
uses `result_type`, `actor_version` & `reply_coverage`. The **Overview** dataset
view shows each tweet's text, link, author, ID, input and language, which every
field style fills. **Details** adds the photo, date, counts and first media for
Legacy and camelCase runs, and **snake_case** adds them for snake_case runs. A
run of the other style leaves those columns empty, since Apify views can't
rename keys. **Translations** and **Embeds** show the rows of the translation
and embed modes. The Diagnostics output holds every diagnostic. Views select
columns only. They never rename stored or exported data.

### Combine advanced filters

Combine user, date, location, media & engagement filters.

```json
{
  "twitterContent": "AI",
  "from": "elonmusk",
  "since": "2026-01-01_00:00:00_UTC",
  "until": "2026-03-01_00:00:00_UTC",
  "lang": "en",
  "filter:media": true,
  "min_faves": 1000,
  "maxItems": 500
}
```

Set `queryType: "Latest + Top"` to run both Twitter search modes in 1 run. The
Actor removes duplicates before billing & fills your limit from either mode.
`Top` sorts by relevance & does not return every match. Set
`includeSearchTerms: true` to attach each matching query as a `searchTerm`
field.

When you set `lang`, the Actor verifies each returned tweet's language. It skips
mismatches & keeps reading for matching tweets.

## Task examples

Choose from 50 public tasks. Each has a bounded input & a matching dataset view.
Every task opens with a real search or target. Edit it before you run it.

- [Fetch fresh X posts for AI agents](https://apify.com/xquik/x-tweet-scraper/examples/search-x-posts-for-ai-agents)
- [Build a Twitter dataset for RAG](https://apify.com/xquik/x-tweet-scraper/examples/build-x-rag-dataset)
- [Extract an X article for RAG](https://apify.com/xquik/x-tweet-scraper/examples/extract-x-article-for-rag)
- [Monitor AI search visibility on X](https://apify.com/xquik/x-tweet-scraper/examples/monitor-ai-search-visibility-on-x)
- [Search Twitter by date](https://apify.com/xquik/x-tweet-scraper/examples/search-twitter-by-date)
- [Discover AI agent tools on X](https://apify.com/xquik/x-tweet-scraper/examples/discover-ai-agent-tools-on-x)
- [Collect AI product feedback](https://apify.com/xquik/x-tweet-scraper/examples/collect-ai-product-feedback)
- [Monitor brand mentions on X](https://apify.com/xquik/x-tweet-scraper/examples/monitor-brand-mentions-on-x)
- [Export Twitter data to CSV](https://apify.com/xquik/x-tweet-scraper/examples/export-twitter-data-to-csv)
- [Collect replies to an OpenAI post](https://apify.com/xquik/x-tweet-scraper/examples/collect-replies-to-an-openai-post)
- [Extract a complete Twitter thread](https://apify.com/xquik/x-tweet-scraper/examples/extract-complete-twitter-thread)
- [Collect electric vehicle conversations](https://apify.com/xquik/x-tweet-scraper/examples/collect-electric-vehicle-conversations)

## How much does it cost to scrape tweets?

Xquik's X (Twitter) Tweet Scraper costs $0.00015 per delivered row. Apify bills
your platform usage separately. Xquik applies one charge per delivered data row.
Diagnostics are free in the `diagnostics` output.

For more volume, [pick an Apify plan](https://apify.com/pricing) with more
prepaid usage.

- You need no Xquik subscription.
- You pay no separate start or query fee. URLs & single Tweet lookups add no fee
  either.
- Filters & deduplication run before billing. You never pay for filtered or
  duplicate rows.
- No-input & invalid-input runs write 1 actionable record to the free
  `diagnostics` output. So do runs that stop early, skip a target, or whose own
  filters, such as `lang` on a profile read, remove every row.
- A run that reads every target & gets no row back writes no record. Its status
  says why & what to change. Rows your search operators rule out, such as
  `-is:retweet`, write no record either.

A run that hits a problem, or a large run, also writes a `run-report` record.
Its `estimatedChargeUsd` uses the live pay-per-event price from Apify. Runs with
a problem always write `run-report`, including no-input and invalid-input exits.
A small run that goes well skips it & saves Apify usage. Turn on
`alwaysSaveRunRecords` to write it on every run. Run reports separate data rows
in `realRows` from diagnostics in `diagnosticRows`.

To cap what a run can spend, see [Run options](#run-options).

## Benchmark

Xquik's X (Twitter) Tweet Scraper ran 3 benchmarks against 4 other tweet Actors.
It was the fastest in all 3. It also cost the least per useful tweet in all 3.

### Keyword search

Every Actor ran the same search & filters for 1,000 results. Xquik was 13.6x
faster than the fastest other Actor. It also cost the least per useful tweet.
Its median row had 67 fields, 1.3x the median of the others. A useful tweet is a
unique English original post with 10+ likes. It falls in the date range.

- `xquik/x-tweet-scraper` delivered 1,000 useful tweets at $0.000155 per useful
  tweet, 150.5 per second & 67 fields per row.
  [View run](https://console.apify.com/view/runs/km8s0cIJjtggX86Um)
- `xquik/x-tweet-scraper` delivered 1,000 useful tweets at $0.000155 per useful
  tweet, 171.1 per second & 67 fields per row.
  [View run](https://console.apify.com/view/runs/blvgyrkWnFcPVMBRe)
- `xquik/x-tweet-scraper` delivered 1,000 useful tweets at $0.000155 per useful
  tweet, 172.4 per second & 67 fields per row.
  [View run](https://console.apify.com/view/runs/LZJylnFyBIP2E9tPc)
- `xquik/x-tweet-scraper` delivered 1,000 useful tweets at $0.000155 per useful
  tweet, 169.3 per second & 67 fields per row.
  [View run](https://console.apify.com/view/runs/X0uaFNfgQZlr6FTTU)
- `scrapesmith/twitter-x-scraper-tweets-profiles-replies` delivered 871 useful
  tweets at $0.000173 per useful tweet, 10.7 per second & 35 fields per row.
  [View run](https://console.apify.com/view/runs/BBDAikcjXaGHb6hTC)
- `kaitoeasyapi/twitter-x-data-tweet-scraper-pay-per-result-cheapest` delivered
  436 useful tweets at $0.000222 per useful tweet, 8.1 per second & 46 fields
  per row. [View run](https://console.apify.com/view/runs/rINRh514vU77bjCRV)
- `apidojo/twitter-scraper-lite` delivered 326 useful tweets at $0.000434 per
  useful tweet, 9.3 per second & 54 fields per row.
  [View run](https://console.apify.com/view/runs/giM6ORTDaqcuTiWXd)
- `apidojo/tweet-scraper` delivered 642 useful tweets at $0.000623 per useful
  tweet, 12.5 per second & 55 fields per row.
  [View run](https://console.apify.com/view/runs/mPhpJSQHvEcC8HdoK)

### Filtered search

Every Actor searched "AI agent" with the same filters. A useful tweet is a
unique English original post by a verified author. It has 50+ likes & 10+
reposts. It dates from Oct 1 to 14, 2026. Xquik's runs asked for 200 results &
the others for 300. Xquik was 4.3x faster. It also cost the least per useful
tweet.

- `xquik/x-tweet-scraper` delivered 200 useful tweets at $0.000156 per useful
  tweet, 32.2 per second & 69 fields per row.
  [View run](https://console.apify.com/view/runs/YZ2xe6LhChMhTUau4)
- `xquik/x-tweet-scraper` delivered 200 useful tweets at $0.000156 per useful
  tweet, 29.8 per second & 69 fields per row.
  [View run](https://console.apify.com/view/runs/sBufY1TuZlKX7iZwo)
- `xquik/x-tweet-scraper` delivered 200 useful tweets at $0.000156 per useful
  tweet, 34.3 per second & 69 fields per row.
  [View run](https://console.apify.com/view/runs/xbcx6NaungO9hiuEw)
- `xquik/x-tweet-scraper` delivered 200 useful tweets at $0.000156 per useful
  tweet, 29.7 per second & 69 fields per row.
  [View run](https://console.apify.com/view/runs/QIc03AZAo6Ru34MiB)
- `scrapesmith/twitter-x-scraper-tweets-profiles-replies` delivered 238 useful
  tweets at $0.000191 per useful tweet, 7.2 per second & 35 fields per row.
  [View run](https://console.apify.com/view/runs/0zgJlgm6gzp5xmfcr)
- `kaitoeasyapi/twitter-x-data-tweet-scraper-pay-per-result-cheapest` delivered
  282 useful tweets at $0.000234 per useful tweet, 6.7 per second & 47 fields
  per row. [View run](https://console.apify.com/view/runs/JHsz1lGXBrYDxDGhj)
- `apidojo/twitter-scraper-lite` delivered 295 useful tweets at $0.000391 per
  useful tweet, 2.7 per second & 56 fields per row.
  [View run](https://console.apify.com/view/runs/Rpq8QDcXtZbbRtSWp)
- `apidojo/tweet-scraper` delivered 295 useful tweets at $0.000407 per useful
  tweet, 6.2 per second & 55 fields per row.
  [View run](https://console.apify.com/view/runs/72HVaNMQDhLebsyJY)

### User timeline

Every Actor read NASA's latest 100 posts without reposts. Xquik was about 3x
faster. It also cost the least per useful tweet. A useful tweet is a unique NASA
post that isn't a repost.

- `xquik/x-tweet-scraper` delivered 100 useful tweets at $0.000157 per useful
  tweet, 22.7 per second & 62 fields per row.
  [View run](https://console.apify.com/view/runs/5eqwTtfMKcfM9nQDA)
- `xquik/x-tweet-scraper` delivered 100 useful tweets at $0.000157 per useful
  tweet, 23.5 per second & 62 fields per row.
  [View run](https://console.apify.com/view/runs/ecDG3raO9YU4CDyQs)
- `xquik/x-tweet-scraper` delivered 100 useful tweets at $0.000157 per useful
  tweet, 23.1 per second & 62 fields per row.
  [View run](https://console.apify.com/view/runs/mwnvFfqrJNOydoOME)
- `xquik/x-tweet-scraper` delivered 100 useful tweets at $0.000157 per useful
  tweet, 25.6 per second & 62 fields per row.
  [View run](https://console.apify.com/view/runs/6wo6rjnJEDhkg7Uik)
- `kaitoeasyapi/twitter-x-data-tweet-scraper-pay-per-result-cheapest` delivered
  100 useful tweets at $0.000220 per useful tweet, 5.1 per second & 52 fields
  per row. [View run](https://console.apify.com/view/runs/p03W0TlijlZJeolJI)
- `scrapesmith/twitter-x-scraper-tweets-profiles-replies` delivered 65 useful
  tweets at $0.000238 per useful tweet, 7.9 per second & 37 fields per row.
  [View run](https://console.apify.com/view/runs/2Xct7qrufMKQO1xiX)
- `scrapesmith/twitter-x-scraper-tweets-profiles-replies` delivered 65 useful
  tweets at $0.000238 per useful tweet, 7.3 per second & 37 fields per row.
  [View run](https://console.apify.com/view/runs/tGAhPPAiVGhx2faJ8)
- `apidojo/tweet-scraper` delivered 63 useful tweets at $0.000635 per useful
  tweet, 3.9 per second & 57 fields per row.
  [View run](https://console.apify.com/view/runs/w7RLe7k1Ye2rKEzOu)
- `apidojo/twitter-scraper-lite` delivered 63 useful tweets at $0.000737 per
  useful tweet, 2.6 per second & 57 fields per row.
  [View run](https://console.apify.com/view/runs/HFrwZGnr1V0AHgye3)

All runs took place on 2026-10-15 & 2026-10-16 on the Bronze tier. Cost is the
customer's total spend per useful result. Ours includes the Apify usage our
customers pay. Fields per row is the median count of non-empty fields. That
count includes nested fields, & a list counts as 1. Open a run for its input,
log & dataset.

## Empty, partial & stopped runs

Xquik's X (Twitter) Tweet Scraper explains empty, partial & stopped runs for
free. The run status says why the run stopped. It also counts charged results &
targets read.

### Empty results

Check an empty result before you pay for another run. The `filtering` object in
reports & final diagnostics counts the rows your filters removed. Read
`serverFilteredRows`, `actorFilteredRows` & `pagesWithUnknownServerFiltering`.
You never pay result charges for filtered rows. A run writes 1 diagnostic with
these counts when the Actor's own filters removed rows (`actorFilteredRows`).
Rows your search operators rule out (`serverFilteredRows`), posts outside your
time window & a run that got no row at all write no record. Its status says why
& what to change, such as a broader search.

A run can finish below your limit when X has no more results. It reports
`outcome: "complete"` with `completionReason: "source_exhausted"`. Interrupted
runs keep their partial outcome & retry guidance.

### Partial runs

`failedSubtargets` counts queries & profile targets that stopped after an error.
Delivered rows stay in the dataset & count toward billing. An error never means
the target is missing. These runs use `completionReason: "partial_failure"`.

An interrupted run also writes a free `partial` diagnostic. Results already
delivered stay intact. The diagnostic reports `availableResults`,
`failedTargets`, `retryable` & `nextAction`. A successful Actor exit confirms
delivery. It does not confirm complete extraction.

### Stop causes

The status text names every cause of the stop. A run with a missing account & a
stalled search says both. `stopCauses` lists each cause with its own `message`,
`retryable` & `nextAction`. The causes are `target_not_found`,
`target_suspended`, `target_protected`, `search_unavailable`, `likes_hidden`,
`timeline_hidden`, `target_failed`, `pagination_safety_limit`, `reply_reach` &
`deadline_reached`. The run is `retryable` when any cause is.

### Missing & unavailable targets

A missing, protected or hidden target is not a failure. X has nothing to read
there. A hidden target is an account whose timeline is hidden to everyone. Its
empty page doesn't mean it posted nothing. The run reads every other target to
the end. It reports `outcome: "complete"`. Its completion reason comes from the
targets it read, such as `source_exhausted`. `failedSubtargets` leaves those
targets out. The status text & a free `complete` diagnostic count them. A run
without other rows writes a `zero-output` diagnostic instead.

A search that X cannot run counts as a failure. X shows "Something went wrong"
for such a search. The run stops it at once without retries. Hidden likes also
count as failures & stop at once. X shows who liked a tweet only to its author.
It shows an account's liked tweets only to that account.

When all failures concern unavailable targets, diagnostics set
`retryable: false`. Check target URLs or usernames & choose available public
accounts. Narrow any query that X cannot run or change its filters. Read
retweeters, replies or tweets instead of hidden likes. Other failures keep retry
guidance for unfinished targets.

The diagnostic names those targets in `unavailableTargets`. Each entry has the
`target` as you entered it, a `reason` & a `nextAction`. The reasons are the
codes listed under [Input status](#input-status), plus `list_not_found` and
`timeline_hidden`. `list_not_found` marks a list X did not find, which may be
private. `timeline_hidden` marks an account whose timeline is hidden to
everyone. The run still reads every other target & writes this diagnostic. A
search entry can also have a `fix`, such as the operator to remove. The list
holds every such target that fits 1 diagnostic, about 15,000 links, &
`unlistedTargets` counts any left out. Remove those targets from your input.

### Input status

Input status holds 1 entry at $0 per input that saved no tweets. Each entry has
the `input` you entered, an `icon`, a short `label`, a `reason` and a `message`
that says what happened and what to do. Open it as a JSON record on the
Output tab.

`not_found` means X has no such account or tweet, so check the username or link.
`suspended` means the account is suspended, and `protected` means its tweets are
private, so pick another account. `likes_hidden` means it hides its likes, so
read its tweets or replies. `invalid_target` means the run skipped the input,
such as a link to another site, so paste the profile or tweet link from X.
`duplicate` means an earlier input names the same target.

`no_results` means no tweets came back for the input, so widen any dates or
filters you set. `read_failed` means X didn't answer, and `not_read` means the
run stopped before it read the input, so run it again. `search_unavailable`
means X couldn't run the search, so try it again later. `result_limit` means the
run hit `maxItems` or its maximum cost before it saved rows for the input, so
raise either one. `already_saved` means every tweet found for the input is
already a row under another input.

A `duplicate` entry names the earlier input whose rows cover it. A username has
1 to 15 letters, numbers or underscores. A longer one is `invalid_target`.
Status entries cost $0 and never count toward `maxItems`. Set `inputStatus` to
false to skip them. Every row still names its input in `input`.

### Safety & time limits

A `completionReason` of `pagination_safety_limit` is not a read failure. The run
kept its valid rows. It then stopped a target before its last page of results.
The run reports incomplete extraction. `failedSubtargets` stays `0`. You pay
only for delivered rows.

The default Apify timeout is `0`, so runs have no time limit. The Actor
continues until it reaches your cap or runs out of eligible data. You can still
set a finite Apify timeout. Then a `completionReason` of `deadline_reached`
means that limit is near. The Actor tries to save the remaining rows & the
report before the limit. The final status shows how many rows the Actor saved.
Check Apify for the final charges. You pay once for each delivered row.

## Input

The Input tab lists every option. Give at least one of `startUrls`,
`twitterHandles`, `listIds`, `tweetIds`, `searchTerms` or `twitterContent`.
Their documented aliases work too. Every other field is optional.

Each of these is enough for a run.

- Paste a tweet URL into Start URLs.
- Paste a profile URL, or add the username to X (Twitter) handles.
- Use `from:user since:YYYY-MM-DD until:YYYY-MM-DD` as a search term for account
  backfills.
- Paste a List URL into Start URLs.
- Combine `twitterContent` with filters such as `from:`, `since:`, `min_faves:`
  & `filter:media` for advanced searches.

### Top supported search operators

| Operator                 | Example                   | Purpose                       |
| ------------------------ | ------------------------- | ----------------------------- |
| `from:`                  | `from:elonmusk`           | Only tweets by this user      |
| `to:`                    | `to:OpenAI`               | Only replies to this user     |
| `@`                      | `@nasa`                   | Mentions of this user         |
| `list:`                  | `list:123456`             | Tweets from list members      |
| `lang:`                  | `lang:en`                 | Filter by language            |
| `since:` / `until:`      | `since:2026-01-01`        | Date range                    |
| `min_faves:`             | `min_faves:100`           | Engagement threshold          |
| `min_retweets:`          | `min_retweets:50`         | Retweet threshold             |
| `filter:media`           | `filter:media`            | X media search operator       |
| `filter:videos`          | `filter:videos`           | X video search operator       |
| `filter:images`          | `filter:images`           | X image search operator       |
| `filter:links`           | `filter:links`            | Only tweets with links        |
| `filter:replies`         | `filter:replies`          | Only reply tweets             |
| `filter:quote`           | `filter:quote`            | Only quote tweets             |
| `filter:blue_verified`   | `filter:blue_verified`    | Only Premium users            |
| `-filter:replies`        | `-filter:replies`         | No reply tweets               |
| `-filter:nativeretweets` | `-filter:nativeretweets`  | No retweets                   |
| `-filter:quote`          | `-filter:quote`           | No quote tweets               |
| `OR`                     | `(from:nasa OR from:esa)` | Tweets that match either term |
| `#`                      | `#bitcoin lang:en`        | Tweets with this hashtag      |

X no longer searches `filter:vine`, `filter:consumer_video`, `filter:pro_video`,
`filter:news` or `retweets_of:`. A search with one of them ends at once. A free
diagnostic names the fix. Keep each query to 512 characters or fewer. Twitter
searches no more than that.

Date windows include the lower bound & exclude the upper bound. The Actor checks
both bounds before it adds or charges for each tweet.

For the full operator list, see Xquik's
[Twitter advanced search operators](https://github.com/Xquik-dev/x-twitter-advanced-search).

### Migrate from another tweet Actor

Paste the input you already use. Xquik's X (Twitter) Tweet Scraper reads the
field names other tweet Actors use. It maps them to its own fields. Canonical
names stay the documented default. An alias never drops a field & never changes
what you pay. The input form lists canonical fields only, so it stays short.
Aliases work in JSON, API, SDK, automation & saved task inputs.

Each line names the fields you already use, then the field they map to.

- `startUrls`, `urls`, `tweetUrls`, `postUrls`, `profileUrls`, `accountUrls` map
  to `startUrls`.
- `profileUrl`, as one string, maps to `startUrls`.
- `tweetIds`, `tweetIDs`, `tweets`, `postIds`, `lookupPostIds`, `tweet_ids`, or
  `tweetId` as one string map to `tweetIds`.
- `twitterHandles`, `usernames`, `user_names`, `userNameList`, `handles`,
  `screenNames`, `profileTweets` map to `twitterHandles`.
- `username`, `handle`, `screenName`, as one string, map to `twitterHandles`.
- `searchTerms`, `searchQueries`, `queries`, `search`, as a list or one search
  per line, map to `searchTerms`.
- `twitterContent`, `query`, `searchQuery` map to `twitterContent`.
- `maxItems`, `maxResults`, `max_results`, `resultsLimit`, `count`,
  `resultsCount`, `numberOfTweets`, `maxPosts`, `max_posts`, `max_items`,
  `maxTweets`, `tweetsDesired`, `maxTotalTweets` map to `maxItems`.
- `per_profile_limit` maps to `maxItemsPerTarget`.
- `sort` maps to `queryType`.
- `search_type`, `searchType`, `query_type`, `search_sort` map to `queryType`
  for `Top` & `Latest` in any case. `Media`, `Photos` & `Videos` turn on
  `filter:media`, `filter:images` & `filter:videos`.
- `tweetLanguage`, `language`, `contentLanguage` map to `lang`.
- `author`, `fromUser` map to `from`.
- `inReplyTo`, `toUser` map to `to`.
- `mentioning` maps to `@`.
- `start`, `startDate`, `timeSince` map to `since`.
- `end`, `endDate`, `timeUntil` map to `until`.
- `timeSinceUnix`, `sinceTime`, `timeUntilUnix`, `untilTime` map to
  `since_time`, `until_time`. They take Unix seconds, an ISO 8601 time or a
  date. A time without a zone reads as UTC.
- `timeWithinTime`, `withinTime` map to `within_time`.
- `timeWindowHours`, `timeWindow` map to `within_time`, as hours & as days.
- `timeSinceId`, `sinceId`, `timeMaxId`, `maxId` map to `since_id`, `max_id`.
- `quickDateRange` from the Google Search Scraper, such as `d7`, `w2`, `m1` or
  `y`, maps to `since_time`, counted back from the run start.
- `minimumFavorites`, `minLikes`, `min_likes`, `minFaves`, `engagementMinLikes`,
  `Minimum_likes` map to `min_faves`.
- `minimumRetweets`, `minRetweets`, `engagementMinRetweets` map to
  `min_retweets`.
- `minimumReplies`, `minReplies`, `engagementMinReplies`, `Minimum_replies` map
  to `min_replies`.
- `engagementMaxLikes`, `maxLikes`, `engagementMaxRetweets`, `maxRetweets`,
  `engagementMaxReplies` map to `engagement.maxLikes`, `engagement.maxRetweets`,
  `engagement.maxReplies`.
- `onlyImage`, `onlyImages`, `has_images` map to `filter:images`.
- `onlyVideo`, `onlyVideos`, `has_videos` map to `filter:videos`.
- `onlyWithMedia`, `mediaOnly` map to `filter:media`.
- `onlyQuote`, `onlyQuotes` map to `filter:quote`.
- `onlyTwitterBlue`, `usersBlueVerifiedOnly`, `blue_verified_only`,
  `onlyBlueVerified` map to `filter:blue_verified`.
- `engagementHasEngagement`, `hasEngagement` map to `filter:has_engagement`.
- `mediaHasLinks`, `has_links`, `requireLinks` map to `filter:links`.
- `mediaHasMentions`, `has_mentions`, `requireMentions` map to
  `filter:mentions`.
- `mediaHasHashtags`, `has_hashtags`, `requireHashtags` map to
  `filter:hashtags`.
- `mediaNewsOnly`, `mediaSafeContentOnly` map to `filter:news`, `filter:safe`.
- `mediaTypes`, with 1 type, maps to the `filter:` field of that type.
- `mediaSubtype` maps to `filter:media`, `filter:images` or `filter:videos`.
- `includeNativeRetweets`, `includeRetweets` map to `include:nativeretweets`.
- `excludeReplies`, `excludeRetweets`, `includeRetweets` set to false,
  `tweetTypesExclude` map to `tweetTypes.excludeReplies`,
  `tweetTypes.excludeRetweets` & `tweetTypes.excludeQuotes`.
- `tweetTypes` as a list with 1 type maps to `tweetTypes.replies`,
  `tweetTypes.quotes` or `tweetTypes.nativeRetweets`.
- `tweetSubtype` maps to `tweetTypes.replies` or `tweetTypes.quotes`.
  `self_threads` adds the operator `filter:self_threads`.
- `geotaggedNear`, `geoNear` map to `near`.
- `withinRadius`, `geoWithinRadius`, `geoWithin` map to `within`.
- `geoGeocode` maps to `geocode`.
- `tweetConversationId`, `tweetQuotedTweetId`, `tweetQuotedUserId` map to
  `conversation_id`, `quoted_tweet_id`, `quoted_user_id`.
- `cardName`, `tweetPollTypes` map to `card_name`.
- `search_query` maps to `twitterContent`.
- `profile_urls` maps to `startUrls` for links, `twitterHandles` for handles.
- `lookup_post_ids`, or `id` as one string map to `tweetIds`.
- `tweets` as 1 comma list maps to `tweetIds`.

Some fields have no field here. Each adds the Twitter search operator it stands
for to every search of the run. The run log lists the operators it added at the
start.

- `usersFromUsers`, `from_users`, `usersToUsers`, `to_users`, `usersListMembers`
  add `from:`, `to:` & `list:`. Several values run as alternatives, such as
  `(from:a OR from:b)`.
- `usersMentionUsers`, `mentioning_users` add `@name`.
- `usersExcludeFromUsers` adds `-from:`.
- `onlyVerifiedUsers`, `usersVerifiedOnly`, `verified_only` add
  `filter:verified`.
- `placeObjectId`, `geoPlaceId`, `placeId`, `place` add `place:`.
- `cardDomain` adds `card_domain:`.
- `appsSources`, `appsExcludeSources` add `source:` & `-source:`.
- `contentKeywords`, `contentExactPhrases`, `contentHashtags`,
  `contentCashtags`, each with 1 value, add the word, the quoted phrase, `#tag`
  & `$tag`.
- `contentExcludeKeywords`, `contentExcludeHashtags`, `exclude_words`,
  `hashtags_exclude` add `-word` & `-#tag`.
- With `all_words` & `exact_phrases`, every word & phrase must match.
- `any_words`, `hashtags_any` add alternatives, such as `(#a OR #b)`.
- `contentQuestionMarks` adds `?`.
- `contentEmoticons` adds `:)` for `positive`, `:(` for `negative`.
- `tweet_type` adds `filter:replies`, `filter:retweets` & their `-filter:`
  forms.

Modes named in words map to `mode`. `Advanced Search` maps to `search`,
`Get Tweet by ID` to `tweet`, `Get a Few Tweets` to `tweets`, `Get Replies` to
`replies`, `Get Quotes` to `quotes`, `Get Retweeters` to `retweeters` &
`Get Favoriters` to `favoriters`.

A pasted input behaves like this.

- Every source runs. An input with URLs, handles, search terms, List IDs & Tweet
  IDs runs them all. `maxItems` applies across the whole run.
- A search query next to `searchTerms` runs as 1 more term.
- A profile URL written as `x.com/@name` reads like `x.com/name`.
- When you set an alias & its canonical field, the canonical value wins. The run
  log names the alias that lost.
- The run log names every field the Actor ignores, such as `customMapFunction`.
  The Actor never drops a field silently.
- A row cap must be a whole number of 1 or more. `maxResults: 0` stops the run
  before it reads or charges anything.
- `quickDateRange: "m1"` reads the past month in every mode. Months & years
  count back on the calendar. Without h, d, w, m or y, the run stops before any
  read or charge.
- The Actor has no page unit. Replace `maxPages` with `maxItems`.
- The Actor has no `userId` or `user_ids` field. Put a user ID where a handle
  goes. It works in `twitterHandles`, profile URLs & after `from:`.
- Search operator fields such as `from`, `min_faves`, `since_time` &
  `filter:images` already use X's names. They need no mapping.
- A list that another Actor does not call all-of or any-of runs with 1 value.
  These lists are `contentKeywords`, `contentExactPhrases`, `contentHashtags`,
  `contentCashtags`, `usersMentionUsers`, `mediaTypes` & `tweetTypes`. With more
  values the run stops before any read or charge. Its message says how to write
  them as 1 search term.
- `search_type` set to `People` or `Lists`, `source_mode` set to `followers`, an
  `engagementLevel` preset & the mode `Get Similar Tweets` stop the run before
  any read or charge. The message names the Actor or the field to use.
- `category` set to `tweets` or `info` changes nothing. The job of another
  Actor, such as `followers`, `user_info` or `replies`, stops the run. It reads
  & charges nothing. The message names that Actor.

### Console & API input

The Console form has these controls.

- Mode, Output Variant, Field Style, Output Preset & Sort By are validated
  dropdowns.
- Start URLs & Profile URLs accept strings or `{ "url": "..." }` objects. Their
  JSON editors keep both API formats.
- Structured filters offer grouped controls, so you need no nested JSON.
- The form hides flat operators that a filter group already covers. JSON, API,
  SDK, automation & saved task inputs still accept them.
- Max Items & Max Items Per Target accept whole numbers of 1 or more. Engagement
  thresholds accept whole numbers of 0 or more.

Use canonical fields in new integrations. The aliases in the migration table
above stay available. `includeRaw` is an alias for `outputVariant: "raw"`. Older
`outputVariant` values such as `compact` & `full` still work as Legacy output.
The form labels them as Legacy aliases.

## Output

Each tweet row is a JSON object with the metadata X makes available. The dataset
& run-report schemas give each field a title, description & example. AI agents
can read them without guessing what a field means.

Sample values are illustrative. Your runs return live data from X.

```json
{
  "input": "https://x.com/jack",
  "id": "20",
  "text": "just setting up my twttr",
  "createdAt": "Tue Mar 21 20:50:14 +0000 2006",
  "retweetCount": 500,
  "replyCount": 120,
  "likeCount": 5000,
  "quoteCount": 80,
  "viewCount": 1200000,
  "bookmarkCount": 300,
  "lang": "en",
  "url": "https://x.com/jack/status/20",
  "author": {
    "id": "12",
    "username": "jack",
    "name": "jack",
    "followers": 6000000,
    "verified": true
  },
  "isNoteTweet": false,
  "isQuoteStatus": false,
  "isReply": false,
  "conversationId": "20"
}
```

Export the dataset as JSON, CSV, Excel or HTML.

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

- Use a dot for a field inside an object, such as `author.id`. Case &
  underscores do not matter.
- Every row keeps its `id`.
- With `fields`, a field a row lacks arrives as `null`. Every row then has the
  same columns.
- A wrong field name stops the run before it reads & charges nothing.
- If names cannot be checked, the run reads on & lists unseen names last.
- The run ignores a map function or jq filter written for another Actor.

Name a computed column in `fields` or `renameFields` to add it.

| Column              | Formula                                                                            |
| ------------------- | ---------------------------------------------------------------------------------- |
| `totalEngagement`   | `likeCount` + `replyCount` + `retweetCount` + `quoteCount`. A missing count adds 0 |
| `engagementRate`    | `totalEngagement` × 100 ÷ the author's `followers`, to 4 decimals                  |
| `engagementPerView` | `totalEngagement` × 100 ÷ `viewCount`, to 4 decimals                               |

`totalEngagement` is `null` for a row without those counts. A rate is `null`
when its divisor is missing or 0.

## Run options

- Set Apify's max total charge to cap run cost. Leave `maxItems` empty to get
  the most rows that budget allows. Set `maxItems` when you want fewer tweets.
- Set `maxTotalChargeUsd` in the Apify API, or Max cost per run in Console.
  Apify passes that limit to the Actor as `ACTOR_MAX_TOTAL_CHARGE_USD`. The
  Actor turns it into the maximum billable row count.
- Pass `tweetIds` to look up many tweets at once. Paste a profile URL to read
  one account's posts.
- With many queries, set `includeSearchTerms: true` to tag each result with its
  search term.
- Set `queryType: "Latest + Top"` to run both Twitter search modes in one run.
  Deduplication & result caps apply across both.
- Use Xquik account or keyword monitors for continuous alerts and signed
  webhooks.

### Always use the latest build

Select `latest` for every run to get every published fix.

If you pick no build, Apify runs Xquik's X (Twitter) Tweet Scraper on its
`latest` default. Console runs & standard API examples inherit that default.

Saved tasks can override the Actor default. Schedules & task integrations reuse
that choice. Keep every override set to `latest`.

Apify does not redirect exact build numbers to `latest`. Replace pinned numbers
with `latest`. Use an exact build only for a temporary rollback or to reproduce
a run.

Read Apify's
[build tags](https://docs.apify.com/platform/actors/development/builds-and-runs/builds),
[run options](https://docs.apify.com/platform/actors/running/runs-and-builds) &
[task documentation](https://docs.apify.com/platform/actors/running/tasks).

## Related Xquik Actors

Choose the Actor that returns the data you need.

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
- [X (Twitter) Follower Scraper](https://apify.com/xquik/x-follower-scraper)
  scrapes followers, following, List members, subscribers & Community members as
  profile rows. Use it when you need audience or member lists. From $0.00015 per
  profile.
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

Xquik's X (Twitter) Tweet Scraper delivered 150.5 to 172.4 useful tweets per
second. That was in the keyword search [benchmark](#benchmark). Runtime depends
on your input, the result count & X availability.

### Do searches return every matching post?

Yes, until the matches run out or you reach `maxItems`. Results hold only posts
that match your query. You pay for each post once.

### Which search operators work?

Twitter advanced search supports authors, recipients, mentions, dates,
engagement, media & location. See
[Top supported search operators](#top-supported-search-operators) for examples.

### Can I use the Apify API to run this?

Yes. See the [API tab](https://apify.com/xquik/x-tweet-scraper/api) for Python,
JavaScript & cURL examples.

### Can I schedule recurring scrapes?

Yes. Use Apify's built-in
[scheduling](https://docs.apify.com/platform/schedules) to run Xquik's X
(Twitter) Tweet Scraper on a cron.

### Can I get a custom solution?

Yes. Describe what you need in the
[Issues tab](https://apify.com/xquik/x-tweet-scraper/issues). Xquik also offers
a dashboard, a REST API, an MCP server & webhooks. Find Xquik's website on its
[Apify profile](https://apify.com/xquik).

### Is it legal to scrape Twitter data?

Xquik's X (Twitter) Tweet Scraper requests public X fields. Results can contain
personal data. Confirm a lawful purpose & follow the privacy rules that apply to
you. Ask qualified counsel when unsure.

### Where do I get help?

Open an issue in the
[Issues tab](https://apify.com/xquik/x-tweet-scraper/issues) with the run ID.
