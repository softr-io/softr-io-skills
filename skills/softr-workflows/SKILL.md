---
name: softr-workflows
description: >-
  Build, test and publish Softr Workflows from local files with the `softr workflows` commands of
  the Softr CLI (@softr/cli): one directory per workflow holding softr-workflows.jsonc and a real .js or
  .py file per Run custom code node, the init, add, push, test, outputs, verify, publish loop, and
  placeholders that reference other nodes' outputs. Use when the user wants to create, edit, test or
  publish a Softr workflow from the terminal or a repository, wants workflow logic as JavaScript or
  Python files, or mentions softr-workflows.jsonc or workflows in the Softr CLI. Load this before
  running any `softr workflows` command; the softr-cli skill covers install and login.
license: MIT
compatibility: >-
  Requires Node.js 22 or newer, network access to softr.io and a Softr account. The browser login
  needs a browser on the same machine; otherwise a personal API token from the Softr studio.
metadata:
  author: softr
  version: '0.6.4'
  homepage: https://docs.softr.io/softr-cli
  source: https://github.com/softr-io/softr-io-skills/tree/master/skills/softr-workflows
---

# Softr workflows from local files

`softr workflows` treats a [Softr workflow](https://docs.softr.io/workflows/workflows.md) like a small project: the
definition is a `softr-workflows.jsonc` file, every **Run custom code** node is a real `.js` or `.py` file next to it,
and the CLI moves both to and from the Softr workflows service. Most workflows built this way are a trigger plus a few
custom code nodes, with branches, filters, loops and waits between them.

> **CRITICAL**: Nothing runs locally. Every test and every execution happens in the Softr workflows service. The only
> way to learn what a node outputs is `softr workflows test <nodeId>`.
> **CRITICAL**: Never hand-write a placeholder such as `{outputs.x:::$.y}`. Test the upstream node first, then let
> `softr workflows placeholder <nodeId> <keys...>` build and check the token.
> **CRITICAL**: Never write a placeholder inside a code file. Map it under `inputs.inputData` in the config and read it
> from `inputData` in the code.
> **CRITICAL**: `push` saves a draft. Only `publish` enables the workflow. Never pass `--force` to `publish` without
> the user's explicit consent.

## When to use it, and when not

Use the CLI when the workflow's logic belongs in code files the user keeps, versions and reviews: enrichment and
scoring in JavaScript or Python, webhooks answered by code, schedules that call an API. It builds deterministically
from files, so it suits agents and repositories.

The CLI reaches every node type the service runs (see [Node types](#node-types)). For workflows made mostly of
third-party steps whose inputs are picked from the connected account (an Airtable base and table, a Slack channel), the
[Softr studio](https://docs.softr.io/workflows/workflows.md) or the
[Softr MCP server](https://docs.softr.io/mcp/workflows.md) is easier: they list those options, the CLI needs their ids.

## Preconditions

- A Softr account with access to a workspace where Workflows are available. The user must be able to open Workflows in
  the studio; the CLI has the same rights the user has, never more.
- Node.js 22 or newer on the machine that runs the CLI, and network access to `*.softr.io`.
- The commands only ever touch the workflows service and the studio API; nothing runs on the user's machine except the
  CLI itself.

## Before the loop

The `softr-cli` skill covers installing and updating the CLI, logging in, `--json` and the environment variables.
Without it: `npm install -g @softr/cli` (Node.js 22 or newer), then `softr login`, then `softr --version` to confirm.
Every workflow command sits under `softr workflows`; `softr workflows --help` lists them.

## Workflow directory

One directory holds exactly one workflow. The `softr-cli` skill shows how a project folder groups workflow and
database directories.

```text
lead-scoring/
  softr-workflows.jsonc      # the workflow: title, workspaceId, triggers, actions, paths, configuration, id
  actions/
    score.py                 # body of the CUSTOM_CODE node "score", wrapped in def main(inputData):
    notify.js                # body of the CUSTOM_CODE node "notify", wrapped in export default async function (inputData)
  .softr-workflows/          # CLI state: server version and draft, cached test outputs, JSON schema. Add to .gitignore
```

Conventions in `softr-workflows.jsonc`:

- Any string value `"@@/relative/path"` is replaced by that file's content on `push`. The file must be inside the
  workflow directory (symlinks included); the CLI refuses a reference that leads out of it. Every `CUSTOM_CODE` node's
  `inputs.code` is such a reference.
- `id` is the workflow on the server that `push` writes to. Only one directory pushes to a given `id`: never edit it
  and never push a copy of the directory. A new workflow starts with `init`.
- Node ids are readable slugs such as `score`. They must be unique and must not contain `:::`.
- `$schema` points at `.softr-workflows/schema.json`, which `pull` and `init` write. Editors validate and complete the
  file with it. The service stays the authority: `push` accepts incomplete drafts, `publish` validates everything.
- Comments and key order in the file survive `add`, `replace`, `remove` and `edit`.
- Change the keys of an existing node with `softr workflows edit <nodeId>`, not by rewriting the JSON:
  `--set inputs.limit=10` (a JSON value), `--set-text 'inputs.message={outputs.n2:::$.name}'` (a text as it is),
  `--unset inputs.old`, `--rename inputs.autoExpandsLinks=autoExpandLinks`. Paths read like
  `inputs.filter.conditions[0].rightSide`; quote a key with spaces: `inputs.fields["Due date"]`.
- Inputs may hold keys the service does not read: the studio keeps its own state there (hidden inputs, the values of
  another wait type). Never remove a key you did not add. `push`, `verify` and `edit` name a new unknown key, usually
  a typo, with the closest input name; fix it with `edit --rename` or `--unset`.

## The loop

1. **Start.** `softr workflows init "<title>"` creates the workflow on the server with a `WEBHOOK` trigger named
   `trigger` and the local directory. `--trigger <TYPE>` picks another trigger, `--workspace <id>` a workspace when the
   user has several, `--pin-to-app <id>` (default `SOFTR_PINNED_APP_ID`) pins the workflow to a Softr application of the
   same workspace so the app lists it. `softr workflows pin` / `unpin` (`--app <id>`, default `SOFTR_PINNED_APP_ID`;
   `--id <workflowId>`, default the directory's workflow) do the same for an existing one. `softr workflows list --app <id>`
   shows an app's workflows with their trigger types; with `--json` each workflow's `triggers` holds the trigger ids,
   the `triggerId` app code fires a workflow by. To work on an existing workflow: `softr workflows pull` lists them,
   `softr workflows pull <id>` downloads one.
2. **Add nodes.** `softr workflows add CUSTOM_CODE --id score --lang PYTHON --title "Score lead"` appends a node after
   the last one and creates `actions/score.py` with an empty function. `--after <nodeId>` places it elsewhere,
   `--in-loop <loopId>` inside a loop body. Any type the service runs works: `softr workflows spec --search <text>`
   finds one, `spec <TYPE>` shows the inputs of its newest version with their types, allowed values and defaults. A new
   node gets every input of its type, set to the default or null; fill the ones it needs. Node types that take integration ids (the Softr Tables triggers and `CALL_API` through `integrationId`, `CUSTOM_CODE` through its `integrations` list) get them from a connected integration. A type whose `integration` input holds the account with its owner (Gmail send email and create draft from 1.1.0) takes `{ "type": "WORKSPACE", "integrationId": "<id>" }`; a workflow always uses `WORKSPACE`. `softr integrations` lists the ids for the
   workflow's workspace, `--type SLACK` narrows the list. `replace <nodeId> <TYPE>` changes a node's type,
   `remove <nodeId>` deletes it with its paths.
3. **Write the code and its inputs.** Edit the function in `actions/<id>.js|py` (see
   [references/custom-code.md](references/custom-code.md)) and
   map what it needs under the node's `inputs.inputData` with `edit`, such as
   `softr workflows edit score --set-text 'inputs.inputData.email={outputs.trigger:::$.body.email}'`. Values are
   literals or placeholders.
4. **Push.** `softr workflows push` inlines the files and saves a new draft. It sends nothing when the files match the
   last sync and refuses when the server copy changed since then; read the message before choosing `pull --force`
   (take the server copy, local edits are lost) or `push --force` (overwrite the server).
5. **Test, upstream first.** `softr workflows test trigger` proposes recent trigger samples and saves one (`--sample
<n>` picks another; a webhook needs one real request first). `softr workflows test <nodeId>` runs one action
   against the saved samples of its predecessors. `softr workflows test --all` runs the trigger and then every action
   in execution order, skipping branches, filters and loops. Tests run against the server copy: the output names
   nodes whose local edits are not pushed.
6. **Look at the outputs.** `softr workflows outputs` shows which nodes are tested. `softr workflows outputs <nodeId>`
   lists the node's referenceable variables with types and examples. `softr workflows placeholder <nodeId> body
email` builds `{outputs.<nodeId>:::$.body.email}` and fails with the existing keys when the path is not in the test
   data. Paste the token into `inputData`, push and test the consuming node.
7. **Verify.** `softr workflows verify` prints one report: code files parse, local files match the server, the
   service accepts the definition for publishing, every node is tested on current data, every placeholder is backed
   by test data. Exit code 1 means something needs attention; fix it and run again. `--test-missing` first runs the
   tests that are missing.
8. **Publish.** `softr workflows publish` enables the latest version. It refuses unpushed edits and a changed server
   copy, and stops on validation problems the service reports. For untested or stale nodes it asks in a terminal and
   needs `--force` from a script. `unpublish` disables the workflow; `status` shows local, server and live state.
   Runs that are in progress continue on their version: after `publish` on the replaced version, after `unpublish`
   on any version. Pass `--stop-ongoing-runs` only when the user asks to stop them: it stops the runs that wait (a
   wait step, a retry, a user interaction, the serial queue) and reports how many.

The trigger's URL and the workflow in the studio are in the output of `push`, `init` and `status`.

## Placeholders

A placeholder references another node's output at run time. The forms the CLI builds and checks:

| Reference                                          | Meaning                                                                   |
| -------------------------------------------------- | ------------------------------------------------------------------------- |
| `{outputs.<nodeId>:::$.body.email}`                | A field of the node's output. A custom code result sits under `body`      |
| `{outputs.<nodeId>:::$.items[*].id}`               | Every element's field, an array                                           |
| `{loopActionGroup.<loopId>:::loopVariables.items}` | The current item inside a loop body; `placeholder <loopId> ...` builds it |

A node can reference only its predecessors, and the CLI can only type-check a path against saved test data. So the order
is always: test upstream, `placeholder`, edit `inputData`, push, test downstream. A placeholder as the whole value keeps
its JSON type; inside a longer string it becomes text.

## Node types

`spec` lists every node type the workflows service runs with its integration and newest version; `--search <text>` and
`--kind trigger|action` narrow the list. `spec <TYPE>` shows the inputs of the newest version (`--node-version` for an
older one) from the service's own schema, and an example node for the common ones (`WEBHOOK`, the schedules,
`CUSTOM_CODE`, `CALL_API`, `BRANCH`, `FILTER`, `LOOP_ACTION_GROUP`, `WAIT`). `.softr-workflows/schema.json` carries the
same schemas, so an editor checks the inputs while you type; `softr workflows schema <TYPE>` prints only the JSON schema
of one node of a type (`--node-version` for an older version). For what a type does, search the docs; the index for
agents is <https://docs.softr.io/llms.txt>, and every docs page is also served as `.md`.

### Upgrading a node

Publishing refuses a new node on an older version of its type; a node the workflow already had on that version may
stay. `softr workflows upgrade` moves nodes to the newest version. CUSTOM_CODE goes through its own migrations;
LOOP_ACTION_GROUP has none and is listed as "No automatic upgrade", to change by hand with `spec`. Every other type
keeps its inputs as they are; the output lists the inputs the newest version no longer reads, with their
values (`noLongerRead` in `--json`), and the inputs it newly reads (`added`). Where the newest version takes the
account in `integration` instead of `integrationId`, `upgrade` moves it there as a workspace account itself (`moved`). When it could not read the older
version's inputs (`inputsCompared: false`), it lists nothing: check every input of that node. Finish each such node
before you push:

1. Read what changed in the step's version history on docs.softr.io and in `spec <TYPE>`.
2. Move the value of each input no longer read into the new input that took over its meaning, if there is one, then
   remove the old input.
3. Fill the added inputs the node needs; leave out the ones whose default fits.
4. Remove only the inputs `upgrade` listed. Keep every other key, also one `spec` does not name: the studio keeps its
   own state in node inputs.
5. `push`, then `test` the node and the nodes that read its output.

## When something goes wrong

| Message or situation                           | What to do                                                                                            |
| ---------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `command not found: softr`, `No token stored`  | The `softr-cli` skill: install the CLI, `softr login`                                                 |
| `The server copy changed since your last sync` | Someone edited in the studio. Ask which side wins: `pull --force` or `push --force`                   |
| `not backed by test data`                      | Test the referenced node first, then rebuild the token with `placeholder`                             |
| `Code files that do not parse`                 | The file must hold exactly one function; the message names `file:line:col`                            |
| `verify` exits with 1                          | Read the `NOT` sections; fix, push, test, verify again                                                |
| `Nodes on an older version` in any output      | Run `softr workflows upgrade` (or `upgrade <nodeId>`), then finish the nodes as in "Upgrading a node" |
| `The service would reject publishing`          | A definition problem, not a test problem. Fix the config; `--force` never helps                       |
| A node reads something the code needs          | Map it in `inputData`; code has no other input                                                        |

## References

| Task                                            | File                                                   |
| ----------------------------------------------- | ------------------------------------------------------ |
| Write or fix the JavaScript or Python of a node | [references/custom-code.md](references/custom-code.md) |

Public documentation of Softr Workflows, also served as Markdown for agents (append `.md` to a page URL; index at
<https://docs.softr.io/llms.txt>): [Workflows](https://docs.softr.io/workflows/workflows.md),
[Trigger types](https://docs.softr.io/workflows/trigger-types.md),
[Advanced concepts](https://docs.softr.io/workflows/advanced-concepts.md) (Branch, Loop, Run custom code, Call API).
