```gml
function CozyDirective() constructor
```

*CozyDirective* is a class used by [CozyEnvironment](CozyEnvironment) and [CozyParser](CozyParser) to define a directive and its behavior.

See [Directives](Directives) for more information on directives.

# Members

| Name | Type | Description |
| ---- | ---- | ----------- |
| `parseDirective` | Function | A function that is called during by a CozyParser during parsing when it comes across this directive.<br/><br/>**Parameters**<br/>`parser` - Struct.CozyParser<br/>`lexer` - [Struct.CozyLexer](CozyLexer)<br/>`node` - [Struct.CozyNode](CozyNode) |
| `modifyNode` | Function | A function that is called during by a CozyParser after parsing to modify nodes in a [COZY_NODE.BODY](COZY_NODE) CozyNode.<br/>Should return a CozyNode.<br/><br/>**Parameters**<br/>`directiveNode` - Struct.CozyNode<br/>`node` - Struct.CozyNode<br/><br/>*Returns: CozyNode* |
| `modifyTokens` | Function | A function that is called during by a CozyParser before parsing to modify tokens.<br/><br/>**Parameters**<br/>`directiveNode` - Struct.CozyNode<br/>`node` - Struct.CozyNode |
| `modifyNodeChildren` | Boolean | Whether or not to modify a nodes children. |

# Methods

## `modifyPostParse`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `directiveNode` | Struct.CozyNode | The COZY_NODE.DIRECTIVE CozyNode that was found. |
| `node` | Struct.CozyNode | The parent to modify. |

*Returns:* Struct.CozyNode

A static version of `modifyNode` that a CozyParser calls after parsing to call `modifyNode` on for `node` and its children if `modifyNodeChildren` is true.

# See also

- [CozyEnvironment](CozyEnvironment)
- [CozyParser](CozyParser)
- [Directives](Directives)