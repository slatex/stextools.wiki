# Welcome to the `stextools` Wiki

`stextools` provides tools and a shared infrastructure for working with [sTeX](https://github.com/slatex/sTeX) content.  
This wiki documents details and usage.

## Tools 
* [snify](snify) for large-scale term reference annotations


## Installation

**Warning**: `stextools` is an actively developed research project and may not
work as expected. Please report any [issues](https://github.com/slatex/stextools/issues).

Note that `stextools` is **not tested on Windows**.

### Using `pipx` (recommended for most users)
First, install `pipx` ([instructions](https://github.com/pypa/pipx?tab=readme-ov-file#install-pipx)).
Then, run
```bash
pipx install git+https://github.com/slatex/stextools.git
```

This should install the `stextools` command line tool.
You can try it out by running `stextools --help`.

You can update `stextools` by running
```bash
pipx upgrade stextools
```

### Using `pip` (for developers/library users)
You can also install `stextools` using `pip`.
```bash
git clone https://github.com/jfschaefer/stextools.git
cd stextools
python3 -m pip install -e .
```

This enables you to use the `stextools` library in your own Python projects,
and to run the command line tools.

