---
icon: brackets-square
---

# S2 Attributes

**S2 Attributes — 作業をスピードアップする、使いやすく強力な属性。**

**S2 Attributes は、あらかじめ定義された属性の軽量ライブラリです。** コンセプトは Tailwind CSS のユーティリティクラスに似ていますが、Webflow 向けに**属性（Attributes）**の形で用意されています。

`[opacity="1"]` を例にしましょう。Designer のパネルでこの属性を要素に適用するとき、`opacity` が属性名、`1` が属性値です。

### S2 Attributes を学ぶ

属性を理解するいちばんの近道は CSS を読むことです。こちらをご覧ください：\
[https://github.com/SPACESODA/S2-Framework/blob/main/webflow/css/s2-attributes.css](https://github.com/SPACESODA/S2-Framework/blob/main/webflow/css/s2-attributes.css)

{% hint style="info" %}
**属性は値なしでも存在できます。** ただし、**カスタム要素**やその内部の要素では、属性に値が必要な場合があります。値に `true` などと入力すれば問題なく動作するはずです。
{% endhint %}

{% hint style="danger" %}
**S2 Attributes を変更しないでください！**

**S2 Attributes に新しい属性を追加したり、既存の属性の名前を変更したりしないことを強くおすすめします。** S2 Attributes が望むスタイルと完全に一致しない場合は、代わりにコンボクラスやユーティリティクラスを使ってください。
{% endhint %}

### S2 Attributes はいつ使う？

理解していて、すぐに思い出せる属性を使いましょう。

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
