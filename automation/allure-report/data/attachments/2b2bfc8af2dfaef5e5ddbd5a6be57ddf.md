# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: jobs/signed-in/submit-schedule.spec.ts >> Submit Candidate >> TC_JOB_SB_003 Submit several candidates
- Location: tests/jobs/signed-in/submit-schedule.spec.ts:79:3

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: getByRole('main').getByRole('heading', { name: /QA-Auto Pipe Cand SB003A View Full Profile Added/, level: 3 })
Expected: visible
Timeout: 20000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" getByRole('main').getByRole('heading', { name: /QA-Auto Pipe Cand SB003A View Full Profile Added/, level: 3 }) with timeout 20000ms
  - waiting for getByRole('main').getByRole('heading', { name: /QA-Auto Pipe Cand SB003A View Full Profile Added/, level: 3 })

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
  - link "Dec 31, 2026":
    - /url: /dashboard/calendar
    - img
    - text: Dec 31, 2026
  - button "Notifications":
    - img
  - text: Admin
  - button "SS"
- main:
  - button "Candidate Profile Submission":
    - img
    - heading "Candidate Profile Submission" [level=1]
  - paragraph: QA-Auto Tmp Job 179869026238228 SB003
  - button "Submit Candidates" [disabled]
  - heading "#1 QA-Auto Pipe Cand SB003B View Full Profile" [level=3]:
    - button "#1 QA-Auto Pipe Cand SB003B View Full Profile":
      - heading "#1 QA-Auto Pipe Cand SB003B" [level=3]
      - button "View Full Profile"
      - img
  - heading "#2 QA-Auto Pipe Cand SB003A View Full Profile" [level=3]:
    - button "#2 QA-Auto Pipe Cand SB003A View Full Profile" [expanded]:
      - heading "#2 QA-Auto Pipe Cand SB003A" [level=3]
      - button "View Full Profile"
      - img
  - region "#2 QA-Auto Pipe Cand SB003A View Full Profile":
    - img
    - text: qa-auto-pipe-sb003a@mailinator.com
    - img
    - text: +91 9936989752
    - img
    - text: 2 Years
    - img
    - text: 30 Days Notice
    - button "Remove Candidate"
    - text: Compensation Amount
    - textbox "0,00,000"
    - text: Expected Compensation *
    - textbox "0,00,000"
    - text: Compensation Type
    - combobox: Annual
    - text: Currency *
    - combobox: INR - Indian Rupee
    - text: Preferred Location * Chennai
    - img
    - textbox
    - text: Last Working Date
    - textbox "dd-mm-yyyy"
    - button:
      - img
    - textbox "Select date"
    - img "calendar"
    - text: Joining Date
    - textbox "dd-mm-yyyy"
    - button:
      - img
    - textbox "Select date"
    - img "calendar"
    - text: Offer In Hand
    - combobox: Select option
    - text: Relevant Experience
    - textbox "e.g., 2 or 2.5"
    - text: Referred By
    - textbox "e.g., Manager"
    - button "Clear All"
    - button "Add"
