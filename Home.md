
# project uml:
![](https://media.discordapp.net/attachments/722278466380365864/1052703031478722670/image.png)

# languages:
[lexer regex def](https://github.com/baridian/factorio-compiler-rb/wiki/Lexer-regex-def)

[parser native reduced backhaus-naur form (bbnf)](https://github.com/baridian/factorio-compiler-rb/wiki/parser-native-reduced-backhaus-naur-form-(bbnf))

[parser ebnf (with restrictions)](https://github.com/baridian/factorio-compiler-rb/wiki/Parser-ebnf-(with-restrictions))

[factorio hardware description language (fhdl)](https://github.com/baridian/factorio-compiler-rb/wiki/Factorio-Hardware-Description-Language)

[factorio intermediate code](https://github.com/baridian/factorio-compiler-rb/wiki/Factorio-Intermediate-code-language)

# High level overview:
## main
main runs the core processes of the program. This really only needs to be one code block, but I've split it into 2 with a marshalling mechanism. Generating the parse table for the factorio intermediate language is really time consuming since it has over 150 states, so there's a switch to marshal off the parser and load it at runtime instead of assembling a new one.

The basic process for running the compiler is as follows:
1. generate the fhdl bbnf from the fhdl ebnf file.
2. use the fhdl lex def, fhdl bbnf, and fhdl->interm codegen defs to set up the compiler.
3. convert fhdl to intermediate code
4. run optmizations on the intermediate code
5. convert the intermediate code to combinator objects
6. place combinators on 2d space
7. generate blueprint string

## lex
a simple lexer. It reads in a list of terminal names and regexes. The lexer then stores this. As an input stream comes in, it tries to match it against the regexes its storing. Rules at the top have highest priority, so if a string matches 2 regexes the one higher up in the file is selected. the __IGNORE__ term will cause the lexer to toss the data matched to it. It will not be part of the output array.

Once a string matches, that segment of the string is sliced off, wrapped up with the rule it matched into a terminal lexeme and placed in the array. This continues until the string is empty, then the array is returned.

If the string cannot be matched against any rule, an error is raised.

## parse
an LR(1) parser.
### generation
rules are read in in bbnf, defining a left hand nonterminal and right hand lexemes. A rule in bbnf reduces the right hand terms down to the left hand term. The parser begins generation by finding all the rules that define __FINAL__, a special rule that marks the complete grammar. Once these rules have been collected, the parser generator places markers at the start of each rule. These rules are then "expanded", meaning if the marker is in front of a nonterminal, that nonterminal's rule is added to the state with a marker at the front. This is repeated until all the terminal leaves are reached.
```
grammar rules:
__FINAL__=expression
expression=term,operator,value
term=value
operator=plus
operator=minus

rules defining final:
__FINAL__=^expression

expansion:
__FINAL__=expression
expression=^term,operator,value
term=^value
```
Note the operator definitions aren't part of the expansion, since the "add definition of term the cursor is in front of" doesn't reach it. If the cursor is in front of a terminal we don't need to define it, hence why value isn't expanded. 
To generate the next state, we move the cursor forward one position and include all the rules from the previous state that also have that symbol. Then we expand the rules again.

We continue like this until all the states have been generated. below are the states for the example:
```
state 0:
__FINAL__=^expression
expression=^term,operator,value
term=^value
state 1:
__FINAL__=expression^
state 2:
expression=term^operator,value
operator=^plus
operaotr=^minus
state 3:
term=value^
state 4:
expression=term,operator^value
state 5:
operator=plus^
state 6:
operator=minus^
state 6: 
expression=term,operator,value^
```
The next step is to add actions. If the marker is at the end of a rule we add a reduce action for all of the expression's *follows*. we find follows by looking at all the lexemes that occur immediately after the left hand side of our rule, and then expanding those and only keeping the terminals.
For that state and those specific terminals, a reduce action including the rule to use for reduction is placed in that cell.

For all the states that have the cursor in front of a terminal, place a shift-X in the cell for the current state and the terminal, where X marks the state that shows the marker now *after* that terminal as it traverses the expression.

For all the states that have the cursor in front a non-terminal, place a goto-X in the cell for the current state and the non-terminal, where X marks the state that shows the marker now *after* that non-terminal as it traverses the expression.

Identical states can now be removed and reduced down.
### running the parser
now that the table has been generated, running the parser is relatively simple. With the array of lexemes acting as a queue, peek at the lexeme at the front. This is the lookahead. start in state 0. The stack at the start is empty.

If the lexeme on the top of the stack is a non-terminal and has a goto, push the current state onto the stack and goto the state.

If the action at the current state and the lookahead is a shift, push the first symbol in the queue onto the stack, then push the current state on, then goto the state in the shift action.

If the action at the current state and the lookahead is a reduce, pop symbols off the stack until all the symbols needed to apply the rule have been acquired. Then push the new non-terminal onto the stack. The new state is the last state number popped off the stack.

If the action at the current state and the lookahead is DONE, exit the parser and return the final non-terminal

If there is no action, raise an error. The input is invalid or the parser grammar is wrong.

## codegen

Code generation is accomplished via tree transformations. Small rules are written that show various smaller trees. each rule has a reduction to turn that tree into a single lexeme, a rule to show what the new content is for the new lexeme, a rule for what the new contextual info is thats also stored in the lexeme, and a rule for what to output. When no rules can be applied to reduce the tree an error is raised. The code generator reduces the tree down to a single lexeme then returns the output.
The code generator simply looks for places to apply these rules and does so continuously.