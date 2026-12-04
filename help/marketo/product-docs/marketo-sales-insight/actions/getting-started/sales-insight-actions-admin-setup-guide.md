---
description: Sales Insight Actionsを管理者として設定する方法を説明します。 Marketo接続の設定、データの同期、ユーザーの招待を行います。
title: セールスインサイトアクション管理者設定ガイド
exl-id: 339d518d-445b-4634-ab81-92c9d5541927
feature: Sales Insight Actions
TQID: 'https://experienceleague.adobe.com/OSNakPU4zEu-ORacv80glsvfhIeC-XfwtAcvuE3Iacw'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
  - id: c5f60233-d5ea-4453-a799-0ad258b4d399
    internal-label: Database
  - id: 412786a7-b8da-5b9d-8c3f-2539a3faad9f
    internal-label: Sales Insight Actions
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '666'
ht-degree: 88%
---
# セールスインサイトアクション管理者設定ガイド {#sales-insight-actions-admin-setup-guide}

>[!NOTE]
>
>Marketo セールスインサイト Actions は、[Marketo セールスインサイトパッケージ](/help/marketo/product-docs/marketo-sales-insight/msi-for-salesforce/installation/install-marketo-sales-insight-package-in-salesforce-appexchange.md){target="_blank"}を使用して Salesforce CRM と排他的に統合された、web ベースのアプリケーションです。 「Marketo Sales」や、シンプルに「Actions」と呼ばれることもあります。

