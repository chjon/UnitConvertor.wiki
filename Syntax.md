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
CnvTerm   = AddTerm (':' CnvTerm)*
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

# Desired Syntax

## Input Format
Non-LL(1) EBNF:
```
Statement     = MathStatement
              | EditStatement
MathStatement = MathCnvTerm
MathCnvTerm   = MathAddTerm (':' MathCnvTerm)*
MathAddTerm   = MathMulTerm ('+' MathAddTerm)*
              | MathMulTerm ('-' MathAddTerm)*
MathMulTerm   = MathExpTerm ('*' MathMulTerm)*
              | MathExpTerm ('/' MathMulTerm)*
MathExpTerm   = MathRegTerm ('^' MathExpTerm)*
              | '(' MathAddTerm ')'
MathRegTerm   = Float Unit*
              | Unit Unit*
Unit          = Symbol
              | Symbol '^' Integer
              | Symbol '^' IntegerExpr

```