- alert
```

# Test source

```ts
  1   | import type { Locator, Page } from "@playwright/test";
  2   | import { test, expect } from "../jobs-fixtures";
  3   | import { pipeCand } from "../../../utils/test-data";
  4   | import { main, toast, openFromMenu, pickDate, isoDay, searchCandidate, openForm, dateOpener, pickInterviewer } from "../schedule-helpers";
  5   | 
  6   | /** Replaces an amount like a user: the field moves the caret to the end on focus, so fill() would append. */
  7   | async function typeAmount(input: Locator, value: string) {
  8   |   await input.click();
  9   |   await input.press("ControlOrMeta+a");
  10  |   await input.pressSequentially(value);
  11  | }
  12  | 
  13  | async function fillSubmission(scope: Locator, expected = "1200000") {
  14  |   await typeAmount(scope.getByText(/^Expected Compensation/).first().locator("xpath=following::input[1]"), expected);
  15  |   // The placeholder disappears once a location is added
  16  |   const loc = scope.getByPlaceholder("e.g., New York (Enter to add)");
  17  |   if (await loc.count()) {
  18  |     await loc.fill("Chennai");
  19  |     await loc.press("Enter");
  20  |   }
  21  | }
  22  | 
  23  | /** After a submit the success toast is replaced at once by the "Submitted to pipeline" notify prompt (one toast at a time). */
  24  | const submittedToast = (page: Page) => toast(page, /submitted successfully|Submitted to pipeline/);
  25  | 
  26  | test.describe("Submit Candidate", () => {
  27  |   test("TC_JOB_SB_001 Submit one candidate", async ({ page, api, tmpJob }) => {
  28  |     const j = await tmpJob({ label: "SB001" });
  29  |     // Submitted candidates are kept as fixed per-test records (fewer creates; see OBS-77)
  30  |     const c = pipeCand("SB001");
  31  |     await api.ensureCandidate(c);
  32  |     const job = (await api.jobByTitle(j.title))!;
  33  |     await openFromMenu(page, job.job_code, "Submit Candidate");
  34  |     const row = await searchCandidate(page, c.name);
  35  |     await row.getByRole("button", { name: "Submit", exact: true }).click();
  36  |     await fillSubmission(main(page));
  37  |     await main(page).getByRole("button", { name: "Submit Candidate", exact: true }).click();
  38  |     await expect(submittedToast(page)).toBeVisible();
  39  |     await expect(page).toHaveURL(new RegExp(`/dashboard/jobs/${job.job_code}/pipeline`));
  40  |     await expect(main(page).getByRole("button", { name: new RegExp("^" + c.name) })).toBeVisible();
  41  |   });
  42  | 
  43  |   test("TC_JOB_SB_002 Submission form validation", async ({ page, api, tmpJob }) => {
  44  |     const j = await tmpJob({ label: "SB002" });
  45  |     const c = pipeCand("SB002");
  46  |     await api.ensureCandidate(c);
  47  |     const job = (await api.jobByTitle(j.title))!;
  48  |     await openFromMenu(page, job.job_code, "Submit Candidate");
  49  |     // The form pre-fills the salaries asynchronously (profile + latest AI call answer) and that overwrites
  50  |     // anything typed before it lands — wait for it before typing.
  51  |     const prefill = page.waitForResponse((r) => /\/outreach-calls\/candidates\//.test(r.url()), { timeout: 30_000 }).catch(() => null);
  52  |     await (await searchCandidate(page, c.name)).getByRole("button", { name: "Submit", exact: true }).click();
  53  |     await prefill;
  54  |     await page.waitForTimeout(500); // let the pre-fill state update render
  55  |     const submit = main(page).getByRole("button", { name: "Submit Candidate", exact: true });
  56  |     // 1. Nothing filled
  57  |     await submit.click();
  58  |     await expect(toast(page, /Required fields missing:/)).toBeVisible();
  59  |     // 2. Expected lower than current
  60  |     await typeAmount(main(page).getByText(/^Compensation Amount/).first().locator("xpath=following::input[1]"), "2000000");
  61  |     await fillSubmission(main(page), "1000000");
  62  |     await submit.click();
  63  |     await expect(main(page).getByText("Expected salary cannot be lower than current salary.")).toBeVisible();
  64  |     // 3. Joining date in the past
  65  |     await fillSubmission(main(page), "2500000");
  66  |     const current = main(page).getByText(/^Compensation Amount/).first().locator("xpath=following::input[1]");
  67  |     const expected = main(page).getByText(/^Expected Compensation/).first().locator("xpath=following::input[1]");
  68  |     await expect(expected).toHaveValue(/25,00,000/);
  69  |     await pickDate(page, main(page).getByText(/^Joining Date/).first().locator("xpath=..").getByRole("button").first(), isoDay(-1));
  70  |     // Picking a date must keep the amounts already entered
  71  |     await expect(current, "Compensation Amount kept after picking Joining Date").toHaveValue(/20,00,000/, { timeout: 5000 });
  72  |     await expect(expected, "Expected Compensation kept after picking Joining Date").toHaveValue(/25,00,000/, { timeout: 5000 });
  73  |     await submit.click();
  74  |     await expect(main(page).getByText(/Joining date cannot be in the past/)).toBeVisible();
  75  |     // Nothing was submitted
  76  |     await expect(page).toHaveURL(/\/submit/);
  77  |   });
  78  | 
  79  |   test("TC_JOB_SB_003 Submit several candidates", async ({ page, api, tmpJob }) => {
  80  |     const j = await tmpJob({ label: "SB003" });
  81  |     const cs = [pipeCand("SB003A"), pipeCand("SB003B")];
  82  |     for (const c of cs) await api.ensureCandidate(c);
  83  |     const job = (await api.jobByTitle(j.title))!;
  84  |     await openFromMenu(page, job.job_code, "Submit Candidate");
  85  |     await main(page).getByRole("textbox", { name: "Search candidates..." }).fill("QA-Auto Pipe Cand SB003");
  86  |     await page.waitForTimeout(1500);
  87  |     const rows = main(page).getByRole("row").filter({ hasText: "QA-Auto Pipe Cand SB003" });
  88  |     await expect(rows).toHaveCount(2);
  89  |     for (let i = 0; i < 2; i++) await rows.nth(i).getByRole("checkbox", { name: "Select row" }).check();
  90  |     await main(page).getByRole("button", { name: "Continue with Selected (2)" }).click();
  91  |     const submitAll = main(page).getByRole("button", { name: "Submit Candidates" });
  92  |     await expect(submitAll).toBeDisabled();
  93  |     for (const c of cs) {
  94  |       // Each candidate is an accordion: heading "#n <name>" + region
  95  |       const head = main(page).getByRole("heading", { level: 3, name: new RegExp(`^#\\d+ ${c.name}$`) });
  96  |       const card = main(page).getByRole("region", { name: new RegExp(`^#\\d+ ${c.name}`) });
  97  |       if (!(await card.isVisible())) await head.click();
  98  |       await fillSubmission(card);
  99  |       await card.getByRole("button", { name: "Add", exact: true }).click();
> 100 |       await expect(main(page).getByRole("heading", { level: 3, name: new RegExp(`${c.name} View Full Profile Added`) })).toBeVisible();
      |                                                                                                                          ^ Error: expect(locator).toBeVisible() failed
  101 |     }
  102 |     await expect(submitAll).toBeEnabled();
  103 |     await submitAll.click();
  104 |     await expect(submittedToast(page)).toBeVisible();
  105 |     await page.goto(`/dashboard/jobs/${job.job_code}/pipeline`);
  106 |     for (const c of cs) await expect(main(page).getByRole("button", { name: new RegExp("^" + c.name) })).toBeVisible();
  107 |   });
  108 | 
  109 |   test("TC_JOB_SB_004 Already submitted candidate", async ({ page, submitted }) => {
  110 |     const s = await submitted("SB004");
  111 |     await openFromMenu(page, s.jobCode, "Submit Candidate");
  112 |     const row = await searchCandidate(page, s.candName);
  113 |     await expect(row.getByRole("cell", { name: "Submitted", exact: true })).toBeVisible();
  114 |     await expect(row.getByRole("checkbox", { name: "Select row" })).toBeDisabled();
  115 |   });
  116 | });
  117 | 
  118 | test.describe("Schedule Interview", () => {
  119 |   test("TC_JOB_SC_001 Schedule an online interview", async ({ page, submitted }) => {
  120 |     const s = await submitted("SC001");
  121 |     const dlg = await openForm(page, s.jobCode, s.candName);
  122 |     await dlg.getByRole("button", { name: "Schedule", exact: true }).click();
  123 |     // Another test's interview may overlap (same interviewer) — the warning then replaces the success toast
  124 |     await expect(toast(page, /Meeting created successfully|The interview was saved/)).toBeVisible();
  125 |     await expect(page).toHaveURL(new RegExp(`/dashboard/jobs/${s.jobCode}/pipeline`));
  126 |     await expect(main(page)).toContainText(new RegExp(`UPCOMING INTERVIEWS[\\s\\S]*${s.candName}[\\s\\S]*Online`));
  127 |   });
  128 | 
  129 |   test("TC_JOB_SC_002 Schedule validation", async ({ page, submitted }) => {
  130 |     const s = await submitted("SC002");
  131 |     // Open the form by hand (openForm() picks Online): Mode has no default (OBS-80, fixed)
  132 |     await openFromMenu(page, s.jobCode, "Schedule Interview");
  133 |     await (await searchCandidate(page, s.candName, "Search candidate...")).getByRole("button", { name: "Schedule", exact: true }).click();
  134 |     const dlg = page.getByRole("dialog", { name: /^Schedule Interview - / });
  135 |     await expect(dlg).toBeVisible();
  136 |     const mode = dlg.getByRole("combobox", { name: "Mode" });
  137 |     await expect(mode).toHaveText(/Interview Mode/);
  138 |     await expect(mode).not.toHaveText(/AI Proctoring/);
  139 |     // New interview: no "Clear All" button
  140 |     await expect(dlg.getByRole("button", { name: "Clear All" })).toHaveCount(0);
  141 |     // Schedule with no Mode → refused, Mode listed as missing (never press Schedule with valid data here)
  142 |     await dlg.getByRole("button", { name: "Schedule", exact: true }).click();
  143 |     await expect(dlg.getByText(/^Missing: .*\bMode\b/)).toBeVisible();
  144 |     await expect(dlg).toBeVisible();
  145 |     // Online without an interviewer
  146 |     await mode.click();
  147 |     await page.getByRole("option", { name: "Online", exact: true }).filter({ visible: true }).click();
  148 |     await dlg.getByRole("button", { name: "Schedule", exact: true }).click();
  149 |     await expect(dlg.getByText(/^Missing: .*Internal Interviewers\./)).toBeVisible();
  150 |     await expect(dlg.getByText(/^Missing: .*\bMode\b/)).toHaveCount(0);
  151 |     // Past dates can't be picked: yesterday is disabled.
  152 |     // ("Start time cannot be in the past" for an earlier time today needs the time picker — checked manually.)
  153 |     await dateOpener(dlg).click();
  154 |     await expect(page.locator(`td.ant-picker-cell[title='${isoDay(-1)}']`).filter({ visible: true })).toHaveClass(/ant-picker-cell-disabled/);
  155 |     await page.keyboard.press("Escape");
  156 |     await expect(dlg).toBeVisible();
  157 |   });
  158 | 
  159 |   test("TC_JOB_SC_003 Overlapping interview warning", async ({ page, submitted }) => {
  160 |     const a = await submitted("SC003A");
  161 |     // Same job for the second candidate: submit it via the API too
  162 |     const s = await submitted("SC003B");
  163 |     let dlg = await openForm(page, a.jobCode, a.candName);
  164 |     await dlg.getByRole("button", { name: "Schedule", exact: true }).click();
  165 |     // Another test (run in parallel) may already hold this slot for the same interviewer → the first save can warn too
  166 |     await expect(toast(page, /Meeting created successfully\.|The interview was saved/)).toBeVisible();
  167 |     // Same interviewer, tomorrow at (about) the same default time → overlaps.
  168 |     // The "Heads up" warning replaces the success toast; the interview is still saved.
  169 |     dlg = await openForm(page, s.jobCode, s.candName);
  170 |     await dlg.getByRole("button", { name: "Schedule", exact: true }).click();
  171 |     await expect(toast(page, /Already booked at an overlapping time.*The interview was saved/)).toBeVisible();
  172 |     await expect(main(page)).toContainText(new RegExp(`UPCOMING INTERVIEWS[\\s\\S]*${s.candName}`));
  173 |   });
  174 | 
  175 |   // Candidates module case — lives here because it needs the scheduling helpers above
  176 |   test("TC_CAN_EN_002 Interview scheduled from the job appears here", async ({ page, api, submitted }) => {
  177 |     const s = await submitted("EN002");
  178 |     const dlg = await openForm(page, s.jobCode, s.candName);
  179 |     await dlg.getByRole("button", { name: "Schedule", exact: true }).click();
  180 |     await expect(toast(page, /Meeting created successfully|The interview was saved/)).toBeVisible();
  181 |     const cand = await api.candidateByName(s.candName);
  182 |     await page.goto(`/dashboard/candidates/${cand.candidate_code}/interviews`);
  183 |     for (const h of ["Priority", "Job Applied", "Client", "Interview Stage", "Date & Time", "Result", "Candidate Response", "Assigned Recruiter", "Actions"]) {
  184 |       await expect(main(page).getByRole("columnheader", { name: h, exact: true })).toBeVisible();
  185 |     }
  186 |     const row = main(page).getByRole("row").filter({ hasText: s.jobTitle.slice(0, 20) });
  187 |     await expect(row).toHaveCount(1);
  188 |     await expect(row).toContainText("QA-Auto Client 01");
  189 |     await expect(row).toContainText(/IST/);
  190 |     await expect(row).toContainText("No answer yet");
  191 |     // The stage column should name the stage, not the status (OBS-79)
  192 |     await expect.soft(row.getByRole("cell", { name: /HR \/ Recruiter Screening/i }), "Interview Stage shows the stage name (OBS-79)").toBeVisible({ timeout: 3000 });
  193 |     await row.getByRole("button").last().click();
  194 |     for (const a of ["Edit Schedule", "Cancel Interview"]) {
  195 |       await expect(page.getByRole("menuitem", { name: a }).or(page.getByRole("button", { name: a })).first()).toBeVisible();
  196 |     }
  197 |     await page.keyboard.press("Escape");
  198 |   });
  199 | 
  200 |   test("TC_JOB_SC_004 No candidates submitted yet", async ({ page, api, tmpJob }) => {
```