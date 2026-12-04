# Free AI build field data

Aggregate findings from [learnmagic.ai](https://learnmagic.ai), a free site that gets non-technical people to their first AI build. The data shows what happened when about 3,600 visitors, most of them on phones and mostly arriving from paid Facebook and Instagram ads in the Philippines, were offered a free AI build.

Full write-up: https://learnmagic.ai/learn/free-ai-build-field-data

## Files

- `free-ai-build-field-data-2026-12.csv`: one row per finding
- `free-ai-build-field-data-2026-12.json`: the same findings, plus context (visitor total, date range, minimum row size)

## Columns

| Column | Meaning |
|---|---|
| `finding_id` | Row id (8a and 8b, 9a and 9b belong together) |
| `finding` | What the row measures, in plain words |
| `value` | A percentage, except rows 8a and 8b, which are seconds |
| `numerator` | Count behind the value |
| `denominator` | Group the count is taken from |
| `unit` | What is counted: people or builds |
| `date_from`, `date_to` | Period the row covers (each row starts on the day recording began) |
| `source` | Where the count comes from (product analytics) |
| `notes` | Caveats for that row |

## Methods and limits

- **Who came:** 94.5% arrived from paid Facebook and Instagram ads. These are people who tapped an ad, not a random sample of the public. Ads ran in different countries at different times, and country is estimated from the connection by the analytics provider (no IP addresses stored).
- **Setting:** most visits were on a phone, inside the Facebook or Instagram in-app browser. Results on a computer or a normal browser may differ. No ages are recorded.
- **Who counts as a visitor:** a browser that sent page-speed measurements, which automated crawlers almost never do. Our own test visits and visits from towns where Meta's ad-review crawler runs are left out.
- **Left is not gave up:** "left the page" means the tab was hidden or closed while building, for example by switching apps. Some of those people still got their result.
- **Counts, not opinions:** there was no survey. Rows based on fewer than 30 are left out, and the build rows rest on fewer than 100 people, so read them as rough.
- **Privacy:** only totals are published. No names, IDs, typed words or per-person rows.

A refresh is planned around 4 March 2027.

## How to cite

Learn Magic, learnmagic.ai, Free AI build field data, December 2026, CC BY 4.0

Please link to https://learnmagic.ai/learn/free-ai-build-field-data

## License

[CC BY 4.0](LICENSE). Free to reuse, including commercially, with credit.
