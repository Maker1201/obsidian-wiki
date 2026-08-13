---
type: concept
area: ros2
tags:
  - ros2
  - cv-bridge
  - opencv
  - image-conversion
  - sensor-msgs
sources:
  - ros-perception/vision_opencv
  - ROS2 Jazzy 官方文档
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/RUx5d8VtRoc4xlxjkawcirbSngh
---

# cv_bridge — OpenCV 集成

## 定义

`cv_bridge` 是 ROS2 中用于**ROS 图像消息与 OpenCV 图像表示之间转换**的桥接库，是视觉感知栈的核心组件。

> **核心功能**：`sensor_msgs/Image` ↔ `cv::Mat` 双向转换，支持多种像素编码格式。

## 核心包

| 包名 | 用途 |
|------|------|
| `cv_bridge` | ROS 图像 ↔ OpenCV 图像转换 |
| `image_geometry` | 针孔相机模型与投影计算 |
| `opencv_tests` | OpenCV 集成测试 |
| `vision_opencv` | 元包（安装 cv_bridge + image_geometry） |

## CvBridge 类

### 核心数据结构

```cpp
namespace cv_bridge {

// 与 sensor_msgs/Image 互操作的图像类
struct CvImage {
    std_msgs::msg::Header header;
    std::string encoding;
    cv::Mat image;

    // 转换为 ROS 图像消息
    sensor_msgs::msg::Image::SharedPtr toImageMsg() const;
    sensor_msgs::msg::CompressedImage::SharedPtr toCompressedImageMsg(
        Format dst_format = JPG) const;
};

// 类型别名
typedef std::shared_ptr<CvImage> CvImagePtr;
typedef std::shared_ptr<const CvImage> CvImageConstPtr;

}  // namespace cv_bridge
```

### 核心转换函数

#### toCvCopy — 复制转换

```cpp
// 从 ROS 图像消息创建 CvImage 副本
// 参数：源消息，可选目标编码（空字符串保留源编码）
cv_bridge::CvImageConstPtr cv_bridge::toCvCopy(
    const sensor_msgs::msg::Image& source,
    const std::string& encoding = std::string());

// 支持 CompressedImage
cv_bridge::CvImageConstPtr cv_bridge::toCvCopy(
    const sensor_msgs::msg::CompressedImage& source,
    const std::string& encoding = std::string());
```

#### toCvShare — 共享数据（零拷贝）

```cpp
// 共享源消息数据（不复制），返回 const 指针
// 要求源编码与目标编码一致
cv_bridge::CvImageConstPtr cv_bridge::toCvShare(
    const sensor_msgs::msg::Image::ConstSharedPtr& source,
    const std::string& encoding = std::string());

// 带 tracked_object 的重载（共享所有权）
cv_bridge::CvImageConstPtr cv_bridge::toCvShare(
    const sensor_msgs::msg::Image& source,
    const std::shared_ptr<void const>& tracked_object,
    const std::string& encoding = std::string());
```

#### cvToImgMsg — OpenCV → ROS

```cpp
// 从 CvImage 创建 ROS 图像消息
sensor_msgs::msg::Image::SharedPtr cvToImgMsg(
    const CvImage& source,
    const std::string& encoding = std::string());
```

### 转换规则

| 场景 | 行为 |
|------|------|
| 编码相同 | `toCvShare` 零拷贝；`toCvCopy` 复制 |
| 编码不同 | 自动转换（8位↔16位有缩放） |
| 不支持的编码 | 抛出 `cv_bridge::Exception` |

### 8位 ↔ 16位转换规则

- 8位 → 16位：`value_16 = value_8 * (65535 / 255)`
- 16位 → 8位：`value_8 = value_16 * (255 / 65535)`

## 支持的编码格式

### 标准编码

