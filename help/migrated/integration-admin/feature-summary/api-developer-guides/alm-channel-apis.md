---
title: Adobe Learning Manager Channel API – デベロッパーガイド
description: キュレートされたビデオ、チャネルサブスクリプション、学習者のディスカッションをアプリケーションに取り込むことができます。
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: channel
guide_version: v3
endpoint_count: 12
http_methods:
  - GET
  - POST
  - DELETE
source-git-commit: 84528e55d88f3f8f69b4aa1bfe46d792fb261a08
workflow-type: tm+mt
source-wordcount: '11693'
ht-degree: 2%
---

# Adobe Learning Manager Channel API

**地域の要求URL:**&#x200B;このガイドの要求例では、米国の地域を使用しています。 アカウントの地域を確認し、対応する地域のリクエストURLを使用します。 これらの例は米国の地域アカウントでテストされており、他の地域で個別にテストされたわけではありません。

**このガイドのすべての操作に適用される回答と制限**

- **エラーの形式。** APIエラー応答には、HTTPステータス、英語の`title`、および詳細を含む`source.info`メッセージが含まれます。 「オブジェクトが存在しません」というエラーの場合にのみ、`code`フィールドが返されます。 状態と`title`で一致します。
- **予期しないエラーです。** 予期しないサーバー側エラーが発生すると、タイトル`Generic Error. Check your input.`のHTTP 400が返されます
- **アクセストークンが拒否されました。** 無効、期限切れ、またはスコープが不十分なアクセストークンを持つ要求は、APIに到達する前に、HTTP 401およびタイトル`Execution Error`を持つ認証サービスによって拒否されます。
- **要求が多すぎます。** APIリファレンスに示されているリクエストレートは情報ラベルです。 強制レートはAdobe Learning Managerによって設定され、アカウント、アプリケーション、ユーザーによって異なる場合があります。 独自のレートを持たないオペレーションは、各ユーザーとHTTPメソッドに対して1つのリクエスト予算を共有できます。 制限を超える要求は、上記のエラー形式に従わないHTTP 429および本文`{"message":"429 Too many requests"}`で拒否されます。 応答には、`Retry-After` （待機する秒数）、`x-rate-limit` （設定された速度）、および`x-burst` （設定されたバースト）が含まれます。 `Retry-After`を待ってから、同時実行性を低くして、より低速で再試行してください。

組織の厳選されたビデオコンテンツを、独自の学習者エクスペリエンスに取り込むことができます。 チャンネルAPIを使用して、利用可能なチャンネルと録画の一覧表示、ログインした学習者のサブスクリプションやいいね！の管理、ディスカッションの表示、ビデオビューの録画を行うことができます。

このガイドでは、12のチャネルAPI操作について説明しています。 これらはすべて学習者操作です。 管理者は、Adobe Learning Managerインターフェイスでチャンネルを設定します。adminトークンを使用しても、これらのエンドポイントにはアクセスできません。

**始める前に：**&#x200B;必要な学習者の権限でアプリケーションを登録してください。 すべてのサンプル識別子を自分のアカウントの値に置き換え、学習者データを使用する前に、テストアカウントでサブスクリプション、コメント、「いいね！」をテストし、トラッキングを確認します。

