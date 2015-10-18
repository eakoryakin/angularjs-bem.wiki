Version added: 1.0.0

## Summary
Creates a CSS class of the block's modifier.

## Returns
A CSS class of the block's modifier.

Type: `String`

## Parameters
**`blockName`**

The name of the block.

Type: `String`

**`modifiers`**

An object with modifiers.

Type: `Object`

## Examples
**Creates a CSS class of the block's modifier using the name of the block and an object with modifiers**:

Code:

    var blockModifierCssClass = ajsBem.blockModifier(
        'product', { isSelected: '', isFocused: '', size: 'xs' }
    );

Result:

    'product_is-selected product_is-focused product_size_xs'