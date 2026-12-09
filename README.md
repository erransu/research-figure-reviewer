# Research Figure Reviewer

Use the CLEAR rubric to see what a reader can infer from a research figure, where the evidence runs out, and which edits would make the biggest difference. The reviewer works with charts, image panels and study diagrams for papers, posters and talks.

Use public, simulated or appropriately authorised material. Keep unpublished, identifiable, embargoed and confidential material out of public AI tools, including captions and text prompts. The offline card works on paper.

## Get started

| If you want to… | Start here |
| --- | --- |
| Use the reviewer in Gemini Apps | Choose the dedicated Gemini ZIP from [GitHub Releases](https://github.com/erransu/research-figure-reviewer/releases), then follow the [Quick Start](skills/research-figure-reviewer/references/quick-start.md) to upload it in Skills. |
| Use an Agent Skills host such as Claude Code, Antigravity, Codex or Cursor | Install the complete [`research-figure-reviewer` skill folder](skills/research-figure-reviewer/) using your host's setup instructions. |
| Use an ordinary chat | Paste the [standalone prompt](skills/research-figure-reviewer/references/figure-reviewer-prompt.txt) and supply an authorised example. |
| Review a figure offline | [Printable CLEAR card](skills/research-figure-reviewer/assets/CLEAR-card.pdf) or [text version](skills/research-figure-reviewer/assets/CLEAR-card.md) |
| See what a review looks like | [Worked example and specimen review](skills/research-figure-reviewer/references/example.md) |
| Check a candidate against the test cases | [Evaluation guide](tests/README.md) |

The response gives a first reading, the evidence and its limits, up to three prioritised edits, and a suggested title or caption. It asks only for details that would change the advice.

## Credits and reuse

Erran Su developed CLEAR for *From Data to Understanding: Clearer Visual Communication for Researchers*. CLEAR is a teaching rubric. ChatGPT assisted with drafting and packaging the reviewer. Gemini reviewed a blind example during workshop development. The sample figures and fixture data are simulated.

Version 1.0.0 is licensed under [CC BY 4.0](LICENSE). Credit Erran Su and indicate any changes. See the [release notes](CHANGELOG.md).
