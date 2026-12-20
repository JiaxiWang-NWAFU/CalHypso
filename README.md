# CalHypso: An ArcGIS Extension for Hypsometric Analysis

## Overview

**CalHypso** is an ArcGIS extension designed to extract hypsometric curves from digital elevation models (DEMs) and calculate their associated statistical moments. It provides a GIS-based approach for conducting hypsometric analysis of drainage basins and examining their geomorphic characteristics.

This repository provides access to the CalHypso ArcGIS extension for researchers interested in applying hypsometric analysis in ArcGIS, particularly for calculating hypsometric curves and the hypsometric integral (HI) of drainage basins.

**Important:** CalHypso was originally developed by Pérez-Peña, Azañón, and Azor (2009). This repository is maintained by Jiaxi Wang for research reference and academic use. The original software authors and publication must be properly acknowledged whenever the software is used.

## Original publication

The software was introduced in the following peer-reviewed publication:

Pérez-Peña, J. V., Azañón, J. M., & Azor, A. (2009). CalHypso: An ArcGIS extension to calculate hypsometric curves and their statistical moments. Applications to drainage basin analysis in SE Spain. *Computers & Geosciences*, 35(6), 1214–1223.

https://doi.org/10.1016/j.cageo.2008.06.006

Please refer to the original publication for the theoretical background, computational methodology, and details of the software.

## Main functions

CalHypso was developed to facilitate hypsometric analysis within the ArcGIS environment. Its main functions include:

- Extracting hypsometric curves from digital elevation models (DEMs).
- Processing multiple drainage basins.
- Calculating the statistical characteristics of hypsometric curves.
- Supporting the calculation of the hypsometric integral (HI) and related geomorphic indices.

Hypsometric analysis can be used to characterize the elevation distribution and geomorphic development of drainage basins.

## Repository contents

The repository currently contains the following file:

| File | Description |
|---|---|
| `CalHypso AG101.zip` | Archived CalHypso ArcGIS extension package. The filename indicates an ArcGIS 10.1-related package; compatibility with other ArcGIS versions has not been independently verified. |

## Usage

CalHypso is intended to be used within the ArcGIS Desktop environment.

A general workflow for hypsometric analysis is as follows:

1. Prepare a DEM covering the study area.
2. Delineate drainage basin boundaries and prepare the corresponding basin polygons.
3. Load the required spatial data into ArcGIS.
4. Install or load the CalHypso extension according to the original software package.
5. Run CalHypso to extract hypsometric curves and calculate the associated statistical parameters.
6. Export and interpret the results for subsequent geomorphic analysis.

For detailed instructions on the software methodology and its implementation, please consult the original publication.

## How to cite

If you use CalHypso in your research, please cite the original publication:

**Recommended citation (APA style):**

Pérez-Peña, J. V., Azañón, J. M., & Azor, A. (2009). CalHypso: An ArcGIS extension to calculate hypsometric curves and their statistical moments. Applications to drainage basin analysis in SE Spain. *Computers & Geosciences*, 35(6), 1214–1223. https://doi.org/10.1016/j.cageo.2008.06.006

**Suggested citation in the Methods section:**

"Hypsometric curves and their associated statistical parameters were calculated using the CalHypso extension for ArcGIS (Pérez-Peña et al., 2009)."

## Acknowledgements and copyright

CalHypso was originally developed by **J. V. Pérez-Peña, J. M. Azañón, and A. Azor**. All original software rights and intellectual property belong to their respective authors and/or rights holders.

This repository is maintained by **Jiaxi Wang** for academic reference and research purposes. The repository maintainer is not the original developer of CalHypso and does not claim ownership of the original software.

The presence of the software in this repository does not imply that it has been released under an open-source license or that redistribution has been authorized by the original authors. Please respect the original authors' intellectual property rights and seek permission where necessary before redistributing or modifying the software.

## Disclaimer

This software is provided for research reference. Its compatibility with different ArcGIS versions and operating systems has not been comprehensively tested. Users are responsible for verifying the software's functionality and the accuracy of their results before applying it in scientific research or other practical applications.

For questions concerning the original software, please refer to the original publication and contact its authors.

---

**Repository maintainer:** Jiaxi Wang  
**Repository:** https://github.com/JiaxiWang-NWAFU/CalHypso
