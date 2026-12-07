Git Revert
Q. What is Git Revert?
ans- Git revert is used to undo a previous commit without deliting the existing commit history.

Syntax
git revert <commit-id>

Example
git revert abc123

Q2. How to check commit-id ?
ans- git log
git log --online (for one liner output)

important points
. Git revert creats a new commit.
. It doed not delete previous commit history.
. it is safer when working with shared repositories.
