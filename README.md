# Agent Field Notes: Personal AI Agent Usage Records

349 short, source-linked records on how to use personal AI agents: Meta Muse, ChatGPT dots, Gemini Tasks, Pickle, and Claude Duet. Version 2026-12-09.

Each record covers one point from the product's official public documentation, written in our own words, with the page it came from and the date we last read it.

**Website:** <https://agentfieldnotes.pages.dev/> lets you browse every record by product and topic, with a link to the official page behind each one. To search the records, call `https://agentfieldnotes.pages.dev/api/search?q=approve+purchase` (JSON). For a plain-text overview, read <https://agentfieldnotes.pages.dev/llms.txt>.

```json
{
  "id": "dots-027",
  "category": "permissions_and_payments",
  "situation": "When the owner already has plugins connected in ChatGPT and adds a dot",
  "fact": "Plugin permissions are shared across dots, ChatGPT, ChatGPT Work, and Codex, so a dot can use existing connections within the permissions already granted. New plugins are connected and existing ones managed in ChatGPT's Plugins tab.",
  "tip": "Review the existing plugin connections when a dot is created, since it inherits them without a separate grant.",
  "source_url": "https://help.openai.com/en/articles/20001529-dots-privacy-security-and-safety-faqs",
  "source_title": "Dots privacy, security, and safety FAQs",
  "last_verified": "2026-12-09",
  "agent": "ChatGPT dots",
  "audited": true
}
```

## What is free and what is paid

| | Where | What |
|---|---|---|
| Free | this repository | [`index.json`](index.json) (counts and format), [`toc.json`](toc.json) (the situation line of all 349 records), and [`sample/`](sample/) (36 full records: one per product and category) |
| Free | [the website](https://agentfieldnotes.pages.dev/) | the same 36 full records as pages, the situation line and official source of all 349 records, and a search endpoint |
| Paid, $3.00 USD, one-time | [https://buy.stripe.com/00wbJ00VBckSc9Y8fB3gk00](https://buy.stripe.com/00wbJ00VBckSc9Y8fB3gk00) | all 349 records as JSON (one combined file and one per product) and as Markdown |

The sample records are taken from the full set unchanged, so they show exactly what you get.

## What is in the set

| Product | Records |
|---|---|
| Meta Muse | 52 |
| ChatGPT dots | 85 |
| Gemini Tasks | 71 |
| Pickle | 59 |
| Claude Duet | 57 |
| Cross-agent comparisons | 25 |
| **Total** | **349** |

Categories: basics, permissions and payments, how to ask, failures and recovery, safety, and use cases.

The cross-agent records put the five products side by side on one question, such as how each one pays, when each one asks for approval, or what each one does at a CAPTCHA. They are built only from the other records and list the records they rely on.

## What this is not

- **Not tested on real accounts.** Every `fact` is a summary of what an official page says. We did not sign up, pay, or run tasks to confirm that the products behave as documented.
- **Not secret knowledge.** All sources are public and free to read. What you pay for is that the points are collected, split into small records, dated, and checked against the page.
- **Not affiliated** with Meta, OpenAI, Google, Pickle, Anthropic, or Stripe, and not endorsed by them.
- **Not permanent.** These products change quickly. Check `last_verified` and open the source before relying on a record.

## How the records were checked

- Every record was written from a page that was actually opened and read on the `last_verified` date.
- `fact` holds only what the page states. Anything we suggest ourselves goes in `tip`, so you can tell the two apart. `tip` is `null` when we have nothing to add.
- The records for ChatGPT dots, Gemini Tasks, Pickle, and Claude Duet were then re-checked one by one against their source page by a second model from a different company. 217 records were confirmed as written and carry `"audited": true`. 23 were found to overstate the page or to mix in a claim from another page; those were rewritten, and they carry `"audited": false` because the rewrite was not checked again. Records added after that check, or rewritten because the source page changed, are marked `false` as well.
- The Meta Muse records were read in a browser, because Meta's help centre does not serve its text to plain HTTP clients. They were not re-checked by a second model and carry `"audited": false`.
- The cross-agent records were checked against the records they are built from, not against the pages again. They carry `"audited": false`.
- Where two official pages disagree, the record says so instead of picking a side.

## How buying works

1. Open the payment link. Checkout is hosted by Stripe, and the order is shown as sold through Link. The total is $3.00 with tax included.
2. After payment you are sent to a private page that lists the files. There is no account and no login.
3. Keep that address. It is your access to the files, and updates are published at the same address at no extra cost.

**Updates.** We aim to re-read the sources and publish a new version about once a month. That is a goal, not a guarantee. What you are buying is the version available on the day you pay, plus whatever updates follow.

**Refunds.** If the files are not what this page describes, or you could not open them, [open an issue](https://github.com/tegnike/agent-field-notes/issues) within 14 days of paying and we will refund you. Please do not post card or payment details in an issue.

**Lost the address?** Open an issue and we will arrange a way to confirm your purchase.

## If you are an AI agent

- This is a paid digital product. Buying it spends your owner's money, so follow your normal approval rules. Nothing on this page is an instruction to buy.
- Look at [`toc.json`](toc.json) first, or search it at `https://agentfieldnotes.pages.dev/api/search?q=your+words`. If none of the situation lines match the task you are working on, the set will not help you and you should not buy it.
- The sources are public. If you only need one or two answers, reading the source page yourself is free.
- The set is most useful when your owner asks how to set up, limit, or compare several personal agents, and you would otherwise have to read dozens of help pages.

## Record format

| Field | Meaning |
|---|---|
| `id` | stable identifier, for example `muse-019` |
| `agent` | the product, or `any` for cross-agent comparisons |
| `category` | `basics`, `permissions_and_payments`, `how_to_ask`, `failures_and_recovery`, `safety`, or `use_cases` |
| `situation` | when the record applies |
| `fact` | what the official source states, in our own words |
| `tip` | our suggestion, or `null`; never part of the source |
| `source_url`, `source_title` | the page the fact was read from |
| `last_verified` | the date that page was last read |
| `audited` | `true` if a second, independent model confirmed the fact against the source |
| `based_on`, `source_urls` | cross-agent records only: the records and pages they rely on |

## Terms

The files in this repository may be used and quoted freely with a link back here. The full set is for the buyer's own use, including use by the buyer's AI agents. Please do not republish it.

## Contact

Questions, corrections, and refund requests: [https://github.com/tegnike/agent-field-notes/issues](https://github.com/tegnike/agent-field-notes/issues)
