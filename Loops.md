# For
```ebnf
for = "for" bind ("to" | "downto") expression "{" (statement)* "}" ;
```

A for loop has three parts. A *bind statement*, an *expression* and a *body*.

The bind statement is used to create a local binding that will be either incremented or decremented during the loop.
The expression is a bool expression that when false, ends the for loop.
The body is series of statements that are run at each iteration of the loop

```fs
// bind statement
for let i = 0
// end expression
to i < 10 {
    // body
}
```

If the for loop uses the "to" keyword, the variable declared in the binding will be *incremented* by 1, if "downto" is used, the variable will be *decremented* by 1

```fs
for let i = 0
to i < 5 {
    print i
}

// the following will be printed to the console
// 0
// 1
// 2
// 3
// 4

for let i = 0 
downto i > -5 {
    print i
}

// the following will be printed to the console
// 0
// -1
// -2
// -3
// -4
```

# While
```ebnf
while = "while" expression "{" (statement)* "}" ;
```

A while loop has two parts. An *expression* and a *body*.
```

while 
true {
    //body
}
