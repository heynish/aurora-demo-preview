# Landing page brief: Callista Validation AI

**For:** Claude, building this page in GoHighLevel.
**Build:** one landing page on its own subdomain, `validation.callista.ch` (suggested; same pattern as `iam.callista.ch`).
**Language:** English. A German version can follow later, as on `iam.callista.ch`.
**Model to follow:** https://iam.callista.ch/. Use the same group look (header, footer, fonts, colours, label style). Improve on it with the motion, product visuals and FAQ specified below.

Read the whole brief before building. Copy in quotation blocks and under "Copy" is final text: use it word for word. Notes in *italics* are instructions to you and must not appear on the page.

---

## 0. Rules you must follow

1. **No client or company names.** Do not name any pharma company, client or prospect anywhere on the page, in alt text or in metadata.
2. **No platform vendor names in page text.** Say "your validation platform" or "a digital validation platform". Some screenshots show a platform name inside the product; that is allowed only with the caption given in the manifest.
3. **Every demo number is labelled.** Any figure from the demo site carries the label given in its section ("Estimate", "Demo site", or the footnote). Do not round further and do not add numbers of your own.
4. **No claims of certification or validation.** Do not write "validated", "certified", "compliant", "approved by" or similar about the product. It is a prototype; the page says so.
5. **No invented proof.** No testimonials, client logos, star ratings, "trusted by" bars, counters of customers or awards.
6. **The AI never decides.** Do not write that the AI approves, decides, signs or releases anything. People do.
7. **The assets are already in GoHighLevel.** All 67 files are in the media library of the Callista CH account, folder "Validation landing page". Use the URLs in section 2 exactly as given. Do not download, re-upload, rename or replace them, and do not use stock images.
8. **Do not link to any demo or preview URL.** Visitors reach the demo by booking a walkthrough.

---

## 1. Design system

### Colours (same as iam.callista.ch, plus one sand tone that matches the 3D renders)

| Token | Hex | Use |
|---|---|---|
| ink | `#141414` | Dark sections, headings on light, footer |
| pink | `#EA3F74` | Primary buttons, key numbers, active states |
| purple | `#9141BE` | Secondary accent; anything about the optional language model |
| teal | `#00AA8D` | "With the assistant", "Live", ticks, rules-based results |
| sand | `#E8E5DE` | Hero and sections that show plant renders. **This is the exact background of the 3D renders, so they blend with no visible edge.** |
| paper | `#F5F4F0` | Light alternate sections |
| white | `#FFFFFF` | Cards |
| line | `#EBEBEB` | Card borders, dividers |
| muted | `#6B6B6B` | Secondary text on light |
| muted-on-dark | `#9CA3AF` | Secondary text on ink |

Teal-tinted panel background (for the "assistant result" cards): `#E6F5F1` with a `#BFE6DC` border.

### Type
- Headings: **Montserrat** 600–700. H1 56/64 desktop, 36/42 mobile. H2 40/48 desktop, 28/34 mobile. Letter-spacing −0.01em.
- Body: **Roboto** 400, 18/28 desktop, 16/26 mobile. Bold 500.
- Section labels (eyebrows): Roboto 500, 12px, uppercase, letter-spacing 0.14em, pink on light sections, teal on dark sections. Same style as "OUR SERVICE OFFERING" on iam.callista.ch.
- Big numbers: Montserrat 700, 64px desktop, tabular figures.

### Layout
- Max content width 1200px; 24px side padding on mobile, no horizontal scroll at 360px width.
- Section padding: 120px top and bottom on desktop, 72px on mobile.
- Cards: white, 1px `line` border, 16px radius, soft shadow `0 8px 30px rgba(20,20,20,0.06)`.
- Screenshots sit in a simple browser frame: 12px radius, a 28px top bar in `#F0EEEA` with three 8px grey dots, and the soft shadow.
- Background rhythm, top to bottom: sand → ink → paper → white → sand → ink → white → paper → ink → white → ink (closing) → ink (footer).

### Motion (subtle, never in the way)
- **Scroll reveal:** each section's heading, then its cards, fade in and rise 16px. 400ms, ease-out, 80ms stagger between cards. Once only.
- **Videos:** every loop is `autoplay muted loop playsinline` with its poster image and `preload="metadata"`. Play only while in view; pause when scrolled out. No controls, no sound.
- **Number count-up:** the big numbers in sections 7 and 8 count up once, over 1.2s, when they enter the view.
- **Hero float:** the two assistant panels in the hero drift up and down by 6px over 6s, out of phase with each other.
- **Hover:** cards lift by 2px and the shadow deepens slightly; buttons darken by 8%.
- **Reduced motion:** if the visitor has `prefers-reduced-motion: reduce`, show posters instead of videos, no float, no count-up, and no rise (fade only).

### Buttons
- Primary: pink background, white text, 12px radius, 16px/24px padding, Montserrat 600, trailing arrow "→".
- Secondary: transparent, 1px ink border (white border on dark), ink text (white on dark).

---

## 2. Asset manifest

