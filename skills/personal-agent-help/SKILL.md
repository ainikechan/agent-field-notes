---
name: personal-agent-help
description: Look up how a consumer AI agent product behaves and what to do when it fails. Covers Meta Muse, ChatGPT dots, Gemini scheduled tasks, Pickle, and Claude Duet. Use when the user asks why their dot, Muse, Gemini task, Pickle, or Duet did not run, did not act, asks for approval, hits a usage limit, or fails during setup, or wants to compare these products on permissions, payments, or availability. Not for building agents with an API or SDK.
---

# Personal agent help

Search a dated set of notes on five consumer AI agents, then confirm the answer on the official page it came from.

## Before you search

The search runs on a public website, so the words you send leave this machine. Send only the product and the symptom or error text. Leave out names, email addresses, account or case numbers, and anything copied from the user's private data. If the user does not want outside requests, skip the search and open the official help pages at the end of this file.

## Steps

1. Reduce the problem to the product plus two to five words, for example `dot setup 403` or `gemini scheduled task did not run`.
2. Search. No key or account is needed:

   ```sh
   curl -sG "https://agentfieldnotes.pages.dev/api/search" \
     --data-urlencode "q=dot setup 403" \
     --data "from=skill"
   ```

   Optional filters: `agent` (`muse`, `dots`, `gemini`, `pickle`, `duet`, `any`), `category` (`basics`, `permissions_and_payments`, `how_to_ask`, `failures_and_recovery`, `safety`, `use_cases`), and `limit`.
3. Read `questions` first. Each one is a free page that answers the question in full. Open its address if it matches.
4. Then read `results`. Items with `free: true` include the full text. For the rest you get only the situation line and the official page in `source_urls`. Open that page and read the answer there. It is free.
5. If there is a `no_match`, the notes do not cover it. That does not mean the feature is missing. Go to the official help pages.
6. Answer the user with the official page and the date it was last checked. These products change often, so open the page again before advice about money, deletion, or access.

## Keep these apart when you answer

- `documentation` notes summarise an official page. Nobody ran the product to confirm them.
- `tested` notes say what was seen when something was tried once. They cover Meta Muse only.
- User reports on a question page are not confirmed by the vendor. Say so.

## Cost

The search, the question pages, and the records marked free cost nothing, and they are enough for the steps above. The publisher also sells the full set of records. Do not buy it, or suggest that it is needed, to answer one question. Buying anything needs the user's approval.

## Official help pages

- Meta Muse: https://www.meta.com/help/
- ChatGPT dots: https://help.openai.com/
- Gemini: https://support.google.com/gemini/
- Pickle: https://www.pickle.com/help
- Claude Duet: https://support.claude.com/

The notes come from Agent Field Notes (https://agentfieldnotes.pages.dev/), which is not affiliated with any of these companies.
