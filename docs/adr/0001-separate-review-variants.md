# Separate review variants behind one base contract

我們保留原作者的 Standards／Spec 雙軸流程作為 `/code-review`，並將目前尚未完成的 OCR contract 放到 `/code-review-ocr`。兩個入口共用 `/base` 建立的 `base_sha`、task source 與 `base_sha...HEAD` range；`/implement` 走穩定的 `/code-review`，OCR findings 與 counter 只由 OCR variant 擁有。這個分拆讓目前可用的 review 流程不必等待 OCR MCP 完成，也保留未來啟用 OCR 的邊界。

## Considered Options

- 讓 OCR 版本繼續佔用 `/code-review`，會使 `/implement` 綁定尚未完成的依賴。
- 只保留原作者版，會丟失已定義的 OCR contract 與 finding counter 邊界。
- 使用兩個明確命名的 skill 入口，能讓使用者選擇穩定的雙軸 review 或 OCR review。

## Consequences

- `/code-review` 的輸出保持 `Standards` 與 `Spec` 分區，沒有 OCR JSON 或 findings counter。
- `/code-review-ocr` 仍可獨立完成它自己的 OCR session，並保留 `.scratch/finding-counts.json` ownership。
- `/implement` 不再讀取 OCR 專屬欄位，改以雙軸 review findings 收斂。
