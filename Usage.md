

#### Declaring patterns
The `case()` functions are used to define patterns and callbacks:
```javascript
const myFunc = match()
  .case('1', () => 'one')
  
  // every bound variable is passed into an object 
  .case('x, 1', (boundVars) => 'X is ' + boundVars.x) 
  
  // using es6 destructuring, things looks much better
  .case('2, y', ({ y }) => `Y is ${y}`) 

  // you can use values as well
  .case('0, 0', 'zero') 
  .end()

myFunc(2, 1); // === 'X is 2'
myFunc(1); // === 'one'
myFunc(2, 3); // === 'Y is 3'
myFunc(0, 0); // === 'zero'

```
The first argument is a string under javascript point of view. But it is not a simple string. Actually, this is a [DSL](#dsl) with which we can express the pattern easier than using a complicated data or function structures.

You can define patterns as much as you want. As you can notice in the example above when the first pattern matches the related callback is invoked. Then every variable is passed as an object member. So keep in mind that order is important.


#### Guards
Guards are a way to declare a condition. It is defined with `when()`:
```javascript
const myFunc = match()
  .case('x', ({x}) => `${x} is even`).when(({x}) => x % 2 === 0)
  .case('x', ({x}) => `${x} is odd`)
  .end()

myFunc(2); // === '2 is even'
myFunc(3); // === '3 is odd'

```
In this case, the pattern is exactly the same. But since there is guard defining a condition, `myFunc` returns different values. The guard function will receive the matched values, just like the `case()` callbacks.

Only one guard per pattern is allowed:
```javascript
const myFunc = match()
  .case('x, y', () => 'are equal').when(({x, y}) => x === y)
  .case('x, y', () => 'x > y').when(({x, y}) => x > y)
  .case('x, y', () => 'x < y').when(({x, y}) => x < y)

  .case('x, y', () => 'wrong')
    .when(({x, y}) => !!x)
    .when(({x, y}) => !!y)  // more than one when() throws an error

  .case('x, y', (() => `${x}, ${y}`))
  .end()

```

#### Do
Alternatively, you can define the pattern callback using the `do()`:
```javascript
const myFunc = match()
  // Common (and recommended) syntax
  // case(<pattern>, <callback>).when(condition)
  .case('x, y', () => 'x < y').when(({x, y}) => x < y)
  
  // `do` syntax
  // case(<pattern>).do(<callback>).when(condition)
  .case('x, y').do(() => 'x > y').when(({x, y}) => x > y)
  
  // `when` and `do` inverted
  // case(<pattern>).when(condition).do(<callback>)
  .case('x, y').when(({x, y}) => x > y).do(() => 'x > y')
  
  // Or even you can use only `case`
  // case(<pattern>, <callback>, <condition>)
  .case('x, y', () => 'are equal', (x, y) => x === y)
  .end()

```

#### Else
If there is no match, the default return value is `undefined`:
```javascript
const myFunc = match()
  .case('1', () => 'one')
  .end()

myFunc(3) // === undefined

```
But you can use an `else()` in order to handle no matching cases.
```javascript
const myFunc = match()
  .case('1', () => 'one')
  .case('2', () => 'two')
  .else(() => 'I give up gracefully')
  .end()

myFunc(1) // === 'one'
myFunc(3) // === 'I give up'

```

#### Catch
Sometimes our callbacks may throw an error for some reason. Because of that, they are wrapped into a try..catch.
```javascript
const myFunc = match()
  .case('true', () => JSON.parse('wrong json syntax'))
  .end();

myFunc(true) // === Match error: SyntaxError: JSON.parse...
```
With `catch()` you can define a function to handle this cases for a better response or some kind of recovery strategy.
```javascript
const myFunc = match()
  .case('true', () => JSON.parse('wrong json syntax'))
  .catch((e) => 'Oh! No! Not again.')
  .end();

myFunc(true) // === 'Oh! No! Not again.'
```

#### Nesting
You can achieve nesting matching by simply creating a new pattern match inside the callback:
```javascript
const myFunc = match()
  .case('0', () => 'is zero')
  .case('_, x', ({x}) => match()
    .case('y', () => 'Y is even').when(({y}) => y % 2 === 0)
    .case('y', () => 'Y is odd')
    .return(x))
  .end();

myFunc(2, 2) // Y is even
```
