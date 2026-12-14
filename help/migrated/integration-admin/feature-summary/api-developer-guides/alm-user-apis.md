---
title: Adobe Learning Manager User API – デベロッパーガイド
description: 学習者のプロファイル、登録、達成、スキル、通知、報酬をアプリケーションに接続できます。
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: user
endpoint_count: 34
http_methods:
  - GET
  - POST
  - PATCH
  - DELETE
source-git-commit: ec9f7b8592f2b85937b45ed504c2c1465c9f8977
workflow-type: tm+mt
source-wordcount: '32405'
ht-degree: 2%
---

# Adobe Learning ManagerユーザーAPI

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

Adobe Learning Manager User APIを使用して、ユーザーや学習ワークフローを連携します。 パーソナライズされた学習者エクスペリエンスを構築し、サポートされているユーザーと登録タスクを自動化して、実績、スキル、通知、報酬をアプリケーションに取り込むことができます。

このガイドでは、学習者と管理者のアクセス、リクエスト例、関連情報、設定要件、トラブルシューティングなど、34のユーザーAPI操作について説明します。 エンドポイント権限テーブルを使用して、各タスクに適切なアクセス権を選択します。

**開始する前に：**&#x200B;アプリケーションを登録し、必要なアクセス許可を持つアクセストークンを取得します。 ユーザーの変更、登録、進捗状況のリセット、成績およびポイントトランザクションを、学習者データで使用する前にテストアカウントでテストできます。

