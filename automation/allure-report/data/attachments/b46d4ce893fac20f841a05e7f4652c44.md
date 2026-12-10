# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: auth/public/password-verify-invite.spec.ts >> Forgot Password >> TC_AUTH_FP_004 Request reset for a registered email
- Location: tests/auth/public/password-verify-invite.spec.ts:32:3

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: getByText('Please check your inbox for the password reset instructions.').first()
Expected: visible
Timeout: 20000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" getByText('Please check your inbox for the password reset instructions.').first() with timeout 20000ms
  - waiting for getByText('Please check your inbox for the password reset instructions.').first()

```

```yaml
- region "Notifications (F8)":
  - list
- img "XATZ Logo"
- text: XATZ Enterprise Recruitment Solution
- heading "Hire smarter, not harder" [level=1]
- paragraph: Transform your recruitment process with our all-in-one ATS platform designed for modern staffing agencies.
- img
- heading "Smart Job Matching" [level=3]
- paragraph: AI-powered candidate recommendations
- img
- heading "Collaborative Hiring" [level=3]
- paragraph: Work seamlessly with your team
- img
- heading "Analytics Dashboard" [level=3]
- paragraph: Track performance in real-time
- text: © 2026 XATZ
- heading "Check your email" [level=2]
- paragraph: If an account exists for this email, you'll receive a password reset link shortly.
- img
- button "Return to Sign In"
- paragraph:
  - text: Didn't receive the email? Check your spam folder or
  - button "try another email."
