---
title: Adobe Learning Manager Managed Office API – デベロッパーガイド
description: ストアフィールドの設定、管理下のオフィスの検出、マネージャーとオフィスの割り当ての管理を行います。
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: managed office
document_version: v3
endpoint_count: 6
http_methods:
  - GET
  - POST
  - DELETE
source-git-commit: d532865971673541bf5dc2d36bc0307bd01e1f9b
workflow-type: tm+mt
source-wordcount: '9040'
ht-degree: 1%
---

# Adobe Learning Manager Managed Office API

**地域の要求URL:**&#x200B;このガイドの要求例では、米国の地域を使用しています。 アカウントの地域を確認し、対応する地域のリクエストURLを使用します。 これらの例は米国の地域アカウントでテストされており、他の地域で個別にテストされたわけではありません。

**このガイドのすべての操作に適用される回答と制限**

- **エラーの形式。** APIエラー応答には、HTTPステータス、英語の`title`、および詳細を含む`source.info`メッセージが含まれます。 「オブジェクトが存在しません」というエラーの場合にのみ、`code`フィールドが返されます。 状態と`title`で一致します。
- **予期しないエラーです。** 予期しないサーバー側エラーが発生すると、タイトル`Generic Error. Check your input.`のHTTP 400が返されます
- **アクセストークンが拒否されました。** 無効、期限切れ、またはスコープが不十分なアクセストークンを持つ要求は、APIに到達する前に、HTTP 401およびタイトル`Execution Error`を持つ認証サービスによって拒否されます。
- **要求が多すぎます。** APIリファレンスに示されているリクエストレートは情報ラベルです。 強制レートはAdobe Learning Managerによって設定され、アカウント、アプリケーション、ユーザーによって異なる場合があります。 独自のレートを持たないオペレーションは、各ユーザーとHTTPメソッドに対して1つのリクエスト予算を共有できます。 制限を超える要求は、上記のエラー形式に従わないHTTP 429および本文`{"message":"429 Too many requests"}`で拒否されます。 応答には、`Retry-After` （待機する秒数）、`x-rate-limit` （設定された速度）、および`x-burst` （設定されたバースト）が含まれます。 `Retry-After`を待ってから、同時実行性を低くして、より低速で再試行してください。

Adobe Learning Managerのワークフローで、オフィスと店舗の管理を連携します。 管理されたOffice APIを使用して、アカウントのストアフィールドを構成し、オフィスとそのユーザーの一覧を表示し、ユーザーのオフィス管理の割り当てを追加または削除します。

このガイドは、6つの操作、管理者の権限、リクエストの形式、回答、ページ割り当て、トラブルシューティングについて説明しています。 これらの操作は、学習者のコンテキストでは実行できません。 サポートしているユーザーAPIの読み取りは、IDの検出や変更の確認に役立つ場所で個別に識別されます。

**開始する前に、**&#x200B;必要なOAuth権限を付与してアプリケーションを登録してください。 設定および割り当ての変更にテストアカウントを使用します。 オフィスの割り当てによって、ターゲットユーザーのマネージャーの役割を変更できます。変更を行うたびに、変更後のオフィスと役割を確認してください。

