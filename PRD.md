# PRD: Prospect CSV import errors users can understand and fix

**Design of record:** [prototype](https://product-team-sh.github.io/prd-prospect-csv-import/prototype/), every state captured on [the canvas](https://product-team-sh.github.io/prd-prospect-csv-import/canvas/) · **Copy:** [COPY.md](COPY.md), rendered in [copy.html](https://product-team-sh.github.io/prd-prospect-csv-import/copy.html) · **Status:** Draft, design sign-off pending

---

## 1. Problem

- **Most prospects arrive this way.** 71% of new prospects come from CSV import.
- **Nothing is checked before import, and the result is unreadable.** Every outcome ends in a green toast. The report is `email,failed_reason`: one line per email, no row number, none of the user's columns. Six different email problems all read "Invalid Email".
- **Some failures leave no trace.** Blank-email rows and crashed batches produce no report line. No failure is ever recorded, because the only event fires on success.

## 2. Why this approach

| Option | Verdict |
|---|---|
| Better strings in today's report | Rejected: still no row numbers or user columns, still nothing before commit |
| A grid of failed rows in the dialog | Rejected: can't fit a 720px dialog at 40,000 rows; reasons fit in five lines at any size |
| **Check before commit, reasons on screen, the user's own rows back with a fix per row** | **Chosen** |

## 3. What we're building

**Goals**

1. Before Import, show what will be added, updated, skipped or blocked.
2. Explain every rejected file and every row problem in plain words, with one concrete fix.
3. Return every row not fully imported in a file of the user's own columns and row numbers.
4. Take the fixed file back with its mapping restored.
5. Handle plan limits, short credits, a running import and sequence rules without losing the file or mapping.
6. Instrument every step and outcome from launch.

Nothing is written until Import (or "Add {n} to Step {k}") is pressed.

## 4. User stories

| ID | As a user importing prospects, I… |
|---|---|
| U1 | see before importing how many will be added, what happens to ones already in my list, and what needs fixing and why |
| U2 | download only the rows I must act on, in my own columns, filter by error, and upload the fixed file with my mapping restored |
| U3 | am told why a file is rejected, and how to fix it, without restarting |
| U4 | stay on Review with my file and mapping if Import fails |
| U5 | can import what fits when my plan or credits are short |
| U6 | pick the sequence step on Review and see who won't be added, and who the step can't work, before importing |
| U7 | find my mapping restored when the file of rows not imported comes back |
| U8 | (product team) can read failure rates and reasons from day 1 |

## 5. Surfaces

Exact copy for every state below: [COPY.md](COPY.md), same section numbers; every string rendered on its surface in [copy.html](https://product-team-sh.github.io/prd-prospect-csv-import/copy.html).

**5.1 Upload.**
- **Empty:** the drop zone reads "Drag & drop your CSV with prospect details, or choose a file", where "choose a file" is a button that opens the file picker, so the zone works by keyboard; under it in grey, the limits the checks enforce: "CSV, up to 100,000 rows and 95 MB".
- **Accepted file:** one line (name; "First 3 of {rows} rows · {columns} columns"; Remove file) over its first 3 rows under the file's own headers, exactly as read. Values wider than a cell truncate, full value on hover. A table wider than the dialog scrolls sideways, with no caption. Never more than 3 rows.
- **Rejected file:** the error shows inside the upload component itself, which keeps its shape: the edge turns red, and centred in it sit an error icon in a soft red circle, the file name (small, grey, with a file icon, truncated, full name on hover), the error as the title, one sentence on the fix, and a secondary "Try again" button with an upload icon, which opens the file picker. The whole zone still accepts a drop. A new file replaces the alert with its own result, so errors never stack. Next disabled; no toast, no "Oops!".
- **Previous import still running:** production allows one import per user at a time. Checked on upload, before any mapping: "Your previous import is still running" / "Upload this file again once it finishes." with Try again. Next disabled. Today the second import is refused only at Import, as a green toast.
- **No prospects left on the plan:** checked on upload, before any mapping. Any file is refused in the same drop-zone layout: "Your plan's prospect limit is reached" / "All {limit} prospects your plan allows are in use." The one action is a primary "Upgrade plan" (no Try again: any other file would fail the same way). Next disabled. A plan with some room left is not refused here; Review shows the rows over the limit.
- **Eleven checks, all on Upload:** Excel, other type or no extension, over 95 MB, over 100,000 rows, over 120 columns, no prospects, repeated column names, columns with no name, mixed separators, not UTF-8, unreadable. The ones that today fail only after Import (mixed separators, leading empty line, upper-case `.CSV`) move here; the server keeps its checks as a backstop.
- **Only what the check knows:** no row totals when parsing stopped at a limit, no header names or column positions from a yes-or-no check.

<table><tr><td valign="top" width="33%"><a href="canvas/shots/u01.png?v=93d62c3b"><img src="canvas/shots/u01.png?v=93d62c3b" width="260"></a><br><sub><b>Upload</b>. Drop zone; Try sample file in the footer</sub></td><td valign="top" width="33%"><a href="canvas/shots/u02.png?v=a4728049"><img src="canvas/shots/u02.png?v=a4728049" width="260"></a><br><sub><b>File accepted</b>. One file line, then its first 3 rows as read; Next enabled</sub></td><td valign="top" width="33%"><a href="canvas/shots/u03.png?v=62f91563"><img src="canvas/shots/u03.png?v=62f91563" width="260"></a><br><sub><b>Excel file</b>. Error inside the drop zone: icon, file, error, fix, Try again</sub></td></tr><tr><td valign="top" width="33%"><a href="canvas/shots/u04.png?v=fa27da42"><img src="canvas/shots/u04.png?v=fa27da42" width="260"></a><br><sub><b>Wrong file type</b>. Error inside the drop zone: icon, file, error, fix, Try again</sub></td><td valign="top" width="33%"><a href="canvas/shots/u05.png?v=babb3040"><img src="canvas/shots/u05.png?v=babb3040" width="260"></a><br><sub><b>Over 95 MB</b>. Error inside the drop zone: icon, file, error, fix, Try again</sub></td><td valign="top" width="33%"><a href="canvas/shots/u06.png?v=763b15e5"><img src="canvas/shots/u06.png?v=763b15e5" width="260"></a><br><sub><b>Over 100,000 rows</b>. Error inside the drop zone: icon, file, error, fix, Try again</sub></td></tr><tr><td valign="top" width="33%"><a href="canvas/shots/u07.png?v=6f6794c9"><img src="canvas/shots/u07.png?v=6f6794c9" width="260"></a><br><sub><b>Over 120 columns</b>. Error inside the drop zone: icon, file, error, fix, Try again</sub></td><td valign="top" width="33%"><a href="canvas/shots/u08.png?v=5dcb454c"><img src="canvas/shots/u08.png?v=5dcb454c" width="260"></a><br><sub><b>No prospects</b>. Error inside the drop zone: icon, file, error, fix, Try again</sub></td><td valign="top" width="33%"><a href="canvas/shots/u09.png?v=0f10f164"><img src="canvas/shots/u09.png?v=0f10f164" width="260"></a><br><sub><b>Repeated column names</b>. Error inside the drop zone: icon, file, error, fix, Try again</sub></td></tr><tr><td valign="top" width="33%"><a href="canvas/shots/u10.png?v=1f177bcd"><img src="canvas/shots/u10.png?v=1f177bcd" width="260"></a><br><sub><b>Columns with no name</b>. Error inside the drop zone: icon, file, error, fix, Try again</sub></td><td valign="top" width="33%"><a href="canvas/shots/u11.png?v=4d7826e5"><img src="canvas/shots/u11.png?v=4d7826e5" width="260"></a><br><sub><b>Mixed separators</b>. Error inside the drop zone: icon, file, error, fix, Try again</sub></td><td valign="top" width="33%"><a href="canvas/shots/u12.png?v=60dcd339"><img src="canvas/shots/u12.png?v=60dcd339" width="260"></a><br><sub><b>Not UTF-8</b>. Error inside the drop zone: icon, file, error, fix, Try again</sub></td></tr><tr><td valign="top" width="33%"><a href="canvas/shots/u13.png?v=8e3e4356"><img src="canvas/shots/u13.png?v=8e3e4356" width="260"></a><br><sub><b>Can’t be read</b>. Error inside the drop zone: icon, file, error, fix, Try again</sub></td><td valign="top" width="33%"><a href="canvas/shots/u14.png?v=1997468c"><img src="canvas/shots/u14.png?v=1997468c" width="260"></a><br><sub><b>Prospect limit reached</b>. No prospects left on the plan: any file is refused on upload; Upgrade plan is the one way on</sub></td><td valign="top" width="33%"><a href="canvas/shots/u15.png?v=701273dc"><img src="canvas/shots/u15.png?v=701273dc" width="260"></a><br><sub><b>Previous import still running</b>. One import per user at a time, as production; checked on upload instead of at Import</sub></td></tr></table>

**5.2 Map Fields.**
- **Production look:** the production mapping table: a bordered box with a grey header band ("Fields from file", "Sample", "Field", sentence case), compact rows with no row lines, neutral selects, no row tint or coloured names; the sample column shows one value per column, as production ("Sample"). The "Field" header aligns with the left edge of the selects. The Email row carries a red *.
- **Unmatched columns:** no count line. A column with no field yet shows production's select with its grey "Select Field" placeholder; nothing on the row is highlighted. Choosing a field or Don't import clears it. One message slot above the rows holds one line at a time: a red Email error first, then a sequence step warning (§5.8), then "Mapping restored" (§5.9).
- **Email is required.** Unmapped, or no email column in the file: say which, in one red line, keep Next disabled.
- **Clear a field:** a mapped column's select has a cross inside it, beside the chevron. It clears the field and the column is not imported ("Don't import"); it does not remove the row. Production shows a trash icon outside the select.
- **Create custom field:** the field list ends with "+ Create custom field". It opens production's Create Custom Field modal unchanged: Field Name (prefilled with the column name), Field Type (Text, Number, Long Text, Date, Dropdown, Currency), Fallback Text (Optional) for Text, Number and Long Text, options with "+ Add Option" for Dropdown, Currency for Currency, and Tags; Cancel and Save. Save creates the field and maps the column to it; an existing field with the same name is mapped instead of a duplicate.
- **One column per field,** as production: a field another column uses isn't offered. The picker searches; arrows move, Enter picks the first match, Esc closes it.
- **Sample value:** each column shows its first row's value. A long value ends in "…", the full value shows on hover.
- **Table footer:** a sequence import shows production's "Import into [Step 1]" in a footer row under the table; a list import has no footer row. The "Already in your list" choice (production's After Import) is not on Map Fields: it is on Review (§5.4), because only there is it known how many prospects it affects.
- **Mapping is kept** on Cancel, Esc or close. The file of rows not imported gets its mapping back (§5.9).

<table><tr><td valign="top" width="33%"><a href="canvas/shots/m01.png?v=4ab59e2c"><img src="canvas/shots/m01.png?v=4ab59e2c" width="260"></a><br><sub><b>Columns to set</b>. Production table; unmatched selects show a grey “Select Field”; a cross inside the select clears a field</sub></td><td valign="top" width="33%"><a href="canvas/shots/m02.png?v=335d9fca"><img src="canvas/shots/m02.png?v=335d9fca" width="260"></a><br><sub><b>Everything matched</b>. Every select set; nothing highlighted</sub></td><td valign="top" width="33%"><a href="canvas/shots/m03.png?v=f441e765"><img src="canvas/shots/m03.png?v=f441e765" width="260"></a><br><sub><b>Fixed file brought back</b>. Mapping restored from the import it came from; our three columns set to Don’t import</sub></td></tr><tr><td valign="top" width="33%"><a href="canvas/shots/m04.png?v=03f85c90"><img src="canvas/shots/m04.png?v=03f85c90" width="260"></a><br><sub><b>Field picker</b>. Search; a field another column uses isn’t offered</sub></td><td valign="top" width="33%"><a href="canvas/shots/m06.png?v=cdf849c4"><img src="canvas/shots/m06.png?v=cdf849c4" width="260"></a><br><sub><b>Email not mapped</b>. Next disabled until a column is set to Email</sub></td><td valign="top" width="33%"><a href="canvas/shots/m07.png?v=46541537"><img src="canvas/shots/m07.png?v=46541537" width="260"></a><br><sub><b>No email column</b>. Said plainly; Next disabled</sub></td></tr></table>

**5.3 Checking.** Every row is checked, with the existing-prospect and sequence lookups, before Review. It happens inside the summary card the result lands in (§5.4): a spinner in the badge, "Reviewing rows", "{done} of {rows} rows", and a spinner where each count will appear. The footer is Review's: Cancel, and Import disabled until the check ends. Cancel imports nothing.

<table><tr><td valign="top" width="33%"><a href="canvas/shots/c01.png?v=ed758d88"><img src="canvas/shots/c01.png?v=ed758d88" width="260"></a><br><sub><b>Checking every row</b>. Same heading and table as Review: rows counted so far, a spinner where each count will appear</sub></td></tr></table>

**5.4 Review.**
- **One table** of every row in the file. Above it, the headline and "{rows} rows in your file" on the right. Columns "Rows", "Count", "What happens". Rows in this order, a row with a count of 0 left out: "New prospects" (Added to your list.); "Already in your list" with its select; "Over your plan's limit" (Not imported. Upgrade plan to add them.); "Duplicates in your file" (Skipped. The first row with each email is kept.); "Rows with errors" in red (Not imported: missing or invalid email.). The counts add up to the rows in the file.
- **"Already in your list" is chosen here, beside its count.** In a list import its row shows production's Select between the label and the count, with the four options and each option's text under its name: "Fill empty fields" (Empty fields take your file's value. Filled fields stay as they are.), "Replace with your file" (Every field takes your file's value. A blank cell clears it.), "Update fields that have a value" (Fields with a value take your file's value. Empty fields stay empty.), "Leave unchanged" (Nothing changes for these prospects.) Default the first (production's After Import: Add Missing Fields, Update All Fields, Overwrite, Skip Existing Prospects). The row and its select exist only when the count is above 0. Picking an option updates Review in place, with no new check. With "Replace with your file" chosen, a grey note on the row reads "A blank cell clears the field." A sequence import shows the same row and select for existing prospects that are added to the step.
- **Prospects and rows:** lines about rows that become or are prospects say "prospects"; lines about duplicates and errors say "rows". Numbers inside sentences are body size and regular weight.
- **Repeats:** repeats are rows with the same email (case and spaces ignored); the first is imported. If that email is invalid, every copy is a row with an error.
- **One download, under the table:** "Download the {N} rows not imported" as a link, then "to see why and fix what you can." in grey. {N} is every row not imported except duplicates: rows with errors plus rows over the plan's limit (a sequence import adds the rows that won't be added, and says "not added"). The table rows carry no download. The plan limit is said once, on its row, with Upgrade plan.
- Rows over the plan limit are their own row, never counted as rows with errors. The per-error breakdown is not on Review; it is in the file.
- **Options** sit under the card, on its inner edge, as labelled rows (a sequence import with prospects already in the list adds "Already in your list" first, above Tags). **Tags:** the box is always there, "Add tags"; Enter or a comma adds a tag as a chip, Backspace removes the last, a repeat is ignored. **Verification:** checkbox "Verify emails after import", ticked by default; under it "Addresses already verified in the last 15 days are skipped." with "Change the 15 days" (Smart Verification in settings, account owner and admins only); then "Up to {n} credits. You have {have}.", where {n} is the prospects being added and {have} the email verification credits left. Unticked: "No credits will be used. You can verify these from the prospect list later."
- **Import button** names the new prospects ("Import 3,540 new prospects"), or "Update {n} prospects" when none are new. "Importing…" while the request is sent.

