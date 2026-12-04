---
unique-page-id: 2359449
description: ユーザーを相互排他的なグループに分類するセグメントルールを定義する方法について説明します。 スマートリストのフィルターを追加し、人物（ドラフト）をプレビューして、動的コンテンツのセグメントを承認します。
title: セグメントルールの定義
exl-id: e6631848-aa8c-4709-b182-4c88abbd365b
feature: Segmentation
TQID: https://experienceleague.adobe.com/MUGzaH4Rvuvy7aH9z4TUL8YVSZT163k3xcQ6XwMwY-8
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: c5f60233-d5ea-4453-a799-0ad258b4d399
    internal-label: Database
  - id: ed6be6bb-75bb-4ea9-9a42-3bcaa65e1bcc
    internal-label: Personalization
subfeature_v2:
  - id: a1d50dda-6d94-4e16-8c30-5eb7181c4650
    internal-label: Segmentation
  - id: df8eb12b-4f82-491f-acbb-d74012ca5654
    internal-label: Snippets
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '400'
ht-degree: 92%
---
# セグメントルールの定義 {#define-segment-rules}

セグメントルールを定義すると、顧客を異なる相互に排他的なグループに分類できます。

>[!PREREQUISITES]
>
>[セグメント化の作成](/help/marketo/product-docs/personalization/segmentation-and-snippets/segmentation/create-a-segmentation.md)

1. **[!UICONTROL データベース]**&#x200B;に移動します。

   ![](assets/image2017-3-28-14-3a7-3a42.png)

1. ツリーから「**[!UICONTROL セグメント化]**」を選択し、特定の&#x200B;**セグメント**&#x200B;をクリックします。

   ![](assets/image2017-3-28-14-3a11-3a15.png)

1. 「**[!UICONTROL スマートリスト]**」をクリックして、フィルターを追加します。

   ![](assets/image2017-3-28-14-3a18-3a19.png)

   >[!CAUTION]
   >
   >セグメントは現在、フィルターの _In Past_ および _In Timeframe_ 演算子をサポートしていません。 これは、セグメント化では、変更データ値がログに記録されたときにのみ更新を確認するためです。 これらの値は、数式フィールドや日付など、自動的に変更される項目に対してログに記録され&#x200B;_ません_。 また、相対的な日付範囲を持つ日付演算子は、データ値の変更アクティビティの時点ではなく、セグメント化の承認時に計算されるので、サポートされません。

   >[!NOTE]
   >
   >「SFDC タイプ」および「Microsoft タイプ」フィルターは、現在、スマートリストのセグメント化ではサポートされていません。

1. フィルターに適切な値を入力します。

   ![](assets/image2017-3-28-14-3a18-3a33.png)

   >[!CAUTION]
   >
   >アカウントフィールドに対するアクティビティのログ記録の動作は、選定に影響を与える可能性があります。 したがって、セグメントルールを定義する際には、アカウントフィールドを使用しないことをお勧めします。

1. 「**[!UICONTROL リード（ドラフト）]**」タブをクリックすると、このセグメントのメンバーになる資格のあるリードが表示されます。

   ![](assets/image2017-3-28-14-3a20-3a15.png)

1. **[!UICONTROL セグメント化アクション]**&#x200B;に移動します。 「**[!UICONTROL 承認]**」をクリックします。

   ![](assets/image2014-9-15-11-3a36-3a7.png)

   >[!CAUTION]
   >
   >セグメントで作成できるセグメントの合計数は、使用するフィルターの数と種類と、セグメントのロジックの複雑さによって異なります。 標準フィールドを使用して最大 100 個のセグメントを作成できますが、他のタイプのフィルターを使用すると複雑さが増し、セグメント化を承認できない場合があります。 例は、カスタムフィールド、リストのメンバー、リード所有者フィールド、収益ステージです。
   >
   >承認中にエラーメッセージが表示され、セグメント化の複雑さを軽減するためにサポートが必要な場合は、[Marketo サポート](https://experienceleague.adobe.com/support/v2/?lang=ja)に問い合わせてください。

1. ダッシュボードでは、円グラフでのセグメントおよび適用されたルールの概要をすばやく確認できます。

   ![](assets/image2014-9-15-11-3a36-3a19.png)

お疲れさまでした。 これらのセグメントは Marketo の多くの場所で役に立つでしょう。

>[!NOTE]
>
>人物は様々なセグメントに適合する場合がありますが、最終的には、[セグメントの優先順位](/help/marketo/product-docs/personalization/segmentation-and-snippets/segmentation/segmentation-order-priority.md)に従って 1 つのみに属するようになります。

>[!NOTE]
>
>[!UICONTROL 人物（ドラフト）]画面には、メンバーとして認定されるすべての人物が表示され、必ずしも人物の最終リストとは限りません。 セグメントを承認すると、最終リストを確認できます。

>[!MORELIKETHIS]
>
>[セグメント化の承認](/help/marketo/product-docs/personalization/segmentation-and-snippets/segmentation/approve-a-segmentation.md)
