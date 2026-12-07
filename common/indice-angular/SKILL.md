---
name: indice-angular
description: >
  Use before writing auth, runtime configuration, app shell, layout, list, modal,
  toast, or other shared UI code in an Angular app at Indice. Describes what
  @indice/ng-config, @indice/ng-auth, and @indice/ng-components (v0.6, Angular 22)
  provide, how to wire them, and the behaviours to know before relying on them.
---

# Indice.Angular

Source: https://github.com/indice-co/Indice.Angular

Three npm packages for line-of-business (back-office, CRUD) Angular apps. They are
opinionated: an app with a fully custom design should not build on `ng-components`.

| Package | Use it for |
| --- | --- |
| `@indice/ng-config` | Loading settings at runtime so one build runs in every environment |
| `@indice/ng-auth` | OIDC sign-in/out, route guard, bearer-token interceptor, tenant header |
| `@indice/ng-components` | App shell, view layouts, list/pager, modal, toaster, tabs, stepper, pickers, auth and HTTP-status pages |

This skill describes **0.6.x** (Angular 22+, TypeScript 6+): everything is standalone,
OnPush, signal-based, and zoneless-compatible. `IndiceAuthModule.forRoot()` and
`IndiceComponentsModule.forRoot()` still work but are deprecated; on 0.5.x (Angular 20)
they are the only option.

## Guardrail
Before building a new component, directive, service, guard, or interceptor, check the
public API of these packages (`projects/<lib>/src/public-api.ts`) for an existing one,
and say which package you checked. Do not hand-wire `oidc-client-ts` or a settings
loader; use the libraries.

## Install
```shell
npm install @indice/ng-config
npm install @indice/ng-auth oidc-client-ts
npm install @indice/ng-components @indice/ng-auth tailwindcss uuid
```

## Wiring
```ts
// app.config.ts
export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(routes),
    provideHttpClient(withInterceptorsFromDi()),   // AuthHttpInterceptor is class-based

    provideAppSettings(),
    { provide: APP_ENVIRONMENT, useValue: environment },   // must come after provideAppSettings()

    provideIndiceAuth(),
    { provide: AUTH_SETTINGS, useFactory: (s: IAppSettings) => ({ ...s.auth_settings }), deps: [APP_SETTINGS] },
    { provide: HTTP_INTERCEPTORS, useClass: AuthHttpInterceptor, multi: true },

    provideIndiceComponents(),
    ModalService,                                  // not registered by provideIndiceComponents()
    { provide: SHELL_CONFIG, useValue: shellConfig },
    { provide: APP_LINKS, useClass: AppLinks }
  ]
};
```

```ts
// app.routes.ts
export const routes: Routes = [
  { path: 'auth-callback', component: AuthCallbackComponent },
  { path: 'auth-renew', component: AuthRenewComponent },
  { path: 'logged-out', component: LoggedOutComponent },
  { path: 'forbidden', component: UnauthorizedComponent },
  { path: 'unauthorized', component: UnauthorizedComponent },
  { path: 'cases', component: CasesComponent, canActivate: [AuthGuardService], data: { breadcrumb: { title: 'Cases' } } },
  { path: 'cases/create', component: CaseCreateComponent, outlet: 'rightpane' }
];
```

```css
/* styles.css */
@import "tailwindcss";
@import "../node_modules/@indice/ng-components/src/styles.css";
@source "../node_modules/@indice/ng-components/**/*.{html,ts}";
@plugin "@tailwindcss/forms";
```

## @indice/ng-config
`provideAppSettings()` adds an app initializer that GETs `/app-settings.manifest.json`,
deep-merges it over the `APP_ENVIRONMENT` value (manifest wins), and writes the result
into the `APP_SETTINGS` object.

- Read settings by injecting `APP_SETTINGS` (`IAppSettings`: `api_url`, `api_docs`,
  `auth_settings`, `culture`, `version`, `production`, plus any custom keys) or the
  `SettingsFacadeService.settings` signal. `IAUTH_SETTINGS` exposes `auth_settings`.
