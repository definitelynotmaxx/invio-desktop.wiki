# Plugins & Add-ons

Invio Desktop ships with a **build-time plugin system** that lets you extend the desktop
client without forking it. A plugin is a small folder inside the repository-root `plugins/`
directory that is discovered automatically, type-checked with the rest of the app, and loaded
at runtime into a sandboxed, error-isolated surface.

This article is the complete reference. It covers the architecture, the security model, the
manifest and API contracts, every extension point, storage, error handling, and a hands-on
walkthrough of the bundled `plugins/company-example/` add-on.

> **Scope:** plugins run **inside the renderer** (the same JavaScript context as the UI). They
> are trusted code, not a security boundary against malicious plugins. They are, however,
> isolated from each other and from the app shell so a crash or a bug in one plugin cannot take
> down the app. See [Security model](#security-model) for details.

---

## Table of contents

1. [Purpose](#purpose)
2. [Architecture](#architecture)
3. [Build-time discovery & enable/disable](#build-time-discovery--enabledisable)
4. [Security model & limitations](#security-model--limitations)
5. [Quick-start tutorial](#quick-start-tutorial)
6. [The `company-example` walkthrough](#the-company-example-walkthrough)
7. [Plugin folder anatomy](#plugin-folder-anatomy)
8. [Manifest reference (`plugin.json`)](#manifest-reference-pluginjson)
9. [`definePlugin` reference](#defineplugin-reference)
10. [`ctx` reference](#ctx-reference)
11. [UI slots](#ui-slots)
12. [Lifecycle hooks](#lifecycle-hooks)
13. [Routes & sidebar entries](#routes--sidebar-entries)
14. [Plugin storage](#plugin-storage)
15. [Plugin config](#plugin-config)
16. [Permissions](#permissions)
17. [Error handling & async rules](#error-handling--async-rules)
18. [Multi-server behaviour](#multi-server-behaviour)
19. [Debugging & troubleshooting](#debugging--troubleshooting)
20. [Enable / disable / removal](#enable--disable--removal)
21. [Versioning & upgrades](#versioning--upgrades)
22. [FAQ](#faq)
23. [Out of scope](#out-of-scope)

---

## Purpose

The plugin system exists so that instance-specific or third-party functionality can be added to
Invio Desktop **without modifying the core application**:

- Add a settings section for your own integration (webhook URL, API key, feature flag).
- Add a dashboard widget that summarises data from the server.
- Add sections and actions to the invoice detail view (internal notes, approval workflows).
- Add toolbar buttons and row actions to the invoice list (bulk export, copy helpers).
- Add a whole custom page with its own route and sidebar entry.
- React to domain events (`onInvoicePaid`, `onCustomerCreated`, …) to trigger your own logic.

Everything is written in the same React + TypeScript stack as the app, so you get the shared UI
kit, the shared API client, and full type-checking.

---

## Architecture

Plugins are **statically discovered** by Vite via `import.meta.glob` at build time. There is no
network loading, no `eval`, and no runtime code download. The registry validates each plugin's
manifest and definition, and the runtime activates the valid, enabled plugins into the app.

```text
plugins/<plugin-id>/
  plugin.json   ─┐
  index.tsx     ─┤   import.meta.glob (eager, build time)
                 │
                 ▼
        ┌────────────────────┐
        │  registry.ts        │  discoverPlugins()
        │  validateManifest   │  → PluginRecord[]
        │  validateDefinition │
        └─────────┬──────────┘
                  │  (valid + enabled + permissions OK)
                  ▼
        ┌────────────────────┐
        │  runtime.tsx        │  reconcile(user)
        │  createContext      │  → ActivePlugin { manifest, definition, ctx }
        └─────────┬──────────┘
                  │
      ┌───────────┼─────────────┬───────────────┬──────────────┐
      ▼           ▼             ▼               ▼              ▼
   routes      slots         hooks          storage        config
  (pages +   (dashboard,   (onInvoice*,   (main IPC,     (localStorage,
   sidebar)   invoice*,     onCustomer*)   namespaced)    namespaced)
              customer*,
              settings)
```

The runtime is exposed to the rest of the app through small hooks:

| Hook / function | Purpose |
| --- | --- |
| `PluginRuntimeProvider` | Mounted once inside the router. Reconciles active plugins and owns the navigation bridge. |
| `PluginSlot` | Renders every active plugin's components for a named slot, each inside its own error boundary. |
| `useHasPluginSlot(name)` | `true` when at least one active plugin contributes to a slot (use it to avoid rendering empty wrappers). |
| `usePluginRoutes()` | Routes of active plugins (already wired in `App.tsx`). |
| `usePluginSidebarEntries()` | Sidebar entries of active plugins (already wired in `layout.tsx`). |
| `usePluginStatuses()` | Full status list for the **Settings → Plugins** tab (manifest, enabled, blocked, runtime error). |
| `emitPluginEvent(event, payload)` | Fire-and-forget domain event dispatch to all active plugins. |
| `usePluginVersion()` | Re-renders the caller whenever the plugin runtime changes. |
| `getActivePlugins()` | Diagnostic access to active contexts. |

---

## Build-time discovery & enable/disable

Discovery happens once, at module load, via two `import.meta.glob` calls in
`src/renderer/src/plugins/registry.ts`:

```ts
const manifestModules = import.meta.glob('../../../../plugins/*/plugin.json', { eager: true })
const entryModules = import.meta.glob('../../../../plugins/*/index.tsx', { eager: true })
```

Implications:

- A plugin only exists **after a rebuild or a dev-server restart** — you cannot drop a folder
  into a running app and have it appear.
- The plugin id is validated to match its folder name exactly.
- A folder with only a manifest, only an entry, or invalid content still shows up in
  **Settings → Plugins** with a readable error, but is never loaded.

Enable/disable is a **local, per-device** preference stored under the `localStorage` key
`invio_plugins_disabled` (a JSON array of plugin ids):

- `isPluginDisabledByUser(id)` → is it disabled by the user.
- `setPluginDisabledByUser(id, disabled)` → toggle it and notify the runtime.

A plugin is **effectively enabled** only when all of these hold:

1. `plugin.json` and `index.tsx` both exist and validate,
2. it is not disabled by the user,
3. the current user has every permission the manifest declares.

---

## Security model & limitations

The renderer keeps the Electron hardening intact: `contextIsolation: true`,
`nodeIntegration: false`, and privileged operations only through the allow-listed preload/IPC
bridge. Plugins inherit this environment:

- **No Node.js access.** `require`, `process`, and `fs` are not available.
- **No remote code.** Everything is bundled at build time; nothing is fetched and executed.
- **External links** must go through `ctx.navigation.openExternal(url)`, which validates the URL
  and calls the main-process `shell.openExternal`.
- **Plugin storage** goes through dedicated IPC (`plugin-storage:*`) with strict validation and
  size limits (see [Plugin storage](#plugin-storage)).
- **Crash isolation.** Each plugin UI is wrapped in `PluginErrorBoundary`; a thrown error renders
  an inline error card and is logged, leaving the rest of the app running.

**Limitations to be aware of:**

- Plugins are **trusted code**. They share the renderer context, can import any app module, and
  can read/write `localStorage`. Do not install plugins you do not trust.
- There is **no permission enforcement inside the renderer** beyond the manifest gate at
  activation time. The server remains the final authority for every API call: a plugin can only
  do what the signed-in user's token allows.
- Plugins run only in the desktop client. They do not affect the web UI or the server.

---

## Quick-start tutorial

This is the 60-second version; the next section walks through a complete example.

1. **Copy the reference plugin** and rename the folder to your id (kebab-case):

   ```text
   plugins/company-example/  →  plugins/my-plugin/
   ```

2. **Edit `plugins/my-plugin/plugin.json`** so `id` matches the folder name:

   ```json
   {
     "id": "my-plugin",
     "name": "My Plugin",
     "version": "1.0.0",
     "apiVersion": 1,
     "description": "What it does.",
     "author": "You",
     "permissions": ["invoices:read"]
   }
   ```

3. **Edit `plugins/my-plugin/index.tsx`** and change the exported definition. At minimum:

   ```tsx
   import { definePlugin } from '@/plugins/define'

   export default definePlugin({
     activate(ctx) {
       ctx.log.info('hello from my-plugin')
     }
   })
   ```

4. **Run the app** and restart the dev server so the new folder is picked up:

   ```bash
   npm run dev
   ```

5. Open **Settings → Plugins**, confirm your plugin is listed and enabled, and iterate.

That is the whole loop: **copy → rename → edit → `npm run dev` → enable**.

---

## The `company-example` walkthrough

`plugins/company-example/` is a fully-typed reference that touches every extension point. It is
read-mostly: it never mutates server data, keeps its own state locally, and degrades gracefully
when the server is unreachable.

Its manifest declares:

```json
{
  "id": "company-example",
  "name": "Company Example",
  "version": "1.0.0",
  "apiVersion": 1,
  "permissions": ["invoices:read", "invoices:update", "customers:read", "settings:read"]
}
```

What each part demonstrates:

| File section | Extension point | Behaviour |
| --- | --- | --- |
| `SettingsSection` | `slots.settingsSections` | A company-code field persisted with `ctx.config` (never sent to the server). |
| `DashboardWidget` | `slots.dashboardWidgets` | Counts open invoices and sums outstanding volume via `ctx.api.get('/invoices')`. |
| `InvoiceDetailSection` | `slots.invoiceDetailSections` | Per-invoice internal note + "reviewed" flag persisted with `ctx.storage`. |
| `InvoiceDetailAction` | `slots.invoiceDetailActions` | "Mark reviewed" button that writes storage and calls `refresh()`. |
| `InvoiceListToolbar` | `slots.invoiceListToolbar` | "Export CSV" for the currently filtered invoice list via `saveBufferWithDialog`. |
| `InvoiceListAction` | `slots.invoiceListActions` | Per-row "Copy no." using the clipboard helper. |
| `WeeklyOverviewPage` | `routes` + `sidebarLabel` | Custom page at `/plugins/company-example/weekly` with a weekly table and CSV export. |
| `hooks` | lifecycle + events | Logs `onAppReady`, `onInvoiceCreated`, `onInvoiceUpdated`, `onInvoicePaid`, `onInvoiceVoided`, `onInvoiceEmailed`, `onCustomerCreated`. |

Key excerpts:

```tsx
// Settings section — persists a company code locally.
function SettingsSection({ ctx }: SettingsSectionProps): React.JSX.Element {
  const { Card, CardHeader, CardTitle, CardContent, Input, Label, Button, Badge } = ctx.ui
  const [code, setCode] = useState(() => readConfig(ctx).companyCode)
  const save = (): void => {
    ctx.config.set({ companyCode: code.trim() })
    ctx.notify.success('Company code saved.')
  }
  return (
    <Card>
      <CardHeader><CardTitle className="text-base">Company Example</CardTitle></CardHeader>
      <CardContent className="space-y-3">
        <Label htmlFor="plugin-company-code">Company code</Label>
        <Input
          id="plugin-company-code"
          value={code}
          onChange={(e: React.ChangeEvent<HTMLInputElement>) => setCode(e.target.value)}
        />
        <Button size="sm" onClick={save}>Save settings</Button>
      </CardContent>
    </Card>
  )
}
```

```tsx
// Invoice detail section — per-invoice custom fields in plugin storage.
function InvoiceDetailSection({ ctx, invoice }: InvoiceDetailSectionProps): React.JSX.Element {
  const [fields, setFields] = useState<InvoiceCustomFields>(DEFAULT_FIELDS)
  useEffect(() => {
    let cancelled = false
    loadFields(ctx, invoice.id).then((value) => {
      if (!cancelled) setFields(value)
    })
    return () => { cancelled = true }
  }, [ctx, invoice.id])
  const save = async (): Promise<void> => {
    await ctx.storage.set(`invoice:${invoice.id}`, fields)
    ctx.notify.success('Custom fields saved.')
  }
  // ...render Textarea + Checkbox bound to `fields`...
}
```

```tsx
// Definition — routes, slots and hooks.
export default definePlugin({
  activate(ctx) {
    ctx.log.info('activated', `v${ctx.manifest.version}`)
  },
  routes: [
    {
      path: '/plugins/company-example/weekly',
      component: WeeklyOverviewPage,
      sidebarLabel: 'Weekly overview',
      sidebarIcon: 'calendar'
    }
  ],
  slots: {
    settingsSections: [SettingsSection],
    dashboardWidgets: [DashboardWidget],
    invoiceDetailSections: [InvoiceDetailSection],
    invoiceDetailActions: [InvoiceDetailAction],
    invoiceListToolbar: [InvoiceListToolbar],
    invoiceListActions: [InvoiceListAction]
  },
  hooks: {
    onAppReady(ctx) { ctx.log.info('app ready') },
    onInvoicePaid({ invoice }, ctx) {
      ctx.log.info(`invoice paid: ${invoice.invoiceNumber || invoice.id}`)
    }
  }
})
```

To try it: run `npm run dev`, open **Settings → Plugins** to confirm it is active, then visit
the **Weekly overview** sidebar entry, open any invoice to see the custom-fields section, and
check the dashboard for the widget.

---

## Plugin folder anatomy

```text
plugins/
  company-example/
    plugin.json     # required — manifest (id must equal the folder name)
    index.tsx       # required — entry, must `export default definePlugin({ ... })`
    (any extra .ts/.tsx/.css/.json files you import from index.tsx)
```

- The folder name is the canonical plugin id and must match `manifest.id`.
- Only `plugin.json` and `index.tsx` are discovered by name; anything else is imported
  normally from your entry file.
- Keep secrets out of the folder — it is bundled into the app.

---

## Manifest reference (`plugin.json`)

| Field | Required | Type | Rules |
| --- | --- | --- | --- |
| `id` | ✅ | string | kebab-case (`^[a-z0-9]+(?:-[a-z0-9]+)*$`) and **must equal the folder name**. |
| `name` | ✅ | string | Human-readable name shown in Settings → Plugins. |
| `version` | ✅ | string | SemVer `MAJOR.MINOR.PATCH` (`^\d+\.\d+\.\d+$`). |
| `apiVersion` | ➖ | integer | Plugin API version. Defaults to `1`. Must equal the app's supported version (`1`). |
| `description` | ➖ | string | Short description. |
| `author` | ➖ | string | Author name. |
| `minAppVersion` | ➖ | string | Informational; the app version the plugin expects. |
| `permissions` | ➖ | string[] | Each entry is `resource:action`; see [Permissions](#permissions). |

Validation errors are surfaced verbatim in **Settings → Plugins**, for example:

- `plugin.json muss ein JSON-Objekt sein.`
- `Feld "id" fehlt in plugin.json.`
- `Ungültige Plugin-ID "My_Plugin" (kebab-case erwartet).`
- `Plugin-ID "foo" stimmt nicht mit dem Ordnernamen "bar" überein.`
- `Feld "version" fehlt oder ist ungültig (SemVer wie 1.0.0 erwartet).`
- `Plugin benötigt Plugin-API v2, die App unterstützt v1.`
- `Ungültige Berechtigung "invoices:fly" (Format resource:action erwartet).`

---

## `definePlugin` reference

`definePlugin` is an identity helper that provides full type checking. Its argument is a
`PluginDefinition`:

```ts
import type { PluginDefinition } from '@/plugins/types'
import { definePlugin } from '@/plugins/define'

export default definePlugin({
  activate?: (ctx: PluginContext) => void | Promise<void>
  deactivate?: () => void | Promise<void>
  routes?: PluginRoute[]
  slots?: PluginSlots
  hooks?: PluginHooks
} satisfies PluginDefinition)
```

| Member | When it runs | Notes |
| --- | --- | --- |
| `activate(ctx)` | Once, when the plugin becomes active. | Async-safe; errors are reported and do not block other plugins. |
| `deactivate()` | When the plugin is disabled or permissions are lost. | Synchronous or async; errors are logged. |
| `routes` | Wired into the router while active. | Each path **must** start with `/plugins/`. |
| `slots` | Rendered while active. | See [UI slots](#ui-slots). |
| `hooks` | Lifecycle + domain events. | See [Lifecycle hooks](#lifecycle-hooks). |

---

## `ctx` reference

Every entry point receives a `PluginContext`:

```ts
interface PluginContext {
  readonly pluginId: string
  readonly manifest: PluginManifest
  readonly serverUrl: string
  readonly api: AxiosInstance
  readonly storage: PluginStorage
  readonly config: PluginConfig
  readonly notify: PluginNotify
  readonly log: PluginLog
  readonly navigation: PluginNavigation
  readonly ui: PluginUi
}
```

### `ctx.api` — server API client

The shared axios instance, already configured with the base URL and the bearer token. Use it for
every server call; the server enforces the signed-in user's permissions.

```tsx
const res = await ctx.api.get<Invoice[]>('/invoices')
const invoice = await ctx.api.get<InvoiceWithDetails>(`/invoices/${id}`)
await ctx.api.post('/invoices', payload)
```

### `ctx.storage` — persistent, namespaced key/value store

```ts
interface PluginStorage {
  get<T = unknown>(key: string): Promise<T | null>
  set<T = unknown>(key: string, value: T): Promise<void>
  delete(key: string): Promise<void>
  list(): Promise<string[]>
}
```

Backed by main-process IPC and stored on disk per plugin + server. See
[Plugin storage](#plugin-storage).

### `ctx.config` — local plugin configuration

```ts
interface PluginConfig {
  get<T = Record<string, unknown>>(): T
  set(patch: Record<string, unknown>): void
}
```

Backed by `localStorage` under `invio_plugin_config:<pluginId>`. `set` shallow-merges the patch
into the stored object. Use it for non-sensitive, device-local settings shown in your settings
section. Do **not** store secrets here.

### `ctx.notify` — toasts

```ts
ctx.notify.success('Saved.')
ctx.notify.error('Something failed.')
ctx.notify.info('FYI')
const id = ctx.notify.loading('Working…')
ctx.notify.dismiss(id)
```

### `ctx.log` — namespaced logging

```ts
ctx.log.info('...')   // console.info('[plugin:<id>]', ...)
ctx.log.warn('...')
ctx.log.error('...')
```

### `ctx.navigation` — routing & external links

```ts
ctx.navigation.navigate('/invoices/123')            // in-app route (must start with '/')
await ctx.navigation.openExternal('https://…')       // validated http(s) only
```

### `ctx.ui` — shared UI kit

The same Radix + Tailwind components used across the app:

`Button`, `Card`, `CardHeader`, `CardTitle`, `CardDescription`, `CardContent`, `Input`, `Label`,
`Textarea`, `Badge`, `Separator`, `Checkbox`, `Select`, `SelectTrigger`, `SelectContent`,
`SelectItem`, `SelectValue`, `Tabs`, `TabsList`, `TabsTrigger`, `TabsContent`, `Table`,
`TableHeader`, `TableBody`, `TableRow`, `TableHead`, `TableCell`, `ScrollArea`, and `cn`.

These are typed as `ComponentType<Record<string, unknown>>`, so pass props as you normally would.

---

## UI slots

A slot is a named array of components. Each component receives the slot's props plus `ctx`, and
is wrapped in its own `PluginErrorBoundary`.

```ts
interface PluginSlots {
  dashboardWidgets?: Array<PluginComponent<DashboardWidgetProps>>
  invoiceDetailSections?: Array<PluginComponent<InvoiceDetailSectionProps>>
  invoiceDetailActions?: Array<PluginComponent<InvoiceDetailActionProps>>
  invoiceListToolbar?: Array<PluginComponent<InvoiceListToolbarProps>>
  invoiceListActions?: Array<PluginComponent<InvoiceListActionProps>>
  invoiceFormSections?: Array<PluginComponent<InvoiceFormSectionProps>>
  customerDetailSections?: Array<PluginComponent<CustomerDetailSectionProps>>
  settingsSections?: Array<PluginComponent<SettingsSectionProps>>
}
```

| Slot | Rendered in | Props (besides `ctx`) |
| --- | --- | --- |
| `dashboardWidgets` | Dashboard page (bottom) | — |
| `invoiceDetailSections` | Invoice detail page (bottom) | `invoice: InvoiceWithDetails` |
| `invoiceDetailActions` | Invoice detail action bar | `invoice: InvoiceWithDetails`, `refresh: () => void` |
| `invoiceListToolbar` | Invoice list toolbar | `invoices: Invoice[]`, `refresh: () => void` |
| `invoiceListActions` | Invoice list row actions | `invoice: Invoice`, `refresh: () => void` |
| `invoiceFormSections` | Invoice/quote form (plugin section) | `documentType: DocumentType`, `invoice: InvoiceWithDetails \| null` |
| `customerDetailSections` | Customer detail page (bottom) | `customer: Customer`, `invoices: Invoice[]`, `refresh: () => void` |
| `settingsSections` | Settings → Plugins tab (bottom) | — |

Component signatures:

```tsx
function DashboardWidget({ ctx }: DashboardWidgetProps): React.JSX.Element { … }
function InvoiceDetailSection({ ctx, invoice }: InvoiceDetailSectionProps): React.JSX.Element { … }
function InvoiceListAction({ ctx, invoice, refresh }: InvoiceListActionProps): React.JSX.Element { … }
```

Register them under `slots` in your definition. To avoid empty wrappers in the host pages, the
app checks `useHasPluginSlot(name)` before rendering a slot container — you don't need to do
anything for that.

---

## Lifecycle hooks

```ts
interface PluginHooks {
  onAppReady?: (ctx: PluginContext) => void | Promise<void>
  onInvoiceCreated?: (payload: PluginInvoiceEvent, ctx: PluginContext) => void | Promise<void>
  onInvoiceUpdated?: (payload: PluginInvoiceEvent, ctx: PluginContext) => void | Promise<void>
  onInvoicePublished?: (payload: PluginInvoiceEvent, ctx: PluginContext) => void | Promise<void>
  onInvoicePaid?: (payload: PluginInvoiceEvent, ctx: PluginContext) => void | Promise<void>
  onInvoiceVoided?: (payload: PluginInvoiceEvent, ctx: PluginContext) => void | Promise<void>
  onInvoiceEmailed?: (payload: PluginInvoiceEvent, ctx: PluginContext) => void | Promise<void>
  onCustomerCreated?: (payload: PluginCustomerEvent, ctx: PluginContext) => void | Promise<void>
}
```

| Hook | Fired when |
| --- | --- |
| `onAppReady` | The plugin has been activated (after `activate` resolves). |
| `onInvoiceCreated` | A new invoice/quote/credit note was created. |
| `onInvoiceUpdated` | A document was updated (including status changes). |
| `onInvoicePublished` | A document was published (share link created). |
| `onInvoicePaid` | A document was marked paid. |
| `onInvoiceVoided` | A document was voided. |
| `onInvoiceEmailed` | A document was emailed. |
| `onCustomerCreated` | A customer was created. |

Hooks are **observe-only** and **non-blocking**: the app dispatches them fire-and-forget, so they
cannot block or break the underlying action. A thrown error is reported to the console and a
toast, never propagated to the caller. `onAppReady` is the exception: it runs once per activation.

Payloads:

```ts
interface PluginInvoiceEvent { invoice: InvoiceWithDetails }
interface PluginCustomerEvent { customer: Customer }
```

---

## Routes & sidebar entries

```ts
interface PluginRoute {
  path: string             // MUST start with '/plugins/'
  component: PluginPageComponent  // ComponentType<{ ctx: PluginContext }>
  sidebarLabel?: string    // when set, a sidebar entry is added
  sidebarIcon?: string     // icon key; defaults to the puzzle icon
}
```

- Routes are registered automatically while the plugin is active and removed when it is disabled.
- Because every path must start with `/plugins/`, a plugin can never override a core route.
- Supported `sidebarIcon` keys: `calendar`, `puzzle`, `file`, `list`, `settings`, `users`,
  `products`, `templates`, `finances`, `dashboard`. Unknown keys fall back to the puzzle icon.

```tsx
function WeeklyOverviewPage({ ctx }: { ctx: PluginContext }): React.JSX.Element {
  // full-page component; `ctx` is your only prop
  return <div className="space-y-6">…</div>
}

export default definePlugin({
  routes: [
    {
      path: '/plugins/company-example/weekly',
      component: WeeklyOverviewPage,
      sidebarLabel: 'Weekly overview',
      sidebarIcon: 'calendar'
    }
  ]
})
```

---

## Plugin storage

`ctx.storage` is backed by a dedicated main-process IPC channel (`plugin-storage:*`) that writes
a JSON file per **plugin + server** pair. It is namespaced so two plugins can never read each
other's data, and two servers never share a store.

| Constraint | Value |
| --- | --- |
| Plugin id | `^[a-z0-9-]{1,64}$` |
| Key length | 1–200 characters |
| Single value size | ≤ 256 KB (JSON) |
| Total store size | ≤ 2 MB (JSON) |
| File location | `<userData>/plugin-storage/<pluginId>-<sha256(pluginId\0normalizedBaseUrl).slice(0,40)>.json` |

Notes:

- The base URL is normalised (trimmed, trailing slashes removed, lower-cased) before hashing, and
  the server URL never appears in the file name.
- Values must be JSON-serialisable. Exceeding a limit throws a descriptive error.
- When no server is configured, `get`/`list` return empty and `set` throws.

Example:

```tsx
await ctx.storage.set('invoice:123', { reviewed: true, note: 'Checked' })
const value = await ctx.storage.get<{ reviewed: boolean; note: string }>('invoice:123')
const keys = await ctx.storage.list()
await ctx.storage.delete('invoice:123')
```

---

## Plugin config

`ctx.config` stores device-local, non-sensitive settings under `localStorage` key
`invio_plugin_config:<pluginId>`:

```tsx
interface CompanyConfig { companyCode: string }
const config = ctx.config.get<Partial<CompanyConfig>>()
ctx.config.set({ companyCode: 'ACME' })  // shallow merge
```

`get` returns `{}` if nothing is stored or the value is corrupt. Because this lives in
`localStorage`, treat it as convenient UI state — **not** as secure storage.

---

## Permissions

A plugin declares the server permissions it needs in `plugin.json`:

```json
{ "permissions": ["invoices:read", "invoices:update", "customers:read", "settings:read"] }
```

Each entry is `resource:action` and must be one of the known pairs:

| Resource | Actions |
| --- | --- |
| `invoices` | `read`, `create`, `update`, `delete`, `publish`, `void`, `export` |
| `quotes` | `read`, `create`, `update`, `delete`, `publish`, `export` |
| `customers` | `read`, `create`, `update`, `delete` |
| `products` | `read`, `create`, `update`, `delete` |
| `templates` | `read`, `create`, `update`, `delete`, `install` |
| `settings` | `read`, `update` |
| `tax_definitions` | `read`, `create`, `update`, `delete` |
| `users` | `read`, `create`, `update`, `delete` |

Behaviour:

- At activation, the runtime compares the manifest permissions against the signed-in user's
  permissions (from `GET /users/me`). If any are missing, the plugin is **blocked** and
  **Settings → Plugins** shows `Fehlende Berechtigung: …`.
- If the user profile is not loaded yet, or the server is a legacy server without `/users/me`,
  the plugin is treated as unrestricted (the server still enforces access on every call).
- Administrators bypass the individual checks.

Declare the **minimum** you need. The manifest gate is a UX guard, not a security boundary — the
server is always the final authority.

---

## Error handling & async rules

- **Activation** runs through `Promise.resolve().then(() => activate?.(ctx))`; a rejection is
  reported (console + toast) and recorded as the plugin's runtime error, but other plugins keep
  loading.
- **UI errors** are caught by `PluginErrorBoundary`, which renders an inline error card with a
  "retry" button. The rest of the app is unaffected.
- **Hook errors** are reported the same way and never reach the caller.
- Prefer `async`/`await` for I/O and wrap risky calls in `try/catch` when you want to show your
  own message; otherwise let errors bubble to the boundary/reporter.

Recommended patterns:

```tsx
useEffect(() => {
  let cancelled = false
  ctx.api
    .get<Invoice[]>('/invoices')
    .then((res) => { if (!cancelled) setInvoices(res.data) })
    .catch((err: unknown) => { if (!cancelled) setError(String(err)) })
  return () => { cancelled = true }
}, [ctx])
```

---

## Multi-server behaviour

Invio Desktop can be pointed at different self-hosted servers. Plugin storage is keyed by both
plugin id and the normalised server URL, so:

- the same plugin keeps **separate data per server**, and
- switching servers never leaks one server's plugin data into another.

Plugin **config** (`ctx.config`) is device-local and *not* server-scoped — if you need
per-server config, store it via `ctx.storage` instead.

---

## Debugging & troubleshooting

- **The plugin does not appear.** Restart the dev server (`npm run dev`) — discovery is
  build-time. Confirm the folder is directly under `plugins/` and contains `plugin.json` and
  `index.tsx`.
- **"ID stimmt nicht mit dem Ordnernamen überein".** Rename either the folder or `manifest.id`
  so they match exactly.
- **"benötigt Plugin-API v…".** Set `"apiVersion": 1` (or omit it) in `plugin.json`.
- **Plugin shows "Fehlende Berechtigung".** The signed-in user lacks a declared permission.
  Remove it from `permissions` or sign in as a user/admin who has it.
- **Plugin crashes on load.** Open DevTools and look for `[plugin:<id>] …` console entries; the
  Settings → Plugins tab also shows the captured `runtimeError`.
- **Storage errors.** Check the size limits above and that a server is configured.
- Use `ctx.log` generously during development; it prefixes every message with `[plugin:<id>]`.

---

## Enable / disable / removal

- **Disable / enable:** **Settings → Plugins** → toggle the button. This writes the plugin id to
  the `invio_plugins_disabled` list, and the runtime immediately deactivates/reactivates it. No
  restart required.
- **Removal:** delete the plugin's folder from `plugins/` and rebuild/restart. Its stored data
  under `<userData>/plugin-storage/` is left in place; delete those files manually if you want a
  clean slate. Its config entry `invio_plugin_config:<id>` can be cleared from `localStorage`.

---

## Versioning & upgrades

- `apiVersion` is the contract between the plugin and the app. The current app supports **v1**;
  a plugin requesting a different version is rejected with a clear message.
- `version` (SemVer) is your plugin's own version, shown in the UI.
- `minAppVersion` documents the minimum app version you tested against; it is informational.
- When the app raises its supported API version, plugins pinned to the old value must update
  `apiVersion` and adapt to any changed signatures. Keep your `apiVersion` explicit to make that
  upgrade intentional.

---

## FAQ

**Can a plugin add a new API endpoint to the server?**
No. Plugins are client-side only. They can call existing endpoints via `ctx.api` subject to the
user's permissions.

**Can a plugin override a core page or route?**
No. Plugin routes must start with `/plugins/`.

**Do plugins run in the web UI?**
No, only in the desktop client, and only for the build you compiled.

**Where do I store secrets?**
Not in `ctx.config` (localStorage) and not in the plugin folder (bundled). Prefer server-side
settings via the API, and store only references locally.

**How do I show a plugin only to admins?**
Gate on `ctx` availability plus your own permission requirements in the manifest; the app blocks
plugins whose permissions the current user lacks.

**Can two plugins contribute to the same slot?**
Yes. `PluginSlot` renders every active plugin's components in order, each isolated.

---

## Out of scope

- Runtime/remote plugin installation (no download or `eval`).
- Server-side plugin execution.
- A plugin marketplace or signing/verification of plugin code.
- Cross-plugin communication or shared storage.
- Node.js, filesystem, or arbitrary shell access from plugins.

---

## See also

- Reference plugin: [`plugins/company-example/index.tsx`](../../plugins/company-example/index.tsx)
- Manifest: [`plugins/company-example/plugin.json`](../../plugins/company-example/plugin.json)
- Registry & validation: [`src/renderer/src/plugins/registry.ts`](../../src/renderer/src/plugins/registry.ts)
- Runtime, slots & events: [`src/renderer/src/plugins/runtime.tsx`](../../src/renderer/src/plugins/runtime.tsx)
- Public types: [`src/renderer/src/plugins/types.ts`](../../src/renderer/src/plugins/types.ts)
- Desktop feature overview: [Web-UI-Feature-Parity.md](Web-UI-Feature-Parity.md)
