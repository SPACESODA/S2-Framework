---
icon: brackets-square
---

# S2 Attributes

**S2 Attributes——簡單好用又強大的屬性，幫你加快工作速度。**

**S2 Attributes 是一套輕量的預定義屬性庫。** 概念類似 Tailwind CSS 的工具類別（Utility Classes），但以**屬性（Attributes）**的形式為 Webflow 量身打造。

以 `[opacity="1"]` 為例：在 Designer 面板上為元素套用這個屬性時，`opacity` 是屬性名稱，`1` 是屬性值。

### 學習 S2 Attributes

理解屬性最好的方法就是閱讀 CSS，請前往：\
[https://github.com/SPACESODA/S2-Framework/blob/main/webflow/css/s2-attributes.css](https://github.com/SPACESODA/S2-Framework/blob/main/webflow/css/s2-attributes.css)

{% hint style="info" %}
**屬性可以沒有值。** 不過在某些情況下，**自訂元素（Custom Element）**及其內部的元素需要屬性帶有值。這時可以在值的欄位輸入例如 `true`，就能正常運作。
{% endhint %}

{% hint style="danger" %}
**請勿修改 S2 Attributes！**

**我們強烈建議不要在 S2 Attributes 中新增屬性，也不要重新命名現有屬性。** 如果 S2 Attributes 與你想要的樣式不完全相符，建議改用組合類別（Combo Classes）或工具類別。
{% endhint %}

### 什麼時候使用 S2 Attributes？

使用你理解、而且容易記住的屬性。

不確定該用類別、屬性還是工具類別？依照以下順序，做出最好的樣式決定：

{% stepper %}
{% step %}
### 框架的類別

使用 S2 Framework 現有的**元素類別（Element Classes）**和**組合類別（Combo Classes）**。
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

框架的**工具類別（Utility Classes）**。
{% endstep %}
{% endstepper %}
