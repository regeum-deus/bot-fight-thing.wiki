# documentation
This is the list of symbols that are used in this language, the language uses a stack based approach in which data is pushed to, operated on, then popped from the stack.

> 1. : -> start of the loop, anything ran before this will be done before the program
> 2. ] <arg> -> push <arg> to the stack (<arg> must be a number, unless it is a register, registers are specified by the format 'r<num>')
> 3. [ -> pop the top of the stack off of the stack
> 4. \+ -> add the top two values of the stack, pop them and then push the result
> 5. \- -> subtract the top two values of the stack, pop them and then push the result
> 6. \* -> multiply the top two values of the stack, pop them and then push the result
> 7. / -> divide the top two values of the stack, pop them and then push the result
> 8. % -> do a modulus division on the top two values on the stack, pop them and push the result
> 9. ? <conditional> -> this is the conditional statement, it takes a list of conditions ended with a ‘:’ character. The conditional statements condition can be made up of the following
>    * < -> if the first is less than the second, continue, else skip the next line, pop them both
>    * \> -> if the first is greater than the second, continue, else skip the next line, pop them both
>    * = -> if the first is equal to the second, continue, else skip the next line, pop them both
>    * ! -> if the first is not equal to the second, continue, else skip the next like pop them both
> 10. x <direction\> -> attack in whatever direction is specified (< or \>) if a block is in the attacked cell, a block is gained
> 11. D <direction\> -> attack in whatever direction is specified (< or \>) with a range of 3 tiles, consumes a block
> 12. o <direction\> -> place a block in whatever direction is specified (< or \>), consumes a block
> 13. @ <direction\> -> look in whatever direction is specified (< or \>) by three tiles, and push them to the stack
> 14. m <direction\> -> move one tile in the direction specified (< or \>)
> 15. r<num> <val> ->  set register <num> to <val>, if <val> is equal to 'R' then pop the top off the stack and push it to register <num>. <num> must be a value between 0 and 9

for example, here is a bot that attacks if the enemy or block is in front of their right, otherwise they move right:
```
:
] 0
] @ >
" x command is an action, only one action may be taken per turn
? >:
x >
m >
```
you will notice that there is a comment saying the 'x' command is an action, only one action can happen per turn, all other commands will run, but no actions will be taken after the first.

i.e this bot will have some unexpected behaviour:
```
:
m >
x >
D <
m >
```
the bot will do this instead:
```
:
m >
x >
m >
```
to resolve this issue we can add some conditionals to only attack when necessary
```
:
" move and check if the cell at >1 is > 0
m >
@ >
] 0
" if so attack >1
? <:
x >
" pop irrelevant data
[
[
" attack if cell <1 is greater than zero
@ <
] 0
? <:
x <
" shoot bow if the second furthest is a player do the same if its third
] 2
? =:
D <
] 2
? =:
D <
" move
m >
```