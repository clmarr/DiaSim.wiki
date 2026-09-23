In the DiaSim repository are various scripts in Python that help with various tasks
They require python3 to run. 
This page will detail how to use some of them that you may find useful. 

# Scripts for use with cascades

## Cascade comparison Python script

If you want to see if two cascades produce identical outputs for a given a lexicon of words, you may use the python script `areCascadesEquivalent.py` (this requires Python to be installed on your computer to run). 
Call it as follows: 

```text
 python3 areCascadesEquivalent.py --lex <your-lexicon-file> --casc1 <your-first-cascade> --casc2 <your-second-cascade>
```

By default, the folder with run directories for each of these will be deleted. If you would like to preserve it somewhere, add the following to the run command: `--saveTo <location-to-save-it-to>`.

If you want to use custom feature-symbol mappings rather than symbolDefs.csv: `--features <location-of-mapping-file>`.

If you want to use a custom feature implications file, add: `--impls <custom-impls-file-loc>`.

# Scripts for use with lexical data

## Cascade alphabetization and duplicate reporting

The script `alphabetize.py` will both make an alphabetically sorted version of a lexicon file you put in as input, and tell you if any lines are duplicates. 
It is common to accidentally duplicate a word in your lexicon file, so this is a good way to check. 

You may run it as follows. (`-input` and `-output` may also be used for `-i` and `-o`). 

```text
python3 alphabetize.py -i <your-input-file-location> -o <your-output-file-location>
```

If you run without specifying an output location, it will be saved as your input file name with `_alphasorted` before the file type extension.

Duplicates will be flagged unless they both have different form IDs (see Lexicon on form IDs). If you don't want duplicates reported, use the flag `-s` or `-silent`, as seen below. 

```text
python3 alphabetize.py -input <your-input-file-location> -output <your-output-file-location> -silent
```

By default, this will be alphabetic. 
To use the order that symbols appear in your symbolDefs file, you can put the symbol defs file location after the flag `-alphabet` as seen below:

```text
python3 alphabetize.py -i <input> -o <output> -alphabet symbolDefs.csv
```

(if you are not using symbolDefs.csv, replace it with the file you are using).

By default, this will also sort by the last column (stage) in the lexicon file with actual phonological formal content (i.e. not the unattested or absent lexeme marker). To change this behavior and sort by a specific column, flag the column number you want to sort by after `-c` or `column`, as below. It has to be an actual column that exists in your lexicon file, or there will be errors. 
Note that the column count starts at `0` -- the text below sorts by the third column from the left -- column `2`. 

```text
python3 alphabetize.py -i <input> -o <output> -c 2
```

## Initializing a column for a stage in a lexicon 

You can add a stage with "default" forms using the script `init_column_stage.py`. 
If a word was present at an earlier stage, it will be initialized as *unattested* for this stage. 
If is not present at an earlier stage, it will be initialized as *absent*. 

An example call may be seen below: 

```text
python3 ..\DiaSim\init_column_stage.py -p 1 -n "Common Romanian" -l "RoLLex.txt" -o "RoLLAPS.txt"
```
The stage being initialized, flagged by `-n` (or `--name`) is `"Common Romanian"`. 

It is being initialized at position `1`, which means it is after the first existing stage. To make it the first stage, use `0`. To place it after the nth stage, use the same number n. The flag controlling this, `-p`, can also be substituted with `--position`. 

`"RoLLex.txt` is the input lexicon, flagged by `-i`, or `--input`. 

The *output* (`-o`, or `--output`) is `"RoLLAPS.txt"`. 

## Change the form of a phoneme

Sometimes we change either how a phoneme is transcribed, what its underlying form is, or both. 
The script `transcription_change.py`, given a lexicon file (flagged with `-f` or `--file`) changes one phoneme to another wherever it occurs in a certain column (`-c`, `-column`), and overwrites the lexicon file it operates on. 
The phoneme that is changed is flagged as `-m` or `--mutandum`; flag what should replace it with `-r` or `--result`.
An example changing stressed `*ˈə` to `*ˈɤ` for Common Romanian is shown below.

```text
python3 ..\DiaSim\transcription_change.py -f "RoLLAPS.txt" -c 2 -m ˈə -r ˈɤ
```

Instead of flagging the column number, you may use `-s` or `--stage` to flag the stage name. 

