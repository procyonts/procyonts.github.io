# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: dashboard/signed-in/shell.spec.ts >> Notifications >> TC_DSH_NT_005 Mark as read / unread and remove
- Location: tests/dashboard/signed-in/shell.spec.ts:268:3

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: getByRole('main').getByText(/QA-Auto Pipe Cand DSHNT5's interview/).first().locator('xpath=ancestor::*[.//button][1]')
Expected: visible
Timeout: 20000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" getByRole('main').getByText(/QA-Auto Pipe Cand DSHNT5's interview/).first().locator('xpath=ancestor::*[.//button][1]') with timeout 20000ms
  - waiting for getByRole('main').getByText(/QA-Auto Pipe Cand DSHNT5's interview/).first().locator('xpath=ancestor::*[.//button][1]')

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
  - link "Dec 26, 2026":
    - /url: /dashboard/calendar
    - img
    - text: Dec 26, 2026
  - button "Notifications":
    - img
  - text: Admin
  - button "SS"
- main:
  - button "Go back":
    - img
  - heading "Notifications" [level=1]
  - button "Mark all read" [disabled]:
    - img
    - text: Mark all read
  - button "More options":
    - img
  - button "All"
  - button "Unread"
  - text: No notifications to show.
- alert
```

# Test source

```ts
  172 | 
  173 |   test("TC_DSH_HD_002 Header date opens the Calendar", async ({ page }) => {
  174 |     await openOverview(page);
  175 |     await page.getByRole("banner").getByRole("link", { name: today() }).click();
  176 |     await expect(page).toHaveURL(/\/dashboard\/calendar$/);
  177 |   });
  178 | 
  179 |   test("TC_DSH_HD_003 Role badge per role", async ({ browser }) => {
  180 |     const r = await asRecruiter(browser);
  181 |     await openOverview(r.page);
  182 |     await expect(new DashboardShell(r.page).roleBadge("Recruiter")).toBeVisible();
  183 |     await r.ctx.close();
  184 |     const m = await asManager(browser);
  185 |     await openOverview(m.page);
  186 |     await expect(new DashboardShell(m.page).roleBadge("Hiring Manager")).toBeVisible();
  187 |     await expect(m.page.getByRole("banner")).not.toContainText(/TENANT_|_/);
  188 |     await m.ctx.close();
  189 |   });
  190 | 
  191 |   test("TC_DSH_HD_004 Avatar menu", async ({ page }) => {
  192 |     await openOverview(page);
  193 |     await page.getByRole("banner").getByRole("button", { name: "SS" }).click();
  194 |     const menu = page.getByRole("menu");
  195 |     await expect(menu).toContainText(USER_NAMES.ADMIN);
  196 |     await expect(menu).toContainText(account("ADMIN").email);
  197 |     await expect(menu.getByRole("menuitem", { name: "Log Out" })).toBeVisible();
  198 |     // Open the logout confirmation only to read its button, then cancel (logging out would revoke the shared session)
  199 |     await menu.getByRole("menuitem", { name: "Log Out" }).click();
  200 |     const confirm = page.getByRole("dialog").filter({ hasText: /Confirm Log ?Out/ }); // "Confirm Log Out" since the OBS-86 fix
  201 |     await expect(confirm).toBeVisible();
  202 |     await expect.soft(confirm.getByRole("button", { name: "Log Out", exact: true }), "same wording as the menu (OBS-86)").toBeVisible({ timeout: 3000 });
  203 |     await confirm.getByRole("button", { name: "Cancel" }).click();
  204 |     await page.getByRole("banner").getByRole("button", { name: "SS" }).click();
  205 |     await page.getByRole("menuitem", { name: "My Profile" }).click();
  206 |     await expect(page).toHaveURL(/\/dashboard\/settings\/profile$/);
  207 |   });
  208 | });
  209 | 
  210 | test.describe("Notifications", () => {
  211 |   const bell = (page: Page) => page.getByRole("banner").getByRole("button", { name: "Notifications" });
  212 |   const panel = (page: Page) => bell(page).locator("xpath=following-sibling::div[1]");
  213 |   const dot = (page: Page) => bell(page).locator("span.rounded-full");
  214 | 
  215 |   /** The Recruiter schedules an interview with the Admin as interviewer → the Admin gets "Interview scheduled". */
  216 |   async function notifyAdmin(browser: Browser, submitted: (l: string) => Promise<any>, label: string) {
  217 |     const s = await submitted(label);
  218 |     const { ctx, page } = await asRecruiter(browser);
  219 |     await scheduleInterview(page, s.jobCode, s.candName);
  220 |     await ctx.close();
  221 |     return s;
  222 |   }
  223 |   const notifRow = (scope: Locator, candName: string) => scope.getByText(new RegExp(`${candName}'s interview`)).first();
  224 | 
  225 |   test("TC_DSH_NT_001 Notifications panel", async ({ page }) => {
  226 |     await openOverview(page);
  227 |     await bell(page).click();
  228 |     await expect(panel(page).getByText("Notifications", { exact: true })).toBeVisible();
  229 |     await expect(panel(page).getByText(/^(No notifications right now\.|Interview scheduled|.+)$/).first()).toBeVisible();
  230 |     await page.keyboard.press("Escape");
  231 |     await expect(panel(page)).toHaveCount(0);
  232 |     await bell(page).click();
  233 |     await panel(page).getByText("View All Notifications").click();
  234 |     await expect(page).toHaveURL(/\/dashboard\/notifications$/);
  235 |   });
  236 | 
  237 |   test("TC_DSH_NT_002 Unread indicator", async ({ page, browser, submitted }) => {
  238 |     const s = await notifyAdmin(browser, submitted, "DSHNT2");
  239 |     await openOverview(page);
  240 |     await expect(dot(page)).toBeVisible();
  241 |     await bell(page).click();
  242 |     await expect(notifRow(panel(page), s.candName)).toBeVisible();
  243 |     await panel(page).getByText("Mark all read").click();
  244 |     await expect(dot(page)).toHaveCount(0);
  245 |   });
  246 | 
  247 |   test("TC_DSH_NT_003 Clicking a notification", async ({ page, browser, submitted }) => {
  248 |     const s = await notifyAdmin(browser, submitted, "DSHNT3");
  249 |     await openOverview(page);
  250 |     await bell(page).click();
  251 |     await notifRow(panel(page), s.candName).click();
  252 |     // "Interview scheduled" links to the calendar
  253 |     await expect(page).toHaveURL(/\/dashboard\/calendar$/);
  254 |     await page.goto("/dashboard/notifications");
  255 |     await main(page).getByRole("button", { name: "Unread" }).click();
  256 |     await expect(notifRow(main(page), s.candName)).toHaveCount(0);
  257 |   });
  258 | 
  259 |   test("TC_DSH_NT_004 Notifications page", async ({ page }) => {
  260 |     await page.goto("/dashboard/notifications");
  261 |     for (const b of ["Go back", "Mark all read", "More options", "All", "Unread"]) await expect(main(page).getByRole("button", { name: b, exact: true }), b).toBeVisible();
  262 |     await expect(main(page).getByRole("heading", { level: 1, name: "Notifications" })).toBeVisible();
  263 |     await main(page).getByRole("button", { name: "More options" }).click();
  264 |     await expect(page.getByRole("menuitem", { name: "Clear read notifications" })).toBeVisible();
  265 |     await page.keyboard.press("Escape");
  266 |   });
  267 | 
  268 |   test("TC_DSH_NT_005 Mark as read / unread and remove", async ({ page, browser, submitted }) => {
  269 |     const s = await notifyAdmin(browser, submitted, "DSHNT5");
  270 |     await page.goto("/dashboard/notifications");
  271 |     const row = notifRow(main(page), s.candName).locator("xpath=ancestor::*[.//button][1]");
> 272 |     await expect(row).toBeVisible();
      |                       ^ Error: expect(locator).toBeVisible() failed
  273 |     const menu = async () => { await row.getByRole("button").last().click(); };
  274 |     await menu();
  275 |     await page.getByRole("menuitem", { name: "Mark as read" }).click();
  276 |     await menu();
  277 |     await expect(page.getByRole("menuitem", { name: "Mark as unread" })).toBeVisible();
  278 |     await page.getByRole("menuitem", { name: "Mark as unread" }).click();
  279 |     await menu();
  280 |     await expect(page.getByRole("menuitem", { name: "Mark as read" })).toBeVisible();
  281 |     await page.getByRole("menuitem", { name: "Remove" }).click();
  282 |     await expect(notifRow(main(page), s.candName)).toHaveCount(0);
  283 |     await page.reload();
  284 |     await expect(main(page).getByRole("heading", { level: 1, name: "Notifications" })).toBeVisible();
  285 |     await page.waitForTimeout(2000);
  286 |     await expect(notifRow(main(page), s.candName)).toHaveCount(0);
  287 |   });
  288 | 
  289 |   test("TC_DSH_NT_006 Clear read notifications", async ({ page, browser, submitted }) => {
  290 |     const s = await notifyAdmin(browser, submitted, "DSHNT6");
  291 |     await page.goto("/dashboard/notifications");
  292 |     await expect(notifRow(main(page), s.candName)).toBeVisible();
  293 |     const markAll = main(page).getByRole("button", { name: "Mark all read" });
  294 |     await markAll.click();
  295 |     // wait until everything is read (the button is disabled at 0 unread) before clearing
  296 |     await expect(markAll).toBeDisabled();
  297 |     await main(page).getByRole("button", { name: "More options" }).click();
  298 |     await page.getByRole("menuitem", { name: "Clear read notifications" }).click();
  299 |     const dlg = page.getByRole("dialog").or(page.getByRole("alertdialog")).filter({ hasText: "Clear all read notifications?" });
  300 |     await dlg.getByRole("button", { name: "Clear read notifications" }).click();
  301 |     await expect(notifRow(main(page), s.candName)).toHaveCount(0);
  302 |     await expect(main(page).getByText("No notifications to show.")).toBeVisible();
  303 |   });
  304 | 
  305 |   test("TC_DSH_NT_008 Back arrow returns to the previous page", async ({ page, api }) => {
  306 |     const job = (await api.jobByTitle("QA-Auto Job 01"))!;
  307 |     await page.goto(`/dashboard/jobs/${job.job_code}/details`);
  308 |     await expect(main(page).getByRole("heading", { level: 1, name: "QA-Auto Job 01" })).toBeVisible();
  309 |     await bell(page).click();
  310 |     await panel(page).getByText("View All Notifications").click();
  311 |     await expect(page).toHaveURL(/\/dashboard\/notifications$/);
  312 |     await main(page).getByRole("button", { name: "Go back" }).click();
  313 |     // Expected: back to the job page. Known: always /dashboard (OBS-86)
  314 |     await expect.soft(page, "back to the previous page (OBS-86)").toHaveURL(new RegExp(`/dashboard/jobs/${job.job_code}`), { timeout: 5000 });
  315 |   });
  316 | });
  317 | 
  318 | test.describe("Errors & Access", () => {
  319 |   test("TC_DSH_ER_001 Unknown page under /dashboard", async ({ page }) => {
  320 |     await page.goto("/dashboard/does-not-exist");
  321 |     await expect(page.getByText("Page not found")).toBeVisible();
  322 |     await expect(page.getByText("The page you are looking for does not exist.")).toBeVisible();
  323 |     await expect(page.getByRole("link", { name: "Go home" }).or(page.getByRole("button", { name: "Go home" }))).toBeVisible();
  324 |   });
  325 | 
  326 |   test("TC_DSH_ER_002 Dashboard when signed out", async ({ browser }) => {
  327 |     const ctx = await browser.newContext({ storageState: { cookies: [], origins: [] } });
  328 |     const p = await ctx.newPage();
  329 |     await p.goto("/dashboard");
  330 |     await expect(p).toHaveURL(/\/sign-in/);
  331 |     await ctx.close();
  332 |   });
  333 | });
  334 | 
```