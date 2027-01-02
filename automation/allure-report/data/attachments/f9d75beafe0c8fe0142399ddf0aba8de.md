# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: candidates/signed-in/create.spec.ts >> Resume Parsing >> TC_CAN_RP_003 Save a parsed candidate
- Location: tests/candidates/signed-in/create.spec.ts:236:3

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: getByText(/Candidate created/).first()
Expected: visible
Timeout: 20000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" getByText(/Candidate created/).first() with timeout 20000ms
  - waiting for getByText(/Candidate created/).first()

```

```yaml
- main:
  - status
- dialog "Review Candidate":
  - img
  - heading "Review Candidate" [level=2]
  - paragraph: Confirm the details below before saving.
  - button:
    - img
  - heading "Personal Info" [level=3]
  - text: Candidate Name *
  - textbox "Candidate Name *":
    - /placeholder: e.g., John Smith
    - text: Arjun Kumar
  - text: Email ID *
  - textbox "Email ID *":
    - /placeholder: john@gmail.com
    - text: qa-auto-resume-61426917@mailinator.com
  - text: Phone Number *
  - combobox:
    - text: "+91"
    - img
  - textbox "00000 00000": "61426917"
  - paragraph: Enter 10 digits for +91
  - text: Applicant Status
  - combobox "Applicant Status":
    - text: New Lead
    - img
  - text: Country
  - combobox "Country":
    - text: India
    - img
  - text: State
  - combobox "State":
    - text: Tamil Nadu
    - img
  - text: City
  - combobox "City":
    - text: Chennai
    - img
  - heading "Professional" [level=3]
  - text: Total Experience
  - textbox "Total Experience":
    - /placeholder: e.g., 5 or 5.05 (years.months)
    - text: "6"
  - heading "Experience 1" [level=4]
  - button "Remove Experience":
    - img
  - text: Job Title
  - textbox "Job Title":
    - /placeholder: e.g., Software Developer
    - text: Senior Software Engineer
  - text: Company Name
  - textbox "Company Name":
    - /placeholder: e.g., Google, Microsoft
    - text: Infosys Ltd
  - text: Start Date
  - textbox "Start Date":
    - /placeholder: MMM-YYYY
    - text: Jan-2021
  - button:
    - img
  - textbox "Select month": 2021-01
  - img "calendar"
  - text: End Date
  - textbox "End Date" [disabled]:
    - /placeholder: MMM-YYYY
  - button [disabled]:
    - img
  - textbox "Select month" [disabled]
  - img "calendar"
  - checkbox "Mark as current role" [checked]:
    - img
  - text: Mark as current role
  - heading "Experience 2" [level=4]
  - button "Remove Experience":
    - img
  - text: Job Title
  - textbox "Job Title":
    - /placeholder: e.g., Software Developer
    - text: Software Engineer
  - text: Company Name
  - textbox "Company Name":
    - /placeholder: e.g., Google, Microsoft
    - text: Tata Consultancy Services
  - text: Start Date
  - textbox "Start Date":
    - /placeholder: MMM-YYYY
    - text: Jun-2018
  - button:
    - img
  - textbox "Select month": 2018-06
  - img "calendar"
  - text: End Date
  - textbox "End Date":
    - /placeholder: MMM-YYYY
    - text: Dec-2020
  - button:
    - img
  - textbox "Select month": 2020-12
  - img "calendar"
  - checkbox "Mark as current role"
  - text: Mark as current role Add Experience
  - button:
    - img
  - heading "Compensation" [level=3]
  - text: Compensation Amount
  - textbox "Compensation Amount":
    - /placeholder: e.g., 5,00,000
  - text: Currency
  - combobox "Currency":
    - text: INR - Indian Rupee
    - img
  - text: Compensation Type
  - combobox "Compensation Type":
    - text: Annual
    - img
  - text: Notice Period
  - combobox "Notice Period":
    - text: Select Notice Period
    - img
  - text: LinkedIn Profile
  - textbox "LinkedIn Profile":
    - /placeholder: https://linkedin.com/in/...
  - text: Portfolio/Website
  - textbox "Portfolio/Website":
    - /placeholder: https://portfolio.com
  - text: Current Industry
  - combobox "Current Industry":
    - text: Select Industry
    - img
  - heading "Education" [level=3]
  - heading "Education 1" [level=4]
  - button "Remove Education":
    - img
  - text: Degree
  - textbox "Degree":
    - /placeholder: e.g. Bachelor of Technology
    - text: Bachelor of Engineering
  - text: Institution
  - textbox "Institution":
    - /placeholder: Add Institution
    - text: Anna University
  - text: Start Date
  - textbox "Start Date":
    - /placeholder: MMM-YYYY
    - text: Jan-2014
  - button:
    - img
  - textbox "Select month": 2014-01
  - img "calendar"
  - text: End Date
  - textbox "End Date":
    - /placeholder: MMM-YYYY
    - text: Jan-2018
  - button:
    - img
  - textbox "Select month": 2018-01
  - img "calendar"
  - checkbox "Mark as current course"
  - text: Mark as current course Add Education
  - button:
    - img
  - heading "Projects" [level=3]
  - heading "Project 1" [level=4]
  - button "Remove Project":
    - img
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
  - button:
    - img
  - text: Add Project
  - button:
    - img
  - heading "Additional" [level=3]
  - text: Source
  - combobox "Source":
    - text: Select Source
    - img
  - text: Primary Skills
  - textbox "e.g., React, Java"
  - button:
    - img
  - text: Java (Expert)
  - img
  - text: Spring Boot (Expert)
  - img
  - text: SQL (Advanced)
  - img
  - text: Secondary Skills
  - textbox "e.g., SQL, Docker"
  - button:
    - img
  - text: Kafka (Intermediate)
  - img
  - text: Docker (Intermediate)
  - img
  - text: Certifications
  - textbox "e.g., AWS Certified Developer"
  - button:
    - img
  - text: Achievements
  - textbox "Achievements":
    - /placeholder: Add any additional notes or achievements
  - text: Resume Document
  - button "Choose File"
  - img
  - heading "Replace Resume" [level=4]
  - paragraph: Drag & drop or browse file
  - text: PDF, DOC, DOCX only • Max 5 MB • Single file Attached Resume
  - img
  - paragraph: qa-resume.pdf
  - paragraph: 1.54 KB • Uploaded locally
  - button:
    - img
  - button "Cancel"
  - button "Create Candidate"
