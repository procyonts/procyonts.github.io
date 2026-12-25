# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: calendar/signed-in/events.spec.ts >> Filters & Scope >> TC_CAL_FL_004 Recruiter's calendar
- Location: tests/calendar/signed-in/events.spec.ts:230:3

# Error details

```
Error: GET client/paginated?page=0&size=100&tenantId=5f6a8319-78c0-4772-9c91-64b7b5145c3f&searchTerm=QA-Auto+Client+01 → 502 {}
```

# Test source

```ts
  1   | import fs from "fs";
  2   | import { request, type APIRequestContext } from "@playwright/test";
  3   | import { BASE_URL } from "../playwright.config";
  4   | 
  5   | /**
  6   |  * Thin client for the XATS backend, used for test SETUP and CLEANUP only (fast and
  7   |  * reliable). The behaviour under test is always exercised through the UI.
  8   |  * Auth = the Firebase id_token saved in a storage-state file by tests/auth.setup.ts.
  9   |  */
  10  | export class XatsApi {
  11  |   private constructor(
  12  |     private ctx: APIRequestContext,
  13  |     readonly tenantId: string,
  14  |     readonly userId: string,
  15  |   ) {}
  16  | 
  17  |   static async fromState(stateFile: string): Promise<XatsApi> {
  18  |     const state = JSON.parse(fs.readFileSync(stateFile, "utf8"));
  19  |     const token = state.cookies.find((c: { name: string }) => c.name === "id_token")?.value;
  20  |     const seedRaw = state.origins
  21  |       .flatMap((o: { localStorage?: { name: string; value: string }[] }) => o.localStorage ?? [])
  22  |       .find((i: { name: string }) => i.name === "xats_session_seed")?.value;
  23  |     if (!token || !seedRaw) throw new Error(`No session in ${stateFile}; did auth.setup.ts run?`);
  24  |     const seed = JSON.parse(seedRaw);
  25  | 
  26  |     const cfg = await (await fetch(`${BASE_URL}/api/config`)).json();
  27  |     const ctx = await request.newContext({
  28  |       baseURL: `${cfg.apiUrl}/api/${cfg.apiVersion}/`,
  29  |       extraHTTPHeaders: { Authorization: `Bearer ${token}` },
  30  |     });
  31  |     return new XatsApi(ctx, seed.tenant_id, seed.user_id);
  32  |   }
  33  | 
  34  |   private async call<T = any>(method: "GET" | "POST" | "PUT" | "PATCH" | "DELETE", path: string, data?: unknown): Promise<T> {
  35  |     const res = await this.ctx.fetch(path, { method, data });
  36  |     const body = await res.json().catch(() => ({}));
  37  |     const code = body?.status?.code;
  38  |     if (!res.ok() || (code && ![1001, 200, 201].includes(code))) {
> 39  |       throw new Error(`${method} ${path} → ${res.status()} ${JSON.stringify(body?.status ?? body).slice(0, 300)}`);
      |             ^ Error: GET client/paginated?page=0&size=100&tenantId=5f6a8319-78c0-4772-9c91-64b7b5145c3f&searchTerm=QA-Auto+Client+01 → 502 {}
  40  |     }
  41  |     // Most endpoints wrap results as { status, data }; admin/roles and admin/permission-groups return a bare array.
  42  |     return (Array.isArray(body) ? body : body.data) as T;
  43  |   }
  44  | 
  45  |   // ---------- users ----------
  46  |   /** [{ id, value: displayName }] */
  47  |   tenantUsers() {
  48  |     return this.call<{ id: string; value: string }[]>("GET", `tenants/users/${this.tenantId}`);
  49  |   }
  50  | 
  51  |   /** The signed-in user's own profile (Settings › My Profile). */
  52  |   myProfile() {
  53  |     return this.call<{ full_name: string; email: string; phone: string; country?: string; state?: string; city?: string }>("GET", "users/me");
  54  |   }
  55  | 
  56  |   /** Same call the My Profile page makes on Save — used to put the profile back after a test. */
  57  |   updateMyProfile(p: { full_name: string; phone: string; country?: string; state?: string; city?: string }) {
  58  |     return this.call("PUT", "users/me", { country: "", state: "", city: "", ...p });
  59  |   }
  60  | 
  61  |   // ---------- tenant users (Settings › User Assignment) — Admin session ----------
  62  |   private usersOf(data: any): TenantUser[] {
  63  |     return Array.isArray(data) ? data : data?.content ?? [];
  64  |   }
  65  | 
  66  |   /** Every user of the tenant, including pending invites. */
  67  |   async users() {
  68  |     return this.usersOf(await this.call("GET", "users?allUsers=true"));
  69  |   }
  70  | 
  71  |   async deletedUsers() {
  72  |     return this.usersOf(await this.call("GET", "users/deleted"));
  73  |   }
  74  | 
  75  |   async userByEmail(email: string) {
  76  |     return (await this.users()).find((u) => u.email?.toLowerCase() === email.toLowerCase());
  77  |   }
  78  | 
  79  |   /**
  80  |    * Same request as Invite User (sends a real invitation email). role = role name as QA has it:
  81  |    * "Recruiter", "Hiring_Manager", "Admin". The plan allows only 2 invites a minute, so a 429 is waited out and retried.
  82  |    */
  83  |   async inviteUser(fullName: string, email: string, role = "Recruiter") {
  84  |     for (let attempt = 1; ; attempt++) {
  85  |       try {
  86  |         await this.call("POST", "users", { email, role, fullName, full_name: fullName });
  87  |         break;
  88  |       } catch (e) {
  89  |         const wait = String(e).match(/→ 429 .*Retry in (\d+)s/);
  90  |         if (!wait || attempt > 3) throw e;
  91  |         await new Promise((r) => setTimeout(r, (Number(wait[1]) + 2) * 1000));
  92  |       }
  93  |     }
  94  |     const u = await this.userByEmail(email);
  95  |     if (!u) throw new Error(`Invited ${email} but it is not in the user list`);
  96  |     return u;
  97  |   }
  98  | 
  99  |   /** Soft delete (the user moves to Deleted Accounts). */
  100 |   deleteUser(id: string) {
  101 |     return this.call("DELETE", `users/${id}`);
  102 |   }
  103 | 
  104 |   /** Deletes every active/pending user whose email starts with the prefix (cleanup of throwaway invites). */
  105 |   async deleteUsersByEmailPrefix(prefix: string) {
  106 |     for (const u of await this.users()) {
  107 |       if (u.email?.startsWith(prefix) && u.status?.toUpperCase() !== "DELETED") await this.deleteUser(userId(u)).catch(() => {});
  108 |     }
  109 |   }
  110 | 
  111 |   // ---------- roles & permission groups (Settings › Access Management) — Admin session ----------
  112 |   roles() {
  113 |     return this.call<{ id: number; roleName: string; roleDesc?: string; tenantId: string | null; permissionGroups?: { id: number; name: string }[] }[]>("GET", "admin/roles");
  114 |   }
  115 | 
  116 |   groups() {
  117 |     return this.call<{ id: number; name: string; description?: string; tenantId: string | null; permissions?: { id: number; name: string }[] }[]>("GET", "admin/permission-groups");
  118 |   }
  119 | 
  120 |   /** Same request as the Create Role dialog. */
  121 |   createRole(roleName: string, description: string, groupIds: number[]) {
  122 |     return this.call("POST", "admin/roles", { roleName, role_name: roleName, description, groupIds, group_ids: groupIds });
  123 |   }
  124 | 
  125 |   deleteRole(roleName: string) {
  126 |     return this.call("DELETE", `admin/roles/${encodeURIComponent(roleName)}`);
  127 |   }
  128 | 
  129 |   /** Deletes every tenant role whose name starts with the prefix (case-insensitive). */
  130 |   async deleteRolesByPrefix(prefix: string) {
  131 |     for (const r of await this.roles()) {
  132 |       if (r.tenantId && r.roleName.toLowerCase().startsWith(prefix.toLowerCase())) await this.deleteRole(r.roleName).catch(() => {});
  133 |     }
  134 |   }
  135 | 
  136 |   /** Same request as the Create Permission Group dialog. permissions = names, e.g. "VIEW_CANDIDATE". */
  137 |   createGroup(name: string, description: string, permissions: string[]) {
  138 |     return this.call("POST", "admin/permission-groups", { name, group_name: name, description, group_desc: description, permissions });
  139 |   }
```