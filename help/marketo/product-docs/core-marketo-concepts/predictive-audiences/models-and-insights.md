---
description: 予測オーディエンスモデルと影響要因について説明します。 AI インサイトを活用してターゲティングを調整し、キャンペーンのパフォーマンスを向上できます。
title: モデルとインサイト
exl-id: 7a01d6f0-000a-4b9a-8abb-9e7f9c4b1679
feature: Predictive Audiences
TQID: 'https://experienceleague.adobe.com/ikS8VQJfQ9ndHrtDY5K8GYbNYwJjk1nYkuqxnwfcWPY'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: 60e4be0b-b3ea-5f4e-8b8c-da0f5a08dacd
    internal-label: Predictive Audiences
topic_v2:
  - id: b4dd41a7-ccf8-4e9d-918e-acaab534a307
    internal-label: Data quality
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '231'
ht-degree: 38%
---
# モデルとインサイト {#models-and-insights}

モデルのパフォーマンスは、入力データの品質と完全性に依存します。 各確率予測 AI モデルについて、上位の影響要因を確認します。 また、イベントの登録数が多い/少ない、イベントに参加する、または登録解除につながる主な要因も参照してください。

>[!NOTE]
>
>（+）が付いた行動は予測に肯定的に影響します（逆も同様です）。

モデルの健全性を評価するには、次の手順に従います。

Marketo Engageの&#x200B;**[!UICONTROL 管理者]** エリアの&#x200B;**[!UICONTROL 予測オーディエンス]**&#x200B;の下の&#x200B;**[!UICONTROL モデルとデータヘルス]** セクションに移動します。 すべてのモデルとそのステータスがここに表示されます。

![画像 1](assets/models-and-insights-1.png)

* **トレーニングステータス**：モデルが積極的にトレーニング（予測の改善）を実施しているかどうかを示します。 トレーニングは2週間ごとに自動的に行われます。 _処理中_&#x200B;のモデルは、完了までに最大24時間かかる場合があります。 _失敗_&#x200B;したモデルについては、[Marketo サポート &#x200B;](https://experienceleague.adobe.com/support/v2/?lang=ja){target="_blank"}にお問い合わせください。
* **スコアリングステータス**：モデルがプログラムメンバーの予測（可能性の割合）を積極的に計算しているかどうかを示します。
* **パフォーマンス**: データの完全性とデータ品質に基づくモデルの正常性の分類（以下を参照）。
* **データの完全性**：存在／完了しているデータ属性の割合。
* **データ品質**：良好で使用可能なデータを含む属性の割合。
* **最終学習日**：現在のモデルと、2週間ごとに学習する新しいモデルとの間の評価の中で最も優れているモデルの日付。
