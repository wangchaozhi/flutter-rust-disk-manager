<div align="center">

<img src="macos/Runner/Assets.xcassets/AppIcon.appiconset/app_icon_256.png" width="96" height="96" alt="flutter-rust-disk-manager Logo" />

# Disk Manager

**A cross-platform disk & file manager powered by Flutter and a Rust (Axum) backend, with built-in image, video, and text preview.**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/flutter-rust-disk-manager?color=007aff&label=Release)](https://github.com/wangchaozhi/flutter-rust-disk-manager/releases)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/flutter-rust-disk-manager?style=flat&color=f59e0b)](https://github.com/wangchaozhi/flutter-rust-disk-manager/stargazers)

**English** | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

[Download Latest](https://github.com/wangchaozhi/flutter-rust-disk-manager/releases/latest)

</div>

---

A disk and file management application featuring a Flutter frontend and a Rust (`axum` + `tokio`) backend.

## Features

- **File & Folder Management**: Browse directories, create folders, upload (up to 1 GB per request), download, and delete files or directories.
- **Media Preview**: Built-in preview for images, videos, and text files.
- **Cross-Platform**: Designed for Windows and other platforms supported by Flutter.

## Project Structure

- `lib/`: Flutter frontend source code (`main.dart`, `video_preview.dart`).
- `backed/`: Rust backend source code (`axum`, `tokio`, `tower-http`, `zip`, `walkdir`).

## Backend API

The Rust backend listens on `http://0.0.0.0:3000` by default and stores files under `backed/storage/`:

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | Health check |
| `GET` | `/list` | List files and folders |
| `POST` | `/create_folder` | Create a new folder |
| `POST` | `/upload` | Upload files via multipart form |
| `GET` | `/download` | Download a file or directory |
| `DELETE` | `/delete` | Delete a file or folder |

## Getting Started

### Prerequisites

- Flutter SDK
- Rust (Cargo)

### Running

1. **Start the Backend**
   ```bash
   cd backed
   cargo run
   ```

2. **Start the Frontend**
   ```bash
   # Open a new terminal
   flutter pub get
   flutter run -d windows
   ```
