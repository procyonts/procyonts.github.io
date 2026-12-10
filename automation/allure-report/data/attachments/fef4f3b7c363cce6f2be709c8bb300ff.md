# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: auth/session/sign-out.spec.ts >> Sign Out (Hiring Manager account) >> TC_AUTH_SO_003 Confirm logout
- Location: tests/auth/session/sign-out.spec.ts:42:3

# Error details

```
Error: 'Logged Out' toast should appear (OBS-08)

expect(received).toBe(expected) // Object.is equality

Expected: true
Received: false
```

# Page snapshot

```yaml
- generic [active] [ref=f1e1]:
  - region "Notifications (F8)":
    - list
  - generic [ref=f1e3]:
    - generic [ref=f1e4]:
      - generic [ref=f1e5]:
        - generic [ref=f1e6]:
          - img "XATZ Logo" [ref=f1e8]
          - generic [ref=f1e9]:
            - generic [ref=f1e10]: XATZ
            - generic [ref=f1e12]: Enterprise Recruitment Solution
        - generic [ref=f1e13]:
          - heading "Hire smarter, not harder" [level=1] [ref=f1e14]: Hire smarter,not harder
          - paragraph [ref=f1e15]: Transform your recruitment process with our all-in-one ATS platform designed for modern staffing agencies.
        - generic [ref=f1e16]:
          - generic [ref=f1e22]:
            - heading "Smart Job Matching" [level=3] [ref=f1e23]
            - paragraph [ref=f1e24]: AI-powered candidate recommendations
          - generic [ref=f1e32]:
            - heading "Collaborative Hiring" [level=3] [ref=f1e33]
            - paragraph [ref=f1e34]: Work seamlessly with your team
          - generic [ref=f1e42]:
            - heading "Analytics Dashboard" [level=3] [ref=f1e43]
            - paragraph [ref=f1e44]: Track performance in real-time
      - generic [ref=f1e45]: © 2026 XATZ
    - generic [ref=f1e51]:
      - generic [ref=f1e52]:
        - heading "Welcome back" [level=2] [ref=f1e53]
        - paragraph [ref=f1e54]: Sign in to your account to continue
      - generic [ref=f1e56]:
        - generic [ref=f1e57]:
          - generic [ref=f1e58]:
            - text: Email Address
            - textbox "name@gmail.com" [ref=f1e64]
          - generic [ref=f1e65]:
            - generic [ref=f1e66]: Password
            - generic [ref=f1e73]:
              - textbox "xxxxxx" [ref=f1e74]
              - button "Show password" [ref=f1e75] [cursor=pointer]
        - generic [ref=f1e81]:
          - generic [ref=f1e82] [cursor=pointer]:
            - checkbox "Remember me" [ref=f1e84]
            - generic [ref=f1e85]: Remember me
          - link "Forgot password?" [ref=f1e86] [cursor=pointer]:
            - /url: /auth/forgot-password
        - button "Sign In" [ref=f1e87] [cursor=pointer]
        - generic [ref=f1e88]: Or continue with
        - button "Continue with Google" [ref=f1e94] [cursor=pointer]
        - paragraph [ref=f1e97]:
          - text: Don't have an account?
          - link "Sign up" [ref=f1e98] [cursor=pointer]:
            - /url: /sign-up
        - paragraph [ref=f1e100]:
          - text: Are you a job seeker?
          - link "Go to Candidate Portal" [ref=f1e101] [cursor=pointer]:
            - /url: /candidate/sign-in
  - alert [ref=f1e102]
```

# Test source

