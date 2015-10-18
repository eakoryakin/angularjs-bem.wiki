# Overloads
* [ajsBem.block(blockName, modifiers)](#ajsbemblockblockname-modifiers)
* [ajsBem.block(blockName, modifiers, cssClasses)](#ajsbemblockblockname-modifiers-cssclasses)

# ajsBem.block(blockName, modifiers)  
Version added: 1.0.0

## Summary
Creates a CSS class of the block.

## Returns
A CSS class of the block.

Type: `String`

## Parameters
**`blockName`**

The name of the block.

Type: `String`

**`modifiers`**

An object with modifiers.

Type: `Object`

## Examples
**Creates a CSS class of the block using the name of the block and an object with modifiers**:

Code:

    var blockCssClass = ajsBem.block(
        'product', { isSelected: '', isFocused: '', size: 'xs'}
    );

Result:

    'product product_is-selected product_is-focused product_size_xs'

# ajsBem.block(blockName, modifiers, cssClasses)  
Version added: 1.0.0

## Summary
Creates a CSS class of the block.

## Returns
A CSS class of the block.

Type: `String`

## Parameters
**`blockName`**

The name of the block.

Type: `String`

**`modifiers`**

An object with modifiers.

Type: `Object`

**`cssClasses`**

A list of CSS classes.

Type: `Array`

## Examples
**Creates a CSS class of the block using the name of the block, an object with modifiers and a list of CSS classes**:

Code:

    var blockCssClass = ajsBem.block(
        'product', { isSelected: '', isFocused: '', size: 'xs' }, ['clearfix']
    );

Result:

    'product product_is-selected product_is-focused product_size_xs clearfix'