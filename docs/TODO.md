# TODO — pre-existing content gaps found during the Zensical migration

This file is excluded from the built site (`exclude_docs` in `mkdocs.yml`).
It documents genuine, pre-existing gaps discovered while migrating this repo
to build with Zensical alongside MkDocs. None of these were introduced by
the migration, and none have been fabricated to silence a build checker —
see `docs/conversion-plan.md`-style guidance in the sibling `zensical-test`
repo for why.

## No cover image

`docs/index.md` has no `image:` frontmatter and there is no dedicated cover
image anywhere in the repo (only `docs/assets/images/IR_favicon.png`, a
483x483 square favicon/logo — not a usable social-card image, and its
basename isn't `cover.png`). Social preview tags (`og:image`/`twitter:image`)
are a no-op on the home page until a real `cover.png` is added and wired into
`docs/index.md` frontmatter as `image: cover.png` (relative, no leading `/`;
`site_url` already ends in `/`).

## Missing MicroSim screenshots

Four of the five MicroSim pages already carry correct `image:` frontmatter
(fixed during this migration to drop a leading `/`), but the referenced PNG
files don't exist on disk yet:

- `docs/sims/ai-system-architecture/ai-system-architecture.png`
- `docs/sims/investor-network-map/investor-network-map.png`
- `docs/sims/pe-ratio-calculator/pe-ratio-calculator.png`
- `docs/sims/sentiment-scoring-engine/sentiment-scoring-engine.png`

The fifth sim, `docs/sims/graph-viewer/`, has no `image:` frontmatter and no
screenshot at all.

## FAQ references a chapter that was never written

`docs/faq.md`'s "What is the relationship between algorithmic trading and
IR?" answer referenced a "Chapter 8: Algorithmic Trading and Market
Microstructure" that doesn't exist anywhere in the book's 15 chapters (the
current Chapter 8 is "Predictive Analytics and Intelligence" — an unrelated
topic). De-linked the dead reference during this migration (kept the
"(coming soon)" text) rather than invent the chapter or redirect to an
unrelated one.

## Missing book-level conclusion/summary page

`docs/chapters/15-future-agentic-ecosystems/quiz.md`'s "Next Steps" section
referenced a `../../conclusion.md` course-level summary page that was never
created. De-linked the dead reference during this migration; the page itself
would need to be authored, not fabricated here.

## Chapter-quiz anchor links are stale across most chapters (non-blocking)

`mkdocs build --strict` reports ~46 INFO-level (not WARNING — doesn't fail
strict mode) broken-anchor links from chapter `quiz.md` "**See:** [Section
N: ...]" references into the matching `index.md`. Spot-checked
`chapters/02-regulatory-frameworks-compliance/`: the quiz's anchors
(`#1-regulation-fair-disclosure-reg-fd-the-foundation-of-equitable-disclosure`,
etc.) reference section numbers and subtitle wording that no longer match
the chapter content's actual headings (e.g. actual heading is
`## 2. Regulation Fair Disclosure: The Cornerstone of Equal Access`, not
`1. Regulation Fair Disclosure (Reg FD): The Foundation of Equitable
Disclosure`). This looks like the chapter content was substantially
rewritten/renumbered after the quizzes were generated, and the quiz
cross-references were never updated to match. Fixing this properly means
re-reading each quiz question against the current chapter text and
re-pointing each anchor — content-authorship judgment, not a mechanical
rename — so it's documented here rather than guessed at across ~10 chapters.
