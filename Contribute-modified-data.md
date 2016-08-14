# How to contribute modified data

Let's say that you have made a contribution to the data, for example by editing the cards directly in the Anki file browser. How can you upload this change to this repository?

## 1. Export the anki deck

First of all export your anki deck to an `apkg` file using for example the Desktop version of 

## 2. Extract the anki deck

Use the following command to extract the `collection.anki2` file (which is a binary sqlite database file) into the current working directory.

    unzip Kanji\ Writing\ Practice.apkg collection.anki2

## 3. Dump the database file into a text file

Dump the database into a human-readable text-file that consists of SQL commands.

    echo '.dump' | sqlite3 ex1 > database.txt

## 4. Commit

You can then commit this file.

    git add database.txt
    git commit -m"commit message"
