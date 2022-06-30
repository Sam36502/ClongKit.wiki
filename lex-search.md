# `lex search`

This command provides the ability to search through a lexicon file
for some specific lexeme(s) (word(s))

## Usage

    clongkit lex search [options] search_query

## Options
 - `-s` The [[source]] to load the lexicon from, uses `stdin` if not specified
 - `-r` Use Regular-Expressions in the search query ([Using Go regexp syntax](https://github.com/google/re2/wiki/Syntax))

## Search Query
*o.p.*