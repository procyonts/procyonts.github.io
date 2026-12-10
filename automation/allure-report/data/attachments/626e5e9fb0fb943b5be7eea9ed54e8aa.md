# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: settings/signed-in/bulk-upload-candidates.spec.ts >> parsed batch >> TC_SET_BUR_007 Review / edit a parsed candidate
- Location: tests/settings/signed-in/bulk-upload-candidates.spec.ts:190:3

# Error details

```
Error: the parsed candidate can be saved (OBS-128: 'Validation Error' with no field marked)

expect(locator).toBeHidden() failed

Locator:  getByRole('dialog', { name: 'Review Candidate' })
Expected: hidden
Received: visible
Timeout:  10000ms

Call log:
  - the parsed candidate can be saved (OBS-128: 'Validation Error' with no field marked) getByRole('dialog', { name: 'Review Candidate' }) with timeout 10000ms
  - waiting for getByRole('dialog', { name: 'Review Candidate' })
    23 × locator resolved to <div role="dialog" tabindex="-1" id="radix-:r0:" data-state="open" aria-labelledby="radix-:r1:" aria-describedby="radix-:r2:" class="fixed left-[50%] top-[50%] z-50 max-w-lg translate-x-[-50%] translate-y-[-50%] bg-background duration-200 data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0 data-[state=closed]:zoom-out-95 data-[state=open]:zoom-in-95 data-[state=closed]:slide-out-to-left-1/2 data-[state=closed]:slide-out-to-top-[48%…>…</div>
       - unexpected value "visible"

```

```yaml
- dialog "Review Candidate":
  - heading "Review Candidate" [level=2]
  - paragraph: Edit any field below — nothing is created until you submit the whole batch.
  - heading "Personal Info" [level=3]
  - text: Candidate Name *
  - textbox "Candidate Name *":
    - /placeholder: e.g., John Smith
    - text: QA-Auto Resume 737206
  - text: Email ID *
  - textbox "Email ID *":
    - /placeholder: john@gmail.com
    - text: qa-auto-resume-a-737206@mailinator.com
  - text: Phone Number *
  - combobox
  - textbox "00000 00000": "9845017206"
  - text: Applicant Status
  - combobox "Applicant Status"
  - text: Country
  - combobox "Country"
  - text: State
  - combobox "State"
  - text: City
  - textbox "City":
    - /placeholder: Enter City
    - text: Chennai
  - heading "Professional" [level=3]
  - text: Total Experience
  - textbox "Total Experience":
    - /placeholder: e.g., 5 or 5.05 (years.months)
    - text: "4.04"
  - heading "Experience 1" [level=4]
  - button "Remove Experience"
  - text: Job Title
  - textbox "Job Title":
    - /placeholder: e.g., Software Developer
    - text: Software Engineer
  - text: Company Name
  - textbox "Company Name":
    - /placeholder: e.g., Google, Microsoft
    - text: Infosys Ltd
  - text: Start Date
  - textbox "Start Date":
    - /placeholder: MMM-YYYY
    - text: Jan-2020
  - button
  - textbox "Select month": 2020-01
  - img "calendar"
  - text: End Date
  - textbox "End Date" [disabled]:
    - /placeholder: MMM-YYYY
  - button [disabled]
  - textbox "Select month" [disabled]
  - img "calendar"
  - checkbox "Mark as current role" [checked]
  - text: Mark as current role Add Experience
  - button
  - heading "Compensation" [level=3]
  - text: Compensation Amount
  - textbox "Compensation Amount":
    - /placeholder: e.g., 5,00,000
  - text: Currency
  - combobox "Currency"
  - text: Compensation Type
  - combobox "Compensation Type"
  - text: Notice Period
  - combobox "Notice Period"
  - text: LinkedIn Profile
  - textbox "LinkedIn Profile":
    - /placeholder: https://linkedin.com/in/...
  - text: Portfolio/Website
  - textbox "Portfolio/Website":
    - /placeholder: https://portfolio.com
  - text: Current Industry
  - combobox "Current Industry"
  - heading "Education" [level=3]
  - heading "Education 1" [level=4]
  - button "Remove Education"
  - text: Degree
  - textbox "Degree":
    - /placeholder: e.g. Bachelor of Technology
    - text: Bachelor of Engineering in Computer Science
  - text: Institution
  - textbox "Institution":
    - /placeholder: Add Institution
    - text: Anna University
  - text: Start Date
  - textbox "Start Date":
    - /placeholder: MMM-YYYY
    - text: Jan-2015
  - button
  - textbox "Select month": 2015-01
  - img "calendar"
  - text: End Date
  - textbox "End Date":
    - /placeholder: MMM-YYYY
    - text: Jan-2019
  - button
  - textbox "Select month": 2019-01
  - img "calendar"
  - checkbox "Mark as current course"
  - text: Mark as current course Add Education
  - button
  - heading "Projects" [level=3]
  - heading "Project 1" [level=4]
  - button "Remove Project"
  - text: Company Name
  - textbox "Company Name":
    - /placeholder: e.g., Tesla, Amazon
  - text: Project Description
  - textbox "Project Description":
    - /placeholder: Describe the project goal, scope and impact
  - text: Your Responsibilities
  - textbox "Your Responsibilities":
    - /placeholder: Your primary role and tasks in the project
  - text: Technologies Used
  - textbox "e.g., React, Node.js"
  - button
  - text: Add Project
  - button
  - heading "Additional" [level=3]
  - text: Source
  - combobox "Source"
  - text: Primary Skills
  - textbox "e.g., React, Java"
  - button
  - text: Java
  - img
  - text: Spring Boot
  - img
  - text: SQL
  - img
  - text: Docker
  - img
  - text: Secondary Skills
  - textbox "e.g., SQL, Docker"
  - button
  - text: Certifications
  - textbox "e.g., AWS Certified Developer"
  - button
  - text: Achievements
  - textbox "Achievements":
    - /placeholder: Add any additional notes or achievements
  - text: Resume Document
  - button "Choose File"
  - img
  - heading "Upload Resume" [level=4]
  - paragraph: Drag & drop or browse file
  - text: PDF, DOC, DOCX only • Max 5 MB • Single file
  - button "Cancel"
  - button "Save"
  - button "Close"
```

