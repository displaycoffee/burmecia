# Burmecia - version 4.0.0

React-based template to create projects. It is not very "pretty" and contains very basic styles so that the template may be used as a boilerplate to create something better. [Preview here.](https://burmecia.display.coffee)

This is named after a city in the game Final Fantasy IX -- the "Realm of Eternal Rain" and home to the character Freya.

### dist

- JavaScript and styles are bundled from `src` using `npm run build` and compiled here.

### public

- Static assets are stored here and copied into `dist` after running `npm run build`.
- Favicons are loaded into the root of this directory, mostly so `favicon.ico` displays in the browser.
- `manifest.json` is automatically generated with `burmecia public`.

### Build scripts

The build scripts come from [`@displaycoffee/burmecia`](https://www.npmjs.com/package/@displaycoffee/burmecia), and are run through the `generate:*` commands in `package.json`.

- **burmecia src** - Builds `src/index.html` (the `head` element and `body` targets) from `src/_core/data` and `src/_core/tokens`.
- **burmecia dist** - Formats the HTML from `src` and re-organizes scripts and link tags in `dist/index.html`.
- **burmecia public** - Builds `public/manifest.json`.
- **burmecia sitemap** - Generates `vite.sitemap.js` from the routes in `src/components/navigation/scripts/navigation.ts`.
- **burmecia tokens** - Runs `tokens-generate` from `@displaycoffee/common`, which compiles all tokens from `src/_core/tokens` into `src/_core/styles/_root.scss` (CSS custom properties, including dark mode), `src/_core/styles/_theme.scss` (Sass variables), and `src/_core/tokens/theme.json` (resolved values for scripts).
- **tokensWatch** - A dev-only Vite plugin (in `vite.utils.js`) that re-runs `tokens-generate` whenever a token file in `src/_core/tokens` changes.

### src

- Dev environment is started with `npm run dev`.
- Imports from `src` use the `@/` alias (e.g. `@/components/forms/Forms`), set in `tsconfig.json` and read by Vite with `resolve.tsconfigPaths`. Same-folder imports stay relative (`./scripts/...`).
- Organized directories into folders as: `components` (shared elements), `context` (context providers), `layout` (layout elements), `routes` (pages), and `targets` (entry points injected into `src/index.html`, like `index` and `portal`).
- `_core` directory holds functions, data, tokens, and styles used throughout the app.
    - **data** - These scripts read `src/_core/tokens/theme.json` (and `package.json` for `site.ts`) and shape it for the app and build scripts. `targets.ts` can be updated to change the injection elements in `src/index.html`. Since the Node scripts import these files too, they can only import JSON, plain JS packages (like the `@displaycoffee/burmecia/tokens` helpers), or use `import type`, and they must use relative paths: Node doesn't understand the `@/` alias.
    - **scripts** - Helper functions, hooks, variables, and global TypeScript definitions are here.
    - **styles** - `_root.scss` and `_theme.scss` are generated from tokens. If you edit these, the changes will be removed later when generation happens again. Sass helper mixins and functions come from [`@displaycoffee/burmecia`](https://www.npmjs.com/package/@displaycoffee/burmecia) (forwarded from [`@displaycoffee/common`](https://www.npmjs.com/package/@displaycoffee/common)), e.g. `@use 'pkg:@displaycoffee/burmecia/mixins';` (`pkg:` URLs work through `NodePackageImporter` in `vite.config.js`). `src` is a Sass load path (`css.preprocessorOptions.scss.loadPaths` in `vite.config.js`), so project styles are imported without relative paths, e.g. `@use '_core/styles/_theme';`.
    - **tokens** - The place to customize design tokens.
        - Exclude from `scss` files by adding `"$extensions": { "sass": false }`.
        - Add as a static variable in `scss` files by adding `"$extensions": { "static": true }`. The `breakpoint`, `font`, and `spacing` tokens are static by default, so they stay plain Sass values and are left out of `:root`.
        - Customize a value for dark mode by using `"$extensions": { "dark": "#ffffff" }`. This only applies to tokens that end up in `:root`.
        - Themes are set in `settings.json`. `setting.theme.default` is the theme `$value` is written for (`light` or `dark`). For a dark-first project, set it to `dark` and use `"$extensions": { "light": "#ffffff" }` instead. Set `setting.theme.system` to `false` if only the theme toggle should switch themes, not the OS setting.
        - Set a value to `false` to leave it unset (`$name: null` in Sass, so declarations using it are skipped). The build fails if another token references an unset token.

### other

- **package.json** - Check out the `scripts` section for all the commands. `npm run dev` and `npm run build` are going to be the main scripts, along with `npm run lint` and `npm run format`. The `displayName` prop sets the `title` tag, `og:title`, `og:site_name`, and the manifest `short_name`. The `description` and `homepage` props set the meta description and site URL.
- **vite.config.js** - Main Vite config file.
- **vite.sitemap.js** - Generated by `burmecia sitemap`, so don't edit it directly. Vite uses it to build `dist/sitemap.xml`.
- **vite.utils.js** - Utility functions to keep the Vite config files smaller.

### Built with

![Built with](https://skillicons.dev/icons?i=react,ts,js,css,sass,html,vite)<br />
Also uses TanStack Router, Style Dictionary, unplugin-icons with Lucide, vite-plugin-sitemap, react-error-boundary, ESLint, and Prettier, along with [`@displaycoffee/burmecia`](https://www.npmjs.com/package/@displaycoffee/burmecia) (which includes [`@displaycoffee/common`](https://www.npmjs.com/package/@displaycoffee/common)) from [project-kit](https://github.com/displaycoffee/project-kit).
