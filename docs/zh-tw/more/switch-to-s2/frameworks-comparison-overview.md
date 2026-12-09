---
icon: face-thinking
layout:
  width: default
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# 框架比較

本頁整理 S2、Client-First、MAST 與 Saddle Framework 之間的主要差異與相似之處——幫助你判斷是否值得轉換。

幾個主要框架的簡介：

<details>

<summary>關於 <mark style="color:purple;"><strong>Client-First</strong></mark></summary>

Client-First 是由 Finsweet 開發的出色指南（或框架），是最早專為 Webflow 設計與開發打造的框架之一。\
它提供一套著重於類別命名與結構的準則與策略，受 Bootstrap 以及 BEM（Block, Element, Modifier）等方法論啟發，並針對 Webflow 視覺化、模組化的特性量身打造。\
Client-First 是一套出色而全面的策略，是目前最好的框架之一。它推廣網頁開發的最佳實踐，提倡以系統化的方式打造響應式、無障礙的網站。Client-First 文件中的 [Semantic HTML tags](https://finsweet.com/client-first/docs/semantic-html-tags) 與 [Accessibility](https://finsweet.com/client-first/docs/accessibility) 章節特別值得一讀，我們非常推薦。

</details>

<details>

<summary>關於 <mark style="color:orange;"><strong>MAST</strong></mark></summary>

MAST 是一套輕量、以開發者為先的 Webflow CSS 框架。它採用 Webflow 社群內外久經考驗的前端開發方法。

</details>

<details>

<summary>關於 <mark style="color:blue;"><strong>Saddle Framework</strong></mark></summary>

Saddle Framework 是一套以開發者為先、以客戶為中心的 Webflow 框架。它的目標是將可重用性與實用性最大化，讓任何編輯者只要在頁面或元素上加入元件或屬性，就能輕鬆增強功能。

</details>



## 1. 思維與結構

**S2 Framework**

S2 強調簡單、易懂的結構。不需要過度準備或建立過於複雜的結構。避免不必要的巢狀與過多的 div 包裹。

打造 S2 Framework 本身時，我們嚴格遵守自己的規則。不過，在你建立網站時，我們鼓勵你善用 Webflow 的靈活性。

<mark style="color:purple;">**Client-First**</mark>

Client-First 通常不稱自己為框架，而是「指南」。它建議更嚴格地遵守規則，以確保各專案之間的一致性。

CF 常常導致層層巢狀的結構，部分原因在於他們發明的 CSS「資料夾」概念，部分則是為了「靈活性」而提早做的準備。

<mark style="color:orange;">**MAST**</mark>

MAST 與 S2 有相似的思維——善用 Webflow 的力量與靈活性。

<mark style="color:blue;">**Saddle Framework**</mark>

沒有太多說明，但應該與 MAST 相近。



## 2. 學習曲線

**S2 Framework**

S2 的設計讓任何人都容易上手，同時對專業人士與開發者保有彈性。我們的指南簡短易懂。

藉由 Webflow，我們希望任何人在幾個小時的學習與實際操作後，就能有效地開始使用 S2。經驗豐富的使用者則可以更深入，搭配自訂程式碼流暢地使用這套框架。

雖然 [S2 Attributes](../../guide/s2-attributes.md) 需要一些記憶，但使用與否完全由你決定。**只使用你容易記住、也理解的那些。** 由於 S2 Attributes 屬性庫很小，你很快就能熟練。

<mark style="color:purple;">**Client-First**</mark>

Client-First 一般需要更多記憶，特別是工具類別，因此常常需要反覆對照樣式指南。再加上其他準則，依我們的經驗，學習曲線會比較陡。

<mark style="color:orange;">**MAST**</mark>**&#x20;&&#x20;**<mark style="color:blue;">**Saddle Framework**</mark>

兩者都很容易上手，但 MAST 的工具類別似乎比較多。



## 3. 類別命名規範

**S2 Framework**

S2 有清楚、簡單的類別命名規範。我們用 `is-` 作為組合類別前綴，用 `u-` 作為工具類別前綴。此外，什麼時候用 `-`、什麼時候用 `_`，也有直接了當的規則。

例如：`hero-banner_inner-wrapper`\
1\. 大多數情況使用自然的英文。\
2\. 用 `-` 分隔同一情境中的單字。\
3\. 用 `_` 分隔**不同情境**或**子元素**的單字。\
就是這麼簡單！請參閱[類別命名](../../guide/naming-strategies/class-naming.md)章節。

S2 也包含一小組縮寫。

<mark style="color:purple;">**Client-First**</mark>

Client-First 使用 `is-` 作為組合類別前綴。工具類別則沒有前綴，時間一久可能會非常混亂。

Client-First 對 `-` 和 `_` 的使用有些模糊。它的「資料夾」概念必須依賴 Finsweet 的 Chrome 擴充功能才能視覺化。

Client-First 也對所有東西都使用完整單字，連一些常用的詞也不例外，導致類別名稱較長。這部分也是資料夾概念造成的，它增加了額外的設計複雜度，加重設計師的負擔，讓規則更難遵守。

參考資料：\
[https://finsweet.com/client-first/docs/classes-strategy-1](https://finsweet.com/client-first/docs/classes-strategy-1)\
[https://finsweet.com/client-first/docs/classes-strategy-2](https://finsweet.com/client-first/docs/classes-strategy-2)

<mark style="color:orange;">**MAST**</mark>**&#x20;&&#x20;**<mark style="color:blue;">**Saddle Framework**</mark>

S2 的類別命名策略就是從它們演變而來的，所以我們基本上有相同的理念。在 S2 中，我們[清楚地](../../guide/naming-strategies/class-naming.md#id-02.-dash-or-underscore)定義了 `-` 和 `_` 的用法。S2 的縮寫也略有不同。



## 4. 其他命名規範

對於其他命名規範，例如變數、元件和互動，各框架大致相似。差異不是什麼大問題。



## 5. 工具類別的使用

**S2 Framework**

S2 建議[聰明使用工具類別](../../guide/basic-concepts/utility-classes.md)，並鼓勵你透過建立自己的自訂類別、善用 [S2 Attributes](../../guide/s2-attributes.md) 來設定樣式。

S2 包含一組設計良好的工具類別。為了引導樣式決策，S2 提供了一個簡單的優先順序，幫助你做出更好的選擇：

框架中的類別 **→** 你的自訂類別 **→** S2 Attributes（可選） **→** 工具類別

<mark style="color:purple;">**Client-First**</mark>

Client-First 提倡工具類別的力量。不過，這可能會導致以下問題：\
\- 缺少用來區分工具類別的 `u-` 前綴，可能造成混淆。\
\- 錯誤地堆疊工具類別。\
\- 根工具類別被意外設定樣式或移除。

例如，你不需要一個 `position-absolute` 工具類別來套用 `position: absolute` 樣式。我們避免建立那些簡單到應該直接設定樣式的工具類別。

<mark style="color:orange;">**MAST**</mark>**&#x20;&&#x20;**<mark style="color:blue;">**Saddle Framework**</mark>

沒有提供具體的準則。Saddle Framework 的工具類別簡單得多。
