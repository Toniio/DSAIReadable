# DSAIReadable — an AI-readable design system

![DSAIReadable, an AI-readable design system: the name surrounded by chart, settings, sign-in and code components in the dark lyra theme](./.github/assets/cover.png)

> **React 19 · Next.js 16 · Tailwind CSS v4 · shadcn/ui (radix-lyra) · TypeScript 5**

A design system built to be **read and used by LLMs as well as by people**. Every component, every token and every composition rule is documented in a structured, machine-readable format that MCP agents and any AI code generator can consume.

---

## Why this project exists

Traditional design systems are written for people: documentation in a design tool, Storybook, Confluence. As soon as an LLM generates UI code, it produces raw values (`#432dd7`, `16px`), random icons (Lucide, Heroicons) and native HTML elements (`<button>`, `<div>`) instead of the design system's components.

**DSAIReadable** aims to make the design system **a first-class citizen for AI**:

- **An MCP server** exposes the whole design system as tools any agent can query (Copilot, Cursor, Claude).
- **A shadcn registry** distributes the components, the tokens and the guidelines: the source code is copied into the consuming project, not installed as an opaque dependency.
- **13-section Markdown specs** for every component, readable by people _and_ ingestible by LLMs.
- **A JSON inventory (`design-system.index.json`)** — the machine-readable source of truth for the state of the design system.
- **Token linters** wired into CI, so no raw value slips into generated code.

---

## How it is built

The project started from one observation: for an LLM to generate code that conforms to a design system, it has to receive the design system in a form it can _consume_, not just _read_.

### Approach

1. **Three-tier tokens (W3C DTCG)** — Primitive → Semantic → Component. Every visual value has a single source in `tokens/*.json`, exported as CSS custom properties.

2. **Structured component specs** — every component has a Markdown spec in 13 standard sections (`specs/components/`). The specs are readable in a design review and ingestible by the MCP server as context.

3. **An in-house MCP server** (`mcp-server/`) — a [Model Context Protocol](https://modelcontextprotocol.io/) server built with the official SDK. It exposes the full design system as tools AI agents can call: components, tokens, variants, design rules, page patterns, UX writing, data visualization.

4. **Distribution through a shadcn registry** — the repository itself is the distribution channel: the shadcn CLI copies the components' source, the CSS tokens and the guidelines into the consuming project. The agent therefore generates against code it can read and change.

5. **Validation CI** — GitHub Actions checks the DTCG naming of the tokens and the absence of raw values in components on every push and PR.

> The Figma integration layer (Code Connect, variable sync, component generation) has been removed from the repository. [`FIGMA_REINTEGRATION.md`](./FIGMA_REINTEGRATION.md) is the brief for rebuilding the Figma library from the code.

---

## Project structure

```
dsaireadable/
├── components/ui/              # The design system's 67 React components (customized shadcn/ui)
├── lib/                        # Shared modules: utils, cn, focus, ui-strings, overlay, surface, fonts
├── hooks/                      # Shared hooks (use-mobile)
├── styles/                     # globals.css: the @theme bridge from the tokens to Tailwind
├── tests/                      # Component tests: every spec example rendered in headless Chromium, with axe
├── evals/                      # The conformance harness: reference tasks, scoring, history of the scores
├── site/                       # The documentation site: foundations, components with a live playground, patterns
├── tokens/                     # Source of truth for the tokens (three-tier DTCG JSON)
│   ├── tokens.resolver.json    # DTCG resolver: the three tiers, then the four themes
│   ├── primitive.json          # Tier 1 — raw values (private)
│   ├── semantic.json           # Tier 2 — semantic tokens (public), lyra's light values
│   ├── semantic.dark.json      # Tier 2 — dark overrides
│   ├── semantic.nova.json      # Tier 2 — the nova brand's overrides
│   ├── semantic.nova.dark.json # Tier 2 — nova's dark overrides
│   └── component.json          # Tier 3 — shadcn/ui aliases (public)
├── tokens.css                  # Generated CSS custom properties — do not edit
├── specs/                      # The design system's Markdown documentation
│   ├── components/             # 67 component specs (13 sections each)
│   ├── foundations/            # Color, typography, spacing, motion, radius… specs
│   └── tokens/token-reference.md  # Reference of the 546 tokens (generated)
├── mcp-server/                 # MCP server @dsaireadable/mcp-server
│   ├── src/
│   │   ├── tools/              # MCP tools (ds-core, dataviz, ux-writing, admin)
│   │   ├── prompts/            # MCP prompts
│   │   ├── lib/                # Cache loading, dsaireadable_validate_screen and _validate_code, composition rules
│   │   └── context/            # generate.ts: builds the cache
│   └── context/                # Precompiled JSON files (the design system cache) — generated
├── packages/eslint-plugin/     # ESLint plugin @dsaireadable/eslint-plugin: the design system's rules for a project's own lint
├── skills/                     # Agent skill: dsaireadable-ui-guard
├── .changeset/                 # Pending changesets: the semver intent of each change
├── .claude-plugin/             # Claude Code plugin marketplace: the skill and the MCP server in one install
├── scripts/                    # Tooling: token, spec, index and registry generation and linting
├── registry/                   # Sources of the registry items that are not components
├── registry.json               # shadcn registry — generated
├── design-system.index.json    # Machine-readable inventory of the design system
├── design-system.schema.json   # JSON Schema that validates the index
├── shadcn-api.baseline.json    # The upstream shadcn/ui API the components are checked against — generated
└── llms.txt                    # Documentation map for agents (llms.txt format) — generated
```

---

## MCP server

The MCP server (`mcp-server/`) exposes the design system as tools AI agents can query.

### Getting started

The server runs on your machine, over stdio: nothing is hosted. A client starts
`@dsaireadable/mcp-server` with `npx`, with no clone:

```bash
npx -y @dsaireadable/mcp-server
```

It needs Node.js 20 or later. Claude Code:

```bash
claude mcp add dsaireadable -- npx -y @dsaireadable/mcp-server
```

Claude Desktop, in `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "dsaireadable": {
      "command": "npx",
      "args": ["-y", "@dsaireadable/mcp-server"]
    }
  }
}
```

To run your own changes, start the server from a clone:

```bash
cd mcp-server
npm run start          # stdio mode (Copilot CLI, Claude Desktop)
npm run start:http     # HTTP mode on :3100 (VS Code)
npm run generate-context  # regenerates the JSON files of the context/ cache
```

`generate-context` exits with **code 1** when a generator fails or when the
inventory (`design-system.index.json`) drifts from the files in `components/ui/`.
Its output is deterministic: two runs in a row produce no diff.

### HTTP mode configuration

The server only listens on the loopback interface and **validates the `Origin`
header** (a requirement of the MCP spec, against DNS rebinding attacks). A
request with an origin that is not allowed receives a `403`.

The server speaks MCP protocol revision **2026-07-28** and still serves
2025-era clients, over stdio and HTTP alike. HTTP mode is **stateless**: each
request is served on its own, no `Mcp-Session-Id` is issued, and `GET` or
`DELETE` on `/mcp` receives a `405`.

| Variable              | Default                                         | Role                                            |
| --------------------- | ----------------------------------------------- | ----------------------------------------------- |
| `MCP_HOST`            | `127.0.0.1`                                     | Listening interface. Only widen it deliberately |
| `PORT` / `MCP_PORT`   | `3100`                                          | Listening port                                  |
| `MCP_ALLOWED_ORIGINS` | `localhost` + `127.0.0.1` on the listening port | Comma-separated list of origins                 |

### Available tools

| Category       | Tools                                                                                                                                                                                                                                                                                                                                                                 |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **DS Core**    | `dsaireadable_get_design_system_overview`, `dsaireadable_get_components` (with the sizes each accepts), `dsaireadable_get_component_specs` (concise, or `detailed`: what a screen writes with it, its cva variants, sizes and composition rules), `dsaireadable_get_tokens`, `dsaireadable_get_typography`, `dsaireadable_get_icons`, `dsaireadable_get_design_rules` |
| **Lifecycle**  | `dsaireadable_get_deprecations` (the tokens and component exports to stop using, each with what replaces it), `dsaireadable_get_changelog` (one entry per change, by version or category)                                                                                                                                                                             |
| **Patterns**   | `dsaireadable_list_patterns` (the page patterns, by task and by UI concern), `dsaireadable_get_pattern` (one pattern: usage, structure, components, spacing, content, code example)                                                                                                                                                                                   |
| **Dataviz**    | `dsaireadable_get_dataviz_recommendation` (chart types for an objective), `dsaireadable_get_dataviz_specs` (a chart type's tokens, anatomy and library)                                                                                                                                                                                                               |
| **UX Writing** | `dsaireadable_get_ux_writing_rules` (voice and tone, default strings, overriding, language), `dsaireadable_get_glossary`, `dsaireadable_get_content_library`                                                                                                                                                                                                          |
| **Admin**      | `dsaireadable_get_stats` (component, token and spec counts), `dsaireadable_validate_screen` (checks generated code against the design system's rules, as text), `dsaireadable_validate_code` (lints and type-checks TSX with the ESLint plugin's rules)                                                                                                               |

Every tool is annotated as read-only (`readOnlyHint`, `openWorldHint: false`): a client does not need
to confirm its calls. Every tool declares an `outputSchema` and answers with `structuredContent` that
conforms to it, plus the same JSON, compact, as text. An argument outside a tool's input schema is a tool
execution error that names it. Lists and resources carry a one-hour, `public` cache hint (`ttlMs`,
`cacheScope`) for 2026-07-28 clients. Every tool name starts with `dsaireadable_`, so it stays distinct among the tools of other servers.
`dsaireadable_get_component_specs`, `dsaireadable_get_design_rules` and `dsaireadable_get_pattern` take
`response_format`: `concise` by default, `detailed` for what a screen needs to use the component or follow the rule; a component's whole
spec, with its anatomy, tokens and states, is the resource `ds://component/{name}/spec`.
`dsaireadable_get_components`, `dsaireadable_get_tokens` and `dsaireadable_get_changelog` paginate: `limit` (100 by default) and `cursor`, with a
`{ total, items, next_cursor }` response. No answer passes 40,000 characters, well under the 25,000 tokens Claude Code accepts
from one MCP result by default (`MAX_MCP_OUTPUT_TOKENS`): a page ends there before `limit`, a validation report past it lists
the issues that fit and counts the rest (`issues_not_listed`), and `dsaireadable_get_design_rules` `detailed` without a
category serves the foundation rules grouped by foundation, except the rules for UI text that `dsaireadable_get_ux_writing_rules` serves and those
of `radius` that the critical rules state, and names the components, whose rules a `category` returns.

### Resources

| URI                          | Content                                                                          |
| ---------------------------- | -------------------------------------------------------------------------------- |
| `ds://component/{name}/spec` | A component's full spec; all 67 are listed, and `{name}` autocompletes           |
| `ds://token/{path}`          | A semantic token (`ds://token/color.background.default`); `{path}` autocompletes |
| `ds://guidelines`            | Critical rules, foundation rules, composition rules                              |

### Your project's own patterns

Run inside a project that uses the design system, the server also reads
`design/patterns/*.md` from its working directory (or from the folder named by
`DSAIREADABLE_PROJECT_DIR`). A file there has the same nine sections as a file
of `specs/patterns/`, and `dsaireadable_list_patterns` and
`dsaireadable_get_pattern` serve it beside the design system's, with its own
`source`. When both define the same name, the project's wins. A file that does
not parse is an error that names it, not a pattern silently left out.

### Connecting from VS Code / Copilot

Add to `.vscode/mcp.json` or `~/.copilot/mcp-config.json`:

```json
{
  "mcpServers": {
    "dsaireadable": {
      "command": "npx",
      "args": ["-y", "@dsaireadable/mcp-server"]
    }
  }
}
```

From a clone, `"args": ["tsx", "./mcp-server/src/index.ts"]` runs the sources.

---

## ESLint plugin

`@dsaireadable/eslint-plugin` (`packages/eslint-plugin/`) gives a project's own lint
the design system's rules, so an agent, or a person, sees a violation where it
writes the code instead of in review. It is published with the server, at the
same version (`npm install -D @dsaireadable/eslint-plugin`); the MCP server's
`dsaireadable_validate_code` tool runs the same rules.

```js
// eslint.config.mjs
import dsaireadable from "@dsaireadable/eslint-plugin"

export default [...dsaireadable.configs.recommended]
```

| Rule                                          | Flags                                                                                                                                      |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `dsaireadable/no-native-interactive-elements` | `<button>`, `<input>`, `<select>`, `<textarea>`, `<label>`, `<table>`, `<dialog>` and `<a>` (outside a `Button` with `asChild`)            |
| `dsaireadable/no-external-ui-imports`         | Other icon kits, UI libraries and primitives imported directly (Radix, Base UI, MUI…), a component imported from outside `@/components/ui` |
| `dsaireadable/no-inline-svg`                  | An inline `<svg>`: icons come from `@phosphor-icons/react`                                                                                 |
| `dsaireadable/no-class-interpolation`         | A Tailwind class built by interpolation (`` `text-${tone}` ``): Tailwind never generates it                                                |
| `dsaireadable/no-raw-values`                  | Raw hex and color functions, arbitrary Tailwind values, the default palette, primitive tokens, `prefers-color-scheme`                      |
| `dsaireadable/no-text-role-in-stock-cn`       | A text role (`text-ui`…) passed to a `cn` imported from a module other than `@/lib/cn`, whose tailwind-merge can drop it                   |
| `dsaireadable/no-deprecated-imports`          | A component export the design system has deprecated (JSDoc `@deprecated`); the list is generated and empty until the first one             |
| `dsaireadable/no-deprecated-token`            | A token the design system has deprecated (`$deprecated`), by its CSS variable or its Tailwind class                                        |

`configs.core` holds those eight rules and reads the code alone. `configs.recommended`
adds the Tailwind half of the lockdown through `eslint-plugin-better-tailwindcss`: a class the real
stylesheet does not generate (`bg-red-500`, `p-13`) is an error, and a disabled state must read
`opacity-disabled`. Point `settings["better-tailwindcss"].entryPoint` at your stylesheet if it is not
`styles/globals.css`. Neither config lints `components/ui/`: what the registry installs there is the
design system's own code. If your own components live there, `dsaireadable.createConfig({ ignores })`
narrows the exclusion to the files the registry installed.

---

## Agent skills

One [Agent Skill](https://agentskills.io/specification), in [`skills/`](./skills/),
for any agent that loads it (Claude Code, Codex, Cursor, Copilot, Gemini CLI…):

| Skill                   | What it does                                                                                                                                                                                                             |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `dsaireadable-ui-guard` | Reviews a screen for basic UI and UX errors when asked to: a checklist in eight domains, then a `file:line — severity — rule — fix` review that ends in pass or fail. Each rule cites the spec or pattern that writes it |

Building and changing a screen needs no skill: the MCP server's instructions,
patterns and validation tools carry the workflow. 0.3.0 removed the
`dsaireadable-build` skill after the harness measured it against the server
alone, on new screens and on changes to existing ones: no gain in conformance,
and more input tokens per screen ([`evals/history/`](./evals/history/)).

The guard keeps only judgment: what a tool can check stays with the tools (the
ESLint plugin, `dsaireadable_validate_code`, axe). It never copies a limit
either: a rule names its source (`spec:Button`, `pattern:delete`,
`foundation:voice-and-tone`), and the agent reads the value there through the
MCP server, so the skill cannot drift from the specs. `npm run skills:validate`
checks the format and that every cited source exists.

```bash
# Any agent that reads skills/ from a repository
npx skills add Toniio/DSAIReadable#v0.5.0

# Claude Code: the skill and the MCP server in one plugin
claude plugin marketplace add Toniio/DSAIReadable
claude plugin install dsaireadable@dsaireadable
```

The plugin installs its skill from the release tag and starts the MCP server
with `npx`, pinned to the same release, so the skill and the tools it names
always agree. The `#vX.Y.Z` of `npx skills add` does the same for the first
command. The conformance harness measures a skill that builds or changes
screens, with and without it: `npm run evals -- --generator claude
--suite skills --skills all`. The UI guard runs only on request, so such a run
checks that installing it changes nothing ([`evals/README.md`](./evals/README.md#measuring-the-agent-skills)).

---

## Publishing identity

One name, adapted to the constraint of each channel. Any future publication
follows it — do not reintroduce a capitalized variant.

| Channel                | Identifier                               | Why this form                                                                           |
| ---------------------- | ---------------------------------------- | --------------------------------------------------------------------------------------- |
| GitHub repository      | `Toniio/DSAIReadable`                    | The project's original name; the only place where casing is free                        |
| shadcn registry        | `dsaireadable`                           | A registry name only allows alphanumerics, hyphens and underscores                      |
| A component's item     | `Toniio/DSAIReadable/<item>`             | The full GitHub address: a bare name would point to the official shadcn registry        |
| npm scope              | `@dsaireadable`                          | npm forbids capitals in a scope                                                         |
| MCP server npm package | `@dsaireadable/mcp-server`               | A client runs it with `npx -y @dsaireadable/mcp-server`, with no clone                  |
| ESLint plugin package  | `@dsaireadable/eslint-plugin`            | Published with the server, at the same version: the server pins it                      |
| Release tag            | `vX.Y.Z`                                 | One version for the tokens, components, registry, MCP server and ESLint plugin          |
| Documentation site     | `https://toniio.github.io/DSAIReadable/` | GitHub Pages serves a project site under `/<repository>/`; deployed at each release tag |

A release tag pins the item you name, not what it depends on:
`npx shadcn add Toniio/DSAIReadable/button#v0.1.0` reads `button` at the tag, but
the shared base item it depends on is read from the default branch, and pinning
that one too does not change it. That is how the shadcn CLI resolves an item's
dependencies, and `npm run release:test` checks it. To reproduce a release exactly,
commit what the CLI copied into your project
([CONTRIBUTING → Versioning and releases](./CONTRIBUTING.md#versioning-and-releases)).

The `@dsaireadable` scope is the `dsaireadable` organization on npm. The former
`@DSAIReadable` scope could not be published — it only survives in archived
documents, flagged as obsolete.

---

## Consuming the design system

The distribution channel is the **shadcn registry** carried by this public repository: there is no npm package to install for the components (the MCP server and the ESLint plugin are on npm). The `registry.json` at the root is enough — the CLI reads the repository directly, with no server and no per-component JSON to host.

What the consumer needs: a React + Tailwind CSS v4 project with a `components.json` (`npx shadcn@latest init`). The project's aliases are respected: the CLI rewrites the `@/…` imports to its own.

### Install

```bash
# A component — the base item (tokens, lockdown, dark mode, fonts, cn(), focus, labels, modal surfaces) comes along automatically
npx shadcn@latest add Toniio/DSAIReadable/button

# The design system's rules for the project's agents
npx shadcn@latest add Toniio/DSAIReadable/conventions

# The nova brand, opt-in: its tokens under .nova and its three fonts. Put the `nova` class on <html> to turn it on
npx shadcn@latest add Toniio/DSAIReadable/theme-nova
```

**Always the full address** `Toniio/DSAIReadable/<item>`: a bare name (`npx shadcn add button`) points to the official shadcn registry, and would replace the design system's component with its own.

Every npm dependency comes with the version range the component is written against (`react-day-picker@^9.14.0`), never "latest".

The CLI copies the source into the project, which then imports it locally:

```tsx
import { Button } from "@/components/ui/button"
import { Field, FieldLabel, FieldError } from "@/components/ui/field"
import { cn } from "@/lib/cn"
```

Tokens are not imported into TSX: the base item merges their CSS variables into the project's stylesheet, `@theme inline` bridge included. Classes are therefore written with the semantic names (`bg-primary`, `text-muted-foreground`, `rounded-control`).

### After install

The base item changes more than the project's components folder:

- **The stylesheet** (`tailwind.css` in `components.json`) receives the tokens (`:root`, `.dark`), the `@theme inline` bridge, `tw-animate-css` and `shadcn/tailwind.css` (animations, `data-open:` and the other state variants), the `z-modal`… utilities and a `@layer base` that sets `<html>` in `font-body`.
- **The lockdown**: every Tailwind default color, radius, shadow, spacing step and type style the design system does not redefine is reset to `initial`. `bg-red-500`, `shadow-2xs`, `p-13` or `text-7xl` then generate no CSS, in the consumer's project as in this repository. The spacing scale is Tailwind v3's (`p-2`, `gap-1.5`, `h-9`).
- **The fonts**: JetBrains Mono (`font-body`, `font-heading` and `font-mono`, the whole interface in lyra) and Geist (`font-sans`, `Kbd` keys) come as `registry:font` items. In a Next.js app, the CLI adds their `next/font/google` loaders to the root layout; elsewhere (Vite…), it installs `@fontsource-variable/jetbrains-mono` and `@fontsource-variable/geist` and imports them.
- **The nova brand changes nothing until it is on**: `theme-nova` only adds `.nova` blocks and the Lora, DM Sans and Geist Mono font items. Lyra's stylesheet names no nova font. Toggling the `nova` class on `<html>` is the application's job.
- **Dark mode is the `.dark` class on `<html>`** — never `prefers-color-scheme`. The `dark:` variant is declared; toggling the class is the application's job. With `next-themes`: `<ThemeProvider attribute="class" defaultTheme="system" enableSystem disableTransitionOnChange>`.

### Explore

```bash
npx shadcn@latest search Toniio/DSAIReadable -q card   # search
npx shadcn@latest view Toniio/DSAIReadable/card        # view an item and its source
npx shadcn@latest add Toniio/DSAIReadable/card --dry-run
```

The [documentation site](https://toniio.github.io/DSAIReadable/) browses the design system: the foundations, every component with a live playground (variants, sizes, forced states, light and dark, in either brand), the page patterns and the changes. It is rebuilt from the repository at each release tag, so it documents the published version.

Every component has its spec — props, variants, states, accessibility — in [`specs/components/`](./specs/components/). [`llms.txt`](./llms.txt) lists every spec with its role, the entry points and the machine-readable sources, in the [llms.txt](https://llmstxt.org/) format.

### With an agent

1. **The rules**: the `conventions` item drops the same file wherever each tool loads its rules on its own — `.cursor/rules/dsaireadable.mdc`, `.claude/rules/dsaireadable.md`, `.github/instructions/dsaireadable.instructions.md`. It overwrites no `AGENTS.md`. For a tool that only reads `AGENTS.md` (Codex…): add a line there that points to `.claude/rules/dsaireadable.md`.
2. **The catalog**: `npx shadcn@latest mcp init --client claude` (or `cursor`, `vscode`, `codex`, `opencode`) wires up shadcn's MCP server. It accepts the `Toniio/DSAIReadable` registry to search, browse and get the install command of an item; the rules above give the agent the address.
3. **The design system in detail** (specs, tokens, screen validation): the [repository's MCP server](#mcp-server), run locally.
4. **The review**: the [agent skill](#agent-skills) that reviews a screen for basic UI and UX errors on request.

### Versions

With no suffix, an item installs from `main`. `#<tag|full SHA>` pins **the requested item only**: its internal dependencies (`design-system`, another component) are still resolved on `main` — checked with CLI 4.21. The shadcn CLI resolves an item's dependencies on the default branch, and `npm run release:test` checks that limit.

### Guarantees

`registry.json` is **generated** — `npm run registry:build` derives it from the inventory, the specs and the actual imports. CI rejects a registry that is out of sync, an internal dependency written as a bare name and, above all, an **unusable** registry: `npm run registry:test-install` installs the 75 items in a blank app with non-standard aliases, type-checks it, then builds its stylesheet and checks what Tailwind emits: the lockdown holds, both fonts resolve to a declared `@font-face`, `dark:`, `sm:`, `data-open:` and `z-modal` compile. On a PR, it tests the registry built by the branch; after each merge, the published addresses.

---

## Tokens

Three-tier architecture in the [W3C DTCG](https://www.designtokens.org/TR/2025.10/format/) format (Format and Resolver Modules 2025.10, checked by Terrazzo):

```
tokens/tokens.resolver.json    → the three tiers, then the theme modifier (light by default, dark, nova-light, nova-dark)
tokens/primitive.json          → raw values (OKLCH ramps, rem, ms) — never referenced directly
tokens/semantic.json           → design decisions, lyra's light values
tokens/semantic.dark.json      → the dark values of the semantic tokens that change
tokens/semantic.nova.json      → what the nova brand changes
tokens/semantic.nova.dark.json → what nova's dark changes on top of those
tokens/component.json          → shadcn/ui aliases (--background, --primary, --ring…)
```

The tokens are exported as CSS custom properties in `tokens.css`.

### Brands

Two brands share one set of components. **Lyra** is the default: square corners, 12px component text, JetBrains Mono. **Nova** is the `nova` class on `<html>`, next to `dark`: stone neutrals, rounded corners from 4px to 14px, 14px component text, Lora for the page and DM Sans for headings. Only colors, typefaces, radii and text sizes differ, and both meet WCAG 2.2 AA. A component names a role (`rounded-surface`, `text-ui`) and the brand sets its value, so a class never needs a brand variant: [radius](./specs/foundations/radius.md), [typography](./specs/foundations/typography.md), [color](./specs/foundations/color.md#brands).

---

## Component specs

Every component has a spec in `specs/components/<component>.md`, in 13 sections:

> **Metadata** · **Role** · **Usage** · **Constraints** · **Dependencies** · **Anatomy** · **Tokens** · **Props / API** · **Variants** · **States** · **Accessibility** · **Code example** · **Cross-references**

**Variants** is generated from the code's `cva()` calls (`npm run specs:variants`), **Tokens** from its classes, resolved by Tailwind down to the semantic token (`npm run specs:tokens`), **Props / API** from its TypeScript exports, where only the descriptions are edited by hand (`npm run specs:api`), and **States** from its classes, grouped by the state their variants name, where only the descriptions are edited by hand too (`npm run specs:states`); `specs:validate` checks all four. The rules for choosing between sibling components (selection, surfaces, collections) live once in `composition_rules` and are copied into the **Usage** of the specs they concern (`npm run specs:choices`). Rules (**Constraints**, **Accessibility**…) are written **MUST** / **MUST NOT** with a threshold or an observable criterion, or **SHOULD** with its exception (**unless**); every **Constraints** line opens with one of these keywords, or with **Note** for a fact that imposes nothing; `specs:validate` rejects wording that leaves the decision to the reader ("avoid", "prefer", "if needed"…). **Accessibility** gives, in a fixed structure, the ARIA pattern, the role, the keys, the accessible-name requirement and the pitfalls — known defects included — against the WCAG 2.2 AA target.

The MCP server ingests these specs through `dsaireadable_get_component_specs`; they are the components' behavioral source of truth.

---

## Scripts and tooling

### Token validation

```bash
npm run tokens:palette       # Regenerates the OKLCH color ramps from the source colors of scripts/lib/palette.ts
npm run tokens:test-rebrand  # Regenerates the brand ramp from other source colors and replays every contrast pair
npm run tokens:lint-naming   # Checks the keys of the 3 tiers against the declarative grammar
npm run docs:tokens          # Regenerates token-reference.md + tokens.manifest.json
npm run tokens:lint-values   # Detects raw values in components
npm run tokens:lint-bridge   # Checks Tailwind's @theme bridge
npm run tokens:lint-monotonic # Every palette gets strictly darker as its step number goes up
npm run tokens:lint-chart     # Chart series: 3:1 on the backgrounds, pairwise distinct, color blindness included
npm run tokens:lint-lifecycle # Each token's active / reserved / deprecated status matches the code
npm run tokens-validate      # Every check in sequence (required before any commit)
```

- **`lint-token-naming.ts`** — checks the **3 tiers** against a declarative grammar: each foundation declares its allowed shapes, and each variable segment is resolved against a **closed enum** (states: `hover|active|focus|disabled|selected`) or an explicit numeric pattern. Adding a role or a state is therefore a deliberate change to the grammar table at the top of `scripts/lint-token-naming.ts`.
- **`lint-raw-values.ts`** — forbids any hex, rgb, px or ms in components. Exception: `// allow-raw: <reason>`.
- **`lint-theme-bridge.ts`** — checks that the `@theme` bridge in `styles/globals.css` stays aligned with the tokens.

### Development

```bash
npm run check        # Every CI check that needs no network or API key, in one call; prints only failures
npm run lint         # ESLint
npm run format       # Prettier (sorts Tailwind classes automatically)
npm run typecheck:all  # TypeScript: components, scripts, ESLint plugin, MCP server, site
npm run test:components  # Every spec example, and the foundations' complete modules, in headless Chromium: axe in the four themes, focus, keyboard
npm run evals:test   # The conformance harness scores its gold examples and the edit tasks' bases, with no model
npm run site:dev     # The documentation site: foundations, components with a live playground, patterns, changes, audits
npm run site:build && npm run site:test  # The built site, loaded in headless Chromium: axe, page errors and a focus indicator on every tab stop, light and dark, in both brands
```

---

## Non-negotiable conventions

- **Never a raw value** in a component — everything goes through a CSS token (`var(--color-*)`) or a Tailwind class mapped to a token.
- **Never a Primitive token directly** — only the Semantic (`tokens/semantic.json`) and Component (`tokens/component.json`) tiers are public.
- **`npm run tokens-validate` before every commit** — zero errors required to merge.
- **Phosphor icons only** — `@phosphor-icons/react`. No Lucide, no Heroicons.
- **Class-based dark mode and brand** — the `.dark` and `.nova` classes on `<html>`. No `prefers-color-scheme`.
- **WCAG 2.2 AA** — contrast (checked in all four themes), 24px minimum pointer targets (`size.target.min`), visible focus. APCA is reported as an advisory level only.
- **Read the spec** before writing or changing a component (`specs/components/<component>.md`).
- **Everything in American English** — code, comments, docs, specs and UI copy.

---

## Design tool

The integration layer with a design tool (Code Connect, variable sync,
programmatic component generation) has been removed from the repository to keep
the design system **code-first** and driven by AI agents only.

A Figma library is rebuilt from the code, not maintained beside it:
[`FIGMA_REINTEGRATION.md`](./FIGMA_REINTEGRATION.md) is the brief a Figma agent
follows — the variables of the four themes, the styles, the 67 components and
the checks — and it says where the spec of the removed layer is kept.

---

## License

[MIT](./LICENSE). The components are derived from shadcn/ui, also MIT: see [`NOTICE.md`](./NOTICE.md).
