## What is DLDL?
DLDL is a language which generates LD's for Deamer. It is very useful for creating a simple language quick and easy.

The syntax of DLDL is has little to none duplication, making it easier to write a specification.

## DLDL conventions and rules
- A DLDL definition always ends with a single comment specifier: "/".
- A DLDL filename has no extensions if it is a mixed lexer-parser definition. (This will change later)
- The first non terminal in a mixed lexer-parser definition is called "prog" or "program" and exists of 1 production rule.

Example of a DLDL mixed grammar:
```DLDL
DELETE: ESCAPE_CHARS    [\t\r\n]
DELETE: SPACES          [\s]+

IGNORE: LEFT_BRACKET    [{]
IGNORE: RIGHT_BRACKET   [}]

VARNAME                 [a-zA-Z]+[a-zA-Z0-9]*

/ prog is our starting symbol and should only contain 1 non terminal.
prog
    stmts

stmts
    stmt stmts
    EMPTY

stmt
    encapsulated_name

encapsulated_name
    LEFT_BRACKET name RIGHT_BRACKET

name
    VARNAME
    encapsulated_name
    EMPTY

/
```

## DLDL terminals and nonterminals
In DLDL "Mixed lexicon and cfg" definition, terminals and nonterminals are determined based on whether the symbol has production rules.
- If a symbol has no production rules it assumes that the symbol is a terminal.
- If a symbol has production rules it assumes that the symbol is a nonterminal.

Example:
```DLDL
/ this is a terminal symbol
VARNAME [a-zA-Z]+[a-zA-Z0-9]*

/ this is a non terminal
prog
    stmts
```

## DLDL abstractions
DLDL has also support for abstractions. Abstractions are high level constructs that can optimise various programs, it can also be used to show more intent.
Example:
```DLDL
DELETE: SPACES [\s]+

TERMINAL:    VARNAME [a-zA-Z]+[a-zA-Z0-9]*
NONTERMINAL: prog
    stmts
```

The following abstractions are currently supported:
- DELETE
- IGNORE
- GROUP
- TERMINAL

## How to generate stuff with DLDL?
Now we know how to write DLDL code, how can we generate a LD for Deamer with it?

### Linux
Make sure to have DLDL installed before continuing!

1. Open the terminal
2. type `DLDL [insert the DLDL file]`
3. wait for it to compile and generate everything
4. type `ls`. If everything went well, you should now have a file called `[insert lang name]Compiler`. This is the binary that is your basic compiler.

## What to do when DLDL doesn't seem to generate code?
Well there could be several causes to this:
1. Invalid grammar caused a threat analyzer to return an error threat. Meaning the compiler hasn't been generated.
2. Usage of experimental/reserved functions of DLDL. DLDL has some experimental stuff that could break.
3. User error. DLDL has some rules that the user needs to follow, not following them guarantees problems.
4. You don't have the correct c++ compiler.
5. A bug in DLDL.