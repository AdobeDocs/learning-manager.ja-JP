---
title: Adobe Learning Managerソーシャル学習API – デベロッパーガイド
description: プロファイル、掲示板、投稿、コメント、返信を使用して、ログインしたソーシャル学習エクスペリエンスを構築します。
product: Adobe Learning Manager
api_version: primeapi/v2
guide_version: v4
endpoint_count: 46
api_tags:
  - social profile
  - board
  - post
  - comment
  - reply
http_methods:
  - GET
  - POST
  - PATCH
  - DELETE
source-git-commit: ec9f7b8592f2b85937b45ed504c2c1465c9f8977
workflow-type: tm+mt
source-wordcount: '28038'
ht-degree: 5%
---

# Adobe Learning Managerソーシャル学習API

**地域の要求URL:**&#x200B;このガイドの要求例では、米国の地域を使用しています。 アカウントの地域を確認し、対応する地域のリクエストURLを使用します。 これらの例は米国の地域アカウントでテストされており、他の地域で個別にテストされたわけではありません。

**このガイドのすべての操作に適用される回答と制限**

- **エラーの形式。** APIエラー応答には、HTTPステータス、英語の`title`、および詳細を含む`source.info`メッセージが含まれます。 「オブジェクトが存在しません」というエラーの場合にのみ、`code`フィールドが返されます。 状態と`title`で一致します。
- **予期しないエラーです。** 予期しないサーバー側エラーが発生すると、タイトル`Generic Error. Check your input.`のHTTP 400が返されます
- **アクセストークンが拒否されました。** 無効、期限切れ、またはスコープが不十分なアクセストークンを持つ要求は、APIに到達する前に、HTTP 401およびタイトル`Execution Error`を持つ認証サービスによって拒否されます。
- **要求が多すぎます。** APIリファレンスに示されているリクエストレートは情報ラベルです。 強制レートはAdobe Learning Managerによって設定され、アカウント、アプリケーション、ユーザーによって異なる場合があります。 独自のレートを持たないオペレーションは、各ユーザーとHTTPメソッドに対して1つのリクエスト予算を共有できます。 制限を超える要求は、上記のエラー形式に従わないHTTP 429および本文`{"message":"429 Too many requests"}`で拒否されます。 応答には、`Retry-After` （待機する秒数）、`x-rate-limit` （設定された速度）、および`x-burst` （設定されたバースト）が含まれます。 `Retry-After`を待ってから、同時実行性を低くして、より低速で再試行してください。

Adobe Learning Managerのソーシャル学習APIを使用して、学習者とディスカッションを連携させます。 ソーシャルプロフィール、掲示板、投稿、コメント、返信を使用して、承認されたログイン済みのエクスペリエンスを構築します。

このガイドでは、46の操作について説明しています。 リクエストIDと値は例示です。書き込みを送信する前に、テストアカウントのレコードで置き換えます。 応答JSONは、関連するキーを示すために省略され、すべての属性が呼び出し元に対して返される保証ではありません。

## 目次

