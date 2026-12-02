# BookBot

A book character and word counter built with Python as part of the [Boot.dev](https://www.boot.dev/) curriculum.

## Features

- Word count for any text file
- Character frequency count
- Case-insensitive character matching
- Results sorted from most to least frequent
- Report filtered to alphabetic characters only

## Usage

Requires Python 3.13+.

```bash
git clone https://github.com/miguelith/bookbot.git
cd bookbot
python3 main.py books/frankenstein.txt
```

Sample output:

```
============ BOOKBOT ============
Analyzing book found at books/frankenstein.txt
----------- Word Count ----------
Found 75767 total words
--------- Character Count -------
e: 44538
t: 29493
a: 25894
...
============= END ===============
```

## Built With

- Python

Created as a hands-on learning project through Boot.dev.
