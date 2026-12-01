# Fix prompt: Callista Validation AI landing page (1 Dec 2026)

*How to use: paste everything below the line into Claude in GoHighLevel, in the project that holds the Callista Validation AI landing page. Part 1 changes what the page says. Part 2 fixes build problems found when the live page was checked on 1 Dec 2026.*

---

You built the Callista Validation AI landing page in this account from a brief. Make the changes below to that page. Change nothing else: the layout, design, assets and all other copy stay as they are. Text in quotation blocks is final copy; use it word for word. Notes in italics are instructions for you and must not appear on the page.

## What the page should say, and why it changes

In six places the page says that engineers need nothing new and that the assistants sit inside the existing systems. That is not accurate, and it frames the product wrongly. Describe it as it is:

- **An AI layer for validation work.** Callista Validation AI is a layer with its own screens, connected to the systems a site already has.
- **It does the work.** It is more than a chat assistant. Each assistant carries out one set step of the validation process, such as drafting a URS, checking a protocol before QA or tracing what a change affects, and hands the result to a person.
- **Results go both ways.** Each result starts from the record it belongs to. The engineer reviews and edits it on the assistant's page, signed in with the site's single sign-on. The accepted version goes back into the site's system to be signed there. Where a system's API allows it, the result is also shown on the record itself.
- **Many systems, no single vendor.** It works with the validation platform, QMS, MES, LIMS and document management a site already has. Name no vendor in page text, alt text, aria labels or metadata, and do not frame the product around one vendor's product. *A vendor name may appear inside a screenshot as one system among several. A visual whose headline or text is about one vendor is not allowed.*
- **Calm tone.** Plain statements. No "not X, but Y" lines, no slogans, and no reassurance repeated from section to section.

The rules of the original brief still apply: no client or company names; every demo number keeps its label; no claim that the product is validated, certified or compliant; the AI never approves, decides or signs; no link to any demo or preview.

---

## Part 1 · Copy and content

### Metadata

- **Meta description**, replace with:
  > An AI layer for GMP validation teams: assistants that draft validation packages, check protocols before QA, trace change impact and read vendor reports, using the systems you already have.
- **FAQPage structured data:** it holds one question now. Rebuild it with all nine questions of the FAQ section, each answer exactly as it reads on the page after these changes.

### Hero

**Sub-heading.** Current: "AI assistants for GMP validation teams. They draft, check and trace inside the validation platform and QMS you already use. Your engineers edit, and your people sign." Replace with:

> An AI layer for GMP validation teams. Its assistants take on set steps of the work: drafting documents, checking protocols before QA review and tracing what a change affects. They work from the approved records in your validation platform, QMS and other site systems. Your engineers edit, and your people sign.

**Chips.** Keep "Every line cites its source". Replace the other three:

| Current | New |
|---|---|
| Works beside your validation platform and QMS | Connects through your systems' APIs |
| Nothing is written into your records | Nothing enters your records without a person's approval |
| Runs in your own tenancy | Runs in your own tenancy, with your single sign-on |

### Section 3 · Where the time goes

**Closing line** under the five cards. Current: "None of this needs a new system for your engineers. It needs assistants inside the systems they already work in." Replace with:

> These are the steps the assistants take on, so engineers spend their time checking results and making decisions.

### Section 4 · End to end

- **Under the S1 caption** ("A drafted URS: every requirement shows the approved record it was copied from."), add a second line, muted, 14px:
  > Screens from Callista's simulated biologics plant. All names, machines and records on them are invented.
- **Footnote:** change "Estimate on the demo site." to "Estimate on the simulated plant." The rest of the footnote stays.

### Section 5 · The assistants

- **Intro.** Current: "Each assistant sits where the work already happens. It prepares a draft, a finding or a number; a named person decides what happens to it." Replace with:
  > Each assistant takes on one step of the validation process and starts from the record that step belongs to: the protocol, the change request, the deviation or the vendor report. It prepares a draft, a finding or a number; a named person decides what happens to it.
- **Flow analyst result box:** change "on the demo site, 27 %" to "on the simulated plant, 27 %".
- **Small print under the grid:** change to "Results from the simulated plant. Times are estimates."

### Section 6 · How it works

