# about the language

parser ebnf is a language inspired by extended backhaus-naur form. It supports nearly all of the functionality, however since the parser reads in a stream of terminals, the definition of terminal lexemes is done in the lexer definition. Thus, any terminal can be called without definition in the parser ebnf.

this extended grammar language adds many features over the basic/reduced form used directly by the parser:

* support for OR
* support for optional lexemes
* support for repetition
* support for grouping
* support for comments

Below is a rule written using ebnf:

```
arguments = word, [ { comma, word } ]; (* at least one but optionally many arguments *)
```

and the equivalent in bbnf, requiring many rules and with less clarity:

```
arguments = word
arguments = word,commawords
commawords=commawords,comma,word
commawords=comma,word
```
Below is a list of markers used to denote various functions, with examples:
```
function symbol  example
OR       |       comparison=term,greaterthan|lessthan,term;
optional [ ]     conditional=if,expression,block,[ else, block];
repeat   { }     addition=term,{ plus, term };
group    ( )     logical=(not,term)|(term,equals,term);
comment  (* *)   assign=var,assign,expression; (* assigns the result of the expression to var *)
```
### notes on comments
comments can only be placed at the end of a line, after a semicolon. They can only contain words and whitespace. Any other contents will cause unknown lexeme errors. This is because the ebnf->bbnf compiler was written with an older version of the lexer with worse support for priority. 

Note that an ebnf rule can incorporate whitespace throughout and its end is marked by a semicolon, not end of line.