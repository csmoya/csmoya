### Carlos Moya

**I build AI products with Claude Code writing most of the code, and I open-source the checks that keep them honest,
including the runs that came out red.**

Principal PM in conversational AI · Valencia · co-founder of Product Beers

#### Build it, get found, get heard

One repo for each thing you have to get right when you build alone with AI. Each one started as something that went
wrong in my own product, [Memory Brain](https://memorybrain.ai), and each one runs on a fictional example in a minute.

| You want to | Repo | What it caught |
|---|---|---|
| Ship code an agent wrote without it breaking | **[how-i-build-with-ai](https://github.com/csmoya/how-i-build-with-ai)** | Two assistants open at once wrote over each other: 20 of 40 new notes survived, with every test green |
| Stay quoted in ChatGPT, Perplexity and Google's AI answers | **[stay-cited-by-ai-search](https://github.com/csmoya/stay-cited-by-ai-search)** | A deploy from a partial copy of the site left 23 indexed pages returning 404 for a week. Now no publish can ship less than is live |
| Talk about what you build without getting banned | **[how-i-tell-my-story](https://github.com/csmoya/how-i-tell-my-story)** | In one week, 53 of 236 threads got silence instead of a reply. Of the 44 posts reviewed a week later, 43 had an answer |
| Give AI agents a company memory that knows when it's wrong | **[open-company-brain](https://github.com/csmoya/open-company-brain)** | Runs on a real B2B canon of about 1,300 notes, with [ten findings](https://github.com/csmoya/open-company-brain/blob/main/docs/findings.md) that changed the design |

The personal version is **[Open Brain](https://github.com/Memory-brain/open-brain)**: 46 docs, 23 Claude Code skills and
the Python engines behind a Markdown vault of about 10,500 notes. Memory Brain puts that brain inside ChatGPT and
Claude, and [its Obsidian plugin](https://github.com/csmoya/memorybrain-obsidian-plugin) brings it back to your vault.

#### Three things the measurements taught me

- **A field empty in 0 of 171 decisions wasn't a discipline problem.** ([finding 1](https://github.com/csmoya/open-company-brain/blob/main/docs/findings.md#1-a-mechanism-built-on-a-field-nobody-could-fill)) It was incomputable: forty
  decisions shared one capture date, so none could "supersede" another. The fix was a second clock
  (when it happened vs. when it was written), not a reminder to fill it in.
- **Graph expansion looked like +23 pp of recall. It was +4.** The signal had been evaluated
  against the same log it was learned from. Re-measured leaving one session out, the graph
  barely helped; query expansion held at +16.9 pp (95% CI +7.8 to +26.5).
  ([finding 4](https://github.com/csmoya/open-company-brain/blob/main/docs/findings.md#4-the-graph-looked-like-23-pp-of-recall-it-was-4))
- **My first test suite could not fail.** Reintroducing real bugs, two of three mutations
  passed. Now no test counts until it has been seen failing on the bug it claims to cover.
  ([finding 6](https://github.com/csmoya/open-company-brain/blob/main/docs/findings.md#6-the-first-test-suite-could-not-fail))

#### Before this

Principal Product Manager at [Landbot](https://landbot.io), where I set what its AI does next; my first project was the
AI chat widget (retrieval, agentic flows, eval-driven quality). Before that, 10+ years in startups: Citibox (support
tickets down 85%), head of product at Timingsense, and Splitfy, a group-gifting platform I co-founded (210K active
users, €1M+ in transactions, six people). I also co-founded Product Beers, Valencia's largest product community.

The decisions, the evals and the thresholds that can go red are mine; the code is mostly Claude's.

[LinkedIn](https://www.linkedin.com/in/csmoya/) · [memorybrain.ai](https://memorybrain.ai) · [Memory-brain on GitHub](https://github.com/Memory-brain)