**Location:** GoHighLevel media library, Callista CH account, folder **Validation landing page** (67 files). Every URL below is public and permanent; use it directly in image, video and favicon elements.

All screenshots come from Callista's working prototype on an invented site, "Aurora Biologics". Every person, machine, vendor and document in them is fictional.

### 2.1 Hero and social

| ID | File | Size | Alt text | Use |
|---|---|---|---|---|
| A1 | https://files.leadconnectorhq.com/file/6b0ecd848a390e466dab76ee/hero-composite.jpg | 2400×1350 | Isometric model of a biologics plant with two AI assistant results: a validation package being drafted, and a protocol check before QA review | Hero, desktop (fallback if layered build is not possible) |
| A2 | https://files.leadconnectorhq.com/file/6b0ecd84d58dea3435daf96e/hero-composite-1200.jpg | 1200×675 | Same as A1 | Hero, mobile |
| A3 | https://files.leadconnectorhq.com/file/6b0ecd8b3abd6588558725d9/plant-site.jpg | 1376×768 | Isometric model of a biologics manufacturing site: warehouse, upstream, downstream, fill-finish, QC lab, utilities and IT | Hero background layer (layered build) |
| A4 | https://files.leadconnectorhq.com/file/6b0ecd8466f2f87a81a7fe8b/og-image.jpg | 1200×630 | Isometric model of a biologics manufacturing site | Open Graph and Twitter image |

### 2.2 Assistant result panels (cropped from the product, 2× resolution)

| ID | File | Size | Alt text | Use |
|---|---|---|---|---|
| P1 | https://files.leadconnectorhq.com/file/6b0ecd913abd65885587270d/panel-package-assistant.webp | 2328×494 | Package assistant: write a new bioreactor's validation package one document at a time; the assistant drafts each one | Hero layer, section 4 |
| P2 | https://files.leadconnectorhq.com/file/6b0ecd92ab9c968c9c4247dd/panel-review-assistant.webp | 2328×404 | Review assistant: 3 of 11 steps need a fix before QA signs off; 58 % chance QA sends it back | Hero layer, section 5 |
| P3 | https://files.leadconnectorhq.com/file/6b0ecd917a860cbfcaff776f/panel-impact-assistant.webp | 2328×494 | Impact assistant: this change touches 7 of 10 requirements, 5 of them critical | Section 5 |
| P4 | https://files.leadconnectorhq.com/file/6b0ecd92eac38f3578938ec3/panel-vendor-report-reader.webp | 2328×438 | Vendor report reader: 48 requirements on 21 systems need not be tested again on site | Section 5 |
| P5 | https://files.leadconnectorhq.com/file/6b0ecd918a390e466dab78a0/panel-deviation-assistant.webp | 2328×538 | Deviation assistant: 5 similar cases were closed before; the closest took 33 days | Section 5 |

### 2.3 Full screens (content area, 2× resolution, 2432×1800)

| ID | File | Alt text | Use / caption |
|---|---|---|---|
| S1 | https://files.leadconnectorhq.com/file/6b0ecd90d58dea3435dafad0/package-document-editor.webp | A drafted user requirements document in its template, with the source of every line and the checks before submission | Section 4 |
| S2 | https://files.leadconnectorhq.com/file/6b0ecd8e7a860cbfcaff7713/engineer-package-overview.webp | The package page: documents in the order they are written, each unlocked when the one before is submitted | Section 4 (optional) |
| S3 | https://files.leadconnectorhq.com/file/6b0ecd8e66f2f87a81a80007/engineer-protocol-review.webp | An executed OQ protocol in the validation platform with the review assistant's findings on its steps | Section 5 (optional) |
| S4 | https://files.leadconnectorhq.com/file/6b0ecd8eab9c968c9c42474d/engineer-change-impact.webp | A change request in the QMS with the requirements, documents and similar cases it touches | Section 5 (optional) |
| S5 | https://files.leadconnectorhq.com/file/6b0ecd8eeac38f3578938e67/engineer-vendor-library.webp | Vendor FAT and SAT reports in the library, each with the tests it proves | Section 5 (optional) |
| S6 | https://files.leadconnectorhq.com/file/6b0ecd9066f2f87a81a80065/overview-sixteen-use-cases.webp | Sixteen AI use cases sorted into Adopt, Extend and Build, ten of them live | Section 5 strip |
| S7 | https://files.leadconnectorhq.com/file/6b0ecd90ab9c968c9c424775/overview-architecture.webp | Where the assistants sit: systems of record, the AI layer beside them, and the people who decide | Section 6. **Caption required:** "The demo runs on a mock of a validation platform's API. It is not connected to any vendor's product." |
| S8 | https://files.leadconnectorhq.com/file/6b0ecd8e66f2f87a81a80008/effort-saved.webp | The same year's tasks by hand and with the assistants, per assistant | Section 7 |
| S9 | https://files.leadconnectorhq.com/file/6b0ecd907a860cbfcaff7741/overview-facility.webp | The demo site with its documents and use cases per plant area | Section 7 |
| S10 | https://files.leadconnectorhq.com/file/6b0ecd8eeac38f3578938e5b/governance.webp | What each assistant may do, may not do, and who decides | Section 8 |
| S11 | https://files.leadconnectorhq.com/file/6b0ecd906afbbd33f3070735/overview-lifecycle.webp | The validation lifecycle from plan to retirement, with where each assistant helps | Optional |
| S12 | https://files.leadconnectorhq.com/file/6b0ecd923abd658855872731/validation-flow.webp | Where validation time goes, rebuilt from the audit trail | Section 5, flow analyst card |
| S13 | https://files.leadconnectorhq.com/file/6b0ecd90ab9c968c9c424785/overview-facility-plant.webp | The demo site's plant areas and the number of systems in each | Optional |

