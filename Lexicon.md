In DiaSim, a **lexicon** is an collection of etyma. A lexicon is one of two datasets required to run DiaSim, the other being a cascade. 

Presently there are two publicly available lexicon files provided in this repository: FLLex.txt and FLLAPS.txt, both created for Latin-to-French diachronic analysis. Current and future work on the DiaSim project includes creation of new lexicon files for languages other than French.

# Lexicon Format

The first row of the lexicon file that contains content other than comments will be interpreted as the header if flagged with `=`, and subsequent lines with content will be interpreted as *lexical*, i.e. they contain information constituting an etymon.
If the first line with non-comment content is not flagged, all lines with content will be treated as lexical lines. 
When this document speaks of *columns*, these contain information pertaining to different diachronic stages, and are delimited in each row by a comma; there must be the same number in each row (thus, the lexicon is essentially a .csv file). 

## Etyma

Each line (etymon) in a lexicon file consists of:

* Comma-separated phonemic representations of the etyma for each stage ([see **Stages**](https://github.com/clmarr/DiaSim/wiki/Lexicon#stages)). Do not use a comma after the last stage. Spaces MUST be used to delimit ALL functional phone symbols. [See the **Representations** page](https://github.com/clmarr/DiaSim/wiki/Representations) for more information. Phonemic representations at the first column (input stage) constitute the input forms, while those in the last (output stage) constitute the observed, or *gold*, outcome forms, that the cascade is attempting to predict by operating ordered sound change on the input forms. Content in columns between the first and last, if there are any, constitute *gold* forms to be predicted at the *intermediate* diachronic stages named in that column's cell in the header. 

* An optional (but recommended) comment clause. This is initiated with `$`, and everything after `$`, if flagged, will be treated as part of the comment. Comments are ignored by DiaSim; it is conventional to use comments to indicate an identifier for the form (for example, its spelling in the source language or outcome), source attribution, and any other relevant notes, such as etymological disputes. The comment clause for any etymon, given its ID can be retrieved during run time by using option `8` in submenu `3` of the diagnostic suite. IDs are by default determined by the order in which etyma are listed in the lexicon file -- the first is 0, the second 1, etc.

Blank lines can also exist in a lexicon, which may be useful for organization (e.g. separating all etyma beginning with a certain letter from others).  Lines consisting solely of a comment are also valid (since, for DiaSim, they are no different from a blank line).


### Example Etymon
An example of a line from FLLex.txt representing the Modern French word \<oiseaux\> (pronounced /wazo/) with two stages (a Classical Latin "input" stage and a Modern French "output" stage) as well as a conventional comment:

```
ˌɑ w i k ˈe l l oː s , w a z o $oiseaux.
```

The same word in FLLAPS.txt, which contains six stages:
```
ˌɑ w i k ˈe l l oː s , ˌɑ w c ˈɛ l l o s , ˌɔ j z ˈɛ ɫ s , w ˌɛ z e̯ ˈa w s , w ˌɛ z ə̯ ˈoː s , w a z o $oiseaux. "Birds". Unattested in Classical Latin, but this form was inherited across Italo-Western Romance. OFII per Pope 1934 s538
```

### Absent and unattested etyma 

The contents of this section pertain to ongoing expansion of DiaSim's abilities in March 2025.
These capabilities may not yet be fully functional and debugged (stay tuned).
If an etymon entered the language after the input, or if it fell out of attestation before the output, you may use `...` for each stage in which the etymon is synchronically absent, to tell DiaSim to exclude it for computation throughout those stages. 
If `...` is used when a previous stage's column in a given row had content, DiaSim will interpret this as meaning that the etymon *obsolesced*, and remove it from the lexicon at this stage of the simulation.
Conversely, if there is content in a column for which previous column's in the row contained `...`, DiaSim will interpret this as a word *entering* the lexicon at this point (i.e. coinage, borrowing, etc.). 
For an etymon that is *unattested* at a given stage, instead use `>*`, and no insertion or deletion will be made. 

## Comments 

It is recommended to leave info about each lexical entry in a comment (flagged with `$` -- anything after the `$` will be treated as part of the comment by DiaSim). 
At a minimum, this should include a source for the etymology, the orthography (esp. if not predictable from phonological form by a non-native speaker), and the meaning if it is not obvious (e.g. the word being a known English word). 
Comments are a good place to note possible alternative etymologies, or other concerns about the security of the etymology, such as a high likelihood of the form having been affected by analogy at some point. 

Comments for an etymon can be retrieved within a run of DiaSim: from the main suite, go to the lexical query menu (option `3`) and then choose option `8` to retrieve comments. 

**Beware that if you are using custom IDs, any material after the last 'ɸ' character in a comment will be treated as part of the id. Therefore, do not include 'ɸ' in IDs. (see below)**

### Lexical entry IDs, and custom ID flag ɸ

In DiaSim, each etymon has a unique ID. 
In output files, this ID is printed and may be used to retrieve info about the the etymon, such as edit distance between the forms of CFR-predicted and observed outcomes. 
IDs are also used within DiaSim to retrieve information about the etymon, such as its form at a given point, or its phonological history as forward reconstructed from its ancestral form by the cascade. 

By default, each etymon has an *ID number*. 
These are produced by counting up from 0: the first etymon DiaSim sees has the ID number `0`, the second has `1', etc.
However, many users may want to use something else for various reasons. 
First of all, this ID number will change if any etyma are inserted in the lexicon file above it, and this could complicate automated comparison between the outputs of different runs that you may want to perform.
Secondly, with custom IDs, you can insert information that would help you perform such analyses on the results of CFR.

DiaSim allows one to make *custom IDs* for lexical entries by:
 - flagging them with `ɸ` in the comment.
 - one must also have the command `-use_form_ID` in your call of DiaSim. 
 
All material after the *last* `ɸ` within a comment (e.g. after `$`) will be understood as part of the entry's ID by DiaSim.
The first use case of this capability, for example, was [in a pipeline in which CFR informed analysis on the patterning of analogy in French verbal paradigms](https://www.cambridge.org/core/journals/language/article/effects-of-sound-change-vs-analogy-on-paradigm-complexity/0C996FDB49197E89D76153CF24D3D050): the ID number of each form indicated what verb it belonged to, and what morphosyntactic features it was marked for (e.g. 3sg, present, subjunctive...). 
Note that you cannot use custom IDs that consist only of numbers and/or numbers and spaces, and you each custom ID must be unique. 
Each entry will have a numeric ID assigned by counting whether custom IDs are also used or not. 

## Header

At the beginning of a lexicon, a file header can be included to provide information to DiaSim about how *columns* in the lexicon are to be tied to stages in the cascade. The header must be flagged with a `=` at the beginning of the line. Simply put, the header is a single line declaring, in order, the names of all stages being used: input first, output last, and intermediate stages (if there are any) in between. Each row below, pertaining to etyma, will have a cell in each column, and information in that cell, if any, pertains to the (reflex of the etymon) at that stage.

## Stages

A lexicon can have any nonzero number of stages. 
An input stage is always required, and an attested output stage (typically corresponding to the present-day forms of your etyma) is necessary for evaluation of forward-reconstructed results (e.g. comparing predicted outcomes to actual outcomes). 
If the lexicon is only an input stage, all DiaSim can do is apply the sound changes from your cascade to it and output the forward reconstructed predictions, with no metrics.
Intermediate attested stages are also supported in DiaSim; the point in the cascade that the stage corresponds to must be marked in the cascade. See [**Stage flagging** in the **Cascade** wiki page for details](https://github.com/clmarr/DiaSim/wiki/Cascade#stage-flagging).
Each etymon in the file must be marked for the same number of stages, or else errors will occur to preempt ambiguity: that is to say, the number columns must be the same throughout the entire file. 

 
### Stages in the header

A header may be used to declare the names of stages so they may be *matched* to their points in the relative chronology as indicated in the cascade file. 
If your cascade has a mix of intermediate black stages and gold stages, it is advised to use a header to ensure proper stage handling.

Stages labelled in this header are, like etyma (see below), delimited by commas. 
The first column (first cell of the first row, the *header*), which need not be explicitly flagged in the cascade, will be treated as the input forms.
The last column, if there is more than one column, will be interpreted as containing "gold" output forms -- observed forms for which predictions will be compared against in terms of "accuracy" and possible systematic patterning of errors. 
The forward reconstructed output by applying each rule in the cascade ("applying the cascade") will be treated as the generated output, to be compared against these gold forms in the final column. 

If there are three or more columns, DiaSim will interpret *intermediate* (not first, not last) columns as intermediate gold stages -- containing observed forms that can be compared against the predictions of applying rules in the cascade up to that stage's point in relative chronology. 
An intermediate stage's location in relative chronology is determined by where it is flagged in the cascade file  [(explanation here)](https://github.com/clmarr/DiaSim/wiki/Cascade#stage-flagging).
DiaSim will attempt to *match* any stages found in the header other than the first or last to stages flagged in the cascade, on the basis of sharing the same name. 
That is to say, the point in relative chronology where the stage is flagged in the cascade will be associated to the contents of the column in the lexicon file, if and only if the column header has contains the same name in that column as flagged in that point in the cascade. 

Failures to match intermediate stages between the lexicon header and flagging in the cascade will cause "blackening": the stage concerned will be converted from a gold stage, at which point systematic comparison of predicted outputs of implementing the cascade's rules up to that point on each etymon can be compared against *gold* forms supplied by the cascade, to a black stage, at which this is not possible. 
This will occur if a stage is flagged as gold in the cascade, i.e. starting with `~`, in the cascade, but does not appear in the header of the lexicon file. 
It will also occur if an intermediate stage in the lexicon file header is instead flagged as black (with `=`) in the cascade, or if it doesn't occur at all in the cascade.
Another scenario this will occur for is if a gold stage as flagged in the cascade *is* in the header, but the column consists of only deletions, insertions, and the unattestedness marker `>*`; this will be converted from a gold stage to a "columned" black stage, for which lexical data pertaining for the insertions is kept. 
As of March 2025, for security reasons, having stages listed in the header that cannot be found anywhere in the cascade will trigger a runtime error: make sure to keep spelling consistent, and that you didn't comment out your stage in the cascade. 
Also, make sure that the order in which stages are flagged in the cascade does not have any "switches" with respect to the lexicon (A before B in cascade, but B before A in the header): this will also cause an error, as it would create unfortunate effects otherwise.

When no header is detected, as of March 2025, DiaSim will assume the stages, based on the presence of gold or black stages in the cascade (see **Stages** below), but any gold stages flagged in the cascade will be "blackened". 

From June 2, 2025, onward, DiaSim now allows users to start a forward reconstruction 'midway' in the cascade. 
In this case, DiaSim will compute only rules and (later) stages declared after the onset of that 'midway starting point' stage. 
If there is no header, the first column of the lexicon file should have the forms that etyma had *at the point of that 'midway starting stage'*, not earlier or later.
If there is a header, stages earlier than the starting point stage will be ignored. 
Example usage cases for midway starting points include testing the outcomes of only words that entered the lexicon at or after that point (e.g. Latin borrowings into Proto-Albanian), or cases where two related languages branch off at that point. 
Extensive debugging has been done, but a few bugs may still remain in runs with a midway start, with remaining issues most likely to be found in files produced in a run. If you find any, please let me know. 

