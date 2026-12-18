# Changelog

## 2026-12-18

369 records.

- ChatGPT dots email now reaches Plus too, and on Plus, Pro, and Business a dot can start emails to other people and read their replies. Rewrote dots-073, dots-074, dots-075, dots-076, dots-078, dots-079, dots-080, and the email part of any-022 to match OpenAI's help page as read on December 18, 2026, and added dots-090 (when other people can email the dot).
- Updated the free question pages [How do I give my ChatGPT dot its own email address?](https://agentfieldnotes.pages.dev/questions/chatgpt-dot-own-email-address/) and [Why didn't my ChatGPT dot act on my email?](https://agentfieldnotes.pages.dev/questions/chatgpt-dot-did-not-act-on-email/) for the same changes and the stricter rules for mail from your own domain (DKIM).
- Updated [ChatGPT dot setup fails with a 403](https://agentfieldnotes.pages.dev/questions/chatgpt-dot-setup-account-is-not-accessible/) with the forum reports up to December 17, 2026, including one setup error that was fixed by switching the desktop app from Codex to ChatGPT. There is still no reported fix for the 403 itself.
- dots-007: the dot's messaging handle is separate from its email address.

## 2026-12-17

Still 368 records.

- Added a free question page: [Does Meta's Muse support MCP, and how does it connect to other apps?](https://agentfieldnotes.pages.dev/questions/meta-muse-mcp-and-connectors/) We read all 20 articles in Meta's Muse Help Centre on December 17, 2026; none mentions MCP.
- Rewrote duet-061: Claude Duet is on by default for Team plans from December 17, 2026, so the tip now says what to check when a Team member still cannot see it.

## 2026-12-16

Still 368 records.

- Added a free [agent skill](skills/personal-agent-help/SKILL.md) that looks up a problem with one of the five products through the site search and confirms the answer on the official page.
- Rewrote duet-016 and corrected any-018: the limit resets given during the Claude Duet research preview expired on December 15, 2026.
- Updated the question page on [a ChatGPT dot that cannot be set up](https://agentfieldnotes.pages.dev/questions/chatgpt-dot-setup-account-is-not-accessible/) with a newly reported case, where the request succeeds (201) but setup never finishes.

## 2026-12-15

The 368 records are unchanged.

- Added a free question page on [whether the Pickle app has an API or MCP, and which apps it connects to](https://agentfieldnotes.pages.dev/questions/pickle-api-mcp-and-app-connections/).
- The site search now lists matching question pages before records, puts free records first when scores are equal, and returns the free records on the product you named when nothing matches.

## 2026-12-14

368 records, up from 358. 359 are documentation records: Meta Muse 52, ChatGPT dots 89, Gemini Tasks 71, Pickle 59, Claude Duet 63, cross-agent comparisons 25. The 9 tested records on Meta Muse are unchanged.

- Claude Duet left research preview on December 10, 2026. Rewrote the Duet records that described the waitlist, the five launch countries, the plans, the devices, model choice, usage limits, browser control, payments setup, and data deletion. Added 6 Duet records (duet-058 to duet-063): taking control of its cloud browser and handing it back, "Allow once" and standing rules, reminders and routines, Team plan settings, deleting Duet data, and working with projects, Claude Code, and Cowork.
- Added 4 ChatGPT dots records (dots-086 to dots-089): when a dot ignored a stop or acted without approval, removing a card or freezing Wallet, the numbers in a Business dot's email address, and a Plus or Pro charge on an account that still shows Free. Corrected dots records whose pages changed, including the dot's own email address (now on Pro and Business, Plus coming soon), 1Password in the cloud browser, and Wallet support.
- Corrected gemini-012 (tasks appear in the sidebar only with History on) and the cross-agent comparisons that mention these changes.
- Re-read the official pages for ChatGPT dots, Gemini Tasks, Pickle, and Claude Duet. The Meta help pages still could not be opened, so Meta Muse and cross-agent records keep their earlier date.
- The site search (`/api/search` and the MCP `search_records` tool) now also returns the free question pages that match, under `questions`. Each question in `llms-full.txt` now starts with the address of its page.
- Rewritten and new records have not been through the second check against the source. They are marked `"audited": false`.

## 2026-12-09

358 records, up from 320. 349 are documentation records: Meta Muse 52, ChatGPT dots 85, Gemini Tasks 71, Pickle 59, Claude Duet 57, cross-agent comparisons 25. The other 9 are a new kind, described next.

- Added 9 [tested records](https://agentfieldnotes.pages.dev/tested/) on Meta Muse. Each says what we saw when we tried something once, when, and what we did not check. They were tried by an assistant operated by the publisher, not by a person. Two are free in full: muse-t03 and muse-t05. The other products have not been tested.
- Every record now has a `kind`: `documentation` or `tested`. Tested records have `observed` and `not_checked` instead of `fact`, and no `source_url`, `last_verified`, or `audited`. If your program reads `fact` from every record in `all.json`, check `kind` first.
- Added 29 documentation records. The largest groups cover the email address a ChatGPT dot can now have, Gemini skills, and Gemini on the Mac.
- Corrected records whose official pages had changed: dots-009, dots-016, duet-017, gemini-017, gemini-023, any-021, and any-022.
- Re-read the official pages for ChatGPT dots, Gemini Tasks, Pickle, and Claude Duet. We could not open the Meta help pages this time, so the Meta Muse and cross-agent records keep their 2026-12-07 date.
- Added free [question pages](https://agentfieldnotes.pages.dev/questions/) that answer five common problems in full. The one about a dot that cannot be set up also uses public reports from users, shown apart from the official pages.
- New records, and records rewritten because a page changed, have not been through the second check against the source. They are marked `"audited": false`.

## 2026-12-07

Website added: <https://agentfieldnotes.pages.dev/>. It shows the situation line and official source of every record, the free records as pages, a JSON search endpoint (`/api/search?q=`), `llms.txt`, and a Markdown twin of each page. The records themselves are unchanged.

First version. 320 records: Meta Muse 52, ChatGPT dots 72, Gemini Tasks 59, Pickle 56, Claude Duet 56, cross-agent comparisons 25.