- The UI host serves the manifest; a copy in the app's assets is for local development.
- The request goes through `HttpBackend`, so no interceptor runs on it.
- If the manifest cannot be loaded, the initializer throws and the app does not start.
- `provideAppSettings({ manifestUrl })` is ignored. To change the URL, override the
  `APP_SETTINGS_MANIFEST_URL` token after `provideAppSettings()`.
- `APP_SETTINGS` is empty until the initializer finishes. Derive other tokens from it
  with a factory (as `AUTH_SETTINGS` above), never by reading it at module load.

## @indice/ng-auth
`AuthService` wraps the `oidc-client-ts` `UserManager`, built from `AUTH_SETTINGS`.
The library does not provide `AUTH_SETTINGS`; the app must.

- `AuthService`: `user$`, `isLoggedIn()`, `signinRedirect({ location, promptRegister, tenant })`,
  `signoutRedirect()`, `signinSilent()`, `getUserProfile()`, `getDisplayName()`, `getEmail()`,
  `getSubjectId()`, `getAccessTokenValue()`, `hasRole(name)` (reads the `role` claim),
  `isAdmin()` (`admin` claim or `Administrator` role).
- `AuthGuardService`: `canActivate` / `canActivateChild` / `canLoad`. Redirects to sign-in
  and returns to the requested URL. Route `data: { register: true }` opens the register
  page. It sends `acr_values=tenant:<route param tenantAlias>`, defaulting to
  `tenant:localhost` when the route has no such param.
- `AuthHttpInterceptor`: adds the `Authorization` header to **every** request, including
  third-party URLs, except URLs containing `i18n`. On `401` it removes the user and
  redirects to sign-out; on `403` it navigates to `/forbidden`, so that route must exist.
- `TenantHeaderInterceptor` + `TenantService` + `TENANT_PREFIX_URL`: adds `X-Tenant-Id`
  to requests whose URL starts with the prefix. Call `TenantService.storeTenant()` first.
- `ImgUserPictureDirective` (`<img userPicture>`): profile picture from the authority,
  with `size`, `displayName`, `color`, `version` inputs.
- Point `redirect_uri`, `silent_redirect_uri`, and `post_logout_redirect_uri` at the
  `auth-callback`, `auth-renew`, and `logged-out` routes above.

Guards and `hasRole` checks are UX only. The server authorizes.

## @indice/ng-components
Import each standalone component where it is used. Selectors are prefixed `lib-`.

**Shell.** `<lib-shell-layout>` is the app root template. It renders the header,
sidebar or stacked navigation, footer, the main and `rightpane` router outlets, and the
toaster container.
- `SHELL_CONFIG` (`IShellConfig`): `layout` (`ShellLayoutType.Sidebar` | `Stacked`), logo,
  `breadcrumb`, `fluid`, `showHeader`, `showFooter`, `showLangsOnHeader`,
  `showAlertsOnHeader`, `showUserNameOnHeader`, `showPictureOnHeader`,
  `customHeaderComponent`. Override per route with `data: { shell: {...} }`.
- `APP_LINKS` (`IAppLinks`): `main`, `profile`, `profileActions`, `legal`, `brand`, `public`
  as `Observable<NavLink[]>`. Use `NavLink`, `ExternalNavLink`, `FragmentNavLink`.
- `APP_LANGUAGES` and `APP_NOTIFICATIONS`: provide them when the header shows the
  language picker or alerts. `BREADCRUMB_LABEL_RESOLVER` is optional (translated labels).
- Breadcrumb titles come from route `data: { breadcrumb: { title, isHome } }`.
- A route with `outlet: 'rightpane'` opens in the shell's side pane; wrap its content in
  `<lib-side-view-layout>` for the title and OK / Cancel bar.

