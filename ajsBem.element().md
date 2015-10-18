# Overloads
* [ajsBem.element(blockName, elementName)](#ajsbemelementblockname-elementname)
* [ajsBem.element(blockName, elementName, modifiers)](#ajsbemelementblockname-elementname-modifiers)
* [ajsBem.element(blockName, elementName, modifiers, cssClasses)](#ajsbemelementblockname-elementname-modifiers-cssclasses)

# ajsBem.element(blockName, elementName)  
Version added: 1.0.0

## Summary
Creates a CSS class of the element.

## Returns
A CSS class of the element.

Type: `String`

## Parameters
**`blockName`**

The name of the block.

Type: `String`

**`elementName`**

The name of the element.

Type: `String`

## Examples
**Creates a CSS class of the element using the name of the block and the name of the element**:

Code:

    var elementCssClass = ajsBem.element('product', 'name');

Result:

    'product__name'

# ajsBem.element(blockName, elementName, modifiers)  
Version added: 1.0.0

## Summary
Creates a CSS class of the element.

## Returns
A CSS class of the element.

Type: `String`

## Parameters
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
**Creates a CSS class of the element using the name of the block, the name of the element and an object of modifiers**:

Code:

    var elementCssClass = ajsBem.element(
        'product', 'name', { isSelected: '', isFocused: '', size: 'xs' }
    );

Result:

    'product__name product__name_is-selected product__name_is-focused product__name_size_xs'

# ajsBem.element(blockName, elementName, modifiers, cssClasses)  
Version added: 1.0.0

## Summary
Creates a CSS class of the element.

## Returns
A CSS class of the element.

Type: `String`

## Parameters
**`blockName`**

The name of the block.

Type: `String`

**`elementName`**

The name of the element.

Type: `String`

**`modifiers`**

An object with modifiers.

Type: `Object`

**`cssClasses`**

A list of CSS classes.

Type: `Array`

## Examples
**Creates a CSS class of the element using the name of the block, the name of the element, an object with modifiers and a list of CSS classes**:

Code:

    var elementCssClass = ajsBem.element(
        'product', 'name', { isSelected: '', isFocused: '', size: 'xs' }, ['clearfix']
    );

Result:

    'product__name product__name_is-selected product__name_is-focused product__name_size_xs clearfix'