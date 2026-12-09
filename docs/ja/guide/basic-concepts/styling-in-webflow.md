---
icon: brackets-curly
---

# Webflow でのスタイリング

## 基本コンセプト

以下の基本コンセプトを理解することは、Webflow プロジェクトの構築とカスタマイズに欠かせません。

<table data-column-title-hidden data-view="cards"><thead><tr><th>Concepts</th><th>Description</th><th data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>HTML タグと Webflow 要素のクラス</strong></td><td><p>HTML タグは基本的な構成要素です。</p><p>Webflow 要素は、Container、Grid、Button など、Webflow にあらかじめ用意された要素です。</p></td><td></td></tr><tr><td><strong>エレメントクラス（Element Classes）</strong></td><td>カスタムのエレメントクラス（ベースクラス）を使うと、特定の要素に独自のスタイルを作成できます。</td><td></td></tr><tr><td><strong>コンボクラス（Combo Classes）</strong></td><td>コンボクラスは、既存クラスの修飾クラスやバリエーションです。新しいエレメントクラスを作らずに、特定のインスタンスだけスタイルを調整できます。すべて <code>is-</code> で始まります。</td><td></td></tr><tr><td><strong>属性（Attributes）</strong></td><td><a href="https://university.webflow.com/lesson/custom-attributes">属性</a>は「クラス」ではありませんが、CSS を使ってプリセットのようにスタイルを適用できます。<strong>S2 Attributes</strong> を使えば、新しいクラスを作らずに要素へ追加のスタイルや機能を簡単に適用でき、作業がはかどります。</td><td></td></tr><tr><td><strong>ユーティリティクラス（Utility Classes）</strong></td><td>ユーティリティクラスは、特定のスタイルや機能を適用できる定義済みのクラスです。デザイン作業を効率化します。すべて <code>u-</code> で始まります。</td><td></td></tr></tbody></table>

## S2 Attributes はいつ使う？

* **1 か所だけ**、または**一度きり**の目的で要素にスタイルや機能を適用したいとき。
* ほとんど再利用されない新しいコンボクラスを作りたくないとき。
* 要素に付いている既存のコンボクラスがすでに複雑で、混乱を招きそうなとき。

自分の創造性に集中し、Webflow の柔軟性を活かしましょう。覚えていて、きちんと理解している属性を使えば大丈夫。プレッシャーは不要です！

**S2 Attributes** についてはこちらのセクションで学べます：

{% content-ref url="../s2-attributes.md" %}
[s2-attributes.md](../s2-attributes.md)
{% endcontent-ref %}

## スタイリングのガイド

クラス、属性、ユーティリティクラスのどれを使うか迷ったら、次の順番で考えると最適なスタイリングの判断ができます：

{% stepper %}
{% step %}
### フレームワークのクラス

S2 Framework にある既存の**エレメントクラス**と**コンボクラス**を使います。
{% endstep %}

{% step %}
### 自分のクラス

自分で**クラス**を作成して使います。
{% endstep %}

{% step %}
### S2 Attributes（任意）

理解していて、すぐに思い出せる **S2 Attributes** を使います。
{% endstep %}

{% step %}
### ユーティリティクラス

フレームワークの**ユーティリティクラス**。
{% endstep %}
{% endstepper %}

## スタイリング用に新しい属性を作るべき？

短く答えると、できるだけ避けてください。

属性は強力なツールです。**しかし、属性は Webflow のどのパネルでも直接検索できません。名前を変更したくなっても、すべてのインスタンスを素早く更新する方法がありません。**

**属性ですべてのスタイリングのニーズを満たすことはできません。** よく計画されていない属性をたくさん用意すると、簡単に混乱を招きます。私たちは CSS を作り直したいわけでも、Tailwind のような CSS ユーティリティフレームワークを作りたいわけでもありません。

そのため、**上記の**ガイドに従い、フレームワーク公式の **S2 Attributes** を使い続けることをおすすめします。

どうしても新しいカスタム属性を作りたい場合は、<mark style="color:green;">**Global Code**</mark> コンポーネント内に埋め込まれた `Custom Attributes` コードに追加してください。

[naming-custom-attributes.md](../naming-strategies/naming-custom-attributes.md "mention")
