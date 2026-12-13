# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: sourcing/signed-in/results.spec.ts >> Sourcing — Results >> TC_SRC_SR_002 Add one candidate to the job
- Location: tests/sourcing/signed-in/results.spec.ts:83:3

# Error details

```
Error: expect(page).toHaveURL(expected) failed

Expected pattern: /\/dashboard\/jobs\/JOB-02E0EABF\/prospects/
Received string:  "https://xats.qa.procyonts.com/dashboard/sourcing"
Timeout: 20000ms

Call log:
  - Expect "toHaveURL" with timeout 20000ms
    43 × locator resolved to <html lang="en" class="h-full">…</html>
       - unexpected value "https://xats.qa.procyonts.com/dashboard/sourcing"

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
  - link "Dec 13, 2026":
    - /url: /dashboard/calendar
    - img
    - text: Dec 13, 2026
  - button "Notifications":
    - img
  - text: Admin
  - button "SS"
- main:
  - button "Go back":
    - img
  - heading "AI Sourcing Hub" [level=1]
  - paragraph: Source AI-powered candidates.
  - heading "Skills & Expertise" [level=2]
  - text: Client
  - combobox:
    - text: QA-Auto Client 01
    - img
  - text: Job Title
  - combobox:
    - text: JOB-02E0EABF - QA-Auto Tmp Job 179717430755828 Src Add1
    - img
  - text: Search with keywords
  - textbox "Search keywords (e.g. Designer, ATS...)"
  - text: Required Skills
  - textbox "Search skills (e.g. React, Product Strategy...)"
  - text: Locations
  - textbox "Search locations"
  - text: Experience
  - combobox:
    - text: Select experience
    - img
  - text: Education
  - combobox:
    - text: Select education
    - img
  - button "Run AI Search":
    - img
    - text: Run AI Search
  - checkbox "Select All"
  - text: Select All 2 Matches (1-2) 0 Selected
  - checkbox "Select QA-Auto Cand Seed 09"
  - text: Q0
  - button "QA-Auto Cand Seed 09"
  - paragraph: qa-auto-cand-seed-09@mailinator.com
  - img
  - text: 4 years
  - img
  - text: 30 Days DB 80 %
  - img
  - heading "AI Match Explanation" [level=4]
  - paragraph: Skills match 90% • Title match 70% • Content match 60% • Responsibility match 50%
  - text: Java Python SQL
  - button "Add to job":
    - img
  - button "View profile":
    - img
  - checkbox "Select QA-Auto Cand Seed 11"
  - text: Q1
  - button "QA-Auto Cand Seed 11"
  - paragraph: qa-auto-cand-seed-11@mailinator.com
  - img
  - text: 10 years
  - img
  - text: 30 Days DB Already Added 80 %
  - img
  - heading "AI Match Explanation" [level=4]
  - paragraph: Skills match 90% • Title match 70% • Content match 60% • Responsibility match 50%
  - text: Java SQL
  - button "Add to job" [disabled]:
    - img
  - button "View profile":
    - img
- alert
```

# Test source

```ts
  1   | import type { Page } from "@playwright/test";
  2   | import { test, expect } from "../../jobs/jobs-fixtures";
  3   | import type { XatsApi } from "../../../utils/api";
  4   | import { REF_CLIENT, candSeedName } from "../../../utils/test-data";
  5   | 
  6   | /**
  7   |  * Sourcing — Results & Add to Job (TC_SRC_SR_*). To keep scoring-service usage low, most searches are
  8   |  * mocked with REAL seed candidate ids, so "Add to Job" still calls the real POST /jobs/{id}/prospects.
  9   |  * SR_004 makes one real search. TC_SRC_SR_007 (Call Now) is manual only — it places a real AI call.
  10  |  */
  11  | const main = (page: Page) => page.getByRole("main");
  12  | const toast = (page: Page, text: string | RegExp) => page.getByRole("region", { name: /Notifications/ }).getByText(text).first();
  13  | const field = (page: Page, name: string) => page.locator(`#sourcing-filter-${name}-container`);
  14  | const runBtn = (page: Page) => page.locator("#sourcing-run-ai-search-btn");
  15  | const cards = (page: Page) => page.locator("#sourcing-candidate-card");
  16  | const card = (page: Page, name: string) => cards(page).filter({ has: page.locator("#sourcing-candidate-name-btn", { hasText: name }) });
  17  | 
  18  | type Job = { id: string; title: string; code: string };
  19  | 
  20  | async function makeJob(api: XatsApi, tmpJob: (o?: any) => Promise<{ id: string; title: string }>, label: string): Promise<Job> {
  21  |   const j = await tmpJob({ label });
  22  |   const code = (await api.jobByTitle(j.title))?.job_code;
  23  |   if (!code) throw new Error(`no job code for ${j.title}`);
  24  |   return { ...j, code };
  25  | }
  26  | /** Adding prospects can start a 'Candidate added to job' automation — refuse to run if one could fire. */
  27  | async function guardNoAutomation(api: XatsApi, jobId: string) {
  28  |   const list = await api.activatedAutomations();
  29  |   const risky = list.filter((a) => {
  30  |     const s = JSON.stringify(a);
  31  |     return s.includes(jobId) || s.includes(REF_CLIENT.client_name) || /client[-_ ]?wide|"scope":"CLIENT"/i.test(s);
  32  |   });
  33  |   test.skip(risky.length > 0, `An active automation could fire on QA-Auto Client 01: ${JSON.stringify(risky).slice(0, 200)}`);
  34  | }
  35  | /** Mock /sourcing/search with the given seed candidates (real ids and details). */
  36  | async function mockSearch(page: Page, api: XatsApi, jobId: string, seeds: number[]) {
  37  |   const rows: any[] = [];
  38  |   for (const [i, n] of seeds.entries()) {
  39  |     const c = (await api.candidateByName(candSeedName(n)))!;
  40  |     const details = await api.getCandidate(c.candidate_id).catch(() => ({ candidate_name: c.candidate_name }));
  41  |     rows.push({ candidate_id: c.candidate_id, name: c.candidate_name, email: c.email, candidate_code: c.candidate_code, rank: i + 1, source: "DB", candidate_details: details,
  42  |       overall_score: 0.8, skills_score: 0.9, title_score: 0.7, content_score: 0.6, responsibility_score: 0.5 });
  43  |   }
  44  |   await page.route("**/sourcing/search**", (r) => r.fulfill({ json: { status: { code: 1001 }, data: { job_id: jobId, total: rows.length, candidates: rows } } }));
  45  |   return rows;
  46  | }
  47  | async function openFor(page: Page, job: Job) {
  48  |   await page.goto("/dashboard/sourcing");
  49  |   await expect(main(page).getByRole("heading", { level: 1, name: "AI Sourcing Hub" })).toBeVisible();
  50  |   await field(page, "job-title").getByRole("combobox").click();
  51  |   await page.getByPlaceholder("Search...").last().fill(job.title);
  52  |   await page.getByRole("option", { name: new RegExp(job.title) }).first().click();
  53  | }
  54  | async function search(page: Page) {
  55  |   await runBtn(page).click();
  56  |   await expect(main(page).getByText(/\d+ Matches/)).toBeVisible({ timeout: 30_000 });
  57  | }
  58  | const prospectNames = async (api: XatsApi, jobId: string) =>
  59  |   (await api.jobProspects(jobId)).map((p) => p.candidate_name ?? p.name ?? p.full_name ?? p.candidate?.candidate_name);
  60  | 
  61  | test.describe("Sourcing — Results", () => {
  62  |   test("TC_SRC_SR_001 Candidate detail sheet", async ({ page, api, tmpJob }) => {
  63  |     const job = await makeJob(api, tmpJob, "Src Detail");
  64  |     await mockSearch(page, api, job.id, [11]);
  65  |     await openFor(page, job);
  66  |     await search(page);
  67  |     await card(page, candSeedName(11)).locator("#sourcing-candidate-name-btn").click();
  68  |     const sheet = page.getByRole("dialog");
  69  |     await expect(sheet).toBeVisible();
  70  |     await expect(sheet).toContainText(candSeedName(11));
  71  |     for (const h of ["Candidate Summary", "Additional Details", "Resumes"]) await expect(sheet.getByText(h, { exact: true }).first()).toBeVisible();
  72  |     for (const l of ["Candidate Name", "Email", "Total Experience", "Source"]) await expect(sheet.getByText(l, { exact: true }).first()).toBeVisible();
  73  |     await expect(sheet.locator("#sourcing-detail-add-prospects-btn")).toHaveText(/Add to Job/);
  74  |     // never a Call Now button here (only on prospects)
  75  |     await expect(sheet.locator("#sourcing-detail-call-now-btn")).toHaveCount(0);
  76  |     await page.keyboard.press("Escape");
  77  |     await expect(sheet).toBeHidden();
  78  |     // the eye icon opens the same sheet
  79  |     await card(page, candSeedName(11)).getByRole("button", { name: "View profile" }).click();
  80  |     await expect(page.getByRole("dialog")).toContainText(candSeedName(11));
  81  |   });
  82  | 
  83  |   test("TC_SRC_SR_002 Add one candidate to the job", async ({ page, api, tmpJob }) => {
  84  |     const job = await makeJob(api, tmpJob, "Src Add1");
  85  |     await guardNoAutomation(api, job.id);
  86  |     await mockSearch(page, api, job.id, [9, 11]);
  87  |     await openFor(page, job);
  88  |     await search(page);
  89  |     const req = page.waitForRequest((r) => r.method() === "POST" && new RegExp(`/jobs/${job.id}/prospects`).test(r.url()));
  90  |     await card(page, candSeedName(11)).getByRole("button", { name: "Add to job" }).click();
  91  |     expect(JSON.parse((await req).postData() || "{}")).toMatchObject({ candidate_ids: [expect.any(String)] });
  92  |     await expect(toast(page, "Candidate added to Job")).toBeVisible();
  93  |     await expect(toast(page, `${candSeedName(11)} now appears under Job → Prospects.`)).toBeVisible();
> 94  |     await expect(page).toHaveURL(new RegExp(`/dashboard/jobs/${job.code}/prospects`));
      |                        ^ Error: expect(page).toHaveURL(expected) failed
  95  |     await expect(main(page).getByText(candSeedName(11)).first()).toBeVisible();
  96  |     await expect(main(page).getByText(candSeedName(9))).toHaveCount(0);
  97  |     expect(await prospectNames(api, job.id)).toEqual([candSeedName(11)]);
  98  |   });
  99  | 
  100 |   test("TC_SRC_SR_003 Add several candidates (bulk)", async ({ page, api, tmpJob }) => {
  101 |     const job = await makeJob(api, tmpJob, "Src Bulk");
  102 |     await guardNoAutomation(api, job.id);
  103 |     await mockSearch(page, api, job.id, [5, 7, 9]);
  104 |     await openFor(page, job);
  105 |     await search(page);
  106 |     await card(page, candSeedName(5)).getByRole("checkbox").click();
  107 |     await card(page, candSeedName(7)).getByRole("checkbox").click();
  108 |     await expect(main(page).getByText("2 Selected")).toBeVisible();
  109 |     // a selected card hides its own Add / View buttons
  110 |     await expect(card(page, candSeedName(5)).getByRole("button", { name: "Add to job" })).toHaveCount(0);
  111 |     await page.locator("#sourcing-results-add-selected-btn").click();
  112 |     await expect(toast(page, "Bulk Add Completed")).toBeVisible();
  113 |     await expect(page).toHaveURL(new RegExp(`/dashboard/jobs/${job.code}/prospects`));
  114 |     for (const n of [5, 7]) await expect(main(page).getByText(candSeedName(n)).first()).toBeVisible();
  115 |     expect((await prospectNames(api, job.id)).sort()).toEqual([candSeedName(5), candSeedName(7)]);
  116 |   });
  117 | 
  118 |   test("TC_SRC_SR_004 Already added candidates", async ({ page, api, tmpJob }) => {
  119 |     const job = await makeJob(api, tmpJob, "Src Dup");
  120 |     await guardNoAutomation(api, job.id);
  121 |     const seed = (await api.candidateByName(candSeedName(11)))!;
  122 |     await api.addProspects(job.id, [seed.candidate_id]);
  123 |     await openFor(page, job);
  124 |     // one REAL search (keyword Java finds the Java seeds, including seed 11)
  125 |     const res = page.waitForResponse((r) => /\/sourcing\/search/.test(r.url()));
  126 |     await field(page, "keywords").getByRole("textbox").fill("Java");
  127 |     await field(page, "keywords").getByRole("textbox").press("Enter");
  128 |     await runBtn(page).click();
  129 |     const row = ((await (await res).json())?.data?.candidates ?? []).find((c: any) => c.candidate_id === seed.candidate_id);
  130 |     test.info().annotations.push({ type: "server row", description: JSON.stringify(Object.keys(row ?? {})) });
  131 |     const c = card(page, candSeedName(11));
  132 |     await expect(c).toBeVisible({ timeout: 30_000 });
  133 |     test.info().annotations.push({ type: "known issue", description: "OBS-109: results ignore the existing prospect; 'Already Added' only after adding in this session" });
  134 |     await expect.soft(c.getByText("Already Added"), "existing prospect is badged").toBeVisible({ timeout: 3000 });
  135 |     // adding it again: no duplicate is created and the user is told
  136 |     await c.getByRole("button", { name: "Add to job" }).click();
  137 |     const msg = toast(page, /^(Already added|Candidate added to Job)$/);
  138 |     await expect(msg).toBeVisible();
  139 |     await expect.soft(msg, "re-add says 'Already added'").toHaveText("Already added");
  140 |     await expect(page).toHaveURL(new RegExp(`/dashboard/jobs/${job.code}/prospects`));
  141 |     expect(await prospectNames(api, job.id)).toEqual([candSeedName(11)]);
  142 |   });
  143 | 
  144 |   test("TC_SRC_SR_005 Select all and pagination", async ({ page, api, tmpJob }) => {
  145 |     const job = await makeJob(api, tmpJob, "Src Page");
  146 |     await mockSearch(page, api, job.id, [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12]);
  147 |     await openFor(page, job);
  148 |     await search(page);
  149 |     await expect(main(page).getByText("12 Matches (1-10)")).toBeVisible();
  150 |     await expect(cards(page)).toHaveCount(10);
  151 |     await expect(main(page).getByText("Page 1 of 2")).toBeVisible();
  152 |     await expect(page.locator("#sourcing-pagination-prev-btn")).toBeDisabled();
  153 |     await page.locator("#sourcing-results-select-all-checkbox").check();
  154 |     await expect(main(page).getByText("10 Selected")).toBeVisible();
  155 |     await expect(page.locator("#sourcing-results-add-selected-btn")).toBeVisible();
  156 |     await page.locator("#sourcing-pagination-next-btn").click();
  157 |     await expect(main(page).getByText("12 Matches (11-12)")).toBeVisible();
  158 |     await expect(cards(page)).toHaveCount(2);
  159 |     await expect(page.locator("#sourcing-pagination-next-btn")).toBeDisabled();
  160 |     await expect(page.locator("#sourcing-results-select-all-checkbox")).not.toBeChecked(); // page 2 not selected
  161 |     await page.locator("#sourcing-pagination-page-1-btn").click();
  162 |     await page.locator("#sourcing-results-select-all-checkbox").uncheck();
  163 |     await expect(main(page).getByText("0 Selected")).toBeVisible();
  164 |     await expect(page.locator("#sourcing-results-add-selected-btn")).toHaveCount(0);
  165 |   });
  166 | 
  167 |   test("TC_SRC_SR_006 Open Sourcing from a job", async ({ page, api, tmpJob }) => {
  168 |     const job = await makeJob(api, tmpJob, "Src FromJob");
  169 |     await page.goto(`/dashboard/jobs/${job.code}/prospects`);
  170 |     await main(page).getByRole("button", { name: "Run AI Search" }).click();
  171 |     await expect(page).toHaveURL(new RegExp(`/dashboard/sourcing\\?jobCode=${job.code}`));
  172 |     await expect(main(page).getByText(`Source AI-powered candidates for ${job.title}.`)).toBeVisible();
  173 |     await expect(field(page, "client")).toContainText(REF_CLIENT.client_name);
  174 |     await expect(field(page, "job-title")).toContainText(job.title);
  175 |     await expect(page.locator("#sourcing-filter-locked-icon")).toHaveCount(2);
  176 |     await expect(field(page, "job-title").getByRole("combobox")).toHaveCount(0);
  177 |     await expect(runBtn(page)).toBeEnabled();
  178 |     // with a prospect the job offers "AI Source More"
  179 |     await guardNoAutomation(api, job.id);
  180 |     await api.addProspects(job.id, [(await api.candidateByName(candSeedName(3)))!.candidate_id]);
  181 |     await page.goto(`/dashboard/jobs/${job.code}/prospects`);
  182 |     await main(page).getByRole("button", { name: /AI Source More/ }).click();
  183 |     await expect(page).toHaveURL(new RegExp(`/dashboard/sourcing\\?jobCode=${job.code}`));
  184 |   });
  185 | });
  186 | 
```