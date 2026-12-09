---
description: 網站上常用的單位。
icon: ruler-combined
---

# 單位

了解 **rem**、**無單位**、**em** 與 **px**：

<table data-card-size="large" data-column-title-hidden data-view="cards" data-full-width="false"><thead><tr><th>Unit</th><th>Purposes</th></tr></thead><tbody><tr><td><strong>rem</strong></td><td>網站大部分地方都用 rem。rem 以根（HTML）元素為基準，非常適合流動、可縮放且一致的尺寸設定。</td></tr><tr><td><strong>-</strong>（無單位）</td><td>最適合 <strong>line-height</strong>，因為用 em 可能會產生意料之外的結果。無單位的數值能確保行高隨字級等比例縮放。</td></tr><tr><td><strong>em</strong></td><td>很適合文字與元素之間的間距。它會隨父元素的字級良好地縮放，提供響應式且等比例的間距。</td></tr><tr><td><strong>px</strong></td><td>邊框，以及固定、不太會改變的小間距，就用 px。這有助於正確顯示，也省去計算。</td></tr></tbody></table>



想了解以 **rem** 為單位的流體字級（Fluid Font Size）的用途，請參閱這個章節：

{% content-ref url="fluid-typography.md" %}
[fluid-typography.md](fluid-typography.md)
{% endcontent-ref %}
