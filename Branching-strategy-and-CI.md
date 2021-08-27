## Branching strategy

### master
The master branch is only used for deployments of new versions and should correspond to the latest published version on Nuget. There should be labels for each version.

### develop
Our development main branch. All feature branches/pull requests should be merged into this branch. When [submitting a pull request](https://github.com/EPPlusSoftware/EPPlus/blob/develop/CONTRIBUTING.md) to EPPlus, please set this branch as target.

### feature/bug branches 
These are separate branches that will be merged into the develop branch when they are ready.

### release branches
There is one release branch created for each [release](https://github.com/EPPlusSoftware/EPPlus/releases). These branches are named release/epplus[Major].[Minor].[Revision]

## Continous integration
The develop branch is automatically built with Appveyor for every new commit. This build runs all the unit tests and, if successful, deploys the build in our [Appveyor Nuget feed](https://ci.appveyor.com/nuget/epplus).  

Also see [Using our develop Nuget feed](Using-our-develop-Nuget-feed)