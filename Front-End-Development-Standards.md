# Front end development standards

## 🤔 Principles

- The same content for all visitors, no matter the device.
- All content crawlable.
- Device agnostic design and development.
- [Resolution independence](https://en.wikipedia.org/wiki/Resolution_independence).
- Separate UI component definition and implementation.
- Preference open source.
- Unix-like first dev environment, striving for cross-platform.
- Use current version or newer tools and dependencies.

## 📚 Requirements

- [Git flow](http://danielkummer.github.io/git-flow-cheatsheet).
- Sentence-correct Git commit messages.
- Review difs before committing.
- Code and comments in International English.
- Use latest [Barebones](https://github.com/jaydenseric/Barebones) boilerplate.
- Document in readme.md, using correct heading structure:
  - Project
    - Job code
    - Job title
    - Job description
    - Backend overview
    - Barebones version
  - Setup
    - Server
    - Front end builds
    - Editor
  - Scripts
  - Environments
  - Deployments
  - Browser support
  - Team
    - Role
    - Full name
    - Email link
- Use [`.editorconfig`](http://editorconfig.org). For Atom install [this package](https://atom.io/packages/editorconfig).
- All config possible in `package.json`.
- NPM for dependencies and tools.
- [NPM scripts](http://blog.keithcirkel.co.uk/how-to-use-npm-as-a-build-tool), not Gulp.
- [webpack](https://webpack.github.io).
- `.gitignore` built files.
- JS and CSS sourcemaps.
- Minify for production.
- [ESLint](http://eslint.org) with [eslint-config-barebones](https://github.com/jaydenseric/eslint-config-barebones) rules and [live editor linting](https://atom.io/packages/linter-eslint).
- [JSDoc](http://usejsdoc.org).
- Vanilla JS (ES6 via [Babel](https://babeljs.io)).
- No global JS.
- [stylelint](http://stylelint.io) with [stylelint-config-barebones](https://github.com/jaydenseric/stylelint-config-barebones) rules and [live editor linting](https://atom.io/packages/linter-stylelint).
- [PostCSS](https://github.com/postcss/postcss) with [CSSNext](http://cssnext.io).
- No global CSS.
- Retina everything.
- SVG always.
- Icons via [SVG symbols and external references](https://css-tricks.com/svg-use-with-external-reference-take-2).
- 16px, 32px `favicon.ico` layers.
- Optimize raster and vector assets.
- [Validate](https://validator.w3.org) HTML.
- [Validate](https://chrome.google.com/webstore/detail/html5-outliner/afoibpobokebhgfnknfndkgemglggomo) the [Semantic HTML5 Document Outline](https://developer.mozilla.org/en-US/docs/Web/Guide/HTML/Using_HTML_sections_and_outlines).
- Browser support: [Evergreens](http://stackoverflow.com/a/19060334), IE 11+.