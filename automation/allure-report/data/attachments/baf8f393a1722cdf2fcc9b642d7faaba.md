# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: settings/signed-in/bulk-upload-clients.spec.ts >> TC_SET_BUC_001 Open Bulk Upload
- Location: tests/settings/signed-in/bulk-upload-clients.spec.ts:83:1

# Error details

```
Error: expect(page).toHaveURL(expected) failed

Expected pattern: /\/settings\/bulk-upload$/
Received string:  "https://xats.qa.procyonts.com/dashboard/settings/access-management/user-assignment"
Timeout: 20000ms

Call log:
  - Expect "toHaveURL" with timeout 20000ms
    43 × locator resolved to <html lang="en" class="h-full">…</html>
       - unexpected value "https://xats.qa.procyonts.com/dashboard/settings/access-management/user-assignment"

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
  - link "Dec 10, 2026":
    - /url: /dashboard/calendar
    - img
    - text: Dec 10, 2026
  - button "Notifications":
    - img
  - text: Admin
  - button "SS"
- main:
  - link:
    - /url: /dashboard/settings
    - img
  - heading "User Assignment" [level=1]
  - text: "Users: 5 / 20"
  - button "Invite User":
    - img
    - text: Invite User
  - paragraph: Manage user permissions by assigning specific roles to members of your organization.
  - img
  - textbox "Search by name or email..."
  - combobox: All Roles
  - tablist:
    - tab "Active Users (5)" [selected]
    - tab "Deleted Accounts (9)"
  - tabpanel "Active Users (5)":
    - table:
      - rowgroup:
        - row "USER EMAIL ROLE STATUS ACTIONS":
          - columnheader "USER"
          - columnheader "EMAIL"
          - columnheader "ROLE"
          - columnheader "STATUS"
          - columnheader "ACTIONS"
      - rowgroup:
        - row "SS Sujith Suji You Owner playwright@mailinator.com Admin ACTIVE":
          - cell "SS Sujith Suji You Owner"
          - cell "playwright@mailinator.com"
          - cell "Admin"
          - cell "ACTIVE"
          - cell:
            - button:
              - img
        - row "QP QA-Auto Permanent Invitee qa-perm-invitee@mailinator.com INVITATION LINK EXPIRED":
          - cell "QP QA-Auto Permanent Invitee"
          - cell "qa-perm-invitee@mailinator.com"
          - cell:
            - combobox: Recruiter
          - cell "INVITATION LINK EXPIRED"
          - cell:
            - button:
              - img
        - row "P penmding playwrightpending@mailinator.com INVITATION LINK EXPIRED":
          - cell "P penmding"
          - cell "playwrightpending@mailinator.com"
          - cell:
            - combobox: Recruiter
          - cell "INVITATION LINK EXPIRED"
          - cell:
            - button:
              - img
        - row "T Testtthm playwrighthm@mailinator.com ACTIVE":
          - cell "T Testtthm"
          - cell "playwrighthm@mailinator.com"
          - cell:
            - combobox: Hiring Manager
          - cell "ACTIVE"
          - cell:
            - button:
              - img
        - row "T Testrec playwrightrec@mailinator.com ACTIVE":
          - cell "T Testrec"
          - cell "playwrightrec@mailinator.com"
          - cell:
            - combobox: Recruiter
          - cell "ACTIVE"
          - cell:
            - button:
              - img
        - row:
          - cell
    - status
    - text: Showing 1 to 5 of 5 members Show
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
  2   | import fs from "fs";
  3   | import { test as base, expect } from "../../fixtures";
  4   | import { ADMIN_STATE } from "../../../playwright.config";
  5   | import { XatsApi } from "../../../utils/api";
  6   | 
  7   | /**
  8   |  * Settings › Bulk Upload › Clients (TC_SET_BUC_*), as the Admin.
  9   |  * Each test builds its own CSV; every client it creates is named "QA-Auto Bulk …" and deleted afterwards.
  10  |  */
  11  | const PREFIX = "QA-Auto Bulk";
  12  | const HEADER =
  13  |   "client_name,phone_code,phone,website,contact_name,contact_designation,contact_email,contact_phone_code,contact_phone,status,industries,account_name,ownership,company_size,office_address_country,office_address_state,office_address_city,office_address_pincode,description";
  14  | 
  15  | let seq = 0;
  16  | /** One valid client row; override any column by name. */
  17  | function clientRow(over: Record<string, string> = {}) {
  18  |   const n = `${Date.now() % 1_000_000}${seq++}`;
  19  |   const v: Record<string, string> = {
  20  |     client_name: `${PREFIX} Client ${n}`,
  21  |     phone_code: "1",
  22  |     phone: `98765${n.slice(-5).padStart(5, "0")}`,
  23  |     website: `https://qa-bulk-${n}.example.com`,
  24  |     contact_name: "QA Bulk Contact",
  25  |     contact_designation: "HR Manager",
  26  |     contact_email: `qa-bulk-${n}@mailinator.com`,
  27  |     contact_phone_code: "1",
  28  |     contact_phone: `98764${n.slice(-5).padStart(5, "0")}`,
  29  |     status: "ACTIVE",
  30  |     industries: "Information Technology",
  31  |     account_name: "QA Account",
  32  |     ownership: "External",
  33  |     company_size: "11-50",
  34  |     office_address_country: "United States",
  35  |     office_address_state: "California",
  36  |     office_address_city: "San Francisco",
  37  |     office_address_pincode: "94105",
  38  |     description: "Created by the automated bulk upload test",
  39  |     ...over,
  40  |   };
  41  |   return HEADER.split(",").map((k) => (/[",]/.test(v[k]) ? `"${v[k].replace(/"/g, '""')}"` : v[k])).join(",");
  42  | }
  43  | const csv = (...rows: string[]) => Buffer.from([HEADER, ...rows].join("\n") + "\n");
  44  | const nameOf = (row: string) => row.split(",")[0].replace(/^"|"$/g, "");
  45  | 
  46  | const test = base.extend<{ api: XatsApi }>({
  47  |   storageState: ADMIN_STATE,
  48  |   api: async ({}, use) => {
  49  |     const api = await XatsApi.fromState(ADMIN_STATE);
  50  |     await use(api);
  51  |     await api.dispose();
  52  |   },
  53  | });
  54  | test.describe.configure({ mode: "default" }); // one worker: the cleanup sweep must not hit another test's clients
  55  | for (const hook of [test.beforeAll, test.afterAll]) {
  56  |   hook(async () => {
  57  |     const api = await XatsApi.fromState(ADMIN_STATE);
  58  |     await api.deleteClientsByPrefix(PREFIX);
  59  |     await api.dispose();
  60  |   });
  61  | }
  62  | 
  63  | const main = (page: Page) => page.getByRole("main");
  64  | const fileInput = (page: Page) => main(page).locator("input[type=file]");
  65  | const uploadBtn = (page: Page) => main(page).getByRole("button", { name: "Upload", exact: true });
  66  | const summary = (page: Page) => main(page).getByText(/^Upload complete:/);
  67  | const resultRow = (page: Page, name: string) => main(page).getByRole("table").getByRole("row").filter({ hasText: name });
  68  | const alert = (page: Page) => main(page).getByRole("alert");
  69  | 
  70  | async function openClientsTab(page: Page) {
  71  |   await page.goto("/dashboard/settings/bulk-upload");
  72  |   await expect(main(page).getByRole("heading", { level: 1, name: "Bulk Upload" })).toBeVisible();
  73  | }
  74  | async function pick(page: Page, name: string, buffer: Buffer, mimeType = "text/csv") {
  75  |   await fileInput(page).setInputFiles({ name, mimeType, buffer });
  76  | }
  77  | async function upload(page: Page, buffer: Buffer, name = "qa-clients.csv") {
  78  |   await pick(page, name, buffer);
  79  |   await expect(uploadBtn(page)).toBeEnabled();
  80  |   await uploadBtn(page).click();
  81  | }
  82  | 
  83  | test("TC_SET_BUC_001 Open Bulk Upload", async ({ page }) => {
  84  |   await page.goto("/dashboard/settings");
  85  |   await main(page).getByRole("button", { name: "Data Management", exact: true }).click();
  86  |   await main(page).getByRole("link", { name: /^Bulk Upload/ }).click();
> 87  |   await expect(page).toHaveURL(/\/settings\/bulk-upload$/);
      |                      ^ Error: expect(page).toHaveURL(expected) failed
  88  |   await expect(main(page).getByText("Import clients in bulk using a CSV file. Download the template to get started.")).toBeVisible();
  89  |   for (const t of ["Clients", "Candidates", "Jobs"]) await expect(main(page).getByRole("link", { name: t, exact: true })).toBeVisible();
  90  |   await expect(main(page).getByRole("button", { name: "Download template" })).toBeVisible();
  91  |   await expect(main(page).getByRole("button", { name: "View accepted values" })).toBeVisible();
  92  |   await expect(main(page).getByText("CSV files only — maximum 5 MB")).toBeVisible();
  93  |   await expect(uploadBtn(page)).toBeDisabled();
  94  | });
  95  | 
  96  | test("TC_SET_BUC_002 Switch tabs", async ({ page }) => {
  97  |   await openClientsTab(page);
  98  |   await main(page).getByRole("link", { name: "Candidates", exact: true }).click();
  99  |   await expect(page).toHaveURL(/\/bulk-upload\/candidates$/);
  100 |   await expect(main(page).getByText("Resume Upload Guidelines")).toBeVisible();
  101 |   await main(page).getByRole("link", { name: "Jobs", exact: true }).click();
  102 |   await expect(page).toHaveURL(/\/bulk-upload\/jobs$/);
  103 |   await expect(main(page).getByText("Import jobs in bulk using a CSV file. Download the template to get started.")).toBeVisible();
  104 |   await main(page).getByRole("link", { name: "Clients", exact: true }).click();
  105 |   await expect(page).toHaveURL(/\/bulk-upload$/);
  106 |   await expect(main(page).getByText(/Import clients in bulk/)).toBeVisible();
  107 | });
  108 | 
  109 | test("TC_SET_BUC_003 Download the client template", async ({ page }) => {
  110 |   await openClientsTab(page);
  111 |   const [dl] = await Promise.all([page.waitForEvent("download"), main(page).getByRole("button", { name: "Download template" }).click()]);
  112 |   expect(dl.suggestedFilename()).toMatch(/\.csv$/);
  113 |   const header = fs.readFileSync(await dl.path(), "utf8").split(/\r?\n/)[0].split(",");
  114 |   for (const col of ["client_name", "phone_code", "phone", "website", "contact_name", "contact_designation", "contact_email", "contact_phone_code", "contact_phone"]) {
  115 |     expect(header, `template has mandatory column ${col}`).toContain(col);
  116 |   }
  117 | });
  118 | 
  119 | test("TC_SET_BUC_004 Accepted values dialog", async ({ page }) => {
  120 |   await openClientsTab(page);
  121 |   await main(page).getByRole("button", { name: "View accepted values" }).click();
  122 |   const d = page.getByRole("dialog", { name: "Accepted Values for Client & Contact Bulk Upload" });
  123 |   await expect(d).toBeVisible();
  124 |   await expect(d.getByText(/Mandatory fields:/)).toBeVisible();
  125 |   await expect(d).toContainText("Client Name, Phone Code, Phone Number, Website, Contact Name");
  126 |   for (const [field, sample] of [["Client Status", "Active, Inactive"], ["Ownership", "Internal, External"], ["Company Size", "1-10, 11-50"], ["Industry", "Healthcare"]]) {
  127 |     await expect(d.getByRole("row").filter({ hasText: field })).toContainText(sample);
  128 |   }
  129 |   await d.getByRole("button", { name: "Got it" }).click();
  130 |   await expect(d).toBeHidden();
  131 | });
  132 | 
  133 | test("TC_SET_BUC_005 Non-CSV file refused", async ({ page }) => {
  134 |   await openClientsTab(page);
  135 |   for (const [name, mime] of [["clients.xlsx", "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"], ["clients.pdf", "application/pdf"]]) {
  136 |     await pick(page, name, Buffer.from("not a csv"), mime);
  137 |     await expect(alert(page).filter({ hasText: "Only CSV files are accepted." }), name).toBeVisible();
  138 |     await expect(uploadBtn(page)).toBeDisabled();
  139 |   }
  140 | });
  141 | 
  142 | test("TC_SET_BUC_006 Upper-case .CSV extension", async ({ page }) => {
  143 |   await openClientsTab(page);
  144 |   await pick(page, "CLIENTS.CSV", csv(clientRow()));
  145 |   await expect(alert(page).filter({ hasText: "Only CSV files are accepted." }), "'.CSV' must be accepted like '.csv' (OBS-118)").toHaveCount(0);
  146 |   await expect(uploadBtn(page)).toBeEnabled();
  147 | });
  148 | 
  149 | test("TC_SET_BUC_007 File over 5 MB refused", async ({ page }) => {
  150 |   await openClientsTab(page);
  151 |   const big = Buffer.concat([csv(clientRow()), Buffer.alloc(6 * 1024 * 1024, "#")]);
  152 |   await pick(page, "big.csv", big);
  153 |   await expect(alert(page).filter({ hasText: /File exceeds the 5 MB size limit \(6(\.\d+)? MB\)\./ })).toBeVisible();
  154 |   await expect(uploadBtn(page)).toBeDisabled();
  155 | });
  156 | 
  157 | test("TC_SET_BUC_008 Selected file shown / removed", async ({ page }) => {
  158 |   await openClientsTab(page);
  159 |   await pick(page, "qa-selected.csv", csv(clientRow()));
  160 |   await expect(main(page).getByText("qa-selected.csv")).toBeVisible();
  161 |   await expect(main(page).getByText(/^\d+(\.\d+)? (B|KB|bytes)$/)).toBeVisible();
  162 |   await expect(uploadBtn(page)).toBeEnabled();
  163 |   await main(page).getByRole("button", { name: "Remove file" }).click();
  164 |   await expect(main(page).getByText("qa-selected.csv")).toBeHidden();
  165 |   await expect(uploadBtn(page)).toBeDisabled();
  166 | });
  167 | 
  168 | test("TC_SET_BUC_009 Upload valid clients", async ({ page, api }) => {
  169 |   const a = clientRow(), b = clientRow();
  170 |   await openClientsTab(page);
  171 |   await upload(page, csv(a, b));
  172 |   await expect(summary(page)).toHaveText("Upload complete: 2 created, 0 skipped, 0 failed.");
  173 |   for (const r of [a, b]) await expect(resultRow(page, nameOf(r))).toContainText("Success");
  174 |   for (const r of [a, b]) expect(await api.clientByName(nameOf(r)), `${nameOf(r)} exists`).toBeTruthy();
  175 |   await main(page).getByRole("link", { name: /Proceed to Clients/ }).click();
  176 |   await expect(page).toHaveURL(/\/dashboard\/clients/);
  177 | });
  178 | 
  179 | test("TC_SET_BUC_010 Mixed valid and invalid rows", async ({ page, api }) => {
  180 |   const good = clientRow();
  181 |   const noName = clientRow({ client_name: "" });
  182 |   const badEmail = clientRow({ contact_email: "not-an-email" });
  183 |   const badIndustry = clientRow({ industries: "Space" });
  184 |   await openClientsTab(page);
  185 |   await upload(page, csv(good, noName, badEmail, badIndustry));
  186 |   await expect(summary(page)).toHaveText("Upload complete: 1 created, 0 skipped, 3 failed.");
  187 |   await expect(resultRow(page, nameOf(good))).toContainText("Success");
```