**Review states:**

| State | Requirement |
|---|---|
| Plan limit | The card's "Over your plan's limit" row shows the count, with Upgrade plan beside the label. No separate line. Rows already in the list don't count |
| Plan full | Amber badge; headline "No new prospects can be added"; the card shows "Over your plan's limit" with the count and Upgrade plan; no options; button "Update {n} prospects", disabled when nothing can be updated. The badge is green while rows already in the list can be updated, amber when nothing can be |
| Credits short | The credits line turns amber: "You need up to {n} credits and have {have}. Add credits, or untick this to import now and verify later." with an Add credits button. Import disabled until credits are added or verification is unticked |
| Importing | While the file is sent, Back, the dialog's close button, the tag input and the verification checkbox are disabled |
| Import fails | As production, unchanged: the dialog stays on Review with the file and mapping, and production's "Oops!" notification shows the error ("Something went wrong. Please try after some time." for a server or network error). The button keeps its label |
| Limit reached between Review and Import | As production, unchanged: the import runs, adds prospects until the plan is full and fails the rest with "Import failed due to prospect limit reached". Those rows count as over your plan's limit in the bell, the email and the file |
| Every row fails | The same table, headline "None of the {rows} rows can be imported", one row "Rows with errors" with the count. When one reason covers over half the rows, a grey line under the table names it in short words ("410 of 500 have the email missing @, which often means the wrong column is mapped to Email."), the primary button is "Change mapping" (same destination as Back, so there is no Back) and the download link stays under the table. Otherwise: Back and the primary "Download {N} rows", and no link under the table. "Upload fixed file" stays in the footer |

