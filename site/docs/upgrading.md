---
title: "Upgrading | SESAME docs"
description: "How to move between SESAME versions."
url: https://sesame.apps.wayne.edu/docs/upgrading.html
llms: https://sesame.apps.wayne.edu/llms.txt
generator: Squire agent-ready
---

# Upgrading [#](https://sesame.apps.wayne.edu/docs/upgrading.html#upgrading)

How to move between SESAME versions. Each section below is one released version from the changelog that carries a break; sections without a break say so in one sentence and give the upgrade command. Start at the version you are on, work down toward the one you want, and run the checks after each hop.

## 0.11.2 (2026-12-12) [#](https://sesame.apps.wayne.edu/docs/upgrading.html#0-11-2-2026-12-12)

No break. Run `composer require waynestate/sesame:^0.11.2`; nothing else changes. `gateway.jwks_file` now resolves through `Setting::get()` like the other shared values, so a key set file from Playbook reaches the app (the environment still wins), and the lock carries the Symfony security releases. **How to verify:** on a gateway app that sets no `SESAME_GATEWAY_JWKS_FILE`, run `composer show waynestate/sesame` and confirm 0.11.2, then sign in through the gateway.

## 0.11.1 (2026-11-24) [#](https://sesame.apps.wayne.edu/docs/upgrading.html#0-11-1-2026-11-24)

No break, and two security fixes. Run `composer require waynestate/sesame:^0.11.1`; nothing else changes in an app that already uses a same-origin return-to and a shared replay cache. Apps on the `gateway` driver whose replay store is the `array` cache must set `sesame.gateway.replay_store` (`SESAME_GATEWAY_REPLAY_STORE`) to a shared store such as redis, or the Laravel provider now refuses to build the replay guard outside local and testing. Drivers with no service URL (gateway, oauth2, fake) now send a return-to that is not a same-origin relative path to `/`. **How to verify:** call `sesame_logout('https://elsewhere.example/')` on a gateway app and confirm the redirect goes to `/`.

## 0.11.0 (2026-11-21) [#](https://sesame.apps.wayne.edu/docs/upgrading.html#0-11-0-2026-11-21)

**Changed (breaking).** The `fake` driver boots only when the environment is `local` or `testing` **and** the opt-in `SESAME_FAKE_ALLOWED` is `true` (config key `fake.allowed`, off unless set). An app on the fake driver sets `SESAME_FAKE_ALLOWED=true` in its local and test environments only, and its environment (`APP_ENV` in Laravel, the `environment` config key in raw PHP) must be `local` or `testing`: `development`, `dev` and `test` no longer boot the driver, so a mistyped server environment can no longer turn sign-in off.

What a user sees if the opt-in is forgotten, or the environment is not `local` or `testing`: the driver throws `FakeDriverInProduction` with `The fake driver runs only when the environment is local or testing and SESAME_FAKE_ALLOWED is true.` at boot; in Laravel, `php artisan sesame:check` fails its Driver line with the same text.

**How to verify.** In a local or testing environment with `SESAME_FAKE_ALLOWED=true`, the fake driver signs in as before; without it, or under any other environment, building the driver fails with the message above.

## 0.10.1 (2026-11-20) [#](https://sesame.apps.wayne.edu/docs/upgrading.html#0-10-1-2026-11-20)

