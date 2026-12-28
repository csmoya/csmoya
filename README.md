### Carlos Moya

Principal Product Manager at [Landbot](https://landbot.io), based in Valencia. I set the strategy
and roadmap for what Landbot's AI does next. My first project there was redesigning the AI chat
widget: RAG-based knowledge retrieval, agentic conversation flows and eval-driven quality control.

Before that, 10+ years in startups: revenue and usage of a parcel-locker platform at Citibox
(support tickets down 85%), head of product at Timingsense, and Splitfy, a group-gifting platform
I co-founded (210K active users, €1M+ in transactions, six people). I also co-founded
Product Beers, Valencia's largest
product community.

I also build knowledge systems for teams and AI agents and measure whether they work.
Most of what I know about them came from the measurements that came out negative.

**In 30 seconds:** I ship a product, [Memory Brain](https://memorybrain.ai), with Claude Code writing most of the
code. The repos below are how I keep that honest: checks that go red, findings I publish when they go against me, and
fictional examples you can run in a minute.

#### What's here

**[open-company-brain](https://github.com/csmoya/open-company-brain)** — a company's shared
memory that knows when it's wrong. A Claude skill plus a standard-library Python instrument that
turns a git repo of Markdown notes into a canon where every note has an owner, an expiry date and
a reliability label, measured against gates that can go red. It runs on a real B2B SaaS canon of
about 1,300 notes built from calls, Slack threads and code. The repo ships the engine, a fictional
example company you can run in one minute, and [ten findings](https://github.com/csmoya/open-company-brain/blob/main/docs/findings.md)
that changed the design.

**[Open Brain](https://github.com/Memory-brain/open-brain)** — the personal version:
46 docs, 23 Claude Code skills and the Python engines behind a Markdown vault of about 10,500
notes. It is the open method behind [Memory Brain](https://memorybrain.ai), which puts that brain
inside ChatGPT and Claude. [Memory Brain for Obsidian](https://github.com/csmoya/memorybrain-obsidian-plugin) brings it
back into your vault as Markdown, synced both ways.

**[How I build with AI](https://github.com/csmoya/how-i-build-with-ai)** — how I ship an MCP server
that Claude mostly wrote without it breaking: every promise has a test that fails when it breaks,
every push stops if something got riskier, and real usage says what to build next. It runs on a
fictional server, with a [demo you can break in the browser](https://csmoya.github.io/how-i-build-with-ai/).

**[Stay cited by AI search](https://github.com/csmoya/stay-cited-by-ai-search)** — keep a site
quoted in ChatGPT, Perplexity and Google's AI answers: zero-dependency Python checks that stop a
publish which would make pages unquotable, undated, unattributed or gone.

These two are the open versions of what I run before every deploy of Memory Brain. Its code stays
private; these repos keep the engine and fictional examples.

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

#### How I work

I build with Claude Code. The decisions, the evals and the thresholds that can go red are mine,
and I publish the negative results with the same detail as the positive ones.

[LinkedIn](https://www.linkedin.com/in/csmoya/) · [memorybrain.ai](https://memorybrain.ai) · [Memory-brain on GitHub](https://github.com/Memory-brain)
