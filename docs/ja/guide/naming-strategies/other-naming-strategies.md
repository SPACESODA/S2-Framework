---
icon: arrow-progress
---

# その他の命名ルール

## 変数の命名

変数名には完全な単語と標準的な英語を使います。

長すぎる名前は避けましょう。通常の**ハイフン**と**スペース**以外の、アンダースコアやその他の不要な記号は変数名に使わないでください。

比較：

|            | パネル上の変数名                                      | 実際に生成されるコード                            |
| ---------- | ------------------------------------------------- | --------------------------------------------- |
| **良い** ✅ | **Padding/**&#x54;ablet Small                     | `var(--padding--tablet-small)`                |
| **悪い** ❌ | **Component - Card/**&#x43;ard Body Padding \[LG] | `var(--component-card--card-body-padding-lg)` |

Webflow のパネルで検索しやすい、明快でシンプルな名前を目指しています。コードを書くときにも入力しやすいものにしましょう。



## コンポーネントの命名

自由度はありますが、Webflow のコンポーネント名には、自然で簡潔な英語のタイトルを、タイトルケース（各単語の先頭を大文字）で付けることをおすすめします。名前は短くして、コンポーネントを検索・識別しやすくしましょう。コンポーネントはフォルダに整理します。例：

<mark style="color:green;">**Blog Card**</mark>

<mark style="color:green;">**Latest Status Block**</mark>

<mark style="color:green;">**CTA: Subscribe**</mark>

<mark style="color:green;">**CTA: Enquiry**</mark>

別のコンポーネントの中に入れ子で使うことを前提としたコンポーネントもあります。その場合は、名前の前に「<mark style="color:green;">**-**</mark> 」を付けると識別しやすくなり、[Quick Find](https://help.webflow.com/hc/en-us/articles/33961382093587-Quick-find) を使ったときに上位に表示されるのも防げます。例：

<mark style="color:green;">**Subscription Section**</mark>

<mark style="color:green;">**- Simple Subscription Form**</mark>

タイトルケースについて（英語）：[Capitalization in Titles: Rules and Examples](https://www.grammarly.com/blog/punctuation-capitalization/capitalization-in-titles/)



## Webflow インタラクションの命名

推奨フォーマット：**要素の名前** + **\[状態:** **任意のアクションの説明]**

Webflow インタラクションの命名ルールは、[Client-First](https://finsweet.com/client-first/docs/interactions-naming) が提案しているものと同じです。名前は短く、説明的にしましょう。例：

`Section Image [Fade in]`

`Box Icon [Open]`

`Box Icon [Close]`

`Box Icon [Open: Rotate]`

`Box Icon [Close: Back to 0]`

「While scrolling」や「Mouse move」のアニメーションは通常、特定の状態に変化するものではないので、もっと説明的な名前にしてかまいません。例：`Profile Cards [Floating effect]`
