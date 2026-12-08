# Copy spec: Prospect CSV import errors

Companion to [PRD.md](PRD.md). **See every string rendered on its surface: [copy.html](copy.html)** (built from the prototype's styles). Every string here ships as written; `{…}` are values. Section numbers match the PRD's §5. Code links: webui `f9425f2`, edge `23c74c8`, background-jobs `7d18274`.

### 5.1 Upload file

Empty drop zone: "Drag & drop your CSV with prospect details, or [choose a file]", then in grey "CSV, up to 100,000 rows and 95 MB".

A rejected file: the error shows inside the drop zone, centred. Error icon (red, in a soft red circle), the file name in grey, the **title**, one sentence on the fix, then a secondary button "Try again" (opens the file picker). The zone still takes a dropped file, so the fixed file goes straight back in. Next stays disabled. No toast and no "Oops!" anywhere in this flow. See it: [copy.html §5.1](copy.html#s5-1).

**Only what the check knows.** Each message is limited to facts its check already has ([pre-select.tsx L41-L86](https://github.com/saleshandy/saleshandy-webui/blob/f9425f234ef9f23a3d1fe9a1bfd7b326b61b1ae5/src/components/sequence/components/sequence-single-content/components/sequence-single-contacts/components/select-file/components/pre-select/pre-select.tsx#L41-L86), [select-file.tsx L49-L95](https://github.com/saleshandy/saleshandy-webui/blob/f9425f234ef9f23a3d1fe9a1bfd7b326b61b1ae5/src/components/sequence/components/sequence-single-content/components/sequence-single-contacts/components/select-file/select-file.tsx#L49-L95)): the file name, the extension, and whether a limit was crossed. No row totals (parsing stops at the limit), no header names or column positions (the duplicate and blank checks return yes or no).

| State | Check knows | Title | Fix |
|---|---|---|---|
| Accepted | Rows and columns parsed | {file}, then "First 3 of {rows} rows · {columns} columns"; 3 rows or fewer: "{rows} rows · {columns} columns" ("1 row"). No caption under the preview; a wider table just scrolls sideways | |
| Excel file | Extension .xlsx or .xls | Excel files can't be imported | In Excel, choose **File › Save As** and pick **CSV UTF-8 (Comma delimited)**. |
| Other type, or no extension | Any other extension | This file type can't be imported | Only CSV files can be imported. Save or export it as a CSV. |
| Too large | Over 95 MB | This file is over 95 MB | Split it into smaller files, or remove columns you don't need. |
| Too many rows | Past 100,000 rows (no total) | This file has more than 100,000 rows | Split it into files of 100,000 rows or fewer, and upload them one at a time. |
| Too many columns | Over 120 columns | This file has more than 120 columns | Remove the columns you don't need. |
| No prospects | No data row | This file has no prospects | It has column names but no rows. Add the prospects under the header row. |
| Repeated column names | Two or more headers match (yes or no) | Some columns have the same name | Rename or delete the repeated columns. |
| Columns with no name | Two or more blank headers (yes or no) | Some columns have no name | Every column needs a name in the first row. Name the empty ones, or delete those columns. |
| Mixed separators | Header uses more than one of `, ; | tab` (moves from the server, [edge L1380](https://github.com/saleshandy/saleshandy-edge/blob/23c74c892b99392f27f5fb81bd5e3d610d1f4c11/src/common/response/messages/api-errors.ts#L1380-L1382)) | The header row mixes separators | Use one separator throughout, or put quotes around headers that contain a comma. |
| Not UTF-8 | Unreadable bytes (existing `is-utf8-file` util) | This file isn't saved as UTF-8 | In Excel, choose **File › Save As** and pick **CSV UTF-8 (Comma delimited)**. |
| Unreadable | Browser read error | We couldn't read this file | If it's open in Excel or still syncing, close it or wait, then try again. |
| Previous import still running | This user's last import hasn't finished (one per user at a time, as production) | Your previous import is still running | Upload this file again once it finishes. |
| Prospect limit reached | No prospects left on the plan (account usage, not the file) | Your plan's prospect limit is reached | All {limit} prospects your plan allows are in use. Button: primary "Upgrade plan" in place of Try again |

Every check that today runs only after Import (duplicate headers, mixed separators, leading empty line, upper-case `.CSV`) runs here, so Import never fails for a reason the file already showed.

### 5.2 Map Fields

- Email row marked with a red *. Row look as production: neutral selects, no row tint. Header "Fields from file", "Sample", "Field" (left edge of the selects).
- No line about matched columns. A column with no field yet shows production's grey "Select Field" placeholder; no highlight.
- No column mapped to Email: "Map a column to Email to continue." Red, one line. Next disabled. No email-like column at all: "This file has no email column. Add one, or choose another file." Red, one line, Next disabled.
- **Table footer:** a sequence import has "Import into [Step 1]" in a footer row; a list import has none. "Already in your list" is chosen on Review (§ Review), not here.
- An undecided column shows "Select Field"; one set aside shows "Don't import".
- Header band, sentence case: "Fields from file", "Sample", "Field". Cross inside a mapped field's select: aria-label "Clear field for {column}".
- Field list footer: "+ Create custom field", which opens production's modal: title "Create Custom Field"; "Field Name" ("Enter Field Name", prefilled with the column name); "Field Type" (Text, Number, Long Text, Date, Dropdown, Currency); "Fallback Text (Optional)" ("Enter Fallback Text") for Text, Number, Long Text; "+ Add Option" for Dropdown; "Currency" for Currency; "Tags" ("Enter a tag"); Cancel, Save. No matches: "No field matches “{search}”."
- One column per field, as production: a field another column uses isn't offered in the list.
- Cancel, Esc or the close button keeps the mapping while the dialog's file is kept.
- Field picker: search keeps focus while typing; arrow keys move through options; Enter on the search picks the first match; Esc closes the list.

### 5.3 Checking

Inside the summary card the result lands in: badge spinner, "Reviewing rows", "{done} of {rows} rows", a spinner where each count will appear. Footer: Cancel, and Import disabled.

### 5.4 Review and Import

One table of every row in the file, then one download line under it, then Tags and Verification. Above the table: the headline (15px, semibold) and "{rows} rows in your file" on the right. Columns "Rows", "Count", "What happens". A row with a count of 0 is left out.

| Element | Copy |
|---|---|
| Headline | {n} new prospects will be added. None new: "No new prospects will be added". Plan full: "No new prospects can be added". Every row fails: "None of the {rows} rows can be imported" |
| Table rows | "New prospects" {n}: Added to your list. "Already in your list" {e}: its select. "Over your plan's limit" {o}: Not imported. [Upgrade plan] to add them. "Duplicates in your file" {d}: Skipped. The first row with each email is kept. "Rows with errors" {f}, red: Not imported: missing or invalid email. |
| "Already in your list" choice (Review, list import) | Production's Select between the label and the count, shown only when the count is above 0. Options named by outcome, each one's text under its name: "Fill empty fields" (Empty fields take your file's value. Filled fields stay as they are.), "Replace with your file" (Every field takes your file's value. A blank cell clears it.), "Update fields that have a value" (Fields with a value take your file's value. Empty fields stay empty.), "Leave unchanged" (Nothing changes for these prospects.). Default the first. Production's labels for reference ([conflict-action.ts](https://github.com/saleshandy/saleshandy-webui/blob/f9425f234ef9f23a3d1fe9a1bfd7b326b61b1ae5/src/components/sequence/components/sequence-single-content/components/sequence-single-contacts/components/map-fields/conflict-action.ts)): Add Missing Fields, Update All Fields, Overwrite, Skip Existing Prospects. "Replace with your file" adds a grey note after the select: "A blank cell clears the field." |
| "Already in your list" choice (Review, sequence import) | When any are in the list: first row of the options block, label "Already in your list", the same select and notes, above Tags |
| Repeats | Repeats are rows with the same email (case and spaces ignored); the first is imported. If that email is invalid, every copy is a row to fix |
| Clean file | Card with one row, "New prospects" {n}. No problem lines |
| Download line (under the table) | [Download the {N} rows not imported] to see why and fix what you can. {N} = rows with errors + over your plan's limit (a sequence import adds Won't be added and says "not added"). The only download on Review; the table rows carry none. The per-error breakdown is not on Review; it is in the file |
| Over your plan's limit (table row) | "Over your plan's limit" {over}: Not imported. [Upgrade plan] to add them. No separate amber line |
| Plan full | Headline "No new prospects can be added"; the card row "Over your plan's limit" carries [Upgrade plan]. Tags and Verification hidden. Button "Update {n} prospects"; disabled when nothing can be updated. Badge green while rows already in the list can be updated, amber when nothing can be |
| Every row fails | Headline "None of the {rows} rows can be imported"; one row "Rows with errors" {rows}. When one reason covers over half, grey line under the table: "{n} of {rows} have the {short reason}, which often means the wrong column is mapped to Email." (for example "email missing @"); primary button "Change mapping", no Back, the download line stays. Otherwise Back and primary "Download {rows} rows", no download line. "Upload fixed file" on the left of the footer |
| Verification | Label "Verification". ☑ "Verify emails after import", ticked by default. Under it: "Addresses already verified in the last 15 days are skipped." [Change the 15 days]. Credits line: "Up to {n} credits. You have {have}." Unticked: "No credits will be used. You can verify these from the prospect list later." |
| Verification, credits short (amber) | "You need up to {n} credits and have {have}. Add credits, or untick this to import now and verify later." [Add credits] button. Import disabled |
| Tags | Label "Tags"; the box is always there: "Add tags". Enter or a comma adds a tag as a chip ("Add another" after the first), Backspace removes the last, a repeat is ignored |
| Buttons | "Import {n} new prospects"; "Update {n} prospects" when none are new; "Importing…" while sending |

### 5.5 After Import

| Surface | When | Copy |
|---|---|---|
| Progress card | Running, every page: production's card, unchanged ([async-progress-bar.tsx](https://github.com/saleshandy/saleshandy-webui/blob/f9425f234ef9f23a3d1fe9a1bfd7b326b61b1ae5/src/shared/components/async-progress-bar/async-progress-bar.tsx), [header.tsx L1260](https://github.com/saleshandy/saleshandy-webui/blob/f9425f234ef9f23a3d1fe9a1bfd7b326b61b1ae5/src/components/home/components/header/header.tsx#L1260)) | Importing {3.5k} Prospects · View List. **Closes when the import finishes.** Today it then says "Imported {total} Prospects", which counts failed rows as imported ([header-helper.tsx L247](https://github.com/saleshandy/saleshandy-webui/blob/f9425f234ef9f23a3d1fe9a1bfd7b326b61b1ae5/src/components/home/components/header/header-helper.tsx#L247)); the toast carries the outcome instead |
| Toast | Finished | **{added} added, {updated} updated.** (a count of 0 dropped). Sequence: **{n} added to Step {k}.** Green; closes on its own. Nothing about rows not imported: Review already showed them with their download, and the bell keeps the count |
| Toast, after a download | Download clicked | CSV downloaded. Green, short |
| Bell | Every import | Production's bell, title "Prospect import is completed", with the sentence counting rows in Review's words so it adds up to the file: "Your file {file} is imported having {rows} rows: {added} added, {updated} updated, {N} not imported and {d} duplicates skipped" (file name cut at 15 characters, values bold, a count of 0 dropped); "Download rows not imported" when {N} is not 0; "Just now"; "View List" on the right; panel header "Notifications" and "Mark all as Read" ([notification-log-templates.ts L4-L5](https://github.com/saleshandy/saleshandy-background-jobs/blob/c2c60a6ee24b9910b7aa6e67b54876bca132785c/src/notification/constants/notification-log-templates.ts#L4-L5), [notification.tsx L542-L559](https://github.com/saleshandy/saleshandy-webui/blob/f9425f234ef9f23a3d1fe9a1bfd7b326b61b1ae5/src/components/notification/notification.tsx#L542-L559)). {N} is the number on Review's download line and in the email. No second line. Changes production's log template ([notification-log-templates.ts L4-L5](https://github.com/saleshandy/saleshandy-background-jobs/blob/c2c60a6ee24b9910b7aa6e67b54876bca132785c/src/notification/constants/notification-log-templates.ts#L4-L5)) and its button label: today's "{imported} Imported and {failed} Failed" never adds up to {total}. Unread state has an accessible name, not colour alone |

All counts after import come from the import. Rows whose batch failed count as not imported and appear in the file as "Didn't finish". The bell and the email carry {N} and the download.

### 5.6 Completion email

Sender "{Brand} <no-reply@{brand domain}>", the account's white-label brand. Subject "Import finished: {file}". Body, one count per line, a line with a count of 0 dropped except the first, with Review's numbers: "{added} prospects added" / "{updated} updated" / "{N} not imported"; then the link "Download the {N} rows not imported" and "to fix what you can." No per-error breakdown; the reasons are in the file. When every row failed: "0 prospects added" / "{N} not imported". Replaces "Congratulations! Your Prospect Import is completed." for every outcome ([prospect-import.hbs L11](https://github.com/saleshandy/saleshandy-background-jobs/blob/c2c60a6ee24b9910b7aa6e67b54876bca132785c/src/app-mailer/email-templates/prospect-import.hbs#L11)). A client user's import names them and the sequence.

### 5.7 The file of rows not imported

| Rule | Requirement |
|---|---|
| Name | `{uploaded name}-not-imported.csv`; a sequence import: `{uploaded name}-not-added.csv` |
| Columns | `Problem`, `How to fix`, then every column of the uploaded file (original order and headers), then `Row` |
| `Row` | The row in the user's original file as a spreadsheet shows it: header is row 1 |
| Lines | Every row not imported except duplicates of a row that went in: rows with errors, rows over the plan's limit, and for a sequence import every prospect the step turned away (errors 13 to 17). Blank-email rows included |
| Counts | Lines equal {N}: Review's download line, the bell and the email |
| Over-limit rows | The last new prospects in file order. Never rows already in the list |
| Several problems | `Problem` and `How to fix` cover the first problem found |
| Names | No owner, teammate or sequence names anywhere in the file |
| Plain text | Straight quotes and apostrophes only. A cell with a comma, double quote, semicolon, tab or line break is quoted; inner quotes doubled. Without the semicolon rule, LibreOffice and European-locale Excel split `a@x.com; b@y.com` and shift the row |
| Formulas | A cell starting with `=` or `@`, or with `+` or `-` not followed by a digit, gets a leading `'` so a spreadsheet shows it as text. `+1 555 0100` is left alone |
| Encoding | UTF-8 with BOM |
| Second round | When the uploaded file already has `Problem`, `How to fix`, `Row`, the new file **replaces** those three columns (never adds a second set) and keeps the original `Row`. The name is never doubled |
| Coming back | The upload ignores the BOM. Our three columns never count toward the 120-column or 95 MB limits. Dates and numbers as a spreadsheet saves them (11/6/2026, 1,500) are read, not rejected |

`Problem` names are fixed text, identical in the file and wherever a reason is named. `How to fix` starts with the action. `{col}` is the user's header; `{value}` the cell.

| # | `Problem` | When | `How to fix` | Today |
|---|---|---|---|---|
| 1 | Email empty | Blank email | Add an email address in {col}, or delete the row. | Invalid Email, line dropped |
| 2 | More than one email | 2+ addresses in the cell | Keep one address in {col}. To import them all, copy the row once per address. | Invalid Email |
| 3 | Email missing @ | No @ | Change "{value}" in {col} to a full address, like name@company.com. | Invalid Email |
| 4 | Email not valid | Other email failures | Change "{value}" in {col} to a full address. Check for spaces or a missing domain. | Invalid Email |
| 5 | Not a number | Number field | Change "{value}" in {col} to digits only, like 2500. | Mismatch in custom field type |
| 6 | Amount not valid | Currency field | Change "{value}" in {col} to a plain amount, like 1500 or 1500.50, with no currency sign. | Invalid currency value |
| 7 | Date not valid | Date field | Change "{value}" in {col} to a date, like 2026-11-06. | Invalid date value |
| 8 | Not an option | Dropdown field | Change "{value}" in {col} to one of: {up to 5}, and {n} more. Or ask an admin to add it as an option. | Invalid dropdown value |
| 9 | Value too long | Over 1,000 chars (10,000 long text) | Shorten {col} to {limit} characters. It has {n}. | Field value length exceeded maximum limit |
| 10 | Owned by a teammate | Another user's prospect, sharing off | Ask an admin to share this prospect with you, or delete the row. | Prospect already present with different owner |
| 11 | Over your plan's limit | New prospect past the plan limit | Upgrade your plan, then upload this file again. | Import failed due to prospect limit reached |
| 12 | Didn't finish | Its batch crashed | Upload this file again. Nothing is wrong with this row. | **Rows vanish** |
| 13 | In another sequence | Admin setting | Add this prospect when their other sequence ends, or ask an admin to allow prospects in more than one sequence. | Prospect already present in another sequence |
| 14 | Active in another sequence | Admin setting | Add this prospect when their other sequence ends. | Prospect is active in another sequence |
| 15 | Email bounced before | Sequence import | Check the address in {col}. If it's wrong, fix it and upload this file again. | Bounced prospect |
| 16 | Already in this sequence | Sequence import | Remove this row. This prospect is already in this sequence. | Counted on Review only |
| 17 | Unsubscribed | Sequence import | Remove this row. This prospect unsubscribed and can't be added. | Counted on Review only |

Assignment sites in [contacts-import.service.ts](https://github.com/saleshandy/saleshandy-background-jobs/blob/7d18274f935ac261db9fa538aa3afe3d72d6894c/src/contacts/services/contacts-import.service.ts): repeat L2534, email L2543, field type L2551, length L2563, owner L1115, limit L1834, Skip Existing L2747, other sequence L2974, active L2924, bounced L4510, batch crash L6470. An invalid phone (imported, phone left blank) and a Do Not Contact match (enrolled, not emailed) import as today and are not in the file. "Bad prospect" is a Lead Finder reason and never appears in a CSV import's file. **Delete, never assigned:** `NoUpdate`, `NoOverwrite`, `ProspectInCallDNC`, `ContactInDncList`. `MultipleSeparator` is reachable only from a sync route the web app doesn't call.

### 5.8 Import via CSV into a sequence

Same dialog, Upload and Map Fields as the list import ([sequence path today](https://github.com/saleshandy/saleshandy-webui/blob/f9425f234ef9f23a3d1fe9a1bfd7b326b61b1ae5/src/components/sequence/shared/add-to-step-select/add-to-step-select.tsx#L13)). Differences:

| Where | Requirement |
|---|---|
| Map Fields | Production's table footer, unchanged: "Import into [Step 1 ▾]" beside "Already in your list [Fill empty fields ▾]". Default: the lowest step |
| Headline | "{n} prospects will be added to Step {k}". Counts new plus existing, because production adds existing prospects to the step under every After Import option |
| Table rows | "New prospects" {n}: Added to Step {k}. ("{d} are blocked by Do Not Contact." when any; {d} is inside {n}). "Already in your list" {e} with its select. "Duplicates in your file" {r}. "Won't be added" {w}: Not added: already in this or another sequence, unsubscribed or bounced before. "Rows with errors" {f}. Under the table: [Download the {N} rows not added] to see why and fix what you can. |
| Step needs (grey, under the table) | Only when the field is mapped but some prospects have it empty: "{n} prospects have no phone number for the Step {k} call." Same for LinkedIn: "{n} prospects have no LinkedIn URL for the Step {k} task." They still import |
| Button | "Add {n} to Step {k}" |
| Download | `{file}-not-added.csv`: every row not added (errors 1 to 17 that apply). Rows a step can't work import, so they are not in it |
| After | Toast "**{n} added to Step {k}.**", green. Bell: "Your file {file} is imported in {sequence} having {rows} rows: {n} added to Step {k}, {N} not added and {d} duplicates skipped" with "Download rows not added" (§5.5). Email subject "Import finished: {file} into {sequence}"; body "{n} prospects added to Step {k} of {sequence}" / "{N} not added", then the link "Download the {N} rows not added" and "to fix what you can." |

The admin setting is "Allow adding duplicate prospects in multiple sequences" (Settings › Admin Settings › Prospects). It only affects prospects already in the list.

### 5.9 Bringing a file back

A file with our three columns (`Problem`, `How to fix`, `Row`) is a file of rows not imported. Map Fields opens with the mapping of the import it came from:

- "Mapping restored from your import of {file}." [Clear and map again]. Grey, one line. Our three columns (`Problem`, `How to fix`, `Row`) are set to Don't import.
- Map Fields is not skipped. Any other file maps as production does.
