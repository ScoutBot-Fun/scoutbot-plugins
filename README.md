# ScoutBot.Fun community plugins

The directory of community plugins for the [ScoutBot.Fun](https://scoutbot.fun) desktop App. The App's 商店 › 社群 shelf reads `plugins.json` from this repo.

## How a plugin gets listed

1. Build your plugin and keep it in your own public GitHub repo. The App's terminal agent can help: run `sbf plugin context`.
2. Tag a release whose tag equals the `version` in your `manifest.json`.
3. Run `sbf plugin publish` in the plugin folder. It validates the plugin, prints a scorecard and opens a pull request here that adds or updates your entry in `plugins.json`.
4. A human reviews every pull request before it is merged. Nothing is listed unreviewed.

## What the App guarantees to users

- Plugins run in a sandbox with no network access and read-only data.
- An installed plugin stays disabled until the user reads its permissions and turns it on.
- Installs are pinned to the reviewed version and hash. There is no auto-update; a new version is a new pull request and a new review.

## Entry format

Each entry in `plugins.json`:

```json
{ "id": "my-board", "name": "My board", "author": "github-login", "repo": "https://github.com/owner/repo", "version": "0.1.0", "tag": "v0.1.0", "sha256": "<tarball sha256>", "minAppVersion": "0.2.0", "permissions": ["topic:portfolio"] }
```

### Translations

Translations live in `i18n.json`, keyed by entry id, then by `en`, `zh-Hant` or `zh-Hans`. Each value overrides `name`, `effects` and `prompt` for that language on scoutbot.fun/p/<id>; fields it omits fall back to the entry. Keep `skills.json` and `plugins.json` entries to their exact fields: the App rejects entries with extra keys.

```json
{ "my-board": { "en": { "name": "My board" } } }
```

## Removal

Open an issue to report a plugin that misbehaves. Reported versions can be removed from the directory.
