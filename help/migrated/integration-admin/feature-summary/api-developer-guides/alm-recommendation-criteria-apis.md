---
title: Adobe Learning Manager Recommendation Criteria API – デベロッパーガイド
description: 製品、役割、レベルの環境設定を、パーソナライズされた学習者エクスペリエンスと接続します。
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: recommendation criteria
guide_version: v3
endpoint_count: 8
http_methods:
  - GET
  - POST
  - PATCH
  - DELETE
source-git-commit: d532865971673541bf5dc2d36bc0307bd01e1f9b
workflow-type: tm+mt
source-wordcount: '13761'
ht-degree: 1%
---

# Adobe Learning Manager Recommendation Criteria API

**地域の要求URL:**&#x200B;このガイドの要求例では、米国の地域を使用しています。 アカウントの地域を確認し、対応する地域のリクエストURLを使用します。 これらの例は米国の地域アカウントでテストされており、他の地域で個別にテストされたわけではありません。

**このガイドのすべての操作に適用される回答と制限**

- **エラーの形式。** APIエラー応答には、HTTPステータス、英語の`title`、および詳細を含む`source.info`メッセージが含まれます。 「オブジェクトが存在しません」というエラーの場合にのみ、`code`フィールドが返されます。 状態と`title`で一致します。
- **予期しないエラーです。** 予期しないサーバー側エラーが発生すると、タイトル`Generic Error. Check your input.`のHTTP 400が返されます
- **アクセストークンが拒否されました。** 無効、期限切れ、またはスコープが不十分なアクセストークンを持つ要求は、APIに到達する前に、HTTP 401およびタイトル`Execution Error`を持つ認証サービスによって拒否されます。
- **要求が多すぎます。** APIリファレンスに示されているリクエストレートは情報ラベルです。 強制レートはAdobe Learning Managerによって設定され、アカウント、アプリケーション、ユーザーによって異なる場合があります。 独自のレートを持たないオペレーションは、各ユーザーとHTTPメソッドに対して1つのリクエスト予算を共有できます。 制限を超える要求は、上記のエラー形式に従わないHTTP 429および本文`{"message":"429 Too many requests"}`で拒否されます。 応答には、`Retry-After` （待機する秒数）、`x-rate-limit` （設定された速度）、および`x-burst` （設定されたバースト）が含まれます。 `Retry-After`を待ってから、同時実行性を低くして、より低速で再試行してください。

製品、役割、レベルの環境設定を学習者のエクスペリエンスに取り込むことができます。 推薦基準APIを使用して、利用可能な基準の読み込み、ログインしている学習者の環境設定の管理、その学習者の推薦無視リストへのトレーニングの追加または削除を行います。

このガイドは8つの操作を説明します。 8つすべて学習者アクセスが必要です。 管理者は、管理者アプリで推奨基準を設定します。これらのAPIは、アカウント全体の製品や役割の定義を作成または削除するものではありません。

**開始する前に：**&#x200B;アプリケーションを登録し、必要な学習者の権限を取得し、テストアカウントを使用して、基本設定と無視リストの変更を行います。 POSTは既存のPATCHおよびロールの環境設定を置き換えます。製品は提供された選択肢を更新し、DELETEは選択された選択肢を削除します。

