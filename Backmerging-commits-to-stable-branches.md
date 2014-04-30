<div id="table-of-contents">
<h2>Table of Contents</h2>
<div id="text-table-of-contents">
<ul>
<li><a href="#sec-1">1. Prepare a git-svn repository</a></li>
<li><a href="#sec-2">2. Staying up to date</a></li>
<li><a href="#sec-3">3. Prepare your environment</a></li>
<li><a href="#sec-4">4. Submit a back-merge CL</a></li>
<li><a href="#sec-5">5. Restart the interrupted merge process</a></li>
<li><a href="#sec-6">6. Resolve conflicts</a></li>
<li><a href="#sec-7">7. Manually create and submit a backmerge CL</a></li>
</ul>
</div>
</div>

***


<h3 name="sec-1">Prepare a git-svn repository</h3>

1.  Make sure you have git and git-svn installed.

        sudo apt-get install git git-svn

2.  Fetch the V8 sources using git-svn:

        git svn clone --stdlayout --branches=branches/experimental --branches=branches --prefix=svn/ --username=YOUR_ACCOUNT@chromium.org https://v8.googlecode.com/svn v8.git

    You can check your username at: https://code.google.com/p/v8/source/checkout

    If the process fails, just restart the fetching:
        
        git svn fetch

3.  Make sure you're on the master branch and switch its svn parent to bleeding_edge:

        git reset --hard svn/bleeding_edge

4.  Configure git-cl:

        git cl config http://v8.googlecode.com/svn

<h3 name="sec-2">Staying up to date</h3>

*    Before executing the script, update your repository and your branch:

        git svn fetch
        git checkout master
        git reset --hard svn/bleeding_edge

<h3 name="sec-3">Prepare your environment</h3>

1.  Make sure Chromium depot tools is installed and is in the path.

2.  Set up an editor for the merge script.

        export EDITOR=/bin/nano

3.  (Optional) Remove stuck lockfiles. If the script was interrupted for some reason (ctrl-c), then the script will return an error message on the next run: "Error: A merge is already in progress". In this case, remove the lockfiles:

        rm /tmp/v8-*

<h3 name="sec-4">Submit a back-merge CL</h3>

*  Execute the merge-to-branch script, then follow the steps:

        tools/push-to-trunk/merge_to_branch.py --branch BRANCHNAME REVISION1 REVISION2 ...

