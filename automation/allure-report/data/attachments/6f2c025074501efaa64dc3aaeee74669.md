# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: jobs/signed-in/create-details.spec.ts >> Create Job — Details >> TC_JOB_CR_006 Number of openings rules
- Location: tests/jobs/signed-in/create-details.spec.ts:72:3

# Error details

```
Error: decimal openings show 'Number of openings must be a whole number' (OBS-45)

expect(locator).toBeVisible() failed

Locator: getByRole('dialog', { name: 'Create New Job' }).getByText('Number of openings must be a whole number').first()
Expected: visible
Timeout: 5000ms
Error: element(s) not found

Call log:
  - decimal openings show 'Number of openings must be a whole number' (OBS-45) getByRole('dialog', { name: 'Create New Job' }).getByText('Number of openings must be a whole number').first() with timeout 5000ms
  - waiting for getByRole('dialog', { name: 'Create New Job' }).getByText('Number of openings must be a whole number').first()

```

```yaml
- main:
  - status
  - text: Showing 1 to 10 of 14 items Show
  - combobox:
    - option "10" [selected]
    - option "20"
  - button "Previous" [disabled]
  - button "1"
  - button "2"
  - button "Next"
- dialog "Create New Job":
  - img
  - heading "Create New Job" [level=2]
  - paragraph: Small details. Big hires. Please fill out all the fields.
  - button:
    - img
  - text: Job Title *
  - combobox:
    - text: Select job title
    - img
  - paragraph: Job Title is required
  - text: Client Name *
  - combobox:
    - text: Select client
    - img
  - paragraph: Client is required
  - text: Number of Openings *
  - spinbutton "1"
  - text: Job Type *
  - combobox:
    - text: Select job type
    - img
  - paragraph: Job type is required
  - text: Work Mode *
  - combobox:
    - text: Select work mode
    - img
  - paragraph: Work mode is required
  - text: Priority *
  - combobox:
    - text: Select priority
    - img
  - paragraph: Priority is required
  - text: Experience (in years) * Min
  - spinbutton "0"
  - paragraph: Min experience is required and must be 0 or greater
  - text: Max
  - spinbutton "0"
  - text: Primary Skills *
  - textbox "Primary Skills *" [invalid]:
    - /placeholder: Enter Primary Skill (Press Enter to Add)
  - button:
    - img
  - paragraph: At least one primary skill is required
  - text: Job Description *
  - toolbar:
    - button "Normal":
      - text: Normal
      - img
    - button "bold":
      - img
    - button "italic":
      - img
    - button "underline":
      - img
    - button "strike":
      - img
    - 'button "list: ordered"':
      - img
    - 'button "list: bullet"':
      - img
    - button "link":
      - img
    - button "image":
      - img
    - button "clean":
      - img
  - text: Enter detailed job description...
  - paragraph
  - text: 0 / 3000 words
  - paragraph: Either job description content or an attached document is required
  - paragraph: Upload Description
  - button "Upload file":
    - img
    - text: Upload file
    - img
  - button "Cancel"
  - button "Save & Configure Pipeline"
```

# Test source

