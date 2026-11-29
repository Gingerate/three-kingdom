# 更新日志

记录本项目的所有重要变更。

---

## [2026-06-27] 一键启动、上传入库重构与 GPU 推理加速

> 对应提交 `c06bf17..cb86a33`，共 5 个提交。

### 新增

- **一键启动脚本** `start.bat`：依次启动后端（`:8000`）、前端（`:5173`）与 Cloudflare 命名隧道
  （`jinligame.fun`）；启动时会轮询后端 `/docs` 做就绪检测，最多等待约 30 秒，避免前端先于后端起来。
  隧道启动失败时仅提示，不影响本地访问。
- **上传时生成 YAML frontmatter**：格式转换产出的 `.md` 统一带上 `source` / `format` /
  `converted_at` / `category` 元信息，便于后续追溯来源。

### 变更

- **上传与入库职责分离**
  - `POST /api/ingest/upload` 改为完整链路：格式白名单检查 → 图片型 PDF 检测并拒绝 →
    转换为 `.md` → 质量门禁校验 → 落盘 `raw/` → 原始文件移入 `originals/` → 触发入库。
  - 新增 `load_raw_documents_only()`，入库流程只读取 `raw/` 下已转换的 `.md/.txt/.text`，
    不再在入库阶段做格式转换；遇到非文本文件会记录告警并跳过。
  - 原始文献统一归档到 `backend/data/originals/`，与入库源 `backend/data/raw/` 分离。
- **GPU 推理加速**
  - embedding 与 reranker 推理启用 `torch.amp.autocast` 混合精度（仅 CUDA 生效）。
  - batch size 按设备自适应：embedding 32 → 128、reranker 8 → 64（GPU 时）。
- **前端开发服务器**：`vite.config.ts` 增加 `host: '0.0.0.0'`，同时监听 IPv4/IPv6，
  修复内网穿透/公网访问时无法回源的问题。
- **配置**：`Settings.model_config` 增加 `extra: "ignore"`，`.env` 中的多余字段不再导致启动报错。
- **依赖**：`pyproject.toml` 的 `converters` 组纳入 `PyPDF2`、`imagesize`（caj2pdf 依赖），
  统一由 uv 管理，不再依赖手工安装。
- **启动脚本文案英文化**：`start.bat` 的窗口标题与提示信息改为英文，避免 `chcp 65001` 下的乱码问题。
- **文档**：`CLAUDE.md` 更新数据目录说明与上传/入库流程描述。
- **gitignore**：新增忽略 `tools/cloudflare/`、`tools/poppler/` 等按需下载的二进制。

### 移除

- **移除 OCR 能力**：删除 `backend/app/tools/ocr.py`，PDF / CAJ 解析不再对图片型 PDF 做 OCR 回退，
  改为显式跳过或报错。图片型 PDF 需自行转换为可提取文本的版本后再上传。

### 修复

- 修复一键启动时后端尚未就绪就启动前端、导致接口 502 的问题（改为 `/docs` 就绪轮询）。
- 修复公网访问下 vite 仅监听 localhost、隧道无法回源的问题（`host: '0.0.0.0'`）。
- 启动脚本改用 Cloudflare 命名隧道替代快速隧道，公网地址固定为 `jinligame.fun`；
  并修正前端端口（5174 → 5173，与 vite 默认端口一致）。
