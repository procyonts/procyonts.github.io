# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: settings/signed-in/permission-groups.spec.ts >> TC_SET_GRP_007 Delete a group
- Location: tests/settings/signed-in/permission-groups.spec.ts:160:1

# Error details

```
Error: the message names the group (OBS-121)

expect(locator).toContainText(expected) failed

Locator: getByRole('dialog').filter({ hasText: 'Delete Group' })
Expected substring: "QA-Auto Group 974457"
Received string:    "Delete GroupAre you sure you want to delete Permission Group ? This action cannot be undone.CancelDeleteClose"
Timeout: 20000ms

Call log:
  - the message names the group (OBS-121) getByRole('dialog').filter({ hasText: 'Delete Group' }) with timeout 20000ms
  - waiting for getByRole('dialog').filter({ hasText: 'Delete Group' })
    44 × locator resolved to <div role="dialog" tabindex="-1" id="radix-:r0:" data-state="open" aria-labelledby="radix-:r1:" aria-describedby="radix-:r2:" class="fixed left-[50%] top-[50%] z-50 grid w-full max-w-lg translate-x-[-50%] translate-y-[-50%] gap-4 border bg-background p-6 shadow-lg duration-200 data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0 data-[state=closed]:zoom-out-95 data-[state=open]:zoom-in-95 data-[state=closed]:slide-out-to-left-1/2 da…>…</div>
       - unexpected value "Delete GroupAre you sure you want to delete Permission Group ? This action cannot be undone.CancelDeleteClose"

```

```yaml
- dialog "Delete Group":
  - img
  - heading "Delete Group" [level=2]
  - paragraph: Are you sure you want to delete Permission Group ? This action cannot be undone.
  - button "Cancel"
  - button "Delete":
    - img
    - text: Delete
  - button "Close":
    - img
    - text: Close
```

# Test source

