# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: jobs/signed-in/pipeline.spec.ts >> Interview Pipeline >> TC_JOB_PL_005 Reject needs feedback
- Location: tests/jobs/signed-in/pipeline.spec.ts:110:3

# Error details

```
Test timeout of 90000ms exceeded.
```

```
Error: locator.click: Test timeout of 90000ms exceeded.
Call log:
  - waiting for getByRole('dialog', { name: 'Reject Candidate?' }).getByRole('button', { name: 'Confirm Reject' })

```

# Page snapshot

```yaml
- generic:
  - region "Notifications (F8)":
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
              - generic: Dec 10, 2026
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
                    - generic:
                      - heading [level=1]: QA-Auto Tmp Job 179691779462234 PL005
                    - generic:
                      - generic: open
                      - generic: medium
                  - generic:
                    - button: Interview Results (0)
                    - button: View Description
                    - button: Share Job
                    - button: Outreach Instructions
                    - button
                - generic:
                  - generic: QA-Auto Client 01
                  - generic: Chennai, Tamil Nadu, India
                  - generic: Hybrid • Full Time
                  - generic: 2-5 years
              - generic:
                - link:
                  - /url: /dashboard/jobs/JOB-5667B661/details
                  - text: Details
                - link:
                  - /url: /dashboard/jobs/JOB-5667B661/prospects
                  - text: Prospects
                - link:
                  - /url: /dashboard/jobs/JOB-5667B661/pipeline
                  - text: Interview Pipeline
                - link:
                  - /url: /dashboard/jobs/JOB-5667B661/engagements
                  - text: Engagements
                - link:
                  - /url: /dashboard/jobs/JOB-5667B661/activities
                  - text: Logs
          - generic:
            - generic:
              - generic:
                - generic:
                  - generic: "Hired:"
                  - generic: 0 of 2
                - generic:
                  - generic:
                    - generic:
                      - generic:
                        - button:
                          - generic: All
                          - generic: "1"
                        - button:
                          - generic: Submitted
                          - generic: "0"
                        - button:
                          - generic: Interview Scheduled
                          - generic: "1"
                        - button:
                          - generic: Hold
                          - generic: "0"
                        - button:
                          - generic: Offered
                          - generic: "0"
                        - button:
                          - generic: Hired
                          - generic: "0"
                        - button:
                          - generic: Rejected
                          - generic: "0"
                      - generic:
                        - generic:
                          - generic:
                            - generic: Candidate
                            - generic: Submitted By
                            - generic: Date
                            - generic: Phone
                            - generic: Location
                            - generic: STATUS
                        - generic:
                          - generic:
                            - button:
                              - generic:
                                - generic:
                                  - link:
                                    - /url: /dashboard/candidates/submission/e180459c-ea3c-4fb5-a983-c42c8faa920e?candidateId=CAN-CC3E1C6A
                                    - text: QA-Auto Pipe Cand PL005
                                  - generic: qa-auto-pipe-pl005@mailinator.com
                                - generic: Sujith Suji
                                - generic: Dec 10, 2026
                                - generic: "9386339744"
                                - generic: Chennai
                                - generic: hr / recruiter screening
                            - generic:
                              - generic:
                                - generic:
                                  - paragraph: "Interview Pipeline :"
                                  - generic:
                                    - generic: Completed
                                    - generic: Current
                                    - generic: Skipped
                                    - generic: Pending
                                    - generic: Rejected
                                - button: View Feedback
                              - generic:
                                - generic:
                                  - generic: HR / Recruiter Screening
                                  - generic: Technical Interview
                                  - generic: Offer & Compensation Discussion
                                - generic:
                                  - generic: "Actions :"
                                  - generic:
                                    - button: Revert Stage
                                    - button: Schedule Interview
                                    - button: Add Feedback
                                    - button: Submit
                                    - button: Mark as Passed
                                    - button: On-Hold / Drop
                                    - button: Skip Stage
                                    - button: Mark as Rejected
                                    - button: Remove from Pipeline
                        - generic:
                          - generic: Showing 1 of 1
                          - generic:
                            - button [disabled]: Previous
                            - generic:
                              - button: "1"
                            - button [disabled]: Next
              - generic:
                - generic:
                  - generic:
                    - generic:
                      - generic: INTERVIEW PIPELINE
                      - generic:
                        - generic:
                          - generic: HR / Recruiter Screening
                          - generic: "1"
                        - generic:
                          - generic: Technical Interview
                          - generic: "0"
                        - generic:
                          - generic: Offer & Compensation Discussion
                          - generic: "0"
                  - generic:
                    - generic:
                      - generic: UPCOMING INTERVIEWS
                      - generic: No upcoming interviews
  - alert
  - dialog "Feedback Required" [ref=e2]:
    - generic [ref=e3]:
      - heading "Feedback Required" [level=2] [ref=e7]
      - paragraph [ref=e8]: To proceed with this action, you need to add evaluation feedback for the current stage first.
    - button "Add Feedback Now" [active] [ref=e10] [cursor=pointer]
    - button "Close" [ref=e11] [cursor=pointer]
```

