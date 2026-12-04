---
unique-page-id: 2359828
description: Marketo ランディングページにSSLを追加する方法について説明します。 安全なランディングページ URLのHTTPSを有効にします。
title: ランディングページへの SSL の追加
exl-id: 8271d9fe-0575-430c-97c7-407e4b78cf1d
feature: Landing Pages
TQID: 'https://experienceleague.adobe.com/BqMzRWEHpZjd1Ju-o0xCzNKIXpfUYyifWYGKHNqfs0o'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
  - id: c2dbad80-0f5c-4d96-a798-2a65f93b8721
    internal-label: Assets
subfeature_v2:
  - id: edda586e-0147-48f2-b791-992622a00783
    internal-label: Landing pages
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '863'
ht-degree: 65%
---
# ランディングページへの SSL の追加 {#add-ssl-to-your-landing-pages}

SSL（Secure Socket Layer）暗号化を使用すると、Marketo Engage インスタンスのすべてのランディングページをセキュリティで保護できます。

Web フォームに入力する場合、または Marketo Engage がホストするランディングページを訪問する場合、デフォルトでは、情報はセキュリティで保護されていないプロトコル（HTTP）を使用して送信されます。 会社のポリシーによっては、Marketo に送信される情報を（HTTPS）を使用して保護する必要が生じる場合があります。 例えば、`http://info.mydomain.com/` へのアクセスは `https://info.mydomain.com/` になります。

Marketo Engage では、デフォルトで、セキュリティで保護されていない HTTP プロトコルを使用して「訪問した web ページ」と「Web ページのリンクをクリック」をトラッキングします。 トラッキングリンクを独自の証明書で保護したい場合は、その機能を利用できるようにするために、Marketo に共有されていない別のサーバーを構築してもらう必要があります。 取引先責任者とのやり取りのあらゆる側面を保護するということは、通常、ランディングページとトラッキングリンクの両方を保護することを意味します。

>[!IMPORTANT]
>
>SSLを追加する前に、必ず追加が許可されているドメインの合計数を契約で確認してください。 さもないと、料金が発生する場合があります。 情報が見つからない場合は、詳細についてアドビのアカウントチーム（アドビ担当営業または販売店）にお問い合わせください。

## SSL 証明書を有効にする {#enable-ssl-certification}

ランディングページのルールの一部として作成したすべてのドメインエイリアスに SSL を自動的に追加します。

1. 「**管理者**」領域に移動します。

   ![](assets/add-ssl-to-your-landing-pages-1.png)

1. ツリーから&#x200B;**ランディングページ**&#x200B;を選択します。 「**ルール**」タブで、「**新規**」ドロップダウンをクリックし、「**新規ドメインエイリアス**」を選択します。

   ![](assets/add-ssl-to-your-landing-pages-2.png)

1. _ドメインエイリアス_&#x200B;と&#x200B;_デフォルトページ_&#x200B;を入力します。 「**SSL 証明書を生成**」チェックボックスを選択します。 完了したら「**作成**」をクリックします。

   ![](assets/add-ssl-to-your-landing-pages-3.png)

このドメインの SSL 証明書が自動的に追加されます。

## デフォルトドメインの SSL の有効化 {#enable-ssl-default-domain}

デフォルトドメインの SSL を有効にするには、次の手順に従います。

1. 「**管理**」セクションで、「**ランディングページ**」を選択します。 「_設定_」の横のオレンジ色の「**編集**」ボタンをクリックします。

   ![](assets/add-ssl-to-your-landing-pages-4.png){width="800" zoomable="yes"}

   >[!NOTE]
   >
   >必要に応じて、ここでドメイン名を変更することもできます（有効なドメインが必要です）。

1. 「SSL 証明書を生成」チェックボックスを選択し、「保存」をクリックします。

   ![](assets/add-ssl-to-your-landing-pages-5.png)

>[!NOTE]
>
>SSLがREADY状態になるまでに最大3分かかる場合があります。 ページを更新して、変更内容を表示します。

## 既存のドメインのエイリアスへのSSLの編集 {#edit-ssl-existing-domain}

既存のドメインエイリアスのSSLを有効にするには、次の手順に従います。

1. _[!UICONTROL 管理者]_&#x200B;領域から、左側のナビゲーションで&#x200B;**[!UICONTROL 統合]**&#x200B;を展開し、**[!UICONTROL ランディングページ]**&#x200B;を選択します。

1. ページで、上部の「**[!UICONTROL ルール]**」タブを選択します。

1. 編集するドメインエイリアス行をSelectし、上部の&#x200B;**[!UICONTROL Add SSL]**&#x200B;をクリックします。

   ![管理領域 – 統合/ ランディングページ – ルール タブ – ドメインエイリアスを選択](./assets/admin-landing-pages-rules-add-ssl.png){width="800" zoomable="yes"}

1. ダイアログで、「**[!UICONTROL 確認]**」をクリックします。

   ![SSLの追加 – 確認](./assets/generate-ssl-cert-confirm.png){width="400"}

>[!NOTE]
>
>SSLがREADY状態になるまでに最大3分かかる場合があります。 ページを更新して、変更内容を表示します。

## エラーメッセージ {#error-messages}

受信する可能性のあるエラーメッセージとその定義を以下に示します。

<table><thead>
  <tr>
    <th>エラー</th>
    <th>詳細</th>
  </tr></thead>
<tbody>
<tr>
    <td><i>ドメインが既に存在します。</i></td>
    <td>同じ名前のドメインが既に存在します。​</td>
  </tr>
  <tr>
    <td><i>ドメインがデフォルトのドメインにマッピングされていません。</i></td>
    <td>カスタムドメインがデフォルトのドメインに正しくマッピングされていません。 ドメインマッピング設定を確認し、DNS 設定が正しいデフォルトのドメインを指していることを確認してください。</td>
  </tr>
  <tr>
    <td><i>サポートされていないCAA レコードが原因で、SSL証明書を発行できませんでした。 IT部門にCAA レコードの更新を依頼する。</i></td>
    <td>CAA レコードが最新ではありません。 Marketo Engageで管理されたSSL証明書を使用する場合、CAA レコードをベンダーが推奨する証明書に更新する必要があります。 CAA レコードを更新するには、IT部門にお問い合わせください。 詳細については、<a href="https://nation.marketo.com/t5/product-blogs/changes-to-marketo-engage-secured-domains-platform/ba-p/329305#M2246">このページ </a>を参照してください。</td>
  </tr>
  <tr>
    <td><i>SSL 証明書は既に発行されています。</i></td>
    <td>このカスタムドメインには、SSL 証明書が既に存在します。 証明書の有効期限が切れているか、再発行が必要な場合を除き、これ以上のアクションは必要ありません。</td>
  </tr>
  <tr>
    <td><i>デフォルトのドメインが見つかりませんでした。 サポートにお問い合わせください。</i></td>
    <td>デフォルトのドメインを見つけようとした際に問題が発生しました。 調査してもらえるよう、サポートにお問い合わせください。</td>
  </tr>
  <tr>
    <td><i>ドメインの作成中に予期しないエラーが発生しました。 サポートにお問い合わせください。</i></td>
    <td>予期しないエラーが発生しました。 ログとエラーの詳細を収集し、問題を<a href="https://experienceleague.adobe.com/support/v2/?lang=ja" target="_blank">Marketo サポート</a>にエスカレートしてください。</td>
  </tr>
</tbody></table>

## 注意事項 {#things-to-note}

* **Marketo EngageへのドメインのDNS マッピング**: UIにドメインを追加する前に、CNAMEを[Marketoが提供するドメインにマッピングする必要があります](https://experienceleague.adobe.com/ja/docs/marketo/using/getting-started/initial-setup/setup-steps#customize-your-landing-page-urls-with-a-cname){target="_blank"}。

* **カスタム SSL**：カスタム SSL が必要な場合は、[サポートチケット](https://experienceleague.adobe.com/support/v2/?lang=ja){target="_blank"}を送信してください。 SSL 作成にセルフサービスチェックボックスを使用しないでください。

* **既存の SSL**：ドメインの追加中に、事前に手動で作成した可能性のある既存の SSL がシステムによってチェックされます。 この検証が発生した場合は、SSL 作成を選択せずにドメインを作成すると、SSL が接続されます。 詳細またはオプションについては、[&#x200B; サポート &#x200B;](https://experienceleague.adobe.com/support/v2/?lang=ja){target="_blank"}にお問い合わせください。

* **ドメインの削除**: ドメイン **を自動的に削除しても、SSL証明書は削除されません**。 このガードレールは、web サイトに SSL 証明書がない結果となるユーザーエラーを防ぎます。 SSL証明書を削除する場合は、[&#x200B; サポートにお問い合わせください](https://experienceleague.adobe.com/support/v2/?lang=ja){target="_blank"}。