No break, and a security fix: upgrade now if any Laravel app on 0.10.0 sets `'serialization' => 'json'` in `config/session.php` (Sourdough's apps do). On those apps 0.10.0 read the stored identity back as an array, so a shared logout from another app did not sign the session out, a logout wrote no shared cutoff, and `requireMfa()` and `hasAuthContext()` found no identity. Run `composer require waynestate/sesame:^0.10.1`; nothing else changes in the app.

What a user sees: on PHP session serialization, and in raw-PHP apps, nobody is signed out by the upgrade. On JSON sessions, each user who signed in under 0.10.0 is signed out once on the next request (logged as `bad_identity`) and signs in again, usually without a prompt through single sign-on; from then on the identity is stored as plain data. **How to verify:** sign in, then sign out in the other app (or the other half of the strangler) that shares the revocation store, and reload: the page asks for a sign-in.

## 0.10.0 (2026-11-20) [#](https://sesame.apps.wayne.edu/docs/upgrading.html#0-10-0-2026-11-20)

No break. This release adds `FileRevocationStore`, the `SESAME_ROUTE_PREFIX` setting and Laravel adapter support for a shared `RevocationStore`, for Booster's Laravel strangler. Run `composer require waynestate/sesame:^0.10`; an app on 0.9.x changes nothing else, because every new setting is off unless set.

## 0.9.0 (2026-11-19) [#](https://sesame.apps.wayne.edu/docs/upgrading.html#0-9-0-2026-11-19)

No break. This release adds the CakePHP 5 adapter and the `RevocationStore`. Run `composer require waynestate/sesame:^0.9`; an app on 0.8.x changes nothing else.

## 0.8.0 (2026-11-14) [#](https://sesame.apps.wayne.edu/docs/upgrading.html#0-8-0-2026-11-14)

**Removed.** The `Waynestate\Sesame\WayneCas` namespace (`UserResolver`, `WayneAuthenticate`, `WayneCasable`, `ReadOnlyAttributes` and `Deprecation`) and the `wayne.cas` middleware alias. An app that never used the shim has nothing to change but the constraint.

**Steps.**

1. Leave the shim first while the app is still on 0.7.5, by the steps in [Leaving the shim](https://sesame.apps.wayne.edu/docs/guides/moving-from-wayne-cas.html#leaving-the-shim), or let Booster's `cas-to-sesame` hop do it.
2. `composer require waynestate/sesame:^0.8`: the `^0.7` constraint does not take 0.8.0.

**How to verify.** Sign in, and `grep -rn "WayneCas\|wayne.cas" app bootstrap config routes` prints nothing.

## 0.7.5 (2026-11-14) [#](https://sesame.apps.wayne.edu/docs/upgrading.html#0-7-5-2026-11-14)

**Added.** A native user resolver, `Waynestate\Sesame\Laravel\ModelUserResolver`, that does exactly what the wayne-cas shim's `UserResolver` did: it finds the user through `auth.providers.users.model` via its static `findOrImportUser` (the verified username as the access ID), throws `AuthorizationException` when the model has no user, and implements `RefreshesUser` (an Eloquent model is looked up through `query()->find()`, any other class through a static `find()`, a JSON session's array by its primary key, and anything else passes through). An app that was on the shim needs no resolver code of its own: set `user_resolver` to `ModelUserResolver::class` and it behaves as before, minus the deprecation line. The shim now wraps the new class instead of carrying the logic itself, and the missing `sesame.user_resolver` error names `ModelUserResolver`.

**Deprecated.** The `Waynestate\Sesame\WayneCas` namespace and the `wayne.cas` middleware alias. 0.8.0 removes both, so take the way out now if you can: see [Leaving the shim](https://sesame.apps.wayne.edu/docs/guides/moving-from-wayne-cas.html#leaving-the-shim). An app that stays on the shim works unchanged in 0.7.x.

**Steps.**

1. `composer update waynestate/sesame` (the `^0.7` constraint already takes it).
2. To leave the shim: set `user_resolver` in `config/sesame.php` to `\Waynestate\Sesame\Laravel\ModelUserResolver::class`, swap `'wayne.cas'` for `'auth.sesame'` on the app's route groups, drop `implements WayneCasable` from the user model (it keeps its static `findOrImportUser`), and copy the `ReadOnlyAttributes` trait into the app if it uses it.

**How to verify.** Sign in, and the log no longer carries the deprecation line (`wayne-cas compatibility is deprecated`). Guests get a redirect to the login route, or a 401 for a JSON request, instead of the shim's 403.

## 0.7.4 (2026-11-10) [#](https://sesame.apps.wayne.edu/docs/upgrading.html#0-7-4-2026-11-10)

No breaks, and no library code changes: docs, the front page and the deploy layer (PROCTOR ^0.15, Squire 0.10.7) only. Upgrade with `composer update waynestate/sesame` (the `^0.7` constraint already takes it).

## 0.7.3 (2026-11-09) [#](https://sesame.apps.wayne.edu/docs/upgrading.html#0-7-3-2026-11-09)

No breaks, and no library code changes: docs and dev tools only. Upgrade with `composer update waynestate/sesame` (the `^0.7` constraint already takes it).

## 0.7.2 (2026-11-09) [#](https://sesame.apps.wayne.edu/docs/upgrading.html#0-7-2-2026-11-09)

No breaks, and no code changes: this release fixes the docs' CAS address. Check the one setting below, then upgrade with `composer update waynestate/sesame`.

- **Point `cas.base_url` at `https://academica.aws.wayne.edu/cas`.** Earlier docs gave a `login.wayne.edu` address, which answers 404 on `/cas/login`. An app that copied it (into `SESAME_CAS_BASE_URL`, `config/sesame.php`, or the array it passes to `Config::fromArray()` or `WayneAuth::boot()`) never reached the sign-in; change the value. People still see the `login.wayne.edu` screen. An app that takes the address from Playbook gets whatever Playbook supplies, so check that value too.
- **The Wayne Auth bridge needs `base_url` in its array.** `WayneAuth::boot()` does not read `SESAME_CAS_BASE_URL` or Playbook on its own. To use them, pass `'base_url' => \Waynestate\Sesame\Support\Setting::get('SESAME_CAS_BASE_URL')`.

## 0.7.1 (2026-11-09) [#](https://sesame.apps.wayne.edu/docs/upgrading.html#0-7-1-2026-11-09)

No breaks for an app that follows the docs; three fixes, and two lines some apps can delete. Upgrade with `composer update waynestate/sesame` (the `^0.7` constraint already takes it).

- **A timed-out session goes back through the sign-in, not a blank 500.** On the native PHP session (raw PHP and the Wayne Auth bridge), a visitor who came back after the 2 hour idle timeout or past the 12 hour absolute limit was signed out, and the redirect to CAS then threw `LogicException: No session is active`. `NativeSession::invalidate()` now starts a fresh, empty session under a new ID after it retires the old one, so the rest of the request carries on. An app that added `catch (\LogicException $e)` around `authenticateSSO()` or `sesame_login()` for this, or that calls `session_start()` again after `sesame()->signOutLocal()`, can drop that line: the session is already active (a second `session_start()` only raises a notice).
- **Scripts get a 401, not a redirect.** An XHR or `fetch` asking for JSON that reaches `sesame_login()` or the Wayne Auth bridge with no one signed in gets a 401 with `{"signedIn":false}`, as the Laravel middleware already answered. Page navigations are redirected as before. Client code that treated a failed save as "reload the page" keeps working; code can now check `status === 401`.
- **CAS down is its own exception.** A ticket check that cannot reach CAS, times out or gets a 5xx throws `ProviderUnavailable`, a subclass of `AuthenticationFailed`, instead of letting the HTTP client's exception escape. An app that catches `AuthenticationFailed` already catches it; add a `catch (ProviderUnavailable $e)` before it to answer 503 (see [The cas driver](https://sesame.apps.wayne.edu/docs/guides/driver-cas.html#when-cas-is-down)). An app that caught `Psr\Http\Client\ClientExceptionInterface` around the sign-in can switch that catch to `ProviderUnavailable`.

## 0.7.0 (2026-11-09) [#](https://sesame.apps.wayne.edu/docs/upgrading.html#0-7-0-2026-11-09)

One new check that can need a step, and one that can stop an app that asked for hard stops. Laravel apps are not affected: the Laravel adapter uses Laravel's session, not `NativeSession`.

- **`NativeSession` (raw PHP, and the Wayne Auth bridge) checks the session cookie's flags.** When the active session's cookie lacks `HttpOnly`, lacks `Secure` on an https request (`HTTPS` set, or `X-Forwarded-Proto: https`), or has a `SameSite` other than `Lax`, the first use in a request raises one `E_USER_WARNING` that names the missing flags and the fix, and the session keeps working. From the next release a `Strict` value is named too, with the reason: it makes every sign-in fail. SESAME still never sets a flag itself. PHP's own defaults trip it (`session.cookie_httponly` off, `session.cookie_samesite` empty), and so does Squire's kit `php.ini` before Squire 0.10.2, which set `HttpOnly` and `Secure` but left `SameSite` empty. An app that calls HELMET's `helmet_boot()` before `session_start()` already sets all three and sees nothing.
- **With `checkSessionSettings: true` it is a hard stop.** An app that passes `checkSessionSettings: true` to `new NativeSession()` and starts its session without those flags now gets a `LogicException` on every call, the same way it already did for strict mode. Set the flags before you deploy 0.7.0.

### Session cookie warning [#](https://sesame.apps.wayne.edu/docs/upgrading.html#session-cookie-warning)

The warning starts with `SESAME: the session cookie is sent without` and names the missing flags. Which fix you need depends on how the app runs:

- **Squire kit 0.10.2 or later.** Run `vendor/bin/squire update` and commit the new `.squire/php.ini`; it sets `session.cookie_samesite = Lax` next to the `HttpOnly` and `Secure` lines it already had. Nothing else to do. The kit's `php.ini` covers local parity and the portable image; where the host supplies its own `php.ini`, read the third case.
- **Laravel.** Unaffected. The Laravel adapter hands SESAME Laravel's session (`LaravelSession`), never `NativeSession`, and Laravel writes its own session cookie from `config/session.php` (`http_only`, `secure`, `same_site`), so the check never runs.
- **Raw PHP on a host whose `php.ini` you do not control.** Call `helmet_boot()` before `session_start()` (HELMET sets strict mode and all three flags), or add these three lines before `session_start()`:
  ```php
  ini_set('session.cookie_httponly', '1');
  ini_set('session.cookie_secure', '1');
  ini_set('session.cookie_samesite', 'Lax');
  ```
  The one-line `session_set_cookie_params(['httponly' => true, 'secure' => true, 'samesite' => 'Lax']);` that the warning prints does the same.

`Lax` keeps CAS, OIDC and SAML working: the CAS ticket and the OIDC code come back on a top-level GET, which carries a `Lax` cookie, and the SAML driver parks its cross-site POST and finishes the sign-in on the GET that follows.

**Steps.**

1. `composer require waynestate/sesame:^0.7` (SESAME is below 1.0, so `^0.6` does not take 0.7.0).
2. Set the cookie flags before `session_start()` as the case above for your app says, or set `session.cookie_httponly = 1`, `session.cookie_secure = 1` and `session.cookie_samesite = Lax` in a `php.ini` or FPM pool you control. Keep `Lax`, not `Strict`: the identity provider sends the browser back with a cross-site navigation, and a `Strict` cookie is not sent on it, so every sign-in would fail. `NativeSession` warns about `Strict` too, and says so.
3. To stay quiet without fixing the flags (not recommended), pass `checkSessionSettings: false`; it also turns off the strict mode settings and their warning.

**How to verify.** Sign in and open a protected page: the PHP error log has no `SESAME: the session cookie is sent without` line. In the browser's developer tools the session cookie shows `HttpOnly`, `Secure` (on https) and `SameSite=Lax`. An app with `checkSessionSettings: true` signs in without a `LogicException`.

## 0.6.3 (2026-11-09) [#](https://sesame.apps.wayne.edu/docs/upgrading.html#0-6-3-2026-11-09)

No breaks. One fix:

- **The wayne-cas shim works with JSON sessions.** When `config/session.php` sets `'serialization' => 'json'`, the session hands the stored user back as an array. The shim now reads the array's primary key and looks the user up through `query()->find()`, so a deleted account signs the session out. On 0.6.2 it passed the array through, and the guard saw nobody while the middleware let the request in. An app that kept its own `refreshUser()` for JSON sessions can delete it and set `user_resolver` back to `Waynestate\Sesame\WayneCas\UserResolver`.

**Steps.** `composer update waynestate/sesame` (the `^0.6` constraint already allows 0.6.3).

**How to verify.** On a wayne-cas app with JSON sessions, sign in and open a second page: `Auth::user()` is the app's model, not `null`. Delete that account's row and reload: the session is signed out.

## 0.6.2 (2026-11-09) [#](https://sesame.apps.wayne.edu/docs/upgrading.html#0-6-2-2026-11-09)

No breaks. Two fixes and one new warning:

- **The wayne-cas shim works with an Eloquent user model.** Its `refreshUser()` looked for a declared static `find` method, which an Eloquent model does not have, so every signed-in request failed with `InvalidConfig`. It now looks an Eloquent model up through `query()->find()`, and keeps the static `find` path for any other class. An app that wrote its own resolver subclass (or its own `refreshUser()`) only to get past that error can delete it and set `user_resolver` back to the shim's `Waynestate\Sesame\WayneCas\UserResolver`, unless its `config/session.php` sets `'serialization' => 'json'`: on 0.6.2 the shim passes a JSON session's array user through unchanged, so that app keeps its own `refreshUser()` until 0.6.3, whose shim looks the array user up by its primary key.
- **`NativeSession` (raw PHP) turns on `session.use_strict_mode` and `session.use_only_cookies`** whenever no session is active. An app that starts its session with either one off gets one `E_USER_WARNING` per request that names the setting and the fix; the session keeps working. Put `ini_set('session.use_strict_mode', '1')` before `session_start()`, or call HELMET's `helmet_boot()`. Pass `checkSessionSettings: true` to `new NativeSession()` for a hard stop, or `false` to leave the settings alone. Laravel apps are not affected.
- **`NativeSession::regenerate()` keeps the ID it made** under strict mode, so the old session's marker names the new session again.

**Steps.** `composer update waynestate/sesame` (the `^0.6` constraint already allows 0.6.2).

**How to verify.** A wayne-cas app signs in, then opens a second page while signed in with no `InvalidConfig` in the log. A raw PHP app shows no `E_USER_WARNING` about `session.use_strict_mode` in its PHP error log after a sign-in.

## 0.6.1 (2026-11-08) [#](https://sesame.apps.wayne.edu/docs/upgrading.html#0-6-1-2026-11-08)

No breaks. SESAME's routes now point at `SesameController` methods instead of closures, with the same names, URIs and middleware, so `php artisan route:cache` and `php artisan optimize` work in an app that uses SESAME. A Citadel release runs `optimize`, so an app that turned it off for SESAME (Squire's `SQUIRE_ARTISAN_OPTIMIZE=0`) can turn it back on.

**Steps.** `composer update waynestate/sesame` (the `^0.6` constraint already allows 0.6.1).

**How to verify.** `php artisan route:cache` exits 0, `php artisan route:list --name=sesame` lists the routes as `SesameController` actions, and sign-in and sign-out work as before. Then `php artisan route:clear` if you cache routes only at release time.

## 0.6.0 (2026-11-08) [#](https://sesame.apps.wayne.edu/docs/upgrading.html#0-6-0-2026-11-08)

**Breaking.** Nothing for an app that keeps its driver: the `saml` driver, OAuth2 token introspection and the logged-out session marker are additions, each off until it is configured. One install-time catch: `composer.json` now conflicts with `onelogin/php-saml` below 4.3.2 and `robrichards/xmlseclibs` below 3.1.5 (the security floor for the SAML libraries), so an app that already has an older copy of either cannot take 0.6 until it updates them.

**Deprecated.** Nothing is deprecated in this release.

**Steps.**

1. Update the package (and, if Composer reports the conflict above, the SAML libraries with it):
   ```sh
   composer require waynestate/sesame:^0.6
   ```
2. Optional: turn on what is new. The `saml` driver is in the README driver table; introspection for opaque OAuth2 tokens is `oauth2.introspection_url` (env `SESAME_OAUTH2_INTROSPECTION_URL`).

**How to verify.** Sign in and out once with the driver the app uses; both work as before.

## 0.5.0 (2026-11-07) [#](https://sesame.apps.wayne.edu/docs/upgrading.html#0-5-0-2026-11-07)

**Breaking.** The `cas` driver now binds each sign-in to the browser that started it: before the redirect to CAS it stores a pending-login marker in the app's session, and a returning ticket is accepted only against a live marker (single use, ten minutes). A ticket with no live marker is refused before any HTTP call to the CAS server, which blocks login CSRF. Two consequences for apps on the `cas` driver:

1. Apps that build the driver by hand must pass the app's `SessionPort` as the seventh argument to `DriverFactory::make()`; without it the driver refuses to start with `InvalidConfig` unless the binding is switched off. The Laravel adapter passes the app's session itself, so Laravel apps need no code change.
2. An app that accepts a ticket for a login it did not start (a link from the CAS login page) must set `cas.require_pending_login` (env `SESAME_CAS_REQUIRE_PENDING_LOGIN`) to `false`; that reopens login CSRF, so keep the opt-out deliberate.

**Deprecated.** Nothing is deprecated in this release.

**Added.** `gateway.jwks_file` (env `SESAME_GATEWAY_JWKS_FILE`) reads the gateway's public keys from the JWKS file Drawbridge publishes. Nothing changes for an app that keeps `gateway.public_key`. An app on a one-entry `gateway.public_keys` map now also accepts an assertion with no `kid`.

**Changed.** On Laravel 13, implement `RefreshesUser` in the app's resolver: Laravel 13 stores sessions as JSON, so the stored user comes back as an array, and the method must look the user up again; see [Reading the user](https://sesame.apps.wayne.edu/docs/guides/laravel.html#reading-the-user).

**Steps.**

1. Move the constraint and update:
   ```sh
   composer require waynestate/sesame:^0.5
   ```
2. If the app builds the `cas` driver by hand (raw PHP), pass the app's session as the seventh argument to `DriverFactory::make()`:
   ```php
   $driver = DriverFactory::make($config, $http, new Psr17Factory(), null, null, null, new NativeSession());
   ```
3. Only if the app must accept a ticket for a login it did not start (a link from the CAS login page), set `cas.require_pending_login` to `false` (env `SESAME_CAS_REQUIRE_PENDING_LOGIN`).

**How to verify.** Sign in through CAS the normal way (the app sends the browser to CAS, the browser returns with the ticket); the sign-in succeeds and the marker is spent. Then deliver a just-issued ticket from a browser profile that never started a sign-in: it is refused with `This sign-in was not started in this browser, or it took too long. Start again from the app.`, and no HTTP call reaches the CAS server. `tests/CasDriverTest.php` covers all of it under the frozen names `testLoginBinding*`.

## 0.4.0 (2026-11-03) [#](https://sesame.apps.wayne.edu/docs/upgrading.html#0-4-0-2026-11-03)

**Breaking.** The `gateway` driver now refuses a token whose `typ` header is `at+jwt` or `application/at+jwt`, so an OAuth2 access token cannot be replayed as a gateway assertion. A missing `typ` or `JWT` still works. This is a pre-1.0 minor: apps that pin `^0.3` stay on 0.3.x until they move their constraint to `^0.4`.

**Deprecated.** Nothing is deprecated in this release.

**Steps.**

1. Move the constraint and update:
   ```sh
   composer require waynestate/sesame:^0.4
   ```
2. If your app sends OAuth2 access tokens to a gateway endpoint, stop: those tokens are refused now by design. Route API calls through the `oauth2` driver instead.
3. Optional new pieces you can adopt now: `session_ref`, a per sign-in correlation id that ties the auth events of one sign-in together in the log; `Identity::isFromNewLogin()` and `Identity::usedLongTermToken()` for CAS; optional PSR-3 logging of authentication events (`sesame.log`, env `SESAME_LOG`, default `true`); `oauth2.require_at_jwt` (env `SESAME_OAUTH2_REQUIRE_AT_JWT`), off by default because Microsoft Entra v2 access tokens are typed `JWT`; and `gateway.public_keys`, a map of `kid` to public key for key rotation without a coordinated window.

**How to verify.** Run the gate:

```sh
composer ci
```

then sign in through the gateway with a normal assertion (missing `typ` or `JWT`) and confirm a replayed `at+jwt` token is refused.

## 0.3.0 (2026-10-30) [#](https://sesame.apps.wayne.edu/docs/upgrading.html#0-3-0-2026-10-30)

**Breaking.** The signed-in user is looked up again on every request when the app's resolver implements the new `RefreshesUser` interface, and a user who no longer exists signs the session out. Before, `Sesame::user()` returned the copy saved at sign-in, so a user whose role was removed kept it until the session ended. The wayne-cas `UserResolver` implements it (a plain find by primary key, never an import). Also fixed in this release: the wayne-cas `WayneAuthenticate` middleware used to send `/login` to itself forever, and resolving SESAME used to build the driver, which broke guests on http, artisan commands, queue workers and tests.

**Deprecated.** Nothing is deprecated in this release.

**Steps.**

1. Update the package:
   ```sh
   composer require waynestate/sesame:^0.3
   ```
2. If the app reads the user through `auth()->user()`, point the guard at the new `sesame` driver: set `auth.guards.web.driver` to `sesame` and the users provider to `eloquent`. A Laravel login, `onceUsingId()` or `actingAs()` still wins for the request.
3. Check the user model: it needs the exact method `public function getReadOnlyAttributes($persistedAttributes = []): array` (public, with the parameter), since the wayne-cas `WayneCasable` interface and `ReadOnlyAttributes` trait now agree on one signature.

**How to verify.** Sign in, then remove a user's role (or the account) while the session is live; the next request reflects the change, and a deleted user is signed out. `tests/Laravel/SesameGuardTest.php` and `tests/Laravel/ReadOnlyAttributesTest.php` cover the guard and the model shape.

## 0.2.2 (2026-10-29) [#](https://sesame.apps.wayne.edu/docs/upgrading.html#0-2-2-2026-10-29)

**Breaking.** The oidc driver's default roles claim is `wsu_roles`, the name Entra sends. Apps that relied on the old default must set `roles_claim` (and `claims`) to `wsuRoles` to keep the old name.

**Deprecated.** Nothing is deprecated in this release.

**Steps.**

1. Update the package:
   ```sh
   composer require waynestate/sesame:^0.2
   ```
2. If the app reads roles from the oidc identity under the old name, add `oidc.roles_claim` (env `SESAME_OIDC_ROLES_CLAIM`) set to `wsuRoles`, and the same for `oidc.claims` (env `SESAME_OIDC_CLAIMS`).

**How to verify.** Sign in with the `oidc` driver and read `$identity->attributes['wsu_roles']` (or the name you configured); the roles arrive under the claim you named.

## 0.2.1 (2026-10-29) [#](https://sesame.apps.wayne.edu/docs/upgrading.html#0-2-1-2026-10-29)

No breaks in this release: it adds the agent-ready site from Squire's kit, fixes the oauth2 peg on the site, writes project names as words except acronyms, fixes stale capability claims, and shows the oidc driver on the site. Upgrade with:

```sh
composer require waynestate/sesame:^0.2
```

## 0.2.0 (2026-10-29) [#](https://sesame.apps.wayne.edu/docs/upgrading.html#0-2-0-2026-10-29)

**Breaking.** Raw PHP: `sesame_logout()` is POST-only with a CSRF token. It runs only when the POST body's `sesame_logout_token` matches the session's token (new `sesame_logout_token()`, `Sesame::logoutToken()` and `Sesame::isLogoutToken()`); a GET answers 405 and a bad token 403, and neither touches the session. Apps must change a logout link to a POST form carrying the token. The Laravel `POST /logout` route stays in the `web` group and so under Laravel's CSRF check. Also changed: `ReturnTo` (every driver's login and logout return-to) now requires the service URL's scheme, host and effective port, and refuses a URL with a user name or password; before, the host alone was compared, so `https://app.example.test:8443/` passed for a service on 443. Plain http is accepted only for a localhost or 127.0.0.1 service URL. And `DriverFactory::make()` takes the app session as an optional seventh argument (the oidc driver needs it).

