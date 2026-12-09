# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: jobs/signed-in/create-steps.spec.ts >> Create Job — Pipeline / Application Form / Review & Publish >> TC_JOB_CV_002 Publish a job
- Location: tests/jobs/signed-in/create-steps.spec.ts:245:3

# Error details

```
Error: opens the new job after publishing (OBS-53)

expect(page).toHaveURL(expected) failed

Expected pattern: /\/dashboard\/jobs\/JOB-[A-Z0-9]+\/details/
Received string:  "https://xats.qa.procyonts.com/dashboard/jobs"
Timeout: 10000ms

Call log:
  - opens the new job after publishing (OBS-53) with timeout 10000ms
    23 × locator resolved to <html lang="en" class="h-full">…</html>
       - unexpected value "https://xats.qa.procyonts.com/dashboard/jobs"

```

```yaml
- region "Notifications (F8)":
  - list
- heading [level=2]
- complementary:
  - navigation:
    - link:
      - /url: /dashboard
      - img
    - link:
      - /url: /dashboard/jobs
      - img
    - link:
      - /url: /dashboard/candidates
      - img
    - link:
      - /url: /dashboard/clients
      - img
    - link:
      - /url: /dashboard/sourcing
      - img
    - link:
      - /url: /dashboard/automation
      - img
    - link:
      - /url: /dashboard/reports
      - img
    - link:
      - /url: /dashboard/settings
      - img
- banner:
  - img "XATZ Logo"
  - text: XATZ
  - link "Dec 9, 2026":
    - /url: /dashboard/calendar
    - img
    - text: Dec 9, 2026
  - button "Notifications":
    - img
  - text: Admin
  - button "SS"
- main:
  - heading "Jobs" [level=2]
  - button "Export":
    - img
    - text: Export
  - button "Create Job":
    - img
    - text: Create Job
  - button "All":
    - text: All
    - img
  - img
  - textbox "Search ..."
  - button "All Status":
    - text: All Status
    - img
  - button "All Priorities":
    - text: All Priorities
    - img
  - button "Edit Columns":
    - img
    - text: Edit Columns
  - table:
    - rowgroup:
      - row "Select all Job Title Client Status Priority Submissions Openings Actions":
        - button "Select all" [disabled]:
          - checkbox "Select all" [disabled]
        - button "Job Title" [disabled]
        - button "Client" [disabled]
        - button "Status" [disabled]
        - button "Priority" [disabled]
        - button "Submissions" [disabled]
        - button "Openings" [disabled]
        - button "Actions" [disabled]
    - rowgroup:
      - row "Select row QA-Auto Tmp Job 179679586519496 CV002 JOB-4B9A8489 QA-Auto Client 01 open medium 0 2":
        - cell "Select row":
          - checkbox "Select row"
        - cell "QA-Auto Tmp Job 179679586519496 CV002 JOB-4B9A8489":
          - link "QA-Auto Tmp Job 179679586519496 CV002":
            - /url: /dashboard/jobs/JOB-4B9A8489/details
          - paragraph: JOB-4B9A8489
        - cell "QA-Auto Client 01":
          - paragraph: QA-Auto Client 01
        - cell "open":
          - text: open
          - img
        - cell "medium":
          - text: medium
          - img
        - cell "0":
          - text: "0"
          - img
        - cell "2":
          - paragraph: "2"
        - cell:
          - button:
            - img
      - row "Select row QA-Auto Tmp Job 179679586437237 EN005 JOB-FCCF52C4 QA-Auto Client 01 open medium 0 2":
        - cell "Select row":
          - checkbox "Select row"
        - cell "QA-Auto Tmp Job 179679586437237 EN005 JOB-FCCF52C4":
          - link "QA-Auto Tmp Job 179679586437237 EN005":
            - /url: /dashboard/jobs/JOB-FCCF52C4/details
          - paragraph: JOB-FCCF52C4
        - cell "QA-Auto Client 01":
          - paragraph: QA-Auto Client 01
        - cell "open":
          - text: open
          - img
        - cell "medium":
          - text: medium
          - img
        - cell "0":
          - text: "0"
          - img
        - cell "2":
          - paragraph: "2"
        - cell:
          - button:
            - img
      - row "Select row QA-Auto Job Seed 12 JOB-144980BD QA-Auto Client 01 draft low 0 2":
        - cell "Select row":
          - checkbox "Select row"
        - cell "QA-Auto Job Seed 12 JOB-144980BD":
          - link "QA-Auto Job Seed 12":
            - /url: /dashboard/jobs/JOB-144980BD/details
          - paragraph: JOB-144980BD
        - cell "QA-Auto Client 01":
          - paragraph: QA-Auto Client 01
        - cell "draft":
          - text: draft
          - img
        - cell "low":
          - text: low
          - img
        - cell "0":
          - text: "0"
          - img
        - cell "2":
          - paragraph: "2"
        - cell:
          - button:
            - img
      - row "Select row QA-Auto Job Seed 11 JOB-D6776045 QA-Auto Client 01 closed medium 0 2":
        - cell "Select row":
          - checkbox "Select row"
        - cell "QA-Auto Job Seed 11 JOB-D6776045":
          - link "QA-Auto Job Seed 11":
            - /url: /dashboard/jobs/JOB-D6776045/details
          - paragraph: JOB-D6776045
        - cell "QA-Auto Client 01":
          - paragraph: QA-Auto Client 01
        - cell "closed":
          - text: closed
          - img
        - cell "medium":
          - text: medium
          - img
        - cell "0":
          - text: "0"
          - img
        - cell "2":
          - paragraph: "2"
        - cell:
          - button:
            - img
      - row "Select row QA-Auto Job Seed 10 JOB-B2A62AB5 QA-Auto Client 01 on hold high 0 2":
        - cell "Select row":
          - checkbox "Select row"
        - cell "QA-Auto Job Seed 10 JOB-B2A62AB5":
          - link "QA-Auto Job Seed 10":
            - /url: /dashboard/jobs/JOB-B2A62AB5/details
          - paragraph: JOB-B2A62AB5
        - cell "QA-Auto Client 01":
          - paragraph: QA-Auto Client 01
        - cell "on hold":
          - text: on hold
          - img
        - cell "high":
          - text: high
          - img
        - cell "0":
          - text: "0"
          - img
        - cell "2":
          - paragraph: "2"
        - cell:
          - button:
            - img
      - row "Select row QA-Auto Job Seed 09 JOB-2A12E07F QA-Auto Client 01 open critical 0 2":
        - cell "Select row":
          - checkbox "Select row"
        - cell "QA-Auto Job Seed 09 JOB-2A12E07F":
          - link "QA-Auto Job Seed 09":
            - /url: /dashboard/jobs/JOB-2A12E07F/details
          - paragraph: JOB-2A12E07F
        - cell "QA-Auto Client 01":
          - paragraph: QA-Auto Client 01
        - cell "open":
          - text: open
          - img
        - cell "critical":
          - text: critical
          - img
        - cell "0":
          - text: "0"
          - img
        - cell "2":
          - paragraph: "2"
        - cell:
          - button:
            - img
      - row "Select row QA-Auto Job Seed 08 JOB-FD7CF64F QA-Auto Client 01 draft low 0 2":
        - cell "Select row":
          - checkbox "Select row"
        - cell "QA-Auto Job Seed 08 JOB-FD7CF64F":
          - link "QA-Auto Job Seed 08":
            - /url: /dashboard/jobs/JOB-FD7CF64F/details
          - paragraph: JOB-FD7CF64F
        - cell "QA-Auto Client 01":
          - paragraph: QA-Auto Client 01
        - cell "draft":
          - text: draft
          - img
        - cell "low":
          - text: low
          - img
        - cell "0":
          - text: "0"
          - img
        - cell "2":
          - paragraph: "2"
        - cell:
          - button:
            - img
      - row "Select row QA-Auto Job Seed 07 JOB-39D618D2 QA-Auto Client 01 closed medium 0 2":
        - cell "Select row":
          - checkbox "Select row"
        - cell "QA-Auto Job Seed 07 JOB-39D618D2":
          - link "QA-Auto Job Seed 07":
            - /url: /dashboard/jobs/JOB-39D618D2/details
          - paragraph: JOB-39D618D2
        - cell "QA-Auto Client 01":
          - paragraph: QA-Auto Client 01
        - cell "closed":
          - text: closed
          - img
        - cell "medium":
          - text: medium
          - img
        - cell "0":
          - text: "0"
          - img
        - cell "2":
          - paragraph: "2"
        - cell:
          - button:
            - img
      - row "Select row QA-Auto Job Seed 06 JOB-B3CB8D6F QA-Auto Client 01 on hold high 0 2":
        - cell "Select row":
          - checkbox "Select row"
        - cell "QA-Auto Job Seed 06 JOB-B3CB8D6F":
          - link "QA-Auto Job Seed 06":
            - /url: /dashboard/jobs/JOB-B3CB8D6F/details
          - paragraph: JOB-B3CB8D6F
        - cell "QA-Auto Client 01":
          - paragraph: QA-Auto Client 01
        - cell "on hold":
          - text: on hold
          - img
        - cell "high":
          - text: high
          - img
        - cell "0":
          - text: "0"
          - img
        - cell "2":
          - paragraph: "2"
        - cell:
          - button:
            - img
      - row "Select row QA-Auto Job Seed 05 JOB-3211C281 QA-Auto Client 01 open critical 0 2":
        - cell "Select row":
          - checkbox "Select row"
        - cell "QA-Auto Job Seed 05 JOB-3211C281":
          - link "QA-Auto Job Seed 05":
            - /url: /dashboard/jobs/JOB-3211C281/details
          - paragraph: JOB-3211C281
        - cell "QA-Auto Client 01":
          - paragraph: QA-Auto Client 01
        - cell "open":
          - text: open
          - img
        - cell "critical":
          - text: critical
          - img
        - cell "0":
          - text: "0"
          - img
        - cell "2":
          - paragraph: "2"
        - cell:
          - button:
            - img
  - status
  - text: Showing 1 to 10 of 15 items Show
  - combobox:
    - option "10" [selected]
    - option "20"
  - button "Previous" [disabled]
  - button "1"
  - button "2"
  - button "Next"
- alert
```

