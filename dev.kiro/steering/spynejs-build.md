---
inclusion: auto
name: spynejs-build
description: "Writes or changes code in a SpyneJS application by the SpyneJS Grammar, the rules installed in the project as @spynejs/grammar. Use before adding or changing a page, view, channel, trait, route or template in a SpyneJS project."
---

<!-- Generated from topics/spynejs-build.md by scripts/build.mjs. Edit the topic. -->

# Write SpyneJS code under the Grammar

A SpyneJS application has the SpyneJS Grammar installed as `@spynejs/grammar`. It is the authoritative source for how the code is written. This file routes you to it and is not enough to write correct code from.

## Before writing or changing any file

1. Read the project's `AGENTS.md`, then `node_modules/@spynejs/grammar/AGENTS.md`. If `node_modules/@spynejs/grammar` is missing, run `npm install` first.
2. Identify the task's shape: `grammar/trees.md` routes any task to its cards.
3. Read the relevant cards, `grammar/cards/<op-id>.md`. Each carries the judgment and a worked example. Imitate the examples.
4. For a whole feature, find the matching record, `grammar/records/<record-id>.md`. Its recognition line says when it applies, and its composes list names every card to read.
5. If no card or record fits the task, say so before improvising, and propose the shape you intend.

The Grammar's paths are under `node_modules/@spynejs/grammar/`. `manifest.json` at the package root is the index: the version, `frameworkCompat`, and every file with its topic. If the project's SpyneJS version falls outside `frameworkCompat`, say so.

With the SpyneJS MCP server connected:

- `get_grammar` with no path returns the Grammar's `AGENTS.md` and the list of its files; with a path from that list it returns that file.
- `find_examples` searches the cards and records for a task or a term.
- `search_docs` searches the reference: the classes of the framework, with each method's signature, parameters and description.

## Where a task starts

| Request sounds like | Read first |
|---|---|
| page, section, screen | `grammar/records/create-a-page.md` |
| header, nav, menu, drawer, breadcrumb, tabs | `grammar/trees.md`, the navigation family |
| list and detail, product page, card grid | `grammar/records/master-detail.md` |
| form, validate, submit | `grammar/records/form-validate-submit.md` |
| modal, toast, confirm | `grammar/records/modal-open-close.md`, `grammar/records/toast-notification-system.md` |
| search as you type | `grammar/records/debounced-typeahead-search.md` |
| dark mode, settings that persist | `grammar/records/theme-or-mode-toggle.md`, `grammar/records/persist-settings-via-storage-channel.md` |
| integrate a library | `grammar/records/external-library-as-behavior-source.md` |
| loading states, skeletons | `grammar/records/skeleton-then-content.md`, `grammar/records/global-loading-indicator.md` |
| anything else | `grammar/trees.md` from the root |

In an application made from the application shell, all page content lives in `src/static/data/app.model.json` and the route tree lives in `config.channels.ROUTE` in `src/index.js`. Adding a page there is a data edit, not a new view class.

## After a change

Run the project's checks:

- `npm run test:grammar` confirms the installed Grammar and the project's agent files agree. It does not check code against the Grammar's rules.
- `npm run lint` runs ESLint.
- `npm run build` makes the production build.
- `npm test` runs the project's test suite.

With the SpyneJS MCP server connected, `run_checks` runs the first three and returns what each printed.

The framework's warnings are written only while `debug` is on, so read them under `npm start`, not in a build.

When the task is complete, state which record and cards you applied, by ID. If none fit, say NO-FIT and what you did instead.
