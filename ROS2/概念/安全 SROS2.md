---
type: concept
area: ros2
tags:
  - security
  - sros2
  - dds-security
  - encryption
  - authentication
  - pki
sources:
  - ros2-design-dds-security
  - ros2-design-threat-model
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/DMQRdPfwQohMpDxyDFhca5Nsnyc
---

# 安全 SROS2 (Secure ROS2)

> SROS2 是 ROS2 安全功能的集合，基于 DDS-Security 规范提供身份验证、访问控制和加密能力。

## 背景

- ROS1 优先考虑灵活性而非安全性
- ROS2 基于 DDS，可利用 DDS-Security 规范在保持灵活性的同时增加安全能力
- 安全默认**禁用**，可按需启用

## DDS-Security 概述

DDS-Security 规范定义了五个服务插件接口 (SPI)。ROS2 目前使用其中三个：

| SPI | 功能 | 状态 |
|-----|------|------|
| **Authentication** | 身份验证 | ✓ 使用 |
| **Access Control** | 访问控制 | ✓ 使用 |
| **Cryptographic** | 加密 | ✓ 使用 |
| **Logging** | 审计日志 | ✗ 未要求 |
| **Data Tagging** | 数据标记 | ✗ 未要求 |

### 身份验证 (Authentication)

- 使用内置 "DDS:Auth:PKI-DH" 插件，依赖 PKI
- 每个域参与者需要：
  - 公钥/私钥对
  - x.509 证书（将公钥链接到名称）
  - 证书必须由受信任的证书颁发机构 (CA) 签名
- **核心作用**：提供确认身份，没有它就无法进行进一步执行

### 访问控制 (Access Control)

- 使用内置 "DDS:Access:Permission" 插件，同样基于 PKI
- 每个参与者需要两个文件：
  - **Governance 文件**：签名 XML，定义域如何被保护
  - **Permissions 文件**：签名 XML，包含参与者权限，通过 x.509 证书绑定到参与者身份名称
- 两个文件必须由插件信任的 CA 签名
- 可以：
  - 限制参与者到特定 DDS 域
  - 限制对特定话题的读/写访问

### 加密 (Cryptographic)

- 使用内置 "DDS:Crypto:AES-GCM-GMAC" 插件
- 通过 AES 伽罗瓦计数器模式提供认证加密
- 身份验证和访问控制都依赖它进行签名验证
- 还处理话题加密

## SROS2 CLI 工具

`ros2 security` 工具帮助不熟悉 PKI 和 DDS 权限配置的用户：

| 功能 | 说明 |
|------|------|
| 创建 CA | 生成证书颁发机构 |
| 生成安全文件树 | 创建完整的安全文件目录结构 |
| 创建安全区身份 | 为安全区生成密钥对 |
| 创建 Governance 文件 | 默认加密 DDS 流量 |
| 指定权限 | 使用熟悉的 ROS 术语（自动转换为 DDS 权限） |
| 自动发现权限 | 从运行系统自动发现所需权限 |

## RCL 安全特性

### 安全文件组织

每个域参与者（映射到进程内的上下文）需要安全文件。RCL 支持两种指定方式：

#### 目录树方式

文件位于根 keystore 的 `enclaves` 子文件夹内，按安全区路径组织：

```
keystore/
└── enclaves/
    └── front/
        └── camera/
            ├── identity_ca.cert.pem      # 身份验证信任的 CA 证书
            ├── cert.pem                   # 此安全区的 x.509 证书
            ├── key.pem                    # 私钥
            ├── permissions_ca.cert.pem    # 访问控制信任的 CA 证书
            ├── governance.p7s             # 签名 governance XML
            └── permissions.p7s            # 签名 permissions XML
```

通过 `ROS_SECURITY_KEYSTORE` 环境变量 + `--enclave` 运行时参数配置。

#### 手动覆盖

`ROS_SECURITY_ENCLAVE_OVERRIDE` 环境变量可指定备用安全区路径。

### 执行模式

| 模式 | 说明 | 设置方式 |
|------|------|----------|
| **Permissive** (默认) | 如果找不到安全文件，不启用安全启动 | 默认行为 |
| **Strict** | 如果找不到安全文件，运行失败 | `ROS_SECURITY_STRATEGY="Enforce"` |

### 主开关

- `ROS_SECURITY_ENABLE="true"` 启用 SROS2
- 其他任何值禁用
- 默认关闭

## 威胁模型

架构隐式防御以下威胁：

| 威胁 | 防御机制 |
|------|----------|
| 未授权参与者加入域 | 身份验证 (PKI) |
| 未授权读/写访问话题 | 访问控制 (Permissions) |
| 窃听 DDS 通信 | 话题加密 (AES-GCM) |

> **信任锚**：信任锚定在证书颁发机构，参与者可能不受信任或已受损，需要身份验证和能力限制。

## 与其他概念的关联

- [[DDS 中间件]] - SROS2 基于 DDS-Security 规范
- [[节点]] - 每个节点映射到需要安全文件的域参与者
- [[QoS 服务质量]] - 安全通信可能影响 QoS 配置
- [[参数]] - 安全参数通过环境变量和运行时参数配置

## 参考资源

- [ROS2 Design - DDS-Security Integration](https://design.ros2.org/articles/ros2_dds_security.html)
- [ROS2 Design - Threat Model](https://design.ros2.org/articles/ros2_threat_model.html)
- [ROS2 Design - Access Control Policies](https://design.ros2.org/articles/ros2_access_control_policies.html)
