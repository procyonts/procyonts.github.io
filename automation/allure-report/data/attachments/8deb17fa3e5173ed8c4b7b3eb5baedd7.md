# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: candidates/signed-in/create.spec.ts >> Resume Parsing >> TC_CAN_RP_003 Save a parsed candidate
- Location: tests/candidates/signed-in/create.spec.ts:232:3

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
    - text: qa-auto-resume-20308956@mailinator.com
  - text: Phone Number *
  - combobox:
    - text: "+91"
    - img
  - textbox "00000 00000": "20308956"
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
  151 |     await d.getByRole("combobox", { name: "Notice Period" }).click();
  152 |     for (const o of ["Immediate", "15 Days", "30 Days", "45 Days", "60 Days", "90 Days"]) await expect(page.getByRole("option", { name: o, exact: true }).filter({ visible: true })).toBeVisible();
  153 |   });
  154 | 
  155 |   test("TC_CAN_CR_010 Name and email length limits", async ({ page }) => {
  156 |     const d = await openManual(page);
  157 |     const name = d.getByRole("textbox", { name: "Candidate Name *" });
  158 |     await name.fill("A".repeat(201));
  159 |     expect((await name.inputValue()).length).toBeLessThanOrEqual(200);
  160 |   });
  161 | 
  162 |   test("TC_CAN_CR_011 Duplicate email or phone", async ({ page, api }) => {
  163 |     const d = await openManual(page);
  164 |     const dup = tmpCand("CR011");
  165 |     created.push(dup.name);
  166 |     await fillManual(page, d, { name: dup.name, email: REF_CAND.email });
  167 |     await d.getByRole("button", { name: "Create Candidate" }).click();
  168 |     await expect(page.getByText(/already exists|duplicate/i).first()).toBeVisible();
  169 |     expect(await api.candidateByName(dup.name), "no second candidate created").toBeUndefined();
  170 |   });
  171 | 
  172 |   test("TC_CAN_CR_012 Resume file rules on manual create", async ({ page }, info) => {
  173 |     // Resumes: PDF, DOC or DOCX up to 5 MB (OBS-56 fixed)
  174 |     const d = await openManual(page);
  175 |     const pick = async (kind: "huge-pdf" | "png" | "large-pdf") => {
  176 |       const chooser = page.waitForEvent("filechooser");
  177 |       await d.getByRole("button", { name: /Upload file|qa-.*\.(pdf|png)/ }).click();
  178 |       await (await chooser).setFiles(makeFile(info.outputPath("files"), kind));
  179 |     };
  180 |     await pick("huge-pdf");
  181 |     await expect(page.getByText('File "qa-huge.pdf" is too large. Maximum size is 5 MB').first(), "file over 5 MB rejected (OBS-56)").toBeVisible();
  182 |     await expect(d.getByRole("button", { name: /Upload file/ })).toBeVisible();
  183 |     await pick("png");
  184 |     await expect(
  185 |       page.getByText('File "qa-image.png" is not a supported file type. Only PDF, DOC and DOCX files are allowed.').first(),
  186 |       "PNG rejected (OBS-56)",
  187 |     ).toBeVisible();
  188 |     await expect(d.getByRole("button", { name: /Upload file/ })).toBeVisible();
  189 |     // A ~4 MB PDF is within the 5 MB limit and is accepted
  190 |     await pick("large-pdf");
  191 |     await expect(d.getByRole("button", { name: /qa-large\.pdf/ }), "~4 MB PDF accepted (OBS-56)").toBeVisible();
  192 |     await expect(page.getByText(/File "qa-large\.pdf" is (too large|not a supported)/)).toHaveCount(0);
  193 |   });
  194 | 
  195 |   test("TC_CAN_CR_013 Cancel with unsaved changes", async ({ page }) => {
  196 |     const d = await openManual(page);
  197 |     await d.getByRole("textbox", { name: "Candidate Name *" }).fill("QA Unsaved");
  198 |     await d.getByRole("button", { name: "Cancel" }).click();
  199 |     await expect(page.getByRole("heading", { name: "Unsaved Changes" })).toBeVisible();
  200 |     await page.getByRole("button", { name: "Stay on Page" }).click();
  201 |     await expect(d.getByRole("textbox", { name: "Candidate Name *" })).toHaveValue("QA Unsaved");
  202 |     await d.getByRole("button", { name: "Cancel" }).click();
  203 |     await page.getByRole("button", { name: "Proceed Anyway" }).click();
  204 |     await expect(d).toBeHidden();
  205 |   });
  206 | });
  207 | 
  208 | test.describe("Resume Parsing", () => {
  209 |   test("TC_CAN_RP_001 Upload screen", async ({ page }) => {
  210 |     const d = await openParser(page);
  211 |     await expect(d.getByText("Drag & drop resume")).toBeVisible();
  212 |     await expect(d.getByText(/Max 5MB/)).toBeVisible();
  213 |   });
  214 | 
  215 |   test("TC_CAN_RP_002 Parse a resume and review", async ({ page }, info) => {
  216 |     test.slow();
  217 |     const r = makeResume(info.outputPath("files"));
  218 |     await parse(page, r.file);
  219 |     await expect(page.getByText("Resume parsed successfully ✓").first()).toBeVisible();
  220 |     const rv = page.getByRole("dialog", { name: "Review Candidate" });
  221 |     await expect(rv.getByRole("textbox", { name: "Candidate Name *" })).toHaveValue(r.name);
  222 |     await expect(rv.getByRole("textbox", { name: "Email ID *" })).toHaveValue(r.email);
  223 |     await expect(rv.getByRole("textbox", { name: "Total Experience" })).toHaveValue(/^6/);
  224 |     await expect(rv.getByRole("textbox", { name: "Company Name" }).first()).toHaveValue(/Infosys/);
  225 |     // Parsing quality (soft): dates, current role and location from the resume
  226 |     await expect.soft(rv.getByRole("textbox", { name: "Start Date" }).first(), "experience start date parsed").not.toHaveValue("");
  227 |     await expect.soft(rv.getByRole("checkbox", { name: "Mark as current role" }).first(), "'Present' job marked current").toBeChecked();
  228 |     await expect.soft(rv.getByRole("combobox", { name: "Country" }), "location parsed").toContainText("India");
  229 |     await expect.soft(rv.getByRole("combobox", { name: "Notice Period" }), "notice period not invented (OBS-73)").not.toContainText("Immediate");
  230 |   });
  231 | 
  232 |   test("TC_CAN_RP_003 Save a parsed candidate", async ({ page, api }, info) => {
  233 |     test.slow();
  234 |     const r = makeResume(info.outputPath("files"));
  235 |     try {
  236 |       await parse(page, r.file);
  237 |       const rv = page.getByRole("dialog", { name: "Review Candidate" });
  238 |       // RP_004 part 2: clearing the email blocks saving
  239 |       await rv.getByRole("textbox", { name: "Email ID *" }).fill("");
  240 |       await rv.getByRole("button", { name: "Create Candidate" }).click();
  241 |       await expect(page.getByText(/Email ID is required|Please check the mandatory fields before submitting\./).first()).toBeVisible();
  242 |       await rv.getByRole("textbox", { name: "Email ID *" }).fill(r.email);
  243 |       // Phone from the resume may include the code; keep digits only
  244 |       const phone = rv.getByRole("textbox", { name: "00000 00000" });
  245 |       const digits = (await phone.inputValue()).replace(/\D/g, "").slice(-10);
  246 |       await phone.fill(digits);
  247 |       await rv.getByRole("button", { name: "Create Candidate" }).click();
  248 |       // OBS-72: fails with "Validation Error — Please check the form for errors…" and no field error shown
  249 |       await expect(page.getByText(/Candidate created/).or(page.getByText(/Please check the form for errors/)).first()).toBeVisible({ timeout: 120_000 });
  250 |       await expect(page.getByText(/Please check the form for errors/), "parsed candidate saves without a hidden validation error (OBS-72)").toHaveCount(0);
> 251 |       await expect(page.getByText(/Candidate created/).first()).toBeVisible();
      |                                                                 ^ Error: expect(locator).toBeVisible() failed
  252 |       await expect.poll(async () => (await api.findCandidates(r.email)).length, { timeout: 30_000 }).toBe(1);
  253 |     } finally {
  254 |       for (const c of await api.findCandidates(r.email).catch(() => [])) await api.deleteCandidate(c.candidate_id).catch(() => {});
  255 |     }
  256 |   });
  257 | 
  258 |   test("TC_CAN_RP_004 Review requires a resume and valid contact", async () => {
  259 |     test.skip(true, "Covered inside TC_CAN_RP_003 (clearing the email blocks saving) to keep resume parses per run low");
  260 |   });
  261 | 
  262 |   test("TC_CAN_RP_005 Not a resume", async ({ page }, info) => {
  263 |     test.slow();
  264 |     await parse(page, makeInvoice(info.outputPath("files")));
  265 |     await expect(page.getByText("Resume cannot be parsed!").first()).toBeVisible();
  266 |   });
  267 | 
  268 |   test("TC_CAN_RP_006 Wrong type and size", async ({ page }, info) => {
  269 |     const d = await openParser(page);
  270 |     await d.locator("input[type=file]").setInputFiles(makeFile(info.outputPath("files"), "png"));
  271 |     await expect(page.getByText("Please upload a PDF or Word document").first()).toBeVisible();
  272 |   });
  273 | 
  274 |   test("TC_CAN_RP_007 Monthly parse limit reached", async () => test.skip(true, "Manual: needs an exhausted plan"));
  275 | });
  276 | 
```