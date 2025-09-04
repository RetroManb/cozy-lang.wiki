```gml
function CozyNode(type,value) constructor
```

*CozyNode* is a class used to denote an [Abstract syntax tree](https://en.wikipedia.org/wiki/Abstract_syntax_tree) node, it can have children nodes.

# Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| `type` | [Enum.COZY_TOKEN](COZY_TOKEN) | The type of this node. |
| `value` | Any | The value of this node. Defaults to undefined. |

# Members

| Name | Type | Description |
| ---- | ---- | ----------- |
| `type` | Enum.COZY_TOKEN | The type of this node. |
| `value` | Any | The value of this node. |
| `children` | Array\<CozyNode\> | The child nodes of this node. |

# Methods

## `addChild`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `node` | CozyNode | The node to add as a child. |

*Returns:* Undefined

Adds a CozyNode `node` into the `children` array.

## `getAllChildrenValues`

*Returns:* Array\<Any\>

Gets all the values of the nodes children and returns them as an array.

## `toString`

*Returns:* String

Returns the node as a string.

# See also

- [CozyParser](CozyParser)
- [COZY_NODE](COZY_NODE)