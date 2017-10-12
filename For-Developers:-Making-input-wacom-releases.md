This section describes how to do a new input-wacom release.

0.   Merge master into all current branches, and then merge those branches into master. Use the '--no-ff' option with 'git merge' to force a commit message.
0.    Change configure.ac to reflect the new version number and commit: <code>git commit -sm "input-wacom VERSION" configure.ac</code>. You must not have uncommitted changes when releasing a new version.
0.   Tag the module: <code>git tag -m "input-wacom VERSION" -s input-wacom-VERSION</code>. You will use your PGP key for this step. (This step is necessary to get the modinfo version (eg. v2.00-0.37.0.11.gd0b76d0) correct.)
0.    Run <code>make dist</code>. Verify the name of the tarball (<code>input-wacom-VERSION.tar.bz2</code>). If this is a clean clone of the repository, you will need to first run <code>autogen.sh</code> to generate the Makefile.
0.    Build, install, and load the driver from the tarball.
0.    Verify the version number of the loaded driver with <code>modinfo wacom | grep version</code>.
0.    Push to the remote: <code>git push origin master</code>.
0.    By default, the git push command doesn’t transfer tags to remote servers. Push the tag to the remote: <code>git push origin input-wacom-VERSION</code>.
0.    (This step doesn't take in to account the move to Github) Run the release script: <code>sh release.sh</code> with the correct arguments (<code>--user `<username>`@ `<path>`</code>). Your path is probably 'dot' (<code>.</code>). This script will push the tag and upload the tarball to the remote.
0.    Type up a short announcement summarizing the new features in this version and insert it in the generated .announce email file (the git shortlog).
0.    Sign off the email and send it to the linuxwacom-announce list using git send-email.
0.    Close all Sourceforge and Github bugs that were fixed in this release and which are fixed in an upstream Linux release by setting the status to "closed-fixed" and posting the following message: "Fix available in Linux <version> and input-wacom <version>" 