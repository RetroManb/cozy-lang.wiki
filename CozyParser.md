```gml
function CozyParser(env) constructor
```

*CozyParser* is a class that is used for [parsing](https://en.wikipedia.org/wiki/Parsing) a list of tokens given a [CozyLexer](CozyLexer) into a [COZY_NODE.ROOT](COZY_NODE) [CozyNode](CozyNode).

# Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| `env` | [Struct.CozyEnvironment](CozyEnvironment) | The environment that owns this parser. |

# Members

| Name | Type | Description |
| ---- | ---- | ----------- |
| `env` | Struct.CozyEnvironment | The environment that owns this parser. |

# Methods

> *Note: There are more methods to CozyParser that are for parsing specific tokens, but there are too much to put here for now.*

## `parse`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `lexer` | Struct.CozyLexer | The lexer to iterate over. |

*Returns:* Struct.CozyNode

Parses a lexers tokens into a COZY_NODE.ROOT CozyNode.

## `removeTokensOfType`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `lexer` | Struct.CozyLexer | The lexer to remove the tokens from. |
| `type` | Enum.COZY_TOKEN | The type of token to remove. |

*Returns:* Undefined

Removes all tokens of the given `type` in `lexer`.

# See also

- [CozyLexer](CozyLexer)
- [CozyCompiler](CozyCompiler)
- [CozyNode](CozyNode)