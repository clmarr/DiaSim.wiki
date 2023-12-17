In DiaSim, a **lexicon** is an collection of etyma. A lexicon is one of two datasets required to run DiaSim, the other being a cascade. 

Presently there are two publicly available lexicon files provided in this repository: FLLex.txt and FLLAPS.txt, both created for Latin-to-French diachronic analysis. Current and future work on the DiaSim project includes creation of new lexicon files for languages other than French.

# Lexicon Format

## Header

At the beginning of a lexicon, a file header can be included to provide information to DiaSim about how columns in the lexicon are to be tied to stages in the cascade. The header must be flagged with a `=` at the beginning of the line. Simply put, the header is a single line containing a list of all gold (attested) stages being used. These gold stages will, by definition, each have their own column for each etymon below.

Stages labelled in this header are, like etyma (see below), separated by commas. Because the input and output stages are implicit in the cascade's staging, the only names used for matching to the cascade are those of intermediate stages.

When no header is detected, DiaSim will assume the stages, based on the presence of gold stages in the cascade (see **Stages** below). The input, which need not be explicitly flagged in the cascade, will be treated as the first stage. Meanwhile, the forward reconstructed output by applying each rule in the cascade ("applying the cascade") will be treated as the generated output, to be compared against gold forms in the final column, or last stage, in the lexicon file. Stages that are present in the lexicon that cannot be connected with a gold-flagged stage in the cascade will TODO:: ASK CLAYTON - INTERMEDIATE STAGES PRESENT IN LEX BUT NOT CASC WITHOUT HEADER! Stages that are marked as gold in the cascade but are not included as columns in the lexicon will be regarded as black stages.

If your cascade has a mix of intermediate black stages and gold stages, you should use a header to ensure proper stage metrics.

## Etyma

Each line (etymon) in a lexicon file consists of:

* Comma-separated representations of the etyma for each stage ([see **Stages below**](https://github.com/clmarr/DiaSim/wiki/Lexicon#stages)). Do not use a comma after the last stage. Spaces MUST be used to delimit ALL functional symbols. [See the **Representations** page](https://github.com/clmarr/DiaSim/wiki/Representations) See the **Representations** page for more information.

* An optional (but recommended) comment clause, initiated with `$` and lasting for the remainder of the line. Comments are ignored by DiaSim; it is conventional to use this space to indicate a human-readable title for the form, source attribution, and any relevant notes.

Blank lines can also exist in a lexicon, which may be useful for organization of data. Lines consisting solely of a comment are also valid (since to DiaSim they are no different from a blank line).

## Stages

A lexicon can have any nonzero number of stages. An input stage is always required, and an attested output stage (typically corresponding to the present-day forms of your etyma) should exist for DiaSim to compare forward-reconstructed results to. If the lexicon is only an input stage, all DiaSim can do is apply the sound changes from your cascade to it and output them, with no metrics.

Intermediate attested stages are also supported in DiaSim; the point in the cascade that the stage corresponds to must be marked in the cascade. See **Stage Labels** in the **Cascade** wiki page for details.

The number of stages per etymon MUST be THE SAME throughout the entire file. If an etymon entered the language after the input, or if it fell out of attestation before the output, you may use `...` for each stage in which the etymon is synchronically absent to tell DiaSim to not include it for computation throughout those stages. 

## Example Etymon
An example of a line from FLLex.txt representing the Modern French word \<oiseaux\> (pronounced /wazo/) with two stages (a Classical Latin "input" stage and a Modern French "output" stage) as well as a conventional comment:

```
ˌɑ w i k ˈe l l oː s , w a z o $oiseaux.
```

The same word in FLLAPS.txt, which contains six stages:
```
ˌɑ w i k ˈe l l oː s , ˌɑ w c ˈɛ l l o s , ˌɔ j z ˈɛ ɫ s , w ˌɛ z e̯ ˈa w s , w ˌɛ z ə̯ ˈoː s , w a z o $oiseaux. Unattested in Classical Latin, but this form was inherited across Italo-Western Romance. OFII per Pope 1934 s538
```
