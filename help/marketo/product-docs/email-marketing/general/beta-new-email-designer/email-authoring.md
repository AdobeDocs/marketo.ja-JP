---
description: 新しいEmail Designerでのメール作成について説明します。 Marketo Engageでは、電子メールの作成、パーソナライズ、プレビューをおこなうことができます。
title: メールオーサリング
hide: true
feature: Email Editor
exl-id: bfa8d9c2-93d7-494c-ac5e-f743894c58e7
TQID: 'https://experienceleague.adobe.com/7T6TgUOssFcO0aVuuIMYryuRgYw0YSD7oPNUy7drlDs'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: a7170d27-32ab-462b-a333-269abc654483
    internal-label: Smart Campaigns
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: d65b4a73-87a3-4d56-b638-74e74d9939ce
    internal-label: Design Studio
  - id: ed6be6bb-75bb-4ea9-9a42-3bcaa65e1bcc
    internal-label: Personalization
  - id: f82558ea-6af5-44eb-a424-5b3389abb0a3
    internal-label: Templates
  - id: c2dbad80-0f5c-4d96-a798-2a65f93b8721
    internal-label: Assets
subfeature_v2:
  - id: d0251300-e25f-466f-9856-7e11ce8fa7aa
    internal-label: Smart lists
  - id: efc9a24a-a6a4-449d-a3e6-44f6c74dfd46
    internal-label: Adobe Identity Management
  - id: eeae636f-f283-4051-94f0-4d74945464fb
    internal-label: Email Editor
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '1545'
ht-degree: 8%
---
# メールオーサリング {#email-authoring}

新しいMarketo Engage Email Designerでメールを作成、パーソナライズ、プレビューする方法について説明します。

>[!IMPORTANT]
>
>この記事は、新しいMarketo Engage Email Designer ベータ版のメンバーのみが対象です。 配布しないでください。

>[!PREREQUISITES]
>
>新しい電子メールデザイナーにアクセスするには、Marketo Engage サブスクリプションを[Adobe Identity Management System （IMS） &#x200B;](https://experienceleague.adobe.com/ja/docs/marketo/using/product-docs/administration/marketo-with-adobe-identity/adobe-identity-management-overview)に移行する必要があります。 まだ移行しておらず、迅速な対応をリクエストする場合は、アドビのアカウントチーム（担当のアカウントマネージャー）または [Marketo サポート](https://experienceleague.adobe.com/support/v2/?lang=ja)にお問い合わせください。

## メールの作成 {#create-an-email}

1. [Adobe Experience Cloud](https://experienceleague.adobe.com/ja){target="_blank"}経由でMarketo Engageにログインします。

1. My Marketoで、**Design Studio**&#x200B;を選択します。

   ![](assets/create-an-email-1.png)

1. ツリーで、**電子メール（新しいエディター）**&#x200B;を選択します。

   ![](assets/create-an-email-2.png)

1. 「**メールを作成**」ボタンをクリックします。

   ![](assets/create-an-email-3.png)

1. 電子メール名と件名を入力します。 「**作成**」をクリックします。

   ![](assets/create-an-email-4.png)

次はメールのデザインです。

## コンテンツタイプを選択 {#choose-your-content-type}

1. 作成した電子メールで、**電子メールコンテンツを追加**&#x200B;をクリックします。

   ![](assets/choose-your-content-type-1.png)

1. 「_メールを作成_」ページが読み込まれます。 いくつかのオプションから選択できます。

* ビジュアルメールエディターを使用して[&#x200B; ゼロからデザイン &#x200B;](#design-from-scratch)

* [HTMLまたはzip ファイルを使用して、独自のHTML](#import-html)を読み込む

* [既存のテンプレートをSelect](#choose-a-template) （サンプルのいずれか1つ、または既に保存したもの）

### ゼロからデザイン {#design-from-scratch}

メールエディターをゼロから作成する場合は、次のオプションを使用してコンテンツを定義します。

1. _メールを作成_ ページで、**ゼロからデザイン**&#x200B;を選択します。

1. メールに[構造とコンテンツ &#x200B;](#add-structure-and-content)を追加します。

1. [画像](#add-assets)を追加します。

1. コンテンツを[&#x200B; パーソナライズ &#x200B;](#personalize-content)します。

1. リンクを確認し、[&#x200B; トラッキングを編集](#edit-url-tracking)します。

### HTML の読み込み {#import-html}

既存のHTML コンテンツを読み込んで、メールをデザインできます。 コンテンツには、次のものがあります。

* スタイルシートが組み込まれたHTML ファイル

* HTML ファイル、スタイルシート（.css）および画像を含む.zip ファイル

>[!NOTE]
>
>.zip ファイル構造に制限はありません。 ただし、.zip フォルダーのツリー構造に合わせて、相対参照を指定する必要があります。

1. テンプレートページの「**HTMLを読み込み**」を選択します。

1. 目的のHTMLまたは.zip ファイルをドラッグ&amp;ドロップし（またはコンピューターからファイルを選択）、**読み込み**&#x200B;をクリックします。

   ![](assets/authoring-import-your-html-1.png)

>[!NOTE]
>
>HTML コンテンツがアップロードされると、コンテンツは互換性モードになります。 このモードでは、テキストのパーソナライズ、リンクの追加、コンテンツへのアセットの追加のみを行うことができます。

[&#x200B; ビジュアルメールエディターツール &#x200B;](#add-structure-and-content)を使用して、インポートしたコンテンツに必要な変更を加えることができます。

### テンプレートの選択 {#choose-a-template}

テンプレートには2種類あります。

* **サンプルテンプレート**: Marketo Engageには、すぐに使える4つのメールテンプレートが用意されています。

* **保存したテンプレート**：テンプレート メニューを使用してゼロから作成したテンプレート、またはテンプレートとして保存するために作成した電子メールです。

>[!BEGINTABS]

>[!TAB  サンプルテンプレート ]

電子メールテンプレートデザインをすぐに始められるように、すぐに使えるテンプレートのひとつを選択しましょう。

1. 「サンプルテンプレート」タブはデフォルトで開いています。

1. 使用するテンプレートをSelectします。

   ![](assets/authoring-sample-templates-1.png)

1. 「**このテンプレートを使用**」をクリックします。

   ![](assets/authoring-sample-templates-2.png)

1. ビジュアルコンテンツデザイナーを使用して、必要に応じてコンテンツを編集します。

>[!TAB 保存されたテンプレート ]

1. 「**保存したテンプレート**」タブをクリックし、目的のテンプレートを選択します。

   ![](assets/authoring-saved-templates-1.png)

1. 「**このテンプレートを使用**」をクリックします。

   ![](assets/authoring-saved-templates-2.png)

1. ビジュアルコンテンツデザイナーを使用して、必要に応じてコンテンツを編集します。

>[!ENDTABS]

## 構造とコンテンツの追加 {#add-structure-and-content}

1. コンテンツの作成または変更を開始するには、構造からアイテムをキャンバスにドラッグ&amp;ドロップします。 右側のペインで設定を編集します。

   >[!TIP]
   >
   >n:n列コンポーネントをSelectして、選択した列数（3 ～ 10個）を指定します。 列の下にある矢印を移動して、各列の幅を定義することもできます。

   ![](assets/authoring-add-structure-and-content-1.png)

   >[!NOTE]
   >
   >各列のサイズは、構造コンポーネントの全幅の10%未満にすることはできません。 削除できるのは空の列のみです。

1. 「コンテンツ」セクションから、目的の項目をドラッグして、1つ以上の構造コンポーネントにドロップします。

   ![](assets/authoring-add-structure-and-content-2.png)

1. 各コンポーネントは、「設定」タブまたは「スタイル」タブでカスタマイズできます。 フォント、テキストスタイル、余白などを変更します。

### Assetsを追加 {#add-assets}

Marketo Engage インスタンスの[画像とファイル &#x200B;](/help/marketo/product-docs/demand-generation/images-and-files/add-images-and-files-to-marketo.md){target="_blank"} セクションに保存されている画像を追加します。

>[!NOTE]
>
>現時点では、新しいデザイナーにのみ画像を追加できます。他のファイルタイプは追加できません。

1. 画像にアクセスするには、アセットセレクターアイコンをクリックします。

   ![](assets/authoring-add-assets-1.png)

1. 目的の画像を構造コンポーネントにドラッグ&amp;ドロップします。

   ![](assets/authoring-add-assets-2.png)

   >[!NOTE]
   >
   >既存の画像を置き換えるには、画像を選択し、右側の「設定」タブで「**アセットをSelect**」をクリックします。

### レイヤー、設定、スタイル {#layers-settings-styles}

ナビゲーションツリーを開いて、特定の構造とその列/コンポーネントにアクセスし、より詳細な編集を行います。 アクセスするには、ナビゲーションツリーアイコンをクリックします。

![](assets/authoring-layers-settings-styles-1.png)

次の例では、列で構成される構造コンポーネント内のパディングと垂直方向の整列を調整する手順の概要を示します。

1. 構造コンポーネントの列をカンバスに直接Selectするか、左側に表示されている&#x200B;_ナビゲーションツリー_&#x200B;を使用します。

1. 列ツールバーで、_[!UICONTROL 列をSelect]_ ツールをクリックし、編集するツールを選択します。

   構造ツリーから選択することもできます。 その列の編集可能なパラメーターは、右側の&#x200B;_[!UICONTROL 設定]_ タブと&#x200B;_[!UICONTROL スタイル]_ タブに表示されます。

   ![](assets/authoring-layers-settings-styles-2.png)

1. 列のプロパティを編集するには、右側の「_[!UICONTROL スタイル]_」タブをクリックし、必要に応じて変更します。

   * **[!UICONTROL 背景]**&#x200B;の場合、必要に応じて背景色を変更します。

     透明な背景の場合は、チェックボックスをオフにします。 **[!UICONTROL 背景画像]**&#x200B;設定を有効にして、単色の代わりに画像を背景として使用します。

   * **[!UICONTROL 線形]**&#x200B;の場合、_上位_、_中央_、または&#x200B;_下位_ アイコンを選択します。
   * **[!UICONTROL パディング]**&#x200B;の場合、すべての側面のパディングを定義します。

     Select **[!UICONTROL パディングを調整する場合は、各辺]**&#x200B;ごとに異なるパディングを指定します。 同期を解除するには、_ロック_ アイコンをクリックします。

   * **[!UICONTROL 詳細]** セクションを展開して、列のインラインスタイルを定義します。

   ![](assets/authoring-layers-settings-styles-3.png)

1. 必要に応じてこれらの手順を繰り返し、コンポーネント内の他の列の整列とパディングを調整します。

1. 変更を保存します。

### コンテンツのパーソナライズ {#personalize-content}

トークンは、新しいエディターでは従来と同じように機能しますが、アイコンは異なります。 次の例では、フォールバックテキストを含む名トークンの追加の概要を示しています。

1. テキストコンポーネントをSelectします。 トークンを表示する場所にカーソルを置き、**パーソナライゼーションを追加** アイコンをクリックします。

   ![](assets/authoring-personalize-content-1.png)

1. 目的の[&#x200B; トークンタイプ &#x200B;](/help/marketo/product-docs/demand-generation/landing-pages/personalizing-landing-pages/tokens-overview.md){target="_blank"}をクリックします。

   ![](assets/authoring-personalize-content-2.png)

1. 目的のトークンを検索し、**...** アイコンをクリックします（「+」アイコンをクリックすると、フォールバックテキストのないトークンが追加されます）。

   ![](assets/authoring-personalize-content-3.png)

   >[!NOTE]
   >
   >「代替テキスト」は、デフォルト値の新しいエディター用語です。 例：``{{lead.First Name:default=Friend}}``。 選択したフィールドにユーザーの値がない場合は、このオプションをお勧めします。

1. 代替テキストを設定し、**追加**&#x200B;をクリックします。

   ![](assets/authoring-personalize-content-4.png)

1. 「**保存**」をクリックします。

### URL トラッキングを編集 {#edit-url-tracking}

メール内のリンクでMarketo トラッキング URLを有効にできない場合があります。 これは、宛先ページが URL パラメーターをサポートしておらず、リンク切れになる可能性がある場合などに役立ちます。

1. リンク アイコンをクリックして、メール内のすべてのURLを表示します。

   ![](assets/authoring-edit-url-tracking-1.png)

1. 鉛筆アイコンをクリックして、目的のリンクのトラッキングを編集します。

1. 「**トラッキングタイプ**」ドロップダウンをクリックし、選択します。

   ![](assets/authoring-edit-url-tracking-2.png)

   <table><tbody>
     <tr>
       <td><b>mkt_tokを使用しないトラック</b></td>
       <td>宛先URLでmkt_tok クエリ文字列パラメーターを使用せずに、URLに対するトラッキングをアクティブ化します</td>
     </tr>
     <tr>
       <td><b>mkt_tokを使用したトラック</b></td>
       <td>宛先URLのmkt_tok クエリ文字列パラメーターを使用して、URLに対するトラッキングをアクティブ化します</td>
     </tr>
     <tr>
       <td><b>トラッキングしない</b></td>
       <td>URLのトラッキングを無効にします</td>
     </tr>
   </tbody>
   </table>

1. オプションで、URLにラベルを付けたり、タグを追加したりできます。

1. 終了したら「**保存**」をクリックします。

## アラートを確認 {#check-alerts}

コンテンツをデザインする際に、キー設定が見つからない場合は、画面の右上にアラートが表示されます。

アラートには、次の2種類があります。

**警告**

警告とは、次のような推奨事項やベストプラクティスを指します。

* **オプトアウトリンクがメール本文に存在しません**：登録解除リンクは必須ですが、メール本文に追加することはベストプラクティスです。

>[!NOTE]
>
>[業務用メール &#x200B;](/help/marketo/product-docs/email-marketing/general/functions-in-the-editor/make-an-email-operational.md) （マーケティング以外）に購読解除オプションを追加する必要はありません。

* **HTMLのテキストバージョンが空です**: HTML コンテンツを表示できない場合は、メール本文のテキストバージョンを定義する必要があります。

* **メール本文に空のリンクがあります**：メール内のすべてのリンクが正しいことを確認してください。

* **電子メールのサイズが上限の100 KBを超えています**：最適な配信を行うには、電子メールのサイズが100 KBを超えないようにしてください。

**エラー**

エラーが解決するまで、メールの送信やテストを行うことができません。

* **件名がありません**：電子メールの件名が必要です。

* **メッセージの電子メールバージョンが空です**：このエラーは、電子メールコンテンツが設定されていない場合に発生します。

## メールをテストする {#test-your-email}

メッセージコンテンツを定義したら、テストプロファイルを使用してメッセージをプレビューし、プルーフを送信し、一般的なデスクトップ、モバイル、web ベースのクライアントでのレンダリング方法を制御できます。 パーソナライズされたコンテンツを挿入した場合は、テストプロファイルデータを使用して、メッセージにどのように表示されるかを確認できます。

メールコンテンツをプレビューするには、**コンテンツをシミュレート**&#x200B;をクリックし、テストプロファイルを追加して、テストプロファイルデータを使用してメッセージを確認します。

![](assets/test-your-email-1.png)

## メールの参照 {#reference-an-email}

新しいエディターでメールを作成した後、他のメールと同様に、スマートキャンペーンやスマートリストでメールを参照できます。

* 通常の手順[&#128279;](/help/marketo/product-docs/core-marketo-concepts/smart-lists-and-static-lists/creating-a-smart-list/create-a-smart-list.md)に従って スマートリストで参照します。

* 通常の手順[&#128279;](/help/marketo/product-docs/core-marketo-concepts/smart-campaigns/creating-a-smart-campaign/create-a-new-smart-campaign.md)に従って スマートキャンペーンで参照します。

>[!NOTE]
>
>保存されたメールのみが参照できます。 新しい電子メールデザイナーに「承認済み」ステータスがありません。

>[!MORELIKETHIS]
>
>[電子メールテンプレート &#x200B;](/help/marketo/product-docs/email-marketing/general/beta-new-email-designer/email-templates.md){target="_blank"}：新しいデザイナーで電子メールテンプレートを作成、デザイン、アクセスする方法について説明します。
