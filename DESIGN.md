# Design direction: ramizakamala.github.io

Dial: **ENERGY 2 / RHYTHM 3 / MOTION 2**

Read as: personal portfolio for clients and recruiters, editorial paper-and-ink language,
calm but not sterile. The page should read like a printed portfolio spread, not a SaaS landing.

## Palette (2 core + 1 accent)

- `--bg #f7f6f1` warm paper: a printed page, not a screen white. Warmer than #fff so photographs sit on it instead of floating.
- `--ink #1a1c20` near-black text: softer than #000, keeps long paragraphs from vibrating.
- `--accent #0f766e` deep teal: one accent only, used for the thing that matters on each screen (links, focus, numbers, the dot in the logo). Deliberately not the blue-purple AI default.
- `--muted #5c626c` 5.68:1 on paper, for body secondary text.
- `--faint #676d76` 4.82:1 on paper, 5.22:1 on white, for 10-12px labels. Darker than it looks like it needs, because those labels are small and must still pass WCAG AA.
- `--accent-soft #e7f1ef` for tinted surfaces only, never for text.

## Type

- **Space Grotesk** (headings): geometric with slightly odd terminals, so headlines carry character without decorative tricks. Chosen over the safe grotesk default because the wide round bowls match the printed-poster feel.
- **Inter** (body): only for reading at 15-16px, where neutral is a virtue, not an identity.
- **JetBrains Mono** (micro labels, numbers, index tags): the mono voice is the identity motif. It marks metadata as metadata: section indexes `[ N.01 ]`, dates, tags, repo counts.

## Identity motif

Mono micro-labels in parentheses plus bracketed indexes: `(about.)`, `[ N.01 ]`, `[ N.001 ]`.
They are the page's voice: every object is labelled like an exhibit. Repeated on purpose, on
every section, so the page reads as one catalogue rather than a stack of blocks.

## Composition (RHYTHM 3)

Sections must not share one shape. Current pattern: split hero with an evidence panel, full-width
statement, two-column about with portrait, receipt rows for the stack, long-form project entries
with screenshots, a timeline, and a two-column contact block. Keep that variety; a new section
must earn a new composition, not reuse the previous one.

## Motion (MOTION 2)

- Scroll reveal: 14px rise + fade, once per section. Purpose: tells the eye where the new block starts.
- Letter rise on the statement only. Purpose: one moment of theatre on the page's loudest line.
- Scramble on project titles, one pass on scroll-in. Purpose: signals "live project names, loaded data". Not on hover, never looping.
- Loader counts real progress (fonts + page load), never a fake timer. It exists to cover webfont swap.
- Everything above stops under `prefers-reduced-motion: reduce`.

## Honesty rules for this page

- Every number is checkable: repo count from the GitHub API, project count from the entries above.
- No testimonials, no client logos, no uptime claims until they exist.
- Screenshots are real screenshots of the real builds. If a screen is not built, it is not shown.

## Interaction rules

- One accent per screen; the accent marks the action, not the decoration.
- Arrows: `↗` only on links that leave the site, `↑` only for back-to-top. No arrows on internal anchors.
- Every control reachable and operable by keyboard, with a visible focus ring.
- Tap targets 44x44px minimum on touch.
