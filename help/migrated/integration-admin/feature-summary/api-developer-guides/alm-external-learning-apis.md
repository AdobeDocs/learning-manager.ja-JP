---
title: Adobe Learning Manager外部学習API – デベロッパーガイド
description: Adobe Learning Manager以外で完了した学習をキャプチャし、学習者が提出物を管理できるようにします。
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: external learning
endpoint_count: 5
http_methods:
  - GET
  - POST
  - PUT
source-git-commit: d01a03e81ca961e40458be16fa0fcc6425e382dc
workflow-type: tm+mt
source-wordcount: '10794'
ht-degree: 1%
---

# Adobe Learning Manager外部学習API

**地域の要求URL:**&#x200B;このガイドの要求例では、米国の地域を使用しています。 アカウントの地域を確認し、対応する地域のリクエストURLを使用します。 これらの例は米国の地域アカウントでテストされており、他の地域で個別にテストされたわけではありません。

**このガイドのすべての操作に適用される回答と制限**

- **エラーの形式。** APIエラー応答には、HTTPステータス、英語の`title`、および詳細を含む`source.info`メッセージが含まれます。 「オブジェクトが存在しません」というエラーの場合にのみ、`code`フィールドが返されます。 状態と`title`で一致します。
- **予期しないエラーです。** 予期しないサーバー側エラーが発生すると、タイトル`Generic Error. Check your input.`のHTTP 400が返されます
- **アクセストークンが拒否されました。** 無効、期限切れ、またはスコープが不十分なアクセストークンを持つ要求は、APIに到達する前に、HTTP 401およびタイトル`Execution Error`を持つ認証サービスによって拒否されます。
- **要求が多すぎます。** APIリファレンスに示されているリクエストレートは情報ラベルです。 強制レートはAdobe Learning Managerによって設定され、アカウント、アプリケーション、ユーザーによって異なる場合があります。 独自のレートを持たないオペレーションは、各ユーザーとHTTPメソッドに対して1つのリクエスト予算を共有できます。 制限を超える要求は、上記のエラー形式に従わないHTTP 429および本文`{"message":"429 Too many requests"}`で拒否されます。 応答には、`Retry-After` （待機する秒数）、`x-rate-limit` （設定された速度）、および`x-burst` （設定されたバースト）が含まれます。 `Retry-After`を待ってから、同時実行性を低くして、より低速で再試行してください。

Adobe Learning Manager以外で完了した学習を、学習者の外部学習送信履歴に取り込みます。 これらのAPIを使用して、アカウントの提出フィールドを読み取り、外部学習エクスペリエンスをキャプチャし、学習者の提出とレビューステータスを表示します。

このガイドでは、5つの外部学習API操作について説明しています。 5つとも、ログインした学習者のアカウントでの学習者アクセスと操作を使用します。 管理上の設定とレビューの責任により、これらのエンドポイントがadmin APIになることはありません。

**開始する前に：**&#x200B;アプリケーションを登録し、必要な学習者の権限を取得します。 テストアカウントを使用して、提出を作成または更新します。 例えば、ID、UUID、名前、タイムスタンプ、URLを示し、それらをアカウントの値に置き換えます。 サンプルの値や別のフィールド設定が正常に機能することを保証するものではありません。

