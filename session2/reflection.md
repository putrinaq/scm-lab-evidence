# Session 2 reflection

## Q1. How do Issues and pull requests together support change control?

An Issue records why a change is needed and the criteria it has to meet. A pull request shows the exact change made on a branch and holds the review discussion. Writing "Closes #1" in the pull request links the two, so merging it also closes the Issue. Anyone can later trace a line of code back to the reason it was changed.

## Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?

branch-a and branch-b both started from the same commit on main and changed the same line of session2/conflict-demo.md in different ways. After branch-a was merged, Git could not tell whether "staging" or "production" was correct, so I had to decide. A team can reduce conflicts by keeping branches small and short-lived and by pulling main into their branch often. Agreeing who is working on which file also helps.

## Q3. What would be lost if people merged straight into main without a pull request?

There would be no review before the change reaches main, so mistakes or secrets could slip in unnoticed. The discussion about why the change was made that way would not be recorded. The link between the change and its Issue would be weaker or missing. It would also be harder to see who checked the work and to trace or undo it later.
