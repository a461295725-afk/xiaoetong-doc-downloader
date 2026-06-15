---
name: xiaoetong-doc-downloader
description: 小鹅通文档批量下载。下载课程"日常市场信息分享"的文档资料（PDF/Word/Excel/MP3/图文），输出到本地 inbox 目录。当用户提到小鹅通文档、文档下载、日常市场信息分享、文档更新、微博监控下载时使用。
---

# 小鹅通文档批量下载

## 项目位置

项目在 `/Users/xuxiaoyu/claude code/xiaoetong-video-downloader/`

## 核心文件

| 文件 | 用途 |
|------|------|
| `download_docs.py` | 文档下载主脚本 |
| `weibo_monitor.py` | 微博监控自动下载 |
| `doc_progress.json` | 进度跟踪（自动生成） |

## 运行方式

```bash
cd "/Users/xuxiaoyu/claude code/xiaoetong-video-downloader"

# 列出所有章节
python3 download_docs.py --list

# 预览某章节（不下载）
python3 download_docs.py --section "5月14日" --dry-run

# 下载指定章节
python3 download_docs.py --section "5月14日"

# 下载最新章节
python3 download_docs.py --latest
```

**默认输出到本地**：`~/Documents/llm wiki/raw/investment/inbox/YYYY-MM-DD/`

## 三种内容类型

1. **文件型**（PDF/Word/Excel/MP3）— 通过浏览器 fetch 下载文件附件
2. **图文型**（在线文章）— 提取页面文字+图片，生成 .docx
3. **纯文本** — API 返回的 org_content，保存为 .txt

## 登录

复用视频下载的 `browser_data/` 目录登录态。如失效：
```bash
rm -f browser_data/SingletonLock && python3 login_only.py
```

## 微博监控自动下载

```bash
# 手动扫描一次
python3 weibo_monitor.py

# 查看下载历史
python3 weibo_monitor.py --history
```

工作流程：
1. 扫描 `m.weibo.cn/u/6490939083`（免登录）
2. 检测关键词：`文档已更新`、`资料已更新`、`文档更新`、`更新文档`
3. 匹配后检查本地是否已下载过（防重复）
4. 未下载则自动执行 `download_docs.py --latest`

## 添加新课程栏目

修改 `download_docs.py` 顶部的 `COURSE_ID` 为目标课程 ID。

课程 ID：浏览器打开课程页面 → URL 中 `ecourse/` 后面的部分。
