The factorio HDL uses a C-style language to define circuits. The circuit that appears last is the main circuit. circuits work similarly to functions, in that they take inputs in the form of arguments and return values. They have init stages, support variable assignment and conditionals.

# Circuits
A circuit definition must be placed at the top level of the program. A circuit cannot be defined within another circuit. Circuits are marked using the pattern

```
circuit name(argument1, argument2)
{
...
return result;
}
```

where name is the name of the circuit, and argument1 and argument2 represent the values needed as input. Once a circuit has been defined, it can be called by another circuit.

```
var value = name(a, b);
```

## layout of a circuit

inside the block of a circuit (marked by the braces), are first the variable declarations. These mark the variables that are used within the circuit and are not coming from the arguments passed in. They can either have no value or they can be the output of a circuit if defining them with a circuit call.

```
var state;
var value = name(a, b)
```

Both of these are valid inits. Note all inits must happen at the top of a function, once an assigned is encountered its presumed all variables have been declared. Another var will cause an unrecognized lexeme error.

After the declarations are the assignments and conditionals. An assignment stores the output of an expression in a variable. A conditional follows the form of `if(expression) block else block`. If the expression evaluates to true then the block inside will be passed all the values in the top level of the function. This is a bit of a weird concept, so here's an example:

```
circuit memcell(set,enable,input)
{
  var mem, output;

  if(set > 0)
  {
    mem = input;
  }
  else
  {
    mem = mem;
  }

  if(enable > 0)
  {
    output = mem;
  }

  return output;
}
```
set and enable are arguments, so their values exist at the top level of the circuit. Similarly, any declared variable exists at the top level.
So the value of output exists on the same circuit network as set, enable, input and mem. However, mem can only be assigned to mem or input when one of the blocks is being executed. When set > 0, All the values on the top level are passed through as the input to all of the functions in that block (so input now equals whatever input is, not 0).

This is accomplished by placing all the inputs to a block in a conditional in the same circuit network that's separate from the top level circuit network. When the if expression is true, it flips a decider combinator that allows everything in the top level to pass into that block.

There may be another block in there, but again access is controlled by that conditional's expression. conditionals can appear as an if statement and a block or as an if else statement. There currently is not support for else if. 

The return statement controls what signals are passed through into a separate circuit for the output. This is then tied into the caller circuit.
## Expressions
All C operators are supported with the same operator precedence, except >= and <=, because of an oversight. This will be corrected eventually. The behaviour can be modelled using > || ==. 
## The main circuit

the main circuit, the one at the bottom, is the only one that matters. As it calls other circuits, those are built separately and tied in. If a circuit isnt called by any other circuits that are eventually called by the main circuit, it will not be in the output circuit. 