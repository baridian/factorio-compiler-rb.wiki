# about the language
This language is really straightforward. The left hand side of a rule defines the name of a terminal lexeme, the right hand side defines the regular expression that needs to be met to create the rule. Additionally, **there can only be one definition and one regex for each terminal** For instance:

```
decimalnumber=/\d+/
```
the end of the rule is marked by the end of the line, regex is marked by forward slashes.
Rules higher up are given priority; if 2 match then the one higher is deemed to match.
This means that if a string can match 2 patterns, e.g. && matching bitwise and (/&/) and logical and (/&&/) than logical and can be placed higher since it wont match a single ampersand.

### The \_\_ignore\_\_ terminal
if a string matches the pattern for this terminal, the results are simply discarded. No ignore terminal will be part of the final result. This is useful for discarding whitespace and comments. It's also recommeded to place this high up in the definition file so a number being matched in a comment (for instance) is discarded.