### 2.4 Animated loops (MP4 H.264 + WebM VP9, no audio, 1216×900, 7–13 s)

For each loop: use the MP4 as the main source, the WebM as an alternative source, and the poster as the poster image.

| ID | Files | Length | What it shows | Use |
|---|---|---|---|---|
| V1 | MP4: https://files.leadconnectorhq.com/file/6b0ecd9b66f2f87a81a801d7/loop-package.mp4<br>WebM: https://files.leadconnectorhq.com/file/6b0ecd9b66f2f87a81a801e3/loop-package.webm<br>Poster: https://files.leadconnectorhq.com/file/6b0ecd9a6afbbd33f3070982/loop-package-poster.jpg | 11 s | The package page; "Draft with the assistant" opens a drafted URS, which scrolls past requirements, each with its source, to the open questions and the approval block | Section 4 (main visual) |
| V2 | MP4: https://files.leadconnectorhq.com/file/6b0ecd986afbbd33f30708f4/loop-architecture.mp4<br>WebM: https://files.leadconnectorhq.com/file/6b0ecd98ab9c968c9c424949/loop-architecture.webm<br>Poster: https://files.leadconnectorhq.com/file/6b0ecd98d58dea3435dafca4/loop-architecture-poster.jpg | 13 s | A request travels from the platform through the access check, retrieval and the rules lane to staging, a person's decision and the signature; a reworded draft that lost its citation is rejected and the cited draft is used | Section 6 (main visual, with the S7 caption) |
| V3 | MP4: https://files.leadconnectorhq.com/file/6b0ecd9866f2f87a81a80157/loop-facility.mp4<br>WebM: https://files.leadconnectorhq.com/file/6b0ecd986afbbd33f30708f5/loop-facility.webm<br>Poster: https://files.leadconnectorhq.com/file/6b0ecd985fc450f56facb206/loop-facility-poster.jpg | 13 s | The demo site builds up layer by layer: plant, validation documents, systems of record, use cases | Section 7 |
| V4 | MP4: https://files.leadconnectorhq.com/file/6b0ecd9aab9c968c9c424991/loop-lifecycle.mp4<br>WebM: https://files.leadconnectorhq.com/file/6b0ecd9a5fc450f56facb24a/loop-lifecycle.webm<br>Poster: https://files.leadconnectorhq.com/file/6b0ecd9966f2f87a81a801a7/loop-lifecycle-poster.jpg | 12 s | The validation lifecycle builds up: equipment qualification, process validation and operation, then the use cases on each stage | Optional |
| V5 | MP4: https://files.leadconnectorhq.com/file/6b0ecd9b66f2f87a81a801ff/loop-review.mp4<br>WebM: https://files.leadconnectorhq.com/file/6b0ecd9b5fc450f56facb276/loop-review.webm<br>Poster: https://files.leadconnectorhq.com/file/6b0ecd9bab9c968c9c4249e5/loop-review-poster.jpg | 7 s | A protocol with the review assistant's result, scrolling to its findings and why the estimate is 58 % | Section 5, review card (on hover or click) |
| V6 | MP4: https://files.leadconnectorhq.com/file/6b0ecd99ab9c968c9c424965/loop-impact.mp4<br>WebM: https://files.leadconnectorhq.com/file/6b0ecd99d58dea3435dafcf8/loop-impact.webm<br>Poster: https://files.leadconnectorhq.com/file/6b0ecd996afbbd33f3070942/loop-impact-poster.jpg | 7 s | A change request with the impact assistant's result, scrolling to the requirements it touches | Section 5, impact card (on hover or click) |

### 2.5 Plant renders and icons

| ID | File | Alt text |
|---|---|---|
| R1 | https://files.leadconnectorhq.com/file/6b0ecd867a860cbfcaff75fd/plant-upstream.jpg | Upstream: single-use bioreactors |
| R2 | https://files.leadconnectorhq.com/file/6b0ecd8466f2f87a81a7fe7f/plant-downstream.jpg | Downstream: chromatography and filtration |
| R3 | https://files.leadconnectorhq.com/file/6b0ecd84927691569cf4390b/plant-fillfinish.jpg | Fill-finish: isolator filling line and autoclaves |
| R4 | https://files.leadconnectorhq.com/file/6b0ecd863abd65885587251f/plant-qclab.jpg | QC lab: analytical instruments |
| R5 | https://files.leadconnectorhq.com/file/6b0ecd8666f2f87a81a7fec3/plant-utilities.jpg | Utilities: clean steam, water and HVAC |
| R6 | https://files.leadconnectorhq.com/file/6b0ecd867a860cbfcaff7608/plant-warehouse.jpg | Warehouse: cold storage and freezers |
| R7 | https://files.leadconnectorhq.com/file/6b0ecd848a390e466dab76e2/plant-itot.jpg | IT/OT: servers and control systems |

