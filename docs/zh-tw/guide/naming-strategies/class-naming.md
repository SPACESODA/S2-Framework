---
description: >-
  一致且經過深思熟慮的類別命名策略或規範，能幫助你更快建站，並隨著時間更有效率地維護網站。
icon: i-cursor
---

# 類別命名

在 Webflow 中，為類別命名也就是為元素命名。S2 建議的類別命名策略，經過仔細研究，並在大大小小的專案中實際驗證。它融合了 Tailwind CSS、MAST 和 Client-First 的優點，再針對 Webflow 簡化與優化。

{% hint style="warning" %}
**類別命名**是很重要的主題。請完整閱讀整個頁面。
{% endhint %}

## 目標

我們的類別命名目標是：讓類別名稱容易**閱讀**、容易**理解**、容易**搜尋**，而且**需要記的東西更少**。我們追求清晰，讓**任何人都能看懂**。

Webflow 非常靈活，可以輕鬆擴展。保持類別名稱簡潔、結構簡單——不要過度設計。

## 01. 小寫

類別名稱應該全部小寫，以確保一致性與可讀性。

## 02. 連字號或底線 <a href="#id-02.-dash-or-underscore" id="id-02.-dash-or-underscore"></a>

`-`（連字號）與 `_`（底線）的使用遵循以下規則：

* 用**連字號**分隔單字，就像一般英文一樣。
* 用**底線**表示**不同的情境**或**子元素**。

例如：

* 你可以把類別命名為 `cta-section_overlay-bg`。
* 帶有 `blog-card` 類別的元素，可以有一個帶 `blog-card_image` 類別的子元素。

以下是更多範例，幫助你熟悉這種做法：

| 使用連字號的範例：          | 使用底線的範例：                 |
| ----------------------- | ----------------------------- |
| `u-`                    | `main-nav_dropdown`           |
| `is-`                   | `slider_control-button`       |
| `main-header`           | `job-item_info`               |
| `job-title`             | `job-item_info-icon`          |
| `long-button-arrow`     | `footer_social-link`          |
| `is-last-row`           | `product_list-item`           |
| `author-title-xl`       | `sidebar_nav-item`            |

## 03. 組合類別與工具類別

所有組合類別都使用 `is-`。

S2 的組合類別不使用 **has-**、**with-**、**without-**、**no-**、**not-**、**non-** 或其他類似的前綴。如果需要表達 **has**、**with** 等意思，請將組合類別命名為 `is-has-`、`is-with-`。

在 S2 中，組合類別使用 `is-`。

工具類別使用 `u-`。

## 04. 字詞順序

基礎 CSS 類別的順序應該接近**一般英文的字詞順序**。例如：

`main-nav`

`featured-author-icon`

對於組合類別與工具類別，描述性的字詞通常放在主要關鍵字**之後**。這樣更容易辨識，也更有條理。

`item-block` `is-task`

`item-block` `is-task-xs`

`item-block` `is-task-expired`

數值或數量的描述通常寫在**最後**。例如：

`text-wrapper` `is-max-40rem`

## 05. 縮寫

除了以下縮寫之外，一律使用完整的單字：

