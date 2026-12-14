---
title: Adobe Learning Manager Skill API – デベロッパーガイド
description: スキルの定義とレベルの読み取り、学習者のスキル進捗状況の追跡、アプリケーションにおける学習者のスキルの関心事の管理を行います。
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: skill
endpoint_count: 8
http_methods:
  - GET
  - POST
  - DELETE
source-git-commit: ec9f7b8592f2b85937b45ed504c2c1465c9f8977
workflow-type: tm+mt
source-wordcount: '10727'
ht-degree: 1%
---

# Adobe Learning Manager Skill API – デベロッパーガイド

**地域の要求URL:**&#x200B;このガイドの要求例では、米国の地域を使用しています。 アカウントの地域を確認し、対応する地域のリクエストURLを使用します。 これらの例は米国の地域アカウントでテストされており、他の地域で個別にテストされたわけではありません。

**このガイドのすべての操作に適用される回答と制限**

- **エラーの形式。** APIエラー応答には、HTTPステータス、英語の`title`、および詳細を含む`source.info`メッセージが含まれます。 「オブジェクトが存在しません」というエラーの場合にのみ、`code`フィールドが返されます。 状態と`title`で一致します。
- **予期しないエラーです。** 予期しないサーバー側エラーが発生すると、タイトル`Generic Error. Check your input.`のHTTP 400が返されます
- **アクセストークンが拒否されました。** 無効、期限切れ、またはスコープが不十分なアクセストークンを持つ要求は、APIに到達する前に、HTTP 401およびタイトル`Execution Error`を持つ認証サービスによって拒否されます。
- **要求が多すぎます。** APIリファレンスに示されているリクエストレートは情報ラベルです。 強制レートはAdobe Learning Managerによって設定され、アカウント、アプリケーション、ユーザーによって異なる場合があります。 独自のレートを持たないオペレーションは、各ユーザーとHTTPメソッドに対して1つのリクエスト予算を共有できます。 制限を超える要求は、上記のエラー形式に従わないHTTP 429および本文`{"message":"429 Too many requests"}`で拒否されます。 応答には、`Retry-After` （待機する秒数）、`x-rate-limit` （設定された速度）、および`x-burst` （設定されたバースト）が含まれます。 `Retry-After`を待ってから、同時実行性を低くして、より低速で再試行してください。

**このガイドで使用されているエラー名です。** このガイドで大文字のエラー名を使用している場合は、応答で一致する`title`を探してください。 一部のエラーでは、英語のテキストがなく、大文字の名前そのものをタイトルとして返します（例： `FORBIDDEN`）。

| このガイドで使用されている名前 | 応答の`title` |
| --- | --- |
| `UNAUTHORIZED_ACCESS` | `Unauthorized Access` (HTTP 401) |
| `USER_MISMATCH` | `User mismatch` |
| `OBJECT_DOESNT_EXIST` | `Object doesn't exist` （`code`として返される） |
| `PAGE_LIMIT_OVER_MAX` | `Page limit exceeded` |
| `INCORRECT_FIELD_VALUE` | `Incorrect field value` |
| `FIELD_TYPE_INCORRECT` | `Field Type incorrect` |
| `BAD_REQUEST` | `Bad request. Check url, params and headers` |
| `ERROR_INTERNAL`, `ERROR_OTHER` | `An internal error occurred` |
| `MODEL_PATH_DOESNT_EXIST` | `Model path doesn't exist` |
| `TOO_LONG_MODEL_PATH` | `Model path too long` |

Adobe Learning Managerのスキルをアプリケーションに取り込むことができます。 Skill APIを使用すると、組織で定義されたスキルを表示したり、スキルレベルに対する各学習者の進行状況を表示したり、学習者が開発するスキルを記録したりできるため、ユーザーのエクスペリエンスで関連する学習を提案できます。

このガイドでは、学習者と管理者の両方のアクセスについて、APIリファレンスの&#x200B;**skill**&#x200B;グループに含まれる8つの操作について説明します。 操作ごとに、アクセス許可、パラメーター、要求と応答の例、`include`で要求できる関連情報、設定要件、トラブルシューティングの手順が表示されます。

**開始する前に：**&#x200B;アプリケーションを登録し、必要なアクセス許可を持つアクセストークンを取得します。 学習者データで使用する前に、テストアカウントでスキルの関心事を追加または削除するテスト要求。

