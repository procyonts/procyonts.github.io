# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: clients/signed-in/tabs.spec.ts >> Pipeline & Description >> TC_CLI_PIP_006 Description does not run scripts
- Location: tests/clients/signed-in/tabs.spec.ts:75:3

# Error details

```
Error: script in the description must not run (OBS-24)

expect(received).toBe(expected) // Object.is equality

Expected: false
Received: true
```

# Page snapshot

```yaml
- generic:
  - list
  - generic [aria-hidden]:
    - complementary:
      - generic:
        - generic:
          - navigation:
            - link:
              - /url: /dashboard
            - link:
              - /url: /dashboard/jobs
            - link:
              - /url: /dashboard/candidates
            - link:
              - /url: /dashboard/clients
            - link:
              - /url: /dashboard/sourcing
            - link:
              - /url: /dashboard/automation
            - link:
              - /url: /dashboard/reports
            - link:
              - /url: /dashboard/settings
    - generic:
      - generic:
        - banner:
          - generic: XATZ
          - generic:
            - link:
              - /url: /dashboard/calendar
              - generic: Dec 9, 2026
            - generic:
              - button
            - generic: Admin
            - button:
              - generic: SS
      - main:
        - generic:
          - generic:
            - generic:
              - generic:
                - generic:
                  - generic:
                    - button
                    - heading [level=1]: QA-Auto Tmp 179679580053191 PIP006
                    - generic: Active
                  - generic:
                    - button: Create Pipeline
                    - button: View Description
                    - button
                - generic:
                  - generic:
                    - link:
                      - /url: https://www.qa-auto-tmp.com
                      - text: https://www.qa-auto-tmp.com
                  - generic: +91 9876543210
              - generic:
                - generic:
                  - link:
                    - /url: /dashboard/clients/97e7fb70-8434-4b06-8b80-5049d302d8d9/details
                    - text: Details & Contacts
                  - link:
                    - /url: /dashboard/clients/97e7fb70-8434-4b06-8b80-5049d302d8d9/jobs
                    - text: Job Openings
                  - link:
                    - /url: /dashboard/clients/97e7fb70-8434-4b06-8b80-5049d302d8d9/submissions
                    - text: Submissions
                  - link:
                    - /url: /dashboard/clients/97e7fb70-8434-4b06-8b80-5049d302d8d9/engagements
                    - text: Engagements
                  - link:
                    - /url: /dashboard/clients/97e7fb70-8434-4b06-8b80-5049d302d8d9/call-history
                    - text: Call History
                  - link:
                    - /url: /dashboard/clients/97e7fb70-8434-4b06-8b80-5049d302d8d9/logs
                    - text: Logs
          - generic:
            - generic:
              - generic:
                - generic:
                  - heading [level=2]: Client Summary
                  - button
                - generic:
                  - generic:
                    - generic:
                      - generic: Client Name
                      - generic: QA-Auto Tmp 179679580053191 PIP006
                    - generic:
                      - generic: Website
                      - generic: https://www.qa-auto-tmp.com
                    - generic:
                      - generic: Phone Number
                      - generic: +91 9876543210
                    - generic:
                      - generic: Company Size
                      - generic: N/A
                    - generic:
                      - generic: Industry
                      - generic: N/A
                    - generic:
                      - generic: Country
                      - generic: N/A
                    - generic:
                      - generic: State
                      - generic: N/A
                    - generic:
                      - generic: City
                      - generic: N/A
              - generic:
                - generic:
                  - heading [level=2]: Organizational Info
                  - button
                - generic:
                  - generic:
                    - generic:
                      - generic: Email
                      - generic: N/A
                    - generic:
                      - generic: Business Unit
                      - generic: N/A
                    - generic:
                      - generic: Ownership
                      - generic: N/A
                    - generic:
                      - generic: Account Owner
                      - generic: Sujith Suji
                    - generic:
                      - generic: Created By
                      - generic:
                        - generic: SS
                        - generic: Sujith Suji
                    - generic:
                      - generic: Created On
                      - generic: 09/12/2026
              - generic:
                - generic:
                  - heading [level=2]: Contacts
                  - button
                - generic:
                  - generic:
                    - generic:
                      - table:
                        - rowgroup:
                          - row:
                            - columnheader: NAME
                            - columnheader: EMAIL
                            - columnheader: PHONE NUMBER
                            - columnheader: DESIGNATION
                            - columnheader: CLIENT DIRECTORY
                            - columnheader: OWNERSHIP / CREATED BY
                        - rowgroup:
                          - row:
                            - cell: QA Auto Contact
                            - cell: qa-auto-contact@mailinator.com
                            - cell: —
                            - cell: HR Manager
                            - cell: Primary
                            - cell: Sujith Suji
  - alert
  - dialog "Client Description" [ref=e2]:
    - generic [ref=e3]:
      - heading "Client Description" [level=2] [ref=e10]
      - generic [ref=e11]:
        - button "Edit" [active] [ref=e12] [cursor=pointer]
        - button [ref=e13] [cursor=pointer]
    - paragraph [ref=e17]: QA xss probe
```

