# Suite

This page (as of summer 2023, in progress) covers how to use DiaSim to analyze inaccuracies in cascades. This means fixing the order and formulation of rules, and checking where errors lie in how they are realized upon etyma in the lexicon.

## "Debugging" rule inaccuracies

After computing forward-reconstructed etyma based on the input lexicon and the cascade you give it, DiaSim provides the user with a menu through which detailed analytics may be performed. This menu, referred to as the "suite menu," is a powerful tool for determining what rules in your cascade are producing reconstructive errors and should be examined.

Note that in DiaSim, the term "confusion" refers to a mismatch at the level of phones, while "error" refers to a mismatch at the level of etyma.

## The suite menu

DiaSim's suite menu looks like this:

```text
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~# SUITE MENU #~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
|        What would you like to do? Please enter the appropriate number below:        |
|                                 ----- Scoping -----                                 |
| 0 : Set evaluation point                                                            |
| 1 : Set pivot point (upon which actions are conditioned, incl. filtering [2])       |
| 2 : Set filter sequence                                                             |
|                                ----- View data -----                                |
| 3 : Query                                                                           |
| 4 : Review filtered results or analyze them (stats, errors) at eval point (submenu) |
|                               ----- Diagnostics -----                               |
| 5 : Run autopsy for (at evaluation point) (for subset lexicon if specified)         |
| 6 : Confusion diagnosis at evaluation point                                         |
| 7 : Test full effects of a proposed change to the cascade                           |
|-------------------------------------------------------------------------------------|
|_9 : End this analysis.______________________________________________________________|
```

The user may interact with this menu in the console by inputting the number corresponding to their desired action and pressing enter. Actions are detailed below.

### `0`: Setting an evaluation point

With this command you may set the gold stage at which you desire the **confusion diagnosis**, **autopsy**, and **filtered result review / analysis** to happen (see below).

### `1`: Setting a pivot point

Setting a pivot point is a prerequisite for filtering. Pivot points can be set anywhere -- any stage, the input point, the output point, the gold (observed, correct) output forms, the gold forms for a specific stage if they are defined, or (as it is most often used), the point in time just before or after a specific rule operates. Setting a pivot point is as simple as choosing this option in the suite menu and entering a string from the pivot point options shown. To set a pivot point right before or after a given rule operates, you can find its number by going to option 3 from the main menu and choosing options 4, 5, or 6 as appropriate; if you use "R<NUMBER>", this will indicate the point in the cascade right before rule <NUMBER> operates; "R<NUMBER+1>" would be right afterward.

### `2`: Setting a filter sequence

Filter sequences determine the scope of other operations in the suite menu.

Setting a filter sequence requires first setting a pivot point (see **Setting a pivot point** above).

Once you have set a pivot point, selecting this option will prompt you to input a filter consisting of a sequence of phonemes. Phones must be separated by the phone delimiter, which is currently hardcoded to "space".

### `3`: Querying

In the query submenu, you can:

- `0`: See the ID number of an etymon given its phonetic form at input

- `1`: See the phonetic input form of an etymon given its ID number

- `2`: Print a list of all etyma in your lexicon with the ID number, input form, and final-stage gold form of each

- `3`: See a step-by-step forward reconstruction of a specific etymon by ID number

- `4`: See a rule given its rule ID number

- `5`: See rules (and their ID numbers) containing a certain string

- `6`: Print a list of all rules with ID number

- `7`: retrieve the phonemic inventory at the designated pivot point. This can only be called if a pivot point has been defined. 

- `8`: get any comments left in the lexicon file for an etymon (headed by `$`), by its ID. 

### `4`: Reviewing / analyzing filtered results

In the filter analysis submenu, you canː

- `0`ː Print an accuracy report (see **README.metrics.md**) on filtered data

- `1`ː Print etyma containing your chosen filter

- `2`ː Print erroneously constructed etyma containing your chosen filter

- `3`ː Print erroneously constructed etyma containing your chosen filter as they appeared at your chosen evaluation point (see **Setting an evaluation point** above)

### `5`: Running a context autopsy

The context autopsy is a tool for analyzing contexts most correlated with error. Running an autopsy first requires a filter to be set (see **Setting a filter point** above).

When you select this option, you will be given several options for calculating error correlation:

- `phi`: this uses the phi-coefficient

- `f`: this refers to F-score, a harmonic mean of precision (for each generated output token, how many times does it match the correct token?), and recall (for each correct output token, how many times is it matched to a generated output?)

- `f<RATIO>`: this is an F-score whereby <RATIO> is the weighting of recall in proportion to precision. I.e. higher numbers give more precedence to recall. 

- `comp`: A comparison of `phi`, `f`, `f3`, and `f0.2`. A grid is printed for each of these four correlation metrics.

### `6`: Running a confusion diagnosis

The confusion diagnosis tool is used to show the most common 'confusions,' that is to say, which phones are most frequently confused for other phones, and the rates at which these confusions occur.

For each listed phone-to-phone confusion, the percentage of errant words comprised by this confusion is printed, along with contextual predictors of the confusion, in terms of both features and phones.

### `7`: Testing effects of a proposed cascade edit

If you have an idea of what an edit in your cascade should be, you can test it with this tool. DiaSim can show you if the potential edit would lead to a more accurate forward reconstruction. This menu includes the command "get rule effects <RULE NUMBER>" whereby you can see all etyma changed, and how they were changed, by the rule with the number <RULE NUMBER>. (*This section will be expanded with more detail as the system is further developed.*)

### `8`: Printing how many etyma each rule applies to

It is best practice to avoid having rules that apply to few or zero etyma. 
Pressing `8` in the suite menu will print every rule and its *domain*: how many etyma it affects.
Rules with disjunctions in their prior or posterior contexts will be counted as separate rules, so their counts should be aggregated by the user. 

 

