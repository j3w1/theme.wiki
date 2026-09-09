# Explore the portal and Vue demo

The [design-system portal](https://j3w1.github.io/theme/) is the human entry point. It replaces the former long homepage; the [complete specification](https://j3w1.github.io/theme/reference/) remains a secondary reference with state matrices and detailed rules.

## Where to go

| Destination | Use it for |
| --- | --- |
| [Foundations](https://j3w1.github.io/theme/foundations/) | Identity, typography, spacing, surfaces and interaction rules |
| [Components](https://j3w1.github.io/theme/components/) | Component anatomy, variants, APIs, maintained examples and consumption routes |
| [Patterns](https://j3w1.github.io/theme/patterns/) | Composed workflows such as validation and recovery |
| [Tokens](https://j3w1.github.io/theme/tokens/) | Explore roles and their declared usage |
| [Implement](https://j3w1.github.io/theme/implement/) | Package, copy and mapping orientation |
| [Agents](https://j3w1.github.io/theme/agents/) | Select components and prepare a command/task kit |
| [Tools](https://j3w1.github.io/theme/tools/) | Workbench, forms, Figma bridge and other inspection tools |
| [Ports](https://j3w1.github.io/theme/ports/) | Declared host capabilities and honest support status |
| [Releases](https://j3w1.github.io/theme/releases/) | Release-oriented discovery and comparison |

Global command search uses the packaged command palette. Search for a destination or component, navigate the results with the keyboard, and select it. The search field fills the dialog below its label. Essential specification prose remains available without JavaScript; interactive demos and tools document their own JavaScript needs.

## Vue 3 JavaScript application

Open the [Vue demo](https://j3w1.github.io/theme/demo/). Its 31 navigation destinations include:

- Dashboards: analytics, CRM, commerce, academy and logistics.
- Records: products, orders, customers, users and invoices.
- Applications: email, chat, calendar and Kanban.
- Forms/system: basic and advanced forms, wizard, uploads, builder, charts, developer views and the component gallery.
- Pages: profile, settings, permissions, sign-in, recovery, pricing, help and error views.

The demo uses official components and a synthetic data set. It illustrates composition, navigation, forms, selection and local interactions. Save actions, accounts, messages and permissions are simulations; they are not a production backend, identity service or authorization policy. Reset restores demo state. Supply real business behavior in your application.

Use the demo to understand layouts and interactions, then obtain maintained code from the package or copy bundles. Do not scrape rendered HTML to reconstruct components or copy private/commercial reference-template source. The demo is independently authored.

## Run the demo from a pinned checkout

With Git and Node 24 installed:

```sh
git clone --branch v1.1.0 --depth 1 https://github.com/j3w1/theme.git j3w1-theme-example
cd j3w1-theme-example
npm ci
npm run ui:build
npm run dev --workspace @j3w1/demo
```

Open the local URL printed by Vite, respecting its `/theme/demo/` base. The workspace preparation step is part of that dev script. For a normal consumer app you only need the released package/copies; cloning the complete theme repository is optional.

Sources: [demo package](https://github.com/j3w1/theme/blob/v1.1.0/apps/demo/package.json), [navigation](https://github.com/j3w1/theme/blob/v1.1.0/apps/demo/src/navigation.js), [architecture](https://github.com/j3w1/theme/blob/v1.1.0/docs/ui-architecture.md).