**View layouts.** `lib-view-layout` (page with title, actions, search, meta items),
`lib-model-view-layout` (detail page with a side menu of `primary` / `secondary` links
and a router outlet for the child routes), `lib-form-layout`,
`lib-side-view-layout`.

**Lists.** Extend `BaseListComponent<T>` and implement `loadItems(): Observable<IResultSet<T>>`
(`{ count, items }`) and `newItemLink`. It keeps `page`, `pagesize`, `search`, `sort`, `dir`,
`view`, and `filter` in the query string and debounces search (3 characters minimum).
```html
<lib-view-layout [title]="'Cases'" [busy]="!items" [actions]="actions" [meta-items]="metaItems"
  (onAction)="actionHandler($event)" (onSearch)="searchChanged($event)">
  <lib-list-view [items]="items" [count]="count" [page]="page" [page-size]="pageSize" [busy]="!items"
    (pageChanged)="pageChanged($event)" (pageSizeChanged)="pageSizeChanged($event)">
    <lib-list-column title="Title">
      <ng-template let-item>{{ item.title }}</ng-template>
    </lib-list-column>
  </lib-list-view>
</lib-view-layout>
```
`lib-list-view` also takes `[view]` (`ListViewType.Table` | `Tiles`), `sort-options`,
`search-options` with `(advancedSearchChanged)`, and projects `lib-list-tile`,
`lib-list-details-section`, and `lib-list-view-empty-state`. `lib-pager` is available alone.

**Modals and toasts.**
```ts
const modal = this.modalService.show(DeleteCaseModalComponent, {
  backdrop: 'static', keyboard: false, initialState: { id }
});
modal.onHidden?.subscribe((e: any) => { if (e.result) { this.refresh(); } });

// inside the modal component: inject Modal and ModalOptions
this.id = this.options.initialState?.id;
this.modal.hide(true);

this.toaster.show(ToastType.Success, 'Saved', 'The case was updated.');
```

**Other controls.** `lib-combobox`, `lib-enhanced-combobox`, `lib-date-picker`,
`lib-drop-down-menu`, `lib-toggle`, `lib-toggle-button`, `lib-toggle-buttons-list`,
`lib-tab-group` / `lib-tab`, `lib-stepper` / `lib-step`, `lib-side-pane`,
`lib-collapsible-panel`, `lib-advanced-search`, `lib-breadcrumb`, `lib-skeleton-loader`,
`lib-progress-bar`, `lib-kpi-tile`, `lib-content-tile`, `lib-stats-grid`,
`lib-avatar-initials`, `lib-nav-links-list`, `[clickOutside]`.

**Pages.** `AuthCallbackComponent`, `AuthRenewComponent`, `LoggedOutComponent`,
`ErrorComponent`, `PageNotFoundComponent`, `UnauthorizedComponent`.

**Pipes and helpers.** `AddressPipe`, `DurationFormatPipe`, `ShortNumberPipe`, `Icons`
(icon class constants), `MenuOption`, `ViewAction` / `RouterViewAction`, `IResultSet`.

**Not in the library.** Text inputs, selects, checkboxes, and validation message display.
Build forms with reactive forms and Tailwind classes inside `lib-form-layout`.

## Do / Don't
- Do bind signal inputs by their alias where one exists (`page-size`, `sort-options`,
  `meta-items`, `show-header`); check the component source for the exact name.
- Do pass a new array or object to a library input instead of mutating the old one; the
  components are OnPush and ignore in-place changes.
- Do hold async state in signals, or call `markForCheck()` after setting a plain field in
  a subscribe callback (`BaseListComponent` exposes `cdr` for this). New Angular 22
  components are OnPush by default.
- Don't provide `AuthService` or `ToasterService` again in a feature; they are singletons.
- Don't put environment values in `environment.ts` that differ per deployment; they
  belong in the manifest.
- Don't copy the snippets in the Indice.Angular README; they predate 0.6 and name
  modules that do not exist.

## Read deeper
- https://github.com/indice-co/Indice.Angular (`projects/app` is the demo application)
