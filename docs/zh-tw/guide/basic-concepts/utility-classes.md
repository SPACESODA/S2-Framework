---
description: >-
  工具類別非常好用，但有時也會讓人困惑。這份指南說明我們建議的使用方式。
icon: u
---

# 工具類別

工具類別（Utility Classes）是現成、已設定好樣式的類別，可以快速搜尋並套用。在 S2 Framework 中，它們都以 `u-` 為前綴，方便搜尋與辨識。

## 聰明使用工具類別

由於 Webflow 處理類別堆疊時的一些隱含行為（不見得每位使用者都熟悉），工具類別有時會讓人困惑，甚至造成問題。此外，它們也可能難以描述和記憶。

**我們建議遵守以下規則：**

1.  **套用工具類別**

    工具類別可以直接套用在元素上，也可以作為組合類別加入，快速設定樣式。工具類別要嘛單獨使用，要嘛放在最後。避免放在中間。
2.  **限制工具類別的數量**

    避免在單一元素上使用超過兩個工具類別。
3.  **修改工具類別**

    當工具類別單獨使用時，可以用組合類別來修改它。

    當工具類別用來修飾另一個類別時，你可以在上面再疊加一個組合類別。但這個額外的組合類別必須是該工具類別的直接組合類別。

**好的例子：**

* <mark style="color:blue;">`u-bg-primary`</mark> `is-white-text`
* `blog-post` <mark style="color:blue;">`u-bg-primary`</mark>
* `blog-post` `is-today` <mark style="color:blue;">`u-bg-primary`</mark>

**還可以，但小心別過度使用：**

* <mark style="color:blue;">`u-bg-primary`</mark> <mark style="color:blue;">`u-text-uppercase`</mark>
* `blog-post` <mark style="color:blue;">`u-bg-primary`</mark> <mark style="color:blue;">`u-text-uppercase`</mark>
* `blog-post` <mark style="color:blue;">`u-bg-primary`</mark> `is-darker`

**不建議：**

* `blog-post` <mark style="color:blue;">`u-bg-primary`</mark> <mark style="color:blue;">`u-text-uppercase`</mark> <mark style="color:blue;">`u-font-bold`</mark>
* `blog-post` <mark style="color:blue;">`u-bg-primary`</mark> `is-darker` <mark style="color:blue;">`u-font-bold`</mark>
* `blog-post` <mark style="color:blue;">`u-bg-primary`</mark> <mark style="color:blue;">`u-text-uppercase`</mark> `is-bold`
* `blog-post` <mark style="color:blue;">`u-bg-primary`</mark> `is-darker` `is-first`&#x20;

> 建立一個有**描述性名稱**的**組合類別**會好得多，例如 `is-featured`。
>
> 例如：`blog-post` <mark style="color:blue;">`u-bg-primary`</mark> `is-darker` `is-first`&#x20;
>
> 你應該改成這樣：`blog-post` <mark style="color:blue;">`u-bg-primary`</mark> `is-featured` \
> 或是：`blog-post` `is-featured` :100:

{% hint style="warning" %}
修改「根」工具類別會影響所有使用它的實例。例如，更新 <mark style="color:blue;">`u-bg-primary`</mark> 工具類別的樣式，也會套用到 `blog-post` <mark style="color:blue;">`u-bg-primary`</mark>。

但是，修改 `blog-post` <mark style="color:blue;">`u-bg-primary`</mark> 只會在這個組合上疊加樣式，不會影響工具類別本身。

所以，雖然技術上可行，有些人甚至覺得這很強大，但_相信我們_，這會造成混淆，讓網站隨著時間越來越難維護。
{% endhint %}



#### 親自動手試試！

想了解 Webflow 如何處理組合類別與工具類別的堆疊，最好在 Webflow Designer 中親自體驗。前往 S2 Framework Cloneable 的[唯讀預覽](https://s2-framework.webflow.io/?_gl=1*1knufmz*_ga*MTEzMjA1NzgwNy4xNzM4MTQwODU2*_ga_PX2FCCPV82*MTczODg5MjgzMi40NS4xLjE3Mzg4OTI4MzcuNTUuMC4xNTc5Mjg2NzM5#preview)試試看。