>[!PREREQUISITES]
>
>* MSI アクションが Marketo Engage アカウントで有効になっていることをアドビのアカウントチーム（担当のアカウントマネージャー）に確認します（アカウントマネージャーがいない場合は、[Marketo サポート](https://experienceleague.adobe.com/support/v2/?lang=ja){target="_blank"}にお問い合わせください）。
>* Marketo と Salesforce の同期を設定する必要があります。

<table>
 <tr>
  <th>ペルソナ</th>
  <th>ステップ</th>
 </tr>
 <tr>
  <td>Marketo 管理者</td>
  <td>Marketo Sales アカウントの設定</td>
 </tr>
 <tr>
  <td>Marketo 管理者または <br/>[!DNL Salesforce] 管理者</td>
  <td>Marketo Sales アカウントを次に接続 [!DNL Salesforce]</td>
 </tr>
 <tr>
  <td>Marketo 管理者</td>
  <td>Marketo Sales アカウントを Marketo に接続</td>
 </tr>
 <tr>
  <td>Marketo 管理者</td>
  <td>Marketo から Marketo Sales アカウントへのデータ同期の開始</td>
 </tr>
 <tr>
  <td>Marketo 管理者</td>
  <td>ユーザーを MSI-Actions に招待する</td>
 </tr>
 <tr>
  <td>[!DNL Salesforce] 管理</td>
  <td>次での MSI パッケージのインストール／アップグレード [!DNL Salesforce]</td>
 </tr>
 <tr>
  <td>[!DNL Salesforce] 管理</td>
  <td>次での MSI アクションの設定 [!DNL Salesforce]</td>
 </tr>
</table>

## Marketo Sales アカウントの設定 {#set-up-marketo-sales-account}

1. Marketo で、「**[!UICONTROL 管理者]**」をクリックします。

   ![](assets/msi-actions-admin-guide-1.png)

   >[!NOTE]
   >
   >統合情報カードにクライアント IDとクライアントシークレットが表示されない場合は、最初のユーザーを招待してActions インスタンスをアクティブ化すると、クライアント IDとクライアントシークレットが表示されます。

1. 「**セールスインサイト**」をクリックし、「**アクション設定**」をクリックします。 Marketo 管理者のリストから選択し、「**招待を送信**」をクリックして招待します。

   ![](assets/msi-actions-admin-guide-2.png)

アカウントにアクセスする手順が記載されたメールがユーザーに送信されます。

>[!NOTE]
>
>追加のユーザーは、Marketo からは追加されず、代わりに Sales アカウントのユーザー管理ページから追加されます。 ユーザーの追加について詳しくは、[こちらをクリック](/help/marketo/product-docs/marketo-sales-connect/admin/invite-users.md){target="_blank"}してください。

## Marketo Sales アカウントを [!DNL Salesforce] に接続 {#connect-marketo-sales-account-to-salesforce}

1. Marketo Sales アカウントで、歯車アイコンをクリックし、「**[!UICONTROL 設定]**」を選択します。

   ![](assets/msi-actions-admin-guide-3.png)

1. 「[!UICONTROL 管理者設定]」で「**[!UICONTROL Salesforce]**」をクリックします。

   ![](assets/msi-actions-admin-guide-4.png)

1. 「[!UICONTROL 接続とカスタマイズ]」タブで、「**[!UICONTROL 接続]**」をクリックします。

   ![](assets/msi-actions-admin-guide-5.png)

1. 「**[!UICONTROL OK]**」をクリックします。

   ![](assets/msi-actions-admin-guide-6.png)

既にSalesforceにログインしている場合は、接続されます。 そうでない場合は、ログインするように求められます。

## Marketo をセールスアプリアカウントに接続 {#connect-marketo-to-your-sales-apps-account}

1. Marketo Sales アカウントで、歯車アイコンをクリックし、「**[!UICONTROL 設定]**」を選択します。

   ![](assets/msi-actions-admin-guide-7.png)

1. 「[!UICONTROL 管理者設定]」で、「**Marketo**」をクリックします。

   ![](assets/msi-actions-admin-guide-8.png)

1. 「**[!UICONTROL 接続]**」をクリックします。 アカウントが接続されます。

   ![](assets/msi-actions-admin-guide-9.png)

>[!NOTE]
>
>接続できない場合は、Marketo セールスインサイトの「Actions 設定」タブから資格情報をコピーし、「設定」タブにペーストします。

## データ同期の開始 {#initiate-data-sync}

セールスインサイトアクションのデータ統合フィールドの同期により、Marketo Engage データベースからセールスインサイトアクションのデータベースに個人情報を取り込み、個人データを最新の状態に保ち、Marketo と [!DNL Salesforce] で適切なレコードにアクティビティを記録できます。

>[!CAUTION]
>
>データ同期を開始したら、セールスインサイトアクションインスタンスから元のユーザーを&#x200B;**削除しない**&#x200B;ようにします。 これは、最初の招待が送信されたユーザーです。

1. Marketo で、「**[!UICONTROL 管理者]**」をクリックします。

   ![](assets/msi-actions-admin-guide-10.png)

1. 「**[!UICONTROL セールスインサイト]**」をクリックします。

   ![](assets/msi-actions-admin-guide-11.png)

1. 「**[!UICONTROL Actions 設定]**」タブをクリックします。 「アクションフィールドを同期」カードで、「**[!UICONTROL 同期]**」をクリックします。

   ![](assets/msi-actions-admin-guide-12.png)

1. 同期されるフィールドのプレビューが表示されます。 「**[!UICONTROL 同期の開始]**」をクリックします。

   ![](assets/msi-actions-admin-guide-13.png)

   Marketo と [!DNL Salesforce] に存在する人物レコードが、Marketo セールスアプリアカウントと同期されます。

   >[!NOTE]
   >
   >セールスインサイトアクションs、Marketo、Salesforce 間の人物とアクティビティのデータ同期について詳しくは、[こちらをクリック](/help/marketo/product-docs/marketo-sales-insight/actions/admin/sync-sales-action-data-with-marketo-and-salesforce.md){target="_blank"}してください。

## 個人ユーザーを MSI Actions に招待する {#invite-individual-users-to-msi-actions}

1. Marketo Sales アカウントで、歯車アイコンをクリックし、「**[!UICONTROL 設定]**」を選択します。

   ![](assets/msi-actions-admin-guide-14.png)

1. 「[!UICONTROL 管理者設定]」で、「**[!UICONTROL ユーザー管理]**」を選択します。

   ![](assets/msi-actions-admin-guide-15.png)

1. 「**[!UICONTROL Actions]**」をクリックし、「**[!UICONTROL ユーザーを招待する]**」を選択します。

   ![](assets/msi-actions-admin-guide-16.png)

1. メールアドレスを入力し、「**[!UICONTROL 招待する]**」をクリックします。

   ![](assets/msi-actions-admin-guide-17.png)

>[!NOTE]
>
>デフォルトでは、すべての新規メンバーが Everyone チームに追加されます。

確認メッセージが表示されます。

## CSV 経由で MSI Actions にユーザーを招待する {#invite-users-via-csv-to-msi-actions}

1. Marketo Sales アカウントで、歯車アイコンをクリックし、「**[!UICONTROL 設定]**」を選択します。

   ![](assets/msi-actions-admin-guide-18.png)

1. 「[!UICONTROL 管理者設定]」で、「**[!UICONTROL ユーザー管理]**」を選択します。

   ![](assets/msi-actions-admin-guide-19.png)

1. 「**[!UICONTROL Actions]**」をクリックし、「**[!UICONTROL CSV 経由でユーザーを招待する]**」を選択します。

   ![](assets/msi-actions-admin-guide-20.png)

1. PC 上の CSV ファイルを参照して選択し、「**[!UICONTROL 次へ]**」をクリックします。

   ![](assets/msi-actions-admin-guide-21.png)

1. フィールドが正しくマッピングされていることを確認し、「**[!UICONTROL 次へ]**」をクリックします。

   ![](assets/msi-actions-admin-guide-22.png)

招待が送信されると、確認メッセージが表示されます。

>[!NOTE]
>
>これが完了したら、既存の MSI パッケージをアップグレードするか、新しいパッケージをインストールして、[Salesforce での MSI Actions の設定](/help/marketo/product-docs/marketo-sales-insight/actions/crm/salesforce-package-configuration/sales-insight-actions-configuration-in-salesforce.md){target="_blank"}に進みます。
