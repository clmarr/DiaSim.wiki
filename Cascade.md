In DiaSim, a **cascade** is an ordered list of sound changes. A cascade is one of two datasets required to run DiaSim, the other being a lexicon.

Presently there are several publicly available cascades provided in this repository, all created for Latin-to-French diachronic analysis. The most advanced cascade is DiaCLEF; the other two, BaseCLEF and BaseCLEFstar, more closely parallel the sound changes recorded by Mildred Katharine Pope in her book _From Latin to Modern French_. Current and future work on the DiaSim project includes creation of new cascade files for languages other than French.

# Cascade Format

Each line in a cascade is either a rule or a stage label. The bulk of the cascade will consist of rule lines, with the occasional stage label line to denote important points along the timeline. Stages in the cascade may be "gold" (having attested forms of this stage listed in the lexicon) or "black" (no forms of the stage are listed in the lexicon).

## Rule Format

### Basic Rule Format

Rules are of the type `A > B` or `A > B / C __ D`, where:

- `A` is the phone to be changed.

- `B` is the phone `A` will change to.

- `C` is the prior context. (_Optional_)

- `D` is the posterior context. (_Optional_)

Spaces must be present between each of these elements.

### Example 1

As an example, say the language you are working with underwent a sound change where /h/ was deleted in all contexts. Your rule would look like this: 

`h > ∅`

For this example, nothing past A > B is needed because there is no specific context; `h` always becomes `∅`.

### Example 2

If instead the h-deletion occurred everywhere except word-initially, the rule would look like this:

`h > ∅ / @ __`

Now, the context is specified. using `@` (DiaSim's "amorphous segmental - see below ), we've said that the change only happens when a sound is present in the word before the `h`.

### Example 3

What if `h` is dropped intervocalically? The rule to represent this would look something like:

`h > ∅ / [-cons] __ [-cons]`

Again, the context is specified. This time, we have both a prior and a posterior context, and they are specified by features rather than individual phones.

## Feature Specification

The format of feature specification is as follows:

- Sets of features must be enclosed in square brackets `[`...`]`. Each set of brackets corresponds to one segment that matches the specified feature(s).

- Every feature must be specified for a value, which can be `+`, `-`, `0`, or any lowercase Greek letter (see 'Alpha-features' below).

    For example, `[+voi]` will match any voiced segment.

- Multiple different features can be specified within one set, delimited by a comma. Do not add a space after this comma.

    For example, `[-son,-cont]` will be used to match a segment that is a stop or affricate.

### Alpha-features

As is conventional, lowercase Greek letters can be used in DiaSim as a sort of 'variable' for a feature's value.

Exampleː `[-son] > [αvoi] / [-son,αvoi] __` Specifies that a sonorant following a prior sonorant will take the prior sonorant's value (+/-) for voicing. It is equivalent to the union of two rules `[-son] > [-voi] / [-son,-voi] __` and `[-son] > [+voi] / [-son,+voi] __`.

### Tying Features to Symbols

Feature values are assigned to segments according to the user's symbol definitions file. The default symboldefs.csv contains definitions for most IPA symbols.

For more information on representing segments, see the Symbols wiki page.

## Other Symbols

### Null Symbol `∅`

The null symbol is used to represent insertion or deletion in a sound change. In a deletion rule, a sound becomes `∅`. In an insertion rule, `∅` becomes a sound.

### Word Boundary Symbol `#`

The word boundary symbol marks a word boundary. A word boundary occurring in the prior context is a word-initial boundary, while a word boundary occuring in the posterior context is a word-final boundary. For example, a context specified as `/ # __` means the rule will apply only word-initially.

### Amorphous Segmental `@`

The amorphous segmental represents any sound. It can be used to represent changes that do NOT occur in phones that border a word boundary. For example, a context specified as `/ @ __` means the rule will apply anywhere that is NOT word initial.

### Specifying Disjunctions with `{`...`;`...`}`

In cases where multiple rules of the same structure would be needed, the `{`...`;`...`}` notation for disjunctions can be used as a shorthand. The number of disjoined features must be the same on both sides of the `>` sign.

For example, a language might have a debuccalization change where /t/ becomes /ʔ/ and /f/ becomes /h/. These two changes could be expressed with a single disjunctive rule as `{t;f} > {ʔ;h}`.

### Specifying Optional Segments with `(`...`)`

There are three types of optionality parentheses:

- `(`...`)`: Something occurs 0 or 1 times.

- `(`...`)*`: Something occurs 0 or more times.

- `(`...`)+`: Something occurs 1 or more times.

An example rule for illustrating a case of vowel harmony where vowels take on the frontness/backness of preceding vowels (regardless of if consonants are in the way):

`[+syl] > [αfront,βback] / [+syl,αfront,βback] ([-syl])* __`
