---
icon: swatchbook
---

# Colors と Palettes

できるだけ **Colors** 変数を使うことをおすすめします。**Colors** の名前は、たいていその役割や用途を表しています。



## Colors 🖌

以下の変数グループが、プロジェクトの中核となるカラーの選択肢です：

* Colors
* Colors: Extended
* Colors: Special

Colors 変数には **Base モード**（デフォルトでは Base モードが「Light」モード）と **Dark モード**の設定があります。**Colors** を使えば、サイト全体の配色を簡単に更新できます。

ブランドに合わせて、拡張カラーを変更・追加・名前変更できます。

{% hint style="info" %}
サイトにライトモードとダークモードがない場合は、**Colors** から **Dark モード**を完全に削除してもかまいません。
{% endhint %}



## Palettes :art:

Palettes は、本質的には色合い（ティント）のバリエーションをまとめた色のグループやセットです。

**Palettes** 変数は **Colors** 変数から選ばれて使われます。この方法なら、サイト全体のスタイルを崩さずに、パレット変数から選ぶだけで柔軟に色を更新できます。

Primary、Secondary、Accent、Neutral の各カラーは、11 段階のティント構成（50-500-950 のスケール）になっています。**ティントジェネレーター**を使ってティントを作成できます。

S2 のデフォルトの Palettes は [tints.dev](https://www.tints.dev/palette/v1:cHJpbWFyeXwwMTQ1YWJ8NTAwfGx8MHwwfDE1fDEwMHxtfnNlY29uZGFyeXwwMGI0OTl8NTAwfGx8MHwwfDE1fDEwMHxtfmFjY2VudHxmM2JiMDl8NTAwfGx8MHwwfDE1fDEwMHxtfm5ldXRyYWx8N2U3ZTdlfDUwMHxsfDB8MHwwfDEwMHxt?output=hex) で確認できます。

{% hint style="danger" %}
パレット名 **「Neutral」** と、そのすべての**変数名**は変更しないでください。
{% endhint %}
