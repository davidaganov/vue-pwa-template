# Vue PWA Template

**[Repository](https://github.com/davidaganov/vue-pwa-template)** | **[Docs](https://aganov.dev/en/docs/guides/templates/vue-pwa-template)**

Vue 3 + Vite **PWA** template source for [@davidaganov/stack](https://www.npmjs.com/package/@davidaganov/stack): offline-ready service worker flow, TypeScript, and optional Tailwind CSS, tact-ui, Pinia, i18n, and Vitest.

This repository is **generator source**, not a runnable app. Use the stack CLI to produce a project.

## Generate a project

```bash
npx @davidaganov/stack
```

Pick **Vue PWA Template**, then:

| Mode            | Description                                                                                                              |
| :-------------- | :----------------------------------------------------------------------------------------------------------------------- |
| **Empty**       | Minimal app from `template-empty/`                                                                                       |
| **Recommended** | Demo pages plus default optional modules                                                                                 |
| **Custom**      | Choose **Tailwind CSS**, **tact-ui**, **Pinia**, **i18n**, **Tests** independently; optionally skip demo (`--no-demo`) |

Optional modules: **Tailwind CSS**, **tact-ui** (requires Tailwind CSS v4), **Pinia**, **i18n**, **Tests**.

## Layout

| Path                   | Purpose                     |
| :--------------------- | :-------------------------- |
| `template-empty/`      | Bare Vue + Vite PWA project |
| `features/demo-pages/` | Demo routes and UI          |
| `features/<name>/`     | Optional modules            |

Requirements: Node.js **>= 22.12**

## License

MIT © [David Aganov](https://aganov.dev/en)