* Example usage:

        $ tools/push-to-trunk/merge_to_branch.py --branch trunk 21024
        >>> Step 0: Preparation.
        Command:  which /bin/nano
        Command:  git status -s -uno
        Command:  git status -s -b -uno
        Command:  git svn fetch
        Command:  git branch
        Branch prepare-merge-temporary-branch-created-by-script exists, do you want to delete it? [Y/n] 
         Command:  git branch -D prepare-merge-temporary-branch-created-by-script
        Branch prepare-merge-temporary-branch-created-by-script deleted.
        Command:  git checkout -b prepare-merge-temporary-branch-created-by-script
        Switched to a new branch 'prepare-merge-temporary-branch-created-by-script'
        Command:  git branch
        Branch prepare-merge exists, do you want to delete it? [Y/n] 
         Command:  git branch -D prepare-merge
        Branch prepare-merge deleted.
        >>> Step 1: Create a fresh branch for the patch.
        Command:  git checkout -b prepare-merge svn/trunk
        Switched to a new branch 'prepare-merge'
        >>> Step 2: Search for corresponding architecture ports.
        Command:  git log --format=%H --grep="Port r21024" --reverse svn/bleeding_edge
        >>> Step 3: Find the git revisions associated with the patches.
        Command:  git svn find-rev r21024 svn/bleeding_edge
        Command:  git log -1 --format=%s f0b53d0ae2c4da35da87fc50fffd124b19b87967
        Command:  git log -1 f0b53d0ae2c4da35da87fc50fffd124b19b87967
        >>> Step 4: Apply patches for selected revisions.
        Applying patch for f0b53d0ae2c4da35da87fc50fffd124b19b87967 to trunk...
        Command:  git log -1 -p f0b53d0ae2c4da35da87fc50fffd124b19b87967
        Command:  git apply --index --reject "/tmp/v8-prepare-merge-tempfile-temporary-patch"
        Checking patch src/mips/code-stubs-mips.cc...
        Checking patch src/mips/full-codegen-mips.cc...
        Applied patch src/mips/code-stubs-mips.cc cleanly.
        Applied patch src/mips/full-codegen-mips.cc cleanly.
        >>> Step 5: Prepare version file.
        >>> Step 6: Increment version number.
        Automatically increment PATCH_LEVEL? (Saying 'n' will fire up your EDITOR on src/version.cc so you can make arbitrary changes. When you're done, save the file and exit your EDITOR.) [Y/n] 
        >>> Step 7: Commit to local branch.
        Command:  git commit -aF "/tmp/v8-prepare-merge-tempfile-commitmsg"
        >>> Step 8: Upload for code review.
        Please enter the email address of a V8 reviewer for your patch: machenbach@chromium.org
         Command:  git cl upload --send-mail -r "user@chromium.org"
        Using 50% similarity for rename/copy detection. Override with --similarity.
        Loaded authentication cookies from /home/palfia/.codereview_upload_cookies
        Running presubmit upload checks ...
        Total errors found: 0
        Total violating files: 0
        
        ** Presubmit Messages **
        Missing OWNER reviewers for these files:
            src/mips/code-stubs-mips.cc
            src/mips/full-codegen-mips.cc
            src/version.cc
        
        Suggested OWNERS: (Use "git-cl owners" to interactively select owners.)
            user@chromium.org
        
        Presubmit checks took 112.3s to calculate.
        
        Presubmit checks passed.
         src/mips/code-stubs-mips.cc   | 14 --------------
         src/mips/full-codegen-mips.cc | 12 +++++++++++-
         src/version.cc                |  2 +-
         3 files changed, 12 insertions(+), 16 deletions(-)
        Upload server: https://codereview.chromium.org (change with -s/--server)
        Loaded authentication cookies from ~/.codereview_upload_cookies
        Issue created. URL: https://codereview.chromium.org/257013002
        Uploading base file for src/mips/full-codegen-mips.cc
        Uploading base file for src/version.cc
        Uploading base file for src/mips/code-stubs-mips.cc
        >>> Step 9: Commit to the repository.
        Command:  git checkout -f prepare-merge
        Already on 'prepare-merge'
        Please wait for an LGTM, then type "LGTM<Return>" to commit your change. (If you need to iterate on the patch or double check that it's sane, do so in another shell, but remember to not change the headline of the uploaded CL.
        > LGTM
         Command: PRESUBMIT_TREE_CHECK="skip" git cl presubmit
        Command:  git cl dcommit -f --bypass-hooks
        >>> Step 10: Determine svn commit revision.
        Command:  git svn fetch
        Command:  git log -1 --format=%H --grep="Version 3.26.26.1 (merged r21024)
        
        MIPS: Revert r20974, r20991: Unify and simplify the FastCloneShallowArrayStub.
        
        " svn/trunk
        Command:  git svn find-rev 6b2df71ae2451d51e407d0c66e3fd6476e3f31ae
        subversion revision number is r21029
        >>> Step 11: Create the tag.
        Creating tag svn/tags/3.26.26.1
        Command:  svn copy -r 21029 https://v8.googlecode.com/svn/trunk https://v8.googlecode.com/svn/tags/3.26.26.1 -m "Tagging version 3.26.26.1"
        >>> Step 12: Cleanup.
        Command:  git checkout -f prepare-merge
        Already on 'prepare-merge'
        Command:  git branch -D prepare-merge-temporary-branch-created-by-script
        Command:  rm -f /tmp/v8-merge-to-branch-tempfile*
        *** SUMMARY ***
        version: 3.26.26.1
        branch: trunk
        svn revision: 21029
        patches: r21024


<h3 name="sec-5">Restart the interrupted merge process</h3>

*  If the script fails for some reason, or it's interrupted accidentally, you can always continue the script at the last step, just include the required step in the command line:

        tools/push-to-trunk/merge_to_branch.py -s STEPNUM --branch BRANCHNAME REVISION1 REVISION2 ...

* Example: If the last step was 8 and the merge CL was successfully uploaded, but the script was interrupted (by and ssh hangup for example) while you were waiting for an LGTM, you can restart the script at the next step:

        tools/push-to-trunk/merge_to_branch.py -s 9 --branch trunk 21024

<h3 name="sec-6">Resolve conflicts</h3>

TODO

<h3 name="sec-7">Manually create and submit a backmerge CL</h3>

TODO
