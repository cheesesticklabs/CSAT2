CS AUTHENTIC TASK — DESIGN FOR A PLAYER
Cheesestick Labs | Two-day game design task

START THE SITE
Unzip the download, then open index.html in Chrome. No installation,
build step, API key, subscription, or server is required for the website.
Internet and a school-approved AI account are needed for Claude/ChatGPT.
For a class, host these files on GitHub Pages or another static web host.
Upload the CONTENTS of this folder to the site's root, including assets/.
The entry page is index.html. All seven pages are linked inside the app.

WHAT IS INCLUDED
1. Nine granular audience dropdowns, at most three total randomizations,
   at most three total individual selection edits, and a permanent UI lock.
   Audience analysis, three need-to-feature connections, game plan, sketch.
2. Automatic game creation prompt; Claude instructions and ChatGPT fallback;
   version 1 HTML submission, isolated game tester, and first test record.
3. Guided evaluation and peer feedback; automatic first revision prompt;
   version 2 submission/tester and before/after evaluation.
4. Required gameplay mechanic change; entirely student-written second
   revision prompt and checklist; version 3 submission/tester and evaluation.
5. Optional independent third revision; version 4 submission/tester.
6. Five reflections aligned to the supplied AT 2 Rubric.docx. The original
   rubric is included; on-screen descriptors are student-friendly paraphrases.
7. AI conversation sharing with RPINO2@UNITEDCHARTER.ORG, the explicit
   missing-chat/no-points warning, full work TXT/PDF downloads, and Classroom
   submission instructions including the labeled paper sketch.

SAVE AND CONTINUE
Written work and current code boxes autosave in the current browser and site.
Each Save & test submission adds a dated history copy, including the code,
prompt, audience, and planning/evaluation snapshot. Older submissions remain.
Returning to a page does not automatically run code; click Test current code.
Download backup before leaving each day. Restore that JSON backup to continue
on another device/browser. TXT and PDF are work records, not editable backups.
Restoring a backup replaces the active browser project after confirmation.
The restored audience retains its lock, counters, and change history.

Browser storage can be cleared or fill up. The save-status message warns if
saving fails. Private browsing may erase work when the window closes.
Changing the hosting address, browser profile, or local file location can
change which saved draft is available. Backups are the portable copy.
Use one active tab per project; a second tab changing the saved project pauses
saving in the older tab until it is reloaded. Back up before reloading.

PDF AND TXT
Both exports include all written answers/checklists, current automatic
prompts, audience change history, every saved version and its prompt/snapshot,
and current code-box drafts. The PDF contains page images, preserving text,
symbols, and long code lines without an external PDF service. It is not a
searchable-text PDF. Use TXT for copying code. Long histories produce larger
PDFs and can take longer to export. Allow downloads if the browser asks.
The actual AI chat transcript and sketch remain separate submissions.

GAME TESTER
Games must be a complete, self-contained HTML file with CSS and JavaScript.
The tester is based on the supplied starter's sandboxed srcdoc iframe.
Scripts can run inside the iframe, but it has no same-origin permission.
A content policy blocks network requests, external libraries, outside assets,
nested frames, forms, and objects. Stop removes the running iframe.
The tester cannot guarantee arbitrary generated code is correct or will not
freeze a tab. Keep games small. Code is stored locally, not sent by the site.

TEACHER NOTES
All pages can be visited to review directions. Automatic creation requires
the completed Page 1 plan, locked audience, and sketch checkbox. Saving later
versions requires the previous saved version and the relevant prompt/records.
Page 4 and Page 5 NEVER generate, assemble, or complete independent prompts.
The mechanic requirement and prompt authorship are student declarations and
must be reviewed by the teacher. There is no automatic grading or AI call.
Three required versions are enough; Page 5 is optional and not automatic bonus.
The website cannot email, share AI chats, upload, or turn in Classroom work.
Students must do those steps in their school accounts and verify access.
There is no roster login or server database. Audience limits are classroom
workflow controls, not tamper-proof enforcement against editing browser data.

SOURCE FILES
index.html  — app shell, navigation container, branding
styles.css  — accessible responsive layout and light/dark themes
app.js      — seven page contents, prompts, state, history, exports
pdf.js      — dependency-free, local multipage PDF writer
assets/     — original supplied Cheesestick Labs branding assets
AT 2 Rubric.docx — original grading reference supplied by the teacher

STARTING POINT
Adapted from csap2prep-main.zip, retaining the original design-for-an-audience
approach, branding assets, complete-HTML rules, and isolated HTML tester.
The former three-stage practice planner was replaced by this seven-page AT.
No old workflow.js or locale.js script is loaded; there is one active state
model and no third-party runtime dependency. These files are the editable
source and the runnable site. No student test data is included in this folder.
