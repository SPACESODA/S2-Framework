---
description: 從 MAST 或 Saddle Framework 轉換到 S2 Framework
icon: code-compare
---

# 從 MAST 或 Saddle 轉換

恭喜！你開始使用 S2 時應該會覺得很自在。

### 類別命名規範

S2、MAST 和 Saddle 有許多相似的做法。S2 用 `u-` 作為工具類別前綴，但用 `is-` 作為組合類別前綴（MAST 和 Saddle Framework 用 `cc-` 作為組合類別前綴）。

S2 對類別命名中 `-` 和 `_` 的用法有更明確的定義：

1. 大多數情況使用自然的英文。
2. 用 `-` 分隔同一情境中的單字。
3. 用 `_` 分隔不同情境或子元素的單字。

更多範例請參閱[類別命名](../../guide/naming-strategies/class-naming.md)章節。

### S2 的容器與欄位版面系統

S2 預設不使用簡單的百分比數值來定義容器與欄位寬度。（當然，你仍然可以依設計需要輕鬆自行設定這類類別。）

相反地，S2 採用**標準的 12 欄網格系統**（這裡的「網格」指的是網格參考線，而不是 CSS 的「grid」）。這個系統包含一個欄距變數（預設為 1rem），可進行精確的版面計算。

12 欄系統會隨斷點調整：

* Desktop（Base）：12 欄
* Tablet：8 欄
* Landscape：6 欄
* Mobile：4 欄

這樣的結構讓版面設定既精確又簡單！
