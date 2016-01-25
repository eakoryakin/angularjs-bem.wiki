# Table of contents
* [Dependencies](#dependencies)
* [Download](#download)
* [Installation](#installation)
* [API](#api)

# Dependencies
* [AngularJS](http://angularjs.org/) (1.2.x or higher).

# Download
Download it using npm:

`npm install angularjs-bem`

Alternatively it can be downloaded [directly](/eakoryakin/angularjs-bem/blob/master/build/angularjs-bem.min.js).

# Installation
`<script src="node_modules/angularjs-bem/build/angularjs-bem.min.js"></script>`

As soon as you've downloaded the file and included it in your page you just need to declare a dependency on it:

`angular.module('app', ['AngularJS.BEM']);`

# API
## Fields
### [eqBem.elementSeparator](/eakoryakin/angularjs-bem/wiki/eqBem.elementSeparator)
The separator that is used for separating the name of the block from the name of the element.

### [eqBem.modifierSeparator](/eakoryakin/angularjs-bem/wiki/eqBem.modifierSeparator)
The separator that is used for separating the name of the block or element from the name of the modifier.

### [eqBem.modifierValueSeparator](/eakoryakin/angularjs-bem/wiki/eqBem.modifierValueSeparator)
The separator that is used for separating the name of the modifier from the value of the modifier.

## Methods
### [eqBem.block()](/eakoryakin/angularjs-bem/wiki/eqBem.block())
Creates a CSS class of the block.

### [eqBem.blockModifier()](/eakoryakin/angularjs-bem/wiki/eqBem.blockModifier())
Creates a CSS class of the block's modifier.

### [eqBem.element()](/eakoryakin/angularjs-bem/wiki/eqBem.element())
Creates a CSS class of the element.

### [eqBem.elementModifier()](/eakoryakin/angularjs-bem/wiki/eqBem.elementModifier())
Creates a CSS class of the element's modifier.