3D icons, 256×256 PNG with transparent background, in the Callista colours. Display at 56–72px. Alt text: empty (`alt=""`); they are decorative. Sections refer to them by name.

| Name | URL |
|---|---|
| `icon-assistant` | https://files.leadconnectorhq.com/file/6b0ecd5e927691569cf43472/icon-assistant.png |
| `icon-platform` | https://files.leadconnectorhq.com/file/6b0ecd60927691569cf434d2/icon-platform.png |
| `icon-qms` | https://files.leadconnectorhq.com/file/6b0ecd6166f2f87a81a7fa80/icon-qms.png |
| `icon-signature` | https://files.leadconnectorhq.com/file/6b0ecd615fc450f56facaa18/icon-signature.png |
| `icon-regulators` | https://files.leadconnectorhq.com/file/6b0ecd613abd658855871f75/icon-regulators.png |
| `icon-vendors` | https://files.leadconnectorhq.com/file/6b0ecd62ab9c968c9c424071/icon-vendors.png |
| `icon-upstream` | https://files.leadconnectorhq.com/file/6b0ecd6266f2f87a81a7facd/icon-upstream.png |
| `icon-downstream` | https://files.leadconnectorhq.com/file/6b0ecd5eeac38f3578938840/icon-downstream.png |
| `icon-fillfinish` | https://files.leadconnectorhq.com/file/6b0ecd5eab9c968c9c423ffd/icon-fillfinish.png |
| `icon-qclab` | https://files.leadconnectorhq.com/file/6b0ecd607a860cbfcaff7191/icon-qclab.png |
| `icon-utilities` | https://files.leadconnectorhq.com/file/6b0ecd627a860cbfcaff71d9/icon-utilities.png |
| `icon-warehouse` | https://files.leadconnectorhq.com/file/6b0ecd62eac38f357893890e/icon-warehouse.png |
| `icon-itot` | https://files.leadconnectorhq.com/file/6b0ecd5e8a390e466dab70dc/icon-itot.png |
| `icon-cmo` | https://files.leadconnectorhq.com/file/6b0ecd5e8a390e466dab70d2/icon-cmo.png |
| `icon-corporate` | https://files.leadconnectorhq.com/file/6b0ecd5e66f2f87a81a7f9a7/icon-corporate.png |
| `icon-materials` | https://files.leadconnectorhq.com/file/6b0ecd607a860cbfcaff7185/icon-materials.png |
| `icon-market` | https://files.leadconnectorhq.com/file/6b0ecd605fc450f56faca9ec/icon-market.png |

### 2.6 Brand

| File | Use |
|---|---|
| https://files.leadconnectorhq.com/file/6b0ecd413abd658855871c15/callista-logo.svg | Header on light backgrounds |
| https://files.leadconnectorhq.com/file/6b0ecd4166f2f87a81a7f5d6/callista-logo-on-dark.svg | Footer and dark sections |
| https://files.leadconnectorhq.com/file/6b0ecd413abd658855871c21/callista-mark.svg | Favicon and small marks |

---

## 3. Metadata

- **Page title:** Callista Validation AI: AI assistants for GMP validation teams
- **Meta description:** AI assistants that draft validation packages, check protocols before QA, trace change impact and read vendor test reports, beside the validation platform you already use.
- **Open Graph title:** Callista Validation AI
- **Open Graph description:** Validation packages drafted from your approved records, checked before QA and signed by your people.
- **Open Graph image:** A4
- **Canonical:** `https://validation.callista.ch/`
- **Keywords:** AI for validation, CQV, commissioning qualification validation, IQ OQ PQ, URS, validation package, computer software assurance, CSA, change impact assessment, FAT SAT leverage, EU GMP Annex 22, Annex 11, GAMP AI, digital validation
- **Structured data:** Organization (Callista Holding AG, same as iam.callista.ch) plus FAQPage built from section 11.

---

## 4. Page sections

### Section 1 · Header (sticky)

*Layout:* logo left; links centre; button right. On scroll, the header gets a white background with a 1px `line` bottom border. On mobile, links collapse into a menu.

Copy:
- Links: **How it works** (→ section 6) · **Assistants** (→ section 5) · **Governance** (→ section 8) · **How we start** (→ section 9) · **FAQ** (→ section 11)
- Button (primary): **Book a walkthrough →** (→ section 12)

---

### Section 2 · Hero

