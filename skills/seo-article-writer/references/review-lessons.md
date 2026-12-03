# Lessons from reviews (read before every blog)

Feedback from Appnable reviewers. Each lesson is now a rule. Newer lessons override older ones where they conflict. Add new feedback at the top (date, blog, what was said, the rule).

## November 2026: Mr Tosin's review of the first two blogs

Mr Tosin reviewed "Microsoft 365 Automation" and "AI Document Automation". His points are now section 7 of the guidelines ("Writing standards for every blog") and apply to every blog from November 2026.

### 1. Write like an expert, not an AI

- Write as an experienced SEO content writer would, from a human point of view. Anything an AI tool or skill drafts is a starting point, never the finished post; the author edits it before review.
- Remove every AI tell:
  - **No colons in titles** (write "What a Copilot Readiness Assessment Should Catch", not "Copilot Readiness: 5 Checks…").
  - **No runs of very short sentences.** Vary length, but never stack two or three clipped sentences in a row for effect.
  - **No "it's not X, it's Y" contrasts** (or "this isn't about X, it's about Y", "X isn't the problem, Y is").
  - **No lists of three out of habit.**
  - **No stock phrases** such as "the catch is", "the results are on record", "speaks for itself", "here's the thing", "make no mistake".
  - **No em dashes at all.**
- Read the draft aloud. If a sentence sounds like something nobody would say, rewrite it.

### 2. Write for the decision-maker

- The opening scene can be operational (a fee earner, a finance team), but **within the first two paragraphs** the post must speak to the decision-maker's concerns: **accountability, cost, time to value and risk**.
- **Don't frame the post against "DIY".** Buyers aren't choosing between Appnable and doing it themselves; they're weighing **vendor products, Copilot out of the box, or a large consultancy**. Compare Appnable against those real alternatives, fairly and specifically.

### 3. Vary every post

- Keep the structure, but **change the opening scene, the case studies, the section headings and the call to action from post to post**. Before writing, check the content tracker (and previous drafts) for what earlier posts used, and pick something different.
- Match the call to action to the post's goal in the content tracker: **a lead magnet download or Book a call**.
- **Don't use the same proof point twice in one post** (e.g. the "30 minutes to 30 seconds" figure appears once only).

### 4. Check before review, not after

- Check every claim and case study against https://www.appnable.com/case-studies/ **before** the draft goes for review.
- Get the **subject-matter expert check done before the marketing review**.
- Use real UK search volume from **Google Keyword Planner**, as the content tracker asks.
- Add **alt text to every in-article illustration**, and make sure the checklist in the draft matches the post (no ticks for things the post doesn't do).

## October 2026: "Microsoft 365 Automation" blog (reviewer comments in Word)

Partly superseded by the November 2026 lessons above. What still applies is marked; what changed is noted.

### 1. Commercial value (updated November 2026)

> "The article is too generic... it does not sufficiently demonstrate why a potential client should engage Appnable rather than implement these solutions independently... A potential client could read the article, visit Microsoft's website and never return to Appnable."

**Still applies:**
- Don't spend the blog explaining what a vendor's own documentation already covers. Acknowledge it in a sentence, link to it if useful, and move on.
- Spend the space on what the documentation doesn't cover: which processes are worth automating, permissions and data exposure, systems outside Microsoft 365, exception handling, ownership, audit and compliance in regulated sectors.
- The selling section must show what Appnable adds, with **proof** from published case studies.
- Test before delivery: *if a reader finished this blog and went to a vendor's site, a large consultancy or Copilot's default settings instead of contacting Appnable, would they have lost anything?* If not, rewrite.

**Changed:** the earlier "where DIY stalls" section is **replaced** by a section comparing the real alternatives buyers weigh (vendor products, Copilot out of the box, a large consultancy). Never frame the post against "DIY".

### 2. Call to action tied to a business outcome (updated November 2026)

**Still applies:** the conclusion connects the call to action to a tangible business outcome: what the reader may already have, what Appnable does about it, who it's for, then one call to action.

**Changed:**
- The call to action is **a lead magnet download or Book a call** (https://www.appnable.com/contact/), matching the post's goal in the content tracker.
- **Vary the conclusion heading and wording every post.** The October model ("Ready to get more value from Microsoft 365?" … "Contact Appnable to discuss your automation opportunities") has been used; don't reuse it.

### 3. Show the story visually (still applies)

> "Visual elements to tell the story of what you are trying to communicate always help. A simple workflow illustration showing Trigger – automation action – approval/validation – business outcome is often more engaging."

- Every automation or process blog includes a **workflow illustration**: Trigger → Automation action → Approval / validation → Business outcome, filled in with one concrete example from the blog.
- Make it with `scripts/workflow_diagram.py` (drawn for the article, not an AI image), under 200 KB, with a caption and **alt text**. Follow it with four short bullets explaining each step.
- Other topics: include at least one visual that tells the story (a diagram, a before/after table or a step graphic), with alt text.
