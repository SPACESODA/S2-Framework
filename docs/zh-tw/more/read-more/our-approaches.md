---
icon: star-christmas
---

# 我們的做法

**S2 Framework** 最初是以 [Saddle Framework](https://saddle-framework.webflow.io/) 為基礎，這也說明了兩者有些相似之處。隨著 S2 的發展，它也以不同的方式參考了 [Tailwind CSS](https://tailwindcss.com/)。事實上，Saddle Framework 本身也受到 Tailwind CSS、Client-First、[MAST](https://mast-framework.webflow.io/) 等框架的啟發。



{% hint style="warning" %}
**以下內容可能有點無聊** :see\_no\_evil:

**有興趣的話就繼續讀下去……**
{% endhint %}



## 概念

### Tailwind CSS 的影響

Tailwind CSS 是一套出色的 CSS 框架。它影響了我們命名類別與屬性的方式，讓它們更精簡、更靈活。

Tailwind 的核心理念是 [Utility-first 類別](https://adamwathan.me/css-utility-classes-and-separation-of-concerns/)。然而，在 Webflow 中堆疊工具類別的做法並不實用。在 Webflow 中，大量使用工具類別與深度堆疊通常是[不被鼓勵的](../../guide/basic-concepts/utility-classes.md)。此外，Webflow 也會為每個組合類別產生專屬的樣式。

{% hint style="info" %}
先說清楚，我們並不認為 Webflow 是能充分發揮工具類別的地方，更別說堆疊類別了。在 S2 中，我們有 **S2 Attributes**，它以工具屬性的形式發揮類似的作用。**S2 Attributes 是一組預先設定好樣式的**_**屬性**_**，而不是類別。**
{% endhint %}

### 關於 S2 Attributes

S2 中的屬性提供了一種方便的樣式套用方式。S2 Attributes 經過精心打造與標準化，就像工具屬性或**設計代號（Tokens）**。

這個功能特別適合在不建立新類別或組合類別的情況下，為元素加上簡單的樣式，讓網站保持輕量、易於管理。

未來我們會更深入研究，並可能進一步簡化我們的屬性。

### 考量與做法

在深入之前，先熟悉一些_術語_。想看更完整的討論，請參閱 [Tailwind 作者的這篇部落格文章](https://adamwathan.me/css-utility-classes-and-separation-of-concerns/)。

從結構上來看：

* **與內容無關的類別（Content-agnostic）：** 例如 `card`，比較不依賴特定內容
* **與內容相關的類別（Content-specific）：** 例如 `post-intro-info` 和 `author-bio`

關於 CSS 類別的設計：

* **Utility-first 做法**（延伸閱讀：[Tailwind 作者的部落格文章](https://adamwathan.me/css-utility-classes-and-separation-of-concerns/)）
* **Component-first 做法**

S2 在上述做法之間取得平衡。

打造 S2 時，我們傾向**與內容無關**。不過，在設計你的專案時，我們鼓勵你建立有明確目的、**與內容相關**的類別。

作為一套框架，我們當然更偏向 **Utility-first**。但在你的專案中，你可以自由地在為網站特定部分設定樣式時採用 **Component-first** 做法，盡情享受 Webflow 的靈活性。

其他考量：

*   **可搜尋性與靈活性**&#x20;

    在 S2 中，類別被特別設計成清楚、容易搜尋，同時又足夠靈活，鼓勵重複使用。S2 的設計直接、好上手，減少大量記憶的需要，讓各種程度的使用者都能使用。
*   **最少的樣式設定**

    其他出色的 UI 框架，例如 [Bootstrap](https://getbootstrap.com/) 和 [Bulma](https://bulma.io/)，採用與內容無關加上 Component-first 的做法。不過它們有很強的樣式主張，而這正是 S2 想避免的。S2 借用了 Bootstrap 的一些變數命名規範。



## 作為框架的 S2

**S2 是一套框架，旨在讓任何人都能輕鬆依照最佳實踐建立網站。**

我們希望讓每個人都能更快、更好、更聰明地建站。

關於元件以及最近推出的元件插槽（Slots）功能，我們避免製作過多難以編輯或移除的預建元件。相反地，我們鼓勵使用者自己把有用的元素轉換成元件。

因此，S2 是以下內容的組合：

* **命名規範**
* **經過微調的基本元素** + **與內容無關的類別與組合類別**
* **工具類別**（S2 只維護最有用的那些）
* **屬性**

S2 也包含幾個必要的 UI 與基礎版面元件，作為起始範本與使用範例，幫助你工作得更快！這些範本與核心框架分開，可以輕鬆移除。

### 降低複雜度

S2 Framework 的設計目的是降低複雜度。我們希望任何具備基本 HTML 與 CSS 技能的人都能使用。

藉由 Webflow，我們希望任何人在幾個小時的學習與實際操作後，就能有效地開始使用 S2。

經驗豐富的使用者則可以更深入，在整個專案中更順暢地搭配自訂程式碼使用這套框架。

我們避免過度設定樣式，也不強加強烈的風格或設計，以保有更大的彈性。許多以 Bootstrap 為基礎的專案，常因強烈的視覺模式而看起來大同小異，留下明顯的痕跡。我們努力避免這種情況。

### 打造 S2 時，我們_避免_什麼？

* 冗長的類別名稱
* 過度堆疊類別
* 層層巢狀的 HTML 結構
* 在屬性與屬性值中放入自訂程式碼
* 過度設定元素樣式
* 強烈的風格主張
* 難以理解或難以記住的工具類別
* 簡單到直接設定樣式就好的工具類別
* 任何需要大量記憶的東西
* 難以移除的部分



## Webflow 靈活又強大

Webflow 是一個以靈活與易用著稱的穩健平台。

S2 不強制執行僵化、複雜的規則。作為框架開發者，我們優先考量結構的簡單與完美的類別命名。但對你來說，重點應該放在創作你的網頁設計。

我們鼓勵每個人不受限制地發揮創意。別讓任何事拖慢你的腳步。
