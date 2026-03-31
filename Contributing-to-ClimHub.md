Great to know you are interested in contributing to this data lifecycle framework. Of course, before you can get cracking, there are some important bits of groundwork that need to be covered to make sure your time and ours is used as efficiently as possible. No worries, though: we will be as brief as possible.

# Development Requests

<img align="right" width="580" alt="Issue Templates" src="https://github.com/user-attachments/assets/1e1a20f0-d816-462a-a677-4ef5e425bc0a" />

The easiest way of contributing to `ClimHub` is through getting in touch with us and making us aware of issues you are facing or features you would like to see implemented. Unless what you want to share with us is strictly confidential, please do so by [opening an issue](https://github.com/Clim-Hub/ClimHub/issues) on the `ClimHub` github repository. 

<br> 

To this end, we have put together some issue templates which we hope will be self-explanatory:

# Development Guidelines

If you are ready to get properly stuck in with jumping onto the development team for `ClimHub`, we'd be delighted to have you! To help you join us as easily as possible and hit the ground running making contributions to `ClimHub` let's go over some development routines and style choices we have agreed on for `ClimHub`.

## Feature Branches
We organise our code and framework development through [Feature Branches](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-branches) that are usually linked to specific [issues](https://github.com/Clim-Hub/ClimHub/issues). Conclusively, when preparing code contributions to `ClimHub`, please open a corresponding issue where you describe the feature or fix you are contributing, create a branch linked to this issue, stash your edits to code or new code in this branch and subsequently open a pull-request to the `master` branch to have your contributions make their way to the main version of `ClimHub`.

## Semantic Versioning
To streamline versioning of `ClimHub`, we have implemented automatic semantic versioning. When making commits to a feature branch, please make sure that your commit messages begin with a keyword for semantic versioning. These are as follows:

- feat: feature related changes
- fix: bug fixes
- perf: performance related changes
- BREAKING CHANGE: breaks the current version
- docs: documentation
- ci: CI pipeline related

## Documentation Guidelines

Pulling together contributions from different developers is a non-trivial undertaking. Especially when we try to establish one coherent data handling framework for data as complex and multi-facetted as the data `ClimHub` aims to handle. To avoid issues, we have agreed on some documentation and naming conventions which you should keep in mind when preparing your own contributions to `ClimHub`.

### Function Naming & Documentation

**------ Function Naming ------**

All user-facing functions in `ClimHub` fall into one of four pillars of the data lifecycle:

<img alt="PackageWorkflow" src="https://github.com/user-attachments/assets/92ce9354-d63d-4744-9191-a42c85d1c6d5" style="width: 100%;" />

To keep an overview of what functions are useful for and allow for a straightforward onboarding of new developers and users, we have decided to have function names reflect their placement within a specific pillar via a name prefix such that a function name comes about as:

PREFIX_FUNCTIONNAME

where:
* PREFIX = name of the function group this function belongs to. These are:
- "Discovery" for data discovery functions
- "Access" for data access functions

The pillar "Data Processing" contains an abundance of functions in need of their own prefixes for easily identifiable functions with concise names. As a result, we have opted for the following prefixes in this pillar of functions:
- "Spatial" for spatial operations such as limitation/cropping/masking, reprojection, and aggregation
- "Temporal" for temporal operations such as aggregation
- "Interpolate" for spatial interpolation of data and functionality needed to support these operations
- "Metrics" for functions that calculate specific metrics from input data

The "Data Dissemination" pillar contains few functions that are so specialised that we have decided to not give them any prefixes.


The NAME component following the "_" (underscore separator) after the PREFIX component ought to describe what the function does within its respective prefix category. This NAME component must be informative and concise. If possible, please keep this component to one word

The first letter of the PREFIX and NAME words are to be capitalized.

Lastly, there exists another group of functions that are usually not visible to end-users. These start with the prefix "Helper" and identify functionality that is used to compartmentalise out functionality that is needed in user-facing, exported functions.

**------ Function Description ------**  

The description and example documentation of a function in `ClimHub` is a massive priority to us and we place great value on proper documentation and example provisioning for every function within `ClimHub` - no matter whether they are exported to the end-user or not.

We recognise these blocks within a function description for `ClimHub`:
- `@title:` A concise but descriptive title for the function (this is not the same as the PREFIX_NAME we described above)
- `@summary:` A concise description of input and output as well as what the function does.
- `@details:` A description that is as precise as possible while remaining concise. Here you can make reference to published papers describing what the function does or papers/data sources where data is downloaded.
- `@author:` The name(s) of contributors to a function
- `@examples:` Self-contained `R` scripts that execute the function that is being described. If there are major differences in how the function behaves given different argument specification, please demonstrate this here. For examples that take long to execute, you can wrap them in a dontrun statement.
- `@return:` Object class in `R` descriptor (e.g., list, CFDataset, SpatRaster, etc.) followed by description of the contents.


### Argument Naming & Documentation
**------ Argument Naming ------**  
Argument names must be written in camelCase. We are currently working on a master list that reports argument usage across functions in `ClimHub` to keep naming accessible and harmonised across the entire framework.

**------ Argument Description ------**  
Arguments (identified with the `@param` label in a function description) should be described in order as follows:
- Object class in R (Logical, Character, Numeric, etc.).
- (Required/Optional).
- Description of the argument itself and its impacts on the function if necessary

Please familiarise yourself with the argument names already in use across `ClimHub` [here](https://github.com/Clim-Hub/ClimHub/blob/master/.github/ArgumentUsage.xlsx).
