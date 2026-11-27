# Ink Sara Deyse — Case Study

> A PWA for running a tattoo studio: appointments, clients, stock, materials, recipes and cash flow in one place. The source code lives in a private repository; this page covers the problem, decisions and evidence.

![Studio dashboard](docs/dashboard-desktop.png)

## Summary

| | |
|---|---|
| **Role** | Full stack / front-end developer (domain model + product) |
| **Timeline** | 2026 · 22 commits · last update 2026-09-22 |
| **Stack** | React 19, TypeScript, Vite 6, Tailwind 4, Firebase Auth/Firestore, PWA |
| **Testing** | `node:test` with tsx, `tsc --noEmit`, `pnpm check` |
| **Observability** | Vercel Analytics and Speed Insights |
| **Domain** | Appointments, clients, stock, recipes, material catalog and installment plans |

## The problem

A tattoo studio has to reconcile appointment scheduling, material consumption, input costs, revenue and installment plans — usually across spreadsheets and loose notes. The application models that business directly in the domain instead of being a generic CRUD wrapper.

## What was delivered

- **Financial dashboard:** stock value, low-stock alerts, monthly appointments, revenue, result, net profit, operating margin and revenue per hour.
- **Appointments** with `H:MM` durations, Brazilian date/phone masks, and expense/purchase registration.
- **Client management** with history linked to appointments.
- **Stock with weighted average cost per lot**, extra units (`grams`, `meters`) and manual adjustments.
- **Reusable recipes** ("material sets") with snapshots and item limits aligned with Firestore rules.
- **External JSON imports** with tested contracts.
- **Cash installment plans** and a **PWA** with custom branding, manifest and icons.

## Architecture

| Layer | Decision | Why |
|---|---|---|
| Interface | React 19 + Vite + Tailwind 4 | Fast rendering and a visual language consistent with the studio's identity |
| Domain | Pure modules in `src/domain/` (`studio-domain`, `appointment-draft`, `external-import`) | Business rules testable without the UI or Firebase |
| Persistence | Firebase Auth + Firestore with versioned rules | Real-time sync and per-user access control |
| Offline | PWA with service worker and branded assets | Usable in the studio, even with an unstable connection |
| Quality | `pnpm check` = lint + tests + build | One command validates a change before commit |

## Tests and contracts

The suite covers the most fragile parts of the domain:

- `payments.test.ts` — installments and revenue calculations.
- `appointment-draft.test.ts` — appointment drafts and `H:MM` durations.
- `studio-domain.test.ts` — stock rules and indicators.
- `external-import.test.ts` — JSON import contract.
- `formatters.test.ts` — pt-BR masks and formatting.
- `firestore-contract.test.ts` — alignment between code and Firestore rules.
- `pwa-assets.test.ts` — presence of manifest, icons and branding.

## Decisions worth highlighting

1. **Domain separated from the UI:** costing and scheduling rules live in pure modules, which made weighted average cost testable without booting the app.
2. **Firestore rules as a contract:** item limits and recipe snapshots are covered by tests, preventing client/server drift.
3. **pt-BR masks and formatting treated as product work**, not a detail — phone, currency and duration directly affect studio operations.
4. **PWA with its own visual identity**, including social preview, favicon and maskable icons.

## Evidence

<table>
  <tr>
    <td><img src="docs/dashboard-desktop.png" width="100%" alt="Studio dashboard"></td>
    <td><img src="docs/social-preview.png" width="100%" alt="PWA social preview"></td>
  </tr>
</table>

## Numbers

| Metric | Value |
|---|---|
| Commits | 22 |
| Last delivery | 2026-09-22 |
| Domain/contract test files | 7 |
| Core stack | React 19, TypeScript, Firebase, PWA |

## About the code

The original repository is private because it contains data and rules for a live business. This case study shares only what can be shared safely: modeling, decisions, contracts and interface.

**Author:** Lucas Ries · [LinkedIn](https://www.linkedin.com/in/lucas-ries/) · [GitHub](https://github.com/LucasRies)
