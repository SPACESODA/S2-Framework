---
icon: brackets-curly
---

# 在 Webflow 中設定樣式

## 基本概念

理解以下基本概念，是建置與自訂 Webflow 專案的關鍵。

<table data-column-title-hidden data-view="cards"><thead><tr><th>Concepts</th><th>Description</th><th data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>HTML 標籤與 Webflow 元素的類別</strong></td><td><p>HTML 標籤是最基本的構成單位。</p><p>Webflow 元素是 Webflow 預先建好的元素，例如 Container、Grid 和 Button。</p></td><td></td></tr><tr><td><strong>元素類別（Element Classes）</strong></td><td>自訂的元素類別（又稱基礎類別）讓你為特定元素建立獨特的樣式。</td><td></td></tr><tr><td><strong>組合類別（Combo Classes）</strong></td><td>組合類別是現有類別的修飾類別或變體，讓你不必建立新的元素類別，就能針對特定實例微調樣式。它們都以 <code>is-</code> 開頭。</td><td></td></tr><tr><td><strong>屬性（Attributes）</strong></td><td><a href="https://university.webflow.com/lesson/custom-attributes">屬性</a>不是「類別」，但我們可以用 CSS 像預設樣式一樣套用。<strong>S2 Attributes</strong> 讓你不必建立新類別，就能輕鬆為元素加上額外的樣式與功能，加快工作速度。</td><td></td></tr><tr><td><strong>工具類別（Utility Classes）</strong></td><td>工具類別是預先定義好的類別，可套用特定的樣式或功能，讓設計流程更順暢。它們都以 <code>u-</code> 開頭。</td><td></td></tr></tbody></table>

## 什麼時候使用 S2 Attributes？

* 當你只想在**單一位置**或為了**一次性用途**，為元素套用樣式或功能時。
* 當你不想建立一個幾乎不會被重複使用的新組合類別時。
* 當元素上現有的組合類別已經很複雜、可能造成混淆時。

專注於你的創意，善用 Webflow 的靈活性。使用你記得、也完全理解的屬性就好。沒有壓力！

在這個章節了解 **S2 Attributes**：

{% content-ref url="../s2-attributes.md" %}
[s2-attributes.md](../s2-attributes.md)
{% endcontent-ref %}

## 樣式設定指南

不確定該用類別、屬性還是工具類別？依照以下順序，做出最好的樣式決定：

{% stepper %}
{% step %}
### 框架的類別

使用 S2 Framework 現有的**元素類別**和**組合類別**。
{% endstep %}

{% step %}
### 你的類別

建立並使用你自己的**類別**。
{% endstep %}

{% step %}
### S2 Attributes（可選）

使用你理解、而且容易記住的 **S2 Attributes**。
{% endstep %}

{% step %}
### 工具類別

框架的**工具類別**。
{% endstep %}
{% endstepper %}

## 我應該為樣式建立新的屬性嗎？

簡短的答案是：盡量避免。

屬性是強大的工具。**但是，屬性無法在任何 Webflow 面板中直接搜尋。當你想重新命名時，也沒有辦法快速更新所有實例。**

**屬性永遠無法滿足所有樣式需求。** 設定太多沒有仔細規劃的屬性，也很容易造成混亂。我們的目的不是重新發明 CSS，也不是打造像 Tailwind 那樣的 CSS 工具框架。

因此，我們建議依照**上述**指南，並堅持使用框架官方版本的 **S2 Attributes**。

如果你真的想建立新的自訂屬性，請將它們放在 <mark style="color:green;">**Global Code**</mark> 元件內嵌的 `Custom Attributes` 程式碼中。

[naming-custom-attributes.md](../naming-strategies/naming-custom-attributes.md "mention")