*Background:* sand `#E8E5DE`.
*Layout:* two columns on desktop (text 45 %, visual 55 %); stacked on mobile, text first.
*Visual (preferred, layered):* A3 as the base, with P1 floating over its lower-left corner and P2 over its upper-right corner, each with a 16px radius and the soft shadow. Panels enter with a fade and 24px rise, P2 150ms after P1, then float (see Motion). *If layering is not possible, use A1 on desktop and A2 on mobile.*

Copy:

> **Eyebrow:** CALLISTA · AI FOR VALIDATION
>
> **H1 line 1:** Your next validation package,
> **H1 line 2 (pink):** drafted from the ones you approved.
>
> **Sub (Montserrat 500, 22px):** AI assistants for GMP validation teams. They draft, check and trace inside the validation platform and QMS you already use. Your engineers edit, and your people sign.
>
> **Body:** Every draft cites the approved record it came from. What has no precedent is left for the engineer, never guessed. Nothing enters a validated record until a qualified person approves it.
>
> **Primary button:** Book a 45-minute walkthrough →
> **Secondary button:** See what the assistants do

*Under the buttons, a row of four small chips (teal tick + text, muted colour):*

> ✓ Works beside your validation platform and QMS
> ✓ Every line cites its source
> ✓ Nothing is written into your records
> ✓ Runs in your own tenancy

---

### Section 3 · Where the time goes (problem)

*Background:* ink. Text white; body `muted-on-dark`.
*Layout:* heading block, then five cards in a row on desktop (2 + 3 on tablet, 1 column on mobile). Cards on ink: background `#1C1C1C`, border `#2E2E2E`. Each card has a 3D icon at the top.

Copy:

> **Eyebrow:** WHERE THE TIME GOES
>
> **H2:** Most validation hours go into copying, checking and searching.
>
> **Intro:** Engineers spend much of their week on work that follows fixed patterns. These are the tasks validation leads name first.

| Icon | Card title | Card text |
|---|---|---|
| `icon-platform` | Writing from precedent | A new machine's URS, risk assessment and IQ, OQ and PQ protocols are built by copying steps from a sister machine's approved documents, then checking every line by hand. |
| `icon-qms` | Review loops with QA | Protocols reach QA with errors a checklist would catch: a missing unit, a vague acceptance criterion, a step traced to no requirement. Each return costs days. |
| `icon-signature` | Change and deviation impact | To assess a change, someone follows the traceability matrix by hand and searches the QMS for similar cases. |
| `icon-vendors` | Vendor evidence left unused | FAT and SAT reports arrive as long PDFs. Reusing a vendor's test means reading every page and matching it to a requirement, so many tests are repeated on site. |
| `icon-regulators` | Inspection questions | An inspector's question means searching the platform, the QMS and the procedures one by one, while the inspector waits. |

> **Closing line (Montserrat 600, 24px, white, centred under the cards):** None of this needs a new system for your engineers. It needs assistants inside the systems they already work in.

---

### Section 4 · End to end: the validation package

*Background:* paper.
*Layout:* heading block full width; then two columns: left, the step rail and text; right, V1 in a browser frame. Below, a full-width stat card. On mobile, the video goes under the heading.
*Step rail:* seven numbered pills connected by a thin teal line, in this order. Each pill lights teal in turn every 1.2s while in view (one pass, then all stay lit).

Copy:

> **Eyebrow:** END TO END
>
> **H2:** A new machine's validation package, written document by document.
>
> **Step rail:** 1 User requirements → 2 Risk assessment → 3 Test strategy → 4 IQ protocol → 5 OQ protocol → 6 PQ protocol → 7 Summary report
> *(small note under the rail, muted):* The traceability matrix is built from the protocols, not written by hand.
>
> **Body:** When a new machine arrives, the package assistant drafts its documents in the order engineers write them. Each one opens in your template, filled from the approved records of its sister machines and from the documents before it.
>
> Every line shows the record it came from. What the assistant cannot fill is marked for the engineer and never guessed. The engineer edits and submits; the next document opens once the one before is approved.
>
> **Bullets (teal ticks):**
> - Drafted in your own templates, with header, numbered sections and sign-off block
> - Each document downloads as Word; the whole package as one .zip
> - Checks before submission, such as another machine's name left in copied text
> - Open questions from recent changes on sister machines, listed for the engineer to decide

*Stat card (white, full width, three columns):*

> **Big number 1:** ≈ 17 h → ≈ 5.5 h
> **Caption:** Writing time for one new bioreactor's package, by hand and with the assistant
>
> **Big number 2:** 7
> **Caption:** Documents drafted in order, each from approved records
>
> **Big number 3:** 0
> **Caption:** Lines invented: what has no approved source is left for the engineer
>
> **Footnote (muted, 14px):** Estimate on the demo site. Counts come from the documents themselves; minutes per item come from one stated table of assumptions. Execution, meetings and signatures are unchanged.

*Under the stat card, show S1 in a browser frame at 80 % width, centred, with the caption:* "A drafted URS: every requirement shows the approved record it was copied from."

---

### Section 5 · The assistants

