# Civitai 高级同步工具

一款基于 **PyQt5** 的桌面 GUI 工具，用于批量同步和下载 [Civitai](https://civitai.com) 用户发布的图片与视频资源。支持关注列表管理、增量同步、断点续传和多线程下载。

---

## 功能特性

- **关注列表同步** — 通过 Civitai tRPC API 一键拉取当前账户的全部关注用户
- **JSON 元数据同步** — 分页抓取指定用户的全量图片元数据并本地缓存
- **断点续传** — 基于游标（cursor）机制，中断后可从上次位置继续同步
- **增量下载** — 自动对比本地文件，仅下载缺失的资源，跳过已存在文件
- **多线程下载** — 使用 `ThreadPoolExecutor` 并发下载，可配置线程数（默认 8）
- **NSFW 分级存储** — 按图片的 `nsfwLevel` 字段自动分子目录保存
- **批量操作** — 一键同步所有用户 JSON / 一键下载所有缺失 / 一键全流程同步
- **实时进度反馈** — 每张卡片显示进度条、状态文字及当前游标 URL
- **自动重试** — 网络波动时自动重试（最多 3 次），递增等待时间

---

## 目录结构

```
CivitaiPython/
├── main.py                  # 程序入口，启动 PyQt5 主窗口
├── config.py                # 配置加载模块（读写 config.ini）
├── config.ini               # 运行时配置文件（首次运行自动生成）
├── requirements.txt          # Python 依赖列表
├── main.spec                # PyInstaller 打包配置文件
├── core/
│   ├── api.py               # Civitai 图片列表 API 封装（已弃用，逻辑迁至 sync.py）
│   ├── sync.py              # 核心同步管理器 CivitaiSyncManager
│   ├── downloader.py        # 多线程下载器
│   ├── diff.py              # 本地文件与远程数据对比，生成待下载列表
│   ├── storage.py           # 本地 JSON / 游标 读写及统计
│   ├── following.py         # Civitai 关注列表 API（tRPC 协议）
│   └── testFollowing.py     # following 模块测试脚本
├── gui/
│   ├── app.py               # 主窗口 MainWindow + 用户卡片 UserWidget
│   └── worker.py            # 后台工作线程 SyncWorker / FetchFollowingWorker（QThread）
└── CivitaiImageData/        # 下载数据存储根目录（运行时自动创建）
    └── <username>/
        ├── data.json        # 用户图片元数据缓存
        ├── cursor.txt       # 断点续传游标
        └── <nsfwLevel>/     # 按 NSFW 等级分目录存放图片/视频
            └── <id>.<ext>
```

---

## 安装与运行

### 方式一：直接运行（开发/调试）

#### 环境要求

- Python 3.8+
- Windows / macOS / Linux

#### 安装依赖

```bash
cd CivitaiPython
pip install -r requirements.txt
```

`requirements.txt` 包含：
```
requests
PyQt5
```

#### 配置

首次运行时会自动在程序目录生成 `config.ini`，也可以手动创建：

```ini
[Common]
data_root = CivitaiImageData   # 下载根目录（相对或绝对路径）
max_workers = 8                # 并发下载线程数
request_delay = 0.3            # 请求间隔（秒），防止 IP 限速
allow_nsfw = True              # 是否允许 NSFW 内容

[User]
civitai_name = your_username   # 你的 Civitai 用户名（用于获取关注列表）
api_key = your_api_key         # Civitai API Key（可选，获取关注列表时需要）
```

> **API Key 获取方式：** 登录 Civitai → 账户设置 → API Keys → 创建新 Key

#### 运行

```bash
python main.py
```

---

### 方式二：打包为可执行文件（免安装使用）

#### 安装 PyInstaller

```bash
pip install pyinstaller
```

#### 打包

在 `CivitaiPython/` 目录下执行：

```bash
pyinstaller main.spec
```

打包产物位于 `dist/CivitaiSyncTool/` 目录：

```
dist/CivitaiSyncTool/
├── CivitaiSyncTool.exe     # 双击运行的主程序
├── core/                    # 核心模块（自动打包）
├── gui/                     # GUI 模块（自动打包）
└── config.ini               # 配置文件（首次运行自动生成）
```

#### 目录绑定说明

- `config.ini` 由程序首次运行时自动生成在 exe 同目录下
- `CivitaiImageData/` 默认创建在 exe 同目录下（可通过 `config.ini` 修改 `data_root`）
- 打包后无需安装 Python 环境，双击即可运行

#### 注意事项

- **第一次运行**请用管理员权限启动 exe（写入配置文件需要权限）
- 如果程序无法启动，请检查是否缺少 [Microsoft Visual C++ Redistributable](https://aka.ms/vs/17/release/vc_redist.x64.exe)
- 更新程序时只需替换 exe 和 `core/`、`gui/` 文件夹即可

---

## 使用指南

### 界面布局

```
┌─────────────────────────────────────────────────────────────────┐
│  [刷新列表]  [获取关注列表(API)]   [一键同步所有JSON] [一键下载所有缺失] [一键同步]  │
├─────────────────────────────────────────────────────────────────┤
│  username_1   Json: 120 | 已下载: 118   就绪          [同步Json] [只下载]  │
│               游标: https://...                         [打开文件夹]      │
├─────────────────────────────────────────────────────────────────┤
│  username_2   Json: 340 | 已下载: 340   就绪          [同步Json] [只下载]  │
│               游标: 无                                  [打开文件夹]      │
├─────────────────────────────────────────────────────────────────┤
│  Ready.                                                          │
└─────────────────────────────────────────────────────────────────┘
```

### 操作步骤

1. **获取关注列表** — 点击「获取关注列表(API)」，工具会拉取你在 Civitai 上关注的所有用户并在本地创建对应目录
2. **同步元数据** — 对单个用户点击「同步 Json」，或批量点击「一键同步所有 JSON」
3. **下载图片** — 对单个用户点击「只下载」，或批量点击「一键下载所有缺失」
4. **全流程** — 点击「一键同步」将按顺序对每个用户执行 JSON 同步 → 下载

### 断点续传

每完成一页 API 请求，游标 URL 会自动保存到 `cursor.txt`。下次执行同步时，程序将从该游标继续，无需重新获取已有数据。

### 配置说明

| 配置项 | 说明 | 推荐值 |
|--------|------|--------|
| `data_root` | 下载根目录 | `CivitaiImageData` |
| `max_workers` | 并发线程数 | `8`（可根据网速调整） |
| `request_delay` | API 请求间隔（秒） | `0.3`（不建议低于 0.2） |
| `civitai_name` | 你的 Civitai 用户名 | 必填 |
| `api_key` | Civitai API Key | 可选（无则无法获取关注列表） |

---

## 技术架构

```
main.py
  └── gui/app.py (MainWindow)
        ├── gui/worker.py (SyncWorker / FetchFollowingWorker / QThread)
        │     └── core/sync.py (CivitaiSyncManager)
        │           ├── core/storage.py     ← JSON & cursor 读写
        │           ├── core/diff.py        ← 待下载列表生成
        │           └── core/downloader.py  ← 多线程下载
        └── core/following.py              ← 关注列表抓取（tRPC API）
```

### 关键设计

| 模块 | 说明 |
|------|------|
| `CivitaiSyncManager` | 封装完整同步流程，支持仅同步 JSON、仅下载、全流程三种模式 |
| `SyncWorker` | 继承 `QThread`，将耗时操作移至后台，通过信号与 UI 通信 |
| `FetchFollowingWorker` | 后台获取关注列表，避免 UI 冻结 |
| `diff.py` | 对比远程 JSON 与本地文件系统，精确找出缺失资源 |
| 游标机制 | 每页保存一次 `cursor.txt`，实现分钟级断点续传粒度 |
| 原子写入 | 下载时先写 `.part` 临时文件，完成后原子替换正式文件，避免残片 |

---

## 已修复的问题（2026-04-29）

| # | 问题 | 文件 |
|---|------|------|
| 1 | 重试全失败后变量未赋值导致崩溃 | `core/sync.py` |
| 2 | 全量同步完成后游标未清空，无法重新全量同步 | `core/sync.py` |
| 3 | 进度统计含旧数据，数字虚高 | `core/sync.py` |
| 4 | 网络异常时 Session 未关闭，连接泄漏 | `core/following.py` |
| 5 | 获取关注列表阻塞 UI 主线程 | `gui/app.py` |
| 6 | 用户名正则拒绝含点号的合法用户名（如 `john.doe`） | `core/storage.py` |
| 7 | 跳过已存在文件时 .part 残片未清理 | `core/downloader.py` |
| 8 | 后台任务错误仅打印到控制台，用户无感知 | `gui/app.py` |

---

## 注意事项

- 请遵守 Civitai 的使用条款，合理控制请求频率（`request_delay` 建议不低于 0.3 秒）
- API Key 包含个人隐私，请勿提交到公开代码仓库
- `CivitaiImageData/` 目录可能占用较大磁盘空间，请确保有充足的存储

---

## License

本项目仅供个人学习与研究使用。
