## For active contributors contribution!

If you are an active member ready to code (welcome!), 

please feel home and be aware of a few things on the implementation process
 
This process ensures code has been reviewed by someone before going to production.
This process may be loose sometimes ; it should be taken as a guidance, not authoritarian rules 

### Issues:

- Are here to discuss about future implementations 
- You do not want to open an issue for simple fixes (syntax, test coverage)

### Branching:

- Nobody commit on `master`. Open a branch to commit
- `master` is always ready for  production
- If a branch is related to an issue, branch name should start by issue number ie. `git branch 42-branch-that-answer-everything`. 
- Commit **only** on you own branches
- Comment or review other contributors branches/commits.

### Pull Request:

- Submit PR from your forked repo or [ask us](mailto:hello@inventaire.io) for permissions to push on inventaire repo.
- Ask a reviewer to look at your code.

## Merge:

- Prefer rebase before merge ([here](http://gitready.com/intermediate/2009/01/31/intro-to-rebase.html)'s why).
- suggested flow : 
  - `git pull` to avoid trouble
  - `git rebase master` to put commits on top & to fix conflicts
  - `git merge --no-ff [branch]` (no-ff flag to keep graphic visualisation of merged branches)
- Merge validated PR that have at least on approved review. Avoid merging you own branch.
