# Step-by-step 360Learning authoring plan

**Course classification:** Cape Pack Cloud Essentials: Getting Started (redesigned), pilot Module 10: Load Multi-Sized Products. **Not** a What's New course.

**Display:** Single Page. **Construction:** Individually authored native activities combined by the LXP.

## Before you begin
- Keep the existing course set to Single Page.
- Retain the approved main MP4 as its own Document / Video activity, with captions or transcript as required.
- Open `INDIVIDUAL_LXP_ACTIVITIES/` HTML files in Chrome and use the **Copy formatted content** button for written guides. They are rich clipboard HTML, not Lexical JSON.
- Never paste author-only questions, answer keys or internal notes into a learner-facing Cheat Sheet.
- Choose an IT-approved HTTPS hosting site before embedding the custom widgets. `DEPLOY_THIS_SITE/` is a complete static site, with no third-party JavaScript dependencies or network calls.

## Activity-by-activity build
| # | Activity | Authoring method | Widget placement |
|---|---|---|---|
| 01 | Course Overview | Copy-ready Cheat Sheet / Course Overview | None |
| 02 | Before You Begin | Native multiple-select question | None |
| 03 | Main Demonstration | Approved MP4 as Document / Video | None |
| 04 | Create and Reuse Package Records | Cheat Sheet with independent text guidance | Embed Package Record Explorer beneath guide or in adjacent web document activity |
| 05 | Package Records Knowledge Checks | Two native questions | None |
| 06 | Understanding Calculation Settings | Cheat Sheet with summary | Embed Calculation Settings Lab beneath guide or as adjacent web document activity |
| 07 | Comparing Calculated Solutions | Cheat Sheet with accessible comparison table | Embed Solution Comparison as its own web document activity adjacent to text reference |
| 08 | Evaluate the Results | Four native questions | Embed Load Decision Challenge as a preceding/supplementary activity |
| 09 | Saving Your Work | Cheat Sheet | None |
| 10 | Downloadable Resources | Cheat Sheet + PDF attachments | None |
| 11 | Check Your Understanding | One native question | None |
| 12 | Key Takeaways | Cheat Sheet | None |

A custom widget may require a **separate embedded Document** activity if your specific Cheat Sheet editor does not permit the iframe; do not force custom HTML into the Lexical editor. In Single Page layout, adjacent activities still display together.

## Deploy a static site and obtain iframe URLs
1. Open `DEPLOY_THIS_SITE/index.html` locally and click every activity link to test it.
2. Get your organization's approval for a customer-accessible static web host and external content. Avoid publishing confidential assets to a personal public repository.
3. Publish the **contents** of `DEPLOY_THIS_SITE/` together so `/widgets/` and `/assets/` stay beside `index.html`. An approved corporate host, GitHub Pages (if permitted), or Netlify (if permitted) can serve these assets.
4. Visit the deployed index over HTTPS on a browser **not signed into the internal network**. Confirm every widget opens and no login or permission errors occur.
5. Open `AUTHOR_ONLY/IFRAME_EMBED_SNIPPETS.md`, replace the placeholder hostname with your deployed hostname, and paste each iframe in 360Learning's **Paste an embed code** control in the applicable activity.
6. Set an adequate iframe height, preview on phone and desktop, and test keyboard interaction. If blocked, inspect CSP `frame-ancestors`, `X-Frame-Options`, and any domain allowlist with IT.
7. Keep the adjacent text guide and table as a fallback if an iframe fails or is inaccessible.

## QA before learner publication
- Verify written text is fully rendered after copy-pasting in Lexical, including the dimensions, lists and comparison table.
- Review each of the four widget screens on desktop and mobile and test a complete question/decision workflow.
- Check that no page says "see the video above" when opened independently.
- Confirm no internal author notes appear in learner-facing copy.
- Reconcile the **643 lb / 573 lb** recorded gross weights with the actual package inputs. Do not distribute the outdated specs sheet without verification.
- Get the normal product SME, instructional, accessibility and branding reviews. Do not confuse successful iframe embedding with publication approval.
- Consider whether widgets are optional exploration or required for course completion. An externally hosted HTML widget may not automatically report completion scores to 360Learning; retain native questions for trackable checks.

## Microlearning videos to add later
**Optional video A (60–90 s):** Reusing Package Records. Target: how a saved Shampoo/Lotion record is imported into a new analysis, and why removing an analysis entry does not delete the database record. Place between Activities 04 and 05 only if it improves learner understanding beyond the widget.

**Optional video B (60–90 s):** Looking Beyond Pallet Utilization. Target: compare four recorded arrangements, distinguish modeled area from physical loadability, and consider required quantity, height and repeatable handling. Place after Activity 07 if it adds value beyond the comparison and decision widgets.

Do not add learner-facing placeholder slides for videos that are not ready.


### Activity 07 updated: Select Your Answer questions
The existing `widgets/solution-comparison.html` now includes four interactive questions directly after the comparison table. Each question has selectable answers, feedback, and a retry option. Preserve Activity 07 as a **separate iframe activity** in the Single Page course. The feedback stays inside the iframe and does **not** report a grade to 360Learning; use native question activities separately if tracking or grading is required. For this update, republish the modified `DEPLOY_THIS_SITE` folder to the same approved host. The existing iframe URL does not need to change.
