---
icon: file-code
---

# HTML 結構

S2 在 <mark style="color:green;">**Page Template**</mark> 元件中遵循語意化 HTML 結構的最佳實踐。你可以把這個範本元件當作任何新頁面的起始範本。



## **頁面結構範例**

當你用 <mark style="color:green;">**Page Template**</mark> 元件或 **New Page Template** 開始一個新頁面時，這是我們預設且建議的結構。

> **`body`**：帶有 `body` 類別的 <mark style="color:purple;">**`Body`**</mark> 標籤。
>
> > **`page`**：用一個 div 包住所有內容。這樣做可以更方便地複製和貼上整個頁面或區段。
> >
> > > <mark style="color:green;">**Global Code**</mark>：詳情請參閱[這個章節](global-code.md)。
> > >
> > > **`css_page`**：讓你加入該頁面專用的自訂 CSS，並立即看到變化。
> > >
> > > **`main-nav`**：包含 `nav`，也就是頁面的主導覽列。
> > >
> > > **`main`**：包住網頁的主要內容。
> > >
> > > > ……網站的其他部分。
> > >
> > > **`footer`**：頁尾區段。

{% hint style="info" %}
頁面的 `main` 容器**不應**包含 **nav** 和 **footer**。

頁面應該永遠要有一個 <mark style="color:purple;">`Main`</mark> HTML 標籤。
{% endhint %}



## 語意化 HTML 結構

以 HTML 來看，預設的頁面結構如下（簡化版），已包含在 <mark style="color:green;">**Page Template**</mark> 元件中。

{% code lineNumbers="true" %}
```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Page Template</title>
</head>
<body class="body">
    <div class="page">
        <!-- Component: Global Code -->
        <!-- Code Embed: css_page -->
        <header>
            <div class="main-nav">
                <nav><!-- Main navigation --></nav>
            </div>
        </header>
        <main>
            <section>
                <div class="container">
                    <header class="title-set">
                        <!-- Page title -->
                    </header>
                    <!-- Section content -->
                </div>
            </section>
            <section>
                <div class="container">
                    <!-- Section content -->
                </div>
            </section>
        </main>
        <footer>
            <!-- Footer content -->
        </footer>
    </div>
</body>
</html>
```
{% endcode %}