# Test source

```ts
  1   | import { test, expect } from "../clients-fixtures";
  2   | import { makeFile } from "../../../utils/files";
  3   | import type { Locator, Page } from "@playwright/test";
  4   | 
  5   | const dialogNamed = (page: Page, name: string | RegExp) => page.getByRole("dialog", { name });
  6   | 
  7   | /** The two icon-only "+" buttons on the Engagements tab: Notes (0) and Documents (1). */
  8   | const engagementPlus = (page: Page, n: 0 | 1) => page.getByRole("main").locator("button:has(svg.lucide-plus)").nth(n);
  9   | 
  10  | async function pickOption(page: Page, combo: Locator, option: string | RegExp) {
  11  |   await combo.click();
  12  |   await page.getByRole("option", { name: option }).first().click();
  13  | }
  14  | 
  15  | test.describe("Pipeline & Description", () => {
  16  |   test("TC_CLI_PIP_001 Create a default pipeline", async ({ page, details, tmpClient, api }) => {
  17  |     const c = await tmpClient({ label: "PIP001" });
  18  |     await details.goto(c.id);
  19  |     await details.pipelineButton.click();
  20  |     const dlg = dialogNamed(page, "Create Pipeline");
  21  |     await expect(dlg.getByText("Define the default interview process for new jobs with this client.")).toBeVisible();
  22  |     await expect(dlg.getByRole("button", { name: "Set as Default Pipeline" })).toBeDisabled();
  23  |     for (let i = 0; i < 3; i++) await dlg.getByRole("button", { name: "Add Stage" }).click();
  24  |     const names = dlg.getByRole("textbox");
  25  |     if ((await names.count()) >= 3) {
  26  |       for (const [i, n] of ["Screening", "Technical", "HR"].entries()) await names.nth(i).fill(n);
  27  |     }
  28  |     await dlg.getByRole("button", { name: "Set as Default Pipeline" }).click();
  29  |     await expect(page.getByText("Pipeline saved successfully.").first()).toBeVisible();
  30  |     await expect(details.main.getByRole("button", { name: "Default Pipeline" })).toBeVisible();
  31  |     const saved = await api.getClient(c.id);
  32  |     expect((saved.interview_pipeline ?? []).length, "3 stages saved").toBe(3);
  33  |     await details.main.getByRole("button", { name: "Default Pipeline" }).click();
  34  |     await expect(page.getByRole("dialog", { name: "Default Pipeline" })).toBeVisible();
  35  |   });
  36  | 
  37  |   test("TC_CLI_PIP_003 Empty or duplicate stage names", async ({ page, details, tmpClient }) => {
  38  |     const c = await tmpClient({ label: "PIP003" });
  39  |     await details.goto(c.id);
  40  |     await details.pipelineButton.click();
  41  |     const dlg = dialogNamed(page, "Create Pipeline");
  42  |     for (let i = 0; i < 2; i++) await dlg.getByRole("button", { name: "Add Stage" }).click();
  43  |     const names = dlg.getByRole("textbox");
  44  |     test.skip((await names.count()) < 2, "Stage names are not editable inline in this build");
  45  |     await names.nth(0).fill("HR");
  46  |     await names.nth(1).fill("HR");
  47  |     await dlg.getByRole("button", { name: "Set as Default Pipeline" }).click();
  48  |     // Expected: duplicate (and empty) names are rejected. Known gap OBS-23: they are saved.
  49  |     await expect(page.getByText(/duplicate|already exists|unique/i).first()).toBeVisible({ timeout: 8000 });
  50  |   });
  51  | 
  52  |   test("TC_CLI_PIP_004 View description", async ({ page, details, tmpClient, api }) => {
  53  |     const c = await tmpClient({ label: "PIP004" });
  54  |     await api.updateClient(c.id, { description: "<p>QA client description text</p>" });
  55  |     await details.goto(c.id);
  56  |     await details.viewDescription.click();
  57  |     const dlg = dialogNamed(page, "Client Description");
  58  |     await expect(dlg.getByText("QA client description text")).toBeVisible();
  59  |   });
  60  | 
  61  |   test("TC_CLI_PIP_005 Edit description", async ({ page, details, tmpClient }) => {
  62  |     const c = await tmpClient({ label: "PIP005" });
  63  |     await details.goto(c.id);
  64  |     await details.viewDescription.click();
  65  |     await dialogNamed(page, "Client Description").getByRole("button", { name: "Edit" }).click();
  66  |     const dlg = dialogNamed(page, "Edit Client Description");
  67  |     await dlg.locator(".ql-editor").fill("QA edited description");
  68  |     await dlg.getByRole("button", { name: "Save Changes" }).click();
  69  |     await expect(page.getByText("Client description updated.").first()).toBeVisible();
  70  |     await page.reload();
  71  |     await details.viewDescription.click();
  72  |     await expect(dialogNamed(page, "Client Description").getByText("QA edited description")).toBeVisible();
  73  |   });
  74  | 
  75  |   test("TC_CLI_PIP_006 Description does not run scripts", async ({ page, details, tmpClient, api }) => {
  76  |     const c = await tmpClient({ label: "PIP006" });
  77  |     // Stored through the API, as an attacker would — the editor itself escapes typed HTML.
  78  |     await api.updateClient(c.id, { description: `<p>QA xss probe</p><img src="x" onerror="window.__qaXss=1">` });
  79  |     let alerted = false;
  80  |     page.on("dialog", (d) => {
  81  |       alerted = true;
  82  |       void d.dismiss();
  83  |     });
  84  |     await details.goto(c.id);
  85  |     await details.viewDescription.click();
  86  |     await expect(dialogNamed(page, "Client Description").getByText("QA xss probe")).toBeVisible();
  87  |     await page.waitForTimeout(1500);
  88  |     const ran = await page.evaluate(() => (window as any).__qaXss === 1);
> 89  |     expect(ran || alerted, "script in the description must not run (OBS-24)").toBe(false);
      |                                                                               ^ Error: script in the description must not run (OBS-24)
  90  |   });
  91  | 
  92  |   test("TC_CLI_PIP_007 No description yet", async ({ page, details, tmpClient }) => {
  93  |     const c = await tmpClient({ label: "PIP007" });
  94  |     await details.goto(c.id);
  95  |     await details.viewDescription.click();
  96  |     await expect(dialogNamed(page, "Client Description").getByText("No description or document provided.")).toBeVisible();
  97  |   });
  98  | });
  99  | 
  100 | test.describe("Job Openings & Submissions", () => {
  101 |   test("TC_CLI_JS_001 Job Openings empty state", async ({ details, tmpClient }) => {
  102 |     const c = await tmpClient({ label: "JS001" });
  103 |     await details.goto(c.id, "jobs");
  104 |     await expect(details.main.getByRole("heading", { name: "No jobs for this client" })).toBeVisible();
  105 |     await expect(details.main.getByText(/Create the first job for this client/)).toBeVisible();
  106 |     await expect(details.main.getByRole("button", { name: "Create Job" })).toBeVisible();
  107 |   });
  108 | 
  109 |   test("TC_CLI_JS_002 'Create Job' from the client opens Add Job pre-set to the client", async ({ page, details, tmpClient }) => {
  110 |     const c = await tmpClient({ label: "JS002" });
  111 |     await details.goto(c.id, "jobs");
  112 |     await details.main.getByRole("button", { name: "Create Job" }).click();
  113 |     const dlg = page.getByRole("dialog").last();
  114 |     await expect(dlg).toBeVisible();
  115 |     await expect(dlg).toContainText(c.name);
  116 |   });
  117 | 
  118 |   for (const id of ["TC_CLI_JS_003 Client's jobs are listed", "TC_CLI_JS_004 Job title opens the job pipeline"]) {
  119 |     test(id, async () => test.skip(true, "Needs a client with jobs — runs after the Jobs module creates them"));
  120 |   }
  121 | 
  122 |   test("TC_CLI_JS_005 Submissions empty state", async ({ details, tmpClient }) => {
  123 |     const c = await tmpClient({ label: "JS005" });
  124 |     await details.goto(c.id, "submissions");
  125 |     await expect(details.main.getByRole("heading", { name: "No submissions yet" })).toBeVisible();
  126 |     await expect(details.main.getByText("Submit candidates to this client to track reviews, feedback, and hiring decisions.")).toBeVisible();
  127 |   });
  128 | 
  129 |   test("TC_CLI_JS_006 Client's submissions are listed with status tabs", async () => {
  130 |     test.skip(true, "Needs submissions — runs after the Candidates module creates them");
  131 |   });
  132 | });
  133 | 
  134 | test.describe("Engagements", () => {
  135 |   test("TC_CLI_ENG_001 Engagements empty state", async ({ details, tmpClient }) => {
  136 |     const c = await tmpClient({ label: "ENG001" });
  137 |     await details.goto(c.id, "engagements");
  138 |     await expect(details.main.getByRole("heading", { name: /^Notes(\(0\))?$/ })).toBeVisible();
  139 |     await expect(details.main.getByRole("heading", { name: /^Documents(\(0\))?$/ })).toBeVisible();
  140 |     await expect(details.main.getByRole("heading", { name: "No notes yet" })).toBeVisible();
  141 |     await expect(details.main.getByRole("heading", { name: "No documents yet" })).toBeVisible();
  142 |     await expect(details.main.locator("button:has(svg.lucide-plus)")).toHaveCount(2);
  143 |   });
  144 | 
  145 |   async function addNote(page: Page, text: string, opts: { priority?: string; pin?: boolean } = {}) {
  146 |     await engagementPlus(page, 0).click();
  147 |     const dlg = dialogNamed(page, "Add Note");
  148 |     if (opts.priority) await pickOption(page, dlg.getByRole("combobox"), opts.priority);
  149 |     await dlg.locator(".ql-editor").fill(text);
  150 |     if (opts.pin) await dlg.getByRole("checkbox", { name: "Pin this note to the top" }).check();
  151 |     await dlg.getByRole("button", { name: "Add Note" }).click();
  152 |   }
  153 | 
  154 |   test("TC_CLI_ENG_002 Add a note", async ({ page, details, tmpClient }) => {
  155 |     const c = await tmpClient({ label: "ENG002" });
  156 |     await details.goto(c.id, "engagements");
  157 |     await addNote(page, "QA note for client", { priority: "High", pin: true });
  158 |     await expect(page.getByText("Note added successfully").first()).toBeVisible();
  159 |     await expect(details.main.getByText("QA note for client")).toBeVisible();
  160 |     await expect(details.main.getByRole("heading", { name: /^Notes\(1\)$/ })).toBeVisible();
  161 |     // Pinned notes show "Unpin"; priority is shown as a coloured marker, not text.
  162 |     await expect(details.main.getByRole("button", { name: /Unpin/ })).toBeVisible();
  163 |   });
  164 | 
  165 |   test("TC_CLI_ENG_003 Note validation", async ({ page, details, tmpClient }) => {
  166 |     const c = await tmpClient({ label: "ENG003" });
  167 |     await details.goto(c.id, "engagements");
  168 |     await engagementPlus(page, 0).click();
  169 |     const dlg = dialogNamed(page, "Add Note");
  170 |     await dlg.getByRole("button", { name: "Add Note" }).click();
  171 |     await expect(page.getByText("Description is required.").first().or(dlg.getByRole("button", { name: "Add Note" }).and(page.locator("[disabled]")))).toBeVisible();
  172 |     await dlg.locator(".ql-editor").fill("A".repeat(301));
  173 |     await expect(dlg.getByText(/\d+ \/ 300 characters/)).toBeVisible();
  174 |     const count = Number((await dlg.getByText(/\d+ \/ 300 characters/).innerText()).split("/")[0].trim());
  175 |     if (count > 300) {
  176 |       await dlg.getByRole("button", { name: "Add Note" }).click();
  177 |       await expect(page.getByText(/cannot exceed 300|300 characters/).first()).toBeVisible();
  178 |     }
  179 |   });
  180 | 
  181 |   test("TC_CLI_ENG_004 Edit and delete a note", async ({ page, details, tmpClient }) => {
  182 |     const c = await tmpClient({ label: "ENG004" });
  183 |     await details.goto(c.id, "engagements");
  184 |     await addNote(page, "QA note to edit");
  185 |     await expect(page.getByText("Note added successfully").first()).toBeVisible();
  186 |     const note = details.main.locator("div").filter({ hasText: /^QA note to edit/ }).last();
  187 |     await note.hover();
  188 |     await details.main.locator("button:has(svg[class*=pencil]), button:has(svg[class*=pen])").first().click();
  189 |     const dlg = dialogNamed(page, "Edit Note");
```