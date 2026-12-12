---
title: "WSU values (Playbook) | SESAME docs"
description: "Five settings carry Wayne State's shared values: where the CAS server lives, and who signs the gateway and oauth2 assertions."
url: https://sesame.apps.wayne.edu/docs/guides/wsu-values.html
llms: https://sesame.apps.wayne.edu/llms.txt
generator: Squire agent-ready
---

# WSU values (Playbook) [#](https://sesame.apps.wayne.edu/docs/guides/wsu-values.html#wsu-values-playbook)

These five settings carry Wayne State's shared values. Set them in the environment, or let the private Playbook package supply them when the environment is empty, and a fresh app boots against the real services.

Open sesame, minus the incantation. Five settings carry Wayne State's shared values: where the CAS server lives, and who signs the gateway and oauth2 assertions.

| Setting | Config key | Meaning |
| --- | --- | --- |
| `SESAME_CAS_BASE_URL` | `cas.base_url` | The CAS server, an absolute https:// URL (`http://localhost` or `http://127.0.0.1` only in a local environment). |
| `SESAME_GATEWAY_ISSUER` | `gateway.issuer` | The `iss` claim the gateway assertion must carry. |
| `SESAME_GATEWAY_JWKS_FILE` | `gateway.jwks_file` | The path to the gateway's key set file (JWKS), read at boot. |
| `SESAME_OAUTH2_ISSUER` | `oauth2.issuer` | The `iss` claim the bearer token must carry. |
| `SESAME_OAUTH2_JWKS_URL` | `oauth2.jwks_url` | The URL of the issuer's key set. |

Set them in the environment, as with every other setting. When the environment is empty, the private [waynestate/playbook](https://git.wayne.edu/enterprise-apps/playbook) package supplies the university's values, so a fresh app boots against the real services without a `.env` full of addresses. The environment always wins: a set variable beats the playbook, and an empty one counts as unset.

The playbook is never required. It sits in `suggest`, not `require`, and SESAME runs fine without it, reading these five from the environment alone.

## Get Playbook with your own git.wayne.edu sign-in [#](https://sesame.apps.wayne.edu/docs/guides/wsu-values.html#get-playbook-with-your-own-git-wayne-edu-sign-in)

Playbook is private to Wayne State: it lives on git.wayne.edu as a private project and never goes to GitHub. Authenticate to git.wayne.edu first: your normal sign-in for the browser, or a personal access token of your own for the command lines. The scopes each token path needs:

| Path | Token scopes |
| --- | --- |
| curl, PowerShell | `read_api` (the repository files API) |
| Clone | `read_repository` |

Composer has no row: it signs in with your own git credentials, not a token. Then pick a path.

### Composer (a plain git repository) [#](https://sesame.apps.wayne.edu/docs/guides/wsu-values.html#composer-a-plain-git-repository)

Point Composer at the instance:

```json
{
    "repositories": [
        {
            "type": "git",
            "url": "https://git.wayne.edu/enterprise-apps/playbook.git"
        }
    ],
    "require": {
        "waynestate/playbook": "^0.3"
    }
}
```

No token and no `auth.json`: Composer clones the repository with your own git sign-in (an SSH key on your git.wayne.edu profile, or HTTPS through Git's credential manager).

Use a caret on a tag you trust, as above; never `*` or `dev-main`.

### curl (Linux and macOS) [#](https://sesame.apps.wayne.edu/docs/guides/wsu-values.html#curl-linux-and-macos)

```sh
curl --fail -H "PRIVATE-TOKEN: $GITLAB_TOKEN" \
    "https://git.wayne.edu/api/v4/projects/enterprise-apps%2Fplaybook/repository/files/playbook.env/raw?ref=main" \
    -o .env.playbook
```

A fetched `.env.playbook` is plain `KEY=value` lines to copy into the app's `.env` (gitignore it in your app).

### PowerShell (Windows) [#](https://sesame.apps.wayne.edu/docs/guides/wsu-values.html#powershell-windows)

```powershell
Invoke-WebRequest `
    -Headers @{ 'PRIVATE-TOKEN' = $env:GITLAB_TOKEN } `
    -Uri "https://git.wayne.edu/api/v4/projects/enterprise-apps%2Fplaybook/repository/files/playbook.env/raw?ref=main" `
    -OutFile .env.playbook
```

### Browser [#](https://sesame.apps.wayne.edu/docs/guides/wsu-values.html#browser)

Sign in at git.wayne.edu, open the repo, open `playbook.env`, copy it. This path is for a human checking a value, not for scripts.

### Clone [#](https://sesame.apps.wayne.edu/docs/guides/wsu-values.html#clone)

```sh
git clone https://git.wayne.edu/enterprise-apps/playbook.git
```

### In a CI pipeline [#](https://sesame.apps.wayne.edu/docs/guides/wsu-values.html#in-a-ci-pipeline)

An app that requires Playbook needs read access in CI too, or `composer install` stops at the private repository. There is one recipe: the job's own CI token as an http-basic login for git.wayne.edu, at the top level of the app's `.gitlab-ci.yml`:

```yaml
variables:
  # Playbook is private on git.wayne.edu: the job's own CI token is the password of an http-basic
  # login for git.wayne.edu, so Composer's git clone of the private Playbook package signs in with it.
  # Top level, so the included Preflight jobs get it too. No stored secret.
  COMPOSER_AUTH: '{"http-basic":{"git.wayne.edu":{"username":"gitlab-ci-token","password":"$CI_JOB_TOKEN"}}}'
```

The app's project must also be on Playbook's CI/CD job token allowlist; an owner of the Playbook project adds it. A package that only suggests Playbook never needs this: its CI installs without it.

Any token is your own; keep it out of the repo. Playbook is private, so on a 404 ask the Enterprise Applications team for read access.

## Use the values [#](https://sesame.apps.wayne.edu/docs/guides/wsu-values.html#use-the-values)

A fetched `.env.playbook` is plain `KEY=value` lines: copy the ones you need into your app's `.env` (or your Citadel environment). SESAME does not read `.env.playbook` itself.

The token is your own: `read_api` for curl, `read_repository` for clone and Composer.

Playbook is private on git.wayne.edu. If you get a 404, ask the Enterprise Applications team for read access.

Raw-PHP apps that build their config by hand can resolve a value the same way the Laravel config does:

```php
use Waynestate\Sesame\Support\Setting;

$baseUrl = Setting::get('SESAME_CAS_BASE_URL'); // env, then playbook, else null
```

## Related [#](https://sesame.apps.wayne.edu/docs/guides/wsu-values.html#related)

- [Which driver for my app?](https://sesame.apps.wayne.edu/docs/guides/which-driver.html)
- [Raw PHP](https://sesame.apps.wayne.edu/docs/guides/raw-php.html)
