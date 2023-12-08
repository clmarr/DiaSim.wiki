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

- Additional rows: Each row after the header is the definition for a symbol. The first entry is the actual symbol which is to be tied to the feature specifications; the entries after it are specifications of `+`, `-`, or `0` for each feature. For example: `ʃ,-,-,+,+,0,-,-,+,-,-,-,-,+,+,-,-,-,-,+,-,0,-,-,-,0,0`. In tandem with the sampe header above, this tells DiaSim that the symbol `ʃ` has the features `-syl`, `-son`, `+cons`... etc.

## Diacritics
