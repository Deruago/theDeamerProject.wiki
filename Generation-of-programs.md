## Prerequisite
Before you can start generating programs, tools, and integrations. You need to have a [language definition](https://github.com/Deruago/theDeamerProject/wiki/Language-Definition).


## Generating a specific program
If you have a LD and want to generate a specific program, it is as simple as using the "program generator" class.
Lets suppose you want to generate a lexer. You need to do the following to generate the lexer:
```cpp
auto language_definition = language_definition_builder.GetLanguageDefinition(); // retrieve your LD
auto lexerGenerator = LexerGen(LexerType_t::flex, language_definition);         // set up lexer generator
lexerGenerator.Build();                                                         // build the lexer
lexerGenerator.WriteOutputToFile();                                             // write to file
```

Sometimes some programs depend on other programs to be generated, if this is the case you are required to generate both programs.
There are also "combined generators", these generate multiple programs in one go. This can reduce the creation overhead.

One such combined generator is the "LanguageGenerator", it generates the lexer, parser and some extra default files. If a lexer or parser requires some interaction with another program, the langGen will automatically solve that:
```cpp
auto language_definition = language_definition_builder.GetLanguageDefinition();                  // retrieve your LD
auto languageGen = new LanguageGen(LexerType_t::flex, ParserType_t::bison, language_definition); // set up language generator
languageGen.Finish();                                                                            // generate the language
```

If you need/require the generation of AST classes, there is a separate "ast generator" class:
```cpp
auto astGen = AstGen(language_definition, AstBuilderType::visitor); // set up ast generator
astGen.CreateAstNodes();                                            // generate ast classes
```
## Which programs should be generated together
As mentioned earlier, some programs can rely on other programs to be generated. It is thus recommended to generate the following groups together:
- Lexer, Parser and Ast classes. (Lexer and Parser using the LangGenerator)