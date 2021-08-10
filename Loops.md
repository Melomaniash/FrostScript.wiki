# Loop
```ebnf
loop = ( "for" id "=" expression ("while" expression)? (("increment" | "decrement") id "by" expression)? |
         "while" expression (("increment" | "decrement") id "by" expression)? )

       "{" (expression)* "}" ;
```

A for loop has four parts. A *bind*, a *condition*, an *assignment* and a *body*.
```fs
//bind
for i = 0
// condition
while true
//assignment
increment i by 1 {
    "body"
}
```

The bind statement is used to create a local binding that only exists within the scope of the loop. this includes the condition and the assignment. <br />
The condition, the loop will continue as long as the condition remains true. The condition is re-evaluated at the start of every iteration. <br />
The assignment, this increments or decrements the variable given *by* the result of the given expression; In This case 1 <br />
The body is series of statements that are run at each iteration of the loop. <br />

All parts are optional, however there must be a For (bind) or a While (condition) clause. <br />
Additionally, the clauses must be in the order *bind*, *condition*, *assignment* 

```fs
while true {
    print : "infinite loops"
}
```

If the While clause is omitted. The loop will continue infinitely
```fs
for i = 0 increment i by 1 {
    print : "infinitely looping, loop " + i
}
