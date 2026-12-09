---
description: >-
  一貫性があり、よく考えられたクラスの命名ルールは、構築をスピードアップし、長期的にサイトを効率よくメンテナンスするのに役立ちます。
icon: i-cursor
---

# クラスの命名

Webflow では、クラスに名前を付けることは、要素に名前を付けることでもあります。S2 が提案するクラスの命名ルールは、大小さまざまなプロジェクトで入念に研究され、実践の中で検証されてきたものです。Tailwind CSS、MAST、Client-First の優れたアイデアを取り入れ、Webflow 向けにシンプルに最適化しました。

{% hint style="warning" %}
**クラスの命名**は重要なテーマです。ページ全体を最後まで読んでください。
{% endhint %}

## 目標

クラス名の目標は、**読みやすく**、**理解しやすく**、**検索しやすく**、**覚えることが少ない**ことです。**誰でも理解できる**明快さを目指しています。

Webflow はとても柔軟で、簡単に規模を拡大できます。クラス名はすっきりと、構造はシンプルに保ちましょう。作り込みすぎは禁物です。

## 01. 小文字

一貫性と読みやすさのために、クラス名はすべて小文字にします。

## 02. ダッシュとアンダースコア <a href="#id-02.-dash-or-underscore" id="id-02.-dash-or-underscore"></a>

`-`（ダッシュ / ハイフン）と `_`（アンダースコア）は、次のルールで使い分けます：

* 単語の区切りには、普通の英語と同じように**ダッシュ**を使います。
* **異なるコンテキスト**や**子要素**には**アンダースコア**を使います。

例：

* クラスに `cta-section_overlay-bg` という名前を付けられます。
* `blog-card` クラスを持つ要素は、`blog-card_image` クラスの子要素を持つことができます。

この考え方に慣れるための例をさらに挙げます：

| ダッシュの使用例：          | アンダースコアの使用例：          |
| ----------------------- | ----------------------------- |
| `u-`                    | `main-nav_dropdown`           |
| `is-`                   | `slider_control-button`       |
| `main-header`           | `job-item_info`               |
| `job-title`             | `job-item_info-icon`          |
| `long-button-arrow`     | `footer_social-link`          |
| `is-last-row`           | `product_list-item`           |
| `author-title-xl`       | `sidebar_nav-item`            |

## 03. コンボクラスとユーティリティクラス

コンボクラスにはすべて `is-` を使います。

S2 では、コンボクラスに **has-**、**with-**、**without-**、**no-**、**not-**、**non-** などの接頭辞は使いません。**has** や **with** などの意味を表したい場合は、`is-has-`、`is-with-` のように名前を付けます。

S2 では、コンボクラスに `is-` を使います。

ユーティリティクラスには `u-` を使います。

## 04. 語順

ベースとなる CSS クラスは、**普通の英語の語順**に近い順番にします。例：

`main-nav`

`featured-author-icon`

コンボクラスとユーティリティクラスでは、説明的な語は通常、主要なキーワードの**後ろ**に置きます。そのほうが識別しやすく、整理しやすくなります。

`item-block` `is-task`

`item-block` `is-task-xs`

`item-block` `is-task-expired`

値や数量の説明は、通常**最後**に書きます。例：

`text-wrapper` `is-max-40rem`

## 05. 略語

次の略語以外は、常に完全な単語を使います：

