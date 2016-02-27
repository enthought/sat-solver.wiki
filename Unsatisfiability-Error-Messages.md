# Unsatisfiability Error Messages

Owner: @johntyree

This page is for gathering and testing out ideas for recovering good error messages from failed solver runs.

The fragility of the current solution is tracked in https://github.com/enthought/sat-solver/issues/142. If this results in a robust technique for putting together informative error messages that aren't overwhelming, please go close that issue.

------


When the sat-solver terminates unsuccessfully, we're left with three things.

- Conflict clause: The clause we were looking at when we discovered that we needed to backtrack but had no options left.
- Learned clause: The new clause derived from attempting to backtrack away from the conflict clause.
  - This has a trail of clauses attached to it which should include the conflict clause.
  - This should consist of exactly one literal which is opposite to what has already been assigned to the id. I.e., if we've assigned True to id 4, then this clause will be `(-4,)`.

If we extract the literal (the "implicand") in the learned clause, we can look it up in our dict of `id -> assigning clause` to find the clause that led to its assignment. My current understanding is that if for some reason the solver had come to this conflict from the opposite direction, this "implicand clause" would be the conflict clause and vice versa.

Our current strategy is to gather up the conflict clause, learned clause, and the implicand clause, flatten out any learned clauses by replacing them with their clause trails, and then searching for `RuleType.job_*` among them.

When we find them, we search for paths between them that explain the failure.

Sometimes, however, it seems like the clause trails include things that aren't really related to our conflict, they just happened to be touched on the way to failure.

It's also not enough to just look at the implicand, because it isn't necessarily what failed, just the thing we learned. It might make more sense to look at each of the values of the literals in the conflict clause.