[アカウント地域のSwagger API参照を開きます](#test-in-the-swagger-api-reference)。

## 目次

1. [スコープとリソースマップ](#scope-and-resource-map)
2. [クイックリファレンスとロールマトリックス](#quick-reference-and-role-matrix)
3. [管理者、作成者、統合の設定の依存関係](#admin-author-and-integration-setup-dependencies)
4. [認証、地域、プライバシー、書き込みの安全性](#authentication-regions-privacy-and-write-safety)
5. [規約、ペイロード名、ページ割り当て、制限](#conventions-payload-families-pagination-and-limits)
6. [リソースフィールドとリレーションシップリファレンス](#resource-field-and-relationship-reference)
7. [エンドポイント1: GET /user](#endpoint-1)
8. [エンドポイント2: GET /userGroups/{userGroupId}/users](#endpoint-2)
9. [エンドポイント3: GET /users](#endpoint-3)
10. [エンドポイント4: POST/users](#endpoint-4)
11. [エンドポイント5: GET /users/{email}/accounts](#endpoint-5)
12. [エンドポイント6: DELETE /users/{id}](#endpoint-6)
13. [エンドポイント7: GET /users/{id}](#endpoint-7)
14. [エンドポイント8: PATCH /users/{id}](#endpoint-8)
15. [エンドポイント9: GET /users/{id}/enrollments](#endpoint-9)
16. [エンドポイント10: POST /users/{id}/enrollments](#endpoint-10)
17. [エンドポイント11: DELETE /users/{id}/enrollments/{enrollmentId}](#endpoint-11)
18. [エンドポイント12: GET /users/{id}/enrollments/{enrollmentId}](#endpoint-12)
19. [エンドポイント13: PATCH /users/{id}/enrollments/{enrollmentId}](#endpoint-13)
20. [エンドポイント14: POST /users/{id}/userRedeemGamificationPoints](#endpoint-14)
21. [エンドポイント15: GET /users/{userId}/learningObjects/{loId}/userBadges](#endpoint-15)
22. [エンドポイント16: POST /users/{userId}/moduleResetPost](#endpoint-16)
23. [エンドポイント17: GET /users/{userId}/skillInterest](#endpoint-17)
24. [エンドポイント18: GET /users/{userId}/userBadges](#endpoint-18)
25. [エンドポイント19: GET /users/{userId}/userBadges/{id}](#endpoint-19)
26. [エンドポイント20: GET /users/{userId}/userGroups](#endpoint-20)
27. [エンドポイント21: POST /users/{userId}/userModuleGrade](#endpoint-21)
28. [エンドポイント22: GET /users/{userId}/userNotifications](#endpoint-22)
29. [エンドポイント23: GET /users/{userId}/userSkills](#endpoint-23)
30. [エンドポイント24: GET /users/{userId}/userSkills/{id}](#endpoint-24)
31. [エンドポイント25: POST /users/externalGamificationPoint](#endpoint-25)
32. [エンドポイント26: POST /avatar](#endpoint-26)
33. [エンドポイント27: DELETE /avatar](#endpoint-27)
34. [エンドポイント28: GET /users/{id}/calendar](#endpoint-28)
35. [エンドポイント29: GET /users/userNotifications/{id}](#endpoint-29)
36. [エンドポイント30: PATCH /users/{userId}/userNotifications/{id}](#endpoint-30)
37. [エンドポイント31: PUT /users/{userId}/userNotificationsMarkRead](#endpoint-31)
38. [エンドポイント32: GET /userSettings](#endpoint-32)
39. [エンドポイント33: PATCH/userSettings](#endpoint-33)
40. [エンドポイント34: GET /loResourceGrades/{id}](#endpoint-34)
41. [エラーのトラブルシューティング](#troubleshoot-errors)
42. [重要な使用上の注意](#important-usage-notes)
43. [共通ワークフローの作成](#build-common-workflows)
44. [問題を解決してローンチの準備をする](#resolve-issues-and-prepare-for-launch)
45. [CSV に関する FAQ](#faq)
46. [その他のリソース](#additional-resources)

正確なJSONキーとクリーンコールの拡張手順については、[includeを使用した関連情報の取得](#use-include-to-retrieve-related-information)を参照してください。

## スコープとリソースマップ

**user**&#x200B;タグはAPI参照グループであり、単一の単一承認境界ではありません。 これらの操作は、複数のリソースタイプとアプリケーションワークフローにまたがって行われます。

| 面グラフ | 操作 | 主な懸念事項 |
| --- | --- | --- |
| IDとユーザーのライフサイクル | 現在のユーザー、ユーザーリスト/詳細/作成/更新/削除、電子メールアカウントの検出 | ID、これらの詳細に責任を負うシステムによる所有権、プライバシー、フィールドの編集機能 |
| グループ | グループメンバー；ユーザーのグループ | オーディエンスのメンバーシップと可視性（自動登録ではない） |
| 登録 | /users/{id}/enrollmentsの下のList/create/detail/update/delete | 管理者の割り当てとコースのコンテンツアクセスの日付 |
| 資格情報 | ユーザーごとのバッジのリスト/詳細およびLOごとのバッジ | 獲得済み賞と設定済みバッジの定義 |
| スキル | スキルの関心事と獲得/進捗状況のユーザースキル | 関心は達成ではなく、ユーザースキルはスキル定義ではありません |
| 通知 | ユーザー通知リスト、詳細、更新、既読のマーク | このリストは、管理者コンテキストを含め、APIでは自己専用です。詳細、更新、読み取りマークは学習者のみです |
| 進行状況とグレーディング | moduleResetPost; userModuleGrade | 破壊的な進捗状況の変更、達成に伴う副作用、コンテンツ/インスタンスの識別情報 |
| ゲーミフィケーション | ポイントの引き換え、外部ポイントの追加 | 金融的な取引規律と結果のチェック |
| 学習者のセルフサービス | アバター、カレンダー、妨害しない設定、1つのモジュールリソースのグレード | ログインした学習者に対して実行する学習者専用操作 |

### 重要な用語

- **ユーザー**：文字列ユーザーIDで識別されるALMアカウントユーザー。 1人の個人/電子メールが複数のアカウントに関連付けられている場合があります。 ALMユーザーレコードは、Adobe ID削除APIではありません。
- **内部/外部**:ユーザー構成。OAuthロールではありません。 UIが他の外部ユーザーのオンボーディングワークフローをサポートしている場合でも、ここでcreate-user操作を受け入れるのは内部のみです。
- **学習者/管理者**：有効なAPIの役割。 UIで両方の役割を持つユーザーは、学習者コンテキストトークンが管理者トークンとして動作することはありません。
- **学習目標(LO)**:コース、学習プログラム、資格認定、作業計画書。 学習プログラム（学習パスとも呼ばれます）は、APIの用語であるlearningProgramを保持します。
- **LOインスタンス**: LOの具体的なインスタンス/スケジュール。 パブリックインスタンスIDはユーザー登録IDではありません。
- **登録**:インスタンス内の特定のユーザーの登録です。 戻り値IDは保持する必要があります。他のIDをアプリケーションコードに分割して取得しないでください。
- **プライマリ登録と追加登録**:コースで複数登録が許可されている場合、学習者はコースに1つのプライマリ登録を持ち、同じコースの他のインスタンスに追加の登録を持つことができます。 それぞれに固有の登録IDがあります。 デフォルトの登録リストでは、プライマリ登録のみが戻されます。 エンドポイント10を参照してください。
- **ユーザーバッジ/ユーザースキル/スキルの関心事** ：それぞれ受賞記録、学習者のスキル/進捗状況の記録、学習者の関心事です。 「なし」は、バッジ/スキルの定義の基礎と置き換えることができます。

## クイックリファレンスとロールマトリックス

すべてのパスは、**/primeapi/v2**&#x200B;が続く地域ホストに対する相対パスです。 パスとパラメーター名では、大文字と小文字が区別されます。 「サポートされていない」とは、その役割のSwagger API参照に存在しないことを意味します。クエリパラメーターを追加すると、その役割が許可されるわけではありません。

| # | 操作 | 学習者のコンテキスト | 管理コンテキスト | 主な制限 |
| --- | --- | --- | --- | --- |
| 1 | `GET /user` | 学習者:read | 管理者:read | 認証された発信者 |
| 2 | `GET /userGroups/{userGroupId}/users` | 非対応 | 管理者:read | 管理者グループのメンバーシップの読み取り |
| 3 | `GET /users` | 学習者:read | 管理者:read | 学習者の可視性とゲーミフィケーションルール |
| 4 | `POST /users` | 非対応 | 管理者:write | 内部アクティブな作成のみ |
| 5 | `GET /users/{email}/accounts` | ロール固有のスコープがありません | ロール固有のスコープがありません | 特別なアカウント検出宣言（エンドポイント5を参照） |
| 6 | `DELETE /users/{id}` | 非対応 | 管理者:write | APIでは204、永続的な消去操作では無効 |
| 7 | `GET /users/{id}` | 学習者:read | 管理者:read | 明示的なターゲット、可視性およびピアフィールドの制限 |
| 8 | `PATCH /users/{id}` | 学習者:write | 管理者:write | 学習者の自己/編集可能なサブセット。管理者による違い |
| 9 | `GET /users/{id}/enrollments` | 非対応 | 管理者:read | 管理者のみ、デフォルトのLOタイプのコース |
| 10 | `POST /users/{id}/enrollments` | 非対応 | 管理者:write | 管理者割り当て。クエリパラメーター、JSON本文なし |
| 11 | `DELETE /users/{id}/enrollments/{enrollmentId}` | 非対応 | 管理者:write | 管理者のみ；作業計画書の登録解除が拒否されました |
| 12 | `GET /users/{id}/enrollments/{enrollmentId}` | 非対応 | 管理者:read | 登録はパスユーザーに属している必要があります |
| 13 | `PATCH /users/{id}/enrollments/{enrollmentId}` | 非対応 | 管理者:write | コースlastAccessDateのみ |
| 14 | `POST /users/{id}/userRedeemGamificationPoints` | 非対応 | 管理者:write | 管理者ポイント引き換え書き込み |
| 15 | `GET /users/{userId}/learningObjects/{loId}/userBadges` | 非対応 | 管理者:read | 管理者のみ；カーソルのページ割り当て |
| 16 | `POST /users/{userId}/moduleResetPost` | 学習者:write、学習者:read | 管理者:read、管理者:write | 学習者の進行状況を変更します。ロール固有のコントロールです。 |
| 17 | `GET /users/{userId}/skillInterests` | 学習者:read | 管理者:read | 必要な関心の種類フィルター |
| 18 | `GET /users/{userId}/userBadges` | 学習者:read | 管理者:read | 学習者のオフセット；管理者カーソル |
| 19 | `GET /users/{userId}/userBadges/{id}` | 学習者:read | 管理者:read | 学習者の自己；審査の所有権チェック |
| 20 | `GET /users/{userId}/userGroups` | 学習者:read | 管理者:read | 学習者の自己：アナウンスフィルターを使用した学習者のみ |
| 21 | `POST /users/{userId}/userModuleGrade` | 非対応 | 管理者:write | モジュールのグレード。部分更新ではありません。 |
| 22 | `GET /users/{userId}/userNotifications` | 学習者:read | 管理者:read | 管理者の場合もセルフオンリー |
| 23 | `GET /users/{userId}/userSkills` | 学習者:read | 管理者:read | 学習者の自分自身、明示的IDの所有権チェック |
| 24 | `GET /users/{userId}/userSkills/{id}` | 学習者:read | 管理者:read | 学習者のセルフ、ユーザーのスキルIDの所有権 |
| 25 | `POST /users/externalGamificationPoint` | 非対応 | 管理者:write | 管理者外部ポイントイベントの書き込み |
| 26 | `POST /avatar` | 学習者:write | 非対応 | 学習者の自分自身。画像はURLによって提供されます。 |
| 27 | `DELETE /avatar` | 学習者:write | 非対応 | 学習者の自分自身。アバターを削除します。 |
| 28 | `GET /users/{id}/calendar` | 学習者:read | 非対応 | 学習者カレンダー。月、四半期、年のウィンドウから選択します。 |
| 29 | `GET /users/userNotifications/{id}` | 学習者:read | 非対応 | 通知は1つ。パスにユーザーIDがありません。 |
| 30 | `PATCH /users/{userId}/userNotifications/{id}` | 学習者:write | 非対応 | 学習者の自分自身、読み取りとアクションの状態 |
| 31 | `PUT /users/{userId}/userNotificationsMarkRead` | 学習者:write | 非対応 | 学習者の自分自身； JSON配列本文 |
| 32 | `GET /userSettings` | 学習者:read | 非対応 | 呼び出し元の応答不可の設定 |
| 33 | `PATCH /userSettings` | 学習者:write | 非対応 | 呼び出し元の設定の部分更新 |
| 34 | `GET /loResourceGrades/{id}` | 学習者:read | 非対応 | 成績は呼び出し元に属している必要があります |

### 不明確な承認規則

- 5つの/users/{id}/enrollments操作はすべて&#x200B;**admin-only**&#x200B;です。 別の学習者登録エンドポイントが別の場所に存在します。これらのパスで学習者自身のIDを置き換えて利用することはできません。
- GET /userは常に認証された呼び出し元を解決します。 GET /users/{id}は、可視性の対象となる明示的にターゲット指定されたプロファイル読み取りであり、必ずしも自己専用の処理ではありません。
- 学習者によるプロファイルのPATCHは自分自身のみに適用され、編集可能なサブセットは制限されます。 管理PATCHは、そのスーパーセットではありません。2つのロールは、異なるフィールドを変更できます（エンドポイント8を参照）。
- GET /users/{userId}/userNotificationsは、APIの管理者トークンに対しても&#x200B;**セルフオンリーです**。 リストされている管理者:readは、「すべてのユーザーの受信トレイを読み取る」という意味ではありません。
- スキルの関心事、ユーザースキル、ユーザーバッジ、およびユーザーグループは、学習者の通話を自分自身に制限します。 管理者による読み取りは、アカウントおよび操作固有のチェックの対象となります。
- Swagger API参照に読み取りおよび書き込み権限がリストされていても、`moduleResetPost`の進行状況が変更されます。 承認済みの学習者またはサポートワークフローでのみ使用してください。 統合管理者にアプリケーションの権限を確認してもらいます。権限ラベルのためにアクションを読み取り専用として扱わないでください。
- 電子メールアカウントの検出は、APIリファレンスに認証チェックを必要としないという記述があり、役割固有のスコープは宣言されていません。 表示する前に、ゲートウェイまたはネットワークの要件を確認してください。また、適用されるプライバシー上の注意については、エンドポイント5を参照してください。
- エンドポイント26 ～ 34 （アバター、カレンダー、通知の詳細、更新とマーク読み取り、設定、リソースの成績）は&#x200B;**学習者のみ**&#x200B;です。 これらのユーザーはadmin APIの参照に存在しないため、学習者IDを使用しても、管理者トークンはこれらのユーザーを呼び出すことができません。

## 管理者、作成者、統合の設定の依存関係

### IDおよびユーザー管理の設定

1. 必要な権限のみを持つ統合/OAuthアプリケーションを登録します。 信頼されたバックエンドに管理資格情報を保持します。
2. ALMの地域アカウント、ユーザー人口、ライセンス/登録要件、および各フィールドのデータを担当するシステムを確認します。
3. 管理者UIで、**ユーザー/内部/外部**、アクティブ/カスタムフィールド、許可された値、固有識別子ルール、マネージャーの割り当て、および該当するアカウントポリシーを確認します。
4. 人事、ディレクトリ、CSV、SSO、またはコネクター統合でユーザーの詳細を管理する場合は、それぞれの値がどのシステムに含まれているかを確認します。 責任のあるシステムまたは座標の変更を更新して、次の同期が意図したプロファイル値を置き換えないようにします。
5. 社外ユーザーの場合は、サポートされている&#x200B;**外部登録プロファイル**&#x200B;のワークフロー（有効化、人数制限、有効期限、許可されているドメイン、および必要に応じて電子メール確認）を構成します。 POST/usersは外部ユーザー登録エンドポイントではありません。
6. ある学習者が別の学習者を検索できる、またはユーザーが目的のカタログやリーダーボードに表示されると想定する前に、ユーザーグループ/オーディエンスルールおよび外部登録プロファイルを設定します。
7. 実際の有効な学習者/管理者トークンを使用して個別にテストします。 管理者UIの表示は、学習者の可視性テストとしては適切ではありません。

### 構成からAPIへの依存関係マップ

| 所有者/設定 | APIへの影響 | 統合ルール |
| --- | --- | --- |
| 管理者：アクティブフィールド/カスタムメタデータ | 書き込み可能なプロファイルフィールド、許可された値、グループ化、一意性/検証エラーの可能性 | 正確なフィールド名とアカウントでサポートされる値を使用します。1つのアカウントからフィールドリストを作成しないでください。 |
| 管理者/アップストリームIDシステム：メールと一意のID | IDの競合、ログイン・リンケージ、将来の同期 | 変更を表示専用の編集ではなく、ID操作として扱う |
| 管理者：ユーザータイプ/外部登録プロファイル | ユーザー発見と学習者のピア可視性の境界 | 社内と社外の学習者が1つのグローバルディレクトリを共有すると想定しない |
| 管理者：マネージャーとロール | 組織の階層と権限 | 応答フィールドは、すべての呼び出し元が変更できる証明ではありません |
| 管理者：ゲーミフィケーションの有効化/範囲/機密性 | ユーザーリストとリーダーボードの動作；ポイントの表示 | 学習者の結果が空になる、または制限される場合は、慎重に検討する必要があります。機密ユーザーと対象範囲の競合を尊重します。 |
| 管理者：ソーシャル学習と学習者の表示設定 | 表示ロジックでの他のユーザーの学習者発見に影響する可能性がある | 学習者リストを無制限の管理用書き出しとして使用しない |
| 管理者：グループ/動的グループ化ルール | グループメンバーリストとユーザーグループメンバーシップ | フィールドを更新すると、処理後のグループに影響する場合があります。メンバーシップは、コースの直接登録を自動的に意味するわけではありません |
| 作成者： LO公開、モジュール、スキルタグ、バッジ | 割り当て、リセット、採点、または最終的に獲得できるもの | 最初に設定を読み取ります。バッジ/スキルの添付ファイルは取得された資格情報ではありません。 |
| 管理者/作成者：インスタンス、シート、期限、登録タイプ | 登録/登録解除の適格性とインスタンスの選択 | 目的の登録を特定するには、可視性またはLO IDだけでは不十分です |
| 管理者/作成者：複数登録/インスタンス切り替え設定 | 複数のコースインスタンスと成績の属性 | 正しいインスタンスを明示的に選択してください。allowMultiEnrollmentはアカウントポリシーの汎用放棄ではありません |
| 管理者/作成者：モジュールのリセット/複数回の試行 | 学習者リセットの制御と許可された試行回数のワークフロー | サポートされているプレーヤー/リセットのセマンティクスを使用します。試行タイムスタンプを作成したり、ロック/ポリシールールをバイパスしたりしないでください |
| 管理者：外部ゲーミフィケーション/報酬ワークフロー | ポイント付与と引き換え結果のチェック | 独自のイベント/引き換え仕訳帳を管理します。これらのペイロードでは、重複防止キーは設定されません |
| 管理者：社内/業界に合わせたスキル | スキルの関心事タイプと使用可能な定義 | 業界に合わせた関心を持つ企業には、適切な機能/構成が必要 |
| 管理者：通知チャネルとローカライゼーション | どの通知が存在し、レンダリングされた言語か | リストしても通知は送信されず、読み取りマークもされません。 |
| 管理者：ユーザーの削除/保持ポリシー | ライフサイクルとダウンストリームの影響 | DELETE/users/{id}は論理的な削除であり、すべてのAdobeシステムから元に戻せない削除を行った証拠ではありません。削除は別の管理手順です |

### 登録とコンテンツの前提条件

登録書き込みを行う前に、別途ドキュメント化されたコンテンツAPIを通じて、目的のLOとそのインスタンスを読み取ってください。 ターゲットアカウントに返されたIDを使用して、LOの種類、公開/ライフサイクル、インスタンスの状態、日付、および関連する登録ポリシーを確認します。 レポートの場合は、登録IDから推測するのではなく、適切な関連LO/インスタンスリソースを含めてください。

成績を投稿したり、進捗状況をリセットしたりする前に、学習者、登録、コースインスタンス、現在のモジュール/リソースIDを確認します。 作成者に、モジュールのバージョンと完了要件を確認するように依頼します。 これらの変更は学習の進行状況および関連する成果に影響を与える可能性があるため、後で結果を確認してください。

### UIとAPIの境界

管理者UIでは、この34以上の操作セットで、一括インポート、外部登録、役割管理、削除、レポート、および通知構成をサポートできます。 作成者UIは、コンテンツ/インスタンスと完了設定を管理します。 これらのユーザーAPIは、すべてのUIアクションに取って代わるものではなく、スキル、バッジ、通知、アカウント作成に関する文書化されていない書き込みエンドポイントを確立するものではありません。

## 認証、地域、プライバシー、書き込みの安全性

ほとんどの操作で、エンドポイントごとに表示される、学習者:read、学習者:write、管理者:read、または管理者:writeを含むOAuthベアラートークンが使用されます。 電子メールアカウントの検出には明確な宣言があります。APIのリファレンスには、認証チェックを必要としないことが記載されています。 その「エンドポイント」セクションを参照してください。 参照ロールセレクターは、既存のトークンの権限ではなく、表示されるAPI参照を変更します。

### Swagger APIリファレンスのテスト

Adobe Learning Managerアカウントをホストする地域の参照を開きます。 承認とAPI要求には同じ地域ホストを使用します。 使用する地域が不明な場合は、管理者にアカウントのログイン地域の確認を依頼してください。

| アカウント領域 | Swagger APIリファレンス | APIホスト |
| --- | --- | --- |
| 米国 | [US Swagger API参照を開く](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| EU | [EU Swagger API参照を開く](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [APAC Swagger API参照を開く](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| フランス | [France Swagger API参照を開く](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

1. **役割の選択**&#x200B;で、エンドポイントに指定されている&#x200B;**学習者**&#x200B;または&#x200B;**管理者**&#x200B;を選択します。 「**認証**」を選択し、一致するアカウントにログインします。 API参照で役割を選択すると、表示されるエンドポイントが変更されます。アプリケーションに追加の権限が付与されることはありません。
2. **ユーザー**&#x200B;を展開し、テストするエンドポイントを開きます。 必要なパスとクエリの値を入力します。 JSON本文を受け入れるエンドポイントの場合は、サンプル値をテストアカウントの詳細に置き換えた後に、リクエスト本文フィールドにサンプル本文を貼り付けます。
3. **Try it Out!**&#x200B;を選択します。 をクリックしてリクエストを送信します。 役割とアカウントで使用できるエンドポイントを試すことができます。 **URLの要求**、生成された&#x200B;**Curl**&#x200B;の値、および応答の状態と本文を同じページで確認してください。 リクエストURLがアカウントの地域ホストを使用していることを確認します。
4. 共有する前に、リクエストURL、Curl値、または応答からアクセストークンと個人データを削除します。

**重要：**&#x200B;データを変更する要求には、テストアカウントとテストレコードを使用してください。 **お試しください！** 実際のリクエストを送信し、プロファイル、登録、成績、進捗状況、またはポイントを変更できます。

### ヘッダー

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

JSON-bodyの書き込みには、以下も使用します。

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

POSTは必ずしもJSON本文を意味しません。 管理登録の作成とモジュールのリセットには、クエリパラメーターを使用します。これらの例を文書化されていないJSON本文に書き換えないでください。

### プライバシーと最小権限

- ログイン済みの登録済み学習者に対しては、学習者APIを使用します。 各学習者のアクセス権は個人に帰属します。匿名のデータフィードを提供するために、1つの共有学習者トークンを使用しないでください。
- 独自のバックエンドで認証を強制します。 任意のユーザーIDを受け入れ、強力なadminトークンの下に転送するエンドポイントは表示しないでください。
- メールアドレス、プロファイル、カスタムフィールド、登録履歴、通知、スキルレコード、アサーション、グループメンバーシップは、すべて個人の場合と組織の方針に依存する場合があります。 承認されたデータを返し、ログ/キャッシュを最小限に抑えます。
- アカウントの検索では、アカウントの関連付けを表示できます。 これを電子メール列挙に変換しないでください。周囲の検出フローを保護し、レート制限します。
- ベアラートークン、クライアントシークレット、含まれているユーザーオブジェクト全体、署名済みURL、通知コンテンツ、またはサーバーデバッグ診断を公開しないでください。 例やログを墨消しします。
- 公開資格情報の共有には、個別の同意、スコープ指定された共有参照、有効期限/失効、および発行者がサポートする検証が必要です。 include=badgeだけでは学習者の名前は取得されません。include=learnerでは、返されるすべてのフィールドの公開は許可されません。

### 変化を安全に治療する

変更を送信する前に、操作参照と対象のターゲットをアプリケーション内に保持します。 これらの要求は、文書化された重複防止キーを提供しません。 タイムアウト後、アクションを再送信する前に、アクションが既に完了しているかどうかを確認してください。 これは、ユーザーの作成、成績や答案の変更、ポイントの付与や引き換えなどに特に重要です。 別の要求を送信する前に、識別可能な検証エラーを修正します。 一般的なHTTP 400だけでは原因を特定できません。書き込みの結果が不明な場合は、最初に結果を確認してください。

破壊的なワークフローには、テストアカウントとオペレーターの慎重な確認を使用します。 レスポンス本文を持たないDELETEは、JSONの解析エラーではなく、成功する可能性があります。 すべてのHTTP 200レスポンスをJSONリソースと間違えないでください。また、すべてのPOST/PATCH/DELETE呼び出しのポリシーテンプレートとしてGETの再試行を使用しないでください。

## 規約、ペイロード名、ページ割り当て、制限

### 識別子とリソースエンベロープ

文字列IDを返されたとおりに使用します。 ユーザーID、グループID、アカウントID、登録ID、モジュール/リソースID、userBadge / userSkill IDは、異なるリソースを識別します。 URLビルダーを使用して、パス/クエリ値をエンコードします。電子メール参照では、エスケープされていないURLを連結するのではなく、+（%2Bとしてエンコード）などの特殊文字を含む電子メールパスセグメントをエンコードします。

LO検出では、course:77341やlearningProgram:9102などの接頭辞のあるパブリックIDを使用します。 インスタンスと登録には、独自のパブリックIDフォームがあります。 **モジュールグレードのペイロードでは、例**&#x200B;に示す別のコース/モジュール/ courseInstanceの関係を使用します。learningObjectまたはloResourceの識別子は、これらの関係に機械的に置き換えないでください。

一般的なリソース応答構造：

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {"name": "Jordan Lee", "email": "jordan.lee@example.com"},
    "relationships": {
      "manager": {"data": {"id": "48001", "type": "user"}}
    }
  }
}
```

この管理者/セルフプロファイルの省略例は、ピア学習者が電子メール/マネージャーを読み取ることができる保証ではありません。 通常、リストは配列としてデータを返します。 include要求は、利用可能な場合に含まれる関連リソースを返します。 join by (type, id)であり、配列の位置やidだけではありません。 存在しない、NULL、空、墨消しされた、および部分的に使用不可の関連データを処理します。

### 要求本文が均一ではありません

| 操作 | 形式をリクエスト | 重要ルール |
| --- | --- | --- |
| POST/ユーザー | JSON:API-styleデータ/型/属性 | type=user; no data.id；必須の電子メール、名前、userType=内部 |
| PATCH /users/{id} | JSON:API-style data/id/type/attributesとサポートされているリレーションシップ | data.idはパスIDと同じである必要があります。学習者は、読み取り可能なすべてのユーザーフィールドを変更することはできません。 |
| POST/users/{id}/enrollments | クエリパラメーター | 必須のloIdおよびloInstanceId。allowMultiEnrollmentを意図的に含めます。JSON本文は公開されていません。 |
| PATCH登録 | JSON:API-style data/id/type/attributes | コースのlastAccessDateのみ。任意の進捗状況、スコア、ステータスPATCHは不可 |
| POSTの引き換えポイント | フラットJSON | pointsToBeRedeemed;データラッパーがありません |
| moduleResetPost POST | クエリパラメーター | コース/リソース識別子。学習者の試行制御。JSON本文ではありません。 |
| userModuleGrade POST | JSON:API-styleデータ/型/属性/リレーションシップ | 学習者、モジュール、コースは必須です。courseInstanceはAPIで必須ではありませんが、インスタンス固有のグレーディング用に目的のインスタンスを送信します |
| POSTexternalGamificationPoint | フラットJSON | userId, eventTime, points, source; no data wrapper |
| POST/アバター | フラットJSON | 単一属性`imageUrl`。データラッパーがありません |
| PATCH /users/{userId}/userNotifications/{id} | JSON:API-style data/id/type/attributes | `attributes.read`は必須です |
| PUT /users/{userId}/userNotificationsMarkRead | 通知IDのJSON配列 | `application/json`コンテンツ型。データラッパーがありません |
| PATCH/userSettings | JSON:API-style data/id/type/attributes | `data.id`は`<userId>_setting`です。送信したDND値のみが変更されます |
| GET/DELETEのオペレーション | 公開されたJSONリクエスト本文がありません | パス/クエリパラメーターを置き換える本文を作成しない |

不明なペイロードキーまたは属性は、APIの一部で無視することができ、確実に拒否されることはありません。 JSONのnullは、「このフィールドをクリアする」とは異なる方法で処理することもできます。 200応答からupdate/deleteセマンティクスを推測しないでください。エンドポイント固有のフィールドを使用して、意図した値を読み返します。

### ページ割り付けは役割およびエンドポイントに固有

| リスト | 学習者APIリファレンス | 管理者APIリファレンス | メモ |
| --- | --- | --- | --- |
| /users | オフセット（offsetを使用します。戻されたカーソルは学習者に使用されません） | `ids`を使用しない`sort=id`または`sort=-id`のカーソル。それ以外の場合はオフセット | 返された継続を優先。オフセットは上限で制限され（デフォルトでは500、アカウントごとに異なる可能性あり）、名前のソートはデフォルトで拒否される |
| /userGroups/{userGroupId}/users | 非対応 | オフセット | カーソルページングではなくオフセットページングを使用します |
| /users/{id}/enrollments | 非対応 | カーソル | デフォルトのfilter.loTypes=course、4つのLOタイプのすべてではない |
| /users/{userId}/learningObjects/{loId}/userBadges | 非対応 | カーソル | ロールAPI参照は、ここでオフセットを公開しません |
| /users/{userId}/skillInterest | オフセット | オフセット | 必須タイプフィルター、デフォルトのsort=dateCreated |
| /users/{userId}/userBadges | **オフセット** | **カーソル** | 一方のロールの継続スキームをもう一方にコピーしないでください |
| /users/{userId}/userGroups | オフセット | オフセット | 学習者のアナウンス専用フィルターは管理者パラメーターではありません |
| /users/{userId}/userNotification | カーソル | カーソル、自己のみ | カーソルは整数の位置です。戻り値は変更フィードではなく継続として扱われます |
| /users/{id}/calendar | ページ化されていません | 非対応 | ページングの代わりに、月、四半期、年と月、または現在の月を選択します |
| /users/{userId}/userSkills | オフセット | オフセット | デフォルトのsort=dateAchieved。IDには所有権チェックがあります。 |
| 電子メールアカウントの検索 | ページパラメーターが公開されていません | ページパラメーターが公開されていません | ページング/書き出しインターフェイスを作成しない |

スケジュールされたスキャンの新しい要求シーケンスを開始します。 返されたカーソルを同じリクエストコンテキスト（地域/アカウント、ロール/ユーザー、フィルター、含む、並べ替え）内でのみ渡します。 カーソルは、後で同期、安定したスナップショット、1回限りのフィード、または削除ストリームを保存する位置ではありません。 重複レコードを削除し、リソースの種類とIDで結果を比較します。 オフセット/カーソルスキームを混在させたり、IDを解析してカーソルを構築したりしないでください。

オフセットスキャンの場合は、指定されている場合は次のリンクを優先します。それ以外の場合は、要求されたページサイズに従って進め、終端ガードを使用して、リストの変更時に結果を再確認します。 短くフィルタリングされた/部分的に読み込まれたページは例外なく完了するわけではなく、続きとエラーを検査します。 繰り返されるカーソル/リンクを拒否して、無限ループを防ぎます。

### ページ制限、バッチ制限およびレート単位

- 通常、公開されたページの説明はデフォルトで10になり、最大で10と表示されます。 このガイドの例では、10を移植可能に使用します。
- `page[limit]=10`を標準の開始点として使用します。 `include`を使用しない場合、リストのいくつかのエンドポイント（`/users`、グループメンバー、登録、スキルの関心事、ユーザーグループ、ユーザースキル、およびバッジリスト）でも、最大100件の要求が受け付けられます。`include`の要求は10件に制限されます。 大きなページを使用する前に、Swagger APIのリファレンスでエンドポイントを確認してください。
- 通知リクエストには10のページサイズを使用します。 大きなページサイズ設定を別のリストのエンドポイントからコピーしないでください。
- ユーザースキルが`restrictPageLimitIncludes`を公開しています。 これは予約済みで何の影響も与えないので、設定しないでおきます。 PAGE\_LIMIT\_OVER\_MAXを処理し、10に戻します。
- 明示的なidバッチは、これらの操作に対する共有のデフォルト検証で10に制限され、コンマ区切りの値としてカウントされます（繰り返されたidは再びカウントされます）。 大きい値にno-includeページを指定しても、idキャップは上がりません。 IDは、通常のページ割り付けをバイパスしたり、直接参照パスを使用したりできます。通常のページ、並べ替え、フィルターのセマンティクスは同一のままだと仮定しないでください。
- 個々のインクルードパスは、7つのドット区切りのセグメントに制限されています。 上限は、コンマで区切られたインクルード文字列の合計ではなく、パスごとに適用されます。
- ユーザー/グループメンバーのリストは、API参照でデフォルトでID / -IDに並べ替えられます。name / -nameは非推奨となり、アカウントで従来の名前の並べ替えが有効になっていない限り、拒否されます。 現在の許可された値に含まれていない名前の並べ替えにクライアントを依存させないでください。
- `/users`オフセットの上限は既定で500です。勘定に別の値を指定することもできます。 大きいオフセットは、「サポートされているページオフセット値はNです」というメッセージと共に`BAD_REQUEST`を返します。Nは適用される上限です。 カーソルページング(admin, `sort=id`)を使用して詳細なスキャンを行います。

各エンドポイントセクションには、独自にアドバタイズされたレートが一覧表示されます。 **rpm**&#x200B;は1分あたりのリクエスト数、1時間あたりの&#x200B;**rph**&#x200B;のリクエスト数を意味します。 一部の管理者ユーザー/登録GETの処理では、500 rpmではなく500 rphが通知されます。 公開済みの番号を使用しないことは、無制限の使用ではありません。アカウント/アプリ/共有ゲートウェイの制限が適用される場合があります。 再試行後は維持し、同時実行を減らし、適切なスロットリング/一時的なエラーに対してジッター付きの制限されたバックオフを使用します。

### 関連情報を含める

`include`でリレーションシップ名を使用します。 例えば、ユーザーに`manager`と`account`、登録に`learningObject`と`loInstance`、ユーザーバッジに`badge`、`learner`および`model`があるとします。 追加は、エンドポイントがパラメーターをリストする場合にのみ含まれます。 通知の読み取りはサポートされません。予定表ではリレーションシップ`course`、`containerLO`、`instructors`および`room`が公開され、ユーザーのグループリストでは無視されます。

```text
/user?include=manager,account
/users/48213/enrollments?include=learningObject,loInstance
/users/48213/userBadges?include=badge,model
/users/48213/userSkills?include=skill,skillLevel
```

それぞれの例でも、適切なロールとユーザーコンテキストが必要です。 別のリソースを介してユーザーを要求しても、プライバシー/フィールドの表示に関する制限は削除されません。 共有フレームワークによってサポートされている選択されたフィールドは、承認境界ではなく、すべての未指定/強制データが表示されなくなるとは限りません。 すべてを意識的に行います。大規模なリレーションシップグラフにより、コストが増加し、問題が発生しやすくなります。

### 関連情報を取得するにはincludeを使用します

**注意：**&#x200B;例では、サンプルIDを使用し、応答を短縮しています。 IDをアカウントの値に置き換えます。 使用可能なフィールドおよび関連情報は、呼び出し元の権限およびアカウント設定によって異なります。

#### includeを追加する前に読み取るJSONキー

| 質問 | 単一リソースの応答 | リストの応答 |
| --- | --- | --- |
| 主なリソースはどこにありますか？ | **データ** | **data\[]**&#x200B;の各エントリ。data\[0]は例であり、結果全体ではありません |
| これはどんなリソースですか？ | **data.type** | **data\[インデックス].type** |
| IDはどこにありますか？ | **data.id** | **data\[インデックス].id** |
| 通常のフィールド値はどこにありますか？ | **data.attributes** | **data\[index].attributes** |
| 関係の結び付きはどこにありますか？ | `data.relationships.<relationship>.data` | `data[index].relationships.<relationship>.data` |
| 完全に含まれる関連リソースはどこにありますか？ | 最上位レベルの&#x200B;**含まれています\[]** | 同じ最上位レベルの&#x200B;**が含まれています\[]**。すべてのプライマリレコードによって共有されています |
| バッジ賞の獲得モデルのヒントはどこにありますか？ | **data.attributes.modelType** | **data\[index].attributes.modelType** |
| 正確な学習モデルの識別子はどこにありますか？ | 返されたとき&#x200B;**data.relationships.model.data** | 返されたとき&#x200B;**data\[index].relationships.model.data** |

**モデルはユニバーサルJSONキーではありません。** これはuserBadgeの関係です。 ユーザープロファイルでは、マネージャー/アカウントなどの関係が使用され、登録ではlearningObject/loInstanceが使用され、LOではskills/instances/subLOが使用されます。 通知modelIds/modelTypes/modelNames属性は一般的なリレーションシップではありません。include=modelを使用して拡張できるmodel。

リレーションシップのデータには、1つの&#x200B;**{type,id}**&#x200B;オブジェクトか、これらのオブジェクトの配列、またはnullまたは空を指定できます。 タイプ/IDリンケージオブジェクトは完全な関連オブジェクトではありません。 返された場合、include\[0]を使用するのではなく、includedに含まれる&#x200B;**typeとid**&#x200B;の両方に一致することで、その完全な属性が検出されます。

#### 最初にクリーンコールを行い、その後で意図的に拡張する

1. サポートされているエンドポイント&#x200B;**をinclude**&#x200B;なしで呼び出し、ロール/アカウント、プライマリデータ型、必要な属性、および実際に返されたリレーションシップリンケージを確認します。
2. 目的の関係が存在しない場合、関連するレコードが存在しないという結論を直ちに下さないでください。 一部のデフォルト/部分的な応答ではリンケージが省略されます。 **同じロール**&#x200B;の下にある参照のリソースモデルをInspectし、エンドポイントが公開するリソースモデルに含まれていることを確認してください。
3. 有効な関係名を1つ要求します。たとえば、userBadgeの場合はinclude=model 、ユーザーの場合はinclude=managerなどです。 既存のフィルター、並べ替え、ページサイズおよびロールを変更せずに保持します。 クエリパラメーターがない場合は、**?include=...**&#x200B;を使用します。クエリ文字列が既に存在する場合は、**\&amp;include=...**&#x200B;を使用します。
4. プライマリリソースの`relationships.<name>.data`を読み取ります。 ペア&#x200B;**(type,id)**&#x200B;を使用して、フラットなインクルード配列に対する各リンケージを解決してから、一致したリソースの属性を読み取ります。
5. 一致したリソースのリレーションシップまたはフィールドリストをInspectします。 元のインクルードパスを、型、ID、または属性名ではなく、ドットと&#x200B;**次のリレーションシップ名**&#x200B;で拡張します。
6. 実際に必要な情報に対してのみ、この手順を繰り返します。 「パスを含める」の深度は7つのセグメントで制限されています。構文的に有効なパスでも、アクセス権、利用不可能なデータ、エンドポイント制限、フィーチャー設定はオーバーライドされません。

親パスと、読みやすくするための深いパスを明示した例。 含まれている想定される順序に依存しないでください。 より深い複合応答は、含まれる最上位レベルで&#x200B;**フラットな状態を維持します**。ALMは、完全なskillLevelオブジェクト内に完全なskillオブジェクトをネストする必要はありません。

#### パスの文法：関係名のみ

| 値を含める | 解釈 |
| --- | --- |
| **バッジ，モデル** | プライマリユーザーバッジからの2つの兄弟関係 |
| **model.skill** | モデルをフォローし、含まれるskillLevelのスキル関係をフォローします |
| **skills.skillLevel.skill** | LO skills、learningObjectSkill.skillLevel、skillLevel.skillの順に実行します。 |
| **manager.manager** | user.managerをフォローし、そのユーザーのマネージャーを表示します。 |
| **data.relationships.model** | 間違い： JSON応答コンテナキーがinclude-pathセグメントではありません |
| **model.attributes.name** | 間違い：関連オブジェクトの解決後に読み取る属性がnameです |
| **included.model** | 間違っています：含まれているのは応答コンテナーであり、リレーションシップではありません |
| **model.skillLevel** | モデルのタイプを選択する方法ではありません。実際に返されたリソースタイプとその関連リストを使用します |

コンマは「この個別のパスも含める」という意味です。 ドットは、「この関係チェーンに沿って続行」を意味します。 **modelType**&#x200B;文字列は、モデルリソース図形に関するヒントです。それ自体はリレーションシップでもインクルードセグメントでもありません。

#### リクエストを変更せずにインクルードを追加

`include`を追加するときに、元のフィルター、並べ替え、およびページサイズを維持します。 インクルードパスを変更するときは最初のページから開始し、残りのページを読み取るときは同じパスを維持します。

#### データが見つからないため、サポートされていません

- 正常な応答に含まれるキーはありません。 クリーンな応答に対するリレーションシップのリンクがない場合は、普遍的な「リレーションシップなし」の保証ではありません。
- リレーションシップが明示的にNULLまたは空の場合、このコンテキストには関連するレコードがない可能性があります。 有効なリンクが存在するが、そのオブジェクト全体が見つからない場合は、属性が存在するふりをするのではなく、未解決として処理します。
- リレーションシップを持つモデルは、**このエンドポイント/ロール**&#x200B;が含めることを単独では証明しません。 最初に終点パラメータテーブルを確認してください。
- タイプIDを複数化したりIDを分割したりして、フォローアップのエンドポイントを構築しないでください。 返されたリソースファミリーと許可された役割、またはサポートされている関連リンクに関して、個別に文書化された詳細APIのみを使用してください。 返されたURLにベアラートークンを送信する前に、承認された発信元と承認ポリシーを強制します。
- 無効な関係名はMODEL\_PATH\_DOESNT\_EXISTを生成します。深すぎるパスはTOO\_LONG\_MODEL\_PATHを生成します。 他のエンドポイント制限は、BAD\_REQUESTとして失敗する可能性があります。 すべての応答にフラットなエラープロパティがあると想定するのではなく、Inspectの実際のエラーフィールドを使用します。
- 「含む」を選択すると、印刷可能な最大ページ数が通常の10レコードの上限まで減少します。 page\[limit]=10から開始し、通常のページ番号を保持します。関連するコレクションを含めても証明にはなりません。関連するすべてのレコードが、独自の制限なしで返されます。
- 含まれている1つのリソースの読み込み中にエラーが発生しても、必ずしもエラー応答が返されるとは限りません。`included`は部分的な場合があります。 結果に依存する前に、`data`内のすべてのリンケージを`included`と比較してください。
- これらは、読み取り形式のウォークスルーであり、完了した学習の証明、資格の取得、現在の資格、データを公開で表示する権限ではありません。

#### 34のすべてのユーザー操作のサポートを含む

番号は終了点の参照と一致します。 「未公開」とは、不明なクエリパラメーターに対して、すべてのサーバーが必ず同じ拒否を返すとは限らず、**この操作に対してincludeを使用しないことを意味します**。 リレーションシップを含む作成/PATCHのレスポンスでは、その書き込みに文書化されていないincludeパラメーターは追加されません。

| # | 操作 | 公開対象を含める | 最初の/より深い拡張またはサポートされる代替ソリューション | 検査するJSONリンケージ/キー |
| --- | --- | --- | --- | --- |
| 1 | GET/ユーザー | 学習者/管理者 | manager、account、許可されている場合はmanager.manager | data.relationships.manager.data |
| 2 | GET /userGroups/{userGroupId}/users | 管理者 | manager、次にmanager.manager | data\[].relationships.manager.data |
| 3 | GET/ユーザー | 学習者/管理者 | manager、account、許可されている場合はmanager.manager | data\[].relationships.manager.data |
| 4 | POST/ユーザー | 未公開 | 含めない。作成後、許可されたGET /users/{id}に従います。 | 作成データはインクルード要求ではありません |
| 5 | GET /users/{email}/accounts | 未公開 | 勘定ルックアップに含めない | data\[].attributes；汎用モデルリレーションシップを推測しない |
| 6 | DELETE /users/{id} | 未公開 | インクルードなし。空の成功は通常にすることができます。 | DELETEに関連リソースの拡張がない |
| 7 | GET /users/{id} | 学習者/管理者 | manager、account、許可されている場合はmanager.manager | data.relationships.manager.data |
| 8 | PATCH /users/{id} | 未公開 | 含めない。サポートされているGET /users/{id}で読み返す | 書き込み可能なペイロードフィールドは、読み取り含みとは別です |
| 9 | GET /users/{id}/enrollments | 管理者 | learningObject、次にlearningObject.skills.skillLevel.skill | data\[].relationships.learningObject.data |
| 10 | POST/users/{id}/enrollments | 未公開 | 含めません。返された登録IDをサポートされているGETで使用します。 | 必要な登録クエリパラメーターを変更しない |
| 11 | DELETE /users/{id}/enrollments/{enrollmentId} | 未公開 | 登録解除時に含めない | 関連リソースの応答は不要です |
| 12 | GET /users/{id}/enrollments/{enrollmentId} | 管理者 | learningObject、loInstance、次にloInstance.badge | data.relationships.loInstance.data |
| 13 | PATCH /users/{id}/enrollments/{enrollmentId} | 未公開 | 含めない。拡張にサポートされている登録GETを使用する | コースlastAccessDateの書き込みは関連付けクエリではありません |
| 14 | POST /users/{id}/userRedeemGamificationPoints | 未公開 | 含めない。フラットポイントペイロードを保持 | 成功した場合、JSON:APIリソース本文は必要ありません |
| 15 | GET /users/{userId}/learningObjects/{loId}/userBadges | 管理者 | loモデルのバッジ、学習者、モデル、次にmodel.skills.skillLevel.skill | data\[].relationships.model.data |
| 16 | POST /users/{userId}/moduleResetPost | 未公開 | リセット時に含めない。許可された進行状況と詳細の読み取りを別途使用する。 | リセットグラフは生のサービス本体です。JSONまたは空の可能性があり、含まれる応答ではありません |
| 17 | GET /users/{userId}/skillInterest | 学習者/管理者 | userSkills；次にuserSkills.skillLevel.skill | data\[].relationships.userSkills.data\[]; required interest-typeフィルターを維持します |
| 18 | GET /users/{userId}/userBadges | 学習者セルフ/管理者 | バッジ、学習者、モデル。実際のモデルタイプに基づいてmodel.skillまたはmodel.skillsを選択します。 | data\[].relationships.model.data |
| 19 | GET /users/{userId}/userBadges/{id} | 学習者セルフ/管理者 | バッジ、学習者、モデル。拡張する前に、実際のリソース形状を選択します。 | data.relationships.model.data |
| 20 | GET /users/{userId}/userGroups | 未公開 | このメンバシップ操作にインクルードがありません。インクルード値は無視されます | data\[].attributes; include=usersで展開するユーザーリストではありません |
| 21 | POST /users/{userId}/userModuleGrade | 未公開 | 含めない。グレード関係は入力/エコーであり、拡張コントロールではありません。 | サポートされている許可された登録/採点読み取りにより、結果を確認 |
| 22 | GET /users/{userId}/userNotifications | 未公開 | includeがありません。modelIds/modelTypes/modelNamesは属性です | data\[].attributes.modelIds / modelTypes / modelNames |
| 23 | GET /users/{userId}/userSkills | 学習者セルフ/管理者 | skill、skillLevel、then skillLevel.skill、またはlearnerBadge.badge | data\[].relationships.skillLevel.data |
| 24 | GET /users/{userId}/userSkills/{id} | 学習者セルフ/管理者 | skill、skillLevel、then skillLevel.skill、またはlearnerBadge.badge | data.relationships.skillLevel.data |
| 25 | POST /users/externalGamificationPoint | 未公開 | 含めない。イベントのJSONをフラットのままにします。 | 返されたリソースまたはトランザクションIDが約束されていません |
| 26 | POST/アバター | 未公開 | 含めない。応答はユーザーリソースです。 | data.attributes.avatarUrl |
| 27 | DELETE/アバター | 未公開 | 含めない。応答はユーザーリソースです。 | data.attributes.avatarUrl |
| 28 | GET /users/{id}/calendar | 学習者 | コース， containerLO,インストラクター，ルーム | data\[].relationships.course.data |
| 29 | GET /users/userNotifications/{id} | 未公開 | includeがありません。modelIds/modelTypes/modelNamesは属性です | data.attributes.modelIds / modelTypes / modelNames |
| 30 | PATCH /users/{userId}/userNotifications/{id} | 未公開 | 含めない。エンドポイント29で読み返します。 | 書き込みに関連リソースの応答がありません |
| 31 | PUT /users/{userId}/userNotificationsMarkRead | 未公開 | 含めない。通知リストを読み返す | 書き込みに関連リソースの応答がありません |
| 32 | GET /userSettings | 未公開 | 含めない | data.attributes.dndSettings |
| 33 | PATCH/userSettings | 未公開 | 含めない。エンドポイント32で読み返します。 | data.attributes.dndSettings |
| 34 | GET /loResourceGrades/{id} | 未公開 | 含めない。loResourceリンケージに従ってLO詳細を入力します。 | data.relationships.loResource.data |

学習者のセルフ/ピア表示と管理者アカウントの制限は、すべてまだ適用されます。 このフィールドリストグラフは、パスの構築方法を示します。別の個人のプライベートマネージャチェーンまたはユーザデータが使用可能であることを保証するものではありません。 For skillInterestでは、**filter.skillInterestTypes=ADMIN\_DEFINED**&#x200B;またはその他のサポートされている必要なタイプを保持します。また、リストでは、ロールの正しいページ番号が保持されます。

#### ユーザー例A：クリーンなプロファイル読み取り

次のマネージャーチェーンの例では、ターゲットユーザーに&#x200B;**承認された管理者:readコンテキスト**&#x200B;を使用します。 学習者は/userを自分に使用して、許可されたマネージャー関係をリクエストできますが、次のピアのマネージャーを墨消しできます。 有効なmanager.managerパスは、この制限の回避の方法ではありません。

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee"
    }
  }
}
```

**data.type = user**&#x200B;およびプロファイルの属性を読み取ります。 この応答には一般的なモデル関係がなく、管理者のリンクを意図的に省略しています。 ユーザーフィールドリストはマネージャーを公開し、GETユーザーの詳細は含まれるため、**include=manager**&#x200B;を次にリクエストしてください。

#### ユーザー例B：直接管理者の解決

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager
Authorization: Bearer <admin-read-token>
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
          "id": "48001",
          "type": "user"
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

**data.relationships.manager.data**&#x200B;を読み取り、含まれているtype=user/id=48001と一致させ、**attributes.name**&#x200B;を読み取ります。 data.attributes.managerまたはdata.relationships.manager.data.attributesで完全なユーザーオブジェクトを期待しないでください。

#### ユーザー例C：マネージャーのマネージャーを要求する

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager,manager.manager
Authorization: Bearer <admin-read-token>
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
          "id": "48001",
          "type": "user"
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
      },
      "relationships": {
        "manager": {
          "data": {
            "id": "47001",
            "type": "user"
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

最初のセグメントはプライマリプロファイルから始まります。 2番目のマネージャーは、プライマリユーザーの2番目のマネージャーフィールドではなく、一致したユーザー48001の関係です。 両方の完全なマネージャーリソースは、に含まれている個別のエントリのままです。

NULL/欠落/墨消しされたリンケージは、アプリケーション内で完全に解決されたユーザーと区別できる状態にしておく必要があります。 名前を作成したり、マネージャがグローバルに存在しないと仮定したり、同じ公開フィールドリストにピアフィールドがリストされているというだけの理由でピアフィールドを公開しないでください。

#### 登録の例A：管理登録リストのクリーン

このユーザー登録パスは管理者専用です。 学習者自身のIDを要求しても、学習者呼び出しにはなりません。

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": [
    {
      "id": "course:77341_81401_48213",
      "type": "learningObjectInstanceEnrollment",
      "attributes": {
        "state": "ENROLLED"
      }
    }
  ]
}
```

主なデータ型は&#x200B;**learningObjectInstanceEnrollment**&#x200B;であり、learningObjectではありません。 この&#x200B;**learningObject**&#x200B;関係はコンテンツ定義を指しています。 次から開始：

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10&include=learningObject
Authorization: Bearer <admin-read-token>
```

次に、data\[index].relationships.learningObject.dataをtype/idで解決し、一致したLOのattributes.localizedMetadataを読み取って表示タイトルを指定します。 include=modelを使用しないでください。登録モデルには、汎用モデルではなく、learningObject/loInstanceが含まれています。

#### 登録の例B：登録からコース・スキルへのドリル

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10&include=learningObject,learningObject.skills,learningObject.skills.skillLevel,learningObject.skills.skillLevel.skill
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": [
    {
      "id": "course:77341_81401_48213",
      "type": "learningObjectInstanceEnrollment",
      "attributes": {
        "state": "ENROLLED"
      },
      "relationships": {
        "learningObject": {
          "data": {
            "id": "course:77341",
            "type": "learningObject"
          }
        }
      }
    }
  ],
  "included": [
    {
      "id": "course:77341",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "state": "Published",
        "localizedMetadata": [
          {
            "locale": "en_US",
            "name": "Spreadsheet Foundations"
          }
        ]
      },
      "relationships": {
        "skills": {
          "data": [
            {
              "id": "course:77341_410",
              "type": "learningObjectSkill"
            }
          ]
        }
      }
    },
    {
      "id": "course:77341_410",
      "type": "learningObjectSkill",
      "attributes": {
        "credits": 10
      },
      "relationships": {
        "skillLevel": {
          "data": {
            "id": "410_2",
            "type": "skillLevel"
          }
        }
      }
    },
    {
      "id": "410_2",
      "type": "skillLevel",
      "attributes": {
        "name": "Advanced",
        "level": "2"
      },
      "relationships": {
        "skill": {
          "data": {
            "id": "410",
            "type": "skill"
          }
        }
      }
    },
    {
      "id": "410",
      "type": "skill",
      "attributes": {
        "name": "Spreadsheet Analysis"
      }
    }
  ]
}
```

正確な順序に従います。

1. プライマリ登録&#x200B;**relationships.learningObject.data** ->含まれている完全なlearningObject。
2. LOの&#x200B;**relationships.skills.data\[]** ->完全なlearningObjectSkillレコードが含まれています。
3. 各スキルタグの&#x200B;**relationships.skillLevel.data** -> skillLevel。
4. 各レベルの&#x200B;**relationships.skill.data** ->スキル定義。attributes.nameを読み取ります。

このパスには4つの関係セグメントがあります。 属性、ID、データ、リレーションシップ、または含まれるセグメントはありません。 各ステップで、リンクされた`type`と`id`を`included`の対応するオブジェクトと一致させます。 オブジェクトの順序は異なる場合があります。

インスタンスコンフィギュレーションでは、サポートされている管理者登録GET上の別の分岐が&#x200B;**include=loInstance,loInstance.badge**&#x200B;です。 設定済みバッジは獲得済みの賞ではありません。登録のlearnerBadge関係が使用可能で許可されている場合、代わりに実際のuserBadgeをポイントします。

#### よりクリーンな呼び出しと意図的な追加

```text
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userSkills?page[offset]=0&page[limit]=10
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userSkills?page[offset]=0&page[limit]=10&include=skillLevel,skillLevel.skill

GET https://learningmanager.adobe.com/primeapi/v2/users/48213/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&page[limit]=10
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&page[limit]=10&include=userSkills,userSkills.skillLevel,userSkills.skillLevel.skill
```

この2行のペアは、単一のHTTP要求の組み合わせではなく、URLの変更を示します。エンドポイントの認証ヘッダーを使用して、学習者の自分自身/管理者のコンテキストを修正します。 関心事には獲得したuserSkillは必要ないため、 userSkills分岐は空にすることができます。 userSkillはスキルの定義ではありません。そのskill/skillLevel関係に従ってください。

userBadgeレコードの場合、拡張する前に&#x200B;**attributes.modelType**&#x200B;と&#x200B;**relationships.model.data.type**&#x200B;を確認してください。 skillLevelモデルには&#x200B;**model.skill**&#x200B;を使用し、learningObjectモデルには&#x200B;**model.skills.skillLevel.skill**&#x200B;を使用します。 バッジガイドのクリーン/モデル/深い例と同じリンケージ解決ルールが適用されます。

#### 応答にmodelIdsが含まれているが、includeパラメーターがない場合

通知は、メッセージ参照の&#x200B;**attributes.modelIds**、**modelTypes**、および&#x200B;**modelNames**&#x200B;を公開します。 これらの配列は汎用のJSON:APIリレーションシップリンケージではなく、この通知GETは含みを公開しません。 include=modelを追加したり、これらの型から任意のフォローアップURLを構築したりしないでください。 ワークフローが承認をサポートしている場合は、既に返された許可された表示データ、または別に文書化された実際のリソースファミリ用の承認詳細APIを使用します。

ユーザーのグループリスト（エンドポイント20）では`include`が無視され、電子メール/アカウントの参照ではサポートされません。 書き込みの場合は、文書化されたペイロードを使用し、より詳細な関連情報が必要な場合は、個別にサポートされる読み取りに従います。 エンドポイントにそのパラメーターがリストされていない限り、`include`を勾配、ポイント、リセット、作成、または削除要求に追加しないでください。

## リソースフィールドとリレーションシップリファレンス

次の表に、学習者アクセスおよび管理者アクセスの主な応答フィールドを示します。 読み取り可能なフィールドに自動的に書き込むことはできません。 欠落した値または空の値を処理し、エンドポイントのリクエスト例に従って変更を送信します。

### ユーザープロファイル(`user`)

| 属性 | タイプ | 利用可能 | 概要 |
| --- | --- | --- | --- |
| `avatarUrl` | string | 両方 | ユーザーアバターのURL |
| `binUserId` | string | 両方 | バイナリのユーザーID |
| `bio` | string | 両方 | ユーザー紹介 |
| `contentLocale` | string | 両方 | ユーザーが使用する優先コンテンツ言語 |
| `email` | string | 両方 | ユーザーの電子メールID |
| `enrollOnClick` | ブール値 | 両方 | モジュールをクリックしてユーザーを登録し、LOを起動するかどうか |
| `fields` | オブジェクト | 両方 | アカウントごとに定義されたユーザーフィールドのセット |
| `gamificationEnabled` | ブール値 | 両方 | ゲーミフィケーションがユーザーに対して有効かどうかを示すブーリアンフラグ |
| `lastLoginDate` | string | 両方 | ユーザーの最終ログイン時刻 |
| `metadata` | オブジェクト | 両方 | グループ化可能属性を形成しないユーザー属性のセット |
| `name` | string | 両方 | ユーザー名 |
| `pointsEarned` | integer | 両方 | ユーザーが獲得したポイント |
| `pointsRedeemed` | integer | 両方 | ユーザーがこれまでに交換したポイント |
| `preferredResolution` | string | 両方 | ユーザーの優先解像度。 設定可能な値はAUTO、1080px、720px、480px、360px、240px、144pxです。 |
| `profile` | string | 両方 | 組織内のユーザーのプロファイル |
| `roles` | 配列 | 両方 | Adobe Learning Managerのユーザーに関連付けられたロール。 応答に使用できる値は、管理者、作成者、マネージャー、学習者、統合管理者です。 要求が受け入れるロール名は異なります。エンドポイント8を参照してください。 |
| `state` | string | 両方 | ユーザーのライフサイクル値（ACTIVEやDELETEDなど）が返されます。大文字と小文字の区別は保持されます。 作成時にはACTIVEのみを使用でき、PATCHはこのフィールドを無視します |
| `timeZoneCode` | string | 両方 | Adobe Learning Managerに登録されているユーザーのタイムゾーン |
| `uiLocale` | string | 両方 | ユーザーがUIで使用する優先言語 |
| `userType` | string | 両方 | 内部または外部のユーザーのタイプ |
| `userUniqueId` | string | 両方 | ユーザーの一意のID |

| 関連付け | ターゲット/説明 |
| --- | --- |
| `account` | アカウント：ユーザーのアカウントid |
| `manager` | ユーザー：ユーザーのマネージャーのユーザーid |

### 登録(`learningObjectInstanceEnrollment`)

| 属性 | タイプ | 利用可能 | 概要 |
| --- | --- | --- | --- |
| `completionDeadline` | string | 両方 | 学習目標の登録の完了期日 |
| `dateCompleted` | string | 両方 | 学習目標の登録が完了した日付。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです |
| `dateEnrolled` | string | 両方 | 学習目標の登録の登録日。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです |
| `dateStarted` | string | 両方 | 学習目標の登録の開始日です。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです |
| `enrollmentSource` | string | 両方 | 学習目標登録のソース。 指定できる値はSELF\_ENROLL, ADMIN\_ENROLL, MGR\_ENROLL, MGR\_APPROVAL, AUTO\_ENROLLおよびLMS\_MIGRATIONです |
| `hasPassed` | ブール値 | 両方 | \[enforced]学習目標の登録に合格するかどうかを指定します。 |
| `lastAccessDate` | string | 両方 | コンテンツにアクセスできる最終日（コースにのみ適用） |
| `previousExpiryDate` | string | 両方 | \[enforced]資格認定の以前の有効期限 |
| `previousState` | string | 両方 | \[enforced]以前の認定状態 |
| `progressPercent` | integer | 両方 | \[enforced]学習目標登録の進捗率 |
| `purchasedPrice` | 数値 | 両方 | 学習目標の購入価格 |
| `rating` | 数値 | 両方 | \[enforced]学習者が指定した学習目標の評価 |
| `score` | 数値 | 両方 | \[enforced]この学習目標の登録で達成したスコア |
| `state` | string | 両方 | 学習目標登録の現在の状態。 設定可能な値は、STARTED、ENROLLED、WAITING、PENDING\_APPROVAL、PENDING\_ACCEPTANCE、COMPLETED、EXPIRED、REJECTED、EXPIRINGです |
| `url` | string | 両方 | 校正としてアップロードするファイルのURL。 |

| 関連付け | ターゲット/説明 |
| --- | --- |
| `learner` | ユーザー：学習目標登録の学習者id |
| `learnerBadge` | userBadge：学習目標の登録に関連付けられたバッジ |
| `learningObject` | learningObject：学習目標登録の学習目標ID |
| `loInstance` | learningObjectInstance：学習目標登録用の学習目標インスタンス |
| `loResourceGrades` | \[enforced] learningObjectResourceGrade：この学習オブジェクトで有効な学習オブジェクトリソースのグレードIDです。 コースでのみ使用できます。 |

### ユーザーバッジ(`userBadge`)

| 属性 | タイプ | 利用可能 | 概要 |
| --- | --- | --- | --- |
| `assertionUrl` | string | 両方 | ユーザーのバッジアサーションURL |
| `dateAchieved` | string | 両方 | ユーザーのバッジ達成日。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです |
| `expiryDate` | string | 両方 | ユーザーのバッジの有効期限。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです |
| `modelType` | string | 両方 | リンクモデルのタイプ |

| 関連付け | ターゲット/説明 |
| --- | --- |
| `badge` | バッジ：ユーザーに関連付けられたバッジid |
| `learner` | ユーザー：バッジに関連付けられた学習者名 |
| `model` | learningObject\|skillLevel：このバッジを取得または獲得するための学習目標またはスキル |

### スキルの関心事(`userSkillInterest`)

| 属性 | タイプ | 利用可能 | 概要 |
| --- | --- | --- | --- |
| `dateCreated` | string | 両方 | ユーザーのスキルの関心事の作成日。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです |
| `externalSkillName` | string | 両方 | 学習目標に関連付けられた外部スキル名 |
| `source` | string | 両方 | 追加時のユーザースキルの関心事のソースの説明 |

| 関連付け | ターゲット/説明 |
| --- | --- |
| `skill` | スキル：スキルのid |
| `user` | ユーザー：このモデルに関連付けられている学習者 |
| `userSkills` | userSkill：ユーザーのユーザースキルID |

### ユーザーのスキル(`userSkill`)

| 属性 | タイプ | 利用可能 | 概要 |
| --- | --- | --- | --- |
| `dateAchieved` | string | 両方 | ユーザーのスキル達成日。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです |
| `dateCreated` | string | 両方 | ユーザーのスキルの関心事の作成日。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです |
| `pointsEarned` | 数値 | 両方 | ユーザーのスキルポイント |

| 関連付け | ターゲット/説明 |
| --- | --- |
| `learnerBadge` | userBadge：ユーザーのスキルに関連付けられたバッジ |
| `learningObject` | learningObject：ユーザーのコーススキル |
| `skill` | スキル：スキルの説明 |
| `skillLevel` | skillLevel：ユーザーのスキルレベル |
| `user` | ユーザー：このモデルに関連付けられている学習者 |

### ユーザー通知(`userNotification`)

| 属性 | タイプ | 利用可能 | 概要 |
| --- | --- | --- | --- |
| `actionTaken` | ブール値 | 両方 | ユーザーがアクションを実行したかどうかを示します。 ユーザーがアクションを実行した場合、値はtrueになります |
| `channel` | string | 両方 | ユーザーへの通信チャネル。 現在は、管理者登録、自己登録、アナウンスをサポートしています |
| `dateCreated` | string | 両方 | 通知が作成された日付。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです |
| `message` | string | 両方 | ユーザー通知メッセージ。 #idX、#typeX、#nameXは変数です。 Xは0から始まる数値です。 すべてのXに対して、modelIds、modelTypes、modelNamesの3つの配列すべてに対応するエンティティが存在します。 |
| `metadata` | オブジェクトの配列 | 両方 | `id`および`type`を含む通知メタデータエントリ。文字列の配列ではありません |
| `modelIds` | 配列 | 両方 | メッセージで参照されるモデルIDの配列 |
| `modelNames` | 配列 | 両方 | メッセージで参照されるモデル名の配列 |
| `modelTypes` | 配列 | 両方 | メッセージで参照されるモデル型の配列 |
| `read` | ブール値 | 両方 | 通知が読み取られるかどうか |
| `role` | string | 両方 | 通知に関連付けられたユーザーロール |
| `announcement` | オブジェクト | 両方 | アナウンスオブジェクト：アナウンスメタデータ |

### ユーザーグループ(`userGroup`)

| 属性 | タイプ | 利用可能 | 概要 |
| --- | --- | --- | --- |
| `dateCreated` | string | 両方 | ユーザーグループの作成日。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです |
| `description` | string | 両方 | ユーザーグループの説明 |
| `name` | string | 両方 | ユーザーグループの名前 |
| `readOnly` | ブール値 | 両方 | ユーザーグループが読み取り専用かどうか。`true`は、グループが編集可能でないことを意味します |
| `state` | string | 両方 | ユーザーグループの状態。 有効な値はActiveおよびDeletedです |
| `userCount` | integer | 両方 | \[enforced]ユーザーグループ内のユーザー数 |

### モジュールグレード(`userModuleGrade`)

| 属性 | タイプ | 利用可能 | 概要 |
| --- | --- | --- | --- |
| `completed` | ブール値 | 管理者 | 完了 |
| `dateCompleted` | string | 管理者 | 完了日 |
| `dateStarted` | string | 管理者 | 開始日 |
| `dateSuccess` | string | 管理者 | 達成日 |
| `duration` | integer | 管理者 | 時間 |
| `highestScore` | integer | 管理者 | 未処理の最高スコア |
| `maxScore` | integer | 管理者 | 最大スコア |
| `minScore` | integer | 管理者 | 最小スコア |
| `score` | integer | 管理者 | スコア |
| `started` | ブール値 | 管理者 | 開始済み |
| `success` | ブール値 | 管理者 | 達成済み |

| 関連付け | ターゲット/説明 |
| --- | --- |
| `course` | コース：モジュール等級のコースid |
| `courseInstance` | courseInstance：モジュール等級のコースインスタンスID |
| `learner` | ユーザー：モジュールグレードの学習者id |
| `module` | courseModule：モジュールグレードのモジュールID |

### 外部ゲーミフィケーションペイロードモデル(`externalGamificationPoint`)

| 属性 | タイプ | 利用可能 | 概要 |
| --- | --- | --- | --- |
| `eventTime` | string | 管理者 | ポイントを獲得したタイムスタンプ（ISO 8601形式） |
| `points` | integer | 管理者 | 獲得したポイント数(1 ～ 100000) |
| `source` | string | 管理者 | ポイントを獲得したソースシステム（最大128文字） |
| `userId` | string | 管理者 | ポイントを獲得したユーザーのユーザーID |

### 検出によって返されたアカウント(`account`)

| 属性 | タイプ | 利用可能 | 概要 |
| --- | --- | --- | --- |
| `catalogsVisible` | ブール値 | 両方 | 学習者にカタログを表示するかどうかを指定します |
| `complianceLabelDefaultValueId` | integer | 両方 | 準拠ラベルに設定されたデフォルト値ID |
| `currencyCode` | string | 管理者 | 勘定の通貨コードです。 学習者の回答ではこの値は返されません |
| `customDomain` | string | 両方 | アカウントのカスタムドメイン |
| `dateCreated` | string | 両方 | Adobe Learning Managerでのアカウントの作成日。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです |
| `disabledApps` | 設定 | 両方 | このアカウントで無効になっているアプリのセット（例：モバイル） |
| `elthorLocation` | string | 両方 | Elthorデスクトップアプリのダウンロード場所 |
| `enableAiCoach` | ブール値 | 学習者 | 有効にすると、学習者に仮想コーチフィルターが表示されます |
| `enableCardIcons` | ブール値 | 両方 | 学習者に対してカードアイコンを有効にするかどうか |
| `enableCreditDuration` | ブール値 | 両方 | アカウントのクレジット期間が有効になっているかどうか |
| `enableECommerce` | ブール値 | 両方 | Eコマースが有効になっているかどうか |
| `enableEnhancedLp` | ブール値 | 両方 | このアカウントで拡張学習プログラムが有効になっているかどうか |
| `enableExternalLearning` | ブール値 | 両方 | アカウントで外部学習が有効になっているかどうか |
| `enableExternalSkills` | ブール値 | 両方 | 外部スキルが有効になっているかどうか |
| `enableLaunchMode` | ブール値 | 両方 | \[enforced]起動モードを有効にするかどうかを指定します |
| `enableModulePreview` | ブール値 | 両方 | モジュールプレビューを有効にするかどうか |
| `enableOffline` | ブール値 | 両方 | このアカウントのオフラインレポートを有効にする |
| `enableSidebar` | ブール値 | 両方 | サイドバーが有効になっているかどうか |
| `enableSocialAsHome` | ブール値 | 両方 | ソーシャルがアカウントのデフォルトランディングページであるかどうか |
| `enableSocialLearning` | ブール値 | 両方 | 管理者がソーシャル学習を有効にしているかどうか |
| `evcEnabled` | ブール値 | 学習者 | 有効にすると、学習者はビデオチャンネル機能を使用できます |
| `expireSubmissionDuration` | integer | 学習者 | 提出物の有効期限が切れるまでの日数 |
| `exploreSkills` | ブール値 | 両方 | スキル探索が有効になっているかどうか |
| `flexLPValidationsEnabled` | ブール値 | 両方 | 人数制限や登録期限などの柔軟な学習プログラムでの検証が有効かどうかを確認します |
| `gamificationEnabled` | ブール値 | 両方 | アカウントでゲーミフィケーションが有効になっているかどうか |
| `gradebookVisibleLearner` | ブール値 | 両方 | 学習者に成績表を表示するかどうか |
| `hasExternalLearningSubmissions` | ブール値 | 学習者 | 学習者が以前に社外学習を提出したかどうか |
| `hideRetiredTrainings` | ブール値 | 両方 | 撤回したトレーニングを学習者に対して非表示にするかどうか |
| `lastSyncedDateCreatedForMagento` | string | 両方 | 前回の同期時にMagento用に作成された日付 |
| `learnerLayout` | string | 両方 | 学習者のレイアウトタイプ（クラシック、没入型） |
| `lmsBaseUrl` | string | 両方 | lmsのベースURL |
| `locale` | string | 両方 | このアカウントの既定のロケール |
| `loginInBrowser` | ブール値 | 両方 | モバイルアプリでwebブラウザーを介してユーザーログインを強制する |
| `loginUrl` | string | 両方 | このアカウントのログインURL |
| `logoStyling` | string | 両方 | 指定されたアカウントのロゴスタイル |
| `logoUrl` | string | 両方 | このアカウントのロゴURL |
| `moduleResetEnabled` | ブール値 | 両方 | このアカウントのモジュール進行状況のリセットを有効にする |
| `multiItemCartEnabled` | ブール値 | 両方 | 有効にすると、学習者は複数の項目をカートに追加し、まとめて購入できるようになります |
| `multienrollmentEnabled` | ブール値 | 両方 | アカウントで複数登録が有効になっている場合 |
| `name` | string | 両方 | Adobe Learning Managerアカウント名 |
| `pageSetting` | string | 両方 | 表示タイプのページ設定 |
| `personalizedPathEnabled` | ブール値 | 学習者 | 有効にすると、学習者はパーソナライズされた学習パスを作成および管理できます |
| `recommendationAccountType` | string | 両方 | 推奨アカウントタイプ（全般、CPE、LMS） |
| `reportingUserIdPreference` | string | 両方 | アカウントレベルでユーザー識別子のレポート設定を定義します。LMSレポートAPI呼び出しの作成時に、user\_id、user\_uuid、またはuser\_emailのどちらを使用するかを指定します |
| `shouldPreReqConsiderPassStatus` | ブール値 | 両方 | 完了条件で合格ステータスを考慮するかどうか |
| `showComplianceLabel` | ブール値 | 両方 | 準拠ラベルを表示するかどうか |
| `showEffectiveness` | ブール値 | 両方 | 学習目標の有効性を表示 |
| `showLoRatingInPlayer` | ブール値 | 両方 | lo評価をプレーヤーに表示する必要がある場合 |
| `showRating` | ブール値 | 両方 | LO評価が有効になっているかどうか |
| `socialPostApprovalType` | string | 両方 | ソーシャル投稿コンテンツのキュレーション承認タイプviz. 自動、手動、なし |
| `subdomain` | string | 両方 | このアカウントのサブドメイン |
| `themeData` | string | 両方 | このアカウントで使用されるテーマURLデータ |
| `timeZoneCode` | string | 両方 | このアカウントの既定のタイムゾーンコード |
| `viewType` | string | 両方 | 学習者ビュータイプ |
| `accountTerminologies` | 配列 | 両方 | accountTerminologyオブジェクトの配列：ユーザーのアカウントで使用される用語 |
| `contentLocales` | 配列 | 両方 | localizationMetadataオブジェクトの配列：このアカウントでサポートされているコンテンツロケール |
| `extensions` | 配列 | 両方 | \[enforced] nativeExtensionオブジェクトの配列：構成されたネイティブ拡張 |
| `filterPanelSetting` | オブジェクト | 両方 | filterPanelSettingオブジェクト：フィルターパネルの設定 |
| `gamificationLevels` | 配列 | 両方 | gamificationLevelオブジェクトの配列：このアカウントのゲーミフィケーションレベル |
| `learnerHelpLinks` | 配列 | 両方 | helpLinkオブジェクトの配列：アカウントヘルプリンク |
| `prlCriteria` | オブジェクト | 両方 | prlCriteriaオブジェクト：アカウントでPRL基準を有効にするかどうかを指定します |
| `templateResources` | オブジェクト | 両方 | \[enforced] templateResourcesオブジェクト：テンプレート用に管理者が設定した、学習者のカスタムインジェクションフィールド |
| `timeZones` | 配列 | 両方 | timeZoneオブジェクトの配列：このアカウントでサポートされているタイムゾーン |
| `uiLocales` | 配列 | 両方 | localizationMetadataオブジェクトの配列：このアカウントでサポートされているUIロケール |

### 予定表セッション(`userCalendar`)

| 属性 | タイプ | 利用可能 | 概要 |
| --- | --- | --- | --- |
| `course` | string | 学習者 | \[非推奨]セッションのコース名です。 `courseName`を使用 |
| `courseInstanceName` | string | 学習者 | セッションのコースインスタンス名 |
| `courseName` | string | 学習者 | セッションのコース名 |
| `courseType` | string | 学習者 | コースのタイプ：オンライン、F2F、ミックス済み、VC、アクティビティ |
| `dateEnd` | string | 学習者 | セッションのスケジュールされた終了日。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです |
| `dateStart` | string | 学習者 | セッションのスケジュールされた開始日。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです |
| `enrolled` | ブール値 | 学習者 | 学習者が、セッションを含むコースに登録されているかどうか |
| `enrolledToCourseInstance` | ブール値 | 学習者 | 学習者が、セッションを含むコースインスタンスに登録されているかどうか |
| `instructorNames` | 配列 | 学習者 | セッションのインストラクターの名前。 VCセッションにのみ適用されます。 インストラクターは、Adobe Learning Managerの外部ユーザーも可能です |
| `location` | string | 学習者 | セッションの場所。 アカウントでルーム管理が使用可能な場合のルーム名 |
| `month` | integer | 学習者 | セッションが属する暦月 |
| `quarter` | integer | 学習者 | アカウントの管理者設定で構成された財務開始日に基づく四半期 |
| `sessionName` | string | 学習者 | セッション名 |

| 関連付け | ターゲット/説明 |
| --- | --- |
| `containerLO` | learningObject：別の学習目標を含む学習目標 |
| `course` | learningObject:セッションのコース |
| `instructors` | ユーザー：セッションのインストラクター |
| `room` | ルーム：セッションのルーム。 アカウントでルーム管理が有効になっている場合に入力されます |

### ユーザー設定(`userSetting`)

| 属性 | タイプ | 利用可能 | 概要 |
| --- | --- | --- | --- |
| `type` | string | 学習者 | 設定グループ。 操作が返すグループは`dnd`のみです |
| `dndSetting.blockDirectEmail` | ブール値 | 学習者 | `true`様が直接電子メールをブロックし、`false`様がブロックを解除します |
| `dndSetting.blockDirectReportsEmail` | ブール値 | 学習者 | `true`様がダイレクトレポートの電子メールをブロックし、`false`様がブロック解除します |
| `dndSetting.blockEscalationEmailToMgr` | ブール値 | 学習者 | `true`様がエスカレーション電子メールをブロックし、`false`様がブロック解除します |
| `dndSetting.blockSkipLevelReportsEmail` | ブール値 | 学習者 | `true`様がスキップレベルレポートの電子メールをブロックし、`false`様がブロックを解除します |

リソース`id`は、学習者のユーザーIDの後に`_setting`が続く名前です。 関係はありません。

### リソースのグレード(`learningObjectResourceGrade`)

| 属性 | タイプ | 利用可能 | 概要 |
| --- | --- | --- | --- |
| `completed` | ブール値 | 学習者 | 学習目標リソースの成績が完了したかどうか |
| `dateCompleted` | string | 学習者 | リソースの登録が完了した日付。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです |
| `dateStarted` | string | 学習者 | リソース登録の開始日です。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです |
| `dateSuccess` | string | 学習者 | リソース登録の成功日です。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです |
| `duration` | 数値 | 学習者 | リソースに費やされた時間（秒単位） |
| `hasPassed` | ブール値 | 学習者 | リソース登録に合格したかどうか |
| `highestScore` | 数値 | 学習者 | リソース登録で獲得した最高スコア |
| `maxScore` | 数値 | 学習者 | リソース登録で達成可能な最大スコア |
| `progressPercent` | integer | 学習者 | リソース登録の進捗率 |
| `score` | 数値 | 学習者 | リソース登録で獲得したスコア |

| 関連付け | ターゲット/説明 |
| --- | --- |
| `loResource` | learningObjectResource：成績の学習オブジェクトリソース（モジュール） |

### 安全でない仮定を上書きする解釈メモ

- 別のユーザーのプロファイルを読み取っている学習者は、電子メール、一意のID、役割、カスタムフィールド、プロファイル、マネージャーなどの個人フィールドを受け取ることはできません。 使用可能な情報は、呼び出し元と許可された縦断ビューによって異なります。 実際に返されたフィールドと関係を読み取ります。関連情報を要求しても、公開は許可されません。
- パブリックユーザーモデルのアクティブフィールドキーは&#x200B;**フィールド**&#x200B;です。 JSONペイロードに`activeFields`ではなく`fields`を送信します。 `fields`と`metadata`は異なる構造であり、アカウントによって管理される場合があります。
- GET/userにはパスIDがなく、呼び出し元を解決します。 GET /users/{id}上のパスIDは、実際に呼び出し元のIDでない限り、「現在のユーザー」を選択しません。
- 登録状態の値は、ENROLLED、STARTED、COMPLETED、WAITING、PENDING\_APPROVAL、EXPIREDなど、すべて大文字で公開されます。 これらは、小文字の学習者検索フィルターのボキャブラリではありません。
- 登録&#x200B;**lastAccessDate**&#x200B;は、最新のコンテンツビューのタイムスタンプではなく、コースコンテンツにアクセスできる最後の日付を意味します。 「最後のログイン」または「最後のアクティビティ」というラベルを付け直さないでください。
- progressPercent、score、hasPassed、state、completion date、および同様の読み取り可能な登録フィールドは、ここで説明する登録PATCHによる任意の書き込みがサポートされていません。
- userBadge.assertionUrlはアサーションJSONであり、ベイクされたバッジのイメージやPDFではありません。 userBadge IDを分割するのではなく、modelTypeとリンクされたモデル関係を読み取ります。 有効期限/アサーションフィールドは省略できます。
- スキルの関心事レコードに取得済みのuserSkillを含めることはできません。 ユーザーに付与されたポイントSkillは、ユーザーの一般的なゲーミフィケーションバランスではなく、スキルに付与された単位です。 関心事/進捗状況レコードが達成スキルになっていない場合、userSkill.dateAchievedを省略できます。
- 通知メッセージには、modelIds/modelTypes/modelNamesに関連付けられたインデックス付きプレースホルダー(#idX、#typeX、#nameX)を含めることができます。 対応関係を保持し、レンダリングされたテキスト/リンクをエスケープします。信頼されていない通知テキストを実行可能HTMLとしてレンダリングしないでください。
- 検出中に返されるアカウントリソースは、アカウントメタデータです。新しいログイン、ユーザーロール、同意、または各ユーザーレコードへのアクセスの証明ではありません。 アカウントの関連付けは機密として扱い、後で実際の認証されたアカウントのコンテキストを確認します。
- 一部の公開済みの説明は一般的です。 リソースコンテキストを使用して、説明で単一の名詞を使用するのではなく、フィールドを解釈します。
- 参照で\[enforced]とマークされているフィールドは、`enforcedFields`クエリパラメーターで要求しない限り、応答から除外されます(たとえば、`enforcedFields[learningObjectInstanceEnrollment]=progressPercent` （1つのリソースの種類のフィールド名をコンマで区切った一覧）。 一部のタグ付きフィールドは要求されることなく返されるので、オプションとして扱います。 また、完全に含まれるリソースではなく、利用不可、機能依存、またはリンケージのみとなる場合があります。 パーサーは、すべての応答ですべての関連リソースが入力されていると仮定しないでください。
- externalGamificationPointモデルテーブルは、エンドポイントの&#x200B;**フラットな要求本文**&#x200B;を変更しません。フィールドリストがリソースモデルをレンダリングするだけのためにラップしないでください。

## エンドポイント1

**GET /user**

認証された呼び出し元のユーザープロファイルを読み取ります。 これは、現在のトークンに関連付けられている実際のユーザーIDとアカウントの関係を決定するための推奨ブートストラップ呼び出しです。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 学習者:read | 15 rpm |
| 管理者 | 管理者:read | 未公開 |

### パラメーター

| パラメーター | 場所/種類 | 必須/デフォルト | 利用可能 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `include` | query /文字列 | オプション | 両方 | ユーザーと共に返す関連リソース（`manager`や`account`など） |

### 動作と依存関係

ターゲットIDまたはユーザーIDクエリセレクターがありません。 どちらの役割も、マネージャーやアカウントなど、サポートされているユーザー関係を要求できます。 同じ人間が、アカウント間で異なるユーザーIDまたはアカウントのコンテキストを持っている可能性があります。ブラウザーから提供された電子メールのみによって発信者を識別しないでください。

**成功：**&#x200B;データの下にあるユーザーリソースに加え、要求されたリソースが利用可能な場合は含まれるリソースを追加します。 返されたIDを使用して、その後の学習者自身の呼び出しを実行します。 返されたロール配列で管理者ロールを保持しているものと、管理OAuth権限を持つ現在のリクエストとを同じにすることはできません。

**エラー/警告：**&#x200B;無効なトークン/有効なスコープ、無効な内容/深い内容、間違った地域/アカウントコンテキスト、利用できない関連レコード。 セルフプロファイルデータは非公開にします。キャッシュされたプロファイル/役割の変更には、アプリケーションに適した再検証が必要です。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. 統合管理者にアプリケーションの権限を確認してもらい、管理者にログインしたユーザーとアカウントを確認してもらいます。
3. セルフプロファイルエラーまたはトークンエラーでは、作成者コンテンツを変更する必要はありません。

### 例

```http
GET https://learningmanager.adobe.com/primeapi/v2/user?include=manager,account
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## エンドポイント2

**GET /userGroups/{userGroupId}/users**

1つの有効なユーザーグループのメンバーを取得します。 この関係の方向は管理者のみに限定されます。学習者がどのグループに属しているかを尋ねるのとは異なります。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 非対応 | 適用外 |
| 管理者 | 管理者:read | 未公開 |

### パラメーター

| パラメーター | 場所/種類 | 必須/デフォルト | 利用可能 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `include` | query /文字列 | オプション | 管理者 | 各ユーザーに返す関連リソース（`manager`など） |
| `userGroupId` | パス/文字列 | 必須 | 管理者 | ユーザーを取得する必要があるユーザーグループのID |
| `page[offset]` | クエリ/整数 | オプション、`0` | 管理者 | ページに表示されるレコードの開始インデックス |
| `page[limit]` | クエリ/整数 | オプション、`10` | 管理者 | 1ページあたりに表示されるレコードの最大数です。 API参照の状態は最大10です。`include`を使用しない場合は、最大100を受け入れることができます |
| `sort` | query /文字列 | オプション、`"id"` | 管理者 | 結果に適用される並べ替えの種類です。 許可： `id`、`-id` |

### 動作と依存関係

- userGroupIdは、許可されたアカウントの有効なグループを識別する必要があります。 APIは、BAD\_REQUESTおよび「無効なuserGroupId」を持つ無効なグループを拒否します。
- オフセットページ番号が公開されます。 デフォルトのソートはidです。 idまたは – idを使用します。 アカウントの互換性が無効になっている場合、従来の名前の並べ替えが拒否されることがあります。
- 含める要求は、このユーザーリストの架空のユーザー関係ではなく、ユーザーモデルの関係を使用します。
- 静的/カスタム、ルール派生型、および外部プロファイルの母集団は、メンバーシップに影響を与える可能性があります。 グループの読み取りに成功しても、登録の割り当てではないため、カタログの共有は変更されません。

**成功：**&#x200B;ユーザーリソースのリストです。 **一般的なエラー：**&#x200B;学習者の役割、存在しないか無効なグループID、無効なページ値、含まれるエラー、非推奨の並べ替え、無効な並べ替え。 このエンドポイントのカーソルは公開されていません。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. 管理者UIでグループとそのメンバーを確認するように管理者に依頼します。 そのアカウントに返されたグループIDを使用します。
3. グループID、メンバーシップ、ページングエラーに対しては、作成者の変更は必要ありません。

### 例

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/210/users?page[offset]=0&page[limit]=10&sort=id&include=manager
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## エンドポイント3

**GET /ユーザー**

有効な呼び出し元の許可されたディレクトリ/ゲーミフィケーションコンテキスト内のアカウントユーザーを一覧表示します。 学習者の応答は、完全な管理ディレクトリの書き出しではありません。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 学習者:read | 15 rpm |
| 管理者 | 管理者:read | 500 rph |

### パラメーター

| パラメーター | 場所/種類 | 必須/デフォルト | 利用可能 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `include` | query /文字列 | オプション | 両方 | 各ユーザーに返す関連リソース（`manager`や`account`など） |
| `page[offset]` | クエリ/整数 | オプション、`0` | 両方 | ページに表示するレコードの開始インデックスです。 オフセット天井に従う（下記参照） |
| `page[limit]` | クエリ/整数 | オプション、`10` | 両方 | 1ページあたりに表示されるレコードの最大数です。 API参照の状態は最大10です。`include`を使用しない場合は、最大100を受け入れることができます |
| `page[cursor]` | query /文字列 | オプション | 両方 | 前のページから返されるカーソル。 `sort=id`または`sort=-id`を持つ管理者によって使用されます |
| `sort` | query /文字列 | オプション、`"id"` | 両方 | 結果に適用される並べ替えの種類です。 許可： `id`、`-id` |
| `filter` | query /文字列 | オプション | 両方 | `gamification`を選択すると、`userId`によって指定されたユーザーの周囲の10人のユーザーを取得します。 現在の学習者の範囲内のすべてのユーザーを取得するには、`gamificationAll`を選択します。 許可： `gamification`、`gamificationAll` |
| `userId` | query /文字列 | オプション | 両方 | アクセス許可に従って、ゲーミフィケーションでリンクされたユーザーを取得するユーザーのID 。 このフィールドは、`filter`パラメーターで`gamification`が選択されている場合にのみ機能します |
| `ids` | クエリ/配列 | オプション | 両方（ユーザーID）、管理者（`email:`と`uuid:`のフォーム） | ユーザー識別子をカンマで区切ります。 学習者または管理者は、ユーザーIDを送信できます。 管理者のコンテキストでは、各値は`email:<email address>` （`email:jordan.lee@example.com`など）または`uuid:<user unique ID>` （`uuid:emp102029`など）にすることもでき、異なるフォームの値を1つの要求で混在させることができます。 学習者トークンでは、`email:`または`uuid:`のフォームを使用できません。 `uuid:`の値は、アカウントでUUIDが有効になっている場合にのみ使用されます。 存在しないアカウントでは、`uuid:`の値が参照から削除され、応答の`meta`情報にタイトル`Failed to load some resources`の警告が含まれます。これらの値は無効なIDとして報告されません。 `filter`と`userId`は、このフィールドでは使用できません。 このフィールドが指定されている場合、`page[offset]`と`page[limit]`は適用されません。 最大10値 |

### フィルタールールと表示

| クエリフォーム | 意味/制限 |
| --- | --- |
| フィルターなし | 現在のアカウント/ロール内の通常の可視ユーザーリスト |
| filter=ゲーミフィケーション | ユーザーに関連するゲーミフィケーションの近隣/コンテキスト。返されるセット/順序/ページ割り当ては、一般的なディレクトリのサブセットではありません |
| filter=gamificationAll | 管理者フィールドリストに表示されても、学習者コンテキストのみ |
| userId=`<id>` | ゲーミフィケーションフィルターでのみ使用できます。通常の「1人のユーザーを参照」セレクターではありません。 |
| ids=\&lt;最大10個の値> | ユーザーIDによる直接バッチ検索。管理者は`email:<email>`または`uuid:<unique ID>`を使用することもできます（`uuid:`フォームにはUUID対応アカウントが必要です）。 APIでuserIdまたはfilterと組み合わせることはできません |
| filter=gamificationAll plus userId | 拒否 |

学習者の場合、APIでは、ゲーミフィケーション/ソーシャル機能と学習者のユーザー数によって、ディレクトリの検出が可能かどうかが考慮されます。 社外ユーザーの表示は、登録プロファイルによって制限できます。 「学習者は全員を読むことができます」または「学習者は自分自身のみを表示できます」のように簡略化しないでください。 成功したリストが空の場合は、表示結果が意図的なものであり、悪いトークンではない可能性があります。 作成者/インストラクターの表示例外は、このリストではなく`GET /users/{id}`に適用されます。

別のユーザーのプロファイルが学習者に表示されている場合でも、機密フィールドを削除できます。 ゲーミフィケーションの機密性とスコープの設定により、リーダーボードに表示される数がさらに変更される場合があります。 機密ユーザーをカウントの違いから推測したり、スコープが設定されたリストをグローバル公開リーダーボードとして再公開したりしないでください。

### ページ割り当て、並べ替え、回答

- **学習者**&#x200B;ページ（オフセットあり）です。学習者にカーソルは使用されません。
- **管理者**&#x200B;は、`sort`が`id`または`-id`で、`ids`が指定されていない場合にのみ、カーソルを使用してページを作成できます。 それ以外の場合はoffsetを使用します。
- **オフセット上限：**&#x200B;既定の最大オフセットは500です。勘定に異なる値を指定することができます。 大きいオフセットは、「サポートされているページオフセット値はNです」というメッセージを含む`BAD_REQUEST`を返します。 このチェックは、`ids`が指定された場合にも適用されます。
- **並べ替え：**&#x200B;現在の並べ替え値は`id`と`-id`です。 アカウントでレガシ名の並べ替えが有効になっていない限り、`name`と`-name`は拒否されます。
- ゲーミフィケーションパスには、独自のポイントベースの順序を設定できます。また、サポートされていないオフセットとフィルターの組み合わせは、リソースのみのクリーンな応答ではなく、メタデータの警告として表示される場合があります。

**成功：**&#x200B;ユーザーデータ配列、オプションで含まれるリソースおよびリンク/メタ。 返されたIDとリクエストしたIDを比較します。ダイレクトIDはプライバシーチェックを免除しません。 **エラー：** IDとuserId/filter、gamificationAll under admin、userId without filter、excessive offset/limit/ID count、invalid sort/include、insufficient role、またはunavailable users。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. ユーザーの人口、必要に応じて社外プロファイル、ゲーミフィケーション/ソーシャル表示の設定について、管理者に確認します。
3. コース作成者プロファイルで、学習者が関連コースを使用できることを確認します。非表示のピアフィールドは表示しないでください。

### 例

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?page[limit]=10&sort=id&include=manager
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?filter=gamificationAll&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?ids=48213,48214
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

一意のIDでユーザーを検索する（`:`は`%3A`としてエンコードされています）:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?page[offset]=0&page[limit]=10&sort=id&ids=uuid%3Aemp102029
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

電子メールアドレスで2人のユーザーを検索します（値はコンマで区切られ、`%2C`としてエンコードされ、`@`は`%40`としてエンコードされます）:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?page[offset]=0&page[limit]=10&sort=id&ids=email%3Ajordan.lee%40example.com%2Cemail%3Acasey.chen%40example.com
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

ユーザーID、電子メールアドレス、一意のIDが混在するユーザーを1回のリクエストで検索する：

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?page[offset]=0&page[limit]=10&sort=id&ids=48213%2Cemail%3Acasey.chen%40example.com%2Cuuid%3Aemp102029
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## エンドポイント4

**POST/ユーザー**

内部ユーザーを1人作成します。 これは管理プロビジョニングへの書き込みであり、匿名でのセルフ登録、一括CSVインポート、または外部プロファイル登録ではありません。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 非対応 | 適用外 |
| 管理者 | 管理者:write | 未公開 |

### パラメーター

パスまたはクエリパラメーターがありません。以下のJSON本文を送信してください。

### 必須およびオプションのペイロードフィールド

| 場所 | 要件 | 意味 |
| --- | --- | --- |
| データ | 必須オブジェクト | JSON:API-styleラッパー |
| data.type | 必須、ユーザー | ユーザーモデルを選択します |
| data.id | 欠席しなければならない | APIはユーザーIDを割り当てるため、事前入力は拒否されます |
| data.attributes.email | 必須 | 有効な一意のユーザーの電子メール。IDポリシーと既存のユーザーが競合を引き起こす可能性があります。 常に送信する： 「ユーザーの電子メールが無効です」という空白の電子メールが拒否されます。 |
| data.attributes.name | 必須 | ユーザー表示名 |
| data.attributes.userType | 必須、**内部** （大文字） | EXTERNALは拒否されました。 `Internal`など、大文字と小文字の別の値も、HTTP 400および「UserTypeは内部のみにする必要があります」というメッセージで拒否されます。 応答は`Internal`を返します |
| data.attributes.state | ACTIVEデフォルトの場合は省略、ACTIVEを指定します | 新しいユーザーは、このAPIによってアクティブに制限されます |
| サポートされているプロファイル/フィールド/メタデータとマネージャーの関係 | アカウント/ワークフロー依存 | 追加の必須アクティブフィールド、識別子ポリシー、マネージャーの有効性、これらの詳細に責任を持つシステムによる所有権は、引き続き適用されます |

公開されたベースAPIリファレンスは、email、name、userTypeの3つの必須属性を呼び出します。 必須のアクティブフィールド/一意の識別子またはコネクターポリシーがない場合に、すべてのアカウントがユーザーを受け入れることを保証するために、この最小値を記述しないでください。 UIのオンボーディング/登録/ようこそ電子メールのワークフローは、APIの基本的な検証と同じではありません。作成の成功のみでは、その人が認証、電子メールの検証、あるいはすべての登録手順を完了したかどうかの証明にはなりません。

**成功：** APIはユーザーリソースを返します（通常、ここではHTTP 200が返されますが、想定されるユニバーサル201ではありません）。 返されたIDを保持します。 1つのリクエストで、任意の管理者ロールを自動的に割り当てたり、ユーザーをコンテンツに登録したりすることは避けてください。

**一般的な問題：**&#x200B;必要な値が見つからないか、無効な電子メール、既存の電子メールまたは一意のID、`INTERNAL`ではなく`EXTERNAL`、呼び出し元が指定したID、またはサポートされていないプロファイル値。 アクティブなフィールドで重複する電子メール、重複する一意のID、または無効な文字があると、すべて同じメッセージ「電子メールIDまたはUUIDが既に存在するか、アクティブなフィールドに無効な文字が含まれています。」でHTTP 400 `ERROR_GENERIC`が返されるので、それぞれの原因を確認してください。 目的のプロファイルと必須フィールドを確認するように管理者に依頼します。 IDの競合では、HTTP 409ではなくHTTP 400が返されます。

**安全性の再試行：**&#x200B;これは、安全に繰り返し実行できるドキュメント化された作成要求または更新要求ではありません。 ロールはユーザーの作成後の2番目の手順で添付されるので、後で失敗したリクエストは、意図したロールを持たないユーザーを残す可能性があります。 タイムアウトまたは遅延エラーの後、別の作成を発行する前に、承認されたサポートされている参照/書き出しワークフローを通じてユーザーがすでに存在しているかどうかを解決します。 ユーザー認証や完全な重複解決ロジックの代わりとしてアカウント検出エンドポイントを使用しないでください。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. ユーザー/内部、既存の電子メール/一意のID、必須のアクティブフィールド、およびプロファイル所有者を確認するように管理者に依頼します。
3. 作成者のコンテンツを変更する必要はありません。 再試行する前に、ユーザーが既に作成されているかどうかを確認してください。

### 例

#### 内部テストユーザーの作成

**テスト前：** **管理者**&#x200B;を選択し、`admin:write`で承認してください。 サンプルの電子メールを、自分で制御した一意の電子メールアドレスに置き換えます。 **管理者/ユーザー**&#x200B;にアクティブフィールド、一意の識別子、または管理者が必要な場合は、アカウントの値を使用します。 ユーザーIDを本文に追加しないでください。

```http
POST https://learningmanager.adobe.com/primeapi/v2/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**サンプル要求本文(JSON)**

```json
{
  "data": {
    "type": "user",
    "attributes": {
      "email": "jordan.lee@example.com",
      "name": "Jordan Lee",
      "userType": "INTERNAL"
    }
  }
}
```

**結果を確認してください：**&#x200B;新しいユーザーIDの応答を確認してください。 後のテストに使用します。

## エンドポイント5

**GET /users/{email}/accounts**

メールアドレスに関連付けられたALMアカウントを検出します。 これはアカウント選択メタデータ検出であり、ユーザーログイン、アカウント作成操作、管理ユーザー検索ではありません。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 役割固有のスコープなし（APIの参照には認証チェックが不要と記載されています） | 15 rpm |
| 管理者 | 役割固有のスコープなし（APIの参照には認証チェックが不要と記載されています） | 未公開 |

### パラメーター

| パラメーター | 場所/種類 | 必須/デフォルト | 利用可能 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `email` | パス/文字列 | 必須 | 両方 | アカウントが要求されているユーザーの電子メール |
| `onlyActive` | クエリ/ブール値 | オプション、`true` | 両方 | アクティブなアカウントのみ |
| `socialEnabledAccounts` | クエリ/ブール値 | オプション、`false` | 両方 | ソーシャル対応アカウント |

### 認証とプライバシーの境界

APIのリファレンスには、この操作に認証チェックが不要であること、およびスコープが宣言されていないことが示されています。 それでも、独自のゲートウェイおよびネットワーク制御を適用し、アプリケーションでサポートされているアカウント選択ワークフローの一部としてのみアカウント検索を使用してください。 次の例はAuthorizationヘッダーなしで送信されます。ゲートウェイで必要な場合にのみ追加してください。 返されたアカウントの関連付けは、そのユーザーのプロファイルを読み取るためのサインインまたはアクセス許可ではありません。 電子メールからのルックアップをProtectします。

電子メールを1つのパスセグメントとしてエンコードします： `+`を`%2B`としてエンコードし、`@`を`%40`としてエンコードし、他の有効な文字を保持します。 `onlyActive`の既定値はtrueです。`socialEnabledAccounts`の既定値はfalseです。 フィルターは、電子メールアドレスがデータ開示に同意したかどうかではなく、返されるアカウントの関連付け/機能を選択します。

**成功：**&#x200B;アカウントリソースリスト。 1人のユーザーが複数の関連付けを持っている場合があります。最初のアカウントを選択したり、アカウント間で同じユーザーIDを引き受けたりしないでください。 サポートされているログイン/OAuthフローで選択した後、認証済みユーザー/アカウントコンテキストを再確立します。

**エラー/警告：**&#x200B;電子メールの形式が正しくないかエンコードが正しくない、サポートされていない要求値、ゲートウェイの制限、使用できないバックエンド、空の関連付けの結果。 404や電子メールの有無に関する保証を想定しないでください。 アカウント/電子メールの列挙型に対してProtectし、電子メールを含むURLを不必要にログに記録しないようにして、アカウントの選択情報の最小値のみを公開します。

ユーザー固有の情報を要求する前に、サポートされているログインフローを完了します。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. 目的のアカウントの関連付けと電子メールを確認し、サポートされているアカウント選択/ログインワークフローを使用するように管理者に依頼します。
3. 作成者の変更は必要ありません。 アカウントの関連付けでは、ログインユーザーは確立されません。

### 例

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/jordan.lee%2Btraining%40example.com/accounts?onlyActive=true&socialEnabledAccounts=false
Accept: application/vnd.api+json;charset=UTF-8
```

## エンドポイント6

**DELETE/users/{id}**

管理ライフサイクル操作を使用して、識別されたALMユーザーを削除します。 ダウンストリームの登録、レポート、およびIDへの影響を伴う破壊的なアカウントユーザー変更として扱います。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 非対応 | 適用外 |
| 管理者 | 管理者:write | 未公開 |

### パラメーター

| パラメーター | 場所/種類 | 必須/デフォルト | 利用可能 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `id` | パス/文字列 | 必須 | 管理者 | 権限に従って、削除するユーザーのID |

### 行動と保護措置

- ALMによって返されたIDを正しいアカウントでターゲットにします。電子メールを任意のキャッシュされたクロスアカウントIDにマッピングしないでください。
- JSON本文または削除モード/削除フラグは、ここで公開されていません。
- ユーザーの削除が成功すると、**HTTP 204 No Content**&#x200B;が返されます。 空の本文をJSONとして解析せずに、成功ステータスを受け入れます。
- 削除はソフト削除です。 削除されたユーザーは、APIを介して更新や登録ができなくなります。
- このエンドポイントは、**文書化された不可逆的なプライバシーの消去**&#x200B;ではなく、個人のAdobe IDの削除ではなく、過去の学習/報告データがすべて消えてしまうことを示す証拠ではありません。 削除は管理者が行う個別の手順です。必要に応じて、サポートされている保持および削除ワークフローを使用してください。
- アップストリームのID/HR/コネクターオーナーと調整して、後の同期で削除されたアカウントユーザーが再作成されたり、予期せず変更されたりしないようにします。 実行前に保持と監査の要件を確認します。

**一般的な問題：**&#x200B;正しくないアクセス許可、操作を妨げるアカウントポリシー、マネージャーの役割を持つユーザー（`INCORRECT_FIELD_VALUE` 「マネージャーを削除できません」で拒否）、または不明なユーザー（HTTP 400 「ユーザーが見つかりませんでした。」）。 最後の2つは一時的なものではないので、変更せずに再試行しないでください。 リクエストの結果がはっきりしない場合は、再試行する前に管理者にユーザーの現在のステータスを確認するように依頼します。 永続的な消去の要件には、サポートされている管理上の保持/消去プロセスを使用します。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. ユーザーに正しいユーザーを確認し、接続されているIDシステムと一緒に削除するように管理者に依頼します。
3. 作成者のコンテンツを変更する必要はありません。 ユーザーの削除は、元に戻せない削除とは別のものです。

### 例

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/48213
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## エンドポイント7

**GET /users/{id}**

IDで特定のユーザーを読み取ります。 一般的な概要では「現在のユーザー」を参照していますが、パスは明示的なターゲットを示しています。GET/userは明確なセルフプロファイル処理です。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 学習者:read | 15 rpm |
| 管理者 | 管理者:read | 500 rph |

### パラメーター

| パラメーター | 場所/種類 | 必須/デフォルト | 利用可能 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `include` | query /文字列 | オプション | 両方 | ユーザーと共に返す関連リソース（`manager`や`account`など） |
| `id` | パス/文字列 | 必須 | 両方 | データが要求されるユーザーのID（権限に従う） |

### 役割とフィールドの表示

管理者の読み取りは、許可されたアカウントで操作します。 学習者が別のユーザーを読み取るときには、関連する作成者/インストラクター、社内/社外ユーザー、登録プロファイルロジックなど、ユーザー発見/ピア表示のルールに制約されます。 既知のIDではアクセスできません。

管理者以外の役割が別のユーザーのプロファイルを読み取ると、次のフィールドが削除されます： `email`、`userUniqueId`、`timeZoneCode`、`uiLocale`、`contentLocale`、`userType`、`roles`、`fields`、`metadata`、`profile`、`lastLoginDate`および`manager`。 `account`リレーションシップは削除されません。 API参照の両方のロールビューに同じ幅広いユーザーモデルが表示されます。したがって、ユーザーリソース自体が表示されているというだけで、これらのフィールドが存在すると想定しないでください。

**成功：**&#x200B;データの下の1つのユーザーリソースと、許可された含まれるリソース。 **エラー/警告：**&#x200B;間違ったアカウント/地域、利用できないユーザーまたは表示されないユーザー、無効なインクルード、サポートされていないスコープ、および部分的に利用できない関連データ。 見つからない/見えないリソースは、HTTP 400で報告することができます。均一な404ではなく、実際のエラー本文とステータスを使用します。

「含める」または「選択した」フィールドを、ピアプライバシーを回避する方法として使用しないでください。 キャッシュキーには、ターゲットユーザーIDだけでなく、認証済みコンテキストを含める必要があります。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. 管理者に、ターゲットプロファイルと目的の表示を確認するように依頼します。 学習者が同僚を読み取る場合、個人フィールドは省略できます。
3. 通常、作成者のコンテンツを変更する必要はありません。許可されたプロファイル情報を使用してください。

### 例

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager,account
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## エンドポイント8

**PATCH/users/{id}**

ロール固有のフィールド権限を持つ既存のユーザーを変更します。 ペイロードはJSON:API-styleユーザーリソースであり、フラットオブジェクトではなく、JSON Patch操作の配列ではありません。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 学習者:write | 10 rpm |
| 管理者 | 管理者:write | 未公開 |

### パラメーター

| パラメーター | 場所/種類 | 必須/デフォルト | 利用可能 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `id` | パス/文字列 | 必須 | 両方 | 権限に従って、変更するユーザーのID |

### 必要なペイロードとIDのチェック

| フィールド | ルール |
| --- | --- |
| data.type | user |
| data.id | 必須。パスIDと正確に同じである必要があります |
| data.attributes | 意図されたサポートされる変更のみ |
| attributes.email、空でない場合 | 電子メール検証に合格する必要があります。学習者の編集機能は引き続き制限されます。 |
| relationships.manager（承認またはサポートされている場合） | マネージャー表示名ではなく、ユーザーリソース識別子 |

**`state`は、この操作によって適用されることはありません。** 本文内の`state`値は両方のロールで無視されるため、ユーザーはPATCHをアクティブ化、中断、または非アクティブ化することはできません。 1つのガードは、削除されたユーザーを更新できないということです（HTTP 400 `OBJECT_DOESNT_EXIST` 「削除されたユーザーは更新できません。」）。 ライフサイクルの変更にPATCHを使用しないでください。

### 学習者と管理者の編集可能なフィールド

管理者のPATCHは、学習者のPATCHの&#x200B;**スーパーセット**&#x200B;ではありません。 各ロールは、異なるフィールドセットを変更できます。

| コンテキスト | 動作 |
| --- | --- |
| 学習者パスIDが自分ではありません | HTTP 401 `UNAUTHORIZED_ACCESS`で拒否されました。「ログインユーザーが要求されたユーザーと同じではありません！」 |
| 学習者の基本環境設定 | 学習者は、自分のプロファイルでbio、uiLocale、contentLocale、timeZoneCode、enrollOnClick、preferredResolutionを更新できます |
| 学習者フィールド/メタデータ | アカウントがサポートする自己更新動作の条件付き。非同期で処理できます。 アクティブなすべてのフィールドが学習者が編集可能であることを約束しない |
| 学習者名/電子メール/役割/マネージャー/状態およびその他の読み取りフィールド | APIリファレンスの広範な例は、承認されたフィールドリストではありません。学習者のPATCHを通じて編集可能であることを約束しないでください |
| 管理者 | **name**、**email**、**profile**、**preferredResolution**、**enrollOnClick**、**userUniqueId** （一意ID機能がオフの場合は自動的に無視されます）、**フィールド** （アカウントに対して有効なフィールドのみ、それ以外の場合は`INCORRECT_FIELD_VALUE`、値はフィールドによってマージされます）、**メタデータ**（マップのマネージャー&#x200B;**必要8&rbrace;存在しています。削除することはできません。また、ユーザーであることはできません。自己登録、外部登録、ルートユーザーについては変更できません）、**&#x200B;ロール&#x200B;**（以下の段落を参照）。**&#x200B;管理者PATCHで、bio、uiLocale、contentLocale、timeZoneCode、avatarUrl、userTypeおよびstateが無視され、ignored属性が原因でエラーが発生することはありません |

**要求のロール。** ロール名`Admin`、`Author`、および`Integration Admin`を使用します（大文字と小文字は区別されません）。 応答に表示されるラベル`Administrator`と`Integration Administrator`は要求で受け入れられません。ラベルはタイトル`Incorrect field value`のHTTP 400を返し、「一部のロールが存在しないため、設定できません」というメッセージを返します。 空でない`roles`リスト&#x200B;**がこれらの3つのロールのセットを**&#x200B;置き換えます。これにより、ユーザーが保持し、リストから除外するロールが削除されます。 `Learner`の送信は無効です。 `Manager`を追加すると、HTTP 400が返され、「マネージャーの役割を役割フィールドから追加することはできません。」というメッセージが表示されます。また、このフィールドを使用して`Instructor`を追加することもできません。 管理者は、社内ユーザーに対してのみ許可または取り消しできます。 常に最初にユーザーの現在のロールを読み取り、保持したい完全なリストを送信します。

フィールドを除外したり、`null`に設定したりしても、必ずしもクリアされるとは限りません。 環境設定またはアクティブなフィールドを更新した後、プロファイルを再度読み取って、新しい値を確認します。 アクティブフィールドの変更は、表示に時間がかかる場合があります。

**成功：**&#x200B;ユーザーリソースです。適切に承認された読み取りバックを使用して、意図した書き込み可能な値を確認してください。 **エラー：**&#x200B;本文/データ/ID、本文/パスIDの不一致、電子メール/タイプ/関係の無効、学習者IDの誤り、競合またはアクティブなフィールドの無効、スコープの不足、アップストリームの検証、または変更後の応答の再読み込みに失敗しました。 書き込み後に再読み込みに失敗した場合は、ユーザーのID変更を盲目的に再送信するのではなく、ユーザーを再読み込みします。 重複する電子メールID、一意のID、またはアクティブなフィールドに無効な文字が含まれている場合は、「電子メールIDまたはUUIDが既に存在するか、アクティブなフィールドに無効な文字が含まれています」というメッセージと共にHTTP 400 `ERROR_GENERIC`が返されます。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. プロファイルの編集、アカウントステータス、必須フィールド、および値を管理するシステムを確認するように管理者に依頼します。
3. 作成者の変更は必要ありません。 プロファイルの変更を再実行する前に、更新の結果を確認してください。

### 例

#### テスト学習者プロファイルの更新

**テスト前：** **学習者**&#x200B;を選択し、`learner:write`で承認してください。 サインインしている同じ学習者に対して、学習者の読み取りアクセス権を設定して`GET /user`を実行します。 パス内の`48213`と`data.id`をその呼び出しのIDに置き換えます。

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/48213
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**サンプル要求本文(JSON)**

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "bio": "Learning Manager test profile"
    }
  }
}
```

**結果を確認してください。**&#x200B;学習者のプロファイルをもう一度読んで、経歴を確認してください。

#### テストユーザーのアカウント定義フィールドの更新

**テスト前：** **管理者**&#x200B;を選択し、`admin:write`で承認してください。 テストユーザーを使用します。 **管理者/ユーザー**&#x200B;で有効になっているアクティブフィールドと、入力できる値を管理者に確認します。 両方の場所の`48213`をテストユーザーのIDで置き換え、`<enabledFieldName>`と`<value>`を有効なフィールド名と許可された値で置き換えます。 アカウントに対して有効になっていないフィールドは`INCORRECT_FIELD_VALUE`を返します。

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/48213
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**サンプル要求本文(JSON)**

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "fields": {
        "<enabledFieldName>": "<value>"
      }
    }
  }
}
```

**結果を確認してください：** `GET /users/{id}`でユーザーをもう一度読み取って、フィールドの値を確認してください。 アクティブフィールドに対する変更が表示されるまでに時間がかかる場合があります。

## エンドポイント9

**GET /users/{id}/enrollments**

管理読取りを使用して、指定したユーザーの学習オブジェクト・インスタンス登録をリストします。 パスIDが独自の場合でも、学習者トークンはこのエンドポイントを使用できません。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 非対応 | 適用外 |
| 管理者 | 管理者:read | 500 rph |

### パラメーター

| パラメーター | 場所/種類 | 必須/デフォルト | 利用可能 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `include` | query /文字列 | オプション | 管理者 | 各登録で返される関連リソース（`learningObject`や`loInstance`など） |
| `id` | パス/文字列 | 必須 | 管理者 | 権限に基づいて、登録をリクエストするユーザーのID |
| `page[cursor]` | query /文字列 | オプション | 管理者 | 前のページから返されたカーソル |
| `page[limit]` | クエリ/整数 | オプション、`10` | 管理者 | 1ページあたりに表示されるレコードの最大数です。 API参照の状態は最大10です。`include`を使用しない場合は、最大100を受け入れることができます |
| `filter.loTypes` | クエリ/配列 | オプション、`"course"` | 管理者 | 学習目標のタイプに基づくフィルター。 許可： `course`、`learningProgram`、`jobAid`、`certification` |
| `filter.states` | query /文字列 | オプション | 管理者 | 「有効」を選択すると、有効な登録のみが取得されます。 許可： `active` |
| `sort` | query /文字列 | オプション、`"dateEnrolled"` | 管理者 | 結果に適用される並べ替えの種類です。 許可： `dateEnrolled`、`-dateEnrolled` |

### フィルターと結果セマンティクス

- filter.loTypesのデフォルトは&#x200B;**course**&#x200B;です。登録されている学習タイプの一部ではありません。 目的のレポート範囲の場合は、コース、learningProgram、資格認定、作業計画書を明示的にリクエストします。
- 公開されたfilter.statesの値は&#x200B;**アクティブ**&#x200B;です。 これは、COMPLETEDやSTARTEDなどのすべての登録応答状態を受け入れる一般的なフィルタではありません。 コースの登録のみを絞り込みます。
- sortはdateEnrolledおよび – dateEnrolledをサポートします。デフォルトは昇順です。 これは、バッジ/スキルの達成日の並べ替えとは別のものです。
- カーソルの継続は、同じユーザー、LOの種類、フィルター、含む、および並べ替えを保持する必要があります。 永続的な増分登録フィードではありません。
- learningObjectとloInstanceは、レポートラベル/インスタンスコンテキストを含めるのに便利です。 登録リソースは、進捗とグレードのリンクを表示することができます。これは、これらのフィールドへの任意の書き込みを許可するものではありません。

**既定で除外される項目です。** リストには、ユーザー自身の直接登録が表示されます。 ユーザーが学習プログラムまたは資格認定の登録の一部としてのみ受講するコースは含まれず、別の学習プログラムにネストされた学習プログラムは含まれません。 同じコースの他のインスタンス（`allowMultiEnrollment=true`で作成）にユーザーが持つ追加の登録は、この既定のリストに含まれません。 作成したときに返された登録IDを維持し、IDごとに読み取ります（「エンドポイント10」の「コースへの複数の登録」を参照）。 作業計画書の行はAPIによって生成されます。常にCOMPLETED、100%の進行状況を表示し、合格します。 登録`state`は、一覧表示された値を持たない状態でも`OTHER`になることができます。

**成功：** learningObjectInstanceEnrollment配列、含まれるオプションのリソース、継続メタデータ/リンク。 複数のインスタンス登録をLO IDのみで1行に折りたたまないでください。 **エラー：**&#x200B;学習者の範囲、利用できない対象ユーザー、無効な許可された値/ページ/含む、間違ったアカウント、および読み込み/表示エラー。 空の成功セットは、ユーザーが要求されたタイプ/状態スコープ外に学習履歴を持っていないことを証明するものではありません。

個別にサポートされていない限り、このガイドで公開されているパラメーターのみを使用してください。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. 管理者に学習者と対象のコースまたは学習プログラムインスタンスを確認するように依頼します。作成者にコンテンツ/インスタンスの可用性を確認するように依頼します。
3. 要求された学習目標タイプを確認します。コースがデフォルトです。

### 例

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course,learningProgram,certification,jobAid&page[limit]=10&sort=-dateEnrolled&include=learningObject,loInstance
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## エンドポイント10

**POST/users/{id}/enrollments**

LOインスタンスにターゲットユーザーを管理登録します。 この操作は、個別に文書化された学習者のセルフ登録ワークフローではありません。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 非対応 | 適用外 |
| 管理者 | 管理者:write | 未公開 |

### パラメーター

| パラメーター | 場所/種類 | 必須/デフォルト | 利用可能 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `id` | パス/文字列 | 必須 | 管理者 | 権限に従って、登録するユーザーのID |
| `loId` | query /文字列 | 必須 | 管理者 | 権限に基づく、学習目標のID |
| `loInstanceId` | query /文字列 | 必須 | 管理者 | 学習目標インスタンスのID |
| `allowMultiEnrollment` | クエリ/ブール値 | 必須 | 管理者 | 複数登録の適用時に追加登録を許可するかどうかを指定します。 デフォルトはfalseです。 明示的に送信する |

### 必要な要求図形

| 入力 | ルール |
| --- | --- |
| パスID | ターゲットALMユーザーID |
| loIdを照会 | 必須のパブリックLO ID |
| Query loInstanceId | そのLOに属する必須インスタンス |
| Query allowMultiEnrollment | 必要に応じて公開され、デフォルトはfalseです。明示的に送信してください。 コースに適用され、アカウントポリシーはバイパスされません |
| リクエストの本文 | JSON本文が公開されていません |

APIは、コース/学習プログラム/資格認定/作業計画書タイプによってディスパッチする前に、LOとインスタンスが対応していることを検証します。 コンテンツ/インスタンスの読み取りによって返されるIDを使用します。ベアモジュールIDや推測されるデフォルトインスタンスではありません。 複数登録の処理はAPIのコースに固有です。allowMultiEnrollmentの設定は、ポリシーをバイパスしたり、すべてのLOタイプに同じように適用したりすることを想定しないでください。

### 依存性とアウトカム

学習を割り当てる前に、学習者、コンテンツ、選択したインスタンスを確認します。 アカウントルール、シート、日付、承認、前提条件、および有料アクセスが結果に影響する場合があります。 返された登録状態を読み、目的の割り当てに対してサポートされている管理者ワークフローに従います。 削除されたユーザーは登録できません。

**成功：**&#x200B;ターゲットユーザー/インスタンスの登録リソースです。 パブリックAPIの参照リスト200です。すべての作成操作が201を返すとは限りません。 登録が既に有効なコースの場合、登録ステップでエラーが報告された場合でも、APIは既存の登録を返すことができるため、200は、このリクエスト中に新しい登録が作成されたことを証明するものではありません。

**エラー：**&#x200B;無効なLO/インスタンスの組み合わせ、クエリフィールドの欠落、ユーザー/インスタンス/LOの利用不可、サポートされていない役割、登録ポリシーのエラー。 このサービスでは、登録、締め切り、座席条件をアプリケーションエラーにマッピングできます。障害ごとに1つのユニバーサルステータスを作成するのではなく、実際の診断を検査できます。

**安全性の再試行：**&#x200B;タイムアウト後に正確なユーザー/LO/インスタンス登録を確認してください。 誤って複数登録を有効にしたり、無制限の再試行ループを介して繰り返し割り当てを作成したりしないでください。

### コースへの複数の登録

コースを使用して、学習者は複数の登録を保持できます。1つの&#x200B;**プライマリ登録**&#x200B;と同じコースの他のインスタンスでの&#x200B;**追加の登録**&#x200B;です。 これはコースにのみ適用されます。 アカウントとコースに対して、複数登録を有効にする必要があります。 ルールの詳細は、学習オブジェクトデベロッパーガイドで説明されています。

追加の登録は、これらがすべてtrueの場合にのみ作成されます。

1. 学習者が、コースの別のインスタンスでアクティブなプライマリ登録を持っている。
2. コースでは複数登録が可能です。
3. 要求は`allowMultiEnrollment=true`を送信します。 既定の`false`では、要求は拒否されます。
4. リクエストされたインスタンスに、学習者の登録はまだありません。
5. 新しい登録がすぐに有効になります。 学習者をキャンセル待ちリストに登録したり、承認状態にしたりするリクエストは拒否されます。

| コースへの学習者の登録 | `allowMultiEnrollment` | 結果 |
| --- | --- | --- |
| なし | 任意 | 登録がプライマリ登録として作成されます |
| 要求されたインスタンスの任意の状態の登録 | 任意 | その既存の登録に対する成功レスポンス。 何も作成されません |
| 別のインスタンスでアクティブなプライマリ登録が行われ、コースで複数登録が可能に | `true` | 追加登録が作成されます |
| 別のインスタンスにプライマリ登録を行い、コースで複数登録を許可している場合 | `false` | HTTP 400, `errorId` `ERROR_LEARNER_ALREADY_ENROLLED` |
| 別のインスタンスのプライマリ登録で、コースが複数登録を許可しない。 | 任意 | HTTP 400, `errorId` `ERROR_CRS_DOESNT_SUPPORT_ME` |
| アクティブではない別のインスタンスへのプライマリ登録で、コースで複数登録が可能 | `true` | HTTP 400, `errorId` `ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE` |

これらのエラーでは、タイトル`Creation failed. Check inputs.`、表示されている`errorId`、および`source.info`のメッセージ（`ERROR_CRS_DOESNT_SUPPORT_ME`の`Course doesn't support Multi enrollments`、`ERROR_LEARNER_ALREADY_ENROLLED`の`Learner is already enrolled into this instance`、`ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE`の`Learner is already enrolled into another instance`）が使用されます。 追加の登録がアクティブにならないために追加の登録を作成できない要求は、メッセージ`Given (Course, Learning Path OR Certification) is not available for enrollment.`と同じタイトルを返し、`errorId`は返しません。

**追加の登録の読み取りと削除** 既定のリスト（エンドポイント9）はプライマリ登録のみを返します。そのため、作成要求が返す登録IDを保持し、エンドポイント12で読み取ります。`DELETE` （エンドポイント11）では、登録IDのインスタンスを使用します。 追加の登録を削除すると、プライマリ登録はそのまま残ります。 追加の登録がある場合にプライマリ登録を削除すると、その登録の1つがプライマリに昇格します。このため、学習者の登録を再度リストし、保存したIDを置き換えます。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. 学習者の登録、インスタンスシート、締め切り、承認ワークフローを確認するように管理者に依頼します。
3. 作成者に、パブリケーション、登録タイプ、前提条件、および目的のインスタンスを確認するように依頼します。

### 例

#### コースインスタンスへのテスト学習者の登録

**テスト前：** **管理者**&#x200B;を選択し、`admin:write`で承認してください。 同じアカウントからテスト学習者IDとコースIDを取得します。 `include=instances`のコースを読み取り、そのコースに返されたインスタンスIDを使用します。 管理者または作成者に、インスタンスが登録を受け入れること、および学習者が割り当てられることを確認します。 初期登録に`allowMultiEnrollment=false`を保持します。

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?loId=course:77341&loInstanceId=course:77341_81401&allowMultiEnrollment=false
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**要求本文：**&#x200B;なし。 API参照の対応するフィールドにパスとクエリの値を入力します。

**結果を確認してください：**&#x200B;返された登録とインスタンスを確認してください。 サンプルから組み立てられたIDではなく、応答の登録IDを使用します。

## エンドポイント11

**DELETE/users/{id}/enrollments/{enrollmentId}**

指定された登録からターゲットユーザーの登録を管理的に解除します。 ユーザーや学習目標は削除されません。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 非対応 | 適用外 |
| 管理者 | 管理者:write | 未公開 |

### パラメーター

| パラメーター | 場所/種類 | 必須/デフォルト | 利用可能 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `id` | パス/文字列 | 必須 | 管理者 | 権限に従って、登録を削除するユーザーのID |
| `enrollmentId` | パス/文字列 | 必須 | 管理者 | 削除する登録ID |

### 所有権とLOタイプのルール

パスユーザーIDは、登録識別子に関連付けられているユーザーと一致する必要があります。 呼び出し元が管理者であるというだけで、別のユーザーからの有効な登録は受け入れられません。APIはUSER\_MISMATCHを返します。 ALMから返された登録IDを保持し、削除する前にアプリケーションターゲットを検証します。

このAPIは、コース、learningProgram、資格認定の登録解除をサポートしています。 一部の登録読み取り/作成パスで作業計画書がサポートされているタイプであるにもかかわらず、**作業計画書の登録解除がBAD\_REQUEST**&#x200B;として明示的に拒否されました。 すべての登録タイプを対称的に削除可能として記述しないでください。

**成功：** APIは空の応答の本文を返します（公開参照リスト200）。 JSONデータオブジェクトを必要としないか、この操作では/users/{id}の明示的な204ステータスをDELETEと共有するものと想定します。

登録を解除する前に、アカウント、学習者、および正確な登録を確認します。 サポートされているコース、学習プログラム、または資格認定ターゲットを使用してください。作業計画書の登録解除はここではサポートされていません。 登録を解除しても、すべての学習履歴が削除されるとは限りません。 タイムアウトがあいまいな場合は、再生する前に承認された管理用読み取りを使用して、現在の登録状態を確認してください。 レコードが既に存在しない場合や利用できない場合は、繰り返し再試行するのではなく、その結果を慎重に分類します。

**コースに複数の登録があります。** 登録IDのインスタンスによって、削除される項目が選択されます。 追加登録を削除すると、プライマリ登録と他の追加登録は削除されません。 追加の登録が存在する間にプライマリ登録を削除すると、そのうちの1つがプライマリに昇格します。学習者の登録を再度リストし、保存したIDを置き換えます。 エンドポイント10を参照してください。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. 学習者の登録と許可された登録解除アクションが正確かどうか確認するように管理者に依頼します。
3. 誤った登録IDやサポートされていない作業計画書の削除を回避するために、コンテンツを変更しないでください。

### 例

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_81401_48213
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## エンドポイント12

**GET /users/{id}/enrollments/{enrollmentId}**

管理コンテキスト内の特定のターゲット・ユーザーの登録を読み取ります。 これは、ユーザープロファイルの読み取りでも、コースのすべてのインスタンスに対するリクエストでもありません。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 非対応 | 適用外 |
| 管理者 | 管理者:read | 500 rph |

### パラメーター

| パラメーター | 場所/種類 | 必須/デフォルト | 利用可能 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `include` | query /文字列 | オプション | 管理者 | 登録と共に返す関連リソース（`learningObject`や`loInstance`など） |
| `id` | パス/文字列 | 必須 | 管理者 | 権限に従って、登録を要求するユーザーのID |
| `enrollmentId` | パス/文字列 | 必須 | 管理者 | 情報が要求されている登録ID |

### 解釈とチェック

ターゲットユーザーに返された登録IDを使用します。 所有権/アカウントチェックが適用されます。ユーザー/登録の不一致はエラーであり、別のユーザーの登録の参照ではありません。 コンシューマーがコースタイトルとインスタンスのIDを必要とする場合は、learningObjectとloInstanceを含めます。

**成功：**&#x200B;データの下のlearningObjectInstanceEnrollmentリソースと、選択した関連データ。 「state」、「score」、「progressPercent」、「dates」および「passed/grade」フィールドは、タイプまたはワークフローに依存します。 lastAccessDateはコースのコンテンツアクセス終了日であり、「最後に表示された」終了日ではありません。

**エラー：**&#x200B;学習者/管理者のコンテキストが不十分、登録/ユーザーが利用できない、所有権の不一致、識別子の形式が正しくない、または無効である、またはインクルードが無効または深い。 欠落したレコードが常に404を生成するか、マークされた強制フィールドがすべてNULL以外であると想定しないでください。

複数の登録の場合は、キャッシュされたプライマリ登録を置き換えたり、LOとユーザー番号からIDを取得したりするのではなく、返される特定の登録IDを読み取ります。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. 登録がターゲット学習者および選択したインスタンスに属していることを管理者に確認します。
3. 作成者に、エラーでコンテンツが特定された場合にのみ、コンテンツやインスタンスが使用可能かどうかを確認するように依頼します。

### 例

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_81401_48213?include=learningObject,loInstance
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## エンドポイント13

**PATCH/users/{id}/enrollments/{enrollmentId}**

**コース登録のコンテンツアクセス終了日**&#x200B;を更新します。 これは、一般的な登録状態、スコア、進捗状況、完了、期限編集APIではありません。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 非対応 | 適用外 |
| 管理者 | 管理者:write | 未公開 |

### パラメーター

| パラメーター | 場所/種類 | 必須/デフォルト | 利用可能 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `id` | パス/文字列 | 必須 | 管理者 | 権限に従って、登録を更新するユーザーのID |
| `enrollmentId` | パス/文字列 | 必須 | 管理者 | 更新する登録ID |

### ペイロードとサポートされる変更

| 場所 | 要件 |
| --- | --- |
| データ | 必要なJSON:API-styleオブジェクト |
| data.type | learningObjectInstanceEnrollment |
| data.id | 必須。URLと同じ登録IDを使用します |
| data.attributes.lastAccessDate | 空でない必須のISO 8601タイムスタンプ |
| 上限 | **2038-01-19T03:14:07.000Z**&#x200B;以上 |

APIは、タイムスタンプと上限を検証し、ターゲットURL登録によってエンコードされたユーザーを確認し、コースコンテンツアクセス日を更新します。 **learningProgram、資格認定、作業計画書**&#x200B;の更新が拒否されます。 progressPercent、state、score、dateCompleted、completionDeadline、その他の読み取り可能なフィールドを変更するための一般的なAPIは確立されていません。

ALMから返された実際の登録IDを使用し、URLと本文に同じIDを入力します。 アクセス日を変更する前にアプリケーションでこのペアを確認して、目的の学習者の登録がリクエストの対象になるようにします。

APIでは、日付を将来の日付にする必要はありません。 値が、上限を超えない空でないISO 8601タイムスタンプであることを確認するだけで、アクセスを短縮または拡張する前に独自のビジネスポリシーを適用します。

**成功：**&#x200B;登録リソースを再読み込みしました。 **一般的なエラー：**&#x200B;欠落したデータ/id/日付、無効なタイムスタンプ、2038年最大値を超える日付、パスユーザーの不一致、コース以外のターゲット、利用できない登録、間違った役割、または更新/再読み込みに失敗しました。 あいまいなタイムアウトでは、別のアクセスウィンドウ書き込みの前に結果チェックが必要です。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. コースの登録および承認されたコンテンツアクセス終了日を確認するように管理者に依頼します。
3. 無効なタイムスタンプ、一致しないID、またはサポートされていないターゲットタイプの場合、作成者コンテンツの変更は必要ありません。

### 例

#### コース登録のアクセス終了日の更新

**テスト前：** **管理者**&#x200B;を選択し、`admin:write`で承認してください。 管理者の読み取りアクセス権で`GET /users/{id}/enrollments?filter.loTypes=course`を使用します。 `48213`をそのテストユーザーIDに置き換え、返された登録IDをURLと`data.id`の両方で使用します。 承認されたアクセス終了日をUTCで`2038-01-19T03:14:07.000Z`以内の日付に置き換えます。

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_81401_48213
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**サンプル要求本文(JSON)**

```json
{
  "data": {
    "id": "course:77341_81401_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "lastAccessDate": "2027-12-31T23:59:59.000Z"
    }
  }
}
```

**結果を確認してください：**&#x200B;同じ登録をもう一度読み取り、`lastAccessDate`を確認してください。 これにより、完了や進行状況が変更されることはありません。

## エンドポイント14

**POST/users/{id}/userRedeemGamificationPoints**

管理書き込みによってターゲットユーザーに引き換えられるレコードポイントです。 これは、獲得ポイントを付与したり、報酬を購入したり、すべてのポイントの合計を直接設定したりするためのエンドポイントではありません。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 非対応 | 適用外 |
| 管理者 | 管理者:write | 未公開 |

### パラメーター

| パラメーター | 場所/種類 | 必須/デフォルト | 利用可能 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `id` | パス/文字列 | 必須 | 管理者 | 権限に従って、ポイントを引き換えるユーザーのID |

### フラットJSONペイロード

| プロパティ | 要件 | 解釈 |
| --- | --- | --- |
| pointsToBeRedeemed | 必須、NULL以外の数値 | 引き換えを依頼したポイント |

報酬ワークフローで承認された正の`pointsToBeRedeemed`の値を入力してください。 引き換え前に学習者レコードと報酬レコードを確認し、ALMから返された残高またはポリシーのエラーを処理し、このリクエストを使用してユーザーの合計ポイントを設定またはリセットしないでください。

報酬承認、履行、および引き換え仕訳帳を信頼できるサービスに維持します。 学習者がトリガーしたUIアクションを、認証されていない管理者トークンプロキシにすることはできません。 タイムアウト後に盲目的に引き換えを再実行しないでください。別のリクエストを発行する前に、引き換えが適用されたかどうかを確認します。

**予期された成功：**&#x200B;リソース本文が返されません。参照リスト200です。 実際に成功した空の応答を受け入れ、読み取り戻して引き換えを確認します。 **エラー：**&#x200B;学習者の役割、本文/値がないか無効です。対象ユーザーが利用できません。また、ポイント/アカウントの検証も行われました。 学習者トークンを更新しても、管理者:writeに変換されません。

**確認済みの学習者が「ユーザーIDが見つかりません」を受信した場合：** HTTP 400、「ユーザーIDが見つかりません」の`OBJECT_DOESNT_EXIST`と`source.info`。 `GET /users/{id}`が`gamificationEnabled=true`と十分な使用可能なポイントを持つACTIVEユーザーを確認した場合でも発生する可能性があります。 正確なエラーを把握し、サービスの問題としてエスカレーションします。 メッセージをユーザーが存在しないことを証明するものとして扱ったり、確認済みのIDを最初の修正として変更したり、保証された引き換えとして以下のサンプルを提示したりしないでください。 正確な原因はAdobeサポートによる調査が必要である。

### リクエストエラーの解決

1. **「UserIDが見つかりません」と拒否された確認済みのユーザー** (Owner: Developer): HTTPステータス、正確なレスポンス本文/コード、リクエストの方法とパス、アカウントのリージョン、リクエスト時刻、返された場合はリクエストの識別子を取得します。 ベアラートークンと個人データを墨消しします。 既に確認済みのユーザーIDを変更する前に、この証拠をエスカレーションします。
2. **アカウントの確認とエスカレーション** （所有者：管理者）:ユーザーで同じユーザーを確認し、ゲーミフィケーションの有効化、該当する範囲、適格性、および利用可能なポイントを確認します。 問題がすでに確認されている場合、または拒否が解決しない場合は、サービスの問題としてAdobeサポートにお問い合わせください。他の学習者に取って代わっても、単にエラーを避けることはできません。
3. **その他の要求エラー** （所有者：開発者、権限に対する統合管理者）: [エラーのトラブルシューティング](#troubleshoot-errors)に従い、本文、エンドポイント、地域、および`admin:write`の権限を確認してから、再試行してください。 作成者は、トークンのアクセス許可またはこのユーザー検索の拒否を修正できません。
4. **再生前の確認** （所有者：開発者と管理者）：同じユーザーを読み、報酬/引き換え仕訳帳を確認します。 ポイント合計をリクエスト前に記録された値と比較します。 再送信する前に引き換えが行われたかどうかを確認します。

### 例

#### テストポイントの引き換えの記録

**テスト前：** **管理者**&#x200B;を選択し、`admin:write`で承認してください。 `48213`を同じアカウントの対象となるテスト学習者に置き換えます。 管理者の読み取りアクセス権で`GET /users/{id}`を読み取り、ユーザー状態、ゲーミフィケーションの適格性、ポイント合計を記録します。 管理者に、報酬の設定、適用されるゲーミフィケーションの範囲、および十分な利用可能なポイントを確認するように依頼します。 学習者が引き換え対象となる正の整数を使用します。 有効なリクエストでも、前述の検証済みユーザーの拒否が発生する可能性があります。

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/userRedeemGamificationPoints
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**サンプル要求本文(JSON)**

```json
{
  "pointsToBeRedeemed": 10
}
```

**結果を確認してください：**&#x200B;成功した応答は空にすることができます。 管理者の読み取りアクセス権で`GET /users/{id}`を再度読み取り、`pointsEarned`と`pointsRedeemed`を記録された値と比較します。 管理者に報酬/引き換え仕訳帳を確認してください。 検証済みユーザーの却下が発生した場合は、それをキャプチャしてエスカレーションします。完了した引き換えを報告したり、結果を確認せずにリクエストを繰り返したりしないでください。

## エンドポイント15

**GET /users/{userId}/learningObjects/{loId}/userBadges**

特定のユーザーが1つの学習目標を通じて獲得したバッジを読み取ります。 これは管理者向けの読み取りで、設定済みのバッジプレビューや学習者のセルフサービスショートカットではありません。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 非対応 | 適用外 |
| 管理者 | 管理者:read | 未公開 |

### パラメーター

| パラメーター | 場所/種類 | 必須/デフォルト | 利用可能 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `include` | query /文字列 | オプション | 管理者 | 各バッジと共に返す関連リソース（`badge`、`learner`、`model`など） |
| `page[limit]` | クエリ/整数 | オプション、`10` | 管理者 | 1ページあたりに表示されるレコードの最大数です。 API参照の状態は最大10です。`include`を使用しない場合は、最大100を受け入れることができます |
| `page[cursor]` | query /文字列 | オプション | 管理者 | 前のページから返されたカーソル |
| `sort` | query /文字列 | オプション、`"dateAchieved"` | 管理者 | 結果に適用される並べ替えの種類です。 許可： `dateAchieved`、`-dateAchieved` |
| `userId` | パス/文字列 | 必須 | 管理者 | バッジをリクエストしているユーザーのID |
| `loId` | パス/文字列 | 必須 | 管理者 | 型のプレフィックス&#x200B;**を持つ学習目標**&#x200B;のID (例： `course:77341` （`learningProgram:<id>`および`certification:<id>`）。 接頭辞のないIDまたは`jobAid:` IDはHTTP 400を返します |

### 依存関係と応答

コンテンツAPIから返された正しいアカウントユーザーIDとLO 識別子（型接頭辞を含む）を使用します。 ターゲットユーザーが検証されます。無効なユーザーは、空の成功ではなく、HTTP 400「無効なユーザーID」を返します。

**Success:** userBadgeデータ配列。オプションでバッジ、学習者、およびリンクされたモデルリソースが含まれます。 **ユーザーが学習目標に対する審査を受けていない場合、APIはHTTP 400を返し、空のリストではなく「指定されたユーザーと学習目標の組み合わせに対してユーザーバッジは存在しません」というメッセージを返します。** ベアIDまたは`jobAid:` IDに対して同じメッセージが返されるので、最初にID形式を確認してください。 完了とバッジの設定/発行は別個のファクトであるため、「審査なし」を「コースが完了しませんでした」に折りたたまないでください。

admin役割は、page\[offset]ではなく、カーソルのページ割り当てを公開します。 IDフィルターはありません。 必要に応じて、最新の最初の出力にsort=-dateAchievedを要求します。 ユーザーの入力を意図的にバッチ処理し、要求のペースを調整します。この操作では、組織全体で複数ユーザーのバッジ呼び出しはありません。

**エラー/警告：**&#x200B;学習者トークン（自分自身も含む）、ユーザーが無効、アカウント/LO 識別子が正しくない、含める/並べ替える/ページの値が無効、リソース読み込みエラー、学習目標に対する賞がないユーザー。 いずれのバッジも、新しいAPI機能を提供するものではありません。 アサーションJSONは、ベイクイメージ/PDFの書き出しではありません。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. 管理者に「バッジ」の学習者とバッジを確認してもらい、作成者に正しいコースインスタンスと達成度の設定を確認してもらいます。
3. 実際の完了を確認します。返された特典は、設定済みのバッジとは異なります。

### 例

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/learningObjects/course:77341/userBadges?include=badge,model&page[limit]=10&sort=-dateAchieved
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## エンドポイント16

**POST /users/{userId}/moduleResetPost**

役割に応じて、学習者のコースモジュール試行をリセット/閉じるか、管理モジュールのリセットを実行します。 これは、公開されたスコープ宣言に読み取りスコープが含まれている場合でも、進行状況が変更されます。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 学習者:write、学習者:read | 20 rpm |
| 管理者 | 管理者:read、管理者:write | 未公開 |

### パラメーター

| パラメーター | 場所/種類 | 必須/デフォルト | 利用可能 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `loId` | query /文字列 | 必須 | 両方 | モジュールのリセットが必要なLO ID |
| `loResourceId` | query /文字列 | 必須 | 両方 | モジュールリセットが必要なloResource ID |
| `userId` | パス/文字列 | 必須 | 両方 | LOでモジュールをリセットする必要があるユーザーID。 |
| `i_qp_reset` | クエリ/ブール値 | 学習者のリクエストに必要（以下を参照） | 学習者 | trueの場合、現在の試行を閉じ、新しい試行を作成します。 i\_qp\_started\_timeは、現在の試行の終了時刻および新しい試行の開始時刻として使用されます。 |
| `i_qp_started_time` | クエリ/整数 | 学習者のリクエストに必要（以下を参照） | 学習者 | 秒のエポック時間値 |
| `close` | クエリ/ブール値 | 学習者のリクエストに必要（以下を参照） | 学習者 | trueの場合、現在の試行を終了し、i\_qp\_started\_timeを現在の試行の終了時刻として設定します。 新しい試行は作成されません。 i\_qp\_resetとcloseの両方がtrueに設定されている場合はcloseが優先されます。つまり、現在の試みはi\_qp\_started\_timeを終了時刻として閉じられるが、新たな試みは作成されません。 |

### 共有の前提条件

loIdとloResourceIdが必要です。 APIは、LO/リソース識別子が対応していることを検証し、**course**&#x200B;のみを受け入れます。learningProgram、certification、およびjobAidの対象は拒否されます。 目的のコースインスタンスに対して返された`learningObjectResource`のIDを使用します（例： `course:77341_81401_3532430_1`）。 関連する`resource`オブジェクトのIDの末尾は`_resource`です。関連するオブジェクトは、この要求の`loResourceId`ではありません。 モジュール番号からIDを構築するのではなく、コース詳細レスポンスでインスタンスとリソースの関係を一致させます。

### 学習者の試行制御

| クエリフィールド | 公開済みの説明 | 学習者の要件 |
| --- | --- | --- |
| i\_qp\_reset | 現在の試行を閉じ、trueの場合は新しい試行を開始します | 実際には必須（空にしないでください）ですが、API参照ではオプションとしてマークされています。 値を指定しないと、BAD\_REQUEST &quot;Invalid i_qp_reset value&quot;が返されます。 |
| i\_qp\_started\_time | エポックタイムスタンプ&#x200B;**秒** | APIリファレンスでオプションとマークされていますが、実際には必須です。 値が指定されていない場合は、BAD_REQUEST &quot;Invalid i_qp_started_time value&quot;が返されます |
| 閉じる | 別の試行を作成せずに現在の試行を閉じる | APIリファレンスでオプションとマークされていますが、実際には必須です。 値が指定されていない場合は、BAD_REQUESTの「無効なi_qp_close値」が返されます。 closeとi_qp_resetの両方がtrueの場合に優先されます |

公開クエリ名`i_qp_reset`、`i_qp_started_time`、および`close`を使用して、3人の学習者コントロールをすべて送信します。 エラーは`i_qp_close`を参照できますが、パブリッシュされたクエリパラメーターは`i_qp_close`ではなく`close`です。 これらのコントロールは、管理者リクエストでは公開されません。

学習者パス`userId`はログインしている学習者である必要があります。それ以外の場合、APIからBAD\_REQUEST 「無効なユーザーID」が返されます。 APIはリソースに対して有効なコース登録も必要とし、登録がない場合は「指定されたloResourceに対する登録が見つかりませんでした」を返します。 試行、ロック、またはコンテンツルールをバイパスする方法として、タイムスタンプを作成したり、偶然にミリ秒を使用したり、resetを呼び出したりしないでください。

### 管理のリセット

管理者リクエストは、loId、loResourceId、およびuserIdのみを公開します。 APIのリファレンスには、管理者のリセットは、コースに対して複数の試行が無効になった場合、またはすべての試行が使い果たされた場合にのみ適用され、学習者に対して追加の試行が1回付与されることが記載されています。 コースを利用する前に、管理者または作成者にコースの試行設定の確認を依頼します。

APIは、次の条件を順番にチェックして返します。

| 条件 | エラー |
| --- | --- |
| ユーザーがコースに登録していない | `FIELD_TYPE_INCORRECT` (`UNENROLLED_COURSE`) |
| モジュールIDとバージョンが、コースの現在のモジュールリストに含まれていない | `FIELD_TYPE_INCORRECT` (`COURSE_MODULE_MISMATCH`) |
| コースの登録が学習プログラムまたは資格認定に属している | `BAD_REQUEST` (`MODULE_RESET_NON_EXCLUSIVE_COURSE`) |

UIで使用できるコースが、必ずしもこのパスを通じてリセットできるとは限りません。 リセットが可能かどうかは、コース、登録、モジュール、アカウントの設定によって異なります。 管理者または作成者にリセットを確認し、目的の学習者に対してオプションを試行するように依頼します。 許可されたワークフローを使用し、ポリシーメッセージを解決してから、もう一度やり直してください。

**応答：**&#x200B;エンドポイントは、JSON:APIデータリソースではなく、HTTP 200を含む学習サービスの未加工の本文を返します。 宣言されたメディアの種類は`application/json;charset=UTF-8`および`application/vnd.api+json;charset=UTF-8`です。未加工の本文は、JSON、エラーメッセージ、または空にすることができます。 本文がテキストとして返されるためだけに、`data`を必要としたり、`text/plain`として分類したりしないでください。 応答本文とステータスを読みます。学習サービスが拒否したリセットは、本文にメッセージが表示されている場合があります。 **エラー：**&#x200B;正しくないユーザー、学習者の制御がない、登録がない、無効なコース/リソースのペアがある、正しくないモジュール/バージョン、未登録のコース、コース以外のターゲット、学習プログラムまたは資格認定コースの制限、範囲、および学習サービスから報告されたエラーのリセット。 ユーザーの不一致など、入力によって発生した障害は、再試行不能なHTTP 400です。

**結果を確認する：** HTTP 200だけでは、試行がリセットされたか、完了が削除されたことが証明されません。 学習者の回答は、変更された進捗状況のレコードではなく、機能メタデータにすることができます。 たとえば、次の本文は`canReset=false`を報告しています。リセットが発生した証拠ではありません。 `attemptsRemaining=-1`の文書化されていない意味を推測しないでください。

```json
{
  "canReset": false,
  "canLaunch": true,
  "attemptsRemaining": -1,
  "statusCode": 0
}
```

管理者のリクエストでは、モジュールと登録の進行状況は変更されませんが、空の本文を含むHTTP 200が返される場合があります。 リクエストの前に登録とモジュールの状態を記録してから、同じ登録を読み取り、後でモジュール/再試行を検査します。 返された場所`state`、`progressPercent`、および`dateCompleted`をモジュールまたは試行状態と比較します。 ステートが変更されていない場合、リセットは確認されません。ステータスのみに基づいて完了を報告したり、リセットを自動的に再生したりしないでください。

**安全性の再試行：**&#x200B;現在の試行と進行状況を、リセット/終了の要求ごとに確認してください（応答が成功または空の場合も含む）。 リセット/クローズ要求を再実行すると、試行シーケンスが変更される可能性があります。 独自のテスト学習者、コース、試行回数の値を使用します。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. 管理者に、登録、利用可能なリセットアクション、学習プログラム/資格認定の参加を確認するように依頼します。
3. 作成者に、モジュールバージョンとリセット/複数回の試行設定を確認するように依頼します。

### 例

#### テスト学習者の答案のリセット

**テスト前：** **学習者**&#x200B;を選択し、承認されたリセットワークフローを承認します。 サインインしたテスト学習者ID、コースID、および目的のコースインスタンスの現在の`learningObjectResource` IDを使用します。 テストの試行が存在し、リセットが許可されていることを作成者に確認します。 `{attemptTimeInSeconds}`を、ミリ秒ではなく1970年1月1日以降の実際のリセット時間（秒単位）に置き換えます。 この例では、`i_qp_reset`に`true`と入力し、`close`に`false`と入力します。

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/moduleResetPost?loId=course:77341&loResourceId=course:77341_81401_3532430_1&i_qp_reset=true&i_qp_started_time={attemptTimeInSeconds}&close=false
Authorization: Bearer <authorized-learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**要求本文：**&#x200B;なし。 API参照の対応するフィールドにパスとクエリの値を入力します。

**結果を確認してください。**&#x200B;同じサインインした学習者の登録について`GET /enrollments/{id}`を読み、学習者プレーヤーでモジュールまたは試行を確認してください。 リクエスト前の記録された状態と結果を比較します。 HTTP 200または`canLaunch=true`はリセットを確立しません。`canReset=false`の応答はリセット完了として提示できません。

#### 管理者としてのモジュールのリセット

**テスト前：** **管理者**&#x200B;を選択し、承認されたリセットワークフローを承認します。 コースとインスタンスに、登録済みのテスト学習者IDと現在のリソースIDを使用します。 管理者と作成者に、コースの登録が学習プログラムや資格認定に含まれていないこと、およびモジュールがリセットするモジュールであることを確認してください。 この例では、学習者の試行フィールドを送信しないでください。

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/moduleResetPost?loId=course:77341&loResourceId=course:77341_81401_3532430_1
Authorization: Bearer <authorized-admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**要求本文：**&#x200B;なし。 API参照の対応するフィールドにパスとクエリの値を入力します。

**結果を確認してください：**&#x200B;管理者の読み取りアクセス権を使用して`GET /users/{id}/enrollments/{enrollmentId}`を読み取り、学習者と登録を正確に把握してください。 モジュール/試行状態と、返された登録の`state`、`progressPercent`、および`dateCompleted`を確認します。 空のHTTP 200本文は、変更されていない進行状況を伴うことができます。 変更が確認されない場合は、リクエストを繰り返す前に、管理者と作成者にリセットの実施要件の確認を依頼します。

## エンドポイント17

**GET /users/{userId}/skillInterest**

明示的に選択された関心の分類について、対象ユーザーのスキルの関心を読みます。 関心とは、学習者がスキルを達成したかどうかではなく、スキルに関心があることを意味します。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 学習者:read | 15 rpm |
| 管理者 | 管理者:read | 未公開 |

### パラメーター

| パラメーター | 場所/種類 | 必須/デフォルト | 利用可能 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `include` | query /文字列 | オプション | 両方 | 各関心に関連するリソース（`skill`や`userSkills`など） |
| `page[offset]` | クエリ/整数 | オプション、`0` | 両方 | ページに表示されるレコードの開始インデックス |
| `page[limit]` | クエリ/整数 | オプション、`10` | 両方 | 1ページあたりに表示されるレコードの最大数です。 API参照の状態は最大10です。`include`を使用しない場合は、最大100を受け入れることができます |
| `sort` | query /文字列 | オプション、`"dateCreated"` | 両方 | 結果に適用される並べ替えの種類です。 許可： `dateCreated`、`-dateCreated` |
| `userId` | パス/文字列 | 必須 | 両方 | スキルの関心事を要求しているユーザーのID |
| `filter.skillInterestTypes` | query /文字列 | 必須 | 両方 | スキルの関心事タイプを選択します。 AdminDefinedとIndustryAlignedがサポートされています。 許可： `ADMIN_DEFINED`、`INDUSTRY_ALIGNED` |

### 必須のタイプおよびロールのルール

その他のフィルターがない要求の場合でも、filter.skillInterestTypesは&#x200B;**必須**&#x200B;です。 厳密な許可された値&#x200B;**ADMIN\_DEFINED**&#x200B;または&#x200B;**INDUSTRY\_ALIGNED**&#x200B;を使用してください。散文ラベルAdminDefined/IndustryAlignedではありません。

学習者は自分の興味に関する情報を読むことができます。管理者はアカウントで許可されているユーザーを読むことができます。 業界に合わせた関心がある場合は、この機能を有効にする必要があります。 一致しない場合、リクエストは`BAD_REQUEST`を`EXTERNAL_SKILLS_UNSUPPORTED` （空のリストではなくエラー）と共に返します。このチェックは、学習者の自己確認の前に実行されます。 リストが空の場合は、選択したタイプの関心事は返されず、学習者が獲得したスキルはありません。

### 含めるおよびページ割り付け

オフセットページングとsort=dateCreated / -dateCreatedが公開されます。 skill、user、およびuserSkillsは関係です。 管理者が定義した関心事については、userSkillsを実際のスキルの進捗状況や達成状況のレコードにリンクさせることができます。すべての関心事に既に1つ含まれているとは限らず、業界に合わせた関心事が正確に同じスキル構造を通じて解決されると想定しないでください。

**成功：** userSkillInterest配列。 **エラー：**&#x200B;必要な関心の種類が見つからないか無効です。サポートされていない機能、別のユーザーを要求している学習者、利用できないユーザー、無効な包含/ページ/並べ替え、ダウンストリームエラー。 このGETによって関心事が追加または削除されることはありません。個別のスキルAPIはこのガイドの対象外です。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. 管理者に、選択したスキルタイプと使用可能なアカウント機能を確認するように依頼します。
3. 達成したスキルの進捗状況が必要な場合は、作成者にスキル/クレジットの割り当てを確認し、userSkillsを読むように依頼します。

### 例

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&page[offset]=0&page[limit]=10&sort=-dateCreated&include=skill,userSkills
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/skillInterests?filter.skillInterestTypes=INDUSTRY_ALIGNED&page[limit]=10
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## エンドポイント18

**GET /users/{userId}/userBadges**

ユーザーの獲得バッジレコードを一覧表示します。 これにより、アカウントバッジカタログや、ロック状態/未獲得のバッジタイルは返されません。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 学習者:read | 21 rpm |
| 管理者 | 管理者:read | 未公開 |

### パラメーター

| パラメーター | 場所/種類 | 必須/デフォルト | 利用可能 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `include` | query /文字列 | オプション | 両方 | 各バッジと共に返す関連リソース（`badge`、`learner`、`model`など） |
| `page[offset]` | クエリ/整数 | オプション、`0` | 学習者 | ページに表示されるレコードの開始インデックス |
| `page[limit]` | クエリ/整数 | オプション、`10` | 両方 | 1ページあたりに表示されるレコードの最大数です。 API参照の状態は最大10です。`include`を使用しない場合は、最大100を受け入れることができます |
| `sort` | query /文字列 | オプション、`"dateAchieved"` | 両方 | 結果に適用される並べ替えの種類です。 許可： `dateAchieved`、`-dateAchieved` |
| `userId` | パス/文字列 | 必須 | 両方 | バッジをリクエストしているユーザーのID |
| `ids` | クエリ/配列 | オプション | 両方 | データがリクエストされているuserBadgesのID。 最大10個のID |
| `page[cursor]` | query /文字列 | オプション | 管理者 | 前のページから返されたカーソル |

### ロール固有のページングと所有権

| コンテキスト | Target | 公開済みの継続 |
| --- | --- | --- |
| 学習者 | 自身のユーザーIDのみ | page\[offset]；この役割のAPI参照にpage\[cursor]がありません |
| 管理者 | 承認済みアカウントターゲット | page\[cursor]；この役割のAPI参照にpage\[offset]がありません |

デフォルトの並べ替え順序はdateAchieved （最も古い順）です。新しい順に並べ替える場合は – dateAchievedを使用します。 idには、バッジ定義IDではなく、最大10個の&#x200B;**userBadgeレコードID**&#x200B;を使用できます。 要求された報奨IDがパスユーザーに属していることを確認するAPIチェック。別のユーザーの報奨IDに合格した学習者は`INCORRECT_FIELD_VALUE`を受け取りますが、管理者の役割はその所有権チェックを適用しません。 IDが指定されている場合、ページングパラメータは適用されません。

include=badgeは、アートワーク/名前に必要な定義を返します。include=modelは、学習LOまたはスキルレベルを返します。include=learnerは、該当するプライバシールールに従ってユーザーデータを要求します。 userBadge IDを分割するのではなく、modelTypeと関係リンケージを読み取ります。 これらは連続番号ではなく、複合文字列です。また、コース/スキルIDを抽出するための公開フィールドリストでもありません。

**成功：**&#x200B;ユーザーバッジの一覧。賞は有効なユーザーの通常の空の結果にできません。 空の審査結果は、ユーザーが存在することを確認しません。ユーザーを解釈する前に、`GET /users/{id}`を使用して対象を確認してください。 **エラー：** USER\_MISMATCH/INCORRECT\_FIELD\_VALUE条件、利用不可のユーザー/審査、無効な含める/ページ/並べ替え、およびサイズ超過のIDバッチ。

**同期に関する注意事項：**&#x200B;スケジュールされた実行の新しい要求シーケンスを開始し、実際の役割の継続スキームを使用して、レコードを追加または更新し、報奨IDによって重複を削除します。 変更するデータセットには、永続的なカーソルチェックポイントや保証されたスキップなし/重複なしプロミスはありません。 assertionUrlはassertion JSONであり、一括画像/PDFのダウンロードではありません。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. 管理者に学習者とバッジの確認を依頼し、作成者に意図するインスタンスまたはスキルレベルの達成設定の確認を依頼します。
3. このエンドポイントのリストに従って、学習者オフセットページングまたは管理者カーソルページングを使用します。

### 例

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges?include=badge,model&page[offset]=0&page[limit]=10&sort=-dateAchieved
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges?include=badge,model&page[limit]=10&sort=-dateAchieved
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## エンドポイント19

**GET /users/{userId}/userBadges/{id}**

1つの獲得userBadgeレコードを読み取ります。 パスIDは、バッジの定義ではなく、ユーザーの審査レコードを識別します。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 学習者:read | 15 rpm |
| 管理者 | 管理者:read | 未公開 |

### パラメーター

| パラメーター | 場所/種類 | 必須/デフォルト | 利用可能 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `include` | query /文字列 | オプション | 両方 | バッジと一緒に返す関連リソース（`badge`、`learner`、`model`など） |
| `userId` | パス/文字列 | 必須 | 両方 | バッジを要求しているユーザーのID |
| `id` | パス/文字列 | 必須 | 両方 | 詳細を要求しているuserBadgeのID |

### 承認と応答

学習者呼び出しは自己専用です。 管理者の呼び出し元は、引き続き対象のアカウント/ユーザーに属するレコードを指定する必要があります。所有権の不一致は、チェックに応じてUSER\_MISMATCHまたはINCORRECT\_FIELD\_VALUEとして報告されます。 includeパラメーターは、バッジ、学習者、およびリンクされたモデル関係パス（有効な場合）をサポートします。

**成功：**&#x200B;選択した含まれるデータを持つ1つのuserBadgeリソース。 modelTypeは、learningObjectとskillLevelを区別します。LOの場合、含まれるモデルのloTypeは、コース、learningProgram、資格認定を区別します。 dateAchieved、expiryDate、およびassertionUrlは、発行者/プロバイダーがサポートする有効性/失効検証プロセスに代わるものではありません。

**プライバシー：** include=badgeだけでは、学習者の名前を取得できません。 承認され、同意された資格情報共有ワークフローに名前が必要な場合は、信頼されたバックエンドで学習者をリクエストし、承認されたディスプレイペイロードのみを表示します。 含まれている学習者オブジェクト全体を公開したり、adminトークンを介して任意の公開ユーザー/審査IDをプロキシさせたりしないでください。 ALM API自体は、公開資格情報ページによって匿名にはなりません。

**エラー：**&#x200B;学習者IDの誤り、記録/ユーザーの不一致、審査の対象外、含めるパスのエラー、アカウント/地域の誤り、スコープの不足。 不明なレコードは通常、保証された404ではなく400を使用します。 assertionUrlを取得すると、アサーションJSONが取得されます。設定されたアートワークは、必ずしも学習者固有のベイクバッジ画像ではありません。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. 審査がターゲットの学習者とアカウントに属していることを管理者に確認します。
3. 予想される賞が授与されなかった場合にのみ、コンテンツの完成について作成者に質問します。

### 例

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1067320_COURSE_3750881_4186917?include=badge,learner,model
Authorization: Bearer <authorized-token-for-this-user-context>
Accept: application/vnd.api+json;charset=UTF-8
```

## エンドポイント20

**GET /users/{userId}/userGroups**

指定したユーザーに関連付けられているグループを一覧表示します。 これは管理者専用のグループメンバーリストの逆方向であり、ユーザーをグループに追加するためのAPIではありません。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 学習者:read | 15 rpm |
| 管理者 | 管理者:read | 未公開 |

### パラメーター

| パラメーター | 場所/種類 | 必須/デフォルト | 利用可能 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `page[offset]` | クエリ/整数 | オプション、`0` | 両方 | ページに表示されるレコードの開始インデックス |
| `page[limit]` | クエリ/整数 | オプション、`10` | 両方 | 1ページあたりに表示されるレコードの最大数です。 「APIリファレンス」には、最大10と記載されています。最大100を受け入れることができます。 |
| `sort` | query /文字列 | オプション、`"name"` | 両方 | 結果に適用される並べ替えの種類です。 許可： `name`、`-name` |
| `filter.announcedGroupsOnly` | クエリ/ブール値 | オプション、`false` | 学習者 | 管理者によってアナウンスされたユーザーグループのみをフィルター処理します。デフォルト値はfalseです。 |
| `userId` | パス/文字列 | 必須 | 両方 | グループが要求されているユーザーのID |

### ロールとフィルターのルール

学習者のリクエストは、現在のパスで自分のユーザーIDに制限されます。 管理者のリクエストは、許可されたアカウント内で処理されます。 filter.announcedGroupsOnlyは&#x200B;**学習者コンテキストのみに公開されています**。デフォルトはfalseです。一般的な管理者グループ選択パラメーターではありませんが、送信した管理者リクエストは拒否されません。

IDソートされたグループメンバーリストとは異なり、オフセットページ割り当てと名前/ -nameソートがここに公開されます。 この操作に対してインクルードパラメータが発行されていません。インクルード値は無視されます。 他のグループ関連のAPIがサポートしているからといって、ユーザーリスト/含む/カーソルのオプションをコピーしないでください。

**成功：**&#x200B;名前、状態、読み取り専用、userCountなどのグループメタデータを含むuserGroupデータ配列が返されました。 読み取り専用がtrueに設定されたグループは編集できません。グループを表示しても、直接メンバーシップの編集は承認されません。 アナウンスされたグループのフィルタリングは、すべてのアカウントグループまたはすべてのカタログオーディエンスと同じではありません。

**依存関係/エラー：**&#x200B;構成されたグループ/アナウンスのターゲット、現在のメンバーシップ/ルールの処理、有効なユーザー、正しい役割/アカウント、無効なページ/並べ替え、または学習者/ユーザーの不一致。 グループメンバーシップの変更には、個別のカタログ/割り当て処理が必要な場合があります。この読み取りは、特定の登録または表示権限を証明するものではありません。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. 管理者UIで、ユーザーの現在のグループメンバーシップと、フィールドベースのメンバーシップルールを確認するように管理者に依頼します。
3. ユーザーグループのメンバーシップや並べ替え/ページングエラーに対しては、作成者のコンテンツを変更する必要はありません。

### 例

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userGroups?page[offset]=0&page[limit]=10&sort=name&filter.announcedGroupsOnly=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userGroups?page[offset]=0&page[limit]=10&sort=name
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## エンドポイント21

**POST/users/{userId}/userModuleGrade**

管理者用の文書を使用して、学習者のモジュールグレードを送信します。 「学習者の成績」の概要には、学習者トークンの送信権限ではなく、成績が書き込まれたユーザーが示されます。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 非対応 | 適用外 |
| 管理者 | 管理者:write | 未公開 |

### パラメーター

| パラメーター | 場所/種類 | 必須/デフォルト | 利用可能 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `userId` | パス/文字列 | 必須 | 管理者 | 権限に従って、モジュールのグレードが送信されるユーザーのID |
| `sourceUserId` | query /文字列 | オプション | 管理者 | ユーザーモジュールグレードを更新するユーザーのオプションのソースユーザーID |
| `sourceUserRole` | query /文字列 | オプション | 管理者 | ユーザーモジュールのグレードを更新するユーザーのオプションのソースユーザーロール。 sourceUserRoleの有効な値は、ADMIN、MANAGER、INSTRUCTOR、MIGRATION、CONFIG\_ROLE、SELFです |

### 必要なJSON:API-styleペイロード

| 場所 | 要件/意味 |
| --- | --- |
| data.type | **userModuleGrade**。グレードモデルを選択する必要があります。 ユーザーまたは他のリソースタイプを使用しないでください |
| relations.learner | 必要なユーザー関係。ターゲットはパスuserIdと一致する必要があります |
| relationships.module | 必須のcourseModuleリレーションシップ。そのリソースファミリの実際のモジュール識別子を使用してください |
| relationships.course | 必須コースの関係。learningObjectではありません |
| relationships.courseInstance | マルチインスタンス登録のユースケースに送信します。 APIは必須とせず、空白の場合は無視します。そのため、APIを省略しても、すべてのアカウントに安全なデフォルトは設定されません |
| attributes | 対象のアップデートのフラグ、スコア、デュレーション、および対応するタイムスタンプを評価します。 数値はJSON番号全体である必要があります |
| sourceUserId / sourceUserRoleクエリペア | オプションです。1つのみを指定すると拒否されます。 サポートされている承認済みソース属性のみを使用してください。偽装バイパスではありません |

この例では、各関係の`data`配列に1つのレコードを送信します。 単一のリレーションシップオブジェクトは、これらの単一レコードのリンクに対しても受け付けられます。リストが送信されると、最初のアイテムのみが使用され、空のリストは`MISSING_PARAM`を返します。 リクエストごとに1人の学習者、コースおよびモジュールを送信します。複数のエントリを追加しても、一括で成績が更新されることはありません。

`data.type=userModuleGrade`を使用して、必要な学習者、コース、およびモジュールの関係を含めます。 複数インスタンス登録用のコースインスタンスを追加します。 これはモジュールグレードのリクエストであり、ユーザープロファイルの更新ではありません。

### 部分更新ではありません

保存するすべての勾配値を含めます。 `started`を省略した場合、`completed`および`success`のフラグは`false`になり、`highestScore`を含むスコアの省略された値は0になります。 `duration`および日付フィールドは、省略された場合は空のままです。 意図した結果をすべて準備し、処理された登録または採点を後で確認します。

スコア、開始/完了/成功フラグ、`dateStarted`、`dateCompleted`および`dateSuccess`を、学習者が意図した結果と一致させるようにしてください。 値を変換する前に、採点ワークフローに必要な期間単位を確認します。 日付フィールドにはISO 8601文字列を使用します。学習者のリセットでは、代わりにエポック秒を使用します。

**読み取り – 書き込み期間の警告：**&#x200B;登録または読み取り成績によって返される期間は、`621.09`のように小数にすることができます。 `userModuleGrade` POSTには整数期間が必要です。 この本文にGET値を直接貼り付けないでください。 リクエストを送信する前に、同意された期間の単位と統合の丸めポリシーを使用して、JSON番号の全体に変換します。 `621`などの数値整数はフィールドの型要件を満たしています。`621.09`および引用文字列`"621"`は満たしていません。 小数の値は、HTTP 400 `source.info`/`duration`の「フィールドの種類が正しくありません」を返す場合があります。 整数型の正確性だけでは、モジュール、インスタンス、またはグレードの適格性は確立されません。

### 検証、副作用、および反応

学習者の関係は必須です。パスと一致し、有効なアカウントユーザーを指定する必要があります。 ユーザーがパスと異なる本文内の学習者は、HTTP 400を返します（`ERROR_INTERNAL`、「学習者IDがURLのIDと一致しません」）。 何かが書き込まれる前に；それは戻すことができないので、要求を修正してください。 コンテンツ/モジュール/インスタンスの有効性、登録状態、完了ルール、クイズ/成績表の動作、ダウンストリームの達成処理は、実際の結果に影響を与える可能性があります。 成績の提出に成功しても、すべてのコース/バッジ/スキル/通知の副作用が、すべての読み取りで既に確認できるとは限りません。

**Success:**&#x200B;この応答は、APIが認識しない属性を含め、送信されたデータを、学習者、コース、コースインスタンス、およびモジュールIDから構築された識別子と共にエコーします。 この識別子は保存された等級IDではないため、1つとして保存しないでください。 結果の登録または採点を処理後にお読みになり、最終的な学習成果および関連する成果を確認してください。

**エラー：**&#x200B;関係なし、パス/学習者の不一致、無効な学習者、ソース属性のペア解除、無効なタイプ/コンテンツ/インスタンス、間違ったスコープ、および評価の検証エラー。 厳密に一度だけ/重複を防止する保証は確立されません。あいまいなタイムアウトの後、学習者の処理済み登録または成績レコードを読み取ってから、進捗状況を変更する書き込みを再送信します。

### リクエストエラーの解決

1. 期間&#x200B;**（所有者：デベロッパー）の**「フィールドの種類が正しくありません」: `data.attributes.duration`を検査します。 読み取り整数からコピーされた場合は、合意された単位と丸めポリシーを使用して、小数値を応答に変換します。 引用符で囲まれた文字列ではなく、JSON番号全体を送信し、再試行する前に本文を確認します。 管理者または作成者の設定を変更しても、無効なJSONフィールドタイプは修正されません。
2. **その他の要求エラー** （所有者：開発者、権限の統合管理者）: [エラーのトラブルシューティング](#troubleshoot-errors)を実行し、エンドポイントの権限、リレーションシップIDを確認し、目的のグレード値を入力します。
3. **登録チェック** （所有者：管理者）：学習者が選択したコースインスタンスを確認します。
4. **コンテンツチェック** （所有者：作成者）:モジュールのバージョン、完了要件、適用される合格/成績表の設定を確認します。

### 例

#### テストモジュールの成績の提出

**テスト前：** **管理者**&#x200B;を選択し、`admin:write`で承認してください。 パスと`relationships.learner`で同じ学習者IDを使用します。 コース、モジュール、コースインスタンスのIDは、同じ登録モジュールに対して、アカウントから返されたとおりに使用します（APIでは指定されたとおりにIDが渡されるので、例のIDはプレースホルダーにすぎません）。 作成者にモジュールの確認を依頼し、管理者に登録の確認を依頼します。 `learningObject`または`loResourceId`をこれらのリレーションシップに貼り付けないでください。 サンプルフラグ、スコア、デュレーション、UTCタイムスタンプを、テスト試行の値に置き換えます。 `duration`の整数を使用します。GET応答から小数部分の期間を直接コピーしないでください。 この例では、成功の試みを記録しています。

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/userModuleGrade
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**サンプル要求本文(JSON)**

```json
{
  "data": {
    "type": "userModuleGrade",
    "attributes": {
      "score": 100,
      "minScore": 10,
      "maxScore": 100,
      "started": true,
      "completed": true,
      "success": true,
      "duration": 10,
      "dateCompleted": "2025-06-10T11:02:07.000Z",
      "dateSuccess": "2025-06-10T11:02:07.000Z",
      "dateStarted": "2025-06-10T11:02:07.000Z",
      "highestScore": 100
    },
    "relationships": {
      "learner": {
        "data": [
          {
            "id": "48213",
            "type": "user"
          }
        ]
      },
      "module": {
        "data": [
          {
            "id": "3334461_3532430",
            "type": "courseModule"
          }
        ]
      },
      "course": {
        "data": [
          {
            "id": "3334461",
            "type": "course"
          }
        ]
      },
      "courseInstance": {
        "data": [
          {
            "id": "3516053",
            "type": "courseInstance"
          }
        ]
      }
    }
  }
}
```

**結果を確認してください。**&#x200B;学習者の登録または成績レポートを確認して、結果を確認してください。 応答だけでは、すべての進行状況と完了の詳細が更新されたことを確認することはできません。

## エンドポイント22

**GET /users/{userId}/userNotifications**

ログインユーザーの通知を読みます。 学習者と管理者の両方のリクエストでは、呼び出し元のユーザーIDを使用する必要があります。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 学習者:read | 27 rpm |
| 管理者 | 管理者:read | 未公開 |

### パラメーター

| パラメーター | 場所/種類 | 必須/デフォルト | 利用可能 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `page[cursor]` | query /文字列 | オプション | 両方 | 前のページから返されたカーソル |
| `page[limit]` | クエリ/整数 | オプション、`10` | 両方 | 1ページあたりに表示されるレコードの最大数です。 最大10。このエンドポイントには10を使用してください |
| `read` | クエリ/ブール値 | オプション | 両方 | すべての読み取り通知に対してtrueを選択し、すべての未読の通知に対してfalseを選択します。 |
| `announcementsOnly` | クエリ/ブール値 | オプション、`false` | 両方 | アナウンスのみを取得する場合は、[true]を選択します。 |
| `userId` | パス/文字列 | 必須 | 両方 | 通知を要求するユーザーのID。ログインしている必要があります |
| `language` | query /文字列 | オプション、`"en_US"` | 両方 | 指定された言語で通知を取得します。 en\_US, de\_DE, fr\_FR, es\_ES, zh\_CN, it\_IT, pt\_BRおよびja\_JPは、それぞれ米国英語、ドイツ語、フランス語、スペイン語、簡体字中国語、イタリア語、ポルトガル語および日本語を表します。 |
| `userSelectedChannels` | クエリ/配列 | オプション | 両方 | リストから1つまたは複数の通知チャネルを選択します。 許可： `jobAid::adminEnrollment`、`certification::adminEnrollment`、`certification::autoEnrollment`、`certification::completed`、`certification::badgeIssued`、`certification::completionReminder`、`certification::expired`、`certification::recurrenceEnrollment`、`certification::republished`、`certification::learnerCertificationApprovalRequestApproved`、`certification::learnerCertificationApprovalRequestDenied`、`certification::deadlineMissed`、`course::adminEnrollment`、`course::autoEnrollment`、`course::badgeIssued`、`course::l1FeedbackPrompt`、`course::deadlineMissed`、`course::completed`、`course::completionReminder`、`course::sessionReminder`、`course::republished`、`course::courseOpenForEnrollment`、`course::learnerEnrollmentRequestApproved`、`course::learnerEnrollmentRequestDenied`、`course::waitListCleared`、`course::learnerNominationRequest`、`learningProgram::adminEnrollment`、 `learningProgram::autoEnrollment`, `learningProgram::badgeIssued`, `learningProgram::republished`, `learningProgram::deadlineMissed`, `learningProgram::completionReminder`, `learningProgram::completed`, `learningProgram::l1Feedback`, `competency::assigned`, `competency::badgeIssued`, `competency::achieved`, `manager::added`, `admin::added`, `author::added`, `integrationAdmin::added`, `social::commentedOnPost`, `social::curationRequest`, `social::commentedOnComment`, `social::postLive`, `social::postRejected`, `social::reportAbuse`, `social::addedAsModerator`, `social::postUploadFailed`, `social::userTaggedOnPostCommentReply`, `announcement::received` |

### セルフオンリーアクセスとフィルターの動作

- 管理者トークンは、このパスを介して別のユーザーの通知を読み取る権限がありません。userIdの等価性チェックにより、管理者トークンを含むUSER\_MISMATCH(HTTP 400)が返されます。
- read=trueは読み取り通知をフィルタします。read=falseは未読の通知をフィルタします。 読み取りを省略することは、明示的にどちらのサブセットを選択するのとも異なります。
- announcementsOnlyの既定値はfalseです。 trueの場合、アナウンス通知（announcement::receivedチャンネル）のみが返され、送信したuserSelectedChannels値も有効である必要がありますが、結果を絞り込むことはありません。
- userSelectedChannelsは、パラメータテーブルで再生される完全な許可された値を受け入れます。 空のリストまたは省略されたリストは、組み込みのデフォルトのチャネルのセットを選択します。これは、すべての履歴通知カテゴリの確約ではありません。
- 言語の既定値&#x200B;**en\_US**。 en\_US, de\_DE, fr\_FR, es\_ES, zh\_CN, it\_IT, pt\_BR, ja\_JPのような文書化されたロケール値を使用してください。サポートされていない値は英語に戻されます。 これは、レンダリングされた通知コンテンツに影響を与えますが、承認境界には影響しません。

### ページ割り付けと対応に関する注意事項

カーソルページングが公開されます。 カーソルは整数の位置です。 数値でないカーソルはゼロにリセットされるため、正しくない形式のカーソルは正しく失敗せずに最初のページを繰り返し、負の数値はHTTP 400で拒否されます。 返されたページがいっぱいになった場合にのみ次のカーソルが発行されるので、最後のページ全体の後に空のページを続けることができます。 ソートパラメーターがないので、最新の最初の順序を想定しないでください。 返された継続に従い、ローカルで検証し、繰り返しを検出し、timestamp/change-streamトークンとして再利用しないでください。

**成功：** userNotificationリスト。 このGETは、通知の送信、読み取りマーク、アクションの確認、すべてのユーザーの受信トレイのエクスポートは行いません。 ここに含めるパラメーターは公開されていません。

メッセージには、modelIds/modelTypes/modelNamesを参照するインデックス付きのプレースホルダを含めることができます。 対応関係を保持し、レンダリングされたすべてのコンテンツをエスケープします。 アトリビュートテーブルのチャンネル記述が上の許可リストよりも短くなっています。許可リストを使用してください。

**一般的な問題：**&#x200B;パスユーザーがサインインユーザーではないか、チャネルまたはページの値が無効であるか、または通知サービスが要求されたデータを返すことができません。 まず、ユーザーとフィルターを確認してください。 通知には、有効になっているイベントとチャネルが反映されます。登録レコードまたは達成レコードを学習履歴レポートに使用します。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. イベントオーディエンスの確認を管理者に依頼します。ログインしたユーザーの通知のみを使用します。
3. コースのリマインダーについては、管理者または作成者にインスタンスの通知アラートの確認を依頼してください。

### 例

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userNotifications?read=false&announcementsOnly=false&language=en_US&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userNotifications?announcementsOnly=true&language=fr_FR&page[limit]=10
Authorization: Bearer <token-whose-current-user-is-48213>
Accept: application/vnd.api+json;charset=UTF-8
```

## エンドポイント23

**GET /users/{userId}/userSkills**

ターゲットユーザーのスキル進捗状況/達成度レコードを表示します。 これは、すべてのアカウントスキル定義のリストではなく、スキルの関心事とは同じではありません。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 学習者:read | 20 rpm |
| 管理者 | 管理者:read | 未公開 |

### パラメーター

| パラメーター | 場所/種類 | 必須/デフォルト | 利用可能 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `include` | query /文字列 | オプション | 両方 | 各レコードで返される関連リソース（`skill`、`skillLevel`、`learnerBadge`など） |
| `page[offset]` | クエリ/整数 | オプション、`0` | 両方 | ページに表示されるレコードの開始インデックス |
| `page[limit]` | クエリ/整数 | オプション、`10` | 両方 | 1ページあたりに表示されるレコードの最大数です。 API参照の状態は最大10です。`include`を使用しない場合は、最大100を受け入れることができます |
| `restrictPageLimitIncludes` | クエリ/ブール値 | オプション、`false` | 両方 | 予約済み 効果はありません。設定しないでおきます |
| `sort` | query /文字列 | オプション、`"dateAchieved"` | 両方 | 結果に適用される並べ替えの種類です。 許可： `dateAchieved`、`-dateAchieved` |
| `userId` | パス/文字列 | 必須 | 両方 | スキルを要求しているユーザーのID |
| `ids` | クエリ/配列 | オプション | 両方 | データが要求されているユーザースキルID。 最大10個のID |

### 認証とID

学習者は、自分のユーザーIDのみをリクエストできます。 管理者読み取りは、引き続きアカウント内で操作できます。 idには、通常のスキル定義IDではなく、最大10個の&#x200B;**userSkillレコードID**&#x200B;が含まれています。ターゲットユーザーに属していないIDは`INCORRECT_FIELD_VALUE`で拒否されます（「一部のIDはユーザーに属していません。」）。

オフセットページ番号が公開されます。 既定の並べ替え方法はdateAchievedです。最新の達成済みレコードを先に並べ替えるには、-dateAchievedを使用します。 達成日がNullまたは不在の場合もあります。 10を移植可能に使用し、フォールバックを10に設定してPAGE\_LIMIT\_OVER\_MAXを処理します。 回答はキャッシュされるので、少し前に行った変更がすぐに反映されない場合があります。

### 読み取りスキルの進行状況

skill、skillLevel、user、learnerBadge、およびlearningObjectは、公開された関係です。 userSkillはlearnerBadgeを介して獲得したバッジに接続できます。バッジの定義の詳細は、サポートされている場合、その特典関係を通じて取得できます。 `pointsEarned`は、スキルの取得単位です。 一般的なゲーミフィケーションポイントの残高ではなく、達成日が存在しなくても、リクエストが自動的に失敗するわけではありません。

選択した含まれるリソースを含む&#x200B;**Success:** userSkill配列。 **エラー：**&#x200B;学習者/ユーザーの不一致、審査/ユーザースキルID所有権の不一致、サイズ超過のID、無効な含める/並べ替え/ページ、利用できないアカウントユーザーまたはスキルレコード、および読み込みエラー。

これらのレコードを読んでも、単位が付与されたり、熟達度レベルが設定されたりすることはありません。 このGET以外でサポートされている学習・スキルワークフローを使用して、達成された成果を変えてください。読み取りフィールドリストからPOST・PATCHペイロードを作成しないでください。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. スキルと学習者のレコードを確認するように管理者に依頼します。
3. 作成者に、スキルレベル/クレジットの割り当てと、関連する学習が完了したことを確認します。

### 例

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userSkills?include=skill,skillLevel,learnerBadge&page[offset]=0&page[limit]=10&sort=-dateAchieved
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userSkills?page[offset]=0&page[limit]=10&sort=dateAchieved
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## エンドポイント24

**GET /users/{userId}/userSkills/{id}**

ターゲットユーザーの1つのuserSkillレコードを読み取ります。 IDは、スキル定義のIDではなく、userSkillsリストによって返される学習者固有のスキルレコード識別子です。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 学習者:read | 15 rpm |
| 管理者 | 管理者:read | 未公開 |

### パラメーター

| パラメーター | 場所/種類 | 必須/デフォルト | 利用可能 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `include` | query /文字列 | オプション | 両方 | レコードと共に返す関連リソース（`skill`、`skillLevel`、`learnerBadge`など） |
| `userId` | パス/文字列 | 必須 | 両方 | スキルレコードを要求しているユーザーのID |
| `id` | パス/文字列 | 必須 | 両方 | 詳細を要求しているuserSkillのID |

### IDと応答

APIは、userSkill IDがパスユーザーに属していることを確認し、学習者のコンテキストの場合、パスユーザーが呼び出し元であることを確認します。 管理者トークンは、レコード/ユーザーの一貫性を放棄しません。 IDは不透明な文字列として扱います。ユーザーIDやスキルIDを結合して作成しないでください。

**成功：** userSkillリソースに加えて、要求されたスキル/skillLevel/learnerBadgeデータ（利用可能な場合）。 dateAchieved、pointsEarned、および関係は、記録を表します。ユニバーサルな「エキスパート」しきい値やゲーミフィケーションウォレットの残高ではありません。

**エラー：**&#x200B;ユーザー/パス/レコードの不一致、無効または利用不可のレコード、無効なインクルード、間違ったアカウント/役割、および読み込みエラー。 シンボリックUSER\_MISMATCHとINCORRECT\_FIELD\_VALUEは、両方とも異なるチェックで表示されます；単純なエラー応答構造を想定するのではなく、実際のエラーフィールドを解析します。

以下の図解のプレースホルダーの代わりに、エンドポイント23によって返されたレコードIDを使用します。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. ユーザーのスキルIDがターゲット学習者に属していることを管理者に確認します。
3. 期待される実績が見つからない場合は、作成者に連絡して、関連するスキル/クレジット構成を確認してください。

### 例

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userSkills/<user-skill-id>?include=skill,skillLevel,learnerBadge
Authorization: Bearer <authorized-token-for-this-user-context>
Accept: application/vnd.api+json;charset=UTF-8
```

## エンドポイント25

**POST/users/externalGamificationPoint**

管理者が作成した手書き文書に、外部システムで獲得したゲーミフィケーションポイントを、特定の学習者のALMアカウントに追加します。 これは加算イベントワークフローであり、ポイント合計の一般的な設定者ではありません。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 非対応 | 適用外 |
| 管理者 | 管理者:write | 未公開 |

### パラメーター

パスまたはクエリパラメーターがありません。以下のJSON本文を送信してください。

### フラットなJSONペイロードと制限

| プロパティ | 要件/検証 |
| --- | --- |
| userId | ターゲットアカウントの学習者IDを表す文字列。 APIはユーザーの存在をチェックしないので、最初にユーザーAPIでIDを確認してください |
| eventTime | 必須：実際の外部学習イベントのISO 8601タイムスタンプ。 解析できない値は拒否されません。ポイントは1970-01-01に記録されます。 有効な値は秒単位で切り捨てられます |
| 点 | 1 ～ 100000の整数 |
| source | 必須の文字列です。最大&#x200B;**128文字**&#x200B;です。 値が指定されていない場合は、「ソースで使用できる文字数は最大128文字です」という結果が返され、空の文字列でも構いません |

参照文には「3つの必須属性」と記載されていますが、4つを記載しています。 **すべての4**&#x200B;を指定してください。 このペイロードには、JSON:APIデータラッパーおよび公開されたイベントごとの外部ID/重複防止キーのプロパティがありません。

有効なISO 8601 `eventTime`、`points`のJSON整数、`userId`と`source`の文字列値、および`source`を128文字以内で送信してください。 投稿する前に、アプリケーションでこれらを検証してください。 APIは誤った`eventTime`を拒否しないため、ポイントは自動的に1970-01-01に記録されます。文字列以外の`userId`または`source`、または`points`の値の欠落があると、クリアメッセージではなく、一般的なサーバーエラーが発生します。

### 設定、重複、結果のチェック

ゲーミフィケーションの有効化、内部/外部学習者の設定、範囲/機密性、意図する報酬統合によって、アカウントのプレゼンテーション/資格が決まります。 ポイントが付与されても、バッジの発行、コースの完了、スキルへの関心の追加、学習者の登録は行われません。 エンドポイントを使用して、すべてのネイティブゲーミフィケーションタスク規則をエミュレートしないでください。

イベントキーがALMによってネイティブに重複除外されているふりをすることなく、独自の安定した外部イベント識別子と永続的な処理ログを維持します。 リクエストを再生すると、ポイントが重複する可能性があります。 タイムスタンプとソースは、文書化された重複防止キーではありません。 投稿後のタイムアウトは不明なトランザクション結果であり、ポイントが適用されていない証拠ではありません。

**成功：** APIは空の本文を返します。参照には200が含まれています。 ユーザー/ポイントのリソースや返されたトランザクションIDを要求しない。 サポートされている報酬ワークフローに従って結果を確認するために、関連する承認済みの合計/レポートを読みます。 **エラー：**&#x200B;間違ったロールです。1から100000の外部を指しています。ソースが見つからないか長すぎます。文字列以外の`userId`または`source`、値が見つかりません。`points`およびアカウントポリシーのエラーです。 サーバー診断が一般的な場合でも、無効な入力はローカルで防止する必要があります。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. 管理者に、ゲーミフィケーション/設定と、学習者の外部イベント/報酬レコードを確認するように依頼します。
3. 作成者のコンテンツを変更する必要はありません。 イベント本文を修正し、再送信する前に以前の受賞歴を確認してください。

### 例

#### テスト学習イベントからのポイントの追加

**テスト前：** **管理者**&#x200B;を選択し、`admin:write`で承認してください。 学習者IDと`eventTime`を、テスト学習者と実際のイベント時間(UTC)に置き換えます。 `points`を1から100000までの整数で送信し、最大128文字の`source`を使用します。 管理者に、目的のゲーミフィケーションの設定を確認するように依頼します。

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/externalGamificationPoint
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**サンプル要求本文(JSON)**

```json
{
  "userId": "48213",
  "eventTime": "2026-11-20T08:00:00.000Z",
  "points": 10,
  "source": "External Training Portal"
}
```

**結果を確認してください：**&#x200B;成功した応答は空にすることができます。 イベントを再送信する前にポイントが適用されたことを確認します。

## エンドポイント26

**POST/アバター**

ログインした学習者のアバターを、URLで指定した画像に置き換えます。 この操作は、トークンを所有する学習者に対して実行されます。 パスにユーザーIDがありません。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 学習者:write | 20 rpm |
| 管理者 | 非対応 | 適用外 |

### パラメーター

パスまたはクエリパラメーターがありません。以下のJSON本文を送信してください。

### リクエストの本文

| プロパティ | タイプ | 要件 |
| --- | --- | --- |
| `imageUrl` | string | 必須。 新しいアバター画像のURL。 APIリファレンスでは、これをS3 URLとして記述しています |

単一の属性`imageUrl`を持つフラットなJSONオブジェクトを送信します。 JSON:API `data`ラッパーがありません。 空でない`imageUrl`を持たない本文は、HTTP 400、タイトル`Bad request. Check url, params and headers`、およびメッセージ`Missing attribute imageUrl in the request body`で拒否されます。

### 結果

**成功：**&#x200B;学習者の`user`リソースを使用したHTTP 200 （`data.type`は`user`です）。 応答で`data.attributes.avatarUrl`を読み取り、`GET /user`でプロファイルをもう一度読み取って、保存されているアバターを確認します。 この操作には`include`パラメーターがありません。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. 本文が空でない`imageUrl`を持つJSONオブジェクトであり、画像URLがサービスで読み取り可能なURLであることを確認してください。
3. 不足している`imageUrl`を修復する管理者または作成者の設定がありません。要求を修正してください。 応答がHTTP 401の場合は、統合管理者に`learner:write`権限を確認するように依頼してください。

### 例

**テスト前：** **学習者**&#x200B;を選択し、`learner:write`で承認してください。 制御するストレージのイメージURLを使用して、サンプルURLを置き換えます。

```http
POST https://learningmanager.adobe.com/primeapi/v2/avatar
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**サンプル要求本文(JSON)**

```json
{
  "imageUrl": "https://example-bucket.s3.amazonaws.com/avatars/jordan-lee.png"
}
```

**応答の省略形**

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee",
      "avatarUrl": "https://example.com/avatars/48213.png"
    }
  }
}
```

**結果を確認してください：** `data.attributes.avatarUrl`を確認し、`GET /user`に電話してください。 応答の`avatarUrl`値は、Learning Managerから返されるURLです。送信した`imageUrl`と等しくなくてもかまいません。

## エンドポイント27

**DELETE/アバター**

ログインした学習者のアバターを削除します。 この操作は、トークンを所有する学習者に対して実行されます。 パスにユーザーIDがありません。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 学習者:write | 15 rpm |
| 管理者 | 非対応 | 適用外 |

### パラメーター

パス、クエリ、または本文パラメーターがありません。

### 結果

**成功：**&#x200B;学習者の`user`リソースを使用したHTTP 200 （`data.type`は`user`です）。 サービスがアバターURLをクリアします。 後で`GET /user`を読み取り、`avatarUrl`が空であることを確認してから、インターフェイスを更新してください。 ユーザーが見つからない場合、要求はメッセージ`User doesn't exist`を含むHTTP 400を返します。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. 死体を送ってはいけない。 トークンが、削除するアバターを持つ学習者に属し、`learner:write`であることを確認してください。
3. この操作を変更する管理者または作成者の設定はありません。 管理者トークンは、このパスを介して別の学習者のアバターを削除することはできません。

### 例

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/avatar
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**結果を確認してください：** `GET /user`を呼び出し、`data.attributes.avatarUrl`が空であることを確認してください。

## エンドポイント28

**GET /users/{id}/calendar**

学習者のカレンダーにスケジュールされたセッションを一覧表示します。 月、四半期、年と月、または現在の月を選択します。 既定では、応答には各コースの最初のセッションのみが含まれます。すべてのセッションを受信するには`filter.allSessions=true`を設定してください。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 学習者:read | 12 rpm |
| 管理者 | 非対応 | 適用外 |

### パラメーター

| パラメーター | 場所/種類 | 必須/デフォルト | 利用可能 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `id` | パス/文字列 | 必須 | 学習者 | 学習者のユーザーID。 `GET /user`にサインインした学習者のIDを使用する |
| `include` | query /文字列 | オプション | 学習者 | 各セッションで返される関連リソース。 リレーションシップ： `course`、`containerLO`、`instructors`、`room` |
| `month` | クエリ/整数 | オプション | 学習者 | 1から12までのリストの月 |
| `year` | クエリ/整数 | オプション | 学習者 | リストする年。 `month`が必要です。 期間は現在の月から最長2年後に開始できます |
| `quarter` | クエリ/整数 | オプション | 学習者 | 1から4までの四半期を表示します。 四半期は、管理者がアカウントに対して設定した財務開始日に従います。 `month`と結合しない |
| `currentMonthOnly` | クエリ/ブール値 | オプション、`false` | 学習者 | `true`は現在の月のみを表示します。 `month`、`year`または`quarter`と結合しないでください |
| `filter.allSessions` | クエリ/ブール値 | オプション、`false` | 学習者 | `true`はすべてのセッションを返します。 `false`は、各コースの最初のセッションのみを返します |
| `filter.catalogIds` | クエリ/配列 | オプション | 学習者 | コンマで区切られたカタログID。 学習者が表示できるカタログ内のコースにリストを制限できます。 リストにアカウントのデフォルトカタログが含まれる場合、フィルターは無視されます |

### ウィンドウ・ルールと検証

- `year`を含まない`month`では、現在の月が現在の月(UTC)以降の場合は現在の年が使用され、月が現在の月より前の場合は次の年が使用されます。
- `month`を含まない`year`は、メッセージ`Month must be provided when year is specified.`を含むHTTP 400を返します
- 現在の月から2年以上が経過したウィンドウは、メッセージ`Requested date exceeds maximum allowed queryable duration. Maximum allowed is 2 years from current month.`を含むHTTP 400を返します
- `month`、`year`、または`quarter`を含む`currentMonthOnly=true`は、メッセージ`currMonthOnly parameter cannot be used with month, year, or quarter parameters.`を含むHTTP 400を返します
- `quarter`と共に`month`を指定すると、メッセージ`Both quarter and month field can not be set.`と共にHTTP 400が返されます

これらの検証エラーでは、タイトル`Bad request. Check url, params and headers`が使用され、`source.info`にメッセージが含まれています。

### 結果

**成功：** `userCalendar`個のリソースの一覧です。`dateStart`で並べ替えられ、最も古いセッションから順に並べ替えられます。 フィールドについては、[カレンダーセッション(`userCalendar`)](#calendar-session-usercalendar)を参照してください。 エントリ`id`は不透明な値です。セッション、コース、または登録IDとして使用しないでください。 `courseType`、`sessionName`、`dateStart`および`dateEnd`を表示するために読み取ります。 `enrolled`と`enrolledToCourseInstance`を使用すると、学習者自身のインスタンスのセッションと、同じコースの別のインスタンスのセッションを区別できます。

- マネージャーによりノミネートされた登録を使用するコースのセッションは、学習者が登録されているインスタンスに対してのみ表示されます。
- 空の`data`配列は、学習者にセッションがないことを証明するものではありません。 カレンダーの読み取りに失敗すると、空のリストが返される場合があります。また、ウィンドウ`filter.catalogIds`と学習者の登録でも、結果を絞り込むことができます。
- リストにはページングパラメーターがありません。 他のレコードを要求する代わりに、ウィンドウを絞り込みます。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. ウィンドウパラメータを上記のルールと比較し、一度に1つのウィンドウを送信します。 管理者に依頼して、学習者の登録とカタログへのアクセス、および四半期に対するアカウントの財務開始日を確認します。
3. ウィンドウを修正するために作成者のコンテンツを変更する必要はありません。 コースのセッションを作成者と確認するのは、学習者が自分の登録でセッションが欠落していると思われる場合だけにしてください。

### 例

**テスト前：** **学習者**&#x200B;を選択し、`learner:read`で承認してください。 ユーザーIDをログインした学習者のIDに置き換えます。

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/calendar?month=11&year=2026&filter.allSessions=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/calendar?quarter=4&include=course
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/calendar?currentMonthOnly=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**応答の省略形**

```json
{
  "data": [
    {
      "id": "userCalendar_48213_90011",
      "type": "userCalendar",
      "attributes": {
        "courseName": "Workplace Safety Essentials",
        "courseInstanceName": "November Cohort",
        "courseType": "F2F",
        "sessionName": "Day 1: Equipment Safety",
        "dateStart": "2026-11-18T09:00:00.000Z",
        "dateEnd": "2026-11-18T12:00:00.000Z",
        "enrolled": true,
        "enrolledToCourseInstance": true,
        "location": "Room 4B",
        "month": 11,
        "quarter": 4
      },
      "relationships": {
        "course": {
          "data": {
            "id": "course:77341",
            "type": "learningObject"
          }
        }
      }
    }
  ]
}
```

**結果を確認してください：**&#x200B;各セッションの`data[].attributes`を読み取ってください。 `included`の`type`と`id`の両方に一致する`include=course`を要求した場合にのみ`course`リンケージを解決します。

## エンドポイント29

**GET /users/userNotifications/{id}**

1つの通知をIDで読み取ります。 このボタンを使用して、通知リストで見つかった通知（エンドポイント22）を開きます。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 学習者:read | 15 rpm |
| 管理者 | 非対応 | 適用外 |

### パラメーター

| パラメーター | 場所/種類 | 必須/デフォルト | 利用可能 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `id` | パス/文字列 | 必須 | 学習者 | `GET /users/{userId}/userNotifications`から返された通知ID |
| `language` | query /文字列 | オプション、`"en_US"` | 学習者 | 通知メッセージの言語。 許可： `en_US`、`de_DE`、`fr_FR`、`es_ES`、`zh_CN`、`it_IT`、`pt_BR`、`ja_JP` |

### 動作と結果

パスにユーザーIDがありません： `/users/userNotifications/{id}`。 サインインした学習者自身の通知リストにあるIDを使用します。

**成功：** HTTP 200、1つの`userNotification`リソース。 フィールドについては、[ユーザー通知(`userNotification`)](#user-notification-usernotification)を参照してください。 メッセージでは、リストと同じ`#idX`、`#typeX`および`#nameX`変数が使用されます。`modelIds`、`modelTypes`および`modelNames`は属性であり、リレーションシップではありません。 このGETは、通知を読み取り済みとしてマークせず、`include`パラメーターがありません。 不明なIDは、コード`OBJECT_DOESNT_EXIST`と`source.info`のIDを含むHTTP 400を返します。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. リスト応答から通知IDをコピーします。ユーザーIDをパスに追加しないでください。
3. 予期した通知が存在しない場合は、管理者にイベントオーディエンスの確認を依頼してください。 作成者のコンテンツを変更する必要はありません。

### 例

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/userNotifications/5403117?language=en_US
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**応答の省略形**

```json
{
  "data": {
    "id": "5403117",
    "type": "userNotification",
    "attributes": {
      "actionTaken": false,
      "channel": "course::adminEnrollment",
      "dateCreated": "2026-11-18T08:00:00.000Z",
      "message": "You have been enrolled in #name0.",
      "modelIds": ["course:77341"],
      "modelNames": ["Workplace Safety Essentials"],
      "modelTypes": ["learningObject"],
      "read": false
    }
  }
}
```

## エンドポイント30

**PATCH /users/{userId}/userNotifications/{id}**

通知の読み取り状態を1つ設定し、通知が要求したアクションを学習者が実行したかどうかを記録します。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 学習者:write | 60 rpm |
| 管理者 | 非対応 | 適用外 |

### パラメーター

| パラメーター | 場所/種類 | 必須/デフォルト | 利用可能 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `userId` | パス/文字列 | 必須 | 学習者 | ログインした学習者のユーザーID |
| `id` | パス/文字列 | 必須 | 学習者 | 通知リストによって返される通知ID |
| body | body / JSON:API-styleオブジェクト | 必須 | 学習者 | 以下に説明する`userNotification`本文 |

### リクエストの本文

| プロパティ | 要件/検証 |
| --- | --- |
| `data.id` | 通知ID |
| `data.type` | `userNotification` |
| `data.attributes.read` | 必須のブール値です。 `read`のない本文はHTTP 400で拒否されます |
| `data.attributes.actionTaken` | オプションのブール値。 学習者がアクションを実行した`true`レコード |
| `data.attributes.announcement` | 無視されます。 この操作でアナウンスデータを変更することは避けてください |

`read`と、必要な場合は`actionTaken`のみを送信します。 読み取りが返すその他の通知属性は編集ではありません。

### 結果とエラー

**成功：**&#x200B;空の本文のHTTP 204 （API参照リスト200）。 JSON本文を解析せず、通知（エンドポイント29）を再度読み取って、新しい状態を確認します。

**エラー：**&#x200B;サインインした学習者ではない`userId`は、タイトル`Unauthorized Access`とメッセージ`Logged in user is not same as requested user!`を含むHTTP 401を返します。 不明な通知IDは、コード`OBJECT_DOESNT_EXIST`でHTTP 400を返します。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. サインインした学習者のIDを`GET /user`を使用して確認し、パスで使用します。 管理者トークンを使用しても、別の学習者の通知は変更されません。
3. `data.attributes.read`を含む本文で`Content-Type: application/vnd.api+json;charset=UTF-8`を送信します。 この操作を変更する管理者または作成者の設定はありません。

### 例

**テスト前：** **学習者**&#x200B;を選択し、`learner:write`で承認してください。 独自の通知リストの通知IDを使用します。

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/48213/userNotifications/5403117
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**サンプル要求本文(JSON)**

```json
{
  "data": {
    "id": "5403117",
    "type": "userNotification",
    "attributes": {
      "read": true,
      "actionTaken": false
    }
  }
}
```

**結果を確認してください：**&#x200B;応答が空です。 `GET /users/userNotifications/5403117`を読み取り、`read`と`actionTaken`を確認します。

## エンドポイント31

**PUT/users/{userId}/userNotificationsMarkRead**

1回のリクエストで複数の通知を読み取るようにマークします。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 学習者:write | 5 rpm |
| 管理者 | 非対応 | 適用外 |

### パラメーター

| パラメーター | 場所/種類 | 必須/デフォルト | 利用可能 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `userId` | パス/文字列 | 必須 | 学習者 | ログインした学習者のユーザーID。 別のユーザーのIDは`USER_MISMATCH`を返します(HTTP 400) |
| body | body / JSON配列 | 必須 | 学習者 | 開封済みに設定する通知ID |

### リクエストの本文

通知ID文字列のJSON配列を送信します。 この操作は`data`オブジェクトを使用しません。また、このガイドの他の書き込み操作とは異なるコンテンツタイプを使用します：

```http
Content-Type: application/json;charset=UTF-8
```

このリファレンスには、通知操作の中で最も低いレートである5 rpmがリストされているため、各IDに1つのリクエストを送信するのではなく、1つのリクエストでIDのバッチをマークします。 アプリケーションが学習者自身の通知リストから読み取ったIDを送信します。

### 結果とエラー

**成功：**&#x200B;空の本文のHTTP 204 （API参照リスト200）。 JSON本文を解析しないでください。 `read=false`で通知の一覧を読み、未読の通知を確認してください。

**エラー：**&#x200B;サインインした学習者ではない`userId`は、タイトル`User mismatch`のHTTP 400を返します。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. 本文がプレーンJSON配列であり、`Content-Type`がJSON:APIメディア型ではなく`application/json;charset=UTF-8`であることを確認してください。
3. この操作を変更する管理者または作成者の設定はありません。 `GET /user`を使用して、サインインした学習者のIDを確認します。

### 例

**テスト前：** **学習者**&#x200B;を選択し、`learner:write`で承認してください。 IDを独自のリストにある通知IDに置き換えます。

```http
PUT https://learningmanager.adobe.com/primeapi/v2/users/48213/userNotificationsMarkRead
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/json;charset=UTF-8
```

**サンプル要求本文(JSON)**

```json
["5403117", "5403118"]
```

**結果を確認してください：**&#x200B;応答が空です。 `read=false`の通知を一覧表示し、IDが返されていないことを確認します。

## エンドポイント32

**GET /userSettings**

ログインした学習者の設定を読みます。 この操作は、次の1つの設定グループを返します： do-not-disturb (DND)電子メール設定。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 学習者:read | 15 rpm |
| 管理者 | 非対応 | 適用外 |

### パラメーター

パス、クエリ、または本文パラメーターがありません。 この操作により、ログインした学習者が解決されます。

### 結果

**成功：** HTTP 200、1つの`userSetting`リソース。 フィールドについては、[ユーザー設定(`userSetting`)](#user-setting-usersetting)を参照してください。 `data.id` （学習者のユーザーIDの後に`_setting`）と`data.attributes.dndSetting`を読み取ります。 各DND値はブール値です。`true`はこの種類の電子メールをブロックします。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. トークンが`learner:read`を持つ学習者トークンであることを確認してください。 管理者トークンは、このパスを介して学習者の設定を読み取ることはできません。
3. この操作を変更する管理者または作成者の設定はありません。

### 例

```http
GET https://learningmanager.adobe.com/primeapi/v2/userSettings
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**応答の省略形**

```json
{
  "data": {
    "id": "48213_setting",
    "type": "userSetting",
    "attributes": {
      "type": "dnd",
      "dndSetting": {
        "blockDirectEmail": false,
        "blockDirectReportsEmail": false,
        "blockEscalationEmailToMgr": false,
        "blockSkipLevelReportsEmail": false
      }
    }
  }
}
```

## 端点33

**PATCH/userSettings**

ログインした学習者のDND(Do-Not-Disturb)電子メール設定を変更します。 更新は部分的です。送信した設定のみが変更されます。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 学習者:write | 15 rpm |
| 管理者 | 非対応 | 適用外 |

### パラメーター

パスまたはクエリパラメーターがありません。下にJSON:API-style本文を送信してください。

### リクエストの本文

| プロパティ | 要件/検証 |
| --- | --- |
| `data.id` | 必須。 `GET /userSettings`が返す`id`は、サインインした学習者のユーザーIDの後に`_setting`が続きます。 `id`が見つからない場合は、タイトル`Data object missing`とメッセージ`userSetting id not found`を含むHTTP 400が返されます。 別のユーザーの`id`が`USER_MISMATCH`を返します |
| `data.type` | `userSetting` |
| `data.attributes.type` | `dnd` |
| `data.attributes.dndSetting` | 必須オブジェクト。 `blockDirectEmail`、`blockDirectReportsEmail`、`blockEscalationEmailToMgr`および`blockSkipLevelReportsEmail`の1つ以上をブール値として送信します。 送信した値のみが変更されます |

サポートされているDND値を持たない本文は、HTTP 400、タイトル`Bad request. Check url, params and headers`、およびメッセージ`Either some of the DND settings are not allowed or request payload not provided`で拒否されます。

### 結果

**成功：** HTTP 200、更新された`userSetting`リソース。 `data.attributes.dndSetting`を読み取って、値を確認してください。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. `GET /userSettings`を読み取り、その`data.id`を本文にコピーします。 ブール値を文字列ではなく、`true`または`false`として送信します。
3. この操作を変更する管理者または作成者の設定はありません。 管理者トークンでは、このパスを介して学習者の設定を変更することはできません。

### 例

**テスト前：** **学習者**&#x200B;を選択し、`learner:write`で承認してください。 独自の`GET /userSettings`応答の`id`を使用します。

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/userSettings
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**サンプル要求本文(JSON)**

```json
{
  "data": {
    "id": "48213_setting",
    "type": "userSetting",
    "attributes": {
      "type": "dnd",
      "dndSetting": {
        "blockDirectEmail": true
      }
    }
  }
}
```

**結果を確認してください：**&#x200B;応答を読み取るか、`GET /userSettings`を呼び出し、`blockDirectEmail`が`true`であること、および他の値が変更されていないことを確認してください。

## エンドポイント34

**GET /loResourceGrades/{id}**

ログインした学習者について、モジュールレベルの結果(登録内の1つの学習目標リソース（モジュール）の学習時間、合格ステータス、進行状況、スコア)を1つ読み上げます。

| コンテキスト | 権限 | 広告レート |
| --- | --- | --- |
| 学習者 | 学習者:read | 15 rpm |
| 管理者 | 非対応 | 適用外 |

### パラメーター

| パラメーター | 場所/種類 | 必須/デフォルト | 利用可能 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `id` | パス/文字列 | 必須 | 学習者 | `learningObjectResourceGrade` IDです。 `GET /enrollments/{id}?include=loResourceGrades`の`data.relationships.loResourceGrades.data[]`から読み取ることができます（「学習目標」ガイドの学習者の登録操作）。 返されたIDをそのまま使用する |

### 動作と結果

**成功：** HTTP 200、1つの`learningObjectResourceGrade`リソース。 フィールドの[リソースグレード(`learningObjectResourceGrade`)](#resource-grade-learningobjectresourcegrade)を参照し、`relationships.loResource`に従ってモジュールを特定してください。 他のIDから成績IDを構築したり、モジュールを見つけるためにIDを分割したりしないでください。 別のユーザーに属する成績は、タイトル`User mismatch`とメッセージ`Requested grade for another user!`を含むHTTP 400を返します。 この操作には`include`パラメーターがありません。これは読み取りです。エンドポイント21の管理者グレード書き込みは別の操作です。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. `include=loResourceGrades`を使用して学習者の登録をもう一度読み取り、同じ学習者トークンから成績IDをコピーします。
3. 目的のインスタンスへの学習者の登録を確認するように管理者に依頼します。 作成者は、予定されているモジュールの成績が登録にない場合にのみ、モジュールを確認するように依頼します。

### 例

**テスト前：** **学習者**&#x200B;を選択し、`learner:read`で承認してください。 プレースホルダーを、学習者自身の登録で返された成績IDに置き換えます。

```http
GET https://learningmanager.adobe.com/primeapi/v2/loResourceGrades/<grade-id-from-enrollment>
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**応答の省略形**

```json
{
  "data": {
    "id": "<grade-id-from-enrollment>",
    "type": "learningObjectResourceGrade",
    "attributes": {
      "completed": true,
      "dateCompleted": "2026-11-20T10:15:00.000Z",
      "dateStarted": "2026-11-18T09:05:00.000Z",
      "duration": 2700,
      "hasPassed": true,
      "highestScore": 90,
      "maxScore": 100,
      "progressPercent": 100,
      "score": 90
    }
  }
}
```

## エラーのトラブルシューティング

リクエストで返された応答ステータスとエラー情報を確認します。 エラーの詳細は、`code`、`title`、`source.info`、または`meta`に表示される場合があります。すべての応答に同じフィールドが含まれているわけではありません。 メッセージを次の手順に一致させます。

リクエスト検証エラーは通常HTTP 400を使用し、API役割チェックはHTTP 401を使用します。 サービス障害は、HTTP 503を含むその他のステータスを返すことがあります。5xxごとにゲートウェイのみの応答として分類しないでください。 実際のHTTPステータスと使用可能なエラーフィールドをInspectします。

**重要：**&#x200B;再試行する前に、特定できる検証エラーを修正してください。 一般的なHTTP 400は、それ自体が原因を特定するものではありません。そのようなすべての障害が永続的なものであると仮定するのではなく、メッセージとターゲットの設定を検査します。 前の結果をチェックせずに、ポイント、勾配、リセット、または登録の変更を繰り返さないでください。

### アクセストークンまたはサインインの問題(`UNAUTHORIZED_ACCESS`、HTTP 401)

1. 要求に`Authorization: Bearer <access-token>`が含まれていること、およびトークンが正しい地域アカウントに属していることを確認してください。 サポートされているOAuthフローで期限切れのトークンを更新します。
2. 付与された権限がエンドポイントが必要とするロールと一致しないトークンも、HTTP 401で拒否されます。 **統合管理者**&#x200B;に依頼して&#x200B;**アプリケーション**&#x200B;を開き、アプリケーションを選択して、学習者または管理者の権限を確認してください。 **管理者**&#x200B;に連絡して、アプリケーションを承認するユーザーが必要な役割とアクティブなアカウントを持っていることを確認してください。
3. トークンを使用して`GET /user`を呼び出し、元の要求を繰り返す前にサインインしたユーザーを確認します。 作成者は、トークンの問題を解決するためにコースコンテンツを変更する必要はありません。

### アプリケーションはこの操作を使用できません（HTTP 401またはHTTP 403）

1. エンドポイント権限テーブルを確認します。 URLでユーザーIDを変更しても、学習者トークンが管理者トークンにはなりません。
2. **統合管理者**&#x200B;に依頼して、**アプリケーション**&#x200B;でのアプリケーションのアクセス許可を確認してください。 **管理者**&#x200B;に依頼して、**ユーザー**&#x200B;で意図するユーザーの役割と、この統合に対して承認されたアクセス権を確認してください。
3. そのロールでサポートされている操作を使用します。 エンドポイントの制限を回避するためだけに、より広範な学習者アクセスを許可しないでください。

### レコードが利用できません(`OBJECT_DOESNT_EXIST`、HTTP 400)

1. 地域のホストとアカウントを確認し、許可されたリスト応答からIDをコピーします。 完全なIDと正しいリソースタイプを使用します。 存在しないレコードまたは非表示のレコードは、404ではなくHTTP 400を返します。
2. **管理者**&#x200B;に、ユーザーまたは項目がアカウントに存在し、学習者が意図したアクセス権を持っていることを確認するように依頼します。
3. **作成者**&#x200B;に、コンテンツが公開されていること、および目的のインスタンスが利用可能であることを確認します。 レコードが意図的に削除された場合、レコードが廃止された場合、またはその学習者と共有されていない場合は、同じIDを再試行するのではなく、適切な使用可能なレコードを使用します。

### ユーザーとレコードが一致しません（`USER_MISMATCH`、`INCORRECT_FIELD_VALUE`、または所有権メッセージ）

1. 現在の呼び出し元を識別するには`GET /user`を使用します。 学習者のみのセルフアクセスの場合は、そのユーザーIDを使用します。 管理者リクエストの場合、登録、バッジ、またはスキルレコードがURLのユーザーに属していることを確認します。
2. **管理者**&#x200B;に依頼して、目的の学習者（**ユーザー**）と、必要に応じて学習者の登録または達成を確認します。 レコードIDを作成するのではなく、適切なユーザー固有の読み取りAPIからレコードIDをコピーします。
3. ユーザー/レコードのペアを修正して、再試行してください。 通知エンドポイントの場合、管理者トークンを使用しても、現在の呼び出し元のIDを使用します。作成者またはUIの役割を変更しても、エンドポイントの制限は削除できません。

### 必要な情報がありません（`DATA_OBJECT_MISSING`、`FILED_MISSING`、`MISSING_PARAM`、またはパラメーターがありません）

1. リクエストとエンドポイントの例を比較します。 必要なパス/クエリ値と正しいボディ構造を指定します。 一部の書き込みは`data`オブジェクトを使用します。ポイントトランザクションはフラットJSONオブジェクトを使用します。
2. ユーザーフィールドがない場合は、**管理者**&#x200B;に連絡して、そのアカウントに必要なプロファイルとアクティブフィールドの情報を確認してください。 コースまたはインスタンスの情報が不足している場合は、**作成者**&#x200B;または&#x200B;**管理者**&#x200B;に連絡して、目的のコンテンツとインスタンスを確認してください。
3. 訂正した要求を送信します。 パラメーターまたは本文フィールドが省略されているだけの問題の場合、UI設定の変更は必要ありません。

### 値またはデータ型が受け入れられません（`FIELD_TYPE_INCORRECT`、`INCORRECT_FIELD_VALUE`、またはHTTP 400）

1. エンドポイントテーブルのフィールド名、大文字・小文字、許可される値、およびJSON型を確認します。 数値を数値として、ブール値を`true`または`false`として、IDを文字列として送信します。
2. 値がアカウント設定から取得されている場合は、**管理者**&#x200B;にフィールド名と許可された選択を確認するように依頼してください。 コース、モジュール、スキル、またはインスタンスを指している場合は、**作成者**&#x200B;に対して、項目が意図したとおりに設定されていることを確認してください。
3. 適切な読み取りAPIを介して新しいIDを取得し、リクエストが修正されたら再試行します。 関連のないアカウント設定を変更して、無効な値を渡さないでください。

### 関連情報のパスが利用できません(`MODEL_PATH_DOESNT_EXIST`)

1. `include`を削除し、基本呼び出しが成功したことを確認します。 エンドポイントとロールが`include`をサポートしていることを確認してください。
2. 応答関係とSwagger API参照のモデルを使用して、一度に1つの関係を追加します。 リレーションシップ名のみを使用してください。`data`、`included`、属性名、またはIDは使用できません。
3. パスは有効ですが、関連する値が空の場合は、**作成者**&#x200B;に連絡して、該当するスキル、バッジ、インスタンス、またはコンテンツの関連付けを確認してください。 **管理者**&#x200B;に連絡して、アクセスを確認してください。 構成の変更によって、サポートされていないリレーションシップ名を有効にすることはできません。

### インクルードパスが長すぎます(`TOO_LONG_MODEL_PATH`)

1. カンマで区切られた各インクルードパス内のドットで区切られた関係名をカウントします。 各パスは7つのセグメント内に収めてください。
2. 長いリクエストを、より小さいincludeおよび個別にサポートされるdetail呼び出しに分割します。 同じアカウントとユーザー権限を維持する。
3. パスの長さに対して、管理者UIや作成者UIを変更する必要はありません。 短いリクエストでも関連アイテムを取得できない場合は、アクセスを個別に確認します。

### 指定されたIDが多すぎます（`BAD_REQUEST`;メッセージ：一度に渡すことができるIDの最大数は10です）

1. 重複を含め、送信されたIDをカウントします。 各リクエストを最大10個のIDにし、エンドポイントに必要な正確なリスト形式を使用します。
2. カンマで区切られたクエリリストから空のエントリ、角かっこ、引用符を削除します。 実際のJSON配列は、リクエスト本文が想定する場所にのみ保持してください。
3. 大きなルックアップをバッチに分割します。 管理者や作成者の設定なしでは、この要求の制限は増加しません。

### 要求されたページサイズが大きすぎます(`PAGE_LIMIT_OVER_MAX`)

1. `page[limit]=10`を設定して再試行してください。 `include`の要求は、1ページあたり10レコードに制限されています。
2. 後続のページを読み取る際に、同じロール、フィルター、サポートされている継続の値を維持します。 `include`を含まない大きなページを使用する前に、Swagger APIの参照を確認してください。
3. 管理者や作成者がコンテンツの設定を変更する必要はありません。

### 選択したフィールドが認識されません（`INCORRECT_FIELD_KEY`または`INCORRECT_FIELD_VALUE`）

1. `fields[resourceType]`とSwagger APIの参照で選択したフィールド名を確認してください。 属性は`attributes`から読み取られます。これは自動的には`include`リレーションシップではありません。
2. カスタムユーザーフィールドを使用している場合は、**管理者**&#x200B;に対して、正確な名前と許可された値を確認するように依頼します。 移動されたコンテンツが見つからない場合は、**作成者**&#x200B;にコースや学習プログラムの言語を確認するよう依頼してください。
3. 選択範囲を修正するか削除して、標準応答を確認してください。 スペルミスやリソースタイプのエラーは、学習者の権限を変更するのではなく、リクエストで修正する必要があります。

### 選択した並べ替え順序はサポートされていません（`INCORRECT_SORT_FIELD`または`SORT_FIELD_NOT_SUPPORTED`）

1. エンドポイントおよびロールに対して、リストされたソート値のいずれかを使用します。 すべてのソートで先頭のマイナス記号がサポートされていると見なさないでください。
2. **管理者**&#x200B;に学習者の登録を確認するよう依頼し、**作成者**&#x200B;に対して必要なデータが見つからない場合にのみ関連するインスタンスの日付を確認するよう依頼します。エンドポイントに一覧表示されていない並べ替えは、UIの変更によって有効にできません。
3. サポートされている別の並べ替えを選択します。 コースの期限を変更しても、そのエンドポイントまたは役割で利用できない並べ替えは有効になりません。 `/users`およびグループメンバーリストでは、アカウントで従来の名前の並べ替えが有効になっていない限り、`name`の並べ替えは拒否されます。

### フィルターを組み合わせることはできません（`INCORRECT_FILTER`、`FILED_UNEXPECTED`、または`BAD_REQUEST`）

1. 基本的な呼び出しから開始し、フィルターを1つずつ追加します。 ID、ゲーミフィケーション、スキルの関心事のタイプについては、エンドポイントルールに従います。
2. **管理者**&#x200B;に、ユーザーグループやゲーミフィケーション設定など、フィルターで使用されるアカウント値を確認するように依頼してください。
3. 互換性のない選択には個別の要求を使用します。 UI設定では、サポートされていないフィルターの組み合わせを有効にすることはできません。

### リクエスト本文、メソッド、またはヘッダーが正しくありません（HTTP 400、その他のHTTPステータスも発生する可能性があります）。

HTTP 400では、`Method Not Supported`、`Unsupported Media Types`、`Missing Parameter`、または`Invalid format supplied for attributes/body, please check your input payload`を使用できます。 返されたタイトルと情報に従ってリクエストを修正します。

1. HTTPメソッド、URL、`Accept`ヘッダー、およびエンドポイントの要求例を確認してください。 JSON本文の場合は、必要なコンテンツタイプと有効なJSONを使用します。
2. クエリパラメーターをJSON本文に移動したり、フラットボディ操作に`data`ラッパーを追加したりしないでください。 必要な関係タイプとパス/本文IDを確認します。
3. 作成者や管理者のコンテンツを変更する必要はありません。 メソッド、ヘッダー、または本文を書き換える場合にのみ、**統合管理者**&#x200B;にプロキシまたはミドルウェアの確認を依頼してください。

### リクエストが制限されています(HTTP 429)

1. 要求を一時停止し、返されたら`Retry-After`に従います。 エンドポイント制限が1分または1時間のどちらであるかを確認します。
2. **統合管理者**&#x200B;に、同じアカウントを使用している並列ジョブ、繰り返しポーリング、およびその他のアプリケーションを確認するように依頼します。 並列要求を減らし、サポートされる制限内でページングまたはバッチを使用します。
3. 制限遅延で再試行してください。 作成者は学習コンテンツを変更する必要はありません。 結果が不確かな書き込みの場合は、結果を確認してから再度送信してください。

### 要求を完了できませんでした（`ERROR_OTHER`、`ERROR_INTERNAL`、`CREATION_FAILED`、またはHTTP 5xx）

1. 応答ステータス、エラーメッセージ、および要求IDを記録します。 診断を共有する前に、トークン、シークレット、署名済みURL、個人データを削除します。
2. タイムアウト後のHTTP 5xx応答または不明な結果に対して、ユーザー、登録、成績、リセット、ポイントの変更が既に有効になっているかどうかを確認してから、同じ操作を繰り返してください。 一般的なエラー名を持つHTTP 400は、それ自体では原因を特定しません。 再試行する前に、既知の検証エラーを修正してください。 例えば、不明なユーザーを削除する場合（「ユーザーが見つかりませんでした。」） および学習者がパスユーザーと異なるモジュールグレードのリクエストを返します。 変更せずに再試行するのではなく、要求を修正します。
3. メッセージでコンテンツの問題が特定されたら、**管理者**&#x200B;にターゲットレコードを確認するように依頼し、**作成者**&#x200B;に関連するコンテンツを確認するように依頼します。 問題が解決しない場合は、墨消しされたリクエストと回答をAdobe Learning Managerサポートにお問い合わせください。

### ユーザーが既に存在するか、必要なプロファイル値が無効です(`ERROR_GENERIC`)

1. 電子メール、`userUniqueId`、および必須のカスタムフィールドを確認してください。 同じメッセージ「電子メールIDまたはUUIDが既に存在するか、アクティブなフィールドに無効な文字が含まれています。」には、重複する電子メール、重複する一意のID、アクティブなフィールドに無効な文字が含まれています。 既存のユーザー情報をバイパスするためだけに、別のスペルで作成を再試行しないでください。
2. **管理者**&#x200B;に、**ユーザー/社内**&#x200B;と&#x200B;**ユーザー/社外**&#x200B;を検索し、一致するプロファイルを確認して、正しいアクティブフィールド値を確認するように依頼します。 人事、ディレクトリ、CSV、またはコネクターオーナーがプロファイルを管理する際に、そのオーナーと調整します。
3. 必要に応じて、既存のユーザーとサポートされているアップデートを使用します。 作成者はコースコンテンツを変更する必要はありません。 タイムアウト後、別の作成要求を送信する前に、ユーザーが作成されたかどうかを確認します。

### プロファイルの更新が拒否されたか、変更が表示されません

1. `data.id`をURLユーザーIDと一致させ、呼び出し元でサポートされているフィールドのみを送信します。 学習者は、プロファイルに返されたすべてのフィールドではなく、サポートされている環境設定を更新できます。管理者PATCHは、異なるフィールドセットを変更します（「エンドポイント8」を参照）。
2. **管理者**&#x200B;に依頼して、ユーザーの&#x200B;**プロファイルの編集**&#x200B;表示を開き、意図した値、現在のアカウントの状態、必須のアクティブなフィールド、それらの詳細を所有しているシステムを確認してください。 PATCHによってユーザーの状態が変わることはありません。本文の`state`値は無視されます。
3. 処理後にプロファイルを再度読み取ります。 アップストリーム統合によって以前の値が復元される場合は、データ所有権の競合を解決してください。 ユーザープロファイルフィールドまたは権限エラーの場合、作成者の変更は不要です。

### 登録要求がブロックされています

1. ターゲットユーザーを確認し、`loId`を完了し、一致する`loInstanceId`を取得します。 これらのユーザー登録操作には、管理者アクセスが必要です。作成には、JSON本文ではなく、クエリパラメーターを使用します。
2. **管理者**&#x200B;に、対象のコースまたは学習プログラムインスタンスに対する学習者の登録を確認し、回答に示されている座席、期限、承認、またはアカウント制限を確認するように依頼します。
3. **作成者**&#x200B;に、パブリケーション、インスタンス構成、登録の種類、および前提条件を確認するように依頼してください。 目的の設定が確認された後、サポートされているワークフローを使用して再試行してください。 UI設定を変更すると、作業計画書の登録解除とコース以外の登録PATCHが有効になりません。

### コースのアクセス日の更新に失敗する

1. URLと本文に同じ登録IDを使用します。 `attributes.lastAccessDate`を`2038-01-19T03:14:07.000Z`以降の有効なISO 8601タイムスタンプとして指定してください。
2. **管理者**&#x200B;に、学習者のコース登録と、意図するコンテンツアクセス終了日を確認するように依頼します。 これは、最後に表示されたタイムスタンプでも、一般的な完了更新でもありません。
3. リクエストに含まれている日付またはターゲットを修正し、登録を確認します。 作成者は、誤った形式の日付やサポートされていない学習目標タイプを修正するために、コースコンテンツを変更する必要はありません。

### モジュールリセットが拒否されました

1. コースとその現在の`loResourceId`を使用します。 学習者の要求で、発信者自身のID （それ以外の場合は`BAD_REQUEST` 「無効なユーザーID」）を使用し、`i_qp_reset`、`i_qp_started_time`、および`close`を指定します。 管理者のリクエストの場合、エラー名`UNENROLLED_COURSE`、`COURSE_MODULE_MISMATCH`および`MODULE_RESET_NON_EXCLUSIVE_COURSE`は、登録が見つからない、コースの現在のモジュール一覧に含まれていないモジュール、および学習プログラムまたは資格認定に属するコースを指しています。
2. **管理者**&#x200B;に、学習者が登録されていること、選択したモジュールがそのコースインスタンスに属していること、その登録でリセットアクションが使用できることを確認します。 コースが学習プログラムまたは資格認定の一部であるか、また複数回の試行が無効になっているか疲れているかを確認します。
3. **作成者**&#x200B;に、モジュールのバージョンと、関連するリセット/試行の設定を確認するように依頼します。 完了またはメンバーシップを変更して、リセット制限をバイパスしないでください。 不確かなリセット要求を繰り返す前に、現在の試行を確認し、ステータスだけでなく、応答の本文を読み取ります。

### モジュールのグレードが拒否されたか、または進行状況が正しくありません

1. パス学習者を`learner`関係と一致させ、正しい`course`と`module`を使用し、複数インスタンスの登録の場合は`courseInstance`のIDを使用してください。 目的の等級フラグとスコアを完全に指定します。 本文内の学習者が、ユーザーのパスと異なる場合は、何も書き込まれる前にHTTP 400 (`ERROR_INTERNAL`)が返されます。再試行するのではなく、修正してください。
2. 選択したインスタンスへの学習者の登録を&#x200B;**管理者**&#x200B;に確認してもらいます。 **作成者**&#x200B;に、モジュールのバージョン、完了要件、合格条件、および該当する場合は成績表の設定を確認するように依頼します。
3. 再試行する前に、処理済みの成績または登録を読み取ってください。 回答の識別子は保存された成績IDではありません。コース、スキル、バッジ、通知のすべてが既に更新されているわけではありません。 ソースアトリビューションを使用する場合は、両方のサポートされているソースパラメーターを一緒に指定します。

### ゲーミフィケーションポイントが拒否、見つからない、または複製されている

1. 外部ポイントの場合、`userId`、有効なISOタイムスタンプ(`eventTime`)、整数 `points`が1から100000、最大128文字の`source`を含むフラットJSONを送信してください。 APIが1970-01-01の解析できない値を拒否するのではなく、記録するので、`eventTime`を自分で確認してください。 引き換えを行うには、承認済みの`pointsToBeRedeemed`の値を必要なフラットな本文に送信します。
2. **管理者**&#x200B;に、**ゲーミフィケーション機能**&#x200B;やスコープ、意図する内部または外部の学習者の機密性設定など、**ゲーミフィケーション/設定**&#x200B;を確認するように依頼します。 学習者のALMポイントを外部報酬レコードと比較します。
3. 再送信する前に、以前の審査または引き換えが既に適用されているかどうかを確認してください。 重複を防ぐために、独自のイベント/引き換えのリファレンスを保持してください。 作成者は、ポイント要求の形式や報酬の承認を修正するために、学習コンテンツを変更する必要はありません。

### スキルの関心事または獲得したスキルが欠落している

1. 関心がある場合は`filter.skillInterestTypes=ADMIN_DEFINED`または`INDUSTRY_ALIGNED`を使用し、学習者のリクエストがある場合は発信者自身のIDを使用します。 達成度や進捗状況が必要な場合は、`userSkills`を個別にお読みください。
2. **管理者**&#x200B;に依頼して、アカウントのスキル定義と、学習者が業界に合わせたスキルを利用できるかどうかを確認してください（利用できない場合、リクエストは`EXTERNAL_SKILLS_UNSUPPORTED`を返します）。 獲得したスキルについて、**作成者**&#x200B;に、完了したコンテンツに割り当てられているスキルレベルと単位を確認するように依頼します。
3. 学習結果を確認した後、正しい内容を繰り返します。 興味を持った人だけが単位を授与したり、スキルレベルを達成したことを証明したりすることはありません。

### 通知がないか、間違ったユーザーのリクエストが失敗する

1. `GET /user`を使用して、管理者トークンを含む同じユーザーIDの通知を要求します。 `read`、`announcementsOnly`、`language`、および選択したチャネルを確認します。
2. **管理者**&#x200B;に依頼して、イベントに関連する通知またはアナウンスの対象ユーザーを確認してください。 コースのリマインダーのタイミングについては、**管理者**&#x200B;または&#x200B;**作成者**&#x200B;に、目的のコースインスタンスに関する&#x200B;**通知アラート**&#x200B;を確認するように依頼してください。
3. 返されたカーソルを使用して、繰り返されたページをチェックします。 UIの役割を変更しても、このエンドポイントで別のユーザーの受信トレイを読み取ることはできず、通知の一覧を表示しても読み取りまたは送信をマークしません。

### 学習者のセルフサービス要求が拒否された（アバター、カレンダー、通知の更新、設定またはリソースの成績）

1. 体の操作を確認します。 アバターのアップロードは、`imageUrl`を持つフラットJSONオブジェクトを取得します。 通知の更新は、`attributes.read`のJSON:API-style本文を受け取ります。 Mark-readは、`Content-Type: application/json;charset=UTF-8`を持つプレーンJSON配列を受け取ります。 設定の更新は、`<userId>_setting`の形式で`data.id`を取得し、少なくとも1つのブール値を持つ`dndSetting`オブジェクトを取得します。
2. ログインした学習者のIDを使用します。 別のユーザーが通知の更新に`Unauthorized Access`を返し、マーク読み取り、設定の更新、およびリソースの評価に`USER_MISMATCH`を返します。 管理者トークンは、これらの操作では受け入れられません。
3. 予定表の場合は、1つのウィンドウを送信し、そのルールに従ってください： `year`は`month`を必要とし、`currentMonthOnly`は`month`、`year`または`quarter`と組み合わせられず、`month`は`quarter`と組み合わせられません。 **管理者**&#x200B;に、学習者の登録、カタログアクセス、および財務の開始日を確認するように依頼します。 リクエスト形式のエラーの場合、作成者の変更は必要ありません。

### 応答の例

HTTPステータスと応答の詳細を使用して、適切なトラブルシューティング手順を選択します。 次の例は、エラー応答を示しています。 空の正常な応答は、JSONとして解析する必要はありません。

```json
{
  "status": "BAD_REQUEST",
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {"info": "48213"}
}
```

## 重要な使用上の注意

1. ユーザー操作には異なる権限があります。 一部の操作は管理者専用で、一部の学習者の操作は発信者自身の情報に制限されています。 アプリケーションの権限を選択する前に、各エンドポイントを確認してください。
2. **管理者は無制限のデータの上書きではありません。** 通知は管理者:readでもセルフ専用です。レコード/ユーザーの所有権チェックは、登録、スキル、およびバッジに引き続き適用されます。
3. **リセット操作で一覧表示された読み取りスコープは、リセットを安全にしません。** 変更によって分類し、明示的に許可されたワークフローを使用します。
4. **読み取りモデルは書き込み許可リストではありません。** 返された任意のユーザーフィールドを編集して、学習者プロファイルのPATCHを構築することはできません。
5. **現在のユーザーとターゲットユーザーの問題。** /userにパスターゲットがありません。 /users/{id}は、可視性チェックを使用した明示的にターゲット指定された読み取りです。
6. **内部/外部の人口は交換できません。** 社外学習者を表示できるのは、登録プロファイルで制限される場合があります。POST/ユーザーは内部のみ作成します。
7. **ユーザー検出は意図的に空の成功を返す可能性があります。** アカウントのゲーミフィケーション/ソーシャルの可視性と設定ルールにより、有効な認証とは無関係に学習者のリストを制限できます。
8. **ピアユーザーフィールドが墨消しされます。** APIリファレンスの共有フィールドリストでは、学習者が別のユーザーの電子メール、一意のID、役割、アクティブ/カスタムフィールド、プロファイル、ロケール/タイムゾーン、最終ログイン日、またはマネージャーにアクセスできることを保証していません。 勘定関係は墨消しされません。
9. **アクティブなフィールドはアカウント構成です。** フィールドの名前/値、編集可能性、必要な識別子、およびアップストリームの所有権は異なります。1つのアカウントのペイロードが、別のアカウントのフィールドリストではありません。
10. **PATCHはステータスを変更しません。2つのロールは異なるフィールドを編集します。** `state`値は無視されます。 管理PATCHは学習者PATCHのスーパーセットではなく、条件付き非同期フィールド処理は、アトミックな部分更新を想定するのではなく、読み取り戻しの理由となります。
11. **5つのユーザー登録パスはすべて管理者のみです。** セルフユーザーIDでは、学習者エンドポイントに変換されません。
12. **登録の作成には、クエリパラメーターが使用されます。** 異なるAPIからコピーされたJSON本文は、無視することも、バインドに失敗することもできます。
13. **登録PATCHはコースのlastAccessDateのみです。** このフィールドはコンテンツアクセスの終了日であり、最後のアクティビティ、進捗状況、スコア、完了ステータスではありません。
14. **作業計画書の登録操作が対称ではありません。** 一般的な登録パスで安定または作成可能であっても、作業計画書の登録解除がサポートされるわけではありません。
15. **複数のインスタンスには明示的なIDが必要です。** プライマリLO登録は、完全なマルチインスタンス履歴ではありません。 モジュールグレードのアトリビューションには、マルチインスタンス登録にcourseInstanceが必要です。 管理者操作では、追加の登録に`allowMultiEnrollment=true`が必要です。また、独自の登録IDがあり、既定の一覧に含まれていません。 プライマリ登録を削除すると、追加の登録を昇格できます。
16. **モジュールのリセットはコースのみで、ロールに固有です。** 学習者は、API参照マークがオプションであることを制御できます。管理者リセットは、学習プログラムまたは資格認定の一部であるコースを拒否します。
17. **モジュールグレードが部分的ではありません。** 見つからないフラグ/スコアはfalse/ゼロになります。 意図した完全な状態を構築し、コース/モジュール/courseInstanceの正確な関係を使用します。
18. **成績応答は要求をエコーします。** この識別子は、保存された成績ID、再計算されたトランスクリプト、下流のバッジ/スキル/通知がすべて即座に表示されるという証明ではありません。
19. **関心は実績ではありません。** skillInterestとuserSkillsは様々な質問に答えます。業界に合わせたサポートは依存関係であり、interestタイプは必須です。
20. **バッジリストのページ割り付けはロールによって異なります。** 学習者のオフセット、管理者カーソル、LOごとのバッジは管理者専用であり、HTTP 400として「no award」を報告します。 後で同期するために、保存した位置としてカーソルを記述しないでください。
21. **アサーションはダウンロードされません。** assertionUrlは、ベイクされたイメージまたはPDFではなく、JSONを指しています。 アートワークはバッジ定義であり、自動的には学習者固有のダウンロード可能な資格情報ではありません。
22. **通知GETは読み取り専用です。** 読み取りメッセージや送信メッセージはマークされません。通知ストリームは正規の完了/審査元帳ではありません。
23. **形式が正しくない通知カーソルは、データを繰り返す可能性があります。** 数値以外のカーソルが最初のページにリセットされ、ローカルでガードされて繰り返し表示されます。
24. **範囲/表示エラーは400です。** 承認に隣接するすべての条件で401が使用されるわけではなく、レコードが見つからない場合は一般的に404が使用されません。
25. **エラー応答の図形が異なります。** トップレベルのコード/タイトル/ソース、メタデータ診断、空の書き込みの成功、および非JSONゲートウェイを処理します。
26. **公開されるページの上限と実際の動作は異なる場合があります。** 10を移植可能に使用します。一部のリストではincludeなしで最大100を受け入れることができ、includeを含むリクエストは10に制限されます。 バッチIDは個別のままです。
27. **料金には単位があります。** 500 rphは500 rpmよりも非常にタイトです。 ユーザーごとの書き出しの並列化を行わないでください。エンドポイントごとに1つのクォータが共有されます。
28. **外部ポイントイベントは重複して区別されます。** ここで重複防止キー/イベントIDプロパティは確立されません。タイムスタンプ/ソースは重複除去の保証ではありません。
29. **引き換えは、合計残高の設定者ではありません。** 報酬の承認/フルフィルメントと処理ログを保持します。ポイントリセットAPIとして負の値やあいまいな値を使用しないでください。
30. **削除は削除されません。** ユーザー削除は論理的な削除であり、ID、レポート、履歴の学習、または接続されたすべてのシステムで不可逆的な消去が行われる可能性はありません。
31. **作成の登録が完了していません。** 作成されたレコードは、電子メールの確認、ログイン、完了したオンボーディング、またはコンテンツの自動使用権限の証明ではありません。
32. **電子メールアカウントの探索は認証ではありません。** アカウントの関連付けでは、ログインユーザーを確立したり、個人のプロファイルの読み取りを許可したりすることはありません。
33. **設定されている賞と実際に獲得した賞が異なります。** コース設定に関するバッジ/スキルは、ユーザーがコースを獲得したことを証明するものではありません。成績を記入することで、完了ルールに基づいて下流に影響を与える場合があります。
34. **遅延した読み取りモデルには、結果のチェックが必要です。** アカウントフィールドの処理、レポート、キャッシュ、および実績を、すべて同時に更新する必要はありません。ここでは、普遍的な伝達の取り組みを公開していません。
35. **学習者のセルフサービス操作は学習者のみです。** アバター、カレンダー、通知の詳細、通知の更新、マーク読み取り、設定、リソース読み取り（エンドポイント26 ～ 34）は、管理コンテキストでは使用できません。 管理者トークンは、学習者を通じて学習者の代わりに機能することはできません。
36. **新しい書き込みのいくつかは、本文を返しません。** 通知の更新とマーク読み取りがHTTP 204を返します。 アバターのアップロードと削除ではユーザーリソースが返され、設定の更新では設定が返されます。 204からのJSONは不要です。
37. **Mark-readはJSONではありません:API。** このガイドで説明されている他の書き込み操作とは異なり、`application/json`コンテンツ型のプレーンJSON配列を使用します。
38. **カレンダーはウィンドウであり、フィードではありません。** ページングはありません。月、四半期、年と月、または現在の月を選択します。 空のリストは、セッションが存在しない証拠ではありません。

### UIビヘイビアーとAPIビヘイビアー

| UI観察 | APIの解釈 | 正しいアクション |
| --- | --- | --- |
| 管理者は社外登録プロファイルを作成できる | POST/ユーザーは引き続き内部のみ許可 | サポートされている外部オンボーディングワークフローの使用 |
| UIに同僚の名前が表示される | 学習者プロファイルは、電子メール/カスタムフィールドを墨消しすることもできます | オプションフィールドをレンダリングしてピアプライバシーを尊重 |
| ユーザーは選択したプロファイルの環境設定を編集できます | 学習者のPATCHが、任意の管理者プロファイル編集ではありません | ロール固有のフィールドセットおよび設定された自己更新機能の使用 |
| UIには多数の登録アクションがあります | これらのパスには、管理スコープとタイプ固有の制限があります | 実際の許可された操作を使用して、インスタンスIDを検証します |
| UIに「最終アクセス」アクティビティが表示される | API登録のlastAccessDateはアクセス終了日を意味します | 前回表示した時間に、個別にサポートされるアクティビティ/レポートフィールドを使用 |
| 学習者に複数回の試行が表示される | 学習者のリセットコントロール試行のクローズ/新しい動作の管理 | 実際のエポック秒を使用し、クローズの優先順位を修正する |
| 管理者にはリセットオプションがある | コース登録/モジュール/バージョンと学習プログラムまたは資格認定のチェックでも、API呼び出しは拒否される場合があります | リセットを提示する前に前提条件を確認する |
| UIはスキルを関心事として表示 | 達成できない可能性があり、日付が設定されていない可能性があります。 | skillInterestとuserSkillsを個別に読み込む |
| UIがバッジのPDF/画像をダウンロードする | userBadgeは、アサーションURLおよび関連する定義を返します | UIダウンロードの代わりにアサーションJSONを使用しないでください |
| 管理者は組織データを表示できる | 通知エンドポイントは引き続き自己ユーザーIDを確認します | 任意ユーザーの受信トレイプロキシを作成しない |
| UIでポイント/リワードの表示を更新 | 外部賞と引き換えは明確な記述です | イベント/引き換えジャーナルを保存し、あいまいな結果の結果を確認する |
| UIに削除/消去管理がある | DELETEユーザーはソフト削除であり、文書化された消去ワークフローではありません | サポートされているライフサイクル/保持アクションに従う |

## 共通ワークフローの作成

### 認証された学習者プロファイルとダッシュボード

1. GET /userを使用してIDをBootstrapし、実際の呼び出し元/アカウントのコンテキストを保持します。
2. 各エンドポイントの役割固有のページ設定と必要なフィルターを使用して、自己バッジ、スキルの関心事、スキル、グループ、通知データを取得します。
3. 関心と達成、およびバッジの定義と獲得賞を区別して維持します。
4. 欠落している/墨消しされたフィールドおよび空のリストを通常どおりレンダリングします。部分ロードエラーを検査します。
5. 呼び出し元の独自のIDを使用して、PATCH /users/{id}から、サポートされている学習者の環境設定のみを更新します。非同期/設定されたフィールド処理によって影響を受ける値を再度読み取ります。

**依存関係：**&#x200B;ライセンス認証された学習者、アカウント機能、設定された関心/グループ/コンテンツ。 **回避：**&#x200B;ブラウザーコードの管理者資格情報、任意のユーザーのセレクター、すべてのページスキームのコピー、および作成されたアクティビティ/達成フィールド。

### 内部ユーザーのプロビジョニングの制御

1. 権限のあるアイデンティティ・ソースと安定した統合側の個人マッピングを特定します。
2. data.idがなく、必須のINTERNAL/name/email値とサポートされているアカウント必須フィールドがあるPOST /usersを構築します。
3. 成功した場合は、返されたALM IDを保持します。 個別にサポートされるマネージャー、フィールド、プロファイルの更新は、この統合によって承認および所有されている場合にのみ実行してください。
4. タイムアウトの後、レコードが既に存在するかどうかを解決してから、再試行してください。 電子メール/UUIDを「作成を機能させる」ように気軽に変更しないでください。
5. 登録/ログイン/使用権限を個別に確認します。返されたユーザーリソースでは、すべてのオンボーディングタスクが完了するわけではありません。

**依存関係：**&#x200B;アクティブフィールド/一意のIDポリシー、有効なマネージャー、IDコネクターの所有権、OAuth権限。 **回避：** POSTを追加または更新APIまたは外部登録APIとして扱ってください。

### 管理名簿およびグループ監査

1. 管理者ユーザー読み取りとグループメンバー読み取りを使用し、ディレクトリとゲーミフィケーションフィルターの要求を分けて保持します。
2. 実際にサポートされている継続/オフセット制限と現在のIDソートでページを移動します。
3. 重複を個別のユーザーとして合計せずに、グループメンバーシップとユーザー状態を比較します。
4. ライフサイクルの変更および削除/非表示レコードを意図的に処理します。読み取りスキャンを永続的な削除フィードと呼び出さないでください。
5. ログ/書き出しおよび範囲レポートへのアクセスで、個人/カスタムフィールドを墨消しします。

**依存関係：**&#x200B;有効なグループID、アカウントのアクセス許可、保持/プライバシーに関するポリシー。 **回避：**&#x200B;学習者ディレクトリのエクスポート、非推奨の名前の並べ替えの仮定、および読み取り専用グループを直接編集可能として扱います。

### コースを割り当て、実際のインスタンス登録を確認します

1. コンテンツAPIを通じて、目的のコースとそのインスタンスを見つけることができます。
2. ターゲットのユーザー/アカウントと割り当てポリシーを検証し、allowMultiEnrollment動作を明示的に選択します。 `true`は、コースに既にアクティブなプライマリ登録がある学習者の2つ目のインスタンスに登録を追加する場合にのみ使用します。
3. 管理者登録のクエリパラメーターをPOSTします。
4. 返された登録IDを保持し、learningObject/loInstanceインクルードで読み返して、実際の状態を検査します。
5. あいまいな割り当てを再送信する前に、現在の登録を確認してください。 コースの完了/成績とコンテンツアクセスの期日の変更を、課題と切り離す。

**依存関係：**&#x200B;パブリケーション、インスタンス構成、ユーザーの有効性、シート/期限/ポリシー、複数登録のセットアップ。 **インスタンスIDを**&#x200B;個推測することは避けてください。また、200個のIDを新しい完了登録の証拠として扱います。

### コースアクセスウィンドウの変更

1. 正しいユーザーの登録を読み、ターゲットがコース登録であることを確認します。
2. 目的のコンテンツアクセス終了日の承認を取得します。
3. URL/本文IDが一致し、2038年上限の範囲内に有効なISOタイムスタンプを持つlastAccessDate PATCH。
4. 日付を読み返します。completionDeadlineや最後に表示したアクティビティに変更を推測しないでください。

**依存関係：**&#x200B;アカウント認証と目的のアクセスポリシー。 **回避：**&#x200B;任意の進捗状況/完了フィールドおよびコース以外のターゲット。

### 外部モジュールグレードの取り込み

1. サポートされている学年リソースのIDに、社外学習者、コース、コースインスタンス、モジュールをマッピングします。
2. 意図したすべてフラグ/スコア/タイムスタンプ状態を読み取り/構築します。スコアのみのペイロードは生成しません。
3. 学習者/モジュール/コースの関係、およびマルチインスタンス登録の必要なインスタンスを指定します。
4. 両方のサポートされているソースパラメーターが必要な場合にのみ、承認済みのソースアトリビューションを使用して投稿します。
5. 処理後に登録/成績/レポートを確認してください。応答ペイロード/IDは、権限のある再計算されたトランスクリプトではありません。

**依存関係：**&#x200B;登録、正しいコンテンツバージョン、完了/成績表のルール、書き込み権限。 **回避：**&#x200B;ブラインド再試行、間違ったインスタンス、およびグレードの取り込みをバッジ発行ショートカットとして扱います。

### セーフリセットのサポートワークフロー

1. 学習者/登録、コースリソース/モジュールバージョン、現在の試行、許可されたリセットポリシーを確認します。
2. 学習者の試行/新規コントロールを管理によるリセットと区別します。
3. 学習者フローの場合は、実際のエポック秒と明示的なブール値を指定します。よく理解した優先度を選択してください。
4. 管理フローについては、学習プログラム/資格認定コースの制限と、試行設定（複数回の試行が無効になっているか、試行されていない）を確認します。
5. リプレーの前に、進行状況と試行結果を確認します。承認されたリセットインテントの墨消し監査追跡を保持します。

**依存関係：**&#x200B;コースのみのターゲット、有効な登録、アカウント/コンテンツのリセット/試行の構成。 **回避：**&#x200B;読み取りスコープが原因でリセットを読み取り専用として扱い、タイムスタンプを作成します。

### 外部ゲーミフィケーションイベントブリッジ

1. 独自のシステムで安定した外部イベントIDを使用して、信頼された外部イベントを検証します。
2. 永続的な重複除外/処理ログを保持し、学習者、時間、ポイント、ソースを正確に記録します。
3. 4つのフィールドすべて、整数ポイント1..100000、ソース&lt;=128文字、および自身で検証した有効なイベントタイムスタンプを含むフラットJSONを送信します（APIは解析できない時間を受け入れます）。
4. 結果を即座に再生するのではなく、不確実な結果を結果チェックにマークします。
5. ポイント賞は、引き換え、ネイティブタスクスコアリング、スキル、バッジ、学習完了とは別に保持します。

**依存関係：**&#x200B;報酬承認、アカウントゲーミフィケーションの構成、有効なターゲット学習者。 ソース+タイムスタンプがサーバーでサポートされている重複防止キーである場合、**回避：**&#x200B;してください。

### 指定された報酬の引き換え

1. 信頼されたバックエンドでリクエスターを認証/承認し、選択を報酬とします。
2. サポートされている残高/アカウントポリシーを確認して、独自の引き換えインテントレコードを作成します。
3. admin:writeの下に必要なpointsToBeRedeemedフィールドを送信します。
4. 成功した空の応答を受け入れ、フルフィルメントを確認し、サポートされているワークフローを通じて結果を示します。
5. タイムアウト後は、前のアクションが適用されたかどうかを確認せずに、二重に引き換えないでください。

**依存関係：**&#x200B;報酬/残高ポリシー、安全な管理、記録保持、およびプライバシー要件。 **回避：**&#x200B;クライアントが提供する任意のユーザーID、負のポイントトリック、またはAPI参照にない戻り値の期待値。

### ユーザーディレクトリを表示しない資格情報の共有

1. 承認されたセルフ/管理者読み取りを使用して、実際のuserBadgeと定義を解決します。
2. 同意された名前が必要で許可されている場合にのみ、include=learnerを追加します。
3. 共有リファレンスを1人の承認済み学習者/賞にバインドし、承認済みの表示フィールドのみを公開します。
4. 有効期限/失効をサポートし、発行者/プロバイダーの検証を使用して検証します。
5. 匿名の管理者トークンプロキシや一般的な学習者フィードは表示しないでください。目的の外部共有がサポートされていることを確認してください。

**依存関係：**&#x200B;同意、正当な裁定、プライバシー管理、プロバイダーの確認。 **回避：**&#x200B;完全な含まれるユーザーへの情報開示、PDFとしてのアサーションの前提、および無制限のパブリックアワードID。

### 学習者の通知の操作

1. サインインした学習者（エンドポイント22）の通知を、例えば`read=false`で一覧表示し、返されたIDを保持します。
2. アプリケーションが完全なメッセージとその参照を必要とする場合は、ID（エンドポイント29）で1つの通知を開きます。
3. 学習者が読み取りまたは操作した場合は、`PATCH` （エンドポイント30）を`read`と一緒に送信し、必要に応じて`actionTaken`を送信します。 バッチをクリアするには、IDのJSON配列を持つ`PUT` （エンドポイント31）を1つ送信します。
4. `read=false`との通知をもう一度一覧にして、結果を確認してください。 HTTP 204を成功として扱い、本文を解析しません。

**依存関係：** `learner:read`と`learner:write`を持つ学習者トークンと、`GET /user`からサインインした学習者のIDです。 **回避：**&#x200B;管理者トークン、通知の詳細パスのユーザーID、通知ごとに1つのマーク読み取り要求。

## 問題を解決してローンチの準備をする

### トラブルシューティングの表

| 現象 | 予想される説明/行動 |
| --- | --- |
| 自分のIDを使用していても、学習者の登録リクエストに失敗する | これら5つのユーザー登録パスは管理者専用です |
| 別のユーザーの管理者通知が失敗する | セルフオンリーチェックは両方のロールに適用されます |
| /users空の学習者リストを返します | 可視性はゲーミフィケーション/ソーシャルおよびユーザー人口に依存し、自動的にトークンが失敗するわけではありません |
| 別のユーザーの電子メール/役割/マネージャーが見つかりません | 学習者のピアフィールド墨消し。共有フィールドリストはこれらの値を保証しません。 |
| idsユーザークエリが失敗しました | バッチ>10またはフィルター/ユーザーIDと組み合わせて使用します。ゲーミフィケーションビューとは別の直接参照です。 各値は、ユーザーID、電子メールである必要があります。<address> またはuuid:<unique ID>、を含む：は、URLで%3Aとしてエンコードされました |
| gamificationAllが管理者として失敗します | 管理者フィールドリストに表示されていても、学習者コンテキストでのみ使用できます |
| 名前のソートに失敗する | デフォルトで拒否されています。公開されている場合はid/-idを使用してください。 |
| 大きなオフセットが失敗する | /usersオフセット上限（デフォルトでは500、アカウントごとに異なる場合あり）。管理者にはsort=idでカーソルページングを使用します。 |
| ユーザー作成がEXTERNALで失敗する | 内部専用操作、サポートされている外部オンボーディングを使用 |
| 最小限のユーザー作成でまだ失敗する | アカウントが必要なアクティブフィールド、UUID、IDの競合、マネージャー、またはアップストリームポリシー |
| プロファイルの変更が後で消える | 別のHR/ディレクトリ/コネクター・ソースがフィールドを所有し、上書きできる |
| コピーされた管理者フィールドが学習者のPATCHで無視される | 編集可能なサブセットが狭く、読み取り可能なモデルが承認済みフィールドリストを書き込まない |
| PATCHはユーザーのステータスを変更しませんでした | PATCHはステータスを無視します。ステータスはこのオペレーションでは変更できません。 |
| 更新されたアクティブなフィールドはすぐに反映されません | 条件付き非同期処理/キャッシュ：固定遅延を想定せずに再読み取り |
| DELETEユーザーは成功するが、JSONの解析に失敗する | APIの明示的な204/コンテンツなし |
| DELETEユーザーが400「ユーザーが見つかりませんでした」を返す。 | ユーザーIDが不明です。この状況は一時的なものではないので、IDを修正してください |
| 登録解除でデータが返されません | 空の本文が正常である可能性があります。JSON:APIデータは不要です |
| jobAidの登録解除に失敗しました | このAPIで明示的にサポートされていません |
| 管理者登録リストにコースがありません | デフォルトでは、学習プログラムまたは資格認定の登録を通じて受講したコースと、別の場所にネストされている学習プログラムが非表示になります。allowMultiEnrollment=trueで作成された追加の登録も欠落する可能性があります |
| スコア/進行状況の登録PATCHが何も実行しない | サポートされる変更はコースlastAccessDateのみです |
| lastAccessDateはUIの最後のアクティビティとは異なって表示されます | つまり、最後に表示されていないコンテンツアクセスの終了日です |
| 登録PATCH日が却下されました | 必須ISO形式/上限2038-01-19T03:14:07.000Z |
| 学習者のブール値/時間がないとリセットに失敗する | API参照ではオプションとマークされていますが、学習者のリクエストには必須です |
| リセットで表示されているコースが拒否される | 登録/モジュール/バージョン、コース以外のターゲット、または学習プログラム/資格認定の制限 |
| リセット後のタイミングが間違っています | 秒の代わりに送信されたエポックミリ秒、製造時間、または近い優先順位が誤って認識されています |
| スキルの関心事リストに失敗しました | 必須のADMIN\_DEFINED/INDUSTRY\_ALIGNEDフィルターがないか、機能が無効になっています |
| 関心はあってもスキルの達成日がありません | 関心がスキルに達していません。userSkillsを個別に確認してください。 |
| バッジリストのページングがトークンによって異なります | 学習者のオフセットと管理者カーソル |
| LOごとのバッジ呼び出しで、「ユーザーバッジは存在しません…」という400が返されます。 | ユーザーがその学習目標の賞を持っていない、またはloIdに型接頭辞がない（例： course:77341） |
| バッジアサーションがJSONをダウンロード | 予期されていましたが、ベイクされるイメージ/PDFではありません |
| 管理者でユーザーのスキル/バッジIDが拒否されました | レコードは引き続き対象ユーザー/アカウントに属している必要があります |
| 通知の最初のページが繰り返される | 数字以外のカーソルがゼロにリセットされます。検証して繰り返しを検出します。 |
| カレンダー要求で400が返されました | `year`には`month`が必要です。`currentMonthOnly`は`month`、`year`または`quarter`と組み合わされていません。`month`は`quarter`と組み合わされていません。2年以上前の期間は拒否されます |
| 予定表リストが空です | 空のリストはセッションがないことの証明ではありません。ウィンドウ、`filter.catalogIds`、`filter.allSessions`および学習者の登録を確認してください |
| アバターをアップロードすると、`Missing attribute imageUrl in the request body`で400が返されます | 空でない`imageUrl`を含むフラットJSONオブジェクトを送信します |
| 通知PATCHまたはマーク読み取りが本文を返さない | HTTP 204は成功応答です。JSONを解析しないでください。 |
| 読み取りマークまたは設定の更新がユーザーの不一致で拒否されました | サインインした学習者のIDを使用します。設定の`data.id`は`<userId>_setting`です |
| 追加登録は作成されません | 管理者のPOSTには`allowMultiEnrollment=true`が必要です。別のインスタンスのアクティブなプライマリ登録、複数登録を許可するコース、登録をすぐにアクティブにするインスタンスが必要です |
| 通知イベントがありません | チャネル/設定/生成/フィルター/履歴は、完全な学習履歴の保証ではありません |
| 成績書き込みで、フラグ/スコアが予期せずリセットされる | false/0にマップされたフィールドが省略されました。意図したとおりの状態を構築します。 |
| 等級がIDを返したが、ダウンストリーム完了が異なる | 応答は要求をエコーします。実際に処理された登録/成績/レポートを確認します。 |
| マルチインスタンスグレードが間違ったコンテキストに適用されました | courseInstanceまたはモジュールIDが見つからないか、正しくありません |
| 引き換え済み/外部ポイントが重複しています | あいまいな要求が結果チェックなしで再生されました。重複の防止はAPI参照で確立されていません |
| 外部ポイントは1970年の日付を示す | APIは解析できないeventTimeを受け入れ、1970-01-01に記録します。厳密なローカル入力検証を実施します |
| 外部ポイントのボディが拒否されました | フラットシェイプ、4つのフィールドすべて、整数 1..100000、ソース&lt;=128、文字列userIdとsource |
| エラーと間違われる空の成功 | 応答本文のないエンドポイント。空でない場合のみ本文をデコードします。 |
| 400が404/409の代わりに使用されました | アプリケーションエラーマッピング；使用可能なコード/タイトル/ソース/メタを検査 |
| 非JSONゲートウェイエラークラッシュクライアント | 前提条件を解析する前にステータスを保持/墨消しされた診断を保持 |
| 管理者の書き出しスロットルを迅速に | RPMと共有クォータに対するrphの確認、要求のペース設定 |

### 生きる前に

想定される学習者と管理者のワークフローを表すテストアカウントで、次のチェックリストを使用します。

- [ ]地域アカウント、OAuth権限/有効な役割、およびライセンスされた学習者の使用を修正してください。
- [ ]個の社内学習者と社外学習者（さまざまな社外プロファイルを含む）、および可視性に関連する作成者/インストラクターの例。
- [ ]自己プロファイル、許可されたピアプロファイル、非表示のピア、管理プロファイル、および機密フィールドの墨消しチェック。
- [ ]有効/無効なグループ、ルール派生/読み取り専用グループ、アナウンスターゲットグループ、およびユーザー/メンバーの2ページ以上。
- [ ]ユーザーID、電子メールによるIDを使用したユーザー検索：<address> およびuuid:<unique ID>が含まれます。これには、混在リストと不明な値が含まれます。
- [ ]必須のアクティブフィールド/識別子、IDの重複、無効な電子メール、入力されたIDの禁止、およびEXTERNALの拒否でユーザーが作成されました。
- [ ]管理者と学習者のPATCHで承認されたフィールドリスト、パス/本文IDの不一致、PATCHによるステータス変更がないことの確認、アップストリーム同期の所有権、および読み戻し動作。
- [ 使い捨てフィクスチャ内の] DELETEユーザーです。204の処理が必要です。明示的に別の消去/保持ポリシーが必要です。
- [ ]コース/learningProgram/資格認定/作業計画書の登録は、明示的なLOタイプで読み取られます。デフォルトのコース動作が確認されています。
- [ ]有効なLO/インスタンスIDと一致しないID、ユーザー/登録所有者の正確な特定、複数インスタンスの登録の選択。
- [ ]登録DELETEコースとサポートされていない作業計画書（空のサクセス応答の処理）の比較。
- [ ]コースのlastAccessDateの更新、形式が無効、2038年を超える制限、本文とURLの等価性検証、およびコース以外のターゲットの却下。
- [ ]学習者が、必要なブール値/秒、近い優先順位、無効な登録、正しいモジュール/バージョン、管理者学習プログラム/資格認定の制限をリセットしました。
- [ ] ADMIN\_DEFINEDおよび有効/無効INDUSTRY\_ALIGNED関心クエリ、自己制限、および関心と達成スキルの区別。
- [ ]学習者バッジのオフセットと管理者バッジのカーソル。有効で間違った所有者の賞/スキルバッチ。プレフィックスがloId、賞の有無を指定したLOごとのバッジ呼び出し。
- [ ]両方の役割、チャネルフィルター、ローカリゼーション、無効/繰り返しカーソル、および空のターミナルページでの通知の自己動作と他のユーザー動作の比較。
- [ ]学習者のセルフサービス操作：アバターのアップロードと削除、カレンダーウィンドウと空のリストのケース、通知の詳細、更新と読み取りマーク（204、プレーンアレイ本体）、DND設定の部分更新、呼び出し元および別のユーザーに対するリソースの評価。
- [ ]複数の登録：管理者`allowMultiEnrollment=true`と`false`、要求されたインスタンスの既存の登録、追加の登録とプライマリ登録の削除、後でIDの一覧の再作成。
- [ ]モジュールグレードのリソースまたはリレーションシップの種類、必須インスタンス、完全なフラグまたはスコア、ペアリングソース属性、ダウンストリーム結果チェック。
- [ ]個の外部ポイント1および100000の境界。ゼロ/負/文字列/浮動小数点/大きすぎるポイント、解析できない時間（1970-01-01で記録）、ソースの欠落、>128ソース、重複イベント回復。
- [ ]ポイント引き換え検証/残高ワークフロー、重複防止、空の応答、およびあいまいなタイムアウトの結果チェックです。
- [ ]インクルード/深度/ページキャップ、オプションの大きなインクルードなしモード、厳密なローカルフィルターの検証、および部分的な読み込みの診断。
- [ ]クォータのペース、再試行後、ネットワークエラー、空の成功、非JSONエラー、および自動書き込み再生がありません。
- [ ]クライアントバンドル、ログ、URL、分析、またはパブリック共有に、ベアラートークン、クライアントシークレット、完全な個人オブジェクトがありません。

## CSV に関する FAQ

**管理者は各ユーザーのすべてのエンドポイントに対して呼び出すことができますか？**
掲示板で 管理者:readでも、通知リストは自己専用です。レコードやアカウントの所有権、その他のエンドポイントのチェックは引き続き適用されます。 アカウントの検出は、認証チェックを必要としないものとして記述されており、包括的管理機能ではありません。

**同じコースの2番目のインスタンスに学習者を登録するにはどうすればよいですか？**
他のインスタンスのIDおよび`allowMultiEnrollment=true`と共に、管理者登録操作（エンドポイント10）を使用します。 コースで複数登録を許可し、学習者のプライマリ登録がアクティブになっている必要があります。 デフォルトのリストでは追加の登録は返されないため、リクエストによって返されるIDを維持します。

**アプリケーションで学習者のアバターまたは通知設定を変更できますか？**
はい、学習者トークンでのみ使用できます。 `POST /avatar`を`imageUrl`さん、`DELETE /avatar`さん、および`PATCH /userSettings`と共に使用して、迷惑メールを避ける電子メール設定を行います。 管理者トークンは、これらの操作では受け入れられません。

**学習者が登録しているセッションごとにカレンダーの操作が返されますか？**
デフォルトではありません。 `filter.allSessions=true`を設定しない限り、選択したウィンドウの各コースの最も古いセッションが返されます。 ページングを行わないため、月、四半期、年（月あり）、または現在の月を選択します。

**学習者はセルフ登録に登録パスを使用できますか？**
掲示板で /users/{id}/enrollments操作は管理者専用です。 代わりに、個別にドキュメント化された学習者登録ワークフローを使用してください。

**/users/{id}は常に現在のユーザーを意味しますか？**
掲示板で /user現在の呼び出し元を解決します。 /users/{id}は、表示の対象となる明示的な対象を識別し、/users/{id}のPATCHにはロール固有のアクセス許可があります。

**ユーザーIDの代わりにメールアドレスまたは一意のIDでユーザーを検索できますか？**
はい。 GET /usersでは、`ids`の各値はユーザーID `email:<email address>`または`uuid:<unique ID>`にすることができ、フォームは最大10個の値からなる1つのリクエストで混在させることができます。 URLで`:`を`%3A`として、`,`を`%2C`として、および`@`を`%40`としてエンコードします（エンドポイント3の例を参照）。

**学習者が同僚の名前を表示できるが、メールやマネージャーを表示できない理由**
個人プロファイルフィールドの一部は、別のユーザーの学習者ビューでは使用できません。 APIから返された許可されたフィールドを表示し、プライベート情報を公開ページから除外します。

**POST/ユーザーは社外学習者を作成できますか？**
この操作ではありません。 userType=INTERNALが必要です。 外部登録/プロビジョニングでは、サポートされている個別のワークフロー/設定を使用します。

**3項目のユーザー作成の例は、すべてのアカウントで十分ですか？**
`name`、`email`、`userType=INTERNAL`に加え、アカウントに必要な追加のプロファイル値を指定してください。 管理者に、必須のアクティブフィールド、一意の識別子、およびマネージャー情報を確認するように依頼します。

**プロファイルのPATCHはJSON Patch配列ですか、または任意の返されたユーザーの編集ですか？**
どちらでもない。 ユーザーデータ/id/タイプ/属性ペイロードを使用し、パスIDと一致させて、役割の編集可能なフィールドを維持します。 不明/読み取り専用フィールドおよびNULLは、「set/clear」コマンドでは保証されません。

**PATCHはユーザーのステータスを変更できますか？**
掲示板で 本文内の`state`値は無視されるため、この操作ではユーザーのアクティブ化、中断、または非アクティブ化を行うことはできません。

**登録PATCHはコースを完了とマークできますか？**
ここでは、一般的な完了書き込みは行われません。 このAPIでは、コースのlastAccessDate（コンテンツアクセス終了日）のみが変更され、文書化された上限が設定されます。

**成功した書き込みにデータオブジェクトがないのはなぜですか？**
一部の操作では、JSON:APIリソースではなく本文またはRAWサービス本文が返されず、DELETEユーザーは明示的に204を返します。 一般的なJSON:API応答の要件が、これらの操作に対して正しくありません。

**moduleResetPostリストに読み取りアクセス許可が含まれているのはなぜですか？**
操作の進行状況がまだ変化しています。 承認済みのリセットワークフローを使用し、統合管理者にアプリケーションの権限を確認してから、アプリケーションで有効にします。

**学習者リセットのブール値はオプションですか？**
API参照によってオプションとマークされていますが、学習者のリクエストにはi\_qp\_reset、i\_qp\_started\_timeを指定し、closeする必要があります。 この時間はエポック秒であり、新しい試行を開始するよりも閉じる時間が優先されます。

**userModuleGradeは省略された値を保持しますか？**
安全ではありません。 このAPIでは、省略されたフラグはデフォルトでfalseに、スコアはゼロに省略されています。 これは部分的な成績PATCHではありません。意図したとおりの状態を準備して確認します。

**モジュールグレードに使用する必要のある要求形式はどれですか？**
この例では、`type=userModuleGrade`を学習者、コース、モジュールの関係と共に使用します。 複数インスタンスの登録に`courseInstance`を含めます。

**skillInterestとuserSkillsが異なる理由**
1つは興味を示し、もう1つはユーザー固有のスキルの進捗状況/達成状況を追跡します。 関心事には、達成されたスキルレコード/日付は必要ありません。

**昨晩のカーソルを再利用して、新しいレコードのみを取得できますか？**
新しい同期実行の新しいスキャンを開始するか、個別にサポートされている変更/同期ワークフローを使用してください。 返されたカーソルを使用して、現在の要求シーケンスを継続します。後で実行するために保存された状態を保証するものではありません。

**assertionUrlはPDFをダウンロードしますか、または資格情報が現在有効であることを証明しますか？**
掲示板で アサーションJSONを識別します。 サポートされているダウンロードおよび発行者/プロバイダー確認ワークフローを使用します。公開の共有には同意と承認が必要です。

**サーバーは、同じソースとeventTimeを持つ重複した外部ポイントを防ぎますか？**
そう思い込むな。 自分の安定したイベントID/ジャーナルを保持し、不確実な結果の結果を確認します。ペイロードには確立された重複防止キーがありません。

**400は、JSONの形式が常に正しくないことを意味しますか？**
掲示板で これは、入力検証、ユーザー/レコードの不一致、使用不可/非表示データ、サポートされていない操作、または一般的なエラーを意味します。 Inspectの実際の診断フィールドとステータス。

**DELETEユーザーはGDPR削除APIを使用しますか？**
そのような保証は確立されていません。 DELETEはソフト削除です。 取り消しできない消去の要件がある場合は、サポートされているアカウント/ユーザー保持および消去ワークフローを使用します。

**電子メールアカウントの検索は個人を認証しますか？**
掲示板で 別のユーザーのプロファイルの身元または認証の証明ではなく、アカウントの関連付けが返されます。

## その他のリソース

次のAdobe Learning Managerリソースを使用して、引き続き連携を構築してください。

- [デベロッパーマニュアル：認証、APIモデル、パラメーター、および例](https://experienceleague.adobe.com/ja/docs/learning-manager/using/integration/developer-manual)。
- [地域ごとのSwagger API参照](#test-in-the-swagger-api-reference)。 アプリケーションに一致するロールを選択します。
- [ユーザーの追加と管理](https://experienceleague.adobe.com/ja/docs/learning-manager/using/admin/user-management/add-users-user-groups)。
- [カタログと共有を設定します](https://experienceleague.adobe.com/ja/docs/learning-manager/using/admin/catalogs)。
- [コースを作成し、インスタンスを構成します](https://experienceleague.adobe.com/ja/docs/learning-manager/using/authors/courses)。
- [ゲーミフィケーションの設定](https://experienceleague.adobe.com/ja/docs/learning-manager/using/admin/gamification)。

永続的なエラーが発生する場合は、Adobe Learning Managerサポートに連絡して、エンドポイント、影響を受けるアカウント/レコードID、返答のステータス、墨消しされたエラーの詳細を確認してください。 アクセストークンやクライアントシークレットを含めないでください。