*Background:* white.
*Layout:* heading block; then seven cards in a two-column grid, the seventh spanning both columns (1 column on mobile). Each card: assistant name with a small teal "Live" pill, the place it appears (muted), the text, a teal-tinted result box with the demo figure, and the panel image (P2–P5) at the bottom of the card where one exists. For the review and impact cards, V5 and V6 replace the image on hover (desktop) or tap (mobile).
After the grid, a full-width strip with S6 and the planned-assistants text.

Copy:

> **Eyebrow:** THE ASSISTANTS
>
> **H2:** One assistant at each step that is manual today.
>
> **Intro:** Each assistant sits where the work already happens. It prepares a draft, a finding or a number; a named person decides what happens to it.

| Card | Where it appears | Text | Result box (demo site) | Visual |
|---|---|---|---|---|
| **Review assistant** | On the executed protocol, before QA review | Checks every step against your site's documentation rules and cites the SOP paragraph each finding breaks. A frozen, tested model estimates how likely QA is to send the protocol back. | 3 of 11 steps flagged on one OQ protocol · 58 % chance of return · review time 1 h 14 min → 33 min | P2, V5 |
| **Change impact assessor** | On the change request | Follows the traceability links from a change to every requirement, test step and document it touches, finds similar past changes and proposes what to retest. | 7 of 10 requirements touched, found through 40 links · 3 h 40 min → 1 h 20 min | P3, V6 |
| **Vendor report reader** | In the library, when FAT and SAT reports arrive | Reads the vendor's PDF reports, matches each test to a site requirement, applies your reuse rules and cites the page for every decision. | 48 requirements on 21 systems need not be tested again on site | P4 |
| **Test strategy assistant** | In the package, after the risk assessment | Proposes how thoroughly to test each requirement (scripted, vendor evidence, or a lighter exploratory check) and gives the reason, following computer software assurance. | Every requirement gets a proposed test depth and a reason for the validation lead to confirm | *(icon-platform)* |
| **Deviation assistant** | On the deviation | Finds similar closed deviations, shows how they were resolved and drafts the investigation with the requirements to recheck. | 5 similar closed cases found; the closest took 33 days to close | P5 |
| **Inspection copilot** | In the search bar | Answers an inspector's question with the complete list of matching records and their IDs, across the platform, the QMS and the procedures. | Complete lists, not a top-ten search result | *(icon-regulators)* |
| **Flow analyst** *(this 7th card spans the full width of the grid)* | For the validation lead | Rebuilds where validation time goes from the audit trail: time per phase, review loops and the wait for QA approval. This is how the gain is measured, without surveys. | Monthly flow report 14 h → 30 min · on the demo site, 27 % of elapsed time sits in sign-off after execution | S12 |

> **Small print under the grid (muted, 14px):** Results from the demo site. Times are estimates.

*Strip (paper background, rounded, image S6 on the right):*

> **Strip title:** Sixteen use cases, ten of them running.
>
> **Strip text:** The rest are designed and waiting: periodic review packs, execution evidence checks, eLogbook review and multi-site templates in English and German. Two ideas would count as critical under the draft EU GMP Annex 22, so they wait for its final text.
>
> **Strip link:** Ask for the full list in the walkthrough →  *(→ section 12)*

---

### Section 6 · How it works

*Background:* sand.
*Layout:* heading block; then V2 in a browser frame, full width, with the S7 caption under it; then four numbered steps in a row (2×2 on tablet, 1 column on mobile); then a highlighted line.

Copy:

> **Eyebrow:** HOW IT WORKS
>
> **H2:** Beside your validation platform, not inside it.
>
> **Intro:** Your validation platform and QMS stay exactly as they are and remain the system of record. The assistants run in your own tenancy, read through the systems' APIs with each user's permissions, and hand back drafts for a person to sign.

*Video caption (muted, 14px):* "The demo runs on a mock of a validation platform's API. It is not connected to any vendor's product."

