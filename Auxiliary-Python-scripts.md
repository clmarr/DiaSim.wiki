In the DiaSim repository are various scripts in Python that help with the management of files. 
They require python3 to run. 
This page will detail how to use some of them that you may find useful. 

# Cascade alphabetization and duplicate reporting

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