# WF_SG：基于 Fabric 与 WireGuard 的去中心化智能电网系统

[English (primary)](README.md) | **简体中文**

## 概述

本项目结合 Hyperledger Fabric 的区块链共识和 WireGuard 的端到端加密通信，研究智能电网中的数据安全、用户隐私与可信点对点传输。仓库包含用于模拟、可视化和实验的 Web 应用。

## 研究摘要

智能电网支持传统电力生产与分配，也拓展了可再生能源的应用。其挑战包括数据安全、用户隐私，以及节点间可信通信。该研究将 WireGuard 与 Hyperledger Fabric 集成到智能电网 Web 应用中，并展示智能设备模拟、数据可视化、交易实验和 WireGuard 通信实验。

原文报告认为，Fabric 对交易一致性与可追溯性具有实际价值；WireGuard 在提供一定通信安全性的同时，没有造成过多带宽和延迟损失。

## 主要功能

- 基于 WireGuard 的端到端加密通信。
- 基于 Hyperledger Fabric 的区块链交易一致性。
- 智能设备模拟器。
- 数据可视化。
- 交易和通信性能实验。

## 安装

1. 克隆仓库：`git clone https://github.com/XingjianTian/HL-Fabric-and-WireGuard-Based-SG-System.git`
2. 安装后端所需的 Go，以及 Web 部分需要的 Node.js 依赖。
3. 按 Hyperledger Fabric 官方文档配置区块链网络。
4. 生成 WireGuard 密钥并更新 `conf.yaml`。

## 使用

- 运行 `main.go` 启动后端服务。
- 使用 Web 应用查看可视化和模拟。
- 按论文实验流程测试交易与 WireGuard 通信。

## 许可

仓库根目录没有项目级 LICENSE 文件。旧 README 中假定为 MIT 的说法尚未确认。

## 联系

如有问题，请通过 GitHub issues 联系作者。
