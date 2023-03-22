* Configuration
  https://github.com/camptocamp/c2cgeoportal/blob/master/.pre-commit-config.yaml
  Oups 29 checks this will be long
* Install:
  ```bash
  pip install pre-commit
  pre-commit install --allow-missing-config # --allow-missing-config is to make the older branches working
  ```
* Time on first run
  `time git commit --message="My message"`
  =>  long effectively :-(
* But on second run on one file
* https://pre-commit.ci:
  
* Ignore on pre-commit.ci
  ```yaml
  ci:
    skip:
      - hook-id
  ```
* Ignore one hook locally
  `SKIP=prettier git commit --message="My message"`
* Ignore hook on current commit
  `git commit [-n|--no-verify] --message="My message"
* Run on all the files
  `pre-commit run --all-files`
* Run on one file
  `pre-commit run --files=my-file`
* Run one hook
  `pre-commit run hook-id
* Carefully on failure => no changes
  ```bash
  git commit --message="My message" # pre-commit error
  git add --all
  git commit --amend # modify the wrong commit
  ```

Advantage:
* Simple to put in place
* Fail fast

Disadvantage:
* Careful on pre-commit fail
* Very unpleasant developers
   