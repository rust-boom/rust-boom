---
id: "zerolog-migrate"
title: "ZeroLog Migrate"
category: "applications/system"
url: "https://github.com/ZerologCH/zerolog-migrate"
status: "active"
---

# ZeroLog Migrate

![stars](https://img.shields.io/github/stars/ZerologCH/zerolog-migrate?style=flat) ![GitHub](https://img.shields.io/github/license/ZerologCH/zerolog-migrate)

> 基于 Rust 与 WebAssembly 的开源（MIT）VMware ESXi 到 Proxmox VE 迁移工具套件，包含零上传的浏览器离线规划器（RVTools/VMX 解析、N+1 集群放置与波次规划）和无需专有 VDDK 的本地 Rust 迁移执行器（冷迁移、CBT 增量热迁移、SHA-256 校验备份与分阶段回滚）。

| 导航 | 徽章 |
| :-- | :-- |
| [代码仓库](https://github.com/ZerologCH/zerolog-migrate) · [浏览器离线规划器](https://zerolog.ch/migrate/) | ![Website](https://img.shields.io/website?url=https%3A%2F%2Fzerolog.ch%2Fmigrate%2F) |

## 适用场景与特点

- **浏览器离线规划器（WebAssembly）**：在本地 Web Worker 中解析 RVTools XLSX/CSV 与 VMX 文件，进行目标映射、N+1 容量检查与迁移波次规划，不向外部服务器上传清单数据。
- **本地 Rust 执行器与 CLI**：通过 VMware SOAP/`HttpNfcLease` 与 `qemu-img` 执行冷迁移及基于 CBT 的热迁移，不捆绑专有 VDDK，使用 SQLite WAL 日志记录状态并支持分阶段回滚。
- **兼容性边界透明**：已在隔离实验室验证 ESXi 6.7/7.0/8.0 到 Proxmox VE 7.4/8.4/9.3.1（含 3 节点集群 NFS/ZFS/Ceph RBD 与 Windows Server 2022），未实测的组合在兼容性矩阵中明确标为 `unverified`。

## 维护情况与资料核验

- 核验日期：2026-12-09。

已读取当前 README、LICENSE（MIT）与支持矩阵，确认 2026-12-02 存在实质性功能提交且 2026-12-09 持续维护并已发布 `v0.1.0`，标为 active。

- [官方 README](https://github.com/ZerologCH/zerolog-migrate/blob/main/README.md)
- [兼容性支持矩阵](https://github.com/ZerologCH/zerolog-migrate/blob/main/docs/compatibility/SUPPORT-MATRIX.md)
- [功能维护提交（2026-12-02，UTC）](https://github.com/ZerologCH/zerolog-migrate/commit/259bed1b04dd)
- [近期文档提交（2026-12-09，UTC）](https://github.com/ZerologCH/zerolog-migrate/commit/f56f77b)
