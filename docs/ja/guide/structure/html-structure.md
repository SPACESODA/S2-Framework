---
icon: file-code
---

# HTML 構造

S2 は、<mark style="color:green;">**Page Template**</mark> コンポーネントでセマンティックな HTML 構造のベストプラクティスに従っています。このテンプレートコンポーネントは、新しいページを作るときのスターターテンプレートとして使えます。



## **ページ構造の例**

<mark style="color:green;">**Page Template**</mark> コンポーネントや **New Page Template** でページを作り始めるときの、デフォルトかつ推奨の構造です。

> **`body`**：クラス `body` が付いた <mark style="color:purple;">**`Body`**</mark> タグです。
>
> > **`page`**：すべてのコンテンツを 1 つの div で囲みます。こうしておくと、ページ全体やセクションをコピー＆ペーストしやすくなります。
> >
> > > <mark style="color:green;">**Global Code**</mark>：詳しくは[こちらのセクション](global-code.md)を参照してください。
> > >
> > > **`css_page`**：そのページ専用のカスタム CSS を追加し、変更をすぐに確認できます。
> > >
> > > **`main-nav`**：ページのメインナビゲーションである `nav` を含みます。
> > >
> > > **`main`**：Web ページのメインコンテンツを囲みます。
> > >
> > > > ... サイトのその他の部分。
> > >
> > > **`footer`**：フッターセクション。

{% hint style="info" %}
ページの `main` ラッパーには **nav** と **footer** を含めないでください。

ページには必ず <mark style="color:purple;">`Main`</mark> HTML タグを入れましょう。
{% endhint %}



## セマンティックな HTML 構造

HTML で見ると、デフォルトのページ構造は次のようになります（簡略版）。これは <mark style="color:green;">**Page Template**</mark> コンポーネントに含まれています。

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
