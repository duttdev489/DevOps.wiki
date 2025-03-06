CI - Continuous Integration

CD - Continuous Delivery

Components of a CI/CD Pipeline
1. Version Control Repository
2. Pipeline (Orchestrator)
3. Build Server
4. Deployer
5. Automation
6. Everything as Code ( No Manual Adjustments)
7. Test, Test, Test
8. Consistency
9. Integrate Frequently

## Source Control Strategies
1. Components of Version Control
2. Strategies of Version Control

### Components of Version Control
1. Repository 
*  A centralized place where all components below are part of
2. Branch
* a collection of files that has its own version history
3. Commit
* a single change on a given branch
4. Pull Request
* A request to merge one branch into another.

### Trunk Based Development (TBD)
* All work is done on the master branch
* When the code reaches an agreeable state -tag/release it.

PROS
* Very small change
* Continuous Code Merges
* Increase delivery throughput

Cons:
* Many tests

### GitHub Flow
* All work is done on individual branches
* Branches merged frequently

Pros:
* Master is always releasable
* Short lived branches

 Cons:
* Master is not always up to date
* Large changes to master

### Git Flow

* features merge to develop
* Release branches
* Feature and hotfix branches

PROS
* Master is always releasable
* Strict control

Cons:

* master is not always up to date
* Large changes to master
* complicated to enforce

### Environmental Branching

* Branch per environment
* Changes all to one branch
* Gradual release to production

PROS:
* Each env has its own branch
* Prod is always releasable

Cons:
* PROD is not always up to date.
* large changes to prod.
* Multiple merges per release.

