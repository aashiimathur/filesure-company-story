# Company filing report

A single-page report that turns a company's raw filings JSON into a story a business owner can read in about a minute. The built-in data (Tarangini Packaging Private Limited) is made up.

It shows a short summary, latest revenue and profit, yearly charts, a timeline, a list of items to check, and the filings behind them.

## Open it

Open `index.html` in a browser. There is no build step, server or library.

To try other data, expand **Try another file**, then choose a `.json` file or paste JSON and click **Show report**. **Restore default** brings back the built-in data.

Input must be an object with a `filings` list. Each record needs an `id` and a `form`. Accounts also use `financial_year` (such as `2021-22`), `unit`, `revenue` and `profit`.

## Data issues it catches

| Issue | What the page does |
|---|---|
| Record with no ID or form | Skips it and flags it |
| Exact duplicate, after matching date formats | Counts it once |
| Same ID, different content | Keeps both |
| `DD/MM/YYYY` date | Reads it as ISO and flags it |
| Unreadable date | Keeps the original text |
| Accounts with an unreadable financial year | Leaves them out of the charts |
| Two or more accounts for one year | Prefers one noted "Revised", then the latest filing date |
| Units in rupees or crores | Converts to lakhs for calculation |
| Unknown unit, or non-numeric revenue or profit | Does not chart the affected value |
| Lakh figure that looks like crores | Hatches it and offers an "If crores (unverified)" view |
| Late accounts | Flags them |
| Gaps in accounts or annual returns | Lists the missing years |
| No accounts for the year after the latest one | Flags it, from 31 December after that year ends |
| Loan repaid before it was registered (same lender and amount) | Flags it |

The page never edits source values. The filings table shows them as filed, with exact duplicates removed. A first financial year that starts after 1 April is marked as partial and is not annualised.

## CONFIG

These are at the top of the script in `index.html`.

| Option | Default | Meaning |
|---|---|---|
| `unitToLakh` | rupees, lakhs, crores | Multiplier that converts each unit to lakhs |
| `suspectRatio` | `20` | Flags a lakh value when each adjacent set of accounts has at least this many times its revenue |
| `years` | `10` | Years shown before "Show all" |
| `page` | `50` | Filings per "Load more" |
| `flags` | `12` | Items to check shown before "Show all" |
| `accountsDue` | `"-12-31"` | Accounts filed after this date, in the calendar year the financial year ends, are flagged |

`accountsDue` is this page's own threshold, not a legal deadline.

## Quick tests

| Paste | Expected |
|---|---|
| Nothing | "No filings found. The input is empty." |
| `{` | "This isn't valid JSON." with details |
| `{}` | Asks for a `filings` list |
| `{"filings":[]}` | "No filings found." |

With the default data, check that S1081 is counted once, 2021-22 uses S1171, 2020-21 shows "No accounts in file", and the toggle changes S1239.

## Limits

- Financial years are assumed to run April to March.
- The crores check is a heuristic. It can miss errors or flag real changes.
- A missing filing means it is not in this file, not that it was never filed.