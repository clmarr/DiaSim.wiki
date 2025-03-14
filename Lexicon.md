In DiaSim, a **lexicon** is an collection of etyma. A lexicon is one of two datasets required to run DiaSim, the other being a cascade. 

Presently there are two publicly available lexicon files provided in this repository: FLLex.txt and FLLAPS.txt, both created for Latin-to-French diachronic analysis. Current and future work on the DiaSim project includes creation of new lexicon files for languages other than French.

# Lexicon Format

The first row of the lexicon file that contains content other than comments will be interpreted as the header if flagged with `=`, and subsequent lines with content will be interpreted as *lexical*, i.e. they contain information constituting an etymon.
If the first line with non-comment content is not flagged, all lines with content will be treated as lexical lines. 
When this document speaks of *columns*, these contain information pertaining to different diachronic stages, and are delimited in each row by a comma; there must be the same number in each row (thus, the lexicon is essentially a .csv file). 

## Header

At the beginning of a lexicon, a file header can be included to provide information to DiaSim about how *columns* in the lexicon are to be tied to stages in the cascade. The header must be flagged with a `=` at the beginning of the line. Simply put, the header is a single line containing a list of all gold (attested) stages being used. These gold stages will, by definition, each have their own column for each etymon below.

Stages labelled in this header are, like etyma (see below), separated by commas. Because the input and output stages are implicit in the cascade's staging, the only names used for matching to the cascade are those of intermediate stages.

When no header is detected, DiaSim will assume the stages, based on the presence of gold stages in the cascade (see **Stages** below). The input, which need not be explicitly flagged in the cascade, will be treated as the first stage. Meanwhile, the forward reconstructed output by applying each rule in the cascade ("applying the cascade") will be treated as the generated output, to be compared against gold forms in the final column, or last stage, in the lexicon file. Stages that are present in the lexicon that cannot be connected with a gold-flagged stage in the cascade will cause an error- please avoid this. Stages that are marked as gold in the cascade but are not included as columns in the lexicon will be regarded as black stages.

If your cascade has a mix of intermediate black stages and gold stages, you should use a header to ensure proper stage handling.

## Etyma

Each line (etymon) in a lexicon file consists of:

* Comma-separated phonemic representations of the etyma for each stage ([see **Stages**](https://github.com/clmarr/DiaSim/wiki/Lexicon#stages)). Do not use a comma after the last stage. Spaces MUST be used to delimit ALL functional phone symbols. [See the **Representations** page](https://github.com/clmarr/DiaSim/wiki/Representations) for more information. Phonemic representations at the first column (input stage) constitute the input forms, while those in the last (output stage) constitute the observed, or *gold*, outcome forms, that the cascade is attempting to predict by operating ordered sound change on the input forms. Content in columns between the first and last, if there are any, constitute *gold* forms to be predicted at the *intermediate* diachronic stages named in that column's cell in the header. 

* An optional (but recommended) comment clause. This is initiated with `$`, and everything after `$`, if flagged, will be treated as part of the comment. Comments are ignored by DiaSim; it is conventional to use comments to indicate an identifier for the form (for example, its spelling in the source language or outcome), source attribution, and any other relevant notes, such as etymological disputes.

Blank lines can also exist in a lexicon, which may be useful for organization (e.g. separating all etyma beginning with a certain letter from others).  Lines consisting solely of a comment are also valid (since, for DiaSim, they are no different from a blank line).

## Stages

A lexicon can have any nonzero number of stages. An input stage is always required, and an attested output stage (typically corresponding to the present-day forms of your etyma) is necessary for evaluation of forward-reconstructed results (e.g. comparing predicted outcomes to actual outcomes). If the lexicon is only an input stage, all DiaSim can do is apply the sound changes from your cascade to it and output the forward reconstructed predictions, with no metrics.

Intermediate attested stages are also supported in DiaSim; the point in the cascade that the stage corresponds to must be marked in the cascade. See **Stage Labels** in the **Cascade** wiki page for details.

Each etymon in the file must have the same number of stages, that is to say the number columns must be the same throughout the entire file. If an etymon entered the language after the input, or if it fell out of attestation before the output, you may use `...` for each stage in which the etymon is synchronically absent, to tell DiaSim to exclude it for computation throughout those stages. 
If `...` is used when a previous stage's column in a given row had content, DiaSim will interpret this as meaning that the etymon *obsolesced*, and remove it from the lexicon at this stage.
Conversely, if there is content in a column for which previous column's in the row contained `...`, DiaSim will interpret this as a word *entering* the lexicon at this point (i.e. coinage, borrowing, etc.). 

## Example Etymon
An example of a line from FLLex.txt representing the Modern French word \<oiseaux\> (pronounced /wazo/) with two stages (a Classical Latin "input" stage and a Modern French "output" stage) as well as a conventional comment:

```
ˌɑ w i k ˈe l l oː s , w a z o $oiseaux.
```

The same word in FLLAPS.txt, which contains six stages:
```
ˌɑ w i k ˈe l l oː s , ˌɑ w c ˈɛ l l o s , ˌɔ j z ˈɛ ɫ s , w ˌɛ z e̯ ˈa w s , w ˌɛ z ə̯ ˈoː s , w a z o $oiseaux. Unattested in Classical Latin, but this form was inherited across Italo-Western Romance. OFII per Pope 1934 s538
```
