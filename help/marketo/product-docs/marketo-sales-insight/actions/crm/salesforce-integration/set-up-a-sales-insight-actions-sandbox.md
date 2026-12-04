---
description: テスト用にSales Insight Actions サンドボックスを設定する方法を説明します。 プロビジョニングをリクエストし、インスタンスをアクティベートして、Salesforce Sandboxに接続します。
title: セールスインサイトアクションサンドボックスの設定
exl-id: 8bc3a8a6-7fbc-4cbe-99a7-21b066ec4f96
TQID: https://experienceleague.adobe.com/ZHly-bUFbbQwoOD-rheE4vfLCihBCplRjT0SNibBCc4
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '690'
ht-degree: 83%
---
# セールスインサイトアクションサンドボックスの設定 {#set-up-a-sales-insight-actions-sandbox}

>[!NOTE]
>
>Marketo セールスインサイト Actions は、[Marketo セールスインサイトパッケージ](/help/marketo/product-docs/marketo-sales-insight/msi-for-salesforce/installation/install-marketo-sales-insight-package-in-salesforce-appexchange.md){target="_blank"}を使用して Salesforce CRM と排他的に統合された、web ベースのアプリケーションです。 「Marketo Sales」や、シンプルに「Actions」と呼ばれることもあります。

Marketo サンドボックスがある場合、Actions インスタンスを、テスト目的でサンドボックスと共に使用できるようにすることができます。

アクションインスタンスを設定する場合、Salesforce サンドボックスで動作させるか、Salesforce 本番で動作させるかを決定する必要があります。 これは、Salesforce ではそれぞれに対し異なるエンドポイントを使用し、アクションではユーザの有効化と認証に Salesforce への接続を使用するからです。

Salesforce サンドボックスインスタンスと連携するように Actions インスタンスを設定するには、以下の手順に従います。

>[!NOTE]
>
>詳しくは、ユーザが [Actions シートをアクティブ化](/help/marketo/product-docs/marketo-sales-insight/actions/getting-started/sales-insight-actions-user-onboarding-checklist.md){target="_blank"}する方法を参照してください。 また、ユーザが [Salesforce を使用して認証](/help/marketo/product-docs/marketo-sales-insight/actions/admin/auto-login-from-salesforce.md){target="_blank"}する方法も参照してください。 さらに、ユーザにメールとパスワードによる認証を行わせる場合について詳しくは、[ログイン管理の設定の記事](/help/marketo/product-docs/marketo-sales-insight/actions/admin/login-management-settings.md){target="_blank"}を参照してください。

## Marketo サンドボックスにプロビジョニングするアクションインスタンスのリクエスト {#request=an-actions-instance}

セールスインサイトアクションは、リクエストがない限り、Marketo サンドボックスのインスタンスでは有効化されません。 リクエストを送信するには、アドビのアカウントチーム（担当のアカウントマネージャー）にお問い合わせください。

## Marketo サンドボックスの Actions アカウントをプロビジョニング {#provision-your-actions-account}

Marketo サンドボックスで Actions を有効にすると、以下の手順に従って新しいインスタンスをアクティブ化する必要があります。

1. Marketo サンドボックスインスタンスにログインします。

1. **管理者**&#x200B;に移動します。

1. 「**セールスインサイト**」を選択します。

1. 「**Actions の設定**」を選択します。

   >[!IMPORTANT]
   >
   >メールアドレスは、サンドボックスと本番の両方を通じて、1 つのアクションインスタンスにしか使用できません。 実稼動環境とサンドボックス全体で複数のインスタンスにアクセスする必要がある管理者の場合は、それぞれに異なるメールアドレスを使用する必要があります。

1. プロビジョニングカードで、セールスインサイトアクションインスタンスに招待するユーザを選択します。

## アクションインスタンスの有効化 {#activate-your-actions-instance}

アクションインスタンスは、Salesforce 本番アカウントで有効化する必要があります。 アクティベートした後、Salesforce サンドボックスアカウントに切り替えることができます。