**H2.** Current: "Beside your validation platform, not inside it." Replace with:

> An AI layer on top of the systems you already use.

**Intro.** Replace with:

> Your validation platform, QMS and other site systems stay as they are and remain the system of record. The AI layer has its own screens and connects to these systems through their APIs, with your single sign-on and each person's own permissions. The assistants do the work rather than answer questions in a chat: each one carries out a set step of the process and hands the result to a person to review.

**Visual.** Remove the video V2 (`loop-architecture.mp4`, `.webm` and its poster). Its headline and text are about one vendor's product. Do not use S7 (`overview-architecture.webp`) instead; it is the same screen. Build this diagram in the page itself (HTML and CSS or inline SVG, no image file), in a white card with the soft shadow. Use three columns with arrows between them on desktop; on mobile, stack them with the arrows pointing down.

| Column | Title | Caption (muted) | Items |
|---|---|---|---|
| 1 | Your systems | stay the system of record | Validation platform · QMS · MES · LIMS · Document management |
| 2 | AI layer | in your own tenancy | Single sign-on and each person's permissions · Search across approved records · Rules and tested models score, list and classify · Optional language model rewords cited drafts · A log of every output and decision |
| 3 | People | decide and sign | Review and edit on the assistant's page · Accept, edit or reject, with the reason recorded · Sign in your own system |

- **Arrow labels:** from 1 to 2, "reads approved records". From 2 to 3, "drafts and findings, each with its sources". A return arrow from 3 back to 1 along the bottom: "the accepted version goes back to be signed".
- **Colours:** column 1 with a teal outline. Column 2 in teal tint (`#E6F5F1`, border `#BFE6DC`), with the "Optional language model" item in purple `#9141BE`. Column 3 with a pink outline.
- **Icons**, 56px, `alt=""`:
  - column 1: https://files.leadconnectorhq.com/file/6b0ecd60927691569cf434d2/icon-platform.png
  - column 2: https://files.leadconnectorhq.com/file/6b0ecd5e927691569cf43472/icon-assistant.png
  - column 3: https://files.leadconnectorhq.com/file/6b0ecd615fc450f56facaa18/icon-signature.png
- **Motion:** when the diagram enters the view, the columns fade in from left to right, 150 ms apart, then the arrows draw in order, once. With reduced motion, show it complete with no animation.

**Caption under the diagram** (muted, 14px). It replaces the old video caption:

> In the demo, these systems are mock versions built by Callista. The demo is not connected to any vendor's product.

**Four steps.** Steps 2 and 3 stay. Replace the text of step 1, "Read":

> The AI layer reads approved records through your systems' APIs, with your single sign-on and the permissions of the person using it.

Replace the text of step 4, "A person decides":

> Every result arrives as a draft on the assistant's page, never directly in a record. A qualified person reviews it there and accepts, edits or rejects it, and the reason is recorded. The accepted version goes back into your system to be signed.

**Highlighted line** (white card, teal left accent). Current: "Your engineers do not open a second system. Results appear in the platform and QMS screens they already use. Only the validation lead gets a new page, for the overview, the effort taken out and the AI log." Replace with:

> Engineers open each result from the record it belongs to and review it on the assistant's page, with the same login. Where your system allows it, the result also appears on the record itself. The validation lead gets one overview of the effort saved and of every AI output and decision.

### Section 7 · Proof

- **H2.** Current: "Built and running on a full demo site." Replace with:
  > Built and running on a simulated biologics plant.
- **Intro.** Current: "We built the assistants on Aurora Biologics, an invented biologics site with the records of a real one. Every machine, person and document on it is fictional. Ten assistants run on it today." Replace with:
  > We built the assistants on a complete, invented biologics plant with the kinds of records a real site keeps. No real company's data is used. Ten assistants run on it today.
- **Footnote:** change "Estimates on the demo site." to "Estimates on the simulated plant." The rest stays.
- **V3 video aria label:** "The simulated plant builds up layer by layer: plant, validation documents, systems of record, use cases".
- Keep V3 and S8 as they are.

### Section 8 · Governance

In the answer to "Is the trained model good enough?", change "On the demo site it flagged 81 %" to "On the simulated plant it flagged 81 %".

