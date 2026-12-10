---
title: アカウントベースの役割アクセスの設定
description: Adobe Real-Time CDP Collaborationで特定のアカウントのロールを作成する方法を説明します。 各チームが適切なアカウントにアクセスできるように、役割にユーザーを割り当てます。
hide: true
source-git-commit: c618aa226a03333f2480b3c403069b2e3c4b5c64
workflow-type: tm+mt
source-wordcount: '309'
ht-degree: 2%
---

# アカウントベースの役割アクセス権の設定

Adobe Real-Time CDP Collaborationでアカウントベースのロールアクセスを使用して、ユーザーを特定のアカウントに制限します。 カスタムロールを作成し、1つ以上のCollaboration アカウントに関連付け、ロールにユーザーを割り当てます。

## 始める前に

アカウントの作成と権限の管理には、**[!UICONTROL Collaboration Manager]**&#x200B;の役割が必要です。 このロールは、組織内の既存および将来のすべてのCollaboration アカウントへのアクセス権を付与します。 そのアクセスには、アカウントに関連するデータ、オーディエンス、接続、ワークフローが含まれます。

## アカウント固有の役割の作成

チームやブランドが別途作業を管理する必要がある場合は、別のCollaboration アカウントを作成します。 次に、アカウントの役割を作成します。

1. チームのCollaboration アカウントを作成します。
1. **[!UICONTROL 権限]** ワークスペースを開きます。
1. Select **[!UICONTROL Create Role]**。
1. 役割名を入力してください。
1. 商品ドロップダウンからSelect **[!UICONTROL Collaboration]**。
1. Select ユーザーがアクセスする必要があるCollaboration アカウント。
1. Collaboration リソースに必要な権限を割り当てます。
1. 役割を保存します。

## 役割へのユーザーの割り当て

アカウントにアクセスする必要があるユーザーを追加します。

1. 新しい役割を開きます。
1. Select **[!UICONTROL Add Users]**.
1. 追加するユーザーを検索して選択します。
1. 「**[!UICONTROL 保存]**」を選択します。

カスタムロールは、そのロールに関連付けられているCollaboration アカウントにのみアクセス権を付与します。

## 例：チームによるアクセスの制限

スポーツリーグは、1つのCollaboration組織で3つのチームを管理しています。 チームごとに個別のアカウントとカスタムの役割を作成します。

| Collaboration アカウント | カスタム役割 |
| --- | --- |
| チーム 1 | Team 1 ユーザー |
| チーム 2 | Team 2 ユーザー |
| チーム 3 | チーム 3 ユーザー |

チームの役割にユーザーを割り当てます。 例えば、Team 1 Users ロールは、Team 2またはTeam 3ではなく、Team 1 アカウントへのアクセス権を付与します。
