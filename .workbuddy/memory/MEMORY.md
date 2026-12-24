# 记忆文档

## 项目概况
- 项目：CivitaiDownloader（Civitai 图片下载同步工具）
- 路径：E:\Project\GitHub\CivitaiDownloader\CivitaiPython
- 技术栈：Python 3.x、PyQt5、requests、ThreadPoolExecutor

## 已修复的 Bug（2026-04-29）
| # | 文件 | 问题 | 修复方案 |
|---|------|------|----------|
| 1 | `core/sync.py` | 重试全失败后 `resp` 未赋值，`UnboundLocalError` | 循环后加 `if not success: break` |
| 2 | `core/sync.py` | 全量同步完成后游标未清空 | 循环正常结束后调用 `save_cursor(username, None)` |
| 3 | `core/sync.py` | `total_images = len(merged)` 含旧数据，进度虚高 | 改为 `total_images = 0` |
| 4 | `core/following.py` | `requests.Session()` 异常时不关闭，连接泄漏 | 包裹 `try/finally: session.close()` |
| 5 | `gui/app.py` | `fetch_following_users` 在主线程发网络请求，界面冻结 | 新增 `FetchFollowingWorker` QThread |
| 6 | `core/storage.py` | 用户名正则 `^[a-zA-Z0-9_-]+$` 拒绝合法用户名如 `john.doe` | 改为 `^[a-zA-Z0-9_.@-]+$` |
| 7 | `core/downloader.py` | 跳过已存在文件时 `.part` 残片未清理 | 跳过前检查并删除 `.part` 文件 |
| 8 | `gui/app.py` | `worker.error` 仅 `print()`，用户无反馈 | 改为 `QMessageBox.critical` |

## 性能优化（2026-04-29）
- `core/storage.py` `get_user_stats()`: `rglob("*")` → `os.walk()`，避免大量文件时启动卡顿
- `gui/app.py` `UserWidget.__init__`: 同步 `refresh_stats()` → `QTimer.singleShot(0, ...)` 延迟加载

## 文档更新（2026-04-29）
- 重写 `README.md`：增加详细安装指南、打包步骤（修复 main.spec）、使用说明
- 重写 `main.spec`：添加 `core/` + `gui/` 数据文件打包、PyQt5 隐藏导入
