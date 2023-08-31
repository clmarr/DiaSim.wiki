In DiaSim, a **cascade** is an ordered list of sound changes. A cascade is one of two datasets required to run DiaSim, the other being a lexicon.

Presently there are several publicly available cascades provided in this repository, all created for Latin-to-French diachronic analysis. The most advanced cascade is DiaCLEF; the other two, BaseCLEF and BaseCLEFstar, more closely parallel the sound changes recorded by Mildred Katharine Pope in her book _From Latin to Modern French_. Current and future work on the DiaSim project includes creation of new cascade files for languages other than French.

## Cascade Format

Each line in a cascade is either a rule or a stage label. The bulk of the cascade will consist of rule lines, with the occasional stage label line to denote important points along the timeline. Stages in the cascade may be "gold" (having attested forms of this stage listed in the lexicon) or "black" (no forms of the stage are listed in the lexicon).

### Rule Format

Rules are of the type `A > B / C __ D`, where:

- `A` is the phone to be changed.

- `B` is the phone `A` will change to.

- `C` is the prior context.

- `D` is the posterior context.