<table><tr><td valign="top" width="33%"><a href="canvas/shots/r01.png?v=67279e85"><img src="canvas/shots/r01.png?v=67279e85" width="260"></a><br><sub><b>Review</b>. One table: New prospects, Already in your list, Duplicates in your file, Rows with errors; one download line under the table names the rows not imported; Tags and Verification under it</sub></td><td valign="top" width="33%"><a href="canvas/shots/r02.png?v=d0fb63c6"><img src="canvas/shots/r02.png?v=d0fb63c6" width="260"></a><br><sub><b>Clean file</b>. The table with one row; nothing needs the user</sub></td><td valign="top" width="33%"><a href="canvas/shots/r03.png?v=472bae8a"><img src="canvas/shots/r03.png?v=472bae8a" width="260"></a><br><sub><b>Already in your list: Replace with your file</b>. The choice sits in What happens on its row; each option’s text under its name</sub></td></tr><tr><td valign="top" width="33%"><a href="canvas/shots/r04.png?v=ceb808fd"><img src="canvas/shots/r04.png?v=ceb808fd" width="260"></a><br><sub><b>Already in your list: Update fields that have a value</b>. The choice sits in What happens on its row; each option’s text under its name</sub></td><td valign="top" width="33%"><a href="canvas/shots/r05.png?v=d3890ec0"><img src="canvas/shots/r05.png?v=d3890ec0" width="260"></a><br><sub><b>Already in your list: Leave unchanged</b>. The choice sits in What happens on its row; each option’s text under its name</sub></td><td valign="top" width="33%"><a href="canvas/shots/r06.png?v=a4ec4103"><img src="canvas/shots/r06.png?v=a4ec4103" width="260"></a><br><sub><b>Over the plan limit</b>. Its own row, Over your plan’s limit, with Upgrade plan in the sentence</sub></td></tr><tr><td valign="top" width="33%"><a href="canvas/shots/r07.png?v=12d92e2a"><img src="canvas/shots/r07.png?v=12d92e2a" width="260"></a><br><sub><b>Plan full</b>. No new prospects can be added; Over your plan’s limit on its own row; rows already in the list can still be updated</sub></td><td valign="top" width="33%"><a href="canvas/shots/r08.png?v=4df299b9"><img src="canvas/shots/r08.png?v=4df299b9" width="260"></a><br><sub><b>Not enough credits</b>. The credits line turns amber with Add credits; Import disabled</sub></td><td valign="top" width="33%"><a href="canvas/shots/r10.png?v=544623e2"><img src="canvas/shots/r10.png?v=544623e2" width="260"></a><br><sub><b>Importing…</b>. The button while the file is sent</sub></td></tr><tr><td valign="top" width="33%"><a href="canvas/shots/r11.png?v=c81bf69e"><img src="canvas/shots/r11.png?v=c81bf69e" width="260"></a><br><sub><b>Import failed</b>. As production: the dialog stays on Review; the “Oops!” error shows</sub></td><td valign="top" width="33%"><a href="canvas/shots/r13.png?v=6affc927"><img src="canvas/shots/r13.png?v=6affc927" width="260"></a><br><sub><b>Every row fails</b>. One row, Rows with errors; when one reason covers most rows the primary button is Change mapping, otherwise Download 500 rows</sub></td><td valign="top" width="33%"><a href="canvas/shots/r14.png?v=5fcc5a03"><img src="canvas/shots/r14.png?v=5fcc5a03" width="260"></a><br><sub><b>Download toast</b>. Short green toast after Download</sub></td></tr></table>

