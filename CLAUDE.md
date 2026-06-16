# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

"Gestione Casa" (gc-frontend) — Angular 19 standalone-component SPA for tracking household expenses (utility bills, fuel, groceries, recurring expenses) with charts/statistics. UI strings, routes, and most identifiers are in Italian.

Node `22.x` / npm `10.x` are pinned in `package.json` `engines` (`.nvmrc` → `22.14.0`).

## Commands

- `npm start` — dev server (`ng serve`) at http://localhost:4200, talks to backend at `http://localhost:5000` (see `src/environments/environment.ts`)
- `npm run build` — production build (`ng build`), output to `dist/gc-frontend`
- `npm run watch` — incremental dev build with watch mode
- `npm test` — unit tests via Karma/Jasmine (`ng test`)
  - Run a subset: `ng test --include='**/some.spec.ts'` (note: the repo currently has **no `*.spec.ts` files** despite Karma/Jasmine being fully configured — `ng test` will run an empty suite)
- `npm run sw` — builds in watch mode and serves the build output via `http-server` on port 8080 (used to test the service worker, which `ng serve` does not register)
- `npm run prettier` — format all source files in place
- `npm run format:check` — check formatting without writing (used in CI/precommit)
- `node server.js` — production server: a Koa app (`Procfile` entry point) that serves `dist/gc-frontend/browser` and falls back to `index.html` for client-side routing

There is no ESLint config in the repo; `lint-staged`/`precommit` reference `tslint` and `lint`, but neither is wired up — formatting (Prettier) is the actual enforced check via the Husky pre-commit hook.

## Architecture

This is a **standalone-components** Angular app (no `NgModule`/`app.module.ts`). Bootstrapping and all app-wide DI providers (HTTP interceptors, resolvers, services, third-party module providers like ngx-bootstrap/ngx-toastr/ngx-currency) are wired in `src/main.ts` via `bootstrapApplication`, not split into feature modules. When adding a new app-wide service, resolver, or interceptor, register it in `src/main.ts`'s `providers` array.

Routes live in `src/app/app.routes.ts` (`APP_ROUTES`). Notable conventions:
- `data: { breadcrumb, period, showMainPage }` route data drives the breadcrumb trail and the statistics period toggle (`'Y'` annual / `'M'` monthly) shown in the layout.
- Most routes use a `resolve` map backed by classes in `src/app/services/resolvers/` (plain injectable classes with a `resolve()` method, not the functional resolver API) to pre-fetch data before the component renders.
- `AuthGuard` (`src/app/guards/auth.guard.ts`) protects everything under `/statistiche` and subroutes; it reads `AuthService.isLoggedIn()`.

**Auth** (`src/app/services/auth.service.ts`): JWT stored in `localStorage` (`token`, `expires_at`, `utente`). `AuthService.isLoginSubject` (a `BehaviorSubject`) is the single source of truth for login state app-wide; both the route guard and the global HTTP interceptor read/write it directly rather than through a shared store.

**HTTP interceptors** (`src/app/http-interceptors/`), registered in `main.ts` in this order:
1. `AuthInterceptor` — attaches the bearer token to outgoing requests.
2. `GlobalInterceptor` — drives the global spinner (`SpinnerService`) around every request, surfaces errors via `SharedService.notifyError` (toastr), and on `401`/`403` clears the session and redirects to `/login`.

**Feature areas under `src/app/`**: `andamento/` (expense entries list + edit), `statistiche/` (statistics dashboards: `bolletta`, `carburante`, `casa`, `spesa`, `spese-frequenti`, each with its own resolver/service pairing and ngx-charts visualizations), `login/`, `user-profile/`, `layout/header/`. Cross-cutting helpers live in `src/app/shared/` (`shared.service.ts` for toasts/notifications via `globals.ts` toast types, `spinner.service.ts`, `theme.service.ts` for light/dark mode persisted to `localStorage` and applied via the `data-bs-theme` attribute, `popup-conferma/` for confirm dialogs).

**PWA / service worker**: registered in `main.ts` via `ServiceWorkerModule.register('ngsw-worker.js', { registrationStrategy: 'registerWhenStable:30000' })`. Two ngsw configs exist — `ngsw-config.json` (production) and `ngsw-config.dev.json` (used by the `development` build configuration). `AppUpdateService` listens for available updates and `AppComponent` shows a confirmation popup before applying them (`appUpdateService.doAppUpdate()`).

**Locale/currency**: app-wide locale is forced to `it-IT` and currency to `EUR` via `LOCALE_ID`/`DEFAULT_CURRENCY_CODE` providers in `main.ts`; `ngx-currency` is preconfigured there too (€, comma decimal separator, dot thousands separator).