**Deprecated.** Nothing is deprecated in this release.

**Steps.**

1. Update the package:
   ```sh
   composer require waynestate/sesame:^0.2
   ```
2. In raw-PHP apps, replace the logout link with a POST form:
   ```php
   <form method="post" action="/logout.php">
     <input type="hidden" name="sesame_logout_token" value="<?= sesame_logout_token() ?>">
     <button>Sign out</button>
   </form>
   ```
3. If the app passes return-to addresses, make sure they match the service URL's scheme, host and port, and carry no user name or password.
4. If you use the new `oidc` driver, pass the app session as the seventh argument to `DriverFactory::make()`, and install `league/oauth2-client`.

**How to verify.** A GET to the logout endpoint answers 405 and leaves the session alone; a POST without the token answers 403; a POST with the token signs out. `tests/ReturnToTest.php` covers the tightened return-to rule.

## 0.1.3 (2026-10-29) [#](https://sesame.apps.wayne.edu/docs/upgrading.html#0-1-3-2026-10-29)

No breaks in this release: the four shared WSU values (`SESAME_CAS_BASE_URL`, `SESAME_GATEWAY_ISSUER`, `SESAME_OAUTH2_ISSUER`, `SESAME_OAUTH2_JWKS_URL`) now resolve through `Waynestate\Sesame\Support\Setting::get()` (the environment wins, and when it is empty the private `waynestate/playbook` package supplies the value, suggested, never required), and a missing routed setting now fails with `Missing required setting SESAME_.... Set it in the environment, or install waynestate/playbook (see the README).` instead of naming the config key. Upgrade with:

