# Quick OCR HTML 工具设计文档

## 1. 目标与约束
- **单文件、零后端**：`index.html` 双击即可在浏览器（Chrome / Edge）直接打开使用，无需安装软件或启动本地服务。
- **核心场景**：快速提取截图中的中英混排文字，重点优化**深色背景 + 彩色字体**（如 Warframe 等游戏聊天条）以及常规浅色文字截图。

## 2. 系统架构（单文件内部模块）

```text
[输入层] Ctrl+V 粘贴 / 拖拽 / 文件选择
    ↓
[Canvas 预处理层] 边缘亮度检测 → 深色反色 & Max-RGB 彩字提亮 / 浅色对比增强 → 智能放大 & 留白
    ↓
[OCR 引擎层] 浏览器原生 PaddleOCR (PP-OCRv4 ONNX)
             - onnxruntime-web@1.20.1 (单线程 WASM，兼容 file://)
             - esearch-ocr@8.5.2 (ESM)
             - @gutenye/ocr-models@1.4.2 (det 4.7MB + rec 10.8MB + dict 26KB)
    ↓
[后处理层] CJK 汉字间多余空格清理（开关可即时切换，无需重跑 OCR）
    ↓
[输出与持久化层] 自动剪贴板写入（Clipboard API + textarea 降级） + localStorage 历史记录（最近 30 条）
```

## 3. 关键设计细节
1. **深色/彩字预处理**：
   - 采样四边像素平均亮度，`< 128` 判定为深色背景。
   - 深色背景下使用 `max(R, G, B)` 提取字形亮度再反色为白底黑字，避免青色/蓝色等彩色字灰度化后变暗。
   - 高度 `< 45px` 自动放大 3×，`< 100px` 放大 2×，并加 28px 纯白边距，使 DBNet 检测与 CRNN 识别对极小单行截图保持高精度。
   - 页面展示「原图 vs 预处理图」对比。
2. **file:// 兼容性**：
   - CDN 主备切换（jsDelivr → unpkg）。
   - `ort.env.wasm.numThreads = 1` 单线程 WASM 推理，无需 COOP/COEP 响应头，直接向 `esearch-ocr` 传入 `ArrayBuffer` 避免非隔离上下文下的 `SharedArrayBuffer` 报错。
   - 剪贴板写入优先 `navigator.clipboard.writeText`，失败自动回退 `textarea + document.execCommand('copy')`。
   - `localStorage` 读写均加异常处理，受限时降级为当前会话内存历史。
