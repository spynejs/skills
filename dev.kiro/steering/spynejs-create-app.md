---
inclusion: auto
name: spynejs-create-app
description: "Creates a new SpyneJS application with spyne-cli create-app, or with the create_app tool of the SpyneJS MCP server. Use when the user asks to start, scaffold or generate a SpyneJS application or site."
---

<!-- Generated from topics/spynejs-create-app.md by scripts/build.mjs. Edit the topic. -->

# Create a SpyneJS application

`spyne-cli create-app` copies a template into a new directory, makes a git repository in it and installs its dependencies. It needs Node 22.15 or later.

## Steps

1. Choose the design system. Ask the user when they have not said.

   | Design system | Command |
   |---|---|
   | The default application shell | `npx spyne-cli create-app <appName>` |
   | Material Design 3 | `npx spyne-cli create-app <appName> --material` |
   | The Carbon-based design | `npx spyne-cli create-app <appName> --carbon` |
   | Bootstrap 5 | `npx spyne-cli create-app <appName> --bootstrap` |

   With the SpyneJS MCP server connected, `list_design_systems` returns this list and `create_app` runs the command: give it `appName` and `designSystem`, and take the new directory from `project` in its result.

2. Run the command from the directory that is to hold the new application. `<appName>` is the name of the new directory. Installing takes a minute or more.

3. Read the new application's `AGENTS.md`, then `node_modules/@spynejs/grammar/AGENTS.md`, before writing any code in it.

4. `npm start` runs the development server.

## Options

- `--template starter` copies the starter template in place of the application shell. The design system flags apply to the shell only.
- `--no-install` skips installing dependencies, and `--no-git` skips making the git repository.
- `--json` prints the result as JSON. Every command runs from flags alone and never prompts when its input is not a terminal.

## A site from a description

`--prompt "<site description>"` sends the description to the SpyneJS generator, which returns the application with pages, routes, content and images written for it. It applies to the shell template, with or without a design system flag.

- Use it only when the user has asked for a site to be generated from a description. Otherwise create the application without it.
- The generator allows a few generations a day from one network, and one can take four minutes.
- A refusal or a reached limit is the answer. Report it to the user and do not run the command again to retry.
