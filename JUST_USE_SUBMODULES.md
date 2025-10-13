

# I have thoroughly changed my mind


## Commands

Look into example_setup. Imagine that is the root dir of the main repo in question (superproject).




Basics:

  - Add one: run git submodule add <repo-url> <path> from the superproject; this records the submodule commit
    in .gitmodules and stages a gitlink entry in the main repo.
 - Clone with submodules in one go: git clone --recurse-submodules <repo-url> (or run git submodule update
    --init --recursive afterward) so nested submodules populate too.
  - Remove one cleanly: git submodule deinit <path>, delete the entry from .gitmodules, git rm <path>, then
    optionally delete the leftover directory.



## Symrepo makes no sense - just use git submodules in a smart way


You just need to get comfortable with git rebase. It's insanely easy.

Git submodules in an ordered way and with precommit hooks is perfect


Protocol for using git submodules:

- In the root directory of the main repo, create a submodules/ folder
- Put all submodules in there.
- In the src folder of the main repo (running cwd), neatly create symlinks to these submodule/actual_repo/src/actual_module
- Have all these submodules on a special branch (named the way your main repo is named). If the submodule repo is not yours, you need to fork it first anyway to keep control of it, and then you can have a special branch as well.
If changes are added to the main branch you now want to have, you just do "git rebase main" anyway.

You have all of the functionality that symrepos offer and everything is easier and nicer.

You probably won't be changing code in submodules. But still:
To your main repo, add a precommit hook that, for all submodules, adds all changes and makes a commit with message "autosave". And you're golden - you will never have a broken commit due to still having an old version of the subrepo again.


