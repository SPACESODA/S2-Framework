---
icon: square-code
---

# Global Code

## <mark style="color:green;">Global Code</mark> 元件

<mark style="color:green;">**Global Code**</mark> **元件**中的自訂程式碼，讓樣式不只套用在已發佈的網站上，也會套用在你的編輯畫布上。

來看看 <mark style="color:green;">**Global Code**</mark> **元件**的整體結構：

> <mark style="color:green;">**Global Code**</mark>
>
> <mark style="color:blue;">**`Base Setup`**</mark> <mark style="color:blue;">`css`</mark>
>
> <mark style="color:blue;">**`S2 Attributes & Colors`**</mark> <mark style="color:blue;">`css by CDN`</mark>
>
> <mark style="color:blue;">**`CSS Animations`**</mark> <mark style="color:blue;">`css`</mark>
>
> <mark style="color:blue;">**`Custom Styles`**</mark> <mark style="color:blue;">`css`</mark>
>
> <mark style="color:blue;">**`Custom Attributes`**</mark> <mark style="color:blue;">`css`</mark>
>
> > <mark style="color:green;">**Icon Libraries**</mark>
> >
> > > <mark style="color:blue;">**`code_ph-icons`**</mark> ... 預設啟用
> > >
> > > <mark style="color:blue;">**`code_fa-icons`**</mark> ... 預設啟用
> > >
> > > <mark style="color:blue;">**`code_bx-icons`**</mark>
> > >
> > > <mark style="color:blue;">**`code_lni-icons`**</mark>

Global Code 元件中的自訂 CSS 採用模組化設計，一切都很容易管理。每個模組都像外掛一樣運作，你可以移除任何對專案沒有用處的部分。

* <mark style="color:blue;">**`Base Setup`**</mark>：核心樣式設定與重設（Reset）。
* <mark style="color:blue;">**`S2 Attributes & Colors`**</mark>：**S2 Attributes** 是一套輕量的預定義屬性庫，幫你加快工作速度。**Colors & Palettes** 則把框架的 Colors 與 Palettes 變數當作屬性來使用。
* <mark style="color:blue;">**`CSS Animations`**</mark>：一組基本但實用的 CSS 動畫屬性。
* <mark style="color:blue;">**`Custom Styles`**</mark>：用於強化功能與部分 S2 Framework 功能的全域自訂樣式。
* <mark style="color:blue;">**`Custom Attributes`**</mark>：可依需要設定的基本全域自訂屬性。



## 頁面專用 CSS

頁面專用的自訂樣式，請放在 `css_page` 嵌入程式碼（Code Embed）中。

> <mark style="color:blue;">**`css_page`**</mark>\
> `/* styles specific to a page */`

以下是使用 Webflow 斷點的媒體查詢範本。

```css
/* media queries template */
/*
@media screen and (min-width: 1280px) {}
@media screen and (min-width: 1440px) {}
@media screen and (min-width: 1920px) {}
@media screen and (max-width: 991px) {}
@media screen and (max-width: 767px) {}
@media screen and (max-width: 479px) {}
*/
```
