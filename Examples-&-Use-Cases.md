# Examples & Use Cases

This page demonstrates real-world applications of LidarToolkit through practical examples and use cases. Each example includes sample code and visualizations to help you understand how to apply the toolkit to your specific needs.

## Topographic Mapping

LidarToolkit enables the creation of detailed topographic maps from LiDAR data. Through DTM generation and contour lines, it's possible to obtain precise terrain representations.

### Sample Code: Creating a Contour Map

```python
from lidar import lidarReadAndViewer as lrv
from lidar import lidarDTM as ldtm

# Load LiDAR data
point_cloud = lrv.read_lidar("data/terrain_sample.las")

# Filter to keep only ground points
ground_points = lrv.filter_by_classification(point_cloud, classification=2)

# Generate DTM
dtm = ldtm.create_dtm(ground_points, resolution=1.0, method="tin")

# Create contour map
contours = ldtm.generate_contours(dtm, interval=5.0, base_contour=0)

# Visualize contours with elevation labels
fig = ldtm.plot_contours(contours, dtm, show_elevation=True, 
                         background="hillshade", figsize=(12, 10))

# Save the contour map
fig.savefig("processed_data/contour_map.png", dpi=300)