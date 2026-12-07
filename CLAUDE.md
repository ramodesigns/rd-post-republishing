# RD - Post Republishing

WordPress plugin that moves the publish date of older posts to now, on a schedule or when triggered through its REST API, so past content returns to the top of the feed. Keeps a history of republished posts and a log of plugin activity. User-facing description: `README.txt`.

**Status:** works standalone with a cosmetic Licence tab. Next work: `TODO.md` (real licence activation against the central server, then moving the calculation server-side). Companion repo: `rd-post-republishing-admin` (the licence and calculation server); each `TODO.md` phase has a server half there.

## Structure

Controller / Helper / Service pattern. The full blueprint is `docs/PLUGIN_ARCHITECTURE.md` in `rd-post-republishing-admin`; read it only when adding a controller, service, helper, table or endpoint.

| Layer | Files |
| --- | --- |
| Controllers (`src/controllers/`) | Authentication, Calculation, History, License, Logging, Preferences, Process, Republish |
| Services (`src/services/`) | One per controller, plus `Cron_Service` |
| Helpers (`src/helpers/`) | `Calculation_Helper`, `Authorisation_Helper` |
| Setup (`setup/`) | Creates the tables on activation |

## REST API

Namespace `postmetadata/v1/<area>` (name kept: `README.txt` documents it for external callers) with areas `authentication`, `calculation`, `history`, `license`, `logging`, `preferences`, `process`, `republish`. Every route also has a `…public` twin.

## Tables

`rd_pr_pref` (preferences), `rd_pr_log` (log), `rd_pr_republish_cron` (schedule), all with the WordPress table prefix.

## Checks

- Tests: `composer test` (PHPUnit, `tests/src/`).
- Pre-commit hook (`.githooks/pre-commit`, enable with `git config core.hooksPath .githooks`) runs PHPStan and PHPCS on staged files.
- CI (`.github/workflows/ci.yml`): PHP lint, PHPStan level 8, PHPCS (WordPress standards). It calls `composer phpstan` and `composer phpcs`, but `composer.json` only defines `test`, so those steps need scripts adding before CI can pass.

## Rules

- Keep the layer boundaries; wire new classes through each layer's `index.php`.
- Licence contract changes (fields, HMAC, status) must match `rd-post-republishing-admin`.
- Ignore `xdebug-3.5.0/` and `xdebug-3.5.0.tgz`: vendored debugger source, not plugin code.
