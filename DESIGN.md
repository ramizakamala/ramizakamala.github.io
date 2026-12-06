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

## Checked against two design skills (and what was not taken)

Ran `ui-ux-pro-max` design-system search for this page. It returned, in order of fit:
Brutalism (mono + #2563EB accent, Caveat/Quicksand pairing), then Swiss Modernism 2.0
(#1E3A5F + #B45309, Newsreader/Roboto). Neither was adopted: the page already has a
working identity (warm paper, single teal accent, mono index labels), and swapping the
palette for a generator default would break R-31 (every decision needs a reason) and R-37
(identity belongs to the owner, a filter only applies on top). What was adopted from that
skill is its priority checklist, not its palette:

- Text floor 12px: every micro label was 10.2-11.5px, now 12px minimum.
- Performance: photographs converted to WebP and halved (441KB -> 223KB total), explicit
  `width`/`height` on every image so nothing shifts while loading, `loading="lazy"`.
- Touch and interaction: 44px targets, focus visible everywhere, errors shown at the field.
- 375 / 768 / 1024 / 1440 all render without horizontal scroll.

From `design-taste-frontend` (tasteskill 2.5.1) the house rules that apply to a static
portfolio page:

- No caption under any image: the portrait caption was removed (it repeated the byline).
- Hover layer: linked rows lift, photographs zoom 1.02-1.03 inside their frame, buttons
  step on hover and press on click, link underlines draw in. No tilt, no carousel.
- One type moment per page: the statement line stays the only oversized type.
- Its checker (`gate.mjs`, `copy-lint.mjs`) is not installed here, so its rules were
  applied by hand and verified with headless Chrome instead.

## Reference adopted (app.emergent.sh landing): what came, what did not

Taken (composition only, never palette):
- Alternating bands: paper, then one near-black ink band, then paper. The stack section is the
  dark band, so the page has a rhythm instead of one flat scroll.
- Section header formula: eyebrow tag, sentence-style h2, one muted line under it explaining what
  the section actually is. Applied to stack and projects only, where the line adds information.
- Numbered rows (01-05) with the mono voice, borrowing the reference's number-left list rhythm
  and matching the page's own index-label motif.
- One wide media frame: the lead project screenshot bleeds 80px past the wrap at 1280px and up,
  so the first project reads as the page's one big visual moment.

Rejected, with reasons:
- Its lime accent (#81FF89): the page has one accent already and it is teal. Two accents fight.
- Three-tier pricing cards and the centered "sign in with" stack: those belong to a SaaS signup
  page, not a portfolio. Copying them would be a template, not a design (R-30).
- FAQ accordion: a portfolio FAQ means inventing questions nobody asked (R-38).
- Its 16-20px card radius: the page's 12/8 system is tighter and matches the printed feel.

Result on the dials: ENERGY 3 / RHYTHM 3 / MOTION 2 (raised from ENERGY 2 after the first pass
read too close to the old page and too far from the reference).

### Revision: closer to the reference (second pass)

The first pass only borrowed structure and the owner read it as "still far from the reference".
Second pass takes the reference's actual weight:

- The hero and the whole top chrome are ink (#1a1c20): topbar, nav, hero as one dark block, the
  way the reference opens dark. The page body stays warm paper, so it reads as a dark cover and
  a printed interior, not a dark-mode site.
- Headline scale up (clamp 2.35rem to 3.4rem, was 3.7rem max but wrapped to three ragged lines);
  a desktop-only break keeps it on two clean lines.
- Section headers for stack, projects, education and contact are centred with the eyebrow and
  index tag above them, matching the reference's centred header block. About stays left because
  it is a split layout with the portrait.
- Section padding 92 to 112px, so sections breathe the way the reference's do.
- Still not taken: the lime accent, the pricing table, the sign-up stack, the accordion.

## Honesty rules for this page

- Every number is checkable: repo count from the GitHub API, project count from the entries above.
- No testimonials, no client logos, no uptime claims until they exist.
- Screenshots are real screenshots of the real builds. If a screen is not built, it is not shown.

## Interaction rules

- One accent per screen; the accent marks the action, not the decoration.
- Arrows: `↗` only on links that leave the site, `↑` only for back-to-top. No arrows on internal anchors.
- Every control reachable and operable by keyboard, with a visible focus ring.
- Tap targets 44x44px minimum on touch.
