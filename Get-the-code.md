## Background

The MIPS port of V8 is part of Google's V8 repository, and all development work is done there, using Google's tooling and process.

The code in _this_ Github repo is _very out of date_, and is kept around (for now) _only_ as a historical artifact. (**Don't use it**)

The primary purpose of this project is to **include this wiki documentation** and host the issue tracker for the team. 

If you want to build V8 for MIPS, you must get the code from Google's open source repo.

Their repo _is_ git-based, however the release branches in this repo are stored is a slightly non-standard way, and it is easiest to use their Chromium `depot_tools` to configure and check out this repo. **So don't just clone the repo!** <sup>[1](#fn1)</sup>

Also note that there are additional projects (v8's dependencies) that must be checked out at the proper revision, and the `depot_tools` handles this as well.

You almost certainly want to use a [Release branch](#Release branch) rather than master (which may be broken at any given moment.)

Here is a link to [Google's checkout instructions](https://github.com/v8/v8/wiki/Using%20Git), but the critical steps are:

### Get the `depot_tools`

Confirm git is installed. git 2.2.1+ recommended.

Get depot_tools:

    $ git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git

Add depot_tools to your PATH:

    $ export PATH=`pwd`/depot_tools:"$PATH"


+ Yes, you want to put depot_tools ahead of everything else, otherwise gcl will refer to the GNU Common Lisp compiler.
+ You may want to add this to your .bashrc file or your shell's equivalent so that you don’t need to reset your $PATH manually each time you open a new shell.


### Get the v8 repo using depot_tools `fetch` and `gclient` commands

Create a working dir (name is unimportant):

    $ mkdir my_dir
    $ cd my_dir

Make sure depot_tools are up-to-date, by running gclient once:

    $ gclient

Get V8 including all branches and dependencies:

    $ fetch v8
    $ cd v8

You are left in a detached head state, with the latest commit from master branch.


## Staying up to date

Make sure you are on a branch, for example

    $ git checkout -b master origin/master

Do a git pull to update the base repo, and a `gclient sync` to update dependencies.

    $ git pull
    $ gclient sync

Updating the dependencies with `gclient sync` should be done periodically, but it is essential when changing branches. If you check out an older branch, and forget to update the dependencies, the build may very well be broken.
 
## Release branch

V8 development moves fast, there is a new release branch approximately each six weeks, coupled to the release process for Chrome/Chromium.

The safest thing is to use the `Stable` branch that is used for the current Chromium [using this reference](https://omahaproxy.appspot.com), which shows the latest Stable, Beta, Dev, and Canary branches for Chromium (the v8 revisions are way out to the right edge of the table). Any of these will be better than using master branch.

As of 2016-01-04, the Stable branch is V8 4.7.80.25 used in Chromium 47.0.2526.106.

### Checking out a release branch

You should get the top commit in the release branch. So for V8 version 4.7.80.25, you just want to get the latest in branch 4.7.

Note that release branches are stored in a slightly non-traditional place in the git repo. Here is how you check it out:

    $ git fetch origin
    $ git checkout -b 4.7 branch-heads/4.7
    $ gclient sync

Then you can build in the normal manner. See the various `Build` pages in this wiki. 

To update, use `git pull` on the branch.

-------

<a name="fn1">1</a>: Yes, it's all just git. If you can't stand to use the depot_tools, just read how it works, it's all in the `depot_tools` python code under `fetch.py`. There is an extra ref added for `branch-heads` which is where the release branches are stored. The repo is `https://chromium.googlesource.com/v8/v8.git`