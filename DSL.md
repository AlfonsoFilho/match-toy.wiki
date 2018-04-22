
### DSL
So far, we covered how to use the library functions. Now, let talk about what makes Match-toy shines. As discussed above, the first argument of the `case()` function is not really a string. It is [Domain Specific Language](https://en.wikipedia.org/wiki/Domain-specific_language), designed to make patterns definitions easier.  [Other libraries](https://github.com/match-toy/match-toy#other-nice-projects-and-initiatives) have different approaches like object schemas or extending the language with macros _(macros are great BTW)_. But for the sake of expressiveness and simplicity Match-toy use a really powerful and straightforward declarative language. Right below, you'll find out everything you need to start using it.

#### Sequence of values
All patterns expect a defined order and length. If a given input doesn't match either, the evaluation fails and go to the next pattern.
```javascript
.case('1')
// Given 1 matches
// Given 1, 2 not matches

.case('1, 2')
// Given 1, 2 matches
// Given 1 not matches

.case('2, 1')
// Given 2, 1 matches
// Given 1, 2 not matches

```

#### Literal
The literal pattern is used when an equal value match is expected.
```javascript
                  // Supported types
.case('1')        // Numbers
.case('"string"') // String
.case('true')     // Boolean
.case('{ a: 1 }') // Objects
.case('[ 1, 2 ]') // Arrays
.case('{}')       // empty Objects
.case('[]')       // empty Arrays

.case('1, 2, 3')  // sequence of values  
.case('true, "text", { a: 1 }, [true, true]') // sequence of mixed values
```
#### Bind
The bind pattern assigns the matched value to a variable.
```javascript
// Bind any value to variable 'x'
.case('x')

// Bind the second value to variable 'x'
.case('1, x')

// Bind any values from the sequence respectively 
// to the variables 'a', 'b' and 'c'
.case('a, b, c')

// Bind the second item of an array to the variable 'second'
.case('[1, second]')

// Bind any value of the property b from an object
// to the variable 'myvar'
.case('{ a: 1, b: myvar')
```
#### Wildcard
This pattern will match anything, despite the value, then it is ignored. This is very useful for ignore irrelevant values inside a sequence or list. Another case is use wildcards as a final clause if none of the previous patterns matches.
```javascript
.case('_')      
.case('_, 2')   
.case('[2, _]') 
.case('{ a: 1, b: _ }') 

// Example of wildcard as final match
.case('0', () => 'zero')
.case('1', () => 'one')
.case('_', () => 'not binary')

// But remember, order is important
.case('_', () => 'not binary') // every value would match
.case('0', () => 'zero')       // unreachable
.case('1', () => 'one')        // unreachable


```
#### Typed
It is possible to use types in order to qualify the values.
```javascript
// Bind only string type value to the variable 'x'
.case('x:String')        

// Match any value that is a Number type
.case('Number')

// Bind the value of the property 'b' to
// the variable 'myvar', if it is a string
.case('{ a: Number, b: myvar:String }')

// Match an array where every item is a string
.case('[...]:String') 

```

Supported types: 
```javascript
.case('String')    // "what's the meaning of life"
.case('Number')    // 42
.case('Boolean')   // true
.case('Undefined') // undefined
.case('Null')      // null
.case('Array')     // []
.case('Object')    // {}
.case('Function')  // () => {/*code*/}
.case('RegExp')    // /a-z/
.case('NaN')       // Nan
.case('Date')      // new Date()

// Nullable is a special type. Any empty object,
// empty array, empty string, zero, undefined or null.
.case('Nullable')  // {}, [], '', 0, undefined, null
```

In can use 'custom types' by checking if the input is an instance of an Class/Function/Object:
```javascript

const red = new Color();
const result = match(red)
  .case('Color', () => 'it\'s a color') // true
  .else(() => 'it\'s not a color')
  .end()
```

#### Range
This pattern can match a range of values.
```javascript
.case('1..5')        // A range of numbers from 1 to 5
.case('1..5, 10')    // Numbers
.case('a..z')        // A range of chars from a to z
.case('A..Z')        // A range of chars from A to Z
.case('A..z')        // A range of chars from A to z, so something like (A, B, C ... Z, a, b, c ... z)
```

#### Rest
The rest pattern, is very similar to the rest operator of Javascript. 
```javascript
// Match an object with the property 'a' equal to 1 then
// capture the rest of the properties and assign to the variable 'others'.
// e.g.: given { a: 1, b: 2: c: 3 } then others === { b: 2, c: 3 }
.case('{ a: 1, ...others}')     

// Split an array by assigning the first item to the variable 'head'
// and the rest of the list to the variable 'tail'
.case('[ head, ...tail]')       

// Again, split an array binding the first two values
// but now, the rest of the list is ignored
.case('[ first, second, ...]')

// In this case, we capture the first the items and the last one.
// Every thing else in the middle is binding to dtoy variable.
.case('[ a, b, c, ...dtoy, z]')

// Match an array with one or more items
.case('[ ... ]')

// Match an object with one or more items
.case('{ ... }')
```

### Mapping
Mapping pattern allow us to define a pattern to be used over every item of an array or object. The is perfect when we need to filter and/or deconstruct a dataset. This is like an extension of the Rest pattern.
```javascript
const marvelCharacters = [
  { name: 'Spiderman', alterEgo: 'Peter Parker', type: 'hero' },
  { name: 'IronMan', alterEgo: 'Tony Stark', type: 'hero' },
  { name: 'Doctor Doom', alterEgo: 'Victor Von Doom', type: 'villain' },
  { name: 'Venom', alterEgo: 'Eddie Brock', type: 'villain' }
 ];

const getHeroes = match()
  .case('[...characters({ name: hero, type: "hero", ... })]')
    .do(({characters}) => characters)
  .end();

getHeroes(marvelCharacters);
/*
 the result will be:
 [
   { hero: 'Spiderman' },
   { hero: 'IronMan' }
 ]      
*/
```

#### RegExp
You can define regular expressions.
```javascript
.case('/^(http|https)/')
```

#### Logical Or
With the operator `|` you can combine multiple patterns in order to match one of them.
```javascript
.case('2 | 4') // will match either 2 or 4
.case('1, _ | 2, _ ')
// given (1, 2) then match
// given (2, 8) then not match
// given (3, 1) then not match
// given (3) then not match
```
#### Logical And
With the operator `&` you can combine multiple patterns in order to match all of them.
```javascript
// should match the input 2, 4 and bind 2 to the variable `x`
.case('2, x & _, 4')
```
#### As
The As pattern is tool to define alias for literals and groups.
```javascript

// Using with literals
.case('1, x@2, 3', ({ x }) => x === 2)
.case('200, resp@true', ({ resp }) => resp === true)

// Using with groups
.case('firstTwo@(1, 2), 3, 4', ({ firstTwo }) => firstTwo === [ 1, 2 ])

.case('all@(x, y, z)', ({ x, y, z, all }) => { 
  assert(x === 1)
  assert(y === 'two')
  assert(z === true)
  assert(all === [ 1, 'two', true ])
})  

.case('all@("one", x@"two")', ({ all, x }) => { 
  assert(all === ['one', 'two']);
  assert(x === 'two');
 })

// Using with lists
.case('list@[1, 2, 3]', ({ list }) => assert(list === [1, 2, 3]))

.case('list@[1, 2, last@3]', ({list, last}) => {
  assert(list === [1, 2, 3]);
  assert(last === 3);
})

// Using with objects
.case('hash@{ one: 1, two: 2 }', ({ hash }) => {
  assert(hash === { one: 1, two: 2 });
})

.case('hash@{ a@one: 1, b@two: 2 }', ({ hash, a, b }) => {
  assert(hash === { one: 1, two: 2 })
  assert(a === 1)
  assert(b === 2)
})

// You can reuse the key name for the alias with
// this syntax variation
.case('hash@{ one@: 1, two@: 2 }', ({ hash, one, two }) => {
  assert(hash === { one: 1, two: 2 })
  assert(one === 1)
  assert(two === 2)
})

// Using with mapping patterns 
.case('[...heroes{ name, type@: "hero", publisher@: String }]')
/* given ([ 
  { id: 0, name: 'Clark Kent', type: 'hero', publisher: 'DC' }
  { id: 1, name: 'Lex Luthor', type: 'villain', publisher: 'DC' }
  { id: 2, name: 'Luke Cage', type: 'hero', publisher: 'Marvel' }
 ]) then
   heroes: [
    { name: 'Clark Kent', type: 'hero', publisher: 'DC' }
    { name: 'Lex Luthor', type: 'villain', publisher: 'DC' }
    { name: 'Luke Cage', type: 'hero', publisher: 'Marvel' }
   ]
 }
*/

```
