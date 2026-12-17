---
user-guide-title: Real-Time CDP Collaboration
breadcrumb-title: Real-Time CDP Collaboration
user-guide-description: Adobe Real-Time CDP Collaboration は、広告主とパブリッシャーの間でシームレスで安全なデータ共有と共同作業を可能にし、リアルタイムなオーディエンスインサイトとパーソナライズされたマーケティング戦略を推進します。
source-git-commit: f797bc656d9ad89b480c42bf4b7d221a4548fa2a
workflow-type: tm+mt
source-wordcount: '293'
ht-degree: 31%
---

# Real-Time CDP Collaboration {#using}

* [Real-Time CDP Collaboration ホーム](./home.md)
* [クイックスタートガイド](./quick-start-guide.md)
* 概要 {#overview}
  * [ユースケース](./overview/use-cases.md)
  * [アカウントの役割](./overview/roles.md)
  * [Collaboration パターン](./overview/collaboration-patterns.md)
  * [エンドツーエンドのワークフロー](./overview/end-to-end-workflow.md)
  * [Real-Time CDP Collaboration Starter](./overview/starter-overview.md)
* 設定 {#setup}
  * [設定セクションの概要](./setup/setup-overview.md)
  * [アカウントのオンボーディングと管理](./setup/onboard-account.md)
  * {hide-from-toc}[親アカウントと子アカウント &#x200B;](./setup/create-child-account.md)
  * {hide-from-toc}[&#x200B; オーディエンスの概要](./setup/audiences-overview.md)
  * Sourceとオーディエンスの管理 {#source-audiences}
    * [ソースの概要](./setup/source-overview.md)
    * [オーディエンスソーシング用にAEPを設定する](./setup/onboard-audiences.md)
    * [オーディエンスソーシングのAWS権限の設定](./setup/configure-aws-permissions-audience-sourcing.md)
    * [オーディエンスソーシング用のAzure ストレージの設定](./setup/configure-azure-storage-audience-sourcing.md)
    * [オーディエンスソーシング用にAmazon S3を設定する](./setup/configure-aws-s3-audience-sourcing.md)
    * [オーディエンスソーシング用のGCSの設定](./setup/configure-gcs-audience-sourcing.md)
    * [オーディエンスのソース用にCSV ファイルをアップロード](./setup/upload-csv-audience-sourcing.md)
    * [オーディエンスソーシング用にSnowflakeを設定する](./setup/configure-snowflake-audience-sourcing.md)
    * [オーディエンスソーシング用Databricks Delta Shareの設定](./setup/configure-databricks-audience-sourcing.md)
    * [オーディエンスソーシング用にAdobe Audience Managerを設定する](./setup/configure-aam-audience-sourcing.md)
  * {hide-from-toc}[&#x200B; オーディエンスへのアクセスと付与](./setup/virtual-audience-access.md)
  * [データ接続を管理](./setup/manage-data-connection.md)
  * [ID解決の設定と管理](./setup/identity-resolution.md)
  * [クレジット消費アクティビティの追跡](/help/guide/setup/my-activity.md)
  * {hide-from-toc}[ID クロスウォーク &#x200B;](./setup/identity-crosswalk.md)
  * [測定データの追加と管理](./setup/onboard-measurement-data.md)
  * Sourceの広告露出（広告ログ） {#source-adlogs}
    * [広告露出のソーシング用にGCSを設定する](./setup/configure-gcs-adlog-sourcing.md)
    * [広告露出のソーシング用にAzure ストレージを設定する](./setup/configure-azure-adlog-sourcing.md)
  * [測定データ接続の管理](./setup/manage-measurement-data-connection.md)
  * [監査ログ](./setup/audit-logs.md)
  * Real-Time CDP Collaboration Starterの設定 {#starter-setup}
    * [管理者アクセス権の設定](./setup/starter-admin-access.md)
    * [権限コントロールの設定](./setup/starter-permission-controls.md)
    * [クレジットの使用と消費](./setup/starter-credit-usage.md)
* 接続の確立 {#connect}
  * [概要](/help/guide/connect/overview.md)
  * [共同作業者を見つける](./connect/discover-collaborators.md)
  * [共同作業者とのつながりを確立](./connect/establishing-connections.md)
  * [接続の管理](./connect/manage-connections.md)
  * Advertising platformとの連携 {#ad-platform-connections}
    * [概要](/help/guide/connect/advertising-platforms/overview.md)
    * [Amazon Marketing Cloud](./connect/advertising-platforms/amc.md)
* 共同作業 {#collaborate}
  * [概要](/help/guide/collaborate/overview.md)
  * [プロジェクトの管理](./collaborate/manage-projects.md)
  * 共同作業者の接続 {#collaborator-connections}
    * [最新情報](./collaborate/discover.md)
    * {hide-from-toc}[&#x200B; （Beta）展開](./collaborate/expand.md)
    * [アクティブ化](./collaborate/activate.md)
    * [測定](./collaborate/measure.md)
  * Advertising platformとの連携 {#ad-platform-connections}
    * [Amazon Marketing Cloud](/help/guide/collaborate/advertising-platforms/amc.md)
    * [AMC測定レポートの作成](./collaborate/advertising-platforms/amc-measure.md)
    * {hide-from-toc}[The Trade Desk profile enrichment （Alpha） &#x200B;](./collaborate/advertising-platforms/trade-desk-profile-enrichment.md)
* 宛先 {#destinations}
  * [概要](/help/guide/destinations/overview.md)
  * [クラウドストレージの宛先の設定と管理](./destinations/manage-destinations.md)
  * [クラウドストレージの宛先の要件](./destinations/cloud-storage-destination-requirements.md)
  * [Adobe Experience Platformを宛先として設定](./destinations/experience-platform.md)
  * {hide-from-toc}[&#x200B; オーディエンスを直接アクティブ化（1P） &#x200B;](./destinations/direct-audience-activation.md)
* 権限 {#permissions}
  * [概要](/help/guide/permissions/overview.md)
  * [ユーザーアクセスの管理](./permissions/manage-user-access.md)
  * [役割の管理](./permissions/manage-roles.md)
  * {hide-from-toc}[&#x200B; アカウントベースの役割アクセスの設定](./permissions/account-based-role-access.md)
* リファレンス {#reference}
  * [よくある質問とトラブルシューティングのヒント](./faqs/common-questions.md)
  * {hide-from-toc}[用語集](./glossary.md)
* [最新のリリースノート](./release-notes/latest.md)
