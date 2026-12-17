---
unique-page-id: 13795536
description: Marketo Engageで静的リストを使用してセグメントを作成し、静的リストを使用してセグメントを作成する方法を説明します。 このガイドを使用して、次のステップを完了してください。
title: 静的リストを使用したセグメントの作成
exl-id: 6652c1e2-2f07-4395-8c8d-c630517eb1e8
feature: Web Personalization
TQID: 'https://experienceleague.adobe.com/XiW8i6vn-Io7S19hxtaQ1om1Yt6BJTsHffB6QvKyxE4'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: ed6be6bb-75bb-4ea9-9a42-3bcaa65e1bcc
    internal-label: Personalization
  - id: 664d862c-1673-5ed4-a3d6-386ac83225e4
    internal-label: Web Personalization
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: fc991156654611de1bb40218eed4576fe29edd85
workflow-type: tm+mt
source-wordcount: '242'
ht-degree: 66%
---
# 静的リストを使用したセグメントの作成 {#create-a-segment-using-a-static-list}

いずれかの Marketo [静的リスト](/help/marketo/product-docs/core-marketo-concepts/smart-lists-and-static-lists/static-lists/understanding-static-lists.md)にあるかないかに基づき、既知の web 訪問者をウェブサイト訪問時にセグメント化します。

>[!IMPORTANT]
>
>静的リストメンバーシップ同期は共有リソースです。 同期は10分ごとに実行するようにスケジュールされていますが、メンバーシップの変更がRTPに表示されるまでに最大12時間かかる場合があります。 その結果、Marketoの静的リストにユーザーを追加または削除しても、RTPにユーザーがすぐに表示されない場合があります。

1. 「**[!UICONTROL セグメント]**」に移動します。

   ![](assets/1.jpg)

1. 「**[!UICONTROL 新規作成]**」をクリックします。

   ![](assets/two.png)

1. セグメントの「名前」を入力します。

   ![](assets/three.png)

1. 「既知のリード」で、「**[!UICONTROL 静的リスト]**」をキャンバスに移動します。

   ![](assets/four-2.png)

1. ドロップダウンをクリックして、**[!UICONTROL is]** または **[!UICONTROL is not]**&#x200B;を選択し（必要に応じて）、静的リストの名前を入力します。

   ![](assets/five-2.png)

1. 複数のリストを追加する場合は、「**+**」をクリックして各リストに対して新しい行を作成する必要があります。 リストが 1 つだけの場合は、[手順 8](#eight) にスキップします。

   ![](assets/six-1.png)

1. 複数のリスト（または複数の「is not」リスト）に対して、[手順 5](#five).で説明した手順を繰り返します。

   ![](assets/seven-2.png)

   >[!NOTE]
   >
   >And/or ドロップダウンは、それだけです。 クリックして **[!UICONTROL and]**、**[!UICONTROL or]**、**[!UICONTROL and/or]** のいずれかを選択します。

1. 「**[!UICONTROL 保存]**」をクリックしてセグメントを保存するか、「**[!UICONTROL 保存してキャンペーンを設定]**」をクリックして保存し、[!UICONTROL キャンペーン]ページに移動します。

   ![](assets/eight-1.png)
