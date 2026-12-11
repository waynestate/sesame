---
title: "SESAME: The way in."
description: "SESAME is Wayne State's sign-in library for PHP. It checks who someone is through CAS, OpenID Connect, SAML, an OAuth2 token or the Drawbridge gateway, and hands your app a verified identity. Your app keeps its own session. It works in raw PHP, Laravel with Blade, and Laravel with Inertia and Vue."
url: https://sesame.apps.wayne.edu/
llms: https://sesame.apps.wayne.edu/llms.txt
generator: Squire agent-ready
---

![SESAME logo: an arched door standing open, with a gold wedge of light between its leaves](https://sesame.apps.wayne.edu/brand/sesame-avatar-512.png)

Keys cut while you wait · `waynestate/sesame` 0.11.1

# SESAME

Single Entry, Sessions App-Managed Everywhere.

The way in. One lock, any key.

SESAME is the sign-in library for Wayne State's PHP apps. It checks who someone is and hands your app a verified identity. Your app keeps the session. Every driver ends in your app's `findOrImportUser(Identity)`, so moving from CAS to OpenID Connect is an `.env` change.

`$ composer require waynestate/sesame`

**Already included in [WELD](https://weld.apps.wayne.edu/) and in every [Sourdough](https://sourdough.apps.wayne.edu/) app.** Use SESAME on its own to add sign-in to an app you already have.

[Try a key](https://sesame.apps.wayne.edu/#keys) [Watch one get cut](https://sesame.apps.wayne.edu/#duplicator)

Service counter. Same door for every key.

The pegboard

## One blank per protocol

Each key on the board is a driver. All six are cut now. SAML is the newest, and it waits on its own hook until an app asks for it: opt-in, with no IdP picked for you. Pick one to see its `.env` line and what it checks. Whichever you pick, the door is the same: your app's `findOrImportUser(Identity)`.

.env

`SESAME_DRIVER=cas`

**cas:** CAS 2.0 by default. The CAS server sends the user back with a ticket; SESAME validates it once, then drops it from the address bar. The door opens.

The duplicator

## Swap the blank. Keep the door.

This is an app moving from `cas` to `gateway`, the move Citadel apps will make once Drawbridge is live. Until then, `cas` is the driver to use on Citadel. Scroll down and the machine copies the cut onto the new key.

A key duplicator copies the cut of a cas key onto a gateway blank. As it cuts, the config line SESAME_DRIVER=gateway is typed under the new key. The new key goes into the same door, the door opens, and ab1234 is in.

1. **Clamp a gateway blank.** It has a new head and no cut yet.
2. **Trace the cut.** The tracer follows the cas key while the cutter copies it onto the blank.
3. **The cut is one config line.** Set `SESAME_DRIVER=gateway`, then add the gateway's public key, issuer, audience and trusted proxies. You don't touch your code.
4. **Open sesame.** Your `findOrImportUser(Identity)` runs as before, and ab1234 is signed in.

Three doorways

## Same lock, any frame

SESAME works in raw PHP, in Laravel with Blade, and in Laravel with Inertia and Vue. The install line is the same for all three. What changes is how you wire it in.

Install Windows, macOS and Linux: the same line

`$ composer require waynestate/sesame`

Job 01

### Raw PHP

Your app owns the session, so you start it and HELMET sets the cookie flags. Set `session.gc_maxlifetime` to 7200, or PHP signs people out after 24 quiet minutes.

```
session_start();
// build $sesame (see the README), then:
sesame($sesame);
$user = sesame_login();
```

Protected pages call `sesame_user()`. Login and logout end the script after they redirect, so nothing below them runs. A script request from a guest gets a 401.

Job 02

### Laravel + Blade

Laravel finds the service provider by itself. Publish the config, then put `auth.sesame` on the routes that need a signed-in user.

```
php artisan vendor:publish --tag=sesame-config

Route::get('/dashboard', fn () => view('dashboard'))
    ->middleware('auth.sesame');
```

A guest is sent to `sesame.login`. A JSON request from a guest gets a 401.

Job 03

### Laravel + Inertia/Vue

It's the same Laravel adapter. The middleware runs on the server, so a guest never receives the Vue page.

```
Route::get('/vault', fn () => Inertia::render('Vault'))
    ->middleware(['auth.sesame', 'sesame.mfa']);
```

`sesame.mfa` also checks that the user's last MFA is recent enough: 8 hours unless you set another limit.

### No PHP on the machine?

Docker runs the tests on PHP 8.3, 8.4 and 8.5. Paste the lines as they are into PowerShell, bash or zsh.

```
docker run --rm -v "${PWD}:/app" -w /app composer:2 composer install --no-interaction
docker run --rm -v "${PWD}:/app" -w /app php:8.3-cli vendor/bin/phpunit
docker run --rm -v "${PWD}:/app" -w /app php:8.4-cli vendor/bin/phpunit
docker run --rm -v "${PWD}:/app" -w /app php:8.5-cli vendor/bin/phpunit
```

Work orders

## Have your agent cut it

Five prompts for whatever coding agent you use. Copy one, or open it in OpenCode, Claude Code, Codex or ChatGPT. Each one names the kind of app it's for and what the agent must leave alone, and every one tells it to ask you before it guesses.

### Get started with SESAME

Works out what kind of app you have and which driver it needs, then writes a plan. It changes nothing.

A prompt for your coding agent. Copy it as it stands:

```text
You are a coding agent helping a Wayne State University developer add sign-in to the PHP app in this folder with SESAME. SESAME is the auth library of WELD, the Wayne State application stack: it hands the app a verified identity and leaves the session to the app. Every driver (cas, gateway, oauth2, oidc, saml when an app opts in, and fake for local work) ends in the app's findOrImportUser(Identity), and switching driver is a config change.

Read first:
- https://sesame.apps.wayne.edu/llms.txt, the index of SESAME's pages, each one as Markdown. Fetch the pages you need; do not work from memory.
- This app's composer.json and composer.lock, its entry scripts or routes, and how it handles users and sessions today.
- ADVISOR, the stack's MCP server, if it is connected: read_project_docs for sesame, and list_stack_rules for the auth chapter. If it is not connected, say so and work from the pages. How to add it: https://advisor.apps.wayne.edu/llms.txt

Task:
1. Say which kind of app this is: raw PHP, Laravel with Blade, or Laravel with Inertia and Vue. If it uses wayne-cas today, say so: it moves straight to SESAME's own names, and Booster's cas-to-sesame hop does most of that.
2. Pick the driver: cas for browser sign-in against Academica, oidc for Entra sign-in, oauth2 for an API that takes bearer tokens, saml only when the app must use a SAML 2.0 IdP, gateway only behind the auth gateway. Say why.
3. List the settings that driver needs and where each value comes from: the environment, or the Playbook.
4. Write the plan as numbered steps, starting with `composer require waynestate/sesame`. Change nothing yet.

Constraints:
- The app owns the session. SESAME never opens one and never sets a cookie flag; never ask it to.
- Fail closed: no default user, no fallback login, no bare header trusted as an identity.
- The fake driver is for local work only; it refuses to boot in production.
- Playbook is private on git.wayne.edu. If you get a 404, ask the Enterprise Applications team for read access. SESAME runs without it, from the environment alone.
- Never put a secret, a token or a key in a committed file.
- Ask me before you guess, and before you touch anything that deploys.

Output: the app kind, the driver and why, a settings table (setting, where it comes from, value or ask), the plan, then your questions.
```

### Or pick your doorway

### SESAME in a raw PHP app

Sets up the config, the driver and a user resolver by hand, on your app's own session, with a logout that only accepts a POST.

A prompt for your coding agent. Copy it as it stands:

```text
You are a coding agent adding sign-in with SESAME to a raw PHP app (no framework) at Wayne State University. SESAME is the auth library of WELD, the Wayne State application stack.

Read first:
- https://sesame.apps.wayne.edu/llms.txt, then the README's Raw PHP section and the section for the driver this app needs.
- This app's composer.json, its front controller or entry scripts, and where it calls session_start().
- ADVISOR, the stack's MCP server, if it is connected: read_project_docs for sesame, and list_stack_rules with permutation raw-php for the auth rules. If it is not connected, say so and work from the pages.

Task:
1. Install with `composer require waynestate/sesame`.
2. Build Config, the driver from DriverFactory, a UserResolver whose findOrImportUser(Identity) returns this app's user, and NativeSession, as the README shows; then call sesame() once.
3. Sign in with sesame_login(), read the user on protected pages with sesame_user(), and sign out with a POST form that carries sesame_logout_token().
4. Show me each file you would change before you write it.

Constraints:
- Start the session yourself, before SESAME. Set session.gc_maxlifetime to at least SESAME's idle timeout (7200 for the default 120 minutes), or PHP ends sessions after 24 quiet minutes.
- Logout is POST only, with the token. Never make it a GET link.
- Read the CAS base URL and the other settings from the environment, or with Setting::get; never hard-code them.
- Ask me before you guess, and before you touch anything that deploys.

Output: the changes as a diff per file, then how to try it locally with the fake driver, then your questions.
```

### SESAME in a Laravel app with Blade

Publishes the config, writes a user resolver, puts auth.sesame on your routes and adds a sign-out form with a CSRF token.

A prompt for your coding agent. Copy it as it stands:

```text
You are a coding agent adding sign-in with SESAME to a Laravel app that renders its pages with Blade, at Wayne State University. SESAME is the auth library of WELD, the Wayne State application stack; its Laravel adapter is a discovered service provider that holds no rules of its own.

Read first:
- https://sesame.apps.wayne.edu/llms.txt, then the README's Laravel section and the section for the driver this app needs.
- This app's composer.json, config/, routes/web.php, its User model, .env.example and config/session.php.
- ADVISOR, the stack's MCP server, if it is connected: read_project_docs for sesame, and list_stack_rules with permutation laravel-blade for the auth rules. If it is not connected, say so and work from the pages.

Task:
1. Install with `composer require waynestate/sesame` and publish the config with `php artisan vendor:publish --tag=sesame-config`.
2. Write the user resolver class and name it in SESAME_USER_RESOLVER. Add every setting the driver needs to .env.example, with no real values.
3. Guard the app's routes with auth.sesame (and sesame.mfa where MFA is required), and give the layout a sign-out form that posts to /logout with @csrf.
4. Show me the whole diff before you write it.

Constraints:
- Keep the adapter's sesame.login route name, even if the app takes the routes over.
- The session store must be shared (database or redis), never local files.
- The cas and oauth2 drivers need a PSR-18 client: Guzzle if the app has it, or a bound client.
- Ask me before you guess, and before you touch migrations or anything that deploys.

Output: the diff, the .env.example lines, then your questions.
```

### SESAME in a Laravel app with Inertia and Vue

Uses the same adapter. Routes are guarded on the server, and Vue gets only the user fields it needs as a prop.

A prompt for your coding agent. Copy it as it stands:

```text
You are a coding agent adding sign-in with SESAME to a Laravel app with Inertia and Vue, at Wayne State University. SESAME is the auth library of WELD, the Wayne State application stack. The Laravel adapter guards routes on the server, so a page that needs a signed-in user is never sent to a guest.

Read first:
- https://sesame.apps.wayne.edu/llms.txt, then the README's Laravel section and the section for the driver this app needs.
- This app's composer.json, config/, routes/web.php, its User model, .env.example, and the Inertia middleware that shares props (often HandleInertiaRequests).
- ADVISOR, the stack's MCP server, if it is connected: read_project_docs for sesame, and list_stack_rules with permutation laravel-inertia-vue for the auth rules. If it is not connected, say so and work from the pages.

Task:
1. Install with `composer require waynestate/sesame` and publish the config with `php artisan vendor:publish --tag=sesame-config`.
2. Write the user resolver class and name it in SESAME_USER_RESOLVER. Add every setting the driver needs to .env.example, with no real values.
3. Guard the Inertia routes with auth.sesame (and sesame.mfa where MFA is required). Share only the user fields the Vue pages need, never the whole identity.
4. Sign out with a POST to /logout that carries Laravel's CSRF token. Check how this app's Inertia setup sends that token before you rely on it.
5. Show me the whole diff before you write it.

Constraints:
- Authorization lives on the server. A Vue component may hide a button; it never decides who gets in.
- Keep the adapter's sesame.login route name. The session store must be shared (database or redis).
- Ask me before you guess, and before you touch migrations, the build, or anything that deploys.

Output: the diff, the .env.example lines, then your questions.
```

### Move a Laravel app from wayne-cas to SESAME

No shim since 0.8.0: the old names go, SESAME's own come in, and the mapping table says which is which. The agent lists every wayne-cas part before it swaps one.

A prompt for your coding agent. Copy it as it stands:

```text
You are a coding agent moving a Laravel app at Wayne State University from wayne-cas to SESAME, the auth library of WELD, the Wayne State application stack. From 0.8.0 SESAME has no wayne-cas shim: the app moves straight to SESAME's own names.

Read first:
- https://sesame.apps.wayne.edu/llms.txt, then the README's Moving from wayne-cas section, its mapping table, and the ReadOnlyAttributes trait the Moving from wayne-cas guide prints.
- This app's composer.json, config/wayne-cas.php if there is one, the User model, the routes and middleware that use WayneAuthenticate, and every call to auth()->login().
- ADVISOR, the stack's MCP server, if it is connected: read_project_docs for sesame. If it is not connected, say so and work from the pages.

Task:
1. List every wayne-cas part the app uses, with the file and line, and the SESAME part that replaces it from the mapping table.
2. Plan the move. Say whether Booster's cas-to-sesame hop fits this app (it lands on the native names) or the move goes by hand. Either way the plan ends with: install with `composer require waynestate/sesame:^0.8`, set sesame.cas.base_url from wayne-cas.root, set user_resolver in config/sesame.php to \Waynestate\Sesame\Laravel\ModelUserResolver::class, drop WayneCasable from the User model, copy the ReadOnlyAttributes trait from the guide to app/Models/Concerns/ReadOnlyAttributes.php when the model used it, and put auth.sesame on the app's route groups where WayneAuthenticate or a wayne.cas alias was.
3. Say whether the app turns use2FA on. SESAME does not carry it: the app can require MFA with sesame.mfa, or leave 2FA to Duo at the IdP. Ask me which.
4. Change nothing yet.

Constraints:
- Keep the model's static findOrImportUser: ModelUserResolver calls it at sign-in, the way wayne-cas did.
- Require waynestate/sesame ^0.8. It has no Waynestate\Sesame\WayneCas namespace and no wayne.cas alias, so nothing may still name either. ModelUserResolver looks an Eloquent User up again on every request by itself, so write no resolver subclass or custom refreshUser() for that.
- auth.sesame sends a guest to the login route and answers JSON with a 401, not a 403. Say if a test or a client expects the old answer.
- Remove wayne-cas only after the app signs in through SESAME, never in the same step.
- Ask me before you guess, and before you touch anything that deploys.

Output: the parts table (wayne-cas part, file and line, SESAME part), the plan as numbered steps, then your questions.
```

The agent reads the same pages you do: [llms.txt](https://sesame.apps.wayne.edu/llms.txt) lists them, [llms-full.txt](https://sesame.apps.wayne.edu/llms-full.txt) holds them in one file, and this page has a [Markdown twin](https://sesame.apps.wayne.edu/index.md). Nothing here phones home. The buttons only copy text or open the tool you picked.

Posted by the door

## Shop rules

1. **The app owns the session.** SESAME never opens one and never sets a cookie flag: your settings win.
2. **A new session ID at login,** before anything is stored in it.
3. **Fail closed.** A non-200 answer from the CAS server, malformed XML or an empty user ends the login. There is no default user to fall back on.
4. **No bare headers.** The gateway driver trusts only a signed assertion that comes through a trusted proxy, and it refuses one it has seen before.
5. **The fake key stays home.** The fake driver refuses to boot in production.
6. **No default locks.** Required settings, like the CAS base URL, have no default. Your app only talks to a server you chose.
7. **MFA fails closed.** If there's no sign-in time or MFA method, or the MFA is too old, the request is denied.
8. **Logout shuts the door.** It takes a POST with a token, then sends `Cache-Control: no-store` and `Clear-Site-Data: "cache", "storage"` so the back button can't show a signed-in page.

[Every practice, with its sources](https://github.com/waynestate/sesame/blob/main/BEST_PRACTICES.md)

### Hours

- **Idle**: 120 min
- **Absolute**: 720 min
- **MFA good for**: 8 h

SESAME checks both session clocks each time `user()` is called. A stale session finds the door locked.

### Door count

The counter reads 427.

- success
- failed
- refused
- unavailable

Turn it on and SESAME counts each sign-in as `sesame_logins_total`, by driver and outcome, on HELMET's `/metrics`. It tallies turns of the key, never whose hand. [Counting sign-ins](https://sesame.apps.wayne.edu/docs/guides/metrics.html)

Before opening day

## Check the lock

In Laravel, SESAME rides on your app's own session, so `config/session.php` decides whether the door works. One `SameSite=Strict` and nobody gets in. `php artisan sesame:check` reads those settings and SESAME's own, prints one line for each, and exits 1 on any failure, so CI can run it before a deploy.

php artisan sesame:check

1. \[OK\] Driver: cas is configured.
2. \[OK\] User resolver: set.
3. \[OK\] Session driver: file.
4. \[OK\] Session cookie: HttpOnly.
5. \[OK\] Session cookie: SameSite=Lax.
6. \[OK\] Session cookie: Secure.
7. \[OK\] Session lifetime: 120 minutes, SESAME's idle timeout is 120.

7 ok, 0 warnings, 0 failures. exit 0

`--strict` fails on warnings too. Raw PHP apps hear from `NativeSession` instead, once per request, when the cookie lacks HttpOnly, Secure or a Lax SameSite, and a Strict one is named as the reason sign-in fails. [Check before a deploy, in the Laravel guide](https://sesame.apps.wayne.edu/docs/guides/laravel.html#check-before-a-deploy)

Cross-reference

## Re-key from wayne-cas

Moving a Laravel app off wayne-cas? Since 0.8.0 there's no shim to lean on: the old lock is gone, and the app moves straight to SESAME's own names, so this table is the work. Booster's `cas-to-sesame` hop does most of it for you; by hand, it starts with `composer require waynestate/sesame:^0.8`. Your model keeps its `findOrImportUser`, and `ModelUserResolver` looks an Eloquent user up again on every request, so a removed role or a deleted account shows up on the next click.

**wayne-cas names and the SESAME names that replace them**

| Old part (wayne-cas) | Fits (SESAME) |
| --- | --- |
| `wayne-cas.root` | `sesame.cas.base_url` |
| `auth.providers.users.model` | `auth.providers.users.model`, unchanged |
| the model's `WayneCasable` trait | the model keeps its static `findOrImportUser`; `config/sesame.php` sets `user_resolver` to `\Waynestate\Sesame\Laravel\ModelUserResolver::class` |
| read-only attributes | your app's own copy of the `ReadOnlyAttributes` trait in `app/Models/Concerns/ReadOnlyAttributes.php`, printed in the [Moving from wayne-cas](https://sesame.apps.wayne.edu/docs/guides/moving-from-wayne-cas.html) guide |
| `WayneAuthenticate` middleware | `auth.sesame` on the app's route groups (a guest goes to login; JSON gets a 401, not a 403) |
| `auth()->user()` through the `wayneCas` guard | `auth()->user()` with the guard pointed at `sesame`, or `app(Sesame::class)->user()` |
| `use2FA` | not carried; require MFA with `sesame.mfa`, or leave 2FA to Duo at the IdP |

On the key ring

## SESAME in WELD

SESAME is one part of Wayne State's app stack. Here's where it sits in a signed-in request on Citadel, followed by the rest of the stack.

1. [**Drawbridge**](https://drawbridge.apps.wayne.edu/) signs the assertion at the edge, once it's live
2. **SESAME** checks it and gives your app an identity
3. [**HELMET**](https://helmet.apps.wayne.edu/) hardens the session cookie
4. [**WayneUI**](https://wayneui.apps.wayne.edu/) renders the signed-in page

- [WayneUI](https://wayneui.apps.wayne.edu/)Wayne State's design system
- [CREED](https://creed.apps.wayne.edu/)the written standards
- [PROCTOR](https://proctor.apps.wayne.edu/)checks an app against them
- [Preflight](https://preflight.apps.wayne.edu/)GitLab CI components
- SESAMEsigns the user in · you are here
- [HELMET](https://helmet.apps.wayne.edu/)headers and hardening
- [Pinstripe](https://pinstripe.apps.wayne.edu/)code style presets
- [Sourdough](https://sourdough.apps.wayne.edu/)starts an app in any of the five shapes
- [WELD](https://weld.apps.wayne.edu/)Laravel and Vue, stack installed
- [Drawbridge](https://drawbridge.apps.wayne.edu/)the Citadel sign-in gateway, not live yet
- [Squire](https://squire.apps.wayne.edu/)the Citadel deploy kit
- [Parity](https://parity.apps.wayne.edu/)Citadel on your computer
- [PEREGRINE](https://peregrine.apps.wayne.edu/)plain Markdown in, accessible PDF out
- [Rollcall](https://rollcall.apps.wayne.edu/)every app answers “present”
- [ADVISOR](https://advisor.apps.wayne.edu/)the stack's MCP server
- [Booster](https://booster.apps.wayne.edu/)upgrades PHP and Laravel
