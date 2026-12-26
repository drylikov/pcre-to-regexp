# PCRE to regexp.

[![npm version](https://img.shields.io/npm/v/pcre-to-regexp.svg)](https://www.npmjs.com/package/pcre-to-regexp)
[![npm downloads](https://img.shields.io/npm/dm/pcre-to-regexp.svg)](https://www.npmjs.com/package/pcre-to-regexp)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Zero dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)](package.json)
[![Types: TypeScript](https://img.shields.io/badge/types-TypeScript-3178C6?logo=typescript&logoColor=white)](tsconfig.json)

==============
### Converts PCRE regexp strings to JavaScript RegExp instances

Creates a JavaScript `RegExp` instance from a PCRE regexp string.
Not currently feature-complete, but works enough for my needs. Send
pull requests for additional functionality!

Works with Node.js and in the browser via a CommonJS bundler like browserify.


Installation
------------

``` bash
$ npm install pcre-to-regexp
```

Example
-------

Use code like this if you would like to transfer the "named captures" to the
`match` object:

``` js
// example of copying the named captures as keys on the `match` object
for (var i = 0; i < keys.length; i++) {
  if ('string' === typeof keys[i]) {
    match[keys[i]] = match[i + 1];
  }
}

console.log(match.username);
// 'drylikov'

console.log(match.id);
// '481604870626349056'
```

API
---

### PCRE(String pattern[, Array keys]) → RegExp

Returns a JavaScript RegExp instance from the given PCRE-compatible string.
Flags may be passed in after the final delimiter in the `format` string.

An empty array may be passsed in as the second argument, which will be
populated with the "named capture group" names as Strings in the Array,
once the RegExp has been returned.

## License

[MIT](./LICENSE) © [Denis Rylikov](https://github.com/drylikov)
