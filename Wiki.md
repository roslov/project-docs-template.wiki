# Editing Wiki

## Wiki Features

This wiki uses the [Markdown ↑](http://daringfireball.net/projects/markdown/) syntax.

The wiki itself is actually a git repository, which means you can clone it, edit it locally/offline, add images or any other file type, and push it back to us. It will be live immediately.

Go ahead and try:

```
$ git clone https://USERNAME@bitbucket.org/USERNAME/PROJECT.git/wiki
```

or

```
$ git clone git@bitbucket.org:USERNAME/PROJECT.git/wiki
```

Wiki pages are normal files, with the .md extension. You can edit them locally, as well as creating new ones.

## Syntax Highlighting

You can also highlight snippets of text (we use the excellent [Pygments ↑][] library).

[Pygments ↑]: http://pygments.org/


Here's an example of some Python code:

```
#!python

def wiki_rocks(text):
    formatter = lambda t: "funky"+t
    return formatter(text)
```

## Abbreviations

**TBD** (to be done) — the article is not created.

**TBC** (to be completed) — the article is incomplete and should be finished.

**TODO** (to do) — describes what should be changed in the article.
