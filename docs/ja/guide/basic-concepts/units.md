---
description: Web サイトでよく使われる単位。
icon: ruler-combined
---

# 単位

**rem**、**単位なし**、**em**、**px** を理解しましょう：

<table data-card-size="large" data-column-title-hidden data-view="cards" data-full-width="false"><thead><tr><th>Unit</th><th>Purposes</th></tr></thead><tbody><tr><td><strong>rem</strong></td><td>サイトの大部分には rem を使いましょう。rem はルート（HTML）要素を基準とするため、流動的で拡大縮小しやすく、一貫したサイズ設定に最適です。</td></tr><tr><td><strong>-</strong>（単位なし）</td><td><strong>line-height</strong> に最適です。em を使うと予期しない結果になることがあります。単位なしの値なら、行の高さがフォントサイズに比例して変化します。</td></tr><tr><td><strong>em</strong></td><td>テキストと要素の間の余白に最適です。親要素の文字サイズに応じてきれいに変化し、レスポンシブで比例した余白になります。</td></tr><tr><td><strong>px</strong></td><td>ボーダーや、固定で変わることのない小さな余白には px を使いましょう。正しく表示しやすく、計算の手間も省けます。</td></tr></tbody></table>



**rem** を単位とする流動的なフォントサイズの目的については、こちらのセクションをご覧ください：

{% content-ref url="fluid-typography.md" %}
[fluid-typography.md](fluid-typography.md)
{% endcontent-ref %}
