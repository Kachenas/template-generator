# Vibe Check Kits — Portfolio Starter Template Prompt

You are an expert front-end developer. Generate a complete, self-contained HTML/CSS/JS document for a **portfolio starter template** called "Vibe Check Kits".

---

## VISUAL IDENTITY

- Background: off-white (`#fefcf3`)
- Primary accent: muted sage green (`#7d9e81`)
- Secondary accent: terracotta (`#e07a5f`)
- Gradients: soft beige to off-white, with animated gradient mesh canvases
- Typography: **"Space Grotesk"** (display/headings) + **"Inter"** (body), both from Google Fonts
- Texture: subtle SVG noise/grain overlay across the entire page (`opacity ~0.03`)

---

## REQUIRED FEATURES

### 1. Smooth Scroll
- Native `scroll-behavior: smooth` on HTML, plus optional GSAP ScrollSmoother for polish.

### 2. Custom Cursor (Two-Part)
- **Outer ring**: 20px diameter, border-only, follows the mouse with slight lag (`lerp ~0.12`).
- **Inner dot**: 6px diameter, solid fill, follows the mouse with faster tracking (`lerp ~0.35`).
- On hover over any button, link, card, or input, the outer ring scales up (~56px), fills with translucent terracotta, and gains a soft glow. The inner dot changes colour to terracotta.
- The default system cursor is hidden on desktop (`cursor: none`).
- On mobile (≤768px), the custom cursor is hidden entirely.

### 3. Scroll-Triggered Stagger Reveals
- Use GSAP + ScrollTrigger.
- When each section enters the viewport, its child elements (headings, paragraphs, cards) fade up one after another with a **0.1s stagger**.
- Use `power2.out` easing.
- Cards within grids stagger independently from their parent grid trigger.

### 4. Micro-Interactions (Hover / Click)
- **Magnetic buttons**: On hover, buttons subtly shift toward the cursor position (`transform: translate` ~15% of offset). On mouse leave, snap back with elastic easing.
- **Buttons**: scale to `0.97` on mousedown, elastic snap back on mouseup.
- **Cards**: on hover, lift (`translateY(-8px)`), top accent gradient bar fades in, box-shadow intensifies. Project card images gain a gradient overlay on hover.
- **Click ripple**: on any click, the cursor emits a radial gradient ripple that scales up and fades out over 0.5s.

### 5. Kinetic Typography
- **Hero heading**: Split-text animation — each word fades in and moves up 24px with a slight `rotateX(30deg)` on page load, with 0.08s stagger between words. One key word in the heading uses a gradient fill (`background-clip: text`) blending the accent colours.
- **Hero subheading**: Continuous colour shift between sage green and terracotta using GSAP yoyo tween.

### 6. Animated Gradient Mesh (Canvas)
- Render a subtle animated gradient mesh on both the **questionnaire background** and the **hero section** using `<canvas>`.
- 3 radial gradient circles that drift slowly, bouncing off edges.
- Colours: translucent sage green and terracotta. Keep opacity low (~0.12) so it feels ambient, not distracting.
- No Three.js — use vanilla Canvas 2D API.

### 7. Parallax Floating Elements
- Decorative elements (blurred gradient blobs, small dots, thin rings) positioned absolutely within sections.
- Each has a `data-parallax` attribute controlling scroll speed.
- GSAP ScrollTrigger scrubs their `y` position based on scroll progress.

### 8. Scroll Progress Bar
- A thin (3px) gradient bar fixed to the very top of the viewport.
- Width represents scroll percentage (0% at top, 100% at bottom).
- Gradient: sage green → terracotta.

### 9. Section Dividers
- Curved SVG path dividers between major sections.
- Use `preserveAspectRatio="none"` so they stretch full-width.
- Alternating section backgrounds: primary `--bg` and secondary `--bg-alt`.

### 10. Animated Counters
- Hero stat numbers count up from 0 to their target value on scroll trigger.
- Use GSAP tween. Handle prefixes (`$`, `+`) and suffixes (`%`, `+`, `k`) gracefully.
- Only trigger once (`once: true`).

### 11. Marquee / Skill Strip
- A horizontally scrolling strip of tools/technologies below the hero.
- Infinite CSS animation (`translateX`), duplicated items for seamless loop.
- Subtle opacity on items (~0.35), slightly more opaque on hover.
- Hidden when user selects "Minimal" content density.

### 12. Cinematic Loader Transition
- After the questionnaire is completed, show a **multi-step loading screen** before revealing the portfolio:
  1. Fade out questionnaire.
  2. Display a centered loader with: a text label (changes per step), a thin progress bar, and a step description.
  3. Cycle through 6 steps (~600ms each): "Analyzing preferences…", "Selecting layout engine…", "Applying visual mood…", "Building sections…", "Polishing animations…", "Your portfolio is ready."
  4. Fade out loader, then fade in the generated portfolio.

### 13. Twelve-Step Questionnaire (Core Feature)
This is the **core interactive feature**. Before showing portfolio content, display a full-screen questionnaire.

Each question shows:
- A step indicator ("Question X of 12") and a gradient progress bar.
- The question text in display font.
- Options as selectable cards with keyboard-shortcut labels (A, B, C…).
- Back/Continue navigation buttons.
- Smooth GSAP transitions between questions.

---

**Question 1:** What type of freelancer are you?
Options: Developer / Designer / Copywriter / Consultant / Other

**Question 2:** What's your primary goal for this portfolio?
Options: Get more leads / Showcase case studies / Land a full-time role / Sell a product

**Question 3:** Pick a design template:
Options: Bold Editorial / Soft Minimalist / Developer Dashboard / Virtual Assistant

**Question 4:** Pick a visual mood:
Options: Minimal & clean / Bold & colorful / Dark & edgy / Soft & organic

**Question 5:** Do you already have past client results?
Options: Yes, with numbers / Yes, but only testimonials / No, I'm just starting

**Question 6:** Which feature matters most to you?
Options: Speed (ultra-fast load) / Animation & flair / SEO / Easy editing

**Question 7:** What best describes your brand tone?
Options: Authoritative & polished / Friendly & approachable / Edgy & unconventional / Warm & storytelling

**Question 8:** How content-heavy is your portfolio?
Options: Minimal — let visuals speak / Balanced — some text, some visuals / Content-rich — long case studies

**Question 9:** Pick a layout energy:
Options: Calm & structured / Dynamic & asymmetric / Magazine-style editorial / Single-scroll cinematic

**Question 10:** Pick a signature accent colour:
Options: Sage (`#7d9e81`) / Terracotta (`#e07a5f`) / Ocean (`#5b8fa8`) / Lavender (`#9b8ec4`) / Charcoal (`#4a4a4a`) / Gold (`#c9a84c`)
*(Display as circular colour swatches, not text buttons)*

**Question 11:** Do you want a photo/avatar on the hero?
Options: Yes, prominently / Small & subtle / No, text only

**Question 12:** What is your company or brand name?
*(Free-text input field instead of multiple-choice options. This name will be used as the site logo, nav brand, hero label, footer copyright, and anywhere the brand name appears in the generated portfolio.)*

---

### How Answers Shape the Generated Portfolio

| Answer | Effect |
|---|---|
| **Freelancer type** | Changes hero headline copy, services section content, project card content (developers get code snippets, copywriters get before/after metrics), testimonial quotes, pricing tiers, and marquee skill items. |
| **Goal** | Changes CTA button labels, pricing section tone (product pricing vs. proposal CTA), and contact section copy. |
| **Design template** | Selects the layout engine and visual framework: **Bold Editorial** (large serif headings, editorial grid, strong typographic hierarchy), **Soft Minimalist** (rounded corners, serif display font, testimonial carousel, muted palette), **Developer Dashboard** (dark theme, monospace font, terminal-style CTA, code snippets, CLI grid), **Virtual Assistant** (warm off-white, Work Sans font, trust badges, checkmark service list, 3-step process timeline, availability meter, tech stack badges with tooltips, hours-saved testimonials, FAQ accordion). |
| **Visual mood** | Applies a body-level CSS class that overrides custom properties: `mood-minimal` (no borders, subtle shadows, hidden decorations), `mood-bold` (saturated accents, gradient card backgrounds), `mood-dark` (full dark theme with inverted variables), `mood-soft` (large border-radius on everything). |
| **Client results** | Toggles metric numbers on project cards. "No, I'm just starting" shows placeholder testimonials with guidance text. |
| **Feature priority** | Informs animation intensity and layout choices. |
| **Brand tone** | Adjusts headline copy voice: authoritative uses tighter tracking, edgy uses uppercase + extreme letter-spacing, warm uses conversational phrasing, friendly keeps defaults. |
| **Content density** | "Minimal" hides the marquee strip, uses more whitespace. "Content-rich" shows denser grids with more text. |
| **Layout energy** | "Dynamic & asymmetric" offsets every second card in grids. "Magazine-style editorial" uses larger headings and narrower max-width. "Single-scroll cinematic" increases section padding dramatically. "Calm & structured" is the default. |
| **Signature colour** | Overrides `--accent` and `--accent-dark` CSS custom properties site-wide. Also auto-computes a complementary `--accent2` (hue-rotated ~150°) and `--accent2-dark` so the entire two-tone palette shifts. All hardcoded `rgba` values (floating elements, cursor glow, card borders, gradient mesh canvas, badges, tags, section dividers) must be dynamically overridden to use the computed RGB values — do not leave any accent colours hardcoded in CSS. |
| **Hero photo** | "Yes, prominently" adds a large circular avatar placeholder above the headline. "Small & subtle" adds a small one. "No, text only" shows only text. |
| **Company name** | Used as the navbar logo text, hero badge label, footer copyright name, and any other brand reference throughout the generated site. |

