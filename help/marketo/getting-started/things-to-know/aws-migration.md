---
description: スケジュール、サービスへの影響、推奨される準備手順など、AWSへの移行がMarketo Engage サブスクリプションにどのような影響を与えるかを説明します。
title: AWSへの移行
feature: Getting Started
exl-id: a4bb6c23-ec63-43ec-9fbe-b1cb3928f233
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: 7bfc0dc0-0151-5cd6-9a7c-88bf3d0d493c
    internal-label: Getting Started
source-git-commit: 3d6924894c5de2b13e55051eb7cb8a7544304e8a
workflow-type: tm+mt
source-wordcount: '1459'
ht-degree: 5%
---
# AWSへの移行 {#aws-migration}

今後数か月で、すべてのMarketo Engage サブスクリプションがプライベートデータセンターからAWS パブリッククラウドに移行され、信頼性、スケーラビリティ、スピードが向上します。

[移行](#identify)の約30日前に、メールとアプリ内通知が届きます。 このガイドを使用して準備を進めます。

## 推奨されるアクション {#actions}

移行期間中、すべてのMarketo Engage サービスは利用できなくなります。 ビジネスへの影響を軽減するには、次の手順に従うことをお勧めします。

* **リード/人物**&#x200B;を作成または更新するか、人物レコードを変更するプロセスを実行しないでください。

* **スケジュールされたすべての施策が一時停止されるため、フォローオンプロセス**&#x200B;をトリガーしないでください。

* **Marketo Engageとの間でデータを送受信する統合機能**&#x200B;を一時的に無効にします。

* **データのインポートまたはエクスポート、または主要なリード/人物生成キャンペーンを実行しないでください。**

* **ログイン、API アクセス、電子メール送信、web トラッキング、および統合（CRM同期やWebhookなど）のIP アドレスの確認と更新**&#x200B;を行います。

* **新しいIP アドレス**&#x200B;を追加し、現在のIP アドレスをそのまま維持します。 追加するIP アドレスについては、下の[の表](#ip-addresses)を参照してください。

## 期待されるサービス効果 {#impacts}

以下の影響は、お客様の側で対処する必要はありません。

* **CRM統合とLaunchPoint サービス**&#x200B;は無効になりますが、後で自動的に再開する必要があります。
* **ランディングページ、フォーム、データ収集**&#x200B;は利用できなくなり、メンテナンスメッセージが表示されます（以下を参照）。

  ![&#x200B; ダウンタイム中にMarketo Engage ランディングページにアクセスしたときに、お客様に表示されるメッセージ &#x200B;](assets/maintenance-in-progress.png)

>[!IMPORTANT]
>
>[外部フォーム &#x200B;](/help/marketo/product-docs/demand-generation/forms/form-actions/embed-a-form-on-your-website.md){target="_blank"}を使用しており、移行期間中にMarketo Engageが利用できない間に収集したフォーム送信データを失わないようにしたい場合は、事前に[Adobe サポート &#x200B;](https://experienceleague.adobe.com/en/support){target="_blank"} **少なくとも2営業日**&#x200B;までにお問い合わせください。フォーム IDとサブスクリプションのMunchkin IDを入力してください。

## データセンター/ポッドの特定 {#identify}

以下のスケジュールを確認する前に、[&#x200B; サブスクリプションが配置されているデータセンターとポッド/サーバーを](/help/marketo/getting-started/things-to-know/system-status-notifications.md#identify){target="_blank"}特定する方法を説明します。

## スケジュール {#schedule}

新しい日付とデータセンター/ポッド情報は定期的に追加または変更されるので、このスケジュールを監視して更新します。 オプトアウトするオプションも、移行を別の日付に移行することをリクエストするオプションもありません。

何らかの理由で移行が失敗した場合は、通知が送信され、Adobeがスケジュールを変更します。

+++2026年のスケジュール

### 2026年7月 {#july-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">日付</th>
   <th style="width:25%">データセンター/ポッド</th>
   <th style="width:25%">時間</th>
   <th style="width:25%">ステータス</th>
  </tr>
  <tr>
   <td>2026年7月8日（PT）</td>
   <td>AB69<br>
   AB64</td>
   <td>午後5時（太平洋夏時間）<br>
   午後6時（太平洋夏時間）</td>
   <td>完了<br>
   完了日</td>
  </tr>
  <tr>
   <td>2026年7月9日（PT）</td>
   <td>AB70</td>
   <td>午後5時（太平洋夏時間）</td>
   <td>完了</td>
  </tr>
  <tr>
   <td>2026年7月11日（PT）</td>
   <td>AB46</td>
   <td>午前10時（太平洋夏時間）</td>
   <td>完了</td>
  </tr>
  <tr>
   <td>2026年7月13日（PT）</td>
   <td>NLD101</td>
   <td>午前10時（太平洋夏時間）</td>
   <td>完了</td>
  </tr>
  <tr>
   <td>2026年7月15日（PT）</td>
   <td>NLD102<br>
   NLD104</td>
   <td>午前10時（太平洋夏時間）<br>
   午前11時（太平洋夏時間）</td>
   <td>完了<br>
   完了日</td>
  </tr>
  <tr>
   <td>2026年7月17日（PT）</td>
   <td>NLD103<br>
   NLD105</td>
   <td>午前10時（太平洋夏時間）<br>
   午前11時（太平洋夏時間）</td>
   <td>完了<br>
   完了日</td>
  </tr>
  <tr>
   <td>2026年7月21日（PT）</td>
   <td>AB54</td>
   <td>午後5時（太平洋夏時間）</td>
   <td>完了</td>
  </tr>
  <tr>
   <td>2026年7月23日（PT）</td>
   <td>AB48</td>
   <td>午後5時（太平洋夏時間）</td>
   <td>完了</td>
  </tr>
  <tr>
   <td>2026年7月31日（PT）</td>
   <td>AB43</td>
   <td>午後3時（太平洋夏時間）</td>
   <td>完了</td>
  </tr>
  </tbody>
</table>

### 2026年8月 {#aug-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">日付</th>
   <th style="width:25%">データセンター/ポッド</th>
   <th style="width:25%">時間</th>
   <th style="width:25%">ステータス</th>
  </tr>
  <tr>
   <td>2026年8月12日（PT）</td>
   <td>AB61<br>
   AB17</td>
   <td>午後3時（太平洋夏時間）<br>
   午後4時（太平洋夏時間）</td>
   <td>完了<br>
   完了日</td>
  </tr>
  <tr>
  <td>2026年8月13日（PT）</td>
   <td>AB68</td>
   <td>午後4時（太平洋夏時間）</td>
   <td>完了</td>
  </tr>
  <tr>
   <td>2026年8月20日（PT）</td>
   <td>AB42</td>
   <td>午後5時（太平洋夏時間）</td>
   <td>完了</td>
  </tr>
  <tr>
   <td>2026年8月26日（PT）</td>
   <td><i>AB40</i><br>
   AB50</td>
   <td><i>PDT</i><br>午後5時
   午後6時（太平洋夏時間）</td>
   <td><i>延期（未定） </i><br>
   完了</td>
  </tr>
  <tr>
   <td>2026年8月28日（PT）</td>
   <td><i>AB53</i><br>
   AB56</td>
   <td><i>PDT</i><br>午後3時
   午後4時（太平洋夏時間）</td>
   <td><i>延期（未定） </i><br>
   完了</td>
  </tr>
  </tbody>
</table>

### 2026年9月 {#sep-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">日付</th>
   <th style="width:25%">データセンター/ポッド</th>
   <th style="width:25%">時間</th>
   <th style="width:25%">ステータス</th>
  </tr>
  <tr>
   <td>2026年9月8日（PT）</td>
   <td>AB01<br>
   AB02</td>
   <td>午後5時（太平洋夏時間）<br>
   午後6時（太平洋夏時間）</td>
   <td>完了<br>
   完了日</td>
  </tr>
  <tr>
   <td>2026年9月10日（PT）</td>
   <td>AB03</td>
   <td>午後5時（太平洋夏時間）</td>
   <td>完了</td>
  </tr>
  <tr>
   <td>2026年9月15日（PT）</td>
   <td>AB05</td>
   <td>午後5時（太平洋夏時間）</td>
   <td>完了</td>
  </tr>
  <tr>
   <td>2026年9月17日（PT）</td>
   <td>AB07</td>
   <td>午後5時（太平洋夏時間）</td>
   <td>完了</td>
  </tr>
  <tr>
   <td>2026年9月22日（PT）</td>
   <td>AB09</td>
   <td>午後5時（太平洋夏時間）</td>
   <td>完了</td>
  </tr>
  <tr>
   <td>2026年9月25日（PT）</td>
   <td><i>AB10</i><br>
   AB11</td>
   <td><i>PDT</i><br>午後4時
   午後5時（太平洋夏時間）</td>
   <td><i>延期（未定） </i><br>
   完了</td>
  </tr>
  <tr>
   <td>2026年9月29日（PT）</td>
   <td><i>AB14</i></td>
   <td><i>午後6時（太平洋夏時間）</i></td>
   <td><i>延期（未定）</i></td>
  </tr>
  </tbody>
</table>

### 2026年10月 {#oct-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">日付</th>
   <th style="width:25%">データセンター/ポッド</th>
   <th style="width:25%">時間</th>
   <th style="width:25%">ステータス</th>
  </tr>
  <tr>
   <td>2026年10月1日（PT）</td>
   <td>AB16</td>
   <td>午後6時（太平洋夏時間）</td>
   <td>完了</td>
  </tr>
  <tr>
   <td>2026年10月9日（PT）</td>
   <td>AB19<br>
   AB22</td>
   <td>午後4時（太平洋夏時間）<br>
   午後5時（太平洋夏時間）</td>
   <td>完了<br>
   完了日</td>
  </tr>
  <tr>
   <td>2026年10月16日（PT）</td>
   <td>AB23</td>
   <td>午後4時（太平洋夏時間）</td>
   <td>完了</td>
  </tr>
   <tr>
   <td>2026年10月21日（PT）</td>
   <td>AB38</td>
   <td>午後5時（太平洋夏時間）</td>
   <td>完了</td>
  </tr>
  <tr>
   <td>2026年10月22日（PT）</td>
   <td>AB51<br>
   AB52</td>
   <td>午後5時（太平洋夏時間）<br>
   午後6時（太平洋夏時間）</td>
   <td>完了<br>
   完了日</td>
  </tr>
  <tr>
   <td>2026年10月28日（PT）</td>
   <td>AB15<br>
   AB25</td>
   <td>午後5時（太平洋夏時間）<br>
   午後6時（太平洋夏時間）</td>
   <td>完了<br>
   完了日</td>
  </tr>
  </tbody>
</table>

### 2026年11月 {#nov-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">日付</th>
   <th style="width:25%">データセンター/ポッド</th>
   <th style="width:25%">時間</th>
   <th style="width:25%">ステータス</th>
  </tr>
  <tr>
   <td>2026年11月6日（PT）</td>
   <td>AB18</td>
   <td>午後4時（太平洋標準時）</td>
   <td>完了</td>
  </tr>
  <tr>
   <td>2026年11月18日（PT）</td>
   <td><i>SJ14</i></td>
   <td><i>午後5時（太平洋標準時）</i></td>
   <td><i>延期（未定）</i></td>
  </tr>
  <tr>
   <td>2026年11月20日（PT）</td>
   <td>AB44<br>
   SJ38</td>
   <td>午後5時（太平洋標準時）<br>
   午後6時（太平洋標準時）</td>
   <td>完了<br>
   完了日</td>
  </tr>
  </tbody>
</table>

+++

<table>
 <tbody>
  <tr>
   <th style="width:25%">日付</th>
   <th style="width:25%">データセンター/ポッド</th>
   <th style="width:25%">時間</th>
   <th style="width:25%">ステータス</th>
  </tr>
  <tr>
   <td>2027年1月14日（PT）</td>
   <td>SJ01<br>
   ABQ</td>
   <td>午後4時（太平洋標準時）<br>
   午後5時（太平洋標準時）</td>
   <td>予定通り<br>
   予定通り</td>
  </tr>
  <tr>
   <td>2027年1月20日</td>
   <td>AB04<br>
   SJ19</td>
   <td>午後4時（太平洋標準時）<br>
   午後5時（太平洋標準時）</td>
   <td>予定通り<br>
   予定通り</td>
  </tr>
  <tr>
   <td>2027年1月22日</td>
   <td>SJ27<br>
   AB21</td>
   <td>午後4時（太平洋標準時）<br>
   午後5時（太平洋標準時）</td>
   <td>予定通り<br>
   予定通り</td>
  </tr>
  <tr>
   <td>2027年1月27日</td>
   <td>SJ03<br>
   AB12</td>
   <td>午後4時（太平洋標準時）<br>
   午後5時（太平洋標準時）</td>
   <td>予定通り<br>
   予定通り</td>
  </tr>
  <tr>
   <td>2027年1月29日</td>
   <td>SJ39<br>
   SJ29</td>
   <td>午後4時（太平洋標準時）<br>
   午後5時（太平洋標準時）</td>
   <td>予定通り<br>
   予定通り</td>
  </tr>
  </tbody>
</table>

## 追加するIP アドレス {#ip-addresses}

お客様の組織がIP許可リスト、ファイアウォール、アクセス制御リスト、セキュリティグループ、またはMarketo Engageからの接続を受け入れるように設定された他のサーバーまたはサードパーティサービスを使用している場合は、IT部門と協力して、データセンターの次の表に示すIP アドレスを追加します。

<table>
<tbody>
<tr>
  <th style="width:25%">データセンター</th>
  <th style="width:75%">IP アドレス</th>
</tr>
<tr>
  <td>AB</td>
  <td>54.160.246.246<br>
  54.237.141.197<br>
  52.20.211.99</td>
</tr>
<tr>
  <td>NLD</td>
  <td>34.247.24.245<br>
18.200.201.81<br>
54.220.138.65</td>
</tr>
<tr>
  <td>SJ</td>
  <td>54.212.167.17<br>
35.165.244.220<br>
44.235.171.179</td>
</tr>
</tbody>
</table>

## アップデートとサポート {#support}

最新情報は、このページをブックマークしてください。

ステータスの更新については、移行の開始時および完了時に[購読して受信することができます](https://experienceleague.adobe.com/en/docs/marketo/using/getting-started/things-to-know/system-status-notifications){target="_blank"}。 移行期間中に[status.adobe.com](https://status.adobe.com/ja){target="_blank"}にアクセスすることもできます。

ご不明な点がある場合は、Admin Consoleのサポートポータルまたは[Experience League](https://experienceleague.adobe.com/en/support){target="_blank"}からAdobe サポートにお問い合わせください。

## よくある質問 {#faq}

**データはどこに保存されていますか？**

Marketoのユーザーデータはすべて、Amazon Web Services（AWS）に保存されています。 Marketoは、インフラストラクチャを自社の物理データセンターからAWSのエンタープライズグレードのクラウドプラットフォームに移行しました。

**個人データの具体的な保存場所は？**

個人データは、AWSのフルマネージドリレーショナルデータベースサービスであるAmazon Auroraに保存されます。 Auroraは、ハードウェアの障害、ストレージの低下、およびローカライズされたインフラストラクチャのイベントから個人データを保護するために、AWSリージョン内の3つの別々のアベイラビリティゾーンに6つの方法でデータを複製します。

**ストレージ環境の所有者は誰ですか？**

ストレージインフラストラクチャは、Amazon Web Services（AWS）が所有および運用します。 Adobe（Marketo）は、AWSのお客様として、共通の責任モデルの下で運用されます。AWSは、基盤となるインフラストラクチャのセキュリティと可用性を担当し、Adobeは、その中で実行されるデータとアプリケーションのセキュリティを担当します。

**実稼動環境、バックアップ/DRの場所、およびストレージ テクノロジーの詳細を教えてください。**

Marketoでは、主要なデータベーステクノロジーとして、AWSによって完全に管理されるクラウドネイティブなリレーショナルデータベースエンジンであるAmazon Auroraを使用しています。 Auroraは計算とストレージを切り離し、実稼動領域内の3つのアベイラビリティゾーンにわたって6つの方法でデータを自動的にレプリケートし、書き込み操作を確認するには4つのコピーのクォーラムが必要です。

Auroraは、Amazon S3への継続的な自動バックアップもリアルタイムで実行し、設定された保持ウィンドウ内でPoint-in-Time Recovery （PITR）を任意の秒間に有効にします。

現時点では、MarketoのAurora デプロイメントは、クロスリージョンのレプリケーションなしで、1つのAWS リージョン内で動作します。 本番データは指定された地域インフラストラクチャ内に残り、災害復旧は、セカンダリ地域への地理的フェイルオーバーではなく、Auroraのマルチ AZ ストレージの冗長性と継続的なバックアップを通じて提供されます。 これは、MarketoのAWSインフラストラクチャが成熟するにつれて、さらに評価される可能性があります。

**ダウンタイム中に登録解除はどのように処理されますか？**

標準およびリスト登録解除（メールクライアントから）は引き続き受け取られ、移行後まもなく処理されます。

**一時停止キャンペーンに代わるものはありますか？**

はい。 ユーザーが前進するのを防ぎたいが、受信データを失いたくない場合は、次のオプションを検討します。

* 選択肢ステップを追加：キャンペーンを無効にする代わりに、キャンペーンをアクティブのままにしますが、[&#x200B; フローステップ &#x200B;](https://experienceleague.adobe.com/en/docs/marketo/using/product-docs/core-marketo-concepts/smart-campaigns/flow-actions/wait/wait-overview){target="_blank"}またはフローの最上部にある即時の「何もしない」ステップを追加します。 ユーザーをこの一時停止された状態に誘導する[選択ルール &#x200B;](https://experienceleague.adobe.com/en/docs/marketo/using/product-docs/core-marketo-concepts/smart-campaigns/flow-actions/use-add-choice-in-a-flow-step){target="_blank"}を設定し、準備ができたら選択ルールを更新します。
* フローから削除：既にキャンペーンに参加しているユーザーが、その進行状況を停止する必要がある場合は、[&#x200B; フローから削除](https://experienceleague.adobe.com/en/docs/marketo/using/product-docs/core-marketo-concepts/smart-campaigns/flow-actions/remove-from-flow){target="_blank"} アクションを使用して、キャンペーンのトリガーを永続的に無効にすることなくユーザーを削除します。
* バッチ方式による代替案：瞬時のルーティングや回答が必要なく、夜間またはスケジュールされた間隔で処理したい場合は、トリガーキャンペーンをバッチキャンペーンに変換することを検討してください。
