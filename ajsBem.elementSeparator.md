Version added: 1.0.0

## Summary
The separator that is used for separating the name of the block from the name of the element.

## Description
By default in the BEM methodology for separating the name of the block from the name of the element the string `"__"` is used. This field allows to override this behavior and use any other character(s) as a separator.

## Default value
Value: `'__'`

## Returns
Type: `String`

## Examples
**Creates a CSS class of the element with the default separator**:

Code:

    var elementCssClass = ajsBem.element('product', 'name');

Result:

    'product__name'

**Creates a CSS class of the element with a custom separator**:

Code:

    ajsBem.elementSeparator = '--';
    var elementCssClass = ajsBem.element('product', 'name');

Result:

    'product--name'