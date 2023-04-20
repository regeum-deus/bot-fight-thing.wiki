# documentation
This is the list of symbols that are used in this language, the language uses a stack based approach in which data is pushed to, operated on, then popped from the stack.

> 1. : -> start of the loop, anything ran before this will be done before the program
> 2. ] <arg> -> push <arg> to the stack (<arg> must be a number)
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