> **This page has moved.** The current version of this page is at **[https://epplussoftware.com/docs/about-epplus/using-our-develop-nuget-feed/](https://epplussoftware.com/docs/about-epplus/using-our-develop-nuget-feed/)**. The EPPlus documentation is no longer updated in this wiki; please use [the EPPlus guides](https://epplussoftware.com/docs/) and update your bookmarks.

Our 'develop' branches are built and published in our Nuget feeds at [AppVeyor](https://www.appveyor.com/).  
There is one nuget feed per active major version of EPPlus: 

|EPPlus version|Nuget feed url|
|:---- |:---- |
|EPPlus 8|https://ci.appveyor.com/nuget/epplus-l8yr108i38kk|
|EPPlus 7|https://ci.appveyor.com/nuget/epplus-5bts77qk2spj|
|EPPlus 6|https://ci.appveyor.com/nuget/epplus|

To add the feed to Visual Studio, follow these steps:

1. In the Visual Studio (2019 or higher) menu, choose _Tools --> Nuget Package Manager --> Package Manager Settings_.
1. In the tree view to the left, select Package Sources.
1. Press the `+` button, enter a Name and a paste the link (see above) into the source text box. Press the `Update` button.
1. In the Nuget package install window, select the source added.
1. Check the Include pre-release checkbox. Search for EPPlus and install the package.

The actual Nuget package can also be downloaded locally to setup a local feed using these URLs:

- EPPlus 8: https://ci.appveyor.com/project/EPPlusSoftware/epplus8/build/artifacts
- EPPlus 7: https://ci.appveyor.com/project/EPPlusSoftware/epplus7/build/artifacts
- EPPlus 6: https://ci.appveyor.com/project/EPPlusSoftware/epplus6/build/artifacts  

### See also
- [Branching strategy and CI](https://epplussoftware.com/docs/about-epplus/branching-strategy-and-ci/)
- [Set up a local Nuget feed (Microsoft)](https://learn.microsoft.com/en-us/nuget/hosting-packages/local-feeds)


