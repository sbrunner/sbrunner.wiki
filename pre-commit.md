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
  => 
  ```
  real    6m27.490s
  user    8m17.897s
  sys     0m27.873s
  ```
  long effectively :-(
* But on the second run. on one file:
  `time git commit --message="My message"`
  => 
  ```
  real    0m2.299s
  user    0m2.171s
  sys     0m0.254s
  ```
  Ah! this is OK :-)

  ![Commit logs](https://user-images.githubusercontent.com/353872/227014810-1de7e2ed-1e65-4303-8f3b-93f73d353a56.png)
* https://pre-commit.ci:
  ![Result](https://user-images.githubusercontent.com/353872/227014784-4becd51a-c1d7-4827-b8fb-d320ef26e0c4.png)
  
* Ignore on pre-commit.ci
  ```yaml
  ci:
    skip:
      - hook-id
  ```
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
* Carefully on failure => no changes
  ```bash
  git commit --message="My message" # pre-commit error
  git add --all
  git commit --amend # modify the wrong commit
  ```

Advantage:
* Simple to put in place
* Fail fast
* Support hooks written in Python, JavaScript and many other languages (but not Java)
* Repo isolation (create one venv per repo and version)

Disadvantage:
* Careful on pre-commit fail
* Very unpleasant developers
   