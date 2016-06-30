Do

 * Commit patches with `git am -m` so that the `Message-Id` tag is added, and commitbot knows to respond to the patch

 * Use `git am -i` so you can review and edit the message if needed

 * Use `git pull --no-ff` when merging patchsets, so you get a merge commit

 * Scan the diffstat to ensure the submitter did not make a mistake

Do not

 * Merge your own patches without another reviewer (with the exception of trivial patches)