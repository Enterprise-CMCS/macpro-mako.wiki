## Summary

The MACPro branching strategy follows 

![MACPRO-Single-Branch-Strategy-Val-Prod drawio](https://github.com/user-attachments/assets/f8d7be2a-3ae4-4357-82ff-77cbe98ae125)


## Developing a Feature

1. ***Dev*** creates a **feature branch** off of the **main branch** and pushes it to GitHub. This triggers the creation of a _feature environment_ to be used as the back-end for development and testing.
2. ***Dev*** create a PR from the **feature branch** to the **main branch**.
3. ***Dev*** completes the development for the feature.
4. ***Another Dev*** reviews the PR.
5. ***QA*** confirms that the feature is working as expected in the _feature environment_.
6. ***CMS or Product Manager*** approves the feature in the _feature environment_.
7. ***Dev*** squashes and merges the **feature branch** into the **main branch**. This triggers a deployment to the _VAL environment_. It also deletes the **feature branch** and cleans up the _feature environment_.
8. ***QA*** confirms that the feature is working as expected in the _VAL environment_.

## Creating a Release

1. ***Tech Lead*** confirms that all of the work needed for the release is in the **main branch**.
2. ***Tech Lead*** creates a release tag that follows the [semver](http://semver.org/) minor release standard format. Clicks the “Generate release notes” button to create release notes. Clicks the “Publish release” button to create the tag and trigger a deployment to the _PROD environment_.
3. ***QA*** confirms that the features are working as expected in the _PROD environment_.
4. ***CMS*** confirms acceptance of features in the _PROD environment_.

## Performing a Hotfix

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