```

# Test source

```ts
  158 |   test("TC_CAN_CR_010 Name and email length limits", async ({ page }) => {
  159 |     const d = await openManual(page);
  160 |     const name = d.getByRole("textbox", { name: "Candidate Name *" });
  161 |     await name.fill("A".repeat(201));
  162 |     expect((await name.inputValue()).length).toBeLessThanOrEqual(200);
  163 |   });
  164 | 
  165 |   test("TC_CAN_CR_011 Duplicate email or phone", async ({ page, api }) => {
  166 |     const d = await openManual(page);
  167 |     const dup = tmpCand("CR011");
  168 |     created.push(dup.name);
  169 |     await fillManual(page, d, { name: dup.name, email: REF_CAND.email });
  170 |     await d.getByRole("button", { name: "Create Candidate" }).click();
  171 |     await expect(page.getByText(/already exists|duplicate/i).first()).toBeVisible();
  172 |     expect(await api.candidateByName(dup.name), "no second candidate created").toBeUndefined();
  173 |   });
  174 | 
  175 |   test("TC_CAN_CR_012 Resume file rules on manual create", async ({ page }, info) => {
  176 |     // Resumes: PDF, DOC or DOCX up to 5 MB (OBS-56 fixed)
  177 |     const d = await openManual(page);
  178 |     const pick = async (kind: "huge-pdf" | "png" | "large-pdf") => {
  179 |       const chooser = page.waitForEvent("filechooser");
  180 |       await d.getByRole("button", { name: /Upload file|qa-.*\.(pdf|png)/ }).click();
  181 |       await (await chooser).setFiles(makeFile(info.outputPath("files"), kind));
  182 |     };
  183 |     await pick("huge-pdf");
  184 |     await expect(page.getByText('File "qa-huge.pdf" is too large. Maximum size is 5 MB').first(), "file over 5 MB rejected (OBS-56)").toBeVisible();
  185 |     await expect(d.getByRole("button", { name: /Upload file/ })).toBeVisible();
  186 |     await pick("png");
  187 |     await expect(
  188 |       page.getByText('File "qa-image.png" is not a supported file type. Only PDF, DOC and DOCX files are allowed.').first(),
  189 |       "PNG rejected (OBS-56)",
  190 |     ).toBeVisible();
  191 |     await expect(d.getByRole("button", { name: /Upload file/ })).toBeVisible();
  192 |     // A ~4 MB PDF is within the 5 MB limit and is accepted
  193 |     await pick("large-pdf");
  194 |     await expect(d.getByRole("button", { name: /qa-large\.pdf/ }), "~4 MB PDF accepted (OBS-56)").toBeVisible();
  195 |     await expect(page.getByText(/File "qa-large\.pdf" is (too large|not a supported)/)).toHaveCount(0);
  196 |   });
  197 | 
  198 |   test("TC_CAN_CR_013 Cancel with unsaved changes", async ({ page }) => {
  199 |     const d = await openManual(page);
  200 |     await d.getByRole("textbox", { name: "Candidate Name *" }).fill("QA Unsaved");
  201 |     await d.getByRole("button", { name: "Cancel" }).click();
  202 |     await expect(page.getByRole("heading", { name: "Unsaved Changes" })).toBeVisible();
  203 |     await page.getByRole("button", { name: "Stay on Page" }).click();
  204 |     await expect(d.getByRole("textbox", { name: "Candidate Name *" })).toHaveValue("QA Unsaved");
  205 |     await d.getByRole("button", { name: "Cancel" }).click();
  206 |     await page.getByRole("button", { name: "Proceed Anyway" }).click();
  207 |     await expect(d).toBeHidden();
  208 |   });
  209 | });
  210 | 
  211 | test.describe("Resume Parsing", () => {
  212 |   test("TC_CAN_RP_001 Upload screen", async ({ page }) => {
  213 |     const d = await openParser(page);
  214 |     await expect(d.getByText("Drag & drop resume")).toBeVisible();
  215 |     await expect(d.getByText(/Max 5MB/)).toBeVisible();
  216 |   });
  217 | 
  218 |   test("TC_CAN_RP_002 Parse a resume and review", async ({ page }, info) => {
  219 |     test.skip(LOW_PARSE, "RESUME_BATCH=single (CI): only RP_003 and Bulk Upload BUR_006 parse, to save the monthly quota");
  220 |     test.slow();
  221 |     const r = makeResume(info.outputPath("files"));
  222 |     await parse(page, r.file);
  223 |     await expect(page.getByText("Resume parsed successfully ✓").first()).toBeVisible();
  224 |     const rv = page.getByRole("dialog", { name: "Review Candidate" });
  225 |     await expect(rv.getByRole("textbox", { name: "Candidate Name *" })).toHaveValue(r.name);
  226 |     await expect(rv.getByRole("textbox", { name: "Email ID *" })).toHaveValue(r.email);
  227 |     await expect(rv.getByRole("textbox", { name: "Total Experience" })).toHaveValue(/^6/);
  228 |     await expect(rv.getByRole("textbox", { name: "Company Name" }).first()).toHaveValue(/Infosys/);
  229 |     // Parsing quality (soft): dates, current role and location from the resume
  230 |     await expect.soft(rv.getByRole("textbox", { name: "Start Date" }).first(), "experience start date parsed").not.toHaveValue("");
  231 |     await expect.soft(rv.getByRole("checkbox", { name: "Mark as current role" }).first(), "'Present' job marked current").toBeChecked();
  232 |     await expect.soft(rv.getByRole("combobox", { name: "Country" }), "location parsed").toContainText("India");
  233 |     await expect.soft(rv.getByRole("combobox", { name: "Notice Period" }), "notice period not invented (OBS-73)").not.toContainText("Immediate");
  234 |   });
  235 | 
  236 |   test("TC_CAN_RP_003 Save a parsed candidate", async ({ page, api }, info) => {
  237 |     test.slow();
  238 |     const r = makeResume(info.outputPath("files"));
  239 |     try {
  240 |       await parse(page, r.file);
  241 |       const rv = page.getByRole("dialog", { name: "Review Candidate" });
  242 |       // The form first puts the whole "+91 …" number in the phone box and about 1 s later moves "+91" into the
  243 |       // phone code dropdown (seen on bulk Review / edit, OBS-128 retest 18-Dec-2026). Saving earlier is refused.
  244 |       await expect(rv.getByRole("combobox").first(), "phone code filled from the resume").toHaveText(/\+91/, { timeout: 15_000 });
  245 |       // RP_004 part 2: clearing the email blocks saving
  246 |       await rv.getByRole("textbox", { name: "Email ID *" }).fill("");
  247 |       await rv.getByRole("button", { name: "Create Candidate" }).click();
  248 |       await expect(page.getByText(/Email ID is required|Please check the mandatory fields before submitting\./).first()).toBeVisible();
  249 |       await rv.getByRole("textbox", { name: "Email ID *" }).fill(r.email);
  250 |       // Phone from the resume may include the code; keep digits only
  251 |       const phone = rv.getByRole("textbox", { name: "00000 00000" });
  252 |       const digits = (await phone.inputValue()).replace(/\D/g, "").slice(-10);
  253 |       await phone.fill(digits);
  254 |       await rv.getByRole("button", { name: "Create Candidate" }).click();
  255 |       // OBS-72: fails with "Validation Error — Please check the form for errors…" and no field error shown
  256 |       await expect(page.getByText(/Candidate created/).or(page.getByText(/Please check the form for errors/)).first()).toBeVisible({ timeout: 120_000 });
  257 |       await expect(page.getByText(/Please check the form for errors/), "parsed candidate saves without a hidden validation error (OBS-72)").toHaveCount(0);
> 258 |       await expect(page.getByText(/Candidate created/).first()).toBeVisible();
      |                                                                 ^ Error: expect(locator).toBeVisible() failed
  259 |       await expect.poll(async () => (await api.findCandidates(r.email)).length, { timeout: 30_000 }).toBe(1);
  260 |     } finally {
  261 |       for (const c of await api.findCandidates(r.email).catch(() => [])) await api.deleteCandidate(c.candidate_id).catch(() => {});
  262 |     }
  263 |   });
  264 | 
  265 |   test("TC_CAN_RP_004 Review requires a resume and valid contact", async () => {
  266 |     test.skip(true, "Covered inside TC_CAN_RP_003 (clearing the email blocks saving) to keep resume parses per run low");
  267 |   });
  268 | 
  269 |   test("TC_CAN_RP_005 Not a resume", async ({ page }, info) => {
  270 |     test.skip(LOW_PARSE, "RESUME_BATCH=single (CI): only RP_003 and Bulk Upload BUR_006 parse, to save the monthly quota");
  271 |     test.slow();
  272 |     await parse(page, makeInvoice(info.outputPath("files")));
  273 |     await expect(page.getByText("Resume cannot be parsed!").first()).toBeVisible();
  274 |   });
  275 | 
  276 |   test("TC_CAN_RP_006 Wrong type and size", async ({ page }, info) => {
  277 |     const d = await openParser(page);
  278 |     await d.locator("input[type=file]").setInputFiles(makeFile(info.outputPath("files"), "png"));
  279 |     await expect(page.getByText("Please upload a PDF or Word document").first()).toBeVisible();
  280 |   });
  281 | 
  282 |   test("TC_CAN_RP_007 Monthly parse limit reached", async () => test.skip(true, "Manual: needs an exhausted plan"));
  283 | });
  284 | 
```