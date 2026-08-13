---
type: concept
area: ros2
tags: [ros2, pcl, pointcloud, pointcloud2, filtering, segmentation, registration]
sources: [ros-perception/pcl_ros, PCL 官方文档, ROS2 Jazzy 官方文档]
created: 2026-07-29
updated: 2026-07-29
---

# 点云处理 (PCL)

## 定义

PCL (Point Cloud Library) 是一个开源的**三维点云处理库**，提供滤波、分割、配准、特征提取等算法。`pcl_ros` 是 PCL 在 ROS2 中的集成包，提供 ROS 消息与 PCL 数据结构的桥接。

> **核心能力**：点云获取 → 滤波去噪 → 下采样 → 分割 → 配准 → 目标识别

## 核心包

| 包名 | 用途 |
|------|------|
| `pcl_ros` | PCL-ROS 桥接（nodelets） |
| `pcl_conversions` | ROS PointCloud2 ↔ PCL 点云转换 |
| `depth_image_proc` | 深度图 → 点云转换 |
| `laser_geometry` | 激光扫描 → 点云转换 |

## PCL 数据结构

| 类型 | 说明 |
|------|------|
| `pcl::PointCloud<pcl::PointXYZ>` | 三维坐标点云 |
| `pcl::PointCloud<pcl::PointXYZRGB>` | 带颜色的点云 |
| `pcl::PointCloud<pcl::PointXYZI>` | 带强度的点云 |
| `pcl::PointCloud<pcl::PointNormal>` | 带法线的点云 |
| `pcl::PointCloud<pcl::PointXYZL>` | 带标签的点云 |

## ROS ↔ PCL 转换

### pcl_conversions 核心函数

```cpp
#include <pcl_conversions/pcl_conversions.h>

// ROS PointCloud2 → PCL 点云
pcl::PointCloud<pcl::PointXYZ>::Ptr cloud(new pcl::PointCloud<pcl::PointXYZ>);
pcl::fromROSMsg(ros_pc2_msg, *cloud);

// PCL 点云 → ROS PointCloud2
sensor_msgs::msg::PointCloud2 ros_msg;
pcl::toROSMsg(*cloud, ros_msg);
```

### 带 ROS 时间戳的转换

```cpp
// 使用 pcl::PCLPointCloud2 中间格式
pcl::PCLPointCloud2 pcl_pc2;
pcl_conversions::toPCL(ros_pc2_msg, pcl_pc2);
pcl::fromPCLPointCloud2(pcl_pc2, *cloud);
```

## 点云滤波

### 1. 体素栅格下采样 (Voxel Grid)

```cpp
#include <pcl/filters/voxel_grid.h>

pcl::VoxelGrid<pcl::PointXYZ> voxel_filter;
voxel_filter.setInputCloud(cloud);
voxel_filter.setLeafSize(0.01f, 0.01f, 0.01f);  // 1cm 体素
voxel_filter.filter(*cloud_filtered);
```

### 2. 统计离群点移除 (Statistical Outlier Removal)

```cpp
#include <pcl/filters/statistical_outlier_removal.h>

pcl::StatisticalOutlierRemoval<pcl::PointXYZ> sor;
sor.setInputCloud(cloud);
sor.setMeanK(50);           // 邻域点数
sor.setStddevMulThresh(1.0); // 标准差倍数
sor.filter(*cloud_filtered);
```

### 3. 半径离群点移除 (Radius Outlier Removal)

```cpp
#include <pcl/filters/radius_outlier_removal.h>

pcl::RadiusOutlierRemoval<pcl::PointXYZ> ror;
ror.setInputCloud(cloud);
ror.setRadiusSearch(0.05);   // 搜索半径 5cm
ror.setMinNeighborsInRadius(10); // 最少邻居数
ror.filter(*cloud_filtered);
```

### 4. 直通滤波 (PassThrough)

