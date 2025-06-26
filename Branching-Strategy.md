## Summary

Our branching strategy follows the industry standard [GitHub flow](https://docs.github.com/en/get-started/using-github/github-flow) workflow. It only has a single permanent branch, **main**, and temporary **feature branches** that are created off of the **main branch** to develop new code for features, bug fixes, hotfixes, and other code changes. This reduces the merge conflicts that happen when maintaining multiple permanent branches. Instead of a permanent branch being linked with the _PROD environment_, **tagged releases** are used to deploy a discrete snapshot of the code to the _PROD environment_, which makes rollbacks and hotfixes easier to perform when needed.


## Issues with Previous Branching Strategy

The previous branching strategy involved having three permanent branches **main**, **val**, and **prod**. Each branch reflected what was in its corresponding environment, i.e. **main** to _DEV_, **val** to _VAL_, and **prod** to _PROD_. However, there were issues with maintaining these three long-lived branches. There were often merge conflicts when merging code from one branch to another that would require overriding `git` warnings and pushing new code directly to the higher branch, a process called a [force push](https://www.git-tower.com/blog/force-push-in-git/), which can result in lost code. There were also issues when code had been merged into the **main branch** that was not production ready, this code had to be manually removed from releases through a finicky process called [cherry-picking](https://www.geeksforgeeks.org/git/git-cherry-pick/). There was also the difficulty in creating hotfixes because the code could be so far off between the branches that it was difficult to not accidentally add code to the **prod branch** that should not be there yet or overwrite new code in the **main branch**. The last issue was rolling back changing in the _PROD environment_. If there was an issue with the latest deployment, it had to be manually removed from the branch, which can be time consuming and error prone (see [this article](https://codefresh.io/blog/stop-using-branches-deploying-different-gitops-environments/) for more explanation issues with long-lived branches).


## New Branching Strategy

Our new branching strategy attempts to alleviate these issues by only having a single permanent branch, **main**, which reflects the code that is currently in the _VAL environment_. The new strategy eliminates the _DEV environment_ because it uses the same data sources as the _feature environments_ and testing there is redundant if we move all the quality assurance steps before the code is merged into the **main branch**. This also ensures that all of the code in the **main branch** is always production ready.

In this strategy, the ***Devs*** create short-lived **features branches** off of the **main branch** and push the branches to GitHub which triggers the CI/CD pipeline to create a _feature environment_ for that branch in AWS and Opensearch (we will be referring to all development as features, **feature branches**, and _feature environments_ for simplicity, the same process applies to bugs, clean up tasks, and hotfixes). Each feature is worked in separate branches. This code isolation makes it easier to find bugs and manage merge issues. When development is complete on that feature, it is peer reviewed by ***another Dev*** to ensure the code quality, then it is tested by ***QA*** in the _feature environment_. Some features will also require ***CMS or a Product Manager*** to provide acceptance testing to ensure that the feature meets their expectations. Once the feature is passes all of the assurance checks, it is merged into the **main branch**, which triggers its deployment to the _VAL environment_. The other **feature branches** and _feature environments_ are not affected by this change, but ***Devs*** should pull the new code into their **feature branch** as soon as they can to handle any merge conflicts early.

The release process is very streamlined with this strategy. Instead of having to elevate changes through multiple branches, dealing with merge conflicts and cherry picking, the ***Tech Lead*** simply creates a [**tagged release**](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases) in GitHub. A **tagged release** is a snapshot of the **main branch** at that exact moment in time. The **tagged release** is not affected by any code that is added to the **main branch** after it is created. This also makes it easier to roll the _PROD environment_ back to a previous **tagged release** quickly if there is an issue with the currently deployed **tagged release**. 

If a hotfix is needed, a ***Dev*** creates a **hotfix branch** from the latest **tagged release**. They use the same process as working a feature described above. Once the fix has been completed and quality checked, the ***Tech Lead*** creates a **tagged release** from the **hotfix branch**. This automatically deploys the fix to the _PROD environment_. Then the **Dev** squashes and merges the **hotfix branch** into the **main branch** and the hotfix deploys to the _VAL environment_ keeping all of the code in sync and ensuring none of the fixes are lost.


## Branching Strategy Process

![MACPRO-Single-Branch-Strategy-Val-Prod drawio](https://github.com/user-attachments/assets/f8d7be2a-3ae4-4357-82ff-77cbe98ae125)


### Developing a Feature

1. ***Dev*** creates a **feature branch** off of the **main branch** and pushes it to GitHub. This triggers the creation of a _feature environment_ to be used as the back-end for development and testing.
2. ***Dev*** create a PR from the **feature branch** to the **main branch**.
3. ***Dev*** completes the development for the feature.
4. ***Another Dev*** reviews the PR.
5. ***QA*** confirms that the feature is working as expected in the _feature environment_.
6. ***CMS or Product Manager*** approves the feature in the _feature environment_.
7. ***Dev*** squashes and merges the **feature branch** into the **main branch**. This triggers a deployment to the _VAL environment_. It also deletes the **feature branch** and cleans up the _feature environment_.
8. ***QA*** confirms that the feature is working as expected in the _VAL environment_.


### Creating a Release

1. ***Tech Lead*** confirms that all of the work needed for the release is in the **main branch**.
2. ***Tech Lead*** creates a release tag that follows the [semver](http://semver.org/) minor release standard format. Clicks the “Generate release notes” button to create release notes. Clicks the “Publish release” button to create the tag and trigger a deployment to the _PROD environment_.
3. ***QA*** confirms that the features are working as expected in the _PROD environment_.
4. ***CMS*** confirms acceptance of features in the _PROD environment_.


### Performing a Hotfix

1. ***Dev*** finds the commit ID of the latest release using the command below, where `<vX.X.X>` is replaced with the latest release tag.
   `git rev-list -n 1 <vX.X.X>`
2. ***Dev*** creates a **hotfix branch** from the commit ID using the command below, where `<vX.X.X>` is replaced with the release tag and `<commit-id>` is replaced with the commit ID from above.
   `git branch release-<vX.X.X> <commit-id>`
3. ***Dev*** pushes the **hotfix branch** to GitHub which triggers the creation of a _hotfix environment_.
4. ***Dev*** creates a PR from the **hotfix branch** to the **main branch**.
5. ***Dev*** completes the development of the fix.
6. ***Another Dev*** reviews the PR.
7. ***QA*** confirms that the fixes are working as expected in the _hotfix environment_.
8. ***CMS or the Product Manager*** approves the fixes in the _hotfix environment_.
9. ***Tech Lead*** creates a release tag that follows the semver patch release format. Updates “Target” to point to the **hotfix branch**. Clicks the “Generate release notes” button to create release notes for the tag. Clicks the “Publish release” button which triggers a deployment to the _PROD environment_.
10. ***QA*** confirms that the fixes are working as expected in the _PROD environment_.
11. ***CMS*** confirms acceptance of the fixes in the _PROD environment_.
12. ***Dev*** squashes and merges the **hotfix branch** into the **main branch** which triggers a deployment to the _VAL environment_.
13. ***QA*** confirms that the feature is working as expected in the _VAL environment_.