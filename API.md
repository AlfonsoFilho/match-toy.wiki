#### `match(...value?: any): any | function`
Start pattern match definition. If one or more arguments are passed `match()` will return the result of the matching. Otherwise, the return will be a function.
#### `case(pattern: string, callback?: function | any, guard?: function)`
Define a patten. Optionaly can set the callback and a guard. If suits better, you can pass a value to be returned instead of a function for the callback parameter.
#### `with(pattern: string, callback?: function | any, guard?: function)`
Alias for `case()`.
#### `when((...input?: any) => boolean)`
Define a guard. Receive a function as an argument. This function will receive the sequence of input, then should return a boolean value. For example, if the input is `match(1, 2, 3)`, a valid guard must be `(a, b, c) => a > b > c`.
#### `do(callback: function)`
Define a callback
#### `else(callback: function)`
Define a callback if no pattern maches
#### `catch(errorHandler: function)`
Define a callback if exception is throwed from callbacks
#### `end()`
Finish pattern match declaration chain.
#### `return(...value: any)`
Finish pattern match declaration and return the match value.
