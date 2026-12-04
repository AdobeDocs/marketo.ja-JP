---
unique-page-id: 2360287
description: Marketo Engageで新しいカスタムフィールドを作成し、個人または企業向けのデータを保存して取り込む手順。
title: Marketo でのカスタムフィールドの作成
exl-id: 6face1d7-6a4e-412b-9708-6aa7e43e8c11
feature: Field Management
TQID: 'https://experienceleague.adobe.com/xdG07VzIcNYcqCsR3wfXHTGE07nsLYAvbM8QZZJf0oo'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b0bb9048-d951-48d8-8232-45cf248a7e27
    internal-label: Forms
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
subfeature_v2:
  - id: f5e85a9b-a883-40d0-8759-f3651efb32e9
    internal-label: Field management
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '201'
ht-degree: 60%
---
# Marketo でのカスタムフィールドの作成 {#create-a-custom-field-in-marketo}

Marketo Engageでカスタムフィールドを作成して、データを保存および取り込む方法について説明します。

1. マイMarketoで、**[!UICONTROL 管理者]**&#x200B;をクリックします。

   ![](assets/create-a-custom-field-in-marketo-1.png)

1. 「**[!UICONTROL フィールド管理]**」をクリックします。

   ![](assets/create-a-custom-field-in-marketo-2.png)

   >[!TIP]
   >
   >フィールドを CRM と同期させる場合は、CRM で作成します。これらのフィールドは Marketo で自動的に作成されます。

1. 「**[!UICONTROL 新規カスタムフィールド]**」をクリックします。

   ![](assets/create-a-custom-field-in-marketo-3.png)

1. 「_[!UICONTROL オブジェクト]_」を選択します。

   ![](assets/create-a-custom-field-in-marketo-4.png)

   >[!NOTE]
   >
   >_会社_&#x200B;オブジェクトは自分で選択できませんが、[Marketo サポート](https://experienceleague.adobe.com/support/v2/?lang=ja){target="_blank"}に連絡してリクエストできます。

1. 「_[!UICONTROL タイプ]_」フィールドを選択します。 これにより、Marketoのスマートリストおよびフォームでのレンダリング方法が変更されます。

   >[!TIP]
   >
   >[カスタムフィールドタイプ用語集](/help/marketo/product-docs/administration/field-management/custom-field-type-glossary.md){target="_blank"}をご覧ください。

   ![](assets/create-a-custom-field-in-marketo-5.png)

1. Marketo に表示する&#x200B;_[!UICONTROL 名前]_&#x200B;を入力します（_[!UICONTROL API 名]_&#x200B;は自動的に生成されます）。 保存後は名前を変更できないので、慎重に選択してください。&#x200B; 終了したら、「**[!UICONTROL 作成]**」をクリックします。

>[!CAUTION]
>
>フィールド名は次の文字で始めることはできません：**。 &amp; +[]**

![](assets/create-a-custom-field-in-marketo-6.png)

>[!NOTE]
>
>この API 名は、SOAP API および他のバックエンドプロセスで使用されます。

このカスタムフィールドを、フォーム、フローステップ、スマートリストで使用できるようになりました。
