# SupportCheck app

A single-page web app for the **SupportCheck** Intelligent Contract on GenLayer Studio: "is the version I run still supported?"

You add versions as `product | version | support page link`. GenLayer validators read the page and find the release line that contains your version (3.9.7 belongs to line 3.9) and that line's end-of-life date. The model only extracts the line, the date and a quote. Plain code in the contract checks that the line really contains your version, that the date is a real calendar date, that one quote on the page contains both, and that the quote is really on the page. The contract has no clock: the app asks it for the status on **today's date in your browser** and the contract does the date arithmetic (`SUPPORTED`, `ENDING_SOON` for 90 days or fewer, `END_OF_LIFE`, or `UNKNOWN`, which is never treated as supported). The app then applies your policy (block on end of life, or strict).

- Contract: `0x5190FcB7512d3bdfe07d9ED3bA35b0c47D94d4C9` (GenLayer Studio, GenVM v0.4). Source and tests: the `supportcheck` repo.
- Needs MetaMask on the GenLayer Studio network and a little Studio GEN for fees.
- A write is only reported as done after the app reads the change back from the contract. If the fee estimate fails three times, nothing is sent.
- The contract is only as trustworthy as the page you register. Dates must be written as YYYY-MM-DD; only the first 14,000 characters are read.

Try it: connect, press **Load example**, **Add to chain**, then **Check all not-yet-checked**.
