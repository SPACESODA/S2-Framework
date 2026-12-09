---
description: >-
  這是精簡的 S2 Framework 單頁版本，不含自訂程式碼。你可以自訂它，打造成你自己的樣式指南。
icon: shapes
---

# 單頁樣式指南

{% hint style="info" %}
你是範本創作者嗎？由於 Webflow **不允許在範本中嵌入自訂程式碼**，這個單頁版本非常適合你。它本質上就是一份**單頁樣式指南**，完全符合 Webflow 市集的提交[規範](https://webflow.com/templates/submission-guidelines)，讓你的範本製作流程更快速、更有條理、更易擴充，也讓任何人都能輕鬆維護。
{% endhint %}



**請依照以下步驟：**

1. 前往 **Site settings**，再到 **Custom code**，移除全域 **Head code** 與 **Footer code** 中的所有程式碼。記得點擊「Save」。
2. 開啟 Designer，將 **「Home」** 頁面設為首頁，並移除頁面上的 `DELETE-ME` 元素。
3. 刪除所有頁面，_**除了**_：
   * 你新的空白**首頁**
   * **「One-page Style Guide」** 頁面
   * **「Licenses」** 頁面（若你在製作範本，這是 Webflow 的必要頁面）
   * **「Password」** 與 **「404」** 頁面
4. 從 **「Password」**、**「404」** 與 **「Search Results」** 頁面移除 <mark style="color:green;">**Global Code**</mark> 元件。
5. 移除 **「New Page Template」** 頁面：先解除頁面上實例（Instance）的連結，再移除 <mark style="color:green;">**Global Code**</mark> 元件。
6. 前往 **「One-page Style Guide」** 頁面，移除頁面上的 `DELETE-ME` 元素。（<mark style="color:green;">**Grid Guide**</mark> 元件同樣含有自訂程式碼，但你可以先保留作為工具，之後再移除。）
7. 從 **Colors** 變數集合中移除整個 **Dark mode** 欄位。
8. 依照以下順序清理所有未使用的**元件**：
   * **Page Template** 元件
   * **Icon: Wrapped** 元件
   * **Icon** 元件
   * 其他實例數為 0 的未使用元件
9. 清理所有未使用的互動（Interactions）。
10. 清理所有未使用的樣式。



:tada: 恭喜！現在你已經準備好開始建站了。
