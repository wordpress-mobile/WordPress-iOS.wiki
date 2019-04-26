In WordPress for iOS, we use this [GIT Flow](https://nvie.com/posts/a-successful-git-branching-model/). All bug fixes and new feature work is done using new branches that are then brought into `develop` using pull requests. The branch name should correspond to the issue number if the code is related to a bug fix and include a description. For example, if the issue number was 1000 and the issue was related to an editor crash, an appropriate branch name would be issue/1000-editor-crash. If your code is related to a new feature, then use the following branch naming style feature/feature-name-here.

As you commit code to these branches, don’t tag the issue number in the individual commit messages as it pollutes the pull request and makes it messier, just attach the issue number to the final pull request. Before you submit your final pull request, make sure all your branches are up to date with develop.

When you are ready, please, spend time crafting a good Pull Request, since it will have a huge impact on the work of reviewers, release managers and testers. 


### Anatomy of a good pull request:

**Title**: A good descriptive title.

**Issue**: Link to the GitHub issue this PR addresses.

**Description**: Take the time to write a good summary about this PR. Why is it needed? What does it do? When fixing bugs try to avoid just writing “See original issue” – clarify what the problem was and how you’ve fixed it.

**Testing instructions**: Step by step testing instructions. When necessary break out individual scenarios that need testing, consider including a checklist for the reviewer to go through.

**Images and Gif**: Include before and after images or gifs when appropriate.

**Labels**: We have labels for different types of PRs as well as different application areas, use them accordingly.



_Thank you very much for contributing to WordPress for iOS!_