### Section 10 · Why Callista

Replace the fourth point. Current title "Beside the systems you chose", text "We work beside your validation platform and QMS, and use their own AI where it fits. We build what crosses systems." New:

> **Across your systems**
> Your validation platform, QMS, MES and LIMS each hold part of the record. We use their own AI where it fits and build the steps that need several of them together.

### Section 11 · Questions

**"Do our engineers need to learn a new tool?"** Replace the answer with:

> A small one. Each assistant opens from the record it belongs to, with your single sign-on, and shows its draft or finding, the source of every line and three choices: accept, edit or reject. Where your system's API allows it, the result also appears on the record itself. The record is still signed in your validation platform or QMS, as today.

**"Which validation platforms and QMS does it work with?"** Change the question to "Which systems does it work with?" and the answer to:

> Any validation platform, QMS, MES, LIMS or document management system that gives access to its records through an API. Our demo runs on mock versions of a validation platform and a QMS built by Callista; it is not connected to any vendor's product. In a pilot we connect to a test environment of your own systems.

The other seven questions stay as they are.

### Section 12 · Next step

**Body:** change "we walk you through the demo site" to "we walk you through the simulated plant". The rest stays.

### Checks for Part 1

- The words "demo site" and "Aurora Biologics" no longer appear in page text, alt text or aria labels.
- No vendor name appears in page text, alt text, aria labels or metadata.
- Nowhere does the page say that the assistants sit inside the existing systems, or that engineers open nothing new.

---

## Part 2 · Build fixes

These were found when the live page was checked on 1 Dec 2026 at 1440, 768, 390 and 360 px wide.

1. **Phone layout.** Below 768 px:
   - every multi-column block becomes one column: the hero, How we start, Why Callista and the form section;
   - there is no horizontal scroll at 360 px (the page is 708 px wide now);
   - the menu button shows at the right of the header (it is off-screen now);
   - the two hero panels are hidden and A2 shows instead: https://files.leadconnectorhq.com/file/6b0ecd84d58dea3435daf96e/hero-composite-1200.jpg

   If the columns are set with inline styles, move them into CSS classes with breakpoints.
2. **Colours.** Use the brief's exact values. The page uses blue-green tints now, so the plant render shows as a box against the hero.

   | Use | Now | Should be |
   |---|---|---|
   | Hero and How it works (sand) | `#CFEBE9` | `#E8E5DE` |
   | Light sections (paper) | `#DDF9FE` | `#F5F4F0` |
   | White sections and cards | `#E9FFFF` | `#FFFFFF` |
   | Assistant result boxes | cyan | `#E6F5F1`, border `#BFE6DC` |
   | Ink | `#111516` | `#141414` |
3. **Form.** Show the thank-you message only when the submission succeeded. Now a failed request is ignored and the thank-you shows anyway. If the request fails or returns an error status, keep what the visitor typed and show: "This did not go through. Please try again, or write to info@callista.ch." Send the part of the name after the first space as the last name; now the whole name lands in the first name.
4. **Impressum link:** `https://www.callista.ch/impress`. The current `/imprint` does not exist.
5. **Company name:** the Organization structured data and the footer copyright read "Callista Holding AG". Both say "Callista" now.
6. **Header link "How it works":** on the first click it stops in the Assistants section, because images above it load during the scroll and push the page down. Give every image and video a fixed aspect ratio so nothing shifts while it loads.
7. **Reduced motion:** when the visitor has reduced motion set, no video plays and each shows its poster. All five play now.
8. **Hero on desktop.** At 1440×900 the headline wraps to six lines and the second button sits below the fold. Make the headline and both buttons visible without scrolling at that size. Show the two floating panels at least 420 px wide; at 279 px their text cannot be read.
9. **Review and impact cards:** about 250 px of empty space sits under the panel image, where the hover video waits. Place the video over the image, not below it.
10. **Big numbers:** keep "≈ 17 h" and "≈ 5.5 h" each on one line with non-breaking spaces; the ≈ breaks away from its number now.

---

## When you are done

List what you changed. Check the page at 1440 px and at 360 px wide. Then one person should send a test entry through the form and confirm it arrives under Contacts in the Callista CH account.