```ts
  66  | test("TC_SET_GRP_001 Open Permission Groups", async ({ page }) => {
  67  |   await openGroups(page);
  68  |   await expect(main(page).getByText("Define reusable sets of permissions for consistency.")).toBeVisible();
  69  |   await expect(main(page).getByRole("button", { name: "New Group" })).toBeVisible();
  70  |   await expect(main(page).getByPlaceholder("Search groups...")).toBeVisible();
  71  |   for (const g of ["Admin Access", "Hiring Manager Access", "Recruiter Access"]) {
  72  |     const r = rowOf(page, g);
  73  |     await expect(r.getByRole("button", { name: "Global Group" }), `${g} is a view-only Global Group`).toBeVisible();
  74  |     await expect(r.getByRole("button"), `${g} has no edit/delete`).toHaveCount(1);
  75  |   }
  76  | });
  77  | 
  78  | test("TC_SET_GRP_002 View a global group", async ({ page }) => {
  79  |   await openGroups(page);
  80  |   await rowOf(page, "Recruiter Access").getByRole("button", { name: "Global Group" }).click();
  81  |   const d = page.getByRole("dialog", { name: "View Permission Group" });
  82  |   await expect(d).toBeVisible();
  83  |   await expect(d.getByRole("textbox", { name: "Group Name" })).toHaveValue("Recruiter Access");
  84  |   await expect(d.getByRole("textbox", { name: "Group Name" })).toBeDisabled();
  85  |   await expect(d.getByRole("textbox", { name: "Description" })).toBeDisabled();
  86  |   await expect(d.getByRole("checkbox", { checked: true }).first(), "its permissions are ticked").toBeVisible();
  87  |   for (const cb of await d.getByRole("checkbox").all()) await expect(cb).toBeDisabled();
  88  |   await expect(d.getByRole("button", { name: /Create Group|Update Group/ })).toHaveCount(0);
  89  | });
  90  | 
  91  | test("TC_SET_GRP_003 Create group — required fields", async ({ page, api }) => {
  92  |   await openGroups(page);
  93  |   const before = (await api.groups()).length;
  94  |   const d = await openNewGroup(page);
  95  |   await d.getByRole("button", { name: "Create Group" }).click();
  96  |   await expect(toast(page, "Group name, description, and at least one permission are required.")).toBeVisible();
  97  |   // Name + description but no permission is refused too
  98  |   await d.getByRole("textbox", { name: "Group Name" }).fill(uniq());
  99  |   await d.getByRole("textbox", { name: "Description" }).fill("No permissions");
  100 |   await d.getByRole("button", { name: "Create Group" }).click();
  101 |   await expect(toast(page, "Validation Error").last()).toBeVisible();
  102 |   await expect(d, "dialog stays open").toBeVisible();
  103 |   expect((await api.groups()).length, "nothing created").toBe(before);
  104 | });
  105 | 
  106 | test("TC_SET_GRP_004 Create a group", async ({ page, api }) => {
  107 |   const name = uniq();
  108 |   await openGroups(page);
  109 |   const d = await openNewGroup(page);
  110 |   await d.getByRole("textbox", { name: "Group Name" }).fill(name);
  111 |   await d.getByRole("textbox", { name: "Description" }).fill("Created by the automated Permission Groups test");
  112 |   await permBox(page, "VIEW CANDIDATE").click();
  113 |   await permBox(page, "VIEW JOB").click();
  114 |   await d.getByRole("button", { name: "Create Group" }).click();
  115 |   await expect(toast(page, "Group Created")).toBeVisible();
  116 |   await expect(toast(page, `Permission group "${name}" has been successfully saved.`)).toBeVisible();
  117 |   await expect(d).toBeHidden();
  118 |   await expect(rowOf(page, name)).toBeVisible();
  119 |   const g = (await api.groups()).find((x) => x.name === name);
  120 |   expect(g?.permissions?.map((p) => p.name).sort()).toEqual(["VIEW_CANDIDATE", "VIEW_JOB"]);
  121 | 
  122 |   // Selectable when creating a role
  123 |   await page.goto("/dashboard/settings/access-management/roles");
  124 |   await main(page).getByRole("button", { name: "Create Role" }).click();
  125 |   await expect(page.getByRole("dialog", { name: "Create New Role" }).getByRole("heading", { name, level: 3 })).toBeVisible();
  126 | });
  127 | 
  128 | test("TC_SET_GRP_005 Duplicate group name", async ({ page, api, tmpGroup }) => {
  129 |   const existing = await tmpGroup();
  130 |   await openGroups(page);
  131 |   const before = (await api.groups()).length;
  132 |   const d = await openNewGroup(page);
  133 |   await d.getByRole("textbox", { name: "Group Name" }).fill(existing.name);
  134 |   await d.getByRole("textbox", { name: "Description" }).fill("Duplicate");
  135 |   await permBox(page, "VIEW CLIENT").click();
  136 |   await d.getByRole("button", { name: "Create Group" }).click();
  137 |   await expect(toast(page, "Error")).toBeVisible();
  138 |   expect((await api.groups()).length, "no second group").toBe(before);
  139 | });
  140 | 
  141 | test("TC_SET_GRP_006 Edit a group", async ({ page, api, tmpGroup }) => {
  142 |   const g = await tmpGroup(["VIEW_CANDIDATE"]);
  143 |   await openGroups(page);
  144 |   await rowOf(page, g.name).getByRole("button").first().click(); // Edit (pencil)
  145 |   const d = page.getByRole("dialog", { name: "Edit Permission Group" });
  146 |   await expect(d).toBeVisible();
  147 |   await expect(d.getByRole("checkbox", { name: "VIEW CANDIDATE", exact: true })).toBeChecked();
  148 |   await d.getByRole("textbox", { name: "Description" }).fill("Edited by the automated test");
  149 |   await d.getByRole("checkbox", { name: "VIEW CLIENT", exact: true }).click();
  150 |   await d.getByRole("button", { name: "Update Group" }).click();
  151 |   await expect(toast(page, "Group Updated")).toBeVisible();
  152 | 
  153 |   await expect.poll(async () => (await api.groups()).find((x) => x.id === g.id)?.permissions?.map((p) => p.name).sort())
  154 |     .toEqual(["VIEW_CANDIDATE", "VIEW_CLIENT"]);
  155 |   await rowOf(page, g.name).getByRole("button").first().click();
  156 |   await expect(d.getByRole("textbox", { name: "Description" })).toHaveValue("Edited by the automated test");
  157 |   await expect(d.getByRole("checkbox", { name: "VIEW CLIENT", exact: true })).toBeChecked();
  158 | });
  159 | 
  160 | test("TC_SET_GRP_007 Delete a group", async ({ page, api, tmpGroup }) => {
  161 |   const g = await tmpGroup();
  162 |   await openGroups(page);
  163 |   await rowOf(page, g.name).getByRole("button").last().click(); // Delete (bin)
  164 |   const d = page.getByRole("dialog").filter({ hasText: "Delete Group" });
  165 |   await expect(d.getByText(/This action cannot be undone|remove these permissions from all roles/)).toBeVisible();
> 166 |   await expect.soft(d, "the message names the group (OBS-121)").toContainText(g.name);
      |                                                                 ^ Error: the message names the group (OBS-121)
  167 |   await d.getByRole("button", { name: "Delete", exact: true }).click();
  168 |   await expect(toast(page, "Deleted Successfully")).toBeVisible();
  169 |   await expect(rowOf(page, g.name)).toHaveCount(0);
  170 |   expect((await api.groups()).some((x) => x.id === g.id)).toBe(false);
  171 | });
  172 | 
  173 | test("TC_SET_GRP_008 Search groups", async ({ page, tmpGroup }) => {
  174 |   const g = await tmpGroup();
  175 |   await openGroups(page);
  176 |   const search = main(page).getByPlaceholder("Search groups...");
  177 |   await search.fill(g.name.slice(8)); // "Group 123456"
  178 |   await expect(rows(page)).toHaveCount(1);
  179 |   await expect(rows(page).first()).toContainText(g.name);
  180 |   await search.fill("zzzz");
  181 |   await expect(rows(page)).toHaveCount(0);
  182 | });
  183 | 
```