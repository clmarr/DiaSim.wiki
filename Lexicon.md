In DiaSim, a **lexicon** is an collection of etyma. A lexicon is one of two datasets required to run DiaSim, the other being a cascade. 

Presently there are two publicly available lexicon files provided in this repository: FLLex.txt and FLLAPS.txt, both created for Latin-to-French diachronic analysis. Current and future work on the DiaSim project includes creation of new lexicon files for languages other than French.

## Lexicon Format

Each line (etymon) in a lexicon file consists of:
* An input form (corresponding to a starting-point stage of the language)
* Optionally, one or more "gold" forms (corresponding to "checkpoint" stages)
* An optional (but recommended) comment clause, initiated with `$` and lasting for the remainder of the line. Comments are ignored by the DiaSim application; it is conventional to use this space to indicate a human-readable title for the form, source attribution, and any relevant notes.

Spaces MUST be used to delimit ALL functional symbols. Many phonemic symbols are composed of multiple characters: t͡s, kʰ, r̥, etc.; In order to enable use of multi-character symbols such as these, DiaSim does not use a one-to-one character-to-symbol correspondence. Spaces show where one symbol ends and another begins. If characters are not separated by a space, they will be parsed by DiaSim as one symbol.

Suprasegmentals are regarded as segmental in DiaSim. Stress should be regarded here as a property of a syllable's nucleus, within the same symbol, and hence the stress mark and the nucleus it applies to should not be separated by a space.

In lexica with more stages than just the input stage, a comma is used to separate each stage. The number of stages per etymon MUST be THE SAME throughout the entire file, and should be the same as the number of stage markers represented in the cascade.

### Example Etymon
An example of a line from FLLex.txt representing the Modern French word \<oiseaux\> (pronounced /wazo/) with two stages (a Classical Latin input stage and a Modern French "gold" stage) as well as a conventional comment:

```
ˌɑ w i k ˈe l l oː s , w a z o $oiseaux.
```

The same word in FLLAPS.txt, which contains six stages:
```
ˌɑ w i k ˈe l l oː s , ˌɑ w c ˈɛ l l o s , ˌɔ j z ˈɛ ɫ s , w ˌɛ z e̯ ˈa w s , w ˌɛ z ə̯ ˈoː s , w a z o $oiseaux. Unattested in Classical Latin, but this form was inherited across Italo-Western Romance. OFII per Pope 1934 s538
```
## Included Lexica
### FLLex
### FLLAPS