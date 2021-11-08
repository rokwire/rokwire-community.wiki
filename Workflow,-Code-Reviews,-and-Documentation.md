## Development Workflow

### Create a GitHub account, if you don’t already have one.
To make a contribution to what is hosted at the Rokwire Github organization, you will have to [create a Github account](https://www.wikihow.com/Create-an-Account-on-GitHub). You do not need to use your University credentials nor authorization to participate. Once you do this, you can contribute to the [Illinois App discussion board](https://github.com/rokwire/rokwire-community/discussions), issue a [pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests) to a public repository, or work on an instance of the Illinois App.

### Get started by creating issues.
When you want to push your work to a repository, or simple interact with the development team, you will want to use [Github issues](https://docs.github.com/en/issues). This is an essential part of the _development workflow_. Use our [issue templates](https://github.com/rokwire/illinois-app/issues/new/choose) to address one of several types of issue: [accessibility report](https://github.com/rokwire/illinois-app/issues/new?assignees=pmarkhennessy&labels=&template=accessibility-report.md&title=%5BACCESSIBILITY%5D), [usability report](https://github.com/rokwire/illinois-app/issues/new?assignees=pmarkhennessy&labels=&template=usability-report.md&title=%5BUSABILITY%5D), [bug report](https://github.com/rokwire/illinois-app/issues/new?assignees=pmarkhennessy&labels=Type%3A+Bug&template=bug_report.md&title=%5BBUG%5D+), [security vulnerability](https://github.com/rokwire/illinois-app/security/policy), and [feature request](https://github.com/rokwire/illinois-app/issues/new?assignees=pmarkhennessy&labels=Type%3A+Feature+Request&template=feature_request.md&title=%5BFEATURE%5D+). 

Start the development workflow either by creating a new issue using these templates or by adding to an existing issue in the repository. When creating a new GitHub issue, please make sure to include as many details as possible. The templates will prompt you and help the development team better understand your request.

If you are adding to an existing GitHub issue, please make sure that you understand the issue clearly. If the description and discussion are not clear, please share your questions/comments in the issue to get things clarified before you start writing code. You are also encouraged to get in touch with the creator of the issue you are addressing, or the [Open-source Community Manager](mailto:rokwire-open-source@mx.illinois.edu).

### Create a fork of the repository and clone it to your development machine.
Check out the develop branch.
Create a feature or bugfix branch depending on the issue that you are trying to resolve. Please use the following naming convention for naming branches: <feature|bugfix>/<GitHub issue number>-<short description separated by hyphens>. For example, feature/201-add-support-for-kubernetes  

### Implement the new feature or bugfix on your branch
From your branch in the forked repository, make a pull request against the develop branch in the root repository. Please follow the instructions in the pull request template. Please link your pull request to the GitHub issue that you are trying to implement or fix. Please see the relevant GitHub documentation on this.

When the pull request is created, the code repository maintainer(s) gets added as reviewers automatically. Work with the maintainer(s) to get your change reviewed. The maintainer(s) may also invite other experts or developers as reviewers.
After your pull request is reviewed and approved by the maintainer(s), it will be merged to the develop branch using a squash commit.
After merging your branch to the remote develop branch, pull the latest code from the remote repository to your fork repository to view your change in your development environment.

At this point, you may want to delete your feature/bugfix branch in your fork repository.

## Code Reviews
Each repository will have at least one maintainer who will be responsible for reviewing the incoming pull request. In certain situations, other contributors may also be brought in as reviewers by the maintainer. After a pull request gets successfully reviewed, the incoming branch is merged to the develop branch. To keep the commit history clean, we will try to squash the commits into a single commit for each merge onto the develop branch. 

## Documentation
Currently, most of the developer documentation is available as READMEs in the code repositories. We describe the various API endpoints using the OpenAPI specification. The Rokwire Platform API documentation is available for your reference at https://api.rokwire.illinois.edu/docs/.

## Talent Creation
More to come.