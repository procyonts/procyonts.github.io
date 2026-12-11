# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: jobs/signed-in/create-details.spec.ts >> Create Job — Details >> TC_JOB_CR_002 Required fields empty
- Location: tests/jobs/signed-in/create-details.spec.ts:26:3

# Error details

```
Error: Job title must be at least 3 characters

expect(locator).toBeVisible() failed

Locator: getByRole('dialog', { name: 'Create New Job' }).getByText('Job title must be at least 3 characters').first()
Expected: visible
Timeout: 20000ms
Error: element(s) not found

Call log:
  - Job title must be at least 3 characters getByRole('dialog', { name: 'Create New Job' }).getByText('Job title must be at least 3 characters').first() with timeout 20000ms
  - waiting for getByRole('dialog', { name: 'Create New Job' }).getByText('Job title must be at least 3 characters').first()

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
  3   | import { makeFile } from "../../../utils/files";
  4   | 
  5   | test.describe("Create Job — Details", () => {
  6   |   // The modal's dropdowns occasionally don't open under parallel load; retry so real failures stand out.
  7   |   test.describe.configure({ retries: 2 });
  8   |   let m: CreateJobModal;
  9   |   test.beforeEach(async ({ page }) => {
  10  |     m = new CreateJobModal(page);
  11  |     await m.open();
  12  |   });
  13  | 
  14  |   test("TC_JOB_CR_001 Create modal displays all fields", async () => {
  15  |     await expect(m.dialog.getByText("Small details. Big hires.")).toBeVisible();
  16  |     for (const label of ["Job Title *", "Client Name *", "Number of Openings *", "Job Type *", "Work Mode *", "Priority *", "Primary Skills *", "Job Description *"]) {
  17  |       await expect(m.dialog.getByText(label, { exact: true }).first()).toBeVisible();
  18  |     }
  19  |     await expect(m.openings).toHaveValue("1");
  20  |     await expect(m.dialog.getByText(/0 \/ 3000 words/)).toBeVisible();
  21  |     await expect(m.dialog.getByRole("button", { name: "Upload file" })).toBeVisible();
  22  |     await expect(m.cancel).toBeVisible();
  23  |     await expect(m.next).toBeVisible();
  24  |   });
  25  | 
  26  |   test("TC_JOB_CR_002 Required fields empty", async () => {
  27  |     await m.next.click();
  28  |     for (const msg of [
  29  |       "Job title must be at least 3 characters",
  30  |       "Client is required",
  31  |       "Job type is required",
  32  |       "Work mode is required",
  33  |       "Priority is required",
  34  |       "At least one primary skill is required",
  35  |       "Either job description content or an attached document is required",
  36  |     ]) {
> 37  |       await expect(m.error(msg), msg).toBeVisible();
      |                                       ^ Error: Job title must be at least 3 characters
  38  |     }
  39  |     await expect(m.dialog).toBeVisible();
  40  |   });
  41  | 
  42  |   test("TC_JOB_CR_003 Job title from the list and custom title", async ({ page }) => {
  43  |     await m.pick("Select job title", "Software Engineer", "Software");
  44  |     await expect(m.dialog.getByRole("combobox").filter({ hasText: "Software Engineer" })).toBeVisible();
  45  |     await m.dialog.getByRole("combobox").filter({ hasText: "Software Engineer" }).click();
  46  |     await page.getByRole("button", { name: "Add Custom Job Title" }).click();
  47  |     const custom = m.dialog.getByPlaceholder("Enter custom job title");
  48  |     await custom.fill("qa automation lead");
  49  |     await custom.blur();
  50  |     await expect(custom).toHaveValue("Qa Automation Lead");
  51  |     await m.dialog.getByText("← Back to dropdown").click();
  52  |     await expect(m.combo("Select job title").or(m.dialog.getByRole("combobox").first())).toBeVisible();
  53  |   });
  54  | 
  55  |   test("TC_JOB_CR_004 Custom job title length rules", async ({ page }) => {
  56  |     await m.combo("Select job title").click();
  57  |     await page.getByRole("button", { name: "Add Custom Job Title" }).click();
  58  |     const custom = m.dialog.getByPlaceholder("Enter custom job title");
  59  |     await custom.fill("AB");
  60  |     await m.next.click();
  61  |     await expect(m.error("Job title must be at least 3 characters")).toBeVisible();
  62  |     await custom.fill("A".repeat(176));
  63  |     expect((await custom.inputValue()).length).toBeLessThanOrEqual(175);
  64  |   });
  65  | 
  66  |   test("TC_JOB_CR_005 Client list and 'Add New Client'", async () => {
  67  |     test.skip(true, "Manual: creates a client and checks the draft round trip");
  68  |   });
  69  | 
  70  |   test("TC_JOB_CR_006 Number of openings rules", async () => {
  71  |     await m.openings.fill("0");
  72  |     await m.openings.blur();
  73  |     await expect(m.openings).toHaveValue("1");
  74  |     await m.openings.fill("");
  75  |     await m.openings.pressSequentially("-e+5");
  76  |     await expect(m.openings).toHaveValue("5");
  77  |     await m.openings.fill("12345678901");
  78  |     expect((await m.openings.inputValue()).length).toBeLessThanOrEqual(10);
  79  |     // Decimals should be rejected (OBS-45: accepted in code)
  80  |     await m.openings.fill("1.5");
  81  |     await m.next.click();
  82  |     await expect.soft(m.dialog.getByText(/whole number|integer|invalid/i).first(), "decimal openings rejected (OBS-45)").toBeVisible({ timeout: 5000 });
  83  |   });
  84  | 
  85  |   test("TC_JOB_CR_007 Job type, work mode and priority options", async ({ page }) => {
  86  |     const expectOptions = async (placeholder: string, options: string[]) => {
  87  |       await m.combo(placeholder).click();
  88  |       for (const o of options) await expect(page.getByRole("option", { name: o, exact: true })).toBeVisible();
  89  |       await page.keyboard.press("Escape");
  90  |     };
  91  |     await expectOptions("Select job type", ["Full-time", "Part-time", "Contract", "Contract to Hire", "Internship", "Temporary", "Freelance", "Other"]);
  92  |     await expectOptions("Select work mode", ["On-site", "Remote", "Hybrid"]);
  93  |     await expectOptions("Select priority", ["Critical", "High", "Medium", "Low"]);
  94  |   });
  95  | 
  96  |   test("TC_JOB_CR_008 Location required for On-site and Hybrid", async () => {
  97  |     await m.pick("Select work mode", "On-site");
  98  |     await expect(m.dialog.getByText(/Required for On-site and Hybrid jobs/)).toBeVisible();
  99  |     await m.next.click();
  100 |     await expect(m.error("Select the country")).toBeVisible();
  101 | 
  102 |     await m.dialog.getByRole("combobox").filter({ hasText: "On-site" }).click();
  103 |     await m.page.getByRole("option", { name: "Remote", exact: true }).click();
  104 |     await expect(m.dialog.getByText(/Optional: where this remote role is open/)).toBeVisible();
  105 |     await m.next.click();
  106 |     await expect(m.error("Select the country")).toHaveCount(0);
  107 |   });
  108 | 
  109 |   test("TC_JOB_CR_009 Location cascade", async () => {
  110 |     await m.pick("Select work mode", "Hybrid");
  111 |     await m.fillLocation();
  112 |     await expect(m.dialog.getByRole("combobox").filter({ hasText: "Chennai" })).toBeVisible();
  113 |     await m.dialog.getByRole("combobox").filter({ hasText: "India" }).click();
  114 |     await m.page.keyboard.type("United States", { delay: 30 });
  115 |     await m.page.getByRole("option", { name: /United States/ }).first().click();
  116 |     await expect(m.combo("Select state")).toBeVisible();
  117 |     await expect(m.combo("Select city")).toBeVisible();
  118 |   });
  119 | 
  120 |   test("TC_JOB_CR_010 Experience rules", async () => {
  121 |     await m.minExp.fill("5");
  122 |     await m.maxExp.fill("2");
  123 |     await m.next.click();
  124 |     await expect(m.error("Max experience must be greater than or equal to min experience")).toBeVisible();
  125 |     await m.minExp.fill("123");
  126 |     expect((await m.minExp.inputValue()).length).toBeLessThanOrEqual(2);
  127 |   });
  128 | 
  129 |   test("TC_JOB_CR_011 Primary skills: add, de-duplicate, limit", async ({ page }) => {
  130 |     await m.addSkill("Java");
  131 |     await m.addSkill("java");
  132 |     await m.addSkill("SQL, Python");
  133 |     for (const s of ["Java", "SQL", "Python"]) await expect(m.chip(s)).toBeVisible();
  134 |     await expect(m.dialog.getByText(/^java$/i)).toHaveCount(1);
  135 |     for (let i = 4; i <= 21; i++) await m.addSkill(`Skill${i}`);
  136 |     await expect(page.getByText("You can only add up to 20 primary skills.").first()).toBeVisible();
  137 |   });
```