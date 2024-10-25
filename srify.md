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
* `[i]gnore this word forever` - this is useful, if you are sure you never never never want to annotate this word. This includes all the tiny stop words like "and", "or", and "not", but also any other word you are sure has no technical meaning for you. `srify` keeps a word list in `<home>/.config/stextools/srify_ignore`. 

#### Other commands:
* `[r]eplace this word`
* `[u]ndo the last change to the file`
* `[X] exit this file`
* `[q]uit the program`
* `[vi] view the document of the i-th symbol suggestion`