[アカウント地域のSwagger API参照を開きます](#test-in-the-swagger-api-reference)。

## 目次

1. [スコープとリソースマップ](#scope-and-resource-map)
2. [クイックリファレンスとロールマトリックス](#quick-reference-and-role-matrix)
3. [管理者、作成者、統合の設定の依存関係](#admin-author-and-integration-setup-dependencies)
4. [認証、地域、プライバシー、書き込みの安全性](#authentication-regions-privacy-and-write-safety)
5. [規則、識別子、ページ割り付け、制限](#conventions-identifiers-pagination-and-limits)
6. [リソースフィールドとリレーションシップリファレンス](#resource-field-and-relationship-reference)
7. [エンドポイント1: GET /skills](#endpoint-1)
8. [エンドポイント2: GET /skills/{id}](#endpoint-2)
9. [エンドポイント3: GET /skillInterest/search](#endpoint-3)
10. [エンドポイント4: GET /users/{userId}/skillInterest](#endpoint-4)
11. [エンドポイント5: POST /users/{userId}/skillInterest/{id}](#endpoint-5)
12. [エンドポイント6: DELETE /users/{userId}/skillInterest/{id}](#endpoint-6)
13. [エンドポイント7: GET /users/{userId}/userSkills](#endpoint-7)
14. [エンドポイント8: GET /users/{userId}/userSkills/{id}](#endpoint-8)
15. [エラーのトラブルシューティング](#troubleshoot-errors)
16. [重要な使用上の注意](#important-usage-notes)
17. [共通ワークフローの作成](#build-common-workflows)
18. [問題を解決してローンチの準備をする](#resolve-issues-and-prepare-for-launch)
19. [CSV に関する FAQ](#faq)
20. [その他のリソース](#additional-resources)

正確なJSONキーと関連情報の段階的な展開については、[インクルードを使用して関連情報を取得](#use-include-to-retrieve-related-information)を参照してください。

## スコープとリソースマップ

API参照の&#x200B;**skill**&#x200B;グループには、3種類の情報が含まれています。 それぞれが異なる質問に回答するため、アプリケーション内で個別に使用してください。

| 面グラフ | 操作 | 答えを尋ねる |
| --- | --- | --- |
| スキルの定義 | `GET /skills`, `GET /skills/{id}` | 組織で定義されているスキルとレベル、および各レベルで必要な要件は何ですか？ |
| スキルの関心事 | `GET /skillInterest/search`、`GET /users/{userId}/skillInterests`、`POST`および`DELETE /users/{userId}/skillInterest/{id}` | 学習者はどのようなスキルを習得したいと考えていますか？ |
| ユーザースキル | `GET /users/{userId}/userSkills`, `GET /users/{userId}/userSkills/{id}` | 学習者がスキルレベルに到達するまでに到達したレベルはどれくらいですか？ |

### 重要な用語

- **スキル(`skill`)**：管理者が作成したスキル定義（例： 「データ可視化」）。 名前、オプションの説明、状態、および1つ以上のレベルを持ちます。 スキルの定義は、学習者の進捗状況を記録するものではありません。
- **スキルレベル(`skillLevel`)**：名前、レベル番号、取得に必要な単位(`maxCredits`)、およびオプションのバッジを含む、スキルの1レベル。 管理者アプリでは、スキルに最大3つのレベルを設定できます。
- **ユーザースキル(`userSkill`)**: 1つのスキルレベルに対する学習者の記録です。 学習者が獲得した単位(`pointsEarned`)、記録の作成日、およびレベルの達成日が表示されます。 学習者は、登録している学習を通じて、または管理者がスキルを割り当てたときに、スキルに関連付けられます。
- **スキルの関心事(`userSkillInterest`)** ：学習者が達成したいと話したスキルです。 関心が単位を授与せず、学習者を何かに登録せず、スキルの達成を証明するものではありません。
- **管理者定義のスキル(`ADMIN_DEFINED`)**: Adobe Learning Managerアカウントで定義されているスキルです。コンテンツプロバイダーからアカウントのスキルリストにインポートされたスキルも含まれます。
- **業界に合わせたスキル(`INDUSTRY_ALIGNED`)**: Adobe Learning Managerがスキルの関心事や推奨事項に使用する、業界スキルリストのスキルです。 アカウントのスキル定義に含まれていないため、`GET /skills`には表示されません。 業界に合わせたスキルは、使用する前にアカウントで有効にする必要があります。
- **単位**:スキルレベルにマップされた学習を完了することによって学習者が獲得するスキル単位。 スキルクレジットはゲーミフィケーションポイントではありません。

## クイックリファレンスとロールマトリックス

すべてのパスは、**/primeapi/v2**&#x200B;が続く地域ホストに対する相対パスです。 パスとパラメーター名では、大文字と小文字が区別されます。 「未公開」とは、API参照にその役割のレートが記載されていないことを意味します。 操作が無制限であるという意味ではありません。

| # | 操作 | 学習者のコンテキスト | 管理コンテキスト | 学習者レート | 主な制限 |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /skills` | 学習者:read | 管理者:read | 50 rpm | 学習者のスキルではなく、定義を返します。 |
| 2 | `GET /skills/{id}` | 学習者:read | 管理者:read | 20 rpm | アカウントにスキルが存在し、少なくとも1つのレベルを持っている必要があります |
| 3 | `GET /skillInterest/search` | 学習者:read | 管理者:read | 15 rpm | 必要な関心の種類；アクティブなスキルのみ；カーソルページング |
| 4 | `GET /users/{userId}/skillInterests` | 学習者:read | 管理者:read | 15 rpm | 必要な関心のタイプ。学習者は自分のタイプのみを読み取ることができます。 |
| 5 | `POST /users/{userId}/skillInterest/{id}` | 学習者:write | 管理者:write | 15 rpm | クエリパラメーターのみ（本体なし）。学習者は自分のもののみを追加できます。 |
| 6 | `DELETE /users/{userId}/skillInterest/{id}` | 学習者:write | 管理者:write | 15 rpm | クエリパラメーターのみ、ボディなし。結果を読み取りで確認します。 |
| 7 | `GET /users/{userId}/userSkills` | 学習者:read | 管理者:read | 20 rpm | 学習者は自分のIDのみを読み取ることができます。IDはパスユーザーに属している必要があります。 |
| 8 | `GET /users/{userId}/userSkills/{id}` | 学習者:read | 管理者:read | 15 rpm | ユーザーのスキルIDは、パスユーザーに属している必要があります |

APIリファレンスは、学習者レートのみを公開します。 これらの操作の管理者レートは公開されません。 アカウント、アプリケーション、およびゲートウェイの制限は引き続き適用できます。

### 不明確な承認規則

- **両方の役割が各操作に対して一覧表示されていますが、管理者の役割は学習者の役割のスーパーセットではありません。** 各ロールは個別にチェックされます。 学習者トークンは管理者権限を使用して操作を呼び出すことができず、管理者トークンは学習者専用動作のロックを解除しません。
- スキルの関心事とユーザースキルに関する&#x200B;**学習者の電話は自己専用**&#x200B;です。 パスの`userId`は、ログインしている学習者自身のユーザーIDである必要があります。 `GET /user`を使用して検索してください。
- **管理者の呼び出しはアカウント**&#x200B;内の任意のユーザーを対象にできますが、渡すレコードIDは引き続きパス内のユーザーに属している必要があります。
- `GET /skills`の&#x200B;**`filter.excludeSkillInterest`は、常に発信者自身の興味を利用します。** 管理者トークンは、作業中の学習者の関心事ではなく、管理者の関心事を参照します。
- **スコープは、アカウントロールではなく、アプリケーションに付与されたOAuth権限です。** 管理者アプリで管理者の役割を持つユーザーは、引き続き管理者呼び出しの管理者範囲を含むアクセストークンが必要です。

## 管理者、作成者、統合の設定の依存関係

### スキルの設定

1. **管理者：**&#x200B;管理者アプリの左側のペインで&#x200B;**スキル**&#x200B;を選択します。 **追加/スキルを追加**&#x200B;で各スキルを作成し、名前と説明を指定します。最大3つのレベルを追加し、各レベルのクレジットを設定します。オプションで各レベルのバッジを選択します。 これらのAPIでは、レベルのないスキルは返されません。
2. **管理者：**&#x200B;スキルページの&#x200B;**アクティブ**&#x200B;タブと&#x200B;**廃止済み**&#x200B;タブを使用して、スキルのライフサイクルを管理します。 廃止されたスキルは、再公開されるまで、新しいコースや作業計画書に関連付けたり、学習者に割り当てたりすることはできません。 既存の関連付けは影響を受けません。 削除できるのは、関連付けられた学習者、コース、作業計画書を持たない、撤回されたスキルのみです。
3. **作成者：**&#x200B;コースやその他の学習目標にスキルレベルと単位を割り当てます。 コースで、**設定/コーススキル**&#x200B;を使用します。 学習者は、スキルレベルにマッピングされた学習を完了すると、スキルクレジットを獲得します。
4. **管理者：**&#x200B;オプションで、[スキル]ページから学習者またはユーザーグループに直接スキルを割り当てることができます。
5. **管理者：**&#x200B;コンテンツプロバイダーからスキルをインポートすると（**設定/一般/スキルのインポート**）、インポートされたスキルがアカウントの管理者定義スキルに追加されます。 これらは業界に合わせたスキルではありません。
6. **管理者：**&#x200B;アプリケーションが`INDUSTRY_ALIGNED`関心の種類を提供する前に、業界に合わせたスキルがアカウントで有効になっているかどうかを確認してください。 不明な場合は、Adobe Learning Managerサポート担当者にお問い合わせください。
7. **統合管理者：**&#x200B;必要なスコープのみを使用してアプリケーションを登録してください。学習者側のエクスペリエンスを使用する場合は学習者:readと学習者:write、信頼できる管理用バックエンドを使用する場合は管理者:readと管理者:writeです。

### 構成からAPIへの依存関係マップ

| 所有者/設定 | APIへの影響 | 統合ルール |
| --- | --- | --- |
| 管理者：スキルとレベル | `/skills`に表示されるスキル、レベル、クレジット、バッジ | 定義をハードコーディングするのではなく、APIから定義を読み取ります。レベルのないスキルは返されません。 |
| 管理者：アクティブ/廃止済み状態 | `filter.activeSkillsOnly=true`を送信しない限り、`GET /skills`様から撤回されたスキルが返されます | 学習者に選択肢を提供するときにアクティブなスキルをフィルター |
| 管理者：レベルバッジ | `skillLevel.relationships.badge`と学習者の獲得分： `userBadge` | 設定済みのバッジは獲得済みの賞ではありません |
| 作成者：コースのスキルと単位 | 学習者が`userSkill.pointsEarned`に向けて獲得するクレジット | 学習者がレベルを達成できない場合は、作成者にクレジットの確認を依頼します。 |
| 管理者：学習者へのスキルの割り当て | 学習者が持つレコード`userSkill`の種類 | ユーザーのスキルは、クレジットが獲得される前に存在することができます |
| 管理者：業界に合わせたスキルの有効化 | `INDUSTRY_ALIGNED`件の要求が成功したかどうか | 無効にすると、すべての`INDUSTRY_ALIGNED`リクエストで読み取りを含むエラーが返されます |
| 管理者：コンテンツプロバイダーからスキルを読み込む | 読み込まれたスキルは、管理者が定義したスキルとして動作します | これらのスキルに`ADMIN_DEFINED`を使用 |
| 統合管理者：アプリケーションのスコープ | トークンが呼び出すことができるロールの操作 | アプリケーションが必要とするスコープのみを要求します |

### UIとAPIの境界

これらのAPIは、スキル定義と学習者のスキルレコードを読み取り、スキルの関心事を管理します。 スキルの作成、編集、廃止、削除、レベルや単位の変更、学習者へのスキルの割り当て、単位の付与は行いません。 これらのタスクには、管理者アプリと作成者アプリを使用します。

## 認証、地域、プライバシー、書き込みの安全性

このガイドのすべての操作では、OAuthベアラートークンを使用します。 読み取り操作には、学習者:readまたは管理者:readが必要です。また、関心のある追加および削除操作には、各エンドポイントに示すように、学習者:writeまたは管理者:writeが必要です。 API参照で選択した役割によって、表示される操作と説明が変更されますが、既存のトークンの権限は変更されません。

### Swagger APIリファレンスのテスト

Adobe Learning Managerアカウントをホストする地域の参照を開きます。 承認とAPI要求には、同じ地域ホストを使用します。 使用する地域が不明な場合は、管理者にアカウントのログイン地域の確認を依頼してください。

| アカウント領域 | Swagger APIリファレンス | APIホスト |
| --- | --- | --- |
| 米国 | [US Swagger API参照を開く](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| EU | [EU Swagger API参照を開く](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [APAC Swagger API参照を開く](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| フランス | [France Swagger API参照を開く](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

スキルの操作、パラメーター、モデルは、3つのリージョンすべてで同じです。

1. **役割の選択**&#x200B;で、エンドポイントの指定に従って&#x200B;**学習者**&#x200B;または&#x200B;**管理者**&#x200B;を選択します。 「**認証**」を選択し、一致するアカウントにログインします。 API参照で役割を選択すると、表示されるエンドポイントが変更されます。アプリケーションに追加の権限が付与されることはありません。
2. **skill**&#x200B;を展開し、テストするエンドポイントを開きます。 必要なパスとクエリの値を入力します。 JSONリクエスト本文を受け入れるスキル操作はありません。
3. **Try it Out!**&#x200B;を選択します。 をクリックしてリクエストを送信します。 **要求のURL**、生成された&#x200B;**Curl**&#x200B;の値、および応答の状態と本文を同じページで確認してください。 リクエストURLがアカウントの地域ホストを使用していることを確認します。
4. 共有する前に、リクエストURL、Curl値、または応答からアクセストークンと個人データを削除します。

**重要：** POSTおよびDELETEの操作には、テストアカウントとテスト学習者を使用してください。 **お試しください！** 実際のリクエストを送信し、学習者のスキルの関心事を変更します。

### ヘッダー

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

このグループの操作は要求本文を送信しないため、`Content-Type`ヘッダーは必要ありません。

### プライバシーと最小権限

- ログインした学習者に対して学習者トークンを使用して、各学習者のアクセス権を個人に保持します。 1つの共有学習者トークンを使用して、他のユーザーのデータを提供しないでください。
- 管理者トークンを信頼されたバックエンドに保持します。 ユーザーIDを受け入れ、Administratorトークンを使用して転送するエンドポイントは表示しないでください。
- 学習者のスキル、進捗状況、関心事は個人情報です。 学習者と組織が許可したユーザーにのみ表示し、ログは最小限に抑えてください。
- エラー応答には、`source.debugInfo`の要求URLを含めることができます。 診断を共有する前に、ユーザーIDとトークンを削除します。

### 変化を安全に治療する

スキルの関心事を追加または削除すると、学習者のプロファイルが変更され、推奨事項が変更される可能性があります。

- どちらの要求にも重複防止キーがありません。 同じ関心事を2回追加するとエラーが返され（「このスキルの関心事はユーザーに既に追加されています」）、存在しない関心事を削除するとエラーが返されます。
- タイムアウトまたは不明確な結果が発生した場合は、変更を再送信する前に、学習者の`GET /users/{userId}/skillInterests`の関心をお読みください。
- DELETEが成功すると、空のbodyを持つHTTP 200が返されますが、そのレスポンス自体は興味が取り除かれたことを証明するものではありません。 結果は常に読み取り結果で確認してください。
- HTTP 400レスポンスは、リクエストまたはデータの問題を記述します。 リクエストを再度送信する前に、修正してください。

## 規則、識別子、ページ割り付け、制限

### 識別子とリソースエンベロープ

APIが返すとおりに文字列IDを使用します。 スキルリソースは、次のIDフォームを使用します。

| リソース | IDフォーム | 例 |
| --- | --- | --- |
| `skill` （管理者定義） | 数値文字列 | `"41002"` |
| `skill` （業界に合わせた、リレーションシップ内） | `external:`の後に数値 | `"external:903417"` |
| `skillLevel` | アンダースコアで結合されたスキルIDとレベル | `"41002_1"` |
| `userSkill` | ユーザーID、スキルID、レベル（アンダースコアで結合） | `"10234567_41002_1"` |
| `userSkillInterest` | 接頭辞のないスキルのID | `"41002"`または`"903417"` |
| `skillInterestSearchResult` | 検索で返されるスキルのID | `"41002"` |
| `learningObject` （ユーザーとスキルの関係） | 接頭辞と番号を入力 | `"course:5503321"`, `"learningProgram:88012"` |

IDを構築するのではなく、応答からIDをコピーします。 特に、関心を追加または削除するためのパス`{id}`は、ベアスキル番号です。 `external:`プレフィックスは追加しないでください。APIは業界に合わせたスキルにプレフィックスを追加します。

一般的な単一リソースの応答は次のようになります。

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/skills/41002"
  },
  "data": {
    "id": "41002",
    "type": "skill",
    "attributes": {
      "name": "Data Visualization",
      "description": "Present data clearly with charts and dashboards.",
      "state": "Active"
    },
    "relationships": {
      "levels": {
        "data": [
          {"id": "41002_1", "type": "skillLevel"},
          {"id": "41002_2", "type": "skillLevel"}
        ]
      }
    }
  }
}
```

リストの応答は`data`を配列として返します。 値を持たない属性は、`null`として返されるのではなく応答から除外されるので、すべての属性をオプションとして扱います。

### リクエストの本文

8つの操作のいずれもJSONリクエスト本文を受け入れません。

| 操作 | 形式をリクエスト | 重要ルール |
| --- | --- | --- |
| `POST /users/{userId}/skillInterest/{id}` | パス値と1つのクエリパラメーターです。**本文なし** | `filter.skillInterestTypes`は必須です |
| `DELETE /users/{userId}/skillInterest/{id}` | パス値と1つのクエリパラメーターです。**本文なし** | `filter.skillInterestTypes`は必須です |
| すべてのGET操作 | パス値とクエリパラメーター； **本文なし** | クエリパラメーターを本文に移動しない |

### ページネーション

| リスト | 続行 | 既定の並べ替え | メモ |
| --- | --- | --- | --- |
| `GET /skills` | `page[offset]`および`page[limit]` | `name` | `ids`は要求されたスキルを返します。ページングは行いません |
| `GET /skillInterest/search` | `page[cursor]`および`page[limit]` | 検索サービスによって設定されます（`sort`パラメーターはありません） | `links.next`からカーソルを戻す |
| `GET /users/{userId}/skillInterests` | `page[offset]`および`page[limit]` | `dateCreated` | 必要な利息タイプ |
| `GET /users/{userId}/userSkills` | `page[offset]`および`page[limit]` | `dateAchieved` | `ids`は要求されたレコードを返しますが、ページングは行いません |

このグループのすべてのリストの学習者トークンと管理者トークンのページ割り当てスキームは同じです。

- **オフセットリスト：**&#x200B;が存在する場合は`links.next`に従います。 `next`リンクは、ページがいっぱいの場合に返されるので、合計がページサイズの倍数の場合、最後の`next`リンクは空のページを返します。 空の`data`配列を末尾として扱います。 `ids`が送信されると、`next`リンクは返されません。
- **カーソルリスト（検索）:**&#x200B;は`links.next`に従うか、`page[cursor]`の値を変更せずに戻します。 カーソルが不透明です。作成したり編集したりしないでください。
- 残りのページを読み取る間、同じフィルター、並べ替え、パスの挿入、ページサイズを維持し、いずれかのページを変更した場合は、最初のページから再開します。
- **カーソルまたはオフセットは保存された同期位置ではありません。** スケジュールされた実行ごとに新しいシーケンスを開始し、リソースの種類とIDによって重複を削除します。変更リストでは、すべてのレコードが1回だけ返されるとは想定しません。 同じカーソルまたは`next`リンクが2回返された場合は停止します。

### ページ制限、バッチ制限およびレート単位

- API参照では、`page[limit]`の既定値と最大値が10と示されています。 `page[limit]=10`を標準のページサイズとして使用します。
- このグループ内のオフセットリストでは、`include`が使用されていない場合、1ページあたり最大100件のレコードを受け入れます。 `include`の要求は10に制限されています。 値が大きいほど`PAGE_LIMIT_OVER_MAX`が返されます（「ページ制限を超えました」）。 より大きなページは確認されていないため、検索操作は10に設定してください。
- `page[offset]`と`page[limit]`を負の値にすることはできません。 これらのリストに対して固定オフセット上限は公開されませんが、スキャンは制限されたままになります。
- `ids`では、`GET /skills`と`GET /users/{userId}/userSkills`のコンマ区切り値を最大10個まで使用できます。 繰り返された値が再びカウントされます。 大きなバッチでは、「一度に渡すことができるIDの最大数は10です」が返されます。 ページサイズが大きくなっても、この上限は増えません。
- 各`include`パスには、最大7つのドット区切りのセグメントを設定できます。
- `GET /users/{userId}/userSkills`の`restrictPageLimitIncludes`は無効です。 未設定のままにしておきます。
- 指定できる値では、大文字と小文字が区別されます。 `ADMIN_DEFINED`は動作します。`admin_defined`は拒否されました。

各エンドポイントセクションには、学習者レートが一覧表示されます。 **rpm**&#x200B;は1分あたりのリクエスト数を意味します。 公開された管理者レートがない場合でも、無制限に使用できるわけではありません。 返されたら`Retry-After`を優先し、同時実行性を減らし、制限に制限されたバックオフを使用します。

### 関連情報を含める

`include`でリレーションシップ名を使用します。 スキルには`levels`、スキルレベルには`skill`と`badge`、ユーザースキルには`skill`、`skillLevel`、`learningObject`、`learnerBadge`と`user`、スキルの関心事には`skill`、`user`と`userSkills`があります。

```text
/skills/41002?include=levels
/skills?page[limit]=10&include=levels,levels.badge
/users/10234567/userSkills?page[limit]=10&include=skill,skillLevel
/users/10234567/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&page[limit]=10&include=skill,userSkills
```

各行には、URLの変更のみが表示されます。 それでも、すべてのリクエストには承認ヘッダーと正しい学習者または管理者コンテキストが必要です。

### 関連情報を取得するにはincludeを使用します

**注意：**&#x200B;例では、サンプルIDを使用し、応答を短縮しています。 IDをアカウントの値に置き換えます。 受け取るフィールドおよび関連情報は、呼び出し元の権限およびアカウント設定によって異なります。

#### includeを追加する前に読み取るJSONキー

| 質問 | 単一リソースの応答 | リストの応答 |
| --- | --- | --- |
| 主なリソースはどこにありますか？ | **データ** | **data[]**&#x200B;の各エントリ、data[0]は1つの例にすぎず、全体の結果ではありません |
| これはどんなリソースですか？ | **data.type** | **データ[インデックス].種類** |
| IDはどこにありますか？ | **data.id** | **データ[インデックス].id** |
| 通常のフィールド値はどこにありますか？ | **data.attributes** | **データ[インデックス].属性** |
| 関係の結び付きはどこにありますか？ | `data.relationships.<relationship>.data` | `data[index].relationships.<relationship>.data` |
| 完全な関連リソースはどこにありますか？ | 最上位レベルの&#x200B;**含まれる[]** | 同じ最上位レベルの&#x200B;**が含まれています[]**。すべてのプライマリレコードによって共有されます |
| 次のページはどこにありますか。 | 適用外 | **links.next**、存在する場合 |

リレーションシップの`data`は、1つの`{type, id}`オブジェクトか、それらのオブジェクトの配列か、または存在しません。 リンケージオブジェクトは、完全な関連リソースではありません。 関連するリソースのフィールドを読み取るには、`included`で&#x200B;**型とIDの両方がリンケージ**&#x200B;と一致するエントリを見つけ、その`attributes`を読み取ります。 `included`のエントリの位置に依存しないでください。

#### 最初にクリーンコールを行い、その後で意図的に拡張する

1. エンドポイント&#x200B;**をinclude**&#x200B;なしで呼び出し、役割、プライマリ`data.type`、必要な属性、および返されるリレーションシップリンケージを確認します。
2. エンドポイントのパラメーターテーブルを確認して、自分のロールに対して`include`を受け入れることを確認してください。
3. **one**&#x200B;の関係名（例： `include=levels`）をスキルに追加します。 既存のフィルター、並べ替え、ページサイズを維持します。 URLにクエリ文字列がない場合は`?include=`を使用し、既にクエリ文字列がある場合は`&include=`を使用します。
4. `relationships.<name>.data`をプライマリリソースで読み取り、**（型、ID）**&#x200B;によって各リンケージを`included`に一致させ、一致したリソースの`attributes`を読み取ります。
5. さらに一歩進むには、一致したリソースの独自のリレーションシップを調べ、パスをドットと&#x200B;**次のリレーションシップ名**&#x200B;で拡張します（例： `levels.badge`）。 リレーションシップ名のみを使用し、型、ID、または属性名は使用しないでください。
6. 必要な情報に対してのみ、この手順を繰り返します。 各パスには、最大7つのセグメントを設定できます。

応答は&#x200B;**flat**&#x200B;のままです。パスが深いほど、同じ最上位レベルの`included`配列にエントリが追加されます。 スキルレベルは、そのスキル内にネストされません。

#### パスの文法：関係名のみ

| 値を含める | 意味 |
| --- | --- |
| **レベル** | スキルから、そのスキルレベルを返す |
| **levels,levels.badge** | レベルおよび各レベルに設定されたバッジを返します |
| **skill,skillLevel** | ユーザーのスキルによる2つの兄弟関係 |
| **skillLevel.badge** | ユーザースキルでレベルに従い、次にレベルの設定済みバッジに従います |
| **learnerBadge.badge** | ユーザーのスキルから、学習者の獲得バッジに従い、次にバッジの定義に従います |
| **userSkills.skillLevel** | スキルの関心事から、学習者のユーザースキルをフォローし、次に各レベルをフォローします |
| **data.relationships.levels** | 間違い：応答キーにセグメントが含まれていません |
| **levels.attributes.maxCredits** | 間違っています： `maxCredits`はレベルを解決した後に読み取る属性です |
| **skillLevels** | 間違っています：スキルの関係は`levels`という名前です |

コンマは「この個別のパスも含める」という意味です。 ドットは「この関係に沿って続行」を意味します。

#### 8つのスキル操作すべてのサポートを含める

| # | 操作 | 承認済みを含める | 1つ目の、より深い拡張 | 検査するJSONリンケージ |
| --- | --- | --- | --- | --- |
| 1 | GET/スキル | 学習者と管理者 | `levels`、次に`levels.badge` | data[].relationships.levels.data[] |
| 2 | GET /skills/{id} | 学習者と管理者 | `levels`、次に`levels.badge` | data.relationships.levels.data[] |
| 3 | GET /skillInterest/search | どちらのロールにも受け入れられません | 含めない。各結果は`id`、`type`、および`name`のみです | data[].attributes.name |
| 4 | GET /users/{userId}/skillInterest | 学習者（自分自身）と管理者 | `skill`、`userSkills`、次に`userSkills.skillLevel`、`skill.levels` | data[].relationships.skill.dataおよびuserSkills.data[] |
| 5 | POST /users/{userId}/skillInterest/{id} | 同意されていません | インクルードしません。成功の応答は空です | 操作4で結果を読み込む |
| 6 | DELETE /users/{userId}/skillInterest/{id} | 同意されていません | インクルードしません。成功の応答は空です | 操作4で結果を読み込む |
| 7 | GET /users/{userId}/userSkills | 学習者（自分自身）と管理者 | `skill`、`skillLevel`、`learningObject`、`learnerBadge`、次に`skillLevel.badge`、`learnerBadge.badge` | data[].relationships.skillLevel.data |
| 8 | GET /users/{userId}/userSkills/{id} | 学習者（自分自身）と管理者 | 操作7と同じ | data.relationships.skillLevel.data |

検索操作では、拒否ではなく`include`値が無視されます。 当てにするな。

#### スキルの例A：簡潔なスキルの読み上げ

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills/41002
Authorization: Bearer <learner-or-admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

回答は、[識別子とリソースエンベロープ](#identifiers-and-resource-envelopes)に表示されるスキルです。 **data.type = skill**&#x200B;および&#x200B;**data.attributes.name**&#x200B;を読み取ります。 レベルは、**data.relationships.levels.data[]**&#x200B;のリンケージとしてのみ表示されるので、まだクレジットを読み取ることはできません。

#### スキルの例B：レベルを解決する

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills/41002?include=levels
Authorization: Bearer <learner-or-admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "41002",
    "type": "skill",
    "attributes": {
      "name": "Data Visualization",
      "state": "Active"
    },
    "relationships": {
      "levels": {
        "data": [
          {"id": "41002_1", "type": "skillLevel"},
          {"id": "41002_2", "type": "skillLevel"}
        ]
      }
    }
  },
  "included": [
    {
      "id": "41002_1",
      "type": "skillLevel",
      "attributes": {
        "level": "1",
        "name": "Beginner",
        "maxCredits": 10
      },
      "relationships": {
        "skill": {"data": {"id": "41002", "type": "skill"}},
        "badge": {"data": {"id": "7701", "type": "badge"}}
      }
    },
    {
      "id": "41002_2",
      "type": "skillLevel",
      "attributes": {
        "level": "2",
        "name": "Proficient",
        "maxCredits": 25
      },
      "relationships": {
        "skill": {"data": {"id": "41002", "type": "skill"}}
      }
    }
  ]
}
```

**data.relationships.levels.data[]**&#x200B;の各エントリで、**type = skillLevel**&#x200B;および同じ&#x200B;**id**&#x200B;を持つ`included`エントリを見つけ、`attributes.name`および`attributes.maxCredits`を読み取ります。 レベル2にはバッジが構成されていないため、レベル2に`badge`リレーションシップがありません。

#### スキル例C：設定されたバッジの追加

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills/41002?include=levels,levels.badge
Authorization: Bearer <learner-or-admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

応答は、**type = badge**&#x200B;および&#x200B;**id = 7701**&#x200B;のエントリを`included`に追加し、`name`、`imageUrl`、`state`などの属性を指定します。 各ステップで一致する（種類、ID）バッジ→チェーン&#x200B;**スキル→レベル**&#x200B;に従います。 このバッジは、レベルの設定済みバッジです。 学習者によって獲得されたことを意味するものではありません。学習者の獲得バッジは、ユーザースキルに関する`learnerBadge`の関係です。

#### ユーザースキルの例：レベルと学習の解決

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/userSkills?page[offset]=0&page[limit]=10&include=skillLevel,skillLevel.skill,learningObject
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

1. 各&#x200B;**data[]**&#x200B;エントリ（型`userSkill`）の`attributes.pointsEarned`と`attributes.dateAchieved`を読み取ります。
2. **relationships.skillLevel.data**&#x200B;を`included`の`skillLevel`までフォローし、`maxCredits`を読んで進行状況を比較してください。
3. そのレベルから、**relationships.skill.data**&#x200B;に従って`skill`に移動し、`name`を読みます。
4. **relationships.learningObject.data**&#x200B;は`learningObject`リンクの配列です。 この1つのタイプは学習の種類によって共有されるため、IDプレフィックス（`course:`または`learningProgram:`）と含まれるリソースの`attributes.loType`によって、それぞれのタイプが通知されます。

#### スキルの関心事の例：同じスキル関係の2つのシェイプ

利息の`skill`関係は、両方の利息の種類の`skill`リソースを指していますが、リソースの外観は異なります。

| 利息タイプ | `relationships.skill.data.id` | `include=skill`の戻り値 |
| --- | --- | --- |
| `ADMIN_DEFINED` | `"41002"` | `name`様、`description`様、`state`様および`levels`様のアカウントのスキル |
| `INDUSTRY_ALIGNED` | `"external:903417"` | `name`のスキルのみ。レベルはなく、アカウントのスキルではありません |

（タイプ、ID）でリンケージを一致させ、どの属性が存在するかをチェックします。管理者が定義したシェイプと仮定する必要はありません。 `userSkills`は、管理者が定義した関心事に対してのみ返されます。

#### データが見つからないため、サポートされていません

- `included`キーを使用しないクリーンな応答は正常です。
- 不明なリレーションシップ名が`MODEL_PATH_DOESNT_EXIST`を返しました（「モデルパスが存在しません」）。 7つ以上のセグメントを持つパスは`TOO_LONG_MODEL_PATH`を返します（「モデルパスが長すぎます」）。
- `include`の要求は、1ページあたり10レコードに制限されています。
- 関連するリソースを読み込めない場合でも、応答は成功します。 そのリンケージを省略するか、`included`エントリなしでリンケージを保持し、`meta.errors`エントリを追加できます（`FEW_RESOURCE_LOAD_FAILED`、「一部のリソースを読み込めませんでした」）。 依存する前に`included`のすべてのリンクを比較してください。
- 有効なインクルードパスでは、追加の権限は付与されません。 たとえば、`include=user`は引き続き呼び出し元の役割とプライバシーの規則に従います。

## リソースフィールドとリレーションシップリファレンス

リソースモデルは、学習者トークンと管理者トークンで同じです。 モデルにリストされたフィールドは、特定の応答に存在しない場合があるため、すべての属性をオプションとして扱います。 これらのフィールドは、Skill APIを通じて変更することはできません。

### スキル(`skill`)

| 属性 | タイプ | 利用可能 | 概要 |
| --- | --- | --- | --- |
| `name` | string | 両方 | スキルの名前 |
| `description` | string | 両方 | スキルの説明。スキルに説明がない場合は存在しません。 |
| `state` | string | 両方 | 保持されている定義の「アクティブ」、「撤回済み」、「削除済み」など、スキルの現在の状態。 選択対象のスキルを提示する前に、返される状態を確認してください |

| 関連付け | ターゲット/説明 |
| --- | --- |
| `levels` | skillLevel[]:スキルに対して定義されたレベル |

### スキルレベル(`skillLevel`)

| 属性 | タイプ | 利用可能 | 概要 |
| --- | --- | --- | --- |
| `level` | string | 両方 | レベル番号を文字列で指定します（例： `"1"`） |
| `name` | string | 両方 | スキルレベルの名前 |
| `maxCredits` | 数値 | 両方 | レベルを達成するために必要な単位。 10進数値を指定できます |
| `type` | string | 両方 | API参照にリストされているが、現在返されていない |

| 関連付け | ターゲット/説明 |
| --- | --- |
| `skill` | スキル：このレベルが属するスキル |
| `badge` | バッジ：このレベルに設定されたバッジ（存在する場合） |

### ユーザーのスキル(`userSkill`)

| 属性 | タイプ | 利用可能 | 概要 |
| --- | --- | --- | --- |
| `pointsEarned` | 数値 | 両方 | このレベルでユーザーが獲得したスキル単位。 ゲーミフィケーションポイントではありません |
| `dateCreated` | string | 両方 | ユーザーのスキルレコードが作成されたとき、ISO 8601形式。 APIリファレンスでは「スキルの関心事の作成日」と記述されていますが、これはユーザースキルに属しています |
| `dateAchieved` | string | 両方 | ユーザーがISO 8601形式でレベルを達成した場合。 レベルが達成されていない場合は存在しません |

| 関連付け | ターゲット/説明 |
| --- | --- |
| `skill` | スキル：スキル |
| `skillLevel` | skillLevel：このレコードが追跡するレベル |
| `user` | ユーザー：レコードが属するユーザー |
| `learningObject` | learningObject[]:ユーザーが登録されているこのスキルレベルにマップされたコースと学習プログラム |
| `learnerBadge` | userBadge：このレベルにバッジがある場合に、ユーザーが獲得したバッジです |

### スキルの関心事(`userSkillInterest`)

| 属性 | タイプ | 利用可能 | 概要 |
| --- | --- | --- | --- |
| `dateCreated` | string | 両方 | 関心事が追加されたとき、ISO 8601形式 |
| `externalSkillName` | string | 両方 | 業界に合わせたスキルの名前。 `INDUSTRY_ALIGNED`の関心事についてのみ返され、管理者トークンでは返されない場合があります。フォールバックとして`include=skill`を使用してください |
| `source` | string | 両方 | 関心事がどのように追加されたかを示します。 返された値を表示します。許可された値は公開されません。 |

| 関連付け | ターゲット/説明 |
| --- | --- |
| `skill` | スキル：関心のあるスキル（業界に合わせたスキルのプレフィックス`external:`） |
| `user` | ユーザー：関心を持つ学習者 |
| `userSkills` | userSkill[]：このスキルに対する学習者のユーザースキルです。 管理者が定義した関心事のみ。空白にすることができます。 |

### スキルの関心事の検索結果(`skillInterestSearchResult`)

| 属性 | タイプ | 利用可能 | 概要 |
| --- | --- | --- | --- |
| `name` | string | 両方 | 一致するスキルの名前 |

このリソースにはリレーションシップがありません。 関心事を追加する場合は、その`id`を`{id}`パス値として使用します。

### 解釈上の注意

- **スキルの定義は学習者レコードではありません。** `GET /skills`は、学習者を含むすべての呼び出し元のアカウントでスキルを一覧表示します。 学習者が持っているスキルは表示されません。 それには`userSkills`を使用します。
- **進捗状況と達成度** `userSkill.pointsEarned`とレベルの`maxCredits`を比較して、進行状況を表示します。 現在の`dateAchieved`は、レベルが達成されたことを意味します。
- **関心は実績ではありません。** 管理者が定義した関心事には空の`userSkills`関係を設定できますが、業界に合わせた関心事には設定できません。
- **構成済みのバッジは、獲得されたバッジではありません。** `skillLevel.badge`は、レベルのバッジ定義です。 `userSkill.learnerBadge`は学習者の取得賞です。
- **廃止および削除された定義は引き続き表示できます。** `GET /skills`では、これらの状態は既定で除外されません。 選択に`filter.activeSkillsOnly=true`を使用します。読み取り可能な定義は、新しい対象の対象である必要はありません。

## エンドポイント1

**GET /スキル**

アカウント内のスキル定義と、リクエストに応じたレベルをリストアップします。 これを使用して、スキルカタログ、フィルター、関心事ピッカーを構築します。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 学習者:read | 50 rpm |
| 管理者 | 管理者:read | 未公開 |

### パラメーター

| パラメーター | 場所/種類 | 必須/デフォルト | 利用可能 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `include` | query /文字列 | オプション | 両方 | 返す関連リソース（`levels`や`levels.badge`など） |
| `page[offset]` | クエリ/整数 | オプション、`0` | 両方 | 返すレコードの開始インデックス |
| `page[limit]` | クエリ/整数 | オプション、`10` | 両方 | 1ページあたりのレコード数： API参照では、最大10と示されています。`include`なしで受け入れられるのは、最大100です。 |
| `sort` | query /文字列 | オプション、`name` | 両方 | 許可： `name`、`-name` |
| `ids` | クエリ/配列 | オプション | 両方 | 最大10個のスキルID。 `ids`の送信時にページングが適用されません |
| `filter.excludeSkillInterest` | クエリ/ブール値 | オプション | 両方 | `true`様は、**呼び出し元**&#x200B;様が関心を持つとマークしたスキルを削除します |
| `filter.activeSkillsOnly` | クエリ/ブール値 | オプション、`false` | 両方 | `true`は、削除および撤回されたスキルを除く、アクティブなスキルのみを返します |

### 動作と依存関係

- どちらの役割も同じアカウントスキル定義を受け取ります。 学習者トークンは、学習者自身のスキルに限定されません。
- **削除されたスキルと廃止されたスキルは、既定で含めることができます。** 選択のスキルを提供する場合は、`filter.activeSkillsOnly=true`を送信します。 このフィルターは、`ids`を送信するときにも適用されます。 スキルがアクティブかどうかを確認するには、名前ではなく、返された`state`を使用します。
- **1つ以上のレベルを持つスキルのみが返されます。**
- **業界に合わせたスキルは返されません。** `GET /skillInterest/search`を`INDUSTRY_ALIGNED`と共に使用して見つけます。
- **`filter.excludeSkillInterest=true`様は発信者自身の興味を利用しています。** 学習者トークンを使用すると、「まだ選択していないスキル」が表示されます。これは、関心を持つユーザーにとって便利な機能です。 管理者トークンでは管理者の関心事が使用されるため、別の学習者のピッカーを構築するために、学習者の関心事を読み取り、アプリケーションのリストをフィルタリングします。 このフィルターは、`ids`の送信時には適用されません。
- **`ids`:**&#x200B;不明なID、数値以外のID、別のアカウントからのID、レベルのないスキルは、エラーなしで結果から除外されます。 応答は空の配列にすることができます。 結果は名前で並べ替えられます。
- APIリファレンスでは、一部の学習目標に関する推奨スコアによる並べ替えに言及しています。 これはスキルには適用されません。`name`と`-name`のみが使用可能です。

**成功：**&#x200B;ページがいっぱいになったときに、`skill`配列、`links.self`、および`links.next`を使用したHTTP 200。 **一般的なエラー：**&#x200B;上限を超えるページサイズ、10個を超えるID、サポートされていない並べ替え値、無効なインクルードパス、または必要なスコープを持たないトークン。

### リクエストエラーの解決

1. 応答の状態とメッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従ってください。
2. 必要なスキルが不足している場合は、**管理者**&#x200B;に連絡して、**スキル**&#x200B;ページでスキルを確認してください。スキルがこのアカウントに存在し、少なくとも1レベルあり、**廃止済み**&#x200B;タブにあるかどうかを確認してください。
3. スキル定義を一覧表示するために作成者を変更する必要はありません。

### 例

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills?page[offset]=0&page[limit]=10&sort=name&filter.activeSkillsOnly=true&include=levels
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills?ids=41002,41017&filter.activeSkillsOnly=false
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**サンプル応答（短縮）**

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/skills?page[offset]=0&page[limit]=2&sort=name",
    "next": "https://learningmanager.adobe.com/primeapi/v2/skills?page[offset]=2&page[limit]=2&sort=name"
  },
  "data": [
    {
      "id": "41002",
      "type": "skill",
      "attributes": {"name": "Data Visualization", "state": "Active"},
      "relationships": {"levels": {"data": [{"id": "41002_1", "type": "skillLevel"}]}}
    },
    {
      "id": "41017",
      "type": "skill",
      "attributes": {"name": "Negotiation", "state": "Retired"},
      "relationships": {"levels": {"data": [{"id": "41017_1", "type": "skillLevel"}]}}
    }
  ]
}
```

## エンドポイント2

**GET /skills/{id}**

1つのスキル定義を読み取ります。 `include=levels`を追加して、レベル名、クレジット、および設定済みバッジを読み取ります。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 学習者:read | 20 rpm |
| 管理者 | 管理者:read | 未公開 |

### パラメーター

| パラメーター | 場所/種類 | 必須/デフォルト | 利用可能 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `id` | パス/文字列 | 必須 | 両方 | スキルID （例： `41002`） |
| `include` | query /文字列 | オプション | 両方 | 返す関連リソース（`levels`や`levels.badge`など） |

### 動作と依存関係

- この操作にはアクティブな専用フィルターがなく、保持されている廃止済みまたは削除済みの定義を返すことができます。 選択に対して返されたスキルを提供する前に`state`を確認してください。
- 不明なID、別のアカウントからのID、数値以外のID、またはレベルのないスキルは、`code` `OBJECT_DOESNT_EXIST`でHTTP 400を返します（「オブジェクトは存在しません」）。 404または空の`data`は返されません。
- 数字なしのIDを使用します。 業界に合わせたスキル(`external:` ID)はアカウントスキルではないため、この操作で読み取ることはできません。

**成功：** HTTP 200、1つの`skill`リソース、および要求されたとき`included`。

### リクエストエラーの解決

1. `OBJECT_DOESNT_EXIST`の場合、同じ地域アカウントの`GET /skills`応答からIDをコピーして、もう一度やり直してください。
2. **管理者**&#x200B;に依頼し、**スキル**&#x200B;ページで、スキルが存在し、少なくとも1つのレベルを持ち、削除されていないことを確認してください。
3. その他のエラーについては、[エラーのトラブルシューティング](#troubleshoot-errors)に従ってください。

### 例

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills/41002?include=levels,levels.badge
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

サンプル応答については、[スキルの例B](#skill-example-b-resolve-the-levels)を参照してください。

## エンドポイント3

**GET /skillInterest/search**

アクティブなスキルを名前で検索し、学習者が関心のあるスキルを選択できるようにします。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 学習者:read | 15 rpm |
| 管理者 | 管理者:read | 未公開 |

### パラメーター

| パラメーター | 場所/種類 | 必須/デフォルト | 利用可能 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `filter.skillInterestTypes` | query /文字列 | 必須 | 両方 | 許可： `ADMIN_DEFINED`、`INDUSTRY_ALIGNED` |
| `nameStartsWith` | query /文字列 | オプション | 両方 | スキル名で検索するテキスト |
| `page[cursor]` | query /文字列 | オプション | 両方 | 前ページの`links.next`からのカーソル |
| `page[limit]` | クエリ/整数 | オプション、`10` | 両方 | 1ページあたりのレコード数： 10以下を使用 |

### 動作と依存関係

- 両方の興味の種類に対して、**アクティブ**&#x200B;なスキルのみが返されます。 撤回されたスキルは表示されません。
- `ADMIN_DEFINED`様がアカウントのスキルを検索します。 `INDUSTRY_ALIGNED`は業界スキルリストを検索し、業界に合わせたスキルをアカウントに対して有効にする必要があります。有効にしない場合、要求はHTTP 400を返し、「業界に合わせたスキルはこのアカウントに対して有効ではありません。 管理者に連絡してください。」 （返された綴り）。
- APIリファレンスでは、テキストを含む名前として一致が記述されていますが、パラメーターの名前は`nameStartsWith`です。 一致は検索サービスによって実行されるので、自分のスキル名でテストし、空の検索の結果に頼らずに、常に少なくとも数文字を送信します。
- 結果には`id`、`type` (`skillInterestSearchResult`)および`name`のみが含まれます。 `include`パラメーターがありません。
- `links.next`で続行します。 `next`リンクは、Search Serviceが別のページをレポートした場合にのみ返されます。 カーソルが不透明になります。
- `ADMIN_DEFINED`の結果の場合、`id`はアカウントのスキルIDです。 `INDUSTRY_ALIGNED`の結果については、返された`id`を返された形式で追加操作に正確に渡し、テストアカウントで形式を確認してから、それをビルドしてください。

**成功：** `skillInterestSearchResult`配列を持つHTTP 200。空にすることができます。 **一般的なエラー：**&#x200B;関心の種類が見つからないかスペルが間違っている、業界に合わせたスキルが有効になっていない、または必要なスコープのないトークンです。

### リクエストエラーの解決

1. 「パラメーターがありません」または`FIELD_TYPE_INCORRECT`の場合は、`filter.skillInterestTypes=ADMIN_DEFINED`または`INDUSTRY_ALIGNED`を大文字で送信してください。
2. 業界に合わせたメッセージの場合、**管理者**&#x200B;に依頼して、業界に合わせたスキルがアカウントで有効になっていることを確認してください。 利用可能になるまで`ADMIN_DEFINED`を使用してください。
3. 必要な管理者定義のスキルが見つからない場合は、**管理者**&#x200B;に連絡して、**スキル**&#x200B;ページでアクティブであることを確認してください。

### 例

```http
GET https://learningmanager.adobe.com/primeapi/v2/skillInterest/search?filter.skillInterestTypes=ADMIN_DEFINED&nameStartsWith=Data&page[limit]=10
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**サンプル応答**

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/skillInterest/search?filter.skillInterestTypes=ADMIN_DEFINED&nameStartsWith=Data&page[limit]=10"
  },
  "data": [
    {"id": "41002", "type": "skillInterestSearchResult", "attributes": {"name": "Data Visualization"}},
    {"id": "41055", "type": "skillInterestSearchResult", "attributes": {"name": "Data Governance"}}
  ]
}
```

## エンドポイント4

**GET /users/{userId}/skillInterest**

関心のある分野としてユーザーが選択したスキルを、一度に1つの関心の種類について一覧表示します。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 学習者:read | 15 rpm |
| 管理者 | 管理者:read | 未公開 |

### パラメーター

| パラメーター | 場所/種類 | 必須/デフォルト | 利用可能 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `userId` | パス/文字列 | 必須 | 両方 | 関心のあるユーザー。 学習者は自分自身のIDを使用する必要があります |
| `filter.skillInterestTypes` | query /文字列 | 必須 | 両方 | 許可： `ADMIN_DEFINED`、`INDUSTRY_ALIGNED` |
| `include` | query /文字列 | オプション | 両方 | 関連リソース（`skill`、`userSkills`、`userSkills.skillLevel`など） |
| `page[offset]` | クエリ/整数 | オプション、`0` | 両方 | 返すレコードの開始インデックス |
| `page[limit]` | クエリ/整数 | オプション、`10` | 両方 | 1ページあたりのレコード数： API参照では、最大10と示されています。`include`なしで受け入れられるのは、最大100です。 |
| `sort` | query /文字列 | オプション、`dateCreated` | 両方 | 許可： `dateCreated` （古い順）、`-dateCreated` （新しい順） |

### 動作と依存関係

- **要求ごとに1つの型です。** 管理者によって定義される関心事と業界に合わせた関心事が混在することはありません。 両方を表示するには、2つのリクエストを送信します。
- `INDUSTRY_ALIGNED`タイプでは、アカウントで業界に合わせたスキルを有効にする必要があります。 このチェックは他のチェックの前に行われるため、学習者が興味を持っている場合でもリクエストは失敗します。
- **学習者トークンは自己専用です。** 別のユーザーのIDから`USER_MISMATCH`が返されます（「ユーザーの不一致」）。
- **管理者トークン：**&#x200B;不明または非アクティブなユーザーIDはエラーとして報告されません。応答は空の配列です。 空の結果が予期しない場合に、ユーザーAPIでユーザーを確認します。
- レコード`id`はスキルIDです。 `relationships.skill.data.id`は管理者が定義した関心事のアカウントスキルIDで、業界に合わせた関心事の`external:<number>`です。
- 退職したスキルに関する関心事は引き続き表示されます。 スキルを非表示にする必要がある場合は、`include=skill`でスキルの`state`を確認してください。
- `userSkills`は、同じスキルに対して学習者のユーザースキルをリンクします。 管理者が定義した関心事に対してのみ返され、学習者に進捗状況がまだない場合は空白にすることができます。
- `externalSkillName`は、学習者の回答に関する業界に合わせた関心に対して返されますが、管理者の回答に欠落する場合があります。 `include=skill`を使用して、含まれるスキルの`name`をフォールバックとして読み取ります。
- APIリファレンスでは、一部の学習目標に関する推奨スコアによる並べ替えに言及しています。 それはここでは当てはまらない。

**成功：** `userSkillInterest`配列を持つHTTP 200。空にすることができます。 **一般的なエラー：**&#x200B;関心の種類が見つからない、業界に合わせたスキルが有効になっていない、学習者トークンを持つ別のユーザーのID、ページサイズ、またはインクルードエラー。

### リクエストエラーの解決

1. 「パラメーターが見つかりません」または`FIELD_TYPE_INCORRECT`の場合は、`filter.skillInterestTypes=ADMIN_DEFINED`または`INDUSTRY_ALIGNED`を追加します。
2. `USER_MISMATCH`の場合、同じ学習者トークンを使用して`GET /user`を呼び出し、そのIDを使用します。
3. 業界に合わせたメッセージの場合、**管理者**&#x200B;に依頼して、業界に合わせたスキルがアカウントで有効になっていることを確認してください。
4. 管理者の結果が予期せず空の場合は、**管理者**&#x200B;に連絡して、**ユーザー**&#x200B;のユーザーを確認し、学習者がこの種類の興味を持っていることを確認してください。

### 例

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&page[offset]=0&page[limit]=10&sort=-dateCreated&include=skill,userSkills
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/skillInterests?filter.skillInterestTypes=INDUSTRY_ALIGNED&page[limit]=10&include=skill
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**サンプル応答（管理者定義、短縮）**

```json
{
  "data": [
    {
      "id": "41002",
      "type": "userSkillInterest",
      "attributes": {
        "dateCreated": "2026-03-04T09:15:00.000Z"
      },
      "relationships": {
        "skill": {"data": {"id": "41002", "type": "skill"}},
        "user": {"data": {"id": "10234567", "type": "user"}},
        "userSkills": {"data": [{"id": "10234567_41002_1", "type": "userSkill"}]}
      }
    }
  ],
  "included": [
    {
      "id": "41002",
      "type": "skill",
      "attributes": {"name": "Data Visualization", "state": "Active"}
    },
    {
      "id": "10234567_41002_1",
      "type": "userSkill",
      "attributes": {"pointsEarned": 4, "dateCreated": "2026-02-11T08:00:00.000Z"}
    }
  ]
}
```

**サンプルの応答（業界に合わせた短縮）**

```json
{
  "data": [
    {
      "id": "903417",
      "type": "userSkillInterest",
      "attributes": {
        "dateCreated": "2026-05-20T14:02:11.000Z",
        "externalSkillName": "Cloud Security"
      },
      "relationships": {
        "skill": {"data": {"id": "external:903417", "type": "skill"}},
        "user": {"data": {"id": "10234567", "type": "user"}}
      }
    }
  ]
}
```

## エンドポイント5

**POST/users/{userId}/skillInterest/{id}**

ユーザーの関心にスキルを追加します。 学習者は自分に関心を持たせることができます。管理者は、アカウントのユーザーに関心を追加できます。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 学習者:write | 15 rpm |
| 管理者 | 管理者:write | 未公開 |

### パラメーター

| パラメーター | 場所/種類 | 必須/デフォルト | 利用可能 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `userId` | パス/文字列 | 必須 | 両方 | 利息を追加するユーザー。 学習者は自分自身のIDを使用する必要があります |
| `id` | パス/文字列 | 必須 | 両方 | `external:`プレフィックスのないベア数値のスキルID |
| `filter.skillInterestTypes` | query /文字列 | 必須 | 両方 | 許可： `ADMIN_DEFINED`、`INDUSTRY_ALIGNED`。 `id`のスキルの種類と一致する必要があります |

**要求本文：なし。** このPOSTは、パス値と1つのクエリパラメーターを使用します。 JSON本文は送信しないでください。

### 検証順序

以下のチェックはこの順序で実行されます。 最初に失敗したエラーによってエラーが決まります。

1. **必要なクエリパラメーター：**&#x200B;不足している`filter.skillInterestTypes`は「不足しているパラメーター」を返します。
2. **アクセス許可と許可された値：**&#x200B;必要なスコープを持たないトークンは`UNAUTHORIZED_ACCESS`を返します(HTTP 401)。 許可された値ではない関心事の型は`FIELD_TYPE_INCORRECT`を返します。
3. **業界に合わせたスキルが有効になりました：** `INDUSTRY_ALIGNED`のみ。 エラー：「業界に合わせたスキルは、このアカウントでは有効にできません。 管理者に連絡してください。」
4. **学習者の自己確認：**&#x200B;別のユーザーのIDを持つ学習者トークンは`USER_MISMATCH`を返します。
5. **既に追加されています：** 「このスキルの関心事は既にユーザーに追加されています」
6. **スキルが存在します：** IDがアカウント（管理者が定義）または業界スキルリスト（業界に合わせたリスト）のスキルでない場合、「無効なスキルID」が設定されます。
7. **処理：**&#x200B;関心事を保存できない場合、応答は「ユーザーがスキルの関心事を追加できません」、「特定のユーザーにスキルの関心事を登録する内部エラーがあります」、「このスキルの関心事はユーザーに追加されません」、またはHTTP 401 「ユーザーはスキルの関心事を登録する権限がありません」 （返されたスペル）のいずれかです。

これらのエラーは、HTTP 401を返す権限エラーを除き、すべてHTTP 400を返します。

### 動作と依存関係

- **削除および削除された管理者が定義したスキルは、新しい関心事として追加できません。** リクエストはHTTP 400で拒否されます。 `GET /skillInterest/search`または`GET /skills?filter.activeSkillsOnly=true`からアクティブなIDを選択します。
- スキルの検索に使用したものと同じ利息タイプを使用します。 `INDUSTRY_ALIGNED`と共に送信された管理者定義のスキルIDは、代わりに業界スキルリストに対してチェックされるため、失敗したり、別のスキルを参照したりできます。
- APIは、管理者のターゲットユーザーが存在し、アクティブであることを個別に確認するものではありません。 ユーザーAPIに関心を持つユーザーを追加する前に、ユーザーAPIでユーザーを確認します。
- 重複防止キーはなく、リクエストは同一ではありません。成功した後に再度送信すると、「すでに追加されています」と返されます。

**Success:** HTTP 200 （**空の本文**）。 応答には新しい関心事は含まれていません。

### テスト学習者の関心事の追加

**テスト前：**

- **役割と権限：**&#x200B;学習者自身のIDとして&#x200B;**学習者**&#x200B;を学習者:writeトークンで選択するか、または管理者:writeトークンを&#x200B;**管理者**&#x200B;に選択します。
- **置換するID:** `10234567`をテスト学習者のユーザーID （学習者トークンの場合`GET /user`から）に置換し、`41002`を`GET /skillInterest/search`からアクティブなスキルIDに置換します。
- **前提条件：**&#x200B;アカウントでスキルが有効になっていますが、学習者はまだこの関心事を持っていません。`INDUSTRY_ALIGNED`に関して、管理者は業界に合わせたスキルが有効になっていることを確認しています。

サンプルIDはプレースホルダーであり、記述されたとおりにアカウントで機能しません。

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/10234567/skillInterest/41002?filter.skillInterestTypes=ADMIN_DEFINED
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

リクエスト本文がありません。

**結果を確認する：**&#x200B;呼び出し`GET /users/10234567/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&sort=-dateCreated&page[limit]=10`で、`id`が`41002`であるエントリを確認してください。 業界に合わせた関心を得るには、`filter.skillInterestTypes=INDUSTRY_ALIGNED`を使用して`relationships.skill.data.id` `external:<id>`を検索します。

### リクエストエラーの解決

1. 「既に追加されています」の場合は、学習者の関心をお読みください。関心は既に存在するため、変更は必要ありません。
2. 「スキルIDが無効です」の場合、同じ関心の種類を使用して`GET /skillInterest/search`からIDをコピーします。 **管理者**&#x200B;に依頼して、管理者が定義したスキルがこのアカウントに存在することを確認してください。
3. `USER_MISMATCH`には、`GET /user`の学習者自身のIDを使用します。
4. 業界に合わせたメッセージの場合、**管理者**&#x200B;に依頼して、業界に合わせたスキルがアカウントで有効になっていることを確認してください。
5. タイトルが「禁止」で`source.info`のHTTP 400の場合、「ユーザーはスキルの関心事を追加できません」と表示するには、**管理者**&#x200B;に対して、学習者の関心事の選択に対して「スキルを検索」が有効になっているかどうかを確認するように依頼します。 HTTP 401処理メッセージの場合は、**統合管理者**&#x200B;にアプリケーションのアクセス許可を確認するように依頼してください。
6. タイトルが「内部エラーが発生しました」で`source.info`のHTTP 400の場合、「このスキルの関心事はユーザーに追加されていません」と表示され、選択した管理者定義スキルがアクティブであることを確認します。変更されていない廃止または削除されたスキルを再試行しないでください。 その他の処理エラーについては、再試行するかどうかを決定する前に、学習者の関心を読んでください。

## エンドポイント6

**DELETE/users/{userId}/skillInterest/{id}**

ユーザーの関心事からスキルを削除します。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 学習者:write | 15 rpm |
| 管理者 | 管理者:write | 未公開 |

### パラメーター

| パラメーター | 場所/種類 | 必須/デフォルト | 利用可能 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `userId` | パス/文字列 | 必須 | 両方 | 利息を削除するユーザー。 学習者は自分自身のIDを使用する必要があります |
| `id` | パス/文字列 | 必須 | 両方 | `external:`プレフィックスのないベア数値のスキルID |
| `filter.skillInterestTypes` | query /文字列 | 必須 | 両方 | 許可： `ADMIN_DEFINED`、`INDUSTRY_ALIGNED` |

**要求本文：なし。**

### 検証順序

1. `filter.skillInterestTypes`がありません： 「パラメーターがありません」。
2. アクセス許可と許可された値： `UNAUTHORIZED_ACCESS` (HTTP 401)または`FIELD_TYPE_INCORRECT`。
3. 業界に合わせたスキルが有効になっています（`INDUSTRY_ALIGNED`のみ）。
4. 学習者の自己確認： `USER_MISMATCH`。
5. 関心事が存在する：ユーザーがこの関心事を持っていない場合、「このスキルの関心事はユーザーに追加されません」。
6. スキルが存在します：「無効なスキルID」。

### 動作と依存関係

- 関心事を削除しても、学習者のユーザースキル、クレジット、バッジ、または登録は変更されません。
- **チェックに合格すると、後で削除を完了できなかった場合でも、空の本文を持つHTTP 200が返されます。** 結果は常に読み取り結果で確認してください。
- 削除が成功した後、リクエストを再度送信すると、「このスキルの関心事はユーザーに追加されていません」という返信が返されます。

### テスト学習者の関心事の削除

**テスト前：**&#x200B;は、追加操作と同じ役割、アクセス許可、およびIDルールを使用します。 `10234567`をテスト学習者のIDに置き換え、`41002`を`GET /users/{userId}/skillInterests`の関心IDに置き換えます。

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/10234567/skillInterest/41002?filter.skillInterestTypes=ADMIN_DEFINED
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

リクエスト本文がありません。

**結果を確認する：**&#x200B;同じ関心の種類を持つ学習者の関心を読み取り、`41002`が表示されていないことを確認します。 上記のDELETEが表示されている場合は、しばらく待ってからもう一度読んでから、同じ操作を繰り返します。

### リクエストエラーの解決

1. 「このスキルの関心事はユーザーに追加されません」で、学習者の関心事を読み取ります。 関心が存在しないため、変更は必要ありません。また、適切な関心タイプを使用したかどうかも確認してください。
2. 「スキルIDが無効です」の場合、学習者の関心リストからIDをコピーします。
3. `USER_MISMATCH`または業界に合わせたメッセージの場合は、追加操作と同じ手順に従います。

## エンドポイント7

**GET /users/{userId}/userSkills**

ユーザーのスキルレコードを、スキルレベルごとに1つずつ、取得単位と達成日と共にリストします。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 学習者:read | 20 rpm |
| 管理者 | 管理者:read | 未公開 |

### パラメーター

| パラメーター | 場所/種類 | 必須/デフォルト | 利用可能 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `userId` | パス/文字列 | 必須 | 両方 | 必要なスキルを持つユーザー。 学習者は自分自身のIDを使用する必要があります |
| `include` | query /文字列 | オプション | 両方 | 関連リソース（`skill`、`skillLevel`、`learningObject`、`learnerBadge`など） |
| `page[offset]` | クエリ/整数 | オプション、`0` | 両方 | 返すレコードの開始インデックス |
| `page[limit]` | クエリ/整数 | オプション、`10` | 両方 | 1ページあたりのレコード数： API参照では、最大10と示されています。`include`なしで受け入れられるのは、最大100です。 |
| `sort` | query /文字列 | オプション、`dateAchieved` | 両方 | 許可： `dateAchieved` （古い順）、`-dateAchieved` （新しい順） |
| `ids` | クエリ/配列 | オプション | 両方 | パスユーザーに属する最大10のユーザースキルID。 `ids`の送信時にページングが適用されません |
| `restrictPageLimitIncludes` | クエリ/ブール値 | オプション、`false` | 両方 | 何の影響もありません。 未設定のままにする |

### 動作と依存関係

- **学習者トークンは自己専用です。** 別のユーザーのIDから`USER_MISMATCH`が返されます（「ユーザーの不一致」）。
- **両方の役割について、`ids`のすべてのIDは、パスユーザーのID**&#x200B;で始まる必要があります。 それ以外の場合、要求は「一部のIDはユーザーに属していません」というメッセージを含む`INCORRECT_FIELD_VALUE`を返します。 正しいユーザーが存在しないIDは、エラーなしで除外されます。
- **スキルレベルごとに1レコードです。** ユーザーは、クレジットや達成日がまだないレベルのレコードを持つことができます。 `dateAchieved`を含まないレコードは、日付が入力されたレコードの後に表示されます。
- **管理者トークン：**&#x200B;アカウントに属していないユーザーに対する管理者一覧要求では、`OBJECT_DOESNT_EXIST`を返すことができます。 `ids`を含む要求はユーザーを確認しません。
- APIリファレンスでは、一部の学習目標に関する推奨スコアによる並べ替えに言及しています。 それはここでは当てはまらない。

**成功：** `userSkill`配列を持つHTTP 200。スキルのないユーザーの場合は空にすることができます。 **一般的なエラー：**&#x200B;学習者トークンを持つ別のユーザーのID、別のユーザーに属するID、10を超えるID、ページサイズ、または含まれるエラー。

### リクエストエラーの解決

1. `USER_MISMATCH`の場合は、学習者トークンを使用して`GET /user`を呼び出し、そのIDを使用します。
2. 「一部のIDはユーザーに属していません」という意味の場合は、このユーザー自身のリスト応答からIDをコピーします。
3. 必要なスキルが不足している場合は、**管理者**&#x200B;に連絡して、スキルが学習者に割り当てられていること、または学習者が登録している学習にマッピングされていることを確認し、**作成者**&#x200B;にコースの&#x200B;**設定/コーススキル**&#x200B;を確認するように依頼してください。

### 例

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/userSkills?page[offset]=0&page[limit]=10&sort=-dateAchieved&include=skill,skillLevel
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/userSkills?ids=10234567_41002_1,10234567_41002_2
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**サンプル応答（短縮）**

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/10234567/userSkills?page[offset]=0&page[limit]=10&sort=-dateAchieved&include=skill,skillLevel"
  },
  "data": [
    {
      "id": "10234567_41002_1",
      "type": "userSkill",
      "attributes": {
        "pointsEarned": 10,
        "dateCreated": "2026-02-11T08:00:00.000Z",
        "dateAchieved": "2026-04-02T16:45:10.000Z"
      },
      "relationships": {
        "skill": {"data": {"id": "41002", "type": "skill"}},
        "skillLevel": {"data": {"id": "41002_1", "type": "skillLevel"}},
        "user": {"data": {"id": "10234567", "type": "user"}},
        "learningObject": {"data": [{"id": "course:5503321", "type": "learningObject"}]}
      }
    },
    {
      "id": "10234567_41002_2",
      "type": "userSkill",
      "attributes": {
        "pointsEarned": 6.5,
        "dateCreated": "2026-04-02T16:45:10.000Z"
      },
      "relationships": {
        "skill": {"data": {"id": "41002", "type": "skill"}},
        "skillLevel": {"data": {"id": "41002_2", "type": "skillLevel"}},
        "user": {"data": {"id": "10234567", "type": "user"}},
        "learningObject": {"data": [{"id": "learningProgram:88012", "type": "learningObject"}]}
      }
    }
  ],
  "included": [
    {"id": "41002", "type": "skill", "attributes": {"name": "Data Visualization", "state": "Active"}},
    {"id": "41002_1", "type": "skillLevel", "attributes": {"level": "1", "name": "Beginner", "maxCredits": 10}},
    {"id": "41002_2", "type": "skillLevel", "attributes": {"level": "2", "name": "Proficient", "maxCredits": 25}}
  ]
}
```

最初のレコードに`dateAchieved`があるため、レベル1が達成されます。 2番目のIDは、レベル2に必要な25クレジットのうち6.5を獲得しました。`dateAchieved`がないため、処理中です。

## エンドポイント8

**GET /users/{userId}/userSkills/{id}**

ユーザーのスキルレコードを1つ読み取ります。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 学習者:read | 15 rpm |
| 管理者 | 管理者:read | 未公開 |

### パラメーター

| パラメーター | 場所/種類 | 必須/デフォルト | 利用可能 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `userId` | パス/文字列 | 必須 | 両方 | レコードが属するユーザー。 学習者は自分自身のIDを使用する必要があります |
| `id` | パス/文字列 | 必須 | 両方 | ユーザーのスキルID （例： `10234567_41002_1`） |
| `include` | query /文字列 | オプション | 両方 | 関連リソース（`skill`、`skillLevel`、`learningObject`、`learnerBadge`など） |

### 動作と依存関係

- `id`の最初の部分はパス`userId`でなければなりません。 それ以外の場合、管理者トークンに対しても、要求は`USER_MISMATCH`を返します。
- 学習者トークンは、自分のレコードのみを読み取ることができます。 別のユーザーのIDが`USER_MISMATCH`を返します。
- このユーザーに存在しない整形式のIDは、`code` `OBJECT_DOESNT_EXIST`でHTTP 400を返します。
- リスト応答からIDをコピーします。 レコードが存在することを確認していない限り、スキルIDとレベルIDからレコードを作成しないでください。

**成功：** HTTP 200、1つの`userSkill`リソース、および要求されたとき`included`。

### リクエストエラーの解決

1. `USER_MISMATCH`の場合、IDがパスと同じユーザーIDで始まっていることを確認し、学習者トークンの場合は、`GET /user`の呼び出し元のIDであることを確認します。
2. `OBJECT_DOESNT_EXIST`の場合、ユーザーのスキルを一覧表示し、既存のIDをコピーします。
3. 学習者がこのレベルを達成する必要がある場合は、**管理者**&#x200B;に学習者のスキル割り当てを確認するよう依頼し、**作成者**&#x200B;に関連学習に割り当てられた単位を確認するよう依頼します。

### 例

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/userSkills/10234567_41002_1?include=skillLevel,skillLevel.badge,learnerBadge
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

学習者がレベルのバッジを獲得すると、`data.relationships.learnerBadge.data`が`userBadge`にリンクします。 `included`を読み取り、返されたIDを正確に保持します。 `skillLevel.badge`は、学習者が獲得したかどうかにかかわらず存在する、構成済みのバッジ定義を返します。

## エラーのトラブルシューティング

応答ステータスとエラーの詳細を確認します。 エラーにより、`status`、`title`、および通常`source.info`を含むJSONオブジェクトが返されます。 `OBJECT_DOESNT_EXIST`のみが`code`も設定します。 APIの前のゲートウェイから返される応答は、異なる本文を持つ場合もあれば、JSONを持たない場合もあります。

このAPIは、権限とログインの問題（HTTP 401を返す）を除くすべてのエラーに対してHTTP 400を返します。 403、404、405、406、415、429、5xxなどのステータスはゲートウェイから取得されます。

**重要：** 400応答は、要求またはデータに関する問題を記述しています。 変更せずに再度送信した場合も、同じ結果が返されます。 最初にリクエストを修正してください。POSTまたはDELETEの場合は、再試行する前に学習者の関心を読んでください。

### アクセストークンまたはアクセス許可の問題(`UNAUTHORIZED_ACCESS`、HTTP 401)

1. 要求が`Authorization: Bearer <access-token>`を送信していること、トークンの有効期限が切れていないこと、および呼び出しているアカウントと地域に対して発行されていることを確認してください。
2. エンドポイントの権限テーブルを確認します。 学習者トークンは管理者権限を持つ操作を呼び出せません。管理者トークンは学習者権限を持つ操作を呼び出せません。 読み取りスコープのみが付与されたトークンは、関心を追加または削除できません。
3. **統合管理者**&#x200B;に、**アプリケーション**&#x200B;を開いてアプリケーションを選択し、学習者または管理者のスコープを確認するように依頼してください。 **管理者**&#x200B;に連絡して、アプリケーションを承認したユーザーが必要な役割とアクティブなアカウントを持っていることを確認してください。
4. トークンを使用して`GET /user`を呼び出し、サインインしているユーザーを確認します。 作成者の変更は必要ありません。

### 必要な関心の種類がありません（パラメーターがありません）

1. `filter.skillInterestTypes=ADMIN_DEFINED`または`filter.skillInterestTypes=INDUSTRY_ALIGNED`を追加します。 これは、検索、インタレストリスト、追加、削除の操作で必要です。 パラメーター名が`source.info`に含まれています。
2. 管理者や作成者のUIを変更する必要はありません。

### 値は許可された値(`FIELD_TYPE_INCORRECT`)ではありません

1. `source.info`を読み取ります。このパラメーターと送信された値が表示されます。
2. エンドポイントテーブルから許可された値を、同じ文字の大文字と小文字で正確に使用します。関心事の種類の場合は`ADMIN_DEFINED`と`INDUSTRY_ALIGNED`、並べ替えの場合は`name`/`-name`、`dateCreated`/`-dateCreated`または`dateAchieved`/`-dateAchieved`です。
3. UIを変更しても、リストにない値を有効にすることはできません。

### 業界に合わせたスキルが有効になっていない（「業界に合わせたスキルはこのアカウントでは有効になっていません…」）

1. 今すぐ`ADMIN_DEFINED`を使用するか、アプリケーションで業界に合わせたオプションを非表示にしてください。
2. **管理者**&#x200B;に問い合わせて、業界に合わせたスキルがアカウントで有効になっているかどうかを確認してください。 必要に応じて、管理者はAdobe Learning Managerサポートに連絡することができます。
3. 管理者が変更を確認した後、もう一度要求してください。 API参照のアカウントモデルには`enableExternalSkills`も表示されます。これは、アプリケーションがオプションを表示するかどうかを決定するのに役立ちます。

### ユーザーが一致しません(`USER_MISMATCH`)

1. 学習者トークンの場合は、`GET /user`を呼び出し、そのIDをパスで使用します。 興味やユーザースキルに関する学習者のリクエストは自己専用です。
2. `GET /users/{userId}/userSkills/{id}`の場合、両方のロールのIDがパスと同じユーザーIDで始まっていることを確認してください。
3. **管理者**&#x200B;に依頼して、**ユーザー**&#x200B;で対象の学習者を確認してください。 作成者の変更は必要ありません。

### 一部のIDがユーザー(`INCORRECT_FIELD_VALUE`)に属していません

1. 同じユーザーのリスト応答からユーザーのスキルIDをコピーします。 それぞれパスユーザーのIDから始まる必要があります。
2. 他のユーザーのIDを削除して、リクエストを再度送信します。 UIを変更する必要はありません。

### レコードが利用できません(`OBJECT_DOESNT_EXIST`、HTTP 400)

1. 地域のホストとアカウントを確認し、許可されたリスト応答からIDをコピーします。 存在しないレコードは、404ではなくHTTP 400を返します。
2. スキルについては、**管理者**&#x200B;に依頼し、**スキル**&#x200B;ページで、このアカウントにスキルが存在し、少なくとも1レベルが設定されていて、削除されていないことを確認してください。
3. ユーザーのスキルの場合、ユーザーのスキルをリストし、レコードが存在することを確認します。 管理者リストの要求については、**管理者**&#x200B;に連絡して&#x200B;**ユーザー**&#x200B;のユーザーを確認してください。

### スキルが無効です（「無効なスキルID」）

1. 数値なしのIDと、スキルを検索したときに使用したのと同じ興味の種類を使用します。 `external:`プレフィックスを送信しないでください。
2. 追加の場合は`GET /skillInterest/search`から、削除の場合は学習者の関心リストから、IDをコピーします。
3. **管理者**&#x200B;に依頼して、管理者が定義したスキルがこのアカウントに存在することを確認してください。 数値以外のIDでも、「一般エラー」が返されることがあります。 入力した内容を確認してください」の場合は、再試行するのではなく、IDを修正してください。

### 利息が既に存在しているか、存在しません

1. 「このスキルの関心事は既にユーザーに追加されています」とは、追加が必要ないことを意味します。 削除の「このスキルの関心事はユーザーに追加されません」は、関心事が存在しないか、別の関心事タイプを使用していることを意味します。
2. 関心のタイプごとに学習者の関心を読み、現在の状態を確認します。
3. UIを変更する必要はありません。

### 関心を保存できませんでした（「ユーザーはスキルの関心を追加できません」、「特定のユーザーにスキルの関心を登録する内部エラーがあります」、「ユーザーはスキルの関心を登録する権限がありません」）

1. 学習者の関心事を読み取って、関心事が保存されたかどうかを確認します。
2. **統合管理者**&#x200B;にアプリケーションの書き込み範囲を確認するように依頼し、**管理者**&#x200B;に対して対象ユーザーがアカウントでアクティブであることを確認するように依頼します。
3. 有効でアクティブなユーザーとスキルに対して内部エラーメッセージが引き続き表示される場合は、墨消しされたリクエストと回答をAdobe Learning Managerサポートにお問い合わせください。

### ページサイズが大きすぎます(`PAGE_LIMIT_OVER_MAX`)

1. `page[limit]=10`を設定して、もう一度やり直してください。 `include`を含む要求は10個に制限されています。`include`を含まない要求はオフセットリストで最大100個まで受け付けます。
2. 管理者や作成者が変更されても、この制限を引き上げることはできません。

### IDが多すぎます（BAD_REQUEST、「一度に渡すことができるIDの最大数は10」）

1. リクエストごとに最大10個のコンマ区切りIDを送信し、繰り返された値をカウントします。
2. 大きなルックアップをバッチに分割します。 UIを設定しない場合、この制限は発生しません。

### 負のページ値(BAD_REQUEST, &quot;bad request. url、パラメーター、ヘッダーを確認してください」)

1. `page[offset]`と`page[limit]`には0以上の整数を使用してください。
2. `page[offset]`と`page[limit]`の角かっこが変更されている場合は、角かっこで囲まれたURLエンコードを確認してください。

### インクルードパスが無効です（`MODEL_PATH_DOESNT_EXIST`または`TOO_LONG_MODEL_PATH`）

1. `include`を削除し、基本的な呼び出しが機能することを確認します。
2. [8つのスキル操作すべてのサポートを含める](#include-support-for-all-8-skill-operations)の名前を使用して、一度に1つのリレーションシップ名を追加します。 スキルで`skillLevels`ではなく`levels`を使用します。
3. 各パスのセグメント数は7個以下にしてください。 有効なパスから関連するデータが返されない場合は、**管理者**&#x200B;に連絡して、スキルのレベルとバッジを確認してください。

### 要求が制限されています（ゲートウェイからのHTTP 429）

1. 一時停止し、返されたら`Retry-After`に従います。 学習者レートは1分あたりの数です。
2. **統合管理者**&#x200B;に、同じアカウントを使用している並列ジョブやその他のアプリケーションを確認するように依頼します。
3. 制限遅延で再試行してください。 POSTおよびDELETEについては、変更を再送信する前に学習者の関心をお読みください。

### 要求を完了できませんでした（HTTP 5xx、`ERROR_INTERNAL`、または`ERROR_OTHER`）

1. ステータス、メッセージ、およびリクエスト時間を記録します。 診断を共有する前に、トークンと個人データを削除します。
2. POSTとDELETEについては、変更が有効になったかどうかを繰り返す前に、学習者の関心をお読みください。
3. 問題が解決しない場合は、墨消しされたリクエストと回答をAdobe Learning Managerサポートにお問い合わせください。

### 結果が空であるか、スキルが見つかりません

1. `GET /skills`の場合、`filter.activeSkillsOnly`と`filter.excludeSkillInterest`を確認してください。 業界に合わせたスキルやレベルのないスキルは表示されません。
2. 関心がある場合は、関心のタイプを確認します。各リクエストでは、1つのタイプのみが返されます。 不明なユーザーが空のリストを返すので、管理者リクエストの場合は、ユーザーIDを確認します。
3. ユーザースキルについては、**管理者**&#x200B;に学習者のスキル割り当てを確認するよう依頼し、**作成者**&#x200B;に対して&#x200B;**設定/コーススキル**&#x200B;で割り当てられた単位を確認するよう依頼します。 学習者がコースを完了したがレベルを達成しなかった場合は、取得した単位とレベルの必要な単位を比較します。例えば、スキルデータを含む「学習者のトランスクリプト」レポートで比較します。

### 応答の例

```json
{
  "status": "BAD_REQUEST",
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {
    "info": "41099",
    "debugInfo": "RequestId : <request-id> : RequestUrl : <request-url>"
  }
}
```

POST反応およびDELETE反応が成功した場合は、体が空になります。 JSONとして解析しないでください。

## 重要な使用上の注意

1. **定義、進捗状況、関心事は、異なるリソースです。** 定義には`skills`を、進捗状況と達成度には`userSkills`を、学習者が開発するコンテンツには`skillInterests`を使用します。
2. **管理者ロールは、学習者ロールのスーパーセットではありません。** 各操作は、呼び出し元の役割とパス内のユーザーを個別に確認します。
3. 興味やユーザースキルに関する&#x200B;**学習者の電話は自己専用**&#x200B;です。 `GET /user`を使用して発信者のIDを取得します。
4. **廃止されたスキルは`GET /skills`と`GET /skills/{id}`に既定で**&#x200B;返され、興味のあるスキルとして追加できます。 `filter.activeSkillsOnly=true`でフィルターを適用するか、検索操作を使用してアクティブなスキルのみを返します。
5. どのスキル操作でも、**レベルのないスキルは**&#x200B;返されません。
6. **業界に合わせたスキルはアカウントスキルではありません。** 関連付けに`external:` IDを使用し、`/skills`に表示されることはなく、アカウント設定が必要です。
7. **コンテンツプロバイダーからインポートされたスキルは、管理者が定義したスキルです。**
8. **`filter.excludeSkillInterest`は呼び出し元の関心**&#x200B;を使用しており、`ids`が送信されるときに無視されます。
9. **ベアスキルIDを送信**&#x200B;して、関心事を追加または削除します。 APIは`external:`プレフィックスを追加します。
10. **DELETEに成功しても、削除の証明にはなりません。** 読み取りで確認します。
11. **関心のある項目に重複防止キーがありません。** 不明な結果の後で、現在の状態を読み取ります。
12. **`pointsEarned`はスキルクレジットで、**&#x200B;は学習者のゲーミフィケーションポイントではありません。
13. **`dateAchieved`は、レベルに達するまで存在しません。**
14. **レベルバッジは獲得バッジではありません。** 獲得した報奨に`learnerBadge`を使用します。
15. **ページサイズ：**&#x200B;は10を使用します。 `include`のないオフセットリストでは最大100が機能します。含めるとページは10に制限されます。
16. **バッチID:**&#x200B;は要求ごとに最大10個です。
17. **カーソルとオフセットは同期チェックポイントではありません。**
18. **レコードが見つからない場合、404ではなくHTTP 400**&#x200B;が返されます。エラーは常に`meta`にあるわけではありません。
19. **管理者が不明なユーザーの読み取りを実行すると、エラーではなく空のリスト**&#x200B;が返される場合があります。

### APIリファレンスに関する注意

| Topic | API参照テキスト | 実際の動作 |
| --- | --- | --- |
| 最大`page[limit]` | 10 | `include`が含まれる10、オフセットリストの`include`が含まれない最大100 |
| 検索一致 | 「入力クエリ名を含む」 | パラメーターは`nameStartsWith`です。一致はSearch Serviceによって行われます |
| `filter.excludeSkillInterest` | スキルの関心事を除外 | 発信者自身の興味を除外します。`ids`では無視されます |
| スキル状態のフィルタリング | 説明なし | `filter.activeSkillsOnly=true`以外の場合、削除されたスキルが返されます |
| レベルなしのスキル | 説明なし | 返品なし |
| `restrictPageLimitIncludes` | プレースホルダーの説明 | 影響なし |
| `userSkill.dateCreated` | スキルの関心事の作成日 | ユーザースキルレコードの作成日 |
| `externalSkillName` | 学習目標に関連付けられている | 関心のある業界に合わせたスキルの名前 |
| `skillLevel.type` | リスト済み | 未返信 |
| ソートの説明 | 推奨スコアのメンション | 表示された日付または名前の並べ替えのみが適用されます |
| エラーモデル | `meta.error`および`meta.detail` | トップレベル`status`、`title`、`source`、場合によっては`code` |
| DELETE成功 | 200 | 削除が完了しなかった場合も、空の本文の200 |

### UIビヘイビアーとAPIビヘイビアー

| UI観察 | APIの解釈 | 正しいアクション |
| --- | --- | --- |
| 「スキル」ページには「アクティブ」タブと「撤回済み」タブがあります | `GET /skills`は既定で両方を返します | `filter.activeSkillsOnly=true`をアクティブなスキルに使用 |
| 学習者には「進行中」と「10件中2件の達成済み」が表示される | `pointsEarned`と`maxCredits`の比較（`dateAchieved`なし） | これら2つの値から進行状況を計算します |
| レベルはバッジ画像を示します | `skillLevel.badge`は構成済みのバッジです | 獲得したバッジに`userSkill.learnerBadge`を使用 |
| 読み込んだLinkedIn LearningまたはGo1スキルが「スキル」ページに表示されます | これらは管理者が定義したスキルです | `ADMIN_DEFINED`を使用 |
| 管理者アプリは、スキルを作成、廃止、削除できます | スキルAPIは定義に対して読み取り専用です | 管理アプリでの定義の変更 |

## 共通ワークフローの作成

### 学習者のスキルダッシュボード

1. 学習者のトークンを使用して`GET /user`を呼び出し、返されたユーザーIDを保持します。
2. `GET /users/{userId}/userSkills?page[limit]=10&sort=-dateAchieved&include=skill,skillLevel`に電話して`links.next`に従い、空のページに移動します。
3. 各レコードについて、`included`の`skillLevel`と`skill`を（型、ID）で解決します。 `maxCredits`に対して、スキル名、レベル名、および`pointsEarned`を表示します。
4. `dateAchieved`が存在する場合にのみ、レベルを達成済みとしてマークします。
5. 関連する学習を表示するには、インクルードに`learningObject`を追加し、各学習目標の名前とタイプを`included`から読み取ります。

**依存関係：レベルと単位を持つ**&#x200B;個のスキル、スキルレベルにマップされた学習、および学習者の登録。 **回避：**&#x200B;ゲーミフィケーションポイントをスキルクレジットとして扱うか、`GET /skills`を学習者自身のスキルとしてリストすることを避けてください。

### 学習者の興味の度合い選択

1. サポートする各タイプについて、学習者の現在の関心事を読み取ります： `ADMIN_DEFINED`および`INDUSTRY_ALIGNED`。これは、アカウントで有効になっている場合にのみ可能です。
2. 学習者のタイプとして、`nameStartsWith`および選択したタイプで`GET /skillInterest/search`を呼び出します。 学習者が既に持っている結果を非表示にします。
3. 学習者が結果を選択した場合は、結果の`id`と同じ型を使用して`POST /users/{userId}/skillInterest/{id}`を呼び出します。 ボディは送信されません。
4. 関心のある項目をもう一度読み、変更を確認して画面を更新します。
5. 利息を削除するには、利息の`id`を含む`DELETE`を呼び出して入力してから、もう一度読み取って確認してください。

管理者が簡単に定義したピッカーの場合、学習者トークンで`GET /skills?filter.activeSkillsOnly=true&filter.excludeSkillInterest=true`を使用して、学習者がまだ選択していないアクティブなスキルを一覧表示することもできます。

**依存関係：**&#x200B;のアクティブなスキルと、`INDUSTRY_ALIGNED`の業界に合わせた設定。 **避ける：** `external:`プレフィックスを送信する、本文を送信する、またはDELETEの回答では利息が削除されたと想定して送信します。

### 管理能力レポート

1. 信頼されたバックエンドの管理者トークンを使用して、`GET /skills?page[limit]=10&include=levels`のスキル定義を一覧表示します。
2. スコープ内の各ユーザーについて、`page[limit]=10`とincludeを使用してユーザースキルをリストするか、includeとステップ1からの個別のレベルルックアップを使用せずに1ページあたり最大100を使用してユーザースキルをリストします。
3. `relationships.skillLevel.data.id`までにユーザースキルをレベルに参加させ、`relationships.skill.data.id`までにスキルに参加させます。
4. スケジュールされた実行ごとに新しいスキャンを開始し、タイプおよびID別に重複を削除し、要求に合わせます。
5. レポートを表示できるユーザーを制限し、個人データをログから削除します。

**依存関係：**&#x200B;管理者:read、ユーザーAPIからのユーザーのリスト。 **回避：**&#x200B;オフセットを同期位置として保存し、バックエンドを任意のユーザーIDに表示します。

### 管理バックエンドから学習者の興味をシード処理する

1. ユーザーAPIを使用してターゲットユーザーを確認し、承認されたスキルリストを確認します。
2. 学習者の現在の関心事を読み取って、不足している関心事のみを追加します。
3. 管理者:writeのスキルごとに1回、POST操作を呼び出します。 「すでに追加されている」を変更の必要がないものとして扱います。
4. もう一度興味を読み、結果を記録しなさい。

**依存関係：**&#x200B;承認されたビジネス上の理由、管理者:write、アクティブなスキル。 **廃止されたスキルに興味を持つユーザーを追加したり、タイムアウト後に最初に読まずに再試行したりすることは**&#x200B;避けてください。

## 問題を解決してローンチの準備をする

### トラブルシューティングの表

| 現象 | 予想される説明/行動 |
| --- | --- |
| 学習者が他の学習者のスキルを読み取ることはできません | 興味やユーザースキルは、学習者トークンでは自己専用です |
| 撤回したスキルがピッカーに表示される | `filter.activeSkillsOnly=true`を送信するか、検索操作を使用してください |
| 管理アプリにスキルが存在するが、返されない | レベルがないか、削除されたか、業界に合わせたスキルです |
| `GET /skills/{id}`は有効なIDとして400を返します | スキルにレベルがないか、別のアカウントに属しているか、スキルが存在しません |
| `excludeSkillInterest`は、管理者に対する学習者の関心を非表示にしません | 呼び出し元の関心を使用し、アプリケーションでフィルタリングします。 |
| `excludeSkillInterest`は`ids`に影響しません | `ids`の送信時には無視されます |
| 業界に合わせた要求はすべて失敗する | 業界に合わせたスキルがアカウントで有効になっていない |
| 関心事を追加すると、「無効なスキルID」が返されます。 | 関心の種類が正しくないか、`external:`のプレフィックスが送信されたか、スキルがアカウントまたは業界リストにありません |
| 利息を追加すると、「既に追加されています」と返されます | 関心は存在し、変更は必要ありません |
| DELETEは200を返しましたが、関心事はまだリストされています | 削除を完了できませんでした。もう一度読み取って、もう一度試してください |
| 業界に合わせた関心事に`externalSkillName`がありません | `include=skill`を使用して、含まれるスキルの名前を読みます |
| 利息に`userSkills`がありません | 学習者がそのスキルについてまだ進捗状況を把握していない場合、または関心が業界に合っている場合 |
| ユーザーのスキルにクレジットがありますが、`dateAchieved`はありません | レベルは進行中です |
| 学習者がコースを完了しましたが、レベルを達成できませんでした | 獲得したクレジットがレベルの必要なクレジットを下回っている |
| `PAGE_LIMIT_OVER_MAX`と`include` | `include`のリクエストは10件に制限されています |
| 最後の`next`リンクが空のページを返します | 合計がページサイズの倍数である場合に必要です |
| 管理者の関心事リストが空です | ユーザーIDが間違っている可能性があります。不明なユーザーに対してはエラーは返されません |
| 空のPOSTまたはDELETEレスポンスがJSONの解析に違反している | 成功応答に本文がありません |

### 生きる前に

学習者と管理者のワークフローを表すテストアカウントで、次のチェックリストを使用します。

- [ ]各役割の地域ホスト、アプリケーションスコープ、および各テスト学習者の学習者トークンを修正してください。
- [ ] 1つ、2つ、および3つのレベルを持つスキル、廃止されたスキル、およびレベルバッジを持つスキル。
- [ ] `GET /skills`と`filter.activeSkillsOnly`の有無、`ids` （不明なIDを含む）、および`include=levels,levels.badge`。
- [ アクティブなスキル、廃止されたスキル、および不明なIDの] `GET /skills/{id}`。
- [ ]関心の種類、短いテキストと長いテキスト、少なくとも2ページで検索します。
- [ タイプごとに]の関心リスト。学習者自身のIDと別のユーザーのIDが記載され、不明なユーザーに対する管理者リクエストが記載されています。
- [ ]両方の型の関心事を追加および削除します。2回追加します。2回削除します。すべての変更を読み取って確認します。
- [ 両方の状態が利用可能な場合、設定が有効および無効になっている]件の業界に合わせた要求。
- [ ]達成レベルと進行中レベルのユーザースキル、`ids`個のバッチに別のユーザーのIDを割り当て、IDが一致しない詳細操作です。
- [ ] `include`のページサイズ10、`include`のない大きなページ、空の最終ページ、および繰り返しリンクの検出。
- [ ] HTTP 400および401本文、JSONのないゲートウェイエラー、空の成功本文、および`Retry-After`のエラー処理。
- [ ]クライアントコード、ログ、URL、または分析に、トークン、クライアントシークレット、または学習者データがありません。

## CSV に関する FAQ

**`GET /skills`は学習者に割り当てられたスキルを返しますか？**
掲示板で すべての呼び出し元に対してアカウントのスキル定義を返します。 学習者のスキルに`GET /users/{userId}/userSkills`を使用します。

**結果にリタイアしたスキルが含まれているのはなぜですか？**
デフォルトでは、撤回されたスキルが返されます。 `filter.activeSkillsOnly=true`を送信するか、検索操作を使用してアクティブなスキルのみを返します。

**管理者アプリのスキルが不足しています。なぜですか？**
レベルのないスキルは返されません。また、業界に合わせたスキルは`/skills`の一部にはなりません。 スキルのレベルと状態を確認するように管理者に依頼します。

**`ADMIN_DEFINED`と`INDUSTRY_ALIGNED`の違いは何ですか？**
管理者定義スキルは、コンテンツプロバイダーから読み込まれるものを含む、アカウントのスキルです。 業界に合わせたスキルは、業界のスキルリストに由来し、アカウント設定が必要です。また、関係では`external:`という接頭辞で識別されます。

**JSON本文を使用して関心を追加できますか、それとも一括で追加できますか？**
掲示板で 各POSTは、パス値と必要なクエリパラメーターを使用して、本文なしで1つの関心事を加えます。

**関心事を追加すると、学習者にクレジットが付与されますか、それとも登録されますか？**
掲示板で 興味によって、クレジット、登録、ユーザースキル、バッジが変わることはありません。

**なぜDELETEは200を返しましたが、関心は引き続きありますか？**
削除が完了しなかった場合でも、チェックに合格すると成功レスポンスが返されます。 関心のある項目をもう一度読み、必要に応じて再試行します。

**管理者は学習者に`filter.excludeSkillInterest`を使用できますか？**
掲示板で それは常に発信者自身の利益を使用します。 アプリケーションで、学習者の関心やフィルターを読みます。

**あるレベルに向けた進捗状況を表示する方法を教えてください。**
`userSkill.pointsEarned`とレベルの`maxCredits`を比較します。 `dateAchieved`が存在する場合、このレベルに到達します。

**`pointsEarned`は学習者のゲーミフィケーションポイントですか？**
掲示板で そのレベルで取得したスキル単位です。

**学習者が獲得したレベルのバッジを確認するにはどうすればよいですか？**
ユーザースキルに`learnerBadge` （および定義に`learnerBadge.badge`）を含めます。 `skillLevel.badge`は設定済みのバッジのみです。

**ユーザーのスキルIDを自分で作成できますか？**
応答からIDをコピーします。 IDはユーザー、スキル、レベルを組み合わせますが、レコードはユーザーがそのレベルを持つ場合にのみ存在します。

**カーソルまたはオフセットを使用して、前回の実行以降の変更のみを取得できますか？**
掲示板で 実行ごとに新しいスキャンを開始し、タイプとIDで重複を削除します。

**レコードが見つからない場合、404ではなくHTTP 400が取得されるのはなぜですか？**
APIで、見つからないレコードが`code` `OBJECT_DOESNT_EXIST`のHTTP 400として報告されています。

## その他のリソース

次のAdobe Learning Managerリソースを使用して、引き続き連携を構築してください。

- [デベロッパーマニュアル：認証、APIモデル、パラメーター、および例](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual)。
- [地域ごとのSwagger API参照](#test-in-the-swagger-api-reference)。 アプリケーションに一致するロールを選択します。
- [スキルとレベルの作成と変更](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/skills-levels)。
- [学習者のスキルとレベル](https://experienceleague.adobe.com/en/docs/learning-manager/using/learner/skills-levels)。
- [外部ソースからスキルをインポート](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/import-skills-external-sources)。
- [コースを完了した後、スキルを取得できません](https://experienceleague.adobe.com/en/docs/learning-manager/using/knowledge-base/skill-not-achieved)。

永続的なエラーが発生する場合は、エンドポイント、影響を受けるアカウントIDとレコードID、返答のステータス、墨消しされたエラーの詳細をAdobe Learning Managerサポートに連絡してください。 アクセストークンやクライアントシークレットを含めないでください。
