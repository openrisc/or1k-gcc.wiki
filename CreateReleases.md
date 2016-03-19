The following part describes how the OpenRISC GCC maintainers create releases:

* Fetch an upstream release from their repository (they have the form `gcc-{version}-release`.
* Merge this release into the OpenRISC branch (or a version branch)
* Create an annotated tag `or1k-{version}-release`

        git tag -a or1k-{version}-release -m "GCC {version} Release for OpenRISC"

* Push this tag: `git push origin or1k-{version}-release`
* Create the OpenRISC patch: `git diff gcc-{version}-release > gcc-{version}-or1k.patch`
* Visit the repository on GitHub and go to releases
  * Edit the new tag
  * Set release title: `GCC {version} with OpenRISC patches`
  * Upload the patch

Where to go next:
* Create a release of newlib, musl, etc.
* Update the RTEMS source builder
* ...