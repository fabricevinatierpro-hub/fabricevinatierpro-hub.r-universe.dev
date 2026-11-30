
- [`{datalift}`](#datalift)
  - [Features](#features)
  - [Installation](#installation)
  - [Getting started](#getting-started)
  - [Available acquisition functions](#available-acquisition-functions)
  - [Authentication and
    configuration](#authentication-and-configuration)
  - [Output organization](#output-organization)
  - [Requirements](#requirements)
  - [License](#license)
  - [Citation](#citation)
  - [Development](#development)
  - [Package information](#package-information)

<!-- README.md is generated from README.Rmd. Please edit README.Rmd. -->

# `{datalift}`

<!-- badges: start -->

[![R-CMD-check](https://img.shields.io/badge/R--CMD--check-pending-lightgrey)]()
[![License: GPL
v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![R](https://img.shields.io/badge/R-%3E%3D%204.1.0-blue.svg)](https://www.r-project.org/)
[![R-universe](https://fabricevinatierpro-hub.r-universe.dev/badges/datalift)](https://fabricevinatierpro-hub.r-universe.dev/)

<!-- badges: end -->

<!-- Institutional and scientific partners: start -->

<div style="display: flex;
            justify-content: space-around;
            align-items: center;
            width: 100%;
            gap: 20px;
            margin: 25px 0;">

<a href="https://fabricevinatierpro-hub.r-universe.dev/datalift" target="_blank">
<img src="inst/app/www/datalift.ico"
         alt="DATALIFT"
         style="height: 15px; width: auto;"> </a>
<a href="https://www.inrae.fr/" target="_blank">
<img src="inst/app/www/Logo-INRAE_Quadri.png"
         alt="INRAE"
         style="height: 10px; width: auto;"> </a>

<a href="https://www.umr-lisah.fr/" target="_blank">
<img src="inst/app/www/logoLISAH-transp.png"
         alt="LISAH"
         style="height: 10px; width: auto;"> </a>

<a href="https://forge.inrae.fr/umr-g-eau/radis" target="_blank">
<img src="inst/app/www/Logo_Radis_v2.5_transpe_200px.png"
         alt="RADIS"
         style="height: 5px; width: auto;"> </a>

</div>

<!-- Institutional and scientific partners: end -->

**DATALIFT** (Territorial Data Acquisition) is an R package designed to
facilitate the acquisition, download and preparation of spatial and
environmental datasets from multiple online data providers.

Developed at **LISAH (Laboratoire d’étude des Interactions
Sol-Agrosystème-Hydrosystème)**, `datalift` provides a collection of
reusable R functions and an interactive Shiny application to automate
the retrieval of geospatial information over user-defined study areas.

The package aims to simplify the preparation of spatial datasets for
environmental monitoring, landscape analysis, biodiversity studies, soil
research and geographical applications.

The development of `datalift` builds on the work of the R community and,
in particular, on packages that provide essential functionality for its
data acquisition and processing workflows.

We warmly thank the developers and maintainers of `happign`, `lidarHD`
and `RADIS` for making these packages available and for their valuable
contributions to the R ecosystem. Their work has been an important
foundation for the development of `datalift`.

We also thank all the developers and contributors of the open-source
packages and tools on which `datalift` relies.

------------------------------------------------------------------------

## Features

### Satellite imagery

DATALIFT provides access to satellite imagery through the Copernicus
Data Space Ecosystem and its openEO API.

- **Sentinel-1 GRD**: acquisition of Ground Range Detected radar
  imagery.
- **Sentinel-2 L2A**: acquisition of Level-2A multispectral imagery.
- Automated openEO job submission and monitoring.
- Download and organization of satellite products.
- Support for subsequent vegetation index and radar backscatter
  processing.

### Geographical and topographical data

Acquisition of geographical datasets from several providers:

- **IGN**:
  - Digital Elevation Models (MNE).
  - LiDAR point clouds.
  - UAV-derived products.
  - Orthophotographs.
  - PCRS (Plan Corps de Rue Simplifié).
- **OpenStreetMap**:
  - Extraction of tracks and paths.
  - Road network information.
- **RPG**: Registre Parcellaire Graphique.
- **CLC**: CORINE Land Cover.
- **OCS**: land cover and land use datasets.
- **Soil data**: acquisition of available soil datasets.
- **WMS services**: raster acquisition at predefined spatial
  resolutions, including spatial tiling where required.

### Meteorological data

Integration with the Météo-France API:

- Selection of meteorological stations according to the study area.
- Download of station observations over a user-defined period.
- Support for different temporal resolutions.
- Management of station metadata.
- Local storage of downloaded observations.

### Data management

- Automated creation of output directories.
- Organization of datasets by provider and product.
- Spatial data export in GeoPackage, GeoTIFF and JPEG2000 formats,
  depending on the source.
- Management of spatial reference systems (including EPSG:2154).
- File size and acquisition duration utilities.
- Local file management and download verification.

------------------------------------------------------------------------

## Installation

### System dependencies on Ubuntu / Debian

When R needs to compile packages from source, some system libraries and
development headers must be installed before installing DATALIFT. This
is particularly relevant on Ubuntu systems, where packages such as `fs`
and `archive` may need to be compiled.

Open a system terminal and run:

``` bash
sudo apt update

sudo apt install build-essential pkg-config libuv1-dev libarchive-dev libcurl4-openssl-dev libssl-dev libxml2-dev libgdal-dev libgeos-dev libproj-dev libudunits2-dev libgl1-mesa-dev libglu1-mesa-dev libx11-dev pandoc texlive   
```

These are operating-system dependencies, not R packages. They cannot be
installed by `install.packages()` or declared as installable
dependencies in the R `DESCRIPTION` file. Administrator privileges
(`sudo`) are usually required.

### Recommended installation: R-universe

The easiest way to install DATALIFT is through its R-universe
repository.

``` r
install.packages(
  "datalift",
  repos = c(
    "https://fabricevinatierpro-hub.r-universe.dev",
    "https://cloud.r-project.org"
  )
)
```

This installation method resolves R package dependencies available
through the DATALIFT R-universe repository and CRAN. On Ubuntu / Debian,
install the system dependencies listed above first if R reports missing
libraries or compilation errors.

### Development version: INRAE Forge

The development repository is hosted on INRAE Forge:

<https://forge.inrae.fr/fabrice.vinatier/datalift>

To install the development version:

``` r
install.packages("remotes")

remotes::install_git(
  "https://forge.inrae.fr/fabrice.vinatier/datalift"
)
```

### Additional dependencies

Some functionalities rely on packages distributed outside CRAN.

| Package | Repository | Purpose |
|:---|:---|:---|
| `lidarHD` | INRAE Forge / DATALIFT R-universe | LiDAR data processing |
| `RADIS` | INRAE Forge / DATALIFT R-universe | Additional data access and processing functionality |
| `leaflet.extras` | GitHub | Additional interactive mapping tools |

If required, these packages can be installed separately:

``` r
# LiDAR processing and RADIS
install.packages(
  c("lidarHD", "RADIS"),
  repos = c(
    "https://fabricevinatierpro-hub.r-universe.dev",
    "https://cloud.r-project.org"
  )
)

# Additional Leaflet tools
remotes::install_github(
  "trafficonese/leaflet.extras"
)
```

------------------------------------------------------------------------

## Getting started

### Launch the Shiny application

DATALIFT includes an interactive Shiny application providing a graphical
interface for selecting study areas and downloading spatial datasets.

``` r
library(datalift)

run_app()
```

The application provides:

- An interactive map for selecting the study area.
- Polygon-based spatial selection.
- Dedicated acquisition panels for different data providers.
- Separate interfaces for freely accessible and account-based services.
- Configuration of acquisition parameters.
- Authentication management for Copernicus and Météo-France.
- Processing logs displaying acquisition progress and messages.

The application is designed to centralize the acquisition of
environmental and geographical datasets within a single interface.

### Use acquisition functions directly

DATALIFT functions can also be used independently of the Shiny
application.

First, define the study area:

``` r
library(sf)
library(datalift)

vWIN <- st_read("path/to/study_area.gpkg")
```

#### OpenStreetMap

Download tracks and paths:

``` r
datalift::load_OSM(
  vWIN = vWIN,
  path_export = "OUT"
)
```

#### Meteorological data

Download Météo-France observations:

``` r
datalift::load_METEO(
  vWIN = vWIN,
  path_export = "OUT",
  interval = "daily",
  from_date = "2020-01-01",
  to_date = "2025-12-31"
)
```

#### Sentinel-2 imagery

Download Sentinel-2 Level-2A imagery:

``` r
datalift::load_SENTINEL(
  vWIN = vWIN,
  path_export = "OUT",
  from_date = "2024-01-01",
  to_date = "2024-12-31",
  ref = "SENTINEL2_L2A"
)
```

**Note:** Acquisition functions may require authentication or additional
configuration depending on the data provider.

------------------------------------------------------------------------

## Available acquisition functions

The package includes dedicated functions for the acquisition and
preparation of different environmental datasets.

| Function                | Data source / product             |
|:------------------------|:----------------------------------|
| `load_MNE()`            | Digital Elevation Models          |
| `load_LIDAR()`          | LiDAR point clouds                |
| `load_UAV()`            | UAV-derived data                  |
| `load_PCRS()`           | Plan Corps de Rue Simplifié       |
| `load_ORTHO()`          | Orthophotographs                  |
| `load_RPG()`            | Registre Parcellaire Graphique    |
| `load_CLC()`            | CORINE Land Cover                 |
| `load_OCS()`            | Land cover and land use           |
| `load_SOL()`            | Soil datasets                     |
| `load_RPG_supplement()` | Additional RPG data               |
| `load_OSM()`            | OpenStreetMap data                |
| `load_METEO()`          | Météo-France observations         |
| `load_SENTINEL()`       | Sentinel-1 and Sentinel-2 imagery |

The available products and acquisition parameters depend on the data
provider and its services.

------------------------------------------------------------------------

## Authentication and configuration

Some data providers require authentication credentials.

DATALIFT provides configuration mechanisms to facilitate authentication
through its Shiny interface or directly from R.

### Météo-France

Access to the Météo-France API requires an authentication token encoded
in Base64.

The corresponding environment variable is:

``` r
METEOFRANCE_AUTH_BASE64
```

It can be configured directly in R:

``` r
Sys.setenv(
  METEOFRANCE_AUTH_BASE64 = "your_base64_credentials"
)
```

For persistent configuration, the recommended approach is to store the
credential in the user’s `.Renviron` file:

``` text
METEOFRANCE_AUTH_BASE64=your_base64_credentials
```

DATALIFT also provides an authentication panel in its Shiny application
to configure this variable without manually editing R scripts.

The credential is masked in the interface.

### Copernicus Data Space Ecosystem

Sentinel imagery acquisition uses the Copernicus Data Space Ecosystem
through the openEO API.

The service endpoint is:

``` text
https://openeo.dataspace.copernicus.eu
```

Authentication is handled through the application interface.

Once authenticated, the user can select the available Sentinel products:

- `SENTINEL2_L2A`
- `SENTINEL1_GRD`

The authentication session is required before submitting openEO
processing jobs.

------------------------------------------------------------------------

## Output organization

Downloaded datasets are organized into dedicated subdirectories within
the output directory specified by the user.

A typical structure is:

``` text
OUT/
├── IGN/
│   ├── MNE/
│   ├── LIDAR/
│   ├── UAV/
│   ├── ORTHO/
│   └── PCRS/
├── METEO/
│   ├── stations_daily.gpkg
│   ├── stations_daily.csv
│   └── ...
├── OSM/
│   └── OSM_highway.gpkg
├── RPG/
├── CLC/
├── OCS/
├── SOL/
└── SENTINEL/
    ├── SENTINEL1_GRD/
    └── SENTINEL2_L2A/
```

The actual directory structure depends on the acquisition functions and
products selected.

DATALIFT checks for existing output files to avoid unnecessary
downloads.

------------------------------------------------------------------------

## Requirements

- R (version specified in `DESCRIPTION`).
- Internet access to the corresponding data providers.
- Valid API credentials for restricted services.
- GDAL support for the raster formats used by the acquisition functions.

The package relies primarily on the following R ecosystems:

| Domain                   | Main packages              |
|:-------------------------|:---------------------------|
| Spatial data             | `sf`, `terra`              |
| Geographical services    | `happign`, `osmdata`       |
| Satellite data           | `openeo`                   |
| Data manipulation        | `dplyr`, `readr`, `tibble` |
| Interactive applications | `shiny`, `leaflet`         |
| LiDAR processing         | `lidarHD`                  |

------------------------------------------------------------------------

## License

DATALIFT is distributed under the **GNU General Public License v3.0
(GPL-3)**.

See the `LICENSE` file for details.

------------------------------------------------------------------------

## Citation

If you use DATALIFT in a scientific publication, please cite the
package.

A citation entry can be generated with:

``` r
citation("datalift")
```

------------------------------------------------------------------------

## Development

DATALIFT is developed using the `{golem}` framework for Shiny
applications.

The source code is hosted on INRAE Forge:

<https://forge.inrae.fr/fabrice.vinatier/datalift>

To contribute or work on the development version:

``` r
# Load the package for development
devtools::load_all()

# Update documentation
devtools::document()

# Run tests
devtools::test()

# Check the package
devtools::check()
```

To regenerate the GitHub README after editing `README.Rmd`:

``` r
rmarkdown::render("README.Rmd")
```

------------------------------------------------------------------------

## Package information

**Package:** `{datalift}`

**Version:** 0.1.1

**README generated on:** 2026-11-28

**License:** GPL-3

**Institution:** INRAE – LISAH
