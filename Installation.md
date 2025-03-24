# Installation

This page provides detailed instructions for installing and setting up LidarToolkit.

## System Requirements

- **Python**: Version 3.7 or higher
- **Operating System**: 
  - Windows 10/11
  - macOS 10.14+
  - Linux (Ubuntu 18.04+, CentOS 7+)
- **Hardware**:
  - Recommended: 8GB+ RAM for processing moderate-sized point clouds
  - For large datasets (>10 million points): 16GB+ RAM and multi-core CPU

## Dependencies

LidarToolkit relies on the following key libraries:

- **LiDAR Processing**: laspy, pylas
- **Spatial Analysis**: numpy, scipy
- **Visualization**: matplotlib, plotly, Open3D
- **Interactive Interface**: IPython, ipywidgets
- **Geospatial Processing**: rasterio, gdal

## Installation Steps

### 1. Clone the Repository

```bash
git clone https://github.com/erickfaria/LidarToolkit.git
cd LidarToolkit