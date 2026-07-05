# TODO — Licensing & Server-Side Calculation

Companion repo: `rd-post-republishing-admin` (the central license/calculation server). See its `TODO.md` for the server-side half of each phase below.

## Phase 0 — Baseline
- [x] Plugin runs standalone with a cosmetic License tab (no verification, no server dependency).

## Phase 1 — Real license activation + daily lockout

- [ ] Rework `src/services/License_Service.php`: the value entered on the Settings > License tab is an `activation_key` issued out-of-band (manually, via the admin repo's `create` endpoint) — not a free-form string. Store `domain_name` (derived from `home_url()`) + `activation_key` via `Preferences_Service`.
- [ ] Add an HMAC signing helper (new `src/helpers/License_Helper.php` or extend `Authorisation_Helper`) that builds outgoing request signatures: `HMAC-SHA256(domain_name + timestamp + body, activation_key)`, sent as `X-Signature` + `X-Timestamp` headers. Reused by every call to the admin server (status check, calculation).
- [ ] Add `License_Service::check_status()` — calls the admin server's license-status endpoint (signed), used only to reflect Registered/Revoked state on the Settings page. Not part of enforcement.
- [ ] Add preference keys: `license_status` (`valid`/`invalid`), `license_status_date` (`Y-m-d` of last daily check).
- [ ] Add a daily WP Cron job (wire through the existing `Cron_Service` pattern, alongside the existing WP Cron / Secret Access Token scheduling) that calls the admin status endpoint and writes `license_status` + `license_status_date` for *today*, every run, regardless of result.
- [ ] Add `License_Service::is_locked_out()`:
  ```php
  return $status === 'invalid' && $status_date < today();
  ```
  This gives the "found invalid today, plugin stops tomorrow" behavior — lockout triggers on date rollover, even before the next daily check runs.
- [ ] Hook `is_locked_out()` into:
  - `src/services/Cron_Service.php` / the republish job handler — bail (no-op) if locked out.
  - `src/controllers/Republish_Controller.php` and `src/controllers/Process_Controller.php` REST handlers — return 403 if locked out.
- [ ] Update `admin/js/rd-pr-settings.js` + `admin/partials/rd-pr-settings-display.php` License tab to show Registered / Not Registered / Revoked based on `check_status()`, not just "a key is present."

## Phase 2 — Move calculation server-side, gate on license

- [ ] Delete `src/controllers/Calculation_Controller.php` entirely — no local REST exposure of the algorithm.
- [ ] Delete the bodies of `src/services/Calculation_Service.php` and `src/helpers/Calculation_Helper.php`. Replace the call site (wherever `get_post_times` is currently invoked from the Settings/Configure flow) with a signed `wp_remote_post` to the admin server's new calculation endpoint, using the Phase 1 HMAC helper.
- [ ] Critical ordering rule: the "recalculate and save schedule" code path must only write the new schedule *after* a successful response from the admin server. A failed/rejected call (invalid license, unreachable server) aborts before touching stored data — the existing schedule remains exactly as it was, no partial writes, no rollback logic needed.
- [ ] Add an admin notice on calculation failure, distinguishing "license invalid/revoked" from "server unreachable" so the customer knows whether to contact support or just retry.

## Known accepted tradeoff (not a task, just documented)
Calculation now hard-depends on the admin server being reachable. A transient outage on the admin server blocks *new* schedule calculations immediately (Phase 2) and, if it persists past a day boundary, locks the whole plugin via the Phase 1 daily-check rule. No client-side caching/fallback is planned for this — revisit only if it becomes a real problem in practice.
