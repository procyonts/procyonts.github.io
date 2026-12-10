# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: settings/signed-in/bulk-upload-jobs.spec.ts >> TC_SET_BUJ_005 Upload valid jobs
- Location: tests/settings/signed-in/bulk-upload-jobs.spec.ts:136:1

# Error details

```
Error: rows built from the downloaded template are created (OBS-123)

expect(locator).toContainText(expected) failed

Locator: getByRole('main').getByText(/^Upload complete:/)
Expected substring: "2 created"
Received string:    "Upload complete: 0 created, 0 skipped, 2 failed."
Timeout: 20000ms

Call log:
  - rows built from the downloaded template are created (OBS-123) getByRole('main').getByText(/^Upload complete:/) with timeout 20000ms
  - waiting for getByRole('main').getByText(/^Upload complete:/)
    41 × locator resolved to <p class="text-sm font-medium text-green-800">…</p>
       - unexpected value "Upload complete: 0 created, 0 skipped, 2 failed."

```

```yaml
- paragraph: "Upload complete: 0 created, 0 skipped, 2 failed."
```

# Test source

```ts
  40  |     secondary_skills: "Docker",
  41  |     min_budget: "80000",
  42  |     max_budget: "120000",
  43  |     currency: "USD",
  44  |     location: "San Francisco",
  45  |     street: "123 Market St",
  46  |     city: "San Francisco",
  47  |     state: "California",
  48  |     country: "United States",
  49  |     pin_code: "94105",
  50  |     ...over,
  51  |   };
  52  |   v.number_of_positions = v.number_of_openings; // same value under either column name (OBS-123)
  53  |   return HEADER.split(",").map((k) => (/[",]/.test(v[k]) ? `"${v[k].replace(/"/g, '""')}"` : v[k])).join(",");
  54  | }
  55  | const csv = (...rows: string[]) => Buffer.from([HEADER, ...rows].join("\n") + "\n");
  56  | const templateCsv = (...rows: string[]) => Buffer.from([TEMPLATE_HEADER, ...rows].join("\n") + "\n");
  57  | const titleOf = (row: string) => row.split(",")[0].replace(/^"|"$/g, "");
  58  | 
  59  | const test = base.extend<{ api: XatsApi }>({
  60  |   storageState: ADMIN_STATE,
  61  |   api: async ({}, use) => {
  62  |     const api = await XatsApi.fromState(ADMIN_STATE);
  63  |     await use(api);
  64  |     await api.dispose();
  65  |   },
  66  | });
  67  | test.describe.configure({ mode: "default" }); // one worker: the cleanup sweep must not hit another test's jobs
  68  | for (const hook of [test.beforeAll, test.afterAll]) {
  69  |   hook(async () => {
  70  |     const api = await XatsApi.fromState(ADMIN_STATE);
  71  |     await api.deleteJobsByPrefix(PREFIX);
  72  |     await api.dispose();
  73  |   });
  74  | }
  75  | 
  76  | const main = (page: Page) => page.getByRole("main");
  77  | const fileInput = (page: Page) => main(page).locator("input[type=file]");
  78  | const uploadBtn = (page: Page) => main(page).getByRole("button", { name: "Upload", exact: true });
  79  | const summary = (page: Page) => main(page).getByText(/^Upload complete:/);
  80  | const resultRow = (page: Page, text: string) => main(page).getByRole("table").getByRole("row").filter({ hasText: text });
  81  | const alert = (page: Page) => main(page).getByRole("alert");
  82  | 
  83  | async function openJobsTab(page: Page) {
  84  |   await page.goto("/dashboard/settings/bulk-upload/jobs");
  85  |   await expect(main(page).getByRole("heading", { level: 1, name: "Bulk Upload" })).toBeVisible();
  86  | }
  87  | async function upload(page: Page, buffer: Buffer, name = "qa-jobs.csv") {
  88  |   await fileInput(page).setInputFiles({ name, mimeType: "text/csv", buffer });
  89  |   await expect(uploadBtn(page)).toBeEnabled();
  90  |   await uploadBtn(page).click();
  91  | }
  92  | 
  93  | test("TC_SET_BUJ_001 Jobs tab layout", async ({ page }) => {
  94  |   await openJobsTab(page);
  95  |   await expect(main(page).getByText("Import jobs in bulk using a CSV file. Download the template to get started.")).toBeVisible();
  96  |   await expect(main(page).getByText("Use this CSV template to prepare your job data before uploading.")).toBeVisible();
  97  |   await expect(main(page).getByRole("button", { name: "Download template" })).toBeVisible();
  98  |   await expect(main(page).getByRole("button", { name: "View accepted values" })).toBeVisible();
  99  |   await expect(main(page).getByText("Drag and drop your CSV file here, or click to browse")).toBeVisible();
  100 |   await expect(uploadBtn(page)).toBeDisabled();
  101 | });
  102 | 
  103 | test("TC_SET_BUJ_002 Download the job template", async ({ page }) => {
  104 |   await openJobsTab(page);
  105 |   const [dl] = await Promise.all([page.waitForEvent("download"), main(page).getByRole("button", { name: "Download template" }).click()]);
  106 |   expect(dl.suggestedFilename()).toMatch(/\.csv$/);
  107 |   const header = fs.readFileSync(await dl.path(), "utf8").split(/\r?\n/)[0].split(",");
  108 |   for (const col of ["job_title", "client_name", "number_of_openings", "job_type", "work_mode", "priority", "min_exp", "max_exp", "primary_skills", "job_description"]) {
  109 |     expect(header, `template has mandatory column ${col}`).toContain(col);
  110 |   }
  111 | });
  112 | 
  113 | test("TC_SET_BUJ_003 Accepted values dialog", async ({ page }) => {
  114 |   await openJobsTab(page);
  115 |   await main(page).getByRole("button", { name: "View accepted values" }).click();
  116 |   const d = page.getByRole("dialog", { name: "Accepted values for job bulk upload" });
  117 |   await expect(d).toBeVisible();
  118 |   await expect(d).toContainText("Job Title, Client Name, Number of Openings, Job Type, Work Mode, Priority, Minimum Experience, Maximum Experience, Primary Skills, Job Description.");
  119 |   for (const [field, sample] of [["Job status", "Open, Closed, On hold, Draft"], ["Priority", "Critical, High, Medium, Low"], ["Work mode", "On-site, Remote, Hybrid"], ["Currency", "INR, USD, EUR, GBP"]]) {
  120 |     await expect(d.getByRole("row").filter({ hasText: field }).first()).toContainText(sample);
  121 |   }
  122 |   await d.getByRole("button", { name: "Got it" }).click();
  123 |   await expect(d).toBeHidden();
  124 | });
  125 | 
  126 | test("TC_SET_BUJ_004 Non-CSV / over 5 MB refused", async ({ page }) => {
  127 |   await openJobsTab(page);
  128 |   await fileInput(page).setInputFiles({ name: "jobs.xlsx", mimeType: "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet", buffer: Buffer.from("x") });
  129 |   await expect(alert(page).filter({ hasText: "Only CSV files are accepted." })).toBeVisible();
  130 |   await expect(uploadBtn(page)).toBeDisabled();
  131 |   await fileInput(page).setInputFiles({ name: "big.csv", mimeType: "text/csv", buffer: Buffer.concat([csv(jobRow()), Buffer.alloc(6 * 1024 * 1024, "#")]) });
  132 |   await expect(alert(page).filter({ hasText: /File exceeds the 5 MB size limit/ })).toBeVisible();
  133 |   await expect(uploadBtn(page)).toBeDisabled();
  134 | });
  135 | 
  136 | test("TC_SET_BUJ_005 Upload valid jobs", async ({ page, api }) => {
  137 |   const a = jobRow(), b = jobRow({ work_mode: "HYBRID", priority: "MEDIUM", job_type: "Contract" });
  138 |   await openJobsTab(page);
  139 |   await upload(page, templateCsv(a, b)); // the template's own columns
> 140 |   await expect(summary(page), "rows built from the downloaded template are created (OBS-123)").toContainText("2 created");
      |                                                                                                ^ Error: rows built from the downloaded template are created (OBS-123)
  141 |   await expect(summary(page)).toContainText("0 failed");
  142 |   for (const r of [a, b]) await expect(resultRow(page, titleOf(r))).toContainText("Success");
  143 |   for (const r of [a, b]) {
  144 |     const job = await api.jobByTitle(titleOf(r));
  145 |     expect(job, `${titleOf(r)} exists`).toBeTruthy();
  146 |     expect(JSON.stringify(job)).toContain(REF_CLIENT.client_name);
  147 |   }
  148 |   await main(page).getByRole("link", { name: /Proceed to Jobs/ }).click();
  149 |   await expect(page).toHaveURL(/\/dashboard\/jobs/);
  150 | });
  151 | 
  152 | test("TC_SET_BUJ_006 Invalid job rows", async ({ page, api }) => {
  153 |   const rows = {
  154 |     unknownClient: jobRow({ client_name: "No Such Client QA" }),
  155 |     minOverMax: jobRow({ min_exp: "8", max_exp: "3" }),
  156 |     zeroOpenings: jobRow({ number_of_openings: "0" }),
  157 |     badWorkMode: jobRow({ work_mode: "Space" }),
  158 |     noDescription: jobRow({ job_description: "" }),
  159 |   };
  160 |   await openJobsTab(page);
  161 |   await upload(page, csv(...Object.values(rows)));
  162 |   await expect(summary(page)).toBeVisible();
  163 |   for (const [label, r] of Object.entries(rows)) {
  164 |     const row = resultRow(page, titleOf(r));
  165 |     const obs = label === "minOverMax" ? " (OBS-124)" : "";
  166 |     await expect.soft(row, `${label} is refused with a reason${obs}`).toContainText("Failed");
  167 |     expect.soft(await api.jobByTitle(titleOf(r)), `${label} not created${obs}`).toBeFalsy();
  168 |   }
  169 |   });
  170 | 
  171 | test("TC_SET_BUJ_007 On-site job without location", async ({ page, api }) => {
  172 |   const r = jobRow({ work_mode: "On-site", location: "", street: "", city: "", state: "", country: "", pin_code: "" });
  173 |   await openJobsTab(page);
  174 |   await upload(page, csv(r));
  175 |   await expect(summary(page)).toBeVisible();
  176 |   expect(await api.jobByTitle(titleOf(r)), "job is still created").toBeTruthy();
  177 |   await expect(resultRow(page, titleOf(r)), "a location warning is shown (OBS-125)").toContainText(/location|relocat|warning/i);
  178 | });
  179 | 
  180 | test("TC_SET_BUJ_008 Script in job title / description", async ({ page, api }) => {
  181 |   const title = `${PREFIX} <img src=x onerror=alert(1)> ${Date.now() % 100000}`;
  182 |   let dialog = false;
  183 |   page.on("dialog", async (d) => { dialog = true; await d.dismiss(); });
  184 |   await openJobsTab(page);
  185 |   await upload(page, csv(jobRow({ job_title: title, job_description: "<script>alert(2)</script><img src=x onerror=alert(3)>" })));
  186 |   await expect(summary(page)).toBeVisible();
  187 |   const job = await api.jobByTitle(title);
  188 |   if (job) {
  189 |     await expect(resultRow(page, title), "title shown as text").toBeVisible();
  190 |     await page.goto(`/dashboard/jobs/${job.job_code}`);
  191 |     await page.waitForTimeout(3000);
  192 |   }
  193 |   expect(dialog, "no script ran").toBe(false);
  194 | });
  195 | 
```