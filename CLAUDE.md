# Website Audits workspace

This folder is a shared workspace for Rohan and Claude, not a code project. Rohan pastes a website link; Claude audits it and saves the audit here. Do not add scripts, packages or build tooling unless Rohan asks for them. (2026-12-03: "this folder is the workspace for 2 of us and not a coding project")

The sites are mostly service businesses and landing pages (example: https://2-form.com/WHAT-WE-DO/Process/1), not ecommerce, SaaS or dashboards.

Run audits with the project skill `/website-audit <url>` (`.claude/skills/website-audit/SKILL.md`). The report starts from `templates/report-template.html`, styled in the client's own colours and font with their logo and ours (revcadence, mark in `brand/`). Format, rules and tool lessons are also kept in the vault note `Report Format.md`, so nothing lives only here.

## The method lives in the vault

- Scorecard to fill in: `C:/Users/rohan/OneDrive/Desktop/Work/Obsidian/obsidian-vault/Agent Prompts/Website Audit Prompt/Landing Page Scorecard.md`
- Rules that always apply (read-only inspection, evidence labels, no invented numbers): `03 Safety and Evidence.md` in the same folder.
- Full deep method with the 14 pillars and 8 report files: `01 Master Prompt.md`. Use it when Rohan asks for a "deep audit" or a client pitch pack; otherwise the lighter flow below.

## When Rohan sends a link

1. Open the site in the built-in browser pane (`mcp__Claude_Browser__*`; `resize_window` for sizes, `computer` screenshot, `read_page` for structure). The Chrome DevTools tools often fail here because another session holds their browser profile, so use them only when they connect. Find the pages from the menu, footer and sitemap. Check every real page, not a sample (2026-12-03: "why not all 60"): status code, title, headings, copy and next step for each, with Firecrawl and curl. Screenshot every distinct page type on desktop and mobile; pages that share one template (project pages, for example) need a few screenshots, not one each. Only above about 150 pages, agree a sample with Rohan first.
2. Look at each page the way a visitor does, desktop 1440x900 and mobile 390x844: screenshot the first screen, then each screen down the page, and read every screenshot before judging anything. Check 360 and 320 width for sideways scrolling.
3. Click only safe things (menus, accordions, tabs, galleries). Never submit a form, start a chat, book or call.
4. Run https://pagespeed.web.dev/ (mobile) on home plus up to two key pages in the browser pane: it is Lighthouse on a throttled mobile connection plus real-visitor data when Google has it. Save the scores and a screenshot of each result to `lighthouse/`. Then Tab through the home page's first screen, Tab through the home page's first screen, and note console errors and broken requests.
5. Fill in every scorecard row with a rating and the screenshot or measurement behind it. Unknown is allowed and honest; never guess.
6. Write the audit, then show Rohan the top fixes in a few lines with the link to the files.

## What each audit leaves behind

```
audits/<host>/<YYYY-MM-DD>/
  report.html       the deliverable, also published as a private Artifact (Rohan asked for HTML, 2026-12-03)
  screenshots/      NN-<page>-<device>.jpg, cited from the report
  sitemap-urls.txt  and any other raw evidence
```

The first one, `audits/2-form.com/2026-12-03/report.html`, is the reference layout. It has three tabs, and Overview opens first because Rohan reads the quick view, not the long audit (2026-12-03: "i only would not read this long audit, i mean keep it but there should be a summary quick overview"):

- Overview: key numbers, the biggest problems, one big donut per checklist section (blue done arc on grey, like the Atomic Digital Studio sheet), then "Where we can help": three improvement opportunities, each with Today (the fault, with a screenshot), What we'd do, and What changes for them, and a suggested first step. The audit is a pitch for our work, not a to-do list for the client (2026-12-03: "it is for to pitch the client on what we can do to improve you website, where is the fault we do not need a TODO list"). Write recommendations as what we would do, never "ask your platform to".
- Checklist: the sheet layout, one blue header band per section, each row with Evaluation, Impact bar, Effort bar and Priority bar, and a short evidence note under the item.
- Full audit: everything below.

Full audit section order (from the format research, 2026-12-03): title block, summary with the top 3 to 5 fixes, what works, scope and method, findings by severity, checklist tally per section, what to do next (Fix now / Design then test / Investigate / Measure), limits, appendix with screenshots, speed table, peer comparison and sources.

Each finding: headline phrased as the fix, severity (High / Medium / Low), reach, effort (S / M / L), action type, confidence, where, what we saw, why it matters with a cited source, evidence, recommendation, done when. Severity from one evaluator is a draft; Rohan gives the second rating on High findings.

Client-facing links live at `https://audit.revcadence.co/<name>/`, served by Vercel from the `publish/` folder, its own private repo `rohansitoulaa/revcadence-audits`: one plain-named folder per client, and a push to `main` deploys. Push only after Rohan says that report is ready to share (2026-12-03: plain names, noindex). See `publish/README.md`. For now Rohan can also publish by dragging a client folder into the repo on github.com (Add file, Upload files). A login-and-upload page is planned inside app.revcadence.co later, so don't build one here (2026-12-03).

Add a line to `audits/INDEX.md` for every audit: date, site, top fixes, links. A `scorecard.xlsx` in the Ugaoo-sheet style is optional, only when Rohan asks for it.

Tool notes: Firecrawl is good for page discovery, text, metadata and status codes, but its screenshots can miss content on sites that fade in or lock the page height, so take screenshots in the browser pane. The keyless PageSpeed API has zero quota; use pagespeed.web.dev in the browser pane. Check status codes with curl, since a page that looks fine can still return 404.

## Every report works on a phone

Clients open audit links on their phones, so every report must read well at 390 px and 320 px wide before Rohan gets the link (2026-12-04: "make it mobile friendly from next time"). Keep the template's `<!DOCTYPE html>` and viewport meta tag, check all three tabs in the browser pane at both widths (nothing sticks out sideways, one column, Checklist rows as cards), and check the hosted copy on audit.revcadence.co the same way after it goes live. Details in the skill, step 11.

## Writing rules for anything the client will read

- No em dashes, no italics, no eyebrow labels in the copy we suggest (Rohan's standing preferences).
- Show the scene instead of naming the quality: "the phone number sits in the footer only" rather than "trust is low".
- No outside statistics unless the original source was opened and is cited. No promised conversion lifts.
- The per-section donut is "checklist items met", never "website score".
