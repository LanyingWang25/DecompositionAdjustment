
## DecompositionAdjustment
Adjustment of scRNA-seq data to improve cell-type decomposition of spatial transcriptomics

## Description
Most sequencing-based spatial transcriptomics (ST) technologies do not achieve single-cell resolution where each captured location (spot) may contain a mixture of cells from heterogeneous cell types, and several cell-type decomposition methods have been proposed to estimate cell type proportions of each spot by integrating with single-cell RNA sequencing (scRNA-seq) data. However, these existing methods did not fully consider the effect of distribution difference between scRNA-seq and ST data for decomposition, leading to biased cell-type-specific genes derived from scRNA-seq for ST data. To address this issue, we develop an instance-based transfer learning framework to adjust scRNA-seq data by ST data to correctly match cell-type-specific gene expression. We evaluate the effect of raw and adjusted scRNA-seq data on cell-type decomposition by eight leading decomposition methods using both simulated and real datasets. Experimental results show that data adjustment can effectively reduce distribution difference and improve decomposition, thus enabling for a more precise depiction on spatial organization of cell types. We highlight the importance of data adjustment in integrative analysis of scRNA-seq with spatial transcriptomics data and provide guidance for improved cell-type decomposition.

## Framework
The framework adjusted scRNA-seq data to correctly match the cell-type-specific gene expression and estimate the cell type composition of each spot. 
we collected simulated and real datasets and took raw/adjusted scRNA-seq and ST data as input, respectively, to decompose spots by existing methods. 
The framework including three steps:
1) we employed the KMM method to adjust scRNA-seq data by ST data.
   * 'KMM_Adjustment.py':
     * codes for data adjustment.
3) we decomposed on existing methods for the ST data using raw/adjusted scRNA-seq, respectively.
   * 'DecompositionMethods'：
     * codes for eight decomposition methods.
   * 'Construction_Simu_I.R':
     * codes for the construction of Simulated data I.    
3) we compared the Raw results and Adjusted results.

## Related link
* SPOTlight (v0.1.7) https://github.com/MarcElosua/SPOTlight
* SpatialDWLS ("Giotto" v1.1.1) https://github.com/RubD/Giotto
* RCTD ("spacexr" v2.2.1) https://github.com/dmcable/spacexr
* CARD (v1.0) https://github.com/YingMa0107/CARD
* STRIDE (v0.0.2) https://github.com/wanglabtongji/STRIDE
* stereoscope https://github.com/almaan/stereoscope
* cell2location (v0.1.3) https://pypi.org/project/cell2location/
* DSTG https://github.com/Su-informatics-lab/DSTG

## Datasets collection
Download links for the original data used to generate the figures and results in the paper are listed in Datasets Summary in Supplementary Table 1. The PDAC datasets and the scRNA-seq of MOB dataset were downloaded from NCBI GEO database (accession: GSM3036911, GSM4100723, GSE111672, GSE121891). The human heart dataset was downloaded from https://data.mendeley.com/datasets/mbvhhf8m62/2. The ISS data of human heart came from https://github.com/Moldia/in_situ_seq. The ST data of MOB dataset were downloaded from https://www.spatialresearch.org/resources-published-datasets/doi-10-1126science-aaf2403/.  