[アカウント地域のAPI参照を開きます](#authentication-and-regions)。

## 目次

1. [スコープとリソース](#scope-and-resources)
2. [クイックリファレンスとアクセス権](#quick-reference-and-permissions)
3. [管理者と統合の設定](#administrator-and-integration-setup)
4. [認証と地域](#authentication-and-regions)
5. [要求とページ割り付けの規則](#request-and-pagination-conventions)
6. [リソースフィールドと識別子](#resource-fields-and-identifiers)
7. [含める情報と関連情報](#include-and-related-information)
8. [エンドポイント1: GET /managedOffices](#endpoint-1)
9. [エンドポイント2: POST /managedOffices/configuration](#endpoint-2)
10. [エンドポイント3: GET /managedOffices/{id}/users](#endpoint-3)
11. [エンドポイント4: GET /users/{id}/managedOffices](#endpoint-4)
12. [エンドポイント5: POST /users/{id}/managedOffices](#endpoint-5)
13. [エンドポイント6: DELETE /users/{id}/managedOffices](#endpoint-6)
14. [エラーのトラブルシューティング](#troubleshoot-errors)
15. [共通ワークフローの作成](#build-common-workflows)
16. [よくある質問](#frequently-asked-questions)
17. [その他のリソース](#additional-resources)

## スコープとリソース

`managed office`タグは、アカウントユーザーによって管理されるオフィスまたは店舗の操作をグループ化します。 これは、登録、コンテンツ、または一般的なユーザー管理APIではありません。

| 用語 | 意味 | 重要な区別 |
| --- | --- | --- |
| 管理事務所 | アカウントの構成済みストアフィールドに関連付けられているオフィスまたはストア | パブリックリソースの種類は`managedOffice`です。 返された完全なIDを保持します。 |
| ストアフィールド | オフィス/店舗管理用に選択されたアクティブフィールド | フィールド名は文字列であり、Office IDではありません。 フィールドを設定しても、指定したオフィスは作成されません。 |
| Officeユーザー | オフィスに関連付けられているユーザー | これらのユーザーを一覧表示しても、マネージャーの割り当てやオフィス間でのユーザーの移動は行われません。 |
| Officeマネージャー | オフィスの管理に割り当てられた内部ユーザー | この割り当ては、ユーザーのプロファイルに対する直接マネージャー関係とは異なります。 |
| 直属マネージャー | ユーザーAPI応答で`relationships.manager.data`によって識別されるユーザー | この関係は、すべてのオフィス管理者をリストしているわけではありません。 |
| OAuth付与 | `admin:read`や`admin:write`などのアプリケーション権限 | 付与はアカウントの役割ではありません。 参照でロールを選択しても、トークンに権限は付与されません。 |

### 公共事業の範囲

このファミリは、オフィスの検出、オフィスユーザーの検出、ストアフィールドの構成、および個々のマネージャとオフィスの割り当ての変更をサポートします。 オフィス名の変更、個々のオフィスの作成または削除、1つのオフィスの詳細GET、PATCH処理、一括割り当て処理は公開しません。

割り当てDELETEを使用すると、ユーザーとオフィスの間のリレーションシップが解除されます。 ユーザーの削除、オフィスの削除、オフィスメンバーの削除、ストアフィールド設定のクリアは行いません。

## クイックリファレンスとアクセス権

すべてのパスは、所属する地域のホストに続いて`/primeapi/v2`を基準としています。 パス名とクエリ名では大文字と小文字が区別されます。 トークンの有効な役割と特定の操作に対するOAuth権限を選択します。管理者アクセスは、ALM APIファミリー全体の学習者アクセスの一般的なスーパーセットではありません。

| # | 方法とパス | 目的 | 学習者のコンテキスト | 管理コンテキスト | 成功応答 |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /managedOffices` | アカウントの管理するオフィスの一覧 | 非対応 | `admin:read` | 200: `data`個の管理オフィス |
| 2 | `POST /managedOffices/configuration` | アカウントのストアフィールドを設定 | 非対応 | `admin:write` | 204、応答本文なし |
| 3 | `GET /managedOffices/{id}/users` | オフィスに関連付けられているユーザーの一覧表示 | 非対応 | `admin:read` | 200; `data`ユーザーの配列 |
| 4 | `GET /users/{id}/managedOffices` | ユーザーのオフィス管理の割り当てを一覧表示する | 非対応 | `admin:read` | 200: `data`個の管理オフィス |
| 5 | `POST /users/{id}/managedOffices` | 既存のオフィスをユーザーに割り当てる | 非対応 | `admin:write` | 201、応答本文なし |
| 6 | `DELETE /users/{id}/managedOffices` | オフィス管理の割り当てを1つ削除 | 非対応 | `admin:write` | 204、応答本文なし |

学習者トークンは、学習者自身のIDを置き換えることによってこれらのパスを使用することはできません。 マネージャーの役割を保持しても、それ自体で必要な管理API付与は提供されません。

**レート：** API参照は、これら6つの操作に対する操作固有の数値管理率をリストしていません。 これを無制限アクセスと解釈しないでください。 レートに関連する応答ヘッダーを確認し、指定された場合は`Retry-After`を許可し、適切な調整または一時的なエラーに対して制限された再試行を使用します。 [レート制限と一時的なエラー](#rate-limiting-and-transient-failures)を参照してください。

## 管理者と統合の設定

### 明確な所有権を割り当てる

| 所有者 | 設定または確認 | APIへの影響 |
| --- | --- | --- |
| 統合管理者 | **Applications**&#x200B;でOAuthアプリケーションを登録し、必要な管理者の読み取り/書き込みアクセス許可を付与します | アプリケーションは、トークンとアカウントに対して許可された操作のみを呼び出すことができます。 |
| 管理者 | **ユーザー/アクティブフィールド**、ストアフィールド名、およびその単一値または複数値の設定を確認します | 構成では、互換性のあるフィールドと値のモードを使用する必要があります。 |
| 管理者 | ストアフィールドの値と、それらの値に関連付けられているユーザーを確認します | IDを取得してマネージャーを割り当てるには、事前にオフィスが存在している必要があります。 |
| 管理者 | **ユーザー/内部**&#x200B;で、アカウント、状態、役割などのターゲットを確認してください | 割り当てには、同じアカウントに削除されていない内部ユーザーが必要です。 |
| 管理者と統合所有者 | ストアの値とユーザーデータを所有するUI、CSV読み込み、またはコネクターを指定します | 後で読み込むと、アプリケーションで読み込んだデータに影響する可能性があります。 その所有者と変更を調整します。 |
| 作成者 | Managed Officeの設定または権限の上書きなし | コンテンツオーサリング権限では、これらの操作は許可されません。 |

文書化されたUI手順については、[アクティブフィールド](https://experienceleague.adobe.com/ja/docs/learning-manager/using/admin/user-management/active-fields)および[Adobe Learning Managerにユーザーを追加](https://experienceleague.adobe.com/ja/docs/learning-manager/using/admin/user-management/add-users-user-groups)を参照してください。

### 管理を有効にする前に、ストアフィールドを計画します

1. 目的のアクティブフィールド名と、ユーザーが1つ以上のストア値を保持する必要があるかどうかを管理者に確認します。
2. **ユーザー/アクティブフィールド**&#x200B;で、既存のフィールドとその&#x200B;**グループ化可能**&#x200B;設定および&#x200B;**複数値**&#x200B;設定を確認します。 **値の表示**&#x200B;を使用して、サポートされているUIワークフローを通じて承認済みの値を確認または維持します。
3. アカウントで既に別のストアフィールドを使用しているかどうかを確認します。 設定操作では、選択したフィールドが有効になります。既存の設定済みフィールドを別の名前で置き換えることはできません。
4. フィールドが既に存在する場合は、同じ単一値モードまたは複数値モードを使用します。 この操作をフィールドタイプの変換として使用しないでください。
5. Officeの値とメンバーシップをAdministratorおよび所有者のインポートまたはコネクターと調整します。 値が確立されたら、`GET /managedOffices`で実際のオフィスを検出します。

設定では、内部ユーザーのアクティブフィールドを使用します。 これにより、社外ユーザーがOffice Managerの割り当ての対象にはなりません。 アクティブな内部テストユーザーを初期テストに使用しますが、APIの適格ルールは明確に維持します。ターゲットは削除せずに内部である必要があります。

### 役割の変更について

オフィスを割り当てると、ターゲットユーザーがまだマネージャの役割を持っていない場合はマネージャの役割が付与され、ALMは新しいマネージャ通知をキューに入れ、変更がコミットされた後に送信されます。 割り当てを削除すると、ユーザーが他のオフィスを管理しておらず、アクティブなレポートグループがない場合にのみ、その役割が削除されます。 Office割り当ての読み取り後に`GET /users/{id}`を使用してロールを個別に確認してください。

学習者プロファイルに対する`relationships.manager`は、いずれのアクションでも変更されません。 オフィス管理と直接レポートは異なる関係です。

## 認証と地域

アカウントに割り当てられた地域ホストを使用して、承認とAPI要求を行います。 不明な場合は、管理者に地域の確認を依頼してください。 以下の地域リンクは、API参照のエントリポイントであり、アカウントのトークンを別の地域に送信する理由ではありません。

| アカウント領域 | Swagger APIリファレンス | APIホスト |
| --- | --- | --- |
| 米国 | [US API参照を開く](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| EU | [EU API参照を開く](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [APAC API参照を開く](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| フランス | [フランスAPI参照を開く](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

米国の役割の定義は、[Admin Swagger JSON](https://learningmanager.adobe.com/docs/primeapi/v2/swagger.json?role=ROLE_ADMIN)および[Learner Swagger JSON](https://learningmanager.adobe.com/docs/primeapi/v2/swagger.json?role=ROLE_LEARNER)としても使用できます。

### Swagger APIリファレンスのテスト

1. アカウントの地域の参照を開きます。 **役割の選択**&#x200B;で、管理されているOffice操作の場合は&#x200B;**管理者**&#x200B;を選択します。 **学習者**&#x200B;を選択しても、これらの操作は有効になりません。
2. **[認証]**&#x200B;を選択し、目的のテストアカウントの認証を使用します。 ロールセレクターは、既存のトークンの権限ではなく、表示される参照を変更します。
3. **管理対象のオフィス**&#x200B;を展開し、操作を選択します。 サンプルパスID、Office ID、フィールド名を、テストアカウントの値に置き換えます。
4. 構成の場合は、クエリパラメーターを入力し、**本文なし**&#x200B;を送信します。 割り当てのPOSTまたはDELETEについては、endpointセクションに表示される個別のフラットJSON本文を入力してください。
5. 「**Try it Out!**」を選択します。 Inspect **URLを要求**&#x200B;して、地域のホスト、パス、エンコードされたクエリ値を確認してください。 生成された&#x200B;**Curl**&#x200B;値はリクエストを表しています。認証マテリアルを共有せずに、予期しないパラメーターがないかどうかを確認してください。
6. 応答のステータスと本文をInspectします。 このファミリで201または204の書き込み応答が成功しても、リソース本体はありません。 エンドポイントの読み取り戻し手順に従って、意図した結果を確認します。

**重要：**&#x200B;お試しください。 実際のリクエストを送信します。 設定、割り当て、および削除にテストアカウントを使用します。 要求や応答を共有する前に、トークン、個人データ、および機密性の高い応答フィールドを墨消しします。

### 要求ヘッダー

読み取りの場合：

```http
Accept: application/vnd.api+json;charset=UTF-8
Authorization: Bearer <access-token>
```

割り当てのPOSTとDELETEの場合は、次も送信します。

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

トークンを信頼できるバックエンドに保持し、ワークフローに必要な権限のみを付与します。 Officeメンバーの結果には、電子メールアドレス、プロファイルフィールド、マネージャーの関係などの個人データを含めることができます。 保持、応答の共有、およびログの記録を、承認された用途に制限します。

## 要求とページ割り付けの規則

### リクエストの本文と返信図形

| 操作 | リクエストの本文 | 応答シェイプ |
| --- | --- | --- |
| 3つのGETオペレーション | ボディなし | `data`配列のJSON |
| `POST /managedOffices/configuration` | 本文なし、クエリパラメーターのみ | ボディなしの204 |
| `POST /users/{id}/managedOffices` | トップレベルに`id`と`type`を持つフラットJSON | ボディなしの201 |
| `DELETE /users/{id}/managedOffices` | 同じフラットなJSONシェイプ | ボディなしの204 |

2つの割り当て本体に`data`ラッパーを適用しないでください。 `attributes`を含むマネージオフィス応答オブジェクト全体を割り当て要求に貼り付けないでください。 本文は既存のオフィスを選択します。これはオフィスの更新ではありません。

**API参照メモ：**&#x200B;この参照では、3つの書き込み操作の200を一覧表示し、割り当ておよび削除に対するリソース応答を説明します。 このガイドに記載されているステータスコードおよび空のボディ処理を使用してください。 この参照では、必要に応じて`isMultiValued`もマークされます。省略された値は`true`として適用されます。 明示的に指定して、設定の意図を明確にします。

### ページサイズとIDバッチ

| 設定 | このファミリーで使用 |
| --- | --- |
| `page[offset]` | デフォルトは0です。 負でない整数オフセットを使用してください。 |
| `page[limit]` | デフォルトは10です。 `include`を使用しないクリーンリスト要求には、1 ～ 100の正の値を使用してください。 |
| ページサイズをゼロ | 受け入れましたが、スキャンを進めないため避けます。 |
| `ids` | 2つのOfficeリストにのみ公開されます。 最大10個のコンマ区切りの完全なOffice IDを渡します。 IDの繰り返しは制限にカウントされます。 |
| `include` | これらの操作では公開されません。 宣言されていない空でない値は、ページサイズの検証制限を10に縮小しますが、サポートされる拡張は確立しません。 |
| `page[cursor]` | このファミリの公開されたページ割り当てパラメータではありません。 |

参照のページの説明には、最大10と記載されています。 100ページを超えるサイズのクリーンページを使用できます。 ワークフローでより大きなページが必要な場合を除き、10から開始します。 ページが大きくなっても、10 IDのバッチ制限は発生しません。

ページ番号を付けた書き出しではなく、小さな参照に`ids`を使用します。 `ids`を使用する場合は、`page[offset]`と`page[limit]`の設定を解除したままにします。 これらのパラメーターを組み合わせる際に、同じページング動作に依存しないでください。

### 継続と順序

以下のエンドポイント固有のページング手順を使用します。 Officeリストは、フィルター処理されていない完全なページでオフセットベースの`links.next`を返すことができます。 明示的ID検索では、通常の継続リンクは提供されません。

office-member操作の場合、明示的に`page[offset]`を進めます。ページがいっぱいの場合でも、最初の応答では`links.next`を省略できます。 その応答で次のリンクが見つからない場合は、完了信号ではありません。

IDを数値としてソートしないと仮定しないでください。 繰り返し可能なオフィス一覧スキャン用に`sort=id`を保持し、ユーザーごとの降順のオフィスページを信頼性の高いグローバル降順スキャンとして使用しないでください。 Officeメンバーの読み取りでは、並べ替えパラメーターは公開されません。 ペア`(type, id)`による重複を削除し、スキャン中のメンバーシップの変更を考慮します。

サポートしているAPIから返された継続の値は、永続的な同期チェックポイントではありません。 後で同期するために新しいスキャンを開始し、各スキャン中にアカウントと要求の設定の一貫性を維持し、繰り返されるリンクやオフセットの進行を防ぎます。 これらのリスト操作は、削除フィードでも安定したスナップショットでもありません。

### やり直す前に変更を確認する

割り当てPOSTとDELETEは非同期で処理されます。 応答が送信される前に検証チェックのみが実行されます。 以降の処理で失敗しても呼び出し元には返されないため、201または204は変更が適用されたことを証明しません。 要求の後に`GET /users/{id}/managedOffices`を読み取り、マネージャーの役割がワークフローに重要な場合は`GET /users/{id}`を読み取ります。

一括実行では、マネージャーの役割を確認する必要がある場合にのみ、`GET /users/{id}/managedOffices`で各書き込みを確認し、`GET /users/{id}`を読み取ります。 呼び出しが少なくなると、HTTP 429応答の可能性が低くなります。

タイムアウトまたは予期しない応答の後、書き込みを繰り返す前に現在のリレーションシップを確認してください。 割り当てが存在した後でPOSTを繰り返すと、`User already manages the office`を返すことができます。 削除後にDELETEを繰り返すと、`User does not manage the office`が返される可能性があります。 また、無期限に再試行する理由にもなりません。

## リソースフィールドと識別子

例えば、ダミーのID、名前、電子メールアドレスを使用します。 それらをアカウントに返された値に置き換えます。 省略形の応答例は、すべてのフィールドや保証されたライブ結果ではなく、構造を示しています。

### 管理事務所

| JSONキー | タイプ | 意味 |
| --- | --- | --- |
| `data[index].id` | 文字列 | 完全なOffice ID （`managedOffice:41001`など） |
| `data[index].type` | 文字列 | `managedOffice` |
| `data[index].attributes.name` | 文字列 | オフィス/店舗の名前 |

マネージドオフィスリソースには公開された関係がありません。 その名前は、割り当て操作への入力ではありません。

### メンバー操作によって返されるユーザー・フィールド

メンバー操作は`user`個のリソースを返します。 読み取り専用フィールドが実際に存在し、省略またはNullフィールドを処理します。 読み取り可能なユーザーフィールドは、管理対象オフィスの操作では自動的には書き込まれません。

| `data[index]`の下のJSONキー | タイプ | 意味 |
| --- | --- | --- |
| `id` | 文字列 | ALMユーザーID |
| `type` | 文字列 | `user` |
| `attributes.name` | 文字列 | 表示名 |
| `attributes.email` | 文字列 | 電子メールアドレス、個人情報 |
| `attributes.userUniqueId` | 文字列 | パスのユーザーIDではなく、お客様が定義したユーザー識別子 |
| `attributes.binUserId` | 文字列 | バイナリ形式のユーザー識別子です。パスIDの代わりにはなりません。 |
| `attributes.userType` | 文字列 | 社内または社外ユーザーの分類 |
| `attributes.state` | 文字列 | 現在のユーザーの状態。オフィスメンバーシップから推測しないでください |
| `attributes.profile` | 文字列 | 社外プロファイルIDではなく、ジョブプロファイルまたは職務権限 |
| `attributes.roles` | 文字列配列 | ユーザーのアカウントロール |
| `attributes.fields` | Object | アクティブフィールドの名前と値。値は文字列または配列です。 |
| `attributes.metadata` | Object | 追加のユーザーメタデータ |
| `attributes.bio` | 文字列 | ユーザーの経歴 |
| `attributes.avatarUrl` | 文字列 | アバターの場所 |
| `attributes.uiLocale` | 文字列 | 優先するインターフェイスのロケール |
| `attributes.contentLocale` | 文字列 | 優先するコンテンツのロケール |
| `attributes.timeZoneCode` | 文字列 | 登録されたタイムゾーンコード |
| `attributes.lastLoginDate` | 文字列 | 返された最終ログイン日 |
| `attributes.enrollOnClick` | ブーリアン | ユーザー起動/登録の環境設定 |
| `attributes.preferredResolution` | 文字列 | ユーザー解決の環境設定 |
| `attributes.gamificationEnabled` | ブーリアン | ユーザーのゲーミフィケーション設定 |
| `attributes.pointsEarned` | 整数 | 返された場合の獲得ポイント |
| `attributes.pointsRedeemed` | 整数 | 返されたポイントの引き換え |
| `relationships.account.data` | リソース識別子 | `type=account`とIDとのアカウントのリンク |
| `relationships.manager.data` | リソース識別子 | `type=user`とIDとの直接マネージャーのリンケージ |

`attributes.fields`は通常のフィールドデータであり、展開するリレーションシップではありません。 アカウントリンクとダイレクトマネージャーリンクには、オフィス管理の割り当ては表示されません。

### 各IDの取得先

| IDまたは値 | 見つける | 使い方 |
| --- | --- | --- |
| マネージドオフィスID | `GET /managedOffices`または`GET /users/{id}/managedOffices`、`data[index].id` | Officeユーザーパス、officeリスト`ids`フィルター、割り当て/削除本文 |
| ターゲットマネージャーのユーザーID | `GET /users`、`data[index].id`、`GET /users/{id}`で確認 | オフィスのGET、POST、DELETE・パスの管理 |
| OfficeメンバーのユーザーID | `GET /managedOffices/{id}/users`、`data[index].id` | 承認されたサポート`GET /users/{id}` |
| 直接管理者のユーザーID | 承認されたユーザー応答の`relationships.manager.data.id` | サポートユーザーの詳細情報の読み取り（権限に依存） |
| 現在の発信者のユーザーID | `GET /user`、`data.id` | 発信者ID。意図した割り当てターゲットとは自動的には異なります。 |
| アカウント ID | `GET /account`、`data.id`、またはユーザー`relationships.account.data.id` | アカウントの確認。これら6つの操作には、アカウントIDパラメーターは使用されません。 |
| ストアフィールド名 | 管理者の&#x200B;**ユーザー>アクティブフィールド**&#x200B;の構成 | IDパラメーターではなく`storeAttributeName`クエリパラメーター |

`GET /users`、`GET /users/{id}`、`GET /user`および`GET /account`をサポートする場合、管理ワークフローで`admin:read`を使用します。 個別に文書化された学習者の読み取りは、`learner:read`を使用し、独自の表示ルールを保持します。

コース、学習パス、資格認定、モジュール、登録、社外プロファイルIDは、このマネージドオフィスファミリーには入力されません。 Office IDやユーザーIDと置き換えないでください。

## 含める情報と関連情報

### オペレーションとロールによるサポート

`include`を公開するManaged Office操作はありません。 参照に表示されているモデルのみに基づいてインクルードを追加しないでください。 公開されたパラメーターがないからといって、宣言されていない値がすべて同じ拒否を生成するわけではありません。

| 操作 | 学習者にはサポートが含まれます | 管理者インクルードのサポート | サポートされる次のステップ |
| --- | --- | --- | --- |
| `GET /managedOffices` | 操作を実行できません | 未公開 | 返されたoffice属性を読み取ります。メンバーにはoffice-userエンドポイントを使用します。 |
| `POST /managedOffices/configuration` | 操作を実行できません | 公開されていません。応答が空です | 管理UIのフィールドを確認し、オフィスリストを読みます。 |
| `GET /managedOffices/{id}/users` | 操作を実行できません | 未公開 | サポートユーザーAPIを介して、選択したユーザーの詳細を読み取ります。 |
| `GET /users/{id}/managedOffices` | 操作を実行できません | 未公開 | Office属性を読み取るか、Officeのユーザーを個別に取得します。 |
| `POST /users/{id}/managedOffices` | 操作を実行できません | 公開されていません。応答が空です | ユーザーの管理オフィスとユーザーロールを読み返します。 |
| `DELETE /users/{id}/managedOffices` | 操作を実行できません | 公開されていません。応答が空です | ユーザーの管理オフィスとユーザーロールを読み返します。 |

これら6つの操作に対して、サポートされている深度の組み込みの設定または文書に対する複数のOfficeリレーションシップはありません。 `include=users`、`include=managedOffices`、または汎用`model`リレーションシップを作成しないでください。

### まずは家族にクリーンな電話を掛ける

```http
GET https://learningmanager.adobe.com/primeapi/v2/managedOffices?page[offset]=0&page[limit]=10
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/managedOffices?page[offset]=0&page[limit]=10"
  },
  "data": [
    {
      "id": "managedOffice:41001",
      "type": "managedOffice",
      "attributes": {
        "name": "Office East"
      }
    }
  ]
}
```

`data[index].id`、`data[index].type`、および`data[index].attributes.name`を読み取ります。 このリソースには、マネージャー、ユーザー、または学習目標の関係がありません。 ユーザーを取得するには、検出した実際のoffice IDを使用して別の`GET /managedOffices/managedOffice:41001/users`を送信してください。

### サポートエンドポイントを介したユーザーの強化

`GET /users/{id}`はサポートされているユーザーAPI操作であり、6つのManaged Office操作の1つではありません。 学習者と管理者の両方の読み取り用に`include`を公開します。 次のチュートリアルでは、許可された`admin:read`アクセスを使用しています。 学習者アクセスはユーザーAPIの表示ルールの影響を受けるため、マネージドオフィス呼び出しは承認されません。

最初に、`GET /users`またはofficeメンバーの応答を使用してユーザーIDを検出します。 次の情報を含めずに、ユーザーの詳細情報を読みます。

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213
```

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee"
    },
    "relationships": {
      "manager": {
        "data": {
          "type": "user",
          "id": "48001"
        }
      },
      "account": {
        "data": {
          "type": "account",
          "id": "1010"
        }
      }
    }
  }
}
```

リンケージは、関連するリソースを識別します。リンケージのコンテンツ全体ではありません。 1つの公開された関係から始めます。

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager
```

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee"
    },
    "relationships": {
      "manager": {
        "data": {
          "type": "user",
          "id": "48001"
        }
      }
    }
  },
  "included": [
    {
      "id": "48001",
      "type": "user",
      "attributes": {
        "name": "Casey Chen"
      }
    }
  ]
}
```

`data.relationships.manager.data`を`included`のエントリに`type=user`と`id=48001`の両方で一致させます。 一致したオブジェクトの`attributes.name`を読み取ります。位置によって最初に含まれるエントリを使用しないでください。

兄弟リレーションシップを要求するには、`account`を追加します。 マネージャー関係を続行するには、`manager.manager`を追加します：

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager,account
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager,account,manager.manager
```

関係が存在する場合、ネストされたリクエストに対する省略応答は次のようになります。

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee"
    },
    "relationships": {
      "manager": {
        "data": {
          "type": "user",
          "id": "48001"
        }
      },
      "account": {
        "data": {
          "type": "account",
          "id": "1010"
        }
      }
    }
  },
  "included": [
    {
      "id": "1010",
      "type": "account"
    },
    {
      "id": "48001",
      "type": "user",
      "attributes": {
        "name": "Casey Chen"
      },
      "relationships": {
        "manager": {
          "data": {
            "type": "user",
            "id": "47001"
          }
        }
      }
    },
    {
      "id": "47001",
      "type": "user",
      "attributes": {
        "name": "Morgan Rivera"
      }
    }
  ]
}
```

2つの完全なマネージャーオブジェクトは、フラットな最上位の`included`アレイに残ります。 アカウントエントリは、ここでIDに短縮されます。 2番目のマネージャーのIDは、マネージOffice IDではなく、最初に一致したマネージャーの`relationships.manager.data.id`から取得されます。

### 正確なキーとリレーションシップの種類の読み取り

| 質問 | JSONキーまたはルール |
| --- | --- |
| プライマリリストレコードはどこにありますか？ | `data[index]` |
| 主要なユーザー詳細レコードはどこにありますか？ | `data` |
| 普通の価値はどこにあるのか。 | 選択したリソース上の`attributes` |
| リレーションシップリンケージはどこにありますか？ | `relationships.<name>.data` |
| 拡張リソースはどこにありますか？ | トップレベル`included[index]` |
| リンケージを解決するにはどうすればよいですか？ | `type`と`id`の両方に一致します。IDのみを使用したり、配列の位置を指定したりすることはできません。 |
| に含まれるドットの意味は何ですか？ | `manager.manager`など、次のリレーションシップに従います。 |
| コンマとは何ですか？ | `manager,account`など、別のパスを要求してください。 |
| これらの関係は多形ですか？ | 掲示板で ユーザー`manager`は`user`を指し、`account`は`account`を指しています。 一般的な`model`図形を導入しないでください。 |

リレーションシップ名を使用します。応答コンテナキーや属性は使用しません。 `data.relationships.manager`、`included.manager`および`manager.attributes.name`にはパスが含まれていません。

省略されたリレーションシップは、関連するレコードが存在しないユニバーサルステートメントではありません。 含まれているオブジェクトが一致しない現在のリンケージは未解決です。その属性を生成しないでください。 null、省略、または制限されたデータを考慮します。 サポートされているユーザーAPI拡張では、個人のマネージャーチェーンを開示したり、このファミリーを学習者APIに変換したりする権限は付与されません。

## エンドポイント1

**GET/managedOffices**

### 目的とアクセス

`GET /managedOffices`には、アカウントの構成済みストアフィールドの管理オフィスが一覧表示されます。 これを使用して、officeユーザーを読み取ったり、マネージャーを割り当てる前にoffice IDを検出できます。

| アイテム | 要件または行動 |
| --- | --- |
| 学習者の利用可能性 | 非対応 |
| 管理者の利用対象 | `admin:read`でサポート |
| 割合 | 操作に固有の数値管理率が表示されていません。名誉に関する監視の調整と`Retry-After`。 |
| リクエストの本文 | ボディなし |
| 成功 | `managedOffice`リソースの`data`配列を持つ200 |
| 含める | 公開されていません。オフィス管理の関係はありません |

### パラメーター

| パラメーター | 場所 | 必須 | デフォルト | 許可された値と使用 |
| --- | --- | --- | --- | --- |
| `page[offset]` | クエリ | 不可 | 0 | フィルター処理されていないページに対する負でない整数 |
| `page[limit]` | クエリ | 不可 | 10 | `include`を使用せずに1 ～ 100を使用します。0を使用しないでください。 |
| `sort` | クエリ | 不可 | `id` | `id`または`-id`。数値IDの順序を想定しないでください。 |
| `ids` | クエリ | 不可 | 設定されていません | 以前のofficeリストの応答から最大10個のコンマ区切りのoffice ID |

`include`と`page[cursor]`は公開されたパラメーターではありません。 関連するユーザー情報に対して個別の要求を使用します。

### 要求と応答のクリーン

```http
GET https://learningmanager.adobe.com/primeapi/v2/managedOffices?page[offset]=0&page[limit]=10&sort=id
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/managedOffices?page[offset]=0&page[limit]=10&sort=id"
  },
  "data": [
    {
      "id": "managedOffice:41001",
      "type": "managedOffice",
      "attributes": {
        "name": "Office East"
      }
    },
    {
      "id": "managedOffice:41002",
      "type": "managedOffice",
      "attributes": {
        "name": "Office West"
      }
    }
  ]
}
```

`data[index].id`を正確に返された状態で格納します。 `attributes.name`からIDを取得しないでください。

既に検出されたIDを使用した小さな検索：

```http
GET https://learningmanager.adobe.com/primeapi/v2/managedOffices?ids=managedOffice:41001,managedOffice:41002
```

この参照のページ割り当てパラメーターを未設定のままにします。 有効なオフィスに一致しない整形式のIDは、結果から除外できます。空の200リストは、404スタイルの存在チェックではありません。

### ページ設定、並べ替えおよび警告

オフセット0から始めます。 フィルター処理されていないリストの場合、返されたらオフセットベースの`links.next`に従います。それ以外の場合は、応答が別のページを呼び出すときに、要求されたページサイズだけ前に進みます。 スキャン中にリストが変更された場合は、終了ガードを使用して繰り返しレコードをチェックします。

スキャン全体で`sort=id`を保持します。 並べ替えは、オフィス名、推奨事項、またはビジネスシーケンスではなく、IDに基づいて行われます。 Officeの読み取り間で同一の数値順序に依存しないでください。 明示的ID検索は、連続シーケンスではありません。

リストが空の場合は、そのフィルターに一致するオフィスがないか、ストア構成が利用できないことを意味します。 管理者に、**ユーザー/アクティブフィールド**&#x200B;のチェック、承認されたストアの値、および設定されたストアフィールドワークフローを確認してもらいます。 すべてのオフィスデータが削除されたと推測しないでください。

### エラー

| 失敗 | HTTPステータス | トラブルシューティング |
| --- | --- | --- |
| 形式の正しくないoffice-IDフィルター | 400 | [Office IDが無効です](#invalid-office-ids) |
| 10を超えるIDが提供されています | 400 | [IDが多すぎます](#too-many-ids) |
| 無効またはサイズ超過のページ値 | 400 | [ページの値](#page-values) |
| サポートされていないソート値 | 400 | [並べ替えとフィールドの選択](#sort-and-field-selection) |
| 不正な承認コンテキスト | 401 | [承認](#authorization) |

## エンドポイント2

**POST/managedOffices/configuration**

### 目的とアクセス

`POST /managedOffices/configuration`は、アカウントのアクティブなフィールドをオフィス/ストア管理に構成します。 これはアカウントの設定操作であり、1つのオフィスの作成やマネージャーの割り当てではありません。

| アイテム | 要件または行動 |
| --- | --- |
| 学習者の利用可能性 | 非対応 |
| 管理者の利用対象 | `admin:write`でサポート |
| 割合 | 操作に固有の数値管理率が表示されていません。名誉に関する監視の調整と`Retry-After`。 |
| リクエストの本文 | **本文がありません**。クエリパラメーターのみ |
| 成功 | 204応答なし |
| ページ割り当てと並べ替え | 適用外 |
| 含める | 公開されていません。拡張するためのリソース応答がありません |

### パラメーター

| パラメーター | 場所 | 必須 | デフォルト | 許可された値と使用 |
| --- | --- | --- | --- | --- |
| `storeAttributeName` | クエリ | 可 | なし | 空でないアクティブフィールド名が管理者と一致しました |
| `isMultiValued` | クエリ | いいえ、明示的に指定します | `true` | 複数のストア値の場合は`true`、単一の値の場合は`false` |

参照マーク`isMultiValued`は必須で、200成功が表示されます。 次に示すように、明示的なクエリ値と204の空のボディ処理を使用します。

### 置き換える権限、前提条件、および値

- `admin:write`で管理コンテキストトークンを使用します。
- **ユーザー/アクティブフィールド**、目的のフィールド名、およびその値モードを確認するように管理者に依頼します。
- 例の`Store`を目的のフィールド名に置き換えます。 これはダミーのフィールド名であり、Office IDではありません。
- フィールドが存在する場合は、その単一値モードまたは複数値モードと一致させます。 ストアフィールドが既に設定されている場合は、別のフィールド名で置き換えないでください。
- 作成する前に、追加の複数値フィールドのアカウント容量を確認します。 権限のあるフィールド値を維持し、所有権を調整して読み込みます。

### 方法とパス

```http
POST https://learningmanager.adobe.com/primeapi/v2/managedOffices/configuration?storeAttributeName=Store&isMultiValued=true
```

**要求本文：本文がありません。** 空のJSONオブジェクトを送信したり、これらの値を`attributes`に移動したりしないでください。 フィールド名にスペースやその他の予約文字が含まれる場合は、クエリ値をエンコードします。

合意された単一値フィールドの場合：

```http
POST https://learningmanager.adobe.com/primeapi/v2/managedOffices/configuration?storeAttributeName=Store&isMultiValued=false
```

### 回答

```http
HTTP/1.1 204 No Content
```

解析するOffice ID、フィールドリソース、または`data`オブジェクトが返されていません。 同じ設定済みフィールドと互換値モードを再利用しても、2つ目のストア設定は作成されません。

### 結果の確認

1. 名前、**グループ化可能**、および&#x200B;**複数値**&#x200B;の設定を含む、**ユーザー/アクティブなフィールド**&#x200B;のフィールドを管理者に確認してもらいます。
2. 承認されたストアの値と、それらに関連付けられているユーザーを所有UIまたは読み込みワークフローで確認します。
3. `GET /managedOffices`を送信し、返された実際のオフィスIDを保持します。
4. オフィスリストが空の場合は、ストアの値とオフィスメンバーシップが確立されているかどうかを確認します。 フィールドの設定のみでは、指定されたオフィスが存在する証拠にはなりません。

### エラーと注意事項

| 失敗 | HTTPステータス | トラブルシューティング |
| --- | --- | --- |
| `storeAttributeName`クエリパラメーターがありません | 400 | [パラメーターがありません](#missing-parameters) |
| 互換性のないフィールド名または値のモード、フィールド容量、またはその他の構成エラー | 400 | [構成エラー](#configuration-failure) |
| クエリ値または要求の形式が正しくありません | 400 | [形式の要求](#request-format) |
| 不正な承認コンテキスト | 401 | [承認](#authorization) |

構成エラーは、`Unable to create store configuration`で`Error`として報告できます。 互換性のないフィールドまたはアカウント設定に対しては、個別の公開エラーメッセージが表示されないように注意してください。 作成者は、ストアフィールドまたはOAuth権限の問題を解決できません。

## エンドポイント3

**GET /managedOffices/{id}/users**

### 目的とアクセス

`GET /managedOffices/{id}/users`には、管理されているオフィスに関連付けられているユーザーが一覧表示されます。 office-list操作で取得したoffice IDを使用します。office名やユーザーIDは使用しません。

| アイテム | 要件または行動 |
| --- | --- |
| 学習者の利用可能性 | 非対応 |
| 管理者の利用対象 | `admin:read`でサポート |
| 割合 | 操作に固有の数値管理率が表示されていません。名誉に関する監視の調整と`Retry-After`。 |
| リクエストの本文 | ボディなし |
| 成功 | `user`リソースの`data`配列を持つ200 |
| 並べ替え | 並べ替えパラメーターが公開されていません。 安定したメンバーの順序を想定しないでください。 |
| 含める | 公開されません。サポートするユーザーAPIを通じて、個々のユーザーを強化します。 |

### パラメーター

| パラメーター | 場所 | 必須 | デフォルト | 許可された値と使用 |
| --- | --- | --- | --- | --- |
| `id` | パス | 可 | なし | `GET /managedOffices`または`GET /users/{id}/managedOffices`からの完全なマネージドオフィスID |
| `page[offset]` | クエリ | 不可 | 0 | 非陰性整数 |
| `page[limit]` | クエリ | 不可 | 10 | `include`を使用せずに1 ～ 100を使用します。0を使用しないでください。 |

この操作に対して公開されている`ids`、ユーザー状態フィルター、`sort`、`include`、または`page[cursor]`パラメーターはありません。 これらのパラメーターを`GET /users`やOfficeリストからコピーしないでください。

### リクエストと回答の略称

```http
GET https://learningmanager.adobe.com/primeapi/v2/managedOffices/managedOffice:41001/users?page[offset]=0&page[limit]=10
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/managedOffices/managedOffice:41001/users?page[limit]=10"
  },
  "data": [
    {
      "id": "48213",
      "type": "user",
      "attributes": {
        "name": "Jordan Lee",
        "email": "jordan.lee@example.com",
        "state": "ACTIVE",
        "userType": "Internal",
        "fields": {
          "Store": [
            "Office East"
          ]
        }
      },
      "relationships": {
        "account": {
          "data": {
            "type": "account",
            "id": "1010"
          }
        },
        "manager": {
          "data": {
            "type": "user",
            "id": "48001"
          }
        }
      }
    }
  ]
}
```

プライマリIDはメンバーのユーザーIDです。 「`Store`」フィールドは実例的で、実際のアカウントフィールド名を使用します。 このユーザーの例は省略形で、すべての応答にこれらのフィールドがすべて含まれているとは限りません。

### ページ割り付けと関連する読み取り

1. `page[offset]=0`で始まり、10などの固定された正のページサイズを指定します。
2. 返されたユーザーとその実際の状態を読み取ります。 この操作では、状態選択フィルターは公開されません。
3. 別のページが必要な場合は、要求されたページサイズ（0、10、20など）だけオフセットを進めます。 不在の可能性のある最初のページ`links.next`を待たないでください。
4. ユーザーIDを比較して重複を削除し、結果を検出します。 ページング中にオフィスのメンバーシップが変更された場合は、スキャンを再チェックしてください。
5. 読み取りが部分的または矛盾している場合は、応答のメタデータを検査し、`GET /users/{id}`を介して関連するユーザーを確認してください。 中断されたスキャンを完了したエクスポートとして扱わないでください。

選択したユーザーの詳細については、最初にサポート`GET /users/{id}`を含めずに送信してください。 [含めるおよび関連情報](#include-and-related-information)に示すように、そのエンドポイントの公開されたリレーションシップのみを追加します。

### エラーと注意事項

| 失敗 | HTTPステータス | トラブルシューティング |
| --- | --- | --- |
| 形式の正しくないオフィスID | 400 | [Office IDが無効です](#invalid-office-ids) |
| Officeが見つからないか、アカウントに構成されているオフィスで使用できません | 400 | [Officeは利用できません](#office-not-available) |
| 無効またはサイズ超過のページ値 | 400 | [ページの値](#page-values) |
| 不正な承認コンテキスト | 401 | [承認](#authorization) |

オフィス管理者の割り当てとオフィスメンバーシップは同じものではありません。 このリストでは、オフィスを管理するすべてのユーザーが特定されるわけではありません。また、メンバーを取得しても、そのメンバーをマネージャーとして割り当てることはできません。 割り当ての前提条件を別途使用してください。

## エンドポイント4

**GET /users/{id}/managedOffices**

### 目的とアクセス

`GET /users/{id}/managedOffices`は、明示的に選択されたユーザーのoffice管理の割り当てを一覧表示します。 ユーザーがメンバーとして属しているオフィスのリストではありません。

| アイテム | 要件または行動 |
| --- | --- |
| 学習者の利用可能性 | サポートなし（セルフ要求を含む） |
| 管理者の利用対象 | `admin:read`でサポート |
| 割合 | 操作に固有の数値管理率が表示されていません。名誉に関する監視の調整と`Retry-After`。 |
| リクエストの本文 | ボディなし |
| 成功 | `managedOffice`リソースの`data`配列を持つ200 |
| 含める | 公開されていません。オフィス管理の関係はありません |

### パラメーター

| パラメーター | 場所 | 必須 | デフォルト | 許可された値と使用 |
| --- | --- | --- | --- | --- |
| `id` | パス | 可 | なし | `GET /users`からの数値のALMユーザーID、`GET /users/{id}`まで確認 |
| `page[offset]` | クエリ | 不可 | 0 | フィルター処理されていないページに対する負でない整数 |
| `page[limit]` | クエリ | 不可 | 10 | `include`を使用せずに1 ～ 100を使用します。0を使用しないでください。 |
| `sort` | クエリ | 不可 | `id` | `id`または`-id`。スキャンには`id`を使用します。 |
| `ids` | クエリ | 不可 | 設定されていません | ユーザーIDではなく、office-list応答から最大10個のoffice ID |

### リクエストと回答

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/managedOffices?page[offset]=0&page[limit]=10&sort=id
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/48213/managedOffices?page[offset]=0&page[limit]=10&sort=id"
  },
  "data": [
    {
      "id": "managedOffice:41001",
      "type": "managedOffice",
      "attributes": {
        "name": "Office East"
      }
    }
  ]
}
```

変更後に既知のオフィスの一部をチェックするには、次の手順に従います。

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/managedOffices?ids=managedOffice:41001
```

残りの割り当ての詳細を確認するには、フィルタ処理されていないオフィスの一覧も参照してください。 `ids`をページパラメーターと結合しないでください。

### ページ設定、並べ替え、IDの確認

フィルター処理されていないスキャンの場合は、`sort=id`と同じページサイズを保持します。 戻り値が指定された位置にあるオフセットベースの次のリンクに従い、ページが繰り返し表示されないように保護します。 複数のページを含む`sort=-id`は、信頼できるグローバル降順シーケンスとして使用しないでください。返されるページの順序は、スキャンの全体的な順序の保証ではありません。

このリストは、ユーザーの存在またはユーザー状態のチェックではありません。 割り当てのない数値IDは200を返し、空の配列を返します。 `GET /users/{id}`を使用してターゲットを個別に確認し、書き込みの前に&#x200B;**ユーザー/内部**&#x200B;を確認するように管理者に依頼してください。 返された割り当てが、削除された、または他の方法で不適切なユーザーを新しい割り当ての対象にすることを推測しないでください。

アカウントオフィスリストは、現在構成されているオフィスのソースです。 割り当てまたは削除する前に、オフィスを確認してください。ユーザーの割り当てリストだけでそのチェックを代用することはできません。

### エラー

| 失敗 | HTTPステータス | トラブルシューティング |
| --- | --- | --- |
| 数値以外のパスユーザーID | 400 | [ユーザーIDが無効です](#invalid-user-ids) |
| 形式の正しくないoffice-IDフィルター | 400 | [Office IDが無効です](#invalid-office-ids) |
| 10を超えるIDが提供されています | 400 | [IDが多すぎます](#too-many-ids) |
| ページまたは並べ替えの値が無効です | 400 | [ページ値](#page-values)と[並べ替えとフィールドの選択](#sort-and-field-selection) |
| 不正な承認コンテキスト | 401 | [承認](#authorization) |

## エンドポイント5

**POST/users/{id}/managedOffices**

### 目的とアクセス

`POST /users/{id}/managedOffices`は、指定したユーザーのoffice-managementの割り当てに既存のofficeを1つ追加します。 これにより、まだ権限を持っていない対象の内部ユーザーにマネージャーの役割が付与されます。

| アイテム | 要件または行動 |
| --- | --- |
| 学習者の利用可能性 | 非対応 |
| 管理者の利用対象 | `admin:write`でサポート |
| 割合 | 操作に固有の数値管理率が表示されていません。名誉に関する監視の調整と`Retry-After`。 |
| リクエストの本文 | 必須。`data`でラップされていないフラットJSON |
| 成功応答 | ボディなしの201。結果の割り当てを個別に確認します。 |
| ページ割り当て、並べ替えおよび追加 | 該当しません。これらの機能の公開されたクエリコントロールはありません |

### パラメーターと本文フィールド

| 名前 | 場所 | 必須 | 値とソース |
| --- | --- | --- | --- |
| パス内の`id` | パス | 可 | `GET /users`からのターゲットユーザーの数値ALM ID |
| 本文の`id` | JSON、トップレベル | 可 | `GET /managedOffices`からの既存のOffice ID |
| `type` | JSON、トップレベル | 図のように推奨 | APIリファレンスに示されているように、`managedOffice`を使用します。 |

この2つのIDは、異なるリソースを識別します。 パスはユーザーを選択し、本文はオフィスを選択します。 スコア、日付、ユーザープロファイルフィールド、またはオフィス属性は必要ありません。 名前を指定しても、オフィスの名前が変更されたり、オフィスが作成されたりすることはありません。

### 権限と前提条件

1. `admin:write`で管理コンテキストトークンを使用します。 `admin:read`を使用して、裏付けとなる確認読み取りを行います。
2. `GET /users`と`GET /users/{id}`でターゲットユーザーを検出して確認します。 ユーザーが同じアカウントに属していること、ユーザーが内部にあり、削除されていないことを管理者に確認します。
3. `GET /managedOffices`を通じてオフィスを見つける オフィスは、アカウントに設定されたストアフィールドでアクティブかつ使用可能である必要があります。
4. `GET /users/{id}/managedOffices`を読み、ユーザーが既にオフィスを管理していないことを確認してください。
5. 管理者とマネージャーの役割の効果について合意します。 既存のマネージャーの状態は前提条件ではありません。この割り当てによって付与されます。

### 方法とパス

`48213`を上記で検出された実際のユーザーIDに置き換えます。

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/managedOffices
Content-Type: application/vnd.api+json;charset=UTF-8
```

### ペースト対応のJSON本文

`managedOffice:41001`を同じアカウントに対して返された既存のOffice IDに置き換えます。 これらのダミーのIDは、要求の成功を保証しません。

```json
{
  "id": "managedOffice:41001",
  "type": "managedOffice"
}
```

### 回答と確認

```http
HTTP/1.1 201 Created
```

返された管理オフィスオブジェクトまたは操作IDがありません。 この応答からJSON本文を解析したり、関係が持続していることを確認するものとして単独で扱ったりしないでください。

1. 実際のIDと`admin:read`アクセスを使用して`GET /users/48213/managedOffices?ids=managedOffice:41001`を読み取ります。
2. 目的のオフィスが`data`に表示されることを確認してください。 表示されない場合は、区切られたフォローアップ読み取りを使用します。すぐにPOSTを繰り返さないでください。
3. マネージャーの役割が目的の結果の一部である場合は、`GET /users/48213`を読み、`data.attributes.roles`を確認してください。 管理者は、**ユーザー/内部**&#x200B;でユーザーの役割を確認することもできます。
4. それでも課題が表示されない場合は、アカウント、オフィスの利用可能性、ターゲットの実施要件、および別の統合によってデータが変更されたかどうかを確認します。 墨消しされたリクエストと応答の詳細との永続的な不一致をエスカレーションします。

### エラー

| 失敗 | HTTPステータス | トラブルシューティング |
| --- | --- | --- |
| 体が見つからない、読み取れない、またはラップされている | 400 | [割り当ての本文](#assignment-body) |
| Office ID形式が無効です | 400 | [Office IDが無効です](#invalid-office-ids) |
| アカウントにOfficeを使用できません | 400 | [Officeは利用できません](#office-not-available) |
| 対象ユーザーが無効か、ユーザーの使用権限がありません | 400 | [ユーザーの利用資格](#user-eligibility) |
| ユーザーが既にオフィスを管理しています | 400 | [割り当ては既に存在します](#assignment-already-exists) |
| 不正な承認コンテキスト | 401 | [承認](#authorization) |

要求は、後で処理が完了する前に戻ることができます。 確認読み取りは、タイムアウト後を含むワークフローの一部です。 これは、一括操作でも、直接マネージャープロファイルの更新でもありません。

## エンドポイント6

**DELETE/users/{id}/managedOffices**

### 目的とアクセス

`DELETE /users/{id}/managedOffices`は、指定されたユーザーから1つのoffice-managementの割り当てを削除します。 事務所自体およびその構成員は保持される。

| アイテム | 要件または行動 |
| --- | --- |
| 学習者の利用可能性 | 非対応 |
| 管理者の利用対象 | `admin:write`でサポート |
| 割合 | 操作に固有の数値管理率が表示されていません。名誉に関する監視の調整と`Retry-After`。 |
| リクエストの本文 | 必須。`data`でラップされていないフラットJSON |
| 成功応答 | ボディなしの204。結果の割り当てを個別に確認します。 |
| ページ割り当て、並べ替えおよび追加 | 該当しません。これらの機能の公開されたクエリコントロールはありません |

### パラメーターと本文フィールド

| 名前 | 場所 | 必須 | 値とソース |
| --- | --- | --- | --- |
| パス内の`id` | パス | 可 | `GET /users`からのターゲットユーザーの数値ALM ID |
| 本文の`id` | JSON、トップレベル | 可 | `GET /managedOffices`のOffice IDとユーザーの割り当てリスト |
| `type` | JSON、トップレベル | 図のように推奨 | APIリファレンスに示されているように、`managedOffice`を使用します。 |

DELETEにはこの体が必要です。 ドキュメント化されていないofficeクエリパラメータで置き換えたり、office IDが指定されていないときにすべての割り当てが削除されると想定したりしないでください。

### 権限と前提条件

1. 確認の読み取りに`admin:write`と`admin:read`のアクセスで管理者コンテキストトークンを使用します。
2. サポート`GET /users/{id}`を使用してユーザーを確認してください。 ユーザーは、削除ではなく、同じアカウント内で内部的に存在する必要があります。
3. `GET /managedOffices`を使用してオフィスを確認し、`GET /users/{id}/managedOffices`を使用して既存の割り当てを確認します。
4. ロールへの影響を評価するように管理者に依頼します。 アクティブなレポートグループが残っていない場合は、最終的な管理対象のオフィスを削除することで、マネージャーの役割を削除できます。
5. 削除が意図されていることを確認します。 オフィスの削除やユーザーの移動とは別に行うことができます。

### 方法とパス

ダミーパスのユーザーIDを、上記で検出されたユーザーIDに置き換えます。

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/48213/managedOffices
Content-Type: application/vnd.api+json;charset=UTF-8
```

### ペースト対応のJSON本文

このユーザーの割り当てリストから削除するには、Office IDを実際のOfficeに置き換えてください。 この例では、ダミー値を使用しても成功するとは限りません。

```json
{
  "id": "managedOffice:41001",
  "type": "managedOffice"
}
```

### 回答と確認

```http
HTTP/1.1 204 No Content
```

JSONリソース本文がありません。 虚体反応は正常であるが、意図した関係変化を確認する必要がある。

1. 実際のIDで`GET /users/48213/managedOffices?ids=managedOffice:41001`を読み、オフィスが表示されていないことを確認してください。
2. フィルタ処理されていない割り当てリストを読み取って、残りのオフィスを確認します。 対象のオフィスがまだ表示されている場合は、削除に失敗したかどうかを判断する前に、制限されたフォローアップ読み取りを使用します。
3. `GET /users/48213`を読み取り、`data.attributes.roles`を確認します。 マネージャーの役割が残っている場合は、管理者に残りの管理対象オフィスとアクティブなレポート関係を確認してもらいます。
4. タイムアウト後、DELETEを繰り返す前に割り当てを確認してください。 既に存在しない場合は、削除を繰り返し送信するのではなく、ワークフローを調整します。

### エラーと注意事項

| 失敗 | HTTPステータス | トラブルシューティング |
| --- | --- | --- |
| ボディがないか、読み取れない、またはボディIDがない | 400 | [割り当ての本文](#assignment-body) |
| Office IDが無効か、officeが利用できません | 400 | [無効なOffice ID](#invalid-office-ids)と[Officeは利用できません](#office-not-available) |
| ターゲットユーザーが無効または不適切です | 400 | [ユーザーの利用資格](#user-eligibility) |
| ユーザーがオフィスを管理していない | 400 | [割り当てが存在しません](#assignment-does-not-exist) |
| 不正な承認コンテキスト | 401 | [承認](#authorization) |

1つのオフィスを削除しても、必ずしもマネージャーの役割が削除されるとは限りません。 別のユーザーのプロファイルの直接マネージャーリンケージは変更されません。また、オフィスのメンバーシップやストアフィールドも削除されません。

## エラーのトラブルシューティング

本文を解釈する前にHTTPステータスを読んでください。 オペレーションがビジネス・チェックに到達する前にリクエストが失敗することもあり、1つの入力を修正することで次の問題を表示できます。 すべてのエラーで同じJSON形状が使用されていると想定したり、すべての検証エラーが一度に返されると想定したりしないでください。

400応答の省略形では、次のシェイプを使用できます。

```json
{
  "status": "BAD_REQUEST",
  "title": "Bad request. Check url, params and headers",
  "source": {
    "info": "Supplied managedOffice Id is invalid"
  }
}
```

存在する場合は`title`と`source.info`を読み取ります。 その他の応答では、`source`を省略したり、別の本文を使用したりできます。 HTTPステータスは、依然として主要なステータス表示です。 エラーからの応答に対して、トークン、個人情報、または診断マテリアルを公開しないでください。

### エラー参照

| HTTPステータス | タイトル | 詳細または条件 | 手順 |
| --- | --- | --- | --- |
| 401 | `Unauthorized Access` | 管理コンテキストまたは承認は受け入れられません | [承認](#authorization) |
| 400 | `Missing Parameter` | `storeAttributeName` | [パラメーターがありません](#missing-parameters) |
| 400 | `Invalid format supplied for attributes/body, please check your input payload` | 割り当て本文がないか、読み取れません | [割り当ての本文](#assignment-body) |
| 400 | `Bad request. Check url, params and headers` | `office id can not be null` | [割り当ての本文](#assignment-body) |
| 400 | `Bad request. Check url, params and headers` | `Supplied managedOffice Id is invalid` | [Office IDが無効です](#invalid-office-ids) |
| 400 | `Bad request. Check url, params and headers` | `Some of managedOffice Ids supplied are invalid` | [Office IDが無効です](#invalid-office-ids) |
| 400 | `Bad request. Check url, params and headers` | `Invalid office id supplied` | [Officeは利用できません](#office-not-available) |
| 400 | `Invalid User IDs.` | user-office GETのユーザーIDが数値ではありません | [ユーザーIDが無効です](#invalid-user-ids) |
| 400 | `Bad request. Check url, params and headers` | `Either user is not valid or User has no required privilege` | [ユーザーの利用資格](#user-eligibility) |
| 400 | `Bad request. Check url, params and headers` | `User already manages the office` | [割り当ては既に存在します](#assignment-already-exists) |
| 400 | `Bad request. Check url, params and headers` | `User does not manage the office` | [割り当てが存在しません](#assignment-does-not-exist) |
| 400 | `Bad request. Check url, params and headers` | `Max number of ids that can be passed at a time is 10` | [IDが多すぎます](#too-many-ids) |
| 400 | `Page limit exceeded` | `100`や`10`など、ページサイズの制限を適用します | [ページの値](#page-values) |
| 400 | `Bad request. Check url, params and headers` | 負のページ値 | [ページの値](#page-values) |
| 400 | `Field Type incorrect` | サポートされていない`sort`値です。詳細は許可された値を識別します | [並べ替えとフィールドの選択](#sort-and-field-selection) |
| 400 | `Incorrect field key`または`Incorrect field value` | 無効な余分なフィールド選択入力 | [並べ替えとフィールドの選択](#sort-and-field-selection) |
| 400 | `Error` | `Unable to create store configuration` | [構成エラー](#configuration-failure) |
| 400 | `Unsupported Media Types` | サポートされていないメディアヘッダー | [形式の要求](#request-format) |
| 400 | `Generic Error. Check your input.` | 無効なクエリ変換、割り当てユーザーID変換、またはその他の要求エラー | [形式の要求](#request-format) |
| 400 | `Method Not Supported`または`Invalid Url` | メソッドまたは要求パスが正しくありません | [形式の要求](#request-format) |
| 429 | 本文は、リソースエラー図形と異なる場合があります | レート制限に達しました。`Retry-After`を確認してください | [レート制限と一時的なエラー](#rate-limiting-and-transient-failures) |

メッセージの文言と大文字・小文字の区別は、応答によって異なる場合があります。 条件、HTTPステータス、および利用可能な詳細を一緒に使用します。1つの汎用的なエラーエンベロープをハードコードしないでください。 空の200リストには別の結果チェックが必要です。詳細については、[空の結果または不完全な結果](#empty-or-incomplete-results)を参照してください。

### Authorization

**所有者：**&#x200B;アプリケーション付与とトークン発行の統合管理者、要求ヘッダーのアプリケーション開発者。 作成者は、管理APIアクセスを許可できません。

1. 正しい地域ホストと認証ヘッダーの存在を確認します。 トークンをログ、共有リクエストのURL、スクリーンショットに貼り付けないでください。
2. 統合管理者に、**Applications**&#x200B;の下にあるアプリケーション、その管理者の読み取り/書き込み権限、およびトークンの有効な役割を確認してもらいます。 参照のロールセレクターはトークンを変更しません。
3. トークンが目的のアカウントに属しており、有効期限が切れていないか、失効していないことを確認します。 必要に応じて、承認されたOAuthワークフローを使用して有効なトークンを取得します。
4. 正しく承認された要求を再試行してください。 これら6つの操作では、管理者コンテキストトークンの代わりに学習者またはマネージャーのコンテキストトークンを使用しないでください。

不正な形式または期限切れのトークンに対するアクティブフィールドまたは作成者UIの修正はありません。 アプリケーション権限は、ターゲット・ユーザーのマネージャの役割とは別に付与されます。

### パラメーターが見つかりません

**所有者：**&#x200B;アプリケーション開発者。 管理者の確認は、ストアフィールド名の選択にのみ関連し、見つからないクエリキーの修正には関連しません。

1. 構成の場合は、クエリ文字列に`storeAttributeName`を追加し、正確なスペルと空でない値を指定します。
2. 管理者に依頼して、**ユーザー/アクティブなフィールド**&#x200B;でその値を確認してください。 Office IDやプロファイル名と置き換えないでください。
3. 目的のフィールドモードに一致するように、`isMultiValued=true`または`isMultiValued=false`を明示的に指定してください。 省略はデフォルトでtrueに設定されます。これは個別のミッシングパラメータの場合ではありません。
4. 本文を指定せずにquery-onlyPOSTを再送信し、設定の結果を確認します。

### 代入機関

**所有者：**&#x200B;アプリケーション開発者。 無効なJSONまたは欠落したトップレベルIDを修復する管理者または作成者の設定はありません。

1. 割り当てのPOSTまたはDELETEについては、endpointセクションから個別のフラットJSONサンプルを送信します。 いずれの方法にも体が必要です。
2. トップレベル`id`に完全なOffice IDを配置します。 `data`で囲まれた本文、または`attributes`のみに配置されたIDは、そのトップレベルの値を提供しません。
3. 図のように`type=managedOffice`を使用し、IDにJSON文字列を使用し、ドキュメント化された`Content-Type`を使用します。 関連のない応答フィールドを本文から削除します。
4. `GET /managedOffices`から実際のOffice IDを取得します。 管理者は、フォーマットが修正された後にオフィスの可用性を確認できますが、UIチェックはJSON修復ではありません。
5. 前の要求が既に割り当てを作成または削除したかどうかを確認した後にのみ再試行してください。

### Office IDが無効です

**所有者：**&#x200B;書式設定のためのアプリケーション開発者。目的のオフィスを確認するための管理者。

1. `GET /managedOffices`または`GET /users/{id}/managedOffices`からIDを取得します。 完全な`managedOffice:`プレフィックスの後に返された数字を続けてください。
2. 数値のみのID、オフィス名、ユーザーID、または別のリソースのIDは使用しないでください。 余分な空白を削除し、大文字と小文字の変更を避けます。
3. `ids`には、カンマで区切られたOffice IDを使用してください。空のエントリや正しくない形式のエントリは使用できません。指定できる値は最大10個です。
4. オフィスを再検出できない場合は、**ユーザー/アクティブなフィールド**&#x200B;の下で、ストアフィールドと意図された値を確認するように管理者に依頼します。
5. 修正された要求を再送信します。 構文的に有効なOffice IDでも、以下のアカウントの可用性チェックが必要です。

### Officeは利用できません

**所有者：**&#x200B;ストアフィールドの構成と値の管理者。同じアカウントIDを選択するアプリケーション開発者。 作成者は、オフィスを利用可能にすることはできません。

1. 失敗した要求と同じアカウントおよび承認コンテキストを使用して、`GET /managedOffices`を読み取ります。
2. 対象のオフィスが返されていることを確認します。 保存されたIDやユーザーの割り当て履歴リストのみに依存しないでください。
3. 管理者に、**ユーザー/アクティブなフィールド**、設定されたストアフィールド名、承認された値、および関連するオフィスがアクティブで使用可能かどうかを確認してもらいます。
4. 店舗の値またはコネクターの関連付けが上流で管理されている場合は、インポートまたはユーザーの所有者と調整します。 単に古いIDを再利用するためだけに、似たオフィスを作成しないでください。
5. 新しく再発見された有効なOffice IDを使用するか、墨消しされたリクエストの詳細と不一致をエスカレーションします。 書き込みを再試行する前に、割り当てを確認してください。

### 無効なユーザーID

**所有者：** ID選択用のアプリケーション開発者。対象のターゲットユーザーを確認するための管理者。

1. `GET /users`を介してターゲットを検出し、その文字列`data[index].id`をユーザーとオフィスのパスで使用します。
2. このガイドに記載されている電子メールアドレス、`userUniqueId`、バイナリUUID、Office ID、またはダミーのIDは使用しないでください。
3. `GET /users/{id}`を読み、目的のユーザーとアカウントを確認してください。 空の配列を返すユーザーとオフィスのリストは、IDチェックではありません。
4. 管理者に、割り当てまたは削除の前に、**ユーザー/内部**&#x200B;でターゲットを確認してもらいます。 IDは有効だが書き込みが拒否された場合は、次の実施要件の手順を使用します。
5. 正しい数値のALM IDで再送信します。 無効な割り当てパスIDが、`Invalid User IDs.`ではなく一般的な要求エラーとして表示される場合があります。

### ユーザーの資格

**所有者：**&#x200B;ユーザーの種類、状態、およびアカウントの管理者。呼び出し元の付与の統合管理者。

1. `GET /users/{id}`を介してターゲットを確認し、要求が目的のアカウントを使用していることを確認してください。
2. 管理者に&#x200B;**ユーザー/社内**&#x200B;の確認を依頼します。 割り当てと削除には、削除されていない内部ユーザーが必要です。外部ユーザーを置き換えないでください。
3. 統合管理者に、呼び出し元の管理コンテキストと`admin:write`許可を&#x200B;**アプリケーション**&#x200B;で確認してもらいます。 ターゲットのマネージャーの役割は、呼び出し元のOAuth権限ではありません。
4. 投機的な修正として余分な役割を割り当てないでください。 資格のあるアサイメントの場合、既存のマネージャ・ステータスは必要ありません。
5. オフィスと現在の割り当てを確認し、適切なターゲットと正しい認証でのみ再試行してください。 作成者は、これらのチェックを上書きすることはできません。

### 割り当ては既に存在します

**所有者：**&#x200B;調整のためのアプリケーション開発者。意図されたオフィスと管理の関係を確認するための管理者。

1. `GET /users/{id}/managedOffices`を読み、完全なIDでオフィスを見つけます。
2. 意図した割り当てが存在する場合は、それを現在の状態として扱います。 別の回答を得るためにPOSTを繰り返さないでください。
3. 管理者に依頼して、**ユーザー/社内**&#x200B;および対象のオフィスで対象を確認してください。 ロールの結果が重要な場合は、`GET /users/{id}`を確認してください。
4. 別の割り当てを行う場合は、ユーザーIDまたはOffice IDを修正します。 単に再作成するために有効な割り当てを削除しないでください。
5. 特にタイムアウトまたは再試行後は、アプリケーションの操作レコードとの調整結果を維持します。

### 割り当てが存在しません

**所有者：**&#x200B;調整のためのアプリケーション開発者。削除ターゲットを確認するための管理者。

1. 同じユーザーおよびアカウントコンテキストで`GET /users/{id}/managedOffices`を読み取ります。
2. オフィスが不在の場合、削除は既に反映されている場合があります。 同じDELETEを繰り返さないでください。
3. オフィスを再検出し、対象ユーザーを個別に確認します。 不足しているオフィスと不足している課題は異なる条件です。
4. マネージャーの役割がまだ存在する場合は、管理者に&#x200B;**ユーザー/社内**&#x200B;と残りのオフィス/レポートの責任を確認するように依頼します。
5. 存在しない割り当てを調整するか、ターゲットIDを修正します。 削除リクエストを成功させるためだけに割り当てを追加しないでください。

### IDが多すぎます

**所有者：**&#x200B;アプリケーション開発者。 この要求の公開されたバッチ使用を変更する管理者または作成者の設定はありません。

1. `ids`のコンマ区切りの値をすべてカウントします。 繰り返される値は、10 IDの制限にカウントされます。
2. 最大10個のIDのバッチにルックアップを分割します。 Officeリストから検出された完全なOffice IDのみを保持します。
3. これらの小さな参照の場合は、ページ区切りパラメータを未設定のままにします。 100レコードのページの場合、IDキャップは増加しません。
4. 選択したオフィスがはっきりしない場合は、管理者に依頼して、**ユーザー/アクティブなフィールド**&#x200B;の下で意図した値を確認します。バッチ制限を上げるように依頼しないでください。
5. `(type, id)`によって返されたリソースの小さい検索と調整を再試行してください。

### ページの値

**所有者：**&#x200B;アプリケーション開発者。 ページ形式エラーとページサイズエラーには、アクティブフィールドまたは作成者UIの修正はありません。

1. 負でない整数オフセットと正のページサイズを送ります。 `page[offset]=0`と`page[limit]=10`から始めてください。
2. これらのクリーンリスト呼び出しには、100以下のページサイズを使用してください。 ゼロ、負の値、小数点、および数値以外の文字列は使用しないでください。
3. 宣言されていない`include`パラメーターを削除します。 空でないincludeは、展開をサポートせずにページサイズの検証を10に縮小します。
4. `ids`をページパラメーターと結合しないでください。 オフィスメンバーの読み取りの場合は、オフセットを明示的に進め、最初の応答の次のリンクに依存しません。
5. 修正された読み取りを再送信します。 結果がまだ不完全に見える場合は、管理者にオフィスまたはユーザーのデータを確認するように依頼します。この確認では、無効なページ番号値は修復されません。

### 並べ替えとフィールドの選択

**所有者：**&#x200B;アプリケーション開発者。 管理者の関与は、データまたはアクティブフィールド名の確認に限定されており、任意のソート値を有効にすることはできません。

1. 2つのOfficeリストで、`id`または`-id`のみを使用してください。 スキャン中に`sort=id`を保持します。
2. 並べ替えパラメーターを`GET /managedOffices/{id}/users`から削除します。このパラメーターはそこで公開されません。
3. これらの操作では、名前や推奨スコアの並べ替えは要求しないでください。 ユーザーのオフィスのページの降順は、信頼性の高いグローバルな降順スキャンではありません。
4. 失敗したファミリ要求から余分なフィールド選択入力を削除し、クリーンな例を繰り返します。 既存の統合でフィールド選択が別の場所に追加されている場合は、フィールド名を推測するのではなく、サポートしているエンドポイントとモデルを確認します。
5. データを明確にする必要がある場合にのみ、**ユーザー/アクティブフィールド**&#x200B;の下で実際の値を確認するように管理者に依頼します。 作成者は、サポートされていない並べ替えを有効にしたり、誤った形式のフィールドキーを修正したりすることはできません。

### 設定エラー

**所有者：**&#x200B;フィールドの設定と既存のストアの構成の管理者、呼び出し元の付与の統合管理者、明示的なクエリ値のアプリケーション開発者。

1. `storeAttributeName`をオンにして、意図した`isMultiValued`値を明示的に指定してください。 本文を指定せずに、コールのquery-onlyを保持します。
2. 管理者に&#x200B;**ユーザー/アクティブフィールド**&#x200B;の検査を依頼し、既存のフィールドの単一値モードまたは複数値モードを比較します。 この操作ではモード変換を試みないでください。
3. 別のストアフィールドが既に設定されているかどうかを確認します。 この要求では、別の構成済みフィールド名は置き換えられません。互換性のある既存のフィールドを再利用することは、別のケースです。
4. 他の複数値フィールドの処理能力を確認し、既存の読み込みまたはコネクターのオーナーと調整します。 投機的な回復アクションとしてフィールドまたは構成を削除しないでください。
5. 権限に疑問がある場合は、統合管理者に管理コンテキストと`admin:write`を&#x200B;**アプリケーション**&#x200B;で確認してもらいます。
6. 別の書き込みを行う前に、現在の設定を再確認してください。 互換性のある設定でも一般的なエラーが発生する場合は、墨消しされたリクエスト、ステータス、応答の詳細をAdobe Learning Managerサポートに連絡してください。

一般的な構成エラーにより、失敗した設定が確定されません。 作成者は、設定の置き換え、フィールドの変換、または欠落しているOAuth認可の指定を行うことができません。

### 形式をリクエスト

**所有者：**&#x200B;アプリケーション開発者。 統合管理者の関与は、承認チェックには適していますが、構文のUI修正には適していません。

1. メソッドとパスを6つの演算行列と比較します。 正しい`/primeapi/v2`基本パスと対象のアカウントの地域ホストを含めてください。
2. 文書化された`Accept`ヘッダーを送信します。 割り当てのPOSTとDELETEについては、文書化されたJSON `Content-Type`と読み取り可能なフラットJSON本文を送信してください。
3. 設定の場合は、名前付きクエリパラメーターを送信し、本文は送信しません。 ブーリアン `true`または`false`を意図的に使用し、割り当てパスに数値のALMユーザーIDを使用してください。
4. 宣言されていないクエリパラメーターと関連のないJSONフィールドを削除します。 形式の問題を修正してから、管理者にアカウント設定の変更を依頼してください。
5. 問題が解決しない場合は、統合管理者にアプリケーションの役割、権限、アカウントを確認してもらいます。 エラーがオフィスまたはユーザーの実施要件を示している場合にのみ、管理者にターゲットデータの確認を依頼します。 墨消しした詳細情報を保存してサポートします。

### レート制限および一時的な障害

**所有者：**&#x200B;要求ペースのアプリケーション開発者です。アプリケーショントラフィックを調整する統合管理者です。 個別の調整された要求を修復する作成者またはアクティブなフィールドの設定はありません。

1. HTTP 429で、`Retry-After`を検査し、指定された間隔で要求を一時停止します。 レート制限の応答は、リソースエラーの例とは異なる場合があります。
2. Inspect `x-rate-limit`と`x-burst`が返されました。 別のAPIからサンプルクォータをコピーしたり、数値による宣言がないと無制限に使用されたと解釈したりしないでください。
3. 同時実行を減らし、適切な読み取りエラーに対して制限された再試行を使用します。 統合管理者や他のアプリケーションと共有トラフィックを調整します。
4. 一時的なエラーまたはタイムアウトの後、割り当てまたは削除を再試行する前に、リレーションシップを読み取ってください。 元の応答が受信されなかった場合でも、目的の変更が既に存在している可能性があります。
5. 永続的なサービス失敗の場合、自動再試行を停止し、墨消しされたメソッド、パス、ステータス、および応答の詳細をサポートに連絡してください。 トラブルシューティングマテリアルとしてトークンや個人情報を送信しないでください。

### 結果が空または不完全です

**Owner:**&#x200B;スキャンの検証を行うアプリケーション開発者、Office構成とユーザーデータの管理者、アップストリームの変更を行うインポートまたはコネクターオーナー。

1. 同じアカウント、ロール、および正のページサイズを使用して、最初のページの読み取りをクリーンに繰り返します。 予期しない空のリストを調査する際に、フィルターと宣言されていないパラメーターを削除します。
2. オフィスリストの場合は、管理者に依頼して、**ユーザー/アクティブフィールド**、構成されたストアフィールド、および承認済みのオフィスの値を確認してください。 フィールドは、指定されたオフィスが使用可能になる前に設定できます。
3. ユーザーオフィスリストの場合は、`GET /users/{id}`と&#x200B;**ユーザー/内部**&#x200B;を使用してユーザーを個別に確認してください。 空の割り当てリストは、ユーザーが存在するか、資格があることを証明するものではありません。
4. Officeメンバーの場合は、不足している最初のページ`links.next`を完了信号として使用しないでください。 明示的なオフセット進行、実際のユーザー状態、および部分的なロードを示すメタデータを確認します。
5. アップストリーム所有者とメンバーシップの変更を調整します。 部分的な結果を完全な書き出しとして自動的に処理するのではなく、重複、中断されたスキャン、未解決のリソースを記録します。
6. 書き込みの後、操作を繰り返す前に、制限された読み取りバック・チェックを使用します。 アカウント、ID、設定、および意図する関係が確認されたら、永続的な不一致をエスカレーションします。

## 共通ワークフローの作成

### 設定、検出、割り当て

1. 統合管理者はアプリケーションを登録し、必要な管理用読み取り/書き込み権限を設定します。
2. 管理者は、**ユーザー/アクティブフィールド**&#x200B;でストアフィールド名と値のモードを選択し、その値とユーザーの関連付けの所有権を確認します。
3. query-only設定POSTを、意図したフィールド名と明示的な値モードで送ります。 空の204応答を処理します。
4. サポートされているUIまたは所有する読み込みワークフローを介して、承認されたストアの値とユーザーとの関連付けを確立します。 `GET /managedOffices`を読み取って、実際のオフィスIDを検出してください。
5. `GET /users`と`GET /users/{id}`を読み取って、対象の内部ユーザーを選択してください。 別のオフィスを割り当てる前に、現在の管理オフィスを確認します。
6. パスユーザーIDとフラットボディのOffice IDを含む課題POSTを送信します。 空の201応答を処理し、オフィスの割り当てとユーザーの役割を確認します。

フィールド名とオフィス名を組み合わせてOffice IDを作成しないでください。 設定および割り当ての応答には、抽出するための新しいIDは提供されません。

### オフィスメンバーのレポートを作成する

1. `GET /managedOffices`を通じてオフィスを検索し、各リソースの完全なIDと名前を保持します。
2. 明示的なオフセットと固定された正のページサイズを使用して、選択された各オフィスの`GET /managedOffices/{id}/users`を読み取ります。
3. 実際に返されたユーザー状態を保持し、リクエスト外でレポートの適格ルールを適用します。この操作には、公開されたユーザー状態フィルターがありません。
4. サポート`GET /users/{id}`を使用して追加のユーザーの詳細を解決するのは、必要な場合のみです。 公開された関係を使用し、承認された報告目的に合わせて個人データを維持します。
5. リソースIDによる重複レコードの削除、メンバーシップの変更のアカウント、およびアプリケーションのレポートワークフローの中断スキャンまたは部分スキャンのマークを行います。

このワークフローは、完全なアカウントユーザーのエクスポートを置き換えたり、リストされているすべてのユーザーがOffice Managerの割り当ての対象であることを証明したりするものではありません。

### 事務管理職責の削除または転送

1. 現在のユーザーの管理オフィスを読み取り、削除するオフィスを確認します。
2. 他者が責任を負う必要がある場合は、そのユーザーのID、アカウント、資格を個別に検出して確認します。
3. 管理者に意図する割り当て順序を決定させ、マネージャーの役割の影響を評価してもらう。 あるユーザーへの追加と別のユーザーからの削除は、1つのアトミック転送ではなく、個別の要求です。
4. 承認された各割り当てまたは削除を、適切なフラットJSON本文で実行します。 各要求の後、処理を進める前に結果を確認してください。
5. ユーザーの残りのオフィスと役割を読み取ります。 再試行する前に、タイムアウトまたは部分的な結果を調整してください。

Officeメンバーシップと直接レポートは、このワークフローでは移動されません。

## よくある質問

**学習者は、自分の管理対象オフィスを一覧表示できますか？**
この6つの操作を通じてではありません。 パスIDが呼び出し元の自身のIDの場合でも、管理コンテキストと、関連する管理OAuth付与が必要です。

**管理者トークンと学習者トークンを交換できますか？**
掲示板で スコープはアカウントの役割ではなくOAuth付与であり、管理者はALM API全体の学習者のユニバーサルスーパーセットではありません。 各操作に対して公開された有効な役割と権限を使用します。

**構成は各オフィスを作成しますか？**
掲示板で これにより、アカウントのストアフィールドが設定されます。 サポートされているセットアップまたはインポートワークフローを通じて承認済みの値とユーザーの関連付けを確立し、`GET /managedOffices`を通じて結果のオフィスを検出します。

**割り当て本文がユーザーAPI本文と異なるのはなぜですか？**
割り当てのPOSTとDELETEで、最上位の`id`と`type`を使用します。 `data`でラップしたり、User APIの作成/更新本文をコピーしたりしないでください。

**DELETEはすべての管理対象オフィスを削除しますか？**
掲示板で 必要なJSON本文により、1つのOffice-Management割り当てが選択されます。 オフィスやアカウント設定は削除されません。

**ターゲットは割り当ての前にマネージャーの役割を必要としますか？**
削除されていない対象となる内部ターゲットには、既存のマネージャーの役割は必要ありません。 割り当てによってロールが付与されます。後で確認してください。 呼び出し元には、引き続き管理コンテキストと`admin:write`が必要です。

**201応答または204応答で、変更が完了したことを示しますか？**
掲示板で 空の応答を正常に処理し、その後、ターゲット・ユーザーの管理対象オフィスを読み取ります。 ロールの効果が重要な場合は、ユーザーロールを個別に確認してください。

**保存したカーソルを次の同期チェックポイントとして使用できますか？**
このファミリは、カーソルのページ割り付けをパブリッシュしません。 サポートするAPIから返されるカーソルは、その要求シーケンスの継続であり、永続的な同期チェックポイントや削除フィードではありません。

**含める機能を持つオフィスユーザーまたはマネージャーを拡張できますか？**
これら6つの操作では、インクルードパラメータはパブリッシュされません。 メンバーに対しては個別のofficeユーザー読み取りを使用し、許可された`manager`および`account`の展開に対してはサポートユーザーAPIの詳細を読み取ります。

**空の200リストは、オフィスまたはユーザーが有効であることを示しますか？**
掲示板で `GET /managedOffices`に対してオフィスを確認し、`GET /users/{id}`でユーザーを確認し、関連する管理者UIの設定を確認します。 空のフィルター処理されたリストとIDチェックには、異なる目的があります。

**API参照で別の成功ステータスが表示された場合はどうすればよいですか？**
空のボディを使用して、構成を204、割り当てを201、削除を204として処理します。 これらの書き込みに対して参照にマネージドオフィス応答オブジェクトが表示されるとは考えないでください。 エンドポイントの確認手順を使用します。

## その他のリソース

- [Adobe Learning Managerデベロッパーマニュアル](https://experienceleague.adobe.com/ja/docs/learning-manager/using/integration/developer-manual)
- [Managed Office APIs in the US reference](https://learningmanager.adobe.com/docs/primeapi/v2/#!/managed_office)
- [米国Swagger APIリファレンス](https://learningmanager.adobe.com/docs/primeapi/v2/)
- [EU Swagger APIリファレンス](https://learningmanagereu.adobe.com/docs/primeapi/v2/)
- [APAC Swagger APIリファレンス](https://learningmanagerapac.adobe.com/docs/primeapi/v2/)
- [フランスのSwagger APIリファレンス](https://learningmanagerfr.adobe.com/docs/primeapi/v2/)
- [アクティブフィールドの設定](https://experienceleague.adobe.com/ja/docs/learning-manager/using/admin/user-management/active-fields)
- [ユーザーの追加とユーザーロールの管理](https://experienceleague.adobe.com/ja/docs/learning-manager/using/admin/user-management/add-users-user-groups)

アカウント地域のAPIリファレンスを使用し、承認されたテストデータで変更をテストし、結果のオフィスと役割を確認した後、運用ユーザーにワークフローを適用します。
