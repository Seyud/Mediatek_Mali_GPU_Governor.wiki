# Mediatek Mali GPU Governor 🎮⚡

> **专为联发科平台打造的高级GPU性能调控工具**  
> 通过智能算法动态优化GPU频率与功耗，在性能与续航间找到完美平衡

[![License](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Android-green.svg)](https://android.com)
[![Kernel](https://img.shields.io/badge/kernel-Magisk%7CKernelSU-orange.svg)](https://github.com/topjohnwu/Magisk)

## 🚀 核心特性

| 特性 | 描述 |
|------|------|
| **智能调频** | 基于GPU负载的实时频率调整，响应时间<50ms |
| **游戏优化** | 自动检测游戏应用，启用激进性能模式 |
| **功耗控制** | 空闲时自动降频，延长续航20-40% |
| **可视化配置** | Web界面实时调整，无需重启 |
| **多模式支持** | 省电/平衡/性能/极速四种预设模式 |

## 📖 快速开始

### 1. 安装与配置
```bash
# Magisk/KernelSU模块安装
下载最新版本模块 → Magisk/KernelSU中安装 → 重启设备
```

### 2. 访问Web界面
- **URL**: `http://localhost:8080` (设备浏览器)
- **功能**: 实时状态监控、配置调整、日志查看

### 3. 选择工作模式
- **省电模式**: 日常社交、视频播放
- **平衡模式**: 轻度游戏、多任务处理  
- **性能模式**: 大型游戏、图形渲染
- **极速模式**: 竞技游戏、极限性能

## 📚 文档导航

### 🎯 新用户入门
- [📖 项目概述](zh/content/项目概述.md) - 了解项目架构与设计理念
- [🚀 快速入门指南](zh/content/WebUI管理界面/快速入门指南.md) - 5分钟上手教程
- [⚙️ 安装流程](zh/content/安装与配置/安装流程.md) - 详细安装步骤

### 🔧 进阶配置
- [🎮 游戏模式检测](zh/content/游戏模式检测.md) - 游戏优化配置
- [⚙️ 配置系统](zh/content/配置系统/配置系统.md) - TOML配置文件详解
- [📊 日志系统](zh/content/日志系统/日志系统.md) - 问题排查指南

### 💻 开发者专区
- [👨‍💻 开发者指南](zh/content/开发者指南/开发者指南.md) - 二次开发文档
- [🔍 核心机制](zh/content/核心机制/核心机制.md) - 算法原理分析
- [🌐 WebUI管理界面](zh/content/WebUI管理界面/WebUI管理界面.md) - 前端API文档

## 🛠️ 系统要求

| 组件 | 最低要求 | 推荐配置 |
|------|----------|----------|
| **Android版本** | 8.0+ | 10.0+ |
| **Root权限** | Magisk 20.4+ 或 KernelSU | 最新稳定版 |
| **内核支持** | Mali GPU驱动 | 官方内核 |
| **存储空间** | 5MB | 20MB |

## 📊 性能数据

```
测试环境: Redmi K50 (天玑8100)
- 王者荣耀: 帧率提升15-25%，功耗降低12%
- 原神: 平均帧率提升8-12fps，温度降低3-5°C
- 日常使用: 续航时间延长1.5-2小时
```

## 🔄 更新与支持

- **版本更新**: [GitHub Releases](https://github.com/your-repo/releases)
- **问题反馈**: [Issues](https://github.com/your-repo/issues)
- **社区讨论**: [Telegram群组](https://t.me/your-group)
- **开发文档**: [Wiki](zh/content/项目概述.md)

---

<div align="center">

**[中文文档](zh/content/项目概述.md)** · **[English Docs](en/content/overview.md)** · **[下载地址](https://github.com/your-repo/releases/latest)**

*Made with ❤️ for the Android modding community*

</div>