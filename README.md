<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/congo-logo-white.svg">
    <img src="./assets/congo-logo-black.svg" alt="Congo" width="208">
  </picture>
</p>

# Congo Toolkit

**Make your AI build smarter with Congo.**

Open-source skills that help your coding agent intelligently use Congo’s library of app clones, UI templates, and design references to build, extend, and explore software.

Congo gives your AI more than a collection of resources. It teaches your agent how to make use of them.

If you’re building from a Congo template, your AI understands what you already have and looks for ways to reuse it. If your project needs something new, it can search the rest of the library for a suitable starting point. If you’re exploring an idea, it can use existing app clones to help you figure out what to build.

The goal isn’t to make your AI follow a rigid process. It’s to give it the context and tools to make better decisions while doing the work you’ve asked for.

Your AI does the building. Congo helps it make better use of what’s available.

## What can you do with Congo?

### Build with Congo

Create new applications, pages, and features using Congo’s app clones, UI templates, and design references.

Your coding agent can search for relevant resources, inspect their screenshots, and use their patterns to guide implementation. With source access, it can retrieve and adapt the actual code.

For example:

> Build me a property management platform. Use Congo to find a good starting point.

Your agent can explore suitable templates and screens, choose an approach, and adapt it to the product you’re building.

### Extend your existing applications

Already building from a Congo template? Your AI should know what it has to work with.

For example:

> Add a skills management page to my existing app.

Instead of immediately creating something from scratch, your agent examines the current project and its existing screens and components.

If the project started from a Congo template, it can look for other suitable screens from that same template first.

If those aren’t a good fit, it can search other Congo apps for a screen or component that serves the same purpose.

The selected implementation is then adapted to your app’s existing design, navigation, and functionality.

**Use what you have. Find what you need. Adapt it to your project.**

### Combine the best parts with Frankenstein

Some requests are bigger than any single app.

For example:

> Turn this into a client portal: projects on a board like Linear’s, with proposals, contracts and invoices like HoneyBook’s.

Your agent searches for each part of the request across every app in Congo, picks the versions that work best together, and combines them into one product with one look, one navigation and shared data.

When there’s a real choice to make, it shows you the options in the chat, with a link to each screen.

You can also browse the library yourself in Explore and select references for your agent to use.

### Discover what to build with Brainstorm

Congo can also help you explore business and product opportunities based on the apps in its library.

For example:

> Look through Congo and find some opportunities to build specialized versions of these apps.

Or:

> Explore what I could build from the Shopify-inspired template.

Your agent can examine the available app clones, research their markets, and identify opportunities to adapt their functionality for different industries, audiences, or use cases.

Explore competing products, brainstorm differentiated ideas, and identify which Congo resources could help you build them.

### Make it work with Wire

A finished interface still needs to save data, sign people in and take payments.

For example:

> My contact form doesn’t do anything. Make it actually save submissions.

Your agent reads the project, asks a few questions with a recommended answer for each, then connects the app to your own accounts and services and tests that every feature works.

---

## The skills

Congo Toolkit includes one main skill, Congo, with three commands: Frankenstein, Brainstorm and Wire. Your agent uses them on its own when a request calls for them, and each command also has a shortcut you can type.

### Congo

**Build, extend, and adapt with Congo’s library.**

The main Congo skill helps your AI understand and use the resources available to it.

It guides your agent to:

- Recognize and reuse existing screens, components, and patterns in your project.
- Prioritize the original template’s resources when extending a Congo-based application.
- Search the broader library when the current project needs something it doesn’t have.
- Inspect app clones and UI references to find suitable starting points.
- Adapt screens, components, and source code to fit your application’s requirements.
- Combine references from different applications when useful.
- Preserve the project’s existing design language and functionality.
- Show real alternatives in the chat, with a link to each screen, when there’s a choice to make.

The skill can be useful for new applications, feature development, redesigns, and everyday frontend work.

[View the Congo skill](packages/cli/skills/congo/SKILL.md)

### Frankenstein

**Build from the best parts of several apps.**

Frankenstein helps your AI build a request no single app covers, from the best parts of several. It can:

- Search for each part of the request across every app in the library.
- Choose parts that work well together, not just the best part for each job.
- Take a whole screen, one component or a single interaction, at whatever size the work needs.
- Make the parts one product: one look, one navigation, one name for each thing, and shared data.
- Test the combined result from start to finish.

Shortcut: `/congo-frankenstein` · [View Frankenstein](packages/cli/skills/congo/reference/frankenstein.md)

### Brainstorm

**Turn existing app clones into new product opportunities.**

Brainstorm helps your AI explore what’s possible to build from the applications in the Congo library.

It can:

- Explore the catalog for potential business ideas.
- Research existing products, competitors, and customer problems.
- Identify underserved markets and specialized use cases.
- Brainstorm alternative products based on existing templates.
- Research the real companies behind Congo’s apps to find angles a competing product could take.
- Connect an idea to the Congo templates and screens that could help build it.

When you’re ready to start building, Brainstorm carries the selected concept into the build.

Shortcut: `/congo-brainstorm` · [View Brainstorm](packages/cli/skills/congo/reference/brainstorm.md)

### Wire

**Make an interface actually work.**

Wire helps your AI turn a frontend into a working app with your own accounts. It can:

- Read the project and find what is only for show.
- Ask a few questions, with a recommended answer for each.
- Connect data, sign-in, payments and other services using your own accounts.
- Write a short spec for your approval before wiring a whole app.
- Follow each service’s public documentation and test every feature.

Shortcut: `/congo-wire` · [View Wire](packages/cli/skills/congo/reference/wire.md)

## Getting started

Congo works with Claude Code, Codex, and Cursor.

Requires Node.js 22.20.0 or newer.

Install the skills:

```sh
npx gocongo@latest skills
```

You can use `--claude`, `--codex`, or `--cursor` to install for a specific coding agent, or `--all` for all three.

Start a new conversation in your coding agent after installation.

Try asking:

> Build me a CRM dashboard using Congo.

> Add a new page that matches the template I’m already using.

> Show me some Congo references for a skills marketplace.

> Find business opportunities using the app clones in Congo.

The skills are designed to be recognized for relevant requests by compatible coding agents, although automatic activation depends on the agent. You can also invoke them directly with `/congo`, or open a command with `/congo-frankenstein`, `/congo-brainstorm` or `/congo-wire`.

## Explore

Congo Toolkit includes a local workspace for browsing the library.

Open it with:

```sh
npx gocongo@latest workspace
```

Explore provides access to Congo’s catalog of app clones, screens, screenshots, and previews.

Browse the library, select resources, and let your agent know when you want to use them.

Your AI conversation stays in Claude Code, Codex, or Cursor.

## Free to use. Source when you need it.

Congo Toolkit’s skills and local workspace are open source.

Searching the library, browsing app clones, and using screenshot references are free.

Your coding agent can use those references with your existing project and its own coding capabilities.

If you want to use the actual source code from Congo’s UI templates and app clones, the Congo Library subscription provides authorized access to available source packages and templates.

**Congo Library: $29.99/month.**

[Explore Congo](https://gocongo.ai/websites) · [View pricing](https://gocongo.ai/pricing)

## Development

Clone this repository and run:

```sh
npm ci
npm run typecheck
npm run build
npm run skills -- --codex
npm run workspace
```

The skills are located in `packages/cli/skills/`.

The local workspace interface is in `packages/cli/workspace-ui/`, with CLI and workspace server code in `scripts/`.

See the [CLI guide](packages/cli/README.md) for additional commands and development details.

## License

Congo Toolkit is available under the [MIT License](LICENSE).

Bundled dependencies and fonts retain their respective [notices](packages/cli/workspace-ui/notices). The hosted Congo catalog, screenshots, and downloadable app source remain subject to their applicable terms.
