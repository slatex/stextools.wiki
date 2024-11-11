`srify` has an shell-based interface like an old `ispell` and just steps through a set of
sTeX files and suggests term reference annotations based on the verbalizations in the
SMGloM. The can select annotations by number, and ``srify` inserts the appropriate
annotation in the sTeX source, together with the respective imports (if necessary and
consistent). A couple of other keyboard-based interactions allow to fine-tune the workflow
and/or skip/refine annotations. 

`srify` is a good productivity tool for bulk annotation of existing LaTeX source files. It
works well, if the material covered is backed by a well-developed domain model (for the
respective language). 

### Interactions
The list if all interactions in `srify` can be invoked at any time by typing `h` to the prompt. We give more details below. 

#### Main commands:
* `[s]kip once` - this is useful, if you do not want to annotate (but there might be occurrences of the word later in the file that should be) or cannot make up your mind yet whether this should be annotated in the future (so you cannot use `S` yet). 
* `[S]kip always (in this file)` - this is useful, if you are sure that (in the current context, i.e. in this file) you never want to annotate  this word. `srify` keeps a list of "skipped words" in a TeX comment (`% srskip`) at the end of the file. 
* [SS]kip stem (i.e. all words with the same stem) in this file forever - Adds the stem of the selected word to the `% srskip` comments of this file.
* `[i]gnore this word forever` - this is useful, if you are sure you never never never want to annotate this word. This includes all the tiny stop words like "and", "or", and "not", but also any other word you are sure has no technical meaning for you. `srify` keeps a word list in `<home>/.config/stextools/srify_ignore`. 
* `[p]revious token` - Extends the selection to include the previous token.
* `[n]ext token` - Extends the selection to include the next token.
* `[i] annotate with i` - Annotates the current selection with option number *i*
* `[l]ookup a symbol` - Look up a symbol for annotation. This is useful, if we want to annotate a 
* `[v]iew file` - Show the current file in the pager
* `[vi] view document for i` - Displays the document that introduces symbol number i

#### Other commands:
* `[r]eplace this word` - Replace the selected word with a different one.
* `[R]escan`- Rescans all of MathHub
* `[u]ndo the last change to the file`
* `[uu] redo ("undo undo")` - Redoes the most recently undone modification
* `[X] exit this file` - and continue with the next one in the session. 
* `[q]uit the program` - and possibly save a session that can be continued in the next one. 
* `[vi] view the document of the i-th symbol suggestion` 