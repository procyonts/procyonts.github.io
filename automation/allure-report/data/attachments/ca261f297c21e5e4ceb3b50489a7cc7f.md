# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: settings/signed-in/roles.spec.ts >> TC_SET_ROL_001 Open Roles
- Location: tests/settings/signed-in/roles.spec.ts:65:1

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: getByRole('main').getByRole('button', { name: 'ROLE NAME', exact: true })
Expected: visible
Timeout: 20000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" getByRole('main').getByRole('button', { name: 'ROLE NAME', exact: true }) with timeout 20000ms
  - waiting for getByRole('main').getByRole('button', { name: 'ROLE NAME', exact: true })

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
  - link "Dec 12, 2026":
    - /url: /dashboard/calendar
    - img
    - text: Dec 12, 2026
  - button "Notifications":
    - img
  - text: Admin
  - button "SS"
- main:
  - link:
    - /url: /dashboard/settings
    - img
  - heading "Roles" [level=1]
  - button "Create Role":
    - img
    - text: Create Role
  - paragraph: Manage system roles, their base access templates, and additional direct permissions.
  - img
  - textbox "Search roles..."
  - table:
    - rowgroup:
      - row "ROLE NAME DESCRIPTION BASE ACCESS ACTIONS":
        - columnheader "ROLE NAME"
        - columnheader "DESCRIPTION"
        - columnheader "BASE ACCESS"
        - columnheader "ACTIONS"
    - rowgroup:
      - row "Hiring Manager Hiring Manager Hiring Manager Access Global Role":
        - cell "Hiring Manager"
        - cell "Hiring Manager"
        - cell "Hiring Manager Access"
        - cell "Global Role"
      - row "Admin Admin role No access templates Global Role":
        - cell "Admin"
        - cell "Admin role"
        - cell "No access templates"
        - cell "Global Role"
      - row "Recruiter Recruit role Recruiter Access Global Role":
        - cell "Recruiter"
        - cell "Recruit role"
        - cell "Recruiter Access"
        - cell "Global Role"
      - row:
        - cell
  - status
  - text: Showing 1 to 3 of 3 items Show
  - combobox:
    - option "10" [selected]
  - button "Previous" [disabled]
  - button "1"
  - button "Next" [disabled]
