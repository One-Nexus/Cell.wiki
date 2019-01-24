[![Build Status](https://travis-ci.com/One-Nexus/Cell.svg?branch=master)](https://travis-ci.com/One-Nexus/Cell)

> A Sass library for styling Synergy modules

<img height="80px" src="http://onenexus.io/cell/images/cell-logo.png" />

* [Overview](#overview)
* [Installation & Setup](#TODO)
* [API](#api)
* [Utilities](#utilities)

<img src="http://www.onenexus.io/cell/images/CellvsSatan.gif" />

## Overview

Cell is used for styling DOM elements that follow the [Synergy naming convention](https://github.com/One-Nexus/Synergy-Front-End-Guides/wiki/Synergy-Values#3-naming-convention).

> [Learn how to integrate with React components](#TODO)

* Synergy is used for creating modular, configurable and scalable Sass components
* Works with any Sass implementation (Ruby, Dart, Node...)
* Requires Sass 3.4+ (4.9+ if using Node-Sass)
* To import configuration as JSON, Synergy requires [node-sass-json-importer](https://github.com/Updater/node-sass-json-importer) (for Node Sass) or [sass-json-vars](https://github.com/vigetlabs/sass-json-vars) (for Ruby Sass)

<img src="http://www.onenexus.io/cell/images/GokuvsCell.gif" />

## Installation & Setup


> Head over to the [installation](Installation) page for installation instructions

To use Synergy in your Sass project, simply import the Synergy Sass library into your project:

```scss
@import 'PATH/TO/synergy';
```

If you have installed Synergy via NPM this might look like:

```scss
@import '../../node_modules/Synergy/dist/synergy';
```

### Global Synergy Variables

Synergy makes use of default Sass variables which can be overwritten by re-defining them in your project.

<table>
    <thead>
        <tr>
            <th>Variable</th>
            <th>Default Value</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>module-namespace</code></td>
            <td>null</td>
            <td>Prepend all selectors with a specified namespace</td>
        </tr>
        <tr>
            <td><code>modifier-glue</code></td>
            <td>'-'</td>
            <td>The glue to use when appending modifiers to a selector</td>
        </tr>
        <tr>
            <td><code>component-glue</code></td>
            <td>'_'</td>
            <td>The glue to use when appending components to a selector</td>
        </tr>
        <tr>
            <td><code>selector-type</code></td>
            <td>'flex'</td>
            <td>The <a href="Sass-Mixin-–-Module#flex">default selector type</a> ('flex'|'chain'|'static')</td>
        </tr>
        <tr>
            <td><code>extend-options</code></td>
            <td>true</td>
            <td>Enable to create a modifier when using the <a href="Sass-Mixin-–-Option">Option mixin</a></td>
        </tr>
        <tr>
            <td><code>sass-config-parser</code></td>
            <td>null</td>
            <td>Name of optional custom Sass function to parse module configuration</td>
        </tr>
    </tbody>
</table>

```scss
$module-namespace: 'synergy__'
$modifier-glue: '--';
$component-glue: '__';

// `header_wrapper-large` would now become `synergy__header__wrapper--large`

@import 'PATH/TO/Synergy';
```

<img src="http://www.onenexus.io/cell/images/TrunksvsCell.gif" />

## API

Synergy comes with the following mixins to help create and structure your modules in the most efficient way possible:

* [Module](#TODO)
* [Component](#TODO)
* [Modifier](#TODO)
* [Option](#TODO)
* [Value](#TODO)
* [Extend](#TODO)
* [Context](#TODO)

<img src="http://www.onenexus.io/cell/images/freizaandcell.gif" />

## Utilities

Synergy comes with the following tools/utilities which are used internally by Synergy, but are also available in any projects which import Synergy:

* [Config](#TODO)
* [CSS Properties](#TODO)
* [Enabled](#TODO)
* [Get Styles](#TODO)
* [Module Tree](#TODO)
* [Option](#TODO)
* [Remove Components](#TODO)
* [Remove Modifiers](#TODO)
* [Selector](#TODO)
* [Setting](#TODO)
* [This](#TODO)
* [Value Enabled](#TODO)