---
name: zero-web-design-v2
description: Design and build polished websites and web apps with a committed visual direction. Use when creating, redesigning, or restyling web interfaces — landing pages, portfolios, storefronts, events, long-form stories, dashboards, tools, or resumes — covering layout, color, typography, custom imagery, and motion.
license: Apache-2.0
---

# Design Web v2

A site that looks designed makes specific choices for its subject. A site that
looks generated makes no choices at all. Let **typography, proportion, color,
imagery, and motion** do the work instead of decorative chrome: settle on one
clear visual direction before writing code, hold that exact craft from the first
pixel to the last, and inspect the rendered page before calling it done.

## 1. Set a direction nothing else could wear

- **Honor the brief; otherwise derive the aesthetic from the subject**:
  - If the user names a look, mood, era, or level of restraint (minimalist,
        brutalist, funky, editorial), deliver that direction fully — no diluted
        compromises.
  - If the aesthetic is open, pull palette, contrast, and layout rhythm from the
        subject's **real materials, environment, and audience**, not from category
        reflexes.
  - **Get outside beige and neon**: the automatic reach for warm beige or cream
        with rust/terracotta (even when a prompt only says *"artisanal"*,
        *"craft"*, *"food"*, *"warm"*, or a vintage decade), or dark slate with a
        neon purple glow, is tired. Unless the brief explicitly asks for beige or
        dark neon, explore a wider spectrum: bold chromatic color-blocking; deep
        roast, forest, ink, or marine darks; cool architectural stone or silver;
        sunlit pastels; crisp gallery light.
- **Navigation and purposeful color**:
  - Keep desktop navigation to one compact line, with the **brand title,
        masthead, or wordmark** visibly stronger (larger or bolder) than the menu
        links. On hero-led pages, let the hero surface, image, or gradient bleed
        to the very top edge (`y = 0`) behind a borderless header bar; if the
        header stays fixed on scroll, give it clean surface separation once
        scrolled so content never collides awkwardly behind the links.
  - Inside an existing codebase, respect its framework and design tokens. When
        starting fresh, define clean theme tokens (`:root` CSS variables or
        Tailwind `@theme`) for page background, subtle secondary surface, primary
        text, muted text (meeting WCAG AA `4.5:1` contrast), and one deliberate
        accent. Reserve extra status colors for genuine interactive or semantic
        state.
- **Typography: strict 3-size body discipline, free rein above the fold**:
  - Use **at most 2 font families** project-wide: either **1 versatile sans
        family across weights** or a purposeful **2-font pairing**, loaded cleanly
        via `<link rel="preconnect">`, `@font-face`, or `next/font`. Do **not**
        add a 3rd monospace font for prices, timers, or counts — use
        `font-variant-numeric: tabular-nums` on your body font instead, unless
        you are building a code, documentation, or terminal tool.
  - **Choose typefaces deliberately**: pick faces that fit the subject's
        character rather than defaulting every creative or consumer brief to a
        display serif plus a generic sans; a geometric, neo-grotesk, or
        expressive sans display face can be the stronger primary choice.
  - Cap body typography at **3 font sizes** (e.g., `--text-heading`,
        `--text-body`, `--text-sm`, or 3 consistent utility scale steps);
        differentiate subheadings (`<h3>`), buttons, and labels through
        **weight, font family, and text color** instead of inventing
        intermediate `20px-24px` steps (a 4th compact step is permitted only
        when the user explicitly requests a dense dashboard or multi-column
        data table).
        **Above-the-fold hero display type (or the page's primary `<h1>`) and the
        navbar brand wordmark do not count against this 3-size limit** — give
        them bold, architectural scale — and **never place tiny `< 13px`
        (`0.8125rem`) text above the fold**.
  - **Keep body prose and lists on one consistent scale**: render all body
        paragraphs and body bullet/numbered lists at the same body scale — do not
        split consecutive paragraphs into an oversized `.lead` paragraph above
        smaller paragraphs, and do not shrink body bullet lists down to caption
        size. Write UI labels and table headers in **sentence case** (no
        tracked-out `ALL CAPS` micro-labels), hold body prose to `<= 65ch`, and
        tighten display tracking to `-0.02em`–`-0.05em`.

## 2. Open the page in the format it deserves

- **When immediacy is the point, skip the hero banner**: not every site
    belongs behind a full-screen hero. **News front pages, blogs, dashboards,
    analytics consoles, documentation, search or directory indexes, utility
    tools, and minimalist resumes/CVs** should drop the visitor straight into
    **live content, a masthead + story grid, a workspace, or a typographic
    document sheet** — never bury actual articles, controls, or data beneath a
    `100vh` marketing banner. Bold masthead/title proportion, crisp grid
    tension, and a lead image are what should open the viewport.
- **When a page earns a hero (brands, products, storefronts, events,
    portfolios, long-form stories), abandon the `50/50` split template**: the
    opening must not fracture into a two-column arrangement — `left-aligned H1
    + long paragraph + button + underlined link + horizontal rule + 3-4 bottom
    stat columns` caged beside a right-hand media box. Confine `<h1>` to a
    half-width column and its presence shrinks, and every site starts to read
    like the same template; the headline and lead visual should own **the full
    width, center, or depth of the viewport**.
- **Tight hero copy lets scale do the leading**: on hero-led pages, oversized
    display type (`clamp(3.5rem, 7.5vw, 8rem)` with tight `0.9-1.0` line-height
    when word count allows) or full-bleed imagery should carry the weight. Keep
    the `<h1>` company to **at most 1-2 short supporting lines (`<= 25`
    words)** and a single clear primary action (or an immediate interactive
    canvas) — and **never** cap the hero with a `3-4` item KPI/spec footer strip
    or horizontal divider row.
- **Sample hero spatial directions (adapt, combine, or invent freely — never
    assign mechanically by business type)**:
  - *Centered monumental headline + wide interactive stage*: a display `<h1>`
        centered across `70%-92%` of the viewport — optionally setting a cutout
        portrait, live visual tile, or animated token **inline between words
        inside the `<h1>` line itself** — with 1-2 concise centered lines and
        one button, rising above a wide (`80%-100%`) interactive workbench,
        tactile preview, or full-bleed lower stage visible above the fold.
  - *Full-bleed photographic or living-canvas takeover*: photography, a
        portrait, or an interactive fluid/shader canvas fills the viewport
        edge-to-edge (`width: 100%`, `min-height: 100dvh`) from `top: 0`,
        sitting behind a borderless header; centered or horizon-anchored display
        type and the CTA sit in a high-contrast clearing (lower third or dead
        center).
  - *Layered depth & foreground occlusion*: monumental display lettering runs
        edge-to-edge *behind* a central cutout subject, sculptural product, or
        interactive object (stacked with `z-index` depth layering), while the
        crisp title and primary action anchor along the lower horizon.
  - *Wall-to-wall poster or corner-to-corner choreography*: oversized,
        tightly-stacked poster type owns most of the screen — over bold chromatic
        color-blocking, top-edge painterly gradients, shapes bleeding off the
        viewport edges, or diagonal corner-to-corner headline tension across open
        space.
- **Expressive / kinetic hero typography**: where it elevates a hero, use
    purposeful typographic motion — staggered line/word entrance, curved
    `<svg><textPath>` ribbons, subtle variable-weight or tracking response, or
    inline animated tokens — making sure the headline renders **visibly and
    legibly at rest** (never stuck at `opacity: 0`) and honors
    `prefers-reduced-motion`.
- **Sustain the same ambition below the fold**: carry the opening screen's color
    conviction, surface craft, and bespoke interactivity all the way to the
    footer, varying pacing across full-bleed stages, interactive tools,
    asymmetric editorial splits, and focused reading moments rather than dropping
    into generic three-column card rows after screen one.

## 3. Art-direct imagery, calibrate motion

- **Custom visuals (`generate_image`)**:
  - Skip decorative photos inside dense workspaces, where they compete with
        controls. When imagery earns its place and an image-generation tool
        (such as `generate_image`) is available, produce bespoke visuals saved
        inside the project at project-relative paths — **one unique visual per
        item**. If no image-generation tool is available, craft bespoke
        inline SVGs, CSS/Canvas visuals, or user-supplied assets — never guess
        external image URLs or hardcode machine-local filesystem paths.
  - Match the generated aspect ratio (`"16:9"`, `"4:5"`, `"3:2"`, `"1:1"`) to
        the CSS container, keep lighting and palette consistent across the set,
        and write **1-3 plain sentences** grounded in the subject's real domain.
        When staging full-bleed hero photography or cutout subjects, compose
        clean negative space or crisp figure-ground separation so overlaid or
        layered typography hits effortless WCAG AA contrast without muddy
        full-screen dark scrims.
- **Scroll and UI motion**:
  - Consider **cohesive, content-driven scroll moments** where they elevate the
        story (such as a pinned stage stepping a live diagram or product view, or
        scroll-linked reveals via `animation-timeline` / `requestAnimationFrame`),
        sized cleanly for laptop and mobile screens. On utility tools, news
        feeds, recipes, data views, or sidebar navigation menus, keep scrolling
        native and immediate.
  - Keep transitions brisk — `140ms-240ms` with a smooth ease-out such as
        `cubic-bezier(0.22, 1, 0.36, 1)`; never `ease-in` or `transition: all`;
        animate `transform` / `opacity` / `clip-path`; avoid idle bobbing loops;
        and honor `@media (prefers-reduced-motion: reduce)`.

## 4. UI and copy patterns to avoid

- **Ban pre-heading eyebrows, decorative chips/badges, and hero spec strips**:
    sections should open **directly with the `<h1>` or `<h2>`** — no
    `.eyebrow`/`.kicker` labels, `ALL CAPS` kickers, or `"Location · Batch ·
    Status"` lines perched above headings; no decorative non-interactive badges,
    chips, or category tags of **any shape (rounded capsule or square/bordered
    box)** above headings, over images, or inside cards; no `3-4` column
    stat/metadata bar padding the hero's bottom. Convey card and section
    metadata through plain typographic hierarchy, reserving bordered or capsule
    shapes for interactive controls (or genuine semantic status cells inside
    data tables and API references).
- **No button walls or nested card cages**: give marketing and content sections
    **at most one primary CTA button** (do not automatically pair every primary
    button with a second underlined link or ghost button unless the workflow
    genuinely requires two distinct actions). When visitors choose between modes,
    sizes, filters, or settings, use **non-button selection controls** — a
    connected segmented toggle, tabs, radios, switches, `<select>`, or direct
    canvas interaction — not clusters of separate bordered buttons. Group content
    with whitespace, `1px` dividers, or surface tint rather than bordered cards
    nested inside cards.
- **Skip decorative numbering and fake telemetry**: never prefix headings with
    `01`, `02`, `[ 01 / 04 ]`, or Roman numerals unless the steps form a genuine
    sequence; omit synthetic `"LIVE"` dots, `"SCROLL"` cues, and rotated edge
    text.
- **Direct, customer-facing copy**: state clearly what the product does and how
    it helps — cut philosophical manifestos, filler (*"seamless"*, *"elevate"*,
    *"reimagined"*), stacked adjectives before every noun, and fourth-wall
    comments about your own design. Lead headings with benefits rather than raw
    specs (`"Lightweight shell"`, not `"2.6 kg Cabin Mass"`), keep headlines
    whole without `<br><em>` italic splits, and avoid em-dashes or spaced
    en-dashes in generated copy (always preserve user-supplied text verbatim).

## 5. Pre-delivery checklist and full-page visual critique

1. **Audit code and copy against every checklist item before finishing**:
    - [ ] **Opening format fit**: news, blogs, docs, dashboards, tools, and
        resumes open straight into live content — zero marketing hero banner;
        hero-led pages get a bold non-split composition bleeding to `y = 0`,
        `<= 25` words of supporting copy, one primary action, and no bottom
        KPI/spec strip.
    - [ ] **Typography discipline**: no more than `2` font families (use
        `tabular-nums` rather than a 3rd monospace font unless the project is a
        code, documentation, or terminal tool); no more than `3` distinct body
        font-size steps below the hero (`4` only when a dense dashboard or table
        was requested; hero `<h1>` and navbar wordmark exempt); one consistent
        body size across paragraphs and lists; sentence-case UI labels; nothing
        `< 13px` (`0.8125rem`) above the fold.
    - [ ] **Zero decorative UI clutter**: every section opens with its
        `<h1>`/`<h2>` (zero eyebrow kickers); zero decorative non-interactive
        chips, badges, or category tags of any shape (rounded or
        square/rectangular); zero decorative `01`/`02`/Roman heading prefixes or
        fake `"LIVE"`/`"SCROLL"` cues; one primary CTA button per content
        section at most (non-button controls for mode/filter/size choices); zero
        nested card-in-card boxes.
    - [ ] **Copy and transition hygiene**: headings (`<h1>`-`<h3>`) lead with
        user benefits, not raw numbers or specs (`"Instant local reasoning"`,
        not `"256 GB RAM Tier"`); headlines stay whole, with no `<br><em>`
        italic splits; generated copy in HTML and JS contains zero em-dashes or
        spaced en-dashes; CSS transitions name explicit properties (never
        `transition: all` / `transition-all`); and
        `@media (prefers-reduced-motion: reduce)` is honored.

2. **Inspect the rendered site across every section and viewport**:
    - When browser or screenshot tools are available, run the local dev or HTTP
        server so web fonts and project assets load, then capture **both desktop
        (opening viewport AND scrolled below-the-fold sections at true desktop
        viewport height) and `390x844` mobile views**, and inspect every
        screenshot directly.
    - Verify single-line desktop navigation, clean scrolled header separation,
        zero text/visual collisions, sustained visual ambition with the 3-size
        body hierarchy held all the way to the footer, and zero horizontal
        overflow or clipped display words on desktop and mobile. Apply any fixes
        in a single focused pass.
