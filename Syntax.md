# Current Context Free Grammar

## File format
Non-LL(1) EBNF:
```
File        = Statement*
Statement   = Unit ';'
            | Prefix ';'
Unit        = BaseUnit
            | DerivedUnit
BaseUnit    = Symbol
DerivedUnit = Symbol ':' ScaleFactor ',' (SymMapping ',')* Unit
Prefix      = Base ':' SymMapping (',' SymMapping)*
SymMapping  = Symbol ' ' Exponent
Symbol      = ([a-z] | [A-Z] | '_')+
ScaleFactor = Float
Base        = Float
Exponent    = Integer
```

## Input format
Non-LL(1) EBNF:
```
Statement = AddTerm
AddTerm   = MulTerm ('+' AddTerm)*
          | MulTerm ('-' AddTerm)*
MulTerm   = ExpTerm ('*' MulTerm)*
          | ExpTerm ('/' MulTerm)*
ExpTerm   = RegTerm ('^' ExpTerm)*
          | '(' AddTerm ')'
RegTerm   = Float Unit
          | Unit
Unit      = UnitTerm ('*' Unit)*
          | UnitTerm ('/' Unit)*
UnitTerm  = Symbol
          | Symbol '^' Integer
```
