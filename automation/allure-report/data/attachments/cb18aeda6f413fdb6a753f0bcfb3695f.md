# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: retest/signed-in/xat-1307-home.spec.ts >> XAT-1307 Home dashboard >> HD-03 Active jobs tile matches Jobs: Open
- Location: tests/retest/signed-in/xat-1307-home.spec.ts:53:3

# Error details

```
Error: expect(received).toBe(expected) // Object.is equality

Expected: 6
Received: 5
```

# Page snapshot

```yaml
- generic [ref=f1e1]:
  - region "Notifications (F8)":
    - list
  - generic [ref=f1e2]:
    - complementary [ref=f1e3]:
      - navigation [ref=f1e6]:
        - link [ref=f1e7] [cursor=pointer]:
          - /url: /dashboard
        - link [ref=f1e13] [cursor=pointer]:
          - /url: /dashboard/jobs
        - link [ref=f1e17] [cursor=pointer]:
          - /url: /dashboard/candidates
        - link [ref=f1e23] [cursor=pointer]:
          - /url: /dashboard/clients
        - link [ref=f1e28] [cursor=pointer]:
          - /url: /dashboard/sourcing
        - link [ref=f1e31] [cursor=pointer]:
          - /url: /dashboard/automation
        - link [ref=f1e36] [cursor=pointer]:
          - /url: /dashboard/reports
        - link [ref=f1e39] [cursor=pointer]:
          - /url: /dashboard/settings
    - generic [ref=f1e43]:
      - banner [ref=f1e45]:
        - generic [ref=f1e47]:
          - img "XATZ Logo" [ref=f1e48]
          - generic [ref=f1e49]: XATZ
        - generic [ref=f1e50]:
          - link "Dec 23, 2026" [ref=f1e51] [cursor=pointer]:
            - /url: /dashboard/calendar
          - button "Notifications" [ref=f1e56] [cursor=pointer]
          - generic [ref=f1e61]: Admin
          - button "SS" [ref=f1e63] [cursor=pointer]
      - main [ref=f1e65]:
        - generic [ref=f1e66]:
          - generic [ref=f1e67]:
            - generic [ref=f1e68]:
              - heading "Jobs" [level=2] [ref=f1e70]
              - generic [ref=f1e71]:
                - button "Export" [ref=f1e72] [cursor=pointer]
                - button "Create Job" [ref=f1e77] [cursor=pointer]
            - generic [ref=f1e81]:
              - generic [ref=f1e82]:
                - button "All" [ref=f1e83] [cursor=pointer]
                - textbox "Search ..." [ref=f1e92]
              - button "Open" [active] [ref=f1e93] [cursor=pointer]
              - button "All Priorities" [ref=f1e97] [cursor=pointer]
              - button "Edit Columns" [ref=f1e101] [cursor=pointer]
              - generic [ref=f1e106]:
                - generic [ref=f1e107]:
                  - text: "Status: Open"
                  - button "×" [ref=f1e108] [cursor=pointer]
                - button "Clear All" [ref=f1e109] [cursor=pointer]
          - generic [ref=f1e111]:
            - generic [ref=f1e112]:
              - table [ref=f1e114]:
                - rowgroup [ref=f1e115]:
                  - row [ref=f1e116]:
                    - columnheader "Select all" [ref=f1e117]:
                      - checkbox "Select all" [ref=f1e119] [cursor=pointer]
                    - columnheader "Job Title" [ref=f1e120]
                    - columnheader "Client" [ref=f1e121]
                    - columnheader "Status" [ref=f1e122]
                    - columnheader "Priority" [ref=f1e124]
                    - columnheader "Submissions" [ref=f1e126]
                    - columnheader "Openings" [ref=f1e127]
                    - columnheader "Actions" [ref=f1e128]
                - rowgroup [ref=f1e129]:
                  - row [ref=f1e130]:
                    - cell [ref=f1e131]:
                      - checkbox "Select row" [ref=f1e133] [cursor=pointer]
                    - cell [ref=f1e134]:
                      - generic [ref=f1e135]:
                        - link "QA-Auto QBank Job" [ref=f1e136] [cursor=pointer]:
                          - /url: /dashboard/jobs/JOB-6B8DA3EC/details
                        - paragraph [ref=f1e137]: JOB-6B8DA3EC
                    - cell [ref=f1e138]:
                      - paragraph [ref=f1e140]: QA-Auto Client 01
                    - cell "open" [ref=f1e141]
                    - cell "medium" [ref=f1e146]
                    - cell "0" [ref=f1e151]
                    - cell [ref=f1e157]:
                      - paragraph [ref=f1e159]: "2"
                    - cell [ref=f1e160]:
                      - button [ref=f1e162] [cursor=pointer]
                  - row [ref=f1e167]:
                    - cell [ref=f1e168]:
                      - checkbox "Select row" [ref=f1e170] [cursor=pointer]
                    - cell [ref=f1e171]:
                      - generic [ref=f1e172]:
                        - link "QA-Auto Job Seed 09" [ref=f1e173] [cursor=pointer]:
                          - /url: /dashboard/jobs/JOB-2A12E07F/details
                        - paragraph [ref=f1e174]: JOB-2A12E07F
                    - cell [ref=f1e175]:
                      - paragraph [ref=f1e177]: QA-Auto Client 01
                    - cell "open" [ref=f1e178]
                    - cell "critical" [ref=f1e183]
                    - cell "0" [ref=f1e188]
                    - cell [ref=f1e194]:
                      - paragraph [ref=f1e196]: "2"
                    - cell [ref=f1e197]:
                      - button [ref=f1e199] [cursor=pointer]
                  - row [ref=f1e204]:
                    - cell [ref=f1e205]:
                      - checkbox "Select row" [ref=f1e207] [cursor=pointer]
                    - cell [ref=f1e208]:
                      - generic [ref=f1e209]:
                        - link "QA-Auto Job Seed 05" [ref=f1e210] [cursor=pointer]:
                          - /url: /dashboard/jobs/JOB-3211C281/details
                        - paragraph [ref=f1e211]: JOB-3211C281
                    - cell [ref=f1e212]:
                      - paragraph [ref=f1e214]: QA-Auto Client 01
                    - cell "open" [ref=f1e215]
                    - cell "critical" [ref=f1e220]
                    - cell "0" [ref=f1e225]
                    - cell [ref=f1e231]:
                      - paragraph [ref=f1e233]: "2"
                    - cell [ref=f1e234]:
                      - button [ref=f1e236] [cursor=pointer]
                  - row [ref=f1e241]:
                    - cell [ref=f1e242]:
                      - checkbox "Select row" [ref=f1e244] [cursor=pointer]
                    - cell [ref=f1e245]:
                      - generic [ref=f1e246]:
                        - link "QA-Auto Job Seed 01" [ref=f1e247] [cursor=pointer]:
                          - /url: /dashboard/jobs/JOB-C6B791B2/details
                        - paragraph [ref=f1e248]: JOB-C6B791B2
                    - cell [ref=f1e249]:
                      - paragraph [ref=f1e251]: QA-Auto Client 01
                    - cell "open" [ref=f1e252]
                    - cell "critical" [ref=f1e257]
                    - cell "0" [ref=f1e262]
                    - cell [ref=f1e268]:
                      - paragraph [ref=f1e270]: "2"
                    - cell [ref=f1e271]:
                      - button [ref=f1e273] [cursor=pointer]
                  - row [ref=f1e278]:
                    - cell [ref=f1e279]:
                      - checkbox "Select row" [ref=f1e281] [cursor=pointer]
                    - cell [ref=f1e282]:
                      - generic [ref=f1e283]:
                        - link "QA-Auto Job 01" [ref=f1e284] [cursor=pointer]:
                          - /url: /dashboard/jobs/JOB-33E23665/details
                        - paragraph [ref=f1e285]: JOB-33E23665
                    - cell [ref=f1e286]:
                      - paragraph [ref=f1e288]: QA-Auto Client 01
                    - cell "open" [ref=f1e289]
                    - cell "medium" [ref=f1e294]
                    - cell "0" [ref=f1e299]
                    - cell [ref=f1e305]:
                      - paragraph [ref=f1e307]: "2"
                    - cell [ref=f1e308]:
                      - button [ref=f1e310] [cursor=pointer]
                  - row [ref=f1e315]:
                    - cell
              - status [ref=f1e316]
            - generic [ref=f1e317]:
              - generic [ref=f1e318]:
                - generic [ref=f1e319]: Showing 1 to 5 of 5 items
                - generic [ref=f1e320]:
                  - generic [ref=f1e321]: Show
                  - combobox [ref=f1e322] [cursor=pointer]:
                    - option "10" [selected]
              - generic [ref=f1e323]:
                - button "Previous" [disabled] [ref=f1e324]
                - button "1" [ref=f1e326] [cursor=pointer]
                - button "Next" [disabled] [ref=f1e327]
  - alert [ref=f1e328]
```

