# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: jobs/signed-in/header.spec.ts >> Job Header >> TC_JOB_HD_012 Delete job from the header
- Location: tests/jobs/signed-in/header.spec.ts:168:3

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: getByText('Job deleted successfully.').first()
Expected: visible
Timeout: 20000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" getByText('Job deleted successfully.').first() with timeout 20000ms
  - waiting for getByText('Job deleted successfully.').first()

```

```yaml
- region "Notifications (F8)":
  - list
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
  - link "Dec 11, 2026":
    - /url: /dashboard/calendar
    - img
    - text: Dec 11, 2026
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
        - columnheader "Select all":
          - checkbox "Select all"
        - columnheader "Job Title"
        - columnheader "Client"
        - columnheader "Status"
        - columnheader "Priority"
        - columnheader "Submissions"
        - columnheader "Openings"
        - columnheader "Actions"
    - rowgroup:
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
      - row "Select row QA-Auto Job Seed 04 JOB-FCAEB6DD QA-Auto Client 01 draft low 0 2":
        - cell "Select row":
          - checkbox "Select row"
        - cell "QA-Auto Job Seed 04 JOB-FCAEB6DD":
          - link "QA-Auto Job Seed 04":
            - /url: /dashboard/jobs/JOB-FCAEB6DD/details
          - paragraph: JOB-FCAEB6DD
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
      - row "Select row QA-Auto Job Seed 03 JOB-6E375A44 QA-Auto Client 01 closed medium 0 2":
        - cell "Select row":
          - checkbox "Select row"
        - cell "QA-Auto Job Seed 03 JOB-6E375A44":
          - link "QA-Auto Job Seed 03":
            - /url: /dashboard/jobs/JOB-6E375A44/details
          - paragraph: JOB-6E375A44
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
  - status
  - text: Showing 1 to 10 of 13 items Show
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
  79  |     await main(page).getByRole("button", { name: "View Description" }).click();
  80  |     const view = page.getByRole("dialog", { name: "Job Description" });
  81  |     await expect(view.getByText("QA-Auto job description")).toBeVisible();
  82  |     await view.getByRole("button", { name: "Edit" }).click();
  83  |     const edit = page.getByRole("dialog", { name: "Edit Job Description" });
  84  |     await edit.locator(".ql-editor").fill("QA updated JD");
  85  |     await edit.getByRole("button", { name: "Save Changes" }).click();
  86  |     await expect(page.getByText("Job description updated.").first()).toBeVisible();
  87  |     await page.reload();
  88  |     await main(page).getByRole("button", { name: "View Description" }).click();
  89  |     await expect(page.getByRole("dialog", { name: "Job Description" }).getByText("QA updated JD")).toBeVisible();
  90  |   });
  91  | 
  92  |   test("TC_JOB_HD_007 Job description does not run scripts", async ({ page, api, tmpJob }) => {
  93  |     const j = await tmpJob({ label: "HD007" });
  94  |     await api.updateJob(j.title, { job_description: `<p>QA xss probe</p><img src="x" onerror="window.__qaXss=1">` });
  95  |     let alerted = false;
  96  |     page.on("dialog", (d) => ((alerted = true), void d.dismiss()));
  97  |     await openJob(page, api, j.title);
  98  |     await main(page).getByRole("button", { name: "View Description" }).click();
  99  |     await expect(page.getByRole("dialog", { name: "Job Description" }).getByText("QA xss probe")).toBeVisible();
  100 |     await page.waitForTimeout(1500);
  101 |     const ran = await page.evaluate(() => (window as any).__qaXss === 1);
  102 |     expect(ran || alerted, "script in the job description must not run (OBS-33)").toBe(false);
  103 |   });
  104 | 
  105 |   test("TC_JOB_HD_008 Outreach instructions", async ({ page, api, tmpJob }) => {
  106 |     const j = await tmpJob({ label: "HD008" });
  107 |     await openJob(page, api, j.title);
  108 |     await main(page).getByRole("button", { name: "Outreach Instructions" }).click();
  109 |     const dlg = page.getByRole("dialog").last();
  110 |     const box = dlg.getByRole("textbox");
  111 |     await box.fill("A".repeat(2001));
  112 |     expect((await box.inputValue()).length).toBeLessThanOrEqual(2000);
  113 |     await expect(dlg.getByText("2000/2000")).toBeVisible();
  114 |     await box.fill("Ask if they can join within 30 days.");
  115 |     await dlg.getByRole("button", { name: "Save Changes" }).click();
  116 |     await expect(page.getByText("Outreach call instructions updated.").first()).toBeVisible();
  117 |   });
  118 | 
  119 |   test("TC_JOB_HD_009 Share job link", async ({ page, api, context }) => {
  120 |     await context.grantPermissions(["clipboard-read", "clipboard-write"]);
  121 |     await openJob(page, api, REF_JOB);
  122 |     await main(page).getByRole("button", { name: "Share Job" }).click();
  123 |     const dlg = page.getByRole("dialog", { name: `Share ${REF_JOB}` });
  124 |     await expect(dlg.getByText("Share the job's link, or invite people to apply by email.")).toBeVisible();
  125 |     const link = await dlg.getByRole("textbox").first().inputValue();
  126 |     expect(link).toMatch(/^https:\/\/candidate\.qa\.procyonts\.com\/jobs\/[0-9a-f-]{36}/);
  127 |     await dlg.getByRole("button", { name: "Copy link" }).click();
  128 |     await expect(dlg.getByRole("button", { name: "Copied" })).toBeVisible();
  129 |     await expect(dlg.getByText(/^(Public|Private):/)).toBeVisible();
  130 |   });
  131 | 
  132 |   test("TC_JOB_HD_010 Invite candidates by email", async ({ page, api }) => {
  133 |     await openJob(page, api, REF_JOB);
  134 |     await main(page).getByRole("button", { name: "Share Job" }).click();
  135 |     const dlg = page.getByRole("dialog", { name: `Share ${REF_JOB}` });
  136 |     const emails = dlg.getByRole("textbox", { name: "Email addresses (press Enter after each one)" });
  137 |     for (const e of ["bad@", `x@qa-no-such-domain-${Date.now()}.com`, `qa-invite-${Date.now()}@mailinator.com`]) {
  138 |       await emails.fill(e);
  139 |       await emails.press("Enter");
  140 |     }
  141 |     await expect(dlg.getByText(/Not a valid email address/).first()).toBeVisible();
  142 |     await expect(dlg.getByText(/Domain doesn't exist/).first()).toBeVisible();
  143 |     // Invalid addresses stay as red chips, count toward the 10, and block sending until removed
  144 |     await expect(dlg.getByText("3 of 10 people")).toBeVisible();
  145 |     await expect(dlg.getByRole("button", { name: "Send invites" })).toBeDisabled();
  146 |     for (const bad of ["bad@", "x@qa-no-such-domain"]) {
  147 |       await dlg.locator("span, div").filter({ hasText: new RegExp(`^${bad.replace(/[.@]/g, "\\$&")}`) }).last().getByRole("button").click();
  148 |     }
  149 |     await expect(dlg.getByText("1 of 10 people")).toBeVisible();
  150 |     await dlg.getByRole("button", { name: "Send invites" }).click();
  151 |     await expect(page.getByText("1 invite sent").first()).toBeVisible();
  152 |     await expect(dlg.getByText("Invited").first()).toBeVisible();
  153 |   });
  154 | 
  155 |   test("TC_JOB_HD_011 Invite limit of 10 people", async ({ page, api }) => {
  156 |     await openJob(page, api, REF_JOB);
  157 |     await main(page).getByRole("button", { name: "Share Job" }).click();
  158 |     const dlg = page.getByRole("dialog", { name: `Share ${REF_JOB}` });
  159 |     const emails = dlg.getByRole("textbox", { name: "Email addresses (press Enter after each one)" });
  160 |     for (let i = 1; i <= 10; i++) {
  161 |       await emails.fill(`qa-limit-${i}@mailinator.com`);
  162 |       await emails.press("Enter");
  163 |     }
  164 |     await expect(dlg.getByText("10 of 10 people")).toBeVisible();
  165 |     await expect(dlg.getByPlaceholder("Limit reached: up to 10 people at a time").first()).toBeVisible();
  166 |   });
  167 | 
  168 |   test("TC_JOB_HD_012 Delete job from the header", async ({ page, api }) => {
  169 |     const { client_id } = (await api.clientByName("QA-Auto Client 01"))!;
  170 |     const title = `QA-Auto Tmp Job ${Date.now()} HD012`;
  171 |     await api.createJob({ job_title: title, client_id });
  172 |     try {
  173 |       await openJob(page, api, title);
  174 |       await kebab(page).click();
  175 |       await page.getByRole("menuitem", { name: "Delete Job" }).click();
  176 |       const dlg = page.getByRole("alertdialog").or(page.getByRole("dialog")).filter({ hasText: "Delete Job?" });
  177 |       await expect(dlg).toContainText(`Are you sure you want to delete ${title}`);
  178 |       await dlg.getByRole("button", { name: "Delete", exact: true }).click();
> 179 |       await expect(page.getByText("Job deleted successfully.").first()).toBeVisible();
      |                                                                         ^ Error: expect(locator).toBeVisible() failed
  180 |       await expect(page).toHaveURL(/\/dashboard\/jobs$/);
  181 |       expect(await api.jobByTitle(title)).toBeUndefined();
  182 |     } finally {
  183 |       const j = await api.jobByTitle(title).catch(() => undefined);
  184 |       if (j) await api.deleteJobFully(j.job_id).catch(() => {});
  185 |     }
  186 |   });
  187 | });
  188 | 
```