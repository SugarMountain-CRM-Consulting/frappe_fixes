# frappe_fixes

A Frappe app that patches upstream Frappe bugs while waiting for official fixes.

Each fix is isolated, documented with a root-cause analysis, and removed as
soon as the upstream version ships the fix.

---

## Fix 1: Chrome PDF header race condition (`asyncio.InvalidStateError`) (REMOVED)

**Removed 2026-12-05** — fixed natively upstream as of frappe **16.50.0**
(commit `2075aec0f9`, "fix(pdf): fail clearly when chrome never delivers the
pdf stream"). `Page.get_pdf_stream_id()` in
`frappe/utils/pdf_generator/page.py` now does the same second
`wait_for_event(response_future, timeout=30)` this patch added, and also
raises a clear `RuntimeError` on timeout instead of `InvalidStateError`.
16.49.0 still had the bug.

Keeping the patch had become harmful:
- It replaced core's improved `get_pdf_stream_id` with the older version,
  which doesn't have the timeout check.
- Its `download_pdf` override didn't accept the `style` and `settings`
  parameters that core's `download_pdf` gained in frappe 16.53.0, so those
  print settings were lost or the call failed.

**Upstream issue:** https://github.com/frappe/frappe/issues/38869 (closed
2026-11-23, fixed on `develop` and `version-16-hotfix`)

### Symptom

Generating a PDF via Chrome (`pdf_generator=chrome`) raises a 500 error for
some doctypes but works fine for others (e.g. Sales Invoice with QR code):

```
asyncio.exceptions.InvalidStateError: Result is not set
  File "frappe/utils/pdf_generator/page.py", line 320, in get_pdf_stream_id
    future = task.result()
```

### Root cause

Frappe's Chrome PDF generator renders the **letter head** and the **document
body** as separate Chrome tabs and merges them into one PDF. To maximise
throughput it kicks off the header PDF generation asynchronously while the body
page is still loading:

```
[browser.py]
try_async_header_footer_pdf()          # 1. sends Page.printToPDF to Chrome (non-blocking)
body_page.wait_for_set_content()       # 2. wait for body page load event
body_pdf = body_page.generate_pdf()    # 3. generate body PDF (blocking)
header_pdf = get_pdf_from_stream(      # 4. now read the async header result
    get_pdf_stream_id()
)
```

The async send (`step 1`) goes through two layers of futures:

```python
# cdp_connection.py — send() with return_future=True
self.wait_for_pdf = asyncio.ensure_future(
    _send(..., wait_future_fulfill=False)   # outer Task
)

# _send() — returns immediately after sending the WebSocket message
async def _send(..., wait_future_fulfill=False):
    inner_future = asyncio.Future()          # fulfilled when Chrome responds
    pending_messages[message_id] = inner_future
    await connection.send(message)
    return inner_future                      # does NOT await inner_future
```

`get_pdf_stream_id()` in the buggy version:

```python
def get_pdf_stream_id(self):
    self.session.wait_for_event(self.wait_for_pdf)  # waits for outer Task ✓
    task = self.wait_for_pdf.result()               # gets inner_future
    future = task.result()                          # BUG: inner_future not fulfilled yet
    return future["result"]["stream"]
```

`wait_for_event` only waits for the **outer Task** (i.e. the moment the
WebSocket message was sent), **not** for Chrome to respond with the rendered
PDF.

**Why it works for Sales Invoice:** the QR Rechnung print format embeds an
external image (`https://qrgen.sugarmountain.ch/...`). Chrome must fetch that
image before the body page fires its `load` event, adding ~300–500 ms. That
window is enough for Chrome to finish generating the header PDF.

**Why it fails for other doctypes:** print formats without external resources
(only local `/files/` images, which are served inline by Frappe's CDP
interceptor) cause the body `load` event to fire in milliseconds — before
Chrome has returned the header PDF — triggering `InvalidStateError`.

### The fix

