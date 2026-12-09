---
icon: message-question
---

# 常見問題

<details>

<summary>S2 是什麼——主題、範本、樣式指南，還是 UI 套件？</summary>

**S2 是一套框架，不是主題或範本。**

S2 Framework 是一套完整的系統，用來打造可擴展、易維護、專業的 Webflow 網站。它為 CSS 類別與其他元素的命名和組織方式，提供一套標準化的做法。

在設計過程中，你應該修改 S2 Framework 的 Cloneable，把它當作你網站的樣式指南。

你可以把 S2 Cloneable 當作專案的起點。由於我們避免過度設定樣式，版面保持簡單、容易調整，讓你擁有完全的創作自由。建站時可以隨意修改任何東西。

**S2 Framework 不是 UI 套件**——不過它確實包含一些結構良好的基本 UI 元素，你可以進一步設定樣式以符合需求。此外，S2 也提供一小批結構良好的基礎版面與元件，幫助你更快、更有效率地建站。

</details>

<details>

<summary>我正在使用舊版的 S2，該如何升級？</summary>

如果你是用某個特定版本的 S2 Framework 開始專案，最好繼續使用那個版本。升級可能很困難，而且往往沒有必要，尤其是你已經修改過的情況下。

所以，繼續使用你一開始的版本完全沒問題。

不過，如果你在新版 S2 中發現目前版本沒有的新東西，可以輕鬆從新複製的版本中複製過來。

</details>

<details>

<summary>S2 Framework 與 Client-First 的規範會衝突嗎？</summary>

不會。S2 與 Client-First 的規範（或任何其他命名規範）之間沒有衝突。從 S2 Framework v3.0.0 開始，我們都使用 `is-` 作為組合類別的前綴。

兩者確實有差異，例如 S2 的工具類別使用前綴 `u-`，我們也使用一些縮寫。但這不會造成衝突。當你把遵循 Client-First 規範的東西帶進 S2 專案時，可以輕鬆更新樣式名稱。

兩種做法的差異，比較像是「好用」與「更好用」的差別。

</details>

<details>

<summary>什麼是「S2 Attributes」？</summary>

S2 Attributes 是一套簡潔、即用的屬性集合，旨在簡化你的開發流程。

受 Tailwind CSS 的 Utility-first 做法啟發，S2 Attributes 提供類似的概念——但使用的是**屬性**而不是類別——讓你的 HTML 保持整潔有序。

S2 Attributes 的設計目的是讓專案的類別保持整潔有序，同時帶來彈性，幫助你更快建站。是否使用完全由你決定。

</details>

<details>

<summary>S2 Attributes 會造成效能問題嗎？</summary>

不會。這組自訂程式碼存在於每個頁面上，但檔案非常小。與其他因素相比，它對網站的影響微乎其微。

</details>

<details>

<summary>如果我的專案不需要淺色與深色配色呢？</summary>

沒問題。你可以輕鬆移除這個功能：

1. 移除 Dark 模式的變數。
2. 從專案的全域 Head 程式碼中移除相關的腳本。
3. 移除相關的 UI 元素（可選）。

</details>

<details>

<summary>我的設計或預設主題是深色的，該怎麼做？</summary>

**選項 1：**

如果你想保留 S2 預設的模式切換功能，可以在頁面的 <mark style="color:purple;">`Body`</mark> 標籤加上屬性 `theme-default="dark"`。然後用以下任一方式，讓 Webflow Designer 以深色模式顯示頁面：

* 將 `body` 類別或 <mark style="color:purple;">`Body`</mark> 標籤的「Variable mode」下的「Colors」改為「**Dark mode**」。
* 在 `body` 類別加上工具類別 `u-dark-mode`。

**選項 2：**

如果你的網站是深色的，而且不需要模式切換，可以手動更新「Colors」變數中 Base 模式的顏色，然後完全移除內建的 Dark 模式。

</details>

<details>

<summary>元件？S2 Components？那是什麼？</summary>

[元件（Component）](https://www.youtube.com/watch?v=1LtUdMH6iqk)是 Webflow 的強大功能。

**S2 Components 並不是元件**；至少目前還不是。我們只是這樣稱呼它們。

我們也曾考慮製作以[屬性（Properties）](https://help.webflow.com/hc/en-us/articles/33961219350547-Component-properties)或[插槽（Slots）](https://university.webflow.com/lesson/slots)驅動的現成版面元件，但**我們認為由你自己把它們轉換成元件會是最好的做法**。

此外，S2 本質上是一套框架。這種做法能確保它保持簡單、靈活，讓你可以輕鬆移除任何不需要的東西。

</details>

<details>

<summary>S2 Framework 能與使用其他框架（尤其是 Client-First）的資源相容嗎？</summary>

可以。當你把使用其他做法或框架的元件、版面、腳本和社群資源，加入或複製貼上到以 S2 打造的網站時，不會有任何衝突。

事實上，主要的差別在於類別命名規範。你可以保留這些元素原本的類別名稱，也可以依照 S2 的規範重新命名。

</details>

<details>

<summary>有些東西我的網站用不到，可以移除嗎？</summary>

當然可以。

雖然你隨時都可以從複製的 S2 Framework 中移除不需要的東西（並清理未使用的樣式和互動），我們一般建議在完成大部分建站工作後再這樣做。把它們留在手邊總是比較方便。

此外，把它們保留在樣式指南中，對網站效能的影響非常、非常小。

</details>

<details>

<summary>S2 Framework 支援 RTL 嗎？</summary>

支援。

S2 Framework 從 v2.4.5 起已完全支援 RTL 版面。

要啟用 RTL，可以在 `body` 元素加上屬性 `dir="rtl"`。

</details>