* [用語集](class-naming.md#glossary)
* [Margin と Padding の略記](class-naming.md#margin-and-padding)
* [スタイルのバリエーション](class-naming.md#id-06.-style-variants)（ブレークポイント、サイズのバリエーション、カラーのバリエーションなど）

### 用語集 <a href="#glossary" id="glossary"></a>

:pushpin: **略語（グループ 1）：**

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

### Margin と Padding <a href="#margin-and-padding" id="margin-and-padding"></a>

:pushpin: **略語（グループ 2）：**

**margin** と **padding** の略記は次のとおりです。

|                      |      |                       |      |
| -------------------- | ---- | --------------------- | ---- |
| margin-top           | `mt` | padding-top           | `pt` |
| margin-bottom        | `mb` | padding-bottom        | `pb` |
| margin-left          | `ml` | padding-left          | `pl` |
| margin-right         | `mr` | padding-right         | `pr` |
| margin-right & -left | `mx` | padding-right & -left | `px` |
| margin-top & -bottom | `my` | padding-top & -bottom | `py` |

{% hint style="info" %}
上記の表記は、Tailwind CSS の padding と margin ユーティリティの慣例に合わせています。値の部分には、実際の値を単位付きで書くか、説明的な言葉で書くことをおすすめします。
{% endhint %}

例：`-mb-0`、`-mx-auto`、`-my-1rem`、`-mb-tall`、`-mb-messages`

すべての辺が同じ値の場合は、次のように書けます：\
`-m-0`、`-p-0`、`is-1rem`、`is-content-0`

margin と padding を区別する必要がないと思うときや、デザインに柔軟性を残したいときは、`-top`、`-bottom`、`-left`、`-right`、またはそれらを組み合わせた `-top-bottom-lg` などを使ってもかまいません。

## 06. スタイルのバリエーション <a href="#id-06.-style-variants" id="id-06.-style-variants"></a>

:pushpin: **略語（グループ 3）：**

### i. ブレークポイント

<table data-full-width="true"><thead><tr><th></th><th>Large 3</th><th>Large 2</th><th>Large 1</th><th>Desktop</th><th>Tablet</th><th>Mobile Landscape</th><th>Mobile Portrait</th></tr></thead><tbody><tr><td><strong>px</strong></td><td>> 1920px</td><td>> 1440px</td><td>> 1280px</td><td>–</td><td>&#x3C; 991px</td><td>&#x3C; 767px</td><td>&#x3C; 478px</td></tr><tr><td><strong>クラス名</strong></td><td><code>-2xl</code><br><code>-at-2xl</code></td><td><code>-xl</code><br><code>-at-xl</code></td><td><code>-lg</code><br><code>-at-lg</code></td><td>– / <code>-base</code></td><td><code>-md</code><br><code>-at-md</code></td><td><code>-sm</code><br><code>-at-sm</code></td><td><code>-xs</code><br><code>-at-xs</code></td></tr><tr><td><strong>変数名</strong></td><td>1920px</td><td>1440px</td><td>1280px</td><td>Base</td><td>Tablet</td><td>Landscape</td><td>Mobile</td></tr></tbody></table>

### ii. サイズのバリエーション

クラスのサイズのバリエーションを表すときは、サイズ（とタイポグラフィ）の標準的な略語を使います。

**`3xs`** ← **`2xs`** ← **`xs`** ← **`sm`** ← **`base`** → **`lg`** → **`xl`** → **`2xl`** → **`3xl`**

ブレークポイントと似た考え方です（ただし **md** はありません）。Tailwind CSS の慣例に合わせています。**s**、**m**、**l** のような 1 文字の略語は避けましょう。

{% hint style="info" %}
目的がわかる説明的な名前を付けられるなら、クラス名のサイズ表現に **large**、**larger**、**big**、**bigger**、**small**、**smaller**、**tall**、**huge**、**tiny**、**mini** などの**形容詞を多用しない**ようにしましょう。こうした言葉は混乱を招きやすく、時間が経つとサイズの序列がわかりにくくなります。
{% endhint %}

### iii. カラーのバリエーション

カラーのバリエーションの命名はより自由です。ただし、一貫性のために次の方式をおすすめします。濃い順から淡い順へ：

**Deeper** ← **Deep** ← **BASE** → **Light** → **Lighter**

|                   | Deeper    | Deep    | BASE | Light    | Lighter    |
| ----------------- | --------- | ------- | ---- | -------- | ---------- |
| **クラス名**        | `-deeper` | `-deep` | –    | `-light` | `-lighter` |
| **変数名**          | Deeper    | Deep    | –    | Light    | Lighter    |

濃さ・淡さの問題ではない場合：

|                   | Muted | Vibrant | Alternative |
| ----------------- | ----- | ------- | ----------- |
| **クラス名**        | `-mu` | `-vb`   | `-alt`      |
| **変数名**          | Muted | Vibrant | Alt         |

## 07. 補足

命名ルールの一貫性を保ち、標準的な CSS により近づけるため、次のガイドラインに従ってください：

* **w** や **h** だけでなく、**`width`** と **`height`** を使います。
* **btn** ではなく **`button`** を使います。
* **img** ではなく **`image`** を使います。
* **rich-text** ではなく **`richtext`** を使います。
* **text-area** ではなく **`textarea`** を使います。
* 意味や目的が「ラッパー」の場合は、**wrap** ではなく **`wrapper`** を使います。**`-wrap`** や **`-nowrap`** プロパティとの混同を避けるためです。
* **\_wrapper** ではなく **`-wrapper`** を使います。これは単語のコンテキストの一部であり、こうしたクラスは通常、親クラスだからです。
* **`sub`** は「**subsidiary（補助的な）**」の意味のときだけ使います。**`subtle`** や **`subscribe`** の場合は完全な単語を使います。
* プロジェクト全体で、色の名前には CSS の用語を使います。たとえば **grey** ではなく **`gray`**、**colour** ではなく **`color`** を使います。
* 名前を付けにくいほど多くのバリエーションがある場合を除き、**-1**、**-2**、**-3**、**-a**、**-b**、**-c** などより、**説明的な語**を使うほうが常に良いです。説明的な名前は読みやすさと明快さを高めます。

## 08. コンボクラスの重ね掛け

コンボクラスでスタイルのバリエーションを作るのは、常に良いやり方です。たとえば、新しく `button-lg` クラスを作る代わりに `button` `is-lg` を使いましょう。

3 つのクラスを重ねるのは問題なく、上限は 4 つです。**5 つ以上は重ねないでください。**

コンボクラスを組み合わせて、新しいコンボクラスを作ることを検討しましょう。例：

❌ `button` `is-pill` `is-outline` `is-has-icon` `is-lg`

✅ `button` `is-pill` `is-outline-with-icon` `is-lg`

{% hint style="success" %}
**例外 — カラムレイアウトのためのクラスの重ね掛け**

たとえば、Desktop（base）で 4 カラム、Tablet で 6、Landscape で 3、Mobile で 2 にする場合は、次のようになります：

`col` `is-span-4` `is-span-6-md` `is-span-3-sm` `is-span-2-xs`
{% endhint %}
