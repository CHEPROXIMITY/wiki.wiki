# Front end development standards

## Principles

- The same content for all visitors, no matter the device.
- All content crawlable.
- Device agnostic design and development.
- [Resolution independence](https://en.wikipedia.org/wiki/Resolution_independence).
- Separate UI component definition and implementation.
- Preference open source.
- Unix-first dev environment, striving for cross-platform.
- Use current version or newer tools and dependencies.

## Requirements

- Browser support: [Evergreens](http://stackoverflow.com/a/19060334), IE 11+.
- Git flow.
- Sentence-correct Git commit messages.
- Code and comments in International English.
- Use latest [Barebones](https://github.com/jaydenseric/Barebones) boilerplate.
- Document in readme.md:
  - Project
  - Team
  - Setup
  - Building
  - Environments
  - Deployments
- Use [`.editorconfig`](http://editorconfig.org).
- All config possible in `package.json`.
- NPM for dependencies and tools.
- [NPM scripts](http://blog.keithcirkel.co.uk/how-to-use-npm-as-a-build-tool), not Gulp.
- [webpack](https://webpack.github.io).
- `.gitignore` built files.
- Sourcemaps.
- Minify for production.
- No global JS.
- Vanilla JS (ES6 via [Babel](https://babeljs.io)).
- [ESLint](http://eslint.org) with “[Standard](http://standardjs.com)” style.
- [Live editor linting](https://atom.io/packages/linter-eslint).
- [JSDoc](http://usejsdoc.org).
- No global CSS.
- [PostCSS](https://github.com/postcss/postcss) with [CSSNext](http://cssnext.io).
- SVG always.
- Retina everything.
- 16px, 32px, 48px `favicon.ico` layers.
- Optimize media assets.
- Validate HTML.
- [validate](https://chrome.google.com/webstore/detail/html5-outliner/afoibpobokebhgfnknfndkgemglggomo) the [Semantic HTML5 Document Outline](https://developer.mozilla.org/en-US/docs/Web/Guide/HTML/Using_HTML_sections_and_outlines).