[地域のSwagger API参照を選択してください](#test-in-the-swagger-api-reference)。

## 目次

1. [スコープとリソースマップ](#scope-and-resource-map)
2. [クイックリファレンスとロールマトリックス](#quick-reference-and-role-matrix)
3. [管理者と統合の設定の依存関係](#admin-and-integration-setup-dependencies)
4. [認証、地域、プライバシー、書き込みの安全性](#authentication-regions-privacy-and-write-safety)
5. [規則、ページ割り付け、サポートの追加](#conventions-pagination-and-include-support)
6. [リソースフィールドと許可された値](#resource-fields-and-allowed-values)
7. [エンドポイント1: GET /externalLearningSettings](#endpoint-1)
8. [エンドポイント2: GET /externalLearnings](#endpoint-2)
9. [エンドポイント3: POST /externalLearnings](#endpoint-3)
10. [エンドポイント4: GET /externalLearnings/{id}](#endpoint-4)
11. [エンドポイント5: PUT /externalLearnings/{id}](#endpoint-5)
12. [エラーのトラブルシューティング](#troubleshoot-errors)
13. [重要な使用上の注意](#important-usage-notes)
14. [共通ワークフローの作成](#build-common-workflows)
15. [起動の準備](#prepare-for-launch)
16. [CSV に関する FAQ](#faq)
17. [その他のリソース](#17-additional-resources)

## スコープとリソースマップ

**external learning** APIファミリーは、学習者自身の提出をサポートしています。 社外ユーザーの登録や、Adobe Learning Managerを通じて行われるトレーニングの登録や進捗管理とは別に行われます。

| リソースまたはタスク | 表示される内容 | こちらでサポート |
| --- | --- | --- |
| 外部学習設定 | アカウントの有効化された状態と、コアおよびカスタム送信フィールドの定義 | 読み取り |
| 社外学習の提出 | 1人の学習者が送信したフィールド、オプションの添付ファイルURL、レビュー情報 | 保留中のリスト、作成、読み取り、更新 |
| フィールド定義 | フィールドのID、ラベル、タイプ、有効状態、必須状態、および任意のドロップダウンオプション | 設定内で読む |
| フィールド回答 | ID、オプションのタイプ、および値を含む応答 | 送信内に送信 |
| レビューアー | リンケージが使用可能な場合の、送信をレビューしたユーザー | リンケージの読み取り、個別に許可されたユーザー検索 |
| 承認、却下、または設定の変更 | アカウント管理とレビュータスク | このパブリックAPIファミリには書き込み操作がありません |

### 重要な用語

- **社外学習**&#x200B;とは、このファミリーを通じて提出された学習体験を意味します。 これは、社外ユーザーまたは社外の登録プロファイルを意味するものではありません。
- **Submission**&#x200B;は主なリソースで、JSONの種類は`externalLearning`です。 新しく作成された提出物は、レビューが保留中で、自動的に承認されていません。
- **設定**&#x200B;はJSONの種類`externalLearningSettings`を使用します。 設定リソースIDはアカウントを識別します。これは送信IDではありません。
- **コアフィールド**&#x200B;は、プラットフォームで定義された送信フィールドです。 **ユーザー設定フィールド**&#x200B;はアカウント定義フィールドです。 すべてのフィールドが有効であると想定するのではなく、勘定科目に対して戻された定義を使用します。
- **フィールドの種類**&#x200B;は、回答の値（`TEXT`や`DROPDOWN`など）を記述します。 JSON:API関連リソース型ではありません。
- **学習者コンテキスト**&#x200B;とは、自分のアクセス権を使用して、認証され、登録されている学習者を意味します。 管理者またはマネージャーの役割も持つ人は、これらの呼び出しにも学習者コンテキストトークンが必要です。

### 識別子の入手先

| 使用または表示される識別子 | 入手する | どこでそれを読むのか | 使い方 |
| --- | --- | --- | --- |
| 送信ID | `POST /externalLearnings`または`GET /externalLearnings` | 作成`data.id`またはリスト`data[].id` | `GET`または`PUT /externalLearnings/{id}`で変更せずに使用 |
| 設定/アカウントID | `GET /externalLearningSettings` | `data.id` | 返された設定を特定します。これら5つの操作にはアカウントIDパラメーターはありません。 |
| コアまたはカスタムフィールドID | `GET /externalLearningSettings` | `data.attributes.coreFields[].id`または`data.attributes.customFields[].id` | 回答の`id`として送信します。新しいUUIDは生成しないでください |
| ドロップダウンオプションID | `GET /externalLearningSettings` | 選択した定義の`options[].option_id` | そのドロップダウンの回答のラベルではなく`value`として送信します |
| 現在の学習者ユーザーID | `GET /user`、`learner:read` | `data.id` | トークンの学習者コンテキストを確認します。このコンテキストはこれらの提出のターゲティングパラメーターではありません |
| レビュー担当者のユーザーID | `GET /externalLearnings/{id}` | 返されたとき`data.relationships.reviewerUserId.data.id` | 個別に許可された`GET /users/{id}`で使用します。ユーザーの表示は引き続き適用されます |

すべてのIDを文字列として扱い、正確に保持します。 例で使用されているUUIDと数値IDはダミーの値であり、実稼働リクエストで使用するIDではありません。

## クイックリファレンスとロールマトリックス

すべてのパスは、アカウントの地域ホストに続いて&#x200B;**/primeapi/v2**&#x200B;を基準とした相対パスです。 パス名とフィールド名では大文字と小文字が区別されます。

| # | 操作 | 目的 | 学習者の権限 | 管理コンテキスト | 成功した応答 |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /externalLearningSettings` | アカウントの送信設定を読み取ります | `learner:read` | 非対応 | 200, 1つの設定リソース |
| 2 | `GET /externalLearnings` | ログインした学習者の提出物のリスト | `learner:read` | 非対応 | 200、リソース・アレイ |
| 3 | `POST /externalLearnings` | ログインした学習者の提出物の作成 | `learner:write` | 非対応 | **201が作成されました**、1件の送信 |
| 4 | `GET /externalLearnings/{id}` | 学習者自身の提出物を読む | `learner:read` | 非対応 | 200、1回提出 |
| 5 | `PUT /externalLearnings/{id}` | 学習者自身の送信待ち状態の更新 | `learner:write` | 非対応 | 200、1回提出 |

API参照には、サポートされている各操作に対する&#x200B;**15個の要求/分**&#x200B;が一覧表示されます。 この値は情報ラベルであり、強制された制限ではありません（このガイドの冒頭にあるリクエスト制限に関するメモを参照してください）。 読み取りと書き込みのトラフィックを適切に保持し、HTTP 429と`Retry-After`を尊重し、サービスから返された実際の応答を処理します。

**管理者は学習者アクセスのスーパーセットではありません。** APIリファレンスでAdminを選択するか、adminコンテキストトークンを使用しても、このファミリーは認証されません。 このタグには、公開承認、却下、削除、管理リスト、設定の更新の操作はありません。

## 管理者と統合の設定の依存関係

### アプリケーションとアカウントの準備

1. **統合管理者：** **アプリケーション**&#x200B;を開き、アプリケーションを登録して、ワークフローに必要な学習者の権限を選択します。 設定の読み取りと提出物の確認には`learner:read`が必要です。作成または更新には`learner:write`が必要です。 両方の権限を持つワークフローには、両方の権限が必要です。
2. **管理者：**&#x200B;アカウントで外部学習が使用できることを確認し、アカウントの外部学習設定を確認します。 添付ファイルフィールドやドロップダウンオプションなど、どのフィールドを有効にして必須にするかを決定します。
3. **開発者：**&#x200B;学習者トークンを使用して`GET /externalLearningSettings`を読み取ります。 返されたフィールドとオプションIDを含む、`coreFields`と`customFields`から送信フォームを作成します。
4. **学習者：**&#x200B;登録した学習者のコンテキストに基づいて、学習体験を送信してください。 複数のユーザーに共有学習者トークンを使用しないでください。
5. **マネージャーまたは指定されたレビュー担当者：**&#x200B;アカウントのレビューワークフローを通じて提出されたレビュー。 これら5つの公共事業は、その審査を実施していません。
6. **開発者：**&#x200B;送信内容を後で読み、現在の状態と利用可能なレビュー情報を表示してください。

### 構成からAPIへの依存関係マップ

| 所有者または設定 | APIへの影響 | 確認事項 |
| --- | --- | --- |
| 統合管理者：アプリケーション付与と学習者の承認 | サポートされる読み取りと書き込みにアクセス | アプリケーションの学習者の読み取り/書き込み権限とトークンの有効な学習者コンテキスト |
| 管理者：外部学習が有効な状態 | 新しく提出する場合は、この機能を有効にする必要があります | `GET /externalLearningSettings`とアカウントの外部学習設定 |
| 管理者：有効および必須フィールド | 承認済みフィールドID、必須の回答、およびupdate-arrayの完全性 | 現在の`coreFields`と`customFields`の定義 |
| 管理者：ドロップダウンオプション | 受け入れられるドロップダウン解答の値 | 現在の`options[].option_id`。ラベルは表示テキストです |
| 管理者：添付ファイルフィールド | 新しいURLを受け入れるかどうか、および作成にURLが必要かどうか | `attachments`定義の`enabled`と`mandatory`の値 |
| 学習者とレビューアー：提出ステータス | 保留中の提出物は編集できます。承認および拒否された提出物は編集できません | 送信された`attributes.status` |
| 作成者 | このファミリーのコース作成の前提条件または権限の上書きはありません | 社外学習のリクエストを修正するために、コースの公開、モジュール、成績を変更しないでください |

### UIとAPIの職責

アカウント管理はフィールド設定を決定し、学習者APIはその設定を読み取って学習者の提出物を管理します。 `PUT /externalLearningSettings`呼び出しではなく、サポートされている管理ワークフローを使用して設定を構成します。

APIトークンは、所有者がUIのマネージャーであるからといって、レビュー権限を付与しません。 同様に、作成者は提出物の所有権やレビュー状況の制限を上書きできません。 実際の学習者コンテキストと、書き込み前の現在の提出を確認します。

## 認証、地域、プライバシー、書き込みの安全性

OAuth範囲は、アプリケーションに付与されます。個人のプロファイルにリストされている役割ではありません。 アカウントに割り当てられた地域ホストを使用して、承認およびAPI要求を行います。 管理者資格情報は、学習者向けアプリケーションでは表示できません。

### Swagger APIリファレンスのテスト

| アカウント領域 | Swagger APIリファレンス | APIホスト |
| --- | --- | --- |
| 米国 | [US Swagger API参照を開く](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| EU | [EU Swagger API参照を開く](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [APAC Swagger API参照を開く](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| フランス | [France Swagger API参照を開く](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

1. アカウントの地域の参照を開きます。 **役割の選択**&#x200B;で、このファミリーの&#x200B;**学習者**&#x200B;を選択します。 ロールセレクターは、表示される参照を変更します。権限を付与したり、既存のトークンを変更したりすることはありません。
2. **許可**&#x200B;を選択し、一致するアカウントと学習者のコンテキストに対するアクセスを許可します。 権限が不十分な場合は、統合管理者にアプリケーションの権限を確認するように依頼します。
3. **外部学習**&#x200B;を展開し、操作を開きます。 権限とパラメーターの要件を確認してください。 送信を作成する前に、読み取った設定から開始します。
4. 実際のパス/クエリ値を入力します。 POSTまたはPUTの場合は、サンプルフィールドのIDと値を置き換え、アカウントの前提条件を満たした後に、JSONリクエストの本文全体をペーストします。
5. 「**Try it Out!**」を選択します。 それは本当の要求を送ります。 Inspect **リクエストURL**、生成された&#x200B;**Curl**&#x200B;の値、および応答のステータスと本文。 「URLを要求」で、アカウントに割り当てられたホストが使用されていることを確認します。
6. アクセストークン、署名情報、個人データ、および機密性の高い添付ファイルURLを、要求URL、カール、および応答から削除してから共有します。

書き込みにテストアカウントを使用します。 サンプルが解析されることを確認するためだけに運用上の変更を送信しないでください。

統合管理者は、**開発者向けリソース/テストおよび開発用アクセストークン**&#x200B;を使用して、開発アクセスを行うことができます。 トークンのテストは非公開にし、アプリケーションのデプロイされたワークフローに、サポートされているOAuthフローを使用します。

### 要求ヘッダー

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

POSTおよびPUTのJSON本体の場合、以下も送信します。

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

GET要求に&#x200B;**本文がありません**。 このファミリーの両方の突然変異はJSON本体を使用します。これらの突然変異を置き換えるクエリのみの突然変異はありません。

### プライバシーと安全な変更

- これらのAPIは、認証された登録済み学習者ワークフローに対してのみ使用できます。 1つの学習者トークンを、匿名または共有の送信フィードとして表示しないでください。
- 提出物、添付ファイル、レビューコメント、レビューアリンケージには、個人情報を含めることができます。 アクセス、ログ記録、保持を目的のワークフローに制限します。
- レビュー担当者IDは、そのユーザーのユーザープロファイルのすべてのフィールドを表示する権限ではありません。 個別に許可されたユーザーAPIの表示ルールを適用します。
- 書き込みの前に、意図する送信とフィールドを記録します。 これらの操作では、文書化された重複防止キーや条件付き更新パラメーターは提供されません。
- タイムアウトまたは不確実なエラーが発生した後、POSTを繰り返し実行する前に、学習者の提出物を確認します。 既に変更が行われた後でリソースを返すときに、エラーが発生する場合があります。
- 実質的な値が変化しない場合でも、PUTは`modifiedAt`を進めることができます。 定期的な変更禁止の書き込みを避けます。

## 規則、ページ割り付け、サポートの追加

### JSONリソースナビゲーション

| 情報 | 単一リソース | リスト |
| --- | --- | --- |
| 主なリソース | `data` | `data[]`の各メンバー |
| リソースタイプとID | `data.type`, `data.id` | `data[index].type`, `data[index].id` |
| 通常の値 | `data.attributes` | `data[index].attributes` |
| フィールドでの回答 | `data.attributes.fields[]` | 各リソースの`attributes.fields[]` |
| レビュー担当者のリンケージ | 存在する場合`data.relationships.reviewerUserId.data` | 各リソースの対応する関係（存在する場合） |
| 関連リソースは次の項目によって拡張されています： | このファミリーではサポートされていません | このファミリーではサポートされていません |
| ページネーション | 詳細/設定には適用されません | 送信リストの最上位`links.self`と`links.next` |

フィールド回答には`id`、オプションの`type`、および`value`が含まれます。 IDは、対応するアカウントフィールド定義と一致させます。 これらの解答エントリを`included`アレイ内のリソースとして扱わないでください。

Null属性またはレビューアーのリンケージは省略できます。 レビュー担当者が不在の場合、レビューが行われなかったことが単独で証明されることはありません。例えば、ユーザーのライフサイクルを変更することで、レビュー担当者の識別情報を削除できます。 使用可能なステータスとレビュータイムスタンプを使用します。

### ページ設定、並べ替え、制限

ページ割り当てを行っているのは`GET /externalLearnings`のみです。

| パラメーターまたはコントロール | 動作 |
| --- | --- |
| `page[offset]` | デフォルトは0、5000未満の非負の整数 |
| `page[limit]` | デフォルトは10、含めない場合は最大100、正の値を使用 |
| より大きな制限 | 拒否され、ページ制限エラーが表示され、自動的に縮小されない |
| 極限値0 | 数値として受け入れられますが、次のリンクは前進しません。スキャンには使用しないでください。 |
| 固定の順序 | 最終更新日が最初です。タイムスタンプが同じであれば、2番目の順序に依存しないでください。 |
| `sort`, `filter`, `ids`, `page[cursor]` | このリストではサポートされていません |
| IDバッチ制限 | 該当なし：サポートされているIDのバッチクエリがありません |
| 深度を含める | 該当なし： includeはサポートされていません |

1. `page[offset]=0&page[limit]=10`で始まり、サポートされていないクエリパラメーターはありません。
2. 最初のエントリだけでなく、`data`のすべてのエントリを読み取ります。 要求された正のページサイズを変更しないでおきます。
3. 利用可能な場合は、`links.next`に従い、承認済みの地域の発生元に進み、オフセット上限を下回ることを確認します。
4. 結果が空の場合、または継続が指定されていない場合に停止します。 最後のページ全体に対して、空の結果を返す次のリンクを指定することもできます。
5. 次のリンクが5000を指している場合でも、オフセット5000以上を要求する前に停止します。 オフセットを、発明されたカーソルまたはIDバッチで置き換えないでください。
6. 後でスキャンする場合は、新しいシーケンスを開始し、リソースタイプとIDでレコードを比較します。 提出物は、変更またはレビューされたときにリスト内で移動できるため、オフセットページングは、安定したスナップショットまたは永続的な同期チェックポイントではありません。

これらのパラメータを使用して、すべてのユーザの履歴全体をオフセット上限を超えて取得できると想定しないでください。 サポートされていないクエリキーの使用を避ける：ページ制限の検証に変更を含めます。idsクエリは、サポートされているフィルターにならずに次リンクの生成を抑制できます。

### 応答フィールドを選択

共通のレスポンスフィールドを選択することで、返される属性を減らすことができます。 権限を変更したり、別の学習者を選択したり、どの書き込みフィールドを許可するかを変更したりすることはできません。

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearnings?page[offset]=0&page[limit]=10&fields[externalLearning]=title,status,modifiedAt
Authorization: Bearer <access-token>
```

設定リソースには`fields[externalLearningSettings]`を、送信応答には`fields[externalLearning]`を使用します。 名前はカンマで区切り、リソース名とフィールド名を正確に使用します。 使用可能なリンケージが必要な場合は、選択した名前に`reviewerUserId`を含めます。 無効なリソースキーまたはフィールド名は、400フィールド選択エラーを返します。

### 操作とロールによるサポートを含める

| 操作 | 学習者は次のとおりです | Admin include | クリーンコールとサポートされている代替 |
| --- | --- | --- | --- |
| `GET /externalLearningSettings` | 非対応 | 操作はサポートされていません | includeを指定せずに設定を読み取ります。定義は属性です。 |
| `GET /externalLearnings` | 非対応 | 操作はサポートされていません | 含めずにページ分割されたリストを読み取り、各リソースを確認します。 |
| `POST /externalLearnings` | 非対応 | 操作はサポートされていません | JSONを使用して作成します。返された送信IDを詳細で使用します。 |
| `GET /externalLearnings/{id}` | 非対応 | 操作はサポートされていません | 詳細を読みます。レビューアー情報には許可されたユーザー参照を使用します。 |
| `PUT /externalLearnings/{id}` | 非対応 | 操作はサポートされていません | JSONで更新。返されたリソースを検査し、必要に応じて読み返します。 |

これらの操作でサポートされている第1レベルまたは入れ子のインクルードパスはありません。 リソースモデル内のレビュー担当者関係に、含まれるパラメータが追加されていません。 `include=reviewerUserId`を追加しても、レビューアーは展開されません。 リストで、空でないインクルードクエリを使用すると、ページ数の上限も10に減らされるので、省略します。

### クリーンアップを開始し、必要な追加情報を取得します

次の詳細リクエストの前に、作成または学習者リストから提出IDを取得します。 以下の数値IDはダミー値です。

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86002
Authorization: Bearer <access-token>
```

レビュー済み提出の省略例：

```json
{
  "data": {
    "id": "86002",
    "type": "externalLearning",
    "attributes": {
      "title": "Data visualization clinic",
      "status": "APPROVED",
      "reviewedAt": "2026-05-18T12:00:00.000Z",
      "reviewerComment": "Completion evidence accepted."
    },
    "relationships": {
      "reviewerUserId": {
        "data": {
          "id": "48201",
          "type": "user"
        }
      }
    }
  }
}
```

1. `data`からの送信を読み取ります。 `type=externalLearning`と返された送信IDを確認してください。
2. `data.attributes`の下に表示される値を読み取ります。 一般的な`model`リレーションシップを検索しません。
3. レビューアーのリンケージが存在する場合は、`data.relationships.reviewerUserId.data`を読み取ります。 その`type=user`と`id=48201`は、他の送信物ではなく、ユーザーを示しています。
4. 許可されたユーザーの詳細を取得するには、以下の個別に許可された通話を送信してください。 学習者コンテキストユーザーの読み取りには`learner:read`が必要です。承認済みの管理者参照には`admin:read`が必要です。 また、管理者による外部学習の読み取りも許可されません。

   ```http
   GET https://learningmanager.adobe.com/primeapi/v2/users/48201
   Authorization: Bearer <access-token-with-required-user-read-permission>
   ```

5. **型とIDの両方**&#x200B;でユーザーの応答を一致させ、返された属性を読み取ります。 学習者に電子メールまたはその他の非公開フィールドが表示されていると想定しないでください。
6. リンケージがない場合、またはユーザーの参照が使用できない場合は、レビュー担当者の詳細を作成せずに、提出物の使用可能ステータスとコメントを保持します。 代わりに使用する、より深い外部学習インクルードパスはありません。

フィールド回答の`value`は、シェイプ内でも可変です。テキスト値、数値、ブール値、ドロップダウンオプションID、または構造化オブジェクトを指定できます。 フィールド定義から解釈を選択し、以下のシステムフィールドの場合はフィールドIDを選択します。 これは、関連リソースの拡張ではなく、値のナビゲーションです。

## リソースフィールドと許可された値

### 社外学習の提出

| JSONロケーション | 値 | 読み取り/書き込み動作 |
| --- | --- | --- |
| `data.id` | 送信ID文字列 | creation/list/detailに返されます。PUTはbody IDではなくpath IDを対象とします。 |
| `data.type` | `externalLearning` | リクエスト本文でこのタイプを使用する |
| `attributes.title` | 送信タイトル | ID `title`の回答の読み取り専用投影です。`fields`に回答を書き込んでください |
| `attributes.submissionUrl` | 添付ファイルのURL （利用可能な場合） | 条件付き書き込み；URLルールの作成/更新が異なる |
| `attributes.fields` | 解答オブジェクトの配列 | 作成時は必須、更新時はオプション、保存されている回答を指定された配列で置き換えます |
| `attributes.creationSource` | 作成元 | 作成セット`LEARNER`；書き込み不可 |
| `attributes.status` | `PENDING`、`APPROVED`または`REJECTED` | 作成セットは保留中です。ここでレビューステータスを書き込むことはできません |
| `attributes.createdAt` | 作成タイムスタンプ | サーバに割り当てられた読み取り専用 |
| `attributes.modifiedAt` | 変更タイムスタンプ | サーバ側で維持される、読み取り専用 |
| `attributes.reviewedAt` | タイムスタンプがあれば確認 | 読み取り専用。省略できます。 |
| `attributes.reviewerComment` | レビュー担当者のコメント（利用可能な場合） | 読み取り専用。省略できます。 |
| `relationships.reviewerUserId.data` | ユーザータイプ/IDリンケージ（利用可能な場合） | 読み取り専用、拡張を含まない |

### 設定とフィールド定義

| Settings属性 | 意味 |
| --- | --- |
| `enabled` | アカウントで新しい外部学習提出を有効にするかどうかを指定します |
| `coreFields` | アカウント設定でのコアフィールド定義 |
| `customFields` | アカウント定義フィールドの定義 |
| `updatedAt` | 設定により、タイムスタンプが利用可能な場合は更新されます |

| フィールド定義キー | 統合の意味 |
| --- | --- |
| `id` | 送信回答で使用する安定したフィールドID |
| `label`, `description` | コアフィールドの場合、ローカリゼーションキー文字列（`text.externallearning.title`や`text.externallearning.title.desc`など）。これはロケールマップではありません。 カスタムフィールドの場合、フィールドを表示するためのロケールからテキストへのマップ |
| `type` | 値のタイプ。適切な入力とJSON値を選択するために使用します。 |
| `enabled` | 有効な定義のみが送信された回答を受け入れます |
| `mandatory` | フィールド配列を指定する場合は、有効な必須フィールドが必要です。添付ファイルは個別に処理されます。 |
| `editable` | 管理者が定義を設定できるかどうか。学習者が設定を変更する権限ではありません。 |
| `default` | アカウントが作成したフィールドではなく、コア/デフォルト定義を示します |
| `order` | フィールドプレゼンテーションの順序 |
| `options` | `option_id`とラベル情報を含むドロップダウンエントリ |

配列には、単純な文字列ではなく、オブジェクトが含まれます。 APIリファレンスによってこれらの配列が文字列リストとして表示される場合は、ここに示すオブジェクトのシェイプと正確なキーを使用します。

### 許可されたフィールド値

| タイプ | 送信する値 | 重要ルール |
| --- | --- | --- |
| `TEXT` | 空でない文字列 | POSTおよびPUTで、`TEXT`回答（コア`title`および`description_notes`フィールドを含む）がHTTP 400および&quot;Field &quot;で拒否されました<fieldId>次のシーケンスのいずれかが含まれている場合、&#39;は無効な値を持っています。大文字と小文字に関係なく比較されます： `<script`、`javascript:`、`--`、`/*`、`*/`、`; drop `、一重引用符または二重引用符の後にスペース、`or`、およびスペース。 これは拒否されたシーケンスの固定リストであり、一般的な衛生管理者ではありません。 わかりやすい正確な学習情報を送信 |
| `NUMBER` | 整数適合値 | 整数範囲内に収めてください。このスカラー型は構造化スコアフィールドとは異なります。 |
| `CHECKBOX` | JSON `true`または`false` | 正規化されたtrue/false文字列も受け入れられます。yes/noと1/0は同等ではありません |
| `DROPDOWN` | 選択された`option_id`文字列 | ラベルではなく、設定で返されたオプションIDを使用します |
| `TIMESTAMP` | スカラー定義用のISO 8601タイムスタンプ | ZでUTC値を使用します。システム日付フィールドでは、代わりにオブジェクトが使用されます |
| `FILE_UPLOAD` | `attributes.submissionUrl`の添付ファイルのURL | `fields`にファイルアップロードの応答を置かないでください |
| `JSON_OBJECT` | 構造化システム値 | スコア、日付、期間に使用されます。任意のカスタムオブジェクト解答ではありません。 |

解答の`type`は省略できます。 通常のフィールドに対して指定する場合は、定義と一致する必要があります。 構造化システムフィールド`score`、`date`および`duration`は、古い有効な型ラベルも受け入れますが、その値は引き続き以下のオブジェクト構造を使用します。 設定で返される現在の型を優先します。

### 構造化システムフィールド

以下は、**個々の解答エントリ**&#x200B;であり、POSTまたはPUTの全文本文ではありません。 `GET /externalLearningSettings`から各フィールドIDを取得し、そのIDが有効であることを確認し、他の必須の回答を完全な送信に含めます。

**期間**&#x200B;は`timeSpan`と`period`を使用します：

```json
{
  "id": "duration",
  "type": "JSON_OBJECT",
  "value": {
    "timeSpan": 6,
    "period": "HOURS"
  }
}
```

`timeSpan`は正の整数でなければなりません。 許可される期間の値は&#x200B;**MINUTES, HOURS, DAYS, WEEKS, MONTHS, YEARS**&#x200B;で、すべて大文字です。

**日付**&#x200B;には`start_date`と`end_date`が使用されます：

```json
{
  "id": "date",
  "type": "JSON_OBJECT",
  "value": {
    "start_date": "2026-05-15T09:00:00Z",
    "end_date": "2026-05-15T15:00:00Z"
  }
}
```

日付回答が必要であるか入力されている場合は、少なくとも1つのタイムスタンプを入力してください。 開始日は&#x200B;**1900-01-01T00:00:00Z**&#x200B;より前にすることはできません。 両方の日付を指定する場合は、startはendより前か、endと等しくなければなりません。 将来の開始日はこの日付ルールによって拒否されないため、学習ワークフローの精度チェックを適用します。 Nullの内部日付値は、タイムスタンプとして保持されるのではなく削除されます。

**スコア**&#x200B;は`max_score`と`achieved_score`を使用します：

```json
{
  "id": "score",
  "type": "JSON_OBJECT",
  "value": {
    "max_score": 100,
    "achieved_score": 88
  }
}
```

両方のスコア値を入力する場合は、整数にする必要があります。 最大スコアには負の値を指定することはできません。また、達成したスコアが最大スコアを超えることはできません。 統合で達成済みスコアを負でない値に設定します。負の達成済みスコアは、同じ負の最大値のチェックによって明示的に拒否されることはありません。

デフォルトのスコア、学習日、または期間が省略された回答に入力されることはありません。 オプションの構造化回答は空にすることができますが、記録する値がない場合はオプションの回答を省略することを推奨します。 必要な定義と値のルールは引き続き適用されます。

### 要求フィールドの幅は応答フィールドの幅より狭くなっています

送信書き込み属性として受け付けられるのは`submissionUrl`と`fields`のみです。 GETレスポンスをwriteに直接コピーしないでください。 特に、`attributes.title`、ステータス、作成元、タイムスタンプ、校閲コメント、校閲者の関係を変更として送信しないでください。

書き込み不可能な既知の値は&#x200B;**Field Unexpected**&#x200B;を返しますが、不明な属性は無視できます。 無視された属性は、サポートされている更新の証明ではありません。 作成ではIDを割り当て、PUTではパスIDを使用するという両方の書き込み例では、`data.id`を省略します。

PUTの場合、`fields`をnullまたは省略すると、既存の回答は変更されません。 指定された配列で置き換えられます。 null、省略、または空の`submissionUrl`を指定しても、既存の添付ファイルは削除されません。 このファミリにはパブリックな添付ファイルの削除操作はありません。

## エンドポイント1

**GET/externalLearningSettings**

### 目的とアクセス

フォームを提示したり、書き込みを準備したりする前に、アカウントの外部学習設定を読み取ります。 応答は、他の操作に必要な実際のフィールドID、有効/必須の値、値タイプ、およびドロップダウンオプションIDを提供します。

| 学習者 | 管理者 | 権限 | 割合 | 成功 |
| --- | --- | --- | --- | --- |
| 学習者のアカウントでサポート | 非対応 | `learner:read` | 1分あたり15件のリクエスト | 200; `externalLearningSettings`リソース |

管理者がアカウントを設定する機能では、管理者コンテキストトークンを使用してこのGETを認証することはできません。

### パラメーターと要求

| パラメーター | 場所 | 必須 | デフォルトまたは意味 |
| --- | --- | --- | --- |
| アカウントの選択なし | パス/クエリ | 適用外 | 認証された学習者コンテキストからアカウントが取得される |
| `fields[externalLearningSettings]` | クエリ | 不可 | 返されるフィールドのオプションの選択。それ以外の場合はnull以外のフィールドも使用可能 |

**ボディがありません。** クリーン要求は次のとおりです。

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearningSettings
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### 応答とフィールド検出

アカウントには、6つの既定のコアフィールドがあります： `title`、`description_notes`、`date`、`score`、`duration`、および`attachments`。 既定では`title`のみが必須であり、`title`は編集できません。 管理者は、他のコアフィールドの有効および必須の設定を変更できるため、送信を作成する前に現在の定義を読んでください。 次の省略形の&#x200B;**アカウント構成の例**&#x200B;では、`title`は必須として表示され、その他のコアフィールドはオプションとして表示されます。また、カスタムドロップダウンもオプションで表示されます。 `description_notes`コアフィールドが省略されます。 これらのフラグとUUIDの例は、汎用的なデフォルトではありません。

```json
{
  "data": {
    "id": "51001",
    "type": "externalLearningSettings",
    "attributes": {
      "enabled": true,
      "updatedAt": "2026-05-01T09:00:00.000Z",
      "coreFields": [
        {
          "id": "title",
          "label": "text.externallearning.title",
          "description": "text.externallearning.title.desc",
          "type": "TEXT",
          "enabled": true,
          "mandatory": true,
          "editable": false,
          "default": true,
          "order": 0
        },
        {
          "id": "duration",
          "label": "text.externallearning.duration",
          "description": "text.externallearning.duration.desc",
          "type": "JSON_OBJECT",
          "enabled": true,
          "mandatory": false,
          "editable": true,
          "default": true,
          "order": 1
        },
        {
          "id": "date",
          "label": "text.externallearning.date",
          "description": "text.externallearning.date.desc",
          "type": "JSON_OBJECT",
          "enabled": true,
          "mandatory": false,
          "editable": true,
          "default": true,
          "order": 2
        },
        {
          "id": "score",
          "label": "text.externallearning.score",
          "description": "text.externallearning.score.desc",
          "type": "JSON_OBJECT",
          "enabled": true,
          "mandatory": false,
          "editable": true,
          "default": true,
          "order": 3
        },
        {
          "id": "attachments",
          "label": "text.externallearning.attachments",
          "description": "text.externallearning.attachments.desc",
          "type": "FILE_UPLOAD",
          "enabled": true,
          "mandatory": false,
          "editable": true,
          "default": true,
          "order": 4
        }
      ],
      "customFields": [
        {
          "id": "11111111-2222-4333-8444-555555555555",
          "label": {
            "en_US": "Learning category"
          },
          "type": "DROPDOWN",
          "enabled": true,
          "mandatory": false,
          "editable": true,
          "default": false,
          "order": 0,
          "options": [
            {
              "option_id": "aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee"
            },
            {
              "option_id": "bbbbbbbb-cccc-4ddd-8eee-ffffffffffff"
            }
          ]
        }
      ]
    }
  }
}
```

設定/アカウント識別子として`data.id`を読み取ります。 送信された各フィールドについて、`coreFields`または`customFields`から`id`をコピーします。 サンプルドロップダウンの場合、返された`options[].option_id`を回答の`value`にコピーします。 カスタムフィールドまたはドロップダウンオプションの場合は、表示するロケールマップからラベルを解決します。 コアフィールドの場合、`label`と`description`は`text.externallearning.title`などのローカライゼーションキーであり、テキストとロケールマップは表示されません。それらをマップとして解析したり、コアフィールドの独自のテキストを表示したりしないでください。 フィールドの`id`の代わりにラベルを使用しないでください。

アカウント設定レコードが構成されていない場合でも、`enabled=false`、既定のコア定義、`customFields=[]`を使用して設定リソースを返すことができます。 `updatedAt`さんは不在の可能性があります。 デフォルトのスキーマは、作成が有効であることを示すものではありません。

### ページ割り当て、並べ替えおよび追加

設定リソースが1つあり、ページ割り当てや並べ替えのコントロールはありません。 「含める」は、学習者呼び出しではサポートされていません。管理者呼び出しでは完全にサポートされていません。 コア定義とカスタム定義は属性であり、含まれるリソースではありません。

### エラーとチェック

| 条件 | 検査への反応 | 次のチェック |
| --- | --- | --- |
| 誤った実効 | 401; `Unauthorized Access` | 統合管理者はアプリケーションの権限を確認し、開発者は学習者コンテキストを使用します。 |
| スパースフィールドキーまたは値が無効です | 400; `Incorrect field key`または`Incorrect field value` | 開発者はクエリを修正します。これはアカウントフィールド設定の変更ではありません |
| 内部要求エラー | エラータイトル/詳細（400個の内部エラーのタイトルが含まれる場合があります） | [内部エラーの手順](#troubleshoot-errors)に従ってください |

`enabled=false`応答は構成データであり、失敗したGETではありません。 新しい送信の前に、利用可能性とフィールド設定を確認するように管理者に依頼します。

## エンドポイント2

**GET /社外学習**

### 目的とアクセス

ログインした学習者の提出履歴と現在のレビューステータスを表示します。 リストを別のユーザーに対象としたり、管理アカウントのエクスポートに変換したりすることはできません。

| 学習者 | 管理者 | 権限 | 割合 | 成功 |
| --- | --- | --- | --- | --- |
| トークンのアカウントでの独自の提出 | 非対応 | `learner:read` | 1分あたり15件のリクエスト | 200; `data`アレイ |

### パラメーター

| パラメーター | 場所 | 必須 | デフォルト | 許可された使用 |
| --- | --- | --- | --- | --- |
| `page[offset]` | クエリ | 不可 | 0 | 5000未満の非負の整数 |
| `page[limit]` | クエリ | 不可 | 10 | 含めない場合は最大100、正の制限を使用 |
| `fields[externalLearning]` | クエリ | 不可 | Null以外の使用可能なフィールド | 応答フィールド名（コンマ区切り） |

サポートされているユーザーID、ステータスフィルター、IDバッチ、ソート、カーソルパラメーターはありません。 含めない：結果を展開せず、ページ制限の検証を10に下げます。

### クリーンな要求とページ割り付けの例

**ボディがありません。** クエリを追加せずに開始：

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearnings
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

小さなページを示すには：

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearnings?page[offset]=0&page[limit]=2
Authorization: Bearer <access-token>
```

USホストのみを例として使用した、短縮された2レコードページ：

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/externalLearnings?page[offset]=0&page[limit]=2",
    "next": "https://learningmanager.adobe.com/primeapi/v2/externalLearnings?page[offset]=2&page[limit]=2"
  },
  "data": [
    {
      "id": "86001",
      "type": "externalLearning",
      "attributes": {
        "title": "Project facilitation workshop",
        "creationSource": "LEARNER",
        "status": "PENDING",
        "createdAt": "2026-05-18T14:20:00.000Z",
        "modifiedAt": "2026-05-18T14:20:00.000Z",
        "fields": [
          {
            "id": "title",
            "type": "TEXT",
            "value": "Project facilitation workshop"
          }
        ]
      }
    },
    {
      "id": "86002",
      "type": "externalLearning",
      "attributes": {
        "title": "Data visualization clinic",
        "creationSource": "LEARNER",
        "status": "APPROVED",
        "createdAt": "2026-05-18T10:00:00.000Z",
        "modifiedAt": "2026-05-18T12:00:00.000Z",
        "reviewedAt": "2026-05-18T12:00:00.000Z",
        "reviewerComment": "Completion evidence accepted.",
        "fields": [
          {
            "id": "title",
            "type": "TEXT",
            "value": "Data visualization clinic"
          },
          {
            "id": "duration",
            "type": "JSON_OBJECT",
            "value": {
              "timeSpan": 2,
              "period": "HOURS"
            }
          }
        ]
      },
      "relationships": {
        "reviewerUserId": {
          "data": {
            "id": "48201",
            "type": "user"
          }
        }
      }
    }
  ]
}
```

レコードは、タイトルや作成日ではなく、変更時間に基づいて並べ替えられます。 すべての配列メンバーを読み取り、各`data[].id`を保持して詳細または更新の呼び出しを行います。 続行する場合は、アカウント独自の地域ホストを使用します。

空の結果は、次のような正常な応答となります。

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/externalLearnings?page[offset]=2&page[limit]=2"
  },
  "data": []
}
```

### ページ割り当て、並べ替えおよび追加

正の制限、繰り返しリンクのチェック、オフセット上限など、[ページ割り当て保護](#conventions-pagination-and-include-support)に従います。 次のリンクは別のレコードを保証するものではありません。 オフセット・スキャンは、永続的な増分チェックポイントではありません。

並べ替えは、最後に変更した順に行われます。 「含める」は学習者に対してサポートされていません。また、管理者操作はサポートされていません。 レビュー担当者のリンケージが存在しても、ユーザープロファイルは拡張されません。

### エラーとチェック

| 条件 | HTTP/title | 次のチェック |
| --- | --- | --- |
| 負のオフセットまたは制限 | 400；不正な要求タイトル | 開発者が数値クエリを修正する |
| 上限を超える制限 | 400; `Page limit exceeded` | デベロッパーがincludeなしで100以下を使用、unsupported includeを削除 |
| オフセット5000以上 | 400; `Page limit exceeded` | 開発者はサポートされている上限で停止します。カーソルの置き換えはありません。 |
| 整数以外のクエリ値 | 400；入力エラータイトル | 開発者が整数を提供しています |
| ロールまたはトークンへのアクセスが正しくありません | 401；認証エラー | 統合管理者は権限をチェックし、開発者は学習者コンテキストを使用します。 |
| 内部要求エラー | エラータイトル/詳細 | [トラブルシューティング](#troubleshoot-errors)に従う |

一致する結果が`data=[]`を返しません。見つからないエラーではありません。 管理者は、このエンドポイントにユーザーIDクエリを追加して、別の学習者の提出物を表示することはできません。

## エンドポイント3

**POST/社外学習**

### 目的とアクセス

認証された学習者の新しい提出物を作成します。 POSTが成功するたびに、新しいレコードが作成されます。 新しいレコードは、`PENDING`ステータスで`creationSource=LEARNER`で始まります。

| 学習者 | 管理者 | 権限 | 割合 | 成功 |
| --- | --- | --- | --- | --- |
| 独自の提出を作成 | 非対応 | `learner:write` | 1分あたり15件のリクエスト | **201が作成されました**; 1つの`externalLearning`リソース |

ワークフローが設定を読み取ったり、アップロード情報を準備したり、結果を確認したりする場合にも`learner:read`を使用します。 このファミリにはユーザIDパス/クエリーのパラメータはなく、代理管理の作成もありません。

### パラメーターとペイロード

| パラメーターまたはJSONキー | 場所 | 必須 | 意味 |
| --- | --- | --- | --- |
| `data.type` | JSON本文 | 可 | 正確な値`externalLearning` |
| `data.attributes.fields` | JSON本文 | 可 | 回答配列。有効な必須の添付ファイル以外のフィールドをすべて含みます。 |
| `data.attributes.submissionUrl` | JSON本文 | 条件 | サポートされているS3アップロードURL。添付ファイルが有効で必須の場合は、作成時に必須 |
| `fields[externalLearning]` | クエリ | 不可 | 応答フィールドをオプションで選択します。ペイロードの検証は変更されません。 |

`data.id`、学習者の関係、ステータス、タイムスタンプ、トップレベルのタイトル変更、レビュー担当者の情報は送信しないでください。 タイトルの回答を`fields`に入力します。

### 前提条件と置き換える値

1. **統合管理者：** `learner:write`と学習者コンテキストを確認し、読み取り/確認ワークフローに`learner:read`を付与します。
2. **管理者と開発者：**&#x200B;現在の設定を読み取り、`enabled=true`を確認してください。 有効/必須フィールドと添付ファイルの定義を確認します。
3. **開発者：** `GET /externalLearningSettings`からすべてのフィールドIDとドロップダウンオプションIDを取得します。 選択した例で、ダミーのUUIDと学習値を置き換えます。
4. **学習者：**&#x200B;送信された経験、日付、期間、スコア、および証拠が、各自の学習を表していることを確認してください。
5. **開発者：** POSTファイルを含める場合は、添付ファイルを送信する前に、サポートされているアップロードを完了し、ダミーのS3 URLを実際のアップロード済みファイルのURLに置き換えてください。

次のいずれかの例を選択します。これらは代替の例であり、2リクエストシーケンスではありません。 両方を送信すると、2つの提出が作成されます。

### 例A：タイトルのみの提出、添付ファイルなし

**メソッド/パス：** `POST https://learningmanager.adobe.com/primeapi/v2/externalLearnings`。

**必要なアクセス許可：** `learner:write`。

**アカウントの前提条件：** `title`定義は有効であり、添付ファイル以外の必須フィールドです。添付ファイルはオプションであるか、無効です。 これは、サンプル設定の必須フィールドの前提条件と一致します。 アカウントに追加の必須フィールドまたは必須の添付ファイルがある場合、この本文では不十分です。

**置換：**&#x200B;学習タイトル。 返された設定に対してフィールドID `title`を確認します。

```http
POST https://learningmanager.adobe.com/primeapi/v2/externalLearnings
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

貼り付け可能なJSON本文：

```json
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Project facilitation workshop"
        }
      ]
    }
  }
}
```

### 例B：フィールドと完了証拠

**メソッド/パス：** `POST https://learningmanager.adobe.com/primeapi/v2/externalLearnings`。

**必要なアクセス許可：** `learner:write`。アップロード情報および設定の読み取りにはさらに`learner:read`が必要です。

**アカウントの前提条件：**&#x200B;タイトル、期間、日付、スコア、選択したカスタムドロップダウン、および添付ファイルが有効になっています。 アカウントで設定された他のすべての必須フィールドを含めます。 この例のoptional/mandatoryフラグは、汎用的なデフォルトではありません。

**置換：** S3 URL、カスタムフィールドUUID、オプションUUID、タイトル、日付、期間、およびスコア。 フィールド/オプションUUIDは`GET /externalLearningSettings`から取得されます。添付ファイルURLは、作成されたCDNパスからではなく、完了したサポートされているアップロードから取得されます。

```http
POST https://learningmanager.adobe.com/primeapi/v2/externalLearnings
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

貼り付け可能なJSON本文：

```json
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "submissionUrl": "https://example-upload-bucket.s3.us-east-1.amazonaws.com/external-learning/33333333-4444-4555-8666-777777777777/workshop.pdf",
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Project facilitation workshop"
        },
        {
          "id": "duration",
          "type": "JSON_OBJECT",
          "value": {
            "timeSpan": 6,
            "period": "HOURS"
          }
        },
        {
          "id": "date",
          "type": "JSON_OBJECT",
          "value": {
            "start_date": "2026-05-15T09:00:00Z",
            "end_date": "2026-05-15T15:00:00Z"
          }
        },
        {
          "id": "score",
          "type": "JSON_OBJECT",
          "value": {
            "max_score": 100,
            "achieved_score": 88
          }
        },
        {
          "id": "11111111-2222-4333-8444-555555555555",
          "type": "DROPDOWN",
          "value": "aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee"
        }
      ]
    }
  }
}
```

このURLはダミーのストレージの例であり、アップロードされたファイルを特定するものではありません。 `attachments`フィールドは`submissionUrl`で表されています。`fields`に`FILE_UPLOAD`回答を入力しないでください。

### アップロードAPIのサポート

これらは、外部学習タグの下での追加操作ではなく、**その他**&#x200B;操作をサポートしています。

| 読み取りをサポート | 学習者の権限 | パラメーター | 返される情報 |
| --- | --- | --- | --- |
| `GET /uploadInfo` | `learner:read` | なし、ボディなし | キー`awsKey`、`bucket`、`key`、`region`を含むプレーンオブジェクトのアップロード情報 |
| `GET /uploadSignature` | `learner:read` | 必須のクエリ`to_sign`と`datetime`、本文なし | 標準オブジェクト`Signature`の値 |

アカウントでサポートされているアップローダーを、アップロード情報と署名要件とともに使用します。 アップロード資格情報、署名入力、署名、または重要なファイルURLを公開しないでください。 外部学習POSTでは、バイナリファイルのコンテンツではなく、アップロードされたファイルのURLと送信フィールドが送信されます。

指定する作成URLは、サポートされているS3 HTTPS URLである必要があります。 任意のwebサイト、ローカルファイルパス、または返されたCDN URLは、その作成入力の代わりにはなりません。 承認された証拠はサービスによってコンテンツの配信場所に転送されるので、返された`submissionUrl`は送信されたS3 URLと異なる場合があります。

### 回答と確認

例えば、成功例の例は&#x200B;**201件作成**&#x200B;です。

```json
{
  "data": {
    "id": "86001",
    "type": "externalLearning",
    "attributes": {
      "title": "Project facilitation workshop",
      "creationSource": "LEARNER",
      "status": "PENDING",
      "createdAt": "2026-05-18T14:20:00.000Z",
      "modifiedAt": "2026-05-18T14:20:00.000Z",
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Project facilitation workshop"
        }
      ]
    }
  }
}
```

1. 返された`data.id`と`data.type`を読み取ります。 応答によって割り当てられた送信IDを維持します。実際のレコードを検出せずにサンプルIDを入力として使用しないでください。
2. タイトルと解答の配列を確認します。 添付ファイルの送信では、返された`submissionUrl`がS3入力と等しいとみなされるのではなく、確認してください。
3. `status=PENDING`を確認します。 作成が成功しても、エビデンスが承認されたことや、他の学習成果が授与されたことを意味するわけではない。
4. 確認が必要な場合は、同じ学習者コンテキストと実際に返されたIDで`GET /externalLearnings/{id}`を読み取ります。 このリストには、送信IDも表示されます。
5. リクエストがタイムアウトするか、不確かなエラーを返す場合は、POSTを再送信する前にリストを確認してください。 結果を返す操作は、変更後に失敗する場合や、別のPOSTが重複して送信する場合があります。

API参照応答パネルは、作成用に200を一覧表示できます。この操作の&#x200B;**201作成済み**&#x200B;リソース応答を処理します。 保留中のレコードに対するレビュー担当者の関係やレビューコメントは必要ありません。 通知の配信は、作成の成功基準ではありません。

### ページ割り付け、並べ替え、含める、およびエラー

作成応答は1つのリソースであり、ページ分割されたリストではありません。 並べ替えまたは含めるコントロールはありません。 管理者の作成と管理者インクルードはサポートされていません。

| 条件 | 国民の反応 | Recovery |
| --- | --- | --- |
| データまたは必須フィールド配列がありません | 400;データ/フィールドが見つからないタイトル | 完全なJSON本文を修正 |
| 無効な機能 | 403; `ERROR_NO_PERMISSION` | 管理者が外部学習が有効な状態を確認 |
| フィールドまたは回答が存在しない/無効/無効です | 400; `ERROR_BAD_REQUEST` （フィールドの詳細） | 設定を更新し、ID、必要な回答、および値を修正します |
| 添付ファイルURLが許可されていないか無効です | 400; `ERROR_BAD_REQUEST` （URLの詳細） | 添付ファイルの設定と実際のS3アップロードURLを確認する |
| 読み取り専用ペイロード値 | 400; `Field Unexpected` | 応答専用の変更を削除 |
| トークンの役割/アクセスが正しくありません | 401；認証エラー | 学習者のコンテキストと権限の確認 |
| 転送、内部、または復元の失敗 | エラーの詳細。内部エラーは400です | 作成を繰り返す前に既存の状態を確認する |

[エラーのトラブルシューティング](#troubleshoot-errors)の順序に従った所有者固有の手順を使用してください。

## エンドポイント4

**GET /externalLearnings/{id}**

### 目的とアクセス

利用可能なフィールドやレビュー情報など、認証された学習者自身が提出した内容を読みます。 これを使用して、書き込みを確認したり、1つの送信のステータスを表示したりします。

| 学習者 | 管理者 | 権限 | 割合 | 成功 |
| --- | --- | --- | --- | --- |
| トークンのアカウントでの自身の提出 | 非対応 | `learner:read` | 1分あたり15件のリクエスト | 200; 1つの`externalLearning`リソース |

### パラメーターと要求

| パラメーター | 場所 | 必須 | 意味 |
| --- | --- | --- | --- |
| `id` | パス | 可 | POSTまたは学習者リストから返された提出ID |
| `fields[externalLearning]` | クエリ | 不可 | オプションの応答フィールドの選択 |

**ボディがありません。** ダミーのIDを、同じ学習者コンテキストの`POST /externalLearnings`または`GET /externalLearnings`から取得した実際のIDに置き換えます。

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86002
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

approved-submissionの省略例：

```json
{
  "data": {
    "id": "86002",
    "type": "externalLearning",
    "attributes": {
      "title": "Data visualization clinic",
      "creationSource": "LEARNER",
      "status": "APPROVED",
      "createdAt": "2026-05-18T10:00:00.000Z",
      "modifiedAt": "2026-05-18T12:00:00.000Z",
      "reviewedAt": "2026-05-18T12:00:00.000Z",
      "reviewerComment": "Completion evidence accepted.",
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Data visualization clinic"
        },
        {
          "id": "duration",
          "type": "JSON_OBJECT",
          "value": {
            "timeSpan": 2,
            "period": "HOURS"
          }
        }
      ]
    },
    "relationships": {
      "reviewerUserId": {
        "data": {
          "id": "48201",
          "type": "user"
        }
      }
    }
  }
}
```

### 回答を読む

- `data.id`と`data.type`が送信を識別します。
- `data.attributes.fields`には解答エントリが含まれています。 各エントリをフィールドIDで設定に一致させ、定義/システムフィールドルールを使用してエントリの`value`を解釈します。
- `reviewedAt`、`reviewerComment`、および`relationships.reviewerUserId`は省略できます。 彼らの不在は、普遍的な無審査の保証ではありません。
- レビュー担当者のリンケージが存在する場合、その`type=user`とIDを承認された`GET /users/{id}`で使用できます。 [clean-callのチュートリアル](#conventions-pagination-and-include-support)を参照してください。このエンドポイントでは、含まれているユーザープロファイルは返されません。

### ページ割り付け、並べ替え、含める、およびエラー

これは単一リソースの読み取りで、ページ割り付けや並べ替えは行われません。 含めるパスとネストされた含めるパスは、学習者ではサポートされていません。また、管理者操作はサポートされていません。

不足している、外部の、または数値ではない送信IDは、`code=OBJECT_DOESNT_EXIST`およびタイトル&#x200B;**オブジェクトが存在しない**&#x200B;の&#x200B;**400**&#x200B;を返します。 この応答は、空の成功した詳細応答ではありません。 これに対して、学習者リストでは空の配列が正常に返される場合があります。

| 条件 | 検査への反応 | 次のチェック |
| --- | --- | --- |
| 学習者が提出できません | 400; `OBJECT_DOESNT_EXIST` | リストから独自の送信IDを再検出し、トークン/アカウントコンテキストを保持します。 |
| 間違った役割/アクセス | 401；認証エラー | 統合管理者は権限をチェックし、開発者は学習者コンテキストを使用します。 |
| 無効な選択フィールド | 400;フィールド選択タイトル | 応答フィールドクエリを修正する |
| 内部エラー | エラータイトル/詳細 | [エラーのトラブルシューティング](#troubleshoot-errors)に従う |

管理者は、別の学習者のアカウントからコピーしたIDまたは送信を入力して、この読み取りを承認することはできません。

## エンドポイント5

**PUT/externalLearnings/{id}**

### 目的とアクセス

学習者自身の保留提出を更新します。 このオペレーションではPUTが使用されますが、省略された書き込み属性は変更されません。 指定された`fields`配列は、保存されているすべての回答を置き換えます。編集されたエントリのみを結合するものではありません。

| 学習者 | 管理者 | 権限 | 割合 | 成功 |
| --- | --- | --- | --- | --- |
| 独自の保留中の提出 | 非対応 | `learner:write` | 1分あたり15件のリクエスト | 200; `externalLearning`リソースを更新しました |

承認および却下された提出物は、この操作では編集できません。 アカウントで新しい外部学習の提出が無効になっている場合、既存の保留中の提出は編集可能なままにすることができます。 所有権とフィールド/値のチェックは引き続き適用されます。

### パラメーターとペイロード

| パラメーターまたはJSONキー | 場所 | 必須 | 意味 |
| --- | --- | --- | --- |
| `id` | パス | 可 | POSTまたは学習者のリスト/詳細から取得した自身の提出ID |
| `data.type` | JSON本文 | 可 | `externalLearning` |
| `data.attributes.fields` | JSON本文 | 不可 | 指定した場合は、必須フィールドが有効になっている完全な置換応答アレイ |
| `data.attributes.submissionUrl` | JSON本文 | 不可 | 添付ファイルの置き換えのためにサポートされている新しいS3 URL。実際に返されたCDN URLは置き換えられません。 |
| `fields[externalLearning]` | クエリ | 不可 | オプションの応答フィールドの選択 |

リクエストは&#x200B;**JSON-body PUT**&#x200B;であり、クエリのみの呼び出しやPATCHではありません。 `data.id`を含めない：パスはターゲットを識別し、本文IDは等価性チェックまたは同時性チェックとして使用されません。

### 前提条件と置き換える値

1. **統合管理者：** `learner:write`と学習者のコンテキスト、および準備と確認のための`learner:read`を確認してください。
2. **開発者：** POSTまたは`GET /externalLearnings`から実際の送信IDを取得し、同じ学習者コンテキストで詳細を読みます。
3. **学習者と開発者：** `status=PENDING`を確認してください。 ID 86002の承認済みサンプルは読み取り専用の例です。更新例では、ダミーのペンディングID 86001が対象になります。
4. **管理者と開発者：**&#x200B;現在のフィールド定義を確認してください。 解答を置き換える場合は、有効な必須フィールドをすべて含め、保存する必要があるすべてのオプションの解答を保持します。
5. **開発者：**&#x200B;すべてのサンプルID/UUIDおよび値を置き換えます。 新しい添付ファイルの場合は、実際に完了したS3アップロードを使用し、添付ファイルが新しいURLを受け入れることを確認します。

### 例A：解答の配列を置き換え、添付ファイルを保持する

**メソッド/パス：** `PUT https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86001`。

**必要なアクセス許可：** `learner:write`。

**前提条件：**&#x200B;実際のターゲットは学習者が所有し、保留中です。 リストされた5つの回答定義がすべて有効になります。本文には、有効なすべての必須フィールドが含まれます。 ダミーのドロップダウンフィールドとオプションIDは、`GET /externalLearningSettings`の値に置き換える必要があります。

**置換：**&#x200B;作成/リストからのパス送信ID、設定からのドロップダウンUUID、および学習値。 `submissionUrl`を省略すると、保存されている添付ファイルは変更されません。

```http
PUT https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86001
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

貼り付け可能なJSON本文：

```json
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Project facilitation workshop - completed"
        },
        {
          "id": "duration",
          "type": "JSON_OBJECT",
          "value": {
            "timeSpan": 6,
            "period": "HOURS"
          }
        },
        {
          "id": "date",
          "type": "JSON_OBJECT",
          "value": {
            "start_date": "2026-05-15T09:00:00Z",
            "end_date": "2026-05-15T15:00:00Z"
          }
        },
        {
          "id": "score",
          "type": "JSON_OBJECT",
          "value": {
            "max_score": 100,
            "achieved_score": 92
          }
        },
        {
          "id": "11111111-2222-4333-8444-555555555555",
          "type": "DROPDOWN",
          "value": "aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee"
        }
      ]
    }
  }
}
```

タイトルまたはその他のフィールドが必須の場合は、この本文をスコアエントリのみに減らさないでください。 指定された置き換えアレイから省略されたオプションの解答は、自動的には保持されません。

### 例B：添付ファイルのみを置換する

**メソッド/パス：** `PUT https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86001`。

**必要なアクセス許可：** `learner:write`。設定/アップロード読み取りは`learner:read`を必要とします。

**前提条件：**&#x200B;独自の保留中のターゲットおよびサポートされている完了したS3アップロード。添付ファイルは新しいURLを受け入れます。 解答の配列が指定されていないため、既存の解答は変更されません。

**置換：**&#x200B;作成/リストのパスIDとダミーのURLを、実際にアップロードされたS3 URLに置き換えます。

```http
PUT https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86001
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

貼り付け可能なJSON本文：

```json
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "submissionUrl": "https://example-upload-bucket.s3.us-east-1.amazonaws.com/external-learning/88888888-9999-4aaa-8bbb-cccccccccccc/workshop-updated.pdf"
    }
  }
}
```

この例のURLは、実際のアップロードではありません。 CDN URLを編集したり、別のCDN URLを返したりして、添付ファイルを変更しないでください。認識されたCDN入力は、置換では無視されます。 URLがnull、見つからない、または空の場合も、添付ファイルはクリアされません。

### 回答と確認

例えば、Aの&#x200B;**200 OK**&#x200B;リソースの例：

```json
{
  "data": {
    "id": "86001",
    "type": "externalLearning",
    "attributes": {
      "title": "Project facilitation workshop - completed",
      "creationSource": "LEARNER",
      "status": "PENDING",
      "createdAt": "2026-05-18T14:20:00.000Z",
      "modifiedAt": "2026-05-18T14:30:00.000Z",
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Project facilitation workshop - completed"
        },
        {
          "id": "duration",
          "type": "JSON_OBJECT",
          "value": {
            "timeSpan": 6,
            "period": "HOURS"
          }
        },
        {
          "id": "date",
          "type": "JSON_OBJECT",
          "value": {
            "start_date": "2026-05-15T09:00:00Z",
            "end_date": "2026-05-15T15:00:00Z"
          }
        },
        {
          "id": "score",
          "type": "JSON_OBJECT",
          "value": {
            "max_score": 100,
            "achieved_score": 92
          }
        },
        {
          "id": "11111111-2222-4333-8444-555555555555",
          "type": "DROPDOWN",
          "value": "aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee"
        }
      ]
    }
  }
}
```

1. `data.id`が目的のパスターゲットであり、`data.type=externalLearning`であることを確認してください。
2. 返された解答の配列と、意図した完全な置き換えを比較します。 `title`の回答と読み取り専用のタイトル投影でタイトルを確認してください。
3. 添付ファイルの置き換えについては、返された`submissionUrl`と許可された証拠の表示/ダウンロードワークフローを確認してください。 送信されたS3 URLではなく、コンテンツ配信URLを使用できます。
4. 確認が必要な場合は、同じ学習者コンテキストで`GET /externalLearnings/{id}`を読み取ります。 空の更新プログラムまたは変更された`modifiedAt`のみを、無視された属性が変更された証拠として扱わないでください。
5. 不確かな書き込みを再試行する前に、レコードを検査してください。 ステータスの更新メカニズムとして繰り返しPUTリクエストを使用しないでください。GETを使用します。

### ページ割り付け、並べ替え、含める、およびエラー

応答は1つのリソースで、ページ割り当て、並べ替え、包含は行われません。 管理者の更新と管理インクルードはサポートされていません。

| 条件 | HTTP/public detail | Recovery |
| --- | --- | --- |
| 機能が有効になっているときに数値ターゲットがありません | 404; `ERROR_NOT_FOUND` | 独自のターゲットIDとアカウントのコンテキストを再検出する |
| 別の所有者 | 403; `ERROR_NO_PERMISSION` | 正しい学習者コンテキストを使用します。ユーザーIDクエリは追加しないでください。 |
| 既に承認/拒否 | 409; `ERROR_UPDATE_CONFLICT` | ステータスを読み取り、レビュー/新しい提出ワークフローを使用します。他の編集は行いません。 |
| 有効な保留ターゲットのない無効な機能 | 403; `ERROR_NO_PERMISSION` | 管理者は有効な状態を確認し、開発者は実際のターゲットを確認 |
| 回答の配列が不完全または無効です | 400; `ERROR_BAD_REQUEST` | 設定を更新し、意図したとおりの置換を送信します |
| 新しいURLが許可されていないか無効です | 400; `ERROR_BAD_REQUEST` | 添付ファイルの確認とS3アップロードの完了 |
| 読み取り専用の値または不正なボディ | 400、ペイロードのタイトル/詳細 | JSONを修正します。完全なGETリソースをコピーしないでください。 |
| 間違った役割/アクセス | 401；認証エラー | 学習者のコンテキストと権限の確認 |
| 内部/再読み込みエラー | エラーの詳細 | 変更を繰り返す前のInspectのステート |

検証では、最初に以前に失敗した前提条件を報告できます。ターゲットが利用できない無効なアカウント要求は、有効なアカウント要求と同じ見つからないチェックに到達することは保証されていません。 [エラーのトラブルシューティング](#troubleshoot-errors)の順序に従って手順を実行します。

## エラーのトラブルシューティング

**HTTPステータス**&#x200B;を最初に読み取り、次に使用可能な`code`、`errorId`、`title`、および`source.info`を読み取ります。 このファミリに単一の`meta.error`構造を想定しないでください。 すべてのエラーにコードとerrorIdの両方が含まれているわけではありません。

競合に対する応答の省略形は次のようになります。

```json
{
  "errorId": "ERROR_UPDATE_CONFLICT",
  "title": "An internal error occurred",
  "source": {
    "info": "Submission cannot be updated as it is already APPROVED"
  }
}
```

一般的なタイトルよりも、特定のerrorIdと情報の方が便利な場合があります。 以下の表に、**順番**&#x200B;のトラブルシューティング手順を示します。 `<fieldId>`、`<type>`、`<submissionId>`などのメッセージプレースホルダを、実際の応答で報告された値に置き換えます。

**UI所有権：**&#x200B;統合管理者は、**アプリケーション**&#x200B;でのアプリケーションのアクセス許可と承認の設定を所有しています。 管理者はアカウントの外部学習フィールドの設定を所有します。 マネージャー/指定されたレビュー担当者がレビューの決定を担当します。 作成者は、コース設定の変更によるトークン形式、フィールド応答JSON、所有権、レビューロックを修正しません。 UIの変更が適用されない場合、開発者はリクエストを修正します。設定の回避策は作成しないでください。

### 認証と役割のエラー

| 応答または条件 | 注文したトラブルシューティング手順 |
| --- | --- |
| 401; `Unauthorized Access`、無効な有効な役割、またはトークンアクセスエラー | &#x200B;1. **開発者：**&#x200B;地域のホストとベアラーの承認を確認してください。管理者のコンテキストではなく、サインインした学習者のトークンを使用してください。<br>2。 **統合管理者：**&#x200B;アプリケーションの学習者の読み取り/書き込み権限、および承認されたアカウント/ユーザーコンテキストを確認してください。 正しくない形式または期限切れのトークンは、作成者/管理者機能設定ではなく、OAuthで修正する必要があります。<br>3。 **開発者：**&#x200B;正しい学習者認証を使用して、必要な読み取りまたは書き込みを再試行してください。認証の修正としてAPI参照セレクターを変更しないでください。 |

無効なトークンの場合は、サポートされているOAuth更新/再承認ワークフローを使用します。 クライアントシークレットの送信や、トークンの更新を公開学習者インターフェイスに対して行わないでください。また、サポート例に含めないでください。

### 要求本文、パラメータ、および応答フィールド

| 公称または条件 | 注文したトラブルシューティング手順 |
| --- | --- |
| 400; `Data object missing` | &#x200B;1. **開発者：**&#x200B;最上位の`data`オブジェクトを追加し、正確な`type=externalLearning`をJSON本文に追加します。<br>2。 **開発者：**&#x200B;完全なPOST/PUTの例と比較してください。 エンベロープを修正する管理者UIまたは作成者UIが設定されていません。<br>3 **開発者：**&#x200B;テストアカウントで修正された本文を再送信し、返されたリソースを検査してください。 |
| 400; `Field Missing`、作成時に`source.info=fields` | &#x200B;1. **開発者：** NULLでない`data.attributes.fields`配列<br>2を指定してください。 **管理者と開発者：**&#x200B;有効な必須フィールド定義の確認が有効になっています。配列は、これらのアカウント要件も満たしている必要があります。 不足しているJSONメンバーを補うために必須の設定を削除しないでください。<br>3。 **開発者：**&#x200B;作成本文全体を送信し、201応答で回答を確認します。 |
| 400; `Field Unexpected` | &#x200B;1. **開発者：**&#x200B;状態、タイムスタンプ、`attributes.title`、レビュー担当者の関係など、応答専用の既知の変更を削除します。フィールドとsubmissionUrlのみが書き込み属性になります。<br>2。 **開発者：**&#x200B;コピーされたGETリソースではなく、書き込み例を使用してください。 管理者/作成者UIのアクセス許可がないため、これらのメンバーはここで書き込み可能になります。<br>3。 **開発者：**&#x200B;再試行して、サポートされる予定の変更を確認してください。 |
| 400; `Field Type incorrect` | &#x200B;1. **開発者：**&#x200B;名前付き属性のJSON型を確認してください。フィールドは配列で、submissionUrlは文字列です。<br>2 **管理者と開発者：**&#x200B;解答値については、アカウントのフィールド定義と比較してください。UIを変更しないと、配列/文字列のエンベロープの不一致が修正されます。<br>3。 **開発者：**&#x200B;正しく入力された値を送信し、結果のフィールド配列を確認します。 |
| 400; `Allowed fields`または無効な本文/属性形式のタイトル | &#x200B;1. **開発者：**&#x200B;完全なデータ/型/属性の図形を復元し、許可された書き込み属性のみを使用します。<br>2 **開発者：**&#x200B;参照の応答モデルだけでなく、有効なJSONと実際の本文を確認してください。 管理者/作成者UIの変更は、形式の正しくないJSONには適用されません。<br>3。 **開発者：**&#x200B;実際のアカウント値を使用して、適切なPOSTまたはPUTの例を再送信してください。 |
| 400; `Incorrect field key` | &#x200B;1. **開発者：**&#x200B;実際の応答の種類には`fields[externalLearning]`または`fields[externalLearningSettings]`を使用してください。<br>2。 **開発者：**&#x200B;クエリキーを修正してください。これは、管理UIのアカウントのフィールド定義を変更する要求ではありません。<br>3。 **開発者：**&#x200B;まずフィールド選択なしで再試行し、修正した選択を追加してください。 |
| 400; `Incorrect field value` （応答の選択） | &#x200B;1. **開発者：**&#x200B;タイトル、状態、レビュー担当者ユーザーIDなど、リソースの属性またはリレーションシップ名を正確に使用してください。<br>2。 **開発者：**&#x200B;カスタム応答IDとは別の応答を選択します。管理者/作成者フィールドの構成は、応答フィールドクエリのスペルが間違っている場合の修正ではありません。<br>3 **開発者：**&#x200B;呼び出しのクリーンを再試行してから、クエリを修正してください。 |
| 400；負/整数以外のページ割り付けまたは一般的な数値入力エラー | &#x200B;1. **開発者：**&#x200B;整数を使用してください。オフセットは負ではなく、制限は正でなければなりません。<br>2。 **開発者：**&#x200B;サポートされていないクエリキーを削除します。 管理者/作成者UIの変更で、数値クエリ構文が修正されません。<br>3。 **開発者：**&#x200B;オフセット0または制限10を再試行してから、通常どおり進んでください。 |
| 制限が大きすぎるため400; `Page limit exceeded` | &#x200B;1. **開発者：**&#x200B;インクルードなしで100以下を使用してください。サポートされていないインクルードを削除してください。 空でないインクルードクエリの上限は10.<br>2です。 **開発者：**&#x200B;アカウントや作成者の設定を変更せずに、ページサイズを修正してください。<br>3。 **開発者：**&#x200B;有効な正の制限でページシーケンスを再度開始してください。 |
| 400; `Page limit exceeded` （オフセット5000以上） | &#x200B;1. **開発者：**&#x200B;上限の前に停止します。上限を超える次のリンクに従わないでください。<br>2。 **開発者：**&#x200B;制限をバイパスするためにIDバッチまたはカーソルを導入しないでください。 管理者/作成者UIの上書きはこのエンドポイントの一部ではありません。<br>3。 **開発者：**&#x200B;重複または繰り返しリンク保護を使用して、スキャンを最初のページから後で再開します。 |
| 400; `Unsupported Media Types` | &#x200B;1. **Developer:** JSON API Acceptヘッダーを送信し、POST/PUTの場合は、このガイドに示されているJSON Content-Typeを送信します。<br>2 **開発者：**&#x200B;実際の要求ヘッダーと本文を確認してください。 管理者/作成者UIの設定で、形式の正しくないメディア要求が変更されません。<br>3。 **開発者：**&#x200B;サポートされているメソッドまたはパスを修正したヘッダーで再試行してください。 |
| 400; `Method Not Supported` | &#x200B;1. **開発者：**&#x200B;エンドポイントマトリックスでメソッドを使用してください。送信の更新はPATCHではなくPUTです。<br>2。 **開発者：**&#x200B;これらのパスにreview、delete、settings-writeメソッドを追加しないでください。 UIの役割を変更しても、見つからないパブリック操作が作成されません。<br>3。 **開発者：**&#x200B;サポートされている要求をやり直してください。 |

不明な属性は、拒否するのではなく無視することもできます。 成功した応答は、文書化されていないフィールドが変更されたことを示すものではありません。サポートされている結果フィールドを読んでください。

### ターゲット、所有権、レビューの状態、可用性

| 応答とメッセージ | 注文したトラブルシューティング手順 |
| --- | --- |
| GETの詳細： 400; `code=OBJECT_DOESNT_EXIST`、タイトル`Object doesn't exist` | &#x200B;1. **開発者：** POSTまたは学習者リストから独自の送信IDを取得します。IDを推測したり、別の学習者IDを使用したりしないでください。<br>2。 **管理者/学習者：**&#x200B;対象のアカウントと学習者のコンテキストを確認してください。 管理者UIアクセスは、この学習者専用APIの可視性を上書きしません。<br>3。 **開発者：**&#x200B;同じ権限を持つ学習者の下で再試行してください。データを作成せずに、利用できないレコードを処理します。 |
| PUT: 404; `ERROR_NOT_FOUND`; ID &#39;の外部学習が送信されました<submissionId>&#39;が見つかりません | &#x200B;1. **開発者：**&#x200B;学習者リストから数値の送信IDを再検出し、地域/アカウントのコンテキストを確認してください。<br>2 **管理者/学習者：**&#x200B;目的の学習者を確認し、記録します。管理者トークンを代替の対象リーダーとして扱わないでください。<br>3。 **開発者：**&#x200B;既存の保留レコードのみを更新します。 この機能が無効になっている場合、以前の可用性チェックでは別の障害が発生する可能性があります。 |
| PUT: 403; `ERROR_NO_PERMISSION`；送信は指定されたユーザーに属していません | &#x200B;1. **開発者：**&#x200B;所有者を越えた要求を停止し、どの学習者のトークンが使用されているかを確認してください。<br>2 **管理者/統合管理者：**&#x200B;意図するユーザー/アカウントの承認を確認してください。作成者の設定も管理者コンテキストAPIの許可も、ここで別の学習者が行った編集を承認しません。<br>3 **開発者：**&#x200B;追加されたユーザーIDクエリではなく、承認された自分のレコードワークフローを使用します。 |
| PUT: 409; `ERROR_UPDATE_CONFLICT`；既に承認または却下されているため、提出物を更新できません | &#x200B;1. **開発者：**&#x200B;現在の状態を読み取り、同じ編集の再試行を停止します。<br>2。 **マネージャー/指定されたレビュー担当者：**&#x200B;記録されたレビューの決定を確認してください。 管理者/作成者権限の切り替えなしでは、閉じたレコードをこのPUTで編集できます。<br>3。 **学習者：**&#x200B;新しい学習記録が必要で、アカウントの作成が有効になっている場合は、適切な新規提出ワークフローを使用してください。レビュー状態を上書きしないでください。 |
| 更新プログラムを作成するか無効にします： 403; `ERROR_NO_PERMISSION`。外部学習機能はこのアカウントでは有効になっていません | &#x200B;1. **開発者：**&#x200B;設定を読み取り、更新については、意図された自分のレコードを読み取るか、識別します。<br>2。 **管理者：**&#x200B;外部学習が有効な状態と、対象のアカウントを確認してください。 統合の許可または作成者のコース設定で、無効な機能が有効になっていません。<br>3。 **開発者：**&#x200B;有効な場合にのみ作成します。既存の独自の保留レコードは更新の対象となることができますが、これは所有権、レビュー状況、またはフィールドチェックの一般的なバイパスではありません。 |

### フィールド定義と通常の値

これらのビジネスフィールドエラーは、**400**&#x200B;と`errorId=ERROR_BAD_REQUEST`を使用し、`source.info`の詳細メッセージを使用します。

| メッセージ | 注文したトラブルシューティング手順 |
| --- | --- |
| 必須フィールドがありません： <fieldIds> | &#x200B;1. **開発者：**&#x200B;設定を読み取り、レポートされたすべての有効な必須の添付ファイル以外のフィールドを含めます。<br>2。 **管理者：**&#x200B;必須/有効のフィールド構成を確認してください。 PUT時に、置換する項目に、変更された項目だけでなく、必要な回答が含まれていることを確認してください。<br>3。 **開発者：**&#x200B;目的のフィールド配列をすべて再送信し、返された回答を確認してください。 |
| ID &#39;のフィールド<fieldId>&#39;はアカウント設定で定義されていません | &#x200B;1. **開発者：**&#x200B;推測された古いIDを、coreFields/customFieldsで返されたIDに置き換えます。<br>2。 **管理者：**&#x200B;アカウントに設定されているフィールドの定義を確認します。要求にUUIDを作成しないでください。<br>3。 **開発者：**&#x200B;現在のIDと正しい値の形で再試行してください。 |
| フィールド&#39;<fieldId>&#39;は有効になっていません | &#x200B;1. **開発者：**&#x200B;目的のアカウント構成が変更されない限り、無効になっている応答を要求から削除してください。<br>2 **管理者：**&#x200B;そのフィールドの有効な状態を確認してください。有効にするのは意図的なポリシー決定であり、書式設定の回避策ではありません。<br>3。 **開発者：**&#x200B;設定を更新し、適切な完全な配列を再送信してください。 |
| フィールド&#39;<fieldId>&#39;型が一致しません： &#39;が必要です<type>&#39; | &#x200B;1. **開発者：**&#x200B;返された定義の型を使用するか、解答の型を省略してください。値を正しく入力してください。<br>2。 **管理者：**&#x200B;構成されたフィールドの種類と目的のフォームコントロールを確認してください。 作成者は、コースコンテンツを公開することでこれを変更することはできません。<br>3。 **開発者：**&#x200B;正しい定義/値で再試行してください。システムスコア/日付/期間には、引き続きオブジェクトの図形が必要です。 |
| フィールド&#39;<fieldId>&#39;に無効な値があります | &#x200B;1. **開発者/学習者：**&#x200B;有効な値を指定してください。必須の回答をNULLにすることはできません。`TEXT`回答には、[許可されたフィールド値](#allowed-field-values).<br>に一覧表示されている拒否されたシーケンスを含めることはできません。 **管理者：**&#x200B;定義の種類、有効な状態、および必須の状態を確認してください。 無関係なUI設定を使用してアクセス許可またはコンテンツチェックを上書きしないでください。<br>3。 **開発者：**&#x200B;修正された値を送信し、応答で確認してください。 |
| フィールド&#39;<fieldId>&#39;値は整数範囲内の数値でなければなりません | &#x200B;1. **開発者：**&#x200B;整数の範囲内で整数互換のスカラーを送信します。オブジェクトまたは解析できない小数/文字列形式の値ではありません。<br>2。 **管理者：**&#x200B;目的の定義が、構造化スコアフィールドではなくスカラーNUMBERであることを確認してください。<br>3。 **開発者：**&#x200B;修正された数値回答で再試行してください。 |
| フィールド&#39;<fieldId>&#39;値はブール値(true/false)でなければなりません | &#x200B;1. **開発者：** JSONをtrueまたはfalseで送信します。yes/noまたは1/0を使用しないでください。<br>2。 **管理者：**&#x200B;フィールドがCHECKBOXであり、統合で正しいコントロールが使用されていることを確認してください。<br>3。 **開発者：**&#x200B;ブール値の確認を再試行してください。 |
| フィールド&#39;<fieldId>&#39;値は有効なオプションではありません | &#x200B;1. **開発者：**&#x200B;そのフィールドの表示ラベルではなく、オプションから現在のoption_idを送信します。<br>2 **管理者：**&#x200B;構成されたドロップダウンとそのオプションIDを確認します。開発者は、オプションの変更後に設定を更新します。<br>3 **開発者：**&#x200B;選択したフィールドのオプションIDを使用して再試行してください。 |
| フィールド&#39;<fieldId>&#39;値は有効なISO 8601 UTCタイムスタンプである必要があります | &#x200B;1. **開発者：**&#x200B;有効なUTC ISO 8601タイムスタンプとZを送信します。詳細メッセージには、タイムスタンプの例が含まれています。<br>2。 **管理者：**&#x200B;目的のスカラーTIMESTAMP定義を確認してください。 システム日付フィールドの場合、開発者は代わりに日付オブジェクトを使用します。 無効なタイムスタンプ文字列を修復するUI変更はありません。<br>3。 **開発者：**&#x200B;正しい形式の値を再試行し、読み取り直してください。 |
| フィールド&#39;<fieldId>&#39;にはサポートされていない型があります | &#x200B;1. **開発者：**&#x200B;サポートされている定義/値の組み合わせを使用してください。JSON_OBJECTは構造化システムフィールド用であり、任意のカスタムオブジェクトではありません。<br>2。 **管理者：**&#x200B;フィールドの構成された種類を確認してください。クライアントで無効または互換性のない定義を再解釈しないでください。<br>3。 **開発者：**&#x200B;設定を更新し、サポートされている回答図形を送信します。 |

### スコア、日付、および期間のエラー

これらのエラーは、**400 ERROR_BAD_REQUEST**&#x200B;も使用します。 オプションの構造化回答が空の場合、デフォルトの学習値は作成されません。

| メッセージまたは条件 | 注文したトラブルシューティング手順 |
| --- | --- |
| scoreフィールドには、数値max_scoreとachieved_scoreが含まれている必要があります | &#x200B;1. **開発者：**&#x200B;入力されたキーの両方を含むスコアオブジェクトを送信します。回答が省略可能で不明な場合は、代わりに省略します。<br>2。 **管理者：**&#x200B;スコアが有効で必須かどうかを確認してください。 社外学習のスコアに割り当てられる作成者のグレーディング設定はありません。<br>3。 **開発者：**&#x200B;完全なスコアを再試行し、保存されている値を確認してください。 |
| scoreフィールドmax_scoreおよびachieved_scoreは整数である必要があります | &#x200B;1. **開発者：**&#x200B;分数や数値以外の文字列ではなく、整数値を使用してください。<br>2。 **管理者：**&#x200B;構造化されたスコアの定義を確認します。数値JSONを修復するUI設定はありません。<br>3。 **開発者：**&#x200B;有効な整数で再試行してください。 |
| max_scoreは負の値にできません | &#x200B;1. **開発者/学習者：**&#x200B;最大スコアを負でない整数に修正し、学習データが正確であることを確認してください。<br>2。 **管理者：**&#x200B;関係のないコース成績ではなく、スコアフィールドの要件を確認してください。<br>3。 **開発者：**&#x200B;修正されたスコアを送信します。統合でも達成したスコアを負のままにします。 |
| achieved_scoreはmax_scoreを超えることはできません | &#x200B;1. **開発者/学習者：**&#x200B;実際の結果に基づいて、達成点または最大スコアを修正してください。<br>2。 **管理者：**&#x200B;スコアの定義を確認してください。権限の変更は数値の修正ではありません。<br>3。 **開発者：**&#x200B;再試行して、両方のスコア値を確認してください。 |
| dateフィールド値は、start_dateまたはend_dateの少なくとも1つを指定したJSONオブジェクトである必要があります | &#x200B;1. **開発者：**&#x200B;このガイドに示されている日付オブジェクトを使用し、必須または入力の場合は有効なstart_dateまたはend_dateを含めてください。完全なエラーテキストには、オブジェクトの例も含まれます。<br>2。 **管理者：**&#x200B;確認日の有効化/必須の構成。 この値を提供する作成者モジュール設定はありません。<br>3。 **開発者：**&#x200B;正しい形式の日付エントリを再試行してください。 |
| フィールド&#39;start_date&#39;または&#39;end_date&#39;の値は、有効なISO 8601 UTCタイムスタンプである必要があります | &#x200B;1. **開発者：**&#x200B;日付オブジェクト内の名前付きタイムスタンプ文字列を修正します。<br>2。 **管理者：**&#x200B;日付フィールドの要件を確認してください。無効なタイムスタンプ文字列を有効にするUIの変更はありません。<br>3。 **開発者：**&#x200B;フィールド[].valueで有効なUTC値を再試行し、日付ナビゲーションを確認してください。 |
| start_dateはend_dateより前または等しくなければなりません | &#x200B;1. **開発者/学習者：**&#x200B;実際の学習体験を反映するように、時系列で修正してください。<br>2。 **管理者：**&#x200B;日付の定義を確認してください。取り消された日付の作成者または権限の上書きはありません。<br>3。 **開発者：**&#x200B;再試行して、返された両方の日付を確認してください。 |
| start_dateを1900-01-01T00:00:00Zより前にすることはできません | &#x200B;1. **開発者/学習者：**&#x200B;無効な履歴値を正しいサポートされている開始日に修正してください。<br>2。 **管理者：**&#x200B;日付の要件を確認してください。検証をバイパスするためだけに日付を作成しないでください。<br>3。 **開発者：**&#x200B;修正されたサポートされている値を送信します。 |
| durationフィールド値は、timeSpanとperiodの両方が指定されたJSONオブジェクトである必要があります | &#x200B;1. **開発者：**&#x200B;期間オブジェクト全体を指定してください。メッセージ全体には、timeSpan/periodの例が含まれています。<br>2。 **管理者：**&#x200B;期間の確認有効/必須の構成です。 この外部回答に入力できる作成者のコース期間の設定はありません。<br>3。 **開発者：**&#x200B;両方の値で再試行し、結果を確認してください。 |
| duration timeSpanは正の整数にする必要があります | &#x200B;1. **開発者/学習者：**&#x200B;正確な正の整数期間を提供します。0値、負の値、小数は使用しないでください。<br>2。 **管理者：**&#x200B;目的の期間の定義を確認してください。UIを設定しないと、無効な数値が修復されます。<br>3。 **開発者：**&#x200B;再試行して、期間の値を読み取ってください。 |
| 期間は、分、時間、日、週、月、年のいずれか（大文字と小文字を区別）でなければなりません | &#x200B;1. **開発者：**&#x200B;すべて大文字の値のいずれかを使用してください。<br>2。 **開発者：**&#x200B;正しい要求の書式です。文字の大文字小文字に関して、管理者/作成者UIの変更は必要ありません。<br>3 **開発者：**&#x200B;完了した期間オブジェクトを再試行してください。 |

### 添付ファイルのエラー

別の前提条件が以前に失敗しない限り、これらのエラーは&#x200B;**400 ERROR_BAD_REQUEST**&#x200B;を使用します。

| メッセージまたは条件 | 注文したトラブルシューティング手順 |
| --- | --- |
| submissionUrlは必須です | &#x200B;1. **開発者：**&#x200B;サポートされているアップロードを完了し、作成時に実際のS3 URLを含めてください。<br>2。 **管理者：**&#x200B;添付ファイルのレビューが有効または必須の構成です。 意図されている場合にのみポリシーを変更し、必要な証拠をスキップしないでください。<br>3。 **開発者：**&#x200B;作成ボディ全体を再試行し、返された添付ファイルのURLを確認してください。 |
| 添付ファイルフィールドが無効な場合、submissionUrlは受け入れられません | &#x200B;1. **開発者：**&#x200B;添付ファイルが許可されていない場合は、要求から新しいURLを削除してください。<br>2。 **管理者：**&#x200B;目的の添付ファイルが有効な状態を確認します。 付与または作成者の設定では、この設定がバイパスされません。<br>3。 **開発者：**&#x200B;設定を更新し、適切な要求を再送信してください。 |
| submissionUrlは有効なS3 URLである必要があります | &#x200B;1. **開発者：**&#x200B;ローカルパス、任意のサイト、またはCDNの例のURLではなく、完成したサポートされているS3 HTTPSアップロードURLを使用してください。<br>2。 **統合管理者/開発者：**&#x200B;学習者の読み取り権限で、サポートしているアップロード情報/署名呼び出しを確認します。管理者は、添付ファイルが承認されているかどうかを確認します。 UI設定を行わないと、正しくない形式のURLが修正されます。<br>3。 **開発者：**&#x200B;実際のアップロードされたファイルのURLを使用して再試行し、結果を確認してください。 |
| フィールド&#39;<fieldId>型FILE_UPLOADの&#39;は、フィールドではなくsubmissionUrlとして指定する必要があります | &#x200B;1. **開発者：**&#x200B;添付ファイル処理をattributes.submissionUrlに移動し、FILE_UPLOAD応答を削除します。<br>2 **管理者：**&#x200B;添付ファイルの構成を確認します。ファイルの内容がテキストであるかのような値の種類は変更しないでください。<br>3。 **開発者：**&#x200B;正しい形状の本文を送信します。 |
| S3から送信をダウンロードできなかったか、送信をCDNにアップロードできませんでした | &#x200B;1. **開発者：**&#x200B;実際にサポートされているアップロードが存在し、URLが変更されていないことを確認してください。診断例から秘密を削除してください。<br>2。 **統合管理者/開発者：**&#x200B;アップロードワークフローの承認を確認してください。管理者が添付ファイルの構成を確認します。 転送/サービスエラーは、作成者のコース設定では修正されません。<br>3。 **開発者：**&#x200B;作成をやり直す前に、既存の提出物をInspectしてください。墨消しされたリクエストの詳細で、永続的な転送エラーをエスカレーションしてください。 |

PUT上の認識された既存のCDN URLは、エラーなしで無視できます。 成功ステータスのみではなく、返されたストアドURLから添付ファイルの置換を確認します。

### 内部の障害および不確実な結果

1. **開発者：** Inspectのステータス、errorId/コード、タイトル、および墨消しsource.info。 一部の内部エラーまたはリソースリターンエラーは、**内部エラーが発生しました**&#x200B;で400を使用しています。400をJSON形式の間違いとみなさないでください。
2. **開発者：**&#x200B;学習者のリストや詳細を読み、突然変異を繰り返す前に意図した変更が行われたかどうかを確認します。 ターゲットIDと意図した値を使用可能な状態に維持します。
3. **統合管理者：**&#x200B;アプリケーション認証がまだ有効であることを確認してください。 **管理者：**&#x200B;目的のアカウントと構成を確認してください。 役割と作成者のどちらも、関連のない設定を変更してサービスエラーを非表示にしないでください。
4. **開発者/サポート：**&#x200B;失敗が一時的な場合に、遅延を制限して適切な読み取りを再試行してください。 メソッド/パス、HTTPステータス、関連するエラーフィールド、および墨消しされた設定/IDを使用して、永続的なエラーをエスカレートします。 トークン、シークレット、署名値、重要な証拠URL、内部診断は含めないでください。

## 重要な使用上の注意

- **保留中は承認されていません。** POSTが保留中のレコードを作成します。 作成に成功しても、証明書がアップロードされても、レビューは完了しません。
- **学習者の自分の記録のみがここに表示されます。** このファミリには、サポートされているユーザIDフィルタまたは管理リスト/作成/更新ルートがありません。
- **PUTは、リソースを完全に置き換えるものではありません。** 省略された書き込み属性は変更されませんが、指定されたフィールド配列は保存された応答の配列を置き換えます。 この配列内のオプションの回答を省略すると、自動的に元の回答に結合されません。
- **削除/クリア操作はありません。** Null、存在しない、または空のsubmissionUrlは、添付ファイルを削除しません。返されたCDN URLは、新しい添付ファイルの入力ではありません。
- **読み取り専用フィールドは読み取り専用のままです。** タイトルをattributes.titleではなく、フィールド回答として送信します。 ステータス、作成ソース、タイムスタンプ、レビューアー情報は、これらの書き込みでは編集できません。
- **パスIDはPUTを制御します。** ボディIDは、同一性の証明、重複の防止、同時実行のチェックではありません。 省略します。
- **機能を無効にしても、既存の保留中のレコードは閉じません。** 所有されている保留中の提出は、更新の対象のままにすることができます。 無効にした場合、これらの編集のコアフィールドの検証は、保存されているコアの上書きがアクティブなままであると想定するのではなく、デフォルトのコア定義に従います。フィールドの検証が表示されている保存された設定と異なる場合は、管理者と必要なコアの回答を確認してください。
- **指定された値が入力されていません。** スコア、期間、学習日を省略した場合、デフォルトの達成日や完了日になることはありません。 サーバーが作成/変更したタイムスタンプは、送信された学習日とは別のものです。
- **不在は存在しない証明ではありません。** 無効な属性とレビューアーのリンケージは省略できます。ユーザーライフサイクルの変更により、レビューステータスを消去せずに識別レビュー情報を削除できます。
- **ページ割り付けは変更フィードではありません。** 変更されたレコードはオフセットページ間で移動できます。ここでは、サポートされているカーソル、変更された以降のクエリ、永続的なチェックポイント、または削除ストリームがありません。
- **次のリンクは保証ではありません。** 空白のページになったり、オフセットの上限を超える場合があります。 確実なページトラバーサルには、正の制限、原点チェック、繰り返しリンクガードが必要です。
- **無視された入力に依存しません。** 不明な属性やサポートされていないクエリキーは、機能を追加する方法ではありません。 サポートされていない「含める」はリストの制限に影響し、「 id 」は、サポートされているバッチを選択せずに次リンクの生成に影響する場合があります。
- **提出された内容は、個別の学習記録です。** このファミリーが、学習者をトレーニングに登録したり、コースの進捗状況を更新したり、副作用としてALM賞を発行すると仮定しないでください。

## 共通ワークフローの作成

### 設定に基づく提出フォームの作成

1. 目的のワークフローに対する学習者の読み書き権限を取得します。
2. GET /externalLearningSettingsを読み取ります。 作成を行う前に、有効な状態を確認してください。新しい提出が無効になっても、既存の独自のレコードを表示できます。
3. 返されたラベル、値の種類、順序、および必須の値を使用して、有効なコア/カスタムフィールドを表示します。 ブール値にはチェックボックスを使用し、ドロップダウン値には実際のオプションIDを使用します。
4. 添付ファイルの入力を通常の回答とは分離してください。 添付ファイルフィールドでアップロードを許可するか要求するかを指定します。
5. フィールドIDとオプションIDは、フォームで応答から保持します。 構成の変更後に古いフォームを送信する前に、定義を更新してください。
6. 許可された属性のみを送信し、返された送信ID/ステータスを表示します。 フォームに読み取り専用のレビューフィールドまたはタイムスタンプフィールドを送信しないでください。

### 証拠を添えて学習を提出する

1. 認証された学習者が、学習と証拠に属していることを確認します。
2. 学習者の読み取りアクセス権を使用して、現在のフィールド/添付ファイルの要件を読み取ります。
3. アップロード情報と署名要件を使用して、サポートされているアップロードを完了します。 アップロード資格情報と機密性の高いURLを非公開にします。
4. 実際のS3 URLと必要な回答の配列全体をPOST/externalLearningsに添えて送信します。
5. ハンドル201が作成され、data.idが保持されます。 返された保留中のステータスと使用可能な保存済み添付ファイルの情報を表示します。
6. レビューステータスについては、後でレコードを読んでください。 電子メール、ファイルのアップロード、HTTPの成功のみから承認を推測しないでください。

### 保留中の提出を修正する

1. 作成または学習者リストから独自の提出IDを検出します。
2. 編集する前に、その現在の詳細を読み、保留中のステータスを確認します。 学習者のフォームが開いている間、レビュー担当者はステータスを変更できます。
3. 設定を更新します。 オプションの解答を保持し、意図した解答の配列を作成します。
4. その配列、証拠を置き換える場合は新しくサポートされたS3 URL、またはその両方を含むPUTを送信します。 変更を加えない属性は省略します。
5. 返されたレコードを意図した値と比較します。 同じ編集を再試行するのではなく、現在のレビュー状態を読み取って409を処理します。
6. 承認または拒否されたレコードの場合、適切な新しい提出/レビューワークフローを使用します。これらのAPIでは、このワークフローを再度開くことはできません。

### 学習者の提出履歴の更新

1. GET /externalLearningsをオフセット0で開始します。正の制限があり、スキャン全体で同じ学習者/アカウントコンテキストを使用します。
2. すべてのデータメンバーを処理し、型とIDを使用してレコードを比較します。 modifiedAtは、サポートされている変更後以降のフィルターではなく、返される情報として扱います。
3. 承認された地域の出所とオフセット5000の下のリンクのみを次のリンクに進んでください。 結果が空の場合または継続が存在しない場合は停止します。
4. 学習者の履歴が変更されている間、重複したレコード、移動したレコードおよび繰り返しリンクが使用されないようにします。
5. 後で開始すると、最初のページから更新されます。 オフセットまたは発明されたカーソルを永続的な同期位置として保存しないでください。

## 起動の準備

| Check | 所有者 | 確認 |
| --- | --- | --- |
| 地域のアカウントと学習者のコンテキスト | 統合管理者/開発者 | 承認とリクエストでは、割り当てられたホストと対象の学習者が使用されます |
| 必要なOAuth権限 | 統合管理者 | 読み取りは学習者:readを使用し、書き込みは学習者:writeを使用します。結合ワークフローには両方が含まれます |
| アカウントとフィールドの設定 | 管理者/開発者 | 読み取られた設定には、現在の有効/必須フィールドと実フィールド/オプションIDが表示されます。 |
| ボディシェイプを書き出す | 開発者 | data/type/attributesエンベロープ、fields/submissionUrlのみ、コピーされた読み取り専用値または本文IDなし |
| 学習価値の精度 | 学習者/開発者 | 有効な日付/期間/スコアおよび真実の学習情報。既定は作成されません。 |
| 証拠の流れ | 開発者/管理者 | 実際に完了したサポートされているアップロードURLと適切な添付ファイル設定 |
| 結果の作成/更新 | 開発者 | POSTの場合はハンドル201、PUTの場合はハンドル200、実際のID/フィールド/ステータスの確認 |
| 所有権とレビューのロック | 開発者/レビューアー | 所有者が異なる編集や承認/拒否された編集は、権限の回避策なしで処理されます |
| ページ割り付けと含める | 開発者 | 正の制限、オフセット上限、空/繰り返しリンク処理。サポートされていない含める/フィルタ/ID/カーソルキーはありません。 |
| プライバシーと回復 | 開発者/統合管理者 | ログ/例に秘密または重要な証拠のURLがありません。再試行の前に不確実な書き込みがチェックされます |

テストアカウントを使用して、担当者の作成、保留中の更新、フィールドの検証、添付ファイルの処理、レビューステートの動作を行います。 メソッド/パス、HTTPステータス、関連するパブリックエラーフィールド、および目的のアクションを含む、墨消しされたサポートレコードを準備します。 アプリケーションのアクションの証拠を、無記名式のトークンや個人の証拠とは別に保管してください。

## CSV に関する FAQ

**管理者トークンを使用して、すべての外部学習送信を読み取ることができますか？**
掲示板で このファミリーの5つの操作はすべて学習者のみの操作で、認証された学習者のアカウント/提出が対象となります。 管理上の設定とレビューの責任は、これらのパブリックエンドポイントとは別のものです。

**社外学習は社外登録プロファイルと同じですか？**
掲示板で このファミリーは、社外学習の提出物を記録します。 社外ユーザー登録プロファイルを作成したり、登録ワークフローを実行したりすることはありません。

**参照パネルに200が表示されている場合、create return 201が返されるのはなぜですか？**
POST/externalLearningsの返されたexternalLearningリソースを使用して、**201が作成**&#x200B;されました。 data.idを保持し、そのリソースからのステータス/回答を確認します。

**PATCH処理はありますか？**
掲示板で 更新プログラムでPUT /externalLearnings/{id}が使用されています。 省略された属性は保持され、指定されたフィールド配列は保存された解答を置き換えます。

**フィールド配列で変更されたスコアのみを送信できますか？**
その配列が完全な意図されたストアド応答セットでもあり、有効な必須フィールドを満たしている場合のみ。 置換した配列は、以前のレコードから変更されていない回答を結合しません。

**attributes.title、status、またはreviewerCommentを変更できますか？**
掲示板で フィールド内でタイトルの回答を変更します。 レビューステータス/コメント、作成ソース、タイムスタンプは、これらの変更によって読み取り専用になります。

**却下された提出物を編集したり、承認された提出物を再度開いたりすることはできますか？**
このPUTではできません。 承認および却下された提出物は、学習者の編集ではロックされます。 新しいレコードが必要な場合は、適切な新しい提出/レビューワークフローを使用します。

**有効にしても保留中の更新プログラムが機能する理由がfalseです。**
既存の保留中のレコードには、更新の実施要件の例外があります。 新しい作成はブロックされたままになり、所有権、フィールド検証、レビューステートの制限は引き続き適用されます。

**CDN URLまたはS3 URLを送信する必要がありますか？**
証拠を使用して作成する場合は、サポートされている実際のS3アップロードURLを使用します。 PUT時に添付ファイルを置き換える場合は、新しくサポートされたS3 URLを使用します。 PUT上で認識された返されたCDN URLは、保存された添付ファイルを置き換えるものではなく、そのために無視されます。

**添付ファイルを削除する方法**
サポートされている添付ファイルの削除操作はありません。 submissionUrlが見つからないか、NULLであるか、または空の場合、このURLはクリアされません。

**カスタムフィールドおよびドロップダウンオプションIDはどこで取得できますか？**
GET /externalLearningSettingsを読み取ります。 フィールドIDはcoreFields/customFieldsにあり、ドロップダウンのオプションIDはoptions[].option_idにあります。 ラベルおよびクライアントで生成されたUUIDは代用できません。

**include=reviewerUserIdや、より深いレビュー担当者のパスを使用できますか？**
掲示板で これら5つの操作でサポートされるインクルードパスはありません。 使用可能なレビューアーのリンケージを読み取り、個別に許可されたGET /users/{id}を使用します。型とIDが一致し、ユーザーの可視性が考慮されます。

**レビュー担当者が不在の場合、レコードがレビューされなかったことを意味しますか？**
必ずしもそうではありません。 ユーザーライフサイクルの変更後を含め、リンケージおよびその他の無効な値を省略できます。 IDを作成するのではなく、使用可能なステータスとレビュータイムスタンプを使用します。

**次の同期のためにカーソルまたはオフセットを保存できますか？**
サポートされているカーソルがここには存在せず、オフセット・ページは永続的なチェックポイントではありません。 新しいスキャンを開始し、正の制限、オフセット上限、複製/繰り返しリンク保護を使用します。

**400単位でJSONの形式が正しくないことを意味しますか？**
掲示板で 実際のタイトル、code/errorIdおよびsource.infoをInspectします。 内部エラーや結果を返すエラーの中には400を使用するものがあり、リソースを返す前に突然変異が完了した可能性があります。 POSTを再試行する前に状態を確認してください。

## &#x200B;17. その他のリソース

- [米国、EU、またはAPAC Swagger API参照を選択してください](#test-in-the-swagger-api-reference)。
- [Adobe Learning Managerデベロッパーマニュアル](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual)。
- [Adobe Learning Managerユーザーガイド](https://experienceleague.adobe.com/en/docs/learning-manager/using/user-guide)。

アカウントに割り当てられたホストの地域参照を使用します。 「役割」を選択すると、アプリケーションの権限ではなく、APIビューが変更されます。 トークンや個人データを共有リクエストのURL、Curl、応答例から排除します。
