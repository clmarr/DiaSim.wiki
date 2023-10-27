In DiaSim, a **cascade** is an ordered list of sound changes. A cascade is one of two datasets required to run DiaSim, the other being a lexicon.

Presently there are several publicly available cascades provided in this repository, all created for Latin-to-French diachronic analysis. The most advanced cascade is DiaCLEF; the other two, BaseCLEF and BaseCLEFstar, more closely parallel the sound changes recorded by Mildred Katharine Pope in her book _From Latin to Modern French_. Current and future work on the DiaSim project includes creation of new cascade files for languages other than French.

# Cascade Format

Each line in a cascade is either a rule or a stage label. The bulk of the cascade will consist of rule lines, with the occasional stage label line to denote important points along the timeline. Stages in the cascade may be "gold" (having attested forms of this stage listed in the lexicon) or "black" (no forms of the stage are listed in the lexicon).

## Rule Format

### Basic Rule Format

Rules are of the type `A > B / C __ D`, where:

- `A` is the phone to be changed.

- `B` is the phone `A` will change to.

- `C` is the prior context. (_Optional_)

- `D` is the posterior context. (_Optional_)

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
