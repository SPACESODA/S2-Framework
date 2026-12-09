---
icon: arrow-progress
---

# 其他命名策略

## 變數命名

變數名稱使用完整單字與標準英文。

避免過長的名稱。除了一般的**連字號**和**空格**之外，避免在變數名稱中使用底線和其他不必要的標點符號。

比較：

|            | 面板上的變數名稱                                     | 實際產生的程式碼                                 |
| ---------- | ------------------------------------------------- | --------------------------------------------- |
| **好** ✅   | **Padding/**&#x54;ablet Small                     | `var(--padding--tablet-small)`                |
| **不好** ❌ | **Component - Card/**&#x43;ard Body Padding \[LG] | `var(--component-card--card-body-padding-lg)` |

我們追求清楚、簡單、在 Webflow 面板中容易搜尋的名稱。寫程式時也要容易輸入。



## 元件命名

雖然命名很有彈性，我們建議 Webflow 元件使用自然、簡潔的英文標題，並採用標題大小寫（每個單字字首大寫）；名稱保持簡短，讓元件容易搜尋與辨識。將元件整理到資料夾中。例如：

<mark style="color:green;">**Blog Card**</mark>

<mark style="color:green;">**Latest Status Block**</mark>

<mark style="color:green;">**CTA: Subscribe**</mark>

<mark style="color:green;">**CTA: Enquiry**</mark>

有些元件是要巢狀放在另一個元件裡使用的。這時可以在名稱前加上「<mark style="color:green;">**-**</mark> 」，讓它們容易辨識，也避免在使用 [Quick Find](https://help.webflow.com/hc/en-us/articles/33961382093587-Quick-find) 時出現在最上面。例如：

<mark style="color:green;">**Subscription Section**</mark>

<mark style="color:green;">**- Simple Subscription Form**</mark>

關於標題大小寫（英文）：[Capitalization in Titles: Rules and Examples](https://www.grammarly.com/blog/punctuation-capitalization/capitalization-in-titles/)



## Webflow 互動命名

建議格式：**元素名稱** + **\[狀態:** **可選的動作描述]**

Webflow 互動（Interactions）的命名規範與 [Client-First](https://finsweet.com/client-first/docs/interactions-naming) 建議的相同。名稱也要保持簡短、具描述性，例如：

`Section Image [Fade in]`

`Box Icon [Open]`

`Box Icon [Close]`

`Box Icon [Open: Rotate]`

`Box Icon [Close: Back to 0]`

「While scrolling」和「Mouse move」動畫通常不會變成某個特定狀態，所以可以寫得更具描述性，例如 `Profile Cards [Floating effect]`。
