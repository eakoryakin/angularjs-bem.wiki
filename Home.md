# Table of contents
* [Dependencies](#dependencies)
* [Download](#download)
* [Installation](#installation)
* [Example](#example)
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

# Example

Let's say that we were asked to create an input directive with different sizes (small, medium, large) and a validity state, and we need to style the directive accordingly.
Here is how we can do it.

**Controller:**

In our controller we use `eqBem.block()` method to create a CSS class for the directive taking into account our sizes and validity state.

    angular.module('app.components').directive('textBox', textBox);
    
    function textBox(eqBem) {
        return {
            restrict: 'E',
            scope: {
                model: '='
            },
            replace: true,
            templateUrl: 'components/text-box/text-box.html',
            link: function (scope, element, attributes, injectables) {
                var model = scope.model,
                    modifiers = {};
    
                // Watch for model changes.
                scope.$watch('model', function () {
                    setBlockCssClass();
                }, true);
    
                function setBlockCssClass() {
                    // Add size modifier with a value of model.size.
                    var modifiers = {
                        size: model.size
                    };
    
                    // Add validity modifier without a value.
                    if (!model.isValid) {
                        modifiers.invalid = '';
                    }
                    // Remove the modifier if the value is valid.
                    else {
                        delete modifiers.invalid;
                    }
    
                    // Create block CSS class.
                    scope.blockCssClass = eqBem.block('text-box', modifiers);
                }
            }
        };
    }

**View:**

In the view we simply set CSS class using `ng-class` attribute.

    <input ng-class="blockCssClass" />

**HTML:**

Given the model of `{ size: 'small', isValid: false }` the HTML will be as follows.

    <input class="text-box text-box_size_small text-box_invalid" />

**CSS:**

    /*Medium size.*/
    .text-box {
        color: black;
        font-size: 14px;
    }

    /*Small size.*/
    .text-box_size_small {
        font-size: 12px;
    }

    /*Large size.*/
    .text-box_size_large {
        font-size: 16px;
    }

    /*Invalid state.*/
    .text-box_invalid {
        color: red;
    }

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