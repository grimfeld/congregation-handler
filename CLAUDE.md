# Congregation Handler

An admin app for Jehovah's Witnesses congregations, meant to replace apps like NW Publisher and Hourglass.

## What it does

- Meeting planning and sharing the programme
- Tracking preaching hours
- Territory handling
- Users have roles; permissions and access follow from the role

## Hard constraints

- **No server stores congregation data.** Data lives on the devices. Never add a backend, hosted database or third-party service that holds it.
- **Sync between devices must be easy** for a non-technical user to set up and keep working.
- **Runs on device on 5 platforms:** Windows, macOS, Linux, iOS and Android.
- **Performance on slow, older devices is a priority.** Weigh every dependency and feature against it.
- **Accessibility is paramount.** Treat an accessibility failure as a bug, not polish.
- **The UI is modern.**

## Stack

Not decided yet. Don't pick a framework, language or sync technology implicitly by scaffolding code or adding a dependency: propose it and ask first.

## Shipping

How work ships: `docs/agents/shipping.md`.

## Agent skills

### Issue tracker

Issues and specs live in GitHub Issues on grimfeld/congregation-handler (via `gh`). See `docs/agents/issue-tracker.md`.

### Triage labels

The five default labels: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.
