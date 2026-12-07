# Design direction: ramizakamala.github.io (Monochrome Monograph Edition)

Dial: **ENERGY 2 / RHYTHM 2 / MOTION 3 (Tactile & Architectural)**

Read as: Ramiza's personal engineering monograph — centered single-column editorial reading (`640px` prose / `820px` archival exhibition plates), pure monochrome dual-polarity (`#101010` Dark ↔ `#fafafa` Light), precision ledger hairlines with `+` registration ticks, catalogue indexes (`[ N.01 ]`–`[ N.05 ]`), and tactile micro-interactions.

## Palette (Pure Monochrome, Dual Polarity)

### Dark Mode (`data-theme="dark"`, Default)
- `--bg #101010`: deep neutral dark canvas
- `--surface #161616` / `--surface-hover #1d1d1d`: elevated cards and hover rows
- `--ink #ededed`: primary text
- `--muted #8f8f8f` / `--faint #6e6e6e`: secondary and monospace metadata

### Light Mode (`data-theme="light"`)
- `--bg #fafafa`: clean paper canvas
- `--surface #ffffff` / `--surface-hover #f2f2f2`: cards and hover rows
- `--ink #141414`: deep ink text
- `--muted #666666` / `--faint #767676`: secondary and monospace metadata

## Type

- **Space Grotesk**: geometric display headings, name, ledger figures, and plate titles.
- **Instrument Serif** (*italic*): editorial contrast on key emphasis words (*real places*, *& Craft*, *with receipts*, *& Timeline*).
- **Inter**: neutral, readable body prose (`15px–16px`).
- **JetBrains Mono**: catalogue indexes (`[ N.01 ]`–`[ N.05 ]`), exhibition plate bars (`FIG. 01`, `FIG. 02`), live dock counter (`01/05`–`05/05`), keyboard shortcuts (`⌘K`), years, and tags.

## Signature Craft & Identity

- **Masked Architectural Dot Matrix & Ledger**: subtle radial-masked dot-grid behind the top header, plus a precision-ruled 3-column metrics ledger marked with corner `+` registration ticks.
- **Archival Exhibition Plates (`FIG. 01`, `FIG. 02`)**: project cards pair monograph plate headers with scroll-driven vertical parallax, grayscale-to-color hover reveal, pointer specular spotlight, and FLIP shared-element lightbox preview.
- **iOS-Style Draggable Liquid Glass Control Bar**: bottom-centered slim translucent glass capsule (`backdrop-filter: blur(14px) saturate(165%)`) with a crystalline droplet lens (`#dockLens`) that stretches organically with velocity and supports full pointer/touch horizontal scrubbing (`pointerdown` → `pointermove` → `pointerup`), live `01/05`–`05/05` section counter, specular rim shimmer, theme polarity switcher (`#themeBtn`), tactile sound toggle (`#soundBtn`), and Command Menu trigger (`#dockCmdBtn`).
- **Circular Polarity Sweep**: switching themes (`Dark` ↔ `Light`) uses `document.startViewTransition` to animate a radial `clipPath` reveal originating from the toggle button.
- **Intro Typewriter Sequence & Magnetic Pills**: opening intro paragraphs type live with a blinking monochrome caret (`.type-caret`) while preserving links and emphasis without layout shift; `.pill-btn` and `.craft-link` exhibit subtle pointer-following magnetic pull.
- **Matte Film Grain & Floating Micro-Toast**: subtle `feTurbulence` noise overlay (`2–3%` opacity) and `#toast` pill notifications confirming actions (`Copy`, theme toggle, sound mute/unmute).
- **Synthesized Tactile Audio & Bar Reaction**: Web Audio API micro-ticks on dock hover, clicks, theme switch, and lightbox open/close, pulsing `#soundBtn` bars (disabled under `prefers-reduced-motion`).
- **Command Palette (`⌘K` / `Ctrl+K`) & Rack-Focus Lists**: keyboard-navigable modal with a gliding highlight pill (`#cmdHl`) and `.rlist` rows that softly dim siblings on hover.

## Honesty rules

- Every number is checkable: `40+` repositories, `7+` stacks, `3` shipped real-world builds.
- Real screenshots only (`shots/masjid.webp`, `shots/kopdes.webp`).
