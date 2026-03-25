Here, you will get an overview of all the most important matters related to `ClimHub`. 

# What is `ClimHub`?

`ClimHub` is a scalable, open-source infrastructure for managing climate data access and processing pipelines to streamline spatio-temporal data workflows in alignment with [FAIR principles](https://www.go-fair.org/fair-principles/). It provides a standardised framework as an `R` package, with planned cross-language support—for discovering, accessing, harmonising, processing, and analysing climate data in a reproducible and efficient way.

Originally developed as a prototype at [CICERO](https://cicero.oslo.no/en), `ClimHub` has evolved into a shared research infrastructure that underpins multiple projects across research disciplines. It is designed to reduce duplication of effort, improve data consistency, and enable collaboration across teams by offering a common toolbox and workflow paradigm. Beyond software, `ClimHub` represents an institutional shift toward reproducible science, open development practices, and integrated data engineering within climate research.

# What can `ClimHub` do?

`ClimHub` compartmentalises the lifecycle of climate (and other spatio-temporally explicit) data into four distinct *pillars* around which functionality are oriented:

<img src="https://github.com/user-attachments/assets/d7f29c82-0a04-4288-ae97-5b7273c36fa1" style="width: 100%;" />

*Figure 1: `ClimHub` Functionality Flowchart. `ClimHub` is oriented around four pillars of the data lifecycle with a selection of functions belonging to each pillar. Function naming follows conventions outlined in the [documentation conventions](https://github.com/Clim-Hub/ClimHub/wiki/Contributing-to-ClimHub#documentation-guidelines) for `ClimHub`. Note that this flowchart is non-exhaustive and focuses on some of the most important functions at this point in time.*

## Data Discovery
In this pillar, you will find functionality that interacts with metadata we have curated for different climate data products. Functions belonging to this pillar give you insight into what data products `ClimHub` currently supports access of, their important characteristics such as spatial and temporal extent and resolution as well as what variables are contained therein and how to attribute these contents of each product.

## DataAccess 
This pillar contains one function for each data product supported by `ClimHub`. Using standardised argument naming and backbone helper functions, functions of this pillar streamlines and harmonise data retrieval while augmenting downloaded data with informative metadata fields to adhere to FAIR principles and ensure provenance of data throughout your work.

## Data Processing
Here, you will find a number of functions aimed at packaging up reproducible and efficient workflows that are repeated across most data handling efforts for spatial or spatio-temporal data. This includes spatially explicit operations like limiting data to specific areas via cropping/masking and reprojecting data to align in shared coordinate reference systems. More complex spatial operations for aggregation and disaggregation via interpolation are also supported by this pillar. In addition, `ClimHub` makes available functionality to carry out temporal aggregation. Finally, taking these operations to their logical conclusion, `ClimHub` provides functions for the standardised calculation of important metrics derived from climate data such as the [ETCCDI](https://www.sciencedirect.com/science/article/pii/S2212094719302439) or [Bioclimatic Variables](https://www.worldclim.org/data/bioclim.html).

## Data Dissemination
This final pillar is a crucial one. Data you prepare, no matter how well handled and processed, is only as good as its applications and adherence to FAIR principles. Functions in this pillar are aimed at enhancing contemporary practices in data dissemination with easy-to-use and customise visualisation functionality, provisioning of a data provenance string to track the lifecycle of the data through the `ClimHub` framework as well as checks for compliance with the [CF metadata convention](https://cfconventions.org/) for the resulting NetCDF data on your hard drive to streamline data archiving and publication.


# Who is behind `ClimHub`?


https://github.com/Clim-Hub/ClimHub/wiki/Contributing-to-ClimHub
