```gml
function CozyObject(owner) constructor
```

*CozyObject* is a class that is created by a Cozy script during runtime. They can be created with a [CozyClasses](CozyClass) [`newObject`](CozyClass#newObject) method.

A value can be checked if it is a CozyObject by using [is_cozyobject](is_cozyobject).

See [Objects](Objects) for more information.

# Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| `owner` | [Struct.CozyState](CozyState) | The CozyState that created this object. Defaults to undefined. |

# Members

| Name | Type | Description |
| ---- | ---- | ----------- |
| `variables` | Struct | A struct of this object's variables. |
| `properties` | Struct | A struct of this object's [properties](CozyObjectProperty). |
| `operators` | Struct | A struct of this object's overloaded infix operators.<br/>See [Operators](Operators) for more information. |
| `prefixOperators` | Struct | A struct of this object's overloaded prefix operators. |
| `postfixOperators` | Struct | A struct of this object's overloaded postfix operators. |
| `class` | Struct.CozyClass | The class this object is an instance of. Defaults to `global.cozylang.baseClass`. |
| `isStrict` | Boolean | Whether or not if this object is strict. |
| `owner` | [Struct.CozyState](CozyState) | The CozyState that created this object. |

# Methods

## `getInfixOperator`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | String | The name of the infix operator to get. |

*Returns:* [Struct.CozyFunction](CozyFunction) OR Undefined

Gets an infix operator's function.

## `getPrefixOperator`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | String | The name of the prefix operator to get. |

*Returns:* [Struct.CozyFunction](CozyFunction) OR Undefined

Gets a prefix operator's function.

## `getPostfixOperator`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | String | The name of the postfix operator to get. |

*Returns:* [Struct.CozyFunction](CozyFunction) OR Undefined

Gets a postfix operator's function.

## `getInfixOperatorResult`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | String | The name of the infix operator to get. |
| `rhs` | Any | The right hand side of the operator. |
| `state` | [Struct.CozyState](CozyState) | The state to use. |

*Returns:* Array\<Any>

Gets the result of an infix operator.

See [cozylang_execute](cozylang_execute) for information on the return result.

## `getPrefixOperatorResult`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | String | The name of the prefix operator to get. |
| `state` | [Struct.CozyState](CozyState) | The state to use. |

*Returns:* Array\<Any>

Gets the result of a prefix operator.

See [cozylang_execute](cozylang_execute) for information on the return result.

## `getPostfixOperatorResult`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | String | The name of the postfix operator to get. |
| `state` | [Struct.CozyState](CozyState) | The state to use. |

*Returns:* Array\<Any>

Gets the result of a postfix operator.

See [cozylang_execute](cozylang_execute) for information on the return result.

## `get`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | String | The name of the variable to get. |
| `state` | [Struct.CozyState](CozyState) | The state to use. |

*Returns:* Any

Gets a variable or property to with the given `name` and `state`.

## `set`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | String | The name of the variable to set. |
| `value` | Any | The value to set. |
| `state` | [Struct.CozyState](CozyState) | The state to use. |

*Returns:* Undefined

Sets a variable or property to with the given `name` to `value`.

## `setConstant`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | String | The name of the variable to set. |
| `value` | Any | The value of the constant. |

*Returns:* Undefined

Makes a new property with the given `name` and makes its getter return `value`.

Mainly used by [CozyLibraryBuilder](CozyLibraryBuilder).

## `setDynamicConstant`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | String | The name of the variable to set. |
| `value` | Function OR [Struct.CozyFunction](CozyFunction) | The dynamic constant getter. |

*Returns:* Undefined

Makes a new property with the given `name` and makes its getter be `value`.

Mainly used by [CozyLibraryBuilder](CozyLibraryBuilder).

## `toString`

*Returns:* Undefined

Returns the CozyObject as a string.

# See also

- [CozyState](CozyState)
- [CozyClass](CozyClass)
- [Objects](Objects)
- [is_cozyobject](is_cozyobject)