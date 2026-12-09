---
description: >-
  カスタムコードを含まない、S2 Framework のシンプルなワンページ版です。カスタマイズして、あなた自身のスタイルガイドにできます。
icon: shapes
---

# ワンページスタイルガイド

{% hint style="info" %}
テンプレート制作者の方へ：Webflow ではテンプレートに**カスタムコードを埋め込むことができない**ため、このワンページ版が最適です。これは本質的に、Webflow マーケットプレイスの提出[要件](https://webflow.com/templates/submission-guidelines)を完全に満たす**ワンページのスタイルガイド**であり、テンプレート制作をより速く、整理され、拡張しやすく、誰にとってもメンテナンスしやすいものにします。
{% endhint %}



**次の手順に従ってください：**

1. **Site settings** → **Custom code** を開き、グローバルの **Head code** と **Footer code** からすべてのコードを削除します。「Save」をクリックするのを忘れずに。
2. Designer を開き、**「Home」**ページをホームページに設定して、ページ内の `DELETE-ME` 要素を削除します。
3. 次のページ_**以外**_をすべて削除します：
   * 新しい空の**ホームページ**
   * **「One-page Style Guide」**ページ
   * **「Licenses」**ページ（テンプレートを制作する場合は Webflow により必須）
   * **「Password」**と**「404」**ページ
4. **「Password」**、**「404」**、**「Search Results」**ページから <mark style="color:green;">**Global Code**</mark> コンポーネントを削除します。
5. **「New Page Template」**ページを削除します。ページ上のインスタンスのリンクを解除（Unlink）してから、<mark style="color:green;">**Global Code**</mark> コンポーネントを削除してください。
6. **「One-page Style Guide」**ページを開き、ページ内の `DELETE-ME` 要素を削除します。（<mark style="color:green;">**Grid Guide**</mark> コンポーネントもカスタムコードを含みますが、ツールとして残しておき、あとで削除してもかまいません。）
7. **Colors** 変数コレクションから **Dark mode** の列をまるごと削除します。
8. 未使用の**コンポーネント**を次の順番で整理します：
   * **Page Template** コンポーネント
   * **Icon: Wrapped** コンポーネント
   * **Icon** コンポーネント
   * その他、インスタンスが 0 の未使用コンポーネント
9. 未使用のインタラクションをすべて整理します。
10. 未使用のスタイルをすべて整理します。



:tada: おめでとうございます！これで構築を始める準備が整いました。
