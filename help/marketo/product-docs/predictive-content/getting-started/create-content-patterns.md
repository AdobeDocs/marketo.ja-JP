---
unique-page-id: 11385579
description: 予測コンテンツがHTMLページの訪問者に表示またはクリックを自動検出するようにURL パターンを定義する方法について説明します。 コンテンツ設定のURL パターンの下にパスとカテゴリを追加します。
title: コンテンツパターンの作成
exl-id: 963529fb-1b30-486c-b97d-3ff697f91258
feature: Predictive Content
TQID: 'https://experienceleague.adobe.com/-RyicC-MZyiCh9huVBFDrCbuFwDybV1ulUzDNjurkZQ'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: 52412b34-abb2-53fa-9fea-8547c07823df
    internal-label: Predictive Content
source-git-commit: f3418961b6e4611317b38dcd54a76871e9f2560d
workflow-type: tm+mt
source-wordcount: '406'
ht-degree: 88%
---
# コンテンツパターンの作成 {#create-content-patterns}

コンテンツパターンを設定すると、web 訪問者がそのコンテンツパターンに関連する HTML web ページをクリックしたとき、コンテンツが自動検出されます。 HTML ページ（ブログ記事、プレスリリース、ニュース記事）をコンテンツ要素としてコンプリートページに追加するために使用されます。 コンテンツパターンに基づいて自動検出すると、web 訪問者が閲覧しているとき、またはページへのリンクをクリックするときに、定義された URL パターンに関連する HTML ページを検出し、トラックすることができます。 このコンテンツ（URL、ページ名、および画像の URL や説明文を含むメタデータ）は、予測コンテンツを準備するために、すべてのコンテンツページに追加されます。&#x200B; PDF や埋め込み動画など、その他のコンテンツの自動検出については、[コンテンツ検索を有効にする](/help/marketo/product-docs/predictive-content/getting-started/enable-content-discovery.md)必要があります。

1. 「**[!UICONTROL コンテンツ設定]**」に移動します。

   ![](assets/settings-dropdown-hand-2.png)

1. 「**[!UICONTROL URL パターン]**」をクリックします。

   ![](assets/click-url-patterns-hand.png)

1. 「**+**」をクリックして行を開き、情報を入力します。

   ![](assets/content-settings-create-patterns-hand.png)

1. Web ページが存在するドメインの URL 拡張子を追加します。 カテゴリを選択します（例：[!UICONTROL ブログ]、[!UICONTROL 記事]、[!UICONTROL データシート]、[!UICONTROL プレスリリース]）。

   ![](assets/content-settings-create-content-patterns-dm-hands.png)

   >[!NOTE]
   >
   >右側のドロップダウンリストの項目は、[作成したカテゴリ](/help/marketo/product-docs/predictive-content/getting-started/set-up-categories.md)に設定したカテゴリを反映しています。

1. 「**+**」をクリックして、別のパスを追加します。

   ![](assets/url-patterns-add2.png)

1. 追加パスの拡張子とカテゴリを追加し、「**[!UICONTROL 保存]**」をクリックします。

   ![](assets/url-patterns-save.png)

## コンテンツパターンのルール {#content-pattern-rules}

* 式の任意の場所でワイルドカードを使用できます（例：_domain.com/&#42;_、_domain.com/&#42;blog&#42;_）

* パターン検出を続行するには、式の末尾に /&#42; を使用することをお勧めします（例：_domain.com/blog/&#42;_ は、ブログフォルダー内のすべての投稿を検出します）。
* コンテンツパターンでは大文字と小文字を区別しません（例：_domain.com/Blog/&#42;_ は、_domain.com/Blog_ および _domain.com/blog_ のすべての HTML ページを検出します）。

* URL パラメーターは検出しません（これにより、同じコンテンツ URL で異なるパラメーターを持つ複数の項目が検出されるのを回避します）

## 例 {#examples}

_domain.com_ の場合：

<table>
 <tbody>
  <tr>
   <th>URL パターン</th>
   <th>結果</th>
  </tr>
  <tr>
   <td>blog/*</td>
   <td><p>domain.com/blog/ というパターンに一致するすべてのコンテンツを検出します。</p><p>domain.com/blog/5-top-tricks</p><p>domain.com/blog/2017/new-year-solutions</p><p>domain.com/Blog/3-best-recipes</p></td>
  </tr>
  <tr>
   <td>article/2017/*</td>
   <td><p>domain.com/article/2017/ というパターンに一致するすべてのコンテンツを検出します。</p><p>domain.com/article/2017/5-top-tricks</p></td>
  </tr>
  <tr>
   <td><img alt="--" width="80" src="assets/image2017-3-24-10-3a38-3a46.png" data-linked-resource-id="12976559" data-linked-resource-type="attachment" data-base-url="https://docs.marketo.com" data-linked-resource-container-id="11385579" title="--"></td>
   <td><p>「datasheets」という単語を含む URL を検出します。</p><p>domain.com/datasheets/5-top-tricks</p><p>domain.com/blog/5-top-datasheets</p></td>
  </tr>
  <tr>
   <td>press-release</td>
   <td><p>完全に一致する HTML ページが 1 つだけ検出されます。</p><p>domain.com/press-release</p></td>
  </tr>
  <tr>
   <td colspan="1"> </td>
   <td colspan="1"><p>URL 式が空の場合、URL パターンはホームページのみを検出します。</p><p>domain.com</p></td>
  </tr>
 </tbody>
</table>
