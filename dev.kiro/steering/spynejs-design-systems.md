---
inclusion: auto
name: spynejs-design-systems
description: "Adds or changes a design system component in a SpyneJS application made in Material Design 3, the Carbon-based design or Bootstrap 5. Use when the user asks for a button, form control, dialog, table, tabs or another component in such an application."
---

<!-- Generated from topics/spynejs-design-systems.md by scripts/build.mjs. Edit the topic. -->

# Work with a SpyneJS design system

An application made with `--material`, `--carbon` or `--bootstrap` has its design system already in the repository, written as SpyneJS code. A component there is not something to import. It is plain markup with classes, drawn from `src/static/data/app.model.json`.

## Steps

1. Find which design system the application is on. Its `AGENTS.md` has a section for it: "Material Design", "The base, its themes and its packs" for the Carbon-based design, or "Bootstrap".
2. Read that section before adding or changing a component. It says what the application has, how an application asks for each thing, and where each is made.
3. Ask for a component the way the section says. Most are a key in `app.model.json` or a class on markup in a template.
4. Write the code by the Grammar. The `AGENTS.md` section says what there is and how to ask for it; the Grammar says how the code is written.
5. Run `npm run lint`, `npm test` and `npm run build`, and any check the section itself names.

With the SpyneJS MCP server connected, `list_design_systems` returns the design systems and `list_components` returns the components of one, with how an application asks for each.

## Sites the sections name

Where a design system has a site, the application's `AGENTS.md` names it and says what to read there. The Material Design 3 section names https://material.spynejs.com, where every component and feature has a page: `https://material.spynejs.com/llms.txt` is the index, and a page's Markdown is at its own address with `.md` added. Read a component's page before changing how it works.

Where a site and the repository differ, the repository is what the application has.
