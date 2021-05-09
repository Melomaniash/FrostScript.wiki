A when expressions is essentially an if expression with a fancy syntax.
The first clause that returns true will have it's body returned. If none are true, the default will then be returned. This means that the default clause is mandatory.

When expressions can be nested

## BNF

```
"when"
("|" expression "->" expression)*
"|" "->" expression
```

## Examples:
```
// x is 3 
var x = when 
	| false -> 1
	| false -> 2
	| true -> 3
	| -> 4
```

```
// x is 4
var x = when 
    | false -> 1
    | false -> 2
    | false -> 3
    | -> 4
```
```
// x is 3
var x = when 
    | false -> 1
    | false -> 2
    | true -> when
         | true -> 3
         | -> 4
    | -> 5
```
