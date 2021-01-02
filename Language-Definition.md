## What is a language definition

A language definition (LD) in Deamer, is a definition that describes some language. A language definition exists of multiple smaller definitions, which describe a very specific part of the language. E.g. a context free grammar is used to syntax of a language. The smaller definitions are called "Language Property Definitions" or "LPD".

## What Language Property Definitions are supported?

This depends on which version of Deamer you are using.

### Deamer 1.0.0
- Lexicon
- Context free grammar

## How to create a Language Definition?

One can create LD's in several ways:
- Using the LD-builders directly
- Using the macro abstraction header (uses the LD-builders)
- Using [DLDL](https://github.com/Deruago/DLDL), a language which generates language definitions for Deamer

The prefered way of creating LD's is using DLDL directly, and generating the source code for Deamer from DLDL specifications.

We will give small examples on how one can generate a lexicon specification and context free grammar specification.

### Setting up (general) and some conventions
First of all create a function to put the generation of your LD in. We use the main() function of cpp to do this.
- We will call the file that generates the LD the "[lang name]Generator.cpp". This is usefull as this indicates to other users, that the file is used to generate your language.
- It is a convention to have the variable name of the object created by the LD builder to be the same as the first string argument.

### Using the LD-Builders directly
LD Builders are useful as they can generate language definitions very easily using a simple API, they can automatically auto complete stuff, and handle some errors that the user might make.
#### Create standard nodes (Terminal symbols)
```cpp
//type       | name   | LD Builder                 | target | name   | regex which matches the node name
deamer::Node* VARNAME = language_definition_builder.AddNode("VARNAME", "[a-zA-Z]+[a-zA-Z_0-9]*");
```
#### Create specialised nodes
```cpp
//type       | specialised node    | LD Builder                 | special target | specialised node     | regex
deamer::Node* RIGHT_SQUARE_BRACKET = language_definition_builder.AddIgnorableNode("RIGHT_SQUARE_BRACKET", "[\\]]");
```
#### Create types (Nonterminal symbols)
```cpp
//type       | name | LD Builder                 | target | name
deamer::Type* STMTS = language_definition_builder.AddType("STMTS");
```
#### Create rules (production rules)
```cpp
//LD Builder               | target      | type | tokens that the production rule exist of
language_definition_builder.AddRuleToType(STMTS, {STMT, STMTS});
//LD Builder               | target      | type | {} is the same as EMPTY_RULE or EMPTY or Epsilon
language_definition_builder.AddRuleToType(STMTS, {});
```
### Using the macro abstraction header
As using the LD Builders can give a lot of frustration, there is macro abstraction header available which vastly simplifies the whole process.
Also note that when using these macro's, using a semicolon to end the expression is optional.
#### Setting up file for using the macro abstraction header
```cpp
//Set currentLangDef macro, this macro is needed as it is used to automatically target the LD builder
#ifdef currentLangDef
#undef currentLangDef
#endif
//                    | Name of the LD Builder
#define currentLangDef language_definition_builder

// Set up LD Builder with desired settings
LanguageDefinitionBuilder language_definition_builder = LanguageDefinitionBuilder();
language_definition_builder.SetTypeContinuation(TypeContinuation_t::vector);
```
#### Create standard nodes (Terminal symbols)
```cpp
//   name    | regex
NODE(VARNAME, "[a-zA-Z]+[a-zA-Z_0-9]*")
```
#### Create specialised nodes
```cpp
//         specialised node     | regex
IGNORENODE(RIGHT_SQUARE_BRACKET, "[\\]]")
```
#### Create types (Nonterminal symbols)
```cpp
//   name
TYPE(STMTS)
```
#### Create rules (production rules)
```cpp
//   type | tokens
RULE(STMTS, STMT, STMTS)
//   type | EMPTY_RULE or EMPTY, indicates empty production rules
RULE(STMTS, EMPTY_RULE)
```
### Using DLDL
DLDL is part of the DeamerProject and is used for generating LD's and LPD's for Deamer. It simplifies the whole process even more than and allows for more high level abstractions. It is thus recommended to use DLDL to generate LD's for Deamer.

If you want more information about DLDL go the DLDL wiki.
#### Structure of DLDL
```DLDL
/ All DLDL files end with a single empty comment
DELETE: NEWLINE [\n]
VARNAME [a-zA-Z]+[a-zA-Z0-9]+
STMTS
	STMT STMTS
	EMPTY

/
```
#### Terminals
```DLDL
/ name       | regex, spaces are included. Making it: "regex [:]*"
TERMINAL_ regex [:]*

/ name | regex
VARNAME [a-zA-Z]+[a-zA-Z0-9]+
```
#### Nonterminals and Production rules
```DLDL
/ name
NONTERMINAL_ / type is deduced based on whether it has production rules
	EMPTY / production rule
```
#### Abstractions
Abstractions are high level constructs that modify objects in varies places. Abstractions some examples for what it is useful for:
- Optimise the AST automatically
- Show more intent
- Modify behaviour of specific part of process(E.g. deleting a character in the lexer)
```DLDL
/ Abstractions are in the form: [Abstraction name]:
IGNORE: LEFT_BRACKET [{]
```

## How to retrieve a LD from a LD-Builder?
The LD-Builders have specific functions to retrieve the object they were building:
```cpp
auto language_definition = language_definition_builder.GetLanguageDefinition();
```