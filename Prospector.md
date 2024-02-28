# Prospector
## Introduction

Prospector is a tool to analyze Python code by aggregating the result of other tools, like:

* Pylint
* mypy
* Bandit
* pycodestyle

[next](#Duplicated)

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>


## Duplicated

But when we use multiple tool we also have multiple times the same error, 
and when we also use isort, Black and autoflake, we don't want to be notified on issue that will be automatically fixed.

We usually also want to share the base configuration we use in the projects we manage.

[next](#Profile)

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>

## Profile

For that, I added the possibility to use an external profile in Prospector, published as a Python package.

https://github.com/landscapeio/prospector/pull/604

With that, we can use e.g.:
```yaml
inherits:
  - dupplicated
  - utils:base
  - utils:fix
  - utils:no-design-checks
```
[next](#Profiles)

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>

## Profiles

With some Profiles

[prospector-profile-utils](https://github.com/sbrunner/prospector-profile-utils/tree/master/prospector_profile_utils) with:
`base`, `fix`, `no-design-checks` for me those profiles can be considered as originated, then write your own if you want :-)

[prospector-profile-duplicated](https://github.com/sbrunner/prospector-profile-duplicated/tree/master/prospector_profile_duplicated) with different profile per used tools, e.g. if you use the Pylint profile it means that you use Pylint, and you don't want duplicated from other tools (I favored Pylint checks against other tools).
The default profile just combines all the profiles, then you should use `autoflake`, `black`, `docformatter`, `isort`, `pylint` and `pyupgrade`.

Note that I use pro prospector option `strictness: veryhigh`.

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>