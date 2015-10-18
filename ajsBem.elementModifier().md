Version added: 1.0.0

## Summary
Creates a CSS class of the element's modifier.

## Returns
A CSS class of the element's modifier.

Type: `String`

##Parameters
**`blockName`**

The name of the block.

Type: `String`

**`elementName`**

The name of the element.

Type: `String`

**`modifiers`**

An object with modifiers.

Type: `Object`

## Examples
**Creates a CSS class of the element's modifier using the name of the block, the name of the element and an object with modifiers**:

Code:

    var elementModifierCssClass = ajsBem.elementModifier(
        'product', 'name', { isSelected: '', isFocused: '', size: 'xs' }
    );

Result:

    'product__name_is-selected product__name_is-focused product__name_size_xs'