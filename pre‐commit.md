## Introduction

* Git Hook: https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks
* Python project: https://pre-commit.com/

## First run

* Configuration
  https://github.com/camptocamp/c2cgeoportal/blob/master/.pre-commit-config.yaml
* Install:
  ```bash
  pip install pre-commit
  pre-commit install [--allow-missing-config] # --allow-missing-config is to make the older branches working
  ```
* Time on first run
  `time git commit --message="My message"`
  => 
  ```
  real    6m27.490s
  user    8m17.897s
  sys     0m27.873s
  ```
  long, but don't worry, it's only on the first run

* I do a second run after modifying one file:
  `time git commit --message="My message"`
  => 
  ```
  real    0m2.299s
  user    0m2.171s
  sys     0m0.254s
  ```
  Ah! This is OK :-)

  ![Commit logs](https://user-images.githubusercontent.com/353872/227014810-1de7e2ed-1e65-4303-8f3b-93f73d353a56.png)
  
## Run options

* Ignore one hook locally
  `SKIP=prettier git commit --message="My message"`
* Ignore hook on current commit
  `git commit [-n|--no-verify] --message="My message"`
* Run on all the files
  `pre-commit run --all-files`
* Run on one file
  `pre-commit run --files=my-file`
* Run one hook
  `pre-commit run hook-id`

## Workflow change

* Carefully on failure => no changes
  ```bash
  git commit --message="My message" # pre-commit error
  git add --all
  git commit --amend # modify the wrong commit
  ```

## Advantage / Disadvantage

Advantage:
* Checks isolation (uses venv)
* Good support of auto-fix (fixer, formatter, generator)
* Fail fast
* Simple to put in place
* Support hooks written in Python, JavaScript and many other languages (but not directly in Java)

Disadvantage:
* Workflow change is disturbing at the beginning

## Copyright

I created a hook to update the copyright

```
  - repo: https://github.com/sbrunner/hooks
    rev: 0.7.0
    hooks:
      - id: copyright
```

On repository that requires copyright on all the files, it saves much time to update them.

Note: that he is incompatible with pre-commit.ci because pre-commit.ci doesn't get access to the `.git` folder.

## Conclusion

* Nice for checks without dependencies related to the project
* Nice for checks with auto-fix
* Should run fast
* Replaces `c2cciutils-checks`

## Pre-commit.ci

- Do the checks on the pull request
- Add a commit with the auto-fix
- Create pull request with dependency updates

![Result](https://user-images.githubusercontent.com/353872/227014784-4becd51a-c1d7-4827-b8fb-d320ef26e0c4.png)

### Limitation

* No access to the `.git` folder
* Support only Python and JavaScript hooks
* The dependency update proposes updates on alpha version
* The dependency update is not disable

### Config

* Ignore on pre-commit.ci
  ```yaml
  ci:
    skip:
      - hook-id
  ```
