<div align="center">

<img src="macos/Runner/Assets.xcassets/AppIcon.appiconset/app_icon_256.png" width="96" height="96" alt="flutter-rust-disk-manager Logo" />

# Disk Manager

**Flutter フロントエンドと Rust (Axum) バックエンドで構築されたクロスプラットフォーム・ディスクファイルマネージャー。画像・動画・テキストのプレビューに対応。**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/flutter-rust-disk-manager?color=007aff&label=Release)](https://github.com/wangchaozhi/flutter-rust-disk-manager/releases)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/flutter-rust-disk-manager?style=flat&color=f59e0b)](https://github.com/wangchaozhi/flutter-rust-disk-manager/stargazers)

[English](README.md) | [简体中文](README.zh-CN.md) | **日本語**

[最新版をダウンロード](https://github.com/wangchaozhi/flutter-rust-disk-manager/releases/latest)

</div>

---

Flutter フロントエンドと Rust（`axum` + `tokio`）バックエンドを組み合わせたディスク・ファイル管理アプリケーションです。

## 主な機能

- **ファイル・フォルダー管理**: ディレクトリ閲覧、フォルダー作成、ファイルアップロード（1 リクエスト最大 1 GB）、ダウンロード、削除。
- **メディアプレビュー**: 画像・動画・テキストファイルのプレビューに対応。
- **クロスプラットフォーム**: Windows および Flutter がサポートするその他のプラットフォームに対応。

## プロジェクト構成

- `lib/`: Flutter フロントエンドのソースコード（`main.dart`、`video_preview.dart`）。
- `backed/`: Rust バックエンドのソースコード（`axum`、`tokio`、`tower-http`、`zip`、`walkdir`）。

## バックエンド API

Rust バックエンドはデフォルトで `http://0.0.0.0:3000` で待ち受け、ファイルは `backed/storage/` 配下に保存されます：

| メソッド | エンドポイント | 説明 |
| --- | --- | --- |
| `GET` | `/` | ヘルスチェック |
| `GET` | `/list` | ファイル・フォルダー一覧を取得 |
| `POST` | `/create_folder` | 新規フォルダーを作成 |
| `POST` | `/upload` | Multipart 形式でファイルをアップロード |
| `GET` | `/download` | ファイルまたはディレクトリをダウンロード |
| `DELETE` | `/delete` | ファイルまたはフォルダーを削除 |

## クイックスタート

### 必要環境

- Flutter SDK
- Rust (Cargo)

### 起動手順

1. **バックエンドを起動**
   ```bash
   cd backed
   cargo run
   ```

2. **フロントエンドを起動**
   ```bash
   # 別のターミナルを開いて実行
   flutter pub get
   flutter run -d windows
   ```