- alert
```

# Test source

```ts
  1   | import type { Page } from "@playwright/test";
  2   | import { test as base, expect } from "../../fixtures";
  3   | import { ADMIN_STATE } from "../../../playwright.config";
  4   | import { XatsApi, userId } from "../../../utils/api";
  5   | 
  6   | /**
  7   |  * Settings › Access Management › Roles (TC_SET_ROL_*), as the Admin.
  8   |  * Test roles are named "QA-Auto Role <n>" and deleted afterwards (plus a sweep before/after the file).
  9   |  */
  10  | const PREFIX = "QA-Auto Role";
  11  | const PERM_INVITEE = "qa-perm-invitee@mailinator.com"; // permanent pending user from user-assignment.spec
  12  | const uniq = () => `${PREFIX} ${Date.now() % 1_000_000}`;
  13  | 
  14  | const test = base.extend<{ api: XatsApi; tmpRole: (groups?: string[]) => Promise<string> }>({
  15  |   storageState: ADMIN_STATE,
  16  |   api: async ({}, use) => {
  17  |     const api = await XatsApi.fromState(ADMIN_STATE);
  18  |     await use(api);
  19  |     await api.dispose();
  20  |   },
  21  |   /** Creates a role through the API with the named permission groups; returns its role name. Deleted afterwards. */
  22  |   tmpRole: async ({ api }, use) => {
  23  |     const made: string[] = [];
  24  |     await use(async (groups = ["Recruiter Access"]) => {
  25  |       const all = await api.groups();
  26  |       const ids = groups.map((g) => all.find((x) => x.name === g)!.id);
  27  |       const name = uniq();
  28  |       await api.createRole(name, "QA-Auto role used by an automated test", ids);
  29  |       const created = (await api.roles()).find((r) => r.roleName.toLowerCase() === name.toLowerCase() || r.roleName.toLowerCase() === name.toLowerCase().replace(/ /g, "_"));
  30  |       if (!created) throw new Error(`role ${name} not found after create`);
  31  |       made.push(created.roleName);
  32  |       return created.roleName;
  33  |     });
  34  |     for (const r of made) await api.deleteRole(r).catch(() => {});
  35  |   },
  36  | });
  37  | 
  38  | // One worker, in order: the start/end sweep must not delete another worker's role mid-test.
  39  | test.describe.configure({ mode: "default" });
  40  | for (const hook of [test.beforeAll, test.afterAll]) {
  41  |   hook(async () => {
  42  |     const api = await XatsApi.fromState(ADMIN_STATE);
  43  |     await api.deleteRolesByPrefix("QA-Auto");
  44  |     await api.deleteRolesByPrefix("QA_Auto");
  45  |     await api.dispose();
  46  |   });
  47  | }
  48  | 
  49  | const main = (page: Page) => page.getByRole("main");
  50  | // While a modal is open the toast region is aria-hidden, so match toasts by text.
  51  | const toast = (page: Page, text: string | RegExp) => page.locator("[role=region][aria-label^='Notifications']").getByText(text).first();
  52  | const rows = (page: Page) => main(page).getByRole("table").getByRole("rowgroup").last().getByRole("row").filter({ has: page.getByRole("cell").nth(1) });
  53  | const rowOf = (page: Page, roleName: string) =>
  54  |   rows(page).filter({ hasText: new RegExp(roleName.replace(/_/g, "[ _]").replace(/[.*+?^${}()|[\]\\-]/g, (c) => (c === "-" ? "-" : `\\${c}`)), "i") });
  55  | const actions = (page: Page, roleName: string) => rowOf(page, roleName).getByRole("cell").last().getByRole("button");
  56  | const createDialog = (page: Page) => page.getByRole("dialog", { name: "Create New Role" });
  57  | const editDialog = (page: Page) => page.getByRole("dialog", { name: "Edit Role" });
  58  | 
  59  | async function openRoles(page: Page) {
  60  |   await page.goto("/dashboard/settings/access-management/roles");
  61  |   await expect(main(page).getByRole("heading", { level: 1, name: "Roles" })).toBeVisible();
  62  |   await expect(rows(page).first()).toBeVisible();
  63  | }
  64  | 
  65  | test("TC_SET_ROL_001 Open Roles", async ({ page }) => {
  66  |   await openRoles(page);
  67  |   await expect(main(page).getByText("Manage system roles, their base access templates, and additional direct permissions.")).toBeVisible();
  68  |   await expect(main(page).getByRole("button", { name: "Create Role" })).toBeVisible();
  69  |   await expect(main(page).getByPlaceholder("Search roles...")).toBeVisible();
> 70  |   for (const h of ["ROLE NAME", "DESCRIPTION", "BASE ACCESS", "ACTIONS"]) await expect(main(page).getByRole("button", { name: h, exact: true })).toBeVisible();
      |                                                                                                                                                  ^ Error: expect(locator).toBeVisible() failed
  71  |   await expect(rowOf(page, "Recruiter").first()).toContainText("Recruiter Access");
  72  |   await expect(rowOf(page, "Hiring Manager").first()).toContainText("Hiring Manager Access");
  73  | });
  74  | 
  75  | test("TC_SET_ROL_002 Search roles", async ({ page }) => {
  76  |   await openRoles(page);
  77  |   await main(page).getByPlaceholder("Search roles...").fill("recruit");
  78  |   await expect(rows(page)).toHaveCount(1);
  79  |   await expect(rows(page).first()).toContainText("Recruiter");
  80  |   await main(page).getByPlaceholder("Search roles...").fill("zzzz");
  81  |   await expect(rows(page)).toHaveCount(0);
  82  | });
  83  | 
  84  | test("TC_SET_ROL_003 Create role — required fields", async ({ page }) => {
  85  |   await openRoles(page);
  86  |   await main(page).getByRole("button", { name: "Create Role" }).click();
  87  |   const d = createDialog(page);
  88  |   await d.getByRole("button", { name: "Create Role" }).click();
  89  |   await expect(toast(page, "Missing Fields")).toBeVisible();
  90  |   await expect(d.getByText("Role name is required")).toBeVisible();
  91  |   await expect(d.getByText("Description is required")).toBeVisible();
  92  |   await expect(d.getByText("At least one group must be selected")).toBeVisible();
  93  |   await expect(d, "dialog stays open").toBeVisible();
  94  | });
  95  | 
  96  | test("TC_SET_ROL_004 Create role — spaces only", async ({ page, api }) => {
  97  |   await openRoles(page);
  98  |   const before = (await api.roles()).length;
  99  |   await main(page).getByRole("button", { name: "Create Role" }).click();
  100 |   const d = createDialog(page);
  101 |   await d.getByLabel("Role Name *").fill("   ");
  102 |   await d.getByLabel("Description *").fill("   ");
  103 |   await d.getByRole("button", { name: /^Recruiter Access/ }).click();
  104 |   await d.getByRole("button", { name: "Create Role" }).click();
  105 |   await expect(d.getByText("Role name is required")).toBeVisible();
  106 |   await expect(d.getByText("Description is required")).toBeVisible();
  107 |   await expect(d.getByText("At least one group must be selected")).toBeHidden();
  108 |   expect((await api.roles()).length, "nothing created").toBe(before);
  109 | });
  110 | 
  111 | test("TC_SET_ROL_005 Create a role", async ({ page, api }) => {
  112 |   const name = uniq();
  113 |   await openRoles(page);
  114 |   await main(page).getByRole("button", { name: "Create Role" }).click();
  115 |   const d = createDialog(page);
  116 |   await d.getByLabel("Role Name *").fill(name);
  117 |   await d.getByLabel("Description *").fill("Created by the automated Roles test");
  118 |   await d.getByRole("button", { name: /^Recruiter Access/ }).click();
  119 |   await d.getByRole("button", { name: /^Hiring Manager Access/ }).click();
  120 |   await d.getByRole("button", { name: "Create Role" }).click();
  121 |   await expect(toast(page, "Role Created")).toBeVisible();
  122 |   await expect(d).toBeHidden();
  123 | 
  124 |   const role = (await api.roles()).find((r) => r.roleName.toLowerCase().replace(/_/g, " ") === name.toLowerCase());
  125 |   expect(role, "role saved").toBeTruthy();
  126 |   expect.soft(role!.permissionGroups?.map((g) => g.name).sort(), "chosen permission groups are saved (OBS-120)").toEqual(["Hiring Manager Access", "Recruiter Access"]);
  127 |   await expect.soft(rowOf(page, role!.roleName), "Base Access shows the groups (OBS-120)").toContainText("Recruiter Access");
  128 | 
  129 |   // Offered as an Initial Role when inviting a user
  130 |   await page.goto("/dashboard/settings/access-management/user-assignment");
  131 |   await main(page).getByRole("button", { name: "Invite User" }).click();
  132 |   await page.getByRole("dialog", { name: "Invite New User" }).getByRole("combobox").click();
  133 |   await expect(page.getByRole("option", { name: new RegExp(name.replace(/ /g, "[ _]"), "i") })).toBeVisible();
  134 |   await page.keyboard.press("Escape");
  135 | });
  136 | 
  137 | test("TC_SET_ROL_006 Duplicate role name", async ({ page, api, tmpRole }) => {
  138 |   const existing = await tmpRole();
  139 |   await openRoles(page);
  140 |   const before = (await api.roles()).length;
  141 |   await main(page).getByRole("button", { name: "Create Role" }).click();
  142 |   const d = createDialog(page);
  143 |   await d.getByLabel("Role Name *").fill(existing.replace(/_/g, " "));
  144 |   await d.getByLabel("Description *").fill("Duplicate");
  145 |   await d.getByRole("button", { name: /^Recruiter Access/ }).click();
  146 |   await d.getByRole("button", { name: "Create Role" }).click();
  147 |   await expect(toast(page, "Creation Failed")).toBeVisible();
  148 |   expect((await api.roles()).length, "no second role").toBe(before);
  149 | });
  150 | 
  151 | test("TC_SET_ROL_007 Edit a role's permission groups", async ({ page, api, tmpRole }) => {
  152 |   const role = await tmpRole(["Recruiter Access"]);
  153 |   await openRoles(page);
  154 |   await actions(page, role).first().click();
  155 |   const d = editDialog(page);
  156 |   await expect(d).toBeVisible();
  157 |   await expect(d.getByText("Role names cannot be changed.")).toBeVisible();
  158 |   await expect(d.getByText("Role descriptions cannot be changed currently.")).toBeVisible();
  159 |   for (const tb of await d.getByRole("textbox").all()) await expect(tb).toBeDisabled();
  160 |   await d.getByRole("button", { name: /^Hiring Manager Access/ }).click();
  161 |   await d.getByRole("button", { name: "Save Changes" }).click();
  162 |   await expect(toast(page, "Role Updated")).toBeVisible();
  163 |   await expect.poll(async () => (await api.roles()).find((r) => r.roleName === role)!.permissionGroups?.map((g) => g.name).sort(),
  164 |     { message: "edited groups are saved (OBS-120)", timeout: 10_000 }).toContain("Hiring Manager Access");
  165 |   await expect(rowOf(page, role)).toContainText("Hiring Manager Access");
  166 | });
  167 | 
  168 | test("TC_SET_ROL_008 Edit role — remove every group", async ({ page, api, tmpRole }) => {
  169 |   const role = await tmpRole(["Recruiter Access"]);
  170 |   const groupsBefore = (await api.roles()).find((r) => r.roleName === role)!.permissionGroups?.map((g) => g.name);
```