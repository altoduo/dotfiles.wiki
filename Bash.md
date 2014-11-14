Located `dotfiles/bash/`

## Functions
Located in `dotfiles/bash/functions.sh`
### `cdl`
We commonly type the two commands in sequence: `cd` and `ls`. `cdl` combines the two.
### `mcd`
Often when you create a new directory with `mkdir` you want to `cd` into it. `mcd` does that for you.
### `goto`
Instantly `cd` to any folder in your home directory.  Doesn't have to be in the current working directory.
### `cdmagic`
Replacement for basic `cd` command that attempts to resolve typeos.  Also allows for `cd`ing without specifying the complete folder name. Example:
* If the folder `temporaryDirectory/` exists in your current dir, you can type any of the following to `cd` into that directory:
    * `cd temporaryDirectory` - Regular way
    * `cd t` - Shortened version
    * `cd tempiasfklvaeil` - Misspelling

### `cdgroot`
`cd` to the root of a project folder.  Looks for a `.git/` folder.

### `gtop`
Often we want to search if a certain process is running. Instead of typing `top` and searching for your process, this is a live top that filters processes. Example:
    * `gtop python` will show you only python processes that are running.

### `launch`
It is convenient to launch GUI applications from the command line.  This can often cause problems due to error message dumps in the terminal and blocks attempts to reattach other detached sessions.
    * `launch [application]`

## Bash Colors
Located in `dotfiles/bash/bash_colors`. Bash Colors is a helpful library of wonderful bash colors.