`get_pdf_stream_id()` needs a second `wait_for_event` call for the **inner
future** (Chrome's actual `Page.printToPDF` response):

```python
# frappe/utils/pdf_generator/page.py  (upstream fix: 1 line added)
def get_pdf_stream_id(self):
    self.session.wait_for_event(self.wait_for_pdf)   # wait for outer Task
    task = self.wait_for_pdf.result()
    self.session.wait_for_event(task, timeout=30)    # ← wait for Chrome response
    future = task.result()
    return future["result"]["stream"]
```

### How this app applies the fix without touching core files

Frappe's `override_whitelisted_methods` hook lets an app replace any
whitelisted API endpoint without touching core files. This app replaces
`frappe.utils.print_format.download_pdf` with a wrapper that monkey-patches
`Page.get_pdf_stream_id` once (guarded by a flag so it runs only on the first
call per worker process) and then delegates to the original function.

```
hooks.py
  override_whitelisted_methods = {
      "frappe.utils.print_format.download_pdf":
          "frappe_fixes.utils.pdf.download_pdf"
  }

utils/pdf.py
  download_pdf()              ← @frappe.whitelist(allow_guest=True), mirrors original signature
    _apply_chrome_pdf_patch() ← patches Page.get_pdf_stream_id once per worker
    _original(...)            ← calls frappe's download_pdf directly
```

The monkey-patch is applied lazily inside the request context (not at module
import time) so Frappe is fully initialised when it runs.

### Removing this fix once upstream ships it

Remove the `override_whitelisted_methods` entry for `download_pdf` from
`hooks.py` and delete `frappe_fixes/utils/pdf.py`.

---

## Fix 2: Workspace  preset filters — operator and value concatenated (REMOVED)

**Removed 2026-10-13** — fixed natively upstream as of frappe 16.51.1.
`generate_route()` in `frappe/public/js/frappe/utils/utils.js` now does the
same `Array.isArray(value) ? JSON.stringify(value) : value` conversion this
patch used to add, and the new sidebar (`sidebar_item.js`'s
`filters_as_options()`) already converts filter arrays to strings before
`generate_route` ever sees them, so the patch had become a no-op even where
core's own fix hadn't landed yet. Verified it wasn't masking anything by
checking there's no double-stringify: once this patch's wrapper runs,
`Array.isArray()` on the now-string value is false, so core's own check
skips re-encoding it either way — same final route whether the patch runs
or not.

**Upstream issue:** https://github.com/frappe/frappe/issues/38838

### Symptom

When a workspace sidebar item has preset filters configured (e.g. *name Like
%Admin%*), clicking the link applies the filter incorrectly. The list view
shows the filter as `name = "like,%Admin%"` instead of `name like "%Admin%"`.
When multiple filters are set, only the first takes effect.

### Root cause

`generate_route()` in `frappe/public/js/frappe/utils/utils.js` serializes
`route_options` to URL query params via `encodeURIComponent(value)`. When
`value` is an array `["like", "%Admin%"]`, JavaScript's implicit `.toString()`
joins elements with a comma before encoding, producing `like%2C%25Admin%25` in
the URL. `parse_filters_from_route_options` in `list_view.js` then reads this
as a plain string and applies it as an `=` filter.

### The fix

Pre-convert array values to JSON strings before they reach `encodeURIComponent`.
`parse_filters_from_route_options` already handles JSON array strings — it
checks `value.startsWith("[")` and parses them correctly — so no further
changes are needed.

### How this app applies the fix without touching core files

A small JS file included via `app_include_js` wraps `frappe.utils.generate_route`
using the IIFE pattern. The wrapper converts array values in `route_options` to
JSON strings and delegates everything else to the original function unchanged.

```
hooks.py
  app_include_js = "/assets/frappe_fixes/js/sidebar_filter_fix.js"

public/js/sidebar_filter_fix.js
  frappe.utils.generate_route = (function(_original) {
      return function(item) {
          // pre-process route_options array values → JSON strings
          return _original.call(this, item);
      };
  })(frappe.utils.generate_route);
```

### Removing this fix once upstream ships it

Remove the `app_include_js` entry from `hooks.py` and delete
`frappe_fixes/public/js/sidebar_filter_fix.js`.

---

## Fix 3: Notification bell dot indicator never appears (v16 sidebar redesign) (REMOVED)

**Removed 2026-10-13** — the notification UI was redesigned again upstream by
frappe 16.51.1, apparently fixing the underlying bug in the process. This
patch assumed `this.dropdown` is always present on a `Notifications`
instance, which no longer holds; calling `this.dropdown.find(...)` on the
new structure threw a `TypeError` inside `Sidebar.setup() ->
add_standard_items() -> setup_notifications()`, aborting sidebar rendering
for every module sitewide, not just the notification bell. Verified the
bell works correctly without this patch on 16.51.1 before removing it.

**Upstream issue:** *(pending — fix branch at https://github.com/Ben-J-Amin/frappe/tree/fix/notification-bell-indicator)*

### Symptom

The blue dot on the notification bell (workspace sidebar and `/desk` Desktop page) never appears when there are unseen notifications. Opening the bell panel also does not clear the dot. The two bells are not in sync: clearing via the sidebar does not clear the Desktop bell and vice versa.

### Root cause

Four assumptions in `NotificationsView` (`frappe/public/js/frappe/ui/notifications/notifications.js`) and `desktop.html` target v15 DOM structures removed during the v16 sidebar redesign:

1. **`make()` line 221** — `this.parent.find(".notifications-icon")`: `.notifications-icon` no longer exists in v16. `notifications_icon` is always an empty jQuery object, so all subsequent calls on it are no-ops.

2. **`toggle_notification_icon` lines 386–388** — toggles `.notifications-seen` / `.notifications-unseen` child spans that no longer exist in the v16 DOM.

3. **`setup_notification_listeners` lines 410–418** — the `show.bs.dropdown` clearing check `notifications_icon.find(".notifications-unseen").is(":visible")` is always `false` (empty object + missing spans). The workspace sidebar never fires `show.bs.dropdown` at all (it uses `.toggleClass("hidden")`), so the panel-open clearing path is entirely dead for the sidebar.

4. **`desktop.html` line 28** — the bell `<button>` is missing the `.desktop-notification-icon` class. `notification.scss` targets `.desktop-notification-icon.indicator::before` for dot positioning; without the class the dot renders inline before the SVG instead of at the top-right corner of the button.

Two additional issues cause the bells to fall out of sync:

5. **`toggle_seen` is async-only** — `frappe.boot.notification_settings.seen` is only updated by the `indicator_hide` socket event. If the user navigates to `/desk` before that event arrives, the desktop bell re-shows the dot.

6. **No same-page sync** — with socket.io unavailable (common in local dev), the `indicator_hide` realtime event never arrives, so clearing one bell never clears the other.

### The fix

- Resolve the correct icon element: `.desktop-notification-icon` on `/desk`, or `.sidebar-notification .sidebar-item-icon` via `.closest(".body-sidebar")` on workspace pages. Dynamically add `.desktop-notification-icon` if absent (for sites still on v16.18.2).
- Override `toggle_notification_icon` to use `toggleClass("indicator blue", !seen)` — consistent with Frappe's existing indicator CSS.
- Add a sidebar click handler (Fix 3a) and a corrected `show.bs.dropdown` handler (Fix 3b) that checks `hasClass("indicator")` instead of the missing `.notifications-unseen` visibility.
- Patch `toggle_seen` to update `frappe.boot.notification_settings.seen` synchronously before the async server call.
- Fire and subscribe to a `$(document)` event `notification_indicator_hide` so that opening either bell immediately clears the other on the same page, without requiring socket.io.

### How this app applies the fix without touching core files

A JS file included via `app_include_js` subclasses `frappe.ui.Notifications` and calls `_fix_notification_bell()` right after `make()`, patching the `NotificationsView` instance in place.

```
hooks.py
  app_include_js = "/assets/frappe_fixes/js/notification_bell_fix.js"

public/js/notification_bell_fix.js
  frappe.ui.Notifications = class extends frappe.ui.Notifications {
      make() {
          super.make();
          this._fix_notification_bell();  // patches view instance after construction
      }
  }
```

### Removing this fix once upstream ships it

Remove the `app_include_js` entry for `notification_bell_fix.js` from `hooks.py` and delete `frappe_fixes/public/js/notification_bell_fix.js`.

---

## Installation

```bash
bench get-app https://github.com/SugarMountain-CRM-Consulting/frappe_fixes
bench --site <your-site> install-app frappe_fixes
bench --site <your-site> migrate
```

## Compatibility

| Fix | Frappe versions affected |
|---|---|
| Fix 1: Chrome PDF race condition | v16 up to 16.49.x (fixed natively in 16.50.0) — removed |
| Fix 2: Sidebar preset filter encoding | v16 (exact version it was fixed natively is unconfirmed; already fixed on 16.51.1) — removed |
| Fix 3: Notification bell dot indicator | v16 since the sidebar redesign (exact version it was fixed natively is unconfirmed; already fixed on 16.51.1) — removed |
