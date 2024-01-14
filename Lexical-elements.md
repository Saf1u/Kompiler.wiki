## Atomic lexical elements of the language
|    |  |        |
| -------- | ------- |---------|
| id |::= |letter alphanum*|
|alphanum| ::= |letter or digit or _|
|integer |::= |nonzero digit* or 0 |
|float |::= |integer fraction [e[+ or −] integer] |
|fraction| ::=| .digit* nonzero or .0 |
|letter |::=| a..z or A..Z|
|digit |::=| 0..9|
|nonzero |::=| 1..9|

## Operators, punctuation and reserved words
|    |  |        | | | | |
| -------- | ------- |---------| ---------|--------- |--------- | ---------|
|== |  +  | or | ( | ; | integer | while | localvar|
|<> | - | and |  ) | , | float | if | constructor |
|< | * |  not | { .| void |  then | attribute |
|> | / | }  |:  | class | else | function | |
|<= |  =  | [ | => |  self  | read  | public| |
|>=  | ]  | :: | isa  |write  |private| | | 
||return| | | | | | |

## Comments
- Block comments start with /* and end with */ and may span over multiple lines.
-  Inline comments start with // and end with the end of the line they appear in.