**5.5 After Import.**
- Production's progress card while it runs, closed when finished.
- **One count model on every surface after import, in Review's numbers:** added = new prospects (a sequence: prospects added to the step); updated = prospects already in the list ("left unchanged" under "Leave unchanged"); not imported = {N}, every row left out except duplicates, exactly the rows in the file (a sequence import says "not added"); duplicates skipped. Toast, bell and email never show a number Review didn't, and the bell's counts add up to the file.
- One short green toast: "{added} added, {updated} updated." (a count of 0 dropped). It says only what went in: Review already showed the rows not imported, with their download, and the bell keeps the count and the download. It closes on its own.
- The list the file went into refreshes on its own when the import finishes: no reload, new prospects first, tinted blue for a few seconds. No line above the table.
- Downloading the file shows a short green toast: "CSV downloaded."
- The bell keeps production's notification (purple badge with the user icon, title "Prospect import is completed", file name cut at 15 characters and sequence at 25, values bold, the relative time, "View List" on the right, panel header "Mark all as Read"), with two changes: the sentence counts rows in Review's words so it adds up to the file, "Your file {file} is imported having {rows} rows: {added} added, {updated} updated, {N} not imported and {d} duplicates skipped" (sequence: "is imported in {sequence} having {rows} rows: {added} added to Step {k}, {N} not added and {d} duplicates skipped"; a count of 0 dropped), and the download reads "Download rows not imported" (sequence: "Download rows not added"), with a download icon, when {N} is not 0. Today's "{imported} Imported and {failed} Failed" never adds up to the file's total. Its unread state has an accessible name, not colour alone.
- Every count comes from the import job, not the Review estimate. Rows of a failed batch count as not imported and are in the file as "Didn't finish".

