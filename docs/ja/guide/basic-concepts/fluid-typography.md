---
description: >-
  Fluid Typography（または Fluid Responsive）とは、ブレークポイントで切り替わるだけでなく、画面幅に合わせてフォントサイズがなめらかに変化するという考え方です。
icon: dolphin
---

# Fluid Typography

S2 Framework は、モダンな **Fluid Type Scale** の考え方を採用しています。これは **Fluid Typography** と **Type Scale**（タイプスケール）を組み合わせたものです。両方の利点を活かすため、オープンソースの [**Fluid Type Scale Calculator**](https://www.fluid-type-scale.com) を使って、必要な `clamp()` の値をすべて手軽に生成しています。

Webflow の [Advanced Variable with Function](https://webflow.com/updates/function-variables) 機能のおかげで、**Fluid Type Scale** の値は **Variables パネル**でまとめて管理されています。すべて 1 か所にあるので、とても簡単に確認・更新できます。

変数やクラスごとに必要なのは、ベースとなる `clamp()` の値 1 つだけです。そのため管理がとても楽になります。基本的な考え方さえ理解すれば、調整もかなり簡単です。

{% hint style="warning" %}
**S2 Cloneable にデフォルトで用意されている全体のフォントサイズに満足していて、今は変更する必要がなければ、この章は読み飛ばしてもかまいません。**
{% endhint %}



## コンセプト

**流動的（fluid）**な挙動は、font-size プロパティで `clamp()` 関数を使うことで実現しています。これにより、テキストがビューポートに合わせて動的に拡大縮小します。さらに**タイプスケール**の比率を適用することで、当て推量なしに、どの画面サイズでもなめらかで調和のとれたタイポグラフィを保てます。

下の図を見てみましょう：

<figure><img src="../../.gitbook/assets/social-fluid-type-scale-explainer@2x.png" alt="Fluid Type Scale のコンセプト" width="563"><figcaption><p>Fluid Type Scale のコンセプト</p></figcaption></figure>

上の図は、[2 ステップ](https://www.fluid-type-scale.com/calculate?minFontSize=32\&minWidth=360\&minRatio=1.25\&maxFontSize=64\&maxWidth=1280\&maxRatio=1.5\&steps=base%2C+lg\&baseStep=base\&prefix=_text---hero-title-\&useContainerWidth=false\&includeFallbacks=false\&useRems=true\&remValue=16\&decimals=3\&previewFont=Playwrite+NZ\&previewText=Almost+before+we+knew+it%2C+we+had+left+the+ground\&previewWidth=1280)の Fluid Type Scale の例で、基本的な考え方を説明しています：

```css
/* CSS generated in this example */
--_text---hero-title--base: clamp(2.5rem, 6.087vi + 1.13rem, 6rem);
--_text---hero-title--lg: clamp(3.125rem, 10.217vi + 0.826rem, 9rem);
```

もう 1 つの例：シンプルな[シングルステップ構成](https://www.fluid-type-scale.com/calculate?minFontSize=32\&minWidth=360\&minRatio=1\&maxFontSize=64\&maxWidth=1280\&maxRatio=2\&steps=base\&baseStep=base\&prefix=_text---example-\&useContainerWidth=false\&includeFallbacks=false\&useRems=true\&remValue=16\&decimals=3\&previewFont=Marmelad\&previewText=Almost+before+we+knew+it%2C+we+had+left+the+ground\&previewWidth=1280)です。特定のクラスや変数に Fluid Typography を適用したい場合に便利です。



🤩 この基本を押さえたうえで、デフォルトの設定を見ていきましょう。



## テキスト

S2 Framework では、Body タグとテキストクラスに Fluid Type Scale を適用しています：

**`text-sm`**, **`text-xs`**, **`text-2xs`**, **`text-3xs`**, \
<mark style="color:purple;">**`Body`**</mark> = **`text-base`**, \
**`text-lg`**, **`text-xl`**, **`text-2xl`**, **`text-3xl`**

まずは、スケールの大きい側のデフォルト構成を見てみましょう：

**`text-base`**, **`text-lg`**, **`text-xl`**, **`text-2xl`**, **`text-3xl`**

<mark style="color:blue;">✦</mark> [私たちの構成を見る](https://www.fluid-type-scale.com/calculate?minFontSize=16\&minWidth=360\&minRatio=1.057475\&maxFontSize=18\&maxWidth=1280\&maxRatio=1.15475\&steps=base%2Clg%2Cxl%2C2xl%2C3xl\&baseStep=base\&prefix=_text---font-size-\&useContainerWidth=false\&includeFallbacks=false\&useRems=true\&remValue=16\&decimals=3\&previewFont=Inter\&previewText=Almost+before+we+knew+it%2C+we+had+left+the+ground\&previewWidth=1280)

| 主なポイント：       |                                          |
| ------------------ | ---------------------------------------- |
| `base` の最小値     | base の最小値は 1rem（16px）にしたい         |
| `base` の最大値     | base の最大値は 1.125rem（18px）にしたい     |
| `xl` の最大値       | 1.5rem（ちょうどよいサイズ）                 |
| `3xl` の最小値      | 1.25rem                                  |
| `3xl` の最大値      | 2rem                                     |

得られる流動的な値は次のとおりです：

```
--_text---font-size--base: clamp(1rem, 0.217vi + 0.951rem, 1.125rem);
--_text---font-size--lg: clamp(1.057rem, 0.42vi + 0.963rem, 1.299rem);
--_text---font-size--xl: clamp(1.118rem, 0.664vi + 0.969rem, 1.5rem);
--_text---font-size--2xl: clamp(1.183rem, 0.956vi + 0.967rem, 1.732rem);
--_text---font-size--3xl: clamp(1.25rem, 1.304vi + 0.957rem, 2rem);
```

次は小さいサイズです！

**`text-sm`**, **`text-xs`**, **`text-2xs`**, **`text-3xs`**

小さいサイズも手順は同じで、ベースフォントサイズの最小値と最大値は変えません。（今回はサイズがかなり小さいので、`xs` を基準ステップにすると望む結果が得やすくなります。）

<mark style="color:blue;">✦</mark> [私たちの構成を見る](https://www.fluid-type-scale.com/calculate?minFontSize=13\&minWidth=360\&minRatio=1.1095\&maxFontSize=14\&maxWidth=1280\&maxRatio=1.13375\&steps=3xs%2C2xs%2Cxs%2Csm%2Cbase\&baseStep=xs\&prefix=_text---font-size-\&useContainerWidth=false\&includeFallbacks=false\&useRems=true\&remValue=16\&decimals=3\&previewFont=Inter\&previewText=Almost+before+we+knew+it%2C+we+had+left+the+ground\&previewWidth=1280)

| 主なポイント：         |                                 |
| -------------------- | ------------------------------- |
| `xs` を基準にする      | 小さい方向へのスケールを設定しやすい   |
| `base`               | 同じ値                           |
| `xs` の最大値         | 0.875rem（14px）                 |
| `3xs` の最小値        | 無理のないサイズに収める             |

得られる値は次のとおりです：

```
--_text---font-size--3xs: clamp(0.66rem, 0.036vi + 0.652rem, 0.681rem);
--_text---font-size--2xs: clamp(0.732rem, 0.069vi + 0.717rem, 0.772rem);
--_text---font-size--xs: clamp(0.813rem, 0.109vi + 0.788rem, 0.875rem);
--_text---font-size--sm: clamp(0.901rem, 0.158vi + 0.866rem, 0.992rem);
--_text---font-size--base: clamp(1rem, 0.217vi + 0.951rem, 1.125rem);
```

<details>

<summary>もっと大きく縮小したい場合は？</summary>

参考に 2 つの例を紹介します：

<mark style="color:blue;">✦</mark> [別の構成：小さい画面でより縮小する](https://www.fluid-type-scale.com/calculate?minFontSize=12.5\&minWidth=360\&minRatio=1.13125\&maxFontSize=14\&maxWidth=1280\&maxRatio=1.13375\&steps=3xs%2C2xs%2Cxs%2Csm%2Cbase\&baseStep=xs\&prefix=_text---font-size-\&useContainerWidth=false\&includeFallbacks=false\&useRems=true\&remValue=16\&decimals=3\&previewFont=Inter\&previewText=Almost+before+we+knew+it%2C+we+had+left+the+ground\&previewWidth=1280)

<mark style="color:blue;">✦</mark> [別の構成：さらに縮小する](https://www.fluid-type-scale.com/calculate?minFontSize=12\&minWidth=360\&minRatio=1.1545\&maxFontSize=13\&maxWidth=1280\&maxRatio=1.1765\&steps=3xs%2C2xs%2Cxs%2Csm%2Cbase\&baseStep=xs\&prefix=_text---font-size-\&useContainerWidth=false\&includeFallbacks=false\&useRems=true\&remValue=16\&decimals=3\&previewFont=Inter\&previewText=Almost+before+we+knew+it%2C+we+had+left+the+ground\&previewWidth=1280)

</details>



## 見出し

Fluid Type Scale は、見出しタグと見出しクラスにも適用されています：

<mark style="color:purple;">**`Heading 1`**</mark> 〜 <mark style="color:purple;">**`Heading 6`**</mark>、そして **`h1`** 〜 **`h6`**

これまでと同様に、**Fluid Type Scale Calculator** を使えば、見出しの流動的な値も手軽に生成できます。S2 では `h6` を基準ステップとし、<mark style="color:purple;">`Body`</mark> のフォントサイズと同じにしています。

<mark style="color:blue;">✦</mark> [私たちの構成を見る](https://www.fluid-type-scale.com/calculate?minFontSize=16\&minWidth=360\&minRatio=1.24577245\&maxFontSize=18\&maxWidth=1280\&maxRatio=1.347625\&steps=h6%2Ch5%2Ch4%2Ch3%2Ch2%2Ch1\&baseStep=h6\&prefix=_text---heading-\&useContainerWidth=false\&includeFallbacks=false\&useRems=true\&remValue=16\&decimals=3\&previewFont=Inter\&previewText=Almost+before+we+knew+it%2C+we+had+left+the+ground\&previewWidth=1280)

| 主なポイント：    |      |
| --------------- | ---- |
| `h1` の最小値    | 3rem |
| `h1` の最大値    | 5rem |

得られる値は次のとおりです：

```
--_text---heading--h6: clamp(1rem, 0.217vi + 0.951rem, 1.125rem);
--_text---heading--h5: clamp(1.246rem, 0.47vi + 1.14rem, 1.516rem);
--_text---heading--h4: clamp(1.552rem, 0.854vi + 1.36rem, 2.043rem);
--_text---heading--h3: clamp(1.933rem, 1.426vi + 1.613rem, 2.753rem);
--_text---heading--h2: clamp(2.409rem, 2.264vi + 1.899rem, 3.71rem);
--_text---heading--h1: clamp(3rem, 3.478vi + 2.218rem, 5rem);
```

**`h7`** と **`h8`** について：

もっと小さい見出しが必要なこともあります。そんなときに使うのが `h7` と `h8` です。これらは小さい見出しのスタイル用に独自に作ったクラスです。サイズが小さすぎて流動的なスケールの恩恵がほとんどないため、シンプルさを優先して通常の固定フォントサイズを使っています。



## Sup と Sub

<mark style="color:purple;">**`sup`**</mark>, <mark style="color:purple;">**`sub`**</mark>

S2 では、`sup`（上付き文字）と `sub`（下付き文字）要素にも流動的なフォントスタイルを適用しています。

S2 Framework 用に **Fluid Sup / Sub CSS Generator** を用意しました。[Lorenz Woehr](https://css-tricks.com/fluid-superscripts-and-subscripts/) 氏が作成したツールをもとに改良したものです。

<mark style="color:blue;">✦</mark> [Fluid Sup / Sub CSS Generator](https://codepen.io/realanthonyc/pen/emOXEMz)

生成された値は Webflow Designer で <mark style="color:purple;">**`sup`**</mark> と <mark style="color:purple;">**`sub`**</mark> タグに適用されており、フォントサイズに対して正しく拡大縮小し、適切な位置を保ちます。

{% hint style="info" %}
通常、<mark style="color:purple;">`sup`</mark> と <mark style="color:purple;">`sub`</mark> の値を調整する必要はありません。S2 のデフォルト設定は、タイポグラフィの設定にかかわらず、どんなフォントサイズでもきれいに拡大縮小します。
{% endhint %}



## 設定をプレビューする

**Fluid Type Scale Calculator** のプレビューセクション（下にスクロールしてください）で、各ブレークポイントでの値を確認できます。Webflow のブレークポイントは 1280px、991px、767px、479px です。

<figure><img src="../../.gitbook/assets/Screenshot 2025-04-24 18.26.53.png" alt=""><figcaption><p>Font Size 変数の値を取得する方法を示すスクリーンショット</p></figcaption></figure>



## まとめ

S2 では、変数を通じて次のクラスに流動的な値が適用されています。編集もとても簡単です！

* <mark style="color:purple;">**`Body`**</mark>, **`text-base`**
* **`text-sm`**, **`text-xs`**, **`text-2xs`**, **`text-3xs`**
* **`text-lg`**, **`text-xl`**, **`text-2xl`**, **`text-3xl`**
* <mark style="color:purple;">**`Heading 1`**</mark> \~ <mark style="color:purple;">**`Heading 6`**</mark>
* **`h1`** \~ **`h6`**
* <mark style="color:purple;">**`sup`**</mark>, <mark style="color:purple;">**`sub`**</mark>



## **よくある質問**

<details>

<summary>自分のデザインに合わせて <code>clamp()</code> の値をカスタマイズするには？</summary>

まずは私たちの構成のどれかを開いてみてください。

ほとんどの場合、**Fluid Type Scale Calculator** で更新する必要があるのは、ベースフォントサイズの**最小値**と**最大値**だけです。それで新しい `clamp()` の値一式が生成されます。

ツールで好みのフォントを選び、設定をプレビューして確認しましょう。

そのうえで、カスタムの `clamp()` の値を Webflow Designer の font-size に直接適用します。

</details>

<details>

<summary>全体のフォントサイズを大きくするには？</summary>

S2 のデフォルトのタイプスケールと設定に満足しているなら、全体的に大きな流動フォントサイズの値を手軽に得られます。次の手順に従ってください：

1. 私たちの構成リンクから **Fluid Type Scale Calculator** を開きます。
2. **Maximum (Desktop)** の **Base font size** を、たとえば 22px や 24px に変更します。
3. **Minimum (Mobile)** の **Base font size** を、たとえば 18px に変更します。

</details>

<details>

<summary>とても小さいデバイス向けにフォントサイズを縮小するには？</summary>

カスタム CSS を使えば、iPhone SE より小さいデバイス（319px 以下）でフォントを縮小できます。[こちらの構成](https://www.fluid-type-scale.com/calculate?minFontSize=14\&minWidth=240\&minRatio=1\&maxFontSize=16\&maxWidth=319\&maxRatio=2\&steps=body\&baseStep=body\&prefix=-\&useContainerWidth=false\&includeFallbacks=false\&useRems=true\&remValue=16\&decimals=3\&previewFont=Marmelad\&previewText=Almost+before+we+knew+it%2C+we+had+left+the+ground\&previewWidth=319)をもとにした例です。

{% code overflow="wrap" %}
```css
/* smaller font size on very small devices */
@media screen and (max-width:319px) { body { font-size: clamp(0.875rem, 2.532vi + 0.495rem, 1rem); } }
```
{% endcode %}

これは任意で、通常は必要ありません。フレームワークの Cloneable にはまだ含まれていません。

</details>





**参考資料：**

`clamp()` について：[https://developer.mozilla.org/en-US/docs/Web/CSS/clamp](https://developer.mozilla.org/en-US/docs/Web/CSS/clamp)

Fluid Typography：[https://css-tricks.com/snippets/css/fluid-typography/](https://css-tricks.com/snippets/css/fluid-typography/)

Simplified Fluid Typography：[https://css-tricks.com/simplified-fluid-typography/](https://css-tricks.com/simplified-fluid-typography/)

Fluid Superscripts and Subscripts：[https://css-tricks.com/fluid-superscripts-and-subscripts/](https://css-tricks.com/fluid-superscripts-and-subscripts/)
