You commit locally to your git tree and then prepare patches that you
send to the mailing list.

## Configuring git

First, make your name and email address are configured for git:

```
$ git config user.name "Your Name"
$ git config user.email "your@mail.com"
```

Also configure git to detect renames and copies to make ``git format-patch`` output easier to review:

```
git config --global diff.renames copies
```

Additionally configure git to order the files in the patch according to our conventions (headers first):
First add a `.gitorder` file to you repo (if it doesn't already have one) with the following content:
```
*.py
*.hh
*.rl
*.cc
*
```
Then run (in your repo):
```
git config diff.orderFile .gitorder
```

## Commiting your changes

Then, make your modifications in your own private branch:

```
$ git checkout -b features/foo # branches from master
```

To commit changes, do:

```
$ git commit -a # commit everything
```

Please prepare a commit message for every commit:

http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html

## Preparing the patches

Once you have commits you want to send out, use git format-patch to
generate them.

For multiple patches, use:

```
$ git format-patch -n -v1 --cover-letter master
```

for a single patch:

```
$ git format-patch -1
```

## Sending the patches

Verify the generated patch files and then use git send-email to send them out:

```
$ git send-email  --to scylladb-dev@googlegroups.com 00*.patch
```

If you need to send more than one revision of the patch, please remember to bump up the version number in the ``-v`` command line option:

```
$ git format-patch -v2"
```

You can find information on how to configure git to use gmail here:

http://morefedora.blogspot.se/2009/02/configuring-git-send-email-to-use-gmail.html

You can configure an ad-hoc gmail password here:

https://myaccount.google.com/apppasswords

After you sign in, select App ("Mail") and Device ("Other", followed by anything), then select "Generate".

Copy the ad-hoc password and modify git configuration as follows:

```
$ git config --global sendemail.smtppass "<password>"
```
