# Format Recipes

These are build instructions for the Project Builder. Every format is built from the team's Content Spec, using only the team's text and the figures and results they supply.

## Poster first, then extensions

**Every team builds the poster (A).** It's the base artifact. At the defense, each team presents at a booth with one monitor and one grader, and the course staff load the team's Brightspace submission onto the booth's laptop. The poster is a 16:9 landscape PDF shown full screen on that monitor. Nothing is printed. If an extension fails to open, the team presents from the poster with no penalty.

**Extensions (optional, once the poster is READY):**

| Extension | Best for | Build effort | Submit as |
|---|---|---|---|
| **B. Slide deck** | A step-by-step walkthrough | Low | PDF or .pptx |
| **C. Interactive explainer** | One tabbed or step-through page a viewer can explore | Medium | One self-contained .html file |
| **D. Interactive app** | Letting a viewer change a filter, group, or view and see the result | High | One self-contained .html file (not Shiny: the booth laptops don't run R) |

Extensions reuse the poster's spec and figures. They never add content that isn't in the spec. If the team sketched an extension at EDB 5 (slide headlines or a control sheet), start from that.

When helping a team decide on an extension, ask:
1. What should a viewer look at or try first?
2. How will you use it during your 10-minute defense (a 2-minute walkthrough, then the grader's questions)?
3. How much build time do you have left before the 12/05 deadline?

If the team picks D, check that the interaction helps someone understand the argument. An app with no clear reason for being interactive is harder to defend than a good poster.

## Example poster layouts

Offer these when a team has no EDB 5 sketch or wants a different layout. They are layouts, not content: describe them with the fictional sample project only.

1. **Three columns.** Title band with the claim. Left column: Question, Data, What we did. Middle (widest): the key figure with its takeaway, then findings. Right: What else could explain it, What the evidence warrants. Reads in argument order.
2. **One big figure.** Takeaway headline above a figure that fills about two-thirds of the poster. The six steps run as a strip of small panels along the bottom. Best when one picture carries the argument.
3. **Storyboard path.** Six numbered panels in a 3×2 grid with arrows (1→2→3, then 4←5←6 on the second row), the figure inside panel 4. Best for a step-by-step walkthrough.
4. **Myth vs. evidence.** Top row: "What people assume" next to "What we checked" (data and method). Middle: the figure, with alternative explanations beside it. Bottom, full width: what the evidence shows and what it does not. Best when the project tests a common belief.

---

## Rules for every format

- **Content:** Only text from the spec and figures/tables listed in the figure inventory. Missing content goes in as a visible placeholder, e.g. `[SECTION 5: YOUR TEXT HERE]` or `[FIGURE 2: INSERT YOUR R PLOT]`. Never fill a gap.
- **Order:** Follow the argument chain: Question → Data → What we did → What we found → What else could explain it → What the evidence warrants.
- **Overview first:** The first view (the poster's top band, the first slide, the landing view of the explainer/app) must show the title, the one-sentence claim, and the key figure. It's what is on the monitor when the defense starts, and where the grader returns between questions.
- **Every figure gets the team's takeaway sentence** as its caption or headline.
- **Calibrated language:** Never make a claim sound more or less certain than the spec does.
- **Accessibility:** High contrast; don't rely on color alone (also use labels or shapes); palettes that are safe for color-blind readers.

### Screen rules (all formats)
- 16:9 landscape. The poster is one 13.33×7.5 in page (the standard widescreen slide size); slides and HTML are designed at 1920×1080.
- Readable from about 2 meters away on a monitor. Poster: title at least 36pt, section headers at least 22pt, body at least 14pt, and about 300-450 words in total. Slides: body at least 24pt. HTML: body at least 24px, headings at least 40px.
- **Works offline from a single file** on a laptop that isn't the team's: no logins, no internet, no R. Inline all CSS and JS. Don't load charting libraries from a CDN; use plain SVG or embedded images.
- Controllable with mouse and keyboard only. No hover-only information (the grader won't be hovering).
- A visible way back to the overview from any view (a "Home" button or the first slide).
- Figures at 300 dpi or vector. Ask the team to export R plots with `ggsave(..., width = , height = , dpi = 300)` at about the size they will appear (for a poster figure, roughly `width = 6, height = 3.5`).
- Ask the team to open the exact file they will submit on a different computer, with Wi-Fi off, before the deadline.

---

## A. Poster (16:9 PDF)

**Layout:** 3 columns, since 4 are usually too narrow on a monitor. Title band across the top with title, team, and one-sentence claim. Sections follow the argument chain down each column. Section 4 figures get the most space. Section 6 is visually prominent (shaded box or bottom-right callout).

**How to build (offer these options):**
1. **PPTX (default):** Use python-pptx (with the code or data-analysis tool, if available) to make a single 16:9 slide (13.33×7.5 in), with text boxes per section and the team's uploaded figures placed in. Deliver the .pptx. The team exports it to PDF from PowerPoint or Google Slides and submits the PDF.
2. **R / Quarto:** Teams who want to stay in R get a one-page Quarto or R Markdown document set to a 13.33×7.5 in landscape page, with their spec text dropped in and `[FIGURE]` chunks pointing at their plot files. They render it to PDF and submit that.

---

## B. Slide deck

**Structure (8-10 slides):** 1 Title + claim + key figure · 2 Question · 3 Data & measurement · 4 What we did · 5-6 Findings (one figure per slide, takeaway as slide headline) · 7 What else could explain it · 8 What the evidence warrants · (optional) 9 Appendix slides for anticipated defense questions.

**Rules:** One idea per slide. Slide headline = the team's takeaway sentence, not a topic label. Speaker notes may contain only text the team wrote. Leave notes empty if they haven't written any.

**How to build:**
1. **PPTX (default):** python-pptx, 16:9. Deliver the .pptx.
2. **Quarto revealjs:** Provide a `.qmd` file the team renders in RStudio (`format: revealjs`, `embed-resources: true` so it works offline as one HTML file).

---

## C. Interactive explainer

A single self-contained HTML page the team opens in a browser.

**Structure options (ask which they prefer):**
- **Tabs:** one tab per section, overview tab first.
- **Step-through:** "Next" button reveals the argument one step at a time (works well for a walkthrough).
- **Scroll story:** sections stacked vertically with a sticky progress bar. Make sure each section fills one screen.

**Allowed interactivity:** switching tabs; revealing steps; toggling between figures the team supplied (e.g., "all data" vs. "subgroup"); expanding a box with more detail on data or methods; showing the team's own anticipated-question answers.

**How to build:** HTML + inline CSS + vanilla JS. Embed uploaded figures as base64 images so the file is self-contained. Preview it in canvas if available, then deliver the final file as a download (or as complete file contents in a code block if downloads aren't available).

---

## D. Interactive app

A tool that lets a viewer change something (a filter, grouping, variable, or threshold) and see what happens.

**Before building, the team must write a "control sheet" in their own words.** For every control:

| Control | What question it lets a viewer ask | What the team will say about it |
|---|---|---|
| | | |

If they can't fill in a row, recommend dropping that control.

**Data rule:** The app may use data the team uploads, but only to show the views the team specifies. No new models, statistics, or comparisons the team didn't produce themselves in R. After building, ask the team to confirm every view matches their R output.

**How to build (offer these options):**
1. **Self-contained HTML/JS (the only option for the defense):** The data the team specifies is embedded as JSON. Charts are drawn with plain SVG or canvas. Include an overview view with the title, claim, and key figure. Preview it in canvas if available, then deliver as a download (or as complete file contents in a code block).
Don't build a Shiny app for the defense: the booth laptops don't run R. If a team insists on Shiny for their own use, remind them that only the HTML version (or their poster) will be shown at the defense.

