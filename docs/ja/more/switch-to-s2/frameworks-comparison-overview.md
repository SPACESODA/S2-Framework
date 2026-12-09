---
icon: face-thinking
layout:
  width: default
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# フレームワーク比較

このページでは、S2、Client-First、MAST、Saddle Framework の主な違いと共通点を整理し、乗り換えるべきかどうかの判断材料を提供します。

主なフレームワークの簡単な紹介：

<details>

<summary><mark style="color:purple;"><strong>Client-First</strong></mark> について</summary>

Client-First は Finsweet が開発した優れたガイドライン（フレームワーク）で、Webflow のデザインと開発向けに作られた最も初期のものの 1 つです。\
クラスの命名と構造に焦点を当てたガイドラインと戦略のセットで、Bootstrap や BEM（Block, Element, Modifier）などの手法に着想を得つつ、Webflow のビジュアルでモジュール式な性質に合わせて作られています。\
Client-First は優れた包括的な戦略のセットで、利用できるフレームワークの中でも最高のものの 1 つです。Web 開発のベストプラクティスを広め、レスポンシブでアクセシブルなサイトを体系的に構築する方法を推進しています。Client-First のドキュメントにある [Semantic HTML tags](https://finsweet.com/client-first/docs/semantic-html-tags) と [Accessibility](https://finsweet.com/client-first/docs/accessibility) のセクションは特に注目に値します。ぜひ読んでみてください。

</details>

<details>

<summary><mark style="color:orange;"><strong>MAST</strong></mark> について</summary>

MAST は、Webflow 向けの軽量で開発者ファーストの CSS フレームワークです。Webflow コミュニティの内外で実績のあるフロントエンド開発の手法を使っています。

</details>

<details>

<summary><mark style="color:blue;"><strong>Saddle Framework</strong></mark> について</summary>

Saddle Framework は、開発者ファーストでクライアント重視の Webflow フレームワークです。再利用性と実用性を最大化し、どの編集者でもページや要素にコンポーネントや属性を加えるだけで、手軽に機能を拡張できることを目指していました。

</details>



## 1. 考え方と構造

**S2 Framework**

S2 は、シンプルでわかりやすい構造を重視しています。過剰に準備したり、複雑すぎる構造を作ったりする必要はありません。不要なネストや過剰な div の入れ子は避けましょう。

S2 Framework 自体を作るときは、私たちは自分たちのルールを厳格に守っています。しかし、あなたがサイトを構築するときは、Webflow の柔軟性を活かすことをおすすめします。

<mark style="color:purple;">**Client-First**</mark>

Client-First は通常、自らをフレームワークではなく「ガイドライン」と呼んでいます。プロジェクト間の一貫性を保つため、より厳格にルールを守ることを勧めています。

CF では、深くネストした構造になりがちです。その理由の一部は、彼らが考案した CSS の「フォルダ」という概念にあり、また一部は「柔軟性」のために早い段階から準備しておくためです。

<mark style="color:orange;">**MAST**</mark>

MAST は S2 と似た考え方を持っています。Webflow の力と柔軟性を活かすという点です。

<mark style="color:blue;">**Saddle Framework**</mark>

あまり言及されていませんが、MAST に近いと考えられます。



## 2. 学習コスト

**S2 Framework**

S2 は、誰でも始めやすく、プロや開発者にとっては柔軟であるように設計されています。ガイドラインは短く、わかりやすくなっています。

Webflow を活用することで、誰でも数時間の学習と実際の操作で S2 を効果的に使い始められるようにしたいと考えています。経験豊富なユーザーは、さらに深く掘り下げ、カスタムコードと組み合わせてフレームワークを自在に使えます。

[S2 Attributes](../../guide/s2-attributes.md) は多少覚える必要がありますが、使うかどうかは完全に任意です。**すぐに思い出せて理解できるものだけを使ってください。** S2 Attributes のライブラリは小さいので、すぐに使いこなせるようになります。

<mark style="color:purple;">**Client-First**</mark>

Client-First は一般的に、特にユーティリティクラスについて覚えることが多く、スタイルガイドを頻繁に見返すことになります。他のガイドラインと合わせると、私たちの経験では学習コストが高くなります。

<mark style="color:orange;">**MAST**</mark>**&#x20;&&#x20;**<mark style="color:blue;">**Saddle Framework**</mark>

どちらも簡単ですが、MAST のほうがユーティリティクラスが多いようです。



## 3. クラスの命名規則

**S2 Framework**

S2 には明快でシンプルなクラスの命名規則があります。コンボクラスには `is-`、ユーティリティクラスには `u-` を使います。さらに、`-` と `_` をいつ使うかについても、わかりやすいルールがあります。

例：`hero-banner_inner-wrapper`\
1\. ほとんどの場合、自然な英語を使う。\
2\. 同じコンテキストの単語は `-` で区切る。\
3\. **異なるコンテキスト**や**子要素**の単語は `_` で区切る。\
とてもシンプルです！[クラスの命名](../../guide/naming-strategies/class-naming.md)のセクションをご覧ください。

S2 には、少数の略語も含まれています。

<mark style="color:purple;">**Client-First**</mark>

Client-First はコンボクラスに `is-` を使います。ユーティリティクラスには接頭辞を使わないため、時間が経つにつれてとても紛らわしくなることがあります。

Client-First における `-` と `_` の使い方はやや曖昧です。その「フォルダ」の概念を視覚化するには、Finsweet の Chrome 拡張機能に頼る必要があります。

Client-First は、よく使われる用語も含めてすべて完全な単語を使うため、クラス名が長くなります。これはフォルダの概念によるところもあり、デザインの複雑さが増して、デザイナーの負担が大きくなり、ルールに従いにくくなります。

参考：\
[https://finsweet.com/client-first/docs/classes-strategy-1](https://finsweet.com/client-first/docs/classes-strategy-1)\
[https://finsweet.com/client-first/docs/classes-strategy-2](https://finsweet.com/client-first/docs/classes-strategy-2)

<mark style="color:orange;">**MAST**</mark>**&#x20;&&#x20;**<mark style="color:blue;">**Saddle Framework**</mark>

S2 のクラス命名ルールは、これらから発展したものです。ですから、基本的な考え方は同じです。S2 では、`-` と `_` の使い方を[明確に](../../guide/naming-strategies/class-naming.md#id-02.-dash-or-underscore)定義しています。S2 の略語も少し異なります。



## 4. その他の命名規則

変数、コンポーネント、インタラクションなど、その他の命名規則については、どのフレームワークもおおむね似ています。違いはそれほど気にする必要はありません。



## 5. ユーティリティクラスの使い方

**S2 Framework**

S2 は[ユーティリティクラスを賢く使う](../../guide/basic-concepts/utility-classes.md)ことを勧めており、独自のカスタムクラスを作ったり [S2 Attributes](../../guide/s2-attributes.md) を活用したりしてスタイリングすることを推奨しています。

S2 には、よく設計されたユーティリティクラスのセットが含まれています。スタイリングの判断の指針として、S2 はより良い選択のためのシンプルな優先順位を示しています：

フレームワークのクラス **→** 自分のカスタムクラス **→** S2 Attributes（任意） **→** ユーティリティクラス

<mark style="color:purple;">**Client-First**</mark>

Client-First はユーティリティクラスの力を推奨しています。しかし、次のような問題につながることがあります：\
\- ユーティリティクラスを区別する `u-` 接頭辞がないことによる混乱。\
\- ユーティリティクラスの誤った重ね掛け。\
\- ルートのユーティリティクラスに意図せずスタイルが付いたり、削除されたりする。

たとえば、`position: absolute` というスタイルを適用するために `position-absolute` というユーティリティクラスは必要ありません。私たちは、直接スタイルを付けたほうが早いほど単純なユーティリティクラスは作らないようにしています。

<mark style="color:orange;">**MAST**</mark>**&#x20;&&#x20;**<mark style="color:blue;">**Saddle Framework**</mark>

特定のガイドラインはありません。Saddle Framework のユーティリティクラスはずっとシンプルです。