```sh
composer require waynestate/sesame:^0.1
```

## 0.1.2 (2026-10-29) [#](https://sesame.apps.wayne.edu/docs/upgrading.html#0-1-2-2026-10-29)

No breaks in this release: the CAS driver reads `serviceValidate` responses by namespace URI instead of prefix, so a body that binds the `cas:` prefix to a different namespace can no longer be read as a success, while a body that binds another prefix (or none) to the real CAS namespace keeps working. Upgrade with:

```sh
composer require waynestate/sesame:^0.1
```

## 0.1.1 (2026-10-29) [#](https://sesame.apps.wayne.edu/docs/upgrading.html#0-1-1-2026-10-29)

**Breaking.** A truthy `slo` (or `single_logout`) config key is now rejected with `InvalidConfig` at boot: the identity provider does not support single logout, so the setting is a mistake to fail on early rather than at the first logout. An app that sets it must remove the key or it will not boot.

**Deprecated.** Nothing is deprecated in this release.

**Steps.**

1. Update the package:
   ```sh
   composer require waynestate/sesame:^0.1
   ```
2. Remove any `slo` (or `single_logout`) key from the config.
3. New in this release, if you want them: step-up by authentication context (`sesame_require_context(string $id)`, the `sesame.context` Laravel middleware, `Identity::hasAuthContext(string $id)`), `cas.assume_mfa` (default `false`), the `oauth2` driver with its config keys, and `InvalidConfig` naming the key when `gateway.public_key`, `gateway.issuer` or `gateway.audience` is null or empty.

**How to verify.** Boot the app; it starts without `InvalidConfig`, and a context check fails closed when there is no user or no identity. `tests/Laravel/RequireAuthContextTest.php` covers the context check.

## 0.1.0 (2026-10-27) [#](https://sesame.apps.wayne.edu/docs/upgrading.html#0-1-0-2026-10-27)

First tagged release. There is nothing to upgrade from. Install with:

```sh
composer require waynestate/sesame
```

## Related [#](https://sesame.apps.wayne.edu/docs/upgrading.html#related)

- [Install](https://sesame.apps.wayne.edu/docs/install.html): the requirements and the one composer line.
- [Quick start](https://sesame.apps.wayne.edu/docs/guides/quick-start.html): a first sign-in after you upgrade.
- [Configuration](https://sesame.apps.wayne.edu/docs/reference/configuration.html): every `SESAME_*` setting, including the generated environment reference.
- [Troubleshooting](https://sesame.apps.wayne.edu/docs/troubleshooting.html): what to try when a sign-in fails.
