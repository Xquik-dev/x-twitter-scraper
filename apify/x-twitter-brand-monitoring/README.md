**English** ·
[Español](https://github.com/Xquik-dev/x-twitter-scraper/blob/master/apify/x-twitter-brand-monitoring/README.es.md)
·
[Türkçe](https://github.com/Xquik-dev/x-twitter-scraper/blob/master/apify/x-twitter-brand-monitoring/README.tr.md)
·
[简体中文](https://github.com/Xquik-dev/x-twitter-scraper/blob/master/apify/x-twitter-brand-monitoring/README.zh-CN.md)
·
[日本語](https://github.com/Xquik-dev/x-twitter-scraper/blob/master/apify/x-twitter-brand-monitoring/README.ja.md)
·
[한국어](https://github.com/Xquik-dev/x-twitter-scraper/blob/master/apify/x-twitter-brand-monitoring/README.ko.md)
·
[Deutsch](https://github.com/Xquik-dev/x-twitter-scraper/blob/master/apify/x-twitter-brand-monitoring/README.de.md)
·
[Français](https://github.com/Xquik-dev/x-twitter-scraper/blob/master/apify/x-twitter-brand-monitoring/README.fr.md)
·
[Italiano](https://github.com/Xquik-dev/x-twitter-scraper/blob/master/apify/x-twitter-brand-monitoring/README.it.md)

Xquik requires a [paid Apify plan](https://apify.com/pricing). Free-plan runs
return only a notice and 0 scraped or generated items.

[![Framer connects Xquik MCP to coding agents](https://img.youtube.com/vi/4UOSpoOoC3Y/maxresdefault.jpg)](https://youtu.be/4UOSpoOoC3Y?t=367)\
[Watch how Framer uses Xquik scrapers](https://youtu.be/4UOSpoOoC3Y?t=367)
with Claude Code, Codex, Cursor & more, from 6:07.

Xquik is the world's fastest & cheapest X (Twitter) scraper service with the
most complete X data. Xquik's X (Twitter) Brand Monitoring tracks your brand
mentions with relevance, sentiment & customer-experience answers. Most other
Apify Actors charge before filtering or deduplicating. Xquik charges only for
delivered, unique, filter-matching results. AI costs are included in the
per-tweet price. You need no AI account, tokens or key.

Track Twitter mentions & run Twitter social listening with AI between runs.
Xquik's **X (Twitter) Brand Monitoring with AI Analysis** collects every
matching tweet. It answers relevance, sentiment & customer-experience questions
for each post with AI. It compares those answers with an earlier dataset, so you
see what changed. Every row keeps the original tweet data. Exports, reviews &
follow-up analysis need no second scrape.

Watch a brand, a product line or a campaign for complaints, praise & purchase
questions. Brief support & marketing teams from real posts. Keep a history of
how customers talk about you from run to run.

> Xquik is an independent third-party service. Not affiliated with X Corp.
> "Twitter" and "X" are trademarks of X Corp.

## Why use X (Twitter) Brand Monitoring with AI Analysis?

- **Share of voice per brand.** The summary gives mentions, share of voice &
  engagement per brand & alias.
- **Alerts on what changed.** Add an earlier run's dataset ID to
  `monitor.baselineDatasetId`. `monitor.changedRows` lists mentions whose
  decisions moved, ready for a webhook.
- **Top mentions per brand.** Each brand lists its 3 most engaged mentions per
  answer category.
- **Spot namesakes.** A relevance probability flags mentions that aren't about
  your brand.
- **Analyze your own text.** Paste reviews, replies or drafts in `texts` for the
  same answers. The run fetches nothing from X.
- **Spreadsheet-ready answers.** The `Flat answers` view & CSV or Excel exports
  show 1 column per question.
- **Ask your own questions.** Replace the defaults with up to 8 questions in
  `analysis.questions`.
- **No accounts or keys.** The price includes AI-powered analysis. You need no
  AI key, X account or X API key.

### Complete results

- Large date ranges come back whole & fast.
- Searches return every match, whatever operators you combine.
- Filtered pages come back full until the results run out.
- Each answer holds the fullest data X has for it.

### Accurate rows

- Search results hold every post that matches your query & nothing else.
- Word & phrase matching works in every language & script.
- Language filters work for every language X tags.
- Protected accounts & private Lists get a clear answer, not an empty page.
- Reposts carry the full original text.
- Every ID in a row stays exact.
- Mentions, links, hashtags & highlights line up with the text.
- Verified badges match what `x.com` shows.
- Rows hold public data only.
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
- Reads finish the moment their rows arrive.
- Stalled Actor calls recover on their own.

### Fair billing

- Bad input costs nothing & tells you what to fix.
- AI analysis bills only the posts it analyzed.
- Actors charge only for delivered, unique, matching rows.
- A restarted run never charges twice.
- Runs stay within your spend cap & still write their diagnostics.
- AI Actors don't bill failed or skipped analyses.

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
- Support can see exactly what a request or run returned.

### Built for agents

- Actors accept input written for other Actors.
- Every run says why it ended & whether to retry.

### Rich data

- Posts carry note text, edits, Community Notes, reach labels, reply controls &
  live events.
- Rows carry source apps, media counts & professional account data.
- Media comes with variants, alt text, sizes & availability reasons.
- AI answers carry probabilities, confidence & a question version.
- AI analysis reads each post's images with its text, at no extra cost.
- Changes across analysis runs don't flip on noise.

### Quality checks

- Every field X shows is served, left out on purpose or proven absent.
- Xquik tests every read live against X.

## What data does X (Twitter) Brand Monitoring with AI Analysis return?

- **Every field of the source tweet.** Text, author, counts, media, links,
  quoted & replied posts stay beside the answers.
- **Typed answers.** Each row has a relevance probability, a sentiment category
  with probabilities & a customer-experience category.

## How to monitor a brand on X

1. Add search terms, profile handles, tweet URLs or tweet IDs. For example,
   search `(Sony OR "WH-1000XM5") headphones lang:en`.
2. Set `maxItems` & the extraction filters your task needs. Examples include
   date bounds, minimum likes & reply exclusion.
3. Put your brand names & aliases under `analysis.targets` & describe the brand
   in `analysis.context`.
4. Start the run, then keep the dataset ID for your next comparison.
5. On the next run, add `monitor.baselineDatasetId` with that ID. Keep
   questions, targets, context & context limits unchanged so answers stay
   comparable. The comparison reads that dataset, so it works even when that run
   skipped its summary.

```json
{
  "searchTerms": ["(Sony OR \"WH-1000XM5\") headphones lang:en"],
  "maxItems": 100,
  "analysis": {
    "targets": [
      { "name": "Sony", "aliases": ["Sony headphones", "WH-1000XM5"] }
    ],
    "context": "Consumer headphones & customer service."
  },
  "monitor": {
    "baselineDatasetId": "YOUR_PREVIOUS_DATASET_ID",
    "maxBaselineRows": 100000
  }
}
```

Targets guide classification. They do not create search queries or remove
irrelevant tweets. Choose search terms & filters that match your research.

### What the monitor answers

| Question            | Answer                                           |
| ------------------- | ------------------------------------------------ |
| Brand relevance     | Probability that the tweet discusses your target |
| Sentiment           | Positive, negative, mixed, neutral or unclear    |
| Customer experience | Customer, prospect, observer or unclear          |

Use relevance probabilities to review ambiguous namesakes. Sentiment describes
the author's expressed attitude toward the target.

### How comparisons work

| Comparison status      | Meaning                                        |
| ---------------------- | ---------------------------------------------- |
| `first_run`            | No baseline was supplied                       |
| `new_to_baseline`      | This tweet ID was absent from the baseline     |
| `unchanged`            | Every comparable decision matches              |
| `changed`              | At least 1 decision differs                    |
| `not_comparable`       | Metadata, IDs or matching settings are missing |
| `analysis_unavailable` | This tweet has no successful analysis          |

Answers compare by decision. A `choice` answer compares by its category. A
`score` answer compares by its nearest level. A `probability` answer compares by
its yes-or-no decision at 0.5. Small AI differences & shifts that keep the
decision stay `unchanged`.

`changes` lists each changed question with its `previous` & `current` decision.
Changes may come from AI variation, new context or edited source data. They do
not prove changed facts, & an absent tweet does not prove deletion.

The baseline limit, `maxBaselineRows`, defaults to 100,000 rows. Duplicate tweet
IDs, loading failures & changing dataset sizes stop comparison before
collection. They never become an empty baseline.

## Analyze your own text

Paste your own drafts, replies, reviews or notes in `texts`. Xquik's X (Twitter)
Brand Monitoring analyzes them. It fetches nothing from X.

```json
{
  "texts": [
    "The new update is great, but sync still drops on mobile.",
    "Support fixed my issue in 10 minutes. Thank you."
  ]
}
```

- Each text becomes 1 row with the same `analysis` answers as a tweet.
- `tweet.id` is `text:1`, `text:2` & so on, & `tweet.type` is `text`.
- Each analyzed text costs the same $0.0003 as an analyzed tweet.
- With `texts` set, the run analyzes only those texts. Run X targets separately.

## How much does it cost to monitor a brand on X?

Xquik's X (Twitter) Brand Monitoring costs from $0.0003 per analyzed tweet. It
charges no start fee. The price includes collection & AI costs. You need no AI
account, tokens or key. The price covers up to 8 questions & 64,000 bytes of
context per tweet. Each question definition may use up to 8,000 bytes.

For more volume, [pick an Apify plan](https://apify.com/pricing) with more
prepaid usage.

Extraction filters & deduplication run before analysis. You never pay for
filtered-out or duplicate rows. Failed analyses, skipped analyses & diagnostic
rows have no result charge. Apify bills platform usage for compute, storage &
transfer separately at your plan's rates. The Pricing tab shows it.

## Input & output examples

The input above is copy-ready. An abbreviated output row looks like this.

```json
{
  "tweet": { "id": "2100344867507327087", "text": "…", "likeCount": 6409 },
  "analysis": {
    "status": "succeeded",
    "answers": [
      { "questionId": "relevance", "type": "probability", "probability": 0.97 },
      {
        "questionId": "sentiment",
        "type": "choice",
        "value": "neutral",
        "confidence": 0.88
      },
      {
        "questionId": "experience",
        "type": "choice",
        "value": "observer",
        "confidence": 0.69
      }
    ]
  },
  "monitor": { "status": "unchanged", "changedQuestionIds": [], "changes": [] }
}
```

Each result contains `tweet`, `analysis` & `monitor`. Answers include types,
question versions & available probabilities. `analysis.contextAvailability`
reports missing quote, reply, author & media context. A row with a failed or
skipped analysis keeps the collected tweet & a `reason`. Its answer list is
empty.

Free diagnostics in the key-value store explain invalid inputs, missing results
& interrupted collection. The run report separates collected rows, charged
analyses & pending charges.

## Run summary & flat answers

A run writes an `analysis-summary` record to its key-value store in 3 cases.

- It hits a problem or is large.
- Its comparison finds a changed, new or not comparable tweet.
- It has `alwaysSaveRunRecords` on.

Other runs skip the record, including the first run of a series. Their status
names the top answer, like `Top sentiment is negative in 2 of 5 results`. A
comparison without a change states `No change since the earlier run`. A run that
hits a problem or is large also writes `run-report`. So does a run with
`alwaysSaveRunRecords` on. `run-report` repeats the summary under
`results.analysisSummary`.

The summary counts analyzed, failed & skipped rows. It sums engagement &
summarizes every question.

- `targets` reports mentions, share of voice & engagement per brand or alias.
- Each `targets` entry has `top`, its 3 most engaged mentions per answer
  category. Use it to alert on the strongest negative & positive mentions.
- Each `targets` entry has `choices`, the answer split among tweets that mention
  that brand.
- The `sentiment` block lists the 3 most engaged positive & negative mentions
  under `top`.
- `relevance` counts the mentions that are about the brand.
- `monitor.changedRows` lists tweets whose decisions moved since the baseline.
  Send them to a webhook or an alert.
- With `monitor.baselineDatasetId` set, the `monitor` block counts comparison
  statuses. It lists up to 50 changed rows.
- Every row lists `sourceDomains`, the hostnames it links to.

The summary rounds numbers to 4 decimals. An empty run reports counts of 0 &
`null` means.

Every result row also carries `answers`, a flat map keyed by question ID. Each
value is the chosen category, score or probability. The `Flat answers` dataset
view & CSV or Excel exports show 1 column per question. The columns sit beside
the tweet, so spreadsheets need no JSON parsing. Failed & skipped rows carry an
empty map.

## Task examples

Choose from 50 public tasks. Each starts from a real English search & a bounded
`maxItems`. It includes ready-made targets, context & the overview dataset view.
Edit the search or targets before running.

- [Monitor Nike brand mentions on X](https://apify.com/xquik/x-twitter-brand-monitoring/examples/monitor-nike-brand-mentions-on-x)
- [Monitor Starbucks brand mentions on X](https://apify.com/xquik/x-twitter-brand-monitoring/examples/monitor-starbucks-brand-mentions-on-x)
- [Monitor Tesla brand mentions on X](https://apify.com/xquik/x-twitter-brand-monitoring/examples/monitor-tesla-brand-mentions-on-x)
- [Monitor Spotify brand mentions on X](https://apify.com/xquik/x-twitter-brand-monitoring/examples/monitor-spotify-brand-mentions-on-x)
- [Monitor Netflix brand mentions on X](https://apify.com/xquik/x-twitter-brand-monitoring/examples/monitor-netflix-brand-mentions-on-x)
- [Monitor Airbnb brand mentions on X](https://apify.com/xquik/x-twitter-brand-monitoring/examples/monitor-airbnb-brand-mentions-on-x)
- [Monitor Uber brand mentions on X](https://apify.com/xquik/x-twitter-brand-monitoring/examples/monitor-uber-brand-mentions-on-x)
- [Monitor Peloton brand mentions on X](https://apify.com/xquik/x-twitter-brand-monitoring/examples/monitor-peloton-brand-mentions-on-x)
- [Monitor Shopify brand mentions on X](https://apify.com/xquik/x-twitter-brand-monitoring/examples/monitor-shopify-brand-mentions-on-x)
- [Monitor Notion brand mentions on X](https://apify.com/xquik/x-twitter-brand-monitoring/examples/monitor-notion-brand-mentions-on-x)
- [Monitor Duolingo brand mentions on X](https://apify.com/xquik/x-twitter-brand-monitoring/examples/monitor-duolingo-brand-mentions-on-x)
- [Monitor Lululemon brand mentions on X](https://apify.com/xquik/x-twitter-brand-monitoring/examples/monitor-lululemon-brand-mentions-on-x)

The remaining tasks cover more brands, topics & markets on the Actor page.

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

## FAQ & support

Answers to common questions, then where to get help.

### Do I need an AI account, X account or X API key?

No. Xquik's X (Twitter) Brand Monitoring includes AI costs in its price. You
need no AI account, tokens or key. You also need no X account or X API key.

### Can I use my own questions?

Yes. Custom `analysis.questions` replace the defaults. Send 1 to 8 `choice`,
`score` or `probability` questions. Choice questions accept 2 to 255 categories.
Score questions need at least 2 ordered levels. Keep the same questions across
runs you want to compare.

### Why did a row come back with a failed or skipped analysis?

`analysis.status` is `failed` or `skipped`. The Actor collected & delivered the
tweet, but the AI analysis did not complete. `analysis.reason` names the cause.
`context_limit` means your context & targets leave no room for the tweet.
`service_unavailable` means the analysis service was briefly unavailable. These
rows carry no result charge. Shorten `analysis.context` or rerun the affected
IDs.

The Actor still analyzes a tweet longer than `maxContextBytes`. It cuts quoted &
replied-to posts first, then the tweet. `analysis.contextAvailability.postText`
is then `truncated`. Raise `maxContextBytes` up to 64,000 to keep more text.

### Does the analysis verify facts?

No. Answers describe what the post expresses & how the post frames it.
Probabilities express AI confidence, not truth. Review important classifications
against the original tweet, which every row keeps.

### Does the AI read the images in a tweet?

Yes. The AI reads up to 4 images per tweet, at no extra cost. It finds a brand
shown only as a logo or storefront. Images of tweets X marks sensitive stay
unread. Set `analysis.images` to `false` to analyze the text alone.
`analysis.contextAvailability.media` is `images` when the AI read them.

### Which languages work?

Extraction supports every language X serves. We validate analysis on English
customer scenarios first. Other supported languages return answers with the same
structure. `unclear` categories & probabilities show uncertainty in every
language.

### Can I keep only tweets about a topic or with a kind of photo?

Yes. Set `topic`, such as `"the Rust programming language"`, to keep only the
tweets about it. Or set `imageShows` to `charts`, `screenshots`,
`product_photos`, `memes`, `people` or your own words, such as `"a rocket"`, to
keep only the tweets whose photos show it. Only photos X doesn't mark sensitive
are checked. The AI checks each collected tweet first, and only matching tweets
are analyzed, saved & charged. Each saved tweet carries `tweet.topicScore` or
`tweet.imageScore`. A run whose tweets rarely match stops early, and its status
says why. Set 1 of them, not both.

### How do I limit cost?

Filters, deduplication & `maxItems` run before analysis. You pay only for
unique, filter-matching tweets. Use precise search operators, date bounds &
engagement floors. Start with a small `maxItems` to check answer quality before
a large run.

### Is it legal to analyze X (Twitter) data?

The Actor requests public X fields. Results can contain personal data. Confirm a
lawful purpose & follow applicable privacy rules. Ask qualified counsel when
uncertain.

### Can I use the API, schedules & integrations?

Yes. See the [API tab](https://apify.com/xquik/x-twitter-brand-monitoring/api)
for Python, JavaScript & cURL examples. Use Apify
[schedules](https://docs.apify.com/platform/schedules) for recurring runs. Pass
the previous dataset ID as `monitor.baselineDatasetId` to see what changed.
Apify integrations also connect runs to webhooks, Make, Zapier, n8n & Google
Sheets.

### Where do I get help?

Open an issue in the
[Issues tab](https://apify.com/xquik/x-twitter-brand-monitoring/issues) with the
run ID. Free diagnostics in the key-value store explain runs that need
attention. A run that gets no row back says why in its status.