<table><tr><td valign="top" width="33%"><a href="canvas/shots/a01.png?v=70d9de79"><img src="canvas/shots/a01.png?v=70d9de79" width="260"></a><br><sub><b>Importing</b>. Production’s progress card, top right on every page</sub></td><td valign="top" width="33%"><a href="canvas/shots/a02.png?v=f9421a4b"><img src="canvas/shots/a02.png?v=f9421a4b" width="260"></a><br><sub><b>Finished, rows not imported</b>. Review already showed the rows not imported, so the green toast says only what went in</sub></td><td valign="top" width="33%"><a href="canvas/shots/a03.png?v=37956be6"><img src="canvas/shots/a03.png?v=37956be6" width="260"></a><br><sub><b>Finished, over the limit only</b>. Nothing wrong with the rows; the plan limit was reached</sub></td></tr><tr><td valign="top" width="33%"><a href="canvas/shots/a04.png?v=903f8f84"><img src="canvas/shots/a04.png?v=903f8f84" width="260"></a><br><sub><b>Finished, over the limit too</b>. The same short toast; the bell keeps the counts and the download</sub></td><td valign="top" width="33%"><a href="canvas/shots/a05.png?v=8354e907"><img src="canvas/shots/a05.png?v=8354e907" width="260"></a><br><sub><b>Finished, nothing left</b>. New rows tinted blue for a few seconds; green toast</sub></td><td valign="top" width="33%"><a href="canvas/shots/a06.png?v=c8dc6fd5"><img src="canvas/shots/a06.png?v=c8dc6fd5" width="260"></a><br><sub><b>Notifications</b>. Production’s bell: the sentence adds up to the file; Download rows not imported</sub></td></tr></table>

**5.6 Email.** The body is lines that scan at a glance, with Review's numbers: "{added} prospects added", "{updated} updated", "{N} not imported", each on its own line, a line with a count of 0 dropped (except the first). Then the link "Download the {N} rows not imported" and "to fix what you can." No per-error breakdown; the reasons are in the file. A sequence import reads "{n} prospects added to Step {k} of {sequence}" and "{N} not added". Never "Congratulations" when rows failed.

<table><tr><td valign="top" width="33%"><a href="canvas/shots/e01.png?v=e94d3392"><img src="canvas/shots/e01.png?v=e94d3392" width="260"></a><br><sub><b>Email: rows not imported</b>. Review’s numbers, then the download link with the same count</sub></td><td valign="top" width="33%"><a href="canvas/shots/e02.png?v=2062ace3"><img src="canvas/shots/e02.png?v=2062ace3" width="260"></a><br><sub><b>Email: every row failed</b>. Never “Congratulations”</sub></td><td valign="top" width="33%"><a href="canvas/shots/e03.png?v=e839d33b"><img src="canvas/shots/e03.png?v=e839d33b" width="260"></a><br><sub><b>Email: sequence import</b>. Names the sequence and the step</sub></td></tr></table>

**5.7 The file of rows not imported.**
- **What is in it:** every row the import left out, except duplicates of a row that went in. Its line count is {N}, the number on Review's link, in the bell and in the email. Blank-email rows included. A sequence import adds the prospects the step turned away (in this or another sequence, active in another sequence, bounced, unsubscribed). Over-limit lines are the last new prospects in file order, never rows already in the list.
- **Name:** `{uploaded name}-not-imported.csv` (a sequence import: `-not-added.csv`). Never doubled on a second round.
- **Columns:** `Problem`, `How to fix`, then the user's columns untouched (original order and headers), then `Row` last (the row in the user's original file as a spreadsheet shows it, header is row 1).
- `Problem` is one of the fixed names in the copy spec, the same words on every surface. `How to fix` starts with the action and names the user's column and value. Both cover the first problem found. No owner, teammate or sequence names in the file.
- **Plain text:** straight quotes and apostrophes only, no curly ones. Quote any cell with `,` `"` `;` tab or line break. UTF-8 with BOM.
- **Safe to open:** a cell starting with `=` or `@`, or with `+` or `-` not followed by a digit, gets a leading apostrophe, so a spreadsheet never runs it as a formula. Phone numbers like +1 555 stay as they are.
- **Second round:** when the uploaded file already has our three columns, the new file replaces them (never adds a second set) and keeps the original `Row`.
- **Coming back:** the upload ignores the BOM, and our three columns never count toward the 120-column or 95 MB limits. Dates and numbers as a spreadsheet saves them (for example 11/6/2026 or 1,500) are read, not rejected.
- Delete the unused reasons `NoUpdate`, `NoOverwrite`, `ProspectInCallDNC`, `ContactInDncList`.