[アカウント地域のAPI参照を開きます](#test-in-the-swagger-api-reference)。

## 目次

1. [スコープとリソースマップ](#scope-and-resource-map)
2. [クイックリファレンスとロールマトリックス](#quick-reference-and-role-matrix)
3. [管理者、作成者、統合の設定の依存関係](#admin-author-and-integration-setup-dependencies)
4. [認証、地域、プライバシー、書き込みの安全性](#authentication-regions-privacy-and-write-safety)
5. [規約、ペイロード、ページ割り当ておよび関連情報](#conventions-payloads-pagination-and-related-information)
6. [リソースフィールドとリレーションシップリファレンス](#resource-field-and-relationship-reference)
7. [エンドポイント1: GET /recommendationProducts](#endpoint-1)
8. [エンドポイント2: GET /recommendationRoles](#endpoint-2)
9. [エンドポイント3: GET /users/{userId}/recommendationPreferences](#endpoint-3)
10. [エンドポイント4: POST /users/{userId}/recommendationPreferences](#endpoint-4)
11. [エンドポイント5: PATCH /users/{userId}/recommendationPreferences](#endpoint-5)
12. [エンドポイント6: DELETE /users/{userId}/recommendationPreferences](#endpoint-6)
13. [エンドポイント7: POST /recommendationPreferences/learningObjects/{loId}/ignore](#endpoint-7)
14. [エンドポイント8: DELETE /recommendationPreferences/learningObjects/{loId}/ignore](#endpoint-8)
15. [エラーのトラブルシューティング](#troubleshoot-errors)
16. [重要な使用上の注意](#important-usage-notes)
17. [共通ワークフローの作成](#build-common-workflows)
18. [起動の準備](#prepare-for-launch)
19. [CSV に関する FAQ](#faq)
20. [その他のリソース](#additional-resources)

クリーンな呼び出しと正確な応答キーについては、[サポートと関連情報を含める](#include-support-and-related-information)を参照してください。

## スコープとリソースマップ

| 面グラフ | 操作 | 実行できること |
| --- | --- | --- |
| 製品基準 | GET /recommendationProducts | アカウントで使用可能なアクティブな製品またはトピックの基準を読み取ります |
| ロールの条件 | GET /recommendationRoles | アクティブなビジネスロール条件を読み取ります。これらはアカウント権限ロールではありません |
| 学習者の環境設定 | GET、POST、PATCH、DELETE /users/{userId}/recommendationPreferences | ログインした学習者の製品および役割の選択内容の読み取り、置換、更新、削除 |
| 推奨の無視リスト | POST、DELETE/recommendationPreferences/learningObjects/{loId}/ignore | ログインした学習者のコース、学習パス、資格認定を1つ追加または削除する |

### 重要な用語

- **製品基準：**&#x200B;管理者が構成した製品またはトピック。 UIラベルの名前を変更できます。APIは引き続き`products`と`recommendationProduct`を使用します。
- **ロールの基準：**&#x200B;ビジネスロールまたは他の構成された利息カテゴリ。 学習者、管理者、作成者、統合管理者の権限は付与されません。
- **レベル：** `BEGINNER`、`INTERMEDIATE`、または`ADVANCED`のいずれか。 アカウント設定は、レベルを製品またはロールに関連付けます。
- **学習者の環境設定：**&#x200B;サインインした学習者が選択した条件および関連するレベル。 このリソースには学習者の無視リストが含まれていません。
- **学習目標：**&#x200B;無視する操作で使用されるコース、学習パス、または資格認定。 学習パスでは、API名`learningProgram`が保持されます。 作業計画書は、これらの無視の操作ではサポートされていません。
- **リストを無視：**&#x200B;学習者固有の推奨事項の除外。 トレーニングの削除、登録解除アクション、アカウント全体のコンテンツ制限のいずれでもありません。

### 必要なIDを見つける

この例のIDはすべて架空のものです。 それらをアカウントに返されたIDに置き換えます。 識別子を文字列として保持し、完全な接頭辞を保持します。

| ID | 例 | 入手先 | 使用場所 |
| --- | --- | --- | --- |
| ログインした学習者のユーザーID | 89701 | GET /user: data.id、学習者:readを使用 | 4つすべての基本設定操作のuserIdパスパラメーター |
| 学習者の環境設定リソースID | userRecommendationPreferences:89701 | GET /users/89701/recommendationPreferences: data.id | POSTおよびPATCH本体のdata.id |
| 製品基準ID | recommendationProduct:2101 | GET /recommendationProducts: data[].id | 製品参照ID、body attributes.products[].id、および基本設定DELETEID |
| ロール基準ID | recommendationRole:3101 | GET /recommendationRoles: data[].id | ロール参照ID、本文属性.roles[].id、および基本設定DELETEID |
| コース学習目標ID | course:4101 | GET /learningObjects?filter.loTypes=course: data[].id | 2つのignore操作のloId |
| 学習パスの学習目標ID | learningProgram:4201 | GET /learningObjects?filter.loTypes=learningProgram&amp;filter.ignoreEnhancedLP=false: data[].id | 2つのignore操作のloId |
| 資格認定学習目標ID | certification:4301 | GET /learningObjects?filter.loTypes=certification: data[].id | 2つのignore操作のloId |
| オプションのページ関係ID | 返された識別子を使用 | GET /recommendationProductsまたはGET /recommendationRoles: data[].relationships.pages.data[].id （存在する場合） | 参照応答での関連ページリンケージ。環境設定でも入力を無視でもありません。 |

GET /userおよび学習オブジェクト検出エンドポイントにもadmin:readバージョンがあります。 ただし、管理者コンテキスト検出呼び出しでは、推奨条件操作は承認されません。 学習者ワークフローの場合は、その学習者のトークンを使用して、呼び出し元のユーザーIDと環境設定IDを取得します。

検出リストから選択した学習目標を調べるには、GET /learningObjects/{id}を使用します。 リストはデフォルトでコースに設定されるため、必要な学習目標タイプを明示的に選択します。

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course,learningProgram,certification&filter.ignoreEnhancedLP=false
```

リソースの種類を複数化したり、識別子のサフィックスの数値を短くしたりして、フォローアップエンドポイントを構築しないでください。 最初にプリファレンスを書き込む前を含め、GET応答からプリファレンス・リソースIDを取得します。

## クイックリファレンスとロールマトリックス

すべてのパスは、アカウントの地域ホストに`/primeapi/v2`が続く相対パスです。 パス、クエリ名、リソースタイプおよび許可される値では、大文字と小文字が区別されます。

| # | 操作 | 学習者のOAuth付与 | 管理コンテキスト | 成功した応答 | リクエストの本文 |
| --- | --- | --- | --- | --- | --- |
| 1 | GET /recommendationProducts | 学習者:read | 非対応 | 200、リソース・アレイ | ボディなし |
| 2 | GET /recommendationRoles | 学習者:read | 非対応 | 200、リソース・アレイ | ボディなし |
| 3 | GET /users/{userId}/recommendationPreferences | 学習者:read、自分のみ | 非対応 | 200、1つの基本設定リソース | ボディなし |
| 4 | POST /users/{userId}/recommendationPreferences | 学習者:write、自分のみ | 非対応 | 202受諾、ボディなし | JSON |
| 5 | PATCH /users/{userId}/recommendationPreferences | 学習者:write、自分のみ | 非対応 | 202受諾、ボディなし | JSON |
| 6 | DELETE /users/{userId}/recommendationPreferences | 学習者:write、自分のみ | 非対応 | 204 No Content | 本文なし。idクエリが必要です。 |
| 7 | POST /recommendationPreferences/learningObjects/{loId}/ignore | 学習者:write、呼び出し元の無視リスト | 非対応 | 202受諾、ボディなし | ボディなし |
| 8 | DELETE /recommendationPreferences/learningObjects/{loId}/ignore | 学習者:write、呼び出し元の無視リスト | 非対応 | 202受諾、ボディなし | ボディなし |

**管理者は学習者アクセスのスーパーセットではありません。** 複数のアカウントロールを持つユーザーは、これらの操作に適切な学習者コンテキストトークンを使用する必要があります。 API参照のロールセレクターを変更しても、トークンの権限は変更されません。

各操作は、1分あたり&#x200B;**15件の要求**&#x200B;でサポートされている割合で公開します。 書き込み操作には学習者:writeが必要です。ID検出と環境設定の読み取りにも学習者:readが必要です。 権限ラベルを、別の権限に自動的に含まれる付与として扱わないでください。

## 管理者、作成者、統合の設定の依存関係

### 推奨エクスペリエンスの設定

アカウントの設定ワークフローについては、[Adobe Learning ManagerのRecommendations](https://experienceleague.adobe.com/ja/docs/learning-manager/using/introduction/recommendations-adobe-learning-manager)を参照してください。

1. **管理者：**&#x200B;管理アプリでRecommendationsを開きます。 該当する場合は、アップグレードして続行ワークフローを使用し、アカウントに必要な製品、役割、レベルの基準を設定します。
2. **管理者：**&#x200B;目的の基準値を追加し、それらのアクティブなステータスを確認します。 ドキュメントに記載されている製品のセットアップは、2つ以上の製品で始まります。 これは、有効なファミリーごとに1つ以上の選択肢があるという学習者のPOST要件とは異なります。ロール値については、アカウントのロール基準の設定ワークフローに従います。
3. **管理者とお客様の成功事例：**&#x200B;文書化されたCSVワークフローを使用して推奨のユーザーおよびトレーニングデータを準備し、必要なアップロードを調整します。
4. **作成者：**&#x200B;トレーニングの設定で製品、役割、および適用されるレベルをマップします。 トレーニングの出版物と、意図した推奨マッピングを確認します。
5. **管理者：** [ライブにする]を選択する前に、準備された構成とデータを確認してください。
6. **統合管理者：**&#x200B;必要な学習者の権限でアプリケーションを登録してください。 学習者がアプリケーションを承認することを確認します。
7. **開発者：**&#x200B;変更を送信する前に、クリーンな製品、ロール、およびユーザー設定GETの呼び出しから開始してください。

>[!IMPORTANT]
>
>環境設定のDELETE操作では、アカウントの推奨設定は元に戻りません。 承認済みアカウントのセットアッププロセスと、統合の変更のためのテストアカウントを使用します。

製品、役割、レベル推奨機能は、FedRAMP認定の環境では使用できません。

### 構成からAPIへの依存関係マップ

| 所有者とUIチェック | APIエフェクト | 確認事項 |
| --- | --- | --- |
| 管理者：Recommendationsの設定と有効化 | 保護された推奨操作の可用性 | 設定のみでは、機能を有効にすることとは異なります |
| 管理者：有効な製品および役割ファミリー | 適用するリストおよびペイロードファミリ | POSTでは、有効なファミリごとに空でない選択項目が必要です。無効なファミリは送信しないでください |
| 管理者：レベルの関連付け | レベルが製品またはロールに属するかどうか | 関連付けられたファミリに対してのみレベルを送信し、選択肢ごとに最大1つの値を許可します |
| 管理者：アクティブな製品と役割の値 | API読み取りに表示され、選択できる条件 | 値はアクティブでなくてもUIに存在できます。go-live開始後に新しく追加された値は非アクティブになります |
| 管理者：カタログアクセスと学習者が表示可能な条件設定 | 製品と役割の既定の検索結果 | 学習者が利用できるカタログと、意図する基準の表示を確認する |
| 作成者：トレーニング設定と推奨事項のマッピング | トレーニングを説明する製品、役割、レベル | 間違ったトレーニング設定を補正するために、学習者の環境設定を変更するのではなく、目的のマッピングを確認します |
| 統合管理者：アプリケーションとOAuth権限 | 読み取りおよび書き込み権限 | 学習者の権限を選択します。管理者の付与によって、これらのエンドポイントは承認されません。 |
| 学習者：Recommendationsの設定 | 学習者が選択した製品、ロールおよびレベル | 個人の選択は、アカウント全体の条件定義とは別のものです |
| 学習者：お勧めしません | 学習者固有のトレーニングの除外 | トレーニングの保存と推奨事項の無視は、別のアクションです |

### UIとAPIの境界

管理者は、グローバルな推奨設定値と基準値を管理します。 作成者はトレーニングマッピングを管理します。 学習者は、自身の環境設定と推奨事項の除外事項を選択します。

これら8つのAPIは、グローバル基準の作成、基準の名前の変更、アカウントレベルの関連付けの変更、トレーニングの公開、アカウントロールの付与、管理者の一括環境設定編集インターフェイスの表示を行いません。 読み取り専用の管理学習オブジェクト検出は、引き続き別のAPI機能です。

## 認証、地域、プライバシー、書き込みの安全性

### Swagger APIリファレンスのテスト

アカウントをホストする地域の参照を開きます。 OAuth承認とAPI要求には、同じ地域ホストを使用します。

| 地域 | Swagger APIリファレンス | APIホスト |
| --- | --- | --- |
| 米国 | [US API参照を開く](https://learningmanager.adobe.com/docs/primeapi/v2/) | https://learningmanager.adobe.com |
| EU | [EU API参照を開く](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | https://learningmanagereu.adobe.com |
| APAC | [APAC API参照を開く](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | https://learningmanagerapac.adobe.com |
| フランス | [フランスAPI参照を開く](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | https://learningmanagerfr.adobe.com |

1. **役割の選択**&#x200B;で、**学習者**&#x200B;を選択します。 推奨基準グループは、管理者では使用できません。
2. 「**許可**」を選択し、目的の学習者およびアカウントに対してアプリケーションを許可します。 OAuth範囲は、ユーザーのプロファイルに表示される役割だけでなく、アプリケーションの付与です。
3. **推奨条件**&#x200B;を展開し、操作を選択します。 必要なパスとクエリの値を入力します。 POSTまたはPATCHの環境設定の場合は、サンプルIDを置き換え、JSON本文をbodyフィールドに貼り付けます。
4. 「**Try it Out!**」を選択します。 これは本当のリクエストを送ります。 環境設定および無視リストの変更には、テストアカウントを使用します。
5. Inspect **リクエストURL**、生成された&#x200B;**Curl**&#x200B;の値、HTTPステータス、およびレスポンス。 ペイロードの問題を診断する前に、地域ホストとフルパスを確認します。
6. トークン、個人データ、機密性の高い返されたURLを共有する前に、「リクエストURL」、「カール」、「応答の詳細」から削除します。 このガイドに記載されている正常な書き込みでは、空のボディが正常です。

生成されたカールの値は、参照が送信した内容を確認するのに役立ちます。 このガイドでは、コマンドラインの例ではなくHTTPとJSONの例を使用しています。

### ヘッダー

必要な権限を持つ有効な学習者アクセストークンを使用します。 以下のヘッダー値はプレースホルダーです。

```http
Authorization: Bearer <learner-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

環境設定のPOSTおよびPATCHのリクエストの場合は、次の情報も使用できます。

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

ignorePOSTと両方のDELETE操作の要求本文は&#x200B;**ありません**。 それらのパスまたはクエリ入力をJSONペイロードに変換しないでください。

### プライバシーと最小権限

- 完全に登録され、ログインした学習者の場合は、個別のトークンを使用します。 匿名ユーザーにサービスを提供するために、共有学習者トークンを使用しないでください。
- アプリケーションで認証チェックを保持します。 呼び出し側が指定したユーザーIDでは、他の学習者の環境設定を編集できません。
- ワークフローに必要な情報のみを取得します。 好みの選択は、個人の関心やビジネスの背景を明らかにすることができます。
- ログやサポート例には、ベアラートークン、アプリケーションシークレット、ユーザープロファイル全体、または機密応答診断を表示しないでください。
- 返された画像および関連するリソースURLを、アプリケーションの承認済みオリジンポリシーに従って処理します。 返された任意のURLに学習者の資格情報を添付しないでください。

### 書き込みの安全性

変更を送信する前に、目的の学習者、選択したID、操作を記録します。 POSTを交換する前に、現在の環境設定を読み取ってください。 学習者が交換体に保持する予定の選択肢を保持します。

環境設定を書き込んだ後、GET /users/{userId}/recommendationPreferencesを学習者:readと使用して、返されたIDとレベルを意図した結果と比較します。 202応答は、更新されたリソース本文ではありません。 不確かなネットワーク結果が発生した後で書き込みを繰り返す前に、関連する現在の状態を確認し、アクションを盲目的に繰り返さないようにします。

個人の設定の削除、個人の無視リストからの削除、グローバルアカウントの条件の変更を区別します。 所有者が異なると、ワークフローも異なります。

## 規約、ペイロード、ページ割り当ておよび関連情報

### リソースエンベロープと識別子

製品および役割のルックアップは、`data`に配列を返します。 環境設定の読み取りは、`data`で1つのオブジェクトを返します。 属性を解釈する前に、`type`と`id`を読み取ってください。

| リソース | リソースの種類 | 識別子例 | 通常の値 |
| --- | --- | --- | --- |
| 製品基準 | recommendationProduct | recommendationProduct:2101 | data[index].attributes.name、description、imageUrl |
| 役割基準 | recommendationRole | recommendationRole:3101 | data[index].attributes.name、description、imageUrl |
| 学習者の環境設定 | userRecommendationPreferences | userRecommendationPreferences:89701 | data.attributes.productsおよびdata.attributes.roles |

基本設定リソースIDが、パス内のユーザーIDと同じではありません。 ユーザーIDをGET/userから、環境設定IDをGET self環境設定からコピーします。 適切な製品またはロールリストから返された基準IDを使用します。

例えば、架空のIDと短縮応答を使用します。 リクエストを送信する前に、値をアカウントから返された識別子と設定に置き換えます。

### 環境設定の置き換え、更新、削除

| アクション | 操作 | 他の選択肢を保持する方法 |
| --- | --- | --- |
| 学習者の製品および役割の選択の置き換え | POSTの環境設定 | 有効なすべてのファミリーについて、学習者が保持する予定のすべての選択肢を含める |
| 特定の選択範囲の追加または更新 | PATCHの環境設定 | 追加または更新する選択肢を指定します。省略するか、空のファミリ配列を指定すると、他の選択肢は変更されません |
| 選択した条件を削除 | idを使用したDELETE環境設定 | 削除する製品IDまたはロールIDを指定します。残りの選択内容はそのまま残ります |
| この学習者のトレーニングを除外する（推奨しない） | POST無視 | その学習目標に対する呼び出し元の除外のみを変更します。`POST /learningObjects/query`が`filter.excludeIgnoredRecommendations=true`で適用します。 |
| その除外を削除する | DELETE無視 | 同じ完全学習目標IDを使用 |

JSON本文を受け取るPOSTとPATCH。 2つのignore操作とプリファレンスDELETEでは無視されません。

指定した基準がレベルをサポートする場合は、レベルを意図的に含めます。 PATCH上の`levels`配列を省略または空にしても、以前のレベルは保持されません。格納されたレベルは消去されます。そのファミリでレベルが有効になっている場合、環境設定の読み取りに`ADVANCED`が使用されます。

### ページ割り当てと並べ替え

これら8つの操作は、`page[limit]`、`page[offset]`、`page[cursor]`、または`sort`をサポートしていません。 製品と役割の検索では、該当するコレクションが返されます。既知の基準のうち、フォーカスされたバッチについては、ページカーソルとしてではなく、`ids`を使用してください。

別のAPIファミリーのページ割り付けパラメーターを追加しないでください。 サポートされていないページパラメーターでも、このコレクションを制限せずにリクエストの検証をトリガーできます。 このファミリに実装するページサイズの既定、サポートされているオフセット天井、継続カーソルはありません。

別のAPIを介してIDを検出する場合は、エンドポイントのページ割り付けの指示に従います。 別のAPIからのカーソルは、その読み取りシーケンスの継続値であり、永続的な同期チェックポイントではありません。

### バッチの制限とレート

- 製品検索、ロール検索、および基本設定DELETEでは、1回の呼び出しにつき&#x200B;**10個までのコンマ区切りのクエリID**&#x200B;を使用できます。 繰り返されるIDは、引き続きクエリ制限にカウントされます。
- 製品検索で使用できるのは製品IDのみです。ロール検索で使用できるのはロールIDのみです。 環境設定DELETEは、同じクエリで製品IDとロールIDを組み合わせることができます。
- 10-IDの制限は、最初の10件のアカウント条件に対する要求ではなく、大きなページ設定でもありません。 関連のないAPIファミリーの制限をこれらの呼び出しに適用しないでください。
- 各操作は、**1分あたり15件の要求**&#x200B;を公開します。 IDの検出、環境設定の読み取り、慎重な書き込み確認をリクエストの予算に含めます。

### フィールドの選択

3つのGET操作は、`fields[resourceType]`によるフィールド選択をサポートしています。 このパラメーターは、APIリファレンスの操作パラメーターテーブルにリストされていません。 フィールド名はモデルのAPI名であり、UIラベルの名前は変更されません。

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationProducts?fields[recommendationProduct]=name,description,imageUrl
GET https://learningmanager.adobe.com/primeapi/v2/recommendationRoles?fields[recommendationRole]=name,description,imageUrl
GET https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences?fields[userRecommendationPreferences]=products,roles
```

data.attributes.nameなどのJSONコンテナパスではなく、リストされたモデルフィールド名を使用します。 フィールドを選択しても、不足しているフィールドの追加、関連リソースの展開、追加の権限の付与は行われません。 欠落値を診断する場合は、この値なしで開始します。 埋め込み条件モデルでフィールドを選択した場合、そのフィールドの`id`は保持され、それ以降の照合が行われます。

### サポートおよび関連情報を含める

**これら8つの操作のいずれも、拡張をサポートしていません。** リレーションシップを一覧表示しているモデルでは、そのエンドポイントで`include`を使用できません。 プリファレンスのプロダクトとロールは埋め込み属性であり、含まれる関連グラフではありません。

| # | 操作 | 学習者は次のとおりです | 管理操作と含める | 関連情報を読み取るサポートされている方法 |
| --- | --- | --- | --- | --- |
| 1 | GET /recommendationProducts | 非対応 | 非対応 | 参照属性および返されたページリンケージを読み取ります。この操作によるページ拡張はありません。 |
| 2 | GET /recommendationRoles | 非対応 | 非対応 | 参照属性および返されたページリンケージを読み取ります。この操作によるページ拡張はありません。 |
| 3 | GET /users/{userId}/recommendationPreferences | 非対応 | 非対応 | 埋め込まれた製品/ロールを読み取り、別の参照エンドポイントでそのIDを使用します |
| 4 | POST /users/{userId}/recommendationPreferences | 非対応 | 非対応 | GET自身の環境設定を読み返し、焦点を絞った製品/ロールの検索を実行します。 |
| 5 | PATCH /users/{userId}/recommendationPreferences | 非対応 | 非対応 | GET自身の環境設定を読み返し、焦点を絞った製品/ロールの検索を実行します。 |
| 6 | DELETE /users/{userId}/recommendationPreferences | 非対応 | 非対応 | 残りの選択肢をGETセルフ環境設定で読み取る |
| 7 | POST /recommendationPreferences/learningObjects/{loId}/ignore | 非対応 | 非対応 | 別の学習目標GETを使用してトレーニングをInspectし、学習者の推奨事項のエクスペリエンスを確認します |
| 8 | DELETE /recommendationPreferences/learningObjects/{loId}/ignore | 非対応 | 非対応 | 以前にキャプチャした学習目標IDを使用します。ignore-listリソースは返されません。 |

`include=products`、`include=roles`、または`include=pages`を拡張を想定して送信しないでください。 このファミリには、サポートされているネストされたインクルードパスがありません。 サポートされていないクエリを追加しても、関連情報を承認することはできません。

#### 手順A：環境設定を読み上げてクリーンな状態で開始します。

この例では、製品とロールが有効で、レベルがロールに関連付けられていることを前提としています。

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences"
  },
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101",
          "name": "Data Platform"
        },
        {
          "id": "recommendationProduct:2102",
          "name": "Workflow Tools"
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101",
          "name": "Data Analyst",
          "levels": [
            "INTERMEDIATE"
          ]
        }
      ]
    }
  }
}
```

正確なキーを読み取ります。

| 情報 | JSONパス | 意味 |
| --- | --- | --- |
| 環境設定ID | data.typeとdata.id | userRecommendationPreferencesとその完全な返された識別子 |
| 選択した製品 | data.attributes.products | 埋め込まれた製品選択オブジェクト |
| 製品の識別子 | data.attributes.products[index].id | その後の製品参照のID |
| 製品表示名 | data.attributes.products[index].name | その選択肢に関連付けられた名前 |
| 選択したロール | data.attributes.role | 埋め込まれたロール選択オブジェクト |
| ロールの識別子 | data.attributes.roles[index].id | 後続のロール参照のID |
| 選択したロールレベル | data.attributes.roles[index].levels[0] | ロールレベルが有効になっている場合の1つの有効な環境設定レベル |

この例には最上位の`included`配列が存在せず、トラバースする`data.relationships.products`または`data.relationships.roles`がありません。 リクエスト本文では、埋め込みオブジェクトを関係リンケージに移動しないでください。

#### ステップB：選択した製品を別の通話で読み取る

`data.attributes.products`から製品IDをコピーし、最大10個のIDを使用して製品エンドポイントをクエリします：

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationProducts?ids=recommendationProduct:2101,recommendationProduct:2102
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/recommendationProducts?ids=recommendationProduct:2101,recommendationProduct:2102"
  },
  "data": [
    {
      "id": "recommendationProduct:2101",
      "type": "recommendationProduct",
      "attributes": {
        "name": "Data Platform",
        "description": "Data preparation and analytics",
        "imageUrl": "https://example.com/images/data-platform.png"
      }
    },
    {
      "id": "recommendationProduct:2102",
      "type": "recommendationProduct",
      "attributes": {
        "name": "Workflow Tools",
        "description": "Process design and automation"
      }
    }
  ]
}
```

選択した各製品の正確なIDを、`type`が`recommendationProduct`である参照オブジェクトと照合します。 たとえば、ID `recommendationProduct:2102`の選択は、同じIDと種類の製品リソースと一致します。 一致したオブジェクトの`attributes.description`または`attributes.imageUrl`がある場合はそれを読み取ります。

ペアは&#x200B;**（型、ID）**&#x200B;です。 埋め込み製品の選択には、独自の型プロパティは必要ありません。`products`フィールドは、必要な参照の型を識別します。 `data[0]`をすべての選択肢として扱ったり、数値サフィックスをIDとして使用したりしないでください。

#### 手順C：選択したロールを個別に読み取る

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationRoles?ids=recommendationRole:3101
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/recommendationRoles?ids=recommendationRole:3101"
  },
  "data": [
    {
      "id": "recommendationRole:3101",
      "type": "recommendationRole",
      "attributes": {
        "name": "Data Analyst",
        "description": "Business analysis and reporting"
      }
    }
  ]
}
```

ロールリソースを検索するには、必要な型`recommendationRole`と正確な選択IDを使用してください。 説明は`data[index].attributes.description`にあります。 学習者が選択したレベルは、埋め込まれた環境設定の選択に属します。ロールルックアップから想定されたレベルに置き換えないでください。

#### ネストされたキー、ページリンケージ、および存在しない値

- `data.attributes.roles[index].levels[0]`は読み取るJSON応答パスであり、include値ではありません。
- 製品またはロールの参照に`data[index].relationships.pages.data`が含まれている場合、返された各`type`および`id`をページリンケージとして読み取ります。 これらの識別子は、そのルックアップ応答から取得されます。 これらは完全なページコンテンツではなく、このファミリはincludeを使用して展開しません。
- 応答内にページのリンクがないことは、ページが存在しないことを証明するものではありません。 画像URLを指定しても、それを作成することはできません。
- 選択した基準がアクティブな基準のルックアップに表示されない場合は、その基準を非決定のままにして、アクティブな基準を管理者とレビューします。 属性を組み立てたり、別のIDに結合しないでください。
- 選択肢が返されない学習者でも、空の属性を持つ環境設定リソースを使用できます。 `products`または`roles`が見つからなくても、基本設定リソース自体が見つからないわけではありません。

#### 学習目標の種類

環境設定と基準の応答には、固定の主リソースタイプがあります。 学習目標検出の場合、主なタイプは`learningObject`ですが、`attributes.loType`はコース、学習パス、または資格認定を識別します。

```json
{
  "data": [
    {
      "id": "course:4101",
      "type": "learningObject",
      "attributes": {
        "loType": "course"
      }
    },
    {
      "id": "learningProgram:4201",
      "type": "learningObject",
      "attributes": {
        "loType": "learningProgram"
      }
    },
    {
      "id": "certification:4301",
      "type": "learningObject",
      "attributes": {
        "loType": "certification"
      }
    }
  ]
}
```

ignore呼び出しの場合は、返された完全な`id` （`learningProgram:4201`など）をコピーします。 IDプレフィックスとして`learningObject`を使用しないでください。 無視の操作では、作業計画書ではなく、ここに示す3つのトレーニングの種類を受け入れます。

## リソースフィールドとリレーションシップリファレンス

### 製品および役割の参照フィールド

| JSONキーまたはフィールド | タイプ | 説明と使用方法 |
| --- | --- | --- |
| data[].id | 文字列 | 条件IDを入力します。一致する製品データまたはロールGETから取得します。 |
| data[].type | 文字列 | recommendationProductまたはrecommendationRole; idと一緒に使用します |
| data[].attributes.name | 文字列 | 基準の表示名です |
| data[].attributes.description | 文字列（存在する場合） | 基準の説明 |
| data[].attributes.imageUrl | 文字列（存在する場合） | 画像のURLが返されます。このガイドのexample.com URLが示されています。 |
| レベル補正 | APIリファレンスに表示されている配列フィールド | 製品/ロールの参照応答では、学習者が選択したレベルは提供されません。その情報の環境設定リソースを参照してください |
| data[].relationships.pages.data | 識別子配列（存在する場合） | 返された型とIDを持つページリンケージ。これらの操作では拡張はサポートされていません。 |
| links.self | 文字列 | 現在のリソース要求URL |

`levels`が製品または役割の参照によって返されると想定して、レベルセレクターを構築しないでください。 許可されたレベル名とアカウントのレベルの関連付けを使用します。 これらの参照操作では、その関連付けは構成されません。

### 環境設定の読み取りフィールド

| JSONキー | タイプ | 説明と使用方法 |
| --- | --- | --- |
| data.id | 文字列 | 完全なuserRecommendationPreferences ID。環境設定POST/PATCH本体にコピーします。 |
| data.type | 文字列 | userRecommendationPreferences |
| data.attributes.products | 埋め込みオブジェクト配列（存在する場合） | 学習者に対してアクティブな製品選択 |
| data.attributes.products[].id | 文字列 | GET /recommendationProductsの製品ID |
| data.attributes.products[].name | 文字列（存在する場合） | 選択した製品の表示名 |
| data.attributes.products[].levels | 文字列配列（該当する場合） | 製品レベルが有効になっている場合は、1つの有効な優先レベル |
| data.attributes.role | 埋め込みオブジェクト配列（存在する場合） | 学習者に対してアクティブな役割の選択 |
| data.attributes.roles[].id | 文字列 | GET /recommendationRolesのロールID |
| data.attributes.roles[].name | 文字列（存在する場合） | 選択したロールの表示名 |
| data.attributes.roles[].levels | 文字列配列（該当する場合） | ロールレベルが有効になっている場合は、1つの有効な環境設定レベル |

関連付けられたファミリのみがレベルを使用します。 そのファミリに保存されたレベルのない選択がある場合、その環境設定は`ADVANCED`を使用します。 ただし、選択した条件に関連付けられているすべてのトレーニングに学習者がアクセスできることを証明するものではありません。

### 環境設定リクエストフィールド

| JSONキー | タイプ | POST要件 | PATCH使用量 |
| --- | --- | --- | --- |
| データ | Object | 必須 | 必須 |
| data.id | 文字列 | 必須。自己環境設定GETのdata.idを使用します。 | 必須。同じ学習者の環境設定IDを使用 |
| data.type | 文字列 | 必須、userRecommendationPreferences | 必須、userRecommendationPreferences |
| data.attributes | Object | 有効な基準ファミリを指定する | 追加または更新する選択肢を指定します |
| data.attributes.products | オブジェクト配列 | 製品条件が有効な場合は空ではありません | 省略/空白にすると、製品の選択肢は変更されません |
| data.attributes.products[].id | 文字列 | 製品を選択するたびに必要（製品参照からコピー） | 提供された各製品の選択に必須 |
| data.attributes.products[].levels | 文字列配列 | レベルが製品に属している場合のみオプション、最大1つの値 | レベルを指定せずに指定した選択肢は、保存されているレベルをクリアします |
| data.attributes.role | オブジェクト配列 | ロールの条件が有効な場合は空ではありません | 省略/空白にすると、ロールの選択肢は変更されません |
| data.attributes.roles[].id | 文字列 | ロールの選択ごとに必須、ロール参照からコピー | 指定されたロールの選択ごとに必要 |
| data.attributes.roles[].levels | 文字列配列 | レベルがロールに属している場合のみオプション、最大1つの値 | レベルを指定せずに指定した選択肢は、保存されているレベルをクリアします |

グローバル基準の名前、説明、画像、またはページ関係を送信して、環境設定書き込みによって定義を変更しないでください。 ここに表示された選択フィールドのみを使用します。 これらの書き込みでは、スキルや推奨事項のスコアは更新されません。

## エンドポイント1

**GET /recommendationProducts**

学習者の環境設定の選択に関する製品またはトピックの基準を読み込みます。 フォーカスされたID参照を使用して、学習者が既に選択した条件のメタデータを読み取ります。

**学習者：**&#x200B;学習者:read。 **管理者：**&#x200B;はサポートされていません。 **サポートされている割合：** 1分あたり15リクエスト **要求本文：**&#x200B;本文がありません。

### 前提条件とパラメーター

クリーンなリストを作成するには、推奨エクスペリエンスが有効であり、製品基準が有効である必要があります。 管理者は、推奨設定とアクティブな値を所有します。学習者のデフォルトの結果は、設定された表示、カタログアクセスおよびトレーニングマッピングによっても異なります。

| パラメーター | 場所と種類 | 必須 | デフォルトまたは許可された値 | 使用状況 |
| --- | --- | --- | --- | --- |
| id | クエリ；カンマ区切りの文字列ID | 不可 | 省略、最大10 | このエンドポイントのデータ[].idから完全なrecommendationProduct IDを使用します。ここではロールIDは受け付けられません |
| filter.showAllRecommendationCriteria | クエリー； ブーリアン | 不可 | false、trueまたはfalse | IDがない場合、 trueは、学習者カタログフィルタリングを適用する代わりに、アカウントに対して有効なすべての製品条件を読み取ります |
| フィールド[recommendationProduct] | クエリ；カンマ区切りのフィールド名 | 不可 | 省略； id、name、description、imageUrl、pages、levels | オプションのフィールド選択です。この操作のAPI参照パラメーターテーブルに表示されていません |

idsが存在する場合、要求された条件が直接選択されます。show-allパラメータは無視されます。 明示的なID参照は、アカウント内のアクティブな製品基準に制限されたままですが、デフォルトの可視ID検出ステップは実行されません。 IDを機能構成のチェックとして使用するのではなく、製品の可用性をチェックするためのクリーンコールから始めます。

### 要求と応答のクリーン

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationProducts
```

**200 OK**、応答の短縮：

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/recommendationProducts"
  },
  "data": [
    {
      "id": "recommendationProduct:2101",
      "type": "recommendationProduct",
      "attributes": {
        "name": "Data Platform",
        "description": "Data preparation and analytics",
        "imageUrl": "https://example.com/images/data-platform.png"
      }
    },
    {
      "id": "recommendationProduct:2102",
      "type": "recommendationProduct",
      "attributes": {
        "name": "Workflow Tools",
        "description": "Process design and automation"
      }
    }
  ]
}
```

各オブジェクトの`data[index].id`を読み取り、`data[index].type = recommendationProduct`を確認します。 製品の選択またはそれに続く検索で、その完全なIDを使用します。 記述値は`attributes`未満です。

### フォーカス検索とすべてのアクティブ検索

製品リストからIDをコピーします。

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationProducts?ids=recommendationProduct:2101,recommendationProduct:2102
```

学習者カタログフィルタリングを使用せずにアクティブなアカウントの製品基準を取得するには、idを省略してpublic queryパラメーターを使用します。

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationProducts?filter.showAllRecommendationCriteria=true
```

APIリファレンスの説明には、recommendationCriteriaフィルターが記載されています。 この操作にはこのような追加パラメーターは必要ありません。上記のように、showAllRecommendationCriteriaを直接使用してください。 このフィールドには、非アクティブまたは撤回された値は含まれず、トレーニングへのアクセス権も付与されません。

### ページ割り当て、並べ替え、包含、および注意事項

- ページ割り付け、並べ替え、または展開を含めることはサポートされていません。 10-IDの上限はクエリバッチの制限であり、フィルタリングされていない最大コレクションサイズではありません。
- 不正な形式のIDは拒否されます。 見つからない、非アクティブな、または別のアカウントから取得された整形式のIDは、結果から除外されます。参照では、`data: []`と200が返される場合があります。
- このルックアップによってアドバタイズ済みレベルモデルフィールドに値が設定されていると仮定しないでください。 学習者の環境設定から選択したレベルを読み取り、アカウントのレベルの関連付けを使用します。
- グローバルな製品定義は、管理アプリで管理されます。 環境設定では、選択した製品が書き込まれます。名前の変更や編集は行われません。
- オプションのページリンケージが存在する場合にのみ読み取ります。 ページ関係には、含めるパラメーターは追加されません。

### エラーとトラブルシューティング

| HTTPの結果 | 条件 | トラブルシューティング |
| --- | --- | --- |
| 401 | 資格情報または管理コンテキストが無効です | [資格情報と有効な役割](#credentials-and-effective-role) |
| 400 | クリーン・リストに記載されていない製品基準 | [無効な参照基準ファミリー](#disabled-lookup-criterion-family) |
| 400 | 不正な形式の製品ID | [検索条件IDの形式が正しくありません](#malformed-lookup-criterion-ids) |
| 400 | 10個を超えるクエリID | [クエリIDの制限](#query-id-limit) |
| 400 | 無効なフィールドセレクター | [フィールドセレクターキー](#incorrect-field-selector-key)と[値](#incorrect-field-selector-value)が正しくありません |
| 200に空のデータがある | この結果には一致するアクティブな条件がありません | [空の条件の検索](#empty-criterion-lookup) |

ヘッダーエラーについては、[サポートされていないメディアタイプ](#unsupported-media-types)を参照してください。

## エンドポイント2

**GET /recommendationRoles**

学習者の優先度選択のビジネスロール基準を読み込みます。 推奨ロールはUIで名前を変更することができ、ALMアカウント権限ロールではありません。

**学習者：**&#x200B;学習者:read。 **管理者：**&#x200B;はサポートされていません。 **サポートされている割合：** 1分あたり15リクエスト **要求本文：**&#x200B;本文がありません。

### 前提条件とパラメーター

クリーンリストには、推奨エクスペリエンスが有効であり、ロール基準が有効である必要があります。 管理者は、有効なファミリー、アクティブな値、学習者の表示を制御します。 作成者は、関連するトレーニングマッピングを管理します。

| パラメーター | 場所と種類 | 必須 | デフォルトまたは許可された値 | 使用状況 |
| --- | --- | --- | --- | --- |
| id | クエリ；カンマ区切りの文字列ID | 不可 | 省略、最大10 | このエンドポイントのデータ[].idから完全なrecommendationRole IDを使用します。ここでは製品IDは受け付けられません |
| filter.showAllRecommendationCriteria | クエリー； ブーリアン | 不可 | false、trueまたはfalse | IDがない場合、 trueは、学習者カタログフィルタリングを適用する代わりに、アカウントに対してアクティブなすべてのロール条件を読み取ります |
| フィールド[recommendationRole] | クエリ；カンマ区切りのフィールド名 | 不可 | 省略； id、name、description、imageUrl、pages、levels | オプションのフィールド選択です。この操作のAPI参照パラメーターテーブルに表示されていません |

idsが存在する場合、show-allパラメータは無視されます。 明示的な参照は、結果をアカウントのアクティブなロール基準に制限しますが、デフォルトのvisible-ID検出手順とそのロール有効化チェックはバイパスします。 構成を確認する場合は、クリーンリスト呼び出しを使用します。

### 要求と応答のクリーン

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationRoles
```

**200 OK**、応答の短縮：

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/recommendationRoles"
  },
  "data": [
    {
      "id": "recommendationRole:3101",
      "type": "recommendationRole",
      "attributes": {
        "name": "Data Analyst",
        "description": "Business analysis and reporting"
      }
    },
    {
      "id": "recommendationRole:3102",
      "type": "recommendationRole",
      "attributes": {
        "name": "Integration Specialist",
        "description": "Connecting business applications"
      }
    }
  ]
}
```

`data[index].id`と`data[index].type = recommendationRole`を読み取ります。 これらのIDは、ユーザーアカウントの役割の割り当てとしてではなく、基本設定の書き込みに`attributes.roles`で使用します。

### フォーカス検索とすべてのアクティブ検索

ロールの一覧からロールIDをコピーする：

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationRoles?ids=recommendationRole:3101,recommendationRole:3102
GET https://learningmanager.adobe.com/primeapi/v2/recommendationRoles?filter.showAllRecommendationCriteria=true
```

これらを別の選択肢として使用してください。 2番目の呼び出しでは、idが省略され、学習者カタログフィルタリングのないアクティブなアカウントロール条件が取得されます。 APIリファレンスの説明に1つ記載されていても、追加のrecommendationCriteriaフィルターは必要ありません。

### ページ割り当て、並べ替え、包含、および注意事項

- ページ割り付け、並べ替え、または展開を含めることはサポートされていません。 フィルタリングされていないコレクションは、10レコードページではありません。
- 正しくない形式のロールIDは検証に失敗します。 適切な形式の欠落したID、非アクティブなID、またはアカウント間のIDは省略され、空の200アレイが提供される場合があります。
- 参照では、学習者が選択したロールレベルは提供されません。 レベルがロールに関連付けられている場合、環境設定の読み取りには選択したレベルが適用されます。
- レベルがPOSTに属している場合は、製品またはPATCHのロール選択にレベルを関連付けないでください。
- 選択した役割では、トレーニングへのアクセス権や、管理者、作成者、または他のユーザーとして機能する権限が付与されません。

### エラーとトラブルシューティング

| HTTPの結果 | 条件 | トラブルシューティング |
| --- | --- | --- |
| 401 | 資格情報または管理コンテキストが無効です | [資格情報と有効な役割](#credentials-and-effective-role) |
| 400 | ロールの条件はクリーンリストでは使用できません | [無効な参照基準ファミリー](#disabled-lookup-criterion-family) |
| 400 | ロールIDの形式が正しくありません | [検索条件IDの形式が正しくありません](#malformed-lookup-criterion-ids) |
| 400 | 10個を超えるクエリID | [クエリIDの制限](#query-id-limit) |
| 400 | 無効なフィールドセレクター | [フィールドセレクターキー](#incorrect-field-selector-key)と[値](#incorrect-field-selector-value)が正しくありません |
| 200に空のデータがある | この結果には一致するアクティブな条件がありません | [空の条件の検索](#empty-criterion-lookup) |

ヘッダーエラーについては、[サポートされていないメディアタイプ](#unsupported-media-types)を参照してください。

## エンドポイント3

**GET /users/{userId}/recommendationPreferences**

ログインした学習者の現在の製品と役割の環境設定を読み上げます。 この呼び出しは、代替POSTの前に使用し、サポートされている環境設定の変更を確認します。

**学習者：**&#x200B;学習者:read、自分自身のみ。 **管理者：**&#x200B;はサポートされていません。 **サポートされている割合：** 1分あたり15リクエスト **要求本文：**&#x200B;本文がありません。

### 前提条件とパラメーター

レコメンデーションエクスペリエンスが有効である必要があります。 同じ学習者トークンを使用して、呼び出し元のユーザーIDを取得します。

```http
GET https://learningmanager.adobe.com/primeapi/v2/user
```

ID応答の短縮：

```json
{
  "data": {
    "id": "89701",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee"
    }
  }
}
```

| パラメーター | 場所と種類 | 必須 | ソースまたは許可された値 | 使用状況 |
| --- | --- | --- | --- | --- |
| userId | パス；文字列 | 可 | GET /user: data.id | トークン自身の学習者を識別する必要があります |
| フィールド[userRecommendationPreferences] | クエリ；カンマ区切りのフィールド名 | 不可 | id、製品、ロール | オプションのフィールド選択。clean応答の場合は省略します。 |

このエンドポイントには、任意のユーザー読み取りアクセス許可がありません。 管理者トークンは、このパスを介して他のユーザーの環境設定を読み取ることはできません。

### 要求と応答のクリーン

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
```

**200 OK**、ロールに関連付けられたレベルを持つアカウントの応答が短縮されました：

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences"
  },
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101",
          "name": "Data Platform"
        },
        {
          "id": "recommendationProduct:2102",
          "name": "Workflow Tools"
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101",
          "name": "Data Analyst",
          "levels": [
            "INTERMEDIATE"
          ]
        }
      ]
    }
  }
}
```

同じ学習者のPOSTまたはPATCHの本文に対して`data.id`をコピーします。 pathでは`89701`を使用しますが、bodyでは返された`userRecommendationPreferences:89701` 識別子を使用します。

選択内容が返されない場合でも、環境設定リソースは存在します。

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences"
  },
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {}
  }
}
```

このGETを使用して、学習者が最初に書き込む前に環境設定リソースIDを取得します。 空の属性を、ユーザーや環境設定リソースの欠落として扱わないでください。

### ページ割り当て、並べ替え、包含、および注意事項

- これは単一リソースの読み取りで、ページ割り付けや並べ替えのパラメーターはありません。
- 拡張を含めることはサポートされていません。 製品と役割は`data.attributes.products`と`data.attributes.roles`に埋め込まれています。
- [関連情報のチュートリアル](#include-support-and-related-information)で説明したように、説明または画像の場合は、個別の製品またはロールのGET呼び出しで完全なIDを使用します。
- アクティブな基準のみが、製品と役割の選択肢として返されます。 欠落している選択肢と欠落しているグローバル定義を同一視しないでください。
- レベルのない保存済み選択範囲は、そのファミリでレベルが有効になっている場合に`ADVANCED`として読み取られます。 レベルの関連付けがないファミリでは、レベルは省略されます。
- この応答には、無視されたトレーニングは表示されません。また、この応答は推奨結果フィードではありません。

### エラーとトラブルシューティング

| HTTPの結果 | 条件 | トラブルシューティング |
| --- | --- | --- |
| 401 | 資格情報または管理コンテキストが無効です | [資格情報と有効な役割](#credentials-and-effective-role) |
| 400 | userIdがトークンの学習者と異なる | [自己専用ユーザーIDと基本設定ID](#self-only-user-and-preference-ids) |
| 400 | 推奨エクスペリエンスが有効ではありません | [おすすめの機能が有効ではありません](#recommendation-feature-not-live) |
| 400 | 無効なフィールド選択 | [フィールドセレクターキー](#incorrect-field-selector-key)と[値](#incorrect-field-selector-value)が正しくありません |
| 400 | Acceptヘッダーが正しくありません | [サポートされていないメディアの種類](#unsupported-media-types) |

空の属性を持つ既存の自己環境設定リソースは正常に読み取られますが、管理者UIまたは作成者UIで修復するエラーではありません。

## エンドポイント4

**POST /users/{userId}/recommendationPreferences**

学習者の製品および役割の環境設定を作成または再作成します。 **これは置き換え操作です：**&#x200B;以前の製品および役割の選択が削除され、指定されたセットに置き換えられます。

**学習者：**&#x200B;学習者:write、自分自身のみ。 **管理者：**&#x200B;はサポートされていません。 **サポートされている割合：** 1分あたり15リクエスト **要求本文：**&#x200B;必須のJSON。 IDの検出と読み取り戻しに学習者:readも使用します。

### 前提条件と置換するID

1. **開発者：** userIdを取得するには、学習者のトークンでGET /userを使用します。 GET /users/{userId}/recommendationPreferencesを読み取り、本体のdata.idをコピーします。
2. **管理者：**&#x200B;推奨エクスペリエンスが有効であることを確認し、有効な基準ファミリーをすべて特定してください。
3. **管理者：**&#x200B;以下のメインサンプルでは、製品と役割の両方が有効になっており、レベルが役割に関連付けられている必要があります。
4. **開発者：** GET /recommendationProductsからアクティブな製品IDを取得し、GET /recommendationRolesからアクティブなロールIDを取得します。 すべてのサンプルIDをそれらのアカウント値に置き換えます。
5. **学習者および開発者：**&#x200B;既存の選択内容と提案されている置き換えを確認してください。 学習者が保持するすべての製品および役割の選択肢を含めます。有効になっている各ファミリーには、少なくとも1つの選択肢が必要です。

| サンプル値 | 置換 |
| --- | --- |
| パスuserId 89701 | GET /user:ログインした学習者のdata.id |
| Body userRecommendationPreferences:89701 | GETセルフ環境設定：同じ学習者のdata.id |
| recommendationProduct:2101 | GET /recommendationProductsから返される製品ID |
| recommendationRole:3101 | GET /recommendationRolesから返されるロールID |
| 中級者 | 役割レベルが有効になっているアカウントで、学習者が意図して許可されている役割レベル |

環境設定の書き込みでは、指定された製品IDと役割IDをアクティブなアカウント基準と照合してチェックします。 名前やIDから新しい定義を作成したり、関連するトレーニングへのアクセスを許可したりすることはありません。

### パラメーター

| パラメーター | 場所と種類 | 必須 | 使用状況 |
| --- | --- | --- | --- |
| userId | パス；文字列 | 可 | GET/userからの学習者自身のユーザーID |
| body | 本文； JSONオブジェクト | 可 | 戻されたプリファレンスID、type=userRecommendationPreferences、およびproduct/role choice属性を持つデータラッパー |

詳細な[要求フィールド参照](#preference-request-fields)を使用します。 API参照サマリーモデルには、すべてのプリファレンス属性が表示されるわけではありません。以下に示すように、完全なデータラッパーと属性配列を保持します。

### メソッド、パス、およびペースト対応ボディ

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
Content-Type: application/vnd.api+json;charset=UTF-8
```

サンプルIDを置き換え、前提条件を確認した後、このJSONをリクエスト本文フィールドに貼り付けます。

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101"
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101",
          "levels": [
            "INTERMEDIATE"
          ]
        }
      ]
    }
  }
}
```

このサンプルでは、選択を1つの製品と中間レベルの1つの役割に置き換えます。 これらの選択肢を既存のセットに追加する操作ではありません。

### 正常な応答と確認

```http
HTTP/1.1 202 Accepted
```

**応答本文がありません**。 APIリファレンスには、この操作に関する200がリストされています。成功した応答は202 Acceptedです。 この応答から更新された基本設定リソースを解析しないでください。

1. 学習者:readを使用して、GET /users/89701/recommendationPreferencesを呼び出します。
2. 返された製品IDおよび役割IDを、目的の置換と比較します。 置換で省略された選択肢は保持されません。
3. 関連付けられたファミリの戻されたレベルを確認します。 説明と画像には、別々の製品または役割の参照を使用します。

置き換え後の選択図形の例、短縮：

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101",
          "name": "Data Platform"
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101",
          "name": "Data Analyst",
          "levels": [
            "INTERMEDIATE"
          ]
        }
      ]
    }
  }
}
```

### 他のアカウント設定の本体

アカウントの有効なファミリとレベルの関連付けに一致するバリアントのみを使用します。 以下の各JSONオブジェクトは、**置き換え本文**&#x200B;であり、増分更新ではありません。 上記のメソッド、自己専用権限、パス、ID置換手順、および読み取り戻し手順は、すべてのバリエーションに適用されます。

#### 製品レベルのみの製品

**前提条件：**&#x200B;製品基準が有効、役割基準が無効、および製品に関連付けられたレベル。 GET /recommendationProductsからプロダクトIDを取得します。

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101",
          "levels": [
            "BEGINNER"
          ]
        }
      ]
    }
  }
}
```

#### ロールレベルのロールのみ

**前提条件：**&#x200B;役割基準が有効、製品基準が無効、および役割に関連付けられたレベル。 GET /recommendationRolesからロールIDを取得します。

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "roles": [
        {
          "id": "recommendationRole:3101",
          "levels": [
            "INTERMEDIATE"
          ]
        }
      ]
    }
  }
}
```

#### レベルのない製品とロール

**前提条件：**&#x200B;両方のファミリが有効です。どちらのファミリもレベルを使用しません。 それぞれの参照エンドポイントから両方のIDを取得します。

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101"
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101"
        }
      ]
    }
  }
}
```

#### 製品レベルを持つ製品とロール

**前提条件：**&#x200B;両方のファミリが有効です。役割ではなく、製品に関連付けられているレベルです。 それぞれの参照エンドポイントから両方のIDを取得します。

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101",
          "levels": [
            "ADVANCED"
          ]
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101"
        }
      ]
    }
  }
}
```

レベルのない有効なファミリの場合は、そのファミリの選択オブジェクトからレベルメンバを省略します。 別の構成用に書かれたサンプルを満たすために、無効なファミリを送信しないでください。

### ページ割り当て、並べ替え、包含、および注意事項

- この書き込みでは、ページ割り付け、並べ替え、または含めるパラメーターはサポートされていません。 読み取り戻しとメタデータ検索は、別々のリクエストです。
- 有効になっている各ファミリには、POSTに少なくとも1つの選択肢が必要です。 空の配列は、有効なファミリをスキップする方法ではありません。
- 基準IDごとに1つのエントリを使用します。 最大で1つのレベルが受け入れられ、関連するファミリでのみ受け入れられます。
- 名前、説明、画像URL、ページリンケージを書き込み本文の外部に保持します。 グローバル定義の更新ではありません。
- 環境設定を置き換えても、学習者の推薦無視リストがクリアされたり、アカウント推薦設定が変更されたりするわけではありません。

### エラーとトラブルシューティング

| HTTPの結果 | 条件 | トラブルシューティング |
| --- | --- | --- |
| 401 | 資格情報または有効な役割が正しくありません | [資格情報と有効な役割](#credentials-and-effective-role) |
| 400 | パスまたは基本設定本体IDが呼び出し元のIDではありません | [自己専用ユーザーIDと基本設定ID](#self-only-user-and-preference-ids) |
| 400 | 推奨エクスペリエンスが有効ではありません | [おすすめの機能が有効ではありません](#recommendation-feature-not-live) |
| 400 | 有効なファミリがPOSTにありません | [必要なPOSTの選択](#required-post-selections) |
| 400 | 指定されたファミリは無効です | [無効なペイロード基準ファミリー](#disabled-payload-criterion-family) |
| 400 | 間違ったファミリにマップされたレベル | [間違ったファミリーのレベル](#levels-on-the-wrong-family) |
| 400 | 選択したIDが無効です | [選択した製品IDまたはロールIDが無効です](#invalid-selected-product-or-role-ids) |
| 400 | 複数または無効なレベル値 | [複数レベル](#multiple-levels-for-one-choice)および[無効なレベル値](#invalid-level-value) |
| 400 | 1つのIDのエントリが競合しています | [重複する選択が競合しています](#conflicting-duplicate-choices) |
| 400 | 無効な本文ラッパー、型、またはJSON | [データオブジェクト](#missing-data-object)がありません、[属性の種類](#incorrect-attribute-type)と[JSON本文](#invalid-json-body) |

コンテンツの種類とリソースの種類のエラーについては、[サポートされていないメディアの種類](#unsupported-media-types)および[認識されない基本設定のリソースの種類](#unrecognized-preference-resource-type)を参照してください。

## エンドポイント5

**PATCH /users/{userId}/recommendationPreferences**

学習者の他の選択を置き換えずに、選択した製品またはロールの選択を追加または更新します。 指定したIDを持つ既存のエントリが更新され、新しいアクティブな基準を追加できます。

**学習者：**&#x200B;学習者:write、自分自身のみ。 **管理者：**&#x200B;はサポートされていません。 **サポートされている割合：** 1分あたり15リクエスト **要求本文：**&#x200B;必須のJSON。 学習者:readを使用して検出と確認を行います。

### 前提条件とパラメーター

1. **開発者：**&#x200B;呼び出し元のユーザーIDをGET /userから、本文環境設定IDをGET self環境設定から取得します。
2. **管理者：**&#x200B;おすすめの機能が有効になっており、変更しようとしているファミリが有効になっていることを確認してください。
3. **管理者：**&#x200B;メインサンプルにはロールに関連付けられたレベルが必要です。
4. **Developer:** GET /recommendationRolesからrecommendationRole:3101をコピーし、意図したアクティブアカウントロールIDに置き換えます。 本文で実際に返された自己優先IDを使用します。
5. **学習者および開発者：**&#x200B;意図された変更を確認します。 以前に選択したレベルを保持または変更する場合は、明示的なレベルを含めます。

| パラメーター | 場所と種類 | 必須 | 使用状況 |
| --- | --- | --- | --- |
| userId | パス；文字列 | 可 | GET /userからの発信者ID |
| body | 本文； JSONオブジェクト | 可 | 呼び出し元の環境設定ID、type=userRecommendationPreferences、および指定された選択肢を持つデータラッパー |

PATCHでは、すべての使用可能なファミリを提供する必要はありません。 製品またはロールの配列を省略するか空にすると、そのファミリの既存の選択肢は変更されません。

### メソッド、パス、およびペースト対応ボディ

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
Content-Type: application/vnd.api+json;charset=UTF-8
```

**必要なセットアップ：**&#x200B;有効なロール、ロールに関連付けられたレベル。 上記の検出エンドポイントを使用して、userId、環境設定ID、および役割IDを置き換えます。

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "roles": [
        {
          "id": "recommendationRole:3101",
          "levels": [
            "ADVANCED"
          ]
        }
      ]
    }
  }
}
```

これにより、指定されたロールの選択がADVANCEDに変更されます。 その他の役割や製品は、省略によって削除されることはありません。

### 正常な応答と確認

```http
HTTP/1.1 202 Accepted
```

**応答本文がありません**。 APIリファレンスには200がリストされています。成功した応答は202 Acceptedです。

1. 学習者:readと共に、GET /users/89701/recommendationPreferencesを読み取ります。
2. data.attributes.rolesの下で、更新されたロールを完全なIDで検索します。
3. そのレベルが「詳細」であることを確認し、他の選択を変更前の環境設定と比較します。

リードバック応答のロール部分の短縮。その他の選択は表示されません。

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "roles": [
        {
          "id": "recommendationRole:3101",
          "name": "Data Analyst",
          "levels": [
            "ADVANCED"
          ]
        }
      ]
    }
  }
}
```

### 製品アップデートの例

**必要なセットアップ：**&#x200B;製品が有効で、製品に関連付けられているレベルです。 これは、主な役割レベルの例に代わる設定です。 GET /recommendationProductsからrecommendationProduct:2102を取得します。同じ呼び出し元および自己環境設定IDを保持します。

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
Content-Type: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2102",
          "levels": [
            "BEGINNER"
          ]
        }
      ]
    }
  }
}
```

GETセルフ環境設定で、選択した製品のレベルを確認します。 DELETEによって明示的に削除されない限り、その他の製品およびロールの選択肢は保持されます。

### 指定されたロールのレベルを既定にする

**必要なセットアップ：**&#x200B;有効なロールと、ロールに関連付けられたレベル。 学習者がデフォルトレベルを希望していて、前のレベルを維持する必要がない場合にのみ、この本文を使用します。 GET /recommendationRolesからロールIDを取得し、GET self環境設定から環境設定IDを取得します。

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
Content-Type: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "roles": [
        {
          "id": "recommendationRole:3101"
        }
      ]
    }
  }
}
```

このオプションでは、レベルを省略すると、保存されているレベルがクリアされます。環境設定GETでは、ロールレベルが有効な場合にADVANCEDが使用されます。 これにより、ロールの選択が削除されることはありません。 前のレベルを保持するには、その許可された値を明示的に送信します。

### ページ割り当て、並べ替え、包含、および注意事項

- PATCHでは、ページ割り付け、並べ替え、または展開を含めることはサポートされていません。
- 空のファミリ配列では、選択肢は削除されません。 選択した基準IDのDELETEを削除に使用します。
- 指定された選択のレベルは、サブフィールドの部分的な更新ではありません。レベルを省略しても、保存されたレベルは保持されません。
- 指定された基準ごとに、許容されるレベルは1つまでです。 レベルは、アカウントの家族の関連付けと一致する必要があります。
- 本文で一意の基準IDを使用し、選択フィールドのみを送信し、グローバルメタデータは送信しません。

### エラーとトラブルシューティング

| HTTPの結果 | 条件 | トラブルシューティング |
| --- | --- | --- |
| 401 | 資格情報または有効な役割が正しくありません | [資格情報と有効な役割](#credentials-and-effective-role) |
| 400 | パスまたは本文の基本設定IDが呼び出し元のIDではありません | [自己専用ユーザーIDと基本設定ID](#self-only-user-and-preference-ids) |
| 400 | 推奨エクスペリエンスが有効ではありません | [おすすめの機能が有効ではありません](#recommendation-feature-not-live) |
| 400 | 指定されたファミリは無効です | [無効なペイロード基準ファミリー](#disabled-payload-criterion-family) |
| 400 | 間違ったファミリにマップされたレベル | [間違ったファミリーのレベル](#levels-on-the-wrong-family) |
| 400 | 選択したIDが無効です | [選択した製品IDまたはロールIDが無効です](#invalid-selected-product-or-role-ids) |
| 400 | 複数または無効なレベル | [複数レベル](#multiple-levels-for-one-choice)および[無効なレベル値](#invalid-level-value) |
| 400 | 重複する選択の競合 | [重複する選択が競合しています](#conflicting-duplicate-choices) |
| 400 | 無効な本文ラッパー、属性型、またはJSON | [データがありません](#missing-data-object)、[属性の種類](#incorrect-attribute-type)、[JSON本文](#invalid-json-body) |

環境にない有効なファミリPOST規則は、PATCHには適用されません。 ヘッダーまたはリソースの種類のエラーについては、[サポートされていないメディアの種類](#unsupported-media-types)および[認識できない基本設定のリソースの種類](#unrecognized-preference-resource-type)を参照してください。

## エンドポイント6

**DELETE /users/{userId}/recommendationPreferences**

ログインした学習者から選択した製品または役割の環境設定を削除します。 この操作では、アカウントのグローバルな条件定義ではなく、個人の選択が削除されます。

**学習者：**&#x200B;学習者:write、自分自身のみ。 **管理者：**&#x200B;はサポートされていません。 **サポートされている割合：** 1分あたり15リクエスト **要求本文：**&#x200B;本文がありません。 idsクエリが必要です。

### 前提条件とパラメーター

1. 同じ学習者トークンを使用して、GET/userから学習者のuserIdを取得します。
2. GET /users/{userId}/recommendationPreferencesを読み取って、削除する選択された製品IDとロールIDを特定します。 また、製品IDはGET /recommendationProductsから、ロールIDはGET /recommendationRolesから取得されます。
3. 削除が学習者の意図するアクションであることを確認します。 レコメンデーションエクスペリエンスが有効である必要があります。
4. リクエストごとに最大10個の完全な基準IDを準備します。 学習者:readを使用して、後で結果を確認します。

| パラメーター | 場所と種類 | 必須 | 使用状況 |
| --- | --- | --- | --- |
| userId | パス；文字列 | 可 | GET /userからの発信者自身のユーザーID |
| id | クエリ；カンマ区切りの文字列ID | 可 | 環境設定の選択または一致条件の検索からの製品IDまたはロールID。最大10。両方のタイプを組み合わせることができます。 |

recommendationProductまたはrecommendationRoleプレフィックスを含む完全な文字列を使用します。 名前、数字サフィックス、または環境設定リソースIDを指定しても、条件IDを置き換えることはできません。

### リクエストと回答

このボディレス要求を使用する前に、サンプルのユーザーIDと基準IDを置換します。

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences?ids=recommendationProduct:2101,recommendationRole:3101
```

```http
HTTP/1.1 204 No Content
```

**要求本文と応答本文がありません**。 APIリファレンスには、この操作に関する200がリストされ、正常に削除されると204 No Contentが返されます。

### 結果の確認

1. 学習者:readを使用して、GET /users/89701/recommendationPreferencesを読み取ります。
2. 意図した基準IDが返される選択肢に含まれなくなっていることを確認します。
3. 学習者が保持する予定の他の選択肢がまだ存在することを確認します。

有効な選択肢が返されない場合、短い応答は次のようになります。

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences"
  },
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {}
  }
}
```

環境設定リソースは、空の属性と共に存在できます。 DELETEがユーザー、グローバル製品、またはロールリソースを削除することは想定しないでください。

### ページ割り当て、並べ替え、包含、および注意事項

- ページ設定、並べ替え、または展開を含めることはサポートされていません。
- 必要なidクエリは選択した削除リストであり、返されるコレクションのページまたはフィルターではありません。
- 条件の環境設定を削除すると、そのレベルの選択も削除されます。レベル固有のDELETEパラメーターはありません。
- 既に削除された選択肢の削除は、204でも成功する可能性があります。 このステータスは、グローバル基準が削除されたことを示すものではありません。
- 環境設定リソース全体をクリアする場合は、空のid値を使用しないでください。 意図する基準IDを取得し、明示的なバッチを送信します。
- この呼び出しでは、無視したトレーニングをクリアしたり、グローバル推奨設定を変更したりすることはできません。

### エラーとトラブルシューティング

| HTTPの結果 | 条件 | トラブルシューティング |
| --- | --- | --- |
| 401 | 資格情報または有効な役割が正しくありません | [資格情報と有効な役割](#credentials-and-effective-role) |
| 400 | userIdは呼び出し元の学習者ではありません | [自己専用ユーザーIDと基本設定ID](#self-only-user-and-preference-ids) |
| 400 | 推奨エクスペリエンスが有効ではありません | [おすすめの機能が有効ではありません](#recommendation-feature-not-live) |
| 400 | idsクエリが省略されました | [DELETE IDがありません](#missing-delete-ids) |
| 400 | idsに使用可能な値が含まれていません | [空のDELETE ID](#blank-delete-ids) |
| 400 | 製品IDまたは役割IDの形式が無効です | [DELETE条件IDの形式が正しくありません](#malformed-delete-criterion-ids) |
| 400 | 10個を超えるクエリID | [クエリIDの制限](#query-id-limit) |

## エンドポイント7

**POST /recommendationPreferences/learningObjects/{loId}/ignore**

サインインした学習者の推奨無視リストに1つの学習オブジェクトを追加します。 これは学習者の個人的な作業に使用します。アカウントからトレーニングを削除するのではなく、このワークフローを推奨しないでください。

**学習者：**&#x200B;学習者:write。発信者自身の無視リスト。 **管理者：**&#x200B;はサポートされていません。 **サポートされている割合：** 1分あたり15リクエスト **要求本文：**&#x200B;本文がありません。

### 前提条件とパラメーター

1. 目的の学習者トークンと、おすすめのエクスペリエンスが公開されているアカウントを使用します。
2. 学習者が変更する既存のテストトレーニングを選択します。
3. 適切なfilter.loTypes値を使用して、GET /learningObjectsからその完全なIDを取得します。 GET /learningObjects/{id}を使用して、選択したトレーニングを確認します。 「[必要なIDの検索](#find-the-ids-you-need)」セクションには、受け入れられた種類ごとの検出呼び出しが一覧表示されます。
4. コース、学習プログラム、資格認定のタイプを選択できます。 作業計画書を提出したり、学習パスのAPI IDプレフィックスの名前を変更したりしないでください。

| パラメーター | 場所と種類 | 必須 | ソースと承認済みフォーム |
| --- | --- | --- | --- |
| loId | パス；文字列 | 可 | 学習目標の完全なIDの検出/詳細：course:4101、learningProgram:4201、certification:4301 |

操作にuserIdパラメーターがありません。 アクセストークンによって、どの無視リストが変更されるかが決まります。

### ボディレスの要求と対応

course:4101を、選択したコースで返される完全なIDに置き換えます。

```http
POST https://learningmanager.adobe.com/primeapi/v2/recommendationPreferences/learningObjects/course:4101/ignore
```

```http
HTTP/1.1 202 Accepted
```

JSON本文は送信しないでください。 この操作のAPI参照には200が一覧表示されています。成功した応答は&#x200B;**202で、本文は**&#x200B;ではありません。

このリクエストは、IDが正しい形式であること、タイプがコース、学習パス、または資格認定（作業計画書ではない）であること、およびアカウントの推薦条件が有効になっていることを確認するだけです。有効になっていない場合は、HTTP 400を返します。 トレーニングが存在することを&#x200B;**確認しません**。 整形式だが不明なIDも202を返すため、HTTP 202はトレーニングが見つかったわけではなく、リクエストが受け入れられたことを確認します。

学習パスまたは資格認定の場合は、同じパスに独自の完全な識別子を使用します（例：learningProgram:4201またはcertification:4301）。 コースIDの接頭辞を変更するのではなく、対応する学習目標ディスカバリコールからIDを取得します。

### 同意の確認と学習者のエクスペリエンスのレビュー

1. 202応答を確認し、アクションのアプリケーション記録に完全な学習目標IDを保持します。
2. 除外を確認するには、`POST /learningObjects/query`と`filter.excludeIgnoredRecommendations=true`を使用して同じ学習者の学習目標をクエリします（「カタログAPIガイド」を参照）。 無視リストは、そのクエリでのみ適用され、フィルターが`true`の場合にのみ適用されます。既定値は`false`です。 `filter.loTypes`の学習目標の種類に適用され（既定は`course`）、`ids`が指定されるとスキップされます。 `GET /learningObjects`は無視リストを適用しないため、変更の確認に使用しないでください。 このガイドでは、`GET /recommendations`の無視リストの効果について説明していません。
3. 後で除外を解除する場合は、同じ無視パスとIDに対してDELETEを使用します。

この8つのオペレーション・ファミリにはignore-listGET・オペレーションはありません。 GETセルフ環境設定には、製品とロールの選択肢が含まれており、学習目標は無視されません。

### ページ割り当て、並べ替え、包含、および注意事項

- 1回の呼び出しにつき、1つの学習目標がアドレス指定されます。 バッチIDのクエリ、ページ割り当て、並べ替え、または展開を含めることはありません。
- この操作では、呼び出し元の個人の除外のみが変更されます。 コースの削除や廃止、登録の削除、カタログへのアクセス権の変更は行いません。
- 既存の無視エントリを追加しても、同じ学習者と学習目標に対して2つ目の除外は作成されません。
- 対象のアカウントと学習者のワークフローに対して返された学習目標IDを使用します。 除外設定を変更する前に、トレーニングをお読みください。
- グローバル基準の設定およびトレーニングのマッピングは、管理者および作成者が所有し続けます。

### エラーとトラブルシューティング

| HTTPの結果 | 条件 | トラブルシューティング |
| --- | --- | --- |
| 401 | 資格情報または有効な役割が正しくありません | [資格情報と有効な役割](#credentials-and-effective-role) |
| 400 | 不正な形式の学習目標ID | [無効な学習目標ID形式](#invalid-learning-object-id-format) |
| 400 | サポートされていない型（jobAidなど） | [サポートされていない学習目標の種類](#unsupported-learning-object-type) |
| 400 | 推奨エクスペリエンスが有効ではありません | [おすすめの機能が有効ではありません](#recommendation-feature-not-live) |

管理者や作成者が設定していなければ、作業計画書はこれらの無視する操作で受け入れられるタイプになります。

## エンドポイント8

**DELETE /recommendationPreferences/learningObjects/{loId}/ignore**

サインインした学習者の推奨無視リストから学習目標を削除します。 これにより、個人的な除外が削除されます。トレーニング公開、登録、または強制的な推奨操作ではありません。

**学習者：**&#x200B;学習者:write。発信者自身の無視リスト。 **管理者：**&#x200B;はサポートされていません。 **サポートされている割合：** 1分あたり15リクエスト **要求本文：**&#x200B;本文がありません。

### 前提条件とパラメーター

1. 推奨エクスペリエンスが有効なアカウントで、目的の学習者のトークンを使用します。
2. 前の無視アクションでキャプチャした学習目標ID全体を再利用します。 元のソースはGET /learningObjectsまたはGET /learningObjects/{id}です。「[必要なIDの検索](#find-the-ids-you-need)」セクションには、型固有の検出呼び出しが指定されています。
3. 学習者が除外を解除する予定であることを確認します。 受け入れられているタイプは、コース、学習プログラム、資格認定のままです。

| パラメーター | 場所と種類 | 必須 | 使用状況 |
| --- | --- | --- | --- |
| loId | パス；文字列 | 可 | 学習目標の発見や詳細から取得された、無視アクションのために保持されているコース、学習パス、または資格認定IDを完了 |

任意ユーザーのパラメータやリクエスト本文はありません。

### ボディレスの要求と対応

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/recommendationPreferences/learningObjects/course:4101/ignore
```

```http
HTTP/1.1 202 Accepted
```

API参照に200が一覧表示されています。成功した応答は&#x200B;**202で、本文なしで受け入れられます**。 この応答と、環境設定DELETEから返される204を混同しないでください。

### 同意の確認と学習者のエクスペリエンスのレビュー

1. 目的の完全学習目標IDを使用して、202応答でリクエストを確認します。
2. 学習者の除外アクションに関するアプリケーションのレコードを更新します。
3. 結果を確認するには、同じ学習者の学習目標を`POST /learningObjects/query`および`filter.excludeIgnoredRecommendations=true`でクエリします。 その他のクエリフィルターと学習者の可視性は、引き続き適用されます。除外を削除しても、トレーニングが結果に強制的に含まれるわけではありません。

解析するために返されたignore-listリソースはありません。 GET /users/{userId}/recommendationPreferencesは、この除外状態を表示しません。

### ページ割り当て、並べ替え、包含、および注意事項

- ページ割り当て、並べ替え、展開を含める、またはバッチIDパラメーターはサポートされていません。
- 既に削除されたignoreエントリを削除しても、202 Acceptedが返される場合があります。 存在しないIDを削除した場合も、202が返されます。
- このリクエストによって、学習者の製品や役割の選択、グローバル基準、トレーニングパブリケーション、登録が変更されることはありません。
- 無視したトレーニングを特定したのと同じ識別子をすべて使用します。 タイトルや数字の接尾辞は置き換えないでください。

### エラーとトラブルシューティング

| HTTPの結果 | 条件 | トラブルシューティング |
| --- | --- | --- |
| 401 | 資格情報または有効な役割が正しくありません | [資格情報と有効な役割](#credentials-and-effective-role) |
| 400 | 不正な形式の学習目標ID | [無効な学習目標ID形式](#invalid-learning-object-id-format) |
| 400 | サポートされていない型（jobAidなど） | [サポートされていない学習目標の種類](#unsupported-learning-object-type) |
| 400 | 推奨エクスペリエンスが有効ではありません | [おすすめの機能が有効ではありません](#recommendation-feature-not-live) |

## エラーのトラブルシューティング

最初にHTTPステータスを使用し、返された`title`と`source.info`が存在する場合はそれを読み取ります。 API参照の一般的なエラーモデルは`meta.error`と`meta.detail`を示しています。これらの操作の検証応答は、`status`、`title`、`source`などのフィールドを使用します。 診断を読み取るために、`data`リソースまたは1つのユニバーサルエラーラッパーを必要としません。

次のメッセージは&#x200B;**応答フラグメント**&#x200B;であり、完全なエラーエンベロープではありません：

```json
{
  "title": "Bad request. Check url, params and headers",
  "source": {
    "info": "User different from requested user Id"
  }
}
```

一致条件に順序付けされたステップを適用します。 アプリケーションのリクエスト形式の問題を修正します。 管理者、作成者、または統合管理者のUIチェックは、そのロールが所有する設定に対してのみ使用します。 作成者は、トークンのアクセス権、セルフオンリーアクセス権、またはサポートされていない識別子の種類を上書きできません。

`[...]`のメッセージは、診断の値の可変リストを示します。 トラブルシューティング時に実際に返されたテキストを保持します。引用されたメッセージの通常と異なるスペルは、ペイロードフィールド名ではありません。

### 資格情報と有効な役割

**HTTP:** 401。 ロールの不一致に対する&#x200B;**エラータイトル：** `Unauthorized Access`。

**適用対象：** 8つの操作すべて。

1. 開発者： 「承認」に有効な学習者アクセストークンが含まれており、リクエストにアカウントに割り当てられた地域のホストが使用されていることを確認します。
2. 統合管理者： 「アプリケーション」で、この操作に対するアプリケーションの学習者の読み取りまたは書き込み権限を確認します。 管理者付与は、学習者アクセスに代わるものではありません。
3. デベロッパーおよび統合管理者：必要な権限を付与した目的の学習者を承認します。 APIリファレンスで「学習者」を選択すると、トークンではなくドキュメントビューが変更されます。

**UIの所有者で確認：**&#x200B;統合管理者>アプリケーションがアプリケーションのアクセス許可を所有しています。 管理者または作成者のアカウント設定は、無効なトークンを修復したり、自己専用ルールを上書きしたりしません。

### 自己専用ユーザーIDと環境設定ID

**HTTP:** 400。 **エラータイトル：** `Bad request. Check url, params and headers`。

**診断テキストまたは値：**

- `User different from requested user Id`

**適用対象：** 4つの基本設定操作すべて。POST/PATCHも本文基本設定IDを確認します。

1. 開発者：同じ学習者トークンを使用してGET /userを呼び出し、パスでuserIdとしてdata.idを使用します。
2. 開発者： GET自身の環境設定を呼び出し、data.idをPOST/PATCH本体にコピーします。 他のユーザーのIDや標準のユーザーIDを環境設定リソースIDとして使用しないでください。
3. 統合管理者：対象の学習者がアプリケーションを承認したことを確認します。 adminトークンで任意のターゲットを転送するのではなく、呼び出し元のコンテキストを修正します。

**UIの所有者とチェック：**&#x200B;統合管理者>アプリケーションが適用可能な認証チェックです。 管理者/作成者は、これらのエンドポイントを介して別の学習者を編集する権限を付与できません。

### おすすめの機能が有効ではありません

**HTTP:** 400。 **エラータイトル：** `Bad request. Check url, params and headers`。

**診断テキストまたは値：**

- `Recommendation Criteria not enabled for the account`
- `Recommendation Criteria not enabled for the account!`

**対象：** GET/DELETEの基本設定では最初のメッセージを使用し、POST/PATCHの基本設定と無視の操作では2番目のメッセージを使用します。

1. 管理者： Recommendationsで、完了した設定を公開と区別します。 ライセンス認証に関する永続的な決定を行う前に、アカウントの設定とデータを確認してください。
2. 管理者およびカスタマーサクセス：ドキュメント化された推奨データの準備およびアカウントの設定ワークフローを必要に応じて完了します。 作成者にアカウントのアクティベーション状態の変更を依頼しないでください。
3. 開発者：アカウントの準備が整ったら、適切な学習者GETのクリーンを再試行し、現在のIDと設定されたファミリーを使用して書き込みを準備します。

**UIオーナーで確認：**&#x200B;管理者> RecommendationsがGo liveを所有しています。 Go liveは永続的です。環境設定DELETEによるAPIロールバックはありません。

### 無効な参照基準ファミリ

**HTTP:** 400。 **エラータイトル：** `Bad request. Check url, params and headers`。

**診断テキストまたは値：**

- `Product criteria is not enabled for account!`
- `Role criteria is not enabled for account!`

**適用対象：**&#x200B;明示的なIDを使用しない製品またはロールの参照。

1. 管理者： Recommendationsで、ライブ機能と、失敗したエンドポイントに対応する有効な製品ファミリーまたは役割ファミリーを確認します。
2. 開発者：使用可能なファミリのルックアップを使用します。 クリーンな設定チェックを成功させるためだけに、IDや文書化されていないフィルタを追加しないでください。
3. 管理者：このファミリーが学習者エクスペリエンスを対象としている場合は、clean呼び出しを繰り返す前に、アクティブな値と設定を確認します。

**UIの所有者と確認者：**&#x200B;管理者/Recommendationsコントロールが有効なファミリとアクティブな条件を制御します。 作成者のトレーニングマッピングで、無効なアカウントファミリーが有効にならない。

### 間違った形式のルックアップ基準ID

**HTTP:** 400。 **エラータイトル：** `Incorrect field value`。

**診断テキストまたは値：**

- `Invalid product ids: [...]`
- `Invalid role ids: [...]`

**IDを持つ** GET /recommendationProductsおよびGET /recommendationRolesに適用されます。

1. 開発者：一致する参照エンドポイントのdata[].idからIDを読み取ります。 recommendationProductまたはrecommendationRoleの各識別子を文字列として保持します。
2. 開発者：製品参照にロールIDを混在させたり、ロール参照に製品IDを混在させたりしないでください。 名前、接尾辞（数字の接尾辞）および不正な値を削除します。
3. 管理者：予期した値が再検出できない場合は、Recommendationsでアクティブなステータスを確認してください。 これは、ID形式の修正とは別です。

**UIの所有者とチェック：**&#x200B;開発者が正しくない形式の入力を修正しました。 管理者/Recommendationsは、意図した基準がアクティブかどうかにのみ関連します。UI設定によって、受け入れた識別子フォーマットが変わることはありません。

### クエリIDの制限

**HTTP:** 400。 **エラータイトル：** `Bad request. Check url, params and headers`。

**診断テキストまたは値：**

- `Max number of ids that can be passed at a time is 10`

**対象：**&#x200B;製品参照、ロール参照、および基本設定DELETEIDクエリ。

1. 開発者： IDを最大10個のコンマ区切り値のバッチに分割します。
2. 開発者：送信する前に空の値または重複した値を削除してください。繰り返された値は、送信されたクエリの制限にカウントされます。
3. 開発者：次のバッチを個別のリクエストとして処理し、公開されたリクエストレートを維持します。 IDの上限を増やすためにページパラメーターを追加しないでください。

**UIの所有者とチェック：**&#x200B;管理者/作成者UIを設定しない場合、このクエリの制限が発生します。 これは、開発者所有のリクエスト修正です。

### 必要なPOSTの選択

**HTTP:** 400。 **エラータイトル：** `Bad request. Check url, params and headers`。

**診断テキストまたは値：**

- `Product criterias missing in payload, but is enabled in account!`
- `Role criterias missing in payload, but is enabled in account!`

**適用対象：**&#x200B;環境設定POSTのみ。 上記の表現は診断テキストです。

1. 管理者：Recommendationsで有効にする基準ファミリーを指定します。
2. 開発者および学習者：代替のPOSTには、有効なファミリーごとに少なくとも1つの意図されたアクティブな選択を含めます。 GET /recommendationProductsからプロダクトIDを取得し、 GET /recommendationRolesからロールIDを取得します。
3. 開発者：完全なセットを置き換えずに選択した選択肢を更新する操作を行う場合は、代わりにPATCHを使用します。 POST内の空の有効なファミリ配列をオプションとして扱わないでください。

**UIオーナーで確認：**&#x200B;管理者/Recommendationsが有効なファミリを確立します。 開発者は、置き換え後の本体を修正します。アカウントのグローバル製品の最小設定は、2人の学習者の選択に関する要件ではありません。

### 無効なペイロード基準ファミリー

**HTTP:** 400。 **エラータイトル：** `Bad request. Check url, params and headers`。

**診断テキストまたは値：**

- `Product criteria not enabled for account`
- `Role criteria not enabled for account`

**対象：**&#x200B;無効になっているファミリが提供されている場合の基本設定POSTまたはPATCH。

1. 管理者：Recommendationsで有効な製品/ロール構成を特定します。
2. 開発者：無効にしたファミリを本文から削除し、一致する設定固有の例を使用します。 有効になっているファミリに対してPOSTの必要な選択を保持します。
3. 管理者：別の設定が意図されている場合は、まずサポートされているアカウントの設定を確認してください。 作成者に、トレーニングマッピングを通じてファミリーを有効にするように依頼しないでください。

**UIの所有者で、以下を確認してください。**&#x200B;管理者> Recommendationsがファミリー構成を所有しています。 開発者は、無効なファミリを、別の設定用のサンプルに表示されるだけの理由で送信してはなりません。

### 誤った家系における水準低下

**HTTP:** 400。 **エラータイトル：** `Bad request. Check url, params and headers`。

**診断テキストまたは値：**

- `Levels must not be mapped to products!`
- `Levels must not be mapped to roles!`

**レベルの関連付けがないファミリにレベルが指定されている場合に適用される：**&#x200B;基本設定POST/PATCH。

1. 管理者： Recommendationsで、レベルが製品やロールに関連付けられているか、またはどちらも関連付けられていないかを確認します。
2. 開発者：関連付けられていないファミリからレベルを削除します。 レベルが有効になっている場合は、提供されている各選択肢について、初級、中級、上級のいずれかを送信してください。
3. 作成者：管理者が関連付けを確認した後、トレーニングの推奨マッピングで目的の構成を確認します。 これにより、別のペイロード関連付けが承認されません。

**UIの所有者で以下を確認してください。**&#x200B;管理者/Recommendationsはレベルの関連付けを所有し、トレーニング設定のオーサリングはトレーニングマッピングを所有します。 両方のファミリにレベルを送信しないでください。

### 選択した製品IDまたは役割IDが無効です

**HTTP:** 400。 **エラータイトル：** `Bad request. Check url, params and headers`。

**診断テキストまたは値：**

- `Invalid product id(s) supplied : [...]`
- `Invalid role id(s) supplied : [...]`

**適用対象：**&#x200B;指定した選択内容がアクティブなアカウントの条件に含まれていない場合の基本設定POST/PATCH。

1. 開発者：学習者のアカウントコンテキストと一致するプロダクトまたはロールGETを通じて、IDを再検出します。 all-activeオプションを使用する場合は、idを省略し、filter.showAllRecommendationCriteria=trueを使用します。
2. 管理者： Recommendationsで、無効な値や廃止された値としてだけでなく、意図された各基準が有効であることを確認します。 稼動開始後に新しく追加された値は非アクティブになります。
3. 開発者：古いIDや間違ったアカウントIDを置き換え、GETから環境設定IDを削除し、意図したアクティブな選択内容のみを送信します。 基準名からIDを作成しないでください。

**UIオーナーで次を確認：**&#x200B;管理者> Recommendationsはアクティブなグローバル値を所有しています。 作成者のトレーニングマッピングでは、この書き込みによって選択できる非アクティブなグローバル基準は作成されません。

### 1つの選択肢に複数のレベルを選択

**HTTP:** 400。 **エラータイトル：** `Bad request. Check url, params and headers`。

**診断テキストまたは値：**

- `More than one levels supplied : [...]`

**指定された選択肢に複数のレベルがある場合に適用される：**&#x200B;基本設定のPOST/PATCH。

1. 開発者および学習者：基準とするレベルを1つ選択し、1要素レベルの配列を送信します。
2. 管理者：レベルが、変更するファミリに関連付けられていることを確認します。 この設定では、環境設定の選択ごとのレベル数は増加しません。
3. 開発者：修正された書き込み後に環境設定を読み取り、選択した基準IDとレベルを確認します。

**UIオーナーとチェック：**&#x200B;管理者/Recommendationsは、レベルの関連付けのチェックです。 管理者/作成者UIを設定しても、マルチレベルの環境設定アレイはここで有効になりません。

### 無効なレベル値

**HTTP:** 400。 **エラータイトル：** `Bad request. Check url, params and headers`。

**診断テキストまたは値：**

- `Invalid level supplied : [...]`

**指定されたレベル値が無効な場合に適用される：**&#x200B;基本設定POST/PATCH。

1. 開発者：大文字と小文字を区別し、移動される表示ラベルやカスタムラベルではなく、レベル配列でBEGINNER、INTERMEDIATE、ADVANCEDの値を正確に使用します。
2. 管理者：ファミリにレベルの関連付けがあることを確認します。そのファミリに対してレベルが設定されていない場合は、レベルを削除します。
3. 開発者：修正後の本文を送信し、GETセルフ環境設定を通じて有効なレベルを確認します。

**UIの所有者で確認：**&#x200B;管理者> Recommendationsが関連付けを所有しています。 管理者も作成者も、名前を変更されたUIラベルを通じて任意の新しいAPIレベルリテラルを追加することはできません。

### 重複する選択の競合

**HTTP:** 400。 **エラータイトル：** `Bad request. Check url, params and headers`。

**診断テキストまたは値：**

- `Conflicting product preferences supplied [...]`
- `Conflicting role preferences supplied [...]`

**適用対象：**&#x200B;環境設定のPOST/PATCHで、同じ条件のエントリが競合しています。

1. 開発者：指定されたすべての基準IDを比較し、IDごとに1つの選択オブジェクトを保持します。
2. 開発者と学習者：送信する前に、同じIDに対して異なるレベルを解決します。 記述メタデータを書き込みから削除し、選択IDと該当するレベルのみを送信します。
3. 開発者：目的の交換品またはアップデート本体を再構築し、環境設定GETを使用して結果を確認します。

**UIの所有者とチェック：**&#x200B;重複するリクエストエントリに対して、管理者/作成者のUIを変更する必要はありません。 開発者と学習者は目的の選択を解決します。

### データオブジェクトがありません

**HTTP:** 400。 **エラータイトル：** `Data object missing`。

**必要なデータラッパーが見つからない場合に適用される：**&#x200B;基本設定POST/PATCH。

1. 開発者：トップレベルのデータオブジェクトで、完全なスタンドアロンJSONサンプルを使用します。製品/ロールや属性だけでなく使用します。
2. 開発者： ID、型、属性をデータ内に格納します。 GETセルフ環境設定から環境設定IDを取得し、type=userRecommendationPreferencesを使用します。
3. 開発者：ドキュメント化されたContent-Typeを含むJSONとしてリクエストが送信されたことを確認し、修正された本文で再試行してください。

**UIの所有者とチェック：**&#x200B;管理者/作成者UIが設定されていない場合、見つからないJSONラッパーが修復されます。 これは、開発者が所有するペイロード修正です。

### 属性タイプが正しくありません

**HTTP:** 400。 **エラータイトル：** `Field Type incorrect`。

**解析済みの属性の型が正しくない場合に適用される：**&#x200B;基本設定POST/PATCH。

1. 開発者：ユーザーIDおよび条件IDを文字列として保持します。 製品/役割を選択オブジェクトの配列として送信し、レベルをスカラーレベルの文字列ではなく文字列配列として送信します。
2. 開発者：本文と[基本設定要求フィールド](#preference-request-fields)セクションを比較し、応答のみのメタデータを削除します。 他の不正なボディ形状は、一般的な入力エラーを引き起こす可能性があるため、1つのフィールド名だけで診断しないでください。
3. 開発者：修正したJSON本文を再試行し、返されたHTTPステータスと診断情報を確認します。

**UIの所有者とチェック：**&#x200B;管理者/作成者UI設定でJSONフィールドの種類が変更されていません。 開発者がリクエストフォーマットを修正します。

### 無効なJSON本文

**HTTP:** 400。 **エラータイトル：** `Invalid format supplied for attributes/body, please check your input payload`。

**適用対象：**&#x200B;環境設定のPOST/PATCHに対するJSONが読み取り不能か、形式が正しくありません。

1. 開発者：ペースト対応の完全な本文を使用します。 二重引用符で囲まれたプロパティ名と文字列、対応する中括弧または角かっこ、および末尾にカンマが含まれていないかどうかを確認します。
2. 開発者： Content-Typeをチェックし、本文が引用符で囲まれたJSON文書やフォームフィールドではなくJSONであることを確認します。
3. 開発者：サンプルIDをアカウントから返された文字列IDに置き換え、修正したリクエストを送信します。

**UIの所有者とチェック：**&#x200B;管理者/作成者UIの変更でJSON構文が修正されていない。 統合管理者の関与が必要となるのは、資格情報または権限に関する個別の問題のみです。

### DELETEIDがありません

**HTTP:** 400。 **エラータイトル：** `Missing Parameter`。

**診断テキストまたは値：**

- `ids`

**必要なIDクエリがない場合に適用される：**&#x200B;基本設定DELETE。

1. 開発者：現在の環境設定を読み取り、削除する選択した製品/ロールIDを特定します。
2. 開発者： 10個までの完全なコンマ区切り基準IDを持つ空でないIDクエリを追加します。
3. 開発者： JSON本文を送信せず、残りの選択肢をGET自身の環境設定で確認します。

**UIの所有者とチェック：**&#x200B;不足している要求パラメーターを置き換える管理者/作成者UI設定はありません。 開発者がクエリを提供します。

### 空のDELETEID

**HTTP:** 400。 **エラータイトル：** `Bad request. Check url, params and headers`。

**診断テキストまたは値：**

- `No valid criteria Ids supplied!`

**クエリに空白以外の条件IDが含まれていない場合に適用される：**&#x200B;基本設定DELETE。

1. 開発者：環境設定をクリアするためのショートカットとして、空のID値を送信しないでください。
2. 開発者および学習者： 「GET・セルフ」作業環境から目的の既存の選択肢を選択します。削除する選択肢がない場合、削除リクエストは不要です。
3. 開発者：最大10個のIDをまとめて明示的な空でないIDを送信し、環境設定を読み取り直します。

**UIの所有者とチェック：**&#x200B;空白のクエリ値に対して、管理者/作成者UIの変更は必要ありません。 開発者は、実際に選択された削除リクエストを準備します。

### DELETE基準IDの形式が正しくありません

**HTTP:** 400。 **エラータイトル：** `Bad request. Check url, params and headers`。

**診断テキストまたは値：**

- `Invalid criteria Ids supplied : [...]`

**対象：** IDが商品またはロールの基準DELETEではない場合の基本設定識別子。

1. 開発者：自身の環境設定または一致する参照から、完全なrecommendationProductまたはrecommendationRole IDをコピーします。
2. 開発者：このクエリには、ユーザーID、環境設定リソースID、学習目標ID、または基準名を含めないでください。
3. 開発者：リクエスト本文を付けずに修正されたコンマ区切りIDを送信し、残りの選択肢を後で確認します。

**UIの所有者とチェック：**&#x200B;管理者/作成者UI設定が条件IDの文法を変更しません。 目的のグローバル値が再検出できない場合にのみ、 Admin > Recommendationsを使用します。

### 無効な学習目標ID形式

**HTTP:** 400。 **エラータイトル：** `Bad request. Check url, params and headers`。

**診断テキストまたは値：**

- `Either LO id is blank or not as per public api specification`

**適用先：**&#x200B;両方とも操作を無視します。

1. 開発者：適切なタイプフィルターを使用してGET /learningObjectsから完全な学習オブジェクトIDを取得し、GET /learningObjects/{id}で確認します。
2. 開発者：返されたコース、学習プログラム、または資格認定IDをloIdで使用します。 タイトル、ベア番号、変更されたプレフィックスを使用しないでください。
3. 管理者と作成者：発見中に目的のトレーニングが見つからない場合は、そのカタログへのアクセスとトレーニングの出版物を確認します。 これらのチェックでは、間違った形式の文字列は修復されません。開発者は正しい返されたIDを提供します。

**UIの所有者とチェック：**&#x200B;開発者がIDの書式設定を修正します。 管理者はカタログへのアクセス権を所有します。作成者は目的のトレーニングとパブリケーションを所有し、権限の変更は行いません。

### サポートされていない学習目標タイプ

**HTTP:** 400。 **エラータイトル：** `Bad request. Check url, params and headers`。

**診断テキストまたは値：**

- `Lo type supplied is not valid`

**適用対象：**&#x200B;両方とも、作業計画書を使用する要求を含む操作を無視します。

1. 開発者：このサポートされている無視ワークフローのコース、学習パス、または資格認定を選択します。
2. 開発者：明示的なfilter.loTypes値を持つGET /learningObjectsを介して適切なIDを見つけ、実際に返されたプレフィックスを保持します。
3. 管理者と作成者：作業計画書は、この「無視」ワークフローの外部に保持します。 このエンドポイントにIDを受け入れるために、IDの名前を変更したり、アカウントの権限を変更したりしないでください。

**UIの所有者とチェック：**&#x200B;これら2つの操作の作業計画書を有効にする管理者/作成者UI設定はありません。

### フィールドセレクターキーが正しくありません

**HTTP:** 400。 **エラータイトル：** `Incorrect field key`。

**適用対象：**&#x200B;フィールドセレクターが無効なリソースキーを使用している場合の3つのGET操作。

1. 開発者：適切な読み取りにフィールド[recommendationProduct]、フィールド[recommendationRole]、またはフィールド[userRecommendationPreferences]を使用します。
2. 開発者： UIカテゴリの名前を変更したり、エンドポイント名を複数化したりするのではなく、正確なリソースタイプのスペルを維持します。
3. 開発者：セレクターを削除し、フィールドの選択が必要でない場合は、クリーンなGETを作成します。

**UIの所有者とチェック：**&#x200B;管理者/作成者UIの変更を行わない場合、APIリソースキーが修正されます。 これは、開発者所有のクエリ修正です。

### フィールドセレクターの値が正しくありません

**HTTP:** 400。 **エラータイトル：** `Incorrect field value`。

**適用対象：**&#x200B;要求されたフィールド名が無効な場合の3つのGET操作。

1. 開発者：エンドポイントのパラメーターテーブルでそのモデルにリストされているフィールド名を使用します。 完全なdata.attributesパスをフィールド名として使用しないでください。
2. 開発者：後続のタイプとIDの照合を実行するときに、埋め込み条件IDを保持します。
3. 開発者：存在しない値を診断する際に、クリーンな応答としてフィールド選択を省略します。

**UIの所有者とチェック：** UI条件の名前を変更しても、新しいAPIフィールドは追加されません。 管理者/作成者の設定なしでは、無効なフィールド名が修復されます。

### サポートされていないメディアタイプ

**HTTP:** 400。 **エラータイトル：** `Unsupported Media Types`。

**対象：**&#x200B;操作に対してメディアヘッダーが受け付けられない要求。

1. 開発者：応答にAccept: application/vnd.api+json;charset=UTF-8を使用します。
2. 開発者：環境設定のPOST/PATCHについては、 Content-Type: application/vnd.api+json;charset=UTF-8でJSON本文を送信します。 path-only ignore呼び出しまたは環境設定DELETEには、JSON本文を追加しないでください。
3. 開発者： InspectリクエストのURL、メソッド、ヘッダー、APIリファレンスの実際の本文、および秘密が墨消しされた状態。

**UIの所有者とチェック：**&#x200B;管理者/作成者UI設定なしではメディアヘッダーが修正されます。 開発者はHTTPリクエストを修正します。統合管理者は、別の認証エラーに対してのみ権限を確認します。

### サポートされていないページ番号割り当てでのページ検証

**HTTP:** 400。 指定された制限が超過している場合は&#x200B;**エラータイトル：** `Page limit exceeded`、負のページ値である場合は`Bad request. Check url, params and headers`。

**診断テキストまたは値：**

- 指定されたページ制限が超過している場合は`10`。

**適用対象：**&#x200B;サポートされていないページパラメーターでも、検証に失敗する可能性があります。これらの操作では、ページ割り当ては実装されません。

1. 開発者：ページ[limit]、ページ[offset]、ページ[cursor]を削除し、これらの8つの操作から並べ替えます。ページサイズを縮小して応答がページ化されると仮定する必要はありません。
2. 開発者：フォーカスされた基準の検索または環境設定の削除には、最大10個のIDを使用します。 別のAPIの検出リストの場合は、独自のページ割り当てルールに従います。
3. 開発者：クリーンな要求を行い、正しいリストまたは単一リソースのエンベロープを使用して結果を検査します。

**UIの所有者とチェック：**&#x200B;管理者/作成者UI設定なしでこのファミリのページ設定を有効にしたり、負のページ値を有効にしたりします。

### 認識されない基本設定リソースの種類

**HTTP:** 400。 **エラータイトル：** `Model path doesn't exist`。

**適用先：**&#x200B;基本設定本文に認識できないdata.typeがあります。 別の登録済みリソースタイプを使用すると、汎用入力エラーが発生する可能性があります。

1. 開発者： data.type=userRecommendationPreferencesを正確に指定したスペルで使用します。
2. 開発者： data self preferencesから同じ学習者のプリファレンスIDをコピーし、products/rolesをGET.attributes内に保持します。
3. 開発者：別のAPIファミリー用に準備された本文をスタンドアロンの環境設定例と置き換え、正しい学習者の権限で再試行してください。

**UIの所有者とチェック：**&#x200B;管理者/作成者UI設定なしでは、新しい基本設定リソースの種類が追加されます。 その現像剤は体を矯正する。

### 汎用入力エラー

**HTTP:** 400。 **エラータイトル：** `Generic Error. Check your input.`。

**適用対象：**&#x200B;より具体的な診断を提供しない他の無効な入力図形または変換。

1. 開発者：この操作の例に対して、メソッド、地域ホスト、パスID、クエリ名、および必要なJSONデータ/id/型構造を確認します。
2. 開発者：サポートされていないパラメーターと応答のみの本文フィールドを削除します。 文字列IDと文書化された配列を使用して本文を再構築します。
3. 開発者：関連するクリーンなGETを作成して、呼び出し元と条件を確認します。 サポートが必要な場合は、資格情報や完全なユーザー応答ではなく、方法/パス、ステータス、墨消しされた診断を共有します。

**UIの所有者とチェック：**&#x200B;開発者が要求の図形を修正します。 管理者/Recommendationsはアカウントの設定に関連し、統合管理者/アプリケーションは別の認証問題に関連します。 どちらも有効な入力の代用にはなりません。

### 空の条件の検索

**HTTP:** 200。 **結果：**&#x200B;空の正常なコレクションです。エラータイトルは必要ありません。

**応答図形：** `data`は空の配列です。

**適用対象：**&#x200B;製品またはロールの検索で、条件が返されません。

1. 開発者： IDとフィールド選択を削除して、クリーンなリストを試してください。 空のID参照をグローバルインベントリと解釈するのではなく、同じ学習者/アカウントのコンテキストを確認します。
2. 管理者： Recommendationsでライブ機能、有効なファミリー、アクティブな値を確認します。 デフォルトの学習者フィルタリングについては、学習者のカタログへのアクセスも確認してください。
3. 作成者：カタログにリンクする条件が必要なトレーニングの製品または役割のマッピングを確認します。
4. 開発者：ワークフローにデフォルトの学習者がフィルタリングしたセットではなく、アクティブなアカウント基準が必要な場合は、filter.showAllRecommendationCriteria=trueをIDなしで使用します。 メタデータを生成する代わりに、見つからない一致を未解決のままにします。

**UIの所有者とチェック：**&#x200B;管理者は推奨構成、アクティブな値、およびカタログを所有し、作成者はトレーニングマッピングを所有します。 200空の配列はトークン形式の問題ではなく、グローバルな基準が存在しないことが証明されません。

## 重要な使用上の注意

| Topic | 覚えておくべきこと |
| --- | --- |
| 個人データとグローバルデータ | 環境設定の書き込みによって、学習者の選択内容が変更されます。 管理者は、グローバルな製品/ロール値とアカウント設定を管理します |
| 役割とOAuth付与 | 推奨ロールは関心カテゴリであり、アカウントロールやOAuth権限ではありません |
| POST安全性 | POSTは製品とロールセットに取って代わり、残すすべての選択肢を含みます |
| PATCH安全性 | ファミリの配列を省略したり空にしたりしても、選択肢は削除されません。 指定された選択肢で省略されたレベルは、格納されたレベルをクリアします |
| 有効レベル | ファミリでレベルが有効になっている場合、読み込まれた基本設定では、保存されたレベルのない選択に対してADVANCEDが使用されます |
| 削除 | 環境設定DELETEには明示的な基準IDが必要です。 無視DELETEには1つの学習目標IDが必要です。 グローバルなトレーニングやアカウントの基準も削除されません。 |
| アクティブな値 | Go-live開始後に新しく追加された条件は非アクティブになります。管理者UIだけでは不十分です。 |
| 空のリード | 所在不明、非アクティブ、または範囲外のルックアップIDは省略できます。 グローバル削除の証明として空の結果を使用しないでください |
| 関連情報 | プロダクト/ロールは埋め込みプリファレンス属性です。 説明と画像を個別の参照で読みます（含まれません）。 |
| 続行 | これら8つの操作には、ページ割り付けやカーソルのインターフェイスはありません。 別のAPIで使用されるカーソルは、永続的な同期チェックポイントではありません |
| 成功事例 | 環境設定POST/PATCHおよび両方のignoreアクションは空の202を返し、環境設定DELETEは空の204を返します。 |

不確かなネットワーク結果が発生した後で変更を繰り返す場合は、その前に該当する状態と対象の学習者を確認してください。 選択肢の置き換え、選択肢の削除、およびトレーニングの除外の削除を明確に区別してください。

## 共通ワークフローの作成

### 学習者の設定画面

1. **管理者と作成者：**&#x200B;ライブ推奨の設定、有効な基準値、目的のトレーニングマッピングを完了します。
2. **統合管理者：**&#x200B;このワークフローに必要な学習者の読み取りおよび書き込み権限を持つアプリケーションを登録します。
3. **開発者：** GET /userを呼び出し、userIdとしてサインインした学習者のdata.idを保持します。
4. **開発者：**&#x200B;現在の属性が空の場合でも、GET自身の基本設定を呼び出し、POST本体のdata.idを保持します。
5. **開発者：**&#x200B;有効なファミリの製品リストと役割リストを読み込みます。 デフォルトの学習者が表示できるリスト、または環境設定画面に適した文書化された「すべてアクティブ」オプションを使用します。
6. **学習者：**&#x200B;関連するファミリーの製品、役割、および許可された1つのレベルを選択します。
7. **開発者：**&#x200B;エンドポイント4から該当する代替本文を送信し、GET自体の基本設定を使用して返された選択肢を比較します。

UIでトピックや領域などのラベルが使用されている場合は、APIキーやリソースタイプを変更しないでください。 リストの回答から条件IDを取得します。表示名からは取得しません。

### 他の選択肢を失うことなく、1つの環境設定を変更

1. 現在の自己環境設定リソースを読み、その完全なIDによって変更する選択肢を特定します。
2. 再検出が必要な場合は、一致する製品またはロールリストからその基準IDを取得します。
3. 関連するPATCH例を使用します。 置換POSTを送信するのではなく、関連のない選択肢を省略します。
4. 指定されたレベルが有効な選択肢に、意図された有効なレベルを明示的に含めます。
5. 環境設定リソースを読み返し、変更された選択と残す選択の両方を比較します。

PATCH内の空のファミリ配列は削除コマンドではありません。 代わりに、選択した削除ワークフローを使用してください。

### 選択した選択肢をまとめて削除

1. GETセルフ環境設定を読み、学習者が削除する製品/ロールIDを確認します。
2. 最大10個の完全なコンマ区切りIDを含む環境設定DELETEを使用します。意図した場合にのみproductとrole IDを混在させます。
3. 空の204の成功を確認し、環境設定リソースをもう一度読み取ります。
4. 追加の削除の場合は、残りの意図されたIDから次の明示的なバッチを形成します。
5. 目的の削除が完了したら、停止します。 このファミリに対して空のIDクエリーを送信したり、カーソルループを実装しないでください。

このワークフローでは、個人の選択肢が削除されます。 管理者の基準の定義は個別のままです。

### 推奨事項を無視し、後で除外を削除する

1. 学習者ワークフローの対象となる既存のトレーニングを選択し、「[必要なIDを見つける](#find-the-ids-you-need)」セクションの関連する学習目標探索呼び出しからそのIDを取得します。
2. 選択したトレーニングをGET /learningObjects/{id}でInspectし、返されたIDと型のコンテキストを正確に保持します。
3. 学習者のトークンを使用し、リクエスト本文を指定せずに、除外POST/recommendationPreferences/learningObjects/{loId}/ignoreを指定して追加します。
4. 空の202応答を確認します。 除外を確認するには、`filter.excludeIgnoredRecommendations=true`と同じ学習者に対して`POST /learningObjects/query`を実行します。
5. 学習者が除外を解除した場合は、同じパスに対してDELETEを使用し、ID全体を使用します。この場合も本文は使用しません。

アプリケーションのアクションレコードと学習者UIは、環境設定GETとは別のものです。 このGETでは、無視されたトレーニングリストは表示されません。 除外を削除しても、トレーニングを公開、登録、または強制的に推奨するコマンドにはなりません。

### より豊富な環境設定メタデータを読む

1. フィールドを選択せずにGETセルフ環境設定で開始するか、含めます。
2. data.attributesの下にある埋め込み製品IDとロールIDを読み取ります。
3. 製品IDと役割IDを最大10個のバッチに個別にグループ化します。
4. 実際にコピーされたIDを使用して、GET /recommendationProducts?ids=...およびGET /recommendationRoles?ids=...を使用します。
5. 各選択肢を、必要なリソースの種類と完全なIDで一致させます。 一致した参照オブジェクトの属性を説明または画像URLから読み取ります。
6. 配列位置によって別のリソースのメタデータを添付するのではなく、見つからない一致未解決を維持し、管理者とアクティブな条件を確認します。

要求とJSONの完全な例については、[サポートと関連情報を含める](#include-support-and-related-information)を参照してください。 これらは個別の読み込み呼び出しであり、ネストされたinclude拡張ではありません。

### 編集中に意図したレベルを保持する

1. アカウントに関連付けられているファミリーの現在の環境設定の選択と有効なレベルを読み取ります。
2. 選択を変更する前に、学習者が意図するレベルを確認します。
3. 保存を行う場合は、指定された選択肢を使用してレベルを明示的に送信します。
4. IDのみのPATCHバリアントは、学習者がデフォルトレベルを希望する場合にのみ使用します。
5. 選択範囲を読み戻して、レベルを比較します。 レベルの消去と条件の選択の削除を混同しないでください。

## 起動の準備

- **管理者：**&#x200B;ライブ推奨エクスペリエンスとサポートされているアカウント環境を確認してください。 Go Liveは永続的なアカウントの決定として扱われます。
- **管理者：**&#x200B;有効なファミリ、アクティブな値、および製品/役割レベルの関連付けを確認します。 新しく追加された無効な値を、学習者の選択フローに表示する前に確認します。
- **作成者：**&#x200B;目的のトレーニングのマッピングとパブリケーションを確認してください。**管理者**&#x200B;は関連するカタログへのアクセスを確認してください。
- **統合管理者：**&#x200B;アプリケーションの学習者の読み取りおよび書き込み権限、および対象の学習者/アカウントの承認を確認してください。
- **開発者：**&#x200B;ユーザーID、基本設定ID、製品ID、役割ID、および学習目標IDを区別します。 「[必要なIDの検索](#find-the-ids-you-need)」セクションに一覧表示されている検出エンドポイントから取得します。
- **開発者：**&#x200B;代替POSTを慎重に検討してください。選択した変更内容にはPATCHを使用し、選択した削除にはDELETEを使用します。
- **開発者：**&#x200B;レベルが有効な選択を更新する場合は、意図した有効なレベルを明示的に保持します。
- **開発者：** JSONリソースを必要とせずに、空の202および204の成功応答を処理します。 必要に応じて、個別の環境設定の読み取りを使用します。
- **開発者：**&#x200B;最大10個のクエリIDを使用し、公開されたレートを維持します。 サポートされていないページ設定、並べ替え、またはパラメーターを追加しないでください。
- **開発者：**&#x200B;関連するメタデータは、配列のインデックス、名前、または数値サフィックスではなく、型とIDで一致します。 値を作成せずに存在しないオプションフィールドを処理します。
- **開発者および統合管理者：**&#x200B;トークンと個人データをログ、共有されたCURL出力、スクリーンショット、およびサポート例から除外します。 アカウントに割り当てられた地域ホストを使用します。
- **学習者および開発者：**&#x200B;テストデータを学習者データで使用する前に、意図された置き換え、更新、削除、およびテストデータのワークフローの無視を実行してください。

## CSV に関する FAQ

**管理者トークンは、学習者の推奨設定を読み取ったり変更したりできますか？**
掲示板で このファミリーの8つの操作は、すべて学習者のみです。 環境設定の読み取りと書き込みは自己専用です。操作を無視する場合は、トークン自身の学習者を使用します。 他のAPIファミリーへの管理者アクセスでは、これらの呼び出しは承認されません。

**推奨ロールはALMアカウントロールと同じですか？**
掲示板で 推奨ロールは、データアナリストなど、構成された関心カテゴリです。 学習者、管理者、作成者、統合管理者の権限は割り当てられません。また、OAuth付与でもありません。

**最初のPOSTの環境設定IDはどこで取得できますか？**
呼び出し元のuserIdをGET /userから取得し、次にGET /users/{userId}/recommendationPreferencesを呼び出します。 その応答からdata.idをコピーします。 選択が存在しない場合でも、環境設定リソースを返すことができます。

**POSTまたはPATCHを使用する必要がありますか？**
POSTを使用して、製品や役割の選択内容を慎重に交換します。 PATCHを使用して、記載されていない選択肢を保持しながら、提供された選択肢を追加または更新します。 選択した選択肢を削除するには、条件IDを持つDELETEを使用します。

**空のロールまたはproducts配列でPATCHの選択肢が削除されないのはなぜですか？**
ファミリの配列を省略するか、空にすると、ファミリの既存の選択は変更されません。 削除は、環境設定DELETEと明示的な基準IDを使用して実行されます。 POST内の空の有効なファミリは、代わりに必須選択チェックに失敗します。

**レベルが上級に変更されたのはなぜですか？**
PATCHにレベルを指定しない場合は、保存されているレベルがクリアされます。 そのファミリでレベルが有効になっている場合、読み込まれた基本設定では、保存されたレベルのない選択に対してADVANCEDが使用されます。 意図したレベルを保持するために明示的に送信します。

**選択した1つの基準に複数のレベルを設定できますか？**
掲示板で 指定された基準ごとに、最大1つのレベルが受け入れられます。 指定できる値はBEGINNER、INTERMEDIATE、ADVANCEDで、その場合の例をここで示します。

**製品とロールの両方に同じペイロードのレベルを含めることはできますか？**
掲示板で アカウントは、レベルを製品またはロールに関連付けます。 関連付けられたファミリに対してのみレベルを送信します。管理者の設定を使用して、正しいボディバリアントを選択します。

**ルックアップの条件が見つかりません。なぜですか？**
返されるリストは、アクティブな値、およびデフォルトの検出の場合は学習者フィルタリングとカタログコンテキストによって異なります。 フォーカスされたID検索では、欠落したID、非アクティブなID、またはクロスアカウントIDが省略されます。 管理者はRecommendationsとアクティブな値を確認します。作成者は関連するトレーニングマッピングを確認します。

**明示的なID参照がクリーンリストと異なるのはなぜですか？**
明示的IDは、既定の可視ID検出を使用するのではなく、要求されたアクティブアカウントの条件を直接選択します。 show-allパラメーターは、IDでは無視されます。 クリーンなリストを使用して、有効なファミリーと学習者が表示できるデフォルトの結果を確認します。

**学習者は、既定のフィルタ処理済みリスト以外の条件を選択できますか？**
環境設定の書き込みには、アクティブなアカウント基準が使用されます。 IDのない文書化されたshow-allオプションでは、デフォルトのカタログフィルタリングセットではなく、アクティブなアカウント基準を取得できます。 基準の選択では、すべての関連トレーニングへのアクセスは許可されません。

**値が管理者UIに存在します。 選択できないのはなぜですか？**
アクティブな状態だけでなく、その存在も確認します。 稼動開始後に追加された新しい基準値が非アクティブになります。 プリファレンスPOSTではグローバル値の作成やアクティブ化は行われません。

**モデルにリレーションシップが表示されている場合にサポート対象外を含めるのはなぜですか？**
[含める]はエンドポイント機能であり、関係を持つモデルの自動的な結果ではありません。 これら8つの操作のいずれも、包含パスを拡張しません。 製品とロールは環境設定に埋め込まれた属性です。任意のページは参照応答にリンクされます。 追加のメタデータに対して別の基準の読み取りを使用します。

**製品またはロールのリストをページ割り当てできますか？**
これらの操作では、ページ割り当てや並べ替えのパラメーターはサポートされていません。 10個のID制限は、フィルタリングされていないコレクションのページではなく、フォーカスされたクエリバッチに適用されます。 別のAPIファミリーからページ動作を読み込まないでください。

**GETの基本設定で、無視したトレーニングや推奨事項の結果が表示されていますか？**
掲示板で 製品と役割の選択内容が該当するレベルと共に返されます。 ignore操作は、ignore-listリソースを返しません。 ワークフローを評価する際には、学習者の推奨エクスペリエンスを個別に確認してください。

**これらのエンドポイントを含む作業計画書は無視できますか？**
掲示板で 受講者は、コースID、学習プログラムID、資格認定IDを受け入れます。 作業計画書は拒否され、管理者/作成者の設定では作業計画書を承認されたタイプにしません。

**製品の名前をUIのトピックに変更できますか？**
はい、管理者UIでアカウントの基準ラベルの名前を変更できます。 APIキーの製品/ロール、リソースタイプrecommendationProduct/recommendationRole、および返されるID文字列は変更しないでおきます。

**環境設定DELETEの取り消しはライブで実行できますか？**
掲示板で Go liveは永続的です。 環境設定DELETEでは、選択した学習者の選択肢が削除されます。アカウントの推奨設定は元に戻されません。

**書き込みが202または204を返すときに、API参照リスト200が返されるのはなぜですか？**
このガイドのオペレーションにリストされている成功ステータスを処理します。プリファレンスPOST/PATCHと両方のignoreアクションは、空の202 Acceptedを返します。プリファレンスDELETEは、空の204 No Contentを返します。 書き込み応答でJSONリソースを想定するのではなく、GETを使用して環境設定を読み取ります。

## その他のリソース

| リソース | カバーされる内容 |
| --- | --- |
| [Adobe Learning Managerデベロッパーマニュアル](https://experienceleague.adobe.com/ja/docs/learning-manager/using/integration/developer-manual) | アプリケーション登録、OAuth権限、API規則、および一般的なデベロッパーワークフロー |
| [Adobe Learning ManagerのRecommendations](https://experienceleague.adobe.com/ja/docs/learning-manager/using/introduction/recommendations-adobe-learning-manager) | 管理者設定、データ準備、公開、作成者マッピング、学習者推奨ワークフロー |
| [AIベースの推奨事項の概要](https://experienceleague.adobe.com/ja/docs/learning-manager/using/admin/ai-based-recommendations) | AI推奨エクスペリエンスの背景。このガイドの基準ベースのワークフローには適切なアカウント設定を使用してください |
| [US Swagger APIリファレンス](https://learningmanager.adobe.com/docs/primeapi/v2/) | これら8つの操作について「学習者」を選択します。米国ホストは、そのリージョンに割り当てられたアカウントにのみ使用します。 |
| [EU Swagger APIリファレンス](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | EUアカウントの地域ロールセレクターとエンドポイント参照 |
| [APAC Swagger APIリファレンス](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | APACアカウントの地域のロールセレクターとエンドポイント参照 |
| [フランスSwagger APIリファレンス](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | フランスアカウントの地域ロールセレクターとエンドポイント参照 |

アカウントに割り当てられている地域ホストを常に使用して、承認と要求を行います。 別のアカウント構成からJSON本文を使用する前に、有効なファミリーの前提条件を確認してください。
