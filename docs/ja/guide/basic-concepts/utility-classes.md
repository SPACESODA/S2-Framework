---
description: >-
  ユーティリティクラスはとても便利ですが、ときに混乱の元にもなります。このガイドでは、私たちが推奨する使い方を説明します。
icon: u
---

# ユーティリティクラス

ユーティリティクラスは、すぐに検索して適用できる、スタイル設定済みのクラスです。S2 Framework では、検索や識別がしやすいように `u-` という接頭辞が付いています。

## ユーティリティクラスは賢く使う

ユーティリティクラスは、Webflow がクラスの重ね掛けをどう扱うかという暗黙の挙動（すべてのユーザーがよく知っているとは限りません）のせいで、混乱を招いたり問題になったりすることがあります。また、説明しづらく、覚えにくいこともあります。

**次のルールに従うことをおすすめします：**

1.  **ユーティリティクラスの適用**

    ユーティリティクラスは、要素に直接適用することも、コンボクラスとして追加してすばやくスタイルを付けることもできます。ユーティリティクラスは単独で使うか、最後に付けましょう。途中に挟むのは避けてください。
2.  **ユーティリティクラスの数を抑える**

    1 つの要素にユーティリティクラスを 2 つより多く使うのは避けましょう。
3.  **ユーティリティクラスの変更**

    ユーティリティクラスを単独で使っている場合は、コンボクラスで変更できます。

    ユーティリティクラスが別のクラスを修飾している場合は、その上にコンボクラスをもう 1 つだけ重ねてもかまいません。ただし、その追加のコンボクラスは、そのユーティリティクラスの直接のコンボクラスでなければなりません。

**良い例：**

* <mark style="color:blue;">`u-bg-primary`</mark> `is-white-text`
* `blog-post` <mark style="color:blue;">`u-bg-primary`</mark>
* `blog-post` `is-today` <mark style="color:blue;">`u-bg-primary`</mark>

**まだ大丈夫。ただし使いすぎに注意：**

* <mark style="color:blue;">`u-bg-primary`</mark> <mark style="color:blue;">`u-text-uppercase`</mark>
* `blog-post` <mark style="color:blue;">`u-bg-primary`</mark> <mark style="color:blue;">`u-text-uppercase`</mark>
* `blog-post` <mark style="color:blue;">`u-bg-primary`</mark> `is-darker`

**おすすめしない例：**

* `blog-post` <mark style="color:blue;">`u-bg-primary`</mark> <mark style="color:blue;">`u-text-uppercase`</mark> <mark style="color:blue;">`u-font-bold`</mark>
* `blog-post` <mark style="color:blue;">`u-bg-primary`</mark> `is-darker` <mark style="color:blue;">`u-font-bold`</mark>
* `blog-post` <mark style="color:blue;">`u-bg-primary`</mark> <mark style="color:blue;">`u-text-uppercase`</mark> `is-bold`
* `blog-post` <mark style="color:blue;">`u-bg-primary`</mark> `is-darker` `is-first`&#x20;

> `is-featured` のような**わかりやすい名前**の**コンボクラス**を作るほうがずっと良いです。
>
> 例：`blog-post` <mark style="color:blue;">`u-bg-primary`</mark> `is-darker` `is-first`&#x20;
>
> 代わりにこうしましょう：`blog-post` <mark style="color:blue;">`u-bg-primary`</mark> `is-featured` \
> または：`blog-post` `is-featured` :100:

{% hint style="warning" %}
「ルート」のユーティリティクラスを変更すると、それが使われているすべてのインスタンスに影響します。たとえば <mark style="color:blue;">`u-bg-primary`</mark> ユーティリティクラスのスタイルを更新すると、`blog-post` <mark style="color:blue;">`u-bg-primary`</mark> にも反映されます。

一方、`blog-post` <mark style="color:blue;">`u-bg-primary`</mark> を変更した場合は、そのコンボの上にスタイルが追加されるだけで、ユーティリティクラス自体には影響しません。

技術的には可能で、強力だと考える人もいるかもしれませんが、_信じてください_。混乱を招き、時間が経つにつれてサイトのメンテナンスが難しくなります。
{% endhint %}



#### 実際に手を動かしてみよう！

Webflow がコンボクラスとユーティリティクラスの重ね掛けをどう扱うかを理解するには、Webflow Designer で直接体験するのがいちばんです。S2 Framework の Cloneable の[閲覧専用プレビュー](https://s2-framework.webflow.io/?_gl=1*1knufmz*_ga*MTEzMjA1NzgwNy4xNzM4MTQwODU2*_ga_PX2FCCPV82*MTczODg5MjgzMi40NS4xLjE3Mzg4OTI4MzcuNTUuMC4xNTc5Mjg2NzM5#preview)を開いて試してみてください。
