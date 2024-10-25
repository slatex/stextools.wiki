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
* `[s]kip once`
* `[S]kip always (in this file)`
* `[i]gnore this word forever` There is a word list in `<home>/.config/stextools/srify_ignore`. 

#### Other commands:
* `[r]eplace this word`
* `[u]ndo the last change to the file`
* `[X] exit this file`
* `[q]uit the program`
* `[vi] view the document of the i-th symbol suggestion`