[アカウント地域のSwagger API参照を開きます](#test-in-the-swagger-api-reference)。

## 目次

1. [スコープとリソースマップ](#scope-and-resource-map)
2. [クイックリファレンスとロールマトリックス](#quick-reference-and-role-matrix)
3. [管理者、作成者、統合の設定の依存関係](#admin-author-and-integration-setup-dependencies)
4. [認証、地域、プライバシー、書き込みの安全性](#authentication-regions-privacy-and-write-safety)
5. [規約、ペイロード名、ページ割り当て、制限](#conventions-payload-families-pagination-and-limits)
6. [リソースフィールドとリレーションシップリファレンス](#resource-field-and-relationship-reference)
7. [エンドポイント1: GET /channels](#endpoint-1)
8. [エンドポイント2: GET /channels/liked](#endpoint-2)
9. [エンドポイント3: GET /channels/viewed](#endpoint-3)
10. [エンドポイント4: GET /channels/{id}/comments](#endpoint-4)
11. [エンドポイント5: POST /channels/{id}/comments](#endpoint-5)
12. [エンドポイント6: GET /channels/{id}/postStats](#endpoint-6)
13. [エンドポイント7: GET /channels/{id}/recordings](#endpoint-7)
14. [エンドポイント8: POST /channels/{id}/subscription](#endpoint-8)
15. [エンドポイント9: DELETE /channels/{id}/subscription](#endpoint-9)
16. [エンドポイント10: POST /channels/{id}/upvote](#endpoint-10)
17. [エンドポイント11: DELETE /channels/{id}/upvote](#endpoint-11)
18. [エンドポイント12: POST /channels/{id}/view](#endpoint-12)
19. [エラーのトラブルシューティング](#troubleshoot-errors)
20. [重要な使用上の注意](#important-usage-notes)
21. [共通ワークフローの作成](#build-common-workflows)
22. [問題を解決してローンチの準備をする](#resolve-issues-and-prepare-for-launch)
23. [CSV に関する FAQ](#faq)
24. [その他のリソース](#additional-resources)

クリーンな呼び出し、正確なJSONキー、および連続した関連リソースの読み取りについては、[Read related information without include](#read-related-information-without-include)を参照してください。

## スコープとリソースマップ

チャンネルを使用すると、企業向けのWebページやConfluence Cloudページから、ビデオベースの非公式学習コンテンツをAdobe Learning Managerに取り込むことができます。 これらのAPIは、ログインした学習者のブラウジングとエンゲージメントのエクスペリエンスに役立ちます。 チャネル定義の作成、編集、同期化、非表示、削除は行いません。

| リソースまたはワークフロー | 操作 | アプリケーションが受信または変更する内容 |
| --- | --- | --- |
| 使用可能なチャネル | GET/チャンネル | チャネルメタデータ、サブスクリプション状態、アクティビティ数、および自動的に提供される記録リソース |
| チャンネル録画 | GET /channels/{id}/recordings | ビデオメタデータと再生URLのページ |
| 学習者が気に入った | GET /channels/liked;POST/DELETE/channels/{id}/upvote | お客様からいいね！されたIDを投稿します。お客様にいいIDを追加または削除します。 |
| 学習者ビュー | GET /channels/viewed; POST /channels/{id}/view | 発信者の表示タイムスタンプを投稿し、表示イベントを送信します。 |
| ビデオディスカッション | GET/POST /channels/{id}/comments | コメントの最初のページを読むか、コメントを追加する |
| ビデオの統計情報 | GET /channels/{id}/postStats | 「いいね！」、「表示」、「コメント」の数と、呼び出し元が指定した「いいね！」状態 |
| チャネルサブスクリプション | POST/DELETE /channels/{id}/subscription | 発信者の登録または登録解除 |

### 重要な用語

- **チャネル：**&#x200B;管理者が構成したビデオのコレクションです。 パブリックリソースの種類は`channel`です。
- **ビデオのメタデータ（`channelRecording`として表される）を記録しています：**。 レコーディングリソースID、ソースレコーディングリソースID、ソーシャル投稿IDは異なる識別子です。
- **掲示板と投稿：**&#x200B;チャンネルビデオに関連付けられたディスカッション識別子。 コメント、統計、「いいね！」、ビューをリクエストする場合に、その記録に返された掲示板と投稿を使用します。
- **コメント：** `channelComment`として表されたディスカッションエントリです。 コメントIDは投稿IDではありません。
- **サブスクリプション：**&#x200B;発信者がチャネルをフォローすることを選択します。 登録やチャネル構成の変更ではありません。
- **学習者コンテキスト：**&#x200B;アクセストークンの有効なコンテキストです。 インターフェイスで管理者または作成者の役割を保持しても、管理者トークンは学習者トークンに変わりません。

## クイックリファレンスとロールマトリックス

以下のすべてのパスは、お客様のアカウントの地域ホストに`/primeapi/v2`が続く相対パスです。 名前とパスでは大文字と小文字が区別されます。 OAuth範囲は、アカウントの役割ではなく、アプリケーションの付与です。

| # | 操作 | 学習者の範囲 | 管理者の利用対象 | 成功 | リクエストの本文 |
| --- | --- | --- | --- | --- | --- |
| 1 | GET/チャンネル | 学習者:read | 非対応 | 200 | ボディなし |
| 2 | GET /channels/liked | 学習者:read | 非対応 | 200 | ボディなし |
| 3 | GET /channels/viewed | 学習者:read | 非対応 | 200 | ボディなし |
| 4 | GET /channels/{id}/comments | 学習者:read | 非対応 | 200 | ボディなし |
| 5 | POST /channels/{id}/comments | 学習者:write | 非対応 | 201 | トップレベルのテキストを含むフラットJSON |
| 6 | GET /channels/{id}/postStats | 学習者:read | 非対応 | 200 | ボディなし |
| 7 | GET /channels/{id}/recordings | 学習者:read | 非対応 | 200 | ボディなし |
| 8 | POST /channels/{id}/subscription | 学習者:write | 非対応 | 200 | ボディなし |
| 9 | DELETE /channels/{id}/subscription | 学習者:write | 非対応 | 200 | ボディなし |
| 10 | POST /channels/{id}/賛成票 | 学習者:write | 非対応 | 200 | ボディなし |
| 11 | DELETE /channels/{id}/賛成票 | 学習者:write | 非対応 | 200 | ボディなし |
| 12 | POST /channels/{id}/view | 学習者:write | 非対応 | 200 | ボディなし |

APIリファレンスでは、各学習者操作に対する&#x200B;**15件のリクエスト/分**&#x200B;の割合が表示されます。 この値は情報ラベルであり、強制された制限ではありません（このガイドの冒頭にあるリクエスト制限に関するメモを参照してください）。 これらのサポートされていない管理操作に適用できる管理料金はありません。

### 覚えておくべき規則にアクセスする

- 6つのGET操作には`learner:read`を使用し、エンゲージメントを変化させる6つの操作には`learner:write`を使用します。 書き込みと確認のワークフローには、確認リクエストのための読み取りアクセスも必要です。
- サブスクリプション、「いいね！」および表示済み投稿のリストは、現在の電話の相手を指します。 ターゲット`userId`パラメーターを指定しないと、これらの操作は別の学習者に対して機能します。
- 管理者トークンは、学習者トークンのスーパーセットではありません。 チャネル管理には管理者インターフェイスを使用し、これらのAPIには学習者コンテキストトークンを使用します。
- チャンネルパスIDは、ビデオに一致する`boardId`と`postId`を置き換えるものではありません。 同じチャンネル/録音ワークフローから3つすべてを取得します。
- このファミリにはPATCH操作がありません。 JSON本文を受け入れるのは、コメントの作成のみです。

## 管理者、作成者、統合の設定の依存関係

### チャンネルの有効化と準備

**管理者**&#x200B;がチャネル構成を所有しています。

1. 管理者インターフェイスで、**チャネル設定**&#x200B;を選択し、チャネル機能を有効にします。
2. [**チャネル**]タブで、[**チャネルの追加**]を選択します。 チャネルの名前と説明を入力し、**Webページ**&#x200B;または&#x200B;**Confluenceページ**&#x200B;を選択して、ソースURLを入力します。
3. Confluence Cloudコンテンツの場合は、[チャネルの作成](https://experienceleague.adobe.com/ja/docs/learning-manager/using/admin/create-channels)で説明されているソース認証の設定を完了します。 APIの例や共有ログからソース認証の詳細を除外します。
4. 目的のチャネルに対して&#x200B;**学習者に表示**&#x200B;を設定します。 **同期の自動設定**&#x200B;は個別に行います。学習者の表示と自動同期の設定は異なります。
5. **今すぐテスト**&#x200B;を使用して、構成されたソースからビデオが生成されることを確認し、チャンネルを作成または保存します。
6. 必要に応じて、[**詳細設定を表示**]でチャネルテーマの色、クロールの頻度、およびクロールの深度を構成します。 UIでは、最大クロール深度2がサポートされます。これはソースクロールの設定であり、APIインクルード深度ではありません。
7. 適切なテスト学習者と学習者エクスペリエンスを開き、チャネルとそのビデオが利用可能であることを確認します。

サポートされているソースビデオ形式は、MP4およびWebMです。 学習者チャンネルナビゲーションは、1つ以上のビデオを含む表示チャンネルに依存します。 APIチャンネルリストには、記録リストが入力されていなくても、アクティブなチャンネルを含めることができます。

### 構成からAPIへの依存関係マップ

| 所有者/設定 | APIへの影響 | 確認事項 |
| --- | --- | --- |
| 管理者：チャネル機能 | チャネルエクスペリエンスの可用性 | チャンネル設定。機能が有効になっていることを確認します。 |
| 管理者：学習者に表示される | 学習者にチャンネルを表示するかどうか | チャネルを開き、その可視性を確認します。対象の学習者であることを確認します。 |
| 管理者：今すぐソースとテスト | メタデータおよび再生URLの記録 | ソースを確認すると目的のビデオが生成され、変更が保存されます |
| 管理者：自動的に同期し、クロールの頻度を設定する | ソースの変更がチャンネルに到達する方法 | 表示設定とは別に同期設定をチェックする |
| 管理者：ソースコンテンツ | 使用可能なビデオの選択 | ビデオが消えたり、再生URLがないときのソースのInspect |
| 統合管理者：アプリケーションの登録 | 学習者の読み書き権限 | アプリケーション。アプリケーションとその選択されたスコープを登録または検査します。 |
| 学習者：サブスクリプション、いいね、ディスカッション | 発信者固有の契約 | 「すべて」、「登録済み」、「いいね！」の各チャンネルを開き、ビデオのディスカッションを開きます |
| 作成者：正式な学習コンテンツ | 個別のオーサリングワークフロー | チャネル管理は管理者タスクです。作成者の権限では、これらのAPIは承認されません |

### UIとAPIの境界

Administratorのインタフェースでは、チャネルの作成、編集、非表示、無効化、削除、設定がサポートされています。 これら12のAPIは、これらの管理タスクではなく、学習者のアクセスとエンゲージメントをサポートします。

学習者インターフェイスには、**すべて**、**購入済み**、および&#x200B;**いいね！済み**&#x200B;のタブ、**すべて表示**、**ビデオを視聴**、ビデオの&#x200B;**ディスカッションの開始**&#x200B;セクションが用意されています。 これを使用して、APIリクエストに使用した学習者と同じ学習者のサブスクリプション、いいね、コメントを確認します。

チャネルビューのイベントは、非公式のビデオエンゲージメントを記録します。 成績評価、完了結果、または公式学習出席の更新と解釈しないでください。

## 認証、地域、プライバシー、書き込みの安全性

アプリケーションを登録し、必要な学習者の権限を持つOAuthアクセストークンを取得します。 アカウントに割り当てられたホストを認証とAPI要求の両方に使用します。

### Swagger APIリファレンスのテスト

| アカウント領域 | Swagger APIリファレンス | APIホスト |
| --- | --- | --- |
| 米国 | [US Swagger API参照を開く](https://learningmanager.adobe.com/docs/primeapi/v2/) | https://learningmanager.adobe.com |
| EU | [EU Swagger API参照を開く](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | https://learningmanagereu.adobe.com |
| APAC | [APAC Swagger API参照を開く](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | https://learningmanagerapac.adobe.com |
| フランス | [France Swagger API参照を開く](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | https://learningmanagerfr.adobe.com |

1. アカウントの地域の参照を開きます。 **役割を選択**&#x200B;で、チャネル操作の&#x200B;**学習者**&#x200B;を選択します。 **管理者**&#x200B;を選択しても、これらの操作へのアクセス権は付与されず、既存のトークンの特権は変更されません。
2. **承認**&#x200B;を選択し、必要なアプリケーション許可を持つ一致するテストアカウントにサインインします。
3. **チャネル**&#x200B;を展開し、操作を選択します。 パスとクエリの値を入力します。 コメントを作成する場合は、サンプル識別子とテキストを置き換えた後に、別のJSON本文を貼り付けます。
4. 「**Try it Out!**」を選択します。 それは本当の要求を送ります。 テストアカウントを使用して、コメント、サブスクリプション、「いいね！」を追加したり、トラッキングを表示したりできます。
5. Inspect **リクエストURL**、生成された&#x200B;**Curl**&#x200B;の値、および応答のステータスと本文。 リージョナル・ホスト、プレーン・ページング名、個別のボード/ポスト・識別子を確認します。
6. リクエストURL、カール、または応答の詳細を共有する前に、トークン、個人情報、制限付きビデオURLを墨消しします。 生成されたCurl値は検査に役立ちますが、このガイドではコマンドラインの例は示していません。

### ヘッダー

APIリクエストには次のヘッダーを使用します。

```http
Authorization: Bearer <access-token
Accept: application/vnd.api+json;charset=UTF-8
```

**POST/channels/{id}/comments**&#x200B;の場合も、次を使用します。

```http
Content-Type: application/json
```

HTTPの例は、完全なリクエストURLを示しています。 購読、投票、および表示の要求に&#x200B;**本文がありません**。 JSON:APIエンベロープを追加しないでください。

### プライバシーと最小権限

- 各学習者のアクセス権を個人に保持します。 プライベートチャネルコンテンツの匿名ユーザーへの表示に、共有学習者トークンを使用しないでください。
- ログインした学習者に適したコンテンツと契約情報のみを返します。 投稿IDとビデオURLは、権限の付与や公開リンクではありません。
- コメントテキスト、表示名、ユーザーID、「いいね！」、表示タイムスタンプは、個人の場合も組織によって区別される場合もあります。 ログとキャッシュデータを最小化します。
- アクセストークン、アプリケーションシークレット、ソース認証の詳細、個人情報を含む応答診断は決して共有しないでください。
- 作成者権限と管理者UIアクセスは、このAPIファミリーで必要な学習者の権限に置き換わるものではありません。

### 変化を安全に治療する

変更を行う前に、目的のチャネル、掲示板、投稿、学習者、およびアクションを記録します。 タイムアウトまたはエラーの後、特にコメントの作成について、同じ変更を再度送信する前に結果を確認してください。

書き込みの前にオプションの応答フィールドセレクターを検証します。 既に変更が適用されている場合、応答フォーマットエラーが発生することがあります。 `data: null`を含む200または201応答はJSON解析エラーではなく、ビューの追跡には別の結果チェックが必要です。

## 規約、ペイロード名、ページ割り当て、制限

### 適切な識別子を入手して使用する

このガイドのすべてのサンプル識別子は架空のものです。 それらを、アカウントに返された識別子に置き換えます。 返されたリソースIDを保持します。記録IDを分割してPOST IDを取得しないでください。

| ID | 入手先 | 使い方 |
| --- | --- | --- |
| チャンネル ID | GET /channels: data[].id | チャネルパスの{id}を置き換える |
| 掲示板ID | GET /channels: data[].attributes.boardId；またはGET /channels/{id}/recordings: data[].attributes.boardId | boardIdクエリパラメーター（コメント、統計、賛成票、ビュー） |
| 投稿ID | GET /channels/{id}/recordings: data[].attributes.postId | postIdクエリパラメーター（コメント、統計、賛成票、閲覧用）、リンク済み/閲覧済みの投稿IDと比較 |
| ソースキー | GET /channels/{id}/recordings: data[].attributes.sourceKey | post IDを解決する必要がある場合のGET /channels/{id}/postStatsのsourceKey |
| 記録リソースID | GET /channels/{id}/recordings: data[].id；またはGET /channels: included[].id where type=channelRecording | リソースマッチングとアプリケーションキャッシュ（チャネルパスまたはpostId入力ではない） |
| ソースの記録ID | Recording attributes.recordingId | ソースビデオのメタデータを識別します（postIdまたはチャネルIDではありません）。 |
| コメントID | GET /channels/{id}/comments: data[].id | 返されたコメントを特定します。このファミリにはコメントの更新/削除操作がありません |
| 発信者ユーザーID | GET /user: data.id | アプリケーション内の現在の発信者を特定します。チャネル操作に対するターゲット・ユーザー入力はありません。 |
| ユーザーIDを入力 | GET /channels/{id}/comments: data[].attributes.userId | 承認されたGET /users/{id}プロファイルの参照（必要かつ許可されている場合） |

`postId`は空ですが、`boardId`と`sourceKey`が使用可能な場合は、[postStats](#endpoint-6)を呼び出し、返されたときにのみ`meta.postId`を使用します。 投稿IDが未作成の場合は、コメントやリアクションを送信しないでください。

例では、常にチャネル`410`、ボード`720`、および投稿`93001`を使用しています。 これらの番号は、アカウントに記録されていません。

### リソースおよびメタデータエンベロープ

リソースリストは配列として`data`を使用します。 リソースには`id`、`type`および`attributes`があります。 Channelオブジェクト、Recordingオブジェクト、およびCommentオブジェクトは`relationships`オブジェクトを提供しません。

代わりに、`meta`の有用な情報を含む`data: null`を返す操作がいくつかあります：

| 操作 | これらの正確なキーを読む |
| --- | --- |
| GET/チャンネル | data[]、含まれる[]、meta.total、meta.count、meta.limit、meta.offset |
| GET /channels/{id}/recordings | data[]、meta.total、meta.limit、meta.offset |
| GET /channels/{id}/comments | データ[] |
| GET /channels/liked | meta.likedPostIds[]、meta.total |
| GET /channels/viewed | meta.viewedPosts[].postId, meta.viewedPosts[].viewedAtMs, meta.total |
| GET /channels/{id}/postStats | meta.likeCount、meta.viewCount、meta.commentCount、meta.isLiked、オプションのmeta.postId |
| POST/DELETE /channels/{id}/subscription | meta.channel_id |
| POST /channels/{id}/comments;POST/DELETE/channels/{id}/upvote;POST/channels/{id}/view | links.selfおよびdata:null。作成されたリソースが指定されていません |

Null値のリソース属性は省略されます。 ゼロ、false、または空の文字列の値とは別に、存在しないフィールドを処理します。 自動記録リソースは、チャンネルリストの`data`ではなく、指定した場合`included`に表示されます。

### 要求本文が均一ではありません

| 操作 | 形式をリクエスト | 重要ルール |
| --- | --- | --- |
| POST /channels/{id}/comments | トップレベルのテキストを含むフラットなJSONオブジェクト | Content-Type: application/json；空白以外の文字列を使用； data/type/attributesラッパーなし |
| POST/DELETE /channels/{id}/subscription | パスのみ（ボディなし） | 発信者のサブスクリプションを変更します。 |
| POST/DELETE/チャンネル/{id}/賛成票 | PathおよびboardId/postIdクエリ値、本文なし | 両方のクエリパラメーターが必要です |
| POST /channels/{id}/view | PathおよびboardId/postIdクエリ値、本文なし | 両方の値を送信してトラッキングを要求 |

コメントの場合、周囲の空白は削除されます。 トップレベルの`text`の値のみが使用されます。他の本文フィールドでは、別のユーザー、チャネル、または投稿は選択されません。 他のJSON値をテキストに変換できる場合でも、JSON文字列を指定します。 明示的なJSON nullは適切なコメントではありません。

### ページ割り付けと制限

| 操作 | 既定の制限 | 既定のオフセット | 適用された制限 | ページ番号情報 |
| --- | --- | --- | --- | --- |
| GET/チャンネル | 100 | 0 | 1-500 | meta.total/count/limit/offset |
| GET /channels/liked | 200 | 0 | 1-500 | meta.total；呼び出し側で管理されるオフセット |
| GET /channels/viewed | 200 | 0 | 1-500 | meta.total；呼び出し側で管理されるオフセット |
| GET /channels/{id}/recordings | 20 | 0 | 1-500 | meta.total/limit/offset |
| GET /channels/{id}/comments | 最初の20を固定 | 固定0 | 呼び出し側が選択できません | ページングパラメータまたは次のリンクがない |

`limit`または`offset`を省略すると、4つのページ化された操作が既定値に適用されます。 1より小さい値の制限は1になり、500より大きい値の制限は500になり、負のオフセットは0になります。 修正に頼るのではなく、実用的な正の制限と負でないオフセットを送信します。

`page[limit]`、`page[offset]`、または`page[cursor]`ではなく、**プレーン** `limit`および`offset`を使用します。 ページ[...]の名前は、これらのページを制御しません。 10を超えるページ[limit]を指定すると、正しいプレーン制限で最大500がサポートされていても、ページ制限超過エラーが発生する場合があります。チャネル制限を10に減らす代わりに、正しくないパラメーターを削除してください。

チャネル操作で`links.next`が生成されません。 ページの処理後、適用された制限の分だけプレーンオフセットを進めます。 存在する場合は`meta.limit`を使用します。それ以外の場合は、1 ～ 500の修正後に要求された制限を使用します。 要求されたページが空の場合は停止します。 すべてのビデオが取得されたことを示す証拠として、フォールバック録画`meta.total`のみを使用しないでください。

値は、リクエストの整数入力に適合する整数である必要があります。 オフセットが非常に大きいと、オフセットの算術誤差が発生する可能性があります。 ページ割り付け位置は永続的な同期チェックポイントではありません。ここでは、他のAPIファミリのカーソルは使用できません。

### 並べ替え、フィルター、スパースフィールド

これらの操作には、サポートされている`sort`、`ids`、チャネル名フィルター、購読専用フィルター、または日付フィルターがありません。 これらを追加しても、このような選択動作は実行されません。

チャネルリストの`isSubscribed`を使用して、購読ビューを作成します。 リンクされた投稿IDと利用可能な記録`postId`値を交差させて、リンクされたビューを作成します。 「いいね！」リストにチャンネル録画のみが含まれていること、またはリストされている各投稿が引き続き利用できると想定しないでください。

チャンネルリストに自動的に入力される録画は、公開されたタイムスタンプの降順で並べ替えられたアクティビティグループにまとめられます。 これは、すべてのチャネルにわたるグローバルな順序ではありません。 専用の記録エンドポイントは、返された順序を保持します。他のリストでは、クライアントが選択できる順序は確立されません。

読み取り応答では、`fields[channel]`、`fields[channelRecording]`、`fields[channelComment]`などのスパースフィールドセレクターを使用できます。 セクション6のフィールドテーブルから名前を選択します。 リソース`id`と`type`は属性外に残り、フィールド選択は`meta`をフィルター処理しません。

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels?limit=20&offset=0&fields[channel]=name,state,boardId,isSubscribed&fields[channelRecording]=title,url,channelId,boardId,postId,sourceKey
```

次のオペレーションに必要な識別子属性を保持します。 読み取り要求でフィールドセレクターをテストしてから、書き込み要求で使用します。

### 関連情報を読み取る（対象を指定しない）

要求された`include`の展開は、どのチャネル操作でも&#x200B;**サポートされていません**。 これは両方の役割に適用されます。学習者の操作は要求されたパスを拡張せず、操作そのものは管理コンテキストで使用できません。 このファミリにはネストされたインクルードパスまたはポリモーフィックインクルードパスがありません。

GET /チャンネルで`included`録画が自動的に行われても、`include=recordings`パラメーターがサポートされるわけではありません。 最初にclean呼び出しを維持してから、適切なエンドポイントで追加情報を取得します。

**ステップ1:インクルードなしでチャネルを読み取ります。**

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels?limit=20&offset=0
```

以下の例は、1つのチャンネルと自動的に入力される1つの録音の関連付けを示しています。

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels?limit=20&offset=0"
  },
  "data": [
    {
      "id": "410",
      "type": "channel",
      "attributes": {
        "name": "Product briefings",
        "boardId": 720,
        "state": "ACTIVE",
        "isSubscribed": false
      }
    }
  ],
  "included": [
    {
      "id": "rec-410-a1111111-2222-4333-8444-555555555555",
      "type": "channelRecording",
      "attributes": {
        "title": "Quarterly product briefing",
        "url": "https://video.example.com/briefings/product-001.mp4",
        "channelId": 410,
        "boardId": 720,
        "postId": "93001",
        "sourceKey": "d02b6598-349a-4d2f-a0c1-1953d8e4a0e1"
      }
    }
  ],
  "meta": {
    "total": 1,
    "count": 1,
    "limit": 20,
    "offset": 0
  }
}
```

**手順2:リソースと関連付けフィールドを一致させます。**

`data[]`の`(type,id)`でチャネルを検索します： `(channel,410)`。 `included[]`の録画オブジェクトを独自の`(type,id)`で検索します。 レコーディングの数値`attributes.channelId`と、同じ識別子テキストで表されたチャンネルIDを比較します。 配列の位置、`boardId`のみ、または`type`を使用しない`id`で一致しないでください。

`boardId`、`postId`、`sourceKey`および`channelId`は属性であり、リレーションシップリンケージではありません。 存在しない`relationships`オブジェクトは、対応するチャネル、掲示板、または投稿が存在しないことを確立しません。

**手順3：専用の録画ページを取得します。**

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/recordings?limit=20&offset=0
```

レコーディングの`data[].attributes.boardId`と`postId`と`sourceKey`を読み取ります。 その他のビデオについては、`offset`を進めてください。 自動チャンネルリスト録画は、完全な録画の書き出しではありません。

**手順4：その投稿の統計情報とディスカッションを取得します。**

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&postId=93001
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001
```

統計は`meta`にあります。 コメントは`data[]`に含まれ、各コメントには`type=channelComment`が付きます。 投稿IDで解決が必要な場合は、代わりに録音のソースキーを送信します。

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&sourceKey=d02b6598-349a-4d2f-a0c1-1953d8e4a0e1
```

`meta.postId`は、返される場合にのみ使用してください。 投稿IDを使用しないゼロ数は、実際の投稿にアクティビティがないことを証明するものではありません。

**手順5：必要で許可されている場合にのみ、ユーザープロファイルを取得します。**

コメントには既に`attributes.userName`、`initials`および`userId`が含まれています。 承認されたプロファイル参照が必要な場合は、返されたユーザーIDとGET /users/{id}を使用します。呼び出し元にはGET /userを使用します。 チャネル呼び出しに`include=user`を追加しても、その参照は実行されません。

すべてのレコーディング活動はリソースの種類`channelRecording`を保持します。 `activityType`は、リソースの照合で`type`の多相性リソース型または置換型ではありません。

## リソースフィールドとリレーションシップリファレンス

### チャンネル属性

ルート`id`は文字列で、`type`は`channel`です。 次の名前は`attributes`に属しています。

| フィールド | JSON値 | 意味と取り扱い |
| --- | --- | --- |
| 名前 | 文字列 | チャンネル表示名 |
| 説明 | 文字列 | チャネルの説明。空にすることができます。 |
| isSubscribed | ブーリアン | 現在の呼び出し元が登録するかどうか |
| 有効 | ブーリアン | 自動同期に関連するチャネル構成の状態。単独では可視性テストではありません。 |
| state（状態） | 文字列 | リストされたチャンネルはACTIVEステートになります |
| boardId | 整数 | ビデオディスカッションの掲示板ID。チャネルIDとしてではなく掲示板IDとして使用します。 |
| recordingCount | 整数 | 取得した録画セットに伴うカウント。保証された完全なアクティブ – ビデオ合計として使用しないでください |
| newCount | 整数 | 指定された新しい記録アクティビティ数。ゼロにできます。 |
| deletedCount | 整数 | 指定された削除された記録アクティビティの数です。0を指定できます |
| summaryLabel | 文字列（存在する場合） | これらの回答には含まれていません。表示する場合は必要ありません |
| カラー | 文字列 | チャンネルテーマカラー（16進数カラーなど） |

### 属性の記録

ルート`id`は、`rec-410-a1111111-2222-4333-8444-555555555555`のような不透明な記録リソースIDです。 `type`は`channelRecording`です。

| フィールド | JSON値 | 意味と取り扱い |
| --- | --- | --- |
| title | 文字列 | ビデオタイトル。フォールバックタイトルを指定できます。 |
| 話者 | 文字列 | スピーカー表示テキスト。空白にすることができます |
| タグ | 文字列 | ビデオカテゴリテキスト（空白でもかまいません） |
| durationSeconds | 整数 | 秒単位で指定した場合のデュレーション |
| URL | 文字列 | 再生URL：削除されたレコーディングの場合は空 |
| 学習目標 | 文字列 | 記録ステータス。不明ステータスはデフォルトでACTIVE、DELETEDは削除を示す |
| isDeleted | ブーリアン | 記録が削除とマークされているかどうか |
| isNew | ブーリアン | アクティビティマーカー、専用の記録ページはfalseを使用 |
| activityType | 文字列 | ACTIVE、NEW、またはDELETEDアクティビティカテゴリ。専用の記録ページではACTIVEを使用 |
| publishedDateMs | 整数 | エポックミリ秒。createdDateMsにフォールバックできます |
| createdDateMs | 整数 | 指定した場合のエポックミリ秒 |
| channelId | 整数 | 親チャネルID。チャネルリソースの文字列IDに関連付けます。 |
| channelName | 文字列 | 親チャンネルの表示名 |
| boardId | 整数 | ディスカッション掲示板ID |
| sourceKey | 文字列 | ソース参照キー。post IDの解決が必要な場合は、postStatsで使用します。 |
| postId | 文字列 | コメント、統計、いいね、ビューの投稿ID。空白にすることができます。 |
| recordingId | 文字列 | ソースのレコーディング識別子。ルートIDまたはpostIdと交換できません。 |

64ビット対応の数値処理は、エポックミリ秒および数値チャネル/ボードIDに使用します。 32ビットのタイムスタンプ表現に制限しないでください。 ゼロまたは無効なタイムスタンプは省略できます。省略はUnixエポックとして扱わないでください。

自動記録セットには、重複するアクティビティリストを含めることができます。 同じ`(type,id)`を共有するリソースは、最初に指定された出現箇所を保持します。`isNew`と`activityType`は永続的な未読の状態または変更フィードマーカーではありません。 再生を提供する前に`isDeleted`と`url`をInspectしてください。

### コメント属性

`type`は`channelComment`で、ルート`id`はコメントIDです。

| フィールド | JSON値 | 意味と取り扱い |
| --- | --- | --- |
| text | 文字列 | コメントテキスト。空白でもかまいません。 |
| userId | 文字列 | 注釈作成者のユーザーIDが指定されている場合 |
| userName | 文字列 | 表示名。一般的なフォールバックを指定できます |
| イニシャル | 文字列 | イニシャルを表示。フォールバックを指定できます。 |
| dateCreated | 文字列 | 提供時のコメント作成日 |

### リレーションシップとメタデータ

これらの3つのリソースモデルにはリレーションシップフィールドがありません。 属性名から`relationships.board`、`relationships.post`、または`relationships.user`パスを構築しないでください。

`meta.viewedPosts`には、`postId`および`viewedAtMs`を持つ通常のオブジェクトが含まれています。これらは、独自の`type`/`id`を持つJSON:APIリソースではありません。 `meta.likedPostIds`はpost-ID文字列のリストです。 記録する属性に一致させる場合は、その区別を保持します。

## エンドポイント1

**GET/チャンネル**

### 目的

チャネルメタデータとログインした学習者のサブスクリプション状態を読み取ります。 応答には、自動的に提供される記録リソースおよびアクティビティ数を含めることもできます。

| 役割 | 対象 | OAuthスコープ | サポートされているレート | サポートを含める |
| --- | --- | --- | --- | --- |
| 学習者 | サポート | 学習者:read | 1分あたり15件のリクエスト | 要求された拡張はありません。記録リソースは自動的に提供されます。 |
| 管理者 | 非対応 | 適用外 | 適用外 | 操作を実行できません |

### パラメーター

| パラメーター | 場所 | 必須 | デフォルト | 値と処理 |
| --- | --- | --- | --- | --- |
| 極限値 | クエリ | 不可 | 100 | 整数、1 ～ 500に訂正 |
| offset | クエリ | 不可 | 0 | 整数。負の値は0になります。 |
| フィールド[チャネル] | クエリ | 不可 | 指定されたすべての属性 | 第6条のコンマ区切りチャネルフィールド名 |
| フィールド[channelRecording] | クエリ | 不可 | 指定されたすべての属性 | セクション6の記録フィールド名をカンマで区切って指定します。 |

### リクエストと回答

まずクリーンコールを使用します。 2番目の要求は、最初のページを明示的に選択します。

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels
GET https://learningmanager.adobe.com/primeapi/v2/channels?limit=20&offset=0
```

明示的なページング要求に対する200応答の例：

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels?limit=20&offset=0"
  },
  "data": [
    {
      "id": "410",
      "type": "channel",
      "attributes": {
        "name": "Product briefings",
        "description": "Recorded product briefings and knowledge-sharing sessions.",
        "isSubscribed": false,
        "enabled": true,
        "state": "ACTIVE",
        "boardId": 720,
        "recordingCount": 1,
        "newCount": 0,
        "deletedCount": 0,
        "color": "#1F7A69"
      }
    }
  ],
  "included": [
    {
      "id": "rec-410-a1111111-2222-4333-8444-555555555555",
      "type": "channelRecording",
      "attributes": {
        "title": "Quarterly product briefing",
        "speaker": "Jordan Lee",
        "tag": "Product",
        "durationSeconds": 900,
        "url": "https://video.example.com/briefings/product-001.mp4",
        "status": "ACTIVE",
        "isDeleted": false,
        "isNew": false,
        "activityType": "ACTIVE",
        "publishedDateMs": 1767225600000,
        "createdDateMs": 1767139200000,
        "channelId": 410,
        "channelName": "Product briefings",
        "boardId": 720,
        "sourceKey": "d02b6598-349a-4d2f-a0c1-1953d8e4a0e1",
        "postId": "93001",
        "recordingId": "a1111111-2222-4333-8444-555555555555"
      }
    }
  ],
  "meta": {
    "total": 1,
    "count": 1,
    "limit": 20,
    "offset": 0
  }
}
```

`data[].id`からチャネルIDを読み取ります。 チャンネルまたはその録音属性から`boardId`を読み取ります。 録画`postId`の値は、ルート録画IDではなく、ビデオエンゲージメント操作の入力です。

### ページ設定、並べ替えおよび関連情報

プレーン`offset`を`meta.limit`だけ進めます。次のリンクまたはカーソルはありません。 たとえば、オフセット0と制限20の後に、オフセット20を要求します。 `meta.count`は選択したチャネルIDページを示し、`meta.total`はアクティブなチャネルIDリストを示します。

サポートされている並べ替えまたはフィルタパラメータがありません。 `isSubscribed`を使用して、返されたチャネルから購読済みビューを構築します。 要求されたインクルードの拡張は学習者に対してサポートされていません。管理者コンテキストは操作を呼び出せません。 含まれるリソースの自動一致については、[クリーンコールのウォークスルー](#read-related-information-without-include)を参照してください。

### エラーと注意事項

| 条件 | HTTP/メッセージ | Recovery |
| --- | --- | --- |
| トークンコンテキストが正しくありません | 401、不正アクセス | [認証と役割](#authentication-and-role) |
| 数値またはページング入力が無効です | 400 | [ページングと数値入力](#paging-and-numeric-input) |
| 無効なフィールド選択 | 400;フィールドキー/値が正しくありません | [フィールドの選択](#field-selection) |
| チャネル情報を取得できません | 503;サービスが利用できません | [サービスが利用できません](#service-unavailable) |

空のチャネルページに`data: []`があります。 アクティブなチャネルは`enabled: false`で返すことができます。このフィールドはスタンドアロンの可視性テストではありません。

自動記録セットは、チャンネルあたり100回の通常記録の初期ページと、提供されたアクティビティリストとして要求されます。 チャンネル要求が成功している間、録音/アクティビティ情報が不完全になる場合があります。 連続するビデオページに専用の録画エンドポイントを使用し、`recordingCount`を完全なアクティブ – ビデオ合計として解釈しないでください。

## エンドポイント2

**GET /チャネル/いいね**

### 目的

ログインした学習者が投票した投稿IDを取得します。 これらのIDと利用可能な記録メタデータを使用して、「いいね！」ビューを作成します。

| 役割 | 対象 | OAuthスコープ | サポートされているレート | サポートを含める |
| --- | --- | --- | --- | --- |
| 学習者 | サポート | 学習者:read | 1分あたり15件のリクエスト | 未サポート |
| 管理者 | 非対応 | 適用外 | 適用外 | 操作を実行できません |

### パラメーター

| パラメーター | 場所 | 必須 | デフォルト | 値と処理 |
| --- | --- | --- | --- | --- |
| 極限値 | クエリ | 不可 | 200 | 整数、1 ～ 500に訂正 |
| offset | クエリ | 不可 | 0 | 整数。負の値は0になります。 |

### リクエストと回答

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/liked?limit=20&offset=0
```

200年の事例：

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/liked?limit=20&offset=0"
  },
  "meta": {
    "likedPostIds": ["93001"],
    "total": 1
  }
}
```

`data[].id`ではなく`meta.likedPostIds`を読み取ります。 GET /channels/{id}/recordingsから取得した、またはGET /channelsで自動提供したレコーディングリソースで、`attributes.postId`に対してこれらの文字列を一致させます。

### ページ設定、並べ替えおよび関連情報

適用されたリクエスト制限だけ、プレーンオフセットを進めます。 この応答には`meta.limit`または次のリンクはありません。 `meta.total`は、このページが選択される前に、リンクされた投稿IDの一覧を完全に説明します。

ソート、IDフィルター、または展開を含めることはサポートされていません。 応答に、ビデオタイトル、URL、またはJSON:API POSTリレーションシップが含まれていません。 利用可能な録画を個別に取得し、投稿IDを比較します。

### エラーと注意事項

| 条件 | HTTP/メッセージ | Recovery |
| --- | --- | --- |
| トークンコンテキストが正しくありません | 401、不正アクセス | [認証と役割](#authentication-and-role) |
| 数値またはページング入力が無効です | 400 | [ページングと数値入力](#paging-and-numeric-input) |
| 無効なフィールド選択 | 400;フィールドキー/値が正しくありません | [フィールドの選択](#field-selection) |
| 要求を完了できません | 400；一般的なエラーです。 入力した内容を確認します。 | [一般的な要求エラー](#generic-request-errors) |

リンクされた投稿のIDリストは、チャンネル録画の投稿に限定されません。 これは削除または表示チェックではなく、リストされたIDはその投稿へのアクセスを許可しません。 学習者のチャンネルワークフローで使用可能な一致する録画のみを表示します。 空のリストは`meta.likedPostIds: []`と`meta.total: 0`で表されますが、`data`はnullのままです。

## エンドポイント3

**GET /channel/viewed**

### 目的

ログインした学習者に関連する記録投稿ビューのタイムスタンプを取得します。 各POST IDを利用可能な録画メタデータと一致させて、以前のビデオエンゲージメントを表示します。

| 役割 | 対象 | OAuthスコープ | サポートされているレート | サポートを含める |
| --- | --- | --- | --- | --- |
| 学習者 | サポート | 学習者:read | 1分あたり15件のリクエスト | 未サポート |
| 管理者 | 非対応 | 適用外 | 適用外 | 操作を実行できません |

### パラメーター

| パラメーター | 場所 | 必須 | デフォルト | 値と処理 |
| --- | --- | --- | --- | --- |
| 極限値 | クエリ | 不可 | 200 | 整数、1 ～ 500に訂正 |
| offset | クエリ | 不可 | 0 | 整数。負の値は0になります。 |

### リクエストと回答

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/viewed?limit=20&offset=0
```

200年の事例：

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/viewed?limit=20&offset=0"
  },
  "meta": {
    "viewedPosts": [
      {
        "postId": "93001",
        "viewedAtMs": 1767867300000
      }
    ],
    "total": 1
  }
}
```

`meta.viewedPosts`には、JSON:APIリソースではなく、通常のオブジェクトが含まれています。 各`postId`と`viewedAtMs`を読み取ります。タイムスタンプはエポックミリ秒です。 GET /channels/{id}/recordingsから一致するビデオのメタデータを取得し、`attributes.postId`を比較します。

### ページ設定、並べ替えおよび関連情報

適用されたリクエスト制限だけ、プレーンオフセットを進めます。 次のリンク、カーソル、または呼び出し側が選択した並べ替え順序はありません。 学習者コンテキストではインクルードの拡張はサポートされていません。管理者コンテキストはこの操作を呼び出せません。 ビューリストで、投稿、チャネル、学習者のプロファイルを展開することはできません。

### エラーと注意事項

| 条件 | HTTP/メッセージ | Recovery |
| --- | --- | --- |
| トークンコンテキストが正しくありません | 401、不正アクセス | [認証と役割](#authentication-and-role) |
| 数値またはページング入力が無効です | 400 | [ページングと数値入力](#paging-and-numeric-input) |
| 無効なフィールド選択 | 400;フィールドキー/値が正しくありません | [フィールドの選択](#field-selection) |
| ビュー情報を取得できません | 400；一般的なエラーです。 入力した内容を確認します。 | [一般的な要求エラー](#generic-request-errors) |

表示済み投稿タイムスタンプは、ウォッチ期間、完了率、または成績ではありません。 正式な進捗レポートとは区別します。 /channels/{id}/viewをPOSTした後、このリストを読み取って、ターゲットの投稿のビュー情報を確認してください。POSTのステータスだけに依存しないでください。

## エンドポイント4

**GET /channels/{id}/comments**

### 目的

録音投稿の最初の20件のコメントを取得します。可能な場合は、コメントの表示情報も取得します。

| 役割 | 対象 | OAuthスコープ | サポートされているレート | サポートを含める |
| --- | --- | --- | --- | --- |
| 学習者 | サポート | 学習者:read | 1分あたり15件のリクエスト | 未サポート |
| 管理者 | 非対応 | 適用外 | 適用外 | 操作を実行できません |

### パラメーター

| パラメーター | 場所 | 必須 | デフォルト | 値と処理 |
| --- | --- | --- | --- | --- |
| id | パス | 可 | なし | GET /channels data[].idからのチャンネルID。 ビデオの選択には使用されません。`boardId`と`postId`はビデオの選択を行います。APIは、ビデオがこのチャネルに属しているかどうかを確認しません |
| boardId | クエリ | いいえ、対象の投稿に送信します | 空の文字列 | 記録attributes.boardIdの一致 |
| postId | クエリ | いいえ、対象の投稿に送信します | 空の文字列 | 一致するrecording attributes.postId; not recording data.id |
| フィールド[channelComment] | クエリ | 不可 | 指定されたすべての属性 | セクション6のコメントフィールド名 |

選択したチャンネルのGET /channels/{id}/recordingsから掲示板/投稿のペアを取得します。 クエリパラメーターのデフォルト値は空ですが、これらのデフォルト値では表示するビデオディスカッションは識別されません。

### リクエストと回答

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001
```

200年の事例：

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001"
  },
  "data": [
    {
      "id": "61001",
      "type": "channelComment",
      "attributes": {
        "text": "The rollout checklist was useful. Thank you.",
        "userId": "48213",
        "userName": "Jordan Lee",
        "initials": "JL",
        "dateCreated": "2026-01-08T10:15:00.000Z"
      }
    }
  ]
}
```

表示する`data[].attributes.text`とコメントを識別する`data[].id`を読みます。 プロファイル情報を追加する必要がある場合は、Commenter `userId`を許可されたGET /users/{id}ルックアップと共に使用できます。十分であれば、指定された表示フィールドを優先します。

### ページ設定、並べ替えおよび関連情報

この操作は、オフセット0にある20件のコメントの固定された最初のページを取得します。 制限、オフセット、並べ替え、次のリンク、カーソルのサポートは表示されません。 プレーンリミット/オフセットを追加しても、後のコメントページは取得されません。

コメントの関係またはサポートされているインクルードパスがありません。 属性内のユーザーIDが`relationships.user.data`ではなく、include=userを追加してもユーザープロファイルが取得されません。

### エラーと注意事項

| 条件 | HTTP/メッセージ | Recovery |
| --- | --- | --- |
| トークンコンテキストが正しくありません | 401、不正アクセス | [認証と役割](#authentication-and-role) |
| 無効なフィールド選択 | 400;フィールドキー/値が正しくありません | [フィールドの選択](#field-selection) |
| 要求を完了できません | 400；一般的なエラーです。 入力した内容を確認します。 | [一般的な要求エラー](#generic-request-errors) |

表示名とイニシャルには、一般的なフォールバックを使用できます。 コメント情報を解釈できない場合にも、空のコメント配列が発生する可能性があります。 コメントがないことを確認する前に、学習者のインターフェイスで同じビデオのディスカッションを確認してください。

チャンネルパスIDは、ビデオのボード/ポストペアの代わりにはなりません。 返される同じレコーディングに関連付けられたすべての識別子を保持し、パスIDを任意の投稿へのアクセス許可として扱わないでください。

## エンドポイント5

**POST /channels/{id}/comments**

### 目的

ログインした学習者として、録音投稿にコメントを追加します。 これは、ファミリの唯一のJSON-body操作です。

| 役割 | 対象 | OAuthスコープ | サポートされているレート | サポートを含める |
| --- | --- | --- | --- | --- |
| 学習者 | サポート | 学習者:write | 1分あたり15件のリクエスト | 未サポート |
| 管理者 | 非対応 | 適用外 | 適用外 | 操作を実行できません |

読み取り戻しの確認要求にも学習者:readが必要です。 作成が成功すると&#x200B;**201作成済み**&#x200B;が返され、応答に新しく作成されたコメントリソースはありません。

### 送信前

1. **統合管理者：**&#x200B;アプリケーションに学習者:writeと、検出および確認呼び出し用の学習者:readがあることを確認します。
2. **管理者：**&#x200B;目的のチャネルが表示され、そのソースが&#x200B;**今すぐテスト**&#x200B;に合格し、テストの学習者がビデオを使用できることを確認してください。
3. **学習者：**&#x200B;対象のビデオとその&#x200B;**ディスカッションの開始**&#x200B;セクションを開いて、適切なディスカッションコンテキストを確認します。
4. GET /channelsおよび対応する掲示板/投稿ペアからチャンネルIDをGET /channels/{id}/recordingsから取得します。
5. サンプルチャンネル(410、ボード(720)、ポストチャンネル93001およびサンプルテキストを置き換えます。 サンプル識別子では、アカウント内のレコードは特定されません。

### パラメーターと本文

| パラメーターまたはフィールド | 場所 | 必須 | デフォルト | 値と処理 |
| --- | --- | --- | --- | --- |
| id | パス | 可 | なし | GET/チャンネルのチャンネルID。 投稿の選択には使用されません。`boardId`と`postId`がこれを行います。APIはこのチャネルに属しているかどうかを確認しません |
| boardId | クエリ | いいえ、対象の投稿に送信します | 空の文字列 | 記録attributes.boardIdの一致 |
| postId | クエリ | いいえ、対象の投稿に送信します | 空の文字列 | 記録の属性.postIdの一致 |
| text | JSON本文、トップレベル | 有効なコメントはYesです | なし | 空白以外のコメント文字列。周囲の空白は削除されます。 |

`data.attributes`の下にテキストを配置しないでください。 その他の本文フィールドは無視され、別の学習者または投稿を選択しません。 JSON文字列をNULLではなく、数値、ブーリアン、配列、またはオブジェクトとして送信します。JSON型では値を拒否するのではなく、テキストに変換できます。

### 方法とパス

```http
POST https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001
Content-Type: application/json
Accept: application/vnd.api+json;charset=UTF-8
```

### ペースト対応のJSON本文

```json
{
  "text": "The rollout checklist was useful. Thank you."
}
```

このフラットなJSONオブジェクトは、完全な公開リクエスト本文です。 型、ID、またはリレーションシップラッパーは必要ありません。

### 回答と確認

説明&#x200B;**201が作成されました**&#x200B;応答：

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001"
  }
}
```

1. 同じ学習者を使用して、同じboardIdとpostIdでGET /channels/410/commentsをリクエストします。
2. 新しいテキストとその注釈情報を探します。 コメントIDは、POST応答からではなく、その読み取りの`data[].id`から取得されます。
3. コメントが最初の20件のエントリにない場合は、学習者インターフェイスのビデオの&#x200B;**ディスカッションの開始**&#x200B;セクションを確認してください。 修正された最初のAPIページに表示されなかったという理由だけで、複製を投稿しないでください。
4. タイムアウトまたは応答エラーの後、再試行する前にディスカッションを確認してください。

### ページ設定、並べ替え、エラーおよび警告

作成には、ページ割り付け、並べ替え、または展開を含めることができません。 管理コンテキストでは操作を実行できません。

| 条件 | HTTP/メッセージ | Recovery |
| --- | --- | --- |
| テキストが見つからないか、空白のみのテキスト | 400；無効な要求です。 URL、パラメーター、ヘッダーを確認してください。source.info：コメントテキストは必須です | [コメントテキスト](#comment-text) |
| JSON本文の形式が正しくありません | 400；属性/本文に指定した形式が無効です。入力ペイロードを確認してください | [JSON本文](#json-body) |
| 誤ったコンテンツタイプ | 400、サポートされていないメディアタイプ | [メディアの種類](#media-types) |
| トークンコンテキストが正しくありません | 401、不正アクセス | [認証と役割](#authentication-and-role) |
| 応答フィールドの選択が無効です | 400;フィールドキー/値が正しくありません | [フィールドの選択](#field-selection) |
| コメント要求を完了できません | 400；一般的なエラーです。 入力した内容を確認します。 | [一般的な要求エラー](#generic-request-errors) |

本文が見つからない場合や、トップレベルのテキストのない本文である場合は、有効なコメントを作成できません。 コメントを送信した後にオプションの応答フィールドエラーが発生する場合があるため、再試行する前に必ず結果チェックを実行してください。

## エンドポイント6

**GET /channels/{id}/postStats**

### 目的

録音投稿のライク、表示、コメント数、および現在の学習者が気に入ったかどうかを取得します。 ソースキーを使用して、見つからないpost IDを取得することもできます。

| 役割 | 対象 | OAuthスコープ | サポートされているレート | サポートを含める |
| --- | --- | --- | --- | --- |
| 学習者 | サポート | 学習者:read | 1分あたり15件のリクエスト | 未サポート |
| 管理者 | 非対応 | 適用外 | 適用外 | 操作を実行できません |

### パラメーター

| パラメーター | 場所 | 必須 | デフォルト | 値と処理 |
| --- | --- | --- | --- | --- |
| id | パス | 可 | なし | GET/チャンネルのチャンネルID。 投稿の選択には使用されません。投稿の選択には`boardId`と`postId` （または`sourceKey`）が使用され、APIはこのチャネルに属しているかどうかを確認しません |
| boardId | クエリ | いいえ、便利な検索用に送信します | 空の文字列 | 記録attributes.boardIdの一致 |
| postId | クエリ | 不可 | 空の文字列 | 一致する記録attributes.postId；はsourceKeyよりも優先されます |
| sourceKey | クエリ | 不可 | 空の文字列 | 一致するrecording attributes.sourceKey;postIdが存在しないか空の場合にboardIdとともに使用されます |

選択した記録のpost IDまたはsourceキーとともにboardIdを送信します。 postIdが指定されている場合、sourceKeyはpostIdを置き換えません。

### リクエストと回答

利用可能な場合は、post IDを使用します。

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&postId=93001
```

投稿IDを解決する必要がある場合は、ソースキーを使用します。

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&sourceKey=d02b6598-349a-4d2f-a0c1-1953d8e4a0e1
```

200年の事例：

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&postId=93001"
  },
  "meta": {
    "likeCount": 3,
    "viewCount": 12,
    "commentCount": 1,
    "isLiked": false,
    "postId": "93001"
  }
}
```

リソース属性ではなく、`meta`から統計を読み取ります。 ソースキー検索応答には`meta.postId`を含めることができます。コメントとリアクションには、このIDを掲示板で使用します。

### 参照情報がありません

post IDが使用できない場合、またはソースキーの参照で解決されない場合、応答はカウントが0で200になり、`meta.postId`なしでisLiked=falseになります。 次の結果は、このケースを示しています。

```json
{
  "data": null,
  "meta": {
    "likeCount": 0,
    "viewCount": 0,
    "commentCount": 0,
    "isLiked": false
  }
}
```

この結果から、実際のアクセシブルな投稿にはアクティビティがないと推測しないでください。 レコーディングの識別子を再度取得し、書き込みを送信する前に学習者インターフェイスで目的のビデオを確認します。

### ページ設定、並べ替え、関連情報、およびエラー

統計は、単一のメタデータ結果であり、ページ設定、並べ替え、包含の拡張は行われません。 含まれている関連する投稿リソースはなく、多相関係パスもありません。

| 条件 | HTTP/メッセージ | Recovery |
| --- | --- | --- |
| トークンコンテキストが正しくありません | 401、不正アクセス | [認証と役割](#authentication-and-role) |
| 無効なフィールド選択 | 400;フィールドキー/値が正しくありません | [フィールドの選択](#field-selection) |
| 統計を取得できません | 503;サービスが利用できません | [サービスが利用できません](#service-unavailable) |

チャネルパスIDだけではPOSTルックアップは実行されません。 一致する掲示板/投稿のペアを維持し、投票またはその削除を確認する際に同じ学習者と`meta.isLiked`を使用します。

## エンドポイント7

GET /channels/{id}/recordings

### 目的

選択したチャンネルの録画メタデータのページを取得します。 このエンドポイントは、連続するビデオページで、チャンネルリストの自動記録を完全な書き出しとして扱う代わりに使用します。

| 役割 | 対象 | OAuthスコープ | サポートされているレート | サポートを含める |
| --- | --- | --- | --- | --- |
| 学習者 | サポート | 学習者:read | 1分あたり15件のリクエスト | 未サポート |
| 管理者 | 非対応 | 適用外 | 適用外 | 操作を実行できません |

### パラメーター

| パラメーター | 場所 | 必須 | デフォルト | 値と処理 |
| --- | --- | --- | --- | --- |
| id | パス | 可 | なし | GETのチャンネルID /channels data[].id |
| 極限値 | クエリ | 不可 | 20 | 整数、1 ～ 500に訂正 |
| offset | クエリ | 不可 | 0 | 整数。負の値は0になります。 |
| フィールド[channelRecording] | クエリ | 不可 | 指定されたすべての属性 | セクション6のフィールド名を記録し、エンゲージメントに必要なIDを保持 |

### リクエストと回答

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/recordings?limit=20&offset=0
```

200年の事例：

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/recordings?limit=20&offset=0"
  },
  "data": [
    {
      "id": "rec-410-a1111111-2222-4333-8444-555555555555",
      "type": "channelRecording",
      "attributes": {
        "title": "Quarterly product briefing",
        "speaker": "Jordan Lee",
        "tag": "Product",
        "durationSeconds": 900,
        "url": "https://video.example.com/briefings/product-001.mp4",
        "status": "ACTIVE",
        "isDeleted": false,
        "isNew": false,
        "activityType": "ACTIVE",
        "publishedDateMs": 1767225600000,
        "createdDateMs": 1767139200000,
        "channelId": 410,
        "channelName": "Product briefings",
        "boardId": 720,
        "sourceKey": "d02b6598-349a-4d2f-a0c1-1953d8e4a0e1",
        "postId": "93001",
        "recordingId": "a1111111-2222-4333-8444-555555555555"
      }
    }
  ],
  "meta": {
    "total": 1,
    "limit": 20,
    "offset": 0
  }
}
```

ビデオのディスカッションやリアクションには、`attributes.postId`と`boardId`を使用してください。 post IDが空の場合は、postStatsで`sourceKey`を使用します。 ルート録音IDをPOST IDまたはチャネルIDとして使用しないでください。

### ページ設定、並べ替えおよび関連情報

プレーンオフセットを`meta.limit`だけ進めます。 次のリンクまたはカーソルがありません。 報告された`meta.total`は、現在の録画ページのサイズに戻る可能性があるため、ビデオ全体のカウントとして使用しないでください。

要求された並べ替えまたは展開を含みません。 エンドポイントは、返された記録順序を保持し、拡張されたボード、投稿、またはユーザー関係ではなく、`data[]`の記録リソースを提供します。 記録の識別子には、個別の統計情報/コメントエンドポイントを使用します。

### エラーと注意事項

| 条件 | HTTP/メッセージ | Recovery |
| --- | --- | --- |
| トークンコンテキストが正しくありません | 401、不正アクセス | [認証と役割](#authentication-and-role) |
| 数値またはページング入力が無効です | 400 | [ページングと数値入力](#paging-and-numeric-input) |
| 無効なフィールド選択 | 400;フィールドキー/値が正しくありません | [フィールドの選択](#field-selection) |
| チャンネルまたはレコーディング情報を取得できません | 503;サービスが利用できません | [サービスが利用できません](#service-unavailable) |

空のページは`data: []`を返します。 503は、チャネルが存在しないことを証明するものではありません。チャネルIDを再取得し、その設定を検査してから、結論を出してください。

専用の録画ページは`isNew=false`と`activityType=ACTIVE`を使用します。 Inspect `status`、`isDeleted`、および再生URLを個別に指定します。 削除された録画には空のURLがあります。再生は行われません。 ミリ秒のタイムスタンプには、64ビット対応の数値処理が必要です。

## エンドポイント8

**POST/チャンネル/{id}/サブスクリプション**

### 目的

ログインした学習者をチャネルに登録します。 これにより、チャネル定義や別の学習者のサブスクリプションが変更されることはありません。

| 役割 | 対象 | OAuthスコープ | サポートされているレート | サポートを含める |
| --- | --- | --- | --- | --- |
| 学習者 | サポート | 学習者:write | 1分あたり15件のリクエスト | 未サポート |
| 管理者 | 非対応 | 適用外 | 適用外 | 操作を実行できません |

### 送信前

1. **統合管理者：**&#x200B;学習者の確認:write。検出と読み取り戻しの要求にも学習者:readが必要です。
2. **管理者：**&#x200B;可視のチャンネルを準備し、チャンネルインターフェイスでソースとビデオが使用可能であることを確認します。
3. **学習者：** GET /チャンネルから目的のチャンネルを選択します。 サンプル410を`data[].id`で置き換え、書き込みと確認に同じ学習者を使用します。

### パラメーターと要求

| パラメーター | 場所 | 必須 | デフォルト | 値と処理 |
| --- | --- | --- | --- | --- |
| id | パス | 可 | なし | GETのチャンネルID /channels data[].id |

**ボディがありません。** 必須のクエリパラメーターはありません。

```http
POST https://learningmanager.adobe.com/primeapi/v2/channels/410/subscription
```

200年の事例：

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/subscription"
  },
  "meta": {
    "channel_id": "410"
  }
}
```

返されたキーは`meta.channel_id`で、アンダースコアが付いています。 サブスクリプションリソースや新しいユーザーIDではなく、ターゲットチャネルを識別します。

### 結果の確認

1. 同じ学習者でGET/チャネルを再度読み取り、必要に応じてページングを行って対象`data[].id`を見つけます。
2. そのチャネルで`attributes.isSubscribed=true`を確認します。
3. 学習者インターフェイスで、チャネルの&#x200B;**購入済みチャネル**&#x200B;を確認します。
4. タイムアウトまたはエラーの後、別のサブスクリプション要求の前にこの読み取り戻しを実行します。

### ページ設定、並べ替え、関連情報、およびエラー

書き込みにページ割り当て、並べ替え、または拡張を含めることはできません。 応答は、関連するサブスクリプションオブジェクトではなく、`data:null`とメタデータを提供します。 管理者アクセスはサポートされていません。

| 条件 | HTTP/メッセージ | Recovery |
| --- | --- | --- |
| トークンコンテキストが正しくないか、アクセスが拒否されました | 401、不正アクセス | [認証と役割](#authentication-and-role) |
| 応答フィールドの選択が無効です | 400;フィールドキー/値が正しくありません | [フィールドの選択](#field-selection) |
| リクエストが拒否されました | 400；返されたタイトルと情報を使用 | [一般的な要求エラー](#generic-request-errors) |
| リクエスト処理の失敗 | 500；内部エラーが発生しました | [一般的な要求エラー](#generic-request-errors) |
| サービスを利用できません | 503;サービスが利用できません | [サービスが利用できません](#service-unavailable) |

別のユーザーにサブスクライブするためにターゲットユーザーIDやJSON本文を追加しないでください。 メタデータ確認は、現在のサブスクリプション状態フィールドではありません。チャネル読み取りによって状態を確認します。

## エンドポイント9

**DELETE/チャンネル/{id}/サブスクリプション**

### 目的

ログインした学習者のチャンネルへのサブスクリプションを削除します。 これは購読解除アクションであり、チャネルの削除ではありません。

| 役割 | 対象 | OAuthスコープ | サポートされているレート | サポートを含める |
| --- | --- | --- | --- | --- |
| 学習者 | サポート | 学習者:write | 1分あたり15件のリクエスト | 未サポート |
| 管理者 | 非対応 | 適用外 | 適用外 | 操作を実行できません |

### 送信前

1. **統合管理者：**&#x200B;が、読み取り戻しワークフローについて学習者:writeと学習者:readを確認します。
2. **学習者：** GET /チャンネルで目的のチャンネルを見つけて、`isSubscribed`を確認します。 サンプル410を返されたチャンネルIDに置き換えます。
3. 登録解除と確認に同じ学習者を使用します。 管理者のチャネル管理コントロールは、この個人のサブスクリプションアクションとは別のものです。

### パラメーターと要求

| パラメーター | 場所 | 必須 | デフォルト | 値と処理 |
| --- | --- | --- | --- | --- |
| id | パス | 可 | なし | GETのチャンネルID /channels data[].id |

**ボディがありません。** 必須のクエリパラメーターはありません。

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/channels/410/subscription
```

説明&#x200B;**200** （204ではなく）、応答：

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/subscription"
  },
  "meta": {
    "channel_id": "410"
  }
}
```

### 結果の確認

1. GET/チャンネルを再度読み取り、必要に応じてページングを行って同じチャンネルを検索します。
2. `attributes.isSubscribed=false`を確認します。
3. 学習者インターフェイスで、チャネルが&#x200B;**購入済み**&#x200B;に表示されていないことを確認します。利用可能なチャネルの参照は、サブスクリプションとは別になっています。
4. リクエストがタイムアウトしたかエラーを返した場合は、状態を確認してから再送信してください。

### ページ設定、並べ替え、関連情報、およびエラー

ページ設定、並べ替え、または展開を含めることはありません。 管理コンテキストでは操作を実行できません。 結果は、削除されたチャネルリソースではなくメタデータになります。

| 条件 | HTTP/メッセージ | Recovery |
| --- | --- | --- |
| トークンコンテキストが正しくないか、アクセスが拒否されました | 401、不正アクセス | [認証と役割](#authentication-and-role) |
| 応答フィールドの選択が無効です | 400;フィールドキー/値が正しくありません | [フィールドの選択](#field-selection) |
| リクエストが拒否されました | 400；返されたタイトルと情報を使用 | [一般的な要求エラー](#generic-request-errors) |
| リクエスト処理の失敗 | 500；内部エラーが発生しました | [一般的な要求エラー](#generic-request-errors) |
| サービスを利用できません | 503;サービスが利用できません | [サービスが利用できません](#service-unavailable) |

Unsubscribeをチャネル構成の変更と解釈したり、応答に更新された`isSubscribed`属性が含まれていると想定したりしないでください。

## エンドポイント10

**POST/チャンネル/{id}/賛成票**

### 目的

サインインした学習者のようなものを、選択した記録投稿に追加します。

| 役割 | 対象 | OAuthスコープ | サポートされているレート | サポートを含める |
| --- | --- | --- | --- | --- |
| 学習者 | サポート | 学習者:write | 1分あたり15件のリクエスト | 未サポート |
| 管理者 | 非対応 | 適用外 | 適用外 | 操作を実行できません |

### 送信前

1. **統合管理者：**&#x200B;学習者の確認:write。検出および確認の呼び出しには学習者:readが必要です。
2. **管理者：**&#x200B;目的のチャンネルが表示され、そのビデオソースが利用可能であることを確認してください。
3. **学習者：**&#x200B;チャンネルエクスペリエンスで開くことができるビデオを選択します。 チャンネルIDはGET /channelsから、掲示板/投稿ペアはGET /channels/{id}/recordingsから取得します。
4. チャンネル410、ボード720を置き換え、93001をテストアカウントの一致する値で投稿します。 postIdに記録リソースIDを使用しないでください。

### パラメーターと要求

| パラメーター | 場所 | 必須 | デフォルト | 値と処理 |
| --- | --- | --- | --- | --- |
| id | パス | 可 | なし | GET/チャンネルのチャンネルID。 投稿の選択には使用されません。`boardId`と`postId`がこれを行います。APIはこのチャネルに属しているかどうかを確認しません |
| boardId | クエリ | 可 | なし | 記録attributes.boardIdの一致 |
| postId | クエリ | 可 | なし | recording attributes.postIdの一致。必要に応じてpostStatsで解決 |

**ボディがありません。** 両方のクエリパラメーターを実際の識別子で送信します。

```http
POST https://learningmanager.adobe.com/primeapi/v2/channels/410/upvote?boardId=720&postId=93001
```

200年の事例：

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/upvote?boardId=720&postId=93001"
  }
}
```

### 結果の確認

1. 代わりの識別子と同じ学習者を使用して、boardId=720およびpostId=93001のGET /channels/410/postStatsをリクエストします。
2. `meta.isLiked=true`を確認します。 POSTレスポンス自体にそのステートは含まれません。
3. 必要に応じてGET /channels/likedを読み取り、必要に応じてページングを行い、`meta.likedPostIds`でPOST IDを探します。
4. 学習者インターフェイスで、ビデオの&#x200B;**いいね！**&#x200B;コントロールまたは一致するエントリを&#x200B;**いいね！**&#x200B;で確認します。
5. タイムアウトまたはエラーが発生した後、同じ動作を再度試みる前に現在の状態を確認してください。

### ページ設定、並べ替え、関連情報、およびエラー

書き込みにページ割り当て、並べ替え、または拡張を含めることはできません。 応答で投稿も録音も展開されません。 管理コンテキストはサポートされていません。

| 条件 | HTTP/メッセージ | Recovery |
| --- | --- | --- |
| 必要なクエリパラメーターがありません | 400;パラメーターがありません。source.infoの名前はboardIdまたはpostIdです。 | [クエリパラメーターがありません](#missing-query-parameters) |
| トークンコンテキストが正しくありません | 401、不正アクセス | [認証と役割](#authentication-and-role) |
| 応答フィールドの選択が無効です | 400;フィールドキー/値が正しくありません | [フィールドの選択](#field-selection) |
| 投票の要求を完了できません | 400；一般的なエラーです。 入力した内容を確認します。 | [一般的な要求エラー](#generic-request-errors) |

ターゲットポストは、チャンネルパスのみではなく、ボード/ポストのペアによって選択されます。 リストされている投稿IDは、アクセス許可ではありません。 呼び出し元の状態を確認するために、グローバルなlike-count変更のみを使用しないでください。同じ学習者で`isLiked`を使用します。

## エンドポイント11

**DELETE/チャンネル/{id}/賛成票**

### 目的

ログインした学習者の「いいね！」を録音投稿から削除します。 この操作で、投稿、録音またはチャンネルが削除されることはありません。

| 役割 | 対象 | OAuthスコープ | サポートされているレート | サポートを含める |
| --- | --- | --- | --- | --- |
| 学習者 | サポート | 学習者:write | 1分あたり15件のリクエスト | 未サポート |
| 管理者 | 非対応 | 適用外 | 適用外 | 操作を実行できません |

### 送信前

1. **統合管理者：**&#x200B;は、検出と確認のワークフローについて学習者:writeと学習者:readを確認します。
2. **学習者：**&#x200B;は、選択したチャンネルとレコーディングを識別します。 チャンネル/レコーディングリードから一致するチャンネルID、ボードID、およびpostIdを取得します。現在のlike状態が必要な場合は、postStatsを検査します。
3. サンプルチャンネル410、ボード720を交換し、93001をポストしてください。 削除と読み取りに同じ学習者を使用します。

### パラメーターと要求

| パラメーター | 場所 | 必須 | デフォルト | 値と処理 |
| --- | --- | --- | --- | --- |
| id | パス | 可 | なし | GET/チャンネルのチャンネルID。 投稿の選択には使用されません。`boardId`と`postId`がこれを行います。APIはこのチャネルに属しているかどうかを確認しません |
| boardId | クエリ | 可 | なし | 記録attributes.boardIdの一致 |
| postId | クエリ | 可 | なし | 記録の属性.postIdの一致 |

**ボディがありません。** 両方のクエリパラメーターが必要です。

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/channels/410/upvote?boardId=720&postId=93001
```

説明&#x200B;**200** （204ではなく）、応答：

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/upvote?boardId=720&postId=93001"
  }
}
```

### 結果の確認

1. 同じ掲示板/投稿のペアと学習者のpostStatsを読み取り、`meta.isLiked=false`を確認します。
2. リンクされた投稿リストを使用している場合は、GET /channels/likedをページ化し、対象の投稿が`meta.likedPostIds`にないことを確認します。
3. 学習者インターフェイスでビデオの&#x200B;**いいね**&#x200B;コントロールを確認します。 グローバルな「いいね！」数の変化のみから成功を推測しないでください。
4. エラーまたはタイムアウトが発生した後、再試行する前に状態を確認してください。

### ページ設定、並べ替え、関連情報、およびエラー

ページ設定、並べ替え、または展開を含めることはありません。 この応答は、削除されたリソースや更新された類似の状態を提供しません。 管理者アクセスはサポートされていません。

| 条件 | HTTP/メッセージ | Recovery |
| --- | --- | --- |
| 必要なクエリパラメーターがありません | 400;パラメーターがありません。source.infoの名前はboardIdまたはpostIdです。 | [クエリパラメーターがありません](#missing-query-parameters) |
| トークンコンテキストが正しくありません | 401、不正アクセス | [認証と役割](#authentication-and-role) |
| 応答フィールドの選択が無効です | 400;フィールドキー/値が正しくありません | [フィールドの選択](#field-selection) |
| 投票の削除を完了できません | 400；一般的なエラーです。 入力した内容を確認します。 | [一般的な要求エラー](#generic-request-errors) |

チャネルパスIDは、一致するボード/ポストペアを置き換えません。 選択したレコーディングからそれらの識別子を保持し、他のターゲット学習者を選択するためにJSON本文を送信しません。

## エンドポイント12

**POST/チャンネル/{id}/ビュー**

### 目的

ログインした学習者の記録投稿の表示を送信します。 このイベントでは、現在の学習者とサーバーの時刻が使用されます。クライアントが選択したビュータイムスタンプや成績は使用できません。

| 役割 | 対象 | OAuthスコープ | サポートされているレート | サポートを含める |
| --- | --- | --- | --- | --- |
| 学習者 | サポート | 学習者:write | 1分あたり15件のリクエスト | 未サポート |
| 管理者 | 非対応 | 適用外 | 適用外 | 操作を実行できません |

### 送信前

1. **統合管理者：**&#x200B;は、学習者:writeと学習者:readが識別子を検出して読み取ることを確認します。
2. **管理者：**&#x200B;チャンネルインターフェイスを使用して、チャンネルの可視性、ソース、および意図されたビデオを確認し、**今すぐテスト**&#x200B;します。
3. **学習者：** GET /channelsからチャンネルIDを取得し、GET /channels/{id}/recordingsから選択したレコーディングのboardIdとpostIdを取得します。 サンプル410、720、93001を置き換えます。
4. チャネルリストの各リクエストではなく、承認された学習者のワークフローで、実際のビデオビューインタラクションのビューを送信します。 補正前と補正後を比較する必要がある場合は、まず学習者の既存の表示済み投稿のエントリを確認してください。

### パラメーターと要求

| パラメーター | 場所 | 必須 | デフォルト | 値と処理 |
| --- | --- | --- | --- | --- |
| id | パス | 可 | なし | GET/チャンネルのチャンネルID。 投稿の選択には使用されません。`boardId`と`postId`がこれを行います。APIはこのチャネルに属しているかどうかを確認しません |
| boardId | クエリ | いいえ、トラッキングを要求する必要があります | 空の文字列 | 記録attributes.boardIdの一致 |
| postId | クエリ | いいえ、トラッキングを要求する必要があります | 空の文字列 | 記録の属性.postIdの一致 |

**ボディがありません。 boardIdとpostIdの両方を送信します。** いずれの値も指定しない場合でも、ビューを記録せずに200を返すことができます。

```http
POST https://learningmanager.adobe.com/primeapi/v2/channels/410/view?boardId=720&postId=93001
```

200年の事例：

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/view?boardId=720&postId=93001"
  }
}
```

### 結果の確認

1. 同じ学習者とGET/チャンネル/表示を読み、必要に応じて結果を確認します。
2. ターゲットの投稿の`meta.viewedPosts[].postId`を検索し、`viewedAtMs`を確認します。 前のエントリを記録した場合は、返されたタイムスタンプを比較します。
3. このエントリが存在しないか変更されていない場合は、学習者インターフェイスでクエリ識別子と目的のビデオの両方を確認します。 POSTの200応答を、ビューが保存されたことを確認したものとして扱わないでください。

表示済み投稿の応答内の説明的な読み返しエントリ：

```json
{
  "data": null,
  "meta": {
    "viewedPosts": [
      {
        "postId": "93001",
        "viewedAtMs": 1795348800000
      }
    ],
    "total": 1
  }
}
```

### ページ設定、並べ替え、関連情報、およびエラー

書き込みにページ割り当て、並べ替え、または拡張を含めることはできません。 応答にビューイベントリソース、タイムスタンプ、または永続性インジケーターが含まれていません。 管理コンテキストが操作を呼び出せません。

| 条件 | HTTP/メッセージ | Recovery |
| --- | --- | --- |
| トークンコンテキストが正しくありません | 401、不正アクセス | [認証と役割](#authentication-and-role) |
| 応答フィールドの選択が無効です | 400;フィールドキー/値が正しくありません | [フィールドの選択](#field-selection) |
| 200応答が返されましたが、ビューのエントリが確認されていません | 結果チェックが必要です。成功の保証ではありません。 | [追跡結果の表示](#view-tracking-result) |

要求がまだ200を返す間は、トラッキングの失敗を抑制できます。 boardId/postId値が欠落していると、トラッキングをスキップできるため、信頼性の高いエラー信号になりません。 userId、nowMs、ウォッチ期間、完了ステータス、またはグレーディングフィールドをリクエスト本文として送信しないでください。この操作では、これらを受け入れません。

格納された`viewedAtMs`は表示タイムスタンプであり、完全な再生または正式な完了の証明ではありません。

## エラーのトラブルシューティング

**HTTPステータス**&#x200B;と`title`および任意の`source.info`を一緒に読み取ります。 エラー本文では、トップレベル`status`、`title`、`source`およびその他のオプションの詳細を使用できます。 すべての応答に`code`を含める必要はありません。また、すべてのエラーが`meta.error`未満であることを前提としないでください。

無効、期限切れ、または必要なスコープを持たないトークンは、本文、パラメーター、またはページングのチェックが実行される前に、最初にHTTP 401およびタイトル`Execution Error`で拒否されます。 トークンが受け入れられると、形式が正しくない本体、必要なクエリパラメーターの欠落、ページングエラーがリクエストエラーとして報告されます。 コメントの送信前にコメントテキストがチェックされますが、書き込み後に応答フィールドの選択に失敗する場合があります。 書き込みの完了が不確かな場合は、再試行する前に書き込みの結果を確認してください。

### 認証と役割

**HTTP 401; title: Unauthorized Access.**

1. **開発者：**&#x200B;地域のホストと承認ヘッダーを確認してください。 管理者コンテキストトークンではなく、目的のアカウントとログインした学習者のアクセストークンを使用します。
2. **統合管理者：** **アプリケーション**&#x200B;を開き、アプリケーションの選択したスコープを確認し、意図した操作について学習者:readまたは学習者:writeを確認します。 書き込みと確認のワークフローには、対応する両方の権限が必要です。
3. **開発者：**&#x200B;は、通常のOAuthワークフローを使用して正しい学習者コンテキストトークンを取得または承認してから、適切な要求を再試行してください。 API参照のロールセレクターを変更しても、トークンの権限は変更されません。
4. **管理者は、コンテンツアクセスの確認も必要な場合があります。**&#x200B;**チャネル設定**、チャネルの&#x200B;**学習者に表示**&#x200B;設定、および対象の学習者が視聴できる対象ビデオを確認してください。

管理者のコンテンツチェックでは、不正な形式のトークン、期限切れトークン、または間違ったコンテキストトークンは修復されません。 作成者は、OAuth付与を上書きしたり、これらのエンドポイントに対してサポートされている管理者アクセスを作成したりすることはできません。

### 注釈テキスト

**HTTP 400; title：無効な要求です。 URL、パラメーター、およびヘッダーを確認してください。source.info:コメントテキストが必要です。**

エラー本文の省略形：

```json
{
  "title": "Bad request. Check url, params and headers",
  "source": {
    "info": "Comment text is required"
  }
}
```

1. **開発者：** Content-Type: application/jsonとトップレベルのテキストを含むJSONオブジェクトを使用してください。
2. **開発者：**&#x200B;は、空白でないJSON文字列を指定します。 テキスト値が非表示になっている場合は、データ/タイプ/属性ラッパーを削除します。
3. **開発者：**&#x200B;テキストが空白だけでないことを確認してください。 コメントテキストの代わりにnullや別のJSON型を使用しないでください。
4. **開発者：**&#x200B;テストアカウント掲示板/投稿のペアに対して修正された要求を再送信し、コメントの読み取りや学習者のディスカッションで確認してください。

管理者、作成者、統合管理者のUI設定で、見つからない、または空白のリクエストテキストが修正されない。 学習者の&#x200B;**ディスカッションの開始**&#x200B;セクションではターゲットビデオを確認できますが、API本文は修正されません。

### JSON本文

**HTTP 400; title：属性/本文に指定された形式が無効です。入力ペイロードを確認してください。**

1. **開発者：**&#x200B;本文が有効なJSONであることを確認します。プロパティ名と文字列値は引用符で囲まれ、末尾にカンマが付けられておらず、プログラミング言語のコメントが付いていないことを確認します。
2. **開発者：** JSON配列またはJSON:APIエンベロープではなく、[コメント作成](#endpoint-5)の下にある貼り付け可能なフラットオブジェクトを使用します。
3. **開発者：** Content-Type: application/jsonを設定します。 path/query識別子はテキスト本文の外側に配置します。
4. **開発者：**&#x200B;はペイロードを修正し、もう一度テストしてください。 以前に別の試行がタイムアウトした場合は、コメントの重複を避けるために、最初にディスカッションを確認します。

無効なJSONを修復する管理者または作成者UIの変更はありません。 アプリケーションのスコープは本文の構文が正しくありません。開発者がこの修正を所有しています。

### メディアタイプ

**HTTP 400;タイトル：サポートされていないメディアの種類です。**

1. **開発者：**&#x200B;次のAcceptを使用して、ドキュメント化された応答型を要求してください： application/vnd.api+json;charset=UTF-8。
2. **Developer:** POST /channels/{id}/commentsの場合、Content-Type: application/jsonを送信します。
3. **開発者：**&#x200B;は、5つのボディなしエンゲージメント操作を、発明されたJSONリクエスト本文から解放します。
4. **開発者：**&#x200B;テストアカウントで正しい形式の要求を繰り返し、必要に応じて書き込みの読み取りチェックを実行します。

管理者、作成者、統合管理者のアカウント設定で、必要なメディアタイプを変更できない。 コンテンツの権限を変更するのではなく、リクエストヘッダーを修正します。

### ページングと数値入力

**HTTP 400；数値形式のエラーでは、汎用エラーを使用できます。 入力した内容を確認します。 誤ったページ[制限]で使用できるページ制限を超えています。**

1. **開発者：**&#x200B;は4つのページ操作で標準の制限とオフセットを使用します。 ページ[制限]、ページ[オフセット]、およびページ[カーソル]を削除します。 これらのページは選択されません。
2. **開発者：**&#x200B;は、制限1 ～ 500および実用的な負でないオフセットを使用して整数を送信します。 整数以外の文字または範囲外の整数は、有効なリクエスト値ではありません。
3. **開発者：** meta.limitおよびmeta.offsetを指定された場所で検査するか、リンク済み/表示済みリストに対して適用されたリクエスト制限を追跡します。 負のオフセットを指定した場合は、0が返されます。最初のページより前のページは要求されません。
4. **開発者：**&#x200B;小さなページステップでオフセットを進め、空のページが返されると停止します。 オフセット演算がオーバーフローする可能性のある極端なオフセットは避けてください。

リクエストパラメーター名を修正したり、チャネルのページング制限を増やしたりするための管理者または作成者UIコントロールがありません。 特に、page[limit]=20の「ページ制限を超えました」というエラーは、正しいプレーン制限が10に制限されていることを意味するものではありません。

### フィールドの選択

**HTTP 400; title:フィールドキーが正しくないか、フィールド値が正しくありません。**

1. **開発者：**&#x200B;は、フィールド[チャネル]、フィールド[チャネル記録]、フィールド[チャネル注釈]などの正しいセレクターモデルを使用してください。
2. **開発者：**&#x200B;セクション6から正確なフィールド名を選択してください。 属性IDを関係パスに変換しないでください。また、フィールドでメタデータリストにフィルターを適用しないでください。
3. **開発者：**&#x200B;セレクターを書き込みに添付する前に、GETでテストしてください。 次のアクションで必要になったときに、boardId、postId、sourceKeyを保持します。
4. **開発者：**&#x200B;書き込みによってフィールド選択エラーが返された場合は、再試行する前に、結果のサブスクリプション（「いいね！」、「コメント」、または「表示」）を確認してください。 変更が既に発生している可能性があります。

管理者または作成者が設定されていないと、文書化されていない応答フィールドが作成されます。 開発者は、セレクターと応答のナビゲーションを所有しています。追加のOAuth付与を行っても、スペルミスがあるフィールドは修正されません。

### サービスを利用できません

**HTTP 503; title: Service Unavailable.**

1. **開発者：**&#x200B;地域ホストと目的のエンドポイントを確認してください。 読み取りを繰り返す前に一時停止します。オブジェクトが存在しないことを示す証拠として503を解釈しないでください。
2. **開発者：**&#x200B;は、読み取りが利用可能になったときに、GET /channelsを介してチャンネルIDを取得し、GET /channels/{id}/recordingsを介してそのレコーディング識別子を取得し直します。
3. **管理者：** **チャネル設定**&#x200B;を検査します。ターゲットチャネルの表示、ソースURL、および同期設定です。 **今すぐテスト**&#x200B;を使用して、目的のソースビデオが引き続き利用できることを確認します。
4. **学習者と管理者：**&#x200B;学習者チャンネルインターフェイスで同じビデオを確認してください。 必要に応じて目的のソース設定を復元します。単にエラーを抑制するためにアクセスを拡大しないでください。
5. **開発者：**&#x200B;問題が解決しない場合は、墨消しされたリクエストの詳細、レスポンスのステータス/タイトル、および利用可能なリクエストの識別子をサポートにお問い合わせください。 書き込みに失敗した場合は、次に書き込みを試みる前に結果を確認してください。

統合管理者は必要に応じてアプリケーション/トークンの設定を確認できますが、ソース/ビデオチェックでは無効なトークンは修復されません。 作成者は、チャネルソースを管理したり、アプリケーション権限を上書きしたりしません。

### 一般的な要求エラー

**要求は、一般的なエラーでHTTP 400を返すことができます。 入力した内容を確認します。 または内部エラーが発生しました サブスクリプションの要求も、「 An internal error occurred 」というHTTP 500を返す場合があります。 実際に返されたHTTPステータスを使用します。**

1. **開発者：**&#x200B;メソッド、地域パス、サポートされているパラメーター名、および要求の形式を確認してください。 フラットテキスト本文はコメントにのみ使用し、他のエンゲージメントの書き込みには本文を使用しません。
2. **開発元：**&#x200B;新しいチャンネルとレコーディングの識別子を取得します。 boardIdとpostIdがこのワークフロー用に選択された記録に属していることを確認します。生成された記録リソースIDを置き換えないでください。
3. **学習者：**&#x200B;目的のチャネルやビデオを開き、関連するサブスクリプション、類似のコントロール、またはディスカッションの結果を確認してから、書き込みを再試行してください。
4. **管理者、対象のコンテンツが利用できない場合：** **チャネル**、可視性、ソース設定を検査し、**今すぐテスト**&#x200B;します。 作成者の役割では、チャネルの可用性を修復したり、API操作を承認したりすることはできません。
5. **統合管理者。トークンコンテキストまたは付与を確認する必要がある場合：** **アプリケーション**&#x200B;と有効な学習者認証を確認します。 一般的なエラーは、より多くの権限が必要であることを意味しないと仮定しないでください。
6. **開発者：**&#x200B;サポートされている要求と対象が正しいにもかかわらずエラーが解決しない場合は、墨消しされた詳細をサポートに共有してください。 書き込みの繰り返しは避け、結果が不確かな間に行う。

一般的なタイトルでは、特定の原因は特定されません。 書き込み後の応答フィールドエラーも、結果を最初に確認する理由の1つです。

### クエリパラメーターがありません

**HTTP 400; title:パラメーターがありません。source.infoはboardIdまたはpostIdを識別します。**

boardIdが見つからない場合の省略例：

```json
{
  "title": "Missing Parameter",
  "source": {
    "info": "boardId"
  }
}
```

1. **開発者：**&#x200B;が報告されたパラメーター名を読み取り、boardIdとpostIdの両方をPOST/DELETE/channels/{id}/upvoteに送信します。
2. **開発者：**&#x200B;選択したチャンネルまたはレコーディング属性からboardIdを取得し、GET /channels/{id}/recordingsからpostIdを取得します。 postIdが空の場合は、postStatsに対応するboardId/sourceKeyを使用し、返された場合にのみmeta.postIdを使用します。
3. **Developer:**&#x200B;は、JSON本文ではなく識別子をクエリに含め、GET /channelsからのチャンネルパスIDを保持します。
4. **開発者：**&#x200B;は、修正されたリクエストをテストし、同じ学習者とのpostStatsを通じてisLikedを確認します。

管理者、作成者、統合管理者のUI設定で、クエリパラメーターが指定されていません。 ビデオ自体が使用できない場合、管理者は&#x200B;**今すぐテスト**&#x200B;でチャンネルソースを確認できますが、これは要求の修正とは別です。

### 空または未完了の読み取り

**200応答でも、コンテンツまたは応答ナビゲーションの確認が必要な場合があります。**

1. **開発者：**&#x200B;は、リソースの適切なエンベロープを読み取りました：データ[]。自動記録リソースには[]が含まれ、IDおよび統計のマーク付き/閲覧にはメタが含まれます。 データ:nullをオブジェクトが見つからないエラーとして解釈しないでください。
2. **開発者：**&#x200B;は、クリーンな呼び出しまたはサポートされているプレーンページング値を使用します。 選択したチャンネルIDと、それに対応するレコーディングボード/POST識別子を確認します。
3. **管理者：**&#x200B;チャネル機能の確認、**学習者に表示**、ソースコンテンツの確認、**今すぐテスト**。 記録セットが入力されていない場合、APIでアクティブなチャネルが存在する可能性があります。
4. **学習者：**&#x200B;は、同じビデオとそのディスカッションを検証します。 修正された最初から20のコメントの結果は、完全なディスカッションの書き出しではありません。
5. **開発者：**&#x200B;は、返された情報とアクティビティがないことを区別します。 meta.postIdを使用しない統計情報は未解決にできます。記録合計は現在のページのみを示すことができ、自動アクティビティ情報は不完全になる可能性があります。

組み立てられた識別子に対して婚約書き込みを提供しない。または、リンケージがないことが、関連するオブジェクトが存在しないことを示す証拠として扱う。

### 追跡結果の表示

**POST/チャンネル/{id}/viewは、保存されたビューなしで200を返すことができます。**

1. **開発者：**&#x200B;は、選択したレコーディングから空でないboardIdとpostIdの両方を送信します。 チャネルIDのみ、クエリ値の欠落、または発明された本文は、意図されたトラッキングを要求しません。
2. **開発者：**&#x200B;は、同じ学習者とGET /チャネル/閲覧を読み取ります。 結果をページ表示して、ターゲットのpostIdとそのviewedAtMsを見つけます。
3. **学習者および管理者：**&#x200B;目的のビデオがチャネルで開けることを確認します。 管理者は可視性/ソース構成を確認し、コンテンツが利用できない場合は&#x200B;**今すぐテスト**&#x200B;します。
4. **開発者：**&#x200B;エントリが存在しないか変更されていない場合は、再試行する前に、墨消しされた要求の詳細で調査してください。 POSTの応答に持続性インジケーターがないため、トラッキングの失敗を抑制できます。
5. **開発者：**&#x200B;は、クライアントが選択したnowMs、userId、完了結果、またはgradeを本文として指定しません。 ビュートラッキングでは、現在の学習者とサーバーの時刻が使用されます。

確認されたビューのタイムスタンプは、完全な再生または正式な完了結果の証明ではありません。

## 重要な使用上の注意

- **学習者のみ：**&#x200B;すべての12操作には学習者コンテキストが必要です。 管理者は、これらのエンドポイントではなく、インターフェイスを介してチャネルを管理します。
- **One JSON-body write:**&#x200B;コメントの作成は、フラットテキストオブジェクトを使用し、201を返します。 残りの5件の契約書書き込みには、両方のDELETE処理を含め、本文とリターン200がありません。
- **正しいIDファミリ：**&#x200B;チャネルID、録音リソースID、ソース録音ID、投稿ID、掲示板ID、コメントID、およびユーザーIDを交換することはできません。 セクション5の探索マップを使用します。
- **要求されたインクルードがありません：**&#x200B;自動挿入されたレコーディングでは、インクルードパスが確立されません。 これらのモデルには、ネストされた関係や多相関係の拡張はありません。
- **プレーンページング：**&#x200B;制限/オフセットを使用します。 links.nextまたはカーソルは生成されず、ページ位置は永続的な同期チェックポイントではありません。
- **不完全な自動記録セット：**&#x200B;さらにビデオが必要な場合は、専用の記録ページを使用します。 カウンタとアクティビティフラグは、完全なエクスポートまたは未読の状態のフィードではありません。
- **固定コメントページ：**&#x200B;このエンドポイントを介して取得されるコメントは、最初の20件のみです。 学習者のディスカッションで、最初のページ以外に投稿されたコメントを確認します。
- **発信者固有の「いいね！」とビュー：**&#x200B;これらの操作は、ターゲットユーザーIDを受け入れません。 リンクされた投稿のリストはチャネル録画よりも範囲が広く、アクセステストではありません。
- **書き込み確認に現在の状態がありません：**&#x200B;関連するリソースまたはメタデータを再度読み取りました。 サブスクリプションの回答にはmeta.channel_idが特定されます。投票、コメント、ビューの回答には、個別の確認が必要です。
- **結果の最初の再試行：**&#x200B;応答選択エラーは、適用された書き込みに続いて発生する可能性があり、表示エラーは200応答によって非表示になる可能性があります。 別の操作を行う前に状態を確認してください。
- **64ビット時間処理：**&#x200B;エポックミリ秒を、秒や32ビット整数ではなくミリ秒として扱います。 省略されたタイムスタンプ属性を0で置き換えずに処理します。

## 共通ワークフローの作成

### すべてのビュー、サブスクライブ済みビュー、いいね！ビューを作成

1. プレーンページングでGET/チャンネルを読み取り、各チャンネルのdata[].id、name、boardId、isSubscribedを保持します。
2. 自動的に提供されるchannelRecordingオブジェクトをattributes.channelIdを介して関連付け、各リソースのタイプ/ID IDを保持します。 追加のビデオが必要な場合は、専用の録画ページを取得します。
3. isSubscribed=trueのチャネルから&#x200B;**Subscribed**&#x200B;をビルドします。リスト要求には、サポートされている購読専用フィルターがありません。
4. GET /channels/likedを読み取り、そのメタデータリストをページ化し、likedPostIdsを使用可能なrecording attributes.postId値と比較します。
5. 一致する利用可能なチャンネル録画からのみ&#x200B;**いいね！済み**&#x200B;を作成します。 リンクされたIDリストだけでは、ビデオのメタデータが提供されたり、現在のアクセスが証明されたりすることはありません。
6. 事前のエンゲージメントが必要な場合は、GET /channels/viewedを読み、viewedPosts[].postIdをそれらのレコーディング属性と一致させます。

これらの呼び出し側に固有のビューには、インクルードパスまたはユーザーのターゲットパラメータは必要ありません。

### ビデオの詳細とディスカッションビューの作成

1. GET /channelsからチャンネルIDを選択し、GET /channels/{id}/recordingsからビデオを選択します。
2. レコーディングのboardId、postId、sourceKey、再生URL、および削除状態を保持します。 postIdが空の場合は、同じboardId/sourceKeyを使用してpostStatsで解決します。推測されたpost IDで書き込みを有効にしないでください。
3. ボード/ポスト・ペアのpostStatsを読み取り、指定されたカウントとisLiked状態をメタから表示します。
4. そのペアに関するコメントを読む。 指定されたテキスト、userName、イニシャル、作成日を表示します。一般的な名前のフォールバックと最初から20までの制限が考慮されます。
5. 返された再生URLは、ソースのアクセスコントロールに従い、空でないURLを持つ削除されていない使用可能なレコーディングに対してのみ使用します。
6. 実際のビューエンゲージメントについては、no-body viewリクエストを送信し、投稿のviewedAtMsを個別に確認してください。
7. 学習者が投稿を選択した場合に、フラットなJSONコメントを送信し、そのコメントをコメント読み上げまたはディスカッションの開始で確認します。

架空の識別子での読み取り例：

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/recordings?limit=20&offset=0
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&postId=93001
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001
```

### 契約変更をすべて確認

| 変更 | 読み取り戻し要求 | 確認事項 | 学習者UIのチェック |
| --- | --- | --- | --- |
| 登録 | GET/チャネル。ターゲットidを特定します。 | attributes.isSubscribed=true | 登録済みのチャネル |
| 登録解除 | GET/チャネル。ターゲットidを特定します。 | attributes.isSubscribed=false | 登録済みのチャンネルから削除されました |
| いいね | GET /channels/{id}/postStatsと対応するboardId/postId | meta.isLiked=true、オプションのlikedPostIds確認 | 「コントロール」または「いいね！」タブなどのビデオ |
| いいね！を削除 | GET /channels/{id}/postStatsと対応するboardId/postId | meta.isLiked=false、オプションのlikedPostIds確認 | ビデオ類似コントロール |
| コメントを追加 | GET /channels/{id}/commentsとboardId/postIdが一致しています | 新しいコメントテキストとコメントテキスト（最初の20件のみ） | ビデオ開始のディスカッション |
| トラックビュー | GET /channels/viewed | postIdとviewedAtMsの一致 | 目的のビデオを開くことができることを確認します。APIの永続性は、引き続き読み取りバックが必要です |

すべての確認リクエストには、学習者:readと書き込みに使用した同じ学習者が必要です。 ターゲットが最初のページにない場合にリストをページ化します。 管理者UIまたは作成者UIのアクセス権で学習者コンテキストが置き換えられることはありません。

### 記録メタデータを更新

1. 現在のチャネルリストを読み取り、そのチャネルIDを取得します。
2. 選択した各チャンネルに対して、プレーンリミット/オフセットを使用して連続する専用の録音ページを取得します。
3. 返された記録リソースIDを保持し、結果内のタイプ/IDによってリソースを一致させます。 他の識別子を分割してIDを生成しないでください。
4. ページの変更、フィールドの省略、記録の削除、および重複する自動アクティビティリソースを考慮します。 recordingCount、isNew、activityType、またはオフセットを変更フィードチェックポイントとして扱わないでください。
5. 共有されたビデオ表示情報とは別に、学習者固有のサブスクリプション（いいね！や表示したメタデータ）を更新します。 キャッシュを通じて他の学習者のエンゲージメント状態を漏洩しないでください。

## 問題を解決してローンチの準備をする

### 設定と要求のチェックリスト

| 所有者 | Check | 準備完了 |
| --- | --- | --- |
| 統合管理者 | 出願の登録及び交付 | 必要な学習者の読み取り/書き込み権限が選択されています。管理者トークンはチャネル操作には使用されません。 |
| 開発者 | 地域のリクエスト | 認証と要求は、アカウントに割り当てられたホストを使用します |
| 管理者 | チャンネル設定 | 機能が有効になり、意図された表示セット、ソースパス今すぐテスト、ビデオが利用可能 |
| 学習者と管理者 | 学習者の経験 | 対象のテスト学習者がチャンネルを検索して、ビデオを開くことができます |
| 開発者 | 識別子検出 | チャネル、掲示板、投稿、記録、およびユーザーIDは、文書化された応答場所から取得されます |
| 開発者 | リソースナビゲーション | データ、属性、含まれる属性、およびメタは個別に処理されます。タイプ/id照合が使用されます |
| 開発者 | ページネーション | 単純な制限/オフセットが使用されます。返された制限が優先され、次のリンクまたはカーソルは想定されません。 |
| 開発者 | コメントの依頼 | フラットな空白以外のテキストJSON、application/jsonおよび201の成功処理 |
| 開発者 | ボディなし書き込み | サブスクリプション、高評価、およびビュー追跡では、JSON本文のないドキュメント化されたパス/クエリを使用します |
| 開発者 | 書き込みの確認 | サブスクリプション/いいね！/コメント/ビューの結果は、再試行する前に同じ学習者で確認されます |
| 開発者 | エラー処理 | HTTPのステータス、タイトル、オプションの情報は、1つの固定エラーエンベロープを必要とせずに読み取られます |
| 開発者 | 数値処理 | エポックミリ秒と数値チャネル/ボードIDは、32ビットのタイムスタンプフィールドに強制的に入力されません |
| 開発者 | プライバシー | トークン、ソース認証の詳細、個人情報、制限されたURLが共有ログから墨消しされます。 |

### 一般的な症状を解決する

| 現象 | 最初のリクエストの確認 | 該当するUI所有者/チェック |
| --- | --- | --- |
| 学習者ナビゲーションにチャネルが表示されない | 利用可能なチャネルを読み、地域の学習者コンテキストを確認 | 管理者：チャネル機能、学習者に表示、および少なくとも1つの使用可能なビデオ |
| チャンネルが戻りましたが、ビデオが表示されません | Inspectを別途含めて、専用の録画ページをリクエストする | Administrator:ソースURL、今すぐテスト、同期設定 |
| リンクされたIDがビデオと一致しない | postIdを比較します。記録データではありません。利用可能な記録メタデータを使用します。 | 学習者：「いいね！」タブ、管理者：ビデオの使用予定 |
| APIの結果にコメントがありません | ボード/ポストペアを確認し、最初と20の制限を記憶します | 学習者：ディスカッションを開始します。重複した投稿を再送信しないでください。 |
| 統計情報がゼロで、POST IDがありません。 | 録音識別子を再取得し、必要に応じてソースキー解決を使用します | 学習者：対象のビデオ、管理者：ソース/ビデオの可用性 |
| サブスクリプションの応答に状態が表示されません | チャネルリストからisSubscribedを読み取ります | 学習者：「登録済み」タブ |
| ビューPOSTで200が返されるが、ビューが確認されない | boardIdとpostIdの両方を送信し、同じ学習者に対してviewedPostsを読み取ります | 学習者/管理者：ビデオアクセス、持続性を個別に調査 |
| JSON、ヘッダー、またはクエリ名が無効です | リクエストの書式を修正する | 管理者や作成者のUIの修正はありません。開発者がリクエストを所有します。 |

## CSV に関する FAQ

**管理者は管理者:readまたは管理者:writeとチャネルAPIを呼び出せますか？**
掲示板で 12の操作はすべて学習者のみです。 管理者はチャンネルインターフェイスを使用して、チャンネルの定義と設定を管理します。 UIでユーザーの管理者ロールを使用しても、学習者コンテキストトークンは変更されません。また、管理者トークンは学習者トークンスーパーセットでもありません。

**作成者は、これらのエンドポイントを使用してチャネルを作成または構成できますか？**
掲示板で チャネルの作成、ソース、可視性、同期は、管理者インタフェースのタスクです。 これらのAPIはこれらの書き込みを提供せず、作成者の権限はこれらの書き込みを承認しません。

**チャネルID、掲示板ID、投稿IDはどこで取得できますか？**
チャンネルにはGET /channels data[].idを使用し、ボードには選択したチャンネル/recording attributes.boardIdを使用します。 GET /channels/{id}/recordings attributes.postIdを投稿に使用します。 postIdが空で、sourceKeyが指定されている場合は、そのboardId/sourceKeyでpostStatsを使用し、返されたらmeta.postIdを読み取ります。 完全な地図は第5節にある。

**ビデオを取得するにはinclude=recordingsが必要ですか？**
掲示板で GET/チャンネルは、利用可能な場合、含まれているレコーディングリソースを自動的に提供します。 要求されたインクルード拡張はサポートされていません。 連続するページに専用の録音エンドポイントを使用します。これらの操作には、掲示板、投稿、ユーザー、ネスト化、またはポリモーフィックインクルードパスはありません。

**成功した応答にデータが含まれる理由:null**
一部の操作では、リンクされたID、表示されたエントリ、統計、サブスクリプションの確認など、リソースではなくメタで情報が返されます。 コメント、投票、およびビューの書き込みでは、links.selfを含むデータ:nullが返され、リソースが作成されません。 正しい対応場所を読み、適切な確認GETを使用してください。

**JSON:API data/type/attributes本文をコメントに使用できますか？**
掲示板で Content-Type: application/jsonを使用して、トップレベルのテキストを含むフラットなJSONオブジェクトを送信します。 コメントの作成に成功すると201が返されます。 他の5つの契約書書き込みには本文がありません。

**コメントページ2をリクエストしたり、コメントの上限を変更したりすることはできますか？**
このチャネル操作では使用できません。 オフセット0の固定された最初の20個のコメントを取得し、ページングまたは並べ替えのパラメーターを表示しません。 学習者ビデオのディスカッションの開始セクションで、最初の結果以外のコメントを確認します。コメントが投稿されなかったと推測しないでください。

**チャネル制限が500をサポートしている場合、ページ[制限]=20が失敗するのはなぜですか？**
これらのエンドポイントでは、page[limit]ではなく、通常の制限が使用されます。 ページ[...]の名前はページを制御しないため、別のページ制限を超えるエラーが発生する可能性があります。 削除して、limit=20または別のサポートされている通常の値を送信します。

**申し込み済みのチャンネルのみ、またはフィルター付きの「いいね！」付きの録画のみをリクエストできますか？**
これらのビューに対してサポートされているフィルタはありません。 meta.likedPostIdsを使用可能な記録属性.postId値と比較して、チャンネルのisSubscribed値とLikedからSubscribedを構築します。 「いいね！ ID」リストはチャネル録画よりも範囲が広く、権限チェックの対象外です。

**enabled=falseの場合、チャンネルは非表示ですか？**
それだけではダメだ。 有効なチャンネルは、enabled=falseで返すことができます。 自動同期と学習者の表示/非表示は別々の設定で、管理者は「学習者に表示する」と目的のソース設定を確認します。

**数ゼロは、投稿にアクティビティがないことを証明しますか？**
掲示板で postStatsは、postが解決されなかった場合にmeta.postIdなしでゼロのデフォルトを返すことができる。 識別子を入手し直し、意図するビデオを確認します。その結果をアクティビティがない証拠として扱うわけではありません。

**200ビュー応答は完全な再生または完了を証明しますか？**
掲示板で トラッキングは、200応答を変更せずにスキップまたは失敗できます。 GET /channels/viewedを使用して、対象の表示後のタイムスタンプを確認します。 ビュータイムスタンプでは、ウォッチ期間、成績、正式な完了は確立されません。

**newCount、isNew、またはページオフセットを同期チェックポイントとして使用できますか？**
掲示板で 自動記録/アクティビティ情報は不完全な場合があり、重複するリソースは最初の発生を維持し、ページは変更される場合があります。 これらの値またはカーソルを他のAPIファミリから永続的なチェックポイントとして扱うのではなく、現在の読み取りと意図的な更新を使用します。

**summaryLabelが存在しないのはなぜですか？**
これらのレスポンスはsummaryLabel値を提供しません。 指定された名前から表示を構築し、メタデータとカウントを記録します。このフィールドは不要です。 その他の省略された属性は、明示的なゼロ、false、または空の文字列値とは別に処理します。

## その他のリソース

- [Adobe Learning Managerデベロッパーマニュアル](https://experienceleague.adobe.com/ja/docs/learning-manager/using/integration/developer-manual)
- [管理者としてチャンネルを作成する](https://experienceleague.adobe.com/ja/docs/learning-manager/using/admin/create-channels)
- [学習者としてチャネルを見つけて関与する](https://experienceleague.adobe.com/ja/docs/learning-manager/using/learner/discover-and-engage-with-channels)
- [米国Swagger APIリファレンス](https://learningmanager.adobe.com/docs/primeapi/v2/)
- [EU Swagger APIリファレンス](https://learningmanagereu.adobe.com/docs/primeapi/v2/)
- [APAC Swagger APIリファレンス](https://learningmanagerapac.adobe.com/docs/primeapi/v2/)
- [フランスのSwagger APIリファレンス](https://learningmanagerfr.adobe.com/docs/primeapi/v2/)

アカウントの地域のAPI参照を使用し、適切な役割を選択して、割り当てられた地域のホストで承認とリクエストを維持します。
