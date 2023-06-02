This section describes how to do a new input-wacom release.

0.   Merge the `master` branch into all current branches, and then merge those branches into `master`. Use the `--no-ff` option with 'git merge' to force a commit message.
0.    `$ export VERSION=1.0.0` - adjust as necessary, this variable will be used in the various commands below
0.    Change `configure.ac` to reflect the new version number and commit: <code>git commit -sm "input-wacom $VERSION" configure.ac</code>. You must not have uncommitted changes when releasing a new version.
0.   Tag the module:  <code>git tag --sign -m "input-wacom $VERSION" v$VERSION</code>. You will use your PGP key for this step. (This step is necessary to get the modinfo version (eg. `v2.00-0.37.0.11.gd0b76d0`) correct.)
0.    Run <code>make dist</code>. Verify the name of the tarball (<code>input-wacom-$VERSION.tar.bz2</code>). If this is a clean clone of the repository, you will need to first run <code>autogen.sh</code> to generate the Makefile. It is also possible you may need to run <code>make distclean</code> if something goes wrong with <code>make dist</code>.
0.    Build, install, and load the driver from the tarball.
0.    Verify the version number of the loaded driver with <code>modinfo wacom | grep version</code> and <code>cat /sys/module/wacom/version</code>.
0.    Push to the remote: <code>git push origin master</code>. This does not push the tag itself, so:
0.    Push the tag to the remote: <code>git push origin v$VERSION</code>
0.    In the [actions tab of the input-wacom repository](https://github.com/linuxwacom/input-wacom/actions) watch for the *"tagged-release"* workflow to start and finish successfully.
0.    Download the (<code>input-wacom-$VERSION.tar.bz2</code>) and sign it (<code>gpg --detach-sign input-wacom-$VERSION.tar.bz2</code>). Upload the resulting `.tar.bz2.sig` file to the release assets. Click Edit (pen icon top right) on the release to do so, see https://github.com/linuxwacom/input-wacom/releases/tag/v$VERSION
0.    Summarize the new features in this release and add it to the release description on Github (via the Edit button again).
0.    Close all Github bugs that were fixed in this release and which are fixed in an upstream Linux release by setting the status to "closed-fixed" and posting the following message: "Fix available in Linux <version> and input-wacom <version>" 