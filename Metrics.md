# Metrics used in DiaSim

## Accuracy report

After computing forward-reconstructed etyma based on the input lexicon and the cascade you give it, DiaSim cross-checks the lexicon it has built against your lexicon of gold forms and provides the user with an accuracy report. This report provides the following statistics pertaining to the accuracy of your data:

- Overall Accuracy: reflects the number of correctly forward-reconstructed etyma (in other words, etyma where the **edit distance** relative to the gold set is 0), divided by the total number of present etyma. A higher value is better.

- Accuracy within 1 phone: reflects the number of forward-reconstructed etyma that have an **edit distance** of less than or equal to 1 phone relative to the gold set, divided by the total number of present etyma. A higher value is better.

- Accuracy within 2 phones: reflects the number of forward-reconstructed etyma that have an **edit distance** of less than or equal to 2 phones relative to the gold set, divided by the total number of present etyma. A higher value is better.

- Average edit distance from gold: The sum of all **Levenshtein distances** is taken and divided by the total number of present etyma. A lower number is better.

- Average feature edit distance from gold: The sum of all **feature edit distances** is taken and divided by the total number of present etyma. A lower number is better.

## Levenshtein distance (phonemic) (PED)

For every etymon in your lexicon, DiaSim calculates a **PED** value, which is a Levenshtein edit distance in terms of phonemes. 

Levenshtein edit distance is a metric for how much a given string of letters differs from some ideal string. DiaSim utilizes an edit distance algorithm to quantify how much each forward-reconstructed etymon (computed by DiaSim) differs from its corresponding gold etymon (the observed form at the given stage, provided by the user). 

The edit distance value is the number of phones by which the two etyma differ (be it by mismatch, inaccurate deletion of phones, or inaccurate insertion of phones). A lower edit distance value is better; an edit distance of zero means the forward constructed etymon form and observed form are phonologically identical. Before calculating edit distance, each phone in the reconstructed and gold etymon forms is uniquely aligned to either a corresponding phone in the other member of the pair or a null (with the latter case signifying insertion or deletion). The alignment algorithm operates using a backtrace and will select the alignment that generates the lowest Levensthtein edit distance. 

Levenshtein edit distance is insensitive to the specific phonetic features of differing phones, unlike the other option: feature edit distance (FED), as described below. Note that stress features (including both [stres] and [prim], as in symbolDefs) do cause phones to be counted as different phones, in the current version of DiaSim (as of early 2025): so for example, having /ˈi/ instead of /i/ counts as a replacement for the purposes of Levenshtein edit distance, just the same as any other two phones such as /k/ and /e/, etc, because, as noted above and unlike FED, similarity of two phones is not considered in the calculation of Levenshtein edit distance, and stress is currently handled as a segmental feature for reasons of convenience (e.g. there is no DiaSim-internal notion of a syllable). Future versions may be furnished with a version of LED that does not penalize differences in stress placement in this way. The same applies to length. 

## Feature edit distance (FED)

In addition to edit distance according to phones, another edit distance metric called "**feature edit distance**" (or FED; see also  https://www.cs.cmu.edu/~dmortens/projects/05_project/ , specifically [this](https://github.com/dmort27/panphon/blob/master/panphon/distance.py#L461) method) is calculated for each etymon. Feature edit distance is a distance metric that operates with a vector of features, rather than with phones. It uses the same alignment algorithm as used to calculate Levenshtein edit distance above, but distances are calculated using a different algorithm, which penalizes mismatches between aligned phones based on how many features in their respective feature vectors differ. Essentially, this calculation is akin to Hamming distance -- though note that a switch between positive and negative values will be penalized more heavily than if a phone on one side of the comparison has an unspecified value for the feature in question. As concerns insertions and deletions with respect to the observed 'gold' -- i.e. cases when a phone in the reconstructed or observed 'gold' phonological strings is aligned to null -- the default mode of calculation takes into consideration how similar inserted or deleted phone is to its neighbors on either side. The more similar the inserted/deleted phone is to its neighbors, the less radical its insertion/deletion is considered, and thus the penalty is less. If the inserted/deleted phone stands next to a word boundary, this calculation of contextual similarity is instead computed with respect to an all-negative feature vector, which treats the "silence" surrounding a theoretically isolated word as most like (but not equivalent to) an asyllabic voiceless schwa. If you would rather use a constant value for each insertion/deletion which will be based multiplied by global factor for insertion/deletion costs, flag "-simple_FED" at the command line. 
