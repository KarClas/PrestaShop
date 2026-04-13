# themes/ — Frontend Themes

Two active themes plus shared core assets.

## Theme Overview

| Theme | Version | CSS Framework | JS Language | Template Engine | Build Tool |
|-------|---------|--------------|-------------|-----------------|------------|
| Classic | 3.1.1 | Bootstrap 4 alpha | ES5 (jQuery) | Smarty 3 | Webpack 5 |
| Hummingbird | 2.0.0 | Bootstrap 5.3 | TypeScript (jQuery for DOM) | Smarty 3 | Webpack 5 (modular) |
| _core | — | — | jQuery 3.7.1 | — | Webpack 5 |

## Build Commands

```bash
# From project root (via Makefile)
make assets              # Build everything
make front-classic       # Classic theme only
make front-hummingbird   # Hummingbird theme only

# From theme directories directly
cd themes/classic/_dev && npm install && npm run build
cd themes/hummingbird && npm install && npm run build

# Hummingbird dev server with HMR
cd themes/hummingbird && npm run dev

# Hummingbird extras
cd themes/hummingbird && npm run test        # Jest
cd themes/hummingbird && npm run storybook   # Component library
cd themes/hummingbird && npm run build:analyze  # Bundle analysis
```

## Classic Theme

Source lives in `themes/classic/_dev/`, compiled assets output to `themes/classic/assets/`.

```
classic/_dev/
├── js/theme.js          # Entry point, imports components
├── js/components/       # jQuery-based modules
├── css/theme.scss       # Entry point
├── css/partials/        # _variables, _mixins, _fonts, _commons
├── css/components/      # 31 component SCSS files (flat structure)
└── package.json
```

## Hummingbird Theme

Source and build config colocated in `themes/hummingbird/`. Modern architecture.

```
hummingbird/
├── src/js/              # TypeScript source
│   ├── components/      # UI components
│   ├── services/        # Data services
│   ├── helpers/         # Utilities
│   └── constants/       # Config
├── src/scss/            # ITCSS-inspired structure
│   ├── abstract/        # Variables, mixins
│   ├── bootstrap/       # Bootstrap overrides
│   ├── prestashop/      # PrestaShop components
│   └── vendors/         # Third-party styles
├── webpack/             # Modular webpack configs
│   ├── webpack.common.js
│   ├── webpack.production.js
│   ├── webpack.development.js
│   ├── webpack.parts.js  # Reusable loaders
│   └── webpack.rtl.js    # RTL CSS transformation
├── package.json
└── jest.config.js
```

**TypeScript path aliases:**
```
@js       → src/js
@services → src/js/services
@constants → src/js/constants
@helpers  → src/js/helpers
```

## Linting

Both themes use ESLint (airbnb-base) and Stylelint (stylelint-config-prestashop). Hummingbird adds Prettier for SCSS and TypeScript type checking via fork-ts-checker-webpack-plugin.

```bash
make scss-fixer    # Fix SCSS across all themes
make es-linter     # Fix ESLint across all themes
```

## Theme Config

Both themes define layouts, hook mappings, image sizes, and module settings in `config/theme.yml`. Classic requires PrestaShop 9.0.0+, Hummingbird requires 9.1.0+.

## Gotchas

- **Hummingbird HMR requires `.env` in `webpack/`.** Copy `webpack/.env-docker-example` or `webpack/.env-vhost-example` to `webpack/.env` before running `npm run dev`.
- **RTL files are special.** Hummingbird treats `_rtl.scss` files differently — they get cssjanus transformation via a separate webpack loader. Don't mix RTL and LTR in the same file.
- **Classic uses `NODE_ENV=production`** hardcoded in build script. Mode is environment-based.
- **jQuery is an external.** Both themes expose jQuery and the `prestashop` global object as webpack externals to avoid duplication with core.
- **`_core/` builds separately.** `themes/package.json` at root compiles `_core/js/theme.js` into `core.js`. This is a separate build from either theme.
- **Hummingbird has accessibility modules.** Dedicated `/accessibility/` directory with `cart.ts`, `product.ts` etc. Don't remove these.
- **Source maps in production.** Hummingbird generates hidden source maps in production builds.