# Test source

```ts
  1   | import type { Page } from "@playwright/test";
  2   | import { test, expect } from "../jobs-fixtures";
  3   | 
  4   | const main = (page: Page) => page.getByRole("main");
  5   | const toast = (page: Page, text: string | RegExp) => page.getByRole("region", { name: /Notifications/ }).getByText(text).first();
  6   | const tab = (page: Page, name: string, n: number) => main(page).getByRole("button", { name: `${name} ${n}`, exact: true });
  7   | 
  8   | async function openPipeline(page: Page, jobCode: string) {
  9   |   await page.goto(`/dashboard/jobs/${jobCode}/pipeline`);
  10  |   await expect(main(page).getByRole("link", { name: "Interview Pipeline" })).toBeVisible();
  11  | }
  12  | 
  13  | /** The candidate's row is a button; clicking it expands the stage/actions panel. */
  14  | const candRow = (page: Page, name: string) => main(page).getByRole("button", { name: new RegExp("^" + name.slice(0, 25)) });
  15  | const action = (page: Page, name: string | RegExp) => main(page).getByRole("button", { name, exact: typeof name === "string" });
  16  | 
  17  | async function expand(page: Page, name: string) {
  18  |   await candRow(page, name).click();
  19  |   await expect(main(page).getByText("Interview Pipeline :")).toBeVisible();
  20  | }
  21  | 
  22  | async function initialize(page: Page, name: string) {
  23  |   await expand(page, name);
  24  |   await action(page, "Initialize Pipeline").click();
  25  |   await expect(toast(page, "Pipeline Initialized")).toBeVisible();
  26  |   await expect(action(page, "Mark as Passed")).toBeVisible();
  27  | }
  28  | 
  29  | /** Feedback dialog: fill and submit. */
  30  | async function submitFeedback(page: Page, text: string) {
  31  |   const box = page.getByPlaceholder("Enter detailed interview feedback...");
  32  |   await box.fill(text);
  33  |   await page.getByRole("button", { name: /^(Submit Feedback|Update Changes)$/ }).click();
  34  | }
  35  | 
  36  | /** Runs an action; if the app asks for stage feedback first, adds it and continues. */
  37  | async function withFeedbackIfAsked(page: Page, text = "QA feedback") {
  38  |   const asked = page.getByRole("button", { name: "Add Feedback Now" });
  39  |   if (await asked.waitFor({ timeout: 4000 }).then(() => true, () => false)) {
  40  |     await asked.click();
  41  |     await submitFeedback(page, text);
  42  |     return true;
  43  |   }
  44  |   return false;
  45  | }
  46  | 
  47  | async function reject(page: Page) {
  48  |   await action(page, "Mark as Rejected").click();
> 49  |   await page.getByRole("dialog", { name: "Reject Candidate?" }).getByRole("button", { name: "Confirm Reject" }).click();
      |                                                                                                                 ^ Error: locator.click: Test timeout of 90000ms exceeded.
  50  | }
  51  | 
  52  | test.describe("Interview Pipeline", () => {
  53  |   test("TC_JOB_PL_001 Empty pipeline", async ({ page, api, tmpJob }) => {
  54  |     const j = await tmpJob({ label: "PL001" });
  55  |     await openPipeline(page, (await api.jobByTitle(j.title))!.job_code);
  56  |     await expect(main(page).getByRole("heading", { name: "Your pipeline is waiting for candidates" })).toBeVisible();
  57  |     await expect(action(page, "Submit Candidate")).toBeVisible();
  58  |     await expect(main(page).getByText("INTERVIEW PIPELINE").first()).toBeVisible();
  59  |     for (const s of ["HR / Recruiter Screening", "Technical Interview", "Offer & Compensation Discussion"]) await expect(main(page).getByText(s).first()).toBeVisible();
  60  |     await expect(main(page).getByText("No upcoming interviews")).toBeVisible();
  61  |   });
  62  | 
  63  |   test("TC_JOB_PL_002 Edit pipeline stages while empty", async ({ page, api, tmpJob }) => {
  64  |     const j = await tmpJob({ label: "PL002" });
  65  |     await openPipeline(page, (await api.jobByTitle(j.title))!.job_code);
  66  |     await main(page).getByRole("button", { name: "Edit Interview Pipeline" }).click();
  67  |     const dlg = page.getByRole("dialog", { name: "Interview Pipeline" });
  68  |     const stages = dlg.getByRole("textbox", { name: "Enter stage name..." });
  69  |     await expect(stages).toHaveCount(3);
  70  |     await dlg.getByRole("button", { name: "Add Stage" }).click();
  71  |     await expect(stages).toHaveCount(4);
  72  |     await stages.last().fill("QA Panel Round");
  73  |     // delete "Technical Interview" — the icon button right after its textbox
  74  |     await dlg.locator("input[value='Technical Interview']").locator("xpath=following::button[1]").click();
  75  |     await expect(stages).toHaveCount(3);
  76  |     await dlg.getByRole("button", { name: "Save Pipeline" }).click();
  77  |     await expect(toast(page, /Interview pipeline updated successfully/)).toBeVisible();
  78  |     const sidebar = main(page).getByText(/^INTERVIEW PIPELINE/).locator("xpath=..");
  79  |     await expect(main(page).getByText("QA Panel Round").first()).toBeVisible();
  80  |     await expect(sidebar.getByText("Technical Interview")).toHaveCount(0);
  81  |   });
  82  | 
  83  |   test("TC_JOB_PL_003 Candidates listed with stage tabs and counts", async ({ page, submitted }) => {
  84  |     const s = await submitted("PL003");
  85  |     await openPipeline(page, s.jobCode);
  86  |     for (const h of ["Candidate", "Submitted By", "Date", "Phone"]) await expect(main(page).getByText(h, { exact: true }).first()).toBeVisible();
  87  |     await expect(main(page).getByText(/Location\s*STATUS/).first()).toBeVisible();
  88  |     await expect(tab(page, "All", 1)).toBeVisible();
  89  |     await expect(tab(page, "Submitted", 1)).toBeVisible();
  90  |     await expect(candRow(page, s.candName)).toContainText("submitted");
  91  |     await tab(page, "Offered", 0).click();
  92  |     await expect(main(page).getByText("No offers extended yet").first()).toBeVisible();
  93  |     await tab(page, "Submitted", 1).click();
  94  |     await expect(candRow(page, s.candName)).toBeVisible();
  95  |   });
  96  | 
  97  |   test("TC_JOB_PL_004 Initialize pipeline and mark as passed", async ({ page, submitted }) => {
  98  |     const s = await submitted("PL004");
  99  |     await openPipeline(page, s.jobCode);
  100 |     await initialize(page, s.candName);
  101 |     await expect(candRow(page, s.candName)).toContainText(/hr \/ recruiter screening/i);
  102 |     // The stage editor is hidden once a candidate is in the pipeline
  103 |     await expect(main(page).getByRole("button", { name: "Edit Interview Pipeline" })).toHaveCount(0);
  104 |     await action(page, "Mark as Passed").click();
  105 |     await withFeedbackIfAsked(page, "Passed screening");
  106 |     await expect(toast(page, /Done|candidate will see the update/)).toBeVisible();
  107 |     await expect(candRow(page, s.candName)).toContainText(/technical interview/i);
  108 |   });
  109 | 
  110 |   test("TC_JOB_PL_005 Reject needs feedback", async ({ page, submitted }) => {
  111 |     const s = await submitted("PL005");
  112 |     await openPipeline(page, s.jobCode);
  113 |     await initialize(page, s.candName);
  114 |     await reject(page);
  115 |     await expect(page.getByRole("dialog", { name: "Feedback Required" })).toBeVisible();
  116 |     await page.getByRole("button", { name: "Add Feedback Now" }).click();
  117 |     await submitFeedback(page, "Not a fit");
  118 |     await expect(tab(page, "Rejected", 1)).toBeVisible();
  119 |     await expect(candRow(page, s.candName)).toContainText(/reject/i);
  120 |   });
  121 | 
  122 |   test("TC_JOB_PL_006 Revert rejection", async ({ page, submitted }) => {
  123 |     const s = await submitted("PL006");
  124 |     await openPipeline(page, s.jobCode);
  125 |     await initialize(page, s.candName);
  126 |     await reject(page);
  127 |     await withFeedbackIfAsked(page, "Not a fit");
  128 |     await expect(tab(page, "Rejected", 1)).toBeVisible();
  129 |     if (!(await action(page, "Revert Rejection").isVisible())) await expand(page, s.candName);
  130 |     await action(page, "Revert Rejection").click();
  131 |     const dlg = page.getByRole("dialog", { name: "Revert Rejection" });
  132 |     await expect(dlg.getByText("Stage before rejection (default)")).toBeVisible();
  133 |     await dlg.getByRole("button", { name: "Revert Rejection" }).click();
  134 |     await expect(toast(page, "Rejection reverted")).toBeVisible();
  135 |     await expect(tab(page, "Rejected", 0)).toBeVisible();
  136 |     await expect(candRow(page, s.candName)).toContainText(/hr \/ recruiter screening/i);
  137 |   });
  138 | 
  139 |   test("TC_JOB_PL_007 Offer and Hire ask for confirmation", async () => {
  140 |     test.skip(true, "ON HOLD: confirmation dialogs are not built yet (planned)");
  141 |   });
  142 | 
  143 |   test("TC_JOB_PL_008 Hold and remove hold", async ({ page, submitted }) => {
  144 |     const s = await submitted("PL008");
  145 |     await openPipeline(page, s.jobCode);
  146 |     await initialize(page, s.candName);
  147 |     await action(page, "On-Hold / Drop").click();
  148 |     // A confirmation may be shown
  149 |     const confirm = page.getByRole("dialog").getByRole("button", { name: /Confirm|Hold|Yes/ }).first();
```