| Step | Title | Text |
|---|---|---|
| 1 | Read | The assistant reads approved records through the platform's and the QMS's APIs, with the same sign-on and permissions as the person using it. |
| 2 | Decide with rules | Anything that scores, classifies or lists affected items is done by fixed rules, a frozen model or an exact walk of the traceability links. The same input always gives the same output. |
| 3 | Word with care | A language model is optional. It may only reword a draft that is already assembled and cited. If it drops a citation, the cited draft is used instead. *(Use purple for this step's number.)* |
| 4 | A person decides | Every result lands as a draft in a staging area, never in a record. A qualified person accepts, edits or rejects it, the reason is recorded, and the signature happens in your platform. |

> **Highlighted line (white card, teal left accent, Montserrat 600, 22px):** Your engineers do not open a second system. Results appear in the platform and QMS screens they already use. Only the validation lead gets a new page, for the overview, the effort taken out and the AI log.

---

### Section 7 · Built and running on a full demo site (proof)

*Background:* ink.
*Layout:* heading block; a row of five small site facts; then a band of four big numbers that count up; then the footnote; then two visuals side by side: V3 (left) and S8 (right), both in browser frames. A small badge sits above the visuals.

Copy:

> **Eyebrow:** WHAT IT TAKES OUT
>
> **H2:** Built and running on a full demo site.
>
> **Intro:** We built the assistants on Aurora Biologics, an invented biologics site with the records of a real one. Every machine, person and document on it is fictional. Ten assistants run on it today.

*Site facts (small, white numbers with muted captions):*

> **135** systems in seven plant areas · **920** validation documents · **3,319** test steps · **208** deviations · **5,976** audit-trail events

*Big numbers (teal numbers on ink, captions in white):*

> **3,912 h → 1,978 h**
> A year of the tasks the assistants touch, by hand and with the assistants
>
> **1,934 h**
> Saved in that year
>
> **≈ 1.2**
> People's working year, at 1,600 hours each
>
> **2×**
> Less effort on these tasks

> **Footnote (muted-on-dark, 14px):** Estimates on the demo site. Counts come from the site's records; minutes per item come from one stated table of assumptions, to be replaced by timings measured on your own audit trail in a pilot. Execution in the plant, meetings, training and signatures are unchanged, so the effect on a whole package is smaller.
>
> **Badge (outlined, 12px, uppercase):** Prototype · synthetic data · not GxP-validated

---

### Section 8 · Governance

*Background:* white.
*Layout:* heading block; four question cards in a row (2×2 on tablet, 1 column on mobile), each with the question in Montserrat 600 and the answer below; then a paragraph and the regulation line; S10 in a browser frame to the right of the paragraph on desktop.

Copy:

> **Eyebrow:** GOVERNANCE
>
> **H2:** The questions QA and inspectors ask, answered before they ask.

| Question | Answer |
|---|---|
| What may each assistant do? | Prepare drafts and findings. None of them approves, rejects or changes a record. |
| Who decides? | A named person, for every output. Each decision is recorded with the name, the time and the reason. |
| Is the trained model good enough? | It is tested on records it has never seen, against acceptance criteria set in advance. On the demo site it flagged 81 % of the protocols QA later sent back, against a target of 60 %. |
| Can it change without anyone noticing? | No. The model is frozen, and the system refuses to load a model file that differs from the tested one. Retraining means a new version under change control. |

> **Paragraph:** The governance pack comes with the first assistant: intended-use statement, AI inventory and risk tier, model card with acceptance criteria, independent test set, validation plan, and monitoring with retraining under change control.
>
> **Regulation line (muted, 15px):** Designed against EU GMP Annex 11 and the draft Annex 22 on artificial intelligence, 21 CFR Part 11, ISPE GAMP® guidance on AI, the FDA's computer software assurance guidance and the EU AI Act. Only non-critical and supporting uses are deployed; no generative AI sits on a critical decision.

---

### Section 9 · How we start

*Background:* paper.
*Layout:* heading block; four cards in a row connected by a thin line (1 column on mobile). The first card is highlighted: teal "START HERE" badge, teal border. The others carry a grey badge. Same pattern as the "Five services. One logic." cards on iam.callista.ch.

Copy:

> **Eyebrow:** HOW WE START
>
> **H2:** Start with one assistant, measured on your own records.

| Badge | Title | Text |
|---|---|---|
| START HERE | Half-day workshop | We look at where your validation time goes, using your platform's audit trail where possible, and choose the first assistant with the biggest effect. |
| PILOT | One assistant, one area | Built on your systems' APIs in your tenancy, on a non-critical use. Effort is measured before and after on your own audit trail. |
| VALIDATE | Validated for its intended use | Intended use, test set, acceptance criteria, model card and report, written with your QA. |
| SCALE | Further assistants on the same base | Each new assistant reuses the same access, retrieval, staging and audit log, so it costs less than the first. |

> **Button under the cards (primary):** Request the workshop →  *(→ section 12)*

---

### Section 10 · Why Callista

*Background:* ink.
*Layout:* heading and intro on the left third; six points in a 2×3 grid on the right two thirds (1 column on mobile). Each point has a small coloured dot (rotate pink, teal, purple), a bold title and one or two sentences. Same pattern as "Why Callista" on iam.callista.ch.

Copy:

> **Eyebrow:** WHY CALLISTA
>
> **H2:** Validation engineers and AI engineers in one team.
>
> **Intro:** Most AI firms have not written a protocol, and most validation firms have not shipped a model. We bring both, for the requirements of a GMP site.

| Title | Text |
|---|---|
| We write these documents | Callista Life Sciences delivers project management, CQV and engineering for pharma sites. The assistants follow how packages are actually written and reviewed. |
| Engineering for regulated industries | The Callista Group has built data and software systems for regulated Swiss industries for more than 16 years. |
| Rules first, language model second | Scores, lists and classifications come from rules and frozen, tested models. A language model only rewords what is already cited. |
| Beside the systems you chose | We work beside your validation platform and QMS, and use their own AI where it fits. We build what crosses systems. |
| Governance from day one | Intended use, model card, test set and monitoring come with the first assistant, not after it. |
| Your data stays with you | The assistants run in your tenancy, in an EU cloud or on premises, and your team learns to run and extend them. |

---

### Section 11 · Questions

*Background:* white.
*Layout:* accordion, one question open at a time, first one open. Max width 840px, centred. Mark up as FAQPage structured data.

Copy:

> **Eyebrow:** QUESTIONS
>
> **H2:** What validation leads ask us first.

**Do our engineers need to learn a new tool?**
No. Results appear in the validation platform and QMS screens they already use: findings on the protocol, the impact list on the change request, similar cases on the deviation. Only the validation lead gets a new page.

**Does the AI write into our validated records?**
No. Every output is stored as a draft in a separate staging area, tagged with the assistant, the model and its version. A qualified person accepts, edits or rejects it. The record is changed and signed in your validation platform, as today.

**Which validation platforms and QMS does it work with?**
Any that gives access to its records through an API. Our demo runs on a mock of a digital validation platform's API and a QMS API; it is not connected to any vendor's product. In a pilot we connect to a test environment of your own systems.

**Does the platform's own AI not do this already?**
Validation platforms are adding AI inside their products, and we use it where it fits. We build what a single platform cannot: work across the QMS, MES, LIMS and the platform together, your site's own rules, the validation of the AI itself, and the measurement of the benefit.

**Is it validated?**
The demo is a prototype on synthetic data and is not GxP-validated. In a pilot, each assistant is validated for its intended use, with its own test set, acceptance criteria, model card and report, written with your QA.

**Where does our data go?**
The assistants run in your tenancy, in an EU cloud or on premises. The language model is optional and can run in the same tenancy; every assistant works without one.

**How does this fit the draft Annex 22 and the EU AI Act?**
Only non-critical and supporting uses are deployed, and anything that scores or classifies uses rules or frozen, tested models. Generative AI only rewords drafts that are already cited and never decides. The two ideas that would be critical wait for the final Annex 22 text. Flow analytics report by role and area, never by individual.

**Where do the effort numbers come from?**
From each result's own counts (steps, requirements, documents), multiplied by minutes per item from one stated table of assumptions. They are estimates. In a pilot, flow analytics replace them with timings measured on your own audit trail.

**What do we need to start?**
Half a day of your validation lead's time for the workshop. For a pilot: read access to a test environment of your validation platform and QMS, and a QA contact for the intended-use statement.

---

### Section 12 · Closing call to action and form

*Background:* ink, with A3 at 12 % opacity on the right half as texture (hide on mobile).
*Layout:* text left, form right (stacked on mobile). Form on a white card.

Copy:

> **Eyebrow:** NEXT STEP
>
> **H2:** See it on your own validation work.
>
> **Body:** In 45 minutes we walk you through the demo site and the assistants that fit your situation. No standard pitch. If the honest answer is "not yet", we will say so.
>
> **Contact lines under the body (white):** +41 43 540 56 85 · info@callista.ch

*Form fields:*

| Label | Type | Required | Placeholder / options |
|---|---|---|---|
| Name | text | yes | First and last name |
| Company | text | yes | Company or site |
| Role | select | no | Validation / CQV lead · QA · Engineering · Digital or IT quality · Site or operations leadership · Other |
| Work email | email | yes | name@company.com |
| What would you like to see? | checkboxes | no | Validation packages drafted end to end · Protocol review before QA · Change and deviation impact · Vendor reports and test strategy (CSA) · Inspection readiness · Measuring validation flow · AI governance and Annex 22 |
| Anything we should know? | textarea | no | Your platform, the equipment coming, a deadline… |
| Consent | checkbox | yes | I agree that Callista may contact me about this request. *(link "privacy notice" to the Callista privacy page)* |

> **Submit button (primary, full width):** Book the walkthrough →
>
> **Thank-you message:** Thank you. A Callista validation specialist will reply within one business day.

---

### Section 13 · Footer

*Background:* ink. Same structure as the iam.callista.ch footer.

Copy:
- **Column 1:** the Callista logo for dark backgrounds (section 2.6), then: "AI assistants for validation, from the Callista Group. Swiss advisory and engineering for regulated industries."
- **Column 2 · On this page:** How it works · Assistants · Governance · How we start · FAQ
- **Column 3 · Contact:** General-Guisan-Strasse 8, 6300 Zug · +41 43 540 56 85 · info@callista.ch
- **Column 4 · Callista:** "More about the Callista Group's data engineering and AI portfolio." Link: callista.ch ↗ · Link: Identity & Access Management ↗ (iam.callista.ch)
- **Bottom row:** © 2026 Callista Holding AG · Impressum · Datenschutz *(same targets as on iam.callista.ch)*

---

## 5. Mobile checks before you publish

- Hero H1 fits in four lines at 360px width; the panels in the layered hero are hidden on mobile and A2 is shown instead.
- No horizontal scroll at 360px.
- Videos show their poster on mobile data saver and when reduced motion is on.
- Every image has the alt text from section 2; icons have empty alt text.
- All anchor links scroll to the right section, with the sticky header not covering the heading.
- Lighthouse performance ≥ 85 on mobile: lazy-load everything below the hero; preload only A1/A3 and the two hero panels.
