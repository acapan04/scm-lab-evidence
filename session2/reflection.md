# Session 2 Reflection

## Q1. How do Issues and pull requests together support change control?
The Issue records why a change is needed and what counts as done, so everyone agrees on the request before any work starts. The pull request then shows exactly what was changed, and it links back to the Issue with Closes #1. Together they give a trail from the reason, to the change, to the review, to the merge. In my case Issue #1 and PR #2 let anyone see who asked for the template, what was added, and when it was merged.

## Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?
The conflict happened because branch-a and branch-b both started from the same commit and changed the same line of conflict-demo.md in different ways. Git merged branch-a fine, but when branch-b came in it could not decide between staging and production, so it asked me to choose. A team can reduce this by keeping branches short, pulling from main often, splitting work so people edit different files or lines, and talking before changing a shared line.

## Q3. What would be lost if people merged straight into main without a pull request?
There would be no review, so mistakes, stray files or secrets could reach main without anyone else seeing them. There would also be no written record of why the change was made, who checked it and when it was approved. Without the link to an Issue, the change would not be traceable to a request, and it would be harder to undo or explain later.
