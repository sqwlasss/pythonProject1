# pythonProject1

My first Python programs: an ATM, a bank and library simulator, a calculator, primes and some list/dictionary exercises.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Status](https://img.shields.io/badge/status-early%20learning%20project-lightgrey?style=flat-square)

## What it is

This is a practice repo, started when I first learned Python (the original README said "this is my first experience using python, so i decided to write a code for an ATM"). Nothing here is production code. The scripts are small, console-only, and contain bugs that I describe honestly below.

## Technologies

- Python 3, standard library only (`time`, `random`, `json`)
- Console input and output (`input()`, `print()`)
- Written in PyCharm (the `.idea/` folder is committed)

## The programs

| File | What it does |
|---|---|
| `atm2.py` | Console ATM. Log in with a username and PIN from a hard-coded list, then view balance, withdraw or deposit in a menu loop. Cleaner second version of the ATM. |
| `bankomat.py` | Earlier, longer ATM / bank script with `time.sleep` pauses and some Russian prompts. Login and menu flow are unfinished and partly unreachable. |
| `bibliothek.py` | Start of a book shop / library app: accounts and a list of books with price and description. Unfinished. |
| `biblio.py` | Small `Library`, `Book`, `Novel`, `Comic` classes (inheritance); adds and removes a book and prints the list. |
| `calculatior.py` | Asks for two numbers and an operator (`+`, `*`, `%`, anything else subtracts). |
| `primenb.py` | Prints the primes below 1000 using `filter`. |
| `lists.py` | A list of book dictionaries, filtered by a substring in the name. |
| `sesiune.py` | List of dictionaries and a loop that changes a field. |
| `forme.py` | Class exercise with `Book`, `Novel` and `Comic` and commented-out experiments. |
| `main.py` | A dictionary and a `print`. |
| `stuff/` | Scratch files for reading and writing files, JSON and sets. |

## Features (verified by running them)

- ATM menu: `1` view balance, `2` withdraw, `3` deposit, `0` exit.
- Withdraw is refused when the amount is negative or larger than the balance.
- Calculator, prime filter, class inheritance and dictionary filtering all produce the expected output.

## The process

I started with a dictionary and a `print`, then wrote the first ATM with `if` chains (`bankomat.py`). I then rewrote it with functions and a list of user dictionaries (`atm2.py`), and moved on to classes in the library examples. The commit history is the real record of that (many messages are just `???`).

## What I learned

- Variables, dictionaries, lists, loops and functions.
- Basic classes and inheritance.
- Splitting a program into functions and a main loop (`atm2.py` is the clearest example).
- Reading and writing small files and JSON.

## Known problems (not fixed, on purpose, this is a record of where I started)

- `atm2.py`: `user_index` is never updated, so after login every user sees and changes the first user's balance. A wrong username or PIN calls `log_in()` recursively and then continues. `int(input(...))` crashes on non-numbers.
- `primenb.py`: 1 is listed as a prime.
- `bankomat.py`: the login check exits at the wrong place, and the card number check `pin in dictionary1` tests dictionary keys, so that branch is never taken.
- `calculatior.py`: filename is misspelled; there is no `/` and no input validation.
- Account data and PINs are hard-coded demo values. No hashing and no persistence.
- `main.exe` in the repo is a build artefact of `main.py` that I committed by accident. I did not run it and it is not needed.

## How it could be improved

- Track the logged-in user properly, validate input with `try/except`, store accounts in a JSON file, and hash PINs.
- Merge the ATM versions and the library scripts into one tested program; add `unittest` tests.
- Remove `main.exe` and `.idea/` and add a `.gitignore`.

## How to run

Needs Python 3, no packages.

```
python atm2.py          # demo accounts: see the users list at the top of the file
python calculatior.py
python primenb.py
python biblio.py
```

## Demo

Real captured output of `atm2.py`, `calculatior.py` and `primenb.py`. Inputs were typed by a script into a pseudo-terminal; the video is rendered from that captured output (not a live screen recording).

[![Terminal demo](docs/media/demo.gif)](docs/media/demo.mp4)

![ATM](docs/media/atm2.png)
![Calculator](docs/media/calculator.png)
![Primes](docs/media/primes.png)