# Test source

```ts
  103 |   await expect(d).toBeHidden();
  104 | });
  105 | 
  106 | test("TC_SET_BUR_003 Invalid and oversized files", async ({ page }) => {
  107 |   await openCandidatesTab(page);
  108 |   await fileInput(page).setInputFiles([
  109 |     { name: "photo.png", mimeType: "image/png", buffer: Buffer.from("png") },
  110 |     { name: "notes.txt", mimeType: "text/plain", buffer: Buffer.from("txt") },
  111 |     pdf("big.pdf", Buffer.concat([BLANK_PDF, Buffer.alloc(6 * 1024 * 1024, 0x20)])),
  112 |   ]);
  113 |   await expect(sizeAlert(page)).toContainText("Invalid files (only PDF/DOC/DOCX): 2.");
  114 |   await expect(sizeAlert(page)).toContainText("Oversized files (max 5MB): 1.");
  115 |   await expect(selectedList(page), "nothing added").toHaveCount(0);
  116 |   await expect(processBtn(page)).toBeDisabled();
  117 | });
  118 | 
  119 | test("TC_SET_BUR_004 Same file added twice", async ({ page }) => {
  120 |   await openCandidatesTab(page);
  121 |   const file = pdf("qa-same.pdf", resumePdf(A));
  122 |   await fileInput(page).setInputFiles(file);
  123 |   await fileInput(page).setInputFiles(file);
  124 |   await expect(selectedList(page)).toHaveText("1 file selected");
  125 |   await expect(processBtn(page)).toHaveText(/Process 1 Resume/);
  126 | });
  127 | 
  128 | test("TC_SET_BUR_005 Remove files / Clear all", async ({ page }) => {
  129 |   await openCandidatesTab(page);
  130 |   await fileInput(page).setInputFiles([pdf("qa-one.pdf", resumePdf(A)), pdf("qa-two.pdf", resumePdf(C)), { name: "qa-three.docx", mimeType: DOCX, buffer: resumeDocx(B) }]);
  131 |   await expect(selectedList(page)).toHaveText("3 files selected");
  132 |   const item = main(page).getByText("qa-two.pdf", { exact: true });
  133 |   await item.locator("xpath=..").getByRole("button").click();
  134 |   await expect(selectedList(page)).toHaveText("2 files selected");
  135 |   await expect(item).toHaveCount(0);
  136 |   await main(page).getByRole("button", { name: "Clear all" }).click();
  137 |   await expect(selectedList(page)).toHaveCount(0);
  138 |   await expect(processBtn(page)).toBeDisabled();
  139 | });
  140 | 
  141 | // ---------- one parsed batch shared by BUR_006–012 (4 resume parses; 1 with RESUME_BATCH=single) ----------
  142 | test.describe("parsed batch", () => {
  143 |   test.describe.configure({ mode: "serial" });
  144 |   let page: Page;
  145 |   let usedBefore = 0;
  146 |   let renamed = false; // set by BUR_007 when the edited name was saved
  147 | 
  148 |   test.beforeAll(async ({ browser }: { browser: Browser }) => {
  149 |     const ctx = await browser.newContext({ storageState: ADMIN_STATE });
  150 |     page = await ctx.newPage();
  151 |     const api = await XatsApi.fromState(ADMIN_STATE);
  152 |     if (!SINGLE) await api.createCandidate({ name: `${NAME_PREFIX} Existing ${n}`, email: C.email }); // C's email already taken
  153 |     await api.dispose();
  154 |   });
  155 |   test.afterAll(async () => {
  156 |     await page?.context().close();
  157 |   });
  158 | 
  159 |   test("TC_SET_BUR_006 Upload and parse resumes", async () => {
  160 |     test.setTimeout(240_000);
  161 |     await openCandidatesTab(page);
  162 |     usedBefore = await parsesUsed(page);
  163 |     await fileInput(page).setInputFiles(SINGLE ? [pdf(FILES.A, resumePdf(A))] : [
  164 |       pdf(FILES.A, resumePdf(A)),
  165 |       { name: FILES.B, mimeType: DOCX, buffer: resumeDocx(B) },
  166 |       pdf(FILES.C, resumePdf(C)),
  167 |       pdf(FILES.D, BLANK_PDF),
  168 |     ]);
  169 |     await expect(processBtn(page)).toHaveText(SINGLE ? /Process 1 Resume/ : /Process 4 Resumes/);
  170 |     await processBtn(page).click();
  171 |     await expect(main(page).getByText(/Processing Resumes\.\.\.|^Parsing complete/).first()).toBeVisible({ timeout: 30_000 });
  172 |     const done = main(page).getByText(/^Parsing complete:/);
  173 |     await expect(done).toBeVisible({ timeout: 200_000 });
  174 |     await expect(done, "resumes are parsed (OBS-126: QA fails every file with gaierror)")
  175 |       .toContainText(SINGLE ? "1 parsed, 0 failed." : "3 parsed, 1 failed. Review each candidate below before submitting.");
  176 |     for (const f of SINGLE ? [FILES.A] : [FILES.A, FILES.B, FILES.C]) await expect(resultRow(page, f)).toContainText(/Ready to review|Missing info/);
  177 |     await expect(resultRow(page, FILES.A)).toContainText(A.name);
  178 |     if (!SINGLE) await expect(resultRow(page, FILES.B), "DOCX resume is parsed").toContainText(B.name);
  179 |     await expect.poll(async () => { await page.reload(); await expect(quotaLine(page)).toBeVisible(); return parsesUsed(page); },
  180 |       { message: "'Resume parses this month' goes up", timeout: 30_000 }).toBeGreaterThan(usedBefore);
  181 |   });
  182 | 
  183 |   test("TC_SET_BUR_011 Unreadable / encrypted resume", async () => {
  184 |     needsFullBatch();
  185 |     await expect(resultRow(page, FILES.D)).toContainText("Failed");
  186 |     const text = (await resultRow(page, FILES.D).innerText()).replace(/\s+/g, " ");
  187 |     expect(text.replace(FILES.D, "").replace(/Failed/, "").trim().length, `a reason is shown: "${text}"`).toBeGreaterThan(3);
  188 |   });
  189 | 
  190 |   test("TC_SET_BUR_007 Review / edit a parsed candidate", async () => {
  191 |     // Known issue: Save is refused, so this is expected to fail and the batch carries on to BUR_009.
  192 |     // When OBS-128 is fixed the run reports "Known issue no longer reproduces" — then remove this line.
  193 |     test.fail(true, "OBS-128: Review / edit Save refused with 'Validation Error', no field marked");
  194 |     await resultRow(page, FILES.A).getByRole("button", { name: "Review / edit" }).click();
  195 |     const d = page.getByRole("dialog", { name: "Review Candidate" });
  196 |     await expect(d).toBeVisible();
  197 |     const fullName = d.getByRole("textbox", { name: /Candidate Name/i }).first();
  198 |     await expect(fullName).toHaveValue(A.name);
  199 |     await expect(d.getByRole("textbox", { name: /Email ID/i }).first()).toHaveValue(A.email);
  200 |     await fullName.fill(RENAMED);
  201 |     await d.getByRole("button", { name: "Save", exact: true }).click();
  202 |     // Soft, so BUR_009 can still submit this row: if Save is refused the dialog is cancelled instead.
> 203 |     await expect.soft(d, "the parsed candidate can be saved (OBS-128: 'Validation Error' with no field marked)").toBeHidden({ timeout: 10_000 });
      |                                                                                                                  ^ Error: the parsed candidate can be saved (OBS-128: 'Validation Error' with no field marked)
  204 |     if (await d.isVisible()) {
  205 |       await d.getByRole("button", { name: "Cancel" }).click();
  206 |       await expect(d).toBeHidden();
  207 |       return;
  208 |     }
  209 |     renamed = true;
  210 |     await expect(resultRow(page, FILES.A)).toContainText(RENAMED);
  211 |     await expect(resultRow(page, FILES.A)).toContainText("Ready to review");
  212 |   });
  213 | 
  214 |   test("TC_SET_BUR_009 Submit All creates candidates", async ({ api }) => {
  215 |     test.setTimeout(120_000);
  216 |     await main(page).getByRole("button", { name: "Submit All" }).click();
  217 |     await expect(resultRow(page, FILES.A)).toContainText("Created", { timeout: 60_000 });
  218 |     await expect(resultRow(page, FILES.A)).not.toContainText("Resume not attached", { timeout: 30_000 });
  219 |     const c = (await api.findCandidates(A.email)).find((x) => x.email === A.email);
  220 |     expect(c, "candidate exists").toBeTruthy();
  221 |     expect(c.candidate_name, renamed ? "the edited name is saved" : "the parsed name is saved").toBe(renamed ? RENAMED : A.name);
  222 |   });
  223 | 
  224 |   test("TC_SET_BUR_008 Missing mandatory info", async ({ api }) => {
  225 |     needsFullBatch();
  226 |     await expect(resultRow(page, FILES.B)).toContainText("Missing info");
  227 |     await expect(resultRow(page, FILES.B)).toContainText(/Missing: .*phone/);
  228 |     expect((await api.findCandidates(B.email)).some((x) => x.email === B.email), "not created").toBe(false);
  229 |   });
  230 | 
  231 |   test("TC_SET_BUR_010 Candidate already exists", async ({ api }) => {
  232 |     needsFullBatch();
  233 |     await expect(resultRow(page, FILES.C)).toContainText("Failed", { timeout: 30_000 });
  234 |     const text = (await resultRow(page, FILES.C).innerText()).replace(/\s+/g, " ");
  235 |     expect(text, "a clear duplicate message").toMatch(/exist|duplicate|already/i);
  236 |     expect((await api.findCandidates(C.email)).filter((x) => x.email === C.email), "no second candidate").toHaveLength(1);
  237 |   });
  238 | 
  239 |   test("TC_SET_BUR_012 Remove a row before submitting", async ({ api }) => {
  240 |     needsFullBatch();
  241 |     await resultRow(page, FILES.B).getByRole("button", { name: "Remove from list" }).click();
  242 |     await expect(resultRow(page, FILES.B)).toHaveCount(0);
  243 |     const submit = main(page).getByRole("button", { name: "Submit All" });
  244 |     if (await submit.isEnabled()) await submit.click(); // only C (failed) can still be submitted
  245 |     await page.waitForTimeout(2000);
  246 |     expect((await api.findCandidates(B.email)).some((x) => x.email === B.email), "removed row not created").toBe(false);
  247 |   });
  248 | });
  249 | 
```