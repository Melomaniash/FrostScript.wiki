## BNF

```ebnf
when =
"when" "{" (expression "->" expression)* "->" expression "}";
```

## Explanation

A when expressions is essentially an if expression with a fancy syntax.
The first clause that returns true will have it's body returned.
```cs
// x is 3 
var x = when 
{ 
    false -> 1,
    false -> 2,
    true -> 3,
    -> 4
}
```

If none are true, the default will then be returned. Therefore, the default clause is mandatory.
```cs
// x is 4
var x = when
{
    false -> 1,
    false -> 2,
    false -> 3,
    -> 4
}
```
When expressions can be nested
```cs
// x is 3
var x = when 
{
    false -> 1,
    false -> 2,
    true -> 
        when {
            true -> 3,
            -> 4
        },
    -> 5
}
```
