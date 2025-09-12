```gml
function CozyClass(name,staticConstructorFn,constructorFn,destructorFn,parentName,isStrict,modifiers,statics,staticProperties,owner) constructor
```

*CozyClass* is a class that defines a class in Cozy.

The way that classes get their parent class is currently weird and can cause undefined behavior if classes are not handled with care and may be changed in the future.

A value can be checked if it is a CozyClass by using [is_cozyclass](is_cozyclass).

See [Classes](Classes) for more information.

# Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | String | The name of this class. |
| `staticConstructorFn` | Function OR [Struct.CozyFunction](CozyFunction) OR Undefined | The static constructor function of this class. Defaults to undefined. |
| `constructorFn` | Function OR Struct.CozyFunction OR Undefined | The constructor function of this class. Defaults to undefined. |
| `destructorFn` | Function OR Struct.CozyFunction OR Undefined | The destructor function of this class. Defaults to undefined. |
| `parentName` | String | The name of the class this parent inherits from. Defaults to an empty string. |
| `isStrict` | Boolean | Whether or not of this class is strict. Defaults to false. |
| `modifiers` | Array\<String\> | All of the modifiers this class has. Defaults to an empty array. |
| `statics` | Struct | A struct of this classes static variables. Defaults to an empty struct. |
| `staticProperties` | Struct | A struct of this classes static properties. Defaults to an empty struct. |
| `owner` | [Struct.CozyState](CozyState) | The CozyState that created this class. Defaults to undefined. |

# Members

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | String | The name of this class. |
| `staticConstructorFn` | Function OR [Struct.CozyFunction](CozyFunction) OR Undefined | The static constructor function of this class. Defaults to undefined. |
| `constructorFn` | Function OR Struct.CozyFunction OR Undefined | The constructor function of this class. |
| `destructorFn` | Function OR Struct.CozyFunction OR Undefined | The destructor function of this class. |
| `functions` | Struct | A struct of [CozyFunctions](CozyFunction) this class has. |
| `properties` | Struct | A struct of CozyFunctions this class has. |
| `operators` | Struct | A struct of operators this class has, all values are CozyFunctions. |
| `statics` | Struct | A struct of this classes static variables. |
| `staticProperties` | Struct | A struct of this classes static properties. |
| `parentName` | String | The name of the class this parent inherits from. |
| `isStrict` | Boolean | Whether or not of this class is strict. |
| `modifiers` | Array\<String\> | All of the modifiers this class has. |
| `owner` | [Struct.CozyState](CozyState) | The CozyState that created this class. |

# Methods

## `hasModifier`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | String | The modifier name to check. |

*Returns:* Boolean

Checks if a modifier named `name` is in the `modifiers` array.

## `objectIsInstance`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `object` | Struct.CozyObject | The object to check. |
| `state` | [Struct.CozyState](CozyState) | The state to check with. |

*Returns:* Boolean

Checks if the given `object` is an instance of this class.

## `getParentClass`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `state` | Struct.CozyState | The state to check with. |

*Returns:* Struct.CozyClass OR Undefined

Gets the parents class with the given `state` and the classes `parentName`.

This will error when the class gotten has the `final` modifier.

## `getStatic`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | String | The name of the static to get. |
| `state` | Struct.CozyState | The state to check with. |

*Returns:* Any

Gets a static variable in the class with the given `name` and `state`.

## `setStatic`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | String | The name of the static to get. |
| `value` | Any | The value to use. |
| `state` | Struct.CozyState | The state to check with. |

*Returns:* Undefined

Sets a static variable in the class with the given `name` and `state`.

## `newObject`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `args` | Array\<Any\> | The arguments to put in the constructor function. |
| `state` | Struct.CozyState | The state to check with. |

*Returns:* Struct.CozyObject

Creates a new CozyObject with this class.

Throws an error if an inheritance loop is detected.

## `staticInit`

*Returns:* Undefined

Initializes a class.

# See also

- [CozyState](CozyState)
- [CozyObject](CozyObject)
- [CozyObjectProperty](CozyObjectProperty)
- [CozyFunction](CozyFunction)
- [Classes](Classes)
- [is_cozyclass](is_cozyclass)