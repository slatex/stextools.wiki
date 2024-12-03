# `snify`

`snify` has an shell-based interface like an old `ispell` and just steps through a set of
sTeX files and suggests term reference annotations based on the verbalizations in the
SMGloM. The user can select annotations by number, and `snify` inserts the appropriate
annotation in the sTeX source, together with the respective imports (if necessary and
consistent). A couple of other keyboard-based interactions allow to fine-tune the workflow
and/or skip/refine annotations. 

`snify` is a good productivity tool for bulk annotation of existing LaTeX source files. It
works well, if the material covered is backed by a well-developed domain model (for the
respective language). 


## Basic usage

You can call `snify` and pass a list of files to be annotated. Example:
```bash
stextools snify path/to/file1.tex path/to/file2.tex
```

On the first run, `snify` will scan all of MathHub for verbalizations, symbols, etc.
This may take a while. Subsequent runs will be faster, as `snify` caches the results.

If everything works as expected, you will see the annotation prompt, similar to the following:

![snify](img/snify.png)

You can now enter commands.
If you want to annotate the highlighted word, you can enter the number of the annotation you want to use and press `Return`.
If you want to skip the word, you can enter `s` to skip it. `snify` will then move on to the next candidate for annotation.

There are many more commands available.
The next section gives a more detailed overview of the available commands.


## Commands
The list if all commands in `snify` can be invoked at any time by typing `h` to the prompt. We give more details below. 

### Main commands:
* `[s]kip once` - this is useful, if you do not want to annotate (but there might be occurrences of the word later in the file that should be) or cannot make up your mind yet whether this should be annotated in the future (so you cannot use `S` yet). 
* `[S]kip always (in this file)` - this is useful, if you are sure that (in the current context, i.e. in this file) you never want to annotate  this word. `snify` keeps a list of "skipped words" in a TeX comment (`% srskip`) at the end of the file. 
* [SS]kip stem (i.e. all words with the same stem) in this file forever - Adds the stem of the selected word to the `% srskip` comments of this file.
* `[i]gnore this word forever` - this is useful, if you are sure you never never never want to annotate this word. This includes all the tiny stop words like "and", "or", and "not", but also any other word you are sure has no technical meaning for you. `snify` keeps a word list in `<home>/.config/stextools/srify_ignore`. 
* `[p]revious token` - Extends the selection to include the previous token.
* `[n]ext token` - Extends the selection to include the next token.
* `[i] annotate with i` - Annotates the current selection with option number *i*
* `[l]ookup a symbol` - Look up a symbol for annotation. This is useful, if we want to annotate a 
* `[v]iew file` - Show the current file in the pager
* `[vi] view document for i` - Displays the document that introduces symbol number i

### Other commands:
* `[r]eplace this word` - Replace the selected word with a different one.
* `[R]escan`- Rescans all of MathHub
* `[u]ndo the last change to the file`
* `[uu] redo ("undo undo")` - Redoes the most recently undone modification
* `[X] exit this file` - and continue with the next one in the session. 
* `[q]uit the program` - and possibly save a session that can be continued in the next one. 
* `[vi] view the document of the i-th symbol suggestion` 


## Configuration and command line options

### Filtering and ignoring archives

If you only want annotations from certain archives, you can specify them with
`--filter`:
```bash
# only use symbols from the SMGloM
stextools snify --filter 'smglom/*' path/to/file.tex
# you can use comma-separated lists
stextools snify --filter 'smglom/sets,smglom/mv' path/to/file.tex
```
Note: `*` is a wild card. If you do not use single quotes, you may need to escape the `*` with a backslash.


You can also ignore certain archives with `--ignore` (also using wildcards):
```bash
stextools snify --ignore 'smglom/experimental' path/to/file.tex
```

You can also combine `--filter` and `--ignore`:
```bash
stextools snify --filter 'smglom/*' --ignore 'smglom/experimental' path/to/file.tex
```

To make these settings permanent, you can add them to your `~/.config/stextools/config` file:
```ini
[stextools.snify]
filter = smglom/*
ignore = smglom/experimental
```

### Other configuration options
You can also set the following options in your `~/.config/stextools/config` file:
```ini
[stextools.snify]
# number of lines to show before and after the current line
context-lines=3
# editor to use for editing files
editor=vim
# alternative editor to use for editing files
editor2=code
```