| 编码 | 通道 | 位深度 | OpenCV 类型 |
|------|------|--------|-------------|
| `mono8` | 1 | 8 | `CV_8UC1` |
| `mono16` | 1 | 16 | `CV_16UC1` |
| `bgr8` | 3 | 8 | `CV_8UC3` |
| `rgb8` | 3 | 8 | `CV_8UC3` |
| `bgra8` | 4 | 8 | `CV_8UC4` |
| `rgba8` | 4 | 8 | `CV_8UC4` |
| `16UC1` | 1 | 16 | `CV_16UC1` |
| `32FC1` | 1 | 32f | `CV_32FC1` |

### Bayer 原始格式

| 编码 | 说明 |
|------|------|
| `BAYER_RGGB8` | RGGB Bayer 模式 |
| `BAYER_BGGR8` | BGGR Bayer 模式 |
| `BAYER_GBRG8` | GBRG Bayer 模式 |
| `BAYER_GRBG8` | GRBG Bayer 模式 |

## C++ 使用示例

### 订阅图像并处理

```cpp
#include <rclcpp/rclcpp.hpp>
#include <sensor_msgs/msg/image.hpp>
#include <cv_bridge/cv_bridge.hpp>
#include <opencv2/imgproc.hpp>
#include <opencv2/highgui.hpp>

class ImageProcessor : public rclcpp::Node {
public:
    ImageProcessor() : Node("image_processor") {
        subscription_ = this->create_subscription<sensor_msgs::msg::Image>(
            "/camera/image_raw", 10,
            [this](const sensor_msgs::msg::Image::ConstSharedPtr msg) {
                try {
                    // ROS Image → cv::Mat（共享数据，零拷贝）
                    cv_bridge::CvImageConstPtr cv_ptr =
                        cv_bridge::toCvShare(msg, "bgr8");

                    // OpenCV 处理
                    cv::Mat gray, edges;
                    cv::cvtColor(cv_ptr->image, gray, cv::COLOR_BGR2GRAY);
                    cv::Canny(gray, edges, 50, 150);

                    // 显示结果
                    cv::imshow("Edges", edges);
                    cv::waitKey(1);

                } catch (const cv_bridge::Exception& e) {
                    RCLCPP_ERROR(this->get_logger(), "cv_bridge: %s", e.what());
                }
            });
    }

private:
    rclcpp::Subscription<sensor_msgs::msg::Image>::SharedPtr subscription_;
};
```

### 发布处理后的图像

```cpp
#include <rclcpp/rclcpp.hpp>
#include <sensor_msgs/msg/image.hpp>
#include <cv_bridge/cv_bridge.hpp>

class ImagePublisher : public rclcpp::Node {
public:
    ImagePublisher() : Node("image_publisher") {
        pub_ = this->create_publisher<sensor_msgs::msg::Image>(
            "/processed_image", 10);
        timer_ = this->create_wall_timer(
            std::chrono::milliseconds(33), [this]() {
                // 创建 OpenCV 图像
                cv::Mat image = cv::Mat::zeros(480, 640, CV_8UC3);
                cv::circle(image, cv::Point(320, 240), 50,
                          cv::Scalar(0, 255, 0), 2);

                // cv::Mat → ROS Image
                cv_bridge::CvImage cv_image;
                cv_image.header.stamp = this->now();
                cv_image.header.frame_id = "camera_frame";
                cv_image.encoding = "bgr8";
                cv_image.image = image;

                pub_->publish(*cv_image.toImageMsg());
            });
    }

private:
    rclcpp::Publisher<sensor_msgs::msg::Image>::SharedPtr pub_;
    rclcpp::TimerBase::SharedPtr timer_;
};
```

## Python 使用示例

### 订阅图像并处理

```python
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import Image
from cv_bridge import CvBridge
import cv2

class ImageProcessor(Node):
    def __init__(self):
        super().__init__('image_processor')
        self.bridge = CvBridge()
        self.subscription = self.create_subscription(
            Image, '/camera/image_raw', self.callback, 10)

    def callback(self, msg):
        try:
            # ROS Image → cv::Mat
            cv_image = self.bridge.imgmsg_to_cv2(msg, desired_encoding='bgr8')

            # OpenCV 处理
            gray = cv2.cvtColor(cv_image, cv2.COLOR_BGR2GRAY)
            edges = cv2.Canny(gray, 50, 150)

            cv2.imshow("Edges", edges)
            cv2.waitKey(1)

        except Exception as e:
            self.get_logger().error(f'cv_bridge error: {e}')
```