* [詞彙表](class-naming.md#glossary)
* [Margin 與 Padding 簡寫](class-naming.md#margin-and-padding)
* [樣式變體](class-naming.md#id-06.-style-variants)（例如斷點、尺寸變體、顏色變體）

### 詞彙表 <a href="#glossary" id="glossary"></a>

:pushpin: **縮寫（第 1 組）：**

|                |              |               |          |
| -------------- | ------------ | ------------- | -------- |
| navigation     | `nav`        | horizontal    | `h`      |
| background     | `bg`         | vertical      | `v`      |
| column(s)      | `cols` `col` | decoration    | `deco`   |
| call-to-action | `cta`        | configuration | `config` |
| information    | `info`       | subsidiary    | `sub`    |
| alternative    | `alt`        | language      | `lang`   |
| minimum        | `min`        | reference(s)  | `ref`    |
| maximum        | `max`        | % (e.g. 20%)  | `20p`    |

### Margin 與 Padding <a href="#margin-and-padding" id="margin-and-padding"></a>

:pushpin: **縮寫（第 2 組）：**

以下是 **margin** 與 **padding** 的簡寫。

|                      |      |                       |      |
| -------------------- | ---- | --------------------- | ---- |
| margin-top           | `mt` | padding-top           | `pt` |
| margin-bottom        | `mb` | padding-bottom        | `pb` |
| margin-left          | `ml` | padding-left          | `pl` |
| margin-right         | `mr` | padding-right         | `pr` |
| margin-right & -left | `mx` | padding-right & -left | `px` |
| margin-top & -bottom | `my` | padding-top & -bottom | `py` |

{% hint style="info" %}
上述字母標記與 Tailwind CSS 的 padding 和 margin 工具類別慣例一致。數值部分，我們建議用單位標示實際數值，或用描述性的字詞。
{% endhint %}

範例：`-mb-0`、`-mx-auto`、`-my-1rem`、`-mb-tall`、`-mb-messages`

當四邊數值都相同時，可以這樣寫：\
`-m-0`、`-p-0`、`is-1rem`、`is-content-0`

有時候，當你覺得不需要區分 margin 或 padding，或想在設計上保留一些彈性時，也可以使用 `-top`、`-bottom`、`-left`、`-right` 或它們的組合，例如 `-top-bottom-lg`。

## 06. 樣式變體 <a href="#id-06.-style-variants" id="id-06.-style-variants"></a>

:pushpin: **縮寫（第 3 組）：**

### i. 斷點

<table data-full-width="true"><thead><tr><th></th><th>Large 3</th><th>Large 2</th><th>Large 1</th><th>Desktop</th><th>Tablet</th><th>Mobile Landscape</th><th>Mobile Portrait</th></tr></thead><tbody><tr><td><strong>px</strong></td><td>> 1920px</td><td>> 1440px</td><td>> 1280px</td><td>–</td><td>&#x3C; 991px</td><td>&#x3C; 767px</td><td>&#x3C; 478px</td></tr><tr><td><strong>類別命名</strong></td><td><code>-2xl</code><br><code>-at-2xl</code></td><td><code>-xl</code><br><code>-at-xl</code></td><td><code>-lg</code><br><code>-at-lg</code></td><td>– / <code>-base</code></td><td><code>-md</code><br><code>-at-md</code></td><td><code>-sm</code><br><code>-at-sm</code></td><td><code>-xs</code><br><code>-at-xs</code></td></tr><tr><td><strong>變數命名</strong></td><td>1920px</td><td>1440px</td><td>1280px</td><td>Base</td><td>Tablet</td><td>Landscape</td><td>Mobile</td></tr></tbody></table>

### ii. 尺寸變體

描述類別的尺寸變體時，請使用尺寸（與字體排印）的標準縮寫。

**`3xs`** ← **`2xs`** ← **`xs`** ← **`sm`** ← **`base`** → **`lg`** → **`xl`** → **`2xl`** → **`3xl`**

這種做法類似斷點（但沒有 **md**），與 Tailwind CSS 的慣例一致。避免使用 **s**、**m**、**l** 這類單一字母的縮寫。

{% hint style="info" %}
如果能取一個有目的、有描述性的名稱，命名類別時就**避免過度使用形容詞**來表示尺寸，例如 **large**、**larger**、**big**、**bigger**、**small**、**smaller**、**tall**、**huge**、**tiny** 和 **mini**。這些字詞容易造成混淆，時間一久也很難看出尺寸的層級。
{% endhint %}

### iii. 顏色變體

顏色變體的命名比較有彈性。不過為了更好的一致性，我們建議採用以下方式，由深到淺：

**Deeper** ← **Deep** ← **BASE** → **Light** → **Lighter**

|                   | Deeper    | Deep    | BASE | Light    | Lighter    |
| ----------------- | --------- | ------- | ---- | -------- | ---------- |
| **類別命名**        | `-deeper` | `-deep` | –    | `-light` | `-lighter` |
| **變數命名**        | Deeper    | Deep    | –    | Light    | Lighter    |

有時候，與深淺無關時：

|                   | Muted | Vibrant | Alternative |
| ----------------- | ----- | ------- | ----------- |
| **類別命名**        | `-mu` | `-vb`   | `-alt`      |
| **變數命名**        | Muted | Vibrant | Alt         |

## 07. 補充說明

為了讓命名規範保持一致，並更貼近標準 CSS，請遵循以下準則：

* 使用 **`width`** 和 **`height`**，而不是只用 **w** 或 **h**。
* 使用 **`button`**，而不是 **btn**。
* 使用 **`image`**，而不是 **img**。
* 使用 **`richtext`**，而不是 **rich-text**。
* 使用 **`textarea`**，而不是 **text-area**。
* 當意思或用途是「包裹容器（wrapper）」時，使用 **`wrapper`** 而不是 **wrap**。這是為了避免與 **`-wrap`** 和 **`-nowrap`** 屬性混淆。
* 使用 **`-wrapper`** 而不是 **\_wrapper**，因為它是單字語境的一部分，而且這類類別通常是父類別。
* **`sub`** 只在表示「**subsidiary（附屬）**」的意思時使用。提到 **`subtle`** 和 **`subscribe`** 時請使用完整單字。
* 整個專案的顏色名稱都使用 CSS 術語。例如使用 **`gray`** 而不是 **grey**，使用 **`color`** 而不是 **colour**。
* 除非變體多到很難一一命名，否則使用**描述性的字詞**永遠比 **-1**、**-2**、**-3**、**-a**、**-b**、**-c** 等更好。描述性的名稱能提升可讀性與清晰度。

## 08. 組合類別的堆疊

用組合類別來建立樣式變體，一直都是好做法。例如，盡量使用 `button` `is-lg`，而不是建立新的 `button-lg` 類別。

堆疊 3 個類別沒問題，上限是 4 個。**不要堆疊 5 個以上的類別。**

可以考慮把幾個組合類別合併成一個新的組合類別。例如：

❌ `button` `is-pill` `is-outline` `is-has-icon` `is-lg`

✅ `button` `is-pill` `is-outline-with-icon` `is-lg`

{% hint style="success" %}
**例外——為欄位版面堆疊類別**

例如：Desktop（base）上 4 欄、Tablet 上 6 欄、Landscape 上 3 欄、Mobile 上 2 欄，你會需要：

`col` `is-span-4` `is-span-6-md` `is-span-3-sm` `is-span-2-xs`
{% endhint %}
