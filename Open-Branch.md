**Rationale**

From the command line open all the files from a git feature branch in RubyMine.

**Mechanism**

Add this command line script to your shell:

```zsh
mine_branch () {
  if [[ "$1" == "" ]]
  then
    branch=master
  else
	branch=$1
  fi
  git diff --name-only --diff-filter=d $branch | xargs -r mine .
}
```

Note: you will need to `brew install findutils` and follow instructions to get the `-r` option for `xargs`.
