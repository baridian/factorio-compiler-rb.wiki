## About the language
The parser reads in a language that takes on the form of a simplified backhaus naur form. A rule defining a non terminal is written as follows:
```
arguments=word,repeat
```
bbnf has no support for semicolons or comments; the end of a rule is marked by the end of the line. the non-terminal is on the left of the equals sign in the definition. When the lexemes on the right are matched, they're replaced by the non-terminal on the left. Each lexeme is seperated by a comma.
If a non-terminal can be formed two different ways, one can two definitions:
```
arguments=word
arguments=word,repeat
```
To implement a repetition use a self-recursive definition:
```
arguments=word,repeat
repeat=repeat,word
repeat=word
```
Make sure you always have a non-recursive option to avoid errors building the table.
bbnf also supports recursion to things other than the self. But it can only generate tables for true context-free grammars.
## marking the end of the grammar
bbnf makes use of a special "\_\_FINAL\_\_" marker, that if created marks the end of reductions. Do not use final on the right hand side of any rule, it will not be executed. Once the \_\_FINAL\_\_ reduction rule is done, that lexeme is returned and nothing else. Use it for the top level of the grammar.
# bbnf compilation
In this repository are config files for the lexer, parser and code generator to convert ebnf to bbnf. It's highly recommended to use ebnf due to the increased brevity and clarity and the ability to add comments