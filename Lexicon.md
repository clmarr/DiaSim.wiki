In DiaSim, a **lexicon** is an collection of etyma. A lexicon is one of two datasets required to run DiaSim, the other being a cascade.

## Lexicon Format

Each line (etymon) in a lexicon file consists of:
* An input form (corresponding to a starting-point stage of the language)
* Optionally, one or more "gold" forms (corresponding to "checkpoint" stages)
* An optional (but recommended) comment clause, initiated with `$`. Comments are ignored by DiaSim; it is conventional to use this space to indicate a human-readable title for the form. This space can also be used for source attribution and notes.

Spaces MUST be used to delimit ALL functional symbols. Many linguistics symbols are composed of multiple characters: t͡s, kʰ, r̥, etc. In order to enable use of multi-character symbols such as these, DiaSim does not use a one-to-one character-to-symbol correspondence. If characters are not separated by a space, they will be parsed by DiaSim as one symbol.