- alert
```

# Test source

```ts
  1   | import type { Page } from "@playwright/test";
  2   | import { test, expect } from "../../fixtures";
  3   | import { account, unregisteredEmail } from "../../../utils/accounts";
  4   | 
  5   | test.describe("Forgot Password", () => {
  6   |   test.beforeEach(async ({ page }) => {
  7   |     await page.goto("/auth/forgot-password");
  8   |   });
  9   | 
  10  |   const emailField = (page: Page) => page.getByPlaceholder("john@company.com");
  11  |   const sendButton = (page: Page) => page.getByRole("button", { name: "Send Reset Link" });
  12  | 
  13  |   test("TC_AUTH_FP_001 Forgot password page displays all elements", async ({ page }) => {
  14  |     await expect(page.getByText("Forgot password?").first()).toBeVisible();
  15  |     await expect(page.getByText("Work Email").first()).toBeVisible();
  16  |     await expect(emailField(page)).toBeVisible();
  17  |     await expect(sendButton(page)).toBeEnabled();
  18  |     await expect(page.getByRole("link", { name: /back to sign in/i })).toBeVisible();
  19  |   });
  20  | 
  21  |   test("TC_AUTH_FP_002 Submit with empty email", async ({ page }) => {
  22  |     await sendButton(page).click();
  23  |     await expect(page.getByText("Email is required")).toBeVisible();
  24  |   });
  25  | 
  26  |   test("TC_AUTH_FP_003 Submit with invalid email format", async ({ page }) => {
  27  |     await emailField(page).fill("john@company");
  28  |     await sendButton(page).click();
  29  |     await expect(page.getByText("Please enter a valid email address")).toBeVisible();
  30  |   });
  31  | 
  32  |   test("TC_AUTH_FP_004 Request reset for a registered email", async ({ page }) => {
  33  |     await emailField(page).fill(account("RECRUITER").email);
  34  |     await sendButton(page).click();
> 35  |     await expect(page.getByText("Please check your inbox for the password reset instructions.").first()).toBeVisible();
      |                                                                                                          ^ Error: expect(locator).toBeVisible() failed
  36  |     await expect(page.getByText("Check your email").first()).toBeVisible();
  37  |   });
  38  | 
  39  |   test("TC_AUTH_FP_005 Request reset for an unregistered email", async ({ page }) => {
  40  |     await emailField(page).fill(unregisteredEmail());
  41  |     await sendButton(page).click();
  42  |     // DEFECT (OBS-07): API answers 404 "User not found with email: …", revealing which emails exist.
  43  |     // Must look the same as a registered email so the page doesn't reveal which accounts exist.
  44  |     await expect(page.getByText("Check your email").first()).toBeVisible();
  45  |   });
  46  | 
  47  |   test("TC_AUTH_FP_006 Back to sign-in", async ({ page }) => {
  48  |     await emailField(page).fill(account("RECRUITER").email);
  49  |     await sendButton(page).click();
  50  |     await expect(page.getByText("Check your email").first()).toBeVisible();
  51  |     await page.getByRole("button", { name: /sign in/i }).click();
  52  |     await expect(page).toHaveURL(/\/sign-in/);
  53  |   });
  54  | });
  55  | 
  56  | test.describe("Reset Password", () => {
  57  |   test("TC_AUTH_RS_001 Reset page without a reset code", async ({ page }) => {
  58  |     await page.goto("/auth/reset-password");
  59  |     await expect(page.getByText("Invalid or incomplete password reset link. No reset code found.")).toBeVisible();
  60  |     await expect(page.getByRole("button", { name: "Update Password" })).toBeDisabled();
  61  |     await expect(page.getByRole("link", { name: "Request a new link" })).toHaveAttribute("href", "/auth/forgot-password");
  62  |   });
  63  | 
  64  |   test("TC_AUTH_RS_002 Reset page with an invalid code", async ({ page }) => {
  65  |     await page.goto("/auth/reset-password?oobCode=invalid123");
  66  |     await expect(page.getByText("The link is invalid or has already been used.")).toBeVisible();
  67  |     await expect(page.getByRole("button", { name: "Update Password" })).toBeDisabled();
  68  |     await expect(page.getByRole("link", { name: "Request a new link" })).toBeVisible();
  69  |   });
  70  | });
  71  | 
  72  | test.describe("Email Verification", () => {
  73  |   test("TC_AUTH_EV_003 Verification prompt without a signed-in user", async ({ page }) => {
  74  |     await page.goto("/auth/verify-email-prompt");
  75  |     await expect(page).toHaveURL(/\/sign-up/);
  76  |   });
  77  | 
  78  |   test("TC_AUTH_EV_007 Action page with missing parameters", async ({ page }) => {
  79  |     await page.goto("/auth/action");
  80  |     await expect(page.getByText("Invalid or missing action code.")).toBeVisible();
  81  |   });
  82  | 
  83  |   test("TC_AUTH_EV_008 Action page with an unknown mode", async ({ page }) => {
  84  |     await page.goto("/auth/action?mode=foo&oobCode=abc");
  85  |     await expect(page.getByText("Unknown action mode.")).toBeVisible();
  86  |   });
  87  | });
  88  | 
  89  | test.describe("Invited User Onboarding", () => {
  90  |   test("TC_AUTH_IN_002 Invite page without a token", async ({ page }) => {
  91  |     await page.goto("/invite/onboarding");
  92  |     await expect(page.getByText("Invalid or expired invitation link.")).toBeVisible();
  93  |   });
  94  | 
  95  |   test("TC_AUTH_IN_003 Invite page with an invalid token", async ({ page }) => {
  96  |     await page.goto("/invite/onboarding?token=invalid123");
  97  |     await expect(page.getByText(/invalid|expired|no longer valid|unable to verify/i).first()).toBeVisible();
  98  |     await expect(page.getByPlaceholder("xxxxxx")).toHaveCount(0);
  99  |   });
  100 | });
  101 | 
  102 | test.describe("Route Protection", () => {
  103 |   test("TC_AUTH_RP_001 Dashboard pages require sign-in", async ({ page }) => {
  104 |     for (const route of ["/dashboard", "/dashboard/candidates", "/dashboard/jobs", "/dashboard/clients", "/dashboard/settings/profile", "/onboarding"]) {
  105 |       await page.goto(route);
  106 |       await expect(page, `${route} should redirect to sign-in`).toHaveURL(/\/sign-in/);
  107 |     }
  108 |   });
  109 | 
  110 |   test("TC_AUTH_RP_002 User returns to the requested page after signing in", async ({ page }) => {
  111 |     test.info().annotations.push({ type: "known issue", description: "OBS-02: middleware drops redirectUrl" });
  112 |     test.fail(true, "Known issue OBS-02 — remove this line once fixed");
  113 |     const { SignInPage } = await import("../../../pages/SignInPage");
  114 |     await page.goto("/dashboard/jobs");
  115 |     await expect(page).toHaveURL(/\/sign-in/);
  116 |     const rec = account("RECRUITER");
  117 |     await new SignInPage(page).signIn(rec.email, rec.password);
  118 |     await expect(page).toHaveURL(/\/dashboard\/jobs/, { timeout: 45_000 });
  119 |   });
  120 | });
  121 | 
```