1. [スコープとリソースマップ](#scope)
2. [操作と役割のマトリックス](#matrix)
3. [アカウントと統合の設定](#setup)
4. [認証と地域APIのリファレンス](#authentication)
5. [ID、ペイロード、ページ割り当て、制限](#conventions)
6. [リソースフィールドリファレンス](#fields)
7. [ウォークスルーを含める](#includes)
- [ソーシャルプロフィール](#social-profile)
- [掲示板](#board)
- [投稿](#post)
- [コメント](#comment)
- [返信](#reply)
- [エラーのトラブルシューティング](#errors)
- [ワークフローとFAQ](#workflows)

<a id="scope"></a>

## スコープとリソースマップ

これらのAPIを使用して、ログインしたソーシャル学習エクスペリエンスで学習者プロファイルとディスカッションを接続します。 ガイドは次の順序に従います： **ソーシャルプロファイル、掲示板、投稿、コメント、返信**。 投稿は掲示板に属し、コメントは投稿に属し、返信はコメントに属します。 ソーシャルプロファイルの読み取りは、学習者を紹介する場合に便利ですが、すべての書き込みに対して必須の最初の呼び出しではありません。

| APIグループ | 操作 | 主なリソース | 一般的なタスク |
| --- | --- | --- | --- |
| ソーシャルプロフィール | 6 | socialProfile | 活動の統計を読み、人物をフォローします。 |
| ボード | 14 | ボード，ユーザー， searchResult | 掲示板の検索、サポートされている掲示板の詳細の管理、掲示板のコンテキストでのユーザーの検索ができます。 |
| 件の投稿 | 10 | 件の投稿 | Publishのディスカッションコンテンツ、質問、投票。 |
| コメント | 8 | コメント | 投稿について話し合い、許可されている場合は質疑応答をマークします。 |
| 返信 | 8 | 返信 | コメントスレッドを続行します。 |

46の操作はすべて学習者コンテキストAPIです。 管理UI機能は、管理コンテキストAPIにはなりません。 リソースタイプとパラメータ名では大文字と小文字が区別されます。

<a id="matrix"></a>

## 操作と役割のマトリックス

以下のすべての行は、管理コンテキストでは使用できません。 料金は1分あたりのリクエスト数です。 一緒にリストされたOAuth認可は、操作のために一緒に宣言されます。

| # | 操作 | 学習者のOAuth権限 | 管理コンテキスト | 割合 |
| --- | --- | --- | --- | --- |
| 1 | [GET /socialProfiles](#endpoint-1) | `learner:read` | 利用できません | 15 |
| 2 | [GET /socialProfiles/{id}](#endpoint-2) | `learner:read` | 利用できません | 15 |
| 3 | [GET /socialProfiles/{id}/followed](#endpoint-3) | `learner:read` | 利用できません | 15 |
| 4 | [GET /socialProfiles/{id}/followers](#endpoint-4) | `learner:read` | 利用できません | 15 |
| 5 | [POST/socialProfiles/{id}/followers](#endpoint-5) | `learner:write` | 利用できません | 15 |
| 6 | [DELETE/socialProfiles/{id}/followers](#endpoint-6) | `learner:write` | 利用できません | 15 |
| 7 | [GET /掲示板](#endpoint-7) | `learner:read` | 利用できません | 10 |
| 8 | [GET /掲示板/{id}](#endpoint-8) | `learner:read` | 利用できません | 15 |
| 9 | [POST/掲示板](#endpoint-9) | `learner:read`, `learner:write` | 利用できません | 15 |
| 10 | [PATCH /掲示板/{id}](#endpoint-10) | `learner:read`, `learner:write` | 利用できません | 15 |
| 11 | [DELETE /掲示板/{id}](#endpoint-11) | `learner:write` | 利用できません | 15 |
| 12 | [POST /掲示板/{id}/お気に入り](#endpoint-12) | `learner:write` | 利用できません | 15 |
| 13 | [DELETE /掲示板/{id}/お気に入り](#endpoint-13) | `learner:write` | 利用できません | 15 |
| 14 | [GET /掲示板/{id}/モデレーター](#endpoint-14) | `learner:read` | 利用できません | 15 |
| 15 | [POST/掲示板/{id}/モデレーター](#endpoint-15) | `learner:write` | 利用できません | 15 |
| 16 | [GET /boards/{id}/users](#endpoint-16) | `learner:read` | 利用できません | 15 |
| 17 | [POST /boards/{id}/users](#endpoint-17) | `learner:write` | 利用できません | 15 |
| 18 | [POST /boards/{id}/reportAbuse](#endpoint-18) | `learner:write` | 利用できません | 15 |
| 19 | [POST/掲示板/{id}/ビュー](#endpoint-19) | `learner:write` | 利用できません | 15 |
| 20 | [GET /social/board/{boardId}/user/search](#endpoint-20) | `learner:read` | 利用できません | 15 |
| 21 | [GET /掲示板/{id}/投稿](#endpoint-21) | `learner:read` | 利用できません | 15 |
| 22 | [POST /掲示板/{id}/投稿](#endpoint-22) | `learner:read`, `learner:write` | 利用できません | 15 |
| 23 | [GET /投稿](#endpoint-23) | `learner:read` | 利用できません | 15 |
| 24 | [GET /投稿/{id}](#endpoint-24) | `learner:read` | 利用できません | 15 |
| 25 | [PATCH /posts/{id}](#endpoint-25) | `learner:read`, `learner:write` | 利用できません | 15 |
| 26 | [DELETE /posts/{id}](#endpoint-26) | `learner:read`, `learner:write` | 利用できません | 15 |
| 27 | [POST /posts/{id}/pollvote](#endpoint-27) | `learner:write` | 利用できません | 15 |
| 28 | [POST /posts/{id}/reportAbuse](#endpoint-28) | `learner:read`, `learner:write` | 利用できません | 15 |
| 29 | [POST /投稿/{id}/投票](#endpoint-29) | `learner:read`, `learner:write` | 利用できません | 15 |
| 30 | [DELETE /投稿/{id}/投票](#endpoint-30) | `learner:read`, `learner:write` | 利用できません | 15 |
| 31 | [GET /posts/{id}/comments](#endpoint-31) | `learner:read` | 利用できません | 15 |
| 32 | [POST /posts/{id}/comments](#endpoint-32) | `learner:read`, `learner:write` | 利用できません | 15 |
| 33 | [GET /コメント/{id}](#endpoint-33) | `learner:read` | 利用できません | 15 |
| 34 | [PATCH /コメント/{id}](#endpoint-34) | `learner:read`, `learner:write` | 利用できません | 15 |
| 35 | [DELETE /コメント/{id}](#endpoint-35) | `learner:read`, `learner:write` | 利用できません | 15 |
| 36 | [POST /comments/{id}/reportAbuse](#endpoint-36) | `learner:read`, `learner:write` | 利用できません | 15 |
| 37 | [POST /コメント/{id}/投票](#endpoint-37) | `learner:read`, `learner:write` | 利用できません | 15 |
| 38 | [DELETE /コメント/{id}/投票](#endpoint-38) | `learner:read`, `learner:write` | 利用できません | 15 |
| 39 | [GET /コメント/{id}/返信](#endpoint-39) | `learner:read` | 利用できません | 15 |
| 40 | [POST/コメント/{id}/返信](#endpoint-40) | `learner:read`, `learner:write` | 利用できません | 15 |
| 41 | [GET /返信/{id}](#endpoint-41) | `learner:read` | 利用できません | 15 |
| 42 | [PATCH /返信/{id}](#endpoint-42) | `learner:read`, `learner:write` | 利用できません | 15 |
| 43 | [DELETE /返信/{id}](#endpoint-43) | `learner:read`, `learner:write` | 利用できません | 15 |
| 44 | [POST /返信/{id}/reportAbuse](#endpoint-44) | `learner:read`, `learner:write` | 利用できません | 15 |
| 45 | [POST/返信/{id}/投票](#endpoint-45) | `learner:read`, `learner:write` | 利用できません | 15 |
| 46 | [DELETE/返信/{id}/投票](#endpoint-46) | `learner:read`, `learner:write` | 利用できません | 15 |

### オブジェクトレベルの権限

上の表のOAuth認可により、アプリケーションが操作を呼び出せるかどうかが決まります。 ソーシャル学習では、ログインした学習者を掲示板でチェックし、リクエスト名に対して投稿、コメント、返信を行います。 トークンに適切な付与が付与されている学習者は、拒否することもできます。

掲示板は、学習者がアクティブで、学習者がオーディエンスに属しているか、学習者が非公開掲示板のメンバーである場合に、学習者に表示されます。 特別なユーザ設定では、プライベートボードメンバーシップは付与されません。

| Object | アクションと操作 | 許可されているユーザー | メモ |
| --- | --- | --- | --- |
| 掲示板 | 作成： [POST/ボード](#endpoint-9) | 掲示板作成権限を持つ学習者 | アカウントは、**掲示板の作成権限**&#x200B;で、すべての学習者または承認された学習者グループにこれを設定します。 作成者は呼び出し元です。 |
| 掲示板 | 読み取り： [GET /掲示板](#endpoint-7)、[GET /掲示板/{id}](#endpoint-8) | 掲示板を表示できる学習者 | リストには、学習者が表示できる掲示板のみが返されます。 |
| 掲示板 | 編集または削除： [PATCH/ボード/{id}](#endpoint-10)、[DELETE/ボード/{id}](#endpoint-11) | 役員会の司会者 | 通常のメンバーまたはビューアは拒否されます。 |
| 掲示板 | モデレーターを追加： [POST/掲示板/{id}/モデレーター](#endpoint-15) | 役員会の司会者 | |
| 掲示板 | ユーザーを追加： [POST/掲示板/{id}/ユーザー](#endpoint-17) | 非公開掲示板の掲示板のモデレーター | 公開および制限付きボードはHTTP 400を返します。 |
| 掲示板 | お気に入り、表示、およびレポート： [POST /掲示板/{id}/お気に入り](#endpoint-12)、[DELETE /掲示板/{id}/お気に入り](#endpoint-13)、[POST /掲示板/{id}/ビュー](#endpoint-19)、[POST /掲示板/{id}/reportAbuse](#endpoint-18) | 掲示板を表示できる学習者 | |
| 投稿 | 読み取り： [GET /掲示板/{id}/投稿](#endpoint-21)、[GET /投稿](#endpoint-23)、[GET /投稿/{id}](#endpoint-24) | 掲示板を表示できる学習者 | 1回の読み取りで、アクティブな投稿、ドラフトの投稿、または撤回された投稿をそのような学習者に返すことができます。 削除されたPOSTはHTTP 400を返します。 |
| 投稿 | 作成： [POST /掲示板/{id}/投稿](#endpoint-22) | 掲示板に投稿できる学習者 | 掲示板リソースの`postingAllowed`属性は、呼び出し元のコンテキストを示します。 所有者は常に呼び出し元です。 |
| 投稿 | コンテンツを編集： [PATCH/posts/{id}](#endpoint-25) | 投稿所有者のみ | 掲示板のモデレーターまたは管理者が拒否されました。 |
| 投稿 | ピン [PATCH/posts/{id}](#endpoint-25)を別の`isPinned`値に変更します | 掲示板のモデレーターまたは管理者でもある投稿所有者 | そのリクエストで変更されるのはピンのみです。 |
| 投稿 | 削除： [DELETE/posts/{id}](#endpoint-26) | 投稿の所有者または掲示板のモデレーター | |
| 投稿 | 投票、報告、投票： [POST/投稿/{id}/投票](#endpoint-29)、[DELETE/投稿/{id}/投票](#endpoint-30)、[POST/投稿/{id}/reportAbuse](#endpoint-28)、[POST/投稿/{id}/投票](#endpoint-27) | 掲示板を表示できる学習者 | 投票またはレポートには、有効な掲示板での有効な投稿が必要です。 投票の投票には、投票に属する`optionId`が必要です。 |
| コメント | 読み取り： [GET /posts/{id}/comments](#endpoint-31)、[GET /comments/{id}](#endpoint-33) | 掲示板を表示できる学習者 | |
| コメント | 作成： [POST/posts/{id}/comments](#endpoint-32) | 掲示板を表示できる学習者 | 投稿がアクティブである必要があります。 |
| コメント | テキストを編集： [PATCH/コメント/{id}](#endpoint-34) | コメント所有者のみ | モデレータ、管理者、および投稿所有者は、テキスト編集を拒否されます。 |
| コメント | 正解のマークを設定または解除する： [PATCH/コメント/{id}](#endpoint-34) (`isCorrectAnswer`) | 質問の投稿のみの所有者 | 投稿を所有していない注釈者は拒否されます。 別の種類の投稿はHTTP 400 `Post is not of type QUESTION`を返します。 |
| コメント | 削除： [DELETE/コメント/{id}](#endpoint-35) | コメントの所有者または掲示板のモデレーター | |
| コメント | 投票して報告： [POST /コメント/{id}/投票](#endpoint-37)、[DELETE /コメント/{id}/投票](#endpoint-38)、[POST /コメント/{id}/reportAbuse](#endpoint-36) | 掲示板を表示できる学習者 | コメント、その投稿、および掲示板がアクティブである必要があります。 |
| 返信 | 読み取り： [GET /コメント/{id}/返信](#endpoint-39)、[GET /返信/{id}](#endpoint-41) | 掲示板を表示できる学習者 | |
| 返信 | 作成： [POST/コメント/{id}/返信](#endpoint-40) | 掲示板を表示できる学習者 | コメントはアクティブである必要があります。 |
| 返信 | 編集： [PATCH/返信/{id}](#endpoint-42) | 返信所有者のみ | 投稿所有者、コメント所有者、モデレーター、管理者が拒否されます。 |
| 返信 | Delete: [DELETE/replies/{id}](#endpoint-43) | 掲示板の返信所有者またはモデレーター | |
| 返信 | 投票と報告： [POST/返信/{id}/投票](#endpoint-45)、[DELETE/返信/{id}/投票](#endpoint-46)、[POST/返信/{id}/reportAbuse](#endpoint-44) | 掲示板を表示できる学習者 | 返信、投稿、および掲示板がアクティブである必要があります。 |

所有権、モデレーター、または可視性の確認に失敗した場合は、タイトル`Unauthorized Access`、タイトル`source.info`のHTTP 401が返されます。 存在しない、または非アクティブなオブジェクトは、タイトルと`source.info`を含むHTTP 400を返します。[エラーのトラブルシューティング](#errors)を参照してください。 編集は所有者のみであるため、401で失敗したコンテンツ編集は、モデレーターまたは管理者トークンでは修正されません。

<a id="setup"></a>

## アカウントと統合の設定

### 統合管理者

1. 統合管理者アプリで、操作に必要な学習者OAuth権限をアプリケーションに登録します。
2. ログインしているユーザーの個々の学習者コンテキストアクセストークンを取得します。 各操作で一覧表示される読み取りと書き込み許可には`learner:read`を使用します。
3. 信頼されたバックエンド上でアプリケーションのシークレットと管理者資格情報を保持します。 アプリケーションが確認GETを実行する場合は、`learner:write`処理にも`learner:read`が必要な場合があります。
4. プロファイル、掲示板、またはユーザーデータを提示する前に、アカウント地域と承認されたオーディエンスを確認します。

### 管理者

1. **ソーシャル学習/設定**&#x200B;を開き、対象の人口に対してソーシャル学習を有効にします。 初回設定の場合、「アクティビティ」ページの「有効化」コントロールも使用できます。
2. 該当するユーザー特性フィールドまたはアクティブフィールドを使用して、社内学習者の範囲を設定します。 目的の社外プロファイルを使用して、社外学習者の範囲を設定します。
3. 学習者が掲示板を作成する前に、**掲示板の作成権限**&#x200B;を確認してください。 アカウントポリシーに従って、すべての学習者または承認された学習者グループを選択します。
4. 該当するコンテンツキュレーションモードを選択し、サポートされているキュレーションワークフローのスキル専門知識とSMEを設定します。
5. スコープをまたいだ参加を意図している場合にのみ、特別なユーザーグループを設定します。 特別なユーザー設定はOAuth付与ではなく、プライベートボードメンバーシップも付与されません。
6. 掲示板で使用されているスキルがアクティブであり、アカウントに属していることを確認します。

管理者ヘルプでは、関連するスコープ、ボードの作成、および特別なユーザー設定の変更に対して、最大60分の伝播期間を説明します。 個々のAPIリクエストに対して保証された応答または処理時間として、そのUIガイダンスを使用しないでください。

ソーシャル学習API呼び出しは、リクエストパラメーターを検証する前に、アカウントと呼び出し元に対してソーシャル学習が有効になっていることを確認します。 有効になっていない場合、呼び出しは拒否され、HTTP 401、タイトル`Unauthorized Access`、`source.info`は拒否されます。 APIは、ユーザーごとに最大30分間有効な結果を保持するので、ソーシャル学習がオフになった後も呼び出しは最大30分間動作し続けることができます。

### 掲示板の参加者と作成者

ソーシャル学習UIを使用して、選択した掲示板とその現在の参加者を変更前に確認します。 プライベートボードユーザーグループの共有は、個別の管理用UIワークフローです。このガイドのメンバーシップ本体は、個々のユーザーを識別します。 作成者の役割自体は、学習者トークン、取締役会管理権限、または別のユーザーの投稿を編集する権限を付与しません。

質問の回答については、**投稿の所有者**&#x200B;と&#x200B;**コメントの所有者**&#x200B;を区別してください。 投稿の所有者は正解マーカーを制御し、コメントの所有者はコメントコンテンツを制御します。 掲示板のモデレーターや管理者は、コンテンツPATCHオペレーションの所有権チェックの代わりにはなりません。

<a id="authentication"></a>

## 認証、地域、書き込みの安全性

これらの操作には、ログインした学習者と学習者コンテキストのOAuthトークンが必要です。 **スコープはOAuth付与であり、アカウントロールではありません。** `admin:read`または`admin:write`付与は、学習者アクセスのスーパーセットではありません。 API参照で役割を選択すると、既存のトークンの権限ではなく、表示される操作が変更されます。

<a id="api-reference"></a>

### APIリファレンスのテスト

| アカウント領域 | Swagger APIリファレンス | APIホスト |
| --- | --- | --- |
| 米国 | [米国の参照を開く](https://learningmanager.adobe.com/docs/primeapi/v2/) | https://learningmanager.adobe.com |
| EU | [EU参照を開く](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | https://learningmanagereu.adobe.com |
| APAC | [APAC参照を開く](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | https://learningmanagerapac.adobe.com |
| フランス | [フランス参照を開く](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | https://learningmanagerfr.adobe.com |

1. 勘定科目に割り当てられた地域の参照を開きます。 同じホストを認証と要求に使用します。
2. **役割の選択**&#x200B;で、**学習者**&#x200B;を選択します。 **管理者**&#x200B;を選択しても、ここで取り上げるソーシャル学習操作は実行されません。
3. 「**許可**」を選択し、正しい学習者とアカウントに対してアプリケーションを許可します。
4. APIグループを展開し、操作を展開します。 サンプルパスIDおよびクエリ値を、テストアカウントのIDに置き換えます。 JSON-body書き込みの場合は、個別のJSONサンプルをbodyフィールドに貼り付けます。
5. 「**Try it Out!**」を選択します。 **要求のURL**、生成された&#x200B;**Curl**&#x200B;の値、応答の状態と本文を確認してください。
6. 出力を共有する前に、アクセストークン、個人データ、署名されたメディアURL、アプリケーションシークレットを墨消しします。

**試してみてください。 実際の要求を送信します。** 掲示板の作成、メンバーシップの変更、投稿、コメント、返信、投票、削除にテストアカウントを使用します。 学習者の本番コンテンツに対して破壊的な変更をテストしないでください。

### 要求ヘッダー

```http
Authorization: Bearer <learner-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

JSON本文を持つリクエストの場合は、以下も送信します。

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

以下のすべてのリクエストパスは、/primeapi/v2で始まります。 アカウントに割り当てられたAPIホストの接頭辞を入力します。 本文なしのPOSTおよびDELETEアクションは、文書化されていないJSON-bodyリクエストとして書き換えることはできません。

### プライバシーと回復

ログインユーザーごとに1つの承認済み学習者コンテキストを使用します。 これらのAPIは、匿名または共有ユーザーのデータフィードではありません。 アプリケーションに表示されるプロファイルとメンションのデータを最小化し、アカウント全体のソーシャルランキングを無制限のユーザーディレクトリにしないでください。

書き込みを行う前に、目的の操作とターゲットを保持します。 タイムアウトまたはエラーが発生した後、現在のオブジェクトまたはリストを確認してから、再試行してください。 特に、ボード作成のリクエストに失敗した場合、意図したスキルの関連付けがなくてもボードが離脱することがあります。 ロールバック、重複防止、または正確に1回の結果を想定しないでください。

<a id="conventions"></a>

## ID、ペイロード、ページ割り当て、制限

<a id="ids"></a>

### 正しいIDを取得する

| IDまたは値 | 取得する | 用途： |
| --- | --- | --- |
| 現在のユーザーID | `GET /user`: `data.id` | セルフオンリーのソーシャルプロファイル呼び出しと発信者識別。 |
| その他のユーザーID | `GET /users`または`GET /users/{id}`:ユーザー`data.id`が返されました | ターゲット、掲示板メンバーシップ、モデレーター、およびサポートされているユーザーフィルターに従います。 学習者の発見は、引き続き学習者に表示されます。 |
| ソーシャルプロファイルID | `GET /socialProfiles`: `data[].id`。ユーザーIDと同じです | `GET /socialProfiles/{id}`およびフォローリストのパスです。 アカウントユーザーは、必ずしもソーシャル統計レコードを持っていません。 |
| 掲示板ID | `GET /boards`: `data[].id`または`POST /boards`: `data.id` | 掲示板の詳細、メンバーシップ、投稿、お気に入り、レポート、表示、および掲示板ユーザー検索。 |
| 投稿ID | `GET /boards/{id}/posts`または`GET /posts`: `data[].id`；作成応答`data.id` | 詳細、コメント、投票投票、投票、レポートを投稿します。 |
| コメントID | `GET /posts/{id}/comments`: `data[].id`；作成応答`data.id` | コメントの詳細、返信、コメントの投票、コメントの報告。 |
| 返信ID | `GET /comments/{id}/replies`: `data[].id`；作成応答`data.id` | 詳細に返信、投票に返信、レポートに返信します。 コメントIDは置き換えないでください。 |
| スキル定義ID | `GET /skills`または`GET /skills/{id}`:スキル`data.id`が返されました | 掲示板スキルの関連付けとfilter.board.skills. スキルレベルIDや複合サンプルIDではなく、有効な数値スキルIDを使用します。 |
| 投票オプションID | `GET /posts/{id}`: `data.attributes.otherData`のJSON文字列のオプション | `POST /posts/{id}/pollvote`. そのポーリングに対して実際に返されたオプションを使用します。 |

`GET /user`、/users、および/skillsは、これら5つのグループ以外のID検出APIです。 読み取り権限は、学習者コンテキストでは`learner:read`、管理者コンテキストでは`admin:read`です。 管理者検出呼び出しで、ソーシャル学習の書き込みが承認されませんでした。 検出とその後の操作には、同じアカウントと領域を使用します。

IDを文字列として正確に保持します。 ユーザー、掲示板、投稿、コメント、返信IDは、値が類似している場合でも、異なるリソースを識別します。 IDを分割したり、エンドポイントを作成するために複数の型を使用したり、数値のIDをUUIDで置き換えたりしないでください。 サンプルでは、ダミーのIDと名前を使用しています。ダミーのIDと名前は置き換える必要があり、サンプルIDがなくても成功を保証できます。

### ペイロードファミリ

通常のリソースの書き込みは、型、属性、およびサポートされる関係を持つデータオブジェクトを使用します。 掲示板メンバーシップとモデレーターの追加では、代わりにユーザー識別子のデータ配列を使用します。 リソースの読み取り可能なフィールドは、自動的には書き込まれません。

最小限のボディを使用してください。 カウント、タイムスタンプ、計算済みの投票ステータス、その他いくつかの応答フィールドは編集されません。 フィールドが無視される場合でも、正しい型は重要です。 本文IDは作成時に省略され、PATCH時のパスと一致する必要があります。 URIは、子作成の親掲示板、投稿、またはコメントを決定します。

### ページネーション

オフセットページされたリストは、ページ[オフセット]=0から始まり、通常はページ[制限]=10を使用します。 通常の最大値は、includeを指定した場合と指定しなかった場合の両方で10です。 正のページサイズを使用します。ゼロサイズのページは、前に進まない続きを作成できます。

このガイドのページ[カーソル]は、掲示板ユーザー検索でのみ使用されます。 同じアカウント、学習者、フィルター、インクルード、および順序に対して、返されたlinks.next継続を使用します。 カーソルは、永続的な同期チェックポイント、安定したスナップショット、または1回限りのフィードではありません。 後で同期を実行するために新しいスキャンを開始し、繰り返し継続しないようにします。

リストを変更すると、重複、欠落、または部分的に使用可能な関連データが生成されることがあります。 配列の位置ではなく、型とIDでリソースを追跡します。 ショートページまたは欠落した関係は、ユニバーサル削除シグナルではありません。

### クエリIDのバッチとレート

IDクエリは、`GET /boards`、`GET /boards/{id}/posts`、`GET /posts/{id}/comments`および`GET /comments/{id}/replies`に発行されます。 最大10個のIDを持つコンマ区切りリストを1つ送信します。 IDモードは、通常のページサイズの処理をバイパスできますが、アカウントまたは親パスの制限はバイパスしません。 10-IDクエリキャップでは、JSONメンバーシップ本文の制限が定義されていません。

`GET /boards`様は、1分あたり10件のリクエストを公開しています。 この場合、他のすべての操作では、1分あたり15件のリクエストが公開されます。 電話のペースを上げ、バーストを回避します。 別のAPIファミリーから制限をコピーするのではなく、操作にリストされた速度を使用します。

### ページ割り付け要求と応答の例

#### オフセットの例

意図的に小さいページサイズを2に設定します。 これらのダミーレコードは、ページ全体が返されたときにオフセット継続がどのように機能するかを示します。

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards?page[offset]=0&page[limit]=2&sort=name&filter.state=ACTIVE
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/boards?page[offset]=0&page[limit]=2&sort=name&filter.state=ACTIVE",
    "next": "https://learningmanager.adobe.com/primeapi/v2/boards?page[offset]=2&page[limit]=2&sort=name&filter.state=ACTIVE"
  },
  "data": [
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "state": "ACTIVE"
      }
    },
    {
      "id": "72102",
      "type": "board",
      "attributes": {
        "name": "Partner API Practice",
        "state": "ACTIVE"
      }
    }
  ]
}
```

並べ替え、フィルター、ページサイズ、アカウント、学習者のコンテキストを変更せずに、links.nextに従います。 表示されているURLは米国アカウントのものです。実際のアカウントに割り当てられたホストを使用してください。 繰り返し継続から保護し、オフセット・リストを永続的な増分チェックポイントとして再利用しない。

#### カーソルの例

掲示板ユーザーによる検索の場合は、カーソルなしで開始します。 応答がlinks.nextを提供する場合は、返されたURLに従うか、同じクエリコンテキストに対してそのページ[カーソル]値を再利用します。

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10",
    "next": "https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10&page[cursor]=example-returned-cursor"
  },
  "data": [
    {
      "id": "48214",
      "type": "searchResult",
      "attributes": {
        "name": "Casey Chen",
        "modelType": "user"
      },
      "relationships": {
        "model": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        }
      }
    }
  ]
}
```

example-returned-cursorは、サービスから返される不透明な継続のためのダミースタンドインであり、ライブリクエストにペーストするための有効なカーソルではありません。 ユーザーIDからカーソルを取得したり、ユーザーIDをデコードして同期チェックポイントを作成したりしないでください。 クエリ、含める、または学習者のコンテキストが変更されたときに、新しい検索シーケンスを開始します。

<a id="fields"></a>

## リソースフィールドとリレーションシップリファレンス

リストは配列としてデータを使用します。詳細はデータオブジェクトを使用します。 すべての最上位リソースにはタイプとIDがあります。 属性から通常の値を読み込みます。 リレーションシップリンケージには、リンクされたタイプとIDのみが含まれます。完全な関連オブジェクトに対して許可されたincludeまたはdetail読み取りを使用します。 属性の存在は、呼び出し元のコンテキストおよびデータの可用性によって異なる場合があります。

### ソーシャルプロフィール

| 正確なJSONキー | タイプ | 境界を使用/書き込み |
| --- | --- | --- |
| `data.id` | 文字列 | ユーザーID。 適切なIDには、`GET /user`、`GET /users`、または`GET /socialProfiles`を使用してください。 |
| `data.type` | 文字列 | socialProfile |
| `data.attributes.postCount` | 整数 | 返された投稿数です。これらの操作では書き込み可能ではありません。 |
| `data.attributes.commentCount` | 整数 | コメント数が返されました。書き込み可能ではありません。 |
| `data.attributes.followerCount` | 整数 | 返されるフォロワーの数。フォロー/フォロー解除は個別のアクションです。 |
| `data.attributes.socialPoints` | 整数 | 返されたソーシャルポイントです。filter.windowは、これをウィンドウのみの合計に変換しません。 |
| `data.attributes.windowedStats.postCount` | 整数 | リストの選択したallTime/7/14/30ウィンドウの埋め込み投稿数。 |
| `data.attributes.user` | Object | 埋め込みユーザー属性です。`relationships.user`ではありません。 埋め込みオブジェクトはIDを省略します。`data.id`を使用してください。 |

### 掲示板

| 正確なJSONキー | タイプ | 境界を使用/書き込み |
| --- | --- | --- |
| `data.attributes.name` | 文字列 | 作成およびPATCH時には空でない名前が必須です。 |
| `data.attributes.description` | 文字列 | プレーンな説明。サポートされる書き込みフィールド。 |
| `data.attributes.richTextdescription` | 文字列 | 公開された正確なスペル。 説明記述の場合は、空でないリッチテキストが優先されます。 |
| `data.attributes.visibility` | 文字列 | PUBLIC、PRIVATE、またはRESTRICTED。作成およびPATCHに必要です。 |
| `data.attributes.state` | 文字列 | ライフサイクル状態を読み取ります。 例とDELETEではACTIVEを使用して削除します。DELETED/RETIREDはPATCHしないでください。 |
| `data.attributes.url` | 文字列 | ボードURLが返されました。IDまたはOAuthエンドポイントとして使用しないでください。 |
| `data.attributes.activityLevel` | 文字列 | 書き込み可能な活動スコアではなく、活動分類が返されました。 |
| `data.attributes.dateCreated / dateUpdated` | 文字列 | 日付情報が返されました。書き込み可能なタイムスタンプではありません。 |
| `data.attributes.postCount / viewsCount / userCount` | 整数 | カウンターが返されました。直接編集ではありません。 「登録を表示」は別の操作です。 |
| `data.attributes.isFavorite` | ブーリアン | 呼び出し元のお気に入りのマーカー。PATCHではなく、お気に入りのPOST/DELETEを使用します。 |
| `data.attributes.postingAllowed` | ブーリアン | OAuth付与またはコンテンツ所有者の権限ではなく、呼び出し元のコンテキストの表示が返されました。 |
| `data.relationships.createdBy.data` | ID | type=userとcreator idです。 作成には呼び出し元が使用されます。これはユーザーとして作成するコントロールではありません。 |
| `data.relationships.skills.data[]` | 識別子配列 | スキル定義IDが`GET /skills`からのtype=skillです。 空でないスキルの関連付けのリンクがサポートされています。 |

### 投稿

| 正確なJSONキー | タイプ | 境界を使用/書き込み |
| --- | --- | --- |
| `data.attributes.text / richText` | 文字列 | コンテンツ： 空でないrichTextが優先されます。PATCH後にテキストを省略すると、クリアできます。 |
| `data.attributes.postingType` | 文字列 | 指定された投稿の書き込みに対してDEFAULT、QUESTION、またはPOLLを実行します。 |
| `data.attributes.state` | 文字列 | 読み取りライフサイクルの状態。指定された書き込み後の状態はACTIVEを受け入れます。 削除にDELETEを使用します。 |
| `data.attributes.otherData` | 文字列 | POLLの場合、オプション配列を含むJSON文字列。 直接JSON属性配列ではありません。 |
| `data.attributes.thumbnailUrl` | 文字列 | 使用する場合は、オプションの入力されたサムネール値。 |
| `data.attributes.isPinned` | 文字列 | JSONブール値ではなく、「true」や「false」などの文字列形式。 |
| `data.attributes.isAnswered` | ブーリアン | 応答マーカーが返されました。 falseの場合、所有者のPATCHで消去できます。trueの場合、回答コメントは選択されません。 |
| `data.attributes.isCurated` | ブーリアン | 存在する場合はキュレーション情報を返します。直接編集ではありません。 |
| `data.attributes.dateCreated / dateUpdated` | 文字列 | 返される日付。dateUpdatedにはアクティビティを含めることができます。 書き込み可能なタイムスタンプではありません。 |
| `data.attributes.upVote / downVote / commentCount / viewsCount` | 整数 | カウンターが返されました。サポートされている個別のアクションを使用します。 |
| `data.attributes.myVoteStatus` | 文字列 | 返された呼び出し側の投票情報。投票クエリ値または書き込み可能な投票コマンドではありません。 |
| `data.attributes.pollStats` | 文字列 | ポーリング統計が存在する場合は返されました。書き込み可能ではありません。 |
| `data.attributes.myPoll.optionId` | 整数 | 埋め込まれた発信者の選択（存在する場合）。pollvoteを使用して、実際のオプションIDを送信します。 |
| `data.attributes.myPoll.dateCreated` | 文字列 | 選択のタイムスタンプが返されました。スタンドアロンのポーリング選択IDは表示されません。 |
| `data.attributes.resource` | Object | 埋め込みリソースの属性。 これは`relationships.resource`リンケージではありません。 |
| `data.relationships.createdBy.data` | ID | 投稿所有者： type=userおよびid。 コンテンツPATCHでは、その所有者の学習者コンテキストを使用します。 |
| `data.relationships.parent.data` | ID | type=boardと実際の親ボードIDです。 |
| `data.relationships.userMentions.data[]` | 識別子配列 | メンションのユーザーリンケージが返されました。 これらの機関によって保証されたメンションの作成/編集として転送されていません。 |

### コメント

| 正確なJSONキー | タイプ | 境界を使用/書き込み |
| --- | --- | --- |
| `data.attributes.text / richText` | 文字列 | コメントの内容。空でないrichTextが優先されます。 コンテンツの編集にはコメントの所有者が必要です。 |
| `data.attributes.otherData` | 文字列 | オプションの追加データ（使用時）。 |
| `data.attributes.commentMarker` | 文字列 | 使用時のコンテンツ位置マーカー。投稿/コメントIDではありません。 |
| `data.attributes.isPinned` | 文字列 | JSONブール値ではなく、文字列ピン値。 |
| `data.attributes.isCorrectAnswer` | ブーリアン | 変更するには、親のQUESTION投稿の所有者が必要です。 |
| `data.attributes.state` | 文字列 | ライフサイクル状態が返されました。コンテンツの書き込み遷移として転送されていません。 |
| `data.attributes.dateCreated / dateUpdated` | 文字列 | タイムスタンプが返されました。書き込み可能ではありません。 |
| `data.attributes.upVote / downVote / replyCount` | 整数 | カウンターが返されました。直接編集ではありません。 |
| `data.attributes.myVoteStatus` | 文字列 | 呼び出し元の投票情報が返されました。書き込み可能な投票属性ではありません。 |
| `data.attributes.resource` | Object | 埋め込みリソース属性が存在する場合。 |
| `data.relationships.createdBy.data` | ID | type=userとコメント所有者IDを入力します。 |
| `data.relationships.parent.data` | ID | type=postと親投稿IDを入力します。 |
| `data.relationships.userMentions.data[]` | 識別子配列 | ユーザーメンションリンケージが返されました。それ自体は書き込み/タグのアクセス権を付与しません。 |

### 返信

| 正確なJSONキー | タイプ | 境界を使用/書き込み |
| --- | --- | --- |
| `data.attributes.text / richText` | 文字列 | 返信コンテンツ。空でないrichTextが優先されます。 コンテンツPATCHには返信所有者が必要です。 |
| `data.attributes.otherData` | 文字列 | オプションの追加データ（使用時）。 |
| `data.attributes.isPinned` | 文字列 | JSONブール値ではなく、文字列ピン値。 |
| `data.attributes.state` | 文字列 | ライフサイクル状態が返されました。コンテンツの書き込み遷移として転送されていません。 |
| `data.attributes.dateCreated / dateUpdated` | 文字列 | タイムスタンプが返されました。書き込み可能ではありません。 |
| `data.attributes.upVote / downVote` | 整数 | 返されたカウンターです。カウンターを書き込むのではなく、投票アクションを使用します。 |
| `data.attributes.myVoteStatus` | 文字列 | 呼び出し元の投票情報が返されました。入力コマンドではありません。 |
| `data.attributes.resource` | Object | 埋め込みリソース属性が存在する場合。 |
| `data.relationships.createdBy.data` | ID | type=userと返信所有者ID。 |
| `data.relationships.parent.data` | ID | type=commentと親コメントIDを入力します。 |
| `data.relationships.userMentions.data[]` | 識別子配列 | 保証された書き込み/タグ操作ではなく、ユーザーメンションリンケージが返されました。 |

### 埋め込まれたソーシャルリソースと投票データ

| 正確なJSONキー | タイプ | 境界を使用/書き込み |
| --- | --- | --- |
| `attributes.resource.contentType` | 文字列 | リソースコンテンツタイプが返されました。 リソースの書き込みには、意図したアカウントがサポートするコンテンツ/アップロードワークフローを使用します。 |
| `attributes.resource.data` | 文字列 | リソースデータまたはURL。 指定されたコメント/返信作成リソースには、空でないデータが必要です。 |
| `attributes.resource.sourceUrl` | 文字列 | 存在する場合はソースURLを返しました。これらのコンテンツ本文では、通常のリソース作成編集として転送されていません。 |
| `attributes.resource.state` | 文字列 | 返される状態は、処理/成功/失敗を記述できます。 これは処理時間の保証ではありません。 |
| `attributes.resource.duration` | 整数 | 秒単位で返されたデュレーションです。content-bodyのデュレーション編集として転送されていません。 |
| `attributes.resource.id` | 存在しない | これらの埋め込み応答は、リソースIDを提供しません。 このオブジェクトからリソースIDフィルタを作成しないでください。 |
| `attributes.myPoll` | Object | 埋め込みoptionIdおよびdateCreated。 ID/型ラッパーまたは`relationships.myPoll`リンケージは必要ありません。 |

### ユーザー、スキル、スキルレベルの拡張

含まれるユーザーは、独自のID、属性、および許可された関係を持つトップレベルのtype=ユーザーリソースです。 ソーシャルプロファイルの`attributes.user`は埋め込み属性オブジェクトであり、同じトップレベルのラッパーではありません。 ピアフィールドとセルフフィールドは異なる場合があります。 アプリケーションに必要な名前/アバターのフィールドを使用し、非公開ユーザーの詳細を公開しないでください。これらの情報は、共有フィールドのリストに表示されるためです。

| 関連リソース | 読み取るフィールドキー | 関係キー |
| --- | --- | --- |
| user | `attributes.name`、avatarUrl、bio、contentLocale、email、enrollOnClick、fields、gamificationEnabled、lastLoginDate、metadata、pointsEarned、pointsRedeemed、preferredResolution、profile、roles、state、timeZoneCode、uiLocale、userType、userUniqueId、UUIDフィールドbinUserIdが返されました | `relationships.account.data`および`relationships.manager.data`が許可されている場所です。 すべてのピアフィールドまたはマネージャーリンクが使用できるわけではありません。 |
| skill | `attributes.name`、説明、状態 | type=skillLevelとそれ自体のIDを持つ`relationships.levels.data[]`。 |
| skillLevel | `attributes.name`、level （文字列）、maxCredits （数値）、存在する場所を入力 | `relationships.skill.data`、返された場合はオプションの`relationships.badge.data`。 |

返されたユーザーの`relationships.manager.data`または`GET /user?include=manager`からマネージャーIDを取得します（許可されている場合）。その後、個別に承認された`GET /users/{id}`を使用します。 `GET /user?include=account`からアカウントIDを取得するか、`relationships.account.data`を返します。これらの操作では、地域ホストまたは本文フィールドに代わるものではありません。 `GET /skills/{skillId}?include=levels`またはスキルの返されたレベルリンケージからスキルレベルIDを取得します。 オプションのバッジリンケージが表示に使用される場合は、返されたスキルレベル`relationships.badge.data`からバッジIDを取得し（たとえば、`GET /skills/{skillId}?include=levels`まで）、個別に許可された`GET /badges/{id}`を使用します。 掲示板スキル定義IDをバッジIDで置き換えないでください。

### 掲示板ユーザーの検索結果

| 正確なキー | 意味 |
| --- | --- |
| `data[].type` / id | プライマリsearchResultリソースID。 |
| `data[].attributes.name`、modelType、modelSubType、state、description | 入力された場所の検索/表示情報を返しました。 この掲示板ユーザーによる検索は、カタログやコースの検索ではありません。 |
| `data[].attributes.snippets[].snippet` / snippetType | 埋め込まれたスニペットテキストと一致フィールド表示。 スニペットテキストにはマークアップのハイライトを含めることができます。 |
| `data[].attributes.email` | この操作のトップレベルの学習者の検索結果属性として入力されません。 スニペットは、無制限の電子メール書き出しではありません。 |
| `data[].relationships.model.data` | 実際の関連タイプ/ID。 共有関係は多相性です。この操作でサポートされている拡張はユーザーを対象としています。 |
| 含まれる[] | 要求された利用可能な関連する完全なリソース。検索結果の位置ではなく、タイプとIDで結合します。 |

### レポートの本文とエラー情報

投稿、コメント、返信のレポート本文では、`data.type`=reportAbuseと`data.attributes.reason`を文字列として使用します。 レポートに成功した場合、レポートリソースは返されません。 掲示板レポートは、本文を使用しないアクションです。 処理された要求エラーについては、[エラーのトラブルシューティング](#errors)で説明されているフラットな状態/タイトル/ソース情報を読み、コード/errorIdが存在する場合にのみ確認してください。

不明な属性は無視できますが、認識されたフィールドの誤った型は失敗する可能性があります。 最小限のエンドポイントボディを使用し、書き込み後に意図した値を確認します。レスポンス全体をPATCHにペーストしないでください。

<a id="includes"></a>

## 関連情報を取得するにはincludeを使用します

### リンケージと埋め込み属性の異なる読み取り

[含める]は、操作が発行され、その操作を使用する場所でのみ使用します。 クリーンなリクエストとは、includeクエリを持たないリクエストのことです。 クリーンな応答には、関係リンケージ、埋め込みオブジェクト、または自動的に含まれるメンションユーザーを含めることができます。 以下の省略形の例は、移動するためのキーを示しています。これらの例では、リンクされたオブジェクトやピア属性がすべて返されることを保証しているわけではありません。

| 応答場所 | 使い方 |
| --- | --- |
| データまたはデータ[] | 主リソース。型とIDの両方を保持します。 |
| `data.attributes` | 通常の読み取り可能な属性と埋め込みオブジェクト。 |
| `data.relationships.<name>.data` | 関連タイプ/IDリンケージ。 リンケージ識別子は、完全な関連オブジェクトではありません。 |
| 含まれる[] | 完全な関連リソース（使用可能な場合）。ペア（タイプ、ID）で一致します。 |
| socialProfileの`attributes.user` / windowedStats | 埋め込み属性です。`relationships.user`や含まれるユーザーラッパーではありません。 ユーザーIDにプロファイル`data.id`を使用します。 |
| `attributes.resource` /コンテンツに対するmyPoll | 別のインクルードリソースへのIDリンクではなく、埋め込み値。 |
| 存在する`meta.errors[]` | 成功したHTTP応答には、部分的な読み込みの情報が含まれる場合があります。 関連するリンクは、解決できない場合にも省略できます。 |

すべての手順で、リンクされている&#x200B;**型とIDを一緒に**&#x200B;一致させ、含まれているオブジェクトと一致させます。 IDのみ、または配列の位置では一致しません。 リソースの種類を複数化してフォローアップURIを取得しないでください。 このガイドで説明されている、サポートされる詳細エンドポイントまたはID検出エンドポイントを使用してください。

カンマは通常、ボード読み取りのcreatedBy,skillsなどの兄弟の関係パスを要求します。 skills.levelsのように、ドットはチェーンに従います。 **掲示板ユーザー検索は例外です。**&#x200B;要求ごとに1つのドット区切りのパスを使用します。モデルの展開をコンマで結合しないでください。

| 例： | 意味 |
| --- | --- |
| createdBy,skills | 掲示板の作成者と関連するスキル。 |
| skills.level | 掲示板スキル、リンクされたスキルレベル |
| parent.parent | コメントの場合：その投稿、次に投稿の掲示板。 返信の場合：そのコメント、次にコメントの投稿。 |
| parent.parent.parent | 返信するには、コメント、投稿、掲示板の順に選択します。 |
| model.manager | 掲示板ユーザー検索の場合：リンクされたユーザー、次にそのユーザーのマネージャー（許可されている場合）。 |
| `data.relationships.parent` | 不正：応答コンテナキーはパスを含まない。 |
| `attributes.resource` | include構文が正しくありません。resourceは読み込む埋め込み属性であり、送信する応答パス式ではありません。 |

インクルードを追加する場合は、元のフィルター、順序、ページサイズを維持します。 包含コンテキストが変更された場合、最初のページから開始し、同じコンテキストを維持したまま続行します。 通常ページの最大値は10のままです。 ボードユーザーによる検索の場合、各インクルードパスには最大7つのドット区切りのセグメントがあります。

### 操作とロールによるサポートを含める

| # | 操作 | 学習者を含む | Admin Include | 拡張/代替 | Inspectのキー |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /socialProfiles` | 公開/使用されていません | 利用できません | 返された属性からuserおよびwindowedStatsを直接読み取ります。 | `data[].attributes.user` / windowedStats |
| 2 | `GET /socialProfiles/{id}` | 公開/使用されていません | 利用できません | 返された属性からuserおよびwindowedStatsを直接読み取ります。 | `data.attributes.user` / windowedStats |
| 3 | `GET /socialProfiles/{id}/followed` | 公開/使用されていません | 利用できません | 返された属性からuserおよびwindowedStatsを直接読み取ります。 | `data[].attributes.user` / windowedStats |
| 4 | `GET /socialProfiles/{id}/followers` | 公開/使用されていません | 利用できません | 返された属性からuserおよびwindowedStatsを直接読み取ります。 | `data[].attributes.user` / windowedStats |
| 5 | `POST /socialProfiles/{id}/followers` | 公開/使用されていません | 利用できません | 返された属性からuserおよびwindowedStatsを直接読み取ります。 | 返されたリソース本文がありません。 |
| 6 | `DELETE /socialProfiles/{id}/followers` | 公開/使用されていません | 利用できません | 返された属性からuserおよびwindowedStatsを直接読み取ります。 | 返されたリソース本文がありません。 |
| 7 | `GET /boards` | 公開済み | 利用できません | createdBy; skills; then skills.levels | `data[].relationships.createdBy.data` / `relationships.skills.data[]` |
| 8 | `GET /boards/{id}` | 公開済み | 利用できません | createdBy; skills; then skills.levels | `data.relationships.createdBy.data` / `relationships.skills.data[]` |
| 9 | `POST /boards` | 公開/使用されていません | 利用できません | この書き込みに含めない。該当する場合は、その確認GETを使用する。 | 返されたリソースリンケージは、この書き込みにインクルードクエリを追加しません。 |
| 10 | `PATCH /boards/{id}` | 公開/使用されていません | 利用できません | この書き込みに含めない。該当する場合は、その確認GETを使用する。 | 返されたリソースリンケージは、この書き込みにインクルードクエリを追加しません。 |
| 11 | `DELETE /boards/{id}` | 公開/使用されていません | 利用できません | 関連リソースの拡張は行われないため、クリーン操作を使用してください。 | インクルードの応答は約束されていません。 |
| 12 | `POST /boards/{id}/favorite` | 公開/使用されていません | 利用できません | 関連リソースの拡張は行われないため、クリーン操作を使用してください。 | インクルードの応答は約束されていません。 |
| 13 | `DELETE /boards/{id}/favorite` | 公開/使用されていません | 利用できません | 関連リソースの拡張は行われないため、クリーン操作を使用してください。 | インクルードの応答は約束されていません。 |
| 14 | `GET /boards/{id}/moderators` | 公開済み | 利用できません | account; permitted managerまたはmanager.manager | `data[].relationships.account.data` / manager.data |
| 15 | `POST /boards/{id}/moderators` | 公開/使用されていません | 利用できません | この書き込みに含めない。該当する場合は、その確認GETを使用する。 | 返されたリソース本文がありません。 |
| 16 | `GET /boards/{id}/users` | 公開済み | 利用できません | account; permitted managerまたはmanager.manager | `data[].relationships.account.data` / manager.data |
| 17 | `POST /boards/{id}/users` | 公開/使用されていません | 利用できません | この書き込みに含めない。該当する場合は、その確認GETを使用する。 | 返されたリソース本文がありません。 |
| 18 | `POST /boards/{id}/reportAbuse` | 公開/使用されていません | 利用できません | 関連リソースの拡張は行われないため、クリーン操作を使用してください。 | インクルードの応答は約束されていません。 |
| 19 | `POST /boards/{id}/views` | 公開されましたが無視されました | 利用できません | 関連する掲示板データには`GET /boards/{id}`を個別に使用してください。 | ボディは返されません。 |
| 20 | `GET /social/board/{boardId}/user/search` | 公開済み | 利用できません | コールごとに1つのパス： model、許可される場合はmodel.manager | `data[].relationships.model.data` |
| 21 | `GET /boards/{id}/posts` | 公開済み | 利用できません | parent;createdBy；次にparent.skillsまたはparent.createdBy | `data[].relationships.parent.data` / createdBy.data |
| 22 | `POST /boards/{id}/posts` | 公開/使用されていません | 利用できません | この書き込みに含めない。該当する場合は、その確認GETを使用する。 | 返されたリソースリンケージは、この書き込みにインクルードクエリを追加しません。 |
| 23 | `GET /posts` | 公開済み | 利用できません | parent;createdBy；次にparent.skillsまたはparent.createdBy | `data[].relationships.parent.data` / createdBy.data |
| 24 | `GET /posts/{id}` | 公開済み | 利用できません | parent;createdBy；次にparent.skillsまたはparent.createdBy | `data.relationships.parent.data` / createdBy.data |
| 25 | `PATCH /posts/{id}` | 公開/使用されていません | 利用できません | この書き込みに含めない。該当する場合は、その確認GETを使用する。 | 返されたリソースリンケージは、この書き込みにインクルードクエリを追加しません。 |
| 26 | `DELETE /posts/{id}` | 公開/使用されていません | 利用できません | 関連リソースの拡張は行われないため、クリーン操作を使用してください。 | インクルードの応答は約束されていません。 |
| 27 | `POST /posts/{id}/pollvote` | 公開/使用されていません | 利用できません | 関連リソースの拡張は行われないため、クリーン操作を使用してください。 | インクルードの応答は約束されていません。 |
| 28 | `POST /posts/{id}/reportAbuse` | 公開/使用されていません | 利用できません | この書き込みに含めない。該当する場合は、その確認GETを使用する。 | 返されたリソース本文がありません。 |
| 29 | `POST /posts/{id}/vote` | 公開/使用されていません | 利用できません | 関連リソースの拡張は行われないため、クリーン操作を使用してください。 | インクルードの応答は約束されていません。 |
| 30 | `DELETE /posts/{id}/vote` | 公開/使用されていません | 利用できません | 関連リソースの拡張は行われないため、クリーン操作を使用してください。 | インクルードの応答は約束されていません。 |
| 31 | `GET /posts/{id}/comments` | 公開済み | 利用できません | parent; createdBy; then parent.parent | `data[].relationships.parent.data` / createdBy.data |
| 32 | `POST /posts/{id}/comments` | 公開/使用されていません | 利用できません | この書き込みに含めない。該当する場合は、その確認GETを使用する。 | 返されたリソースリンケージは、この書き込みにインクルードクエリを追加しません。 |
| 33 | `GET /comments/{id}` | 公開済み | 利用できません | parent; createdBy; then parent.parent | `data.relationships.parent.data` / createdBy.data |
| 34 | `PATCH /comments/{id}` | 公開/使用されていません | 利用できません | この書き込みに含めない。該当する場合は、その確認GETを使用する。 | 返されたリソースリンケージは、この書き込みにインクルードクエリを追加しません。 |
| 35 | `DELETE /comments/{id}` | 公開/使用されていません | 利用できません | 関連リソースの拡張は行われないため、クリーン操作を使用してください。 | インクルードの応答は約束されていません。 |
| 36 | `POST /comments/{id}/reportAbuse` | 公開/使用されていません | 利用できません | この書き込みに含めない。該当する場合は、その確認GETを使用する。 | 返されたリソース本文がありません。 |
| 37 | `POST /comments/{id}/vote` | 公開/使用されていません | 利用できません | 関連リソースの拡張は行われないため、クリーン操作を使用してください。 | インクルードの応答は約束されていません。 |
| 38 | `DELETE /comments/{id}/vote` | 公開/使用されていません | 利用できません | 関連リソースの拡張は行われないため、クリーン操作を使用してください。 | インクルードの応答は約束されていません。 |
| 39 | `GET /comments/{id}/replies` | 公開済み | 利用できません | parent; createdBy; then parent.parent.parent | `data[].relationships.parent.data` / createdBy.data |
| 40 | `POST /comments/{id}/replies` | 公開/使用されていません | 利用できません | この書き込みに含めない。該当する場合は、その確認GETを使用する。 | 返されたリソースリンケージは、この書き込みにインクルードクエリを追加しません。 |
| 41 | `GET /replies/{id}` | 公開済み | 利用できません | parent; createdBy; then parent.parent.parent | `data.relationships.parent.data` / createdBy.data |
| 42 | `PATCH /replies/{id}` | 公開/使用されていません | 利用できません | この書き込みに含めない。該当する場合は、その確認GETを使用する。 | 返されたリソースリンケージは、この書き込みにインクルードクエリを追加しません。 |
| 43 | `DELETE /replies/{id}` | 公開/使用されていません | 利用できません | 関連リソースの拡張は行われないため、クリーン操作を使用してください。 | インクルードの応答は約束されていません。 |
| 44 | `POST /replies/{id}/reportAbuse` | 公開/使用されていません | 利用できません | この書き込みに含めない。該当する場合は、その確認GETを使用する。 | 返されたリソース本文がありません。 |
| 45 | `POST /replies/{id}/vote` | 公開/使用されていません | 利用できません | 関連リソースの拡張は行われないため、クリーン操作を使用してください。 | インクルードの応答は約束されていません。 |
| 46 | `DELETE /replies/{id}/vote` | 公開/使用されていません | 利用できません | 関連リソースの拡張は行われないため、クリーン操作を使用してください。 | インクルードの応答は約束されていません。 |

### 掲示板：作成者、スキル、スキルレベル

`learner:read`と`GET /boards`から返された掲示板IDを使用します。 掲示板リストのデータ[]の下に同じフィールドが表示されます。 すべてのサンプルIDをテストアカウントの値に置き換えます。

#### すっきりした掲示板の呼び出しを開始する

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101
```

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "visibility": "PUBLIC"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

`data.attributes.name`と使用可能なリンケージを読み取ります。 `data.relationships.createdBy.data`はユーザー識別子です。`data.relationships.skills.data[]`にはスキル識別子が含まれています。 この例はリンケージのみであり、クリーンな応答に含まれるオブジェクトが含まれないことが保証されているわけではありません。

#### 作成者を追加

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101?include=createdBy
```

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "visibility": "PUBLIC"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "48213",
      "type": "user",
      "attributes": {
        "name": "Jordan Lee",
        "avatarUrl": "https://example.com/avatars/48213.png"
      }
    }
  ]
}
```

type=user/id=48213のcreatedBy.dataをフォローし、含まれているペアを探して、一致したユーザーの`attributes.name`を読み取ります。 `relationships.createdBy.data.attributes`で完全なユーザーを読み取らないでください。

#### 作成者と一緒にスキルを追加

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101?include=createdBy,skills
```

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "visibility": "PUBLIC"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "48213",
      "type": "user",
      "attributes": {
        "name": "Jordan Lee",
        "avatarUrl": "https://example.com/avatars/48213.png"
      }
    },
    {
      "id": "5107",
      "type": "skill",
      "attributes": {
        "name": "API Integration",
        "state": "Active"
      },
      "relationships": {
        "levels": {
          "data": [
            {
              "id": "5107_1",
              "type": "skillLevel"
            }
          ]
        }
      }
    }
  ]
}
```

各skills.data[] 識別子をtype=skillでフォローします。 一致したスキルの`attributes.name`/stateとそのレベルのリンケージを読み取ります。 スキル定義IDは`GET /skills`から、スキルレベルIDは返されたレベルリンケージまたは`GET /skills/{skillId}?include=levels`から取得されます。

#### スキルからレベルに進む

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101?include=createdBy,skills.levels
```

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "visibility": "PUBLIC"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "48213",
      "type": "user",
      "attributes": {
        "name": "Jordan Lee",
        "avatarUrl": "https://example.com/avatars/48213.png"
      }
    },
    {
      "id": "5107",
      "type": "skill",
      "attributes": {
        "name": "API Integration",
        "state": "Active"
      },
      "relationships": {
        "levels": {
          "data": [
            {
              "id": "5107_1",
              "type": "skillLevel"
            }
          ]
        }
      }
    },
    {
      "id": "5107_1",
      "type": "skillLevel",
      "attributes": {
        "name": "Foundation",
        "level": "1",
        "maxCredits": 10
      },
      "relationships": {
        "skill": {
          "data": {
            "id": "5107",
            "type": "skill"
          }
        }
      }
    }
  ]
}
```

最初にボード – >スキルをタイプ/ID別に一致させ、そのスキルの`relationships.levels.data[]`に従ってtype=skillLevel/id=5107_1に移動します。 読み取りレベル。`attributes.level` を表す文字列で、maxCreditsを表す数値です。 レベルIDの例は説明的な戻り値です。スキルIDから生成しないでください。

### 投稿：親掲示板と掲示板のスキル

`GET /boards/{id}/posts`または`GET /posts`の投稿IDを使用します。 リスト応答を展開する場合は、リストの明示的な並べ替えおよび状態フィルターを維持します。

#### 含めないで投稿を読む

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts/93101
```

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks help before posting to a private board?",
      "postingType": "QUESTION"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  }
}
```

`data.type`=postおよび`data.relationships.parent.data`を読み取ります。 親ページのtype=postではなく、type=boardです。 このリンケージは、後続のボード読み取りのためのボードIDを提供します。

#### 親掲示板を解決する

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts/93101?include=parent
```

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks help before posting to a private board?",
      "postingType": "QUESTION"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  },
  "included": [
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "visibility": "PUBLIC"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "skills": {
          "data": [
            {
              "id": "5107",
              "type": "skill"
            }
          ]
        }
      }
    }
  ]
}
```

親.data type=board/id=72101がインクルードに含まれていると一致させます。 掲示板の`attributes.name`と、掲示板の作成者とスキルのリンクを読み上げます。

#### 掲示板のスキルに拡張

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts/93101?include=parent,parent.skills
```

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks help before posting to a private board?",
      "postingType": "QUESTION"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  },
  "included": [
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "visibility": "PUBLIC"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "skills": {
          "data": [
            {
              "id": "5107",
              "type": "skill"
            }
          ]
        }
      }
    },
    {
      "id": "5107",
      "type": "skill",
      "attributes": {
        "name": "API Integration",
        "state": "Active"
      },
      "relationships": {
        "levels": {
          "data": [
            {
              "id": "5107_1",
              "type": "skillLevel"
            }
          ]
        }
      }
    }
  ]
}
```

2番目のパスは、投稿の属性ではなく、掲示板の`relationships.skills.data[]`から続きます。 type=skill/id=5107に一致し、その名前を読み取ります。 parent.skills.levelsは、同じ返されたスキルレベルの関係を利用可能な場合は継続できます。

### コメント：投稿、掲示板

#### 簡潔なコメントで始める

```http
GET https://learningmanager.adobe.com/primeapi/v2/comments/112101
```

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and permitted access."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  }
}
```

コメントの親リンケージはtype=post/id=93101です。 そのcreatedByリンケージは、質問投稿の所有者ではなく、コメントの所有者を識別します。

#### 投稿を解決する

```http
GET https://learningmanager.adobe.com/primeapi/v2/comments/112101?include=parent
```

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and permitted access."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  },
  "included": [
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "postingType": "QUESTION"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    }
  ]
}
```

type=post/id=93101を含めて検索します。 postingTypeと、投稿自身の作成者および親のリンケージを読み取ります。 これらのキーは、個別に許可された質疑応答のワークフローで役立ちます。

#### 掲示板に進む

```http
GET https://learningmanager.adobe.com/primeapi/v2/comments/112101?include=parent,parent.parent
```

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and permitted access."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  },
  "included": [
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "postingType": "QUESTION"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    },
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "visibility": "PUBLIC"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "skills": {
          "data": [
            {
              "id": "5107",
              "type": "skill"
            }
          ]
        }
      }
    }
  ]
}
```

含まれている投稿の`relationships.parent.data`に従って、type=board/id=72101に移動します。 含まれているペアと一致し、その名前を読み取ります。 parent.parentをプライマリコメントの2番目の親属性として扱わないでください。

### 返信：コメント、投稿、および掲示板

#### 簡潔な回答で始める

```http
GET https://learningmanager.adobe.com/primeapi/v2/replies/121101
```

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned IDs for the same account."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  }
}
```

応答の親リンケージはtype=comment/id=112101です。 これは投稿または掲示板の識別子ではありません。

#### コメントを解決する

```http
GET https://learningmanager.adobe.com/primeapi/v2/replies/121101?include=parent
```

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned IDs for the same account."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  },
  "included": [
    {
      "id": "112101",
      "type": "comment",
      "attributes": {
        "text": "Check the board audience and permitted access."
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "93101",
            "type": "post"
          }
        }
      }
    }
  ]
}
```

含まれている親コメントと一致させます。 テキストと独自の投稿リンケージを読み込みます。 プライマリ返信IDをコメントIDとして再利用しないでください。

#### 親投稿を追加

```http
GET https://learningmanager.adobe.com/primeapi/v2/replies/121101?include=parent,parent.parent
```

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned IDs for the same account."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  },
  "included": [
    {
      "id": "112101",
      "type": "comment",
      "attributes": {
        "text": "Check the board audience and permitted access."
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "93101",
            "type": "post"
          }
        }
      }
    },
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "postingType": "QUESTION"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    }
  ]
}
```

含まれているコメントのparent.dataに従って、 type=post/id=93101に移動します。 投稿のテキスト、postingType、掲示板のリンケージを読み上げます。

#### 掲示板に進む

```http
GET https://learningmanager.adobe.com/primeapi/v2/replies/121101?include=parent,parent.parent,parent.parent.parent
```

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned IDs for the same account."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  },
  "included": [
    {
      "id": "112101",
      "type": "comment",
      "attributes": {
        "text": "Check the board audience and permitted access."
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "93101",
            "type": "post"
          }
        }
      }
    },
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "postingType": "QUESTION"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    },
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "visibility": "PUBLIC"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "skills": {
          "data": [
            {
              "id": "5107",
              "type": "skill"
            }
          ]
        }
      }
    }
  ]
}
```

返信/コメント/投稿/掲示板を移動します。各ステップでタイプとIDが一致しています。 一致するリソースは、組み込み時に任意の順序で表示できます。 パスは3つの関係セグメントであり、3つのJSONコンテナ名ではありません。

### 掲示板ユーザーとモデレーターのリスト

両方の名簿の読み取りはユーザーリソースを返しますが、それぞれ異なるメンバーシップロールを表します。 includeには、ユーザーが許可した関係を使用します。include=boardは要求しないでください。 同じ拡張パターンが/moderatorsにも適用されます。

#### クリーンなユーザー名簿を読む

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72102/users?page[offset]=0&page[limit]=10
```

```json
{
  "data": [
    {
      "id": "48214",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "avatarUrl": "https://example.com/avatars/48214.png"
      }
    }
  ]
}
```

各ユーザー`data[].id`と必要な表示属性を読み取ります。 空の名簿だけでは、掲示板の存在を検証したり、他の参加者の役割が存在しないことを証明したりすることはできません。

#### 許可されたアカウント関係の追加

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72102/users?page[offset]=0&page[limit]=10&include=account
```

```json
{
  "data": [
    {
      "id": "48214",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "avatarUrl": "https://example.com/avatars/48214.png"
      },
      "relationships": {
        "account": {
          "data": {
            "id": "9011",
            "type": "account"
          }
        }
      }
    }
  ],
  "included": [
    {
      "id": "9011",
      "type": "account",
      "attributes": {
        "name": "Example Learning Account"
      }
    }
  ]
}
```

勘定科目関連が使用可能な場合は、 type=account/id=9011をインクルードに一致させます。 ソーシャルプロファイルの埋め込みユーザーオブジェクトからではなく、返されたユーザーアカウントリンケージまたは`GET /user?include=account`からアカウントIDを取得します。 許可されたマネージャー拡張は同じユーザーリンクパターンに従います。プライベートピアマネージャーチェーンがない場合があります。

### ボードユーザーによる検索と多形モデル

共有されたsearchResultリソースには、多相性モデル関係があります。 含まれるオブジェクトの移動方法を選択する前に、実際の`relationships.model.data.type`/idを読み取ってください。 この掲示板ユーザー操作はユーザーを拡大します。「含める」を変更しても、コース、カタログ、または別のモデルファミリーを検索することはできません。

#### まず初めに基板ユーザーを徹底的に調べよう。

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10
```

```json
{
  "data": [
    {
      "id": "48214",
      "type": "searchResult",
      "attributes": {
        "name": "Casey Chen",
        "modelType": "user"
      },
      "relationships": {
        "model": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        }
      }
    }
  ]
}
```

主なタイプはsearchResultですが、モデルリンケージにはtype=userがあります。 すべてのプライマリIDが任意のユーザー/リソースタイプに属していると仮定するのではなく、モデルのリンケージを使用して照合します。

#### リンクされたユーザーをリクエスト

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10&include=model
```

```json
{
  "data": [
    {
      "id": "48214",
      "type": "searchResult",
      "attributes": {
        "name": "Casey Chen",
        "modelType": "user"
      },
      "relationships": {
        "model": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        }
      }
    }
  ],
  "included": [
    {
      "id": "48214",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "avatarUrl": "https://example.com/avatars/48214.png"
      }
    }
  ]
}
```

model.data type=user/id=48214と一致し、含まれるユーザーの`attributes.name`を読み取ります。 トップレベルの学習者の検索結果の電子メール属性は、この操作では入力されません。

#### 1つのマネージャーパスで拡張します（許可されている場合）

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10&include=model.manager
```

```json
{
  "data": [
    {
      "id": "48214",
      "type": "searchResult",
      "attributes": {
        "name": "Casey Chen",
        "modelType": "user"
      },
      "relationships": {
        "model": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        }
      }
    }
  ],
  "included": [
    {
      "id": "48214",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "avatarUrl": "https://example.com/avatars/48214.png"
      },
      "relationships": {
        "manager": {
          "data": {
            "id": "48216",
            "type": "user"
          }
        }
      }
    },
    {
      "id": "48216",
      "type": "user",
      "attributes": {
        "name": "Taylor Morgan",
        "avatarUrl": "https://example.com/avatars/48216.png"
      }
    }
  ]
}
```

許可されたリンケージが返される場合は、最初にモデルユーザーと一致させ、次にそのユーザーの`relationships.manager.data`をtype=user/id=48216と一致させます。 マネージャーIDは、返されたリンケージまたは個別に許可されたユーザー読み取りから取得されます。 これは条件付きシェイプの例です。リンケージがない場合、マネージャは作成されません。 include=model,model.managerではなく、1つのパスmodel.managerを使用します。

### リレーションシップを確立せずに埋め込みコンテンツを読み取る

```json
{
  "data": {
    "id": "93102",
    "type": "post",
    "attributes": {
      "postingType": "POLL",
      "text": "Which check should be completed first?",
      "otherData": "[{\"id\":1,\"text\":\"Check board visibility\",\"resourceId\":null},{\"id\":2,\"text\":\"Check caller access\",\"resourceId\":null}]",
      "myPoll": {
        "optionId": 2,
        "dateCreated": "2026-10-21T11:00:00.000Z"
      },
      "resource": {
        "contentType": "FILE",
        "data": "https://example.com/social/test-file.pdf",
        "sourceUrl": "https://example.com/social/test-file.pdf",
        "state": "SUCCESS",
        "duration": 0
      }
    }
  }
}
```

myPollとresourceは埋め込み属性です。 返される選択項目としてmyPoll.optionIdを読み取り、リソース値/URLとしてresource.dataを読み取ります。 いずれのオブジェクトも、これら5つのグループで個別のリソースフィルタとして使用するIDを提供しません。 オプションIDは、投稿のotherData文字列で表されるオプションから取得されます。pollvoteでそれらの実際のオプションIDのいずれかを使用します。 この例のURLはダミーの値であり、すぐに使用できるアップロード済みアセットではありません。

### 欠落したデータおよび部分的な関連データの処理

1. 不足しているリレーションシップキー、明示的なnullまたは空のリンケージ、完全なオブジェクトを持たない識別子、および使用可能なインクルードオブジェクトを区別します。 見つからない属性を作成しないでください。
2. リンケージが存在する場合は、型とIDで一致します。一致しない場合は、リンクされたオブジェクトが存在しないと主張するのではなく、リレーションを未解決のままにします。
3. Inspect `meta.errors`が返された場合、未解決のリンケージも省略できることに注意してください。 200応答は、要求された拡張がすべて完了したことを証明するものではありません。
4. 正しい承認済み詳細エンドポイントを使用して、必要なデータを個別に解決します。 同じアカウント/地域を維持し、未承認の返信元にベアラートークンを送信しないでください。
5. 管理者または掲示板の参加者：UIの基になるオブジェクトとオーディエンスで、正規のアクセスまたはデータの問題を確認します。 統合により、無効なパスが修正されます。作成者は、ピアの可視性またはトークンのスコープを上書きできません。

<a id="social-profile"></a>

## ソーシャルプロファイルAPI

社会統計を読んで人々をフォローしてください。 ソーシャルプロファイルIDはユーザーIDと同じですが、ソーシャルプロファイルの結果は、使用可能なソーシャル統計によって異なります。

<a id="endpoint-1"></a>

### エンドポイント1

**GET /socialProfiles**

ソーシャルポイントまたは投稿数で順序付けされたソーシャルプロファイルを読み取ります。オプションの投稿数タイムウィンドウを使用できます。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | `learner:read`で利用可能 |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

目的のアカウントに学習者トークンを使用します。 このランキングは、UIのスコープが設定されたリーダーボードや無制限のディレクトリのレプリカではなく、アカウント全体のソーシャルアクティビティビューとして扱います。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| ページ[オフセット] | クエリ | 不可 | 整数、デフォルトは0 | スキップするレコードの数。 負でない値を使用してください。 |
| ページ[制限] | クエリ | 不可 | 整数、デフォルト10 | 通常の最大値は10で、含めるかどうかを指定します。 正のページサイズを使用してください。 |
| sort | クエリ | 不可 | 文字列； default -socialPoints | 許可された値： socialPoints、-socialPoints、-postCount、-postCount。 |
| filter.window | クエリ | 不可 | 文字列； default allTime | 使用できる値： allTime、7、14、30 有効期間のsocialPointsではなく、ウィンドウ表示された投稿数に適用されます。 |

**要求**

```http
GET https://learningmanager.adobe.com/primeapi/v2/socialProfiles?page[offset]=0&page[limit]=10&sort=-socialPoints&filter.window=7
```

**リクエストの本文**

**ボディがありません。** 表示されたパスおよびクエリパラメーターを使用します。

**回答**

200 OK。 省略形の応答。表示属性は返されるレコードによって異なります。

```json
{
  "data": [
    {
      "id": "48213",
      "type": "socialProfile",
      "attributes": {
        "commentCount": 7,
        "followerCount": 3,
        "postCount": 9,
        "socialPoints": 120,
        "user": {
          "name": "Jordan Lee",
          "avatarUrl": "https://example.com/avatars/48213.png"
        },
        "windowedStats": {
          "postCount": 3
        }
      }
    }
  ]
}
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | オフセット。既定のオフセット0および制限10。通常の最大10。 |
| 並べ替え | 許可された4つのソート値を使用します。 先頭のマイナス記号は、対応する降順を選択します。 |
| 学習者は次のとおりです | 公開または使用されていません。 ユーザーの詳細とwindowedStatsは埋め込み属性であり、include拡張ではありません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | ページ制限を超えました | 通常の最大ページ数は10です。 | [注文した手順](#error-page) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | 負のページ値および無効なクエリ値を修正します。 | [注文した手順](#error-format) |
| 400 | フィールドタイプが正しくない | サポートされているsortおよびfilter.window値を使用します。 | [注文した手順](#error-query-values) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |

**結果の確認**

`data[].id`と`data[].attributes`を読み取ります。 ユーザー名は`attributes.user.name`です。 要求されたウィンドウの`attributes.windowedStats.postCount`と、返されたソーシャルポイントの`attributes.socialPoints`を読み取ります。

**使用上の注意**

- `attributes.user.id`を読み取らないでください。埋め込まれたユーザーオブジェクトは、IDを省略します。 プロファイル`data.id`はユーザーIDです。
- このウィンドウでは、生涯のソーシャルポイント合計ではなく、カウント後の統計が変更されます。 並べ替えまたはウィンドウが変更された場合に新しいページシーケンスを開始します。

<a id="endpoint-2"></a>

### エンドポイント2

**GET /socialProfiles/{id}**

1人のユーザーのソーシャル統計と埋め込みユーザーの詳細を表示します。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | `learner:read`で利用可能 |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

`GET /user`、`GET /users`、またはプロファイルリストからユーザーIDを取得します。 アカウントユーザーレコードだけでは、社会統計レコードが保証されるわけではありません。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /user`、`GET /users`、または`GET /socialProfiles`のユーザーID。 |

**要求**

```http
GET https://learningmanager.adobe.com/primeapi/v2/socialProfiles/48213
```

**リクエストの本文**

**ボディがありません。** 表示されたパスおよびクエリパラメーターを使用します。

**回答**

1つのsocialProfileリソースで200 OKです。 成功図形の省略形：

```json
{
  "data": {
    "id": "48213",
    "type": "socialProfile",
    "attributes": {
      "commentCount": 7,
      "followerCount": 3,
      "postCount": 9,
      "socialPoints": 120,
      "user": {
        "name": "Jordan Lee",
        "avatarUrl": "https://example.com/avatars/48213.png"
      },
      "windowedStats": {
        "postCount": 9
      }
    }
  }
}
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | 該当しません。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | 公開または使用されていません。 ユーザーの詳細とwindowedStatsは埋め込み属性であり、include拡張ではありません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | オブジェクトが存在しません | 要求されたソーシャルプロファイルの結果は利用できません。 | [注文した手順](#error-object) |
| 400 | 一般的なエラー。 入力した内容を確認します。 | 正しくない数字のユーザーIDを修正してください。 | [注文した手順](#error-format) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |

**結果の確認**

ユーザーIDとして`data.id`を読み取ります。 `data.attributes`の統計情報と`data.attributes.user`のユーザーの詳細を読みます。 埋め込みユーザーを読み取るために`data.relationships.user`リンケージは必要ありません。

**使用上の注意**

- filter.windowパラメーターがここに公開されていません。選択したポストカウントウィンドウのリストエンドポイントを使用してください。
- これは、アカウントユーザーの名前、電子メール、または経歴を編集するためのAPIではありません。

<a id="endpoint-3"></a>

### エンドポイント3

**GET /socialProfiles/{id}/followed**

認証された学習者がフォローしているユーザーを一覧表示します。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | `learner:read`で利用可能 |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

同じ学習者トークンを使用して`GET /user`を呼び出し、パスで`data.id`を使用します。 この操作はセルフオンリーです。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | この同じトークンを持つ`GET /user`の現在のユーザーIDが必要です。 |
| ページ[オフセット] | クエリ | 不可 | 整数、デフォルトは0 | スキップするレコードの数。 負でない値を使用してください。 |
| ページ[制限] | クエリ | 不可 | 整数、デフォルト10 | 通常の最大値は10で、含めるかどうかを指定します。 正のページサイズを使用してください。 |
| sort | クエリ | 不可 | 文字列、デフォルトはdateCreated | 使用できる値： dateCreated、-dateCreated。 追跡関連の作成日を注文します。 |

**要求**

```http
GET https://learningmanager.adobe.com/primeapi/v2/socialProfiles/48213/followed?page[offset]=0&page[limit]=10&sort=dateCreated
```

**リクエストの本文**

**ボディがありません。** 表示されたパスおよびクエリパラメーターを使用します。

**回答**

socialProfileリストで200 OKです。 空のデータ配列は、学習者が一致する人の後に続かないことを意味する場合があります。

```json
{
  "data": [
    {
      "id": "48214",
      "type": "socialProfile",
      "attributes": {
        "commentCount": 7,
        "followerCount": 5,
        "postCount": 18,
        "socialPoints": 150,
        "user": {
          "name": "Casey Chen",
          "avatarUrl": "https://example.com/avatars/48214.png"
        },
        "windowedStats": {
          "postCount": 18
        }
      }
    }
  ]
}
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | オフセット。デフォルトは0/10、通常の最大は10です。 |
| 並べ替え | dateCreatedまたは – dateCreated;デフォルトはdateCreated。 |
| 学習者は次のとおりです | 公開または使用されていません。 ユーザーの詳細とwindowedStatsは埋め込み属性であり、include拡張ではありません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | ページ制限を超えました | 通常の最大ページ数は10です。 | [注文した手順](#error-page) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | 負のページ値および無効なクエリ値を修正します。 | [注文した手順](#error-format) |
| 400 | ユーザーの不一致 | path変数のユーザーが現在のユーザーと一致しません | [注文した手順](#error-self) |
| 400 | フィールドタイプが正しくない | サポートされている並べ替え値を使用してください。 | [注文した手順](#error-query-values) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |

**結果の確認**

各`data[].id`は、呼び出し元が従うユーザーです。 そのIDをソーシャルプロファイルに使用するか、別のユーザーに許可して読み取りを許可します。

**使用上の注意**

- APIリファレンスの説明には、反対の方向を記述できます。 このパスは、呼び出し元が従うユーザーを返します。
- UIに他のユーザーが表示されている場合でも、そのユーザーのIDを置き換えないでください。

<a id="endpoint-4"></a>

### エンドポイント4

**GET /socialProfiles/{id}/followers**

パスで識別されたユーザーに従うユーザーを一覧表示します。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | `learner:read`で利用可能 |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

`GET /users`、`GET /user`、または`GET /socialProfiles`によって返されたターゲットユーザーIDを同じアカウントで使用します。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /user`、`GET /users`、または`GET /socialProfiles`のユーザーID。 |
| ページ[オフセット] | クエリ | 不可 | 整数、デフォルトは0 | スキップするレコードの数。 負でない値を使用してください。 |
| ページ[制限] | クエリ | 不可 | 整数、デフォルト10 | 通常の最大値は10で、含めるかどうかを指定します。 正のページサイズを使用してください。 |
| sort | クエリ | 不可 | 文字列、デフォルトはdateCreated | 使用できる値： dateCreated、-dateCreated。 追跡関連の作成日を注文します。 |

**要求**

```http
GET https://learningmanager.adobe.com/primeapi/v2/socialProfiles/48214/followers?page[offset]=0&page[limit]=10&sort=dateCreated
```

**リクエストの本文**

**ボディがありません。** 表示されたパスおよびクエリパラメーターを使用します。

**回答**

socialProfileリストで200 OKです。 省略形：

```json
{
  "data": [
    {
      "id": "48213",
      "type": "socialProfile",
      "attributes": {
        "commentCount": 7,
        "followerCount": 3,
        "postCount": 9,
        "socialPoints": 120,
        "user": {
          "name": "Jordan Lee",
          "avatarUrl": "https://example.com/avatars/48213.png"
        },
        "windowedStats": {
          "postCount": 3
        }
      }
    }
  ]
}
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | オフセット。デフォルトは0/10、通常の最大は10です。 |
| 並べ替え | dateCreatedまたは – dateCreated;デフォルトはdateCreated。 |
| 学習者は次のとおりです | 公開または使用されていません。 ユーザーの詳細とwindowedStatsは埋め込み属性であり、include拡張ではありません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | ページ制限を超えました | 通常の最大ページ数は10です。 | [注文した手順](#error-page) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | 負のページ値および無効なクエリ値を修正します。 | [注文した手順](#error-format) |
| 400 | フィールドタイプが正しくない | サポートされている並べ替え値を使用してください。 | [注文した手順](#error-query-values) |
| 400 | 一般的なエラー。 入力した内容を確認します。 | 正しくない数字のユーザーIDを修正してください。 | [注文した手順](#error-format) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |

**結果の確認**

各`data[].id`は、パスユーザーのフォロワーを識別します。 空のリストは、アカウントユーザーが存在しないことを証明するものではありません。

**使用上の注意**

- APIリファレンスの説明には、反対の方向を記述できます。 このパスは、ターゲットのフォロー中のリストではなく、ターゲットのフォロワーを返します。

<a id="endpoint-5"></a>

### エンドポイント5

**POST/socialProfiles/{id}/followers**

現在のアカウントでアクティブなユーザーを、認証された学習者としてフォローします。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | `learner:write`で利用可能 |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

別のテストユーザーを選択します。 `GET /users`または`GET /users/{id}`からターゲットIDを取得し、目的のアカウントとアクティブなユーザーを確認します。 確認GETには`learner:read`も必要です。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /users`または`GET /users/{id}`からフォローするターゲットユーザーID。 |

**要求**

```http
POST https://learningmanager.adobe.com/primeapi/v2/socialProfiles/48214/followers
```

**リクエストの本文**

**ボディがありません。** 表示されたパスおよびクエリパラメーターを使用します。

**回答**

201応答本文なしで作成されました。 返されるプロファイルまたはフォローレコードIDを想定しないでください。

```http
HTTP/1.1 201 Created
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | 該当しません。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | 公開または使用されていません。 ユーザーの詳細とwindowedStatsは埋め込み属性であり、include拡張ではありません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | オブジェクトが存在しません | ターゲットはこのアカウントで使用可能なアクティブなユーザーではありません。 | [注文した手順](#error-object) |
| 400 | 一般的なエラー。 入力した内容を確認します。 | 正しくない形式のターゲットユーザーIDを修正してください。 | [注文した手順](#error-format) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |

**結果の確認**

`learner:read`を使用して、`GET /user`から呼び出し元IDを使用して`GET /socialProfiles/48213/followed`を呼び出します。 必要に応じてオフセットページに続くプロファイル`data.id`で、続くターゲットを検索します。

**使用上の注意**

- 成功応答は201で、API参照の一般的な200宣言ではありません。
- 文書化されていない要求本文を追加したり、フォローを繰り返すことがべき等の再試行であると想定したりしないでください。 不確かな結果が出た後に、まず以下のリストを読んでください。

<a id="endpoint-6"></a>

### エンドポイント6

**DELETE/socialProfiles/{id}/followers**

認証された学習者としてターゲットユーザーのフォローを停止します。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | `learner:write`で利用可能 |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

呼び出し元IDや構築されたフォローレコードIDではなく、ターゲットユーザーIDを使用します。 不確実な事前リクエストを調整する場合は、まず発信者の次のリストをお読みください。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /users`または呼び出し元の`GET /socialProfiles/{id}/followed`リストからフォロー解除するターゲットユーザーID。 |

**要求**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/socialProfiles/48214/followers
```

**リクエストの本文**

**ボディがありません。** 表示されたパスおよびクエリパラメーターを使用します。

**回答**

204コンテンツの提供の終了 JSON応答の本文がありません。

```http
HTTP/1.1 204 No Content
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | 該当しません。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | 公開または使用されていません。 ユーザーの詳細とwindowedStatsは埋め込み属性であり、include拡張ではありません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | オブジェクトが存在しません | ターゲットユーザーは現在のアカウントでは使用できません。 | [注文した手順](#error-object) |
| 400 | 一般的なエラー。 入力した内容を確認します。 | 対象のユーザーIDまたは形式の正しくない要求を修正します。 | [注文した手順](#error-format) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |

**結果の確認**

`learner:read`を使用して、呼び出し元の`GET /socialProfiles/{id}/followed`を呼び出し、返された次のシーケンス内にターゲットがないことを確認します。

**使用上の注意**

- 成功応答は204です。APIリファレンスに示されている汎用の200ではありません。
- このファミリの操作ではない`DELETE /socialProfiles/{id}`を使用しないでください。

<a id="board"></a>

## 掲示板API

掲示板を検索し、サポートされている掲示板の詳細、お気に入り、ユーザーメンバーシップ、モデレーター、ビュー、および掲示板ユーザー検索を使用します。 ユーザーとモデレーターのリストは、完全な参加者名簿ではなく、様々なメンバーシップの役割を表します。

<a id="endpoint-7"></a>

### エンドポイント7

**GET /掲示板**

現在のアカウントおよび呼び出し元のコンテキストで表示される掲示板を、サポートされているフィルターと順序を使用して一覧表示します。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | `learner:read`で利用可能 |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 10件のリクエスト/分 |

**電話する前**

意図した学習者コンテキストを使用します。 これらのフィルターを適用する前に、`GET /user`または`GET /users`から作成者IDを取得し、`GET /skills`からスキル定義IDを取得します。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| include | クエリ | 不可 | 文字列 | createdByやskillsなどの関連パス。 |
| ページ[オフセット] | クエリ | 不可 | 整数、デフォルトは0 | スキップするレコードの数。 負でない値を使用してください。 |
| ページ[制限] | クエリ | 不可 | 整数、デフォルト10 | 通常の最大値は10で、含めるかどうかを指定します。 正のページサイズを使用してください。 |
| sort | クエリ | 不可 | 文字列；既定の名前 | 許可：name、-name、-dateCreated、-dateUpdated、 relevance、-relevance、-dateCreated、-dateUpdated、 activityDate、-activityDate。 |
| filter.boardType | クエリ | 不可 | 文字列 | 許可： MyBoards、FavoriteBoards 通常の可視基板リストでは省略する。 |
| id | クエリ | 不可 | カンマ区切りID、最大10 | `GET /boards`から返された掲示板ID。アカウントと表示制限は引き続き適用されます。 |
| filter.createdBy | クエリ | 不可 | ユーザーID文字列 | `GET /user`または`GET /users`の作成者ID。 |
| filter.state | クエリ | 不可 | 文字列 | 許可：アクティブ、削除済み アクティブボードビューに対して意図的にACTIVEを設定します。 |
| filter.board.skills | クエリ | 不可 | スキルID （コンマ区切り） | `GET /skills`からのアクティブなスキル定義ID。 フィルタリングの前に検証します。 |

**要求**

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards?page[offset]=0&page[limit]=10&sort=name&filter.state=ACTIVE
```

**リクエストの本文**

**ボディがありません。** 表示されたパスおよびクエリパラメーターを使用します。

**回答**

200ボードのリストでOK。 省略形：

```json
{
  "data": [
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "description": "Share practical API integration questions.",
        "richTextdescription": "Share practical API integration questions.",
        "visibility": "PUBLIC",
        "state": "ACTIVE",
        "postingAllowed": true,
        "isFavorite": false,
        "postCount": 4,
        "viewsCount": 12,
        "userCount": 3
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "skills": {
          "data": [
            {
              "id": "5107",
              "type": "skill"
            }
          ]
        }
      }
    }
  ]
}
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | オフセット。デフォルトは0/10。標準の線端は10です。 公開されたIDバッチには最大10個のIDが含まれ、通常のページングをバイパスできます。 |
| 並べ替え | リストされたソート値を使用します。デフォルト名を使用します。 アクティビティの順序を設定するには、 activityDateまたは – activityDateを選択します。 |
| 学習者は次のとおりです | 公開済み createdByまたはskillsから開始し、これらの読み取りに兄弟パスを組み合わせ、関連するスキルレベルが返されるskills.levelsを拡張します。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | ページ制限を超えました | 通常の最大ページ数は10です。 | [注文した手順](#error-page) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | 負のページ値および無効なクエリ値を修正します。 | [注文した手順](#error-format) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | 10個を超えるIDクエリエントリ。 | [注文した手順](#error-ids) |
| 400 | フィールドタイプが正しくない | サポートされていないフィルターまたは並べ替えの値です。 | [注文した手順](#error-query-values) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | 無効なインクルードパスです。 | [注文した手順](#error-include) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |

**結果の確認**

後続の掲示板の操作のために`data[].id`を読み取ります。 アクションを提示する前に、可視性、状態、postingAllowed、および返された関係を確認してください。

**使用上の注意**

- MyBoardsは、学習者が作成または参加したボードおよび関連するプライベートメンバーシップをカバーします。FavoriteBoardsは、ショートカット/お気に入りビューです。 また、無制限のアカウント書き出しでもありません。
- MyBoardsとFavoriteBoardsは、アクティブなボードを選択します。 いずれかのカテゴリをfilter.state=DELETEDと組み合わせると、空の結果が生成されます。
- 基板のスキルフィルタIDがすべて存在しない場合には、フィルタは無効になり、フィルタされていない基板が返される。 対象者またはコンテンツフィルターとして使用する前に、スキルIDを確認してください。

<a id="endpoint-8"></a>

### エンドポイント8

**GET /掲示板/{id}**

選択した掲示板とそれに関連する作成者およびスキルのリンクを読み上げます。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | `learner:read`で利用可能 |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

POST IDやお気に入りのショートカット IDではなく、返された掲示板IDを使用します。 この掲示板を表示する学習者コンテキストを使用します。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /boards`からの掲示板IDまたは掲示板の作成応答`data.id`。 |
| include | クエリ | 不可 | 文字列 | createdByまたはskillsから開始し、サポートされているネストされたリレーションシップを使用します。 |

**要求**

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101
```

**リクエストの本文**

**ボディがありません。** 表示されたパスおよびクエリパラメーターを使用します。

**回答**

ボードリソースで200 OK。 省略形：

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "description": "Share practical API integration questions.",
      "richTextdescription": "Share practical API integration questions.",
      "visibility": "PUBLIC",
      "state": "ACTIVE",
      "postingAllowed": true,
      "isFavorite": false,
      "postCount": 4,
      "viewsCount": 12,
      "userCount": 3
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | 該当しません。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | 公開済み createdByまたはskillsから開始し、これらの読み取りに兄弟パスを組み合わせ、関連するスキルレベルが返されるskills.levelsを拡張します。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 401 | 不正アクセス | 掲示板がこの呼び出し元で使用できないか、表示掲示板の参照が一致しません。 | [注文した手順](#error-board-missing) |
| 400 | オブジェクトが存在しません | 要求された掲示板の結果または関連オブジェクトを返せませんでした。 | [注文した手順](#error-object) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | 無効なインクルードパスです。 | [注文した手順](#error-include) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |

**結果の確認**

掲示板IDとして`data.id`を読み取ります。 作成者のリンケージには`relationships.createdBy.data`を使用し、スキル定義のリンケージには`relationships.skills.data[]`を使用します。 要求され、使用可能な場合は、完全な関連オブジェクトが含まれます。

**使用上の注意**

- postingAllowedをOAuth付与として、または他のユーザーのコンテンツを編集する権限として扱わないでください。
- プライベートボードアクセスは、掲示板を優先して作成されるものではありません。

<a id="endpoint-9"></a>

### エンドポイント9

**POST/掲示板**

名前、視聴者情報、スキルの関連付けを含む掲示板を作成します。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | 利用可能： `learner:read`、`learner:write` |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

管理者：ソーシャル学習を有効にし、呼び出し元の掲示板作成権限を確認して、アクティブなスキルを確認します。 開発者：スキルID 5107を`GET /skills`のアクティブな数値スキル定義IDに置き換えます。 テストアカウントを使用し、作成IDは入力しないでください。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| body | 本文 | 可 | JSONデータオブジェクト | type=board；必須の名前、可視性、および空でないスキルリンケージ。 |

**要求**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards
```

**リクエストの本文**

例の値をtest-account値に置き換えます。 このJSONを個別のリクエスト本文として貼り付けます。

```json
{
  "data": {
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "description": "Share practical API integration questions.",
      "visibility": "PUBLIC",
      "state": "ACTIVE"
    },
    "relationships": {
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

| 本文フィールド | 要件 |
| --- | --- |
| `data.type` | 掲示板。 |
| `data.id` | 作成時に省略します。 |
| `data.attributes.name` | 必須。トリミング後は空ではありません。 |
| `data.attributes.visibility` | 必須： PUBLIC、PRIVATE、またはRESTRICTED。 |
| `data.relationships.skills.data[]` | 空でないスキルリンケージが必要です。type=skillを持つ`GET /skills`のIDです。 |
| `data.attributes.description` / richTextdescription | オプションの説明。 空でないrichTextdescriptionが優先されます。パブリッシュされた名前には小文字のdが保存されます。 |
| `data.attributes.state` | この例では、意図的にACTIVEを送信しています。 DELETEDまたはRETIREDは送信しないでください。 |
| createdBy /所有者フィールド | 呼び出し元は作成に使用されます。 掲示板を別のユーザーとして作成する場合、これらのフィールドを使用しないでください。 |

**回答**

作成したボードで200 OKです。 成功図形の省略形：

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "description": "Share practical API integration questions.",
      "richTextdescription": "Share practical API integration questions.",
      "visibility": "PUBLIC",
      "state": "ACTIVE",
      "postingAllowed": true,
      "isFavorite": false,
      "postCount": 4,
      "viewsCount": 12,
      "userCount": 3
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | 該当しません。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | この操作に対して公開または使用されていません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | フィールドが見つからない、フィールド値が正しくない、要求が正しくない。 URL、パラメーター、ヘッダーの確認 | 名前、表示/非表示、本文ID、および入力フィールドが正しいこと。 | [注文した手順](#error-board-body) |
| 400 | フィールドタイプが正しくない | 公開されたフィールドの種類とリレーションシップの種類を使用します。 | [注文した手順](#error-body) |
| 400 | 不正な要求です。 Check url, params and headers /オブジェクトが存在しません | 作成ID、スキルIDがないか、形式が間違っている、または使用できない。 | [注文した手順](#error-board-create) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |
| 400 | 属性/本文に指定した形式が無効です。入力ペイロードを確認してください | JSONの形式が正しくないか、リクエスト本文を読み取れません。 | [注文した手順](#error-json-format) |

**結果の確認**

読み取りが`data.id`を返し、次に`GET /boards/{id}`を返しました。 名前、可視性、状態、および`relationships.skills`を確認してください。 POSTが失敗またはタイムアウトした場合は、呼び出し元が最近作成したボードを確認してから、再試行してください。

**使用上の注意**

- 名前、可視性、および有効なスキルの関連付けが必要です。参照の名前のみの表現は不完全です。
- リクエストが失敗した場合、意図したスキルの関連付けなしに掲示板が離脱することがあります。 既存の結果を確認し、盲目的にPOSTを繰り返すのではなく、適切な場合は許可されたPATCHを使用する。
- このスキル定義のリンケージでは、複合スキルレベルのサンプルIDを使用しないでください。

<a id="endpoint-10"></a>

### エンドポイント10

**PATCH /掲示板/{id}**

サポートされている詳細を更新し、提供されている場合は、掲示板のスキルの関連付けリストを置き換えます。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | 利用可能： `learner:read`、`learner:write` |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

最初に現在のボードを読み取ってください。 パスと本文の両方で`data.id`を使用します。空でない名前と意図した表示を保持します。 すべての置換スキルIDを`GET /skills`から取得します。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /boards`からの掲示板IDまたは掲示板の作成応答`data.id`。 |
| body | 本文 | 可 | JSONデータオブジェクト | type=board; `data.id`に一致します。このPATCHには名前と表示が必要です。 |

**要求**

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/boards/72101
```

**リクエストの本文**

例の値をtest-account値に置き換えます。 このJSONを個別のリクエスト本文として貼り付けます。

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice Updated",
      "visibility": "PUBLIC",
      "description": "Discuss API integration examples and questions."
    },
    "relationships": {
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          },
          {
            "id": "5108",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

| 本文フィールド | 要件 |
| --- | --- |
| `data.id` | 必須。パス内のボードIDと同じである必要があります。 |
| `data.type` | 掲示板。 |
| `data.attributes.name` | 空でない名前が必要です。このPATCHは名前なしの編集ではありません。 |
| `data.attributes.visibility` | 「公開」、「非公開」または「制限付き」が必要です。 |
| `data.relationships.skills.data[]` | 空でない、有効なスキル定義IDの置き換えリスト（オプション）。 スキルの関連付けを変更しない場合はリレーションシップを省略します。 |
| description / richTextdescription | オプション。空でないrichTextdescriptionが優先されます。 |
| state（状態） | DELETEDまたはRETIREDと書き込まないでください。 削除にDELETEを使用します。 |

**回答**

結果のボードで200 OKです。 省略形：

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice Updated",
      "description": "Discuss API integration examples and questions.",
      "richTextdescription": "Discuss API integration examples and questions.",
      "visibility": "PUBLIC",
      "state": "ACTIVE",
      "postingAllowed": true,
      "isFavorite": false,
      "postCount": 4,
      "viewsCount": 12,
      "userCount": 3
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          },
          {
            "id": "5108",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | 該当しません。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | この操作に対して公開または使用されていません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | フィールドが見つからない、フィールド値が正しくない、要求が正しくない。 URL、パラメーター、ヘッダーの確認 | 名前、表示/非表示、本文ID、および入力フィールドが正しいこと。 | [注文した手順](#error-board-body) |
| 400 | フィールドタイプが正しくない | 公開されたフィールドの種類とリレーションシップの種類を使用します。 | [注文した手順](#error-body) |
| 400 | オブジェクトが存在しません | 数値のスキルIDが存在しないか、非アクティブであるか、または使用できません。 | [注文した手順](#error-object) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | 掲示板はこの編集のアクティブな掲示板ではありません。 | [注文した手順](#error-board-missing) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |
| 400 | 属性/本文に指定した形式が無効です。入力ペイロードを確認してください | JSONの形式が正しくないか、リクエスト本文を読み取れません。 | [注文した手順](#error-json-format) |

**結果の確認**

`GET /boards/72101`を使用して、意図された属性とスキルのリンケージを型およびidごとに比較します。 要求されたすべての変更を読み取り戻します。200応答だけでは、提供されたすべてのフィールドが変更された証拠にはなりません。

**使用上の注意**

- 有効なスキルリンケージを指定すると、1つのスキルを単に追加するのではなく、関連付けセットが置き換えられます。 空のスキルデータ配列は拒否されます。省略すると現在のセットが保持されます。
- 数値以外のスキルIDは、関連付けの更新をサイレントにスキップできます。 すべてのスキルIDを検証し、返された関連付けを確認します。
- 読み取り可能なカウンター、日付、isFavorite、postingAllowedは、このPATCHでは編集できません。

<a id="endpoint-11"></a>

### エンドポイント11

**DELETE /掲示板/{id}**

サポートされている削除操作を使用して、選択したボードを削除します。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | `learner:write`で利用可能 |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

テストアカウントで、ターゲットボードと意図した破壊的なアクションを読み、確認します。 削除前に、返されたボードIDと名前を保持してください。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /boards`からの掲示板IDまたは掲示板の作成応答`data.id`。 |

**要求**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/boards/72101
```

**リクエストの本文**

**ボディがありません。** 表示されたパスおよびクエリパラメーターを使用します。

**回答**

204 No Content, with no board JSON body.

```http
HTTP/1.1 204 No Content
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | 該当しません。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | この操作に対して公開または使用されていません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | オブジェクトが存在しません | 現在のアカウントに掲示板IDが存在しません。 | [注文した手順](#error-object) |
| 400 | 削除できませんでした。 入力を確認します。 | ボードが見つかりません：: `<boardId>`。既に削除されたボードを含みます。 | [注文した手順](#error-delete) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |

**結果の確認**

個別に許可されたボードの詳細またはボードリストを読み込んで、その状態を調整します。 削除されたボードが表示されている場所に返された場合は、`attributes.state`を確認してください。 関係のない400や401を削除が成功した証拠として使用しないでください。

**使用上の注意**

- APIリファレンスの一般的な200応答の下にボード応答モデルが表示されると想定しないでください。
- お気に入りの削除は、掲示板を削除する操作とは異なります。

<a id="endpoint-12"></a>

### エンドポイント12

**POST /掲示板/{id}/お気に入り**

選択した掲示板を呼び出し側のお気に入りのショートカットに追加します。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | `learner:write`で利用可能 |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

`GET /boards`からアクティブなボードIDを取得し、パスで使用します。 確認GETには`learner:read`が必要です。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /boards`からの掲示板IDまたは掲示板の作成応答`data.id`。 |

**要求**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/favorite
```

**リクエストの本文**

**ボディがありません。** 表示されたパスおよびクエリパラメーターを使用します。

**回答**

201応答本文なしで作成されました。

```http
HTTP/1.1 201 Created
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | 該当しません。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | この操作に対して公開または使用されていません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | 掲示板が見つかりません：:`<boardId>`。アクティブな掲示板を選択してください。 | [注文した手順](#error-board-missing) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |

**結果の確認**

`GET /boards?filter.boardType=FavoriteBoards`または`GET /boards/{id}`を`learner:read`で読み取り、お気に入りのビューまたは`attributes.isFavorite`を確認します。

**使用上の注意**

- これにより、非公開の掲示板アクセスや投稿の購読本文ではなく、お気に入り/ショートカットが作成されます。
- この操作ではショートカット IDは返されず、削除パスには何も必要ありません。

<a id="endpoint-13"></a>

### エンドポイント13

**DELETE /掲示板/{id}/お気に入り**

選択した掲示板を呼び出し側のお気に入りのショートカットから削除します。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | `learner:write`で利用可能 |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

`GET /boards`またはそのFavoriteBoardsビューから返された掲示板IDを使用します。 ショートカット IDを作成したり、渡したりしないでください。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /boards`または`GET /boards?filter.boardType=FavoriteBoards`の掲示板ID。ショートカット IDではありません。 |

**要求**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/boards/72101/favorite
```

**リクエストの本文**

**ボディがありません。** 表示されたパスおよびクエリパラメーターを使用します。

**回答**

201応答本文なしで作成されました。 この操作は、正常に削除するために実際に201を使用します。

```http
HTTP/1.1 201 Created
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | 該当しません。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | この操作に対して公開または使用されていません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | 掲示板が見つかりません：:`<boardId>`。アクションはアクティブな掲示板をチェックします。 | [注文した手順](#error-board-missing) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |

**結果の確認**

`learner:read`でFavoriteBoardsビューまたはボードの詳細を読み、結果としてお気に入りの状態を確認してください。

**使用上の注意**

- APIリファレンスのパラメーターの説明にはショートカット IDが記載されています。このパスでは、ボードIDが使用されます。
- この成功を204に正規化したり、返されるリソースを期待したりしないでください。

<a id="endpoint-14"></a>

### エンドポイント14

**GET /掲示板/{id}/モデレーター**

選択した掲示板のモデレーターとして記録されたユーザーを一覧表示します。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | `learner:read`で利用可能 |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

`GET /boards`の掲示板IDを使用します。 空のモデレータ結果の解釈が必要な場合は、個別にボードを確認してください。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /boards`からの掲示板IDまたは掲示板の作成応答`data.id`。 |
| include | クエリ | 不可 | 文字列 | アカウントや許可されたマネージャーなどのユーザー関係。 |
| ページ[オフセット] | クエリ | 不可 | 整数、デフォルトは0 | スキップするレコードの数。 負でない値を使用してください。 |
| ページ[制限] | クエリ | 不可 | 整数、デフォルト10 | 通常の最大値は10で、含めるかどうかを指定します。 正のページサイズを使用してください。 |

**要求**

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101/moderators?page[offset]=0&page[limit]=10
```

**リクエストの本文**

**ボディがありません。** 表示されたパスおよびクエリパラメーターを使用します。

**回答**

掲示板のリソースではなく、ユーザーリストで200 OKです。 省略形：

```json
{
  "data": [
    {
      "id": "48215",
      "type": "user",
      "attributes": {
        "name": "Morgan Rivera",
        "avatarUrl": "https://example.com/avatars/48215.png"
      }
    }
  ]
}
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | オフセット。デフォルトは0/10。標準の線端は10です。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | このユーザーリストに公開されました。 アカウントまたはマネージャーを使用し、許可された入れ子になったユーザー関係を使用します。 これはinclude=boardではありません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | ページ制限を超えました | 通常の最大ページ数は10です。 | [注文した手順](#error-page) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | 負のページ値および無効なクエリ値を修正します。 | [注文した手順](#error-format) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |

**結果の確認**

各ユーザー`data.id`を読み取ります。 このリストはモデレータ名簿です。ユーザーメンバーシップには別のユーザーリストを使用し、作成者にはcreatedByリンケージを使用します。

**使用上の注意**

- 存在しないボードを含め、一致するローがないボードIDに対して、空の200リストが発生する場合があります。 ボードの存在は検証されません。
- この名簿操作に並べ替えパラメーターが公開されていません。
- 無効な`include`値は、この操作でエラーを返しません。 呼び出しは、空の`data`配列を持つ200を返します。これは、一致するユーザーがない名簿と同じ応答です。 `include`を使用する要求で空のリストが返された場合は、名簿が空であると判断する前に、`include`なしでリストを繰り返します。

<a id="endpoint-15"></a>

### エンドポイント15

**POST/掲示板/{id}/モデレーター**

選択した掲示板にモデレーターを追加するための個々のユーザー識別子を送信します。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | `learner:write`で利用可能 |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

発信者が管理できる掲示板を使用します。 `GET /boards`から掲示板IDを取得し、`GET /users`からモデレーターIDを取得します。 テストアカウントを作成する前に、ソーシャル学習で目的のユーザーと掲示板を確認します。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /boards`からの掲示板IDまたは掲示板の作成応答`data.id`。 |
| body | 本文 | 可 | JSONデータ配列 | 各識別子は、type=userと文字列user IDを使用します。 |

**要求**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/moderators
```

**リクエストの本文**

例の値をtest-account値に置き換えます。 このJSONを個別のリクエスト本文として貼り付けます。

```json
{
  "data": [
    {
      "type": "user",
      "id": "48215"
    }
  ]
}
```

| 本文フィールド | 要件 |
| --- | --- |
| データ | 掲示板オブジェクトではなく、個々のユーザー識別子の配列。 |
| `data[].type` | ユーザー。 |
| `data[].id` | `GET /users`または`GET /users/{id}`の文字列ユーザーIDが必要です。 |

**回答**

204 No Content with no response body.

```http
HTTP/1.1 204 No Content
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | 該当しません。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | この操作に対して公開または使用されていません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | データオブジェクトがありません/フィールドの種類が正しくありません/種類またはIDがありません。 入力した内容を確認します。 | 識別子配列の本体が正しくありません。 | [注文した手順](#error-members) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |
| 400 | 属性/本文に指定した形式が無効です。入力ペイロードを確認してください | JSONの形式が正しくないか、リクエスト本文を読み取れません。 | [注文した手順](#error-json-format) |

**結果の確認**

`learner:read`、`GET /boards/72101/moderators`を使用して、モデレータリストで送信されたユーザーIDを検索し、必要に応じてオフセットページに従います。

**使用上の注意**

- APIリファレンスには、ボード型のbodyスキーマと一般的な200レスポンスが表示されます。このオペレーションでは、ユーザー識別子配列を使用し、204を返します。
- 空のデータ配列はno-opであり、ボードが検証されたことが証明されません。 確認には、実際のモデレータ名簿を使用します。

<a id="endpoint-16"></a>

### エンドポイント16

**GET /boards/{id}/users**

掲示板のユーザーメンバーシップロールに記録されているユーザーを一覧表示します。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | `learner:read`で利用可能 |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

`GET /boards`の掲示板IDを使用します。 プライベートボードのワークフローについては、目的のボードを別途読んで確認してください。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /boards`からの掲示板IDまたは掲示板の作成応答`data.id`。 |
| include | クエリ | 不可 | 文字列 | アカウントや許可されたマネージャーなどのユーザー関係。 |
| ページ[オフセット] | クエリ | 不可 | 整数、デフォルトは0 | スキップするレコードの数。 負でない値を使用してください。 |
| ページ[制限] | クエリ | 不可 | 整数、デフォルト10 | 通常の最大値は10で、含めるかどうかを指定します。 正のページサイズを使用してください。 |

**要求**

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72102/users?page[offset]=0&page[limit]=10
```

**リクエストの本文**

**ボディがありません。** 表示されたパスおよびクエリパラメーターを使用します。

**回答**

ユーザーリストで200 OKです。 省略形：

```json
{
  "data": [
    {
      "id": "48214",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "avatarUrl": "https://example.com/avatars/48214.png"
      }
    }
  ]
}
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | オフセット。デフォルトは0/10。標準の線端は10です。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | このユーザーリストに公開されました。 アカウントまたはマネージャーを使用し、許可された入れ子になったユーザー関係を使用します。 これはinclude=boardではありません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | ページ制限を超えました | 通常の最大ページ数は10です。 | [注文した手順](#error-page) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | 負のページ値および無効なクエリ値を修正します。 | [注文した手順](#error-format) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |

**結果の確認**

`data[].id`をユーザーIDとして読み取ります。 既にモデレーターになっている可能性のあるユーザーを確認する場合は、`GET /boards/{id}/moderators`を個別に確認してください。2つのリストは、交換可能な参加者の名簿ではありません。 USERリストを省略しても、その人物が掲示板の役割を持っていないことを確認することはできません。 両方のリストの関連するページを使用して、掲示板を個別に確認します。

**使用上の注意**

- この操作では、並べ替えは公開されません。
- 無効な`include`値は、この操作でエラーを返しません。 呼び出しは、空の`data`配列を持つ200を返します。これは、一致するユーザーのないリストと同じ応答です。 `include`を使用する要求で空のリストが返された場合は、リストが空であると判断する前に、`include`を指定せずに要求を繰り返します。
- 結果が空の200の場合は、掲示板が存在する、アクセス可能である、または他の参加者の役割が存在しないことを示すものではありません。

<a id="endpoint-17"></a>

### エンドポイント17

**POST /boards/{id}/users**

個人ユーザーをプライベートボードのメンバーシップに提出します。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | `learner:write`で利用可能 |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

呼び出し元が管理を許可されているPRIVATE掲示板を読み取ります。 72102をそのIDで置き換え、48214を`GET /users`の目的のアカウントユーザーIDで置き換えます。 テストアカウントを使用して、対象ユーザーを確認します。 ユーザーを追加する前に、既存のUSERリストとMODERATORリストでその掲示板を確認し、既存のロールを記録します。この要求は、保証されたロール変換操作ではありません。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /boards`からの掲示板IDまたは掲示板の作成応答`data.id`。 |
| body | 本文 | 可 | JSONデータ配列 | それぞれtype=userと文字列idを持つ個々のユーザー識別子。 |

**要求**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72102/users
```

**リクエストの本文**

例の値をtest-account値に置き換えます。 このJSONを個別のリクエスト本文として貼り付けます。

```json
{
  "data": [
    {
      "type": "user",
      "id": "48214"
    }
  ]
}
```

| 本文フィールド | 要件 |
| --- | --- |
| データ | ユーザー識別子の配列。 |
| `data[].type` | userで、userGroupやboardではありません。 |
| `data[].id` | `GET /users`または`GET /users/{id}`の必須ユーザーIDです。 |

**回答**

204 No Content with no response body.

```http
HTTP/1.1 204 No Content
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | 該当しません。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | この操作に対して公開または使用されていません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | データオブジェクトがありません/フィールドの種類が正しくありません/種類またはIDがありません。 入力した内容を確認します。 | 識別子本体が正しくありません。 | [注文した手順](#error-members) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | 公開または制限された掲示板の可視性によって、このユーザー追加パスが防止されます。 | [注文した手順](#error-member-visibility) |
| 400 | オブジェクトが存在しません | この操作に対して選択されたボードが見つかりませんでした。 | [注文した手順](#error-board-missing) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |
| 400 | 属性/本文に指定した形式が無効です。入力ペイロードを確認してください | JSONの形式が正しくないか、リクエスト本文を読み取れません。 | [注文した手順](#error-json-format) |

**結果の確認**

1. `learner:read`を使用して`GET /boards/72102/users`を読み取り、送信されたユーザーIDを関連するページの`data[].id`と照合します。 このリストには、ユーザーメンバーシップ行が含まれています。
2. IDが見つからない場合、またはユーザーが既にモデレーターである可能性がある場合は、`GET /boards/72102/moderators`も読み取って同じユーザーIDと一致させます。 既存のモデレータは、users-path要求がHTTP 204を返した後でも、このリストにのみ表示できます。
3. ユーザーがUSERメンバーとして確認されたか、モデレーターとして確認されたかを記録します。 HTTP 204は、新しいUSER行が作成されたこと、または既存のモデレータが通常のメンバに変換されたことを示す証明ではありません。
4. 選択した非公開掲示板と対象ユーザーを、承認された掲示板の所有者またはモデレーターでUIで確認します。 USERリストにIDを表示するためだけにモデレータを降格したり、掲示板の表示を変更したりしないでください。

**使用上の注意**

- 本体は、盤状の参照スキーマに関係なく、ユーザ識別子配列です。
- これはプライベートボードのユーザーグループ共有UIワークフローではなく、ユーザーグループ識別子は受け付けません。
- 空のデータ配列は、ボード検証前の204 no-opです。アクセスまたは存在テストとして使用しないでください。

<a id="endpoint-18"></a>

### エンドポイント18

**POST /boards/{id}/reportAbuse**

サポートされているモデレーションワークフロー用に選択した掲示板をレポートします。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | `learner:write`で利用可能 |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

`GET /boards`のアクティブな掲示板IDを使用して、学習者が報告する掲示板であることを確認してください。 投稿、コメント、返信IDは送信しないでください。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /boards`からの掲示板IDまたは掲示板の作成応答`data.id`。 |

**要求**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/reportAbuse
```

**リクエストの本文**

**ボディがありません。** 表示されたパスおよびクエリパラメーターを使用します。

**回答**

201応答本文なしで作成されました。

```http
HTTP/1.1 201 Created
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | 該当しません。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | この操作に対して公開または使用されていません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | ボードが見つかりません：:`<boardId>`。このアクションでは、ボードがアクティブである必要があります。 | [注文した手順](#error-board-missing) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |

**結果の確認**

意図した掲示板のアクションについて、201の結果を確認します。 この操作では、これらの5つのグループのレポートIDを返したり、レポートステータスの読み取りエンドポイントを提供したりすることはありません。

**使用上の注意**

- 掲示板レポートにJSON reason本文が公開されていません。 コンテンツの投稿/コメント/返信レポートでは、異なるJSON本文の操作が使用されます。
- 文書化されていないレポート本文を追加したり、この応答のみからモデレート完了を約束したりしないでください。

<a id="endpoint-19"></a>

### エンドポイント19

**POST/掲示板/{id}/ビュー**

選択した掲示板の表示アクションを登録します。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | `learner:write`で利用可能 |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

返された掲示板IDと、掲示板を表示できる学習者コンテキストを使用します。 確認用の詳細の読み取りは`learner:read`が必要です。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /boards`からの掲示板IDまたは掲示板の作成応答`data.id`。 |
| include | クエリ | 不可 | 文字列 | 公開されましたが、このボディなしの応答操作では無視されました。 省略します。 |

**要求**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/views
```

**リクエストの本文**

**ボディがありません。** 表示されたパスおよびクエリパラメーターを使用します。

**回答**

200 OKで応答はありません。

```http
HTTP/1.1 200 OK
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | 該当しません。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | 参照はincludeを公開しますが、この操作はその参照を無視し、関連リソース本文を返しません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 401 | 不正アクセス | 掲示板は、このアクションの呼び出し元には表示されません。 | [注文した手順](#error-board-missing) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |

**結果の確認**

`GET /boards/72101`を`learner:read`で読み取り、`attributes.viewsCount`が返された場所を確認します。 カウンタは書き込みトランザクション識別子ではありません。

**使用上の注意**

- 本文なしの200は成功であり、JSONの解析の失敗ではありません。
- 繰り返しコールを不確かな書き込みの再試行方法として使用しないでください。また、返されるボードがincludeで拡張されることを想定しないでください。

<a id="endpoint-20"></a>

### エンドポイント20

**GET /social/board/{boardId}/user/search**

掲示板コンテキストでユーザーの結果を検索します（名前/電子メールスニペットの一致を含む）。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | `learner:read`で利用可能 |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

`GET /boards`の掲示板IDと、目的のアカウントユーザーの検索語を使用します。 サポートされている拡張の場合は、一度に1つのモデルパスを要求します。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| boardId | パス | 可 | 文字列 | `GET /boards`からの掲示板IDまたは掲示板の作成応答。 |
| query | クエリ | 可 | 文字列 | 用語を検索します。 このパラメーターテーブルで最小文字数が指定されていません。 |
| include | クエリ | 不可 | 文字列 | modelやmodel.managerなどの1つのパス。ドットで区切られたセグメントは7つまで使用できます。 |
| ページ[制限] | クエリ | 不可 | 整数、デフォルト10 | 通常の最大値は10で、含めるかどうかを指定します。 |
| ページ[カーソル] | クエリ | 不可 | 文字列 | links.nextで返された継続を、同じリクエストシーケンス内で変更せずに使用します。 |
| filter.snippetTypes | クエリ | 不可 | 文字列；デフォルト名，電子メール | 検索スニペットに使用されるフィールド。 アカウントワークフローが別のサポートされているリクエストを必要としない場合は、公開されているデフォルトを使用します。 |

**要求**

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10
```

**リクエストの本文**

**ボディがありません。** 表示されたパスおよびクエリパラメーターを使用します。

**回答**

searchResultリソースで200 OK。 省略形：

```json
{
  "data": [
    {
      "id": "48214",
      "type": "searchResult",
      "attributes": {
        "name": "Casey Chen",
        "snippets": [
          {
            "snippet": "<span>Casey</span> Chen",
            "snippetType": "name"
          }
        ]
      },
      "relationships": {
        "model": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        }
      }
    }
  ]
}
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | カーソル、デフォルト/キャップ10の制限 links.nextに従い、ユーザーIDからカーソルを作成しないでください。 |
| 並べ替え | この操作では、並べ替えパラメーターが公開されていません。 |
| 学習者は次のとおりです | 公開済み modelなどのパスを1つ使用し、許可されている場合はmodel.managerに対して個別のリクエストを使用します。 カンマで結合した展開は、ここでは一般的なマルチパスクエリーとして処理されません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | ページ制限を超えました | ページ数の上限は10以下にしてください。 | [注文した手順](#error-page) |
| 400 | モデルパスが存在しない/モデルパスが長すぎます | 含めるパスが正しくないか、7つ以上のパスセグメントが含まれています。 | [注文した手順](#error-include) |
| 400 | パラメーターがありません | 必要なクエリがありません。 | [注文した手順](#error-format) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |

**結果の確認**

`data[].relationships.model.data.type`とIDを読み取ります。 このボードユーザー検索では、searchResult IDをユニバーサルユーザーID形式として扱うのではなく、ユーザーリンケージを解決します。 include=model、match type=user、およびリンクIDをincludeに含めます。

**使用上の注意**

- 共有されたsearchResultモデルには多相性のモデル関係があります。この操作の展開は、別の検索ファミリーの任意のコースやカタログではなく、ユーザーを対象としています。
- スニペットには、ハイライトのマークアップを含めることができます。 意図した安全なディスプレイコンテンツのみをレンダリングします。
- この読み取りは、ユーザーのメンションや通知の保証を作成するものではありません。

<a id="post"></a>

## APIを投稿

掲示板のコンテンツの作成と読み取り、所有しているアクティブな投稿の更新、投票の選択内容の送信、個別の投票アクションとレポートアクションの使用を行います。 POST IDはボードIDではなく、読み取り可能なカウンタは書き込み可能な進捗フィールドではありません。

<a id="endpoint-21"></a>

### エンドポイント21

**GET /掲示板/{id}/投稿**

必要に応じて、明示的な状態と日付の順序で、選択した掲示板の下に投稿を一覧表示します。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | `learner:read`で利用可能 |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

`GET /boards`または`GET /boards/{id}`から掲示板IDを取得します。 掲示板の読み取りを許可された学習者コンテキストを使用します。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /boards`の親掲示板ID。投稿IDではありません。 |
| include | クエリ | 不可 | 文字列 | 親やcreatedByなどの関連する投稿パス。 |
| ページ[オフセット] | クエリ | 不可 | 整数、デフォルトは0 | スキップするレコードの数。 負でない値を使用してください。 |
| ページ[制限] | クエリ | 不可 | 整数、デフォルト10 | 通常の最大値は10で、含めるかどうかを指定します。 正のページサイズを使用してください。 |
| sort | クエリ | 不可 | 文字列 | 許可： dateCreated、dateUpdated、-dateCreated、-dateUpdated。 明示的な値を送信します。default-orderのメモを参照してください。 |
| id | クエリ | 不可 | カンマ区切りのPOST ID、最大10 | このボードの投稿リストまたは投稿詳細応答からIDを投稿します。ペアレントコンストレインは残ります。 |
| filter.state | クエリ | 不可 | 文字列 | 許可されたフィルタ値： ACTIVE、DELETED。 アクティブな投稿ビューに対してACTIVEを明示的に設定します。 |

**要求**

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101/posts?page[offset]=0&page[limit]=10&sort=-dateCreated&filter.state=ACTIVE
```

**リクエストの本文**

**ボディがありません。** 表示されたパスおよびクエリパラメーターを使用します。

**回答**

投稿リソースで200 OK。 省略形：

```json
{
  "data": [
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "richText": "Which checks help before posting to a private board?",
        "postingType": "QUESTION",
        "state": "ACTIVE",
        "dateCreated": "2026-10-20T10:00:00.000Z",
        "dateUpdated": "2026-10-21T10:00:00.000Z",
        "commentCount": 2,
        "upVote": 3,
        "downVote": 0,
        "viewsCount": 9,
        "isAnswered": false,
        "isPinned": "false"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    }
  ]
}
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | オフセット。デフォルトは0/10、標準キャップは10です。 最大10個のIDクエリエントリ。 |
| 並べ替え | サポートされている4つの日付ソートのいずれかを明示的に送信します。 dateUpdatedは、最後のアクティビティ/アップデート情報を参照します。 |
| 学習者は次のとおりです | 公開済み 親またはcreatedByから開始し、掲示板コンテキストのparent.createdByまたはparent.skillsを拡張します。 userMentionsはユーザーリンケージとして返され、含まれるユーザーを関連付けることができます。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | ページ制限を超えました | 通常の最大ページ数は10です。 | [注文した手順](#error-page) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | 負のページ値および無効なクエリ値を修正します。 | [注文した手順](#error-format) |
| 401 | 不正アクセス | 親ボードは呼び出し元から利用できません。 | [注文した手順](#error-post-access) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | 10個を超えるクエリIDエントリ。 | [注文した手順](#error-ids) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | 無効なインクルードパスです。 | [注文した手順](#error-include) |
| 400 | フィールドタイプが正しくない | サポートされていない状態または並べ替えクエリ値です。 | [注文した手順](#error-query-values) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |

**結果の確認**

`data[].id`をPOST IDとして読み取ります。 各投稿の`relationships.parent.data`を使用して、掲示板のコンテキストを保持します。投稿IDから掲示板IDを再構築しないでください。

**使用上の注意**

- 並べ替えを省略すると、ページの選択では最終更新アクティビティの順序が使用され、返されるページは作成日に基づいて配置されます。 -dateCreatedなどの明示的なソートを使用して、この混在したデフォルトに依存しないようにします。
- 意図したアクティブフィードにfilter.state=ACTIVEを使用します。 状態フィルタリングが失われても、アクティブのみのコレクションの確約にはなりません。
- 他の掲示板からの投稿が、単にIDバッチに含まれているためここでは読み取れません。

<a id="endpoint-22"></a>

### エンドポイント22

**POST /掲示板/{id}/投稿**

通常のコンテンツ、質問、投票として、掲示板に投稿を作成します。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | 利用可能： `learner:read`、`learner:write` |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

呼び出し元が使用を許可されている掲示板を読み取り、返されたID72101置き換えます。 テストアカウントで、ソーシャル学習の有効化、掲示板の表示、投稿の権限、意図するキュレーションワークフローを確認します。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /boards`または`GET /boards/{id}`の親掲示板ID。 |
| body | 本文 | 可 | JSONデータオブジェクト | type=post。対象のテキストまたはrichTextおよびサポートされているpostingType/stateです。 |

**要求**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/posts
```

**リクエストの本文**

例の値をtest-account値に置き換えます。 このJSONを個別のリクエスト本文として貼り付けます。

```json
{
  "data": {
    "type": "post",
    "attributes": {
      "postingType": "QUESTION",
      "state": "ACTIVE",
      "text": "Which checks help before posting to a private board?"
    }
  }
}
```

| 本文フィールド | 要件 |
| --- | --- |
| `data.type` | 投稿します。 |
| `data.id` | 作成時に省略します。 |
| `data.attributes.text` / richText | 目的のコンテンツを送信します。 空でないrichTextは、テキストよりも優先されます。 |
| `data.attributes.postingType` | デフォルト、質問、投票。 この例は意図的にQUESTIONを選びます。 |
| `data.attributes.state` | 指定されている場合はACTIVEを使用します。 DRAFT、RETIRED、およびDELETEDの書き込み値は、ここで受け付けられません。 |
| `data.attributes.otherData` | POLLには必須です。属性配列ではなく、オプションを含むJSON文字列です。 |
| 親ページ/作成者 | URIはボードを選択し、呼び出し元は作成コンテキストを提供します。 これらのフィールドを別の学習者や別の親に投稿しないでください。 |
| userMentions, counters，日付， myPoll, pollStats, myVoteStatus, isCurated | 読み取り可能なフィールドを編集として使用しないでください。 userMentionsリンケージはこの書き込みによって転送されません。 |

**回答**

結果の投稿で200 OK。 省略形：

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks help before posting to a private board?",
      "richText": "Which checks help before posting to a private board?",
      "postingType": "QUESTION",
      "state": "ACTIVE",
      "dateCreated": "2026-10-20T10:00:00.000Z",
      "dateUpdated": "2026-10-21T10:00:00.000Z",
      "commentCount": 2,
      "upVote": 3,
      "downVote": 0,
      "viewsCount": 9,
      "isAnswered": false,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  }
}
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | 該当しません。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | この操作に対して公開または使用されていません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 401 | 不正アクセス | 発信者は選択した掲示板を使用できません。 | [注文した手順](#error-post-access) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | 作成IDが指定されました。 | [注文した手順](#error-content-id) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | 指定された状態またはpostingTypeが無効です。 | [注文した手順](#error-post-state) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | otherDataを使用しないPOLL。 | [注文した手順](#error-poll-body) |
| 400 | フィールドタイプが正しくない | ボディフィールドまたはリレーションシップの種類が正しくありません。 | [注文した手順](#error-body) |
| 403 | BAD_WORD_FOUND | 要求に指定された単語が正しくありません。 | [注文した手順](#error-profanity) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |
| 400 | 属性/本文に指定した形式が無効です。入力ペイロードを確認してください | JSONの形式が正しくないか、リクエスト本文を読み取れません。 | [注文した手順](#error-json-format) |

**結果の確認**

読み取りが`data.id`を返し、次に`GET /posts/{id}`を返しました。 テキスト、postingType、状態、親リンケージ、および返された添付リソースを確認します。 ACTIVEのリクエストは、掲示板のアカウントとコンテンツの設定を置き換えるものではありません。

**使用上の注意**

- 作成すると、空の201ではなく、投稿を含む200が返されます。
- 通常のテキストの場合は、同じリクエスト形状でpostingType=DEFAULTを使用します。 質問の場合は、QUESTIONを使用します。 投票の場合は、次の別の例を使用します。
- userMentionsリンケージを設定するとタグまたは通知が作成されることを約束しないでください。リンケージはこの書き込み本文の一部として送信されません。

#### 同じ操作で投票を作成します

同じ`learner:read`と`learner:write`の付与と、返された掲示板IDを使用します。 この代替ボディは、上の質問ボディに代わるものです。 表示されるオプションIDは、新しい投票オプションの識別子例です。作成後、返された投稿を読み取り、実際のオプションIDをpollvoteに使用します。

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/posts
```

```json
{
  "data": {
    "type": "post",
    "attributes": {
      "postingType": "POLL",
      "state": "ACTIVE",
      "text": "Which check should be completed first?",
      "otherData": "[{\"id\":1,\"text\":\"Check board visibility\",\"resourceId\":null},{\"id\":2,\"text\":\"Check caller access\",\"resourceId\":null},{\"id\":3,\"text\":\"Check the returned parent ID\",\"resourceId\":null}]"
    }
  }
}
```

このサンプルでは、resourceIdがnullのままであり、リソースをオプションにアタッチしません。 投票を作成するためにmyPollを提供しないでください。 `GET /posts/{returnedPostId}`を読み取り、投票する前にpostingTypeと返されたotherDataを確認してください。

<a id="endpoint-23"></a>

### エンドポイント23

**GET /投稿**

選択した掲示板カテゴリ、掲示板の状態、および投稿フィルターを使用して、投稿フィードを読み取ります。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | `learner:read`で利用可能 |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

目的のアカウント/学習者コンテキストを使用します。 複数の表示掲示板にまたがるフィードの場合は、 filter.board.category=allBoardsを明示的に選択します。 `GET /users`または`GET /user`から除外された作成者IDを取得します。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| include | クエリ | 不可 | 文字列 | 親やcreatedByなどの関連する投稿パス。 |
| ページ[オフセット] | クエリ | 不可 | 整数、デフォルトは0 | スキップするレコードの数。 負でない値を使用してください。 |
| ページ[制限] | クエリ | 不可 | 整数、デフォルト10 | 通常の最大値は10で、含めるかどうかを指定します。 正のページサイズを使用してください。 |
| sort | クエリ | 不可 | 文字列、デフォルトは – dateCreated | 許可： dateCreated、dateUpdated、-dateCreated、-dateUpdated、relevance、-relevance。 |
| filter.state | クエリ | 不可 | 文字列 | 許可されたフィルタ値： ACTIVE、DELETED。 アクティブな投稿ビューに対してACTIVEを明示的に設定します。 |
| filter.board.state | クエリ | 不可 | 文字列、デフォルトはACTIVE | 許可：アクティブ、削除済み |
| filter.board.category | クエリ | 不可 | 文字列 | 許可： allBoards, myBoards. 省略すると、MyBoards分岐が選択されます。 |
| excludePostBy | クエリ | 不可 | ユーザーID文字列 | 投稿を除外する必要がある`GET /users`または`GET /user`の作成者ID。 |

**要求**

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts?page[offset]=0&page[limit]=10&sort=-dateCreated&filter.board.state=ACTIVE&filter.board.category=allBoards&filter.state=ACTIVE
```

**リクエストの本文**

**ボディがありません。** 表示されたパスおよびクエリパラメーターを使用します。

**回答**

投稿リストで200 OKです。 省略形：

```json
{
  "data": [
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "richText": "Which checks help before posting to a private board?",
        "postingType": "QUESTION",
        "state": "ACTIVE",
        "dateCreated": "2026-10-20T10:00:00.000Z",
        "dateUpdated": "2026-10-21T10:00:00.000Z",
        "commentCount": 2,
        "upVote": 3,
        "downVote": 0,
        "viewsCount": 9,
        "isAnswered": false,
        "isPinned": "false"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    }
  ]
}
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | オフセット。デフォルトは0/10。標準の線端は10です。 このフィード操作ではIDクエリは公開されません。 |
| 並べ替え | サポートされている日付の並べ替えに関連と関連性の追加、デフォルトの作成日の降順。 |
| 学習者は次のとおりです | 公開済み 親またはcreatedByから開始し、掲示板コンテキストのparent.createdByまたはparent.skillsを拡張します。 userMentionsはユーザーリンケージとして返され、含まれるユーザーを関連付けることができます。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | ページ制限を超えました | 通常の最大ページ数は10です。 | [注文した手順](#error-page) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | 負のページ値および無効なクエリ値を修正します。 | [注文した手順](#error-format) |
| 400 | フィールドタイプが正しくない | サポートされていないフィルターまたは並べ替えの値です。 | [注文した手順](#error-query-values) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | 無効なインクルードパスです。 | [注文した手順](#error-include) |
| 400 | 一般的なエラー。 入力した内容を確認します。 | 除外された作成者IDの形式が正しくありません。 | [注文した手順](#error-format) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |

**結果の確認**

`data[].id`と各親ボードリンケージを読み取ります。 返された投稿IDを使用して、同じアカウントコンテキストで詳細、コメント、投票、レポートを作成できます。

**使用上の注意**

- filter.board.categoryを省略しても、allBoardsフィードが要求されません。 カテゴリを明示的に使用します。
- allBoardsは、フィードの呼び出し元/アカウントのコンテキストを引き続き尊重します。匿名の書き出しではありません。
- dateUpdatedは、テキスト編集だけでなく、投稿のアクティビティを反映できます。

<a id="endpoint-24"></a>

### エンドポイント24

**GET /投稿/{id}**

選択した投稿、そのコンテンツ属性、および関連する親または作成者情報を読み取ります。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | `learner:read`で利用可能 |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

`GET /boards/{id}/posts`、`GET /posts`、またはその作成応答から投稿IDを取得します。 後のアクションのために、実際の親ボードのリンクを保持します。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /boards/{id}/posts`、`GET /posts`、または投稿作成応答`data.id`からの投稿ID。 |
| include | クエリ | 不可 | 文字列 | 親またはcreatedByから開始し、サポートされているネストされたパスを追加します。 |

**要求**

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts/93101
```

**リクエストの本文**

**ボディがありません。** 表示されたパスおよびクエリパラメーターを使用します。

**回答**

1つの投稿リソースで200 OK。 省略形：

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks help before posting to a private board?",
      "richText": "Which checks help before posting to a private board?",
      "postingType": "QUESTION",
      "state": "ACTIVE",
      "dateCreated": "2026-10-20T10:00:00.000Z",
      "dateUpdated": "2026-10-21T10:00:00.000Z",
      "commentCount": 2,
      "upVote": 3,
      "downVote": 0,
      "viewsCount": 9,
      "isAnswered": false,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  }
}
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | 該当しません。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | 公開済み 親またはcreatedByから開始し、掲示板コンテキストのparent.createdByまたはparent.skillsを拡張します。 userMentionsはユーザーリンケージとして返され、含まれるユーザーを関連付けることができます。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | 指定されたリソースの投稿が見つかりません。 | [注文した手順](#error-post-access) |
| 400 | オブジェクトが存在しません | 投稿の親掲示板は使用できません。 | [注文した手順](#error-post-access) |
| 401 | 不正アクセス | ボードは呼び出し元からアクセスできません。 | [注文した手順](#error-post-access) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | 無効なインクルードパスです。 | [注文した手順](#error-include) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |

**結果の確認**

`attributes.text`/richText、postingType、state、および親リンケージを読み取ります。 ポーリングの場合、pollvoteを使用する前に、`attributes.otherData`のJSON文字列を読み取って、実際のオプションIDを取得します。

**使用上の注意**

- アクセス可能な場合、この詳細パスは、アクティブ、下書き、または撤回済みの投稿を読み取ることができます。 これは、削除後のリストパスではありません。
- リソースとmyPollは属性の下に埋め込まれます。これらは`relationships.resource`または`relationships.myPoll`リンケージではありません。
- 指定されたユーザーは、明示的なincludeクエリを使用せずにincludedに含めることができます。 タイプとIDで一致させます。

<a id="endpoint-25"></a>

### エンドポイント25

**PATCH /posts/{id}**

認証された学習者が所有するアクティブな投稿を更新します。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | 利用可能： `learner:read`、`learner:write` |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

現在の投稿をGETし、呼び出し元がコンテンツの所有者であることを確認します。 パスと本文の両方で`data.id`を使用します。 別のサポートされている属性を変更する場合でも、意図したフルテキスト値を送信します。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /boards/{id}/posts`、`GET /posts`、または投稿作成応答`data.id`からの投稿ID。 |
| body | 本文 | 可 | JSONデータオブジェクト | type=postの中に、対応するidと目的のコンテンツが含まれています。 |

**要求**

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/posts/93101
```

**リクエストの本文**

例の値をtest-account値に置き換えます。 このJSONを個別のリクエスト本文として貼り付けます。

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "state": "ACTIVE",
      "text": "Which checks should be completed before posting to a private board?"
    }
  }
}
```

| 本文フィールド | 要件 |
| --- | --- |
| `data.id` | 必須。パス内の投稿IDと一致します。 |
| `data.type` | 投稿します。 |
| `data.attributes.text` / richText | 意図したコンテンツを常に送信します。 省略されたテキストは空の文字列になります。空でないrichTextが優先されます。 |
| postingType/state | 指定した場合は、DEFAULT、QUESTION、またはPOLLとACTIVEを使用します。 POLLにはotherDataが必要です。 |
| isPinded | JSONブール値ではなく、「true」や「false」などの文字列。 ピンを変更するには特別な権限が必要です。以下の使用上の注意でピンルールを参照してください。 |
| isAnswered | falseの場合は、応答マーカーをクリアできます。 trueに設定すると、コメントは回答として選択されません。コメントPATCH isCorrectAnswerを使用してください。 |
| myPoll | 無視されました。別のpollvote操作を使用してください。 |
| userMentions、日付、カウンター、pollStats、myVoteStatus、isCurated | このPATCHでは普通の編集ではない。 |

**回答**

結果の投稿で200 OK。 省略形：

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks should be completed before posting to a private board?",
      "richText": "Which checks should be completed before posting to a private board?",
      "postingType": "QUESTION",
      "state": "ACTIVE",
      "dateCreated": "2026-10-20T10:00:00.000Z",
      "dateUpdated": "2026-10-21T10:00:00.000Z",
      "commentCount": 2,
      "upVote": 3,
      "downVote": 0,
      "viewsCount": 9,
      "isAnswered": false,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  }
}
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | 該当しません。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | この操作に対して公開または使用されていません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 401 | 不正アクセス | 呼び出し元がコンテンツの所有者でないか、掲示板にアクセスできません。 | [注文した手順](#error-auth) |
| 400 | フィールドが見つからないか、フィールド値が正しくありません | 要求ペイロードに本文IDがないか、IDが一致しません。 | [注文した手順](#error-content-id) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | 投稿が無効か利用できないか、指定された状態/postingTypeが無効です。 | [注文した手順](#error-post-state) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | otherDataを使用しないPOLL。 | [注文した手順](#error-poll-body) |
| 400 | フィールドタイプが正しくない | ブール値isPinnedを含め、間違ったフィールドタイプです。 | [注文した手順](#error-body) |
| 403 | BAD_WORD_FOUND | 要求に指定された単語が正しくありません。 | [注文した手順](#error-profanity) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |
| 400 | 属性/本文に指定した形式が無効です。入力ペイロードを確認してください | JSONの形式が正しくないか、リクエスト本文を読み取れません。 | [注文した手順](#error-json-format) |

**結果の確認**

`GET /posts/93101`して、目的のテキスト、postingType、都道府県、ピンマーカー、回答マーカー、および要求されたリソースの変更を比較します。 承認されたすべてのフィールドが変更されたと見なすのではなく、返された値をチェックします。

**使用上の注意**

- テキストの省略は、テキストを保持するための更新ではありません。 このPATCHの前に、意図されたコンテンツを読んで送信してください。
- 掲示板のモデレーターや管理者は、このコンテンツ編集の所有後の要件を置き換えません。
- **ピン規則** この操作を実行するには、発信者が投稿所有者である必要があります。 ピンを変えるには（格納された値とは異なる`isPinned`値を送信するには）、呼び出し元が掲示板のモデレーターまたは管理者である必要があります。 ピンが変更されると、リクエストはピンのみを変更します。同じリクエスト内の他の属性（`text`を含む）は適用されず、保存された値が保持されます。 コンテンツ編集とは別のリクエストで、ピンを変更します。 変更されていないピン値を送信するか、`isPinned`を省略すると、通常のコンテンツ編集として扱われます。 ポストをピン留めすると、ボードの他のピン留めされたポストがピン留めされます。
- 既に投票が行われているPOLL投稿へのコンテンツ編集は、エラーが発生して拒否されます。 応答`title`と`source.info`を読み取ります。
- myPollを使用してオプションを選択しないでください。POST pollvoteでは、実際のpollオプションIDが使用されます。

<a id="endpoint-26"></a>

### エンドポイント26

**DELETE /posts/{id}**

サポートされている削除アクションを使用して、投稿を削除します。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | 利用可能： `learner:read`、`learner:write` |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

ターゲットの投稿を読み取り、ID、名前/コンテンツ、および掲示板IDを`relationships.parent.data`から保持します。 テストアカウントで許可されている破壊的なアクションを確認します。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /boards/{id}/posts`、`GET /posts`、または投稿作成応答`data.id`からの投稿ID。 |

**要求**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/posts/93101
```

**リクエストの本文**

**ボディがありません。** 表示されたパスおよびクエリパラメーターを使用します。

**回答**

204 No Content with no post JSON body.

```http
HTTP/1.1 204 No Content
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | 該当しません。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | この操作に対して公開または使用されていません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | オブジェクトが存在しません | この口座にはPOST IDがありません。 | [注文した手順](#error-object) |
| 400 | 削除できませんでした。 入力を確認します。 | 投稿が見つかりません： ：既に削除されたターゲットを含む`<postId>` | [注文した手順](#error-delete) |
| 401 | 不正アクセス | 選択された親掲示板または操作は呼び出し元で使用できません。 | [注文した手順](#error-post-access) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |

**結果の確認**

保持されている親掲示板の投稿リスト（許可されている場合は`GET /boards/72101/posts?ids=93101&filter.state=DELETED`など）を調整します。 Inspectが、削除されたレコードが表示されている場合にstateを返しました。 失敗した詳細の読み取りだけでは、削除の証明にはなりません。

**使用上の注意**

- 実際の成功応答は204です。リファレンスの一般的な200ポストモデルではありません。
- 投稿を削除することは、呼び出し元の投票を削除したり、投稿を報告したりすることと同じではありません。

<a id="endpoint-27"></a>

### エンドポイント27

**POST /posts/{id}/pollvote**

投票の投稿に対して呼び出し元が選択したオプションを送信します。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | `learner:write`で利用可能 |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

`learner:read`を使用して対象の投稿をGETし、postingType=POLLを確認して、`attributes.otherData`からそのオプションを読み取ります。 投稿IDとオプションIDを、そのポーリングに対して実際に返される値に置き換えます。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /boards/{id}/posts`、`GET /posts`、または投稿作成応答`data.id`からの投稿ID。 |
| optionId | クエリ | 可 | 文字列 | このポーリングの`attributes.otherData`オプション配列で返されたオプションのIDです。 |

**要求**

```http
POST https://learningmanager.adobe.com/primeapi/v2/posts/93102/pollvote?optionId=2
```

**リクエストの本文**

**ボディがありません。** 表示されたパスおよびクエリパラメーターを使用します。

**回答**

200 OKで応答はありません。

```http
HTTP/1.1 200 OK
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | 該当しません。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | この操作に対して公開または使用されていません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | オブジェクトが存在しません | 選択したオプションが見つかりません。投稿、投票の種類、およびオプションを再確認してください。 | [注文した手順](#error-poll-option) |
| 400 | パラメーターがありません | 必要なoptionIdがありません。 | [注文した手順](#error-format) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | 呼び出し元は既にこの投票に投票しています。 `source.info`は返されません。 | [注文した手順](#error-format) |
| 401 | 不正アクセス | 親ボードは呼び出し元から使用できません。 | [注文した手順](#error-post-access) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |

**結果の確認**

`learner:read`、`GET /posts/93102`を使用して、返されたときに`attributes.myPoll.optionId`を検査します。 投票オプションの選択と上下の投票は異なるアクションです。

**使用上の注意**

- ボディがありません。 myPoll JSONを送信したり、optionIdとしてpost IDを使用したりしないでください。
- 別の投稿からのサンプルオプションではなく、返された投票からのオプションを使用します。
- 送信前に`attributes.myPoll.optionId`を確認してください。 投票に投票した発信者は、「既に投票した」メッセージではなく、一般的なタイトルと詳細のない400を受け取ります。
- 応答は、ポーリング選択リソースIDを返しません。

<a id="endpoint-28"></a>

### エンドポイント28

**POST /posts/{id}/reportAbuse**

選択した投稿を説明的な理由で報告します。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | 利用可能： `learner:read`、`learner:write` |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

投稿をGETし、学習者がその特定のコンテンツを報告する予定であることを確認します。 返されたPOST IDと明確なテストアカウント理由を使用します。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /boards/{id}/posts`、`GET /posts`、または投稿作成応答`data.id`からの投稿ID。 |
| body | 本文 | 可 | JSONデータオブジェクト | type=reportAbuse。「属性」の下に理由を入力します。 |

**要求**

```http
POST https://learningmanager.adobe.com/primeapi/v2/posts/93101/reportAbuse
```

**リクエストの本文**

例の値をtest-account値に置き換えます。 このJSONを個別のリクエスト本文として貼り付けます。

```json
{
  "data": {
    "type": "reportAbuse",
    "attributes": {
      "reason": "The content is not relevant to this discussion."
    }
  }
}
```

| 本文フィールド | 要件 |
| --- | --- |
| `data.type` | reportAbuse. |
| `data.attributes.reason` | 対象のレポートの説明文字列。 |
| `data.id` | レポート識別子を作成しないでください。アクションはパスからターゲットを選択します。 |

**回答**

201応答本文なしで作成されました。 reportAbuseリソースまたはレポートIDは返されません。

```http
HTTP/1.1 201 Created
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | 該当しません。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | この操作に対して公開または使用されていません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | 不正な要求です。 Check url, params and headers /オブジェクトが存在しません | 投稿または親掲示板は使用できません。 | [注文した手順](#error-post-access) |
| 401 | 不正アクセス | 親ボードは呼び出し元から使用できません。 | [注文した手順](#error-post-access) |
| 400 | データオブジェクトが見つからない、フィールドタイプが正しくない、または一般的なエラーが発生します。 入力した内容を確認します。 | レポート本文の形式が正しくありません。 | [注文した手順](#error-body) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |
| 400 | 属性/本文に指定した形式が無効です。入力ペイロードを確認してください | JSONの形式が正しくないか、リクエスト本文を読み取れません。 | [注文した手順](#error-json-format) |

**結果の確認**

選択したターゲットの201応答を確認します。 この5つのAPIグループでは、このアクションのレポートステータスGETは提供されません。フォローアップには、適切なSocial Learningモデレーションワークフローを使用してください。

**使用上の注意**

- 掲示板レポートとは異なり、このコンテンツレポートは個別のJSON本文を受け入れます。
- 成功応答は201で、参照の一般的な200宣言にレポートリソース本文が示されていません。

<a id="endpoint-29"></a>

### エンドポイント29

**POST /投稿/{id}/投票**

認証された学習者として、選択したアクティブな投稿に対して賛否両論の投票を送信します。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | 利用可能： `learner:read`、`learner:write` |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

投稿をGETし、返されたIDを使用します。 UIラベルや返されたステータスマーカーではなく、方向を明示的に送信します。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /boards/{id}/posts`、`GET /posts`、または投稿作成応答`data.id`からの投稿ID。 |
| 動作 | クエリ | いいえ、明示的に送信します | 文字列；既定はUP | 許可：上、下 リファレンスでは必須とマークされていますが、省略はUPで適用されます。 |

**要求**

```http
POST https://learningmanager.adobe.com/primeapi/v2/posts/93101/vote?action=UP
```

**リクエストの本文**

**ボディがありません。** 表示されたパスおよびクエリパラメーターを使用します。

**回答**

200 OK、応答本文なし、ポストリソースなし。

```http
HTTP/1.1 200 OK
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | 該当しません。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | この操作に対して公開または使用されていません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | フィールドタイプが正しくない | サポートされていないアクション値。 | [注文した手順](#error-query-values) |
| 400 | 不正な要求です。 Check url, params and headers /オブジェクトが存在しません | アクティブな投稿または親掲示板は使用できません。 | [注文した手順](#error-post-access) |
| 401 | 不正アクセス | 親掲示板はこの呼び出し元では使用できません。 | [注文した手順](#error-post-access) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |

**結果の確認**

`GET /posts/93101`して、返された投票情報とカウンターを検査します。 他の学習者のアクティビティもカウンターに影響する可能性があるため、リクエストトランザクションIDにはなりません。

**使用上の注意**

- ボディがありません。 upVote、downVote、またはmyVoteStatus属性を書き込むことはこのアクションではありません。
- 上/下投稿の投票は、投票オプションの選択とは異なります。
- action=UPまたはaction=DOWNを明示的に使用します。

<a id="endpoint-30"></a>

### エンドポイント30

**DELETE /投稿/{id}/投票**

投稿で発信者が選択した上または下の投票アクションを削除します。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | 利用可能： `learner:read`、`learner:write` |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

発信者が削除するターゲットPOST IDと方向を使用します。 以前の不確かなリクエストを調整する場合は、まず現在の状態を確認してください。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /boards/{id}/posts`、`GET /posts`、または投稿作成応答`data.id`からの投稿ID。 |
| 動作 | クエリ | いいえ、明示的に送信します | 文字列；既定はUP | 許可：上、下 削除する方向を使用してください。 |

**要求**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/posts/93101/vote?action=UP
```

**リクエストの本文**

**ボディがありません。** 表示されたパスおよびクエリパラメーターを使用します。

**回答**

200 OKで応答はありません。

```http
HTTP/1.1 200 OK
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | 該当しません。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | この操作に対して公開または使用されていません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | 削除できませんでした。 入力を確認します。 | 削除チェックで記録された投票が見つからない場合、投稿はまだ投票されていません。 | [注文した手順](#error-no-vote) |
| 400 | フィールドタイプが正しくない | サポートされていないアクション値。 | [注文した手順](#error-query-values) |
| 400 | 不正な要求です。 Check url, params and headers /オブジェクトが存在しません | アクティブな投稿または親掲示板がありません。 | [注文した手順](#error-post-access) |
| 401 | 不正アクセス | ボードまたは取り外しはこの呼び出し元では使用できません。 | [注文した手順](#error-post-access) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |

**結果の確認**

同じ学習者コンテキストを持つ`GET /posts/93101`で、返された投票情報を調整します。 別の学習者が投票したからといって、発信者が投票を取り消せるとは仮定しないでください。

**使用上の注意**

- これにより、投稿ではなく、投票アクションが削除されます。
- ボディは返されません。 このアクションに対する参照のアドバタイズされたPOST応答を解析しないでください。
- 省略されたアクションはUPを適用します。意図した方向を明示的に送ります。

<a id="comment"></a>

## コメントAPI

投稿にあるコメントを読んで作成し、所有しているコンテンツを更新し、質問投稿の所有者のコンテキストを正解マーカーに使用します。 コメントIDは、返信リストからではなく、投稿のコメントリストから取得されます。

<a id="endpoint-31"></a>

### エンドポイント31

**GET /posts/{id}/comments**

サポートされている状態および日付フィルターを使用して、選択した投稿の下にコメントを一覧表示します。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | `learner:read`で利用可能 |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

`GET /posts`または`GET /boards/{id}/posts`から投稿IDを取得します。 意図した学習者コンテキストを使用し、投稿の掲示板のリンクを保持します。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /posts`または`GET /boards/{id}/posts`の親投稿ID。 |
| include | クエリ | 不可 | 文字列 | 親やcreatedByなどの関連コメントパス。 |
| ページ[オフセット] | クエリ | 不可 | 整数、デフォルトは0 | スキップするレコードの数。 負でない値を使用してください。 |
| ページ[制限] | クエリ | 不可 | 整数、デフォルト10 | 通常の最大値は10で、含めるかどうかを指定します。 正のページサイズを使用してください。 |
| sort | クエリ | 不可 | 文字列、デフォルト – dateUpdated | 許可： dateCreated、dateUpdated、-dateCreated、-dateUpdated。 |
| id | クエリ | 不可 | カンマ区切りのコメントID、最大10 | この投稿のコメントIDが返されました。アカウントと親の制約は残ります。 |
| filter.state | クエリ | 不可 | 文字列 | 許可：アクティブ、削除済み アクティブコメントビューの場合は、ACTIVEを明示的に送信します。 |

**要求**

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts/93101/comments?page[offset]=0&page[limit]=10&sort=-dateUpdated&filter.state=ACTIVE
```

**リクエストの本文**

**ボディがありません。** 表示されたパスおよびクエリパラメーターを使用します。

**回答**

コメントリソースで200 OK。 省略形：

```json
{
  "data": [
    {
      "id": "112101",
      "type": "comment",
      "attributes": {
        "text": "Check the board audience and the learner's permitted access.",
        "richText": "Check the board audience and the learner's permitted access.",
        "state": "ACTIVE",
        "dateCreated": "2026-10-21T10:15:00.000Z",
        "dateUpdated": "2026-10-21T10:15:00.000Z",
        "replyCount": 1,
        "upVote": 2,
        "downVote": 0,
        "isPinned": "false",
        "isCorrectAnswer": false
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "93101",
            "type": "post"
          }
        }
      }
    }
  ]
}
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | オフセット。デフォルトは0/10。標準の線端は10です。 最大10個のIDクエリエントリ。 |
| 並べ替え | サポートされている4つの日付ソート。デフォルトは – dateUpdated。 |
| 学習者は次のとおりです | 公開済み 親またはcreatedByから開始します。 投稿の掲示板のparent.parent、または返された作成者のparent.parent.createdByを拡張します。 userMentionsはユーザーリンケージであり、編集命令ではありません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | ページ制限を超えました | 通常の最大ページ数は10です。 | [注文した手順](#error-page) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | 負のページ値および無効なクエリ値を修正します。 | [注文した手順](#error-format) |
| 400 | 不正な要求です。 Check url, params and headers /オブジェクトが存在しません | 投稿または親掲示板は使用できません。 | [注文した手順](#error-comment-access) |
| 401 | 不正アクセス | 指定されたPostIdにユーザーがアクセスできません。 | [注文した手順](#error-comment-access) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | 10個を超えるクエリIDエントリ。 | [注文した手順](#error-ids) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | 無効なインクルードパスです。 | [注文した手順](#error-include) |
| 400 | フィールドタイプが正しくない | サポートされていない状態または並べ替えの値です。 | [注文した手順](#error-query-values) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |

**結果の確認**

`data[].id`をコメントIDとして読み取ります。 投稿の親リンケージを読み取り、コメント所有者のcreatedByリンケージを読み取ります。 必要に応じてオフセットページに従います。

**使用上の注意**

- このリストは、返信ではなくコメントリソースを返します。 返信に`GET /comments/{id}/replies`を使用します。
- インクルードがない場合でも、メンションされたユーザーをインクルードに追加できます。
- コメントデータが見つからないか空の場合は、キャッシュされた親コンテンツを削除するための無制限のシグナルではありません。

<a id="endpoint-32"></a>

### エンドポイント32

**POST /posts/{id}/comments**

選択したアクティブな投稿の下にコメントを作成します。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | 利用可能： `learner:read`、`learner:write` |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

アクセス可能な掲示板で、返されたアクティブな投稿IDを使用します。 学習者トークンは、コメントの作成者を識別します。サンプルの投稿IDは、実際のターゲットに置き換えます。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /posts`または`GET /boards/{id}/posts`の親投稿ID。 |
| body | 本文 | 可 | JSONデータオブジェクト | type=commentに、指定したテキストまたはrichTextを指定します。 |

**要求**

```http
POST https://learningmanager.adobe.com/primeapi/v2/posts/93101/comments
```

**リクエストの本文**

例の値をtest-account値に置き換えます。 このJSONを個別のリクエスト本文として貼り付けます。

```json
{
  "data": {
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and the learner's permitted access."
    }
  }
}
```

| 本文フィールド | 要件 |
| --- | --- |
| `data.type` | コメント。 |
| `data.id` | 作成時に省略します。 |
| text / richText | 目的のコンテンツを送信します。空でないrichTextが優先されます。 |
| otherData / isPinned / commentMarker | オプションで入力されるフィールド。 isPinnedは文字列です。commentMarkerは、親IDではなく、コンテキスト固有の文字列位置マーカーです。 |
| resource | 省略可能なフラット`attributes.resource`オブジェクトです。 作成時に指定する場合は、resource.dataを空にすることはできません。 |
| 状態、日付、カウント、作成日、ユーザーメンション | これらの読み取り可能な値は、通常のコンテンツ作成編集として転送されません。 親にはURIを使用します。 |

**回答**

結果のコメントで200 OKです。 省略形：

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and the learner's permitted access.",
      "richText": "Check the board audience and the learner's permitted access.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:15:00.000Z",
      "dateUpdated": "2026-10-21T10:15:00.000Z",
      "replyCount": 1,
      "upVote": 2,
      "downVote": 0,
      "isPinned": "false",
      "isCorrectAnswer": false
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  }
}
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | 該当しません。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | この操作に対して公開または使用されていません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | 不正な要求です。 Check url, params and headers /オブジェクトが存在しません | アクティブな投稿または親コンテキストは使用できません。 | [注文した手順](#error-comment-access) |
| 401 | 不正アクセス | 学習者は親掲示板を使用できません。 | [注文した手順](#error-comment-access) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | 作成IDが指定されました。 | [注文した手順](#error-content-id) |
| 400 | フィールドタイプが正しくない、データオブジェクトが見つからない、または一般的なエラー。 入力した内容を確認します。 | ボディの形状が正しくないか、フィールドが入力されていません。 | [注文した手順](#error-body) |
| 400 | フィールドがありません | リソースが指定されている場合、リソースのデータフィールドは空です。 | [注文した手順](#error-resource-data) |
| 403 | BAD_WORD_FOUND | 要求に指定された単語が正しくありません。 | [注文した手順](#error-profanity) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |
| 400 | 属性/本文に指定した形式が無効です。入力ペイロードを確認してください | JSONの形式が正しくないか、リクエスト本文を読み取れません。 | [注文した手順](#error-json-format) |

**結果の確認**

読み取りが`data.id`を返し、次に`GET /comments/{id}`を返しました。 テキスト、親投稿のリンケージ、作成者のリンケージ、意図するリソース（存在する場合）を確認します。

**使用上の注意**

- 作成者IDを追加したり、createdByを使用して別の作成者を選択したりしないでください。
- 読み取り可能な状態フィールドは、このコメント本文の公開された状態遷移コントロールではありません。
- この操作では、userMentionsリンケージは保証タグまたは通知アクションに変換されません。

<a id="endpoint-33"></a>

### 端点33

**GET /コメント/{id}**

コメント、およびサポートされている関連する投稿または作成者情報を読みます。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | `learner:read`で利用可能 |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

`GET /posts/{id}/comments`のコメントIDまたはコメント作成応答を使用してください。 意図した呼び出し元の学習者トークンを使用します。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /posts/{id}/comments`またはその作成応答`data.id`のコメントID。 |
| include | クエリ | 不可 | 文字列 | 親またはcreatedByから開始し、サポートされる関係を拡張します。 |

**要求**

```http
GET https://learningmanager.adobe.com/primeapi/v2/comments/112101
```

**リクエストの本文**

**ボディがありません。** 表示されたパスおよびクエリパラメーターを使用します。

**回答**

1つのコメントリソースで200 OK。 省略形：

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and the learner's permitted access.",
      "richText": "Check the board audience and the learner's permitted access.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:15:00.000Z",
      "dateUpdated": "2026-10-21T10:15:00.000Z",
      "replyCount": 1,
      "upVote": 2,
      "downVote": 0,
      "isPinned": "false",
      "isCorrectAnswer": false
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  }
}
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | 該当しません。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | 公開済み 親またはcreatedByから開始します。 投稿の掲示板のparent.parent、または返された作成者のparent.parent.createdByを拡張します。 userMentionsはユーザーリンケージであり、編集命令ではありません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 401 | 不正アクセス | 指定されたCommentIdにユーザーがアクセスできません。 | [注文した手順](#error-comment-access) |
| 400 | オブジェクトが存在しません | コメントの結果または要求された関連結果は利用できません。 | [注文した手順](#error-object) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | 無効なインクルードパスです。 | [注文した手順](#error-include) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |

**結果の確認**

`data.id`、`attributes.text`/richText、isCorrectAnswer、および親の投稿のリンケージを読み取ります。 埋め込みリソースフィールドを`relationships.resource`ではなく`attributes.resource`で読み取ります。

**使用上の注意**

- コメントの所有者は、 linked createdByユーザーです。 質問投稿の所有者は、回答マーク用の別の所有権チェックです。
- メンションされたユーザーは、簡潔な詳細通話でも含めて返すことができます。

<a id="endpoint-34"></a>

### エンドポイント34

**PATCH /コメント/{id}**

コメントのコンテンツを所有者として編集するか、正解マーカーを質問投稿の所有者として変更します。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | 利用可能： `learner:read`、`learner:write` |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

メインコンテンツの例については、コメント所有者のlearnerトークンを使用します。 コメントを読み、パスと本文の両方で`data.id`を使用します。 解答のマーキングについては、以下の別の質問オーナーの例を使用します。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /posts/{id}/comments`またはその作成応答`data.id`のコメントID。 |
| body | 本文 | 可 | JSONデータオブジェクト | type=comment；一致するid；サポートされているコンテンツフィールドまたは回答マーカーの変更。 |

**要求**

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/comments/112101
```

**リクエストの本文**

例の値をtest-account値に置き換えます。 このJSONを個別のリクエスト本文として貼り付けます。

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience, caller access, and the actual parent ID."
    }
  }
}
```

| 本文フィールド | 要件 |
| --- | --- |
| `data.id` / `data.type` | 一致するコメントIDとtype=comment。 |
| text / richText | コンテンツ編集にはコメントの所有者が必要です。 空でないrichTextが優先されます。 |
| isCorrectAnswer | ブーリアン。 変更するには、親のQUESTION投稿の所有者が必要です。 |
| isPinned / otherData / commentMarker | オプションの入力されたコンテンツフィールドを使用する場合。 isPinnedは文字列です。 |
| resource | 意図したリソースの置き換えのみを使用します。 最初に現在のコンテンツを読み取ります。空の置き換えを誤って送信しないでください。 |
| 状態、カウント、日付、作成者、ユーザーメンション | 通常の編集として転送されません。 コメントの所有者でない投稿所有者は、解答マーキングによってコンテンツ編集権限を取得しません。 |

**回答**

結果のコメントで200 OKです。 コンテンツ編集シェイプの省略形：

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience, caller access, and the actual parent ID.",
      "richText": "Check the board audience, caller access, and the actual parent ID.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:15:00.000Z",
      "dateUpdated": "2026-10-21T10:15:00.000Z",
      "replyCount": 1,
      "upVote": 2,
      "downVote": 0,
      "isPinned": "false",
      "isCorrectAnswer": false
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  }
}
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | 該当しません。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | この操作に対して公開または使用されていません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | フィールドが見つからないか、フィールド値が正しくありません | 要求ペイロードに本文IDがないか、IDが一致しません。 | [注文した手順](#error-content-id) |
| 401 | 不正アクセス | 呼び出し元にコンテンツまたは応答マーカーの所有権がありません。 | [注文した手順](#error-answer) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | 投稿は、応答マーカー要求の種類がQUESTIONではありません。 | [注文した手順](#error-answer) |
| 400 | 不正な要求です。 Check url, params and headers /オブジェクトが存在しません | アクティブなコメントまたは親コンテキストは利用できません。 | [注文した手順](#error-comment-access) |
| 400 | フィールドタイプが正しくない | 入力された本文フィールドが正しくありません。 | [注文した手順](#error-body) |
| 403 | BAD_WORD_FOUND | 要求に指定された単語が正しくありません。 | [注文した手順](#error-profanity) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |
| 400 | 属性/本文に指定した形式が無効です。入力ペイロードを確認してください | JSONの形式が正しくないか、リクエスト本文を読み取れません。 | [注文した手順](#error-json-format) |

**結果の確認**

`GET /comments/112101`して、要求されたコンテンツまたはisCorrectAnswerを比較します。 解答の変更の場合、親の投稿および検査のGETもAnsweredになります。 この呼び出し元が許可した操作に実際に属する属性を確認します。

**使用上の注意**

- 質問投稿の所有者がコメントの所有者でない場合、回答マーカーは変更できますが、その他のコメント属性は、そのコンテキストにおけるコンテンツ編集ではありません。
- この本文を通じて状態をDELETEDに変更しても削除されません。`DELETE /comments/{id}`を使用してください。
- リソースの置き換えは、前の添付ファイルに影響を与える可能性があります。 故意の値を送信し、結果を読み返します。

#### 質問の回答をマーク

この個別の機関では、`learner:read`および`learner:write`を含む&#x200B;**質問の投稿の所有者の学習者トークン**&#x200B;を使用します。 投稿にはpostingType=QUESTIONを含める必要があり、112101の投稿は`GET /posts/93101/comments`から返されたコメントである必要があります。 コメントの所有者は、別の学習者になることができます。

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/comments/112101
```

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "isCorrectAnswer": true
    }
  }
}
```

trueの代わりにfalseを使用して解答のマークを解除します。 投稿所有者がコメント所有者でない場合、他のコメントフィールドはコンテンツ編集になりません。 返されたコメントがisCorrectAnswerであり、サポートされているGETを介して投稿がisAnswerであることを確認します。

<a id="endpoint-35"></a>

### エンドポイント35

**DELETE /コメント/{id}**

サポートされている削除アクションを使用して、選択したコメントを削除します。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | 利用可能： `learner:read`、`learner:write` |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

コメントを読み取り、返されたコメントID、親の投稿ID、および意図したコンテンツを保持してから、テストアカウントの削除を許可します。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /posts/{id}/comments`またはその作成応答`data.id`のコメントID。 |

**要求**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/comments/112101
```

**リクエストの本文**

**ボディがありません。** 表示されたパスおよびクエリパラメーターを使用します。

**回答**

204 No Content with no comment JSON body.

```http
HTTP/1.1 204 No Content
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | 該当しません。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | この操作に対して公開または使用されていません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | オブジェクトが存在しません | コメントIDは、このアカウント/タイプのコンテキストでは使用できません。 | [注文した手順](#error-object) |
| 400 | 削除できませんでした。 入力を確認します。 | コメントが見つかりません：: `<commentId>`。削除されたターゲットが含まれています。 | [注文した手順](#error-delete) |
| 400 | 不正な要求です。 Check url, params and headers /オブジェクトが存在しません | アクティブなコメント、投稿、掲示板のコンテキストは利用できません。 | [注文した手順](#error-comment-access) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |

**結果の確認**

状態を調整するために、個別に許可されたコメントの詳細または親のコメントリスト読み取りを使用します。 例えば、許可されている場合は`GET /posts/93101/comments?ids=112101&filter.state=DELETED`を使用し、返された検査は`attributes.state`です。

**使用上の注意**

- 実際の成功応答は204であり、参照の一般的な200コメント応答ではありません。
- 役割/アクセスエラーのみから削除を推測しないでください。 削除と投票の削除は別々のアクションです。

<a id="endpoint-36"></a>

### エンドポイント36

**POST /comments/{id}/reportAbuse**

選択したコメントを理由を付けて報告します。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | 利用可能： `learner:read`、`learner:write` |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

選択した投稿のコメントリストによって返されるコメントIDを使用します。 レポートを作成する前に、意図したコメントとアクティブな親コンテキストを確認します。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /posts/{id}/comments`またはその作成応答`data.id`のコメントID。 |
| body | 本文 | 可 | JSONデータオブジェクト | type=reportAbuseに説明的な理由文字列が指定されています。 |

**要求**

```http
POST https://learningmanager.adobe.com/primeapi/v2/comments/112101/reportAbuse
```

**リクエストの本文**

例の値をtest-account値に置き換えます。 このJSONを個別のリクエスト本文として貼り付けます。

```json
{
  "data": {
    "type": "reportAbuse",
    "attributes": {
      "reason": "The comment is not relevant to the question."
    }
  }
}
```

| 本文フィールド | 要件 |
| --- | --- |
| `data.type` | reportAbuse. |
| `data.attributes.reason` | 意図したレポートの理由を文字列で指定します。 |
| `data.id` | レポートIDは作成しないでください。URIはターゲットを識別します。 |

**回答**

201応答本文なしで作成されました。 レポートリソースIDは返されません。

```http
HTTP/1.1 201 Created
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | 該当しません。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | この操作に対して公開または使用されていません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | 不正な要求です。 Check url, params and headers /オブジェクトが存在しません | コメントまたはアクティブな親コンテキストは利用できません。 | [注文した手順](#error-comment-access) |
| 400 | データオブジェクトが見つからない、フィールドタイプが正しくない、または一般的なエラーが発生します。 入力した内容を確認します。 | レポート本文の形式が正しくありません。 | [注文した手順](#error-body) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |
| 400 | 属性/本文に指定した形式が無効です。入力ペイロードを確認してください | JSONの形式が正しくないか、リクエスト本文を読み取れません。 | [注文した手順](#error-json-format) |

**結果の確認**

目的のターゲットの201応答を確認します。 フォローアップに適切なSocial Learningモデレーションワークフローを使用します。このグループは、レポートステータスGETを提供しません。

**使用上の注意**

- 成功の応答は、JSONレポートリソースを持たない201であり、APIリファレンスに表示される汎用の200モデルではありません。
- 親の投稿IDや返信IDではなく、コメントIDを使用します。

<a id="endpoint-37"></a>

### エンドポイント37

**POST /コメント/{id}/投票**

アクティブなコメントに対する学習者の賛否両論の投票を送信します。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | 利用可能： `learner:read`、`learner:write` |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

ターゲットコメントを読み、目的のアクティブな投稿/掲示板コンテキストを確認します。 コメントIDを使用して、投票の方向を明示的に送信します。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /posts/{id}/comments`またはその作成応答`data.id`のコメントID。 |
| 動作 | クエリ | いいえ、明示的に送信します | 文字列；既定はUP | 許可された値： UP、DOWN 省略が適用されます。 |

**要求**

```http
POST https://learningmanager.adobe.com/primeapi/v2/comments/112101/vote?action=UP
```

**リクエストの本文**

**ボディがありません。** 表示されたパスおよびクエリパラメーターを使用します。

**回答**

200 OK。応答の本文はなく、返されたコメントリソースもない。

```http
HTTP/1.1 200 OK
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | 該当しません。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | この操作に対して公開または使用されていません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | フィールドタイプが正しくない | サポートされていないアクション値です。 | [注文した手順](#error-query-values) |
| 400 | 不正な要求です。 Check url, params and headers /オブジェクトが存在しません | アクティブなコメントまたは親コンテキストを利用できません。 | [注文した手順](#error-comment-access) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |

**結果の確認**

同じ学習者コンテキストと調整を持つ`GET /comments/112101`から投票情報とカウンターが返されました。 カウンタを要求IDとして使用しないでください。

**使用上の注意**

- ボディがありません。 upVote、downVote、およびmyVoteStatus応答フィールドは投票の入力コマンドではありません。
- 目的のアクションを明示的に送信します。参照の必須/デフォルトの組み合わせには依存しません。

<a id="endpoint-38"></a>

### エンドポイント38

**DELETE /コメント/{id}/投票**

コメントから呼び出し元の意図された上向きまたは下向きの投票アクションを削除します。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | 利用可能： `learner:read`、`learner:write` |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

ターゲットコメントを読み、学習者が削除する方向を調整します。 別の学習者の投票から呼び出し元のアクションを推測しないでください。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /posts/{id}/comments`またはその作成応答`data.id`のコメントID。 |
| 動作 | クエリ | いいえ、明示的に送信します | 文字列；既定はUP | 許可された値： UP、DOWN 削除する方向に合わせてください。 |

**要求**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/comments/112101/vote?action=UP
```

**リクエストの本文**

**ボディがありません。** 表示されたパスおよびクエリパラメーターを使用します。

**回答**

200 OKで応答はありません。

```http
HTTP/1.1 200 OK
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | 該当しません。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | この操作に対して公開または使用されていません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | 削除できませんでした。 入力を確認します。 | 削除チェックで記録された投票が見つからない場合、コメントはまだ投票されていません。 | [注文した手順](#error-no-vote) |
| 400 | フィールドタイプが正しくない | サポートされていないアクション値です。 | [注文した手順](#error-query-values) |
| 400 | 不正な要求です。 Check url, params and headers /オブジェクトが存在しません | アクティブなコメントまたは親コンテキストを利用できません。 | [注文した手順](#error-comment-access) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |

**結果の確認**

同じ学習者コンテキストと調整を持つ`GET /comments/112101`から投票情報が返されました。 コメント自体は残してください。このアクションによって削除されることはありません。

**使用上の注意**

- 省略されたアクションはUPを適用します。意図した方向を明示的に送ります。
- アドバタイズされた参照応答モデルにもかかわらず、コメントJSON本文が想定されないようにしてください。

<a id="reply"></a>

## 返信API

コメントの返信リストから返された返信IDを使用して、コメントスレッドを続行します。 返信コンテンツの編集には返信所有者が必要です。コメントや投稿の所有者は、自動的に返信所有者になるわけではありません。

<a id="endpoint-39"></a>

### エンドポイント39

**GET /コメント/{id}/返信**

選択したコメントの下にある返信を、サポートされている状態および日付のフィルターと共に一覧表示します。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | `learner:read`で利用可能 |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

`GET /posts/{id}/comments`からコメントIDを取得し、スレッドの読み取りを目的とした学習者コンテキストを使用します。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /posts/{id}/comments`からの親コメントID。返信IDではありません。 |
| include | クエリ | 不可 | 文字列 | 親やcreatedByなどの関連パス。 |
| ページ[オフセット] | クエリ | 不可 | 整数、デフォルトは0 | スキップするレコードの数。 負でない値を使用してください。 |
| ページ[制限] | クエリ | 不可 | 整数、デフォルト10 | 通常の最大値は10で、含めるかどうかを指定します。 正のページサイズを使用してください。 |
| sort | クエリ | 不可 | 文字列、デフォルト – dateUpdated | 許可： dateCreated、dateUpdated、-dateCreated、-dateUpdated。 |
| id | クエリ | 不可 | カンマ区切りの応答ID、最大10 | このコメントに対して返信IDが返されました。アカウントと親の制約は維持されます。 |
| filter.state | クエリ | 不可 | 文字列 | 許可：アクティブ、削除済み 目的のアクティブな返信ビューにはACTIVEを使用します。 |

**要求**

```http
GET https://learningmanager.adobe.com/primeapi/v2/comments/112101/replies?page[offset]=0&page[limit]=10&sort=-dateUpdated&filter.state=ACTIVE
```

**リクエストの本文**

**ボディがありません。** 表示されたパスおよびクエリパラメーターを使用します。

**回答**

200 OK、返信リソースあり。 省略形：

```json
{
  "data": [
    {
      "id": "121101",
      "type": "reply",
      "attributes": {
        "text": "Use the returned board ID and the intended learner context.",
        "richText": "Use the returned board ID and the intended learner context.",
        "state": "ACTIVE",
        "dateCreated": "2026-10-21T10:30:00.000Z",
        "dateUpdated": "2026-10-21T10:30:00.000Z",
        "upVote": 1,
        "downVote": 0,
        "isPinned": "false"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48215",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "112101",
            "type": "comment"
          }
        }
      }
    }
  ]
}
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | オフセット。デフォルトは0/10。標準の線端は10です。 最大10個のIDクエリエントリ。 |
| 並べ替え | サポートされている4つの日付ソート。デフォルトは – dateUpdated。 |
| 学習者は次のとおりです | 公開済み 親またはcreatedByから開始します。 投稿のparent.parentを拡張し、次に掲示板のparent.parent.parentを拡張します。 返された各関係をタイプとIDで解決します。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | ページ制限を超えました | 通常の最大ページ数は10です。 | [注文した手順](#error-page) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | 負のページ値および無効なクエリ値を修正します。 | [注文した手順](#error-format) |
| 401 | 不正アクセス | 呼び出し元からコメント/掲示板コンテキストにアクセスできません。 | [注文した手順](#error-reply-access) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | 10個を超えるクエリIDエントリ。 | [注文した手順](#error-ids) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | 無効なインクルードパスです。 | [注文した手順](#error-include) |
| 400 | フィールドタイプが正しくない | サポートされていない状態または並べ替えの値です。 | [注文した手順](#error-query-values) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |

**結果の確認**

返信IDとして`data[].id`を読み取ります。 各返信の親コメントの`relationships.parent.data`を読み取り、そのコメントの親リンケージを投稿に使用します。

**使用上の注意**

- このリストは、選択した投稿のトップレベルのコメントではなく、返信を返します。
- 指定されたユーザーは、明示的なincludeクエリを使用せずにincludedに含めることができます。
- 空のページはユニバーサル親削除信号ではありません。

<a id="endpoint-40"></a>

### エンドポイント40

**POST/コメント/{id}/返信**

選択したアクティブなコメントへの返信を作成します。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | 利用可能： `learner:read`、`learner:write` |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

選択した投稿のコメントリストのコメントIDを使用します。 アクティブなコメントと、投稿または掲示板の使用可能なコンテキストを確認します。 学習者トークンは、返信作成者を識別します。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /posts/{id}/comments`の親コメントID。 |
| body | 本文 | 可 | JSONデータオブジェクト | type=replyに、指定したテキストまたはrichTextを指定します。 |

**要求**

```http
POST https://learningmanager.adobe.com/primeapi/v2/comments/112101/replies
```

**リクエストの本文**

例の値をtest-account値に置き換えます。 このJSONを個別のリクエスト本文として貼り付けます。

```json
{
  "data": {
    "type": "reply",
    "attributes": {
      "text": "Use the returned board ID and the intended learner context."
    }
  }
}
```

| 本文フィールド | 要件 |
| --- | --- |
| `data.type` | 返信： |
| `data.id` | 作成時に省略します。 |
| text / richText | 目的の返信コンテンツを送信します。空でないrichTextが優先されます。 |
| otherData / isPinned | オプションで入力されるフィールド。 isPinnedは文字列であり、JSONブール値ではありません。 |
| resource | 省略可能なフラット`attributes.resource`オブジェクトです。作成時にresource.dataを指定する場合は、空でない必要があります。 |
| 状態、カウント、日付、作成者、ユーザーメンション | 読み取り可能な値は、通常の返信作成編集として転送されません。 URIは親コメントを選択します。 |

**回答**

200 OK、結果の返信。 省略形：

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned board ID and the intended learner context.",
      "richText": "Use the returned board ID and the intended learner context.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:30:00.000Z",
      "dateUpdated": "2026-10-21T10:30:00.000Z",
      "upVote": 1,
      "downVote": 0,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  }
}
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | 該当しません。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | この操作に対して公開または使用されていません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | 不正な要求です。 Check url, params and headers /オブジェクトが存在しません | アクティブなコメントまたは親コンテキストは利用できません。 | [注文した手順](#error-reply-access) |
| 401 | 不正アクセス | 親ボードは呼び出し元から利用できません。 | [注文した手順](#error-reply-access) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | 作成IDが指定されました。 | [注文した手順](#error-content-id) |
| 400 | フィールドタイプが正しくない、データオブジェクトが見つからない、または一般的なエラー。 入力した内容を確認します。 | ボディの形状が正しくないか、フィールドが入力されていません。 | [注文した手順](#error-body) |
| 400 | フィールドがありません | リソースが指定されている場合、リソースのデータフィールドは空です。 | [注文した手順](#error-resource-data) |
| 403 | BAD_WORD_FOUND | 要求に指定された単語が正しくありません。 | [注文した手順](#error-profanity) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |
| 400 | 属性/本文に指定した形式が無効です。入力ペイロードを確認してください | JSONの形式が正しくないか、リクエスト本文を読み取れません。 | [注文した手順](#error-json-format) |

**結果の確認**

読み取りが`data.id`を返し、次に`GET /replies/{id}`を返しました。 テキスト、作成者、親コメントのリンケージ、および意図するリソースを確認します。

**使用上の注意**

- 作成時に返信IDを入力したり、 createdByを使用して別の作成者を選択したりしないでください。
- public type=reply request図形を使用します。 読み取り可能な状態、カウンター、ユーザーメンションは作成コントロールではありません。

<a id="endpoint-41"></a>

### エンドポイント41

**GET /返信/{id}**

1件の返信と、サポートされている関連コメントまたは作成者コンテキストを読みます。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | `learner:read`で利用可能 |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

トップレベルのコメントIDではなく、`GET /comments/{id}/replies`からの返信IDまたはその作成応答を使用してください。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /comments/{id}/replies`からの返信IDまたは返信作成応答`data.id`。 |
| include | クエリ | 不可 | 文字列 | 親またはcreatedByから開始し、サポートされる関係を拡張します。 |

**要求**

```http
GET https://learningmanager.adobe.com/primeapi/v2/replies/121101
```

**リクエストの本文**

**ボディがありません。** 表示されたパスおよびクエリパラメーターを使用します。

**回答**

1つの返信リソースで200 OKです。 省略形：

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned board ID and the intended learner context.",
      "richText": "Use the returned board ID and the intended learner context.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:30:00.000Z",
      "dateUpdated": "2026-10-21T10:30:00.000Z",
      "upVote": 1,
      "downVote": 0,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  }
}
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | 該当しません。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | 公開済み 親またはcreatedByから開始します。 投稿のparent.parentを拡張し、次に掲示板のparent.parent.parentを拡張します。 返された各関係をタイプとIDで解決します。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 401 | 不正アクセス | 指定されたCommentIdはユーザーがアクセスできないため、この返信コンテキストに対して返すことができます。 | [注文した手順](#error-reply-access) |
| 400 | オブジェクトが存在しません | 返信結果または関連する結果が利用できません。 | [注文した手順](#error-object) |
| 400 | 不正な要求です。 URL、パラメーター、ヘッダーの確認 | 無効なインクルードパスです。 | [注文した手順](#error-include) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |

**結果の確認**

返信IDとして`data.id`を、親コメントとして`relationships.parent.data`を読み取ります。 リレーションシップ識別子ではなく、埋め込みオブジェクトである`attributes.resource`が存在する場合は、直接読み取ります。

**使用上の注意**

- 返信所有者は、リンクされたcreatedByユーザーであり、必ずしも投稿またはコメントの所有者ではありません。
- メンションされたユーザーは、該当する内容を含めてクリーンな読み取りに含めることができます。

<a id="endpoint-42"></a>

### エンドポイント42

**PATCH /返信/{id}**

認証された返信所有者として返信内容を編集します。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | 利用可能： `learner:read`、`learner:write` |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

現在の返信をGETし、返信所有者のlearnerトークンを使用します。 パスと本文の両方に`data.id`をコピーし、意図した内容の変更を送信します。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /comments/{id}/replies`からの返信IDまたは返信作成応答`data.id`。 |
| body | 本文 | 可 | JSONデータオブジェクト | type=replyに一致するidとサポートされているコンテンツフィールドを指定します。 |

**要求**

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/replies/121101
```

**リクエストの本文**

例の値をtest-account値に置き換えます。 このJSONを個別のリクエスト本文として貼り付けます。

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned board ID, parent comment ID, and intended learner context."
    }
  }
}
```

| 本文フィールド | 要件 |
| --- | --- |
| `data.id` / `data.type` | 一致する応答IDとpublic type=reply。 |
| text / richText | コンテンツの編集には返信所有者が必要です。 空でないrichTextが優先されます。 |
| otherData / isPinned | オプションの入力されたコンテンツフィールド。 isPinnedは文字列です。 |
| resource | 計画的なリソース交換のみ。 現在の添付ファイルまたはコンテンツを変更前に読み取ります。 |
| 状態、カウント、日付、作成者、ユーザーメンション | 通常の編集として転送されません。 この本文をライフサイクルの移行や保証されたメンション操作に使用しないでください。 |

**回答**

200 OK、結果の返信。 省略形：

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned board ID, parent comment ID, and intended learner context.",
      "richText": "Use the returned board ID, parent comment ID, and intended learner context.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:30:00.000Z",
      "dateUpdated": "2026-10-21T10:30:00.000Z",
      "upVote": 1,
      "downVote": 0,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  }
}
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | 該当しません。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | この操作に対して公開または使用されていません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | フィールドが見つからないか、フィールド値が正しくありません | 要求ペイロードに本文IDがないか、IDが一致しません。 | [注文した手順](#error-content-id) |
| 401 | 不正アクセス | 発信者は返信所有者ではありません。 | [注文した手順](#error-reply-access) |
| 400 | 不正な要求です。 Check url, params and headers /オブジェクトが存在しません | アクティブな返信または親コンテキストは利用できません。 | [注文した手順](#error-reply-access) |
| 400 | フィールドタイプが正しくない | 入力されたフィールドが正しくありません。 | [注文した手順](#error-body) |
| 403 | BAD_WORD_FOUND | 要求に指定された単語が正しくありません。 | [注文した手順](#error-profanity) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |
| 400 | 属性/本文に指定した形式が無効です。入力ペイロードを確認してください | JSONの形式が正しくないか、リクエスト本文を読み取れません。 | [注文した手順](#error-json-format) |

**結果の確認**

`GET /replies/121101`と意図された学習者のコンテキストを比較し、要求された実際のコンテンツ、ピン、およびリソースのフィールドを比較します。 承認されたすべてのフィールドが変更されたと見なすのではなく、値を読み取り直します。

**使用上の注意**

- このコンテンツPATCHでは、投稿者、コメントの所有者、掲示板のモデレーター、管理者が返信所有者の代わりにはなりません。
- 削除に`DELETE /replies/{id}`を使用します。このコンテンツ本文の状態は、ライフサイクル編集として転送されません。
- 空のリソースの置き換えは、前の添付ファイルに影響する可能性があります。 慎重に値を送信し、結果を確認します。

<a id="endpoint-43"></a>

### エンドポイント43

**DELETE /返信/{id}**

サポートされている削除アクションを使用して、選択した返信を削除します。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | 利用可能： `learner:read`、`learner:write` |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

返信を読み取って確認し、テストアカウントの削除前にリンケージから実際の親コメントIDを保持します。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /comments/{id}/replies`からの返信IDまたは返信作成応答`data.id`。 |

**要求**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/replies/121101
```

**リクエストの本文**

**ボディがありません。** 表示されたパスおよびクエリパラメーターを使用します。

**回答**

204 No Content with no reply JSON body.

```http
HTTP/1.1 204 No Content
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | 該当しません。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | この操作に対して公開または使用されていません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | オブジェクトが存在しません | このアカウント/タイプコンテキストでは、返信IDを使用できません。 | [注文した手順](#error-object) |
| 400 | 削除できませんでした。 入力を確認します。 | 返信が見つかりません：: `<replyId>` （削除済みのターゲットを含む）。 | [注文した手順](#error-delete) |
| 400 | 不正な要求です。 Check url, params and headers /オブジェクトが存在しません | アクティブな返信または親コンテキストは利用できません。 | [注文した手順](#error-reply-access) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |

**結果の確認**

状態を調整するために読み取られた個別に許可された返信の詳細または親の返信リストを使用します。 例えば、許可されている場合は`GET /comments/112101/replies?ids=121101&filter.state=DELETED`を使用し、返された検査は`attributes.state`です。

**使用上の注意**

- 実際の応答は204です。リファレンスの一般的な200応答モデルではありません。
- 親コメントIDを置き換えたり、アクセスエラーのみから削除を推測したりしないでください。

<a id="endpoint-44"></a>

### エンドポイント44

**POST /返信/{id}/reportAbuse**

選択した返信を理由を付けて報告します。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | 利用可能： `learner:read`、`learner:write` |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

選択したコメントの返信リストで返される返信IDを使用します。 レポートする前に、ターゲットおよびアクティブな親コンテキストを確認します。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /comments/{id}/replies`からの返信IDまたは返信作成応答`data.id`。 |
| body | 本文 | 可 | JSONデータオブジェクト | type=reportAbuseに説明的な理由文字列が指定されています。 |

**要求**

```http
POST https://learningmanager.adobe.com/primeapi/v2/replies/121101/reportAbuse
```

**リクエストの本文**

例の値をtest-account値に置き換えます。 このJSONを個別のリクエスト本文として貼り付けます。

```json
{
  "data": {
    "type": "reportAbuse",
    "attributes": {
      "reason": "The reply is not relevant to this discussion."
    }
  }
}
```

| 本文フィールド | 要件 |
| --- | --- |
| `data.type` | reportAbuse. |
| `data.attributes.reason` | 文字列としての意図した理由。 |
| `data.id` | レポート識別子は作成しないでください。パスは対象の応答を選択します。 |

**回答**

201応答本文なしで作成されました。 レポートリソースIDは返されません。

```http
HTTP/1.1 201 Created
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | 該当しません。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | この操作に対して公開または使用されていません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | 不正な要求です。 Check url, params and headers /オブジェクトが存在しません | 返信またはアクティブな親コンテキストは利用できません。 | [注文した手順](#error-reply-access) |
| 400 | データオブジェクトが見つからない、フィールドタイプが正しくない、または一般的なエラーが発生します。 入力した内容を確認します。 | レポート本文の形式が正しくありません。 | [注文した手順](#error-body) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |
| 400 | 属性/本文に指定した形式が無効です。入力ペイロードを確認してください | JSONの形式が正しくないか、リクエスト本文を読み取れません。 | [注文した手順](#error-json-format) |

**結果の確認**

目標とする目標の201年の結果を確認します。 フォローアップには、Social Learningモデレーションワークフローを使用します。これらのグループは、このアクションのレポートステータスGETを表示しません。

**使用上の注意**

- このJSON-body操作では、親コメントではなく、応答がレポートされます。
- 参照の一般的な200応答によってアドバタイズされるレポートリソース本文を想定しないでください。

<a id="endpoint-45"></a>

### エンドポイント45

**POST/返信/{id}/投票**

選択したアクティブな返信で、学習者の投票の増減アクションを送信します。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | 利用可能： `learner:read`、`learner:write` |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

親コメントの返信リストから返信IDを取得し、目的のアクティブコンテキストを確認します。 方向を明示的に送信します。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /comments/{id}/replies`からの返信IDまたは返信作成応答`data.id`。 |
| 動作 | クエリ | いいえ、明示的に送信します | 文字列；既定はUP | 許可された値： UP、DOWN 省略が適用されます。 |

**要求**

```http
POST https://learningmanager.adobe.com/primeapi/v2/replies/121101/vote?action=UP
```

**リクエストの本文**

**ボディがありません。** 表示されたパスおよびクエリパラメーターを使用します。

**回答**

200 OK、応答本文なし、応答リソースなし。

```http
HTTP/1.1 200 OK
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | 該当しません。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | この操作に対して公開または使用されていません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | フィールドタイプが正しくない | サポートされていないアクション値です。 | [注文した手順](#error-query-values) |
| 400 | 不正な要求です。 Check url, params and headers /オブジェクトが存在しません | アクティブな返信または親コンテキストを利用できません。 | [注文した手順](#error-reply-access) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |

**結果の確認**

同じ学習者コンテキストと調整を持つ`GET /replies/121101`から投票情報とカウンターが返されました。 返されたカウンターは要求トランザクションIDではありません。

**使用上の注意**

- ボディがありません。 upVote、downVote、またはmyVoteStatus属性を投票として提出しないでください。
- 参照の必須/デフォルトの組み合わせではなく、アクションを明示的に送信します。

<a id="endpoint-46"></a>

### エンドポイント46

**DELETE/返信/{id}/投票**

電話の相手が意図した上向きまたは下向きの投票アクションを返信から削除します。

**アクセスと評価**

| アイテム | 要件 |
| --- | --- |
| 学習者のコンテキスト | 利用可能： `learner:read`、`learner:write` |
| 管理コンテキスト | 使用できません。 管理者のOAuth付与では、この操作は承認されません。 |
| 公開済みレート | 1分あたり15リクエスト |

**電話する前**

学習者が削除する返信IDと方向を使用します。 以前の不明なリクエストを調整する場合は、現在の状態を確認してください。

**パラメーター**

| 名前 | 場所 | 必須 | 種類/デフォルト | 使用とIDソース |
| --- | --- | --- | --- | --- |
| id | パス | 可 | 文字列 | `GET /comments/{id}/replies`からの返信IDまたは返信作成応答`data.id`。 |
| 動作 | クエリ | いいえ、明示的に送信します | 文字列；既定はUP | 許可された値： UP、DOWN 意図した削除方向を使用します。 |

**要求**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/replies/121101/vote?action=UP
```

**リクエストの本文**

**ボディがありません。** 表示されたパスおよびクエリパラメーターを使用します。

**回答**

200 OKで応答はありません。

```http
HTTP/1.1 200 OK
```

**ページ割り当て、並べ替え、および含める**

| 機能 | サポート |
| --- | --- |
| ページネーション | 該当しません。 |
| 並べ替え | 該当しません。 |
| 学習者は次のとおりです | この操作に対して公開または使用されていません。 |
| Admin include | 使用できません。管理コンテキストで操作を実行できません。 |

**エラーと次の手順**

| HTTP | 応答のタイトル | 条件/詳細 | トラブルシューティング |
| --- | --- | --- | --- |
| 401 | 不正アクセス | 学習者の権限と許可されたアクセスを確認します。 | [注文した手順](#error-auth) |
| 400 | 削除できませんでした。 入力を確認します。 | 削除チェックで記録された投票が見つからない場合、返信はまだ投票されていません。 | [注文した手順](#error-no-vote) |
| 400 | フィールドタイプが正しくない | サポートされていないアクション値です。 | [注文した手順](#error-query-values) |
| 400 | 不正な要求です。 Check url, params and headers /オブジェクトが存在しません | アクティブな返信または親コンテキストを利用できません。 | [注文した手順](#error-reply-access) |
| 400 | サポートされていないメディアタイプ | Acceptを修正し、JSON書き込みの場合はContent-Typeを修正します。 | [注文した手順](#error-media) |

**結果の確認**

同じ学習者コンテキストと調整を持つ`GET /replies/121101`から投票情報が返されました。 応答は残ります。これは削除操作ではありません。

**使用上の注意**

- 省略したアクションはUPに適用されます。 実際に削除を意図した方向を使用します。
- 参照のアドバタイズされたモデルにもかかわらず、コメントまたは応答のJSONリソースを期待しないでください。

<a id="errors"></a>

## エラーのトラブルシューティング

HTTPの状態、タイトル、および`source.info`が存在する場合はそれを読み取ります。 処理された要求エラーは、APIのリファレンスに示されているコンパクトなメタエラーのシェイプではなく、フラットなエラーオブジェクトを使用できます。 返される場合にのみcodeまたはerrorIdを使用します。すべてのエラーが提供するわけではありません。 成功した応答には、`meta.errors`を含めたり、解決できなかった関連データを省略したりすることもできます。 オペレーションのエラーテーブルからリンクされた番号付きプロシージャに従います。

<a id="error-auth"></a>

### 401：不正アクセス

**返された情報：**&#x200B;学習者のコンテキストまたは許可されたアクセス権が不十分であるか、アカウントまたは呼び出し元でソーシャル学習が有効になっていません。 これらはすべて、`source.info`のないタイトル`Unauthorized Access`を返すので、以下の手順を使用して区別してください。

1. 統合管理者：アプリケーションの学習者のOAuth付与と、承認に使用する地域/アカウントを確認します。 管理者コンテキストトークンではなく、学習者コンテキストトークンを取得します。
2. 開発者：認証ヘッダーが存在し、意図した学習者トークンを使用していることを確認します。 トークンをログに記録しないでください。
3. 管理者または掲示板の参加者：オブジェクトアクセスに失敗した場合は、UIでソーシャル学習の有効化、掲示板の対象者、非公開掲示板のメンバーシップ、実際のコンテンツの所有者を確認します。
4. 失敗がトークン形式または期限切れのトークンの問題である場合は、統合で認証を修正します。 作成者または掲示板のモデレーターは、トークンを修復したり、コンテンツの所有権を上書きしたりすることはできません。

<a id="error-page"></a>

### 400:ページ制限を超えました

**返された情報：** `source.info`には10を含めることができます。

1. 開発者： page[limit]を10以下の正の値に設定し、目的のページシーケンスを再開してください。
2. 順序に従っている間、同じフィルター、並べ替え、および含みを維持します。 オフセットリストをカーソルページングに切り替えないでください。
3. 管理者UIまたは作成者UIを設定しても、誤った形式のページ値が変更されることはありません。この修正は統合が所有します。

<a id="error-format"></a>

### 400：要求が正しくありません。 URL、パラメーター、ヘッダーの確認

**返された情報：**&#x200B;要求には、無効なページ値、クエリ値、ID形式、または組み合わせが含まれている可能性があります。

1. 開発者：操作テーブルで、正確なメソッド、/primeapi/v2パス、パラメーターのスペル、および許可された値を確認してください。 適切な検出エンドポイントによって返された文字列IDを使用します。
2. サポートされていないクエリパラメーターを削除し、負のページ値を修正します。 必要なパスの親とフィルターは変更しないでおきます。
3. ターゲットレコードの問題の場合は、管理者または掲示板の参加者に、ソーシャル学習の掲示板/コンテンツを確認するように依頼します。 書式設定の問題に対して、管理者または作成者のUIの修正はありません。統合でリクエストを修正する必要があります。

<a id="error-self"></a>

### 400:ユーザーの不一致

**返された情報：**&#x200B;パス変数のユーザーが現在のユーザーと一致しません

1. 開発者：同じ学習者トークンとコピー`data.id`を使用して`GET /user`を呼び出します。
2. `GET /socialProfiles/{id}/followed`でそのIDを使用します。 他のユーザーのIDや、別のアカウント/トークンから取得したIDを使用しないでください。
3. 統合管理者：アプリケーションが間違った学習者として機能している場合は、承認コンテキストを修正します。 管理者UIまたは作成者UIの役割が、自己専用ルールを上書きすることはありません。

<a id="error-object"></a>

### 400:オブジェクトが存在しません

**返された情報：**&#x200B;コードはOBJECT_DOESNT_EXISTにすることができます。`source.info`は使用できないオブジェクトまたは値を識別します。

1. 開発者：同じアカウントおよびリージョンで、そのリソースタイプの検出エンドポイントからIDを再度取得します。
2. 管理者または掲示板の参加者：対象の掲示板、コンテンツ、スキル、またはユーザーが存在し、該当するUIでアクセスできることを確認します。 スキルの場合、管理者はアクティブなスキル定義を確認します。
3. ソーシャルプロファイルの場合は、アカウントユーザーをソーシャル統計を使用するユーザーと区別します。 `GET /users`レコードごとにソーシャルプロファイルの応答が保証されていると仮定するのではなく、学習者のソーシャル学習プロファイルを確認します。
4. ユーザーを作成または削除して間違ったIDを修正しないでください。また、400または401ごとに、オブジェクトが削除された証拠として扱わないでください。

<a id="error-body"></a>

### 400:データオブジェクトがない、フィールドがない、フィールドタイプが正しくない

**返された情報：**&#x200B;応答のタイトルは、データラッパー、フィールド、または正しくない型を識別します。 一部の不正なボディで一般エラーが発生します。 入力した内容を確認します。

1. 開発者：まず、オペレーションの個別のJSONの例を使用します。 リソース書き込みはデータオブジェクトを使用し、メンバーシップ書き込みはユーザー識別子のデータ配列を使用します。
2. IDおよび指定された型にJSON文字列を使用します。 必要な属性を保持し、PATCHの本文IDをパスと一致させます。 JSONブール値はブール値フィールドにのみ使用します。isPinnedは文字列です。
3. カウンターと日付を含む応答オブジェクトを書き込み本文として貼り付けないでください。 JSON構文とContent-Typeが正しいこと。
4. 管理者UIまたは作成者UIのアクションで、形式の正しくないJSONまたはタイプの不一致を修復することはできません。統合は修正を所有します。

<a id="error-query-values"></a>

### 400：フィールドタイプが正しくありません

**返された情報：** `source.info`は、クエリパラメーターとその許可された値に名前を付けることができます。

1. 開発者：パラメータテーブルで許可された正確な値（大文字と小文字を含む）の1つを使用してください。
2. 投票の場合は、 action=UPまたはaction=DOWNを明示的に送信します。 ソーシャル統計の場合、filter.windowにallTime、7、14または30を使用します。
3. 管理者UIまたは作成者UIを設定しないと、クエリ形式のエラーが変更され、統合で修正されます。

<a id="error-ids"></a>

### 400：要求が正しくありません。 URL、パラメーター、ヘッダーの確認

**返された情報：**&#x200B;一度に渡すことができるIDの最大数は10です

1. 開発者： idクエリを、最大10個のコンマ区切りIDのリストに分割します。 正しい親の下でサポートされているリソースリストを使用します。
2. IDを返された文字列として保持し、アカウント、地域、フィルター、および権限を保持します。 含めないページを大きくすると、IDキャップが大きくなるとは仮定しないでください。
3. 管理者UIまたは作成者UIのアクションで大きすぎるクエリが変更されない。 統合では、バッチを減らす必要があります。

<a id="error-board-body"></a>

### 400：掲示板リクエストフィールド

**返された情報：**&#x200B;タイトルに無効な要求が含まれています。 URL、パラメーター、ヘッダーを確認します。フィールドの値が正しくないか、フィールドが見つかりません。 `source.info`の例：可視性の種類が認識されません。名前を空にすることはできません。ボードIDが一致しません。

1. 開発者：空でない名前および認識される可視性（PUBLIC、PRIVATE、またはRESTRICTED）を含めます。 PATCH上で、パスに一致する`data.id`を含めます。
2. 作成する場合、`data.id`を省略し、`GET /skills`のアクティブな数値スキルIDを使用して、空でないスキルリンケージリストを指定してください。
3. 管理者：ソーシャル学習設定で、選択したスキルと掲示板の作成権限を確認します。 有効な機関が取締役会管理権限を付与していません。
4. 掲示板の編集としてstate=DELETEDまたはstate=RETIREDを送信しないでください。 ドキュメントに記載されているDELETE操作を使用して削除します。作成者が所有権を上書きしたり、アクセスに失敗したりすることはできません。

<a id="error-board-create"></a>

### 400：掲示板の作成とスキルの関連付け

**返された情報：**&#x200B;例には、スキルを掲示板に関連付ける必要がある、スキルIDが無効である、利用できないスキルオブジェクトが応答しない、などが含まれます。

1. 開発者： filter.createdByに呼び出し元IDを`GET /user`から設定し、sort=-dateCreatedを指定して`GET /boards`を読み取ります。 再試行する前に、目的の作成と一致するボードを確認してください。
2. 管理者または掲示板の参加者：ソーシャル学習で最近の掲示板を確認し、意図するスキルの関連付けなしに掲示板が作成されたかどうかを確認します。
3. 開発者と管理者： `GET /skills`からアクティブなスキル定義IDを取得し、スキルリンケージを修正します。 複合スキルレベルIDは使用しないでください。
4. 対象となる掲示板が存在する場合、返されたIDを、名前、表示方法、および対象となる有効なスキルリストを含む許可されたPATCHで使用します。 盲目的に別のPOSTを送らないでください。

<a id="error-board-missing"></a>

### 400 / 401：ボードが使用できません

**返された情報：**&#x200B;アクティブな掲示板アクションで掲示板が見つかりません：<id>詳細/アクセスチェックを行うと、不正アクセスが返される可能性があります。

1. 開発者：同じアカウントおよび学習者のコンテキストで`GET /boards`から掲示板IDを再度取得します。 ショートカット IDやPOST IDは使用しないでください。
2. 管理者または掲示板の参加者：ソーシャル学習で掲示板の現在の状態と対象ユーザーを確認します。 非公開掲示板の場合は、電話の相手の実際のメンバーシップを確認します。
3. その状態と権限に適した操作を使用します。 リストのエントリが見つからないか、認証エラーだけが存在する場合、削除の証明にはなりません。
4. 作成者ロールまたは管理者コンテキストトークンでは、これらの学習者コンテキストの操作はバイパスされません。

<a id="error-members"></a>

### 400：掲示板ユーザーの識別子本文

**返された情報：**&#x200B;例には、データオブジェクトが見つからないこと、データ一覧が必要であること、および型またはIDが見つからないことが含まれます。 入力した内容を確認します。

1. 開発者： type=userおよび文字列IDを含むエントリを持つデータ配列を指定します。 掲示板リソースまたはユーザーグループの識別子を貼り付けないでください。
2. 目的のアカウントの`GET /users`または`GET /users/{id}`からユーザーIDを取得し、不足しているユーザーの種類または間違った識別子の種類を修正します。
3. 管理者または掲示板の参加者：選択した掲示板とソーシャル学習の参加者を確認します。 ユーザー追加の場合は、公開または制限されている掲示板ではなく、目的の非公開掲示板を選択します。
4. 統合はJSON形式を所有します。 管理者/作成者UIの変更で、形式の正しくないデータ配列を修復できない。

<a id="error-member-visibility"></a>

### 400:ユーザーはこの掲示板タイプに追加できません

**返された情報：**&#x200B;掲示板の表示が公開されているため、ユーザーを追加できません。または、掲示板の表示が制限されているため、ユーザーを追加できません

1. 開発者： `GET /boards/{id}`を読み、`data.attributes.visibility`を確認してください。 `POST /boards/{id}/users`はプライベートボードユーザーメンバーシップ用です。
2. 管理者または掲示板の参加者：非公開の掲示板が対象となるオーディエンスの境界であることを確認します。 単に承認なしにエラーを回避するために可視性を変更しないでください。
3. 許可されたモデレーターの追加には`POST /boards/{id}/moderators`を使用し、プライベートボードユーザーグループには管理UIワークフローを使用します。このAPIのグループメンバーシップ本文は作成しないでください。

<a id="error-delete"></a>

### 400：削除できませんでした。 入力を確認します。

**返された情報：**&#x200B;既に削除されたターゲットまたは無効な削除状態により、オブジェクト固有の見つからない詳細が生成される可能性があります。

1. 開発者：オブジェクトまたはそのサポートされる親リストを読み取ってから、削除または削除を再度試みてください。 その正確なリソースタイプに返されたIDを使用します。
2. 管理者またはコンテンツ参加者：ソーシャル学習でターゲットを確認し、現在の状態と所有権を確認します。
3. 目的のアクションが既に完了している場合は、繰り返し削除するのではなく、アプリケーションの状態を調整します。 承認に失敗した場合は、承認されたコンテンツ所有者または掲示板のワークフローを使用します。作成者が上書きすることはできません。

<a id="error-include"></a>

### 400:インクルードパスが無効です

**返された情報：**&#x200B;ネイティブ読み取りタイトル：無効な要求です。 URL、パラメーター、およびヘッダーを確認してください。`source.info`：無効なモデルパス：: `<path>`。 掲示板ユーザーの検索タイトル：モデルパスが存在しないか、モデルパスが長すぎます。 ボード`moderators`および`users`のリストは例外です。これらの2つの操作で無効な`include`が返される200には、このエラーではなく空の`data`配列が含まれます。

1. 開発者：操作のクリーン要求に戻り、createdBy、skills、parent、modelなどのリストされた関係を追加します。 データ、リレーションシップ、インクルード、属性、またはIDをインクルードパスに含めないでください。
2. ボードユーザーによる検索の場合、リクエストごとに1つのドット区切りパスを使用し、7つのセグメントを上限とします。 展開とカンマを組み合わせないでください。
3. ページ[制限]を10以下に保ち、ページの読み取り中に同じフィルター、並べ替え、およびアカウントコンテキストを保持します。
4. 管理者またはコンテンツ参加者：有効な関係が完全なオブジェクトなしで解決される場合は、UIのアクセスと基になるオブジェクトを確認します。 権限を設定しても、無効なパスは有効になりません。また、スペルミスがあるインクルードに対する管理者または作成者のUIの修正もありません。

<a id="error-post-access"></a>

### 400 / 401：投稿または親ボードが使用できません

**返された情報：**&#x200B;例には、指定されたリソースに対する投稿が見つからない、指定されたリソースに対する掲示板が見つからない、許可されていないアクセスなどがあります。

1. 開発者：同じ学習者/アカウントコンテキストで`GET /boards/{id}/posts`または`GET /posts`から投稿IDを取得します。 投稿IDを分割せずに、`relationships.parent.data`からの掲示板IDを保持します。
2. 管理者またはコンテンツ参加者：ソーシャル学習で、投稿と親掲示板を確認します。 電話の相手の現在の状態と、電話の相手の掲示板またはプライベートメンバーシップを確認します。
3. 投票、レポート、コメントの作成、コンテンツPATCHのワークフローで、アクティブな投稿を使用します。 単一の事後の詳細読み取りは、アクティブ、ドラフト、またはリタイアされたコンテンツをアクセス可能な場所に返すことができますが、削除された事後リスト操作ではありません。
4. アクセスまたはコンテンツの所有権が問題である場合は、承認された参加者のワークフローを使用します。 作成者トークンまたは管理者コンテキストトークンは、学習者コンテキストコンテンツの所有権を上書きできません。

<a id="error-content-id"></a>

### 400:コンテンツ書き込みID

**返された情報：**&#x200B;作成タイトル：無効な要求です。 リソースの作成中に、URL、パラメーター、ヘッダーを確認し、IDを入力しないでください。 PATCHタイトル：フィールドが見つからないかフィールドの値が正しくありません。リクエストのペイロードでIDが見つからないか、リクエストのペイロードでIDが一致しません。

1. 開発者：投稿、コメント、または返信を作成するときは`data.id`を省略してください。 URIに親IDを使用します。
2. PATCHするには、返されたターゲットの`data.id`をpathとbodyの両方にコピーし、必要に応じてtype=post、comment、またはreplyを保持します。
3. 親ID、別のリソースタイプ、または別のアカウントのIDを置き換えないでください。 ボディの親がパスの親と置き換わることはありません。
4. 管理者UIまたは作成者UIのアクションなしに、パス/本文IDの不一致が修正され、統合リクエストが修正されます。

<a id="error-post-state"></a>

### 400：転記ステータスまたは転記タイプ

**返された情報：**&#x200B;タイトル：無効な要求です。 URL、パラメーター、ヘッダーを確認します。 `source.info`の例：許可された状態は：:ACTIVEまたは許可されたpostTypesの詳細です。

1. 開発者：POST書き込みの状態を指定する場合はACTIVEを使用します。 postingType DEFAULT、QUESTIONまたはPOLLを使用します。
2. 削除要求としてPATCHstate=DELETEDを使用しないでください。`DELETE /posts/{id}`を使用してください。
3. ポーリングの場合は、必要なotherData JSON文字列とオプションを含めます。 通常のテキストや質問の場合は、目的のpostingTypeを明示的に使用します。
4. 管理者またはコンテンツ参加者：掲示板とキュレーション設定で、公開に関する懸念について確認します。 統合でも、無効な状態/型の値を修正する必要があります。作成者の役割が本文検証エラーを上書きすることはできません。

<a id="error-poll-body"></a>

### 400：投票オプション本文

**返された情報：** otherDataは、投稿の種類がPOLLの場合に必要です

1. 開発者： otherDataを、属性に引用符で囲まれていないJSON配列ではなく、pollオプション配列を含むJSON文字列として指定します。
2. ポーリングの作成例を使用して、そのオプション表示内で数値オプション識別子を保持します。 投稿を作成した後、それを読み返し、実際に返されたオプションを投票に使用します。
3. コンテンツの所有者は、ソーシャル学習UIで目的の質問とオプションを確認します。 管理者UIおよび作成者UIの変更のいずれも、誤って入力されたJSONペイロードを修復することはありません。

<a id="error-poll-option"></a>

### 400:オブジェクトが存在しません

**選択した返された情報：**&#x200B;オプションが見つかりません

1. 開発者： `GET /posts/{id}`、postingType=POLLおよび`attributes.otherData`でエンコードされたオプションを確認してください。
2. optionIdクエリで、その正確なポーリングに対して返されるオプションのIDを使用します。 投稿ID、投票ID、または別の投票のオプションは使用しないでください。
3. コンテンツの所有者または掲示板の参加者：意図した投票が存在し、ソーシャル学習でアクセスできることを確認します。 ターゲットが使用可能なポーリングでない場合にも同じエラーが発生する可能性があるため、オプションだけが間違っていると仮定するのではなく、投稿を再確認してください。
4. PATCHのmyPoll本文を使用して投票しないでください。 no-body pollvote操作を使用します。

<a id="error-no-vote"></a>

### 400：削除できませんでした。 入力を確認します。

**返された情報：**&#x200B;例：投稿はまだ投票されていません。コメントはまだ投票されていません。返信はまだ投票されていません。

1. 開発者：同じ学習者トークンを使用して目的のターゲットを読み取り、その学習者が記録した投票アクションを調整します。
2. 削除する投票にaction=UPまたはaction=DOWNを明示的に送信します。 返された投票状況マーカーをアクションクエリに盲目的にコピーしないでください。
3. 学習者またはコンテンツ参加者：ソーシャル学習UIで、選択したターゲットと投票方向を確認します。 別のユーザーが投票しても、この学習者が投票を削除できるとは限りません。
4. 削除の必要がない場合は、DELETEをやり直すのではなく、アプリケーションのステートを更新します。 管理者/作成者UI権限は、呼び出し側の自身の投票アクションには置き換わりません。

<a id="error-profanity"></a>

### 403: BAD_WORD_FOUND

**返された情報：**&#x200B;要求で指定された単語が無効です

1. コンテンツの所有者：送信されたテキストまたはリッチテキストを確認して、許可されない表現を置き換えてください。 意図したディスカッションのコンテキストを維持します。
2. 開発者：正しいターゲットIDとタイプを使用して、正しいコンテンツ本文を送信します。 変更されていないボディを再試行したり、別の役割によるチェックを回避したりしないでください。
3. 管理者またはコンテンツ参加者： UIワークフローで該当するソーシャル学習コンテンツポリシーを確認します。 作成者は、この辞退を上書きしたり、学習者のPATCHを通じて他のユーザーのコンテンツを編集したりすることはできません。

<a id="error-comment-access"></a>

### 400 / 401：コメントまたは親コンテキストは使用できません

**返された情報：**&#x200B;例には、指定されたCommentIdがユーザーにアクセスできない、指定されたPostIdがユーザーにアクセスできない、無効なcommentId、親オブジェクトが見つからないという詳細が含まれます。

1. 開発者： `GET /posts/{id}/comments`からコメントIDを取得し、親リンケージから投稿IDを保持します。 返信IDをコメントIDとして使用しないでください。
2. 管理者またはコンテンツ参加者：ソーシャル学習で、投稿、コメント、親掲示板を確認します。 現在の状態と対象の学習者の掲示板へのアクセス権を確認します。
3. コメントのアクションと返信の作成には、アクティブな投稿/掲示板コンテキスト内のアクティブなコメントを使用します。 コンテンツのPATCHには、コメント所有者のlearnerトークンを使用します。解答マーカーの変更には、question-post owner&#39;s learnerトークンを使用します。
4. 管理者コンテキストトークンに切り替えても、オブジェクトが見つからないか、アクセスできないエラーは修正されません。 作成者は、別の学習者のコンテンツの所有権を上書きできません。

<a id="error-answer"></a>

### 400 / 401：質問の回答マーカー

**返された情報：**&#x200B;タイトル：無効な要求です。 URL、パラメーター、ヘッダーを確認します。PostのタイプがQUESTION(400)ではなく、所有権が不十分な場合はUnauthorized Access(401)です。

1. 開発者：親の投稿をGETし、`attributes.postingType`=QUESTIONを確認します。 投稿のコメントリストからコメントIDを取得します。
2. 投稿所有者：実際の質問の投稿所有者に学習者トークンを使用します。これは、投稿の読み取りで`relationships.createdBy.data`によって識別されます。 所有者を掲示板のモデレーターや管理者に置き換えないでください。
3. 一致する`data.id`、type=comment、およびboolean isCorrectAnswerを持つコメントPATCHを送信します。 呼び出し元がコメントの所有者でない場合は、コンテンツの編集ではなく、意図した回答マーカーの変更のみを送信します。
4. 返されたコメントがisCorrectAnswerであり、返された投稿がisAnswerであることを確認します。 作成者UIの役割は、これらの所有権/タイプのチェックを上書きできません。

<a id="error-resource-data"></a>

### 400:フィールドがありません

**返された情報：**&#x200B;データフィールドがリソースで空です

1. 開発者：コメント/返信の作成に`attributes.resource`が含まれる場合は、空でないresource.data文字列と、目的の入力されたリソースフィールドを指定してください。 空のオブジェクトを添付ファイルとして送信しないでください。
2. テストアカウントと、サポートされているアップロード/コンテンツワークフローに有効なリソース値を使用してください。 ダミーのURLをライブ書き込みから除外します。
3. コンテンツの所有者または掲示板の参加者：意図した添付ファイル/コンテンツがソーシャル学習UIで利用可能であることを確認します。
4. 統合では、欠落しているデータ値を修正する必要があります。 管理者UIまたは作成者UIを変更しても、JSON本文は修復されません。

<a id="error-json-format"></a>

### 400：属性/本文に指定した形式が無効です。入力ペイロードを確認してください

**返された情報：** JSONの形式が正しくないか、本文が読み取れないか、またはフィールドの形式が正しくありません。

1. 開発者：操作の個別のJSONサンプルから開始し、引用符、コンマ、中括弧、フィールドタイプを確認します。
2. 文書化されたJSONメディアタイプを送信します。 IDは文字列として保持し、ブール値は指定された部分にのみブール値として保持し、固定値は文字列として保持します。
3. PATCH `data.id`がパスと一致し、リソースの種類が正しいことを確認してください。
4. 管理者UIまたは作成者UIの操作で、間違った形式のJSONが修正されることはありません。この修正は統合が所有します。

<a id="error-reply-access"></a>

### 400 / 401：返信または親コンテキストは使用できません

**返された情報：**&#x200B;例には、指定されたCommentIdがユーザーにアクセスできない、無効なcommentId、親オブジェクトが見つからない詳細が返信コンテキストにあります。

1. 開発者： `GET /comments/{id}/replies`から返信IDを取得します。 返信の親リンケージまたは選択した投稿のコメントリストから親コメントIDを取得します。 コメントIDを返信IDとして使用しないでください。
2. 管理者またはコンテンツ参加者：ソーシャル学習で、返信、親のコメント、投稿、掲示板を確認します。 目的の学習者のアクセス権と現在の親コンテキストを確認します。
3. 返信内容のPATCHには、返信所有者のlearnerトークンを使用します。 作成するには、使用可能な投稿/掲示板コンテキストで、アクティブな親コメントを使用します。
4. エラーメッセージでは、返信パスにCommentIdをメンションできます。正確なリソースタイプと親IDを再確認してください。 作成者と管理者コンテキストトークンは、返信所有者のチェックを上書きしません。

<a id="error-media"></a>

### 400：サポートされていないメディアタイプ

**返された情報：**&#x200B;サポートされている要求/応答メディアの種類が要求ヘッダーと一致しません。

1. 開発者：send Accept: application/vnd.api+json;charset=UTF-8を指定します。
2. JSON本文に書き込む場合は、Content-Type: application/vnd.api+json;charset=UTF-8および有効なJSONも送信してください。 ボディなしのアクションに、文書化されていないボディを追加しないでください。
3. メソッドと地域の/primeapi/v2エンドポイントを確認します。 Inspectすべてのメディアタイプの問題に406ステータスが設定されていると想定するのではなく、実際の応答を指定します。
4. 管理者UIまたは作成者UIの設定なしにリクエストヘッダーエラーを修復できます。この修正は統合が所有します。

<a id="workflows"></a>

## ワークフローとFAQ

### ログインしたソーシャルスレッドの作成

1. 目的の学習者コンテキストトークンを取得し、`GET /user`を呼び出して呼び出し元IDを確認します。
2. アプリケーションでこれらのビューが必要な場合は、学習者のソーシャルプロファイルまたはフォローリストを読みます。 このような読み取りは、すべての掲示板アクションの前提条件ではありません。
3. 明示的な状態と並べ替えを使用して、`GET /boards`のアクティブな掲示板を検出します。 書き込みアクションを提示する前に、選択した掲示板の表示と投稿を確認してください。
4. 明示的なsort=-dateCreatedおよびfilter.state=ACTIVEを使用して`GET /boards/{id}/posts`を読み取ります。 返されたPOST IDを使用します。
5. 返されたコメントIDを使用して`GET /posts/{id}/comments`、次に`GET /comments/{id}/replies`を読み取ります。 スレッド全体を保持するには、親リンケージを使用します。
6. 選択したレベルの最小限のPOST本文でコンテンツを作成します。 返されたIDを使用して、結果のオブジェクトを読み取ります。
7. コンテンツの編集、質疑応答のマーク、投票、投票の選択、お気に入り、およびレポートを、独自の権限と所有者を持つ個別の操作として保持します。

### ボードの作成と復元

1. 管理者：ソーシャル学習、掲示板の作成権限、オーディエンスの設定、アクティブなスキルを確認します。
2. 開発者： `GET /user`から発信者IDを取得し、`GET /skills`からスキル定義IDを取得します。 `POST /boards`で名前、可視性、および空でない有効なスキルリンケージを使用します。`data.id`は省略します。
3. 成功したら、返された掲示板IDを保持し、それを読み返して属性とスキルを確認します。
4. エラーまたはタイムアウトの後、POSTを繰り返す前に、呼び出し元が作成した最近の掲示板を確認します。 ボードは、意図されたスキルの関連付けなしで存在することができます。
5. 対象となる掲示板が存在する場合は、ID、名前、表示設定および修正されたPATCHリストと一致する許可されたスキルを使用します。 それを読み返して、関連付けセットを確認します。
6. 承認済みの掲示板の所有者/管理ワークフローがない場合、対象ユーザーを変更したり、作成途中の掲示板を削除したりしないでください。

### 非公開の視聴者を維持する

1. プライベートボードを選択し、学習者が対象のメンバーシップの管理を許可されていることを確認します。
2. `GET /users`または`GET /users/{id}`から個々のユーザーIDを取得します。userGroup識別子を渡さないでください。
3. データ配列を`POST /boards/{id}/users`に送信し、本文なしの204を期待します。
4. `learner:read`を使用して、`GET /boards/{id}/users`でUSERメンバーシップを確認してください。 モデレータ名簿を個別に確認します。
5. プライベートボードのユーザーグループ共有には、管理用UIワークフローを使用します。 空のメンバシップデータ配列は、存在またはアクセス許可のテストではありません。

### 質問の回答のマークとマーク解除

1. 質問の投稿を読み取り、createdByリンケージから所有後のユーザーIDを保持します。
2. その投稿のコメントを読み、返されたコメントIDを選択します。
3. isCorrectAnswer=trueまたはfalseのコメントPATCHには、質問投稿の所有者の`learner:read`と`learner:write`コンテキストを使用します。
4. 投稿所有者がコメントの所有者でない場合は、応答マーカーの変更を要求したままにします。そのコンテキストでは、他のコンテンツフィールドは編集されません。
5. コメントisCorrectAnswerと投稿isAnsweredを読み返します。 投稿の所有権を、掲示板のモデレーターや管理者のステータスで代用しないでください。

### 投票の選択を送信

1. 文字列値のotherDataオプション配列を使用してPOLL投稿を作成するか、既存のアクセス可能なポーリングを読み取ります。
2. `GET /posts/{id}`を使用し、そのポーリングに対して実際に返されたオプションを使用します。
3. 本文を含まない`POST /posts/{id}/pollvote?optionId=<actual-option-id>`と`learner:write`を送信します。
4. `learner:read`を使用して、返されたmyPoll.optionIdを読み取ります。 UP/DOWN投票は投票の選択肢とは別です。myPollはPATCHの選択肢ではありません。

### 空白のビューまたは一部のビューのトラブルシューティング

1. 統合管理者：学習者の権限、権限、アカウント領域および実際の発信者IDを確認します。
2. 開発者：リソースタイプとID検出エンドポイントを正確に確認します。掲示板、投稿、コメント、返信IDを混在させないでください。
3. 管理者または掲示板の参加者： UIでソーシャル学習の有効化、スコープ/オーディエンス、掲示板の状態、およびプライベートメンバーシップを確認します。
4. 開発者：明示的な状態、並べ替え、およびフィードカテゴリを使用します。 MyBoards/FavoriteBoardsはアクティブな掲示板ビューです。/posts board.categoryを省略するとMyBoardsブランチが選択されます。
5. Inspectリンケージと別途含まれています。 リレーションシップが見つからないか、部分的に展開されている場合は、オブジェクトが削除されたかどうかの証明にはなりません。
6. リンクされた順序付きエラー手順を使用します。 統合のリクエスト形式を修正します。作成者UIロールを使用してトークンまたはJSONエラーを修正しないでください。

### CSV に関する FAQ

**管理者トークンを使用して、これらのソーシャル学習操作を呼び出すことはできますか？**
掲示板で 46はすべて学習者コンテキスト操作です。 管理者付与は、学習者の付与のスーパーセットではありません。 管理UIの権限とアプリケーションのOAuthコンテキストは、異なるコントロールです。

**フォロー対象とフォロワーは交換できますか？**
掲示板で /followed認証されたユーザーがフォローするユーザーを一覧表示します。このユーザーは自分自身のみです。 /followsパスユーザーをフォローするユーザーを一覧表示します。 短い参照の説明の読み方が異なる場合でも、以下の説明を参考にしてください。

**100ページサイズを含めずに使用できますか？**
掲示板で これらの操作の通常の最大ページ数は10で、包含の有無は問いません。 他のAPIファミリーからページ制限を転送しないでください。

**すべてのPOSTは体を持っていますか？**
掲示板で フォロー、掲示板のお気に入り、掲示板の報告、掲示板の表示、投票の選択、および上/下の投票は身体を使わないPOST操作です。 リソースの作成、コンテンツのレポート、メンバシップ、およびPATCHの各オペレーションには、それぞれのセクションに表示される個別の本体があります。

**書き込みが成功するたびにJSONが返されますか？**
掲示板で 削除およびメンバーシップ/モデレーターの追加では、本文なしで204が返される場合があります。 投票は無体の200を返します。 コンテンツのレポートと、本文のない201の後のリターン。 お気に入りの削除も201を使用します。 操作固有のステータスを確認します。

**掲示板の名前とPATCHを非表示にすることはできますか？**
掲示板で パスに一致する、空でない名前、認識された可視性、およびボディIDを送信します。 スキルの関連付けを省略すると、現在のスキルの関連付けが保持されます。セットは、指定した有効なリストに置き換えられます。

**投稿PATCHでテキストが削除された理由**
投稿テキストを省略した場合は、空の文字列になることがあります。 現在の投稿を読み取り、別のサポートされている属性を変更する前に、目的のテキストまたはリッチテキストを送信します。

**PATCHの状態を設定してコメントや返信を削除できますか？**
掲示板で コンテンツ書き込みマッピングは、ライフサイクル編集として状態を適用しません。 正しいリソースIDと許可されたコンテキストを持つドキュメント化されたDELETEオペレーションを使用します。

**指定されたユーザーがクリーンな応答に含まれるのはなぜですか？**
メンションユーザーは自動的に追加できます。 含まれるリソースを関連リソースとして扱い、タイプとIDで一致させます。クリーンなリクエストに必ず含まれるデータがないと仮定しないでください。 userMentionsリンケージの要求だけでは、保証されたメンション/通知書き込みは確立されません。

**空の掲示板ユーザーまたはモデレーターのリストによって掲示板が検証されますか？**
掲示板で これらの名簿の読み込みは、存在しないボードを含む、一致するメンバーシップ行が見つからない場合に空の200を返します。 掲示板を個別に読み、確認します。

**はソーシャルプロファイルの結果を`GET /users?`**
いいえ。 ユーザーはソーシャル統計レコードを持っていない場合があり、ソーシャルランキングパスはUIでスコープ指定されたリーダーボードとは異なります。 ユーザー検出にはユーザーAPIを使用し、適切なソーシャル統計ビューにはソーシャルプロファイルを使用します。

**カーソルを永続的な同期チェックポイントとして保存できますか？**
掲示板で 同じリクエストコンテキストの継続としてのみ使用します。 これは永続的なチェックポイントでも、1回限りのフィードでもありません。

**予期したシンボリック名がエラーに含まれていないのはなぜですか？**
ハンドルされたエラーは、人間が判読可能なタイトルと`source.info`を提供できます。コードとerrorIdは均一には返されません。 HTTPのstatusフィールドとavailableフィールドを使用します。 オブジェクトが見つからないというエラーは400になり、アクセスの失敗は401になります。オブジェクトが見つからないというケースはすべて404と見なさないでください。

**トークン、形式が正しくない本体、または所有権の問題を修正するユーザーは誰ですか？**
統合管理者はアプリケーションの許可と承認を管理し、開発者はheaders/JSON/IDを修正します。 実際のコンテンツ所有者は、所有者のみの編集を実行します。 作成者の役割は、トークンを修復したり、所有権を上書きしたりしません。

<a id="resources"></a>

## その他のリソース

- [デベロッパーマニュアル](https://experienceleague.adobe.com/ja/docs/learning-manager/using/integration/developer-manual)
- [管理者のソーシャル学習設定とモデレート](https://experienceleague.adobe.com/ja/docs/learning-manager/using/admin/social-learning-configurations-as-an-admin)
- [ソーシャル学習学習者エクスペリエンス](https://experienceleague.adobe.com/ja/docs/learning-manager/using/learner/social-learning-web-user)
- [アカウント領域APIの参照を選択](#api-reference)
