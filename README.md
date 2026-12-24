# SupportCheck

An on-chain answer to **"is the version I run still supported?"**, written as a GenLayer Intelligent Contract.

You register a product, the version you run, and the public URL of its support or end-of-life page (for example a page on endoflife.date). Anyone can then call `check()`: GenLayer validators read the page, find the release line that contains your version (3.9.7 belongs to line 3.9) and that line's end-of-life date, and must agree before the result is stored.

## Model reads, code decides

The model only **extracts** three things: the release line, the end-of-life date (`YYYY-MM-DD`) and a quote copied from the page. Plain Python in the contract decides everything else:

| Rule | Done by |
| --- | --- |
| The release line really contains your version (3.9 contains 3.9.7, not 3.90.1 or 13.9.0) | code |
| The date is a real calendar date (no 2025-02-30) | code |
| One quote on the page contains **both** the line and the date, each as its own token | code |
| The quote really appears on the page (whitespace-insensitive) | code |
| The product is named on the page **or in the registered URL** (JSON data pages such as `endoflife.date/api/python.json` never repeat the name inside the data) | code |
| The support status | code |

## No clock needed

The contract stores the grounded line and date, not a status that would go stale. The status is computed **on read** for a date you pass in (`YYYY-MM-DD`), with plain date arithmetic (checked against Python's `datetime` in the tests):

- `SUPPORTED`: more than 90 days left
- `ENDING_SOON`: 90 days or fewer left
- `END_OF_LIFE`: the end-of-life date is today or already past
- `UNKNOWN`: nothing grounded was found. Never treated as supported.

`is_supported(id, today)` is true for `SUPPORTED` and `ENDING_SOON` only.

## Consensus

`check()` uses `gl.eq_principle.prompt_comparative`: `status`, `verdict`, `line` and `eol` must match between the leader and the validators; the quote may differ. If they disagree the round is `Undetermined` and nothing is stored. A cut-off or empty model reply is retried inside the leader, up to 3 tries, and the checks are never loosened.

## Safety rules

- Only public `https://` URLs; page and product text are fenced as untrusted data (`<` and `>` escaped).
- Page limit 14,000 characters, plain dotted numeric versions (up to 4 parts), at most 10 entries per wallet.
- An unreachable page keeps the previous answer and records `last_note = UNREACHABLE`.

## API

Write: `register(product, version, url) -> id`, `check(entry_id)`.
Read: `get_entry`, `get_support`, `status_on(entry_id, today)`, `is_supported(entry_id, today)`, `get_entries_by_owner`, `get_recent`.

## Tests

`tests/test_supportcheck.py`: 24 tests that run without GenLayer (a small stand-in for the `genlayer` module). They check the date maths against `datetime`, every grounding rule, retries, limits and the views, and were mutation-checked: each safety rule was broken on purpose and a test failed every time.

```
python -m pytest tests -q
```

## Limits

- The contract is only as trustworthy as the page you register. A sentence that really is on that page can be quoted, even if the page itself is wrong or hostile. Register official pages.
- The URL check is weaker than a page check: it only shows the registered URL names the product. The quote rules still apply in full.
- Only the first 14,000 characters are read, and the date must be written as `YYYY-MM-DD` on the page; other date formats give `UNKNOWN`.
- A line with no end-of-life date gives `UNKNOWN`, not "supported forever".
- Testnet contract on GenLayer Studio.
