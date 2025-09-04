```gml
function cozylang_try_execute(fn,args,cozyState)
```

*Returns:* Array\<Any\>

Tries to run a function by using [`cozylang_execute`](cozylang_execute), but if it failed (by throwing an error or a function not existing), will catch the error. If there was an error, the first value in the return array will be false, and the second will be the caught exception.

Similar to Lua's `pcall`.

```js
var myFunction = env.compileFile("script.cozy");

var result = cozylang_execute(myFunction,[],state);
if (result[0])
{
	show_debug_message(result[1]);
}
else
{
	show_debug_message("Failed");
	show_debug_message("Reason: {0}",result[1]);
}
```

# Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| `fn` | Function OR [Struct.CozyFunction](CozyFunction) | The function to run. |
| `args` | Array\<Any\> | The arguments to pass in. |
| `cozyState` | [Struct.CozyState](CozyState) | The state to run the function. |

# See also

- [CozyFunction](CozyFunction)
- [CozyState](CozyState)
- [is_cozyfunc](is_cozyfunc)
- [cozylang_execute](cozylang_execute)