# Equity Research with AI — an operator's method

A small, repeatable system for researching a public company with an AI assistant — without hallucinations. Every claim is sourced quote-first from primary filings. Built by a technical program manager, not a finance pro: the method is the point, the company is just the demo.

> **Why this exists:** the hard part of analyzing a company was never the thinking — it was the grind (finding filings, reading hundreds of pages, pulling numbers without fooling yourself). That grind is now a prompting problem. This repo is the prompt scaffolding.

## The method (5 prompts)

| Step | Prompt | What it does |
|------|--------|--------------|
| 1 | [Project rules](prompts/1-project-rules.md) | One hard rule that makes the AI quote its source for every claim. Kills hallucination. |
| 2 | [Industry primer](prompts/2-industry-primer.md) | Teach the AI the industry once; reuse forever. |
| 3 | [Find filings](prompts/3-find-filings.md) | Locate the primary sources (SEC EDGAR). |
| 4A | [Bull case (Lynch)](prompts/4a-bull-lynch.md) | The optimistic, common-sense pitch. |
| 4B | [Bear case (Munger invert)](prompts/4b-bear-munger.md) | Force the AI to argue the opposite and try to destroy its own thesis. |

## How to use it

1. Create a project in your AI tool of choice and paste **Step 1** into the project's custom instructions.
2. Run **Step 2** for the company's industry; save and upload the result as a source.
3. Use **Step 3** to find the filings; upload the last ~5–6 years of 10-Ks.
4. Run **Step 4A** and **Step 4B**. Read them side by side.
5. Reduce it to one table and judge the company across a full cycle, not one year.

## Worked example: Micron (MU)

See [`examples/micron/`](examples/micron/) for the full output of this method on Micron Technology — the six-year financial summary, the bull/bear memos, and the 10-K source index. The headline: Micron lost \$5.8B (FY2023) and made \$8.5B (FY2025). Same company, two years apart. That's the cycle, and the method is built to see it.

## A note on discipline

This is a method for doing your own homework faster and more honestly — **not** investment advice. The AI fetches and formats; the judgment is yours.

## License

[MIT](LICENSE) — use it, fork it, build on it.
