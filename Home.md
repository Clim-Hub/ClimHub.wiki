Here, you will get an overview of all the most important matters related to `ClimHub`. 

# What is `ClimHub`?

<img align="right" width="230" alt="GitHubLogo" src="https://github.com/user-attachments/assets/19401d91-cb86-446d-a0da-27d2302161ff" />

`ClimHub` is a scalable, open-source infrastructure for managing climate data access and processing pipelines to streamline spatio-temporal data workflows in alignment with [FAIR principles](https://www.go-fair.org/fair-principles/). It provides a standardised framework as an `R` package, with planned cross-language support—for discovering, accessing, harmonising, processing, and analysing climate data in a reproducible and efficient way.

Originally developed as a prototype at [CICERO](https://cicero.oslo.no/en), `ClimHub` has evolved into a shared research infrastructure that underpins multiple projects across research disciplines. It is designed to reduce duplication of effort, improve data consistency, and enable collaboration across teams by offering a common toolbox and workflow paradigm. Beyond software, `ClimHub` represents an institutional shift toward reproducible science, open development practices, and integrated data engineering within climate research.

# What can `ClimHub` do?

`ClimHub` compartmentalises the lifecycle of climate (and other spatio-temporally explicit) data into four distinct *pillars* around which functionality are oriented:

<img alt="ClimHub_Flow_Functions" src="https://github.com/user-attachments/assets/db5aec63-3ed4-4e67-a9e6-74cdda4dbf6c" style="width: 100%;" />

*Figure 1: `ClimHub` Functionality Flowchart. `ClimHub` is oriented around four pillars of the data lifecycle with a selection of functions belonging to each pillar. Function naming follows conventions outlined in the [documentation guidelines](https://github.com/Clim-Hub/ClimHub/wiki/Contributing-to-ClimHub#documentation-guidelines) for `ClimHub`. Note that this flowchart is non-exhaustive and focuses on some of the most important functions at this point in time.*

## Data Discovery
In this pillar, you will find functionality that interacts with metadata we have curated for different climate data products. Functions belonging to this pillar give you insight into what data products `ClimHub` currently supports access of, their important characteristics such as spatial and temporal extent and resolution as well as what variables are contained therein and how to attribute these contents of each product.

## DataAccess 
This pillar contains one function for each data product supported by `ClimHub`. Using standardised argument naming and backbone helper functions, functions of this pillar streamlines and harmonise data retrieval while augmenting downloaded data with informative metadata fields to adhere to FAIR principles and ensure provenance of data throughout your work.

## Data Processing
Here, you will find a number of functions aimed at packaging up reproducible and efficient workflows that are repeated across most data handling efforts for spatial or spatio-temporal data. This includes spatially explicit operations like limiting data to specific areas via cropping/masking and reprojecting data to align in shared coordinate reference systems. More complex spatial operations for aggregation and disaggregation via interpolation are also supported by this pillar. In addition, `ClimHub` makes available functionality to carry out temporal aggregation. Finally, taking these operations to their logical conclusion, `ClimHub` provides functions for the standardised calculation of important metrics derived from climate data such as the [ETCCDI](https://www.sciencedirect.com/science/article/pii/S2212094719302439) or [Bioclimatic Variables](https://www.worldclim.org/data/bioclim.html).

## Data Dissemination
This final pillar is a crucial one. Data you prepare, no matter how well handled and processed, is only as good as its applications and adherence to FAIR principles. Functions in this pillar are aimed at enhancing contemporary practices in data dissemination with easy-to-use and customise visualisation functionality, provisioning of a data provenance string to track the lifecycle of the data through the `ClimHub` framework as well as checks for compliance with the [CF metadata convention](https://cfconventions.org/) for the resulting NetCDF data on your hard drive to streamline data archiving and publication.


# Who is behind `ClimHub`?

At present, the `ClimHub` team is made up of:

<img align="left" width="100" alt="Profile_Erik_round" src="https://github.com/user-attachments/assets/6f65b740-ecd1-40c8-b2f1-2d39e13a847f" />

**Erik Kusch** - *Lead Developer*  
Erik is a senior researcher at the [institute for international climate research CICERO](https://cicero.oslo.no/en) in Oslo, Norway where he focuses on data science and analysis of climate and nature risk. During his PhD in quantitative macroecology, Erik developed the [`KrigR` `R` package](https://github.com/ErikKusch/KrigR) - the spiritual predecessor of `ClimHub`. Building from this experience with lifecycle framework development and downstream analyses, Erik leads the developer team.

<img align="left" width="100" alt="Profile_Richard_round" src="https://github.com/user-attachments/assets/49938944-81c7-4b7e-bfa1-362af961da0e" />

**Richard Davy** - *Developer*  
Richard is a senior researcher at the [Nansen Environmental and Remote Sensing Center](https://nersc.no/en/the-nansen-center/) in Bergen, Norway. With a solid background if atmospheric sciences and downscaling approaches, Richard augments `ClimHub`'s selection of climate data products to support access of and contributes important interpolation algorithms.

<img align="left" width="100" alt="Profile_Taimur_round" src="https://github.com/user-attachments/assets/2e2f4070-c64f-4447-85ac-db218944c958" />

**Taimur Khan** - *Developer*  
Taimur is a Data Scientist in the Vegetation and Macroecology working group at the [Helmholtz Centre for Environmental Research - UFZ](https://www.ufz.de/index.php?en=49404) in Germany. He has a background in Software Engineering, Earth System Data Science and Remote Sensing. Previously, Taimur has developed several Open Source Software libraries in projects like [Deeptrees](https://deeptrees.de), [Biodiversity Digital Twin](https://biodt.eu), [Biodiversity Meets Data](https://bmd-rpoject.eu). In `ClimHub`, Taimur contributes to the dev ops, data validation and real-time data streaming features.
<br><br>

<img align="left" width="100" alt="Profile_Patrick_round" src="https://github.com/user-attachments/assets/3184579c-6caa-4b4a-8d29-1087da193734" />

**Patrick Van Laake** - *Developer*  
Description of Patricks work. Definitely worthwhile mentioning [`ncdfCF`](https://github.com/R-CF/ncdfCF) here as well as [`CFtime`](https://github.com/R-CF/CFtime) which make up an important part of the backbone of `ClimHub`.  
<br><br>

<img align="left" width="100" alt="Profile_Sam_round" src="https://github.com/user-attachments/assets/097ca173-88c1-4a62-ac07-2c041355a067" />

**Sam Mason** - *Developer*  
Description of Sams work here.
<br><br>

You too can join the team by [contributing to `ClimHub`](https://github.com/Clim-Hub/ClimHub/wiki/Contributing-to-ClimHub)
