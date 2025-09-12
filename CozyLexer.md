```gml
function CozyLexer(env) constructor
```

*CozyLexer* is a class that is used for [tokenizing](https://en.wikipedia.org/wiki/Lexical_analysis#Tokenization) a string of Cozy code into an array of [CozyTokens](CozyToken). The lexer can be filled by using its [`tokenizeString`](CozyLexer#tokenizeString) and [`tokenizeFile`](CozyLexer#tokenizeFile) methods, and iterated over using the [`next`](CozyLexer#next) method.

# Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| `env` | [Struct.CozyEnvironment](CozyEnvironment) | The environment that owns this lexer. |

# Members

| Name | Type | Description |
| ---- | ---- | ----------- |
| `env` | [Struct.CozyEnvironment](CozyEnvironment) | The environment that owns this lexer. |
| `tokens` | Array\<CozyToken\> | An array of tokens. |
| `tokenIndex` | Real | The index in the `tokens` array that is used by the lexers iterator methods [`next`](CozyLexer#next), [`peek`](CozyLexer#peek), [`nextWithNewline`](CozyLexer#nextWithNewline), and [`peekWithNewline`](CozyLexer#peekWithNewline). |
| `operatorCharacters` | String | A string that contains all characters that are considered operators. |
| `charTokens` | Struct | A struct of [COZY_TOKEN](COZY_TOKEN) values, where the keys are single characters that will be automatically turned into a CozyToken where the `type` of the CozyToken is the same as the value in the struct. |
| `identifierTokens` | Struct | A struct of COZY_TOKEN values, where the keys are identifiers that will be automatically turned into a CozyToken where the `type` of the CozyToken is the same as the value in the struct. |
| `identifierModifiers` | Array\<String\> | An array of strings where the strings are all valid modifiers, these values can be found by the lexer and turned into a COZY_TOKEN.MODIFIER CozyToken, where the value of the CozyToken is the name of the modifier. |
| `identifierLiterals` | Struct | A struct of any values, where the keys will be treated as constants by the lexer and will be substituted for their value as a COZY_TOKEN.LITERAL CozyToken. |
| `identifierOperators` | Struct | A struct of string values, where the keys will be substituted for their value as a COZY_TOKEN.OPERATOR CozyToken |
| `invalidIdentifiers` | Array\<String\> | An array of invalid names that cannot be used as identifiers, the lexer will throw an error on tokenization if any name in this array is found.<br/>This array will automatically be filled with the given environment `env`'s [`bannedNames`](CozyEnvironment#bannedNames) array. |
| `operatorTokens` | Struct | A struct of COZY_TOKEN values, where the keys are operators that will turn into a CozyToken where the type is the same as the value. |
| `lastFilepath` | String | The last file this lexer tokenized. |

# Methods

## `reset`

*Returns:* Undefined

Resets the lexer into a default state, clears the `tokens` array, clears `lastFilepath`, and calls [`resetToStart`](CozyLexer#resetToStart).

## `pushToken`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `type` | Enum.COZY_TOKEN | The type of the token to push into `tokens`. |
| `value` | Any | The value of the token to push into `tokens`. |
| `positionInfo` | Struct | The position of the token to push into `tokens`. Must have `line` and `col` members of type Real. |

*Returns:* Struct.CozyToken

Pushes a token into `tokens` and returns it.

## `tokenizeString`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `codeString` | String | The Cozy code to tokenize. |

*Returns:* Undefined

Resets the lexer and tokenizes a string of code.

## `tokenizeFile`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `path` | String | The path to the file to tokenize. |

*Returns:* Undefined

Gets the contents of the file at `path` and calls [`tokenizeString`](CozyLexer#tokenizeString) with it.

## `finished`

*Returns:* Boolean

Checks if `tokenIndex` has reached the end of the `tokens` array, this shouldn't normally happen.

## `peek`

*Returns:* Struct.CozyToken

Gets the token at `tokenIndex` in the `tokens` array while ignoring COZY_TOKEN.EOL tokens, without updating `tokenIndex`.

## `next`

*Returns:* Struct.CozyToken

Gets the token at `tokenIndex` in the `tokens` array while ignoring COZY_TOKEN.EOL tokens, and updates `tokenIndex`.

## `peekWithNewline`

*Returns:* Struct.CozyToken

Gets the token at `tokenIndex` in the `tokens` array while acknowledging COZY_TOKEN.EOL tokens, without updating `tokenIndex`.

## `nextWithNewline`

*Returns:* Struct.CozyToken

Gets the token at `tokenIndex` in the `tokens` array while acknowledging COZY_TOKEN.EOL tokens, and updates `tokenIndex`.

## `resetToStart`

*Returns:* Undefined

Sets `tokenIndex` to 0.

## `remove`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `index` | Real | The index to remove. |

*Returns:* Undefined

Removes a token at the specified `index` in the `tokens` array.

## `findPositionInString`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `codeString` | String | The string. |
| `index` | Real | The index to find. |
| `startIndex` | Real | The index to start at. Defaults to 1. |
| `startLine` | Real | The line number to start at. Defaults to 1. |
| `startCol` | Real | The column number to start at. Defaults to 1. |

*Returns:* Struct

Finds the line and column a specific `index` is in `codeString`. The return struct contains `line` and `col` as values.

# See also

- [CozyToken](CozyToken)
- [CozyParser](CozyParser)
- [COZY_TOKEN](COZY_TOKEN)
- [COZY_LEXER_STATE](COZY_LEXER_STATE)