---
unique-page-id: 4720433
description: Marketo Engage のプロトコルの設定 - Marketo Engage ドキュメント - 製品ドキュメント​
title: Marketo Engage のプロトコルの設定​
exl-id: cf2fd4ac-9229-4e52-bb68-5732b44920ef
feature: Getting Started
TQID: 'https://experienceleague.adobe.com/n72OlCpE-aAbj1MCQumumk-sh9TUZe-bNpreVmVl2q8'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b13bd2ad-8e65-49e5-9691-2a0d31067b35
    internal-label: Integrations
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: e2290edd-b061-4880-9d79-dee306cf5aa9
    internal-label: Implementation
  - id: ea90ebee-5c84-42d9-8b21-006bdabc95a3
    internal-label: Reporting
  - id: f71e690b-4480-4b67-9ef5-88f42f9cdfdb
    internal-label: Resources
  - id: 7bfc0dc0-0151-5cd6-9a7c-88bf3d0d493c
    internal-label: Getting Started
subfeature_v2:
  - id: d5c7388a-594e-4d15-9b39-98d6ce479e8b
    internal-label: Microsoft Dynamics
  - id: fc9b09fe-b844-4544-887b-e420c3b82065
    internal-label: Webhooks
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '2186'
ht-degree: 82%
---
# Marketo Engage のプロトコルの設定&#x200B;{#configure-protocols-for-marketo-engage}

お客様またはお客様の組織が制限的なファイアウォールまたはプロキシサーバー設定を使用している場合、お客様またはネットワーク管理者は、Adobe Marketo Engage が期待通りに動作するように、特定のドメインおよび IP アドレス範囲を許可する必要が生じる場合があります。

以下のプロトコルの実装に関するヘルプについては、この記事を IT 部門と共有してください。 許可リストを使用して web アクセスを制限する場合は、次のドメイン（アスタリスクを含む）を追加して、すべての Marketo Engage リソースと WebSocket 接続を許可します。&#x200B;

* `*.marketo.com`
* `*.marketodesigner.com`
* `*.mktoweb.com`
* `*.experience.adobe.com`
* `*.adobe.net`

## 手順 1：ランディングページとメールの DNS レコードを作成する {#step-create-dns-records-for-landing-pages-and-email}

**トラッキングリンク CNAME**

マーケティングチームから、新しい CNAME レコードに関する 2 件のリクエストが送信されているはずです。 1 件目はランディングページの URL 用です。これにより、ランディングページは、Adobe Marketo Engage（実際のホスト）ではなく、自社のドメインを反映した URL で表示されます。&#x200B; 2 件目は、Adobe Marketo Engage から送信されるメールに含まれるトラッキングリンク用です。&#x200B;

`1` **ランディングページ用の CNAME の追加**

`[YourLandingPageCNAME]`が Marketo のランディングページに割り当てられた一意のアカウント文字列を指すように、DNS レコードに送信したランディングページ CNAME を追加します。 ドメイン登録機関のサイトにログインし、ランディングページの CNAME とアカウント文字列を入力します。 通常、これには 3 つのフィールドが含まれます。

* エイリアス：`[YourLandingPageCNAME]` と入力します（マーケティングから提供）。
* タイプ：CNAME
* ポイント：`[MunchkinID].mktoweb.com` と入力します（マーケティングから提供）。

`2` **メールトラッキングリンク用の CNAME の追加**

Marketo Engageが割り当てたデフォルトのトラッキングリンクである[MktoTrackingLink]を`[YourEmailCNAME]`が次の形式で示すように、送信されたメール CNAME マーケティングを追加します。
`[YourEmailCNAME].[YourDomain].com` IN CNAME `[MktoTrackingLink]`

例：

`pages.abc.com IN CNAME mkto-a0244.com`

>[!NOTE]
>
>`[MktoTrackingLink]` は、デフォルトのブランディングドメインである必要があります。

`3` **マーケティングチームに通知する**

このプロセスが完了したら、マーケティングチームに通知します。

`4` **SSL 証明書のプロビジョニングプロセスを開始するには、[Marketo サポート](https://experienceleague.adobe.com/support/v2/?lang=ja){target="_blank"}にお問い合わせください。**

プロセスが完了するまでに最大で 3 営業日かかります。

## 手順 2：Marketo Engage の IP アドレスを許可リストに追加&#x200B; {#step-allowlist-marketo-ips}

マーケティンググループが Adobe Marketo Engage を使用してテストメールを送信する場合（大量配信メールを送信する前のベストプラクティス）、送信者の IP アドレスに依存してメールの有効性を検証するスパム対策システムによって、テストメールがブロックされることがあります。&#x200B; これらのテスト用のメールが届くようにするには、許可リストに Marketo Engage を追加します。&#x200B;

以下の IP アドレスを会社の許可リストに追加します。

130.248.172.0/24

130.248.173.0/24

130.248.244.88/29

185.28.196.0/22

192.28.144.0/20

192.28.160.0/19

199.15.212.0/22

一部のスパム対策システムでは、IP アドレスではなくメールの Return-Path フィールドを使用して許可リストを設定します。&#x200B; Marketo は複数のメールボックスサブドメインを使用するので、このような場合の最善の方法は&#42;「*.mktomail.com」を許可リストに追加することです。その他のスパム対策システムは送信元アドレスに基づいて許可リストに登録します。 その他のスパム対策システムは送信元アドレスに基づいて許可リストに登録します。 このような状況では、マーケティンググループがユーザーやリードとの通信に使用するすべての送信（「From」）ドメインを必ず含めてください。

>[!NOTE]
>
>Postini は独自のテクノロジーを採用しており、IP 範囲を許可リストに加えることが必要です。 [Postini での許可リストへの登録](https://nation.marketo.com/docs/DOC-1066)を参照してください。

## 手順 3：SPF と DKIM の設定 {#step-set-up-spf-and-dkim}

マーケティングチームは、DNS リソースレコードに追加する DKIM（Domain Keys Identified Mail）情報も送信しています（以下も参照）。 手順に従って DKIM と SPF（Sender Policy Framework）を正しく設定し、この設定が更新されたことをマーケティングチームに通知します。

1. SPF を設定するには、DNS エントリに以下の行を追加します。

   TXT v=spf1 mx ip4の`[CompanyDomain]`:`[CorpIP]`
   include: mktomail.com ～all

   DNS エントリに既に SPF レコードが存在する場合は、以下のコードを追加します。
   次を含める：mktomail.com

   CompanyDomain を Web サイトのメインドメイン（例：`(company.com/)`）で置き換え、CorpIP を会社のメールサーバーの IP アドレス（例： &quot;255.255.255.255&quot;). Adobe Marketo Engage を通じて複数のドメインからメールを送信する場合は、IT スタッフに各ドメインに対してこの行を（1 行で）追加してもらう必要があります。&#x200B;

1. DKIM の場合は、設定するドメインごとに DNS リソースレコードを作成します。 署名する各ドメインのホストレコードと TXT 値を以下に示します。

   `[DKIMDomain1]`：ホストレコードが `[HostRecord1]` で、TXT 値が `[TXTValue1]` です。

   `[DKIMDomain2]`：ホストレコードが `[HostRecord2]` で、TXT 値が `[TXTValue2]` です。

   [こちらの手順](/help/marketo/product-docs/email-marketing/deliverability/set-up-a-custom-dkim-signature.md){target="_blank"}に従って、設定した DKIMDomain ごとに HostRecord と TXTValue をコピーします。 IT スタッフがこの手順を完了したら、必ず管理者／メール／DKIM で各ドメインを確認してください。

## 手順 4：DMARC の設定 {#set-up-dmarc}

DMARC（Domain-based Message Authentication, Reporting &amp; Conformance）は、組織がドメインを不正使用から保護するのに役立つ認証プロトコルです。 DMARC は、SPF や DKIM などの既存の認証プロトコルを拡張して、ドメインで認証の失敗が発生した場合に受信者サーバーで実行する必要があるアクションを通知します。 DMARC は現在オプションですが、組織のブランドとレピュテーションをより良く保護できるので、DMARC を使用することを強くお勧めします。 Google や Yahoo などの大手プロバイダーは、2024年2月から一括送信者に DMARC の使用を義務付けます。

DMARC が機能するには、次の DNS TXT レコードの 1 つ以上が必要です。

* 有効な SPF
* 送信元：ドメインに対する有効な DKIM レコード（Marketo Engage に推奨）

さらに、送信元：ドメインに対して DMARC 固有の DNS TXT レコードが必要です。 オプションで、選択したメールアドレスを定義して、組織内の DMARC レポートの送信先を指定できるので、レポートを監視できます。

ベストプラクティスとして、DMARCの潜在的な影響を理解し、SPFとDKIMの連携を緩和するようにDMARC ポリシーを設定して、DMARC ポリシーをp=noneからp=quarantineに、p=rejectにエスカレーションして、DMARCの実装を徐々に展開することをお勧めします。

### DMARC のワークフローの例 {#dmarc-example-workflow}

1. DMARC レポートを受け取るように設定されている場合は、次の操作を行う必要があります。

   (1) 受信して使用するフィードバックとレポートを分析します（p=none）。これは、認証に失敗したメッセージに対して何もアクションを実行しないように受信者に指示しますが、まだ送信者にメールレポートを送信します。

   (2) 正当なメッセージが認証に失敗する場合は、SPF／DKIM に関する問題を確認して修正します。

   (3) SPF または DKIM が整列され、すべての正規メールの認証に合格しているかどうかを確認します。

   (4) レポートを確認して、結果が SPF／DKIM ポリシーに基づいて期待どおりであることを確認します。

1. ポリシーを（p=quarantine）に調整します。これにより、認証に失敗したメールを強制隔離するように受信メールサーバーに通知されます（これは通常、メッセージをスパムフォルダーに配置することを意味します）。

   (1) レポートを確認して、結果が期待どおりであることを確認します。

1. p=強制隔離レベルでのメッセージの動作に満足している場合は、ポリシーを（p=reject）に調整できます。 p=reject ポリシーは、そのドメインとしての認証に失敗したメールを完全に拒否（バウンス）するように受信側に指示します。&#x200B; このポリシーを有効にすると、ドメインによって 100％認証されたことが確認されたメールのみがインボックスに配置される可能性があります。

>[!CAUTION]
>
>このポリシーを慎重に使用し、自社に適しているかどうかを判断してください。

### DMARC レポート {#dmarc-reporting}

DMARC は、SPF／DKIM に失敗したメールに関するレポートを受信する機能を備えています。 認証プロセスの一部として ISP サービサーによって生成される 2 つの異なるレポートがあり、送信者は DMARC ポリシーの RUA／RUF タグを通じて受信できます。

* 集計レポート（RUA）：GDPR（EU 一般データ保護規則）の対象となる PII（個人を特定できる情報）は含まれません。

* フォレンジックレポート（RUF）：GDPR の対象となるメールアドレスが含まれます。 利用する前に、GDPRに準拠する必要がある情報の扱い方を社内で確認することをお勧めします。

これらのレポートの主な使用方法は、スプーフィングが試みられたメールの概要を取得することです。 これらは高度に技術的なレポートであり、サードパーティのツールを使用すると最も理解しやすくなります。&#x200B;

### DMARC レコードの例 {#example-dmarc-records}

* 最低限のレコード：`v=DMARC1; p=none`

* レポートを受信するメールアドレスに指示するレコード：`v=DMARC1; p=none;  rua=mailto:emaill@domain.com;     ruf=mailto:email@domain.com`

### DMARC タグとその機能 {#dmarc-tags-and-what-they-do}

DMARC レコードには、DMARC タグと呼ばれる複数のコンポーネントがあります。 各タグには、DMARC の特定の側面を指定する値があります。

<table>
<thead>
  <tr>
    <th>タグ名 </th>
    <th>必須／オプション </th>
    <th>機能 </th>
    <th>例 </th>
    <th>デフォルト値 </th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>v</td>
    <td>必須</td>
    <td>この DMARC タグは、バージョンを指定します。 現時点ではバージョンが 1 つしかないので、v=DMARC1 の固定値になります</td>
    <td>V=DMARC1 DMARC1</td>
    <td>DMARC1</td>
  </tr>
  <tr>
    <td>p</td>
    <td>必須</td>
    <td>選択された DMARC ポリシーを表示し、認証チェックに失敗したメールを報告、強制隔離または却下するよう受信者に指示します。</td>
    <td>p=なし、強制隔離または却下</td>
    <td>-</td>
  </tr>
  <tr>
    <td>fo</td>
    <td>オプション</td>
    <td>ドメイン所有者はレポートオプションを指定できます。</td>
    <td>0：すべてが失敗した場合のレポートの生成
    <br>1：何かが失敗した場合のレポートの生成
    <br>d: DKIMが失敗した場合のレポートの生成
    <br>s: SPFが失敗した場合のレポートの生成</td>
    <td>1（DMARC レポートに推奨）</td>
  </tr>
  <tr>
    <td>pct</td>
    <td>オプション</td>
    <td>フィルタリングの対象となるメッセージの割合を示します。</td>
    <td>pct=20</td>
    <td>100</td>
  </tr>
  <tr>
    <td>rua</td>
    <td>オプション（推奨）</td>
    <td>集計レポートの配信先を識別します。</td>
    <td>rua=mailto:aggrep@example.com</td>
    <td>-</td>
  </tr>
  <tr>
    <td>ruf</td>
    <td>オプション（推奨）</td>
    <td>フォレンジックレポートの配信先を識別します。</td>
    <td>ruf=mailto:authfail@example.com</td>
    <td>-</td>
  </tr>
  <tr>
    <td>sp</td>
    <td>オプション</td>
    <td>親ドメインのサブドメインに対して DMARC ポリシーを指定します。</td>
    <td>sp=reject</td>
    <td>-</td>
  </tr>
  <tr>
    <td>adkim</td>
    <td>オプション</td>
    <td>Strict (s) または Relaxed ® のいずれかになります。 Relaxed アライメントでは、DKIM 署名で使用されるドメインを From アドレスのサブドメインにすることができます。​ Strict 整列では、DKIM 署名で使用されるドメインが送信元アドレスで使用されるドメインと完全に一致する必要があります。</td>
    <td>adkim=r </td>
    <td>r</td>
  </tr>
  <tr>
    <td>aspf</td>
    <td>オプション</td>
    <td>Strict (s) または Relaxed ® のいずれかになります。 Relaxed アライメントでは、Return-Path ドメインを From アドレスのサブドメインにすることができます。​ Strict アライメントでは、Return-Path ドメインは From アドレスと完全に一致している必要があります。​</td>
    <td>aspf=r</td>
    <td>r</td>
  </tr>
</tbody>
</table>

DMARC とそのすべてのオプションについて詳しくは、[https://dmarc.org/](https://dmarc.org/){target="_blank"}を参照してください。

### DMARC と Marketo Engage {#dmarc-and-marketo-engage}

DMARC には 2 種類のアライメント、つまり DKIM アライメントと SPF アライメントがあります。&#x200B;

>[!NOTE]
>
>Marketo Engageでは、DKIMとSPFでDMARCの整列を行うことをお勧めします。

* DKIM に整列された DMARC - DKIM に整列された DMARC を設定するには、以下を行う必要があります。

  * メッセージの送信元ドメインに対して DKIM を設定します。 [この記事](/help/marketo/product-docs/email-marketing/deliverability/set-up-a-custom-dkim-signature.md){target="_blank"}の手順に従ってください。
  * 以前に設定した送信元／DKIM ドメインに対して DMARC を設定します

* DMARC に整列された SPF - DMARC に整列された SPF をブランドの Return-Path を通じて設定するには、以下を行う必要があります。

  * ブランドの Return-Path ドメインを設定します
    * 適切な SPF レコードを設定します
    * メールの送信元となるデータセンターのデフォルトの MX を指すように MX レコードを変更します

  * ブランドの Return-Path ドメインに対して DMARC を設定します

* 専用IPを介してMarketo Engageからメールを送信しており、ブランド化されたリターンパスをまだ実装していない場合、または使用しているかどうかわからない場合は、[Adobe サポート &#x200B;](https://experienceleague.adobe.com/support/v2/?lang=ja){target="_blank"}でチケットを開いてください。

* Marketo Engageから共有IP プールを介してメールを送信する場合は、信頼済みIPの対象となるかどうかを[ここで](https://na-sjg.marketo.com/lp/marketoprivacydemo/Trusted-IP-Sending-Range-Program.html){target="_blank"}適用して確認できます。 Marketo の信頼済み IP から送信するユーザには、ブランドの Return-Path が無料で提供されます。 このプログラムの承認を受けた場合は、Adobe サポートに連絡してブランディングした return-path を設定してください。&#x200B;

  * 信頼済み IP：専用 IP の資格がなく、月あたりの送信メッセージが 75,000 件未満の低メッセージ量ユーザ用に予約された共有 IP プール。&#x200B; また、これらのユーザは、ベストプラクティスの要件も満たす必要があります。&#x200B;

* Marketo Engageから共有IPを介してメールを送信する場合、信頼できるIPの対象にならず、月に10万件以上のメッセージを送信する場合は、Adobe アカウントチーム（アカウントマネージャー）に連絡して専用IPを購入する必要があります。

* Strict SPF アラインメントは Marketo Engage ではサポートされておらず、推奨もされません。&#x200B;

## 手順 5：ドメインの MX レコードの設定 {#step-set-up-mx-records-for-your-domain}

MX レコードを使用すると、メールを送信するドメインにメールを送信して、返信と自動応答を処理できます。 会社のドメインから送信する場合は、既に設定されている可能性があります。 そうでない場合は、通常、会社ドメインの MX レコードにマッピングするように設定できます。

## アウトバウンド IP アドレス {#outbound-ip-addresses}

アウトバウンド接続とは、Marketo Engage がお客様に代わってインターネット上のサーバーに接続するものです。 取引先のパートナー／ベンダー、またはご自身の IT 組織では、サーバーへのアクセスを制限するために許可リストを使用する場合があります。 その場合、Marketo Engage のアウトバウンド IP アドレスブロックを提供し、許可リストに追加してもらう必要があります。

### Web フック

Marketo Engage[Webhook](/help/marketo/product-docs/administration/additional-integrations/create-a-webhook.md){target="_blank"}は、アウトバウンド統合メカニズムです。 スマートキャンペーンの一部として[&#x200B; Webhook を呼び出し](/help/marketo/product-docs/core-marketo-concepts/smart-campaigns/flow-actions/call-webhook.md){target="_blank"}フローアクションが実行されると、外部の web サービスに対して HTTP リクエストが行われます。 Web サービス公開者が、外部の web サービスが存在するネットワークのファイアウォールで許可リストを使用している場合、公開者は以下に示す IP アドレスブロックを許可リストに追加する必要があります。

### CRM 同期

Marketo Engage[Salesforce CRM 同期](/help/marketo/product-docs/crm-sync/salesforce-sync/sfdc-sync-details/add-an-existing-salesforce-field-to-the-marketo-sync.md){target="_blank"}と[&#x200B; Microsoft Dynamics同期](/help/marketo/product-docs/crm-sync/microsoft-dynamics-sync/understanding-the-microsoft-dynamics-sync.md){target="_blank"}は、CRM ベンダーによって公開された API へのアウトバウンド HTTP リクエストを行う統合メカニズムです。 お客様の IT 組織が、以下の IP アドレスブロックのいずれからも CRM ベンダーの API へのアクセスをブロックしていないことを確認する必要があります。

### Marketo Engageのアウトバウンド IP アドレス ブロック

以下の表は、アウトバウンドコールを行うすべての Marketo Engage サーバーを対象としています。 IP アドレス、サーバー、ファイアウォール、アクセス制御リスト、セキュリティグループ、またはサードパーティのサービスをMarketo Engageから受信するように設定している場合は、以下のリストを使用します。

**IP ブロック （CIDR表記法）**

<table>
 <tbody>
   <tr>
   <td>130.248.172.0/24</td>
   <td>130.248.173.0/24</td>
  </tr>
   <tr>
   <td>130.248.244.88/29</td>
   <td>185.28.196.0/22</td>
  </tr>
  <tr>
   <td>192.28.144.0/20</td>
   <td>192.28.160.0/19</td>
  </tr>
  <tr>
   <td>199.15.212.0/22</td>
   <td> </td>
  </tr>
  </tbody>
</table>

<br>

**個人IP アドレス**
<table>
  <tbody>
    <tr>
      <td>13.237.155.207</td>
      <td>13.55.192.247</td>
      <td>18.200.201.81</td>
    </tr>
    <tr>
      <td>34.247.24.245</td>
      <td>35.165.244.220</td>
      <td>44.235.171.179</td>
    </tr>
    <tr>
      <td>52.20.211.99</td>
      <td>52.64.109.86</td>
      <td>54.160.246.246</td>
    </tr>
    <tr>
      <td>54.212.167.17</td>
      <td>54.220.138.65</td>
      <td>54.237.141.197</td>
    </tr>
    <tr>
      <td>66.235.146.130</td>
      <td>66.235.146.131</td>
      <td>124.47.174.193</td>
    </tr>
    <tr>
      <td>130.248.168.16</td>
      <td>130.248.168.17</td>
      <td>199.15.213.245</td>
    </tr>
    <tr>
      <td>199.15.215.245</td>
      <td> </td>
      <td> </td>
    </tr>
  </tbody>
</table>
