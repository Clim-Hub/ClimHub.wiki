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

### Function Naming & Documentation

All functions fall into one of four groups:

<img alt="PackageWorkflow" src="https://github.com/user-attachments/assets/92ce9354-d63d-4744-9191-a42c85d1c6d5" style="width: 100%;" />

Some of these groups (like “DATA PROCESSING”) contain additional subgroups of functions. To make the package easy to use and increase discoverability of functionality, we give each function a name as follows:
PREFIX_FUNCTIONNAME
Where:
-	PREFIX = name of the function group this function belongs to. These are:
o	DATA DISCOVERY … Meta
o	DATA ACCESS … Access
o	DATA PROCESSING:
	Spatial Operations… Spatial
	Temporal Operations… Temporal
	Interpolation… Interpolate
	Metric calculation… Metrics
o	DATA DISSEMINATION … so far only visualization planned so no prefix needed
-	_ = a separator.
-	NAME = informative name for the function. Best to keep these to one word
The first letter of the PREFIX and NAME words are to be capitalized.

-	Function description
o	Summary – be concise. Describe input and output as well as what the function does.
o	Details – be as precise as possible while remaining concise. Where you can make reference to published papers describing what the function does or papers/data sources where data is downloaded.
o	Return – Object class in R descriptor (e.g., list, SpatRaster, etc.) followed by description of the contents.


### Argument Naming & Documentation

Write in camelCase:  
-	Should they be sorted by importance for each function or alphabetically?
-	We should have a master list of arguments, and which functions use them to avoid arguments with different names that target the same information.
-	Argument/ Parameter description
o	In order write:
	Object class in R (Logical, Character, Numeric, etc.).
	(Required/Optional).
	Description of the argument itself and its impacts on the function if necessary