```cpp
#include <pcl/filters/passthrough.h>

pcl::PassThrough<pcl::PointXYZ> pass;
pass.setInputCloud(cloud);
pass.setFilterFieldName("z");
pass.setFilterLimits(0.0, 2.0);  // 保留 0-2m 范围
pass.filter(*cloud_filtered);
```

### 5. 平面分割滤波 (Plane Segmentation)

```cpp
#include <pcl/segmentation/sac_segmentation.h>
#include <pcl/filters/extract_indices.h>

pcl::SACSegmentation<pcl::PointXYZ> seg;
pcl::ModelCoefficients::Ptr coefficients(new pcl::ModelCoefficients);
pcl::PointIndices::Ptr inliers(new pcl::PointIndices);

seg.setOptimizeCoefficients(true);
seg.setModelType(pcl::SACMODEL_PLANE);
seg.setMethodType(pcl::SAC_RANSAC);
seg.setDistanceThreshold(0.01);  // 1cm 阈值
seg.setInputCloud(cloud);
seg.segment(*inliers, *coefficients);

// 提取平面内点
pcl::ExtractIndices<pcl::PointXYZ> extract;
extract.setInputCloud(cloud);
extract.setIndices(inliers);
extract.filter(*cloud_plane);

// 提取非平面点（目标物体）
extract.setNegative(true);
extract.filter(*cloud_objects);
```

## 点云分割

### 1. 欧几里得聚类分割

```cpp
#include <pcl/segmentation/extract_clusters.h>
#include <pcl/kdtree/kdtree.h>

pcl::search::KdTree<pcl::PointXYZ>::Ptr tree(new pcl::search::KdTree<pcl::PointXYZ>);
tree->setInputCloud(cloud);

std::vector<pcl::PointIndices> cluster_indices;
pcl::EuclideanClusterExtraction<pcl::PointXYZ> ec;
ec.setClusterTolerance(0.02);   // 2cm 聚类容差
ec.setMinClusterSize(100);
ec.setMaxClusterSize(25000);
ec.setSearchMethod(tree);
ec.setInputCloud(cloud);
ec.extract(cluster_indices);

// 遍历各聚类
for (const auto& indices : cluster_indices) {
    pcl::PointCloud<pcl::PointXYZ>::Ptr cluster(new pcl::PointCloud<pcl::PointXYZ>);
    for (const auto& idx : indices.indices)
        cluster->push_back(cloud->points[idx]);
    // 处理每个聚类...
}
```

### 2. 区域生长分割

```cpp
#include <pcl/segmentation/region_growing.h>

pcl::RegionGrowing<pcl::PointNormal, pcl::Normal> reg;
reg.setMinClusterSize(50);
reg.setMaxClusterSize(1000000);
reg.setSearchMethod(tree);
reg.setNumberOfNeighbours(30);
reg.setInputCloud(cloud);
reg.setInputNormals(normals);
reg.setSmoothnessThreshold(3.0 / 180.0 * M_PI);
reg.setCurvatureThreshold(1.0);

std::vector<pcl::PointIndices> clusters;
reg.extract(clusters);
```

## 点云配准

### 1. ICP (Iterative Closest Point)

```cpp
#include <pcl/registration/icp.h>

pcl::IterativeClosestPoint<pcl::PointXYZ, pcl::PointXYZ> icp;
icp.setInputSource(cloud_source);
icp.setInputTarget(cloud_target);
icp.setMaxCorrespondenceDistance(0.05);
icp.setMaximumIterations(50);
icp.setTransformationEpsilon(1e-8);
icp.setEuclideanFitnessEpsilon(1e-6);

pcl::PointCloud<pcl::PointXYZ> result;
icp.align(result);

if (icp.hasConverged()) {
    Eigen::Matrix4f transform = icp.getFinalTransformation();
}
```

### 2. NDT (Normal Distributions Transform)

```cpp
#include <pcl/registration/ndt.h>

pcl::NormalDistributionsTransform<pcl::PointXYZ, pcl::PointXYZ> ndt;
ndt.setInputSource(cloud_source);
ndt.setInputTarget(cloud_target);
ndt.setResolution(1.0);  // NDT 网格分辨率
ndt.setMaximumIterations(35);
ndt.setTransformationEpsilon(0.01);
ndt.setStepSize(0.1);

pcl::PointCloud<pcl::PointXYZ> result;
ndt.align(result);
```

## 法线估计

```cpp
#include <pcl/features/normal_estimation.h>

pcl::NormalEstimation<pcl::PointXYZ, pcl::Normal> ne;
ne.setInputCloud(cloud);
ne.setSearchMethod(tree);
ne.setRadiusSearch(0.03);  // 3cm 搜索半径

pcl::PointCloud<pcl::Normal>::Ptr normals(new pcl::PointCloud<pcl::Normal>);
ne.compute(*normals);
```

## ROS2 节点示例：点云滤波节点

```cpp
#include <rclcpp/rclcpp.hpp>
#include <sensor_msgs/msg/point_cloud2.hpp>
#include <pcl_conversions/pcl_conversions.h>
#include <pcl/filters/voxel_grid.h>
#include <pcl/filters/passthrough.h>

class PointCloudFilter : public rclcpp::Node {
public:
    PointCloudFilter() : Node("pointcloud_filter") {
        pub_ = this->create_publisher<sensor_msgs::msg::PointCloud2>(
            "/filtered_points", 10);
        sub_ = this->create_subscription<sensor_msgs::msg::PointCloud2>(
            "/camera/depth/color/points", 10,
            [this](const sensor_msgs::msg::PointCloud2::SharedPtr msg) {
                // ROS → PCL
                pcl::PointCloud<pcl::PointXYZRGB>::Ptr cloud(
                    new pcl::PointCloud<pcl::PointXYZRGB>);
                pcl::fromROSMsg(*msg, *cloud);

                // 直通滤波
                pcl::PassThrough<pcl::PointXYZRGB> pass;
                pass.setInputCloud(cloud);
                pass.setFilterFieldName("z");
                pass.setFilterLimits(0.0, 2.0);
                pass.filter(*cloud);

                // 体素下采样
                pcl::VoxelGrid<pcl::PointXYZRGB> voxel;
                voxel.setInputCloud(cloud);
                voxel.setLeafSize(0.01f, 0.01f, 0.01f);
                voxel.filter(*cloud);

                // PCL → ROS
                sensor_msgs::msg::PointCloud2 output;
                pcl::toROSMsg(*cloud, output);
                output.header = msg->header;
                pub_->publish(output);
            });
    }

private:
    rclcpp::Publisher<sensor_msgs::msg::PointCloud2>::SharedPtr pub_;
    rclcpp::Subscription<sensor_msgs::msg::PointCloud2>::SharedPtr sub_;
};
```

## CMakeLists.txt 配置

```cmake
find_package(rclcpp REQUIRED)
find_package(sensor_msgs REQUIRED)
find_package(pcl_conversions REQUIRED)
find_package(PCL REQUIRED COMPONENTS common filters segmentation)

add_executable(pointcloud_filter src/pointcloud_filter.cpp)
ament_target_dependencies(pointcloud_filter rclcpp sensor_msgs pcl_conversions)
target_include_directories(pointcloud_filter PUBLIC ${PCL_INCLUDE_DIRS})
target_link_libraries(pointcloud_filter ${PCL_LIBRARIES})
```

## pcl_ros Nodelets

`pcl_ros` 提供以下 nodelet 节点：

| Nodelet | 功能 |
|---------|------|
| `pcl_ros::Filter` | 通用滤波（PassThrough, VoxelGrid） |
| `pcl_ros::Feature` | 特征估计（法线、FPFH） |
| `pcl_ros::Segmentation` | 分割（平面、聚类） |
| `pcl_ros::IO` | 点云读写（PCD 文件） |

## 相关概念

- [[传感器消息类型]] — PointCloud2 消息定义
- [[相机标定与图像处理]] — 深度图到点云转换
- [[激光雷达处理]] — 激光扫描到点云
- [[cv_bridge OpenCV 集成]] — 视觉与点云融合
