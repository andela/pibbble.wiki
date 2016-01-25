## Git Workflow

**Here is a description of the workflow adopted for our project.** 

To contribute to the Pibbble repository, you must first have the Pibbble code-base on your local machine. Then you can create a feature branch using:

    > git checkout -b feature/own-feature staging

After working on the project on your local branch, push the feature branch to the remote repository:

    > git push origin feature/own-feature

Now, send a pull request on GitHub against the staging branch with a summary description of all the changes made to the project as the title of the pull request.

The Pull Request title should be in the following format

    > [PivotalStoryType #StoryID] Brief Summary of the Pull Request(Usually same title as the Pivotal Tracker Story) 

An example of a Pull Request is

    > [Feature #12398421] Authentication of Users using OAuth

Then you can delete both the remote and local branches created.

To delete the remote branch, use:

    > git push origin :feature/own-feature

To delete the local branch, use:

    > git branch --delete feature/own-feature

## Naming branches

Apart from the `master` & `staging` branches. There will be 2 types of branches which are the `feature` and `hotfix` branches.
* To name a `feature` branch, the convention is `feature/<the-feature-name>`
* For an `hotfix` branch, it is `hotfix/<the-hotfix-name>`

## Commit Messages 

* Check out [this list](https://robots.thoughtbot.com/5-useful-tips-for-a-better-commit-message) for how to write proper commit messages.
* Make reference to the Github issue number and Pivotal Tracker Story ID in the body of the commit message.