```ts
  1   | import { test, expect } from "../jobs-fixtures";
  2   | import { CreateJobModal } from "../../../pages/CreateJobModal";
  3   | import fs from "fs";
  4   | import path from "path";
  5   | import { makeFile } from "../../../utils/files";
  6   | 
  7   | test.describe("Create Job — Details", () => {
  8   |   // The modal's dropdowns occasionally don't open under parallel load; retry so real failures stand out.
  9   |   test.describe.configure({ retries: 2 });
  10  |   let m: CreateJobModal;
  11  |   test.beforeEach(async ({ page }) => {
  12  |     m = new CreateJobModal(page);
  13  |     await m.open();
  14  |   });
  15  | 
  16  |   test("TC_JOB_CR_001 Create modal displays all fields", async () => {
  17  |     await expect(m.dialog.getByText("Small details. Big hires.")).toBeVisible();
  18  |     for (const label of ["Job Title *", "Client Name *", "Number of Openings *", "Job Type *", "Work Mode *", "Priority *", "Primary Skills *", "Job Description *"]) {
  19  |       await expect(m.dialog.getByText(label, { exact: true }).first()).toBeVisible();
  20  |     }
  21  |     await expect(m.openings).toHaveValue("1");
  22  |     await expect(m.dialog.getByText(/0 \/ 3000 words/)).toBeVisible();
  23  |     await expect(m.dialog.getByRole("button", { name: "Upload file" })).toBeVisible();
  24  |     await expect(m.cancel).toBeVisible();
  25  |     await expect(m.next).toBeVisible();
  26  |   });
  27  | 
  28  |   test("TC_JOB_CR_002 Required fields empty", async () => {
  29  |     await m.next.click();
  30  |     for (const msg of [
  31  |       "Job Title is required",
  32  |       "Client is required",
  33  |       "Job type is required",
  34  |       "Work mode is required",
  35  |       "Priority is required",
  36  |       "At least one primary skill is required",
  37  |       "Either job description content or an attached document is required",
  38  |     ]) {
  39  |       await expect(m.error(msg), msg).toBeVisible();
  40  |     }
  41  |     await expect(m.dialog).toBeVisible();
  42  |   });
  43  | 
  44  |   test("TC_JOB_CR_003 Job title from the list and custom title", async ({ page }) => {
  45  |     await m.pick("Select job title", "Software Engineer", "Software");
  46  |     await expect(m.dialog.getByRole("combobox").filter({ hasText: "Software Engineer" })).toBeVisible();
  47  |     await m.dialog.getByRole("combobox").filter({ hasText: "Software Engineer" }).click();
  48  |     await page.getByRole("button", { name: "Add Custom Job Title" }).click();
  49  |     const custom = m.dialog.getByPlaceholder("Enter custom job title");
  50  |     await custom.fill("qa automation lead");
  51  |     await custom.blur();
  52  |     await expect(custom).toHaveValue("Qa Automation Lead");
  53  |     await m.dialog.getByText("← Back to dropdown").click();
  54  |     await expect(m.combo("Select job title").or(m.dialog.getByRole("combobox").first())).toBeVisible();
  55  |   });
  56  | 
  57  |   test("TC_JOB_CR_004 Custom job title length rules", async ({ page }) => {
  58  |     await m.combo("Select job title").click();
  59  |     await page.getByRole("button", { name: "Add Custom Job Title" }).click();
  60  |     const custom = m.dialog.getByPlaceholder("Enter custom job title");
  61  |     await custom.fill("AB");
  62  |     await m.next.click();
  63  |     await expect(m.error("Job title must be at least 3 characters")).toBeVisible();
  64  |     await custom.fill("A".repeat(176));
  65  |     expect((await custom.inputValue()).length).toBeLessThanOrEqual(175);
  66  |   });
  67  | 
  68  |   test("TC_JOB_CR_005 Client list and 'Add New Client'", async () => {
  69  |     test.skip(true, "Manual: creates a client and checks the draft round trip");
  70  |   });
  71  | 
  72  |   test("TC_JOB_CR_006 Number of openings rules", async () => {
  73  |     await m.openings.fill("0");
  74  |     await m.openings.blur();
  75  |     await expect(m.openings).toHaveValue("1");
  76  |     await m.openings.fill("");
  77  |     await m.openings.pressSequentially("-e+5");
  78  |     await expect(m.openings).toHaveValue("5");
  79  |     await m.openings.fill("12345678901");
  80  |     expect((await m.openings.inputValue()).length).toBeLessThanOrEqual(10);
  81  |     // Decimals are rejected with the app's message (OBS-45). The form is not saved either way.
  82  |     await m.openings.fill("1.5");
  83  |     await m.next.click();
  84  |     await expect(m.dialog.getByRole("button", { name: "Save & Configure Pipeline" }), "still on step 1").toBeVisible();
  85  |     // Known: the browser's own number check (type=number, step 1, no noValidate) stops the submit first,
  86  |     // so only a native tooltip appears and the app's inline message is never shown.
> 87  |     await expect(m.error("Number of openings must be a whole number"), "decimal openings show 'Number of openings must be a whole number' (OBS-45)").toBeVisible({ timeout: 5000 });
      |                                                                                                                                                      ^ Error: decimal openings show 'Number of openings must be a whole number' (OBS-45)
  88  |   });
  89  | 
  90  |   test("TC_JOB_CR_007 Job type, work mode and priority options", async ({ page }) => {
  91  |     const expectOptions = async (placeholder: string, options: string[]) => {
  92  |       await m.combo(placeholder).click();
  93  |       for (const o of options) await expect(page.getByRole("option", { name: o, exact: true })).toBeVisible();
  94  |       await page.keyboard.press("Escape");
  95  |     };
  96  |     await expectOptions("Select job type", ["Full-time", "Part-time", "Contract", "Contract to Hire", "Internship", "Temporary", "Freelance", "Other"]);
  97  |     await expectOptions("Select work mode", ["On-site", "Remote", "Hybrid"]);
  98  |     await expectOptions("Select priority", ["Critical", "High", "Medium", "Low"]);
  99  |   });
  100 | 
  101 |   test("TC_JOB_CR_008 Location required for On-site and Hybrid", async () => {
  102 |     await m.pick("Select work mode", "On-site");
  103 |     await expect(m.dialog.getByText(/Required for On-site and Hybrid jobs/)).toBeVisible();
  104 |     await m.next.click();
  105 |     await expect(m.error("Select the country")).toBeVisible();
  106 | 
  107 |     await m.dialog.getByRole("combobox").filter({ hasText: "On-site" }).click();
  108 |     await m.page.getByRole("option", { name: "Remote", exact: true }).click();
  109 |     await expect(m.dialog.getByText(/Optional: where this remote role is open/)).toBeVisible();
  110 |     await m.next.click();
  111 |     await expect(m.error("Select the country")).toHaveCount(0);
  112 |   });
  113 | 
  114 |   test("TC_JOB_CR_009 Location cascade", async () => {
  115 |     await m.pick("Select work mode", "Hybrid");
  116 |     await m.fillLocation();
  117 |     await expect(m.dialog.getByRole("combobox").filter({ hasText: "Chennai" })).toBeVisible();
  118 |     await m.dialog.getByRole("combobox").filter({ hasText: "India" }).click();
  119 |     await m.page.keyboard.type("United States", { delay: 30 });
  120 |     await m.page.getByRole("option", { name: /United States/ }).first().click();
  121 |     await expect(m.combo("Select state")).toBeVisible();
  122 |     await expect(m.combo("Select city")).toBeVisible();
  123 |   });
  124 | 
  125 |   test("TC_JOB_CR_010 Experience rules", async () => {
  126 |     await m.minExp.fill("5");
  127 |     await m.maxExp.fill("2");
  128 |     await m.next.click();
  129 |     await expect(m.error("Max experience must be greater than or equal to min experience")).toBeVisible();
  130 |     await m.minExp.fill("123");
  131 |     expect((await m.minExp.inputValue()).length).toBeLessThanOrEqual(2);
  132 |   });
  133 | 
  134 |   test("TC_JOB_CR_011 Primary skills: add, de-duplicate, limit", async ({ page }) => {
  135 |     await m.addSkill("Java");
  136 |     await m.addSkill("java");
  137 |     await m.addSkill("SQL, Python");
  138 |     for (const s of ["Java", "SQL", "Python"]) await expect(m.chip(s)).toBeVisible();
  139 |     await expect(m.dialog.getByText(/^java$/i)).toHaveCount(1);
  140 |     for (let i = 4; i <= 21; i++) await m.addSkill(`Skill${i}`);
  141 |     await expect(page.getByText("You can only add up to 20 primary skills.").first()).toBeVisible();
  142 |   });
  143 | 
  144 |   test("TC_JOB_CR_012 AI skill suggestions", async () => {
  145 |     await m.pick("Select job title", "Software Engineer", "Software Engineer");
  146 |     const pill = m.dialog.getByRole("button", { name: /^\+ / }).first();
  147 |     test.skip(!(await pill.waitFor({ timeout: 10_000 }).then(() => true, () => false)), "AI suggestion service didn't respond on QA");
  148 |     const skill = (await pill.innerText()).replace(/^\+\s*/, "").trim();
  149 |     await pill.click();
  150 |     await expect(m.chip(skill)).toBeVisible();
  151 |   });
  152 | 
  153 |   test("TC_JOB_CR_013 Job description word limit", async () => {
  154 |     await m.description.click();
  155 |     await m.description.fill(Array.from({ length: 3001 }, (_, i) => `w${i}`).join(" "));
  156 |     await expect(m.dialog.getByText(/(\d+) \/ 3000 words/)).toBeVisible();
  157 |     const count = Number((await m.dialog.getByText(/\d+ \/ 3000 words/).innerText()).split("/")[0].trim());
  158 |     expect(count).toBeLessThanOrEqual(3000);
  159 |   });
  160 | 
  161 |   test("TC_JOB_CR_014 Description as a file instead of text", async ({}, info) => {
  162 |     const chooser = m.page.waitForEvent("filechooser");
  163 |     await m.dialog.getByRole("button", { name: "Upload file" }).click();
  164 |     await (await chooser).setFiles(makeFile(info.outputPath("files"), "pdf"));
  165 |     await expect(m.dialog.getByText(/qa-description\.pdf/)).toBeVisible();
  166 |     await expect(m.description).toHaveAttribute("contenteditable", "false");
  167 |   });
  168 | 
  169 |   test("TC_JOB_CR_015 Description file rules", async ({ page }, info) => {
  170 |     // Accepted: PDF, DOCX, JPG, PNG, WEBP up to 3 MB (OBS-37 resolved: images are now allowed on purpose).
  171 |     const dir = info.outputPath("files");
  172 |     const upload = async (file: string) => {
  173 |       const chooser = page.waitForEvent("filechooser");
  174 |       await m.dialog.getByRole("button", { name: /Upload file|Replace file/ }).click();
  175 |       await (await chooser).setFiles(file);
  176 |     };
  177 |     await expect(m.dialog.locator("input[type=file]")).toHaveAttribute("accept", /\.pdf.*\.docx.*\.png.*\.webp/);
  178 |     // Over 3 MB → refused
  179 |     await upload(makeFile(dir, "large-pdf"));
  180 |     await expect(page.getByText('File "qa-large.pdf" is too large. Maximum size is 3 MB').first()).toBeVisible();
  181 |     await expect(m.dialog.getByText(/qa-large\.pdf/)).toHaveCount(0);
  182 |     // Unsupported type (.txt) → refused
  183 |     fs.mkdirSync(dir, { recursive: true });
  184 |     const txt = path.join(dir, "qa-notes.txt");
  185 |     fs.writeFileSync(txt, "QA description as plain text");
  186 |     await upload(txt);
  187 |     await expect(
```