# Test source

```ts
  1   | /**
  2   |  * XAT-1307 — Home dashboard review and fixes (FE PR #932, BE PR #850). Case IDs follow the QA doc
  3   |  * "Home Dashboard Fixes – QA Test Cases" (HD / UI / CW / RC / RG). Runs as Admin; counts are compared
  4   |  * before/after, so run this file alone with --workers=1. All interviews / call logs it creates are removed.
  5   |  * Not automated: CW-05 (needs Monday 00:00–05:30 IST), UI-08/09 only when the tenant has no upcoming interviews.
  6   |  */
  7   | import type { Browser, Locator, Page, Request } from "@playwright/test";
  8   | import { test, expect } from "../../jobs/jobs-fixtures";
  9   | import { JobsPage } from "../../../pages/JobsPage";
  10  | import { RECRUITER_STATE } from "../../../playwright.config";
  11  | import { tmpCand } from "../../../utils/test-data";
  12  | 
  13  | 
  14  | const main = (page: Page) => page.getByRole("main").first();
  15  | const card = (page: Page, title: string) => main(page).getByText(title, { exact: true }).first().locator("xpath=ancestor::*[.//p][1]");
  16  | const flat = async (l: Locator) => (await l.innerText()).replace(/\s+/g, " ").trim();
  17  | 
  18  | async function openHome(page: Page) {
  19  |   await page.goto("/dashboard");
  20  |   await expect(main(page).getByRole("heading", { level: 1, name: /^Good (morning|afternoon|evening), / })).toBeVisible();
  21  |   await expect(main(page).getByText("Upcoming interviews", { exact: true })).toBeVisible();
  22  |   await page.waitForTimeout(3000);
  23  | }
  24  | async function jobsTotal(page: Page, status: string, priority?: string) {
  25  |   const jobs = new JobsPage(page);
  26  |   await jobs.goto();
  27  |   await jobs.chooseFrom(jobs.statusFilter, status);
  28  |   if (priority) await jobs.chooseFrom(jobs.priorityFilter, priority);
  29  |   const footer = jobs.main.getByText(/^Showing \d+ to \d+ of \d+/).first();
  30  |   if (!(await footer.count())) return 0;
  31  |   return Number((await footer.innerText()).match(/of (\d+)/)![1]);
  32  | }
  33  | async function calls(page: Page) {
  34  |   const t = await flat(card(page, "Calls this week"));
  35  |   const n = (label: string) => Number((t.match(new RegExp(`(\\d+) ${label}\\b`)) ?? [])[1]);
  36  |   return { total: n("Total"), connected: n("Connected"), missed: n("Missed"), other: n("Other"), text: t };
  37  | }
  38  | const upRows = (page: Page) => card(page, "Upcoming interviews").locator("a[href*='/interviews']");
  39  | 
  40  | test.describe("XAT-1307 Home dashboard", () => {
  41  |   // ---------- Header and KPI tiles ----------
  42  |   test("HD-01/02 High-priority open jobs line matches the Jobs list", async ({ page }) => {
  43  |     await openHome(page);
  44  |     const line = main(page).getByText(/\d+ high-priority open jobs?/).first();
  45  |     await expect(line).toBeVisible();
  46  |     await expect(main(page).getByText(/need your attention/)).toHaveCount(0);
  47  |     const t = await line.innerText();
  48  |     const n = Number(t.match(/(\d+) high-priority/)![1]);
  49  |     expect(t, "singular 'job' when N = 1").toMatch(n === 1 ? /1 high-priority open job\b(?!s)/ : /open jobs/);
  50  |     expect(await jobsTotal(page, "Open", "High"), "HD-02 matches Jobs: Open + High").toBe(n);
  51  |   });
  52  | 
  53  |   test("HD-03 Active jobs tile matches Jobs: Open", async ({ page }) => {
  54  |     await openHome(page);
  55  |     const kpi = await flat(main(page).getByText("Active jobs", { exact: true }).first().locator("xpath=../.."));
  56  |     const n = Number(kpi.match(/Active jobs\D*(\d+)/)![1]);
> 57  |     expect(await jobsTotal(page, "Open")).toBe(n);
      |                                           ^ Error: expect(received).toBe(expected) // Object.is equality
  58  |   });
  59  | 
  60  |   test("HD-04/05 Tile labels and 'Activity' heading", async ({ page }) => {
  61  |     await openHome(page);
  62  |     const kpi = await flat(main(page).getByText("Active jobs", { exact: true }).first().locator("xpath=../.."));
  63  |     console.log("KPI:", kpi);
  64  |     expect(kpi, "Fill rate · All time").toMatch(/Fill rate\s*·?\s*All time/i);
  65  |     expect(kpi, "Submit → interview · This month").toMatch(/Submit → interview\s*·?\s*This month/i);
  66  |     await expect(main(page).getByText("Activity", { exact: true }).first(), "heading reads Activity").toBeVisible();
  67  |   });
  68  | 
  69  |   // ---------- Upcoming interviews ----------
  70  |   test("UI-08/09 Empty state (only when nothing is scheduled)", async ({ page }) => {
  71  |     await openHome(page);
  72  |     const up = card(page, "Upcoming interviews");
  73  |     test.skip(!(await up.getByText("Nothing scheduled").isVisible()), "Tenant has upcoming interviews right now");
  74  |     // "N candidates in the interview stage." when N > 0, otherwise "No interviews booked yet."
  75  |     await expect(up.getByText(/^(\d+ candidates? in the interview stage\.|No interviews booked yet\.)$/)).toBeVisible();
  76  |     console.log("empty state:", await flat(up));
  77  |     await up.getByRole("link", { name: "Go to jobs" }).click();
  78  |     await expect(page).toHaveURL(/\/dashboard\/jobs$/);
  79  |   });
  80  | 
  81  |   test("UI-01..04 Interview stays until it ends, then leaves; row opens Interviews tab", async ({ page, api, submitted }) => {
  82  |     test.setTimeout(9 * 60_000);
  83  |     const s = await submitted("X1307UI");
  84  |     const start = new Date(Math.ceil((Date.now() + 2 * 60_000) / 60_000) * 60_000);
  85  |     const end = new Date(+start + 3 * 60_000);
  86  |     const uuid = await api.createMeeting({ ...s, start, end, mode: "Online" });
  87  |     try {
  88  |       await openHome(page);
  89  |       const row = upRows(page).filter({ hasText: s.candName.slice(0, 20) });
  90  |       await expect(row, "UI-01 listed").toHaveCount(1);
  91  |       await expect(row).toContainText(/Today, \d{1,2}:\d{2}/);
  92  |       expect(await row.locator("svg.lucide-video").count(), "UI-01 video icon").toBeGreaterThan(0);
  93  |       // UI-04: row opens the candidate's Interviews tab
  94  |       await row.click();
  95  |       await expect(page).toHaveURL(/\/dashboard\/candidates\/[^/]+\/interviews/);
  96  |       // UI-02: after start
  97  |       await page.waitForTimeout(Math.max(0, +start - Date.now() + 20_000));
  98  |       await openHome(page);
  99  |       await expect(upRows(page).filter({ hasText: s.candName.slice(0, 20) }), "UI-02 'In progress · started'").toContainText(/In progress · started \d{1,2}:\d{2}/);
  100 |       // UI-03: after end
  101 |       await page.waitForTimeout(Math.max(0, +end - Date.now() + 20_000));
  102 |       await openHome(page);
  103 |       await expect(upRows(page).filter({ hasText: s.candName.slice(0, 20) }), "UI-03 gone after end").toHaveCount(0);
  104 |     } finally {
  105 |       await api.deleteMeeting(uuid).catch(() => {});
  106 |     }
  107 |   });
  108 | 
  109 |   test("UI-05/06/07 Mode icons, cancel removes it, at most 4 rows", async ({ page, api, submitted }) => {
  110 |     const s = await submitted("X1307IC");
  111 |     const at = (min: number, len = 30) => ({ start: new Date(Date.now() + min * 60_000), end: new Date(Date.now() + (min + len) * 60_000) });
  112 |     const ai = await api.createMeeting({ ...s, ...at(10, 15), mode: "AI" });
  113 |     const ip = await api.createMeeting({ ...s, ...at(40, 15), mode: "In Person" });
  114 |     try {
  115 |       await openHome(page);
  116 |       const rows = upRows(page).filter({ hasText: s.candName.slice(0, 20) });
  117 |       const texts = await rows.allInnerTexts();
  118 |       console.log("our rows:", texts.map((t) => t.replace(/\s+/g, " ")));
  119 |       expect(await rows.locator("svg.lucide-bot").count(), "UI-05 AI robot icon").toBeGreaterThan(0);
  120 |       expect(await rows.locator("svg.lucide-map-pin").count(), "UI-05 In Person map-pin icon").toBeGreaterThan(0);
  121 |       // UI-07
  122 |       const n = await upRows(page).count();
  123 |       const header = await flat(card(page, "Upcoming interviews"));
  124 |       expect(n).toBeLessThanOrEqual(4);
  125 |       if (n === 4) expect(header, "UI-07 'next 4 scheduled'").toContain("next 4 scheduled");
  126 |       // UI-06: cancel the AI one
  127 |       await api.deleteMeeting(ai);
  128 |       await openHome(page);
  129 |       expect(await upRows(page).filter({ hasText: s.candName.slice(0, 20) }).locator("svg.lucide-bot").count(), "UI-06 cancelled interview gone").toBe(0);
  130 |     } finally {
  131 |       await api.deleteMeeting(ai).catch(() => {});
  132 |       await api.deleteMeeting(ip).catch(() => {});
  133 |     }
  134 |   });
  135 | 
  136 |   // ---------- Calls this week ----------
  137 |   test("CW-01..04 Calls this week: Total = Connected + Missed + Other; new logs counted; recruiter sees own", async ({ page, browser, api }) => {
  138 |     const c = tmpCand("X1307CW");
  139 |     const { candidate_id } = await api.createCandidate(c);
  140 |     const ids: string[] = [];
  141 |     const ctx = await (browser as Browser).newContext({ storageState: RECRUITER_STATE });
  142 |     const rec = await ctx.newPage();
  143 |     try {
  144 |       await openHome(page);
  145 |       const before = await calls(page);
  146 |       console.log("calls before:", before.text);
  147 |       expect(before.total, "CW-01 Total = Connected + Missed + Other").toBe(before.connected + before.missed + before.other);
  148 |       const tip = card(page, "Calls this week").locator("[title*='Other is every other outcome']");
  149 |       expect(await tip.count(), "CW-02 info note explains Other").toBeGreaterThan(0);
  150 |       await openHome(rec);
  151 |       const recBefore = await calls(rec);
  152 |       for (const o of ["CONNECTED", "MISSED", "NO_ANSWER"]) ids.push(await api.createCallLog(candidate_id, "OUTBOUND", o));
  153 |       await openHome(page);
  154 |       const after = await calls(page);
  155 |       expect(after, "CW-03 Total +3, Connected +1, Missed +1, Other +1").toMatchObject({
  156 |         total: before.total + 3, connected: before.connected + 1, missed: before.missed + 1, other: before.other + 1,
  157 |       });
```