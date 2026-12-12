# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: settings/session/profile-logout.spec.ts >> TC_SET_PRF_015 Log Out from the profile card — confirm
- Location: tests/settings/session/profile-logout.spec.ts:28:1

# Error details

```
Test timeout of 90000ms exceeded.
```

```
Error: locator.click: Test timeout of 90000ms exceeded.
Call log:
  - waiting for getByRole('dialog', { name: 'Confirm Logout' }).getByRole('button', { name: /^(Log ?Out|Confirm|Yes)/i })

```

# Page snapshot

```yaml
- generic:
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
              - generic: Dec 12, 2026
            - generic:
              - button:
                - generic: "14"
            - generic: Hiring Manager
            - button:
              - generic: T
      - main:
        - generic:
          - generic:
            - generic:
              - button
              - heading [level=1]: My Profile
            - paragraph: Manage your personal information
          - generic:
            - generic:
              - generic:
                - generic:
                  - button:
                    - generic: T
                  - generic:
                    - paragraph: Testtthm
                    - generic:
                      - generic: Hiring Manager
                      - generic: Active
                      - generic: Playwright test
                - button:
                  - generic: Log Out
              - generic:
                - generic:
                  - generic:
                    - generic: Full Name *
                    - textbox:
                      - /placeholder: Your full name
                      - text: Testtthm
                  - generic:
                    - text: Email
                    - textbox [disabled]:
                      - /placeholder: you@example.com
                      - text: playwrighthm@mailinator.com
                  - generic:
                    - text: Phone Number
                    - textbox:
                      - /placeholder: +1 555 000 0000
                      - text: "7657656756"
                  - generic:
                    - generic:
                      - text: Country
                      - generic:
                        - combobox:
                          - generic: Select country
                    - generic:
                      - text: State
                      - combobox [disabled] [ref=f1e1]:
                        - generic [ref=f1e2]: Select state
                    - generic:
                      - text: City
                      - combobox [disabled] [ref=f1e4]:
                        - generic [ref=f1e5]: Select city
              - generic:
                - button: Save Changes
  - alert
  - dialog "Confirm Log Out" [ref=f1e8]:
    - generic [ref=f1e9]:
      - heading "Confirm Log Out" [level=2] [ref=f1e10]
      - paragraph [ref=f1e11]: Are you sure you want to log out of your account?
    - generic [ref=f1e12]:
      - button "Cancel" [active] [ref=f1e13] [cursor=pointer]
      - button "Log Out" [ref=f1e14] [cursor=pointer]
    - button "Close" [ref=f1e15] [cursor=pointer]
```

# Test source

```ts
  1  | import type { Page } from "@playwright/test";
  2  | import { test, expect } from "../../fixtures";
  3  | import { SignInPage } from "../../../pages/SignInPage";
  4  | import { account } from "../../../utils/accounts";
  5  | 
  6  | // "session" project: Log Out revokes all of the Hiring Manager's sessions, so it never shares an account with parallel tests.
  7  | const main = (page: Page) => page.getByRole("main");
  8  | const dialog = (page: Page) => page.getByRole("dialog", { name: "Confirm Logout" });
  9  | 
  10 | async function openProfileAsManager(page: Page) {
  11 |   await new SignInPage(page).signInAs(account("MANAGER"));
  12 |   await page.goto("/dashboard/settings/profile");
  13 |   await expect(main(page).getByRole("heading", { level: 1, name: "My Profile" })).toBeVisible();
  14 | }
  15 | 
  16 | test("TC_SET_PRF_014 Log Out from the profile card — cancel", async ({ page }) => {
  17 |   await openProfileAsManager(page);
  18 |   await main(page).getByRole("button", { name: "Log Out" }).click();
  19 |   await expect(dialog(page)).toBeVisible();
  20 |   await expect(dialog(page).getByText("Are you sure you want to log out of your account?")).toBeVisible();
  21 |   await dialog(page).getByRole("button", { name: "Cancel" }).click();
  22 |   await expect(dialog(page)).toBeHidden();
  23 |   await page.reload();
  24 |   await expect(page, "still signed in").toHaveURL(/\/settings\/profile$/);
  25 |   await expect(main(page).getByRole("heading", { level: 1, name: "My Profile" })).toBeVisible();
  26 | });
  27 | 
  28 | test("TC_SET_PRF_015 Log Out from the profile card — confirm", async ({ page }) => {
  29 |   await openProfileAsManager(page);
  30 |   await main(page).getByRole("button", { name: "Log Out" }).click();
> 31 |   await dialog(page).getByRole("button", { name: /^(Log ?Out|Confirm|Yes)/i }).click();
     |                                                                                ^ Error: locator.click: Test timeout of 90000ms exceeded.
  32 |   await expect(page).toHaveURL(/\/sign-in/);
  33 |   await page.goBack();
  34 |   await page.waitForTimeout(2000);
  35 |   await expect(page, "Back does not reopen the dashboard").toHaveURL(/\/sign-in/);
  36 | });
  37 | 
```