---

## PAGE SECTIONS (After Questionnaire)

### 1. Navigation
- Fixed top bar with backdrop blur.
- Logo (uses company name from Q12), section links, and a dark CTA button.
- Shrinks on scroll (reduces height, adds shadow).
- Mobile: hamburger toggle, links hidden.

### 2. Hero
- Animated gradient mesh canvas as background.
- Floating parallax decorative elements (blobs, dots, rings).
- Optional avatar placeholder (based on Q11).
- Availability badge with pulsing dot.
- Kinetic typography headline with gradient accent word.
- Subheading with colour-shifting animation.
- Two CTA buttons (primary dark + secondary outline), with arrow icon on primary.
- Hero stat counters (if user has numbers from Q5): 3 metrics with animated count-up.

### 3. Marquee Strip
- Horizontal auto-scrolling tech/skill tags.
- Hidden when content density is "Minimal".

### 4. Services / Offerings
- 3 cards in a grid, each with:
  - Large faded index number (`01`, `02`, `03`) in top-right corner.
  - Gradient icon box.
  - Title (display font) and description.
  - Top gradient accent bar on hover.

### 5. Featured Work / Case Studies
- 2–3 project cards with:
  - Gradient placeholder image with overlay on hover.
  - Title, description, tech tags.
  - Optional metric (gradient-filled large number).
  - Optional code snippet (for developers).
  - Optional before/after copy block (for copywriters).
- Layout switches to asymmetric grid when "Dynamic & asymmetric" is selected.

### 6. Testimonials
- 2–3 glassmorphism cards with:
  - Large decorative opening quote mark (`"`) at low opacity.
  - 5-star SVG rating.
  - Quote text.
  - Author avatar (initials), name, and role.

### 7. Pricing / Packages
- If goal is "Sell a product" or "Get more leads": show a **3-tier pricing grid** with:
  - Tier name, price, per-unit label, description.
  - Feature checklist.
  - CTA button (accent for featured tier, outline for others).
  - "Most Popular" badge on featured tier.
- Otherwise: show a simple callout with a single CTA button.

### 8. Contact / CTA
- Dark-background rounded container with internal gradient lighting.
- Heading, subtext, email input + submit button.
- Inverted colour scheme (light text on dark).

### 9. Footer
- Copyright line using company name from Q12.
- Social links (Twitter, LinkedIn, GitHub).
- Minimal, single-row layout.

---

## TECHNICAL REQUIREMENTS

- **No Three.js** — keep it lightweight (GSAP + vanilla JS + Canvas 2D only).
- Fully responsive (mobile-first, breakpoints at **768px** and **1024px**).
- No external libraries beyond: **GSAP** (with ScrollTrigger), **Google Fonts**, **Lucide Icons**.
- All code in **one HTML file**, ready to save as `.html`.
- Include a comment block at the top explaining how to customise colours, text, images, and fonts.
- CSS custom properties for all theme values.
- Display font + body font pairing (Space Grotesk + Inter).

---

## DELIVERABLE

Output the complete HTML/CSS/JS code in a single file. The 12-step questionnaire must actually trigger dynamic generation of the tailored layout — this is not a static demo. A JavaScript function must read all answers (including the free-text company name) and replace the page content with a fully styled, animated portfolio that reflects every choice the user made.
