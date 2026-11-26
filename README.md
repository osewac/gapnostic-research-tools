# Gapnostic research tools

Five free tools for postgraduate researchers, one for each step from "has this
been done?" to "how should I study it?". They run inside the AI you already use
(Claude, ChatGPT, Gemini or Copilot), on your own account, so they cost nothing
extra and your work never reaches Gapnostic.

Made by [Gapnostic](https://gapnostic.com) (Kairos Solutions).

| Step | Tool | What it does | Claude | ChatGPT and others |
|---|---|---|---|---|
| 1 | **Topic Check** | See the closest real studies to your topic, with links, in about ten minutes. | [gapnostic-topic-check.zip](downloads/gapnostic-topic-check.zip) | [prompt](prompts/gapnostic-topic-check-prompt.txt) |
| 2 | **Topic Breakdown** | Keywords, other words for them, and search strings ready to paste into any database. | [gapnostic-topic-breakdown.zip](downloads/gapnostic-topic-breakdown.zip) | [prompt](prompts/gapnostic-topic-breakdown-prompt.txt) |
| 3 | **Literature Matrix** | Upload your papers and get a literature review matrix, every finding backed by a quote and page. | [gapnostic-literature-matrix.zip](downloads/gapnostic-literature-matrix.zip) | [prompt](prompts/gapnostic-literature-matrix-prompt.txt) |
| 4 | **Gap Finder** | See possible research gaps in your papers, each backed by the papers that show it. | [gapnostic-gap-finder.zip](downloads/gapnostic-gap-finder.zip) | [prompt](prompts/gapnostic-gap-finder-prompt.txt) |
| 5 | **Methodology Options** | Two realistic research designs side by side, to discuss with your supervisor. | [gapnostic-methodology-options.zip](downloads/gapnostic-methodology-options.zip) | [prompt](prompts/gapnostic-methodology-options-prompt.txt) |

## Please read first: AI can be wrong

AI can misread a paper, get a detail wrong, or, rarely, make up a reference.
Every tool says so at the start and at the end. Open every paper before you cite
it or rely on it, and discuss what you find with your supervisor.

## What the tools promise

- **Only papers they opened.** Each paper comes with a link you can check. A
  paper the tool could not open is left out and counted.
- **The paper's own words are marked.** Quotes carry the page they came from.
  What the AI makes of them is labelled "Gapnostic summary".
- **Numbers are copied, never worked out.** Sample sizes and percentages come
  from the paper as written.
- **Your choices are yours.** Which papers to keep and which gap to follow are
  recorded in your own words. The tools never decide them for you.
- **No pirate sites.** Only legal routes to full texts: open access copies, your
  library, or the author.

## Install in Claude (about 2 minutes each)

1. Download a tool's zip from the `downloads` folder.
2. In Claude (on a computer), open **Settings**, **Capabilities**, and make sure
   **Code execution and file creation** is on.
3. Go to **Customize**, **Skills**, click **+**, then **Upload a skill**, and
   choose the zip. Switch it on.
4. Start a new chat with **web search** on, and ask, for example: "Has my
   research topic been done? My topic is ..."

Menu names can move as Claude changes. If you cannot find Skills, search
Claude's help centre for "use skills in Claude".

**Claude Code:** add this repository as a plugin marketplace and install
`gapnostic-research-tools` to get all five at once.

## Use in ChatGPT, Gemini or Copilot

Open a tool's file in the `prompts` folder, copy everything below the line,
paste it as the first message of a new chat with web search on, and answer its
questions.

## The Research File

Every tool ends by giving you a Research File: one plain-text document with your
topic, your papers (numbered P1, P2...) and what each step found. Bring it to the
next tool and it carries on where you stopped. It stays on your device. The
layout and rules are in [research-file/README.md](research-file/README.md).

## New tools and updates

Join the email list at [gapnostic.com](https://gapnostic.com/#newsletter) to hear
when a new tool is ready. Questions: ruhu@gapnostic.com.

## Licence

[CC BY 4.0](LICENSE): use, share and adapt the tools freely, even commercially,
as long as you credit Gapnostic and link to the licence. The Gapnostic name and
logo are not covered by the licence.