<table><tr><td valign="top" width="33%"><a href="canvas/shots/f01.png?v=a38ccf1a"><img src="canvas/shots/f01.png?v=a38ccf1a" width="260"></a><br><sub><b>The file of rows not imported</b>. Problem, How to fix, the user’s own columns, then Row</sub></td><td valign="top" width="33%"><a href="canvas/shots/f02.png?v=25dd7c22"><img src="canvas/shots/f02.png?v=25dd7c22" width="260"></a><br><sub><b>Filtered by Problem</b>. Fix one kind at a time</sub></td></tr></table>

**5.8 Import into a sequence.** Same dialog, with these differences:
- A sequence with no steps is handled before the dialog opens, unchanged from production.
- **Map Fields** keeps production's "Import into [Step 1]" in the table footer; lowest step by default. Map Fields shows no warning when no column is mapped to Phone Number or LinkedIn Profile, even if a step needs one.
- **Review** names the step picked on Map Fields. The headline counts prospects added to the step, new plus existing ("3,640 prospects will be added to Step 1"). "New prospects" reads "Added to Step {k}.", with "{d} are blocked by Do Not Contact." when any are ({d} is inside the count: production adds them to the step marked blocked, so they are never contacted; [contacts-import.service.ts L3662-L3690](https://github.com/saleshandy/saleshandy-edge/blob/3e51d4654bb0579b461b09711ee43d336503a8ae/src/contacts/services/contacts-import.service.ts#L3662-L3690)). Then "Already in your list", "Duplicates in your file", "Won't be added" (Not added: already in this or another sequence, unsubscribed or bounced before.) and "Rows with errors". The link under the table reads "Download the {N} rows not added". What a later step needs is a grey line under the table ("1,092 prospects have no phone number for the Step 3 call."); those rows still import.
- **After:** green toast "{n} added to Step {k}." ({n} = prospects added to the step); the bell and email use the same numbers and wording as the list import with the sequence named.
- **File** holds every row not added (§5.7): rows with errors, rows over the plan's limit and every prospect the step turned away. Rows a step can't work (they import) are not in it.

<table><tr><td valign="top" width="33%"><a href="canvas/shots/s01.png?v=47e09fa3"><img src="canvas/shots/s01.png?v=47e09fa3" width="260"></a><br><sub><b>Into an email step</b>. New prospects added to Step 1 with who is on Do Not Contact; who is already in the list; who is not added</sub></td><td valign="top" width="33%"><a href="canvas/shots/s02.png?v=18948cb1"><img src="canvas/shots/s02.png?v=18948cb1" width="260"></a><br><sub><b>Into a call step, some phones empty</b>. Phone mapped; a grey line under the table counts prospects without a phone</sub></td><td valign="top" width="33%"><a href="canvas/shots/s03.png?v=727e2c54"><img src="canvas/shots/s03.png?v=727e2c54" width="260"></a><br><sub><b>Into a LinkedIn step, some URLs empty</b>. A grey line under the table for missing LinkedIn URLs</sub></td></tr><tr><td valign="top" width="33%"><a href="canvas/shots/s05.png?v=e0d6aee5"><img src="canvas/shots/s05.png?v=e0d6aee5" width="260"></a><br><sub><b>After a sequence import</b>. New rows tinted blue for a few seconds; a green toast says only what was added</sub></td><td valign="top" width="33%"><a href="canvas/shots/s06.png?v=a11c92f7"><img src="canvas/shots/s06.png?v=a11c92f7" width="260"></a><br><sub><b>Notifications after a sequence import</b>. As production today, with the sequence named</sub></td></tr></table>

**5.9 Bringing a file back.** A file with our three columns (`Problem`, `How to fix`, `Row`) is a file of rows not imported: Map Fields opens with the mapping of the import it came from, says "Mapping restored" in one line with a way to clear it, and sets our three columns to Don't import. Map Fields is not skipped. Any other file maps as production does.

<table><tr><td valign="top" width="33%"><a href="canvas/shots/m03.png?v=f441e765"><img src="canvas/shots/m03.png?v=f441e765" width="260"></a><br><sub><b>Fixed file brought back</b>. Mapping restored from the import it came from; our three columns set to Don’t import</sub></td></tr></table>

### Acceptance criteria

| ID | Case | Expected | P |
|---|---|---|---|
| A1 | Upload each of the 11 rejected file kinds in COPY.md §5.1 | The drop zone shows the error icon, the file name, its §5.1 title, the fix and Try again; no row total, header name or column letter appears; the zone accepts the next file and the alert is replaced by its result; Next disabled; no toast | P0 |
| A1b | Account with no prospects left on the plan; upload any file | The drop zone shows "Your plan's prospect limit is reached" and Upgrade plan, which has focus; no Try again; Next disabled; nothing reaches Map Fields | P0 |
| A2 | No column mapped to Email; a file with no email column | §5.2 one-line red message; Next disabled | P0 |
| A3 | 4,000 rows: 220 no @, 40 blank, 20 two emails, 160 existing, 20 repeated | Review table: headline "3,540 new prospects will be added", "4,000 rows in your file"; rows New prospects 3,540, Already in your list 160 with its select, Duplicates in your file 20, Rows with errors 280; the rows add up to 4,000; under the table "Download the 280 rows not imported"; no per-error breakdown on Review; button "Import 3,540 new prospects" | P0 |
| A4 | A3, each option picked on Review | The select beside "Already in your list" shows that option's words; Review updates in place with no new check; 3 of the 160 read back in the list match it | P0 |
| A5 | Download from A3 | `prospects-q3-outbound-not-imported.csv`; 280 lines; header `Problem,How to fix,` + original headers + `,Row`; only the fixed names; blank-email rows present; Row matches Excel; no curly quotes; a cell starting `=SUM(` opens as text | P0 |
| A6 | Open A5 in LibreOffice with tab, `;` and `,` separators | Every row has the same column count | P0 |
| A7 | Upload A5 back after saving it in Excel, import under a plan limit, download again | Accepted (BOM ignored, our columns outside the limits, Excel dates and numbers read); mapping restored; one set of our columns; original Row kept; name not doubled | P0 |
| A8 | Room for 2,500; A3's file | Review: Over your plan's limit 1,040 with Upgrade plan, Rows with errors 280, under the table "Download the 1,320 rows not imported". Import: 2,500 new prospects; toast "2,500 added, 160 updated."; bell "4,000 rows: 2,500 added, 160 updated, 1,320 not imported and 20 duplicates skipped" with Download rows not imported; the file has 1,320 lines, 1,040 of them "Over your plan's limit", new prospects only, numbers within the file | P1 |
| A9 | Import fails | Dialog stays on Review, file and mapping kept, production's "Oops!" notification | P0 |
| A9b | Upload a file while your previous import is still running | The drop zone shows "Your previous import is still running" and Try again; Next disabled; a teammate's running import does not block you | P0 |
| A10 | Every row fails | Headline "None of the {rows} rows can be imported"; primary "Download {rows} rows", Upload fixed file on the left; dominant-reason hint over 50% | P1 |
| A11 | Credits short | The credits line under Verify emails after import shows credits needed and held, in amber, with Add credits; Import disabled until unticked or topped up; "Change the 15 days" stays | P1 |
| A12 | Force a batch to fail mid-import | Its rows in the file as "Didn't finish"; toast, bell and email count them | P0, **sign off by name: Rajat** |
| A13 | A3 imported; then a sequence import of the same file | List: toast "3,540 added, 160 updated."; bell "4,000 rows: 3,540 added, 160 updated, 280 not imported and 20 duplicates skipped"; email "3,540 prospects added" / "160 updated" / "280 not imported". Sequence: Review 3,640 + 20 duplicates + 60 won't be added + 280 rows with errors = 4,000, link "Download the 340 rows not added"; toast "3,640 added to Step {k}."; bell "4,000 rows: 3,640 added to Step {k}, 340 not added and 20 duplicates skipped"; the file `-not-added.csv` has 340 lines. Review, bell and email show the same {N}; the toast is green and closes on its own | P1 |
| A14 | Sequence import: same sequence, other sequence, bounced, unsubscribed | All four counted on Review under Won't be added and all four in the file, each with its own Problem name; no sequence or owner names in the file | P1 |
| A15 | Email for a partial and a fully failed import | Real counts; never "Congratulations" | P1 |
| A16 | Keyboard only through the wizard | §7 rules hold; failures and the finished toast are announced | P1 |
| A17 | 390px wide | Map rows stack; no sideways scroll; footer buttons full width, primary last; toast never covers the footer | P1 |
| A18 | Every footer at 1440px | Gray secondary left of primary, 16px apart; Back on Map and Review, Cancel on Upload | P2 |
| A19 | Map a column to Email, then open another column's picker | Email isn't offered | P1 |
| A20 | Sequence import with a call and a LinkedIn step, no phone or LinkedIn column | Map Fields shows no warning; Next stays enabled; Review shows no unmapped-field line | P1 |
| A21 | Sequence import, prospects in another sequence, admin setting off | Counted on Review before Import; "In another sequence" in the file; toast counts only those added | P0 |
| A22 | Upload the fixed file from A5 | Map Fields opens with "Mapping restored", every column as in A3, our three columns Don't import | P1 |
| A23 | Upload a valid 6-column and an 18-column file | One file line, then the first 3 rows under the file's headers as read; "First 3 of {rows} rows" sits under the file name; long values truncate with the full value on hover; the wider table scrolls sideways; nothing under the table | P1 |
| A24 | Map a file whose first rows hold a 70-character company name and a 120-character note | Every column row stays one line; long values end in "…", values of 14 characters or fewer are whole; hovering a value shows it in full | P2 |
| A25 | Import finishes while the user is on the list it went into | New prospects appear first without a reload; the screen shows the list was just updated | P1 |
| A26 | Sequence import where some prospects are on the sequence's or the account's Do Not Contact list | Review headline counts them (they are added to the step); the card's "Added to Step" note says "{d} blocked by Do Not Contact"; none of them is contacted | P1 |

## 6. Reconciliation with existing behaviour

| Path | Today | After |
|---|---|---|
| CRM list › Import CSV (`/contacts/import-async`) | Two-column report | This PRD |
| Sequence › Import via CSV (`/contacts/sequence-async/:stepId`) | Same report, picker on Map Fields | This PRD, §5.8 |
| Public API import | 7 reasons have no status code; `status` comes back undefined ([gateway](https://github.com/saleshandy/saleshandy-open-api-gateway/blob/3561cf80b480bb48cf0670c22a9c7f977012a4fc/src/common/enums/prospect-import-failed-reason.ts#L1)) | Add the missing codes; copy out of scope |
| Lead Finder bulk add | Shares the import service | Must not change |

- **Overwrite** writes only fields the prospect already has; production's description says so and stays verbatim. No behaviour change.

## 7. Cross-cutting

| Rule | |
|---|---|
| No "Congratulations" after import. On Review, the card's badge is green whenever something will be added or updated, amber when the plan is full, nothing can be added or updated, or the import failed | Release blocker |
| No "Oops!", raw server text or JSON anywhere in the flow | Release blocker |
| One name per error, same words on every surface | Release blocker |
| Footer as production's import dialog: 20/24 padding, 16px gap, link left, gray secondary then primary right; full width below 720px | |
| Dialog semantics, Tab trapped, page behind not reachable by keyboard or screen reader, Esc closes a list then the dialog, focus back on the control that opened it, focus kept on re-render, failures `role="alert"` (a rejected file puts focus on Try again; a failed import on Import), each field picker named "Field for {column}: {field}", Email's required mark also in words, the verification checkbox named by its action only with the hint as its description, text fields with a visible focus ring, checking progress and the Review result announced, the finished toast announced | |
| A disabled Import or Next stays reachable by keyboard and is described by the line that says why (credits, no email mapped). Each field picker is named with its column. Text links have a hit area at least 24px high | |
| Contrast at least 4.5:1; no functional text under 11px | |
| Upgrade plan and Add credits open Billing and the credits checkout. "Change the 15 days" opens Smart Verification in settings (account owner and admins only) | |
| Colour: red for rows with errors and failed imports; amber for needs attention when nothing in the file is wrong (plan limit, credits); grey for what needs nothing from the user (step needs, prospects not added to a step); blue for the one action left | |
| No "Saleshandy" in any message (white-label) | |

At 390px:

<table><tr><td valign="top" width="33%"><a href="canvas/shots/p01.png?v=9f3c6557"><img src="canvas/shots/p01.png?v=9f3c6557" width="260"></a><br><sub><b>Rejected file</b>. Error inside the drop zone, full width</sub></td><td valign="top" width="33%"><a href="canvas/shots/p02.png?v=83cf7cb1"><img src="canvas/shots/p02.png?v=83cf7cb1" width="260"></a><br><sub><b>Map Fields</b>. Rows stack; picker under each column name</sub></td><td valign="top" width="33%"><a href="canvas/shots/p03.png?v=069e3555"><img src="canvas/shots/p03.png?v=069e3555" width="260"></a><br><sub><b>Review</b>. Each row stacks: label and count on one line, what happens below; the footer stays at the bottom with full-width buttons</sub></td></tr><tr><td valign="top" width="33%"><a href="canvas/shots/p04.png?v=30e20c99"><img src="canvas/shots/p04.png?v=30e20c99" width="260"></a><br><sub><b>Sequence Review</b>. The table at phone width; each count stays on its row’s first line</sub></td><td valign="top" width="33%"><a href="canvas/shots/p05.png?v=ca4791fb"><img src="canvas/shots/p05.png?v=ca4791fb" width="260"></a><br><sub><b>After import</b>. Green toast; new rows tinted blue for a few seconds</sub></td></tr></table>

## 8. Implementation notes

- **Pre-import check:** row checks plus existing-prospect and sequence-membership lookups over the whole file. **Resolve before estimation:** time on 100,000 rows.
- **Failed-row storage:** one entry per source row with its number and cells, replacing one per (reason, email) via `$addToSet` ([L6717](https://github.com/saleshandy/saleshandy-background-jobs/blob/7d18274f935ac261db9fa538aa3afe3d72d6894c/src/contacts/services/contacts-import.service.ts#L6717)). **Resolve before estimation:** size at 100,000 rows of 120 columns.
- **Mapping restore:** each import already keeps its mapping; the file of rows not imported needs a way back to the import it came from.
- **List refresh:** the polling that drives the progress card already knows when the import finishes; refetch the open list then.
- **Busy check on Review** needs "is an import running for this user".
- **Upload checks move to the browser:** mixed separators and a leading empty line are read from the header line the browser already parses ([pre-select.tsx L61](https://github.com/saleshandy/saleshandy-webui/blob/f9425f234ef9f23a3d1fe9a1bfd7b326b61b1ae5/src/components/sequence/components/sequence-single-content/components/sequence-single-contacts/components/select-file/components/pre-select/pre-select.tsx#L61)); not UTF-8 reuses the existing `is-utf8-file` util. The server keeps its checks as a backstop.

## 9. Measurement

**Never log** emails, cell values or file names; counts and error names only. Events ship with the feature.

| Event | Fires when | Key properties |
|---|---|---|
| `csv_import_step_viewed` | Each step opens | `step`, `path` |
| `csv_import_file_rejected` | Upload rejects | `reason` |
| `csv_import_blocked` | Next or Import disabled with a message | `reason` |
| `csv_import_reviewed` | Review shown | `new`, `existing`, `to_fix`, `reasons`, `after_import` |
| `csv_import_failed` | Import press fails | `reason` |
| `csv_import_completed` | Job finishes | `total_rows`, `added`, `updated`, `not_imported`, `reasons`, `path` |
| `csv_import_report_downloaded` | Any download | `rows`, `from` |
| `csv_import_reuploaded` | A file with our columns comes back | `mapping_restored`, `round` |

- **Most important signal:** fix loop closed, imports with rows not imported followed by a re-upload of that file within 7 days. Target set at day 14 (no baseline).
- **Guardrails:** Checking median over 30 s for files under 10,000 rows (target, Rajat to confirm): rethink the pre-import check before release. Any import whose `not_imported` exceeds its file's lines: stop and fix.

## Appendix

- [Prototype](https://product-team-sh.github.io/prd-prospect-csv-import/prototype/): the intro card picks list or sequence import; the Account menu switches failure states; "Other rejected files" on Upload holds the rest of §5.1.
- [Every screen](https://product-team-sh.github.io/prd-prospect-csv-import/canvas/): 61 states captured from the prototype.
- [COPY.md](COPY.md): every string, the file rules and all 15 errors with their code sites.
