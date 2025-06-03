# COSMOS-Web Brightest Group Galaxy (BGG) Catalog

This repository contains the Brightest Group Galaxy (BGG) catalog derived from the COSMOS-Web galaxy group detections (See Gozaliasl et al. 2025, Toni, Gozaliasl et al. 2025). The BGGs are identified as the most massive galaxies within galaxy groups using physical parameters from the COSMOS2025 catalog (Shuntov et al. 2025).

## 📁 Contents

- `COSMOS_WEB_BGGs_catalog.csv`: The main catalog file listing the properties of identified BGGs.
- `scripts/`: Scripts for generating the catalog, performing crossmatching, and analysis.
- `notebooks/`: Jupyter notebooks for visualization and scientific analysis of BGG properties.
- `README.md`: Project documentation (you are here).
- `LICENSE`: License file (default: MIT).

## 📊 Catalog Description

The BGG catalog includes the following columns:

| Column Name              | Description                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| `Group_ID`               | Unique identifier for each galaxy group                                     |
| `RA_GR`                  | Right Ascension of the group center (degrees)                               |
| `DEC_GR`                 | Declination of the group center (degrees)                                   |
| `Z_GR`                   | Group redshift                                                              |
| `Hybrid_radius`          | Estimated radius of the group (arcminutes)                                  |
| `ID_COSMOS2025_SE++`     | SE++ catalog source ID for the BGG                                          |
| `RA_DETEC`               | Right Ascension of the detected BGG (degrees)                               |
| `DEC_DETEC`              | Declination of the detected BGG (degrees)                                   |
| `logM`                   | Stellar mass of the BGG in $\log_{10}(M_\odot)$ units                        |
| `MR`                     | Rest-frame absolute R-band magnitude                                        |
| `flag_type`              | Classification flag or selection confidence indicator                      |

## 🔄 Data Sources

- **COSMOS-Web**: Deep JWST imaging survey used to detect galaxy groups.
- **COSMOS2025**: Multiwavelength photometric catalog providing stellar masses and rest-frame magnitudes.
- **AMICO**: Probabilistic algorithm for galaxy group detection and hybrid radius definition.

## 🛠️ How to Use

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/COSMOS-Web-BGG-Catalog.git
   cd COSMOS-Web-BGG-Catalog
