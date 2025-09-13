# GPU Governor Core Wiki

欢迎来到 **GPU Governor Core** 项目wiki！这是一个专为Android设备设计的高性能GPU调速器，通过智能算法动态调整GPU频率，优化性能和功耗平衡。

## 🚀 项目简介

GPU Governor Core是一个基于Rust开发的Android GPU调速器，具备以下核心特性：

- **智能调速**：根据GPU负载实时调整频率，平衡性能与功耗
- **游戏模式**：自动识别游戏应用，应用专门的优化策略
- **WebUI管理**：提供现代化的Web界面，支持可视化配置管理
- **多模式支持**：内置performance、battery、balance等多种预设模式
- **实时监控**：实时GPU负载监控和频率调整日志

## 📁 文档导航

### 中文文档
- [📋 项目概述](zh/content/项目概述.md) - 详细了解项目架构和核心组件
- [🔧 安装与配置](zh/content/安装与配置/) - 快速开始安装和配置指南
- [🎮 游戏模式检测](zh/content/游戏模式检测.md) - 游戏模式工作原理和配置
- [⚙️ 配置系统](zh/content/配置系统/) - 配置文件详解和自定义设置
- [🔍 日志系统](zh/content/日志系统/) - 日志查看和问题排查
- [🏗️ 核心机制](zh/content/核心机制/) - 调速算法和系统架构
- [🖥️ WebUI管理界面](zh/content/WebUI管理界面/) - Web界面使用指南
- [👨‍💻 开发者指南](zh/content/开发者指南/) - 二次开发和贡献指南

## 🛠️ 快速开始

### 1. 安装部署
```bash
# 克隆项目
git clone https://github.com/your-repo/GPU-Governor-Core.git
cd GPU-Governor-Core

# 安装依赖
./install.sh

# 启动服务
./start.sh
```

### 2. 配置调速器
1. 访问WebUI界面（默认 http://localhost:8080）
2. 选择适合的预设模式（performance/battery/balance）
3. 或自定义频率表和调速策略
4. 保存配置并应用到系统

### 3. 游戏优化
- 系统自动检测游戏应用并切换到游戏模式
- 可在游戏列表中添加自定义游戏
- 为每个游戏配置专门的优化策略

## 📊 系统架构

```mermaid
graph TB
    User[用户] --> WebUI[WebUI界面]
    User --> Shell[Shell脚本]
    
    WebUI --> API[HTTP API]
    Shell --> Engine[Rust核心引擎]
    API --> Engine
    
    Engine --> Monitor[负载监控]
    Engine --> Detector[游戏检测]
    Engine --> Adjuster[频率调整]
    
    Monitor --> GPU[GPU设备]
    Detector --> Apps[应用信息]
    Adjuster --> SysFS[/sys/class/kgsl]
```

## 🔗 相关链接

- **GitHub仓库**: [GPU-Governor-Core](https://github.com/your-repo/GPU-Governor-Core)
- **问题反馈**: [Issues](https://github.com/your-repo/GPU-Governor-Core/issues)
- **版本发布**: [Releases](https://github.com/your-repo/GPU-Governor-Core/releases)

## 💡 技术支持

如遇到问题或需要帮助：

1. 查看[日志系统](zh/content/日志系统/)文档进行问题排查
2. 在GitHub Issues中提交问题报告
3. 参考[开发者指南](zh/content/开发者指南/)进行二次开发

---

**最后更新**: 2024年12月
**文档版本**: v1.0.0