1. 送信された招待を見つけます。

1. **使用を開始**&#x200B;リンクをクリックします。

1. Salesforce 本番稼働インスタンスで有効化します。

1. プロンプトの指示に従ってアカウントを設定します。 概要について詳しくは、[ユーザーのオンボーディングに関する記事](/help/marketo/product-docs/marketo-sales-insight/actions/getting-started/sales-insight-actions-user-onboarding-guide.md){target="_blank"}を参照してください。

## Salesforce サンドボックスインスタンスと互換性のあるアクションインスタンスの準備 {#prepare-your-actions-instance}

アクションでは、まず Salesforce の本番ユーザーで新しいインスタンスを有効化する必要があります。 アクティブ化したら、次の手順に従ってインスタンスを Salesforce サンドボックスと互換性のあるものに準備できます。

1. ログイン設定を「すべてのログイン方法」に更新して、必要に応じてユーザ名とパスワードでログインできるようにします。 必要に応じて、すべてを設定した後に、これを「Salesforce のみ」に戻すことができます。 [その方法について詳しくは、こちらを参照してください](/help/marketo/product-docs/marketo-sales-insight/actions/admin/login-management-settings.md){target="_blank"}。

1. Salesforce 本番環境から切断し、Salesforce サンドボックスに接続します。 [接続方法について詳しくは、こちらを参照してください](/help/marketo/product-docs/marketo-sales-insight/actions/crm/salesforce-integration/connect-your-sales-insight-actions-account-to-salesforce.md){target="_blank"}。 手順 3 では、「Salesforce」ではなく「サンドボックス」を選択します。 既に接続している場合は、「Salesforceの接続とカスタマイズ」タブに接続を解除するオプションが表示されます。

>[!NOTE]
>
>Salesforce インスタンスにカスタムドメインがある場合は、Salesforce に接続する前や、Actions にログインする前に、Salesforce インスタンスにログインすることをお勧めします。

## Salesforce サンドボックスとの互換性を持たせるためのアクションインスタンス変換のリクエスト {#request-your-actions-instance-be-converted}

1. [Marketo Engage サポート &#x200B;](https://experienceleague.adobe.com/support/v2/?lang=ja){target="_blank"}に連絡して、新しいSales Insight Actions インスタンスをSalesforce サンドボックスと互換性があるように設定するようにリクエストしてください。

1. toutapp.com/login ページの「Salesforce でログイン」ボタンを使用してログインし、すべてが正しく設定されていることをテストします。

   ![](assets/set-up-a-sales-insight-actions-sandbox-1.png)

   >[!TIP]
   >
   >この時点で問題が発生した場合は、パスワードのリセットをリクエストし、パスワードを使用してアカウントに再度アクセスできます。

これで、インスタンスを Salesforce サンドボックスインスタンスで使用する準備が整いました。 Salesforce から [Salesforce 自動ログイン](/help/marketo/product-docs/marketo-sales-insight/actions/admin/auto-login-from-salesforce.md){target="_blank"}を使用する場合は、[ログイン管理の設定](/help/marketo/product-docs/marketo-sales-insight/actions/admin/login-management-settings.md){target="_blank"}で「Salesforce のみ」に切り替えることができます。

>[!NOTE]
>
>* [セールスインサイトアクションアカウントを Salesforce に接続](/help/marketo/product-docs/marketo-sales-insight/actions/crm/salesforce-integration/connect-your-sales-insight-actions-account-to-salesforce.md){target="_blank"}
>* [セールスインサイトアクションのユーザーオンボーディングガイド](/help/marketo/product-docs/marketo-sales-insight/actions/getting-started/sales-insight-actions-user-onboarding-guide.md){target="_blank"}
>* [Salesforce からの自動ログイン](/help/marketo/product-docs/marketo-sales-insight/actions/admin/auto-login-from-salesforce.md){target="_blank"}
>* [ログイン管理の設定](/help/marketo/product-docs/marketo-sales-insight/actions/admin/login-management-settings.md){target="_blank"}