# Test source

```ts
  154 |     await stageInputs(page).nth(1).fill("HR");
  155 |     await stageInputs(page).nth(2).fill("");
  156 |     await page.getByRole("dialog").last().getByRole("button", { name: "Next: Application Form" }).click();
  157 |     // Expected: empty / duplicate names rejected. Known gap (OBS-23 pattern): accepted.
  158 |     await expect(step(page, "Application Form"), "should stay on the pipeline step").toHaveCount(0, { timeout: 5000 });
  159 |   });
  160 | 
  161 |   // ---------------- Step 3: Application Form ----------------
  162 |   test("TC_JOB_CA_001 Application form defaults", async ({ page }) => {
  163 |     await toPipeline(page, { workMode: "Hybrid" });
  164 |     await toApplicationForm(page);
  165 |     const dlg = step(page, "Application Form");
  166 |     await expect(dlg.getByText(/We already get these from every candidate/)).toBeVisible();
  167 |     for (const sw of ["Ask for LinkedIn profile", "Ask for portfolio link"]) await expect(dlg.getByRole("switch", { name: sw })).toBeChecked();
  168 |     await expect(dlg.getByRole("switch", { name: /Ask if they would relocate/ })).toBeChecked();
  169 |     await expect(dlg.getByText("0 of 15 questions")).toBeVisible();
  170 |   });
  171 | 
  172 |   test("TC_JOB_CA_002 Add questions of each type", async ({ page }) => {
  173 |     await toPipeline(page);
  174 |     await toApplicationForm(page);
  175 |     const dlg = step(page, "Application Form");
  176 |     const types = ["Short text", "Yes / No", "Single choice", "Multiple choice"];
  177 |     for (const [i, t] of types.entries()) {
  178 |       await dlg.getByRole("button", { name: "Add Question" }).click();
  179 |       await dlg.getByRole("textbox", { name: "e.g. How many years have you worked with React?" }).last().fill(`QA question ${i + 1}`);
  180 |       await dlg.getByRole("combobox").last().selectOption(t);
  181 |       if (t.endsWith("choice")) {
  182 |         const opts = dlg.getByPlaceholder(/option/i);
  183 |         await expect(opts.first()).toBeVisible();
  184 |         const n = await opts.count();
  185 |         for (let k = 0; k < Math.max(n, 2); k++) await opts.nth(k).fill(`Option ${k + 1}`);
  186 |       }
  187 |     }
  188 |     await dlg.getByRole("checkbox", { name: "Required" }).first().check();
  189 |     await expect(dlg.getByText("4 of 15 questions")).toBeVisible();
  190 |     await toReview(page);
  191 |     await expect(step(page, "Review & Publish").getByText(/Application form · 4 question/)).toBeVisible();
  192 |   });
  193 | 
  194 |   test("TC_JOB_CA_003 Question validation", async ({ page }) => {
  195 |     await toPipeline(page);
  196 |     await toApplicationForm(page);
  197 |     const dlg = step(page, "Application Form");
  198 |     await dlg.getByRole("button", { name: "Add Question" }).click();
  199 |     await dlg.getByRole("button", { name: "Next: Review & Publish" }).click();
  200 |     await expect(dlg.getByText("Write the question.").first()).toBeVisible();
  201 |     await expect(page.getByText("Fix the questions marked in red.").first()).toBeVisible();
  202 |     const q = dlg.getByRole("textbox", { name: "e.g. How many years have you worked with React?" });
  203 |     await q.first().fill("Same question");
  204 |     await dlg.getByRole("button", { name: "Add Question" }).click();
  205 |     await q.last().fill("Same question");
  206 |     await dlg.getByRole("button", { name: "Next: Review & Publish" }).click();
  207 |     await expect(dlg.getByText("This question already exists.").first()).toBeVisible();
  208 |     await q.last().fill("A".repeat(201));
  209 |     expect((await q.last().inputValue()).length).toBeLessThanOrEqual(200);
  210 |   });
  211 | 
  212 |   test("TC_JOB_CA_004 Question limit", async ({ page }) => {
  213 |     await toPipeline(page);
  214 |     await toApplicationForm(page);
  215 |     const dlg = step(page, "Application Form");
  216 |     for (let i = 0; i < 15; i++) await dlg.getByRole("button", { name: "Add Question" }).click();
  217 |     await expect(dlg.getByText("15 of 15 questions")).toBeVisible();
  218 |     await expect(dlg.getByRole("button", { name: "Add Question" })).toBeDisabled();
  219 |     await expect(dlg.getByText("You can add up to 15 questions.").first()).toBeVisible();
  220 |   });
  221 | 
  222 |   test("TC_JOB_CA_005 Import questions from a template", async ({ page }) => {
  223 |     await toPipeline(page);
  224 |     await toApplicationForm(page);
  225 |     await step(page, "Application Form").getByRole("button", { name: "Import from Existing Templates" }).click();
  226 |     const first = page.getByRole("dialog").last().getByRole("button").filter({ hasText: /question/i }).first();
  227 |     test.skip(!(await first.waitFor({ timeout: 5000 }).then(() => true, () => false)), "No application-form templates on QA yet");
  228 |     await first.click();
  229 |     await expect(page.getByText(/Added \d+ question/).first()).toBeVisible();
  230 |   });
  231 | 
  232 |   // ---------------- Step 4: Review & Publish ----------------
  233 |   test("TC_JOB_CV_001 Review summary and Edit links", async ({ page }) => {
  234 |     await toPipeline(page, { workMode: "Hybrid" });
  235 |     await toApplicationForm(page);
  236 |     await toReview(page);
  237 |     const dlg = step(page, "Review & Publish");
  238 |     await expect(dlg.getByText(/· QA-Auto Client 01 · Hybrid · Chennai · 2 opening\(s\)/)).toBeVisible();
  239 |     await expect(dlg.getByText(/Pipeline · 5 stages/)).toBeVisible();
  240 |     await expect(dlg.getByText(/Application form · 0 questions/)).toBeVisible();
  241 |     await dlg.getByRole("button", { name: "Edit" }).nth(1).click();
  242 |     await expect(page.getByRole("dialog").last().getByRole("heading", { name: /Pipeline/ })).toBeVisible();
  243 |   });
  244 | 
  245 |   test("TC_JOB_CV_002 Publish a job", async ({ page, api, jobs }) => {
  246 |     const { title } = await toPipeline(page, { label: "CV002" });
  247 |     created.push(title);
  248 |     await toApplicationForm(page);
  249 |     await toReview(page);
  250 |     await careerPageOff(page);
  251 |     await step(page, "Review & Publish").getByRole("button", { name: "Publish" }).click();
  252 |     await expect(page.getByText("The job is open for applications.").first()).toBeVisible();
  253 |     // Expected: opens the new job. Observed earlier: stays on the list (soft).
> 254 |     await expect.soft(page, "opens the new job after publishing (OBS-53)").toHaveURL(/\/dashboard\/jobs\/JOB-[A-Z0-9]+\/details/, { timeout: 10_000 });
      |                                                                            ^ Error: opens the new job after publishing (OBS-53)
  255 |     const job = await api.jobByTitle(title);
  256 |     expect(job?.status).toBe("Open");
  257 |     await jobs.goto();
  258 |     await jobs.searchFor(title);
  259 |     await expect(jobs.row(title)).toBeVisible();
  260 |   });
  261 | 
  262 |   test("TC_JOB_CV_003 Save as draft", async ({ page, api }) => {
  263 |     const { title } = await toPipeline(page, { label: "CV003" });
  264 |     created.push(title);
  265 |     await toApplicationForm(page);
  266 |     await toReview(page);
  267 |     await careerPageOff(page);
  268 |     await step(page, "Review & Publish").getByRole("button", { name: "Save as Draft" }).click();
  269 |     await expect(page.getByText(/Candidates can.t see it yet/).first()).toBeVisible();
  270 |     expect((await api.jobByTitle(title))?.status).toBe("Draft");
  271 |   });
  272 | 
  273 |   test("TC_JOB_CV_004 Visibility settings saved with the job", async ({ page, api }) => {
  274 |     const { title } = await toPipeline(page, { label: "CV004" });
  275 |     created.push(title);
  276 |     await toApplicationForm(page);
  277 |     await toReview(page);
  278 |     await careerPageOff(page);
  279 |     await // Switches have no accessible names: 0 career page · 1 XATZ Jobs · 2 client name · 3 salary · 4 notify team
  280 |     await step(page, "Review & Publish").getByRole("switch").nth(2).click();
  281 |     await step(page, "Review & Publish").getByRole("button", { name: "Publish" }).click();
  282 |     await expect(page.getByText("The job is open for applications.").first()).toBeVisible();
  283 |     const j = await api.jobByTitle(title);
  284 |     await page.goto(`/dashboard/jobs/${j!.job_code}/details`);
  285 |     const card = page.getByRole("main").locator("div").filter({ hasText: /^Visibility/ }).first();
  286 |     await expect(page.getByRole("main").getByText(/Client name to candidates/).locator("xpath=following::*[1]")).toHaveText(/Shown/);
  287 |     await expect(page.getByRole("main").getByText(/^Show on career page$/).locator("xpath=following::*[1]")).toHaveText(/off|no|hidden/i);
  288 |     void card;
  289 |   });
  290 | 
  291 |   test("TC_JOB_CV_005 Career Page not published", async () => {
  292 |     test.skip(true, "ON HOLD: Career Page gate — see test case remarks");
  293 |   });
  294 | 
  295 |   test("TC_JOB_CV_006 Salary to candidates validation", async ({ page }) => {
  296 |     await toPipeline(page);
  297 |     await toApplicationForm(page);
  298 |     await toReview(page);
  299 |     await careerPageOff(page);
  300 |     const dlg = step(page, "Review & Publish");
  301 |     await dlg.getByRole("switch").nth(3).click(); // unnamed switch: "Show salary to candidates"
  302 |     await dlg.getByRole("button", { name: "Publish" }).click();
  303 |     await expect(page.getByText("Enter the salary, or turn this off.").first()).toBeVisible();
  304 |     await dlg.getByPlaceholder(/Minimum/i).or(dlg.getByRole("spinbutton").first()).first().fill("90000");
  305 |     await dlg.getByPlaceholder(/Maximum/i).or(dlg.getByRole("spinbutton").nth(1)).first().fill("50000");
  306 |     await dlg.getByRole("button", { name: "Publish" }).click();
  307 |     await expect(page.getByText(/Minimum can.t be more than the maximum/).first()).toBeVisible();
  308 |   });
  309 | 
  310 |   test("TC_JOB_CV_007 Application deadline and replies", async ({ page }) => {
  311 |     await toPipeline(page);
  312 |     await toApplicationForm(page);
  313 |     await toReview(page);
  314 |     await careerPageOff(page);
  315 |     const dlg = step(page, "Review & Publish");
  316 |     const y = new Date(Date.now() - 86_400_000).toISOString().slice(0, 10);
  317 |     await dlg.locator('input[type="date"]').fill(y);
  318 |     await dlg.getByRole("button", { name: "Publish" }).click();
  319 |     await expect(page.getByText("Choose today or a later date.").first()).toBeVisible();
  320 |   });
  321 | });
  322 | 
```