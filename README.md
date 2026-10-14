### Carlos Moya

Product manager in Valencia, Spain, with 10+ years in B2B startups: last-mile delivery at
[Citibox](https://citibox.com), sports-timing SaaS at Timingsense, and a fintech I co-founded.
Today I work on conversational AI, and I build knowledge systems for teams and AI agents and
measure whether they work. Most of what I know about them came from the measurements that came
out negative.

#### What's here

**[open-company-brain](https://github.com/csmoya/open-company-brain)** — a company's shared
memory that knows when it's wrong. A Claude skill plus a standard-library Python instrument that
turns a git repo of Markdown notes into a canon where every note has an owner, an expiry date and
a reliability label, measured against gates that can go red. It runs on a real B2B SaaS canon of
about 1,300 notes built from calls, Slack threads and code. The repo ships the engine, a fictional
example company you can run in one minute, and [ten findings](https://github.com/csmoya/open-company-brain/blob/main/docs/findings.md)
that changed the design.

**[Open-brain-framework](https://github.com/csmoya/Open-brain-framework)** — the personal version:
46 docs, 23 Claude Code skills and the Python engines behind a Markdown vault of about 10,500
notes. → [openbrain.tech](https://www.openbrain.tech/)

#### Three things the measurements taught me

- **A field empty in 0 of 171 decisions wasn't a discipline problem.** It was incomputable: forty
  decisions shared one capture date, so none could "supersede" another. The fix was a second clock
  (when it happened vs. when it was written), not a reminder to fill it in.
- **Graph expansion looked like +23 pp of recall. It was +4.** The signal had been evaluated
  against the same log it was learned from. Re-measured leaving one session out, the graph
  barely helped; query expansion held at +16.9 pp (95% CI +7.8 to +26.5).
- **My first test suite could not fail.** Reintroducing real bugs, two of three mutations
  passed. Now no test counts until it has been seen failing on the bug it claims to cover.

#### How I work

I build with Claude Code. The decisions, the evals and the thresholds that can go red are mine,
and I publish the negative results with the same detail as the positive ones.

[LinkedIn](https://www.linkedin.com/in/csmoya/) · [openbrain.tech](https://www.openbrain.tech/)
