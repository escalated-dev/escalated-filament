# Changelog

All notable changes to `escalated-filament` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.4.8] - 2026-12-30

No code changes. Update `escalated-dev/escalated-laravel` in your app to 1.9.28, or to 1.9.27.1 on PHP 8.2:
those versions have security fixes for access, sign-in, mail and newsletters. On version 5 of the panel, also update
`livewire/livewire` to 4.4.14 or later, which fixes a remote code execution. `composer audit` shows what your app still needs.

### Security

- Refresh the lock file this package's CI and demo install use, within the existing constraints: Livewire 4.4.14 (remote code execution via paginated components), Laravel 13.50.0, Guzzle 8.9.1, eloquent-power-joins 4.4.1, league/commonmark 2.12.1, egulias/email-validator 4.0.7, masterminds/html5 2.15.1, nesbot/carbon 3.17.0, nette/php-generator 4.2.7, nette/utils 4.1.7, openspout 4.33.2 and Symfony 8.2.2 components (http-foundation, http-kernel, mime, html-sanitizer, error-handler, mailer, routing). escalated-laravel 1.9.27.1 only suggests onelogin/php-saml, so phpseclib is no longer installed here; apps that use SAML should run phpseclib 3.0.60 or later. Update the same packages in your app.
- openspout/openspout 4.33.2 fixes the known reader DoS advisories but needs PHP 8.3 or later. PHP 8.2 has no fixed release, and every filament/actions release requires openspout ^4.23. PKSA-fzw3-cjhk-3239 is ignored in this repository's own Composer config so CI can still resolve; that setting does not reach host apps. This package uses no import or export actions.

## [1.4.7] - 2026-11-07

Requires escalated-laravel ^1.9.1. escalated-laravel 1.9.17 has no host
changes (its updates are in the Docker demo host app). This release ships the
dependency sweep: the lock refresh below clears 13 advisories in what this
package's CI and demo install; update the same packages in your app.

### Security
- **composer.lock refreshed past 13 advisories**, including the Livewire `#[Authorize]` bypass, and symfony html-sanitizer, http-foundation, http-kernel, mime, routing and yaml: livewire 4.4.8, the Filament panel packages 5.11.1, laravel/framework 13.40 and symfony 8.1.11. `composer audit` reports none (#61). The lock is what this package's CI and Docker demo install; your app resolves its own versions, so run `composer update livewire/livewire "filament/*" "symfony/*"` (or `composer audit`) in the host app to pick up the fixes.

### Changed
- Requires `escalated-dev/escalated-laravel` ^1.9.1 (unchanged); composer.lock updated v1.9.16 -> v1.9.17.
- Dependabot holds the deferred `pestphp/pest` / `pest-plugin-laravel` 5 majors and no longer runs for the Docker demo host app, which it cannot resolve outside the Docker image (#61, #62).

## [1.4.6] - 2026-11-05

Requires escalated-laravel ^1.9.1. escalated-laravel 1.9.16 adds the agent
panel's data (agent status route, knowledge-base search for agents, per-agent
unread tickets, customer presence and the agent notifications feed) and the
optional embeddable admin (off by default). It has **new migrations**
(`last_customer_activity_at`, `escalated_ticket_reads`,
`escalated_customer_presence`): run `php artisan migrate`. @mention
notifications now come only from staff-authored replies and notes, and
assigning a ticket to yourself sends no notification. Read its Upgrading notes.

### Changed
- Requires `escalated-dev/escalated-laravel` ^1.9.1 (unchanged); composer.lock updated v1.9.15 -> v1.9.16.

## [1.4.5] - 2026-11-04

Requires escalated-laravel ^1.9.1. escalated-laravel 1.9.15 sends the agent
panel's optional `inbox` and `queue` props on the agent ticket pages (a few
cached count queries per request, `escalated.agent_inbox.cache_seconds`),
`agents` and `ticket.requester_tickets` on the agent ticket page, and agent
snooze and unsnooze routes; a ticket's `latest_reply` is now its latest public
reply. Read its Upgrading notes.

### Changed
- Requires `escalated-dev/escalated-laravel` ^1.9.1 (unchanged); composer.lock updated v1.9.14 -> v1.9.15.

## [1.4.4] - 2026-10-30

Requires escalated-laravel ^1.9.1. escalated-laravel 1.9.14 renders the shared
`Escalated/Error` page for Inertia visits to its routes that end in 403, 404,
419, 429, 500 or 503, instead of the host's HTML error page; full page loads,
JSON/API requests and the host's own routes are untouched. Read its Upgrading
notes if you customise error handling.

### Changed
- Requires `escalated-dev/escalated-laravel` ^1.9.1 (unchanged); composer.lock updated v1.9.13 -> v1.9.14.

## [1.4.3] - 2026-10-30

Requires escalated-laravel ^1.9.1. escalated-laravel 1.9.13 sends plugin
`ctx` ticket and reply writes through its ticket service: a status change the
configured transitions do not allow is now refused with nothing written, and a
plugin's own write no longer re-delivers the action it is handling; read its
Upgrading notes if you run SDK plugins.

### Changed
- Requires `escalated-dev/escalated-laravel` ^1.9.1 (unchanged); composer.lock updated v1.9.12 -> v1.9.13.

## [1.4.2] - 2026-10-30

Requires escalated-laravel ^1.9.1. escalated-laravel 1.9.12 adds roles &
permissions, two-factor authentication and single sign-on, each behind an
install-level switch that is off by default; read its Upgrading notes (and run
`php artisan migrate`) before turning any of them on.

### Changed
- Requires `escalated-dev/escalated-laravel` ^1.9.1 (unchanged); composer.lock updated v1.9.11 -> v1.9.12.

## [1.4.1] - 2026-10-28

Requires escalated-laravel ^1.9.1. The new ticket access and account routing
options are off by default; see the README "Optional ticket access and routing"
section before turning them on.

### Added
- Support Laravel 1.9.1 opt-in ticket access and account routing, with eligible assignment controls, ticket types, type/account rule conditions and optional SLA targets.

### Fixed
- Reauthorize conversation children and relation owners on every request, including after department membership changes.
- Require the backend staff seat for custom panel gates when ticket restrictions are enabled.

### Changed
- Requires `escalated-dev/escalated-laravel` ^1.9.1; composer.lock updated v1.9.1 -> v1.9.11.

## [1.4.0] - 2026-10-08

This release enforces the panel's agent and admin gates and requires
escalated-laravel 1.9. Read **Upgrading** before deploying.

### Upgrading
- **`agentGate()` / `adminGate()` are now enforced.** Tickets, canned responses
  and the support dashboard require the agent or admin gate; every other
  Escalated resource and page requires the admin gate. Panel users who pass
  neither get a 403 and see no Escalated navigation. Make sure your support
  staff pass the configured gates (by default `escalated-agent` /
  `escalated-admin`, or the names passed to the plugin) before upgrading, or
  they lose access to the panel's Escalated pages.
- **Requires `escalated-dev/escalated-laravel` ^1.9.0.** Follow that release's
  upgrading notes first (frontend 0.12, migrations, private attachments,
  verified guest access, requester-only inbound email replies, tenant staff
  seats).
- **Tenant mode needs a staff seat in the current account.** With
  escalated-laravel tenancy enabled, panel access, the API token owner picker
  and the skill agent picker go through `StaffAccess` (host gate plus the
  tenant-local seat from `TenantResolver::isAgent/isAdmin`). A user with the
  global flag but no seat in the current account is refused and is not offered
  in the pickers.

### Added
- `Support\StaffSeat` checks staff access through escalated-laravel's
  `StaffAccess`, and `Support\PanelAccess` resolves the plugin's gate names.
  The API token user picker (`ApiTokenResource::tokenUserOptions()`) and the
  skill agent picker list only seated agents. (#49, #50)
- README "Access control" section, also in the translated READMEs. (#50, #51)

### Fixed
- The Livewire `ViewErrorBag` vendor patch script matches Livewire 4.4 as well
  as 4.3, so the test suite runs again on current Filament 5.7. (#47)

### Changed
- **The `agentGate()` / `adminGate()` settings are now enforced.** They were documented but never read, so every resource and page without an `escalated-laravel` model policy (webhooks, API tokens, roles, automations, macros, skills, custom fields, KB articles, newsletters, reports, settings, and more) was open to anyone who could sign in to the panel, and the ticket list was too. Tickets, canned responses and the support dashboard now require the agent or admin gate; every other resource and page requires the admin gate. Users without either gate get a 403 and see no Escalated navigation. Existing model policies still apply on top, and in tenant mode a staff seat in the current account is still required. **Upgrade note:** make sure your support staff pass the configured gates before upgrading, or they will lose access to the panel's Escalated pages.

## [1.2.1] - 2026-06-15

### Fixed
- **Satisfaction widget on the ticket view rendering the conversation thread.** The embedded `TicketConversation` and `SatisfactionRating` Livewire islands were mounted without a `key()`, so Livewire tracked both children under the same `null` slot in the parent page's `children` memo. When the parent re-rendered (e.g. switching relation-manager tabs) both placeholders resolved to the same previously-rendered child, swapping the satisfaction widget's content for the conversation thread. Each island now has a stable, record-scoped `wire:key`. (#35)
- CI: ignore the `filament/actions` advisory `PKSA-ndkp-2znf-9m7c` in the root `config.audit.ignore`. It flags every released Filament 5.x with no advisory-clean version, so Composer 2.9+ excluded the whole line and the `F^5.0` compatibility matrix could no longer resolve. Composer still caps at `<5.5.0` via the existing `conflict` block (root / test-matrix only; does not propagate to host apps).

## [1.2.0] - 2026-06-04

### Added
- **Newsletter admin panel.** Full Filament surface for the newsletter system, built on top of the base resources added in #30: `NewsletterResource` Send / Schedule / Test-send actions, a `ViewNewsletter` page, a `NewsletterSettings` page, a `MembersRelationManager` for list membership, and a `NewsletterOperations` support helper. Includes panel feature tests. (#39)
- Direct dependency on `escalated-dev/locale ^0.1` (central translations package). Already pulled in transitively via `escalated-laravel`, but pinned explicitly for clarity since Filament is a parallel admin surface.

### Changed
- Bumped `escalated-dev/escalated-laravel` to `^1.5.1` — the first Laravel release carrying the newsletter HTTP/service layer the panel drives. (#39)
- README: documented the translation resolution chain (app overrides → central `escalated-dev/locale` package → bundled `escalated-filament` fallbacks).

### Fixed
- Filament v3 `color()` compatibility on the newsletter resource tables/actions. (#39)
- CI: ignore Laravel 11.x security advisories in the root `config.audit.ignore` so the `L^11` leg of the compatibility matrix resolves under Composer 2.9+ (root / test-matrix only; does not propagate to host apps). (#39)

## [1.1.0] - 2026-04-18

### Added
- SideConversation relation manager for TicketResource
- Respect `escalated.ui.enabled` config gate
- 10 Filament resources + SSO/Email settings pages
- `show_powered_by` setting on Filament settings page
- Configurable Filament user fields and resources
- Docker dev/demo environment under `docker/` (excluded from the Composer dist). `docker compose up --build` boots a Postgres-backed Laravel + Filament 4 host with the plugin registered and a `/demo` click-to-login picker. (#21)

### Changed
- Widened version constraints for Laravel 13 and Testbench 11
- Updated escalated-laravel dependency to `^1.0`

### Fixed
- Migrate `ApiTokenResource` from Filament 3 to 4/5 API. The rest of the resource code already targeted v4/5 (`Filament\Schemas\Schema`), but `ApiTokenResource` still used v3-style `protected static ?string $navigationIcon`, blocking `php artisan package:discover`. (#23, fixes #22)
- Emit Postgres-compatible minute-diff SQL from `Reports.php`. Previous `selectRaw('AVG(TIMESTAMPDIFF(MINUTE, …))')` (MySQL-only) 500'd on Postgres. (#20)
- Blue-500 default for tag color picker (better dark mode contrast)
- Tiptap response handling
- Reply functionality
- Department resource relationship name
- Namespace imports and compatibility

## [v0.5.7] - Filament 4.x/5.x compatibility

### Added
- Filament 4.x and 5.x support with cross-version compatibility layer
- Multi-language (i18n) support with EN, ES, FR, DE translations
- Filament admin UI for plugin management
- Filament admin UI for API token management
- Pest test suite for escalated-filament
- GitHub Actions CI build pipeline
- Plugin system refactor with source column and composer delete guard

### Fixed
- Resolved all 123 test failures in Filament test suite
- Cross-version class aliases for Filament 5 Schema unification
- Replaced icon property declarations with getter methods for Filament 5
- Replaced static `$view` property with `getView()` for Filament 5
- Replaced static `$maxHeight` with `getMaxHeight()` for Filament 5
- Resolved Filament 5 `Tables\Actions` namespace
- Added compat aliases for `Filament\Forms\Components\Section` and `Filament\Resources\Components\Tab`
- Macro compatibility fixes
- Removed hardcoded version from composer.json

## [v0.5.0] - [v0.5.6]

### Added
- Complete Filament v3 plugin with full v0.4.0 feature parity
- Full feature documentation and setup guide

## [v0.4.0]

### Added
- Initial release of escalated-filament
- Filament admin panel integration for the Escalated support ticket system
