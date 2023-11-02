There are two boards we use, [Sprint planning](https://github.com/iobio/gene.iobio.vue/projects/3) and [Current sprint](https://github.com/iobio/gene.iobio.vue/projects/2), they are what you'd expect from their names. 

Within [Sprint planning](https://github.com/iobio/gene.iobio.vue/projects/3) we have many self explanatory columns. Perhaps important is the Next sprint column, this is the column we will carry over to the [Current sprint](https://github.com/iobio/gene.iobio.vue/projects/2) board. Sprints are essentially equivalent with releases. 

We'll have a reasonable set of issues (maybe 5-10) to be addressed in the next sprint/release. @alistairnward and @mvelinder will be mostly responsible for defining which issues are in the sprint and developers will help define scope and the effort required for each issue. For each issue we'll assign (under Assignees on the issue) the developer incorporating the changes and @mvelinder and @alistairnward (for testing later). Please also include a sufficient explanation of the issue and testing steps as they are needed. A group member without any previous knowledge of the issue should be able to come in and understand the issue and test it based solely on the information provided. 

Within the Current sprint board, issues from the Next sprint column of the Sprint planning board will move to the `To do` column. From there, developers will take their assigned issues and move them to the `In progress` column. 

Naming convention for feature/issue branches: `yourname_issue#_label`

For example: 
```
tony_574_show_allele_counts_for_singleton
```

When the issues has been addressed, the developer will test on their localhost. If the issue requires feedback or quick testing, the developer can deploy it dev.gene or create a draft Pull request which will generate a quarantest link and tag the respective team members. 



**Code reviews**: 

If the issue is a simple task such as changing the style of a button, updating text, or fixing a bug the developer can merge the pull request directly into the `dev` branch without requesting for code review. 
However, If the issue deals with a complex task such as adding a new feature or changing the behavior of the system, the developer can request code reviews from other developers and move the issue to `Code review` column. 

Please refer to the “[Requesting code reviews](https://github.com/iobio/gene.iobio.vue/wiki/Requesting-for-code-reviews)” page for code review guidelines.


The reviewer can test the functionality on quarantest and check the code on GitHub’s `Files changed` tab.
If the functionality cannot be tested on quarantest, the developer has to specify that the Pull Request needs to be built locally. If everything looks satisfactory, the reviewer can approve the Pull request or request for changes.

Once approved the developer can merge the PR to the `dev` branch. For issues that do not require code reviews, the developer can merge the PR directly to `dev` branch. This will trigger GitHub actions to deploy the merged branch to the staging environment (stage.gene). The developer now moves the issue to `Review in progress` column and notifies @alistairnward and/or @mvelinder for functional testing on stage.gene.iobio.io 

Once functional testing has been signed off on, the issue will be moved to the `Reviewer approved` column. The developer can now close the issue. 


**Summary:**
* Functional testing: stage.gene
* Code review testing: quarantest
* Quick feedback: dev.gene (Developer deploys to dev.gene and asks a team member to check it)


**New release deployment:**

 When all the issues in a current sprint have completed the development and review process, the `dev` branch will be merged into the master branch and deployed to production. 

Create a new “[Release](https://github.com/iobio/gene.iobio.vue/releases)” when a new version of gene.iobio is deployed to production and tag the release to the `master` branch.
Also add references to the issues that were completed during the sprint in the description. 

Please complete the tasks outlined in [Deploing gene.iobio to production AWS](Deploying-gene.iobio-to-production)
