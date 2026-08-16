# plugins

個人 Claude Code plugin / prompt 集合。

## 子資料夾

- `prompt/`：獨立 prompt 收藏，從各 skill / plugin repo 匯出的 standalone prompt 文字檔。
- `skills/base/`：建立或驗證 `/base` 的固定 baseline 與 task source。
- `skills/code-review/`：從 `/base` 到 `HEAD` 的 Standards／Spec 雙軸 review。
- `skills/code-review-ocr/`：依賴 OCR MCP 的獨立 review contract，等待 OCR 流程完成。
- `skills/implement/`：依 `/base` task source 實作，並用 `/code-review` 收斂。
