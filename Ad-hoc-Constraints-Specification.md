# Ad-hoc Constraints Specification

## Meaning
`allow_any`, `allow_newer` and `allow_older` will affect version constraints in
the following way:

Newer

|`allow_newer` before | after|
--------|-------
|`*`          | `*`          |
|`> 1.1.1-1`  | `> 1.1.1-1`  |
|`>= 1.1.1-1` | `>= 1.1.1-1` |
|`< 1.1.1-1`  | `*`          |
|`<= 1.1.1-1` | `*`          |
|`^= 1.1.1`   | `>= 1.1.1`   |
|`== 1.1.1-1` | `>= 1.1.1-1` |
|`!= 1.1.1-1` | `!= 1.1.1-1` |

|`allow_older` before | after|
-------|-------
|`*`          | `*`          |
|`> 1.1.1-1`  | `*`          |
|`>= 1.1.1-1` | `*`          |
|`< 1.1.1-1`  | `< 1.1.1-1`  |
|`<= 1.1.1-1` | `<= 1.1.1-1` |
|`^= 1.1.1`   | `<= 1.1.1`   |
|`== 1.1.1-1` | `<= 1.1.1-1` |
|`!= 1.1.1-1` | `!= 1.1.1-1` |

|`allow_any` before | after|
--------|-------
|`*`          | `*`          |
|`> 1.1.1-1`  | `*`          |
|`>= 1.1.1-1` | `*`          |
|`< 1.1.1-1`  | `*`          |
|`<= 1.1.1-1` | `*`          |
|`^= 1.1.1`   | `*`          |
|`== 1.1.1-1` | `*`          |
|`!= 1.1.1-1` | `!= 1.1.1-1` |


# Implementation Ideas

#### Gather and process in batch

One strategy is to define a collection of abstract constraints and transform
that into a new collection according to the ad-hoc rules. These new constraints
will be fed into the rules generator.

Good:

  - Paves an easy path for rule reduction steps and other optimizations.
  - Doesn't make rule generation any more complicated than it already is.

Bad:

  - Needs a refactor to separate out clause creation and translation to
    literals from rule generation itself.
  - How do we represent the altered requirements? `AbstractPackageRule`?
  - Might be hard to tie new rules to their original packages and/or jobs.

#### Create new `Requirement` objects with updated constraints (currently implemented)

  Before passing anything to the rules generator, transform each repository of
  packages according to the ad-hoc rules.

  We only need to worry about constraints that weaken the problem, i.e. looser
  bounds, more packages become eligible, some constraint gets nullified, etc.

  Good:

    - Less invasive. Works as a shim between the packages and the rules
  Bad:

    - Possibly harder to track results?
      - Attaching original requirement to new modified requirement
    - Doesn't allow for combining / reducing rules
    - ~~Makes rule generation more complicated~~
      - It's actually only a few lines
