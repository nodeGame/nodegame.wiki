# Window API

- status: incomplete
- version: 0.6.x

## Introduction

GameWindow provides a handy API to interface nodeGame with the browser window.

Creates a custom root element inside the HTML page, and insert an iframe element
inside it.

Dynamic content can be loaded inside the iframe without losing the javascript
state inside the page.

Loads and unloads special javascript/HTML snippets, called widgets, in the page.

Defines a number of predefined profiles associated with special configuration of
widgets.

Depends on nodeGame-client and JSUS. GameWindow.Table and GameWindow.List depend
also on NDDB.
Widgets can have custom dependencies, which are checked internally by the
GameWindow engine.

## Usage

TODO.

## Building the Module

You can create a custom build using the make.js script in the bin directory:

```shell
# Full build, about 20 KB minified.
node bin/make.js build -a

# Bare build, about 8 KB minified.
node bin/make.js build -B

# See output for advanced usage:
node bin/make.js -h
```
