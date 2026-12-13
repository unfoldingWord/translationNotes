# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

translationNotes is a checking tool for translationCore. It lives as a git submodule at `src/tC_apps/translationNotes` in the translationCore repo, and the parent's `CLAUDE.md` covers the app as a whole. This repo holds almost no logic of its own:

- `index.js` is the whole tool: it calls `connectTool('translationNotes', {...})` from `tc-tool` with the `Api`, `Container` and `reducers` exported by `checking-tool-wrapper`. The UI, checking logic and Redux state live in `checking-tool-wrapper` (and `tc-ui-toolkit`), which are dependencies of the parent translationCore app. To change tool behavior, change those packages, not this repo.
- `src/locale/*.json` holds the tool's UI strings, one file per language.
- `translationWords` (sibling submodule) is the same wrapper with a different tool name. Its `index.js` differs only in the name, and its locale files have the same keys with tool-specific wording. A string change usually belongs in both tools.

## Locale paths

`index.js` picks `localeDir` by `NODE_ENV`: in production it is `static/tC_apps/translationNotes/src/locale` (the parent's `craco.config.js` copies `src/tC_apps` to `static/tC_apps`); in development it is `./src/tC_apps/translationNotes/src/locale`, relative to the translationCore root. Keep this folder layout if you move files.

## Editing locale strings

Edit only `src/locale/English-en_US.json`. Then, from the translationCore root, run `npm run locales:tn-copy-missing` to copy new keys into the other language files as English text (Crowdin translates them later; `crowdin.yml` maps the source file). The parent's `.claude/rules/locales.md` has the full steps. That script edits this submodule, so commit the locale changes here, and don't commit the `locale-check-*.log` file it writes in the parent root.

## Tests and lint

`npm test` runs `eslint ./index.js && jest`. The only test, `__tests__/index.test.js`, checks that the exported tool has the keys `name`, `api`, `tool_interface_version`, `container` and the name `translationNotes`. This repo has no `node_modules` checked out, and its `devDependencies` (`checking-tool-wrapper` 1.0.0, `tc-tool` 3.0.2, jest 24) are older than the versions the parent app uses, so `npm i` here is needed before `npm test`. The `.travis.yml` CI (Node 8) is legacy.

## Versioning and PRs

Bump `version` in `package.json` when releasing changes (recent commits do this with locale updates). PRs follow `.github/PULL_REQUEST_TEMPLATE.md`, whose test steps are run in the full translationCore app (import/load a project, open and switch tools).

## warnings

after running tests, the node_modules folder must be removed or hidden since this is a submodule.  Otherwise translationCore will crash at runtime.