```ts
  1   | import { test, expect } from "../../fixtures";
  2   | import { SignInPage } from "../../../pages/SignInPage";
  3   | import { DashboardShell } from "../../../pages/DashboardShell";
  4   | import { account } from "../../../utils/accounts";
  5   | 
  6   | // Uses the Hiring Manager account only: logging out revokes that user's sessions
  7   | // everywhere, so no other test may depend on this account being signed in.
  8   | // The "session" project runs these one at a time (workers: 1) without skipping the rest on a failure.
  9   | 
  10  | test.describe("Sign Out (Hiring Manager account)", () => {
  11  |   let shell: DashboardShell;
  12  | 
  13  |   test.beforeEach(async ({ page }) => {
  14  |     shell = new DashboardShell(page);
  15  |   });
  16  | 
  17  |   test("TC_AUTH_SI_004 Hiring Manager lands on the Manager dashboard", async ({ page }) => {
  18  |     await new SignInPage(page).signInAs(account("MANAGER"));
  19  |     await expect(page).toHaveURL(/\/dashboard$/);
  20  |     await expect(shell.roleBadge(/hiring.?manager/i)).toBeVisible();
  21  |   });
  22  | 
  23  |   test("TC_AUTH_SO_001 Log Out asks for confirmation", async ({ page }) => {
  24  |     await new SignInPage(page).signInAs(account("MANAGER"));
  25  |     await shell.openLogoutDialog();
  26  |     await expect(shell.logoutDialog.getByText("Are you sure you want to log out?")).toBeVisible();
  27  |     await expect(shell.logoutDialog.getByRole("button", { name: "Cancel" })).toBeVisible();
  28  |     await expect(shell.logoutDialog.getByRole("button", { name: "Logout", exact: true })).toBeVisible();
  29  |   });
  30  | 
  31  |   test("TC_AUTH_SO_002 Cancel keeps the user signed in", async ({ page }) => {
  32  |     await new SignInPage(page).signInAs(account("MANAGER"));
  33  |     await shell.openLogoutDialog();
  34  |     await shell.logoutDialog.getByRole("button", { name: "Cancel" }).click();
  35  |     await expect(shell.logoutDialog).toBeHidden();
  36  |     await expect(page).toHaveURL(/\/dashboard/);
  37  |     // Page must still be clickable (no stuck overlay): the avatar menu opens again.
  38  |     await shell.avatar.click();
  39  |     await expect(page.getByRole("menuitem", { name: "Log Out" })).toBeVisible();
  40  |   });
  41  | 
  42  |   test("TC_AUTH_SO_003 Confirm logout", async ({ page, context }) => {
  43  |     await new SignInPage(page).signInAs(account("MANAGER"));
  44  |     await shell.openLogoutDialog();
  45  |     // The toast shows briefly before the app reloads to /sign-in, so look for it right after the click.
  46  |     const toast = page.getByText("You have been logged out successfully.").first();
  47  |     const toastSeen = toast.waitFor({ timeout: 10_000 }).then(() => true, () => false);
  48  |     await shell.confirmLogout();
> 49  |     expect(await toastSeen, "'Logged Out' toast should appear (OBS-08)").toBe(true);
      |                                                                          ^ Error: 'Logged Out' toast should appear (OBS-08)
  50  |     const names = (await context.cookies()).map((c) => c.name);
  51  |     expect(names).not.toContain("id_token");
  52  |     expect(names).not.toContain("refresh_token");
  53  |   });
  54  | 
  55  |   test("TC_AUTH_SO_004 Dashboard is not reachable after logout", async ({ page }) => {
  56  |     await new SignInPage(page).signInAs(account("MANAGER"));
  57  |     await shell.openLogoutDialog();
  58  |     await shell.confirmLogout();
  59  |     await page.goto("/dashboard");
  60  |     await expect(page).toHaveURL(/\/sign-in/);
  61  |     await page.goBack();
  62  |     await expect(page).toHaveURL(/\/sign-in/);
  63  |   });
  64  | 
  65  |   test("TC_AUTH_SO_005 Log out from Settings > Profile", async ({ page }) => {
  66  |     await new SignInPage(page).signInAs(account("MANAGER"));
  67  |     await page.goto("/dashboard/settings/profile");
  68  |     await page.getByRole("button", { name: "Log Out" }).click();
  69  |     await expect(shell.logoutDialog).toBeVisible();
  70  |     await shell.confirmLogout();
  71  |     await expect(page).toHaveURL(/\/sign-in/);
  72  |   });
  73  | 
  74  |   test("TC_AUTH_SI_019 Remember me saves the email", async ({ page }) => {
  75  |     const hm = account("MANAGER");
  76  |     const signIn = new SignInPage(page);
  77  |     await signIn.signInAs(hm, { rememberMe: true });
  78  |     await shell.openLogoutDialog();
  79  |     await shell.confirmLogout();
  80  |     await signIn.goto();
  81  |     await expect(signIn.email).toHaveValue(hm.email);
  82  |     await expect(signIn.rememberMe).toBeChecked();
  83  |   });
  84  | 
  85  |   test("TC_AUTH_SI_020 Unticking Remember me forgets the email", async ({ page }) => {
  86  |     const hm = account("MANAGER");
  87  |     const signIn = new SignInPage(page);
  88  |     // Remember first, then sign in again with it unticked.
  89  |     await signIn.signInAs(hm, { rememberMe: true });
  90  |     await shell.openLogoutDialog();
  91  |     await shell.confirmLogout();
  92  |     await signIn.signInAs(hm, { rememberMe: false });
  93  |     await shell.openLogoutDialog();
  94  |     await shell.confirmLogout();
  95  |     await signIn.goto();
  96  |     await expect(signIn.email).toHaveValue("");
  97  |     await expect(signIn.rememberMe).not.toBeChecked();
  98  |   });
  99  | });
  100 | 
```