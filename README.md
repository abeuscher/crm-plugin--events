# Events — NonprofitCRM plugin

The Events domain vertical for
[NonprofitCRM](https://github.com/abeuscher/npc-beta): public event pages and
registration (free, comp, and paid via the Payments capability), ticket tiers,
the events admin resource and importer, reminder scheduling, and seven event
widgets. Extracted to its own repository in session 388 (Plugin Architecture
arc, Stage D — the first extracted migration-owning, testsuite-carrying
plugin).

**Package:** `nonprofitcrm/events`
**Implements plugin contract:** `0.12.0` (`docs/plugin-contract.md` in the core repo)

## How this package is consumed

The core repo's `composer.json` carries a `vcs` repository entry pointing at
this repo and a bound version requirement. Composer resolves **git tags** as
versions — this package deliberately declares no `version` field in its
`composer.json` (a retained field that disagrees with the tag is a composer
install error; under a VCS repository the tag is canonical).

Activation stays with the core repo: `config/plugins.php` (generated from
`distribution.json`) lists `Plugins\Events\EventsServiceProvider`, and the
per-install `PLUGINS_DISABLED=events` flag vanishes the plugin at runtime.
Nothing about activation is keyed to where this code lives.

This package owns its schema (contract surface 5): `database/migrations/`
creates the three events tables (`events`, `ticket_tiers`,
`event_registrations`). Install order is core schema dump → enabled plugins'
migrations → seeders; disabling the plugin never drops its tables or data
(disabled ≠ uninstalled).

Payments is an **optional** capability, never a composer dependency
(contract surface 13): the registration controllers ask
`CapabilityRegistry::enabled('payments')` and degrade to free/comp
registration when it's absent.

Front-end assets are declared vendor-relative
(`vendor/nonprofitcrm/events/Widgets/…`) and compiled by the core repo's
`build:public` pipeline; widget thumbnails ship in this repo (the core
thumbnail generator cannot reach an extracted plugin — regenerate here when
visuals change).

## Tests

The `tests/` directory ships with this package and is the phpunit `Events`
testsuite in the core repo, which runs it from
`vendor/nonprofitcrm/events/tests` — the central build runs the distribution's
plugin suites (plugin contract, normative rule 5). No CI here yet (per-plugin
CI is a scheduled later arc position).

## Release discipline (mirrors the CRM ↔ Fleet Manager relationship)

- **Tags are releases.** Every consumable state of this repo is a tag
  (`v0.1.0`, `v0.1.1`, …). Core pins a bound constraint (`^0.1`) and bumps its
  lockfile deliberately via `composer update nonprofitcrm/events`.
- **Contract-first.** A change that touches the plugin-contract surface lands
  in the core repo's `docs/plugin-contract.md` first; this repo then implements
  against the bumped version and records it in the header above.
