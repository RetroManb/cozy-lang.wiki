```gml
function CozyToken(type,value,line,col) constructor
```

*CozyToken* is a class used by a [CozyLexer](CozyLexer) in order to denote a token.

# Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| `type` | [Enum.COZY_TOKEN](COZY_TOKEN) | The type of token this is. |
| `value` | Any | The value of this token, most types of token leave this as undefined. |
| `line` | Real | The line this token is located in the file. Defaults to 1. |
| `col` | Real | The column this token is located in this file. Defaults to 1. |

# Members

| Name | Type | Description |
| ---- | ---- | ----------- |
| `type` | Enum.COZY_TOKEN | The type of token this is. |
| `value` | Any | The value of this token, most types of token leave this as undefined. |
| `line` | Real | The line this token is located in the file. |
| `col` | Real | The column this token is located in this file. |

# See also

- [CozyLexer](CozyLexer)
- [COZY_TOKEN](COZY_TOKEN)