# Contributing to the Zcash ZIPs

## Before you start

Read [ZIP 0](zips/zip-0000.rst) before drafting or updating a ZIP. It is the
authority on the ZIP process, format, licensing, and status changes. Check
your proposal against it again before requesting review.

Check existing ZIPs and issues for related work. For a new proposal, discuss
the idea and draft on the [Zcash Community Forum][forum].
ZIP Owners are responsible for gathering feedback, building consensus, and
addressing dissenting views. Follow the [Zcash Code of Conduct][conduct].

[forum]: https://forum.zcashcommunity.com/
[conduct]: https://github.com/zcash/zcash/blob/master/code_of_conduct.md

## Writing or revising a ZIP

- Start a new ZIP with status `Draft` in `zips/draft-<author>-<slug>.md` or
  `zips/draft-<author>-<slug>.rst`. Only ZIP Editors assign ZIP numbers.
  Follow the [Markdown guide](zips/zip-guide-markdown.md) or the
  [reStructuredText guide](zips/zip-guide.rst). Include a license accepted
  by ZIP 0. MIT is recommended.
- Explain the motivation and implications for security and privacy. Give
  enough detail for an independent implementer to build a compatible,
  secure implementation using the ZIP and its references.
- Put conformance requirements in the Specification. Keep rationale and
  examples separate from normative rules. When using BCP 14 keywords,
  include the interpretation statement in Terminology and cite BCP 14.
- Preserve an existing ZIP's format and conventions. If it has a Change
  History, record semantic changes in a new entry and update `Last-Updated`.
- For changes to deployed consensus rules, normally write an Update ZIP
  specifying the edits to the affected ZIPs and protocol specification.
  ZIP Editors may allow direct edits for compatible changes or clarifications.
  Record substantive protocol specification changes in its Change History.

## Wrapping ZIP source

Wrap ordinary prose in Markdown and reStructuredText ZIPs at **80 columns**,
including indentation and list markers. Fill each line up to the last word
that fits. Use an earlier break when it makes the source easier to read,
for example to keep a short phrase with the link it introduces.

When editing a paragraph, reflow the affected lines so that an insertion or
deletion doesn't leave a long line or a short line in the middle. Leave
unrelated paragraphs alone, even if they use a different width.

Preserve the layout when wrapping would make the source harder to read,
change the meaning, or break rendering.

- Keep table rows, diagrams, and aligned field descriptions intact. See the
  [ZIP 48 key batch table](zips/zip-0048.md#key-batch-encoding) and the
  [ZIP 244 digest layouts](zips/zip-0244.rst).
- Keep inline math together. Break long equations at natural mathematical
  boundaries and preserve alignment in displayed equations.
- Preserve code, literal blocks, commands, and test vectors. Never insert a
  line break into an encoded value just to meet the width.
- Wrap prose around URLs, link targets, citations, inline literals, and
  identifiers. Let a line exceed 80 columns when necessary to keep one of
  these intact.
- Keep ZIP preamble fields on their required lines. Preserve Markdown hard
  line breaks, list indentation, reStructuredText directives, and heading
  underlines.

## Preparing a pull request

Keep the change focused. Explain the motivation and link any relevant issue
or discussion. Leave unrelated edits for separate pull requests.

For a new standard, open the pull request from a branch in your personal or
organization's fork. This applies to ZIP Editors contributing as authors,
too. Strictly editorial fixes may use a branch in `zcash/zips`.

### Build and review

Run `nix develop -c make all-zips` to preview the ZIPs. Inspect the affected
HTML in `rendered/`, especially after reflowing markup. Do not commit
generated HTML. Run `nix develop -c make all` for the full CI build, including
the protocol specification.

### Commits and AI disclosure

Make each commit a single logical change. Keep the title under 120 characters
and explain the motivation in the body. Use `git revise` to fold fixups into
the relevant commits before review.

If you used AI tools to prepare a commit, you must include a
`Co-Authored-By:` trailer identifying the system and version in that commit.
Here is an example for a commit prepared with OpenAI Codex GPT-6.

```
Co-Authored-By: OpenAI Codex GPT-6 <noreply@openai.com>
```

You remain responsible for the entire contribution. Missing disclosure is
grounds for closing the pull request.

### Review and status changes

Every pull request requires human review by a maintainer. ZIP Owners can
change status between Draft and Withdrawn. All other status changes require
consensus among the ZIP Editors. A Consensus ZIP needs a Deployment section
before it can become Proposed.

ZIPs with significant security or privacy implications require independent
expert review before release. Consult ZIP 0 for the circumstances in which
changes to a released ZIP require further independent review.
