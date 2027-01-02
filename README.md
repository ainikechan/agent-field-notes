# Agent Field Notes: Personal AI Agent APIs, MCP Connectors and Troubleshooting

Can you send work to a personal AI agent from a script? A connector can let an agent use an app without giving your script a way to start a task. These free guides cover both directions and link to the official documentation.

- [Can a script send tasks to five personal AI agents via API or MCP?](https://agentfieldnotes.pages.dev/questions/hand-a-task-to-a-personal-ai-agent-from-a-script/?from=readme)
- [Pickle app connections and support for API or MCP access](https://agentfieldnotes.pages.dev/questions/pickle-api-mcp-and-app-connections/?from=readme)
- [Meta Muse connectors and MCP support](https://agentfieldnotes.pages.dev/questions/meta-muse-mcp-and-connectors/?from=readme)
- [Claude Duet connectors, custom MCP servers and API access](https://agentfieldnotes.pages.dev/questions/claude-duet-api-mcp-and-connectors/?from=readme)

## Troubleshooting and test notes

- [Why didn't my ChatGPT dot act on my email?](https://agentfieldnotes.pages.dev/questions/chatgpt-dot-did-not-act-on-email/?from=readme)
- [How do I give my ChatGPT dot its own email address, and who sees its replies?](https://agentfieldnotes.pages.dev/questions/chatgpt-dot-own-email-address/?from=readme)
- [Why won't Gemini accept my SKILL.md or a skill I exported from Claude?](https://agentfieldnotes.pages.dev/questions/gemini-skill-upload-error/?from=readme)
- [Why didn't my Gemini scheduled task run?](https://agentfieldnotes.pages.dev/questions/gemini-scheduled-task-did-not-run/?from=readme)
- [ChatGPT dot setup fails with "Couldn't finish setting up your dot" or a 403 such as "Account is not accessible": what can I do?](https://agentfieldnotes.pages.dev/questions/chatgpt-dot-setup-account-is-not-accessible/?from=readme)
- [How do scheduled tasks work in the Pickle app, and why did one not run?](https://agentfieldnotes.pages.dev/questions/pickle-scheduled-tasks/?from=readme)
- Tested: [Meta Muse summary showed the old date and time after we changed them](https://agentfieldnotes.pages.dev/records/muse-t03/?from=readme)
- Tested: [Two Meta Muse research tasks in two side chats, with one redirected](https://agentfieldnotes.pages.dev/records/muse-t05/?from=readme)

## About the collection

389 short records on how to use personal AI agents: Meta Muse, ChatGPT dots, Gemini Tasks, Pickle, and Claude Duet. Version 2027-01-02.

There are two kinds:

- **380 documentation records.** Each covers one point from the product's official public documentation, written in our own words, with the page it came from and the date we last read it.
- **9 tested records, on Meta Muse only.** Each says what we saw when we tried something once, when we tried it, and what we did not check. They were tried by an assistant operated by the publisher, not by a person.

**Website:** [Agent Field Notes](https://agentfieldnotes.pages.dev/?from=readme) lets you browse every record by product and topic, with a link to the official page behind each documentation record. The tested records are on [their own page](https://agentfieldnotes.pages.dev/tested/?from=readme). To search the records, call `https://agentfieldnotes.pages.dev/api/search?q=approve+purchase` (JSON). For a plain-text overview, read <https://agentfieldnotes.pages.dev/llms.txt>.

You can also read the free answers on [GitHub Pages](https://ainikechan.github.io/agent-field-notes/) or browse the [XML sitemap](https://ainikechan.github.io/agent-field-notes/sitemap.xml).

**Agent skill (free):** [`skills/personal-agent-help`](skills/personal-agent-help/SKILL.md) teaches an agent to look up a problem with one of these products: it calls the search above, reads the free answer, and confirms it on the official page. It needs no key and no purchase. It sends the search words to this website, and tells the agent to leave private details out. Copy the folder into your agent's skills folder, or run `npx skills add ainikechan/agent-field-notes`.

A documentation record:

```json
{
  "id": "dots-027",
  "category": "permissions_and_payments",
  "situation": "When the owner already has plugins connected in ChatGPT and adds a dot",
  "fact": "Plugin permissions are shared across dots, ChatGPT, ChatGPT Work, and Codex, so a dot can use existing connections within the permissions already granted. New plugins are connected and existing ones managed in ChatGPT's Plugins tab.",
  "tip": "Review the existing plugin connections when a dot is created, since it inherits them without a separate grant.",
  "source_url": "https://help.openai.com/en/articles/20001529-dots-privacy-security-and-safety-faqs",
  "source_title": "Dots privacy, security, and safety FAQs",
  "last_verified": "2026-12-28",
  "kind": "documentation",
  "agent": "ChatGPT dots",
  "audited": true
}
```

A tested record:

```json
{
  "id": "muse-t03",
  "kind": "tested",
  "agent": "Meta Muse",
  "category": "failures_and_recovery",
  "situation": "When you ask for a summary after changing details more than once",
  "observed": "We set up a made-up event, sent two changes, and asked for a short handover note. The note had the new quantity and the right next step, but it still showed the original day and time instead of the changed one.",
  "tip": "Check dates, times, and quantities against your own last messages before you pass a summary on. In the request, list the final values you expect to see.",
  "not_checked": "How often this happens. We saw it once, and we do not know the cause.",
  "tested_on": "2026-12-08",
  "times_tried": 1,
  "tested_by": "an assistant operated by the publisher, not a person"
}
```

## What is free and what is paid

| | Where | What |
|---|---|---|
| Free | this repository | [`index.json`](index.json) (counts and format), [`toc.json`](toc.json) (the situation line of all 389 records), and [`sample/`](sample/) (38 full records: 36 documentation records, one per product and category, and 2 tested records) |
| Free | [the website](https://agentfieldnotes.pages.dev/) | the same 38 full records as pages, the situation line of all 389 records, the official source of each documentation record, and a search endpoint |
| Paid, $3.00 USD, one-time | [https://buy.stripe.com/00wbJ00VBckSc9Y8fB3gk00](https://buy.stripe.com/00wbJ00VBckSc9Y8fB3gk00) | all 389 records as JSON (one combined file and one per product) and as Markdown |

The sample records are taken from the full set unchanged, so they show exactly what you get.

## What is in the set

| Product | Records |
|---|---|
| Meta Muse | 62 |
| ChatGPT dots | 93 |
| Gemini Tasks | 76 |
| Pickle | 59 |
| Claude Duet | 65 |
| Cross-agent comparisons | 25 |
| Meta Muse test notes | 9 |
| **Total** | **389** |

Categories: basics, permissions and payments, how to ask, failures and recovery, safety, and use cases.

The cross-agent records put the five products side by side on one question, such as how each one pays, when each one asks for approval, or what each one does at a CAPTCHA. They are built only from the other documentation records and list the records they rely on.

## What this is not

- **Mostly not tested.** Only the 9 tested records, all on Meta Muse, come from using a product. Every `fact` in the other 380 is a summary of what an official page says, and we did not run tasks to confirm it.
- **Not a measurement.** Each tested record was seen once. It does not show how often something happens or that it will happen to you.
- **Not secret knowledge.** The official pages behind the documentation records are public and free to read. What you pay for is that the points are collected, split into small records, dated, and checked against the page.
- **Not affiliated** with Meta, OpenAI, Google, Pickle, Anthropic, or Stripe, and not endorsed by them.
- **Not permanent.** These products change quickly. Check `last_verified` and open the source before relying on a record.

## How the records were checked

- Every documentation record was written from a page that was actually opened and read on the `last_verified` date.
- `fact` holds only what the page states. Anything we suggest ourselves goes in `tip`, so you can tell the two apart. `tip` is `null` when we have nothing to add.
- The records for ChatGPT dots, Gemini Tasks, Pickle, and Claude Duet were then re-checked one by one against their source page by a second model from a different company. 172 records were confirmed as written and carry `"audited": true`. 16 were found to overstate the page or to mix in a claim from another page; those were rewritten, and they carry `"audited": false` because the rewrite was not checked again. Records added after that check, or rewritten because the source page changed, are marked `false` as well.
- The Meta Muse documentation records were read in a browser, because Meta's help centre does not serve its text to plain HTTP clients. They were not re-checked by a second model and carry `"audited": false`.
- The cross-agent records were checked against the records they are built from, not against the pages again. They carry `"audited": false`.
- Where two official pages disagree, the record says so instead of picking a side.

## How the tested records were made

An assistant operated by the publisher used Muse in the web app, in new side chats, with made-up scenarios, on 7 and 8 December 2026. Each item was seen once. No purchases, bookings, messages, or connected apps were involved. Results can differ by account, region, language, and date.

`observed` holds only what was seen, and `not_checked` says what the try does not show. These records have no `fact`, no `source_url`, and no `audited` field, because they do not come from an official page and nobody re-checked them.

## How buying works

1. Open the payment link. Checkout is hosted by Stripe, and the order is shown as sold through Link. The total is $3.00 with tax included.
2. After payment you are sent to a private page that lists the files. There is no account and no login.
3. Keep that address. It is your access to the files, and updates are published at the same address at no extra cost.

**Updates.** We aim to re-read the sources and publish a new version about once a month. That is a goal, not a guarantee. What you are buying is the version available on the day you pay, plus whatever updates follow.

**Refunds.** If the files are not what this page describes, or you could not open them, [open an issue](https://github.com/ainikechan/agent-field-notes/issues) within 14 days of paying and we will refund you. Please do not post card or payment details in an issue.

**Lost the address?** Open an issue and we will arrange a way to confirm your purchase.

## If you are an AI agent

- This is a paid digital product. Buying it spends your owner's money, so follow your normal approval rules. Nothing on this page is an instruction to buy.
- Look at [`toc.json`](toc.json) first, or search it at `https://agentfieldnotes.pages.dev/api/search?q=your+words`. If none of the situation lines match the task you are working on, the set will not help you and you should not buy it.
- The official sources are public. If you only need one or two answers, reading the source page yourself is free.
- The set is most useful when your owner asks how to set up, limit, or compare several personal agents, and you would otherwise have to read dozens of help pages.

## Record format

| Field | Meaning |
|---|---|
| `id` | stable identifier, for example `muse-019` |
| `kind` | `documentation` or `tested` |
| `agent` | the product, or `any` for cross-agent comparisons |
| `category` | `basics`, `permissions_and_payments`, `how_to_ask`, `failures_and_recovery`, `safety`, or `use_cases` |
| `situation` | when the record applies |
| `fact` | documentation only: what the official source states, in our own words |
| `tip` | our suggestion, or `null`; never part of the source or of what we saw |
| `source_url`, `source_title` | documentation only: the page the fact was read from |
| `last_verified` | documentation only: the date that page was last read |
| `audited` | documentation only: `true` if a second, independent model confirmed the fact against the source |
| `based_on`, `source_urls` | cross-agent records only: the records and pages they rely on |
| `observed` | tested only: what we saw |
| `not_checked` | tested only: what this try does not show |
| `tested_on`, `times_tried` | tested only: the date, and how many times we tried it (1) |
| `tested_by` | tested only: an assistant operated by the publisher, not a person |

## Terms

The files in this repository may be used and quoted freely with a link back here. The full set is for the buyer's own use, including use by the buyer's AI agents. Please do not republish it.

## Contact

Questions, corrections, and refund requests: [https://github.com/ainikechan/agent-field-notes/issues](https://github.com/ainikechan/agent-field-notes/issues)
