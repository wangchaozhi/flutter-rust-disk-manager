<div align="center">

<img src="macos/Runner/Assets.xcassets/AppIcon.appiconset/app_icon_256.png" width="96" height="96" alt="flutter-rust-disk-manager Logo" />

# Disk Manager

**基于 Flutter 前端与 Rust (Axum) 后端的跨平台磁盘文件管理器，内置图片、视频与文本预览。**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/flutter-rust-disk-manager?color=007aff&label=Release)](https://github.com/wangchaozhi/flutter-rust-disk-manager/releases)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/flutter-rust-disk-manager?style=flat&color=f59e0b)](https://github.com/wangchaozhi/flutter-rust-disk-manager/stargazers)

**简体中文** | [English](README.en.md) | [日本語](README.ja.md)

[下载最新版](https://github.com/wangchaozhi/flutter-rust-disk-manager/releases/latest)

</div>

---

一个采用 Flutter 前端与 Rust（`axum` + `tokio`）后端构建的磁盘文件管理应用。

## 功能特性

- **文件与文件夹管理**：浏览目录、新建文件夹、上传文件（单次请求上限 1 GB）、下载及删除文件或目录。
- **媒体预览**：支持图片、视频和文本文件预览。
- **跨平台**：支持 Windows 及 Flutter 支持的其他平台。

## 项目结构

- `lib/`：Flutter 前端源码（`main.dart`、`video_preview.dart`）。
- `backed/`：Rust 后端源码（`axum`、`tokio`、`tower-http`、`zip`、`walkdir`）。

## 后端接口

Rust 后端默认监听 `http://0.0.0.0:3000`，文件存储在 `backed/storage/` 目录下：

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| `GET` | `/` | 服务状态检查 |
| `GET` | `/list` | 列出文件与文件夹 |
| `POST` | `/create_folder` | 创建新文件夹 |
| `POST` | `/upload` | Multipart 文件上传 |
| `GET` | `/download` | 下载文件或目录 |
| `DELETE` | `/delete` | 删除文件或文件夹 |

## 快速开始

### 环境要求

- Flutter SDK
- Rust (Cargo)

### 运行步骤

1. **启动后端**
   ```bash
   cd backed
   cargo run
   ```

2. **启动前端**
   ```bash
   # 新开一个终端
   flutter pub get
   flutter run -d windows
   ```