### 发布图像

```python
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import Image
from cv_bridge import CvBridge
import numpy as np

class ImagePublisher(Node):
    def __init__(self):
        super().__init__('image_publisher')
        self.bridge = CvBridge()
        self.publisher = self.create_publisher(Image, '/processed_image', 10)
        self.timer = self.create_timer(0.033, self.timer_callback)

    def timer_callback(self):
        # 创建 OpenCV 图像
        image = np.zeros((480, 640, 3), dtype=np.uint8)
        cv2.circle(image, (320, 240), 50, (0, 255, 0), 2)

        # cv::Mat → ROS Image
        msg = self.bridge.cv2_to_imgmsg(image, encoding='bgr8')
        msg.header.stamp = self.get_clock().now().to_msg()
        msg.header.frame_id = 'camera_frame'
        self.publisher.publish(msg)
```

## Python CvBridge API

| 方法 | 说明 |
|------|------|
| `imgmsg_to_cv2(msg, encoding)` | ROS Image → numpy array |
| `cv2_to_imgmsg(array, encoding)` | numpy array → ROS Image |
| `compressed_imgmsg_to_cv2(msg, encoding)` | 压缩图像 → numpy array |
| `cv2_to_compressed_imgmsg(array, format)` | numpy array → 压缩图像 |
| `dtype_with_channels_to_cv2_type(dtype, n_channels)` | 数据类型转换 |
| `cv2_type_to_dtype_with_channels(cv2_type)` | OpenCV 类型 → numpy 类型 |

## 压缩图像格式

```cpp
namespace cv_bridge {
    enum Format {
        BMP, DIB, JPG, JPEG, JPE, JP2, PNG,
        PBM, PGM, PPM, SR, RAS, TIFF, TIF
    };
}
```

## 显示增强 (cvtColorForDisplay)

```cpp
// 自动调整图像用于显示
cv_bridge::CvtColorForDisplayOptions options;
options.do_dynamic_scaling = true;   // 自动缩放
options.min_image_value = 0.0;       // 最小值
options.max_image_value = 10000.0;   // 最大值
options.colormap = -1;               // 色彩映射

cv_bridge::CvImageConstPtr display_ptr =
    cv_bridge::cvtColorForDisplay(
        source_image, "", options);
```

## CMakeLists.txt 配置

```cmake
find_package(rclcpp REQUIRED)
find_package(sensor_msgs REQUIRED)
find_package(cv_bridge REQUIRED)
find_package(OpenCV REQUIRED)

add_executable(image_processor src/image_processor.cpp)
ament_target_dependencies(image_processor rclcpp sensor_msgs cv_bridge)
target_include_directories(image_processor PUBLIC ${OpenCV_INCLUDE_DIRS})
target_link_libraries(image_processor ${OpenCV_LIBRARIES})
```

## package.xml 依赖

```xml
<depend>rclcpp</depend>
<depend>sensor_msgs</depend>
<depend>cv_bridge</depend>
<depend>libopencv-dev</depend>
```

## 常见错误与解决

| 错误 | 原因 | 解决 |
|------|------|------|
| `Encoding mismatch` | 源编码与目标编码不兼容 | 检查 encoding 参数 |
| `Empty image` | 消息 data 为空 | 检查图像 topic 是否正常发布 |
| `Unsupported encoding` | 使用了不支持的编码格式 | 使用标准编码（bgr8, mono8 等） |
| `Image step mismatch` | step 与 width×channels 不匹配 | 检查图像消息的 step 字段 |

## 相关概念

- [[传感器消息类型]] — Image 消息定义
- [[相机标定与图像处理]] — 图像校正与处理
- [[点云处理 PCL]] — 点云与图像融合
- [[话题]] — 图像消息通信
