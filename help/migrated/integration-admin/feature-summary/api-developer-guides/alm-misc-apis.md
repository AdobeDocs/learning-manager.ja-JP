---
title: Adobe Learning Managerその他API – デベロッパーガイド
description: 検索、アナウンス、データフィルター、作業計画書レポート、および一括読み込みツールをアプリケーションに接続します。
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: misc
endpoint_count: 18
http_methods:
  - GET
  - POST
source-git-commit: d532865971673541bf5dc2d36bc0307bd01e1f9b
workflow-type: tm+mt
source-wordcount: '11455'
ht-degree: 3%
---

# Adobe Learning Managerその他API – デベロッパーガイド

**地域の要求URL:**&#x200B;このガイドの要求例では、米国の地域を使用しています。 アカウントの地域を確認し、対応する地域のリクエストURLを使用します。 これらの例は米国の地域アカウントでテストされており、他の地域で個別にテストされたわけではありません。

**このガイドのすべての操作に適用される回答と制限**

- **エラーの形式。** APIエラー応答には、HTTPステータス、英語の`title`、および詳細を含む`source.info`メッセージが含まれます。 「オブジェクトが存在しません」というエラーの場合にのみ、`code`フィールドが返されます。 状態と`title`で一致します。
- **予期しないエラーです。** 予期しないサーバー側エラーが発生すると、タイトル`Generic Error. Check your input.`のHTTP 400が返されます
- **アクセストークンが拒否されました。** 無効、期限切れ、またはスコープが不十分なアクセストークンを持つ要求は、APIに到達する前に、HTTP 401およびタイトル`Execution Error`を持つ認証サービスによって拒否されます。
- **要求が多すぎます。** APIリファレンスに示されているリクエストレートは情報ラベルです。 強制レートはAdobe Learning Managerによって設定され、アカウント、アプリケーション、ユーザーによって異なる場合があります。 独自のレートを持たないオペレーションは、各ユーザーとHTTPメソッドに対して1つのリクエスト予算を共有できます。 制限を超える要求は、上記のエラー形式に従わないHTTP 429および本文`{"message":"429 Too many requests"}`で拒否されます。 応答には、`Retry-After` （待機する秒数）、`x-rate-limit` （設定された速度）、および`x-burst` （設定されたバースト）が含まれます。 `Retry-After`を待ってから、同時実行性を低くして、より低速で再試行してください。

Adobe Learning Managerその他のAPIを使用して、アプリケーションに学習発見や役立つワークフローツールを取り込むことができます。 学習者が検索や提案で適切なコンテンツを見つけたり、タイムリーなお知らせを表示したり、フィルターメニューを作成したり、作業計画書のダウンロードを記録したり、サポートされている一括読み込みタスクを実行したりできるようにします。

このガイドでは、学習者と管理者のアクセス、リクエスト例、ページング、内容、設定の要件、トラブルシューティングなど、18種類のMisc API操作について説明します。 [クイックリファレンスとロールマトリックス](#quick-reference-and-role-matrix)セクションのロールマトリックスを使用して、各タスクに必要なアクセスを選択します。

**開始する前に：**&#x200B;アプリケーションを登録し、各操作のスコープが一覧表示されたアクセストークンを取得します。 テスト完了の更新、作業計画書のダウンロードレポート、および一括インポートは、テストアカウントで実行されてから、ライブの学習者またはアカウントデータで使用されます。

[アカウント地域のSwagger API参照を開きます](#test-in-the-swagger-api-reference)。

## 目次

1. [スコープとリソースマップ](#scope-and-resource-map)
2. [クイックリファレンスとロールマトリックス](#quick-reference-and-role-matrix)
3. [管理者、作成者、統合の設定の依存関係](#admin-author-and-integration-setup-dependencies)
4. [認証、地域、書き込みの安全性](#authentication-regions-and-write-safety)
5. [規則、ページ設定、並べ替え、制限](#conventions-pagination-sorting-and-limits)
6. [リソースフィールドとリレーションシップリファレンス](#resource-field-and-relationship-reference)
7. [エンドポイント1: GET /account](#endpoint-1)
8. [エンドポイント2: GET /go](#endpoint-2)
9. [エンドポイント3: POST /jobAid/{jobAidId}/jobAidDownloaded](#endpoint-3)
10. [エンドポイント4: POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion](#endpoint-4)
11. [エンドポイント5: GET /アナウンス](#endpoint-5)
12. [エンドポイント6: GET /announcements/{id}](#endpoint-6)
13. [エンドポイント7: GET /data](#endpoint-7)
14. [エンドポイント8: GET /data/filters](#endpoint-8)
15. [エンドポイント9: GET /検索](#endpoint-9)
16. [エンドポイント10: POST /search/query](#endpoint-10)
17. [Endpoint 11: GET /search/suggestions](#endpoint-11)
18. [エンドポイント12: GET /social/search](#endpoint-12)
19. [エンドポイント13: GET /uploadInfo](#endpoint-13)
20. [エンドポイント14: GET /uploadSignature](#endpoint-14)
21. [エンドポイント15: GET /elthor/check](#endpoint-15)
22. [エンドポイント16: GET /bulkimport/cansync](#endpoint-16)
23. [エンドポイント17: GET /bulkimport/runStatus](#endpoint-17)
24. [エンドポイント18: POST /bulkimport/startrun](#endpoint-18)
25. [エラーのトラブルシューティング](#troubleshoot-errors)
26. [重要な使用上の注意](#important-usage-notes)
27. [共通ワークフローの作成](#build-common-workflows)
28. [問題を解決してローンチの準備をする](#resolve-issues-and-prepare-for-launch)
29. [CSV に関する FAQ](#faq)
30. [その他のリソース](#additional-resources)

ページング、含める、および応答構造の詳細については、[Conventions, pagination, sorting, and limits](#conventions-pagination-sorting-and-limits)を参照してください。

## スコープとリソースマップ

**misc**&#x200B;タグは、1つのリソースファミリに属していない操作をグループ化します。 このカテゴリには、アカウントコンテキスト、ログインが不要なリンクヘルパー、学習者の検索、お知らせ、フィルターリスト、作業計画書レポート、コンテンツのアップロードヘルパー、デスクトップアプリチェック、管理者の一括読み込みタスクが含まれます。 操作は1つの承認境界を共有しないので、各タスクの役割マトリックスを確認してください。

| 面グラフ | 操作 | 主な懸念事項 |
| --- | --- | --- |
| アカウントとリンク | `GET /account`; `GET /go` | トークンのアカウントコンテキスト（ログインを必要としないALMページへのリンク） |
| 学習活動 | `POST /jobAid/{jobAidId}/jobAidDownloaded`; `POST refreshCompletion` | 作業計画書のダウンロードを記録するか、学習者の完了ステータスを更新します |
| アナウンス | `GET /announcements`; `GET /announcements/{id}` | 学習者に割り当てられたアナウンス |
| フィルター一覧 | `GET /data`; `GET /data/filters` | ピッカーおよびフィルターメニューを構築するための値 |
| 検索 | `GET /search`; `POST /search/query`; `GET /search/suggestions`; `GET /social/search` | 学習コンテンツ、ソーシャル掲示板、および投稿にまたがる学習者発見 |
| コンテンツアップロードヘルパー | `GET /uploadInfo`; `GET /uploadSignature` | アップロードツールのコンテンツ更新情報と署名 |
| デスクトップアプリ | `GET /elthor/check` | デスクトップアプリのバージョンのサポートチェック |
| 一括読み込み | `GET /bulkimport/cansync`; `GET /bulkimport/runStatus`; `POST /bulkimport/startrun` | 管理者によるチェック、実行の開始、実行ステータス |

### 重要な用語

- **パブリックID**: course:77341やjobAid:12345などの接頭辞識別子です。 ALMから返された正確な値を使用します。また、プレフィックスの追加や削除は行いません。
- **学習目標(LO)**:コース、学習プログラム（学習プログラム、学習パスとも呼ばれる）、資格認定、作業計画書。
- **インスタンス**：学習目標の特定の配信。 コンテンツAPIドキュメントからインスタンスIDを取得します。
- **アナウンス**：管理者が学習者に割り当てるマストヘッドメッセージです。
- **フィルター**：検索またはデータリストを絞り込む値です。 学習者には、アカウント設定で許可されている値のみが表示されます。
- **検索結果**：検索に一致する学習目標、スキル、バッジ、カタログ、掲示板、投稿、またはユーザー。 この関連付けは、関連するリソースを指しています。
- **移行プロジェクトと実行**:アカウント用に構成された一括インポートプロジェクトと、そのプロジェクト内で実行された1つのインポート。

## クイックリファレンスとロールマトリックス

すべてのパスは、**/primeapi/v2**&#x200B;が続く地域ホストに対する相対パスです。 パスとパラメーター名では、大文字と小文字が区別されます。 「サポートなし」とは、操作がその役割のAPI参照にリストされていないことを意味します。 レートは、APIリファレンスに示されている1分あたりのリクエスト数の値です。

| # | 操作 | 学習者のコンテキスト | 管理コンテキスト | 主な制限 |
| --- | --- | --- | --- | --- |
| 1 | `GET /account` | 学習者:read （1分あたり15） | 管理者:read | トークンにリンクされたアカウントを返します。 |
| 2 | `GET /go` | サインインが表示されない（1分あたり15件） | サインインが表示されていません | ALMページを開きます。応答はリダイレクトです。 |
| 3 | `POST /jobAid/{jobAidId}/jobAidDownloaded` | 学習者:read （1分あたり15） | 管理者:read | 範囲が読み取り範囲であっても、ダウンロードを記録します |
| 4 | `POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion` | 学習者:write （1分あたり10） | 非対応 | コースまたは学習プログラムインスタンスへの学習者自身の登録 |
| 5 | `GET /announcements` | 学習者:read （1分あたり15） | 非対応 | 学習者に割り当てられたアナウンス |
| 6 | `GET /announcements/{id}` | 学習者:read （1分あたり15） | 非対応 | リストと同じ割り当てルール |
| 7 | `GET /data` | 学習者:read （1分あたり12） | 非対応 | 要求ごとに1つのフィルターパラメーター |
| 8 | `GET /data/filters` | 学習者:read （1分あたり15） | 非対応 | タイプは必須です。結果はアカウント設定によって異なります |
| 9 | `GET /search` | 学習者:read （1分あたり10） | 非対応 | クエリパラメーター；カーソルのページング |
| 10 | `POST /search/query` | 学習者:read （1分あたり20） | 非対応 | JSON本文のフィルター。URLのページングと並べ替え |
| 11 | `GET /search/suggestions` | 学習者:read （1分あたり20） | 非対応 | learnerHistoryまたはaccountHistory |
| 12 | `GET /social/search` | 学習者:read （1分あたり15） | 非対応 | リクエストごとに1つのソーシャルタイプ |
| 13 | `GET /uploadInfo` | 学習者:read （1分あたり15） | 非対応 | コンテンツの更新情報 |
| 14 | `GET /uploadSignature` | 学習者:read （1分あたり15） | 非対応 | to_signおよびdatetimeが必要です |
| 15 | `GET /elthor/check` | 非対応 | 管理者:read | バージョンは4つのドット区切りの数字にする必要があります |
| 16 | `GET /bulkimport/cansync` | 非対応 | 管理者:write | ファイルをコピーして同期する前に確認する |
| 17 | `GET /bulkimport/runStatus` | 非対応 | 管理者:write | 3つの整数IDが必要です |
| 18 | `POST /bulkimport/startrun` | 非対応 | 管理者:write | クエリパラメーターのみ。リクエスト本文なし |

### 不明確な承認規則

- 一括インポートのチェックおよびステータス操作（`GET /bulkimport/cansync`および`GET /bulkimport/runStatus`）には、管理者:readではなく、管理者:writeが必要です。 既にインポートを実行しているアプリケーションにのみ指定してください。
- 作業計画書のダウンロードレポートは、読み取りスコープを使用するPOSTです（学習者:readまたは管理者:read）。 ダウンロードが実際に発生した場合にのみ呼び出します。
- 更新完了には学習者:writeが必要です。 学習者:readのみが含まれるトークンは呼び出せません。
- 検索クエリはPOSTを使用しますが、データの読み取りのみであるため、`POST /search/query`には書き込みスコープではなく学習者:readが必要です。
- 検索、お知らせ、データ、ソーシャル検索は、学習者のコンテキストに対してのみ一覧表示されます。 管理者トークンを使用しても、管理者リストには含まれません。
- `GET /account`は、トークンが属するアカウントのみを返します。 アカウントIDは使用できません。

## 管理者、作成者、統合の設定の依存関係

### 設定チェックリスト

1. 各操作に対してリストされているスコープのみで統合を登録します。 管理者トークンを信頼されたバックエンドに保持します。
2. アプリから呼び出す地域アカウント（米国、EU、またはAPAC）を確認し、すべてのリクエストにその地域ホストを使用します。
3. [構成からAPIへの依存関係マップ](#configuration-to-api-dependency-map)セクションで、アプリの表示する機能に影響するアカウント設定を確認するように、管理者に依頼してください。
4. 学習者が検索する必要がある学習コンテンツの公開を作成者に依頼します。 未公開のコンテンツや非表示のコンテンツが、学習者の結果に表示されません。
5. 学習者テストアカウントと管理者テストアカウントを使用して、学習者トークンと管理者トークンを個別にテストします。

### 構成からAPIへの依存関係マップ

| 所有者と設定 | APIへの影響 | 統合ルール |
| --- | --- | --- |
| 管理者：通知の割り当てと公開日 | 学習者には、割り当てられたライブのお知らせのみが表示されます | 空のお知らせリストは有効な結果です |
| 管理者：学習者のカタログラベルの表示 | `GET /data/filters`内のcatalogLabelの結果 | 学習者がカタログラベルを表示できない場合、フィルターリストは空です |
| 管理者：構造化された場所の設定 | structuredLocationsの結果は、`GET /data/filters`と検索での場所フィルターになります | この設定を指定しないと、要求は400エラーを返します |
| 管理者：おすすめの機能 | recommendationCriteriaの結果： `GET /data` | 製品、役割、およびレベルの基準では、照合機能を有効にする必要があります |
| 管理者：ソーシャル学習と掲示板のメンバーシップ | `GET /social/search`からの結果 | 学習者には、アクセスできる掲示板と投稿のみが表示されます |
| 管理者：学習者の表示とユーザーグループ | 検索、提案、通知の結果 | 結果は表示ルールに従うため、検索は書き出しツールになりません |
| 作成者：コンテンツのパブリケーションとインスタンスの設定 | 検索結果、作業計画書のダウンロード、完了の更新 | コンテンツを公開し、学習者のインスタンスをアクティブにする必要があります |
| 管理者：登録と完了のポリシー | 完了の更新結果 | 学習者が登録されており、項目が完了ルールを満たしている必要があります。 |
| 管理者：移行プロジェクト | 一括インポート操作 | プロジェクトが存在し、準備が整っている必要があります。 アカウントに複数のプロジェクトがある場合は、migrationProjectIdを指定します |
| デスクトップアプリのリリース所有者 | `GET /elthor/check` | 学習者がインストールしたビルドのバージョン文字列を使用する |

### コンテンツ、登録、および読み込みの前提条件

- 完了を更新する前に、学習者がインスタンスに登録していること、インスタンスが最新のインスタンスであること、作成者がコースや学習プログラムを公開していることを確認します。
- 作業計画書のダウンロードをレポートする前に、作業計画書が公開されており、学習者が使用できることを確認します。
- 一括インポートの実行を開始する前に、管理者と移行プロジェクトと宛先カタログを確認します。 最初にチェック操作を実行します。

### UIとAPIの境界

管理者UIおよび作成者UIは、アナウンス、アカウント設定、コンテンツ公開、登録ポリシー、移行プロジェクトを管理します。 その他APIは、このガイドでサポートされているワークフローのデータの読み取りやトリガーを行います。 お知らせの作成、アカウント設定の変更、コンテンツの公開、移行プロジェクトの作成は行いません。

## 認証、地域、書き込みの安全性

ほとんどの操作で、各エンドポイントに示すように、学習者:read、学習者:write、管理者:read、または管理者:writeを含むOAuthベアラートークンが使用されます。 `GET /go`にはトークンは必要ありません。 APIリファレンスの役割セレクターにより、表示される操作が変わります。 トークンの権限は変更されません。

### Swagger APIリファレンスのテスト

| アカウント領域 | Swagger APIリファレンス | APIホスト |
| --- | --- | --- |
| 米国 | [US Swagger APIリファレンス](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| EU | [EU Swagger APIリファレンス](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [APAC Swagger APIリファレンス](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| フランス | [フランスSwagger APIリファレンス](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

アカウントをホストする地域のリファレンスを使用し、承認およびAPI要求に同じ地域ホストを使用します。 アカウントで使用している地域がわからない場合は、管理者に問い合わせてください。

1. **役割の選択**&#x200B;で、テストする操作の&#x200B;**学習者**&#x200B;または&#x200B;**管理者**&#x200B;を選択します。 **[認証]**&#x200B;を選択し、一致するテストアカウントでサインインします。
2. **その他**&#x200B;グループを展開し、操作を開きます。 必要なパスとクエリの値を入力します。 `POST /search/query`の場合、サンプルの値を置き換えた後に、[エンドポイント10](#endpoint-10)からサンプルの本文を貼り付けます。
3. **Try it Out!**&#x200B;を選択します。 をクリックしてリクエストを送信します。 同じページで、**URLの要求**、**Curl**&#x200B;の値、および応答のステータスと本文を確認します。 リクエストURLがアカウントの地域のホストを使用していることを確認します。
4. 共有する前に、リクエストURL、Curl値、レスポンスからアクセストークンと個人データを削除します。

**重要：**&#x200B;一括インポートの実行、完了の更新、作業計画書のレポートにテストアカウントを使用してください。 **お試しください！** 実際のリクエストを送信します。

### ヘッダー

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

`POST /search/query`の場合、次も送信します：

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

POSTがリクエスト本文を表しているとは限りません。 `POST /jobAid/{jobAidId}/jobAidDownloaded`、`POST refreshCompletion`および`POST /bulkimport/startrun`は、パスまたはクエリの値のみを使用します。

### プライバシーと最小権限

- 各学習者の独自のトークンを使用して、学習者操作を呼び出します。 1つの学習者トークンを複数の学習者で共有しないでください。
- リクエストを転送する前に、バックエンドで認証を強制します。 ブラウザーからユーザーIDを受け取って、adminトークンを使用して送信しないでください。
- 検索テキストと検索結果には、個人情報や機密情報を含めることができます。 クエリー・テキストと結果コンテンツのロギングを制限します。
- 一括読み込みステータスには、エラーファイルへのリンクを含めることができます。 これらのリンクは機密性の高いものとして扱い、共有チャネルに投稿しないでください。
- アクセストークン、クライアントシークレット、または完全な管理者の応答本文は公開しないでください。

### 変化を安全に治療する

- 完了の更新、作業計画書のダウンロードレポート、および一括インポートにより、変更レコードまたは処理の開始が行われます。 リクエスト時間、送信したID、結果をアプリケーションに記録します。
- APIリファレンスには、これらの操作の重複防止キーに関する記述はありません。 タイムアウト後、ALMで結果を確認してから、もう一度リクエストを送信してください。
- 一括読み込みの開始は、実行を開始します。 別の実行を開始する前に、`GET /bulkimport/cansync`と`GET /bulkimport/runStatus`を確認してください。
- HTTP 400応答とは、リクエストに修正が必要であることを意味します。 再度送信する前に、リクエストを修正してください。

## 規則、ページ設定、並べ替え、制限

### 識別子と応答構造

- IDを返されたとおりに使用します。 パブリックIDには、course:、learningProgram:、certification:、jobAid：などの接頭辞が付きます。
- パスとクエリの値をエンコードします。 page[limit]などの名前の角かっこは、%5Bおよび%5Dとして送信できます。
- 例えば、USホストのlearningmanager.adobe.comを使用します。 すべてのリクエストで、お客様のアカウントの地域ホストに置き換えます。
- ほとんどの応答は、データオブジェクトまたはデータ配列を含むJSON:API形式を使用します。 各リソースにはIDとタイプがあります。 属性と関係は、リソースが属性を含む場所に表示されます。 各セクションで説明されているように、他の形式を返す操作もあります。
- 関連リソースは、includeパラメーターを指定して要求した場合にのみインクルード配列に表示されます。

```json
{
  "data": {
    "id": "course:77341",
    "type": "searchResult",
    "attributes": {
      "modelType": "learningObject",
      "modelSubType": "course",
      "name": "Example course name"
    },
    "relationships": {
      "model": {
        "data": {"id": "course:77341", "type": "learningObject"}
      }
    }
  }
}
```

上記の値は例です。 テストアカウントのIDと名前は異なります。

- 属性は、名前や日付など、リソース自体を記述します。 リレーションシップは、種類とIDによって別のリソースにリンクします。
- リレーションシップが見つからない場合でも、関連するオブジェクトが存在しないとは限りません。 これは、関係がロールに表示されていないか、要求されなかったことを意味します。

### ページネーション

| 操作 | ページングスタイル | パラメーター | 次のページを取得する方法 |
| --- | --- | --- | --- |
| `GET /announcements` | オフセット | ページ[オフセット] （既定0）、ページ[制限] （既定10） | ページ[制限]をページ[オフセット]に追加します。 例えば、オフセット0、10、20の順に指定します |
| `GET /search`, `POST /search/query`, `GET /social/search` | カーソル | ページ[カーソル]、ページ[制限] （既定では10） | 応答の次のリンクからページ[カーソル]の値を送信します |
| `GET /search/suggestions` | 制限のみ | 極限値（デフォルトは10） | ページ化されていません。代わりに制限を変更してください |
| その他の操作 | ページ化されていません | なし | 適用外 |

カーソルを使用すると、1つの結果セット内を移動できます。 カーソルを同期用の長期的なチェックポイントとして保存しないでください。 結果は呼び出しの間で変化する可能性があり、カーソルは永続的であるとは保証されません。

各応答のリンクオブジェクトにはselfが含まれ、別のページが存在する可能性がある場合はnextが含まれます。 ページ全体を表示すると、結果が表示されない場合でも次のリンクが返されることがあります。 応答に次のリンクがないか、データリストが空の場合は停止します。

### ページ制限

- デフォルトのページサイズは10です。
- APIリファレンスでは、アナウンス、検索、ソーシャル検索について最大10個の項目が規定されています。
- このAPIリファレンスでは、accountHistoryの提案に最大10個、learnerHistoryの提案に最大200個が記載されています。
- これらの操作を行うには、アプリケーションでページ[制限]を10以下に保ってください。

### Includes

- サポート： `GET /search`、`POST /search/query`、および`GET /social/search`。
- サポートされない： API参照にincludeパラメーターがないその他すべてのMisc操作。
- 含めずにすべての通話を開始します。 次に、一度に1つずつincludeを追加し、追加を確認します。
- 複数のinclude値はカンマで区切ります。

### 並べ替え

- アナウンス： `liveDate` （昇順）または`-liveDate` （降順、既定）。 APIのリファレンスには、これら2つの値のみが記載されています。
- 検索（GETとPOST）：関連性（デフォルト）、名前、-name、-date、評価、-rating、有効性、dateCreated、および – dateCreated。
- ソーシャル検索：関連性のみ。

### レート制限

- 各操作セクションには、APIリファレンスからの1分あたりのリクエスト数の値が表示されます。 これらの値は、強制された制限ではなく情報ラベルであり、アカウント、アプリケーション、またはユーザーによって異なる場合があります（このガイドの冒頭にあるリクエスト制限に関するメモを参照）。
- 強制された制限を超えた場合、サービスは本文`{"message":"429 Too many requests"}`とヘッダー`Retry-After`、`x-rate-limit`、および`x-burst`を含むHTTP 429を返します。 `Retry-After`を待ってから、もう少しゆっくり再試行してください。

## リソースフィールドとリレーションシップリファレンス

### 検索結果（searchResultと入力）

| 名前 | 種類 | メモ |
| --- | --- | --- |
| id | リソース識別子 | 一致したリソースのパブリックID。 返された値を使用する |
| attributes.modelType | 属性 | 一致したリソースの種類です。 コース、学習プログラム、資格認定、作業計画書の場合、値はlearningObjectになります。 その他の結果は、カタログ、スキル、バッジ、掲示板、投稿、ユーザーなどの独自のタイプを使用します |
| attributes.modelSubType | 属性 | 学習目標の場合は、特定のタイプ（コース、学習プログラム、資格認定、作業計画書）を使用します。 その他の結果タイプの場合は、modelTypeと同じ値になります |
| attributes.name | 属性 | 表示名 |
| attributes.description | 属性 | 説明テキスト（提供されている場合） |
| attributes.state | 属性 | ALMがリソースに提供する状態値 |
| attributes.skillType | 属性 | 検索結果のスキルタイプ |
| attributes.completionDeadline | 属性 | 学習者の登録の完了期限（存在する場合） |
| attributes.progressPercent | 属性 | 学習者の登録の進捗率（ある場合） |
| attributes.imageUrl | 属性 | 検索モデルのサムネイルURL （存在する場合） |
| attributes.actionUrl | 属性 | 検索モデルのアクションリンク（存在する場合） |
| attributes.effectivenessIndex | 属性 | 学習目標の有効性インデックス（利用可能な場合） |
| attributes.retireOn | 属性 | 学習目標が廃止された日付（設定されている場合）。ISO 8601形式 |
| attributes.snippet | 埋め込み属性 | 強調表示がオンのときにテキストの一部を照合する |
| attributes.email | 属性 | ユーザーのメールアドレス。 API参照では、返されるコンテキストが示されません |
| relationships.model | 関連付け | リンクされたリソース。 この型はmodelTypeに従います。例えば、コースの場合はlearningObjectです。 これは検索結果の唯一の関係であり、すべてのインクルードパスはモデルで始まる必要があります |

サービスがカウントを返す場合、トップレベルのメタオブジェクトにはformalCountとinformalCountが含まれます。

### データ（タイプデータ）

- **id**：このデータ応答の識別子です。 APIリファレンスはビルドの方法を記述していないため、返された値として使用します。
- **attributes.names**：このデータセットのテキスト値の一覧です。 APIのリファレンスには順序が記述されていないため、スキルやタグリストの順序に依存しないでください。

### データフィルタ(type dataFilter)

- **id**：このフィルター応答の識別子です。
- **attributes.filters**:フィルターオブジェクトの一覧。 各フィルターにはIDと名前があります。 カタログラベルフィルターは、値として1つのテキスト値を返します。 構造化された場所フィルターは、locationオブジェクトの値のリストを返します。
- 構造化位置フィルターでは、id locationIdを使用します。 検索では、country、country|state、またはcountry|state|cityの形式の場所パスを含むfilter.lo.locationIdとして送信します。 URLで、 |文字%7C.

### その他の応答型

- **アナウンス**&#x200B;は、APIリファレンスでadminAnnouncement型の名前を使用します。 この参照には、このビューのアナウンス属性名は表示されないため、テストアカウントの応答からのフィールドをマッピングします。
- **アカウント**&#x200B;はアカウントの種類を使用します。 データIDはお客様のアカウントIDです。 この参照には、このビューのアカウント属性名が表示されません。
- **検索候補**&#x200B;は、検索候補の種類を使用します。 このビューでは、参照の属性名は表示されません。
- **情報のアップロード**&#x200B;応答は、空のオブジェクトまたはアップロードの詳細にすることができます。 参照でフィールドが定義されていないため、ハードコードしないでください。
- **署名をアップロード**&#x200B;の応答には、署名値を保持するトップレベルの署名フィールドが含まれます。

### 含まれるリソース

- 含めるリソースは、「含める」を選択して要求した場合にのみ表示されます。 含まれる各項目には、タイプとIDがあります。
- タイプとIDの両方を指定して、含まれるアイテムをリレーションシップと一致させます。 配列の位置によって一致しません。

## エンドポイント1

**GET /アカウント**

**目的** アカウントリソースとそのIDを含む、アクセストークンにリンクされているアカウントを返します。 他の操作を呼び出す前に、トークンがどのアカウントと地域に属しているかを確認するために使用します。

**アクセス。** 学習者コンテキスト：学習者:read。 管理コンテキスト： admin:read。

**評価** 学習者コンテキスト：1分あたり15件のリクエスト。 管理コンテキスト：何も表示されない。

**含める** サポートされていません。

**パラメーター** クエリパラメーターがありません。

**リクエストの例**

```http
GET https://learningmanager.adobe.com/primeapi/v2/account HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

ホストをアカウントの地域ホストに置き換えます。

**応答**

```json
{
  "data": {
    "id": "<your-account-id>",
    "type": "account",
    "attributes": {}
  }
}
```

API参照では、このビューのアカウント属性名は表示されません。 テスト応答のフィールドを読み取ります。

**この操作のトラブルシューティングを行います。**

1. **401許可されていません** （所有者：開発者、統合管理者）:トークンが最新であり、要求と同じ地域ホストに対して発行されていることを確認してください。 アプリケーションに、学習者呼び出し用の学習者:readまたは管理者呼び出し用の管理者:readが含まれていることを確認してください。 統合管理者に、アプリケーションに付与されている権限を確認するように依頼します。 作成者は、これらの権限を上書きできません。
2. **400無効な要求** （所有者：デベロッパー）: API参照がこの操作についてリストしていないクエリパラメーターを削除します。
3. **返されたアカウントが正しくありません** （所有者：開発者）:トークンの地域とアカウントを確認し、アカウントに一致する地域ホストを使用してください。

## エンドポイント2

**GET /移動**

**目的** リンクからALMページを開きます。 学習者をコース、学習プログラム、資格認定、作業計画書または学習者ページに送信するために、アプリの電子メール、通知、ボタンで使用します。 応答は、JSONではなく、要求されたページへのリダイレクトです。

**アクセス。** この操作は、ログインしている学習者が、ブラウザーで開きます。 OAuthアクセストークンではなく、学習者のALMブラウザーセッションを使用し、APIスコープを使用しません。 APIのリファレンスには、学習者や管理者のコンテキストでのログインの有無が記載されています。

**評価** APIリファレンスには、1分あたり15件のリクエストが表示されています。 これを情報ラベルとして扱います。

**含める** 該当しません。

**パラメーター**

| 名前 | 必須 | タイプ | デフォルト | 概要 |
| --- | --- | --- | --- | --- |
| objectType | 不可 | string | course | コース、資格認定、作業計画書、学習プログラムなどのオブジェクトタイプ |
| objectId | 不可 | string | なし | objectTypeで指定されたオブジェクトのID。 ALMが返すIDをそのオブジェクトに使用します |
| deepLink | 不可 | ブール値 | なし | 資格認定にのみ有効です。 trueの場合、学習者に適用される資格認定バージョンを開きます。 APIの参照先に他の値が完全には記述されていない |
| resumeContent | 不可 | ブール値 | false | 学習目標を再開します。 objectTypeおよびobjectIdが必要です |
| showEnrollmentPage | 不可 | ブール値 | なし | オブジェクトの登録ページを表示します。 objectTypeが必要です。 objectIdはオプションです |
| showLearnerCatalog | 不可 | ブール値 | なし | 学習者カタログを表示します。 objectTypeはオプションです |
| showLearnerBadges | 不可 | ブール値 | なし | 学習者のバッジページを表示します |
| showLearnerGamification | 不可 | ブール値 | なし | 学習者のゲーミフィケーションページを表示します |
| showLearnerSkills | 不可 | ブール値 | なし | 学習者のスキルページを表示します |
| showLearnerNotifications | 不可 | ブール値 | なし | 学習者の通知ページを表示します |
| showLearnerPage | 不可 | ブール値 | なし | 学習者ページを表示します |

**サンプルの要求**

```http
GET https://learningmanager.adobe.com/primeapi/v2/go?objectType=course&objectId=<course-id>&resumeContent=true HTTP/1.1
Host: learningmanager.adobe.com
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/go?showLearnerGamification=true HTTP/1.1
Host: learningmanager.adobe.com
```

**応答** この操作は、要求されたページへのHTTP 302リダイレクトで応答します。 JSONは返されません。 結合できないパラメーターを含むリクエストは、HTTP 400を返します。 テスト学習者アカウントを使用してリクエストをテストするログイン済みの学習者セッションがあるブラウザーで、リクエストを開きます。

**この操作のトラブルシューティングを行います。**

1. **ページでログインを求めるメッセージ** （所有者：学習者）：学習者は、その地域のALMアカウントにログインします。 別の地域のホストでリンクが開いた場合は、学習者アカウントのホストを使用します（所有者：開発者）。
2. **間違ったオブジェクトが開いています** （所有者：デベロッパー）: objectTypeおよびobjectIdを確認し、そのオブジェクトのALMが返すIDを使用してください。
3. **資格認定で予期しないバージョンが開きます** （所有者：作成者）:テストアカウントで資格認定のバージョンを確認し、テスト学習者とdeepLinkをテストしてください。
4. **400無効な要求** （所有者：開発者）: objectIdを使用しないresumeContentなど、競合するパラメーターを削除します。
5. サインインが一覧に表示されていなくても&#x200B;**401が表示されます（所有者：開発者）。予期しない承認ヘッダーを削除してから、再試行してください。**&#x200B;エラーが解決しない場合は、ALMサポートチームにお問い合わせください。

## エンドポイント3

**POST/jobAid/{jobAidId}/jobAidDownloaded**

**目的** 作業計画書のダウンロードレポートを記録します。 学習者または管理者が作業計画書をダウンロードしたときに呼び出すと、ダウンロードした内容が作業計画書レポートに表示されます。

**アクセス。** 学習者コンテキスト：学習者:read。 管理コンテキスト： admin:read。 この操作はアクティビティを記録しますが、API参照の読み取りスコープを使用します。

**評価** 学習者コンテキスト：1分あたり15件のリクエスト。 管理コンテキスト：何も表示されない。

**含める** 該当しません。

**パラメーター**

| 名前 | / | 必須 | タイプ | 説明 |
| --- | --- | --- | --- | --- |
| jobAidId | パス | 可 | string | 作業計画書の公開ID。jobAidの接頭辞（jobAid:12345など）が含まれます。 |

**本文の要求** なし。 この操作では、パスのみが使用されます。

**リクエストの例**

```http
POST https://learningmanager.adobe.com/primeapi/v2/jobAid/jobAid:<job-aid-id>/jobAidDownloaded HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**応答** APIリファレンスには、空のオブジェクトを使用した応答の成功が記述されています。 HTTP 200を成功として扱います。

**結果を確認してください。** 管理者に依頼して、テストアカウントの作業計画書レポートを確認してください。 通話後に新しいダウンロードが表示されます。

**この操作のトラブルシューティングを行います。**

1. **400不正な要求またはIDが拒否されました** （所有者：開発者）: jobAidプレフィックスを含むパブリックIDを送信します。 接頭辞のない値は失敗する可能性があります。
2. **学習者が作業計画書にアクセスできません** （所有者：作成者、管理者）：作業計画書が公開され、学習者の対象者に割り当てられていることを確認してください。
3. **レポートにダウンロードが表示されません** （所有者：管理者）：呼び出しが成功したこと、および呼び出し後にテストダウンロードが発生したことを確認してください。
4. **401許可されていません** （所有者：デベロッパー、統合管理者）: [エンドポイント1](#endpoint-1)のトークンとアクセス許可の手順に従ってください。

## エンドポイント4

**POST/learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion**

**目的** アダプティブコースまたはアダプティブ学習プログラムインスタンスにログインした学習者の完了をロールバックします。 これにより、そのインスタンスの完了およびパス結果がクリアされます。これは、読み取り専用ではなく、学習者のレコードに対する変更です。 コースの場合は、学習者の非アクティブなモジュール登録がアクティブ状態または待機状態に戻り、進捗通知が送信され、それに依存する別の完了のロールバックがトリガーされます。 アプリケーションが完了をリセットする場合にのみ使用してください。

**アクセス。** 学習者コンテキスト：学習者:write。 管理コンテキスト:サポートされていません。

**評価** 1分あたり10件のリクエスト。

**含める** 該当しません。

**パラメーター**

| 名前 | / | 必須 | タイプ | 説明 |
| --- | --- | --- | --- | --- |
| loId | パス | 可 | string | コースまたは学習プログラムのパブリックID（course:77341やlearningProgram:9102など） |
| loInstanceId | パス | 可 | string | コースまたは学習プログラムのインスタンスのパブリックID。 コンテンツAPIのドキュメントから取得します |

**規則** loIdとloInstanceIdは同じ型である必要があります。 適応型コースと適応型学習プログラムのみがサポートされています。 適応型ではないコースまたは学習プログラムは、HTTP 400およびタイトル`An internal error occurred`で拒否されました。

**本文の要求** なし。 この操作では、パスのみが使用されます。

**リクエストの例**

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:<course-id>/instances/<instance-id>/refreshCompletion HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <learner-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**応答** APIリファレンスには、成功した場合に本文が空の200 OK応答が記述されています。

**API参照に一覧表示されたエラー。** すべての戻り値400:ERROR_NOT_ENROLLED、ERROR_NOT_COMPLETED、ERROR_NOT_ELIGIBLE_FOR_ROLLBACK、ERROR_NOT_FOUNDおよびERROR_BAD_REQUEST。 これらの名前はAPIリファレンスに由来します。 応答では、拒否された要求がタイトル`An internal error occurred`と共に表示される場合があるため、大文字の名前ではなく、HTTPステータスと、受信した`title`および`source.info`で一致する必要があります。

**結果を確認してください。** 通話後、テストアカウントでコースまたは学習プログラムの学習者の完了ステータスを確認します。

**この操作のトラブルシューティングを行います。**

1. **ERROR_NOT_ENROLLED** （所有者：管理者）：学習者がこのインスタンスに登録されていることを確認します。 この操作では、学習者は登録されません。
2. **ERROR_NOT_COMPLETED** （所有者：作成者）:コースまたは学習プログラムの完了要件を確認し、再度呼び出す前に学習者が要件を満たしていることを確認します。
3. **ERROR_NOT_ELIGIBLE_FOR_ROLLBACK** （所有者：管理者または作成者）：この更新はインスタンスポリシーで許可されていません。 無理するなよ。 所有者にポリシーの確認を依頼します。
4. **ERROR_NOT_FOUND** （所有者：開発者、作成者）：両方のIDを確認し、インスタンスがコースまたは学習プログラムに属していることを確認し、インスタンスがアクティブであることを確認します。
5. **ERROR_BAD_REQUEST** （所有者：デベロッパー）: loIdとloInstanceIdが同じ型であり、オブジェクトがアダプティブコースまたはアダプティブ学習プログラムであることを確認してください。
6. **401学習者トークンが認証されていません** （所有者：統合管理者）:アプリケーションに学習者:writeが含まれていることを確認してください。 学習者:readのみを含むトークンは、この操作を呼び出せません。
7. **429リクエストが多すぎます** （所有者：開発者）：再試行する前に待機してください。 上限は1分あたり10件のリクエストです。

## エンドポイント5

**GET /アナウンス**

**目的** 学習者に割り当てられたマストヘッドのアナウンスが一覧表示されるので、アプリで現在のメッセージを表示できます。

**アクセス。** 学習者コンテキスト：学習者:read。 管理コンテキスト:サポートされていません。

**評価** 1分あたり15件のリクエスト。

**含める** サポートされていません。

**パラメーター**

| 名前 | 必須 | タイプ | デフォルト | 許可された値 | 概要 |
| --- | --- | --- | --- | --- | --- |
| ページ[オフセット] | 不可 | integer | 0 | 0以上の整数 | 戻る最初のレコードの位置 |
| ページ[制限] | 不可 | integer | 10 | 最大10 | 1ページあたりのレコード数 |
| sort | 不可 | string | -liveDate | liveDate, -liveDate | ライブ日付で並べ替えます。 liveDateは昇順、-liveDateは降順です |

**リクエストの例**

```http
GET https://learningmanager.adobe.com/primeapi/v2/announcements?page[offset]=0&page[limit]=10&sort=-liveDate HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**応答** データ・アレイには、アナウンス・リソースが含まれています。 APIリファレンスにはこのビューのアナウンス属性名が表示されないため、テスト応答のフィールドをマッピングします。

**ページング。** オフセットにページ制限を追加して、結果を移動します。 たとえば、オフセット0を制限10で要求し、次にオフセット10を制限10で要求します。

**この操作のトラブルシューティングを行います。**

1. **リストが空です** （所有者：管理者）：アナウンスが、学習者が属するグループに割り当てられ、有効な日付を過ぎていることを確認してください。
2. **400ページの要求が正しくありません[制限]** （所有者：デベロッパー）: 10個以下を使用してください。
3. **400 Bad Request for sort** (Owner: Developer): liveDateまたは – liveDateのみを使用してください。API参照の値が一覧表示されます。
4. **アナウンスがページを越えて繰り返されます** （所有者：開発者）：毎回、オフセットがページ制限の分だけ増加することを確認してください。

## エンドポイント6

**GET /アナウンス/{id}**

**目的** 学習者に割り当てられたアナウンスを1つ返します。 学習者がリストから項目を選択した後に、詳細ビューで使用します。

**アクセス。** 学習者コンテキスト：学習者:read。 管理コンテキスト:サポートされていません。

**評価** 1分あたり15件のリクエスト。

**含める** サポートされていません。

**パラメーター**

| 名前 | / | 必須 | タイプ | 説明 |
| --- | --- | --- | --- | --- |
| id | パス | 可 | string | 一覧の応答から取得された通知のIDです。 アナウンスを学習者に割り当てる必要があります |

**リクエストの例**

```http
GET https://learningmanager.adobe.com/primeapi/v2/announcements/<announcement-id> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**応答** データオブジェクトには、アナウンスリソースが1つ含まれています。 APIリファレンスには、このビューのアナウンス属性名は表示されません。

**この操作のトラブルシューティングを行います。**

1. **400コードOBJECT_DOESNT_EXIST** （所有者：デベロッパー、管理者）の無効な要求： IDが同じ学習者および地域のリストから取得されたことを確認してください。 アナウンスが存在し、学習者のグループに割り当てられていることを管理者に確認します。
2. **400コードのない無効な要求** （所有者：デベロッパー）:パスを確認してください。 APIリファレンスにリストされていないクエリパラメーターは追加しないでください。
3. **401許可されていません** （所有者：デベロッパー、統合管理者）: [エンドポイント1](#endpoint-1)のトークンとアクセス許可の手順に従ってください。

## エンドポイント7

**GET /data**

**目的** スキル名、タグ名、都市名、推奨条件など、フィルタまたはピッカーの値のリストを返します。 各リクエストは1つのリストを返します。

**アクセス。** 学習者コンテキスト：学習者:read。 管理コンテキスト:サポートされていません。

**評価** 1分あたり12件のリクエスト。

**含める** サポートされていません。

**パラメーター**

| 名前 | 必須 | タイプ | デフォルト | 許可された値 | 概要 |
| --- | --- | --- | --- | --- | --- |
| filter.skillName | 不可 | ブール値 | なし | trueまたはfalse | スキル名を返します。 API参照により、このリストはスキル名100個に制限されています |
| filter.enrolled.skillName | 不可 | ブール値 | なし | trueまたはfalse | 学習者が登録されているスキル名を返します。 API参照により、このリストはスキル名100個に制限されています |
| filter.tagName | 不可 | ブール値 | なし | trueまたはfalse | タグ名を返す |
| filter.cityName | 不可 | ブール値 | なし | trueまたはfalse | 都市名を返します。 |
| filter.recommendationCriteria | 不可 | string | なし | 製品、役割、レベル | 選択したタイプの推奨条件名を返します。 |
| filter.showAllRecommendationCriteria | 不可 | ブール値 | false | trueまたはfalse | 学習者の可視性に関係なく、すべての推奨基準を表示します。 filter.recommendationCriteriaでのみ使用します |

**規則**

- リクエストごとに1つのセレクターのみを送信します。 ブーリアンセレクタの場合は、`true`に設定し、その他のセレクタパラメータを`false`に設定するのではなく省略します。 `filter.showAllRecommendationCriteria`は`filter.recommendationCriteria`のオプションであり、2番目のセレクターではありません。
- 選択したブーリアンフィルタを別のセレクタと組み合わせて使用すると、HTTP 400 「Incorrect filter」が返される場合があります。これには、2番目のブーリアンセレクタセットが`false`に設定されている場合が含まれます。 パラメーターのすべてのペアが拒否されると想定しないでください。`filter.tagName=false&filter.cityName=false`は、空の`names`リストを持つHTTP 200を返すことができます。
- 1つのブーリアンセレクタの場合、`true`を使用して一覧を取得します。`false`は空の一覧を返すことができます。 クエリ文字列を含まないリクエストは、HTTP 400を「一般エラー」で返すことができます。 入力を確認してください。」 関連のない空でないクエリは、代わりに空のリストを持つHTTP 200を返すことができるため、空のレスポンスもHTTP 200も、サポートされているセレクターが使用されたことを確認できません。
- filter.showAllRecommendationCriteriaは、他のフィルターを送信するときには無効です。

**リクエストの例**

```http
GET https://learningmanager.adobe.com/primeapi/v2/data?filter.tagName=true HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**応答**

```json
{
  "data": {
    "id": "<identifier-for-this-query>",
    "type": "data",
    "attributes": {
      "names": ["Example tag one", "Example tag two"]
    }
  }
}
```

**この操作のトラブルシューティングを行います。**

1. **400 「フィルターが正しくありません」** (Owner: Developer): `false`に設定されたブーリアンセレクターを含め、他のすべてのセレクターパラメーターを削除します。 サポートされているセレクター（`filter.tagName=true`など）を1つ送信し、リクエストURLを正確に確認してから、再試行してください。
2. **400で「一般的なエラー」が発生しました。 入力内容を確認してください。」 クエリなしの要求** （所有者：開発者）：要求URLにクエリ文字列が含まれていないかどうかを確認してください。 サポートされているセレクターを1つ追加して、1人で送信します。 認識できない空でないクエリすべてに対してこのエラーを一般化しないでください。これらのクエリは、代わりに空のHTTP 200レスポンスを返す可能性があります。 管理者または作成者の設定変更なしは、不足しているセレクターの修正です。
3. **400 RecommendationCriteriaの不正な要求** （所有者：管理者）:アカウントに対して推奨機能が有効になっており、要求された条件の種類が有効になっていることを確認してください。
4. **400レベル**&#x200B;の無効な要求（所有者：管理者）:アカウントのレベル基準が有効になっていることを確認してください。
5. **空の名前** (Owner: Developer、Admin):サポートされているセレクターが1つ存在し、そのブーリアン値が該当する場合は`true`であることを確認してください。 次に、そのセレクターのデータ（公開済みのスキルやタグなど）がアカウントに含まれていることを管理者に確認します。
6. **必要なスキル名が見つかりません** （所有者：作成者）：学習者が表示できる公開済みの学習コンテンツにスキルが添付されていることを確認してください。

## エンドポイント8

**GET /data/filters**

**目的** カタログラベルまたは構造化された場所のフィルター値を返します。 値を使用して、検索用のフィルターメニューを作成します。

**アクセス。** 学習者コンテキスト：学習者:read。 管理コンテキスト:サポートされていません。

**評価** 1分あたり15件のリクエスト。

**含める** サポートされていません。

**パラメーター**

| 名前 | 必須 | タイプ | 許可された値 | 概要 |
| --- | --- | --- | --- | --- |
| type | 可 | string | catalogLabel、構造化ロケーション | 返すフィルターの種類 |
| locale | 不可 | string | アカウントがサポートするロケールコード | 構造化された場所名の言語。 省略した場合は、デフォルトのロケールが使用されます。 カタログラベルの結果は変更されません |

**規則**

- catalogLabelは、学習者が表示できるラベルを返します。 アカウントで学習者にカタログラベルを表示できない場合、フィルターリストには何も表示されません。
- structuredLocationsには、アカウントの構造化された場所の設定が必要です。 これを指定しないと、リクエストは400エラーを返します。

**リクエストの例**

```http
GET https://learningmanager.adobe.com/primeapi/v2/data/filters?type=structuredLocations&locale=<locale-code> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**応答**

```json
{
  "data": {
    "id": "<identifier-for-this-response>",
    "type": "dataFilter",
    "attributes": {
      "filters": [
        {
          "id": "locationId",
          "name": "Locations",
          "value": [
            {
              "id": "<location-id>",
              "countryId": "<country-id>",
              "countryStateId": "<country-state-id>",
              "countryStateCityId": "<country-state-city-id>",
              "country": "<country-name>",
              "state": "<state-name>",
              "city": "<city-name>"
            }
          ]
        }
      ]
    }
  }
}
```

カタログラベルフィルターは、値として1つのテキスト値を返します。 構造化された場所フィルターは、locationオブジェクトの値のリストを返します。 構造化された場所の場合、フィルターIDはlocationIdになります。 検索にはfilter.lo.locationIdとして使用します。 countryId、countryStateId、およびcountryStateCityIdフィールドは、すべてのロケールで同じ状態を維持します。 「国」、「都道府県」、および「市区町村」フィールドでは、要求したロケールが使用されます。ロケールを省略した場合は、デフォルトのロケールが使用されます。

**この操作のトラブルシューティングを行います。**

1. **400型**&#x200B;の要求が正しくありません（所有者：デベロッパー）: catalogLabelまたはstructuredLocationsを記述されたとおりに使用してください。
2. **400 structuredLocationsの無効な要求** （所有者：管理者）：管理者に、アカウントで構造化された場所が有効になっていることを確認するように依頼します。 このガイドの操作では、アカウントの設定は変更されません。
3. **catalogLabelの空のフィルター** （所有者：管理者）:カタログラベルが存在し、アカウント設定の学習者に対して表示されていることを確認してください。
4. **場所名が予期された言語ではありません** （所有者：開発者、管理者）：別のロケールコードをテストしてください。 場所の名前が、アカウントのその言語で使用できることを確認します。

## エンドポイント9

**GET /検索**

**目的** クエリパラメーターを使用して、ログインした学習者の学習コンテンツ、スキル、バッジ、カタログ、タグを検索します。 簡単な検索ページに使用します。 大きなフィルターセットの場合は、[エンドポイント10](#endpoint-10)を使用します。

**アクセス。** 学習者コンテキスト：学習者:read。 管理コンテキスト:サポートされていません。

**評価** APIリファレンスには、1分あたり10件のリクエストが表示されます。 これを情報ラベルとして扱います。

**含める** サポート 検索結果の関係は`model`のみであるため、すべてのインクルードパスは`model`で始まる必要があります。 複数のパスはカンマで区切ります。

**パラメーター** 配列パラメータの場合は、複数の値をカンマで区切ります。

| 名前 | 必須 | タイプ | デフォルト | 使用できる値または形式 | 概要 |
| --- | --- | --- | --- | --- | --- |
| include | 不可 | string | なし | `model`、または`model`で始まるパス | 組み込まれた配列に一致するリソースを追加します。 `model`で始まらない値（`course`など）は、タイトル`Model path doesn't exist`のHTTP 400を返します |
| ページ[カーソル] | 不可 | string | なし | 前の次のリンクからのカーソル | 結果の次のページを取得します |
| ページ[制限] | 不可 | integer | 10 | 最大10 | 1ページあたりのレコード数 |
| query | 不可 | string | なし | 任意の検索テキスト | テキストを検索 |
| filter.loTypes | 不可 | 配列 | course | コース，学習プログラム，作業計画書，資格認定，バッジ，スキル，カタログ，タグ | 返される結果の種類 |
| filter.catalogIds | 不可 | 配列 | なし | カタログID | リストされたカタログに結果を制限します |
| filter.learnerState | 不可 | 配列 | なし | 登録済み、完了、開始済み、未登録 | 返される学習者のステート |
| filter.snippetTypes | 不可 | 配列 | なし | 1つ以上のカタログ： catalogName、catalogDescription、courseName、courseDescription、courseTag、badgeName、skillName、skillDescription、moduleName、moduleDescription、moduleTag、lpName、lpDescription、lpOverview、jobAidName、jobAidDescription、jobAidTag、certificationName、certificationDescription、certificationOverview、note、discussion、embedLpTag、embedLpDesc、embedLpName embedLpOverview、certificationTag、lpTag、recProductName、recRoleName、loMetadata | 検索するフィールド |
| sort | 不可 | string | 関連度 | 関連性，名前， -name, -date，評価， -rating，有効性， dateCreated, -dateCreated | ソート順序 |
| filter.skillName | 不可 | 配列 | なし | 正確なスキル名 | リストされたスキルに結果を制限 |
| filter.skill.level | 不可 | 配列 | なし | 正確なスキルレベル名 | リストされたスキルレベルに結果を制限 |
| filter.tagName | 不可 | 配列 | なし | 正確なタグ名 | リストされたタグに結果を制限します |
| 言語 | 不可 | 配列 | なし | 言語コード（en、fr、jaなど） | 含める言語 |
| filter.skill.type | 不可 | string | なし | スキルタイプ | スキルの結果を1つのスキルタイプに制限 |
| filter.skill.external.all | 不可 | ブール値 | なし | trueまたはfalse | trueの場合、すべての外部スキルを含めます |
| filter.duration.range | 不可 | 配列 | なし | 範囲（0 ～ 200,300 ～ 1200など） | 含める期間の範囲 |
| filter.loFormat | 不可 | 配列 | なし | アクティビティ、ミックス済み、教室、セルフペース、バーチャルクラスルーム | 含める配信形式 |
| filter.ignoreHigherOrderLOEnrollment | 不可 | ブール値 | false | trueまたはfalse | trueの場合、学習者が登録されたときに、上位の学習目標に属するコースを一覧表示します |
| filter.ignoreEnhancedLP | 不可 | ブール値 | true | trueまたはfalse | falseの場合、拡張された学習プログラムが含まれます |
| filter.priceRange | 不可 | 配列 | なし | 範囲（0 ～ 200,300 ～ 1200など） | 含める価格範囲 |
| filter.cityName | 不可 | 配列 | なし | 正確な都市名 | リストされた都市に結果を制限します |
| filter.lo.locationId | 不可 | 配列 | なし | 1つ、2つ、または3つのレベル（国、国と州、または国、州、市）を持つ場所パス | 場所で学習目標を絞り込みます。 structuredLocations型のGET /data/filtersからIDを取得します。 レベルを区切るには縦線を使用します。 URLで、縦線を%7Cとしてエンコードします |
| filter.announcedGroups | 不可 | 配列 | なし | アナウンスグループID | リストされたグループに結果を制限します |
| filter.price | 不可 | string | なし | 無料または有料 | 無料または有料の学習目標 |
| matchType | 不可 | string | フレーズ | phrase_and_match, phrase, match, bool | 検索語の一致方法。 modeがadvanceSearchの場合、phrase_and_matchのみが受け入れられます |
| モード | 不可 | string | classicSearch | advanceSearch, classicSearch | 検索モード。 advanceSearchにはmatchType=phrase_and_matchが必要です。 デフォルトのmatchType（語句）を使用すると、リクエストはHTTP 400を返し、「詳細検索は語句の一致タイプをサポートしていません」というメッセージが表示されます。 別の値がタイトル`Field Type incorrect`のHTTP 400を返します |
| autoCompleteMode | 不可 | ブール値 | true | trueまたはfalse | オートコンプリートモードの切り替え。 事前検索モードでは、サービスは常にtrueに設定します |
| persistSearchHistory | 不可 | ブール値 | true | trueまたはfalse | 検索候補をフィードできるようにクエリを保存します |
| 語幹付きの | 不可 | ブール値 | false | trueまたはfalse | 語幹検索を使用して照合します。 |
| highlightResult | 不可 | ブール値 | true | trueまたはfalse | スニペット内の一致したテキストをハイライト表示 |
| sortLanguage | 不可 | 配列 | なし | 最大4つの言語コード | 名前ソートで使用する言語の順序 |
| filter.creationDate.range | 不可 | 配列 | なし | ISO 8601形式の開始と終了のある1つの範囲 | 作成日の範囲 |
| filter.excludeAdaptiveLps | 不可 | ブール値 | なし | trueまたはfalse | trueの場合、適応学習プログラムを除外します |
| filter.alternateCompleteLo.mode | 不可 | string | なし | 和、交差 | 結合には、通常の結果を持つ代替完了品目が含まれます。 intersectionは、代替完了項目のみを返します |
| filter.alternateCompleteLo.exclude | 不可 | string | なし | completed | 代替完了結果から除外する学習者の状態 |

**リクエストの例**

```http
GET https://learningmanager.adobe.com/primeapi/v2/search?query=data%20privacy&filter.loTypes=course,learningProgram&filter.learnerState=notenrolled&sort=name&page[limit]=10 HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**応答**

```json
{
  "data": [
    {
      "id": "course:77341",
      "type": "searchResult",
      "attributes": {
        "modelType": "learningObject",
        "modelSubType": "course",
        "name": "Example course name",
        "description": "Example description",
        "state": "<state>",
        "snippets": []
      },
      "relationships": {
        "model": {
          "data": {"id": "course:77341", "type": "learningObject"}
        }
      }
    }
  ],
  "meta": {
    "formalCount": 1,
    "informalCount": 0
  },
  "links": {
    "self": "<current-request-link>",
    "next": "<next-link-with-page-cursor>"
  }
}
```

メタオブジェクトには、サービスが返すformalCountとinformalCountが含まれます。 linksオブジェクトにはselfが含まれ、別のページが存在する可能性がある場合はnextが含まれます。 次のリンクのpage[cursor]の値を使用して、次のページを読み込みます。 ページ全体を表示すると、結果が表示されない場合でも次のリンクが返されるので、ページが空のデータ一覧を返したり、次のリンクが表示されない場合は停止します。

**この操作のトラブルシューティングを行います。**

1. **結果がほとんどないか、まったくない** （所有者：作成者）:コンテンツが公開されており、学習者に表示されていることを確認してください。 （所有者：管理者）:カタログおよび学習者の表示設定を確認します。 （所有者：開発者）：一度に1つのフィルターを削除して、結果が絞り込みすぎるフィルターを見つけます。
2. **400無効な値の要求** （所有者：デベロッパー）：許可された値は、notenrolledなどの大文字と小文字を含め、記述された値をそのまま使用してください。
3. **次のページが繰り返されるか、早く停止します** （所有者：開発者）：最新の次のリンクを使用します。 古いカーソルを別のクエリで再利用しないでください。
4. **インクルードは何も追加しません** （所有者：デベロッパー、管理者）:インクルードなしで開始し、一度に1つずつインクルードを追加します。 管理者に、関連するリソースが学習者に表示されていることを確認するように依頼します。
5. タイトルがモデルパスの&#x200B;**400が存在しません** （所有者：開発者）:インクルードパスは`model`で始まる必要があります。 `course`のような型名ではなく、`include=model`を使用してください。
6. モードがadvanceSearchの場合&#x200B;**400** （所有者：デベロッパー）: `matchType=phrase_and_match`を`mode=advanceSearch`と一緒に送信します。 このモードでは、デフォルトの一致タイプは拒否されます。
7. **429要求が多すぎます** （所有者：開発者）: `Retry-After`の値を待ってから、再試行してください。 APIリファレンスに示されている速度は1分あたり10件のリクエスト数であり、適用される制限は異なる場合があります。

## エンドポイント10

**POST/検索/クエリ**

**目的** JSON本文に検索テキストとフィルターを含め、[エンドポイント9](#endpoint-9)と同じ検索を実行します。 多数のフィルター値がある場合や、構造化フィルター一覧を送信する場合に使用します。

**アクセス。** 学習者コンテキスト：学習者:read。 管理コンテキスト:サポートされていません。

**評価** 1分あたり20件のリクエスト。

**含める** サポート URLにincludeを設定します。

**各設定の参照先。** include、page[cursor]、page[limit]を設定し、URLのみを並べ替えます。 このサービスでは、本文のこれら4つの設定の値がURL値（またはデフォルト）に置き換えられるため、これらのbody値は影響を受けません。 本文に検索テキストとフィルターを設定します。

**URLパラメーター**

| 名前 | 必須 | タイプ | デフォルト | 概要 |
| --- | --- | --- | --- | --- |
| include | 不可 | string | なし | コンマ区切り関連モデル |
| ページ[カーソル] | 不可 | string | なし | 前の次のリンクからのカーソル |
| ページ[制限] | 不可 | integer | 10 | 1ページあたりのレコード数： 最大10 |
| sort | 不可 | string | 関連度 | GET検索処理と同じ値を使用できます |

**本文の要求（貼り付け可能）。** bodyはオプションです。 フラットなJSONオブジェクトです。 リクエストを送信する前に、サンプル値を置き換えます。

```json
{
  "query": "data privacy",
  "filter.loTypes": ["course", "learningProgram"],
  "filter.learnerState": ["notenrolled"],
  "filter.loFormat": ["Self Paced", "Virtual Classroom"],
  "language": ["en"],
  "matchType": "phrase_and_match",
  "highlightResults": true
}
```

**本文フィールド。** 本文には、検索テキストとフィルターが保持されます。 サンプルのように、各フィールドをJSONオブジェクトの最上位レベルに配置します。 APIリファレンスのsearchQueryモデルでデータまたは属性オブジェクトの構造が表示されている場合でも、フィールドをラップしないでください。 フィールド名は、上記の4つのURLのみの設定を除き、[エンドポイント9](#endpoint-9)のパラメーター名と一致します。 APIリファレンスには、ボディモデルの推奨フィルター、可用性フィルター、セッションフィルターが説明なしで記載されています。したがって、このガイドではこれらのフィルターについて説明していません。 実稼働環境で使用する前に、テストアカウントで使用する各フィールドをテストします。

- テキストを検索：クエリー
- タイプとカタログ： filter.loTypes, filter.catalogIds
- 学習者の状態：filter.learnerState
- 検索対象のフィールド： filter.snippetTypes
- スキルとタグ： filter.skillName、filter.skill.level、filter.skill.type、filter.skill.external.all、filter.tagName
- 言語：言語、sortLanguage
- 期間と価格： filter.duration.range、filter.priceRange、filter.price
- 配信および登録： filter.loFormat、filter.ignoreHigherOrderLOEnrollment、filter.ignoreEnhancedLP、filter.excludeAdaptiveLps
- 場所とグループ： filter.cityName、filter.lo.locationId、filter.announcedGroups
- 作成日： filter.creationDate.range
- 代替補完： filter.alternateCompleteLo.mode、filter.alternateCompleteLo.exclude
- 照合と表示： matchType、stemmed、highlightResults、persistSearchHistory

**リクエストの例(URL)。**

```http
POST https://learningmanager.adobe.com/primeapi/v2/search/query?page[limit]=10&sort=name HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

次に、上に示すペースト準備のボディを送ります。

**応答** 応答が[エンドポイント9](#endpoint-9)と一致します：検索結果のデータ配列で、メタカウントと、より多くの結果が存在する場合の次のリンクが含まれます。

**結果を確認してください。** 結果が送信したクエリとフィルターに一致することを確認します。 テストアカウントで、1つの結果と学習者エクスペリエンスの同じ検索を比較します。

**この操作のトラブルシューティングを行います。**

1. **400本文値の不正な要求** （所有者：デベロッパー）: filter.loTypes、filter.learnerState、filter.loFormat、およびmatchTypeに許可されている値を確認してください。 リクエストを再度送信する前に、値を修正してください。
2. **本文のページサイズまたは並べ替えが適用されません** （所有者：開発者）:ページの移動[制限]、ページ[カーソル]、含む、URLに対して並べ替え。
3. **結果にフィルターが反映されません** （所有者：開発者）：本文が有効なJSONであること、フィールド名が上の一覧と一致すること、および配列にJSON配列構文が使用されていることを確認してください。
4. **空の結果** （所有者：作成者、管理者）: [エンドポイント9](#endpoint-9)と同じチェックに従ってください。
5. **429リクエストが多すぎます** （所有者：開発者）：再試行する前に待機してください。 上限は1分あたり20件のリクエストです。

## エンドポイント11

**GET /検索/提案**

**目的** 検索ボックスの検索候補を返します。 learnerHistoryは学習者自身の検索に基づく候補の場合に、accountHistoryはアカウント全体でよく使用される検索の場合に使用します。

**アクセス。** 学習者コンテキスト：学習者:read。 管理コンテキスト:サポートされていません。

**評価** 1分あたり20件のリクエスト。

**含める** サポートされていません。

**パラメーター**

| 名前 | 必須 | タイプ | デフォルト | 許可された値 | 概要 |
| --- | --- | --- | --- | --- | --- |
| 極限値 | 不可 | integer | 10 | accountHistoryには最大10個の変数を指定できます。 このAPIリファレンスには、learnerHistoryとして最大200が記載されています | 返す候補の数 |
| suggestionType | 不可 | string | learnerHistory | learnerHistory, accountHistory | 提案書のソース |
| query | 不可 | string | なし | 任意の検索テキスト | 一致させるテキスト。 APIリファレンスでは、これはaccountHistoryでのみ機能すると記載されています |
| 言語 | 不可 | 配列 | なし | en、fr、jaなどの言語コード。 複数の値はカンマで区切ります | 考慮すべき言語 |

**リクエストの例**

```http
GET https://learningmanager.adobe.com/primeapi/v2/search/suggestions?suggestionType=accountHistory&query=data%20privacy&limit=10&language=en HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**応答** データ配列には、searchSuggestionリソースが含まれます。 API参照には属性名が表示されないため、テスト応答のフィールドを確認してください。

**この操作のトラブルシューティングを行います。**

1. **learnerHistoryから提案は返されません** （所有者：開発者）：検索呼び出しでクエリが保存されていることを確認してください。 persistSearchHistory=true （既定）を[エンドポイント9](#endpoint-9)または[エンドポイント10](#endpoint-10)で使用します。 次に、検索を実行した学習者とテストします。
2. **accountHistoryが提案を返さない** （所有者：管理者）: accountHistoryは、アカウント全体で人気のある検索を使用します。 アカウントに検索アクティビティがあることを確認してから、短いクエリを試してください。
3. **400制限の要求が正しくありません** （所有者：開発者）: accountHistoryには10以下を使用してください。 learnerHistoryには200以下を使用してください。
4. **クエリテキストは効果がありません** （所有者：開発者）:クエリでsuggestionType=accountHistoryを送信します。 APIのリファレンスでは、クエリはaccountHistoryでのみ機能すると記載されています。
5. **401許可されていません** （所有者：デベロッパー、統合管理者）: [エンドポイント1](#endpoint-1)のトークンとアクセス許可の手順に従ってください。
6. **429リクエストが多すぎます** （所有者：開発者）：再試行する前に待機してください。 上限は1分あたり20件のリクエストです。 各キーストロークがリクエストを送信しないように、キー入力をデバウンスします。

## エンドポイント12

**GET /ソーシャル/検索**

**目的** ログインした学習者について、ソーシャル学習掲示板と投稿を検索します。 コミュニティ検索ページに使用します。

**アクセス。** 学習者コンテキスト：学習者:read。 管理コンテキスト:サポートされていません。

**評価** 1分あたり15件のリクエスト。

**含める** サポート 複数の値はカンマで区切ります。

**パラメーター**

| 名前 | 必須 | タイプ | デフォルト | 許可された値 | 概要 |
| --- | --- | --- | --- | --- | --- |
| include | 不可 | string | なし | カンマで区切られたモデル名 | 含まれるアレイに関連リソースを追加します。 |
| ページ[カーソル] | 不可 | string | なし | 前の次のリンクからのカーソル | 結果の次のページを取得します |
| ページ[制限] | 不可 | integer | 10 | 最大10 | 1ページあたりのレコード数 |
| query | 不可 | string | なし | 任意の検索テキスト | テキストを検索 |
| filter.socialTypes | 不可 | 配列 | ボード | 掲示板、投稿 | ソーシャル結果の種類です。 リクエストごとに1つの値を送信 |
| filter.snippetTypes | 不可 | 配列 | なし | API参照にこの操作に使用できる値が表示されていません | 検索するフィールド |
| sort | 不可 | string | 関連度 | 関連度 | 関連性の並べ替えのみが使用可能です |
| 言語 | 不可 | 配列 | なし | 言語コード（enなど） | 考慮すべき言語 |
| restrictedScopeWrite | 不可 | ブール値 | false | trueまたはfalse | 「APIリファレンス」の説明に従って、学習者が書き込み権限を持つ掲示板に検索を適用します。 |
| boardId | 不可 | string | なし | 掲示板ID | 検索を1つの掲示板に制限します。 filter.socialTypesがpostの場合にのみ機能します |

**リクエストの例**

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/search?query=onboarding&filter.socialTypes=post&boardId=<board-id>&page[limit]=10 HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**応答** 検索結果では、[エンドポイント9](#endpoint-9)のようにsearchResult型が使用されます。 APIリファレンスにはソーシャル結果に含まれる属性が表示されないため、テスト応答のフィールドを確認してください。

```json
{
  "data": [
    {
      "id": "<board-or-post-id>",
      "type": "searchResult",
      "attributes": {
        "modelType": "board",
        "name": "<board-name>"
      },
      "relationships": {
        "model": {
          "data": {"id": "<board-or-post-id>", "type": "board"}
        }
      }
    }
  ]
}
```

上記の値は例です。

**この操作のトラブルシューティングを行います。**

1. **投稿が表示されません** （所有者：開発者）: filter.socialTypesが投稿であることを確認してください。 リクエストごとに1つのfilter.socialTypes値を送信します。
2. **boardIdが無視されました** （所有者：デベロッパー）: boardIdは、filter.socialTypesがpostの場合にのみ機能します。 掲示板の検索用に削除します。
3. **掲示板または投稿がありません** （所有者：管理者）：管理者設定で、学習者が掲示板にアクセスできることを確認してください。 APIリファレンスには、掲示板のアクセスルールについての記述はありません。
4. **restrictedScopeWriteでの予期しない結果** （所有者：管理者）：学習者が書き込み権限を持っている掲示板を確認します。 次に、パラメータを使用して、または使用せずにテストします。
5. **有効なクエリに対して空の結果** （所有者：開発者、管理者）：言語フィルターおよびスニペットフィルターを削除してから、一度に1つずつ追加し直します。 掲示板または投稿のコンテンツが公開されており、学習者に表示されていることを確認します。
6. **401許可されていません** （所有者：デベロッパー、統合管理者）: [エンドポイント1](#endpoint-1)のトークンとアクセス許可の手順に従ってください。
7. **429リクエストが多すぎます** （所有者：開発者）：再試行する前に待機してください。 上限は1分あたり15件のリクエストです。

## エンドポイント13

**GET /uploadInfo**

**目的** コンテンツの更新情報を返します。 API参照では応答フィールドが定義されないため、テストアカウントで確認してから作成してください。

**アクセス。** 学習者コンテキスト：学習者:read。 管理コンテキスト:サポートされていません。

**評価** 1分あたり15件のリクエスト。

**含める** サポートされていません。

**パラメーター** クエリパラメーターがありません。

**リクエストの例**

```http
GET https://learningmanager.adobe.com/primeapi/v2/uploadInfo HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**応答** 応答は、空のオブジェクトまたはアップロード詳細のセットのいずれかです。 APIリファレンスではアップロードの詳細フィールドが定義されていないため、ハードコードしないでください。

**この操作のトラブルシューティングを行います。**

1. **空のオブジェクトが返されました** （所有者：デベロッパー）：空のオブジェクトは、API参照で有効な応答です。 それ自体を誤りとして扱ってはいけない。 信頼する前に、テストアカウントで予期される動作を確認してください。
2. **401許可されていません** （所有者：デベロッパー、統合管理者）: [エンドポイント1](#endpoint-1)のトークンとアクセス許可の手順に従ってください。
3. **429リクエストが多すぎます** （所有者：開発者）：再試行する前に待機してください。 上限は1分あたり15件のリクエストです。

## エンドポイント14

**GET /uploadSignature**

**目的** 送信したto_sign値の署名を返します。 コンテンツのアップロードフローで署名付きの値が必要な場合に使用します。

**アクセス。** 学習者コンテキスト：学習者:read。 管理コンテキスト:サポートされていません。

**評価** 1分あたり15件のリクエスト。

**含める** サポートされていません。

**パラメーター**

| 名前 | 必須 | タイプ | 許可された値 | 概要 |
| --- | --- | --- | --- | --- |
| to_sign | 可 | string | 任意の文字列 | 署名するto_sign値。 APIリファレンスには、その形式に関する記述はありません |
| datetime | 可 | string | 任意の文字列 | リクエストの日付と時刻の値。 APIリファレンスには、その形式に関する記述はありません |

**リクエストの例** 両方の値をURLエンコードします。

```http
GET https://learningmanager.adobe.com/primeapi/v2/uploadSignature?to_sign=<url-encoded-to-sign-value>&datetime=<url-encoded-datetime-value> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**応答** 署名フィールドは、応答の最上位レベルにあります。 応答はデータオブジェクトで囲まれていません。

```json
{
  "Signature": "<signature-value>"
}
```

**この操作のトラブルシューティングを行います。**

1. **400無効な要求** （所有者：デベロッパー）: to_signとdatetimeの両方が必要です。 パラメーター名を確認し、両方の値をURLエンコードします。
2. **応答に署名がありません** （所有者：デベロッパー）：応答が上記のSignatureオブジェクトであり、uploadInfoではなくuploadSignatureパスを呼び出していることを確認してください。
3. **署名を使用すると、アップロードが拒否されます** （所有者：開発者）: API参照に、署名が有効である期間や、アップロード先が署名をチェックする方法が記述されていません。 古い署名を再利用するのではなく、アップロード試行ごとに新しい署名をリクエストします。
4. **401許可されていません** （所有者：デベロッパー、統合管理者）: [エンドポイント1](#endpoint-1)のトークンとアクセス許可の手順に従ってください。
5. **429リクエストが多すぎます** （所有者：開発者）：再試行する前に待機してください。 上限は1分あたり15件のリクエストです。

## エンドポイント15

**GET /elthor/check**

**目的** デスクトップアプリのバージョン(elthor)がサポートされているかどうかを確認します。 この応答は、trueまたはfalseのok値を返します。

**アクセス。** 学習者コンテキスト:サポートされていません。 管理コンテキスト： admin:read。

**評価** API参照にこの操作のレート制限が表示されていません。

**含める** サポートされていません。

**パラメーター**

| 名前 | 必須 | タイプ | 許可された値 | 概要 |
| --- | --- | --- | --- | --- |
| バージョン | 可 | string | ピリオドで区切られた4つの整数（1.0.1.325など） | 確認するデスクトップアプリのバージョン |

**リクエストの例** この操作には要求本文がありません。

```http
GET https://learningmanager.adobe.com/primeapi/v2/elthor/check?version=1.0.1.325 HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <admin-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**応答** 応答はフラットなオブジェクトです。 データオブジェクトでラップされていません。

```json
{
  "ok": true
}
```

**結果の意味** APIの参照先で、 ok値の後ろのルールが定義されていません。 この結果を唯一のバージョンチェックとして使用しないでください。 期待される動作を使用する前に、ALMの連絡先と確認してください。

**この操作のトラブルシューティングを行います。**

1. **400無効な要求** （所有者：開発者）:バージョンには、1.0.1.325のように、ピリオドで区切られた4つの整数を指定する必要があります。 文字、スペース、およびvなどの接頭辞を削除します。
2. **okは、渡す予定のバージョンに対してfalseです** (Owner: Developer):バージョン文字列がデスクトップアプリで報告されるバージョンと一致することを確認してください。 次に、上記に従って、予想される動作をALMの連絡先と確認します。
3. **401許可されていません** （所有者：開発者、統合管理者）：この操作には、管理者:readの管理コンテキストトークンが必要です。 [エンドポイント1](#endpoint-1)で、トークンとアクセス許可の手順に従います。 作成者はこの範囲を許可できません。

## エンドポイント16

**GET /bulkimport/cansync**

**目的** 一括インポートの実行でコンテンツファイルまたはメタデータファイルを受け入れることができるかどうかを確認します。 ファイルをFTPフォルダーにコピーする前に、この操作を呼び出します。 APIのリファレンスには、成功後にのみ、これらのファイルをコピーするように記載されています。

**アクセス。** 学習者コンテキスト:サポートされていません。 管理コンテキスト： admin:write。 この操作はGET要求を使用しますが、admin:writeスコープが必要です。

**評価** API参照にこの操作のレート制限が表示されていません。

**含める** サポートされていません。

**パラメーター**

| 名前 | 必須 | タイプ | 許可された値 | 概要 |
| --- | --- | --- | --- | --- |
| migrationProjectId | 不可 | integer | 移行プロジェクトID | アカウントで複数のAPI移行プロジェクトが有効になっている場合、または特定のプロジェクトをターゲットにする場合に必要です |

**リクエストの例** この操作には要求本文がありません。

```http
GET https://learningmanager.adobe.com/primeapi/v2/bulkimport/cansync?migrationProjectId=<migration-project-id> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <admin-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**応答** 結果には結果コードが含まれ、どちらの結果も[エラーのトラブルシューティング](#troubleshoot-errors)で説明されているエラー形式を使用します。

- **成功：**&#x200B;コードBULKIMPORT_CAN_SYNC_NOWのHTTP 200。 この結果が得られた場合にのみ、ファイルをコピーします。
- **準備ができていません：**&#x200B;コードBULKIMPORT_ERROR_CANNOT_SYNCのエラーと、理由を説明する詳細メッセージが表示されます。

HTTPステータスだけでなく、コードも読み取ります。 APIリファレンスでは、成功の応答が空のオブジェクトとしてリストされるので、コードを使用して結果を区別します。

**この操作のトラブルシューティングを行います。**

1. **BULKIMPORT_ERROR_CANNOT_SYNCが返されました** （所有者：開発者）：理由に関する詳細メッセージを読んでください。 次に、管理者にアカウントの一括読み込み設定が正しいことを確認するように依頼します（所有者：管理者）。 管理者が確認した後、再試行してください。
2. **複数のAPI移行プロジェクトが有効です** （所有者：開発者）：要求にmigrationProjectIdを追加します。
3. **成功結果の前にファイルがコピーされました** （所有者：開発者）:コピーされたファイルをFTPフォルダーから削除し、この操作を再度呼び出して、BULKIMPORT_CAN_SYNC_NOWの後にのみファイルをコピーします。
4. **401許可されていない** （所有者：開発者、統合管理者）:トークンにはadmin:writeスコープが必要です。 学習者トークンがこの操作に対して機能しません。 [エンドポイント1](#endpoint-1)で、トークンとアクセス許可の手順に従います。

## エンドポイント17

**GET /bulkimport/runStatus**

**目的** 一括インポートの実行ステータスを返します。 ジョブにエラーファイルがある場合、応答にはジョブの一時的なダウンロードリンクが含まれます。

**アクセス。** 学習者コンテキスト:サポートされていません。 管理コンテキスト： admin:write。

**評価** API参照にこの操作のレート制限が表示されていません。

**含める** サポートされていません。

**パラメーター**

| 名前 | 必須 | タイプ | 許可された値 | 概要 |
| --- | --- | --- | --- | --- |
| migrationProjectId | 可 | integer | 移行プロジェクトID | 実行を所有するAPI移行プロジェクト |
| sprintId | 可 | integer | 移行プロジェクトのスプリントID | 実行を含むスプリント |
| sprintRunId | 可 | integer | そのスプリントのスプリント実行ID | チェックする実行 |

**リクエストの例** この操作には要求本文がありません。

```http
GET https://learningmanager.adobe.com/primeapi/v2/bulkimport/runStatus?migrationProjectId=<migration-project-id>&sprintId=<sprint-id>&sprintRunId=<sprint-run-id> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <admin-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**応答** 成功した応答には、タイトルMIGRATION_STATUS_RETRIEVED_SUCCESSFULLYとmigrationStatusResponseオブジェクトがあります。 API参照では、migrationStatusResponse内のフィールドは定義されません。

```json
{
  "status": "<status-value>",
  "title": "MIGRATION_STATUS_RETRIEVED_SUCCESSFULLY",
  "migrationStatusResponse": {
    "jobList": [
      {
        "errorCsvLink": "<temporary-download-link>",
        "errorLogLink": "<temporary-download-link>"
      }
    ]
  }
}
```

**リンクをダウンロードします。** errorCsvLinkおよびerrorLogLinkの値は、一時的なリンクです。 応答が生成されてから7日後に有効期限が切れます。 ジョブのリンクフィールドがないか空の場合、応答にはそのジョブのダウンロードリンクはありません。

**この操作のトラブルシューティングを行います。**

1. **400無効な要求** （所有者：開発者）: 3つのIDがすべて必要です。 同じ実行に属する移行プロジェクト、スプリント、およびスプリントの実行IDを使用します。
2. **ダウンロードリンクの有効期限が切れているか、アクセスが拒否されました** （所有者：開発者）：新しいリンクを取得するには、この操作をもう一度呼び出してください。 リンクは7日後に有効期限が切れるため、ファイルをすぐにダウンロードしてください。
3. **ジョブのダウンロードリンクがありません** （所有者：開発者）：予定されているジョブのjobListエントリを確認してください。 リンクフィールドがないか空の場合は、応答にそのジョブのリンクがないことを意味します。
4. **401許可されていない** （所有者：開発者、統合管理者）:トークンにはadmin:writeスコープが必要です。 [エンドポイント1](#endpoint-1)で、トークンとアクセス許可の手順に従います。

## エンドポイント18

**POST/bulkimport/startrun**

**目的** 一括読み込みの実行を開始します。 通常の順序では、[エンドポイント16](#endpoint-16)のファイルを確認し、ファイルをFTPフォルダーにコピーして、ここで実行を開始し、[エンドポイント17](#endpoint-17)で進行状況を確認します。

**アクセス。** 学習者コンテキスト:サポートされていません。 管理コンテキスト： admin:write。

**評価** API参照にこの操作のレート制限が表示されていません。

**含める** サポートされていません。

**パラメーター** すべてのパラメータはクエリパラメータです。 この操作には要求本文がありません。

| 名前 | 必須 | タイプ | デフォルト | 許可された値 | 概要 |
| --- | --- | --- | --- | --- | --- |
| lockaccount | 不可 | ブール値 | false | trueまたはfalse | 実行の開始時にアカウントをロックするには、trueに設定します。 デフォルトのfalseは、アカウントをロックしません |
| カタログ様 | 不可 | integer | -1 | カタログID | この実行のターゲットカタログ。 デフォルトの–1は、 APIリファレンスに記載されています |
| migrationProjectId | 不可 | integer | なし | 移行プロジェクトID | アカウントで複数のAPI移行プロジェクトが有効になっている場合、または特定のプロジェクトを開始する場合に必要 |

**リクエストの例** この操作には要求本文がありません。

```http
POST https://learningmanager.adobe.com/primeapi/v2/bulkimport/startrun?lockaccount=false&migrationProjectId=<migration-project-id> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <admin-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**応答** 成功した応答には、タイトルBULKIMPORT_RUN_INITIATED_SUCCESSFULLYとソースオブジェクトがあります。 migrationInfoオブジェクトには、実行の詳細が含まれています。 API参照のフィールドが定義されていません。

```json
{
  "status": "<status-value>",
  "title": "BULKIMPORT_RUN_INITIATED_SUCCESSFULLY",
  "source": {
    "info": "Success",
    "migrationInfo": {}
  }
}
```

**テストアカウントを使用する。** 実行を開始すると内容が変更されます。 lockaccountをtrueに設定すると、実行の開始時にもアカウントがロックされます。 最初にテストアカウントで両方の設定をテストします。

**この操作のトラブルシューティングを行います。**

1. **実行が開始しません** （所有者：開発者）:エラーの詳細メッセージを読んでください。 次に、[エンドポイント16](#endpoint-16)を呼び出して、ファイルが同期できることを確認し、もう一度やり直してください。
2. **複数のAPI移行プロジェクトが有効です** （所有者：開発者）：要求にmigrationProjectIdを追加します。
3. **実行の開始後にアカウントがロックされています** （所有者：管理者）: lockaccount=trueは、実行の開始時にアカウントをロックします。 ロックが必要でない場合は、 falseを使用します。 アカウントを変更する前に、管理者UIでアカウントのロックステータスを確認するように管理者に依頼します。
4. **実行の進行状況を表示できません** （所有者：開発者）：実行のスプリントとスプリントの実行IDを指定して、[エンドポイント17](#endpoint-17)に電話してください。 APIの参照先にIDの場所が記載されていないため、管理者（所有者：管理者）に確認してください。
5. **401許可されていない** （所有者：開発者、統合管理者）:トークンにはadmin:writeスコープが必要です。 [エンドポイント1](#endpoint-1)で、トークンとアクセス許可の手順に従います。

## エラーのトラブルシューティング

すべてのエラーレスポンスにはHTTPステータスコードが含まれています。 本文には、エラー名、タイトル、または詳細メッセージを含めることもできます。 本文の書式は操作によって異なる場合があるので、リクエストを変更する前に本文全体を読んでください。

一部の成功の応答でも、結果コードが返されます。たとえば、[エンドポイント16](#endpoint-16)や[エンドポイント17](#endpoint-17)や[エンドポイント18](#endpoint-18)に一括インポートの結果が返されます。 ステータスとともにコードを読み取ります。

### HTTPステータスコード

| ステータス | その意味 | どこから始めるか | 所有者 |
| --- | --- | --- | --- |
| 200 OK | 要求は成功しました。 また、一部の操作では、結果のタイトルまたはコードが本文に返されます。 | タイトルまたはコードの本文を読み取ります。 | 開発者 |
| 400不正な要求 | パラメーター、パス値、またはボディ値が見つからないか、無効であるか、または許可されていません。 また、名前付きエラーを返す操作もあります。 | 「[400件の不正なリクエストに対する手順](#steps-for-any-400-bad-request)」セクションで、400エラーの手順に従います。 | エラーによりデータ条件に名前が付けられると、開発者、作成者または管理者 |
| 401未承認 | トークンが見つからないか、期限切れか、操作に必要なロールまたはスコープと一致しません。 | [承認されていない401件の手順](#steps-for-any-401-unauthorized)セクションで、401件のエラーの手順に従います。 | 「開発者」、「統合管理者」または「管理者」 |
| 429リクエストが多すぎます | 操作のリクエストが、APIリファレンスの制限を超えています。 | 待ってから、より遅い速度で再試行してください。 | 開発者 |
| 500以上 | ALMはリクエストを完了できませんでした。 | 後で再試行してください。 エラーが解決しない場合は、時間とエンドポイントをALMサポートに連絡してください。 | デベロッパー、次にALMサポート |

### 名前付きエラー

レスポンス本文で名前を探します。 各名前の所有者は、操作のトラブルシューティング手順にリストされています。

| 名前 | ステータス | 表示される場所 |
| --- | --- | --- |
| INCORRECT_FILTER | 400 | [エンドポイント7](#endpoint-7) |
| OBJECT_DOESNT_EXIST | 400 | [エンドポイント6](#endpoint-6) |
| ERROR_NOT_ENROLLED | 400 | [エンドポイント4](#endpoint-4) |
| ERROR_NOT_COMPLETED | 400 | [エンドポイント4](#endpoint-4) |
| ERROR_NOT_ELIGIBLE_FOR_ROLLBACK | 400 | [エンドポイント4](#endpoint-4) |
| ERROR_NOT_FOUND | 400 | [エンドポイント4](#endpoint-4) |
| ERROR_BAD_REQUEST | 400 | [エンドポイント4](#endpoint-4) |
| BULKIMPORT_ERROR_CANNOT_SYNC | エラー応答 | [エンドポイント16](#endpoint-16) |

成功の結果には結果コードも使用されます。 これらのコードは、エラーではなく成功として扱います。

| コード | 表示される場所 | 意味 |
| --- | --- | --- |
| BULKIMPORT_CAN_SYNC_NOW | [エンドポイント16](#endpoint-16) | チェックに合格し、今すぐ同期を開始できます。 HTTP 200で返されます。 |
| MIGRATION_STATUS_RETRIEVED_SUCCESSFULLY | [エンドポイント17](#endpoint-17) | 実行ステータスが返されました。 |
| BULKIMPORT_RUN_INITIATED_SUCCESSFULLY | [エンドポイント18](#endpoint-18) | 実行が開始されました。 |

### 不正なリクエスト400件に対する手順

1. レスポンス本文のエラー名または詳細メッセージを読みます。 （所有者：デベロッパー）
2. リクエストを、オペレーションのパラメータテーブルと比較します。 各名前、必要な値、許可されている値、および各値の型のスペルを確認します。 （所有者：デベロッパー）
3. パスの値とIDを確認します。 各IDが正しいタイプであり、オブジェクトが存在し、ログインしているアカウントに属していることを確認します。 アカウントの地域のホストを呼び出していることを確認します。 （所有者：デベロッパー）
4. オプションのパラメーターを削除して、操作を再度呼び出します。 次に、エラーの原因となるファイルを探すために、一度に1つずつファイルを追加し直します。 （所有者：デベロッパー）
5. 登録、完了、設定などのデータ条件にエラーの名前が付いている場合、管理者UIまたは作成者UIでその条件を確認します。 操作の手順に記載されている所有者を使用します。 形式エラーまたはタイプエラーにはUIの修正がないため、代わりにリクエストを修正してください。 （所有者：管理者または作成者）
6. 要求が有効でエラーが解決しない場合は、ALMサポートに連絡してください。 時間、終点、パラメータ名、およびエラー名または詳細メッセージを含めます。 トークンと個人データを除外する。 （所有者：デベロッパー）

### 未承認の401件の手順

1. 要求にベアラートークンを含むAuthorizationヘッダーが含まれており、トークンの有効期限が切れていないことを確認します。 トークンをチケット、ドキュメント、ログに貼り付けないでください。 （所有者：デベロッパー）
2. 地域のホストを確認します。 アカウントの地域ホストを使用して、認証とすべての要求を行います。 （所有者：デベロッパー）
3. ロールのコンテキストを確認します。 各セクションのアクセス行に示すように、学習者の操作には学習者トークンを使用し、管理者の操作には管理者トークンを使用します。 （所有者：デベロッパー）
4. スコープを確認します。 トークンには、操作に必要な範囲（学習者:read、学習者:write、管理者:read、または管理者:write）を含める必要があります。 スコープはアカウントの役割ではなくOAuth付与であるため、作成者はスコープを追加できません。 統合管理者に依頼して、付与を確認します。 [管理者、作成者、統合のセットアップの依存関係](#admin-author-and-integration-setup-dependencies)を参照してください。 （所有者：統合管理者）
5. ユーザーの役割を確認します。 管理者の操作には、管理者の役割を持つユーザーが必要です。 作成者は権限を上書きできません。 管理者UIで役割を確認するように管理者に依頼します。 （所有者：管理者）
6. Swagger APIリファレンスの「役割を選択」と「承認」を使用するか、OAuthフローを使用して、正しい役割とスコープで再度承認します。 その後、操作を再度呼び出します。 （所有者：デベロッパー）
7. エラーが解決しない場合は、時間、エンドポイント、および応答本文をALMサポートに連絡してください。 トークンを除外します。 （所有者：デベロッパー、ALMサポート）

## 重要な使用上の注意

- **データを変更する前にテストしてください。** `refreshCompletion`、`jobAidDownloaded`、`startrun`、および管理者の変更など、データまたはレコードのアクティビティを変更する操作には、テストアカウントを使用します。
- **結果コードを読み取ります。** 一括読み込み操作では、成功またはエラーが本文に返される場合があります。 HTTPステータスとともにコードを読み取ります。 「[エラーのトラブルシューティング](#troubleshoot-errors)」を参照してください。
- **GET処理の範囲を確認してください。** 一部のGET操作には書き込みスコープが必要です。 `GET /bulkimport/cansync`と`GET /bulkimport/runStatus`は管理者:writeを使用します。 各セクションのAccessラインを確認してください。
- **複数の値をコンマ区切りのリストとして送信します。** 例：course,learningProgram APIリファレンスには繰り返しパラメーター形式が表示されないため、テストアカウントで各配列フィルターをテストします。
- **リンクオブジェクトのカーソルを使用します。** カーソルを使用すると、1つの結果セット内を移動できます。 同期のチェックポイントとして保存しないでください。 [規則、ページ割り当て、並べ替え、および制限](#conventions-pagination-sorting-and-limits)を参照してください。
- **ダウンロードリンクの有効期限が切れます。** `GET /bulkimport/runStatus`から返されたダウンロードリンクは、応答の生成後7日で有効期限が切れます。
- **トークンを非公開にする。** 認証ヘッダー内のトークンのみを送信します。 URL、ログ、スクリーンショット、サポートチケットは含めないでください。
- **レート値を尊重します。** 各操作セクションには、1分あたりのリクエスト数の値が表示されます。 このAPIのリファレンスには、強制適用の詳細は記載されていません。アプリに遅延が発生し、再試行します。
- **異なる応答の図形を期待します。** ほとんどの応答はJSON:API形式を使用します。 デスクトップアプリのチェック、アップロード署名、および一括読み込み操作は、より単純なオブジェクトを返し、`GET /go`はリダイレクトを返します。 各セクションにはフィールドが表示されます。
- **日付にISO 8601を使用します。** 日付フィルターと日付フィールドは、各セクションに表示されるISO 8601形式を使用します。
- **Protectの学習者データ。** 一部の結果には、メールアドレスなどの個人データが含まれます。 アプリに必要なものだけを保存します。

## 共通ワークフローの作成

次のワークフローは、操作がどのように組み合わさるかを示しています。 テストアカウントで各アカウントを最初にテストします。

### 学習者の検索ページ

1. ページに必要なクエリ、フィルター、ページ制限、および並べ替え順序を指定して`GET /search`を呼び出します。 JSON本文と同じ検索を送信する場合は、`POST /search/query`を使用します。
2. 学習者が入力する際に、入力されたテキストを使用して`GET /search/suggestions`を呼び出します。 limitパラメーターを使用して、候補の数を制御します。
3. 先頭ページを表示します。 次のページに対して、linksオブジェクトからpage[cursor]値を送信します。 次のリンクが返されなかったり、データリストが空の場合は停止します。
4. 学習者がクエリやフィルターを変更した場合は、カーソルを置かずに再開できます。
5. 学習者の前回の検索を復元するには、アプリにクエリとフィルターの値を保存します。 復元ポイントとしてカーソルを使用しないでください。

### お知らせバナー

1. 最新のお知らせを最初に表示するには、ページ[制限]を10以下に設定し、並べ替えを`-liveDate`に設定して`GET /announcements`に電話してください。
2. バナーまたはパネルにリストを表示します。 さらに読み込むには、ページ[オフセット]を毎回ページ制限の分だけ増やします。
3. 学習者が項目を選択すると、リスト応答からIDを使用して`GET /announcements/{id}`を呼び出します。

### 完了更新

1. 最初に学習者をコースまたは学習プログラムインスタンスに登録します。 この操作では、学習者は登録されません。
2. 学習者:writeのスコープを持つ学習者トークンを使用して`POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion`を呼び出します。
3. 成功の応答の本文は空です。 応答でエラーが指定された場合は、[エンドポイント4](#endpoint-4)の手順に従います。
4. テストアカウントで、学習者の完了ステータスを確認します。

### 作業計画書のダウンロード

1. 学習者が作業計画書を実際にダウンロードしたら、そのダウンロードについて`POST /jobAid/{jobAidId}/jobAidDownloaded`に1回電話します。 ダウンロードを開始しないクリックに対して呼び出さないでください。
2. ALMからjobAidプレフィックスを含む作業計画書IDが返されるので、このIDを使用します。
3. 変更をリリースする前に、テストアカウントで呼び出しをテストします。

### 一括読み込みシーケンス（管理者）

1. 管理者ロールを持つユーザーとadmin:writeスコープを持つトークンを使用して`GET /bulkimport/cansync`を呼び出します。 結果コードがBULKIMPORT_CAN_SYNC_NOWの場合にのみ続行します。
2. 実行を開始する前に、読み込みプロセスの説明に従って、マイグレーションファイルを準備してコピーします。
3. `POST /bulkimport/startrun`を呼び出します。 結果コードBULKIMPORT_RUN_INITIATED_SUCCESSFULLYは、実行が開始されたことを意味します。
4. `GET /bulkimport/runStatus`に電話して進行状況を確認してください。 各応答のステータスを読み、後で再度チェックします。
5. 応答にエラーファイルリンクが含まれる場合は、7日以内にダウンロードしてください。

### デスクトップアプリのバージョンチェック

1. [エンドポイント15](#endpoint-15)が記述する形式で、アプリがレポートするバージョンを使用して`GET /elthor/check`に呼び出します。
2. OKの結果を読みます。 APIリファレンスには決定ルールは記述されていません。そのため、学習者のブロックやプロンプトの表示に結果を使用する前に、ALMサポートでルールを確認してください。

## 問題を解決してローンチの準備をする

公開する前にこのチェックリストを使用してください。 各項目は、その項目について説明しているセクションにリンクしています。

- [ ]アプリが承認とすべての要求にアカウントの地域ホストを使用していることを確認してください。 [認証、地域、書き込みの安全性](#authentication-regions-and-write-safety)を参照してください。
- [ ]操作に必要なスコープを持つ各ロールを承認します。 [管理者、作成者、統合のセットアップの依存関係](#admin-author-and-integration-setup-dependencies)を参照してください。
- [ ] [トラブルシューティングエラー](#troubleshoot-errors)の400件と401件のケースを含め、テストアカウントで使用する各操作をテストします。
- [ ]テスト学習者アカウントを使用して、検索フィルター、並べ替えオプション、およびページングをテストします。 次のリンクが返されないときにカーソルループが停止することを確認します。
- [ ]通知リストと詳細呼び出しをテストします。 ページ数の上限が10以下であることを確認します。
- [ ]テスト学習者を登録し、`refreshCompletion`に電話して、完了ステータスを確認します。
- [ ]最初にテストアカウントで一括インポートチェック（`GET /bulkimport/cansync`と`GET /bulkimport/runStatus`）を実行します。 管理者の承認がある場合にのみ、実稼働環境でlockaccount=trueを使用します。
- [ ]トークンを安全に保存し、ログ、URL、チケットから保護します。
- [ ] HTTP 429を遅延と再試行で処理します。 各呼び出しを、セクション内のrequest-per-minute値の範囲内に収めます。
- [ ]使用するSwaggerリンクが、アカウントで使用する地域を指していることを確認してください。

## CSV に関する FAQ

**リクエスト本文にページ制限が適用されないのはなぜですか？**
本文のページ[制限]、ページ[カーソル]、含める、並べ替えの値は、URL値によって置き換えられます。 URLに含まれていない場合は、デフォルトの10がページ制限に適用され、ソートの関連性が適用されます。 URLの値を送信します。

**refreshCompletionは学習者を登録しますか？**
掲示板で 学習者を最初に登録します。 学習者が登録されていない場合、この操作はERROR_NOT_ENROLLEDを返します。

**Cansyncチェックが成功するためにHTTP 200を返す理由を教えてください。**
成功にはHTTP 200を使用し、コードBULKIMPORT_CAN_SYNC_NOWを指定します。 成功と失敗を区別するコードを読んでください。

**API参照で一括読み込みに成功した空のオブジェクトが表示されるのはなぜですか？**
このリファレンスは、成功の応答を空のオブジェクトとしてリストします。 本文内の結果コードは、結果を示しています。

**runStatusダウンロードリンクが機能しなくなるのはなぜですか？**
ダウンロードリンクは、応答が生成されてから7日後に期限切れになります。 `GET /bulkimport/runStatus`をもう一度呼び出して、新しいリンクを取得します。

**作成者は管理者の操作を呼び出せますか？**
掲示板で 管理者操作には、管理者ロールを持つユーザーと、管理者範囲を持つトークンが必要です。 作成者は権限を上書きできません。

**検索結果のないページで次のリンクが返されるのはなぜですか？**
結果が残っていない場合でも、ページ全体に次のリンクを含めることができます。 応答に次のリンクがないか、データリストが空の場合は停止します。

**/goリンクが学習者にログインを求めるのはなぜですか？**
学習者は、リンクが開いている地域のALMアカウントにログインします。 リンクが別の地域のホストで開く場合は、学習者アカウントのホストを使用します。

**デスクトップアプリのチェックが期待値と一致しないのはなぜですか？**
APIリファレンスには、決定ルールに関する記述はありません。 信頼する前に、ALMサポートでルールを確認してください。

## その他のリソース

- Swagger APIリファレンス、米国： [learningmanager.adobe.com](https://learningmanager.adobe.com/docs/primeapi/v2/)
- Swagger APIリファレンス、EU: [learningmanagereu.adobe.com](https://learningmanagereu.adobe.com/docs/primeapi/v2/)
- Swagger APIリファレンス、APAC: [learningmanagerapac.adobe.com](https://learningmanagerapac.adobe.com/docs/primeapi/v2/)
- Swagger APIリファレンス、フランス： [learningmanagerfr.adobe.com](https://learningmanagerfr.adobe.com/docs/primeapi/v2/)
- [Learning Managerデベロッパーマニュアル](https://experienceleague.adobe.com/ja/docs/learning-manager/using/integration/developer-manual)
- 関連ガイド： ALMバッジAPIsデベロッパーガイド、ALMカタログAPIsデベロッパーガイド、およびALMユーザーAPIsデベロッパーガイド。
