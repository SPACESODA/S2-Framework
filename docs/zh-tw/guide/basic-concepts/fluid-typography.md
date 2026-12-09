---
description: >-
  流體字體排印（Fluid Typography，又稱 Fluid Responsive）是指字級隨螢幕寬度流暢變化，而不只是在斷點時切換。
icon: dolphin
---

# 流體字體排印

S2 Framework 採用現代的 **Fluid Type Scale** 概念——結合了**流體字體排印（Fluid Typography）**與**字級比例（Type Scale）**。為了同時發揮兩者的優點，我們使用開源的 [**Fluid Type Scale Calculator**](https://www.fluid-type-scale.com) 輕鬆產生所需的全部 `clamp()` 數值。

多虧了 Webflow 的 [Advanced Variable with Function](https://webflow.com/updates/function-variables) 功能，**Fluid Type Scale** 的數值都在 **Variables 面板**中管理——全部集中在一處，讓你非常容易檢視與更新。

每個變數或類別只需要一個基礎 `clamp()` 數值，管理起來超級簡單。一旦理解基本概念，調整起來就相當直接。

{% hint style="warning" %}
**如果你對 S2 Cloneable 預設的整體字級感到滿意，目前也不需要修改，可以跳過這一章。**
{% endhint %}



## 概念

**流體**效果是在 font-size 屬性中使用 `clamp()` 函式達成的，讓文字隨視窗（Viewport）動態縮放。再套用**字級比例**，就能在各種螢幕尺寸上維持流暢、和諧的字體排印，不必靠猜測。

來看看下面的圖：

<figure><img src="../../.gitbook/assets/social-fluid-type-scale-explainer@2x.png" alt="Fluid Type Scale 的概念" width="563"><figcaption><p>Fluid Type Scale 的概念</p></figcaption></figure>

上圖以一個[兩階](https://www.fluid-type-scale.com/calculate?minFontSize=32\&minWidth=360\&minRatio=1.25\&maxFontSize=64\&maxWidth=1280\&maxRatio=1.5\&steps=base%2C+lg\&baseStep=base\&prefix=_text---hero-title-\&useContainerWidth=false\&includeFallbacks=false\&useRems=true\&remValue=16\&decimals=3\&previewFont=Playwrite+NZ\&previewText=Almost+before+we+knew+it%2C+we+had+left+the+ground\&previewWidth=1280) Fluid Type Scale 範例說明基本概念：

```css
/* CSS generated in this example */
--_text---hero-title--base: clamp(2.5rem, 6.087vi + 1.13rem, 6rem);
--_text---hero-title--lg: clamp(3.125rem, 10.217vi + 0.826rem, 9rem);
```

再舉一個例子：簡單的[單階設定](https://www.fluid-type-scale.com/calculate?minFontSize=32\&minWidth=360\&minRatio=1\&maxFontSize=64\&maxWidth=1280\&maxRatio=2\&steps=base\&baseStep=base\&prefix=_text---example-\&useContainerWidth=false\&includeFallbacks=false\&useRems=true\&remValue=16\&decimals=3\&previewFont=Marmelad\&previewText=Almost+before+we+knew+it%2C+we+had+left+the+ground\&previewWidth=1280)。當你想為特定類別或變數套用流體字體排印時，這會很有幫助。



🤩 有了以上基礎知識，接下來看看我們的預設設定。



## 文字

S2 Framework 已將 Fluid Type Scale 套用到 Body 標籤與文字類別：

**`text-sm`**, **`text-xs`**, **`text-2xs`**, **`text-3xs`**, \
<mark style="color:purple;">**`Body`**</mark> = **`text-base`**, \
**`text-lg`**, **`text-xl`**, **`text-2xl`**, **`text-3xl`**

先來看比例中較大那一端的預設設定：

**`text-base`**, **`text-lg`**, **`text-xl`**, **`text-2xl`**, **`text-3xl`**

<mark style="color:blue;">✦</mark> [查看我們的設定](https://www.fluid-type-scale.com/calculate?minFontSize=16\&minWidth=360\&minRatio=1.057475\&maxFontSize=18\&maxWidth=1280\&maxRatio=1.15475\&steps=base%2Clg%2Cxl%2C2xl%2C3xl\&baseStep=base\&prefix=_text---font-size-\&useContainerWidth=false\&includeFallbacks=false\&useRems=true\&remValue=16\&decimals=3\&previewFont=Inter\&previewText=Almost+before+we+knew+it%2C+we+had+left+the+ground\&previewWidth=1280)

| 主要考量：        |                                    |
| --------------- | ---------------------------------- |
| `base` 的最小值   | base 最小值希望是 1rem（16px）        |
| `base` 的最大值   | base 最大值希望是 1.125rem（18px）    |
| `xl` 的最大值     | 1.5rem，這是合理的尺寸                |
| `3xl` 的最小值    | 1.25rem                            |
| `3xl` 的最大值    | 2rem                               |

得到的流體數值如下：

```
--_text---font-size--base: clamp(1rem, 0.217vi + 0.951rem, 1.125rem);
--_text---font-size--lg: clamp(1.057rem, 0.42vi + 0.963rem, 1.299rem);
--_text---font-size--xl: clamp(1.118rem, 0.664vi + 0.969rem, 1.5rem);
--_text---font-size--2xl: clamp(1.183rem, 0.956vi + 0.967rem, 1.732rem);
--_text---font-size--3xl: clamp(1.25rem, 1.304vi + 0.957rem, 2rem);
```

接著看較小的尺寸！

**`text-sm`**, **`text-xs`**, **`text-2xs`**, **`text-3xs`**

較小尺寸的流程相同，基礎字級的最小值與最大值保持不變。（這次因為尺寸相當小，用 `xs` 作為基準階會比較容易得到想要的結果。）

<mark style="color:blue;">✦</mark> [查看我們的設定](https://www.fluid-type-scale.com/calculate?minFontSize=13\&minWidth=360\&minRatio=1.1095\&maxFontSize=14\&maxWidth=1280\&maxRatio=1.13375\&steps=3xs%2C2xs%2Cxs%2Csm%2Cbase\&baseStep=xs\&prefix=_text---font-size-\&useContainerWidth=false\&includeFallbacks=false\&useRems=true\&remValue=16\&decimals=3\&previewFont=Inter\&previewText=Almost+before+we+knew+it%2C+we+had+left+the+ground\&previewWidth=1280)

| 主要考量：          |                       |
| ----------------- | --------------------- |
| 以 `xs` 作為基準    | 比較容易設定向下的比例    |
| `base`            | 相同數值               |
| `xs` 的最大值       | 0.875rem（14px）      |
| `3xs` 的最小值      | 維持在合理尺寸內        |

得到的結果如下：

```
--_text---font-size--3xs: clamp(0.66rem, 0.036vi + 0.652rem, 0.681rem);
--_text---font-size--2xs: clamp(0.732rem, 0.069vi + 0.717rem, 0.772rem);
--_text---font-size--xs: clamp(0.813rem, 0.109vi + 0.788rem, 0.875rem);
--_text---font-size--sm: clamp(0.901rem, 0.158vi + 0.866rem, 0.992rem);
--_text---font-size--base: clamp(1rem, 0.217vi + 0.951rem, 1.125rem);
```

<details>

<summary>想要更積極地縮小？</summary>

以下兩個例子供參考：

<mark style="color:blue;">✦</mark> [替代設定：在小螢幕上縮小更多](https://www.fluid-type-scale.com/calculate?minFontSize=12.5\&minWidth=360\&minRatio=1.13125\&maxFontSize=14\&maxWidth=1280\&maxRatio=1.13375\&steps=3xs%2C2xs%2Cxs%2Csm%2Cbase\&baseStep=xs\&prefix=_text---font-size-\&useContainerWidth=false\&includeFallbacks=false\&useRems=true\&remValue=16\&decimals=3\&previewFont=Inter\&previewText=Almost+before+we+knew+it%2C+we+had+left+the+ground\&previewWidth=1280)

<mark style="color:blue;">✦</mark> [替代設定：縮小得更多](https://www.fluid-type-scale.com/calculate?minFontSize=12\&minWidth=360\&minRatio=1.1545\&maxFontSize=13\&maxWidth=1280\&maxRatio=1.1765\&steps=3xs%2C2xs%2Cxs%2Csm%2Cbase\&baseStep=xs\&prefix=_text---font-size-\&useContainerWidth=false\&includeFallbacks=false\&useRems=true\&remValue=16\&decimals=3\&previewFont=Inter\&previewText=Almost+before+we+knew+it%2C+we+had+left+the+ground\&previewWidth=1280)

</details>



## 標題

Fluid Type Scale 也已套用到標題標籤與標題類別：

<mark style="color:purple;">**`Heading 1`**</mark> 到 <mark style="color:purple;">**`Heading 6`**</mark>，以及 **`h1`** 到 **`h6`**

和前面一樣，我們可以用 **Fluid Type Scale Calculator** 輕鬆產生標題的流體數值。在 S2 中，`h6` 作為基準階，與 <mark style="color:purple;">`Body`</mark> 的字級相同。

<mark style="color:blue;">✦</mark> [查看我們的設定](https://www.fluid-type-scale.com/calculate?minFontSize=16\&minWidth=360\&minRatio=1.24577245\&maxFontSize=18\&maxWidth=1280\&maxRatio=1.347625\&steps=h6%2Ch5%2Ch4%2Ch3%2Ch2%2Ch1\&baseStep=h6\&prefix=_text---heading-\&useContainerWidth=false\&includeFallbacks=false\&useRems=true\&remValue=16\&decimals=3\&previewFont=Inter\&previewText=Almost+before+we+knew+it%2C+we+had+left+the+ground\&previewWidth=1280)

| 重點：          |      |
| -------------- | ---- |
| `h1` 的最小值   | 3rem |
| `h1` 的最大值   | 5rem |

得到的結果如下：

```
--_text---heading--h6: clamp(1rem, 0.217vi + 0.951rem, 1.125rem);
--_text---heading--h5: clamp(1.246rem, 0.47vi + 1.14rem, 1.516rem);
--_text---heading--h4: clamp(1.552rem, 0.854vi + 1.36rem, 2.043rem);
--_text---heading--h3: clamp(1.933rem, 1.426vi + 1.613rem, 2.753rem);
--_text---heading--h2: clamp(2.409rem, 2.264vi + 1.899rem, 3.71rem);
--_text---heading--h1: clamp(3rem, 3.478vi + 2.218rem, 5rem);
```

關於 **`h7`** 與 **`h8`**：

有時你可能需要更小的標題——這時就輪到 `h7` 和 `h8` 上場。這些是為了設定較小標題樣式而另外建立的類別。由於它們的尺寸太小，流體縮放的效益不大，為了簡單起見，我們使用一般的固定字級。



## Sup 與 Sub

<mark style="color:purple;">**`sup`**</mark>, <mark style="color:purple;">**`sub`**</mark>

S2 也為 `sup`（上標）與 `sub`（下標）元素套用流體字體樣式。

我們為 S2 Framework 準備了 **Fluid Sup / Sub CSS Generator**，改編自 [Lorenz Woehr](https://css-tricks.com/fluid-superscripts-and-subscripts/) 製作的工具。

<mark style="color:blue;">✦</mark> [Fluid Sup / Sub CSS Generator](https://codepen.io/realanthonyc/pen/emOXEMz)

產生的數值已在 Webflow Designer 中套用到 <mark style="color:purple;">**`sup`**</mark> 與 <mark style="color:purple;">**`sub`**</mark> 標籤，讓它們能正確縮放，並相對於字級維持適當的位置。

{% hint style="info" %}
一般來說，你不需要調整 <mark style="color:purple;">`sup`</mark> 與 <mark style="color:purple;">`sub`</mark> 的數值——無論你的字體排印設定如何，S2 的預設設定都能完美配合各種字級縮放。
{% endhint %}



## 預覽你的設定

你可以在 **Fluid Type Scale Calculator** 的預覽區（請往下捲動）取得每個斷點的數值。Webflow 的斷點是：1280px、991px、767px 和 479px。

<figure><img src="../../.gitbook/assets/Screenshot 2025-04-24 18.26.53.png" alt=""><figcaption><p>示範如何取得 Font Size 變數數值的截圖</p></figcaption></figure>



## 總結

在 S2 中，流體數值已透過變數套用到以下類別。編輯起來超級簡單！

* <mark style="color:purple;">**`Body`**</mark>, **`text-base`**
* **`text-sm`**, **`text-xs`**, **`text-2xs`**, **`text-3xs`**
* **`text-lg`**, **`text-xl`**, **`text-2xl`**, **`text-3xl`**
* <mark style="color:purple;">**`Heading 1`**</mark> \~ <mark style="color:purple;">**`Heading 6`**</mark>
* **`h1`** \~ **`h6`**
* <mark style="color:purple;">**`sup`**</mark>, <mark style="color:purple;">**`sub`**</mark>



## **有問題嗎？**

<details>

<summary>如何依照我的設計自訂 <code>clamp()</code> 數值？</summary>

你可以先打開我們的其中一個設定。

在大多數情況下，你只需要在 **Fluid Type Scale Calculator** 中更新基礎字級的**最小值**和**最大值**，就能產生一組新的 `clamp()` 數值。

在工具中選擇你偏好的字型，預覽並確認你的設定。

接著，把你自訂的 `clamp()` 數值直接套用到 Webflow Designer 中的 font-size。

</details>

<details>

<summary>如何設定整體更大的字級？</summary>

如果你對 S2 預設的字級比例與設定感到滿意，可以輕鬆取得整體更大的流體字級數值。只要依照以下步驟：

1. 透過我們的設定連結打開 **Fluid Type Scale Calculator**。
2. 將 **Maximum (Desktop)** 的 **Base font size** 改成例如 22px 或 24px。
3. 將 **Minimum (Mobile)** 的 **Base font size** 改成例如 18px。

</details>

<details>

<summary>在非常小的裝置上縮小字級？</summary>

你可以用自訂 CSS，在比 iPhone SE 更小的裝置（319px 以下）上縮小字級。以下是根據[這個設定](https://www.fluid-type-scale.com/calculate?minFontSize=14\&minWidth=240\&minRatio=1\&maxFontSize=16\&maxWidth=319\&maxRatio=2\&steps=body\&baseStep=body\&prefix=-\&useContainerWidth=false\&includeFallbacks=false\&useRems=true\&remValue=16\&decimals=3\&previewFont=Marmelad\&previewText=Almost+before+we+knew+it%2C+we+had+left+the+ground\&previewWidth=319)的範例。

{% code overflow="wrap" %}
```css
/* smaller font size on very small devices */
@media screen and (max-width:319px) { body { font-size: clamp(0.875rem, 2.532vi + 0.495rem, 1rem); } }
```
{% endcode %}

這是可選的，通常也不需要。目前框架的 Cloneable 尚未包含這段程式碼。

</details>





**延伸閱讀：**

關於 `clamp()`：[https://developer.mozilla.org/en-US/docs/Web/CSS/clamp](https://developer.mozilla.org/en-US/docs/Web/CSS/clamp)

Fluid Typography：[https://css-tricks.com/snippets/css/fluid-typography/](https://css-tricks.com/snippets/css/fluid-typography/)

Simplified Fluid Typography：[https://css-tricks.com/simplified-fluid-typography/](https://css-tricks.com/simplified-fluid-typography/)

Fluid Superscripts and Subscripts：[https://css-tricks.com/fluid-superscripts-and-subscripts/](https://css-tricks.com/fluid-superscripts-and-subscripts/)
