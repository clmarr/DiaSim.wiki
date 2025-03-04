DiaSim operates by 'realizing' sound changes (which you specify in your cascade) upon a lexicon of etyma. Each etymon is a series of phonological segments ("symbols").

Each phonological segment in DiaSim corresponds to a unique series of customizable phonological features.

# Features

Features can be marked as positive, negative, or unspecified - denoted with `+`, `-`, and `0`, respectively. Every phonemic symbol explicitly specified in the cascade or lexicon must be able to be tied to one of these three values for every feature defined. Typically, this is done by giving the symbol an entry within the symbol definitions file.

Features in DiaSim can be anything - there is nothing necessitating that their names be descriptive or reflective of any actual phonological notions. By default, the features used are from the received 'canonical' set of features typically used by phonologists. However, how you use features is completely up to you -- simply modify the symbol definitions to fit your desired feature set.

## Feature Implications

To reflect the fact that features can become specified or unspecified as another feature changes, DiaSim supports _feature implications_.

One example of a useful feature implication is the following intuition:

_If a phoneme is not [+long], then it cannot be [+superlong] Conversely, if a phoneme is [+superlong], then it must also be [+long]._

This would be represented in feature implications as follows:

```text
-long:-splng
+splng:+long
```

Now, if any rule in the cascade applies `-long`, it will also apply `-splng`, and any rule that applies `+splng` will also apply `+long`. This ensures that these constraints are enforced.

# Symbols

A symbol is a unit with some segmental linguistic relevance. By default, the set of symbols is set up to correspond with IPA symbols. For example, `m`, `aː`, and `t͡ʃ` are all default symbols in DiaSim. It is important to note that 'symbol' is not synonymous with 'character'ǃ One symbol may consist of multiple unicode characters; for this reason **each individual symbol must be separated from its neighbors with a space!** Spaces are vital in the cascade and lexicon to show where one symbol ends and another begins. If characters are not separated by a space, they will be parsed by DiaSim as one symbol.

## Symbol Definitions File

To control which features are attributed to symbols, use the **symbol definitions** file. By default, DiaSim looks for a file called `symbolDefs.csv`, although this can be customized with the command-line flag `-symbols` (for information on command-line flags, see the README.md file included in the DiaSim repository).

The symbol definitions file follows the CSV (Comma-separated values) format, where each column is delineated by a comma and each row is delineated by a new line. CSV files can be opened in MS Excel (be sure to use the UTF-8 encoding when opening and saving for proper character support) or in a text editor like Notepad.

The symbol definitions file is easily customized. The format is as follows:

- Topmost row: The header containing the names of features to which each column will be attributed. The very first entry must be `SYMB`; this is not a feature, but rather a placeholder, since the first column holds symbols rather than feature specifications. The default header looks like this: `SYMB,syl,son,cons,cont,delrel,lat,nas,strid,voi,sg,cg,ant,cor,distr,lab,hi,lo,back,front,round,tense,rtr,long,splng,stres,prim`.

- Additional rows: Each row after the header is the definition for a symbol. The first entry is the actual symbol which is to be tied to the feature specifications; the entries after it are specifications of `+`, `-`, or `0` for each feature. For example: `ʃ,-,-,+,+,0,-,-,+,-,-,-,-,+,+,-,-,-,-,+,-,0,-,-,-,0,0`. In tandem with the sample header above, this tells DiaSim that the symbol `ʃ` has the features `-syl`, `-son`, `+cons`... etc.

## Diacritics

Diacritics are an optional feature that can be used by including the flag '-diacrit' (without quotes) in your call of DiaSim. By default, if just '-diacrit' is deployed, the diacritics used will be those defined in the file 'currentSymbolDiacriticDefs.txt'. If you would like to use a different set of diacritics, place the file location after '-diacrit' in your call of DiaSim. 

Each line of the diacritic file defines a diacritic as a feature matrix, and is to be written as follows: 

```text
 ʰ = +sg $aspirated
 ʷ = +lab,+hi,+back,+round $labiovelarized
```

To the left of the ' = ' ('=' surrounded by spaces) is the diacritic being defined. To the right are features it indicates. This could be just a single feature (as seen in the first line), or it could be multiple features (as seen in the second). When defining new symbols during runtime, DiaSim will prefer to add as few diacritics as possible, thus preferring one that covers more feature specifications if necessary -- but not if any of these specifications mismatch the "target" feature vector, i.e. the feature vector being defined (see below). 

Why use diacritics? Diacritics are used to "define", or pair, new symbols to unseen feature combinations -- the "target (feature) vector" -- during runtime as necessary, by combining existing symbols ("base symbols") with diacritics as defined in the diacritics file. 

The material in the sections Symbols and Symbol Definitions above describes how phone symbols are defined by being linked to a sequence of features (feature vector) before runtime. However, if a sound change has an output defined by features -- i.e. using a feature matrix -- it will transform any valid input in a valid context by making the specified feature changes, regardless of if the resulting feature vector is already linked to a phone symbol. If no symbol exists for this feature vector, how will it be displayed? Without using diacritics, the result will be an 'undefined' feature vector whose display symbol (for word outcomes) is '?'.

When diacritics are used, when an undefined feature vector comes into being, DiaSim will attempt to define this target vector as a combination of one or more diacritics added onto a "base symbol" that has already been defined. The diacritics added represent the differences between the base symbol's feature vector and the vector that is being defined, the diacritics themself being defined in the diacritic file. It is possible that even with diacritics specified, the feature vector will not be definable. In this case, a "?" paired with a number (i.e. the first is "?0") will be assigned as the symbol for this feature vector.

Diacritics also work the other way: if a symbol is used in a lexicon file or the cascade file that is not defined in the symbol definitions file, then during the comprehension of that lexicon or cascade file, it will be mapped to a feature vector by applying the feature matrix applied by the diacritic to the base symbol that remains once it is removed. This same process can work if multiple diacritics are applied to the predefined base symbol, with no combinations already defined -- the feature vectors from each are applied. 

