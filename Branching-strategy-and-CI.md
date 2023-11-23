## Branching strategy

### develop[major version]
Our development main branches. All feature branches/pull requests should be merged into this branch. There is one develop branch per major version of EPPlus (ex. `develop6`, `develop7`, etc). When [submitting a pull request](https://github.com/EPPlusSoftware/EPPlus/blob/develop/CONTRIBUTING.md) to EPPlus, please set this branch as target.

From version 7 we have renamed the previous `develop` branch to `develop6`. To change this locally you should do this:
```
git branch -m develop develop6
git fetch origin
git branch -u origin/develop6 develop6
git remote set-head origin -a
```

The active branch of our repository is always the develop branch for the latest major version.

### feature/bug branches 
These are separate branches that will be merged into the develop branch when they are ready (via pull request). These branches should be named `feature/[name]` or `bug/[name]`. If these branches are related to an issue the issue number with a #-prefix should be mentioned in the description.

After the pull request has been closed these branches are deleted.

### release branches
There is one release branch created for each [release](https://github.com/EPPlusSoftware/EPPlus/releases). These branches are named `release/epplus[Major].[Minor].[Patch]`

## Continous integration
The develop branches are automatically built with Appveyor for every new commit. This build runs all the unit tests and, if successful, deploys the build in our Appveyor Nuget feed for [version 6](https://ci.appveyor.com/nuget/epplus6) and [version 7](https://ci.appveyor.com/nuget/epplus7).  .  

Also see [Using our develop Nuget feed](Using-our-develop-Nuget-feed)

## See also
- [Using our development nuget feed](Using-our-develop-Nuget-feed)