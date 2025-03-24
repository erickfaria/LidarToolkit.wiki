# Features

LidarToolkit provides a comprehensive set of features for working with LiDAR data. This page details the main capabilities of the toolkit.

## Data Loading and Exploration

### File Formats
- **Supported formats**: LAS (1.0-1.4), LAZ (compressed LAS)
- **Batch processing**: Load and process multiple files
- **Subsetting**: Extract regions of interest by bounds or polygon

### Data Inspection
- **Point attributes**: Access and analyze standard LAS attributes (coordinates, intensity, classification, etc.)
- **Metadata**: Extract and display file metadata and header information
- **Statistics**: Calculate basic statistics for point attributes
- **Point density**: Analyze and visualize point density variations

![Point Density Visualization](https://github.com/erickfaria/LidarToolkit/raw/main/images/hexbinviewLidar.png)

## Advanced Visualization

### 2D Visualization
- **Top-view density maps**: Heat maps of point distribution
- **Attribute mapping**: Color-coded visualization of point attributes
- **Classification views**: Visual separation of ground, vegetation, buildings, etc.
- **Cross-sections**: Generate and visualize vertical profiles

### 3D Visualization
- **Interactive point cloud viewer**: Full 3D navigation with Open3D
- **Color coding by attribute**: Visualize elevation, intensity, classification, etc.
- **Custom color maps**: Apply specialized color maps for different analyses
- **Point size control**: Adjust point rendering for optimal visualization
- **Screenshots**: Save high-quality images of visualizations

![3D Visualization](https://github.com/erickfaria/LidarToolkit/raw/main/images/3DVisualization.png)

## Point Cloud Processing

### Filtering
- **Statistical outlier removal**: Clean noise and isolated points
- **Classification filtering**: Select points by classification (ground, vegetation, etc.)
- **Intensity filtering**: Filter based on return intensity
- **Spatial filtering**: Extract points within ROIs (bounding box, polygon)
- **Progressive densification**: Reduce point density while preserving features

### Transformation
- **Coordinate system conversion**: Transform between coordinate reference systems
- **Normalization**: Normalize point heights relative to ground
- **Subsampling**: Reduce point density with various methods (voxel grid, random, etc.)

## DTM (Digital Terrain Model) Generation

### Ground Extraction
- **Automatic ground point extraction**: Identify ground points in unclassified data
- **Classification refinement**: Improve existing ground classification

### Interpolation Methods
- **Inverse Distance Weighting (IDW)**: Fast distance-weighted interpolation
- **Triangulated Irregular Network (TIN)**: Accurate terrain representation
- **Kriging**: Geostatistical interpolation for optimal prediction
- **Natural Neighbor**: Smooth interpolation preserving local features
- **Resolution control**: Customize DTM output resolution

![DTM Example](https://github.com/erickfaria/LidarToolkit/raw/main/images/mdtInetrpolation.png)

### Post-processing
- **Void filling**: Fill data gaps with intelligent interpolation
- **Smoothing**: Remove noise while preserving terrain features
- **Hydrological conditioning**: Ensure proper drainage patterns

## Terrain Analysis

### Surface Metrics
- **Slope**: Calculate terrain steepness in degrees or percentage
- **Aspect**: Determine slope direction/orientation
- **Hillshade**: Create shaded relief representations with customizable lighting
- **Curvature**: Analyze profile and planform curvature
- **Roughness**: Quantify terrain irregularity at different scales

![Terrain Analysis](https://github.com/erickfaria/LidarToolkit/raw/main/images/terrain_analysis.png)

### Feature Extraction
- **Contour generation**: Create elevation contours with customizable intervals
- **Watershed delineation**: Identify drainage basins and flow networks
- **Ridge and valley detection**: Extract significant terrain features
- **Change detection**: Compare multiple DTMs to identify changes over time

## Data Export

### Raster Formats
- **GeoTIFF**: Industry-standard georeferenced raster format
- **ASCII Grid**: Simple text-based raster format
- **PNG/JPEG**: Image export with optional world files

### Vector Export
- **Contour shapefile**: Export contours as vector features
- **XYZ point cloud**: Simplified point data export
- **GeoJSON**: Web-friendly vector format

### Visualization Export
- **Static maps**: High-resolution map composition
- **3D models**: Export for use in external 3D software
- **Interactive web visualizations**: HTML-based visualization for sharing

## Batch Processing

- **Processing automation**: Script for repetitive tasks
- **Parallel processing**: Utilize multiple cores for faster processing
- **Logging and reporting**: Track processing steps and results

## Integration

- **QGIS integration**: Tools compatible with QGIS processing framework
- **Python ecosystem**: Seamless integration with numpy, pandas, and other Python scientific libraries
- **API access**: Programmatically access all toolkit functions