How to submit code to v8 project at Google.

V8 for mips uses Git for revision control, while google uses Subversion with Reitveld code review tool. Fortunately, there is really nice git support for uploading changes to Reitveld.


## Quick Summary

* Create a git branch from google repo `bleeding_edge`, add your change.
* Upload your change using `git cl upload`
* Email it to reviewers, via the Reitveld web page.
* Respond to code-reviews by re-uploading and commenting, as needed.


### Prerequisites

* Install the depot tools, and make sure it is in your path. Use the non-committers URL from this page <http://dev.chromium.org/developers/how-tos/install-depot-tools>
* Get a Google ID (gmail account). I use an account dedicated to v8, but that's not important.
* Using this account, join the v8-dev list <http://groups.google.com/group/v8-dev?pli=1>. You need to join this list, so that mails sent by Reitveld (in your name) to this list do not get spam-filtered.
* Run this from your git checkout and answer some questions:

    git cl config

### Documentation
* In the depot_tools dir, take a look at the files `README.codereview` and `README.git-cl`

### Submission steps

* Start with a single tested commit, from our repo, that you want to upload to google v8 team for review and inclusion.

* You need a local branch (called `gbl` in this example) which is is based on the `bleeding_edge` branch of the official v8 mirror at github: `https://github.com/v8/v8`. I do this:

        git remote add google https://github.com/v8/v8.git
        git fetch google
        git checkout -b gbl google/bleeding_edge

> Even though we keep a branch in this repo called 'gbl' you *must not* use this for your tracking branch (below). The `git-cl` command may be confused by using our repo as the basis of your commit. You must use the github/google official v8 mirror repo.

> You must keep your local `gbl` branch up to date with the github/google v8 repo by doing `git pull` (or the equivalent git fetch and git merge operations) on some periodic basis, like each day.

* Create a new branch based on gbl, which also tracks gbl. I do this:

        git checkout gbl  
        git checkout -b gsub-94-compile-array-push  gbl --track

* Cherry-pick your commit to the new branch. Possibly edit the commit message with `git commit --amend`

* Run presubmit.py

* Test as appropriate.

* Run these commands to create a change-list in Reitveld:

        git cl config http://v8.googlecode.com/svn  
        git cl baseurl https://v8.googlecode.com/svn/branches/bleeding_edge (this can be skipped if you have properly configured and fetched git-svn for v8)
        git cl upload

* Review the commit in the web tool, using the URL that is proved by 'git cl upload'.
    Example: Issue created. URL: http://codereview.chromium.org/7934003

* Publish+Email Comments on the web page.



### Try it out, risk-free

* When you do `git cl upload`, it creates a *private* change on the code-review site and gives you a URL to it. 
* On the referenced page, you can choose to submit the changelist for review, or you can delete it. You can modify it by adding additional changes. This lets you try anything in private to experiment with the system. 
* I suggest you play with a couple private changes, to learn the system, and then delete them.
* When you are OK with a change, add reviewer(s), and click on Publish+Mail Comments.


### Choosing reviewers
* If porting a change from google, submit your port  to the author of the original change for review.
* If doing a MIPS only commit, submit to the v8 tech-lead, danno@...
* As you learn the team, you may add other reviewers, if you know that you are doing something in an area they are familar with.
* I will circulate a partial list of reviewer names by email (don't want to post them here for scrapers),


### What happens next
* Email should be sent to the reviewer(s) and to the v8-dev list. Verify that it makes it to the list. (Usually it is instant, but once it took more than 10 minutes.)
* Usually a google reviewer will respond to your change with a code-review the next day. If they are busy, it may take a couple days.
* If you are lucky, they will say LGTM, and land your change.
* Otherwise they will make one or more comments to your code. You can navigate them on the in the wiki page with N & P.
* You MUST respond to every comment. You may change code based on the comment, or you may just provide an explanation to a question or some other response. But every comment needs a response. There is a shortcut 'Done' button, if you just want to ack that you made the requested change.
* To change the code, you must edit locally, using the *same* git branch where you originally uploaded the change. (It follows that you must keep the submission git branches around at least until the review is finished and code is landed)
* You can use git reset or other ways to edit the original commit. But there is no need for that. You can just make the changes in a new 2nd commit. Then do `git cl upload` again. You can make as many commits and uploads as you need. The Reitveld tool will keep each upload as a separate 'Patch Set'. When you are happy with the code, you must Publish+Mail again, so that your draft comments are permanently saved, and the reviewer is emailed that you have a updated change pending.
* For a complex change, you might do several rounds of review/respond/upload.


### Some random notes
* It is by far best if your single change, built on top of current gbl, builds and runs all tests. Sometimes that is not possible. If you know it will not build, or know it fails certain tests, it's nice to include that info in the 'message' that goes with the Reitveld issue.
* In the time that it take to complete the review & updates, google's bleeding_edge (gbl) will have changed. Your change may no longer apply cleanly. I do `git rebase gbl` in this case. Very possible that you will have to then fix the code where there are conflicts. When the conflicts are fixed, and committed, you can do another `git cl upload`.

### MIPS port commit message naming convention

    MIPS: <first line of the original commit msg (aka. title)>
        
    Port r<original commit svn rev. id> (<original commit git id>)

    Original commit message:
    <remaining lines of the original commit msg>


## Setting up GIT repository for V8 project members

### Prerequisites

    apt-get install git-svn

### Method A: Setting up git-svn in a new V8 repository

* Clone V8 repository

        git clone git://github.com/v8/v8.git
        cd v8

* Set up git svn

        git update-ref refs/remotes/trunk origin/bleeding_edge
        git svn init -T branches/bleeding_edge --username <username> https://v8.googlecode.com/svn
        git config --replace svn-remote.svn.fetch branches/bleeding_edge:refs/remotes/origin/bleeding_edge
        git svn fetch
        git branch bleeding_edge origin/bleeding_edge

Note: \<username\> is your email address.

* Add your own v8m-rb repository as a remote in this new repository to be able to cherry-pick commits

### Method B: Setting up git-svn in an existing v8m-rb repository (recommended)

* In my repository, I have 2 remotes:

        origin: points to v8m-rb
        v8: points to V8 git repository

* And my branches are:

        gbl: v8/bleeding_edge
        bleeding_edge: origin/bleeding_edge

* The method is almost the same as cloning a new repository, just change "origin" to "v8". These commads will initialize the git-svn metadata and fetch the https://v8.googlecode.com/svn/branches/bleeding_edge branch from svn to the v8/bleeding_edge branch.

        git svn init -T branches/bleeding_edge --username <username> https://v8.googlecode.com/svn
        git update-ref refs/remotes/trunk v8/bleeding_edge
        git config --replace svn-remote.svn.fetch branches/bleeding_edge:refs/remotes/v8/bleeding_edge
        git svn fetch

## Sending code for reviewing and committing CLs with git-svn

_Using 'git cl dcommit' requires using a googlecode.com password that is different than your normal gmail password. That can be found here: https://code.google.com/hosting/settings_

* Staying up to date<br>
This fetches revisions from the SVN parent of gbl and rebases the gbl branch against it.

        git checkout gbl
        git svn rebase

* Sending commit for reviewing

        git checkout gbl
        git svn rebase
        git checkout -b gsub-YYYY.MM.DD-rXXXXX gbl --track
        git cherry-pick <commit id>
        git cl config http://v8.googlecode.com/svn  
        git cl baseurl https://v8.googlecode.com/svn/branches/bleeding_edge  # Optional in this case, but I usually execute it
        git cl upload

* Committing your own CL

        git checkout gbl
        git svn rebase
        git rebase gbl gsub-YYYY.MM.DD-rXXXXX
        git checkout gsub-YYYY.MM.DD-rXXXXX
        git cl dcommit

* Committing a CL, which is owned by someone else<br>
_Please note, that the following procedure is based on "empirical research", because I didn't find any documentation about this procedure (actually, I didn't make an effort to search documentation, because this procedure worked well for me). However, the last step (dcommit) failed with "Authorization failure" at the end (after successful SVN commit), when the script tried to close the issue in Reitveld, because I don't have rights to close a CL which is owned by someone else._ <br>
It consists of the followings steps:

  * Create a new gsub- branch
        
            git checkout gbl
            git svn rebase
            git checkout -b gsub-YYYY.MM.DD-someonespatch gbl --track
        
  * Add the patch to the gsub- branch<br>
      If this patch is available in a git repository, then the easiest way is to cherry-pick this commit.

            git cherry-pick <commitid>

      Otherwise, download the patch from the CL, then apply this patch against the gsub- branch

            git apply <downloaded patch file>
            git add -u  # Add all files to the index, new files must be added explicitly
            git commit  # The CL's message will be fine as a commit msg

  * Set the reitveild issue ID of this branch<br>
      This step will connect your new gsub- branch to the existing reitveld issue

            git cl issue <CL issue ID>

  * Commit this branch as usual

            git cl dcommit

      In case you want to add a patch author to the commit message add option -c:

            git cl dcommit -c 'Firstname Lastname <name@email.com>'

## Committing when the tree is closed.

The official v8 buildbot page (http://build.chromium.org/p/client.v8/console) shows the tree status at the top of the page. Normally the tree is open for all committers. 

Occasionally, around the times of trunk pushes, and/or cutting new release branches, the tree may be closed in order to stabilize things. When closed, the buildbot page has a large red banner that probably includes a message about the status of the tree closure.

When the tree is closed, a `git cl dcommit` will fail with the message *Tree state is: closed*. We should not push new work at this time, even if LGTM'ed.

However, it is generally fine (intended, even) to land critical fixes (compile fixes, crash fixes, correctness fixes) while the tree is closed. That definitely includes MIPS ports of changes that went in for other architectures earlier.

You can easily land them by passing `--bypass-hooks` to `git cl dcommit`, which will make it bypass presubmit checks. Please always run `git cl dcommit` without any flags first; and if the tree being closed is the only reported error, then run it again as `git cl dcommit --bypass-hooks`.


## Merging commits to stable branches

TODO