# Wolfram Word List

A list of words generated with the Wolfram Language that should all be valid Scrabble words (i.e., words in the dictionary that are neither proper nouns nor acronyms).



The word list was generated with the following Wolfram Language code:

```wl
wordList=Select[Select[DictionaryLookup[] , StringMatchQ[#, RegularExpression["^[a-z\-]+$"]]&], StringLength[#] <= 7&];
properNouns=TextCases[wordList, "ProperNoun"];
Print[DeleteCases[wordList, Alternatives @@ properNouns]];
```
