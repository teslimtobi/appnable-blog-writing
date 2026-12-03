# Appnable Blog Writing plugin for Claude (v2.2.0)

An SEO blog agent for Appnable (appnable.com) and KoKoodi (kokoodi.com), built on Marketing's **Appnable Blog Writing Guidelines**.

- **seo-keyword-research** skill: UK keyword research with free SEO tools, using the five Appnable keyword groups; one primary + 2-4 supporting keywords per topic; checks the tracker so no primary keyword is reused; Word report for approval.
- **seo-article-writer** skill: 1,000-1,500-word blogs in UK English with the primary keyword in the title, URL and first 100 words (max 4-5 uses), inline source links (no reference list), one Solution page link, two FAQs ending with the FAQ page link, "Read also" links to Appnable blogs, one call to action, and the pre-publish checklist attached. Includes a checker script.
- **seo-blog-checklist** skill: reviews any blog draft (Word or pasted) against the pre-publish checklist and Appnable rules, item by item, with fixes.
- **/seo-article** command: research, approval, then writing.
- **/seo-checklist** command: run the checklist on a draft.

Keep `skills/seo-article-writer/references/appnable-links.md` up to date (FAQ page, Solution pages, published blogs).

## Changes in 2.2.0
Aligned with the November 2026 Appnable Blog Writing Guidelines, including section 7 (Mr Tosin's writing standards).
- Guidelines reference rebuilt from the new Word document (replaces the old PDF).
- No "DIY" framing: posts compare Appnable with vendor products, Copilot out of the box or a large consultancy.
- AI tells removed: no colons in titles, no em dashes, no runs of very short sentences, no "it's not X, it's Y", no stock phrases.
- Decision-maker framing (accountability, cost, time to value, risk) within the first two paragraphs.
- Vary every post (opening, case studies, headings, CTA); no proof point used twice; CTA is a lead magnet download or Book a call.
- Check before review: case studies checked against appnable.com, SME check before marketing review, alt text on every illustration.
- Keyword Planner checks for primary and supporting keywords (UK, English); the range is recorded in the header and the tracker.
- Checklist expanded to 28 items; checker updated with the new automated checks.

## Changes in 2.1.0
Requested by Mr Tosin following his review of the first two blogs.
- Google Keyword Planner is now the only source for UK search volume; other tools are for ideas, difficulty and FAQ questions. No topic goes to writing without a Keyword Planner range.
- New minimum: at least 50 UK searches a month for the primary keyword (10–100 counts as below), with rules for variants, merging or dropping, and an exception for niche, high-intent service topics.
- Keyword research reads the Appnable Blog Content Tracker for used primary keywords and planned topics.
- CTA options: a lead magnet download or Book a call, matching the post's goal in the content tracker.
- ERP supporting keyword: Odoo implementation UK (replaces Dynamics 365 implementation).
- KoKoodi described as the Appnable Group's product company (software products, business systems and AI-powered solutions).
- Guidelines and checklist updated to match: checklist item 2 fails if no Keyword Planner range is recorded.

## Changes in 2.0.0
- Plugin renamed from appnable-seo to Appnable Blog Writing (appnable-blog-writing). Skills and commands are unchanged. Remove the old appnable-seo plugin after installing this one.

## Changes in 1.4.2
- Appnable brand colours (green #A0C63F, grey #818181) added to the company file and used in images, the workflow diagram and Word headings. No navy.

## Changes in 1.4.0
- Reviewer feedback from the Microsoft 365 Automation blog added as rules (`references/review-lessons.md`): show why Appnable rather than DIY, don't repeat vendor documentation, a "where DIY stalls" section, the reviewer's model CTA tied to a business outcome, and a workflow illustration.
- New `scripts/workflow_diagram.py` draws the Trigger -> Automation action -> Approval / validation -> Business outcome illustration (not AI-generated, under 200 KB).
- Checklist skill: three new items (commercial value, outcome-led CTA, story-telling visual). Checker: image and DIY-section checks.

## Changes in 1.3.0
- New seo-blog-checklist skill and /seo-checklist command, so any draft can be checked, whoever wrote it. The writer skill now uses it as its final check.

## Changes in 1.2.0
- Appnable company knowledge from appnable.com: solutions, voice, group (Wingato, KoKoodi, StGatherly), products vs client apps (Pendroply), case studies.
- `references/company-docs/` folder for Appnable documents (read before every task).
- Mid-blog selling section in every blog, grounded in a real case study or service.
- Humanizing rules built in: banned words, rule-of-three, em dashes, sentence rhythm, anti-generic rules; "humanize this" returns only the text.
- No AI images: approved free libraries only, with the cover image source credited.
- Statistics written as "According to stats by [Source]" with the link on "stats by [Source]".
- Real links file: Solutions, Case studies, Contact, product sites. ERP is Odoo, not Dynamics 365.
- Checker extended for all of the above.

## Changes in 1.1.0
- Rebuilt around the Appnable Blog Writing Guidelines and pre-publish checklist.
- Primary keyword max 4-5 uses (was exactly 7); length 1,000-1,500 words max (was ~1,500).
- Sources hyperlinked inline; reference list removed.
- "Read also" now links to Appnable blogs only (1 inline + block of 2-3), optional for the first blogs.
- Two FAQs of 40-60 words, each ending with the FAQ page link.
- UK English, transitional paragraph openers, cliché ban, acronym rule, SME review flags.
- New checker covering every automatable checklist item.
