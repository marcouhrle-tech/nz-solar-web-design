# CLAUDE.md — Out of the Box Web Agency Website Rules

## About This Project
- Website for **Out of the Box Web Agency**, a web design studio based in Nelson, New Zealand
- Tone: creative, confident, modern, and approachable
- Target audience: local Nelson businesses and organisations looking for a web design partner
- Goal: showcase the agency's work, communicate value, and convert visitors into enquiries

## Always Do First
- **Invoke the `frontend-design` skill** before writing any frontend code, every session, no exceptions.

## Reference Images
- If a reference image is provided: match layout, spacing, typography, and color exactly. Swap in placeholder content (images via `https://placehold.co/`, generic copy). Do not improve or add to the design.
- If no reference image: design from scratch with high craft (see guardrails below).
- Screenshot your output, compare against reference, fix mismatches, re-screenshot. Do at least 2 comparison rounds. Stop only when no visible differences remain or user says so.

## Local Server
- **Always serve on localhost** — never screenshot a `file:///` URL.
- Start the dev server: `node serve.mjs` (serves the project root at `http://localhost:3000`)
- `serve.mjs` lives in the project root. Start it in the background before taking any screenshots.
- If the server is already running, do not start a second instance.

## Screenshot Workflow
- Puppeteer is installed at `C:/Users/marco/AppData/Local/Temp/puppeteer-test/`. Chrome cache is at `C:/Users/marco/.cache/puppeteer/`.
- **Always screenshot from localhost:** `node screenshot.mjs http://localhost:3000`
- Screenshots are saved automatically to `./temporary screenshots/screenshot-N.png` (auto-incremented, never overwritten).
- Optional label suffix: `node screenshot.mjs http://localhost:3000 label` → saves as `screenshot-N-label.png`
- `screenshot.mjs` lives in the project root. Use it as-is.
- After screenshotting, read the PNG from `temporary screenshots/` with the Read tool — Claude can see and analyze the image directly.
- When comparing, be specific: "heading is 32px but reference shows ~24px", "card gap is 16px but should be 24px"
- Check: spacing/padding, font size/weight/line-height, colors (exact hex), alignment, border-radius, shadows, image sizing

## Output Defaults
- Single `index.html` file, all styles inline, unless user says otherwise
- Tailwind CSS via CDN: `<script src="https://cdn.tailwindcss.com"></script>`
- Placeholder images: `https://placehold.co/WIDTHxHEIGHT`
- Mobile-first responsive

## Brand Assets
- Always check the `brand_assets/` folder before designing. It may contain logos, color guides, style guides, or images.
- If assets exist there, use them. Do not use placeholders where real assets are available.
- If a logo is present, use it. If a color palette is defined, use those exact values — do not invent brand colors.

## Brand Direction
- **Name:** Out of the Box Web Agency
- **Logo:** TBD — check `brand_assets/` folder; use placeholder if none present
- **Primary color:** TBD — to be defined by client. Do not use default Tailwind blue/indigo.
- **Accent color:** TBD — to be defined by client.
- **Background:** Clean off-white or very light warm gray (e.g. `#F9F7F4`) until brand colors are set
- **Fonts:** Pair a strong display font for headings with a clean sans for body — specific pairing TBD
- **Imagery:** Local Nelson scenes, real work samples, team shots, creative process
- **Avoid:** Generic stock photo clichés, overly corporate feel, anything that feels templated or mass-produced

## Agency Content

### Location & Language
- Nelson, New Zealand
- Services in **English**
- Primary target audience: local Nelson businesses, hospitality, retail, professional services, non-profits

### Tagline / Core Message
- TBD — to be defined with client

### Services
**Website Design & Development**
- Custom website design
- Mobile-first, responsive builds
- Single-page and multi-page sites

**E-commerce**
- Online store setup
- Product catalogue and payment integration

**Branding & Identity**
- Logo design
- Brand guidelines and colour palettes

**Ongoing Support**
- Website maintenance and updates
- Hosting and domain management

### Process (example — confirm with client)
1. Discovery & brief
2. Design concepts
3. Build & review
4. Launch & handover

### Pages
Home, About, Services, Portfolio, Process, Contact

### CTA Buttons (placeholders — confirm with client)
- Primary: "Start a project"
- Secondary: "See our work"
- Also: "Get in touch", "View all services"

---

## Anti-Generic Guardrails
- **Colors:** Never use default Tailwind palette (indigo-500, blue-600, etc.). Use the brand palette once defined; until then use neutral tones.
- **Shadows:** Never use flat `shadow-md`. Use layered, color-tinted shadows with low opacity.
- **Typography:** Never use the same font for headings and body. Apply tight tracking (`-0.03em`) on large headings, generous line-height (`1.7`) on body.
- **Gradients:** Layer multiple radial gradients. Add grain/texture via SVG noise filter for depth.
- **Animations:** Only animate `transform` and `opacity`. Never `transition-all`. Use spring-style easing.
- **Interactive states:** Every clickable element needs hover, focus-visible, and active states. No exceptions.
- **Images:** Add a gradient overlay (`bg-gradient-to-t from-black/60`) and a color treatment layer with `mix-blend-multiply`.
- **Spacing:** Use intentional, consistent spacing tokens — not random Tailwind steps.
- **Depth:** Surfaces should have a layering system (base → elevated → floating), not all sit at the same z-plane.

## Hard Rules
- Do not add sections, features, or content not in the reference
- Do not "improve" a reference design — match it
- Do not stop after one screenshot pass
- Do not use `transition-all`
- Do not use default Tailwind blue/indigo as primary color
