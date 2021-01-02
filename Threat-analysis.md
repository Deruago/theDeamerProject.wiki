## What is Threat Analysis
Threat analysis is the same thing as people might refer to as "compiler errors and warnings".

Threat analyzers search for potential threats and warn the user about them. A threat could be some form of duplication, or a specific construction in your grammar that might cause stackoverflows in some parsers. Threatanalyzers check your language definitions searching for these "threats".

You are free to call threat analyzers, and display them. It is thus possible to ignore warnings and errors. Threats are mostly used as guidelines.

## Difference between "Error Threat" and "Warning Threats"
One might ask what the difference is between the error and warning variants used in threat analyzers. A simple guideline can be used to get the difference:
- If a target breaks given a threat, then the threat is considered an error threat.
- If a threat does not break targets, but can be bad for a language definition. It is considered a warning threat.

## How to use threat analyzers?
It is as simple as calling the threat analyzer and giving them the neccessary input definitions. E.g. a language-threat analyzer requires a LD.

Example:
```cpp
auto langThreatAnalyzer = deamer::threat::analyzer::languagedefinition::LanguageDefinitionThreatAnalyzer(language_definition);
auto threatData = langThreatAnalyzer.AnalyseLanguageDefinition();

if (threatData.empty()) // check if there were no warnings or errors
{
    std::cout << "No errors or warnings! Continuing with generation!" << std::endl;
}
else
{
    auto threatPrinter = deamer::threat::ThreatPrinter(threatData); // set up threat printer
    threatPrinter.Print();                                          // used to print all threat data given to the printer
    if (langThreatAnalyzer.DoesThreatDataContainErrors(threatData)) // check if there were some errors
    {
        return -1; // We found fatal errors so we wont continue
    }
}
```

## How to skip specific threats?
You can modify the threat analyzer to skip specific threats, by specifying the skipped threats as overload of the "AnalyseLanguageDefinition" function.
Example:
```cpp
using namespace deamer::threat::analyzer::languagedefinition;

auto langThreatAnalyzer = LanguageDefinitionThreatAnalyzer(language_definition);
auto threatData = langThreatAnalyzer.AnalyseLanguageDefinition({
    LanguageDefinitionThreat::unusedTerminal // skip unusedTerminal threat test
    });
```