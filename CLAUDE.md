# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
yarn install        # install deps (runs `nuxt prepare` via postinstall)
yarn dev            # dev server on http://localhost:3000
yarn build          # production build
yarn generate       # static build
yarn preview        # preview the production build locally
```

There is no test suite, no linter and no typecheck script. `tsconfig.json` only extends the
generated `.nuxt/tsconfig.json`, so TypeScript checking depends on `nuxt prepare` having run.

## Architecture

Onelink is a Nuxt 3 link-in-bio tool with **no backend and no database**. The entire profile is
serialized into the URL, so the URL *is* the storage layer.

The flow is:

1. `pages/index.vue` — the editor. Holds one `data` ref whose shape is the whole profile. Passes
   slices of it to the `AppForm/*` components via `v-model:<field>` and renders a live
   `AppForm/Preview.vue`. Its **Publish** button calls `encodeData` and copies
   `${origin}/1?data=<base64>` to the clipboard.
2. `utils/transformer.js` — the only serialization boundary: `encodeData` (JSON → base64 via
   `js-base64`) and `decodeData` (base64 → JSON).
3. `pages/1.vue` — the public page. Reads `route.query.data`, decodes it, and hands the object to
   a template component. The route name `1` *is* the template id; adding a template means adding
   `pages/2.vue` + `components/Templates/<Name>.vue`.
4. `components/Templates/Simple.vue` — renders the decoded object. Reused verbatim by the editor's
   preview pane, so the preview and the published page are literally the same component.

### The short-key schema

Keys are deliberately single- or double-letter to keep the URL short. This map is an **implicit
contract** between the editor, the transformer and every template — changing a key breaks every
previously published link.

| Key    | Meaning                                                   | Key    | Meaning                                      |
| ------ | --------------------------------------------------------- | ------ | -------------------------------------------- |
| `n`  | name                                                      | `gh` | github                                       |
| `d`  | description                                               | `tg` | telegram                                     |
| `i`  | image URL                                                 | `l`  | linkedin                                     |
| `f`  | facebook                                                  | `e`  | email (rendered as `mailto:`)              |
| `t`  | twitter                                                   | `w`  | whatsapp (rendered as `https://wa.me/<w>`) |
| `ig` | instagram                                                 | `y`  | youtube                                      |
| `ls` | array of links, each `{ i: iconKey, l: label, u: url }` |        |                                              |

Known inconsistency: `Simple.vue` also reads `acc.m` (and renders the envelope icon for it), but
no form field ever writes `m`. It is dead.

### Conventions that matter

- **Nuxt auto-imports, path-prefixed.** `components/AppForm/Profile.vue` is used as
  `<app-form-profile>`, `components/Base/Loading.vue` as `<base-loading>`,
  `components/Templates/Simple.vue` as `<templates-simple>`. Never add manual imports for
  components, `ref`, or `computed`.
- Social fields use **individual `v-model:<name>` props**, not a single object, so adding one
  social network means editing four places: the `data` ref in `pages/index.vue`, the `v-model`
  binding there, `AppForm/SocialLinks.vue` (props + input block), and `Templates/Simple.vue`
  (icon block + the `allSocialLinksAreEmpty` computed).
- `AppForm/Links.vue` mutates `props.modelValue` in place (push/splice) and then re-emits it —
  this is intentional so `vuedraggable` can reorder the same array.
- Icon names are raw [Iconify](https://icones.js.org/) keys passed to `@nuxt/icon`'s `<icon>`, both
  in code and as user input in the Links form.
- Tailwind `darkMode: "media"` plus `@nuxtjs/color-mode` with `classSuffix: ''` are configured, but
  the UI is currently light-only — no `dark:` variants exist yet.
- `@nuxt/icon` must stay on **v1.x**; v2+ requires Nuxt 4 and silently disables itself on Nuxt 3.
- `vuedraggable` must stay on **^4.1.0**. Its `latest` npm tag is 2.24.3, which is the Vue 2 build —
  `yarn upgrade` or `npm i vuedraggable@latest` will break the Links form.
