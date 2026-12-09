---
icon: square-code
---

# Global Code

## <mark style="color:green;">Global Code</mark> コンポーネント

<mark style="color:green;">**Global Code**</mark> **コンポーネント**内のカスタムコードにより、公開サイトだけでなく、編集中のキャンバスにもスタイルが適用されます。

<mark style="color:green;">**Global Code**</mark> **コンポーネント**の全体構造を見てみましょう：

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
> > > <mark style="color:blue;">**`code_ph-icons`**</mark> ... デフォルトで有効
> > >
> > > <mark style="color:blue;">**`code_fa-icons`**</mark> ... デフォルトで有効
> > >
> > > <mark style="color:blue;">**`code_bx-icons`**</mark>
> > >
> > > <mark style="color:blue;">**`code_lni-icons`**</mark>

Global Code コンポーネント内のカスタム CSS はモジュール式になっているので、すべてを簡単に管理できます。各モジュールはプラグインのように動作し、プロジェクトに不要な部分はどれでも削除できます。

* <mark style="color:blue;">**`Base Setup`**</mark>：コアとなるスタイル設定とリセット。
* <mark style="color:blue;">**`S2 Attributes & Colors`**</mark>：**S2 Attributes** は、作業をスピードアップするための、あらかじめ定義された属性の軽量ライブラリです。**Colors & Palettes** は、フレームワークの Colors と Palettes の変数を属性として使えるようにします。
* <mark style="color:blue;">**`CSS Animations`**</mark>：基本的ながら便利な CSS アニメーション属性のセット。
* <mark style="color:blue;">**`Custom Styles`**</mark>：機能強化と S2 Framework の一部機能のための、グローバルなカスタムスタイル。
* <mark style="color:blue;">**`Custom Attributes`**</mark>：必要に応じて設定できる、基本的なグローバルカスタム属性。



## ページ固有の CSS

ページ固有のカスタムスタイルは、`css_page` のコード埋め込み（Code Embed）内に記述します。

> <mark style="color:blue;">**`css_page`**</mark>\
> `/* styles specific to a page */`

Webflow のブレークポイントを使ったメディアクエリのテンプレートです。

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
