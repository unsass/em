# @unsass/em

[![npm version](https://img.shields.io/npm/v/@unsass/em?style=flat-square)](https://www.npmjs.com/package/@unsass/em)
[![npm downloads](https://img.shields.io/npm/dm/@unsass/em?style=flat-square)](https://www.npmjs.com/package/@unsass/em)
[![License](https://img.shields.io/npm/l/@unsass/em?style=flat-square)](https://github.com/unsass/em/blob/main/LICENSE.md)
[![Docs](https://img.shields.io/badge/docs-unsass.dev-blue?style=flat-square)](https://unsass.dev/em/getting-started)

[![@unsass/em](https://raw.githubusercontent.com/unsass/em/main/.github/banner.svg)](https://unsass.dev/em/getting-started)

A Sass toolkit for expressing CSS lengths in `em`, converting from pixels against an explicit context value —
the pixel value that `1em` should represent.

## Installation

```shell
npm install @unsass/em
```

Requires Dart Sass `>= 1.95.0`.

## Usage

```scss
@use "@unsass/em";

.foo {
    font-size: em.convert(18px, 16px);
    @include em.declaration(margin, 16px 20px, 16px);
}
```

```css
.foo {
    font-size: 1.125em;
    margin: 1em 1.25em;
}
```

## API

### Mixins

| Mixin | Description |
|---|---|
| [`declaration($property, $value, $context, $important)`](https://unsass.dev/em/mixins#declaration-property-value-context-important) | Emits an `em`-converted declaration. |

### Functions

| Function | Description |
|---|---|
| [`convert($values...)`](https://unsass.dev/em/functions#convert-values) | Converts pixel values to `em`; the last argument is the context. |

## Documentation

Full reference, examples and best practices on **[unsass.dev](https://unsass.dev/em/getting-started)**.

## License

[MIT](https://github.com/unsass/em/blob/main/LICENSE.md)
