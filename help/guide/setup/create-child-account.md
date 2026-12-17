---
title: 親アカウントと子アカウント
description: 設定時に親を選択して、Real-Time CDP Collaborationで子アカウントを作成します。
badgeBeta: label="Beta" type="Informative"
hide: true
source-git-commit: a4472f168be02d0206a0ccf650eb5f550d17dfaf
workflow-type: tm+mt
source-wordcount: '551'
ht-degree: 1%
---

# 親アカウントと子アカウント {#parent-and-child-accounts}

設定時に親を選択して、新しいアカウントをReal-Time CDP Collaborationの既存のアカウントに接続します。

## アカウントとの関係 {#account-relationship-concepts}

子アカウントを作成すると、Collaborationは子アカウントを選択した親アカウントに自動的に接続します。 親と子は、広告主やパブリッシャーとしての役割ではなく、アカウント間の関係を表します。

一般的な小売メディアネットワークの設定では、ネットワークはパブリッシャーアカウントを親として使用します。 企業は広告主のアカウントを子どもとして利用している。

## 前提条件 {#prerequisites}

組織が子アカウントの作成にアクセスできることを確認します。 この機能は、選択した組織でのみ使用できます。

Collaborationでアカウント設定ワークフローを開くことができることを確認してください。 一般的なアクセス ガイダンスについては、[&#x200B; アクセス制御の概要](/help/guide/permissions/overview.md)を参照してください。

親として使用する組織内の既存のCollaboration アカウントを特定します。 [既知の制限](#known-limitations)に従って、任意の共同作業者タイプを選択できます。

## 子アカウントの作成 {#create-a-child-account}

[&#x200B; アカウント設定ワークフロー](/help/guide/setup/onboard-account.md#set-up-account)を開きます。 **[!UICONTROL 詳細]**&#x200B;で、**[!UICONTROL アカウント名]**&#x200B;を入力し、**[!UICONTROL 役割]**&#x200B;と&#x200B;**[!UICONTROL 業界]**&#x200B;を選択します。

次に、**[!UICONTROL 親アカウント]**&#x200B;から特定したアカウントを選択します。

![&#x200B; アカウントの設定の詳細ステップでは、親アカウントフィールドで選択された既存のアカウントが表示されます。](../../assets/setup/create-child-account/select-parent-account.png)

一致キーを設定する必要はありません。 親を選択すると、**[!UICONTROL 一致キー]**&#x200B;の手順が消えます。 子アカウントを作成すると、子は一致するキーとユースケースを親から継承します。

残りの必要なアカウントの詳細を入力し、**[!UICONTROL 完了]**&#x200B;を選択します。 確認ダイアログは、子アカウントが正常に作成されたことを確認します。

![&#x200B; マイアカウントタブには、新しい子アカウントプロファイルとアカウントが正常に作成された通知が表示されます。](../../assets/setup/create-child-account/child-account-created.png)

## 親接続を検索 {#find-the-account-connection}

親への接続を見つけるには、まず子アカウントに切り替えます。

次に、**[!UICONTROL Connect]**&#x200B;を開き、**[!UICONTROL My connections]**&#x200B;を選択します。 設定時に選択したアカウント名で親を検索します。

![子アカウントの「自分の接続」タブには、アクティブなステータスの親アカウントカードと「接続を表示」アクションが表示されます。](../../assets/setup/create-child-account/parent-account-in-my-connections.png)

Select **[!UICONTROL 接続を表示]**&#x200B;して、接続の詳細を開きます。 詳細については、[接続の表示](/help/guide/connect/manage-connections.md#view-connection)を参照してください。

## 子アカウントの検索 {#view-and-filter-accounts}

名前で子アカウントを検索するには、まず親アカウントに切り替えます。

次に、**[!UICONTROL Connect]**&#x200B;を開き、**[!UICONTROL My connections]**&#x200B;を選択します。 **[!UICONTROL 既存の接続]**&#x200B;で、子アカウントを見つけます。

![親アカウントの「既存の接続」セクションには、アクティブなステータスの子アカウントカードと「接続を表示」アクションが表示されます。](../../assets/setup/create-child-account/child-account-in-existing-connections.png)

Select **[!UICONTROL 接続を表示]**&#x200B;して、接続の詳細を開きます。

## 既知の制限事項 {#known-limitations}

子アカウントを作成したり、その関係を管理したりする場合は、次の制限が適用されます。

* 子アカウントを別の子アカウントの親として使用することはできません。
* 各子アカウントには、1つの親アカウントのみを設定できます。
* 既存のアカウントを親に割り当てることで、子アカウントに変換することはできません。
* 子アカウントから親関係を削除することはできません。

## 次の手順 {#next-steps}

子アカウントを作成した後、対象となる接続を介して親アカウントオーディエンスへのアクセス権を付与できます。 付与でオーディエンスの作成が許可されている場合は、共有オーディエンスを使用して、子アカウントで新しいオーディエンスを作成することもできます。 組織が直接アクティベーションにアクセスできる場合は、個別に設定できます。

* [親アカウントオーディエンスへのアクセス権の付与](/help/guide/setup/virtual-audience-access.md#share-an-audience)
* [共有オーディエンスの検索と使用](/help/guide/setup/virtual-audience-access.md#find-and-use-shared-audiences)
* [ダイレクトアクティベーションの前提条件を確認する](/help/guide/destinations/direct-audience-activation.md#prerequisites)
* [宛先の設定と管理](/help/guide/destinations/manage-destinations.md)
