---
title: Adobe Learning Manager学習オブジェクトAPI – デベロッパーガイド
description: 学習の発見、登録、フィードバック、適応型学習をアプリケーションに接続できます。
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: learning object
document_version: v3
document_status: draft
endpoint_count: 31
http_methods:
  - GET
  - POST
  - PATCH
  - DELETE
source-git-commit: d532865971673541bf5dc2d36bc0307bd01e1f9b
workflow-type: tm+mt
source-wordcount: '33955'
ht-degree: 2%
---

# Adobe Learning Manager学習目標API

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
| `MODEL_PATH_DOESNT_EXIST` | `Model path doesn't exist` |
| `TOO_LONG_MODEL_PATH` | `Model path too long` |

学習の発見、登録、学習者のアクションをアプリケーションに取り込むことができます。 Adobe Learning Manager学習目標APIを使用すると、コース、学習パス、資格認定、作業計画書を提示し、そのインスタンスで作業し、サポートされている学習者ワークフローおよび管理者ワークフローに接続することができます。

このガイドでは、学習オブジェクトAPIファミリーの31の操作について説明しています。 ロールテーブルを使用して、必要なOAuth付与、実際のアカウントIDを取得するための識別子参照、および各ワークフローを構築するためのリクエスト例を選択します。

**開始する前に：**&#x200B;アプリケーションを登録し、必要なアクセス許可を取得します。 テストアカウントを使用して、登録の変更、インスタンスの切り替え、ファイルの送信、フィードバック、評価、ブックマーク、完了の更新を行います。 リクエストを送信する前に、すべてのサンプルIDとURLを置き換えます。

[アカウント地域のSwagger API参照を開きます](#test-in-the-swagger-api-reference)。

## 目次

1. [スコープとリソースマップ](#scope-and-resource-map)
2. [クイックリファレンスとロールマトリックス](#quick-reference-and-role-matrix)
3. [管理者作成者と統合の設定](#admin-author-and-integration-setup)
4. [認証領域と書き込みの安全性](#authentication-regions-and-write-safety)
5. [「回答を依頼」ページの番号と次の項目を含む](#requests-responses-pagination-and-includes)
6. [識別子リソースフィールドとリレーションシップ](#identifiers-resource-fields-and-relationships)
7. [エンドポイント1: GET /learningObjects](#endpoint-1)
8. [エンドポイント2: GET /learningObjects/{id}](#endpoint-2)
9. [エンドポイント3: POST /learningObjects/query](#endpoint-3)
10. [エンドポイント4: GET /learningObjects/isMemberOfVisibleCatalogs](#endpoint-4)
11. [エンドポイント5: GET /learningObjects/{id}/relatedLOs](#endpoint-5)
12. [エンドポイント6: GET /learningObjects/{loId}/applicableCertification](#endpoint-6)
13. [エンドポイント7: GET /learningObjects/{loId}/instances/{loInstanceId}](#endpoint-7)
14. [エンドポイント8: GET /learningObjects/{loId}/instances/{loInstanceId}/conflictingSessions](#endpoint-8)
15. [エンドポイント9: GET /learningObjects/{loId}/instances/{loInstanceId}/l1Feedback](#endpoint-9)
16. [エンドポイント10: POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion](#endpoint-10)
17. [エンドポイント11: GET /learningObjects/{loId}/instances/{loInstanceId}/summary](#endpoint-11)
18. [エンドポイント12: GET /preview/learningObjects](#endpoint-12)
19. [エンドポイント13: GET /preview/learningObjects/{id}](#endpoint-13)
20. [エンドポイント14: GET /推奨事項](#endpoint-14)
21. [エンドポイント15: POST /learningObjects/{id}/bookmark](#endpoint-15)
22. [エンドポイント16: DELETE /learningObjects/{id}/bookmark](#endpoint-16)
23. [エンドポイント17: PATCH /learningObjects/{id}/loResources/{loResourceId}](#endpoint-17)
24. [エンドポイント18: GET /登録](#endpoint-18)
25. [エンドポイント19:POST/登録](#endpoint-19)
26. [エンドポイント20:PATCH/登録](#endpoint-20)
27. [エンドポイント21: GET /enrollments/{id}](#endpoint-21)
28. [エンドポイント22: PATCH /enrollments/{id}](#endpoint-22)
29. [エンドポイント23: DELETE /enrollments/{id}](#endpoint-23)
30. [エンドポイント24: POST /enrollments/{id}/l1Feedback](#endpoint-24)
31. [エンドポイント25: PATCH /enrollments/{id}/rate](#endpoint-25)
32. [エンドポイント26: GET /enrollments/{id}/waitlistPosition](#endpoint-26)
33. [エンドポイント27: GET /users/{id}/enrollments](#endpoint-27)
34. [エンドポイント28: POST /users/{id}/enrollments](#endpoint-28)
35. [エンドポイント29: GET /users/{id}/enrollments/{enrollmentId}](#endpoint-29)
36. [エンドポイント30: PATCH /users/{id}/enrollments/{enrollmentId}](#endpoint-30)
37. [エンドポイント31: DELETE /users/{id}/enrollments/{enrollmentId}](#endpoint-31)
38. [複数登録](#multi-enrollment)
39. [エラーのトラブルシューティング](#troubleshoot-errors)
40. [重要な使用上の注意](#important-usage-notes)
41. [共通ワークフローの作成](#build-common-workflows)
42. [起動の準備](#prepare-for-launch)
43. [CSV に関する FAQ](#faq)
44. [その他のリソース](#additional-resources)

## スコープとリソースマップ

これらのAPIを使用して、学習の検出、コンテンツとインスタンスの検査、登録の操作、エンドポイントのリファレンスに記載されている学習者アクションのサポートを行うことができます。 このファミリーには、一般的な学習オブジェクトのオーサリングまたは削除のインターフェイスは用意されていません。

| 面グラフ | 業務の内容 | 分離を維持 |
| --- | --- | --- |
| 学習の発見 | LOのリストとクエリ、詳細の取得、関連する学習と該当する認定バージョンの解決を行います | 検出は登録資格でも有料アクセスでもありません |
| インスタンスとセッション | インスタンス、競合、フィードバックフォーム、および概要を読み上げる | インスタンスは登録ではありません |
| パーソナライズ機能 | RecommendationsとLOブックマーク | ブックマークが登録されていないか、またはプレイヤーのトピックブックマークではありません |
| 登録 | 学習者のセルフ登録およびサポートされている管理者の割り当て/読み取り/更新/削除 | 学習者パスと管理者パスは異なるAPIです |
| 学習者の提出 | アクティビティ提出と外部資格認定の証明をリンク | 送信されたURLは、アップロードされたファイルバイトまたは承認ではありません |
| フィードバックと評価 | 設定されたL1フィードバックと1対5の評価を送信します | 評価は、L1フィードバックスコアやクイズスコアとは別になっています |
| アダプティブ完了の更新 | 対象となるアダプティブコースや学習プログラムを更新する | これにより、完了/進捗状況が変更されます。キャッシュの更新ではありません |

### 用語

- **学習目標(LO):**&#x200B;コース、学習プログラム、資格認定、作業計画書。 学習パスでは、API名`learningProgram`が保持されます。 JSONリソースの種類は`learningObject`です。特定の種類は`attributes.loType`です。
- **インスタンス：** `learningObjectInstance`で表される、LOの特定のスケジュールまたは構成。
- **登録：**&#x200B;インスタンスに対する1人の学習者の割り当て（`learningObjectInstanceEnrollment`が表します）。 インスタンスの切り替え後も含めて、返された各登録IDを保持します。 コースで複数登録が許可されている場合、学習者は同じコースの他のインスタンスで&#x200B;**プライマリ登録**&#x200B;と&#x200B;**追加の登録**&#x200B;を保持できます。[複数登録](#multi-enrollment)を参照してください。
- **モジュール/ LOリソース：** `learningObjectResource`はコースモジュールを説明します。 その`resources`関係は、`resource`によって表されるコンテンツまたは配信リソースにリンクします。 IDは交換できません。
- **リソースのグレード：** `learningObjectResourceGrade`は、モジュール/リソースコンテキストの学習者の進行状況または結果を示します。 モジュール定義ではありません。
- **構成済みのバッジ/獲得したバッジ：** `badge`は定義です。`userBadge`は報奨です。 インスタンスバッジは、学習者が獲得したことを証明するものではありません。
- **役割/範囲：**&#x200B;学習者と管理者は、有効なAPIコンテキストです。 `learner:read`、`learner:write`、`admin:read`および`admin:write`は、ユーザーのUIの役割だけでなく、OAuth付与です。

### 正しいワークフローを選択

1. 目的のアカウントと役割のトークンを使用して、LOを検出します。
2. スケジュールを選択する前に、そのインスタンスと関連する構成を取得します。
3. 学習者アクションの場合は、その学習者に許可されたコンテキストを使用します。 サポートされている管理者アクションについては、別の管理者パスを使用してください。
4. 変更後、特定の登録またはLOをもう一度読み、意図した結果を確認します。 成功した応答は、返された状態によって割り当てが確立されない限り、登録、完了、承認、または新しい割り当ての約束ではありません。

## クイックリファレンスとロールマトリックス

すべてのパスは、アカウントの地域ホストに`/primeapi/v2`が続く相対パスです。 パス、パラメーター名、JSONキーでは大文字と小文字が区別されます。 「サポートなし」は、その役割のAPI参照で操作が使用できないことを意味します。管理者トークンは、学習者トークンの代用ではありません。

| # | 操作 | 学習者の付与 | 管理者の付与 | 目的 |
| --- | --- | --- | --- | --- |
| 1 | [`GET /learningObjects`](#endpoint-1) | `learner:read` | `admin:read` | 学習目標のリスト |
| 2 | [`GET /learningObjects/{id}`](#endpoint-2) | `learner:read` | `admin:read` | 学習目標の取得 |
| 3 | [`POST /learningObjects/query`](#endpoint-3) | `learner:read` | 非対応 | 学習目標のクエリー |
| 4 | [`GET /learningObjects/isMemberOfVisibleCatalogs`](#endpoint-4) | `learner:read` | 非対応 | 可視カタログメンバーシップの確認 |
| 5 | [`GET /learningObjects/{id}/relatedLOs`](#endpoint-5) | `learner:read` | 非対応 | 関連する学習の取得 |
| 6 | [`GET /learningObjects/{loId}/applicableCertification`](#endpoint-6) | `learner:read` | 非対応 | 該当する資格認定の解決 |
| 7 | [`GET /learningObjects/{loId}/instances/{loInstanceId}`](#endpoint-7) | `learner:read` | `admin:read` | インスタンスの取得 |
| 8 | [`GET /learningObjects/{loId}/instances/{loInstanceId}/conflictingSessions`](#endpoint-8) | `learner:read` | 非対応 | 競合セッションの取得 |
| 9 | [`GET /learningObjects/{loId}/instances/{loInstanceId}/l1Feedback`](#endpoint-9) | `learner:read` | 非対応 | L1フィードバックフォームの取得 |
| 10 | [`POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion`](#endpoint-10) | `learner:write` | 非対応 | アダプティブ完了を更新 |
| 11 | [`GET /learningObjects/{loId}/instances/{loInstanceId}/summary`](#endpoint-11) | `learner:read` | `admin:read` | インスタンスの概要を取得する |
| 12 | [`GET /preview/learningObjects`](#endpoint-12) | `learner:read` | 非対応 | バッチでのプレビューメタデータの取得 |
| 13 | [`GET /preview/learningObjects/{id}`](#endpoint-13) | `learner:read` | `admin:read` | プレビューメタデータの取得 |
| 14 | [`GET /recommendations`](#endpoint-14) | `learner:read` | 非対応 | 学習者の推奨事項の取得 |
| 15 | [`POST /learningObjects/{id}/bookmark`](#endpoint-15) | `learner:read` | 非対応 | LOブックマークの追加 |
| 16 | [`DELETE /learningObjects/{id}/bookmark`](#endpoint-16) | `learner:read` | 非対応 | LOブックマークの削除 |
| 17 | [`PATCH /learningObjects/{id}/loResources/{loResourceId}`](#endpoint-17) | `learner:write` | 非対応 | アクティビティ送信URLのリンク |
| 18 | [`GET /enrollments`](#endpoint-18) | `learner:read` | 非対応 | 学習者の登録のリスト |
| 19 | [`POST /enrollments`](#endpoint-19) | `learner:write` | 非対応 | 現在の学習者の登録 |
| 20 | [`PATCH /enrollments`](#endpoint-20) | `learner:write` | 非対応 | コースインスタンスの切り替えまたは柔軟な学習プログラムの更新 |
| 21 | [`GET /enrollments/{id}`](#endpoint-21) | `learner:read` | 非対応 | 学習者の登録の取得 |
| 22 | [`PATCH /enrollments/{id}`](#endpoint-22) | `learner:write` | 非対応 | 社外の資格認定の証明を提出する |
| 23 | [`DELETE /enrollments/{id}`](#endpoint-23) | `learner:write` | 非対応 | 現在の学習者の登録を解除 |
| 24 | [`POST /enrollments/{id}/l1Feedback`](#endpoint-24) | `learner:write` | 非対応 | L1フィードバックを送信 |
| 25 | [`PATCH /enrollments/{id}/rate`](#endpoint-25) | `learner:write` | 非対応 | 星評価を送信 |
| 26 | [`GET /enrollments/{id}/waitlistPosition`](#endpoint-26) | `learner:read` | 非対応 | キャンセル待ちの位置を取得する |
| 27 | [`GET /users/{id}/enrollments`](#endpoint-27) | 非対応 | `admin:read` | 管理者が選択した学習者の登録のリスト |
| 28 | [`POST /users/{id}/enrollments`](#endpoint-28) | 非対応 | `admin:write` | 学習者を管理者として登録 |
| 29 | [`GET /users/{id}/enrollments/{enrollmentId}`](#endpoint-29) | 非対応 | `admin:read` | 管理者が選択した登録の取得 |
| 30 | [`PATCH /users/{id}/enrollments/{enrollmentId}`](#endpoint-30) | 非対応 | `admin:write` | コースコンテンツアクセス終了日の更新 |
| 31 | [`DELETE /users/{id}/enrollments/{enrollmentId}`](#endpoint-31) | 非対応 | `admin:write` | 管理者としての学習者の登録の解除 |

### 権限の重要な区別

- 両方のブックマーク操作でデータが変更されますが、`learner:read`が発行されます。 権限に読み取りが含まれている場合でも、ユーザーの慎重なアクションを維持します。
- `POST /learningObjects/query`は`learner:read`の読み取り専用クエリであり、LOの作成ではありません。
- 学習者`/enrollments`のアクションは、ログインした学習者のコンテキストで機能します。 管理者`/users/{id}/enrollments`の操作は、個別のアクセス許可と動作を持つ個別のパスです。
- コースの別のインスタンス（`POST /enrollments`または`POST /users/{id}/enrollments`）に追加登録を作成することは、インスタンスの切り替え(`PATCH /enrollments`)ではありません。 [複数登録](#multi-enrollment)を参照してください。
- 完了の更新は学習者のみ有効で、`learner:write`が必要です。有効な適応登録の完了/進捗状況を変更します。
- 管理者LOモデルには、学習者の個人的な`enrollment`関係は表示されません。 管理用読み取りアクセス権では、学習者専用フィールドやアクションは追加されません。

レートはエンドポイントごとに表示されます。 **rpm**&#x200B;は1分あたりのリクエスト数、**rph**&#x200B;は1時間あたりのリクエスト数を意味します。 リストされている値はAPIリファレンスからの情報ラベルであり、強制された制限ではありません（このガイドの冒頭にあるリクエスト制限に関するメモを参照）。 公開された番号が見つからない場合でも、無制限に使用することはできません。 スロットリング応答を許可し、指定された場合は`Retry-After`します。

## 管理者作成者と統合の設定

### 統合管理者

1. 統合管理者アプリケーションで&#x200B;**アプリケーション**&#x200B;を開き、統合を登録します。
2. エンドポイントに必要な、権限の最も低い学習者または管理者の読み取り/書き込み権限を選択します。 信頼されたバックエンドに管理資格情報を保持します。
3. アカウント領域と許可されたユーザーコンテキストを確認します。 API参照でAdminを選択しても、既存のトークンの付与は変更されません。
4. テスト用の認証情報と個人情報は、共有されたリクエストやスクリーンショットの影響を受けないようにします。

### 作成者と管理者の依存関係

| 所有者 | UI領域または設定 | APIへの影響 |
| --- | --- | --- |
| 作成者 | コースおよびその他の学習コンテンツ（保存、Publish、再パブリッシュ） | 学習者の発見は、コンテンツのドラフトプレビューではありません。 公開とライフサイクルがアクセスに影響 |
| 管理者 | カタログ：コンテンツ、有効状態、内部共有、ユーザーグループ | 既知のLOまたはカタログIDを使用しても、学習者アクセスは付与されません。 |
| 管理者 | ユーザーとユーザーグループのメンバーシップ | ターゲットの学習者とオーディエンスを決定します。対象の学習者のコンテキストを使用します。 |
| 作成者/管理者 | コースまたは学習プログラムインスタンス | インスタンスの状態、開始日、登録/完了/登録解除期限、人数制限、セッションを確認します |
| 作成者/管理者 | 登録タイプ | セルフ登録、承認、推薦のワークフローにより、異なる結果が生じる |
| 作成者 | コース設定：前提条件、順序、必須モジュール | 検出は完了または起動の要件を免除しない |
| 作成者/管理者 | インスタンスの切り替えと複数登録の設定 | インスタンスの切り替えは、別の登録の追加とは異なります。 コース設定（学習者LOの`multienrollmentEnabled`が読み取ります）とアカウント設定によって、追加の登録を作成できるかどうかが決まります。 [複数登録](#multi-enrollment)を参照してください |
| 管理者 | コース学習者とキャンセル待ち | 割り当て、承認/待機状態、選択したインスタンス、および容量を確認します |
| 作成者 | アクティビティモジュールとセッションの設定 | ファイルを送信するには、目的の登録済みモジュール/セッションおよび送信権限が必要です |
| 管理者 | 資格認定：外部発行者と完了日設定 | 外部の資格認定の提出が証明されており、承認されていません |
| 管理者 | フィードバックフォームおよびコース/インスタンス学習者フィードバック、または既存のフィードバックUIの設定/フィードバック | 実際のインスタンスフォームと質問を使用します。 アカウントのデフォルト設定は、すべての既存のインスタンス設定を置き換えるわけではありません |
| 管理者 | 星評価の設定 | 評価の表示方法はアカウントの設定によって異なります。評価はL1フィードバックとは異なります |
| 作成者/管理者 | 適応コンテンツと学習者オーディエンス | 適応型完了の更新に使用できるモジュールと実施要件を決定します |
| 作成者/管理者 | スキル、タグ、カタログラベル、翻訳、推薦基準 | フィルタは実際に設定された値を使用する必要があります。ロケールを要求しても変換は作成されません |

### テストレコードの準備

1. **作成者：**&#x200B;既知のモジュールを含むテストコースをパブリッシュし、意図したインスタンス設定を記録します。
2. **管理者：**&#x200B;テスト学習者グループと共有する有効なカタログに配置します。学習者のメンバーシップと登録ポリシーを確認してください。
3. **開発者：**&#x200B;は、セクション6のエンドポイントを使用して、コースIDとインスタンスIDを検出します。 IDを別のアカウントからコピーしないでください。
4. **管理者：**&#x200B;は、登録変更のテスト中に、**コース/選択したコース/学習者**&#x200B;と選択したインスタンスを確認します。
5. フィードバックの場合、**管理者**&#x200B;は、その特定のインスタンスに割り当てられているフォームとその有効な状態を確認します。 送信の場合、**作成者**&#x200B;はモジュールの種類とセッションの開始/送信設定を確認します。
6. 完了の更新テストには、承認されたアダプティブコンテンツを個別に使用します。 通常の完了したコースや制作トランスクリプトでは、このアクションをテストしないでください。

### UIとAPIの境界

UIは、これらの操作を超えて、オーサリング、一括登録、出席、グレーディング、レポート、ノミネーション、フィードバック管理、コンテンツプレビュー機能を提供できます。 UI機能を文書化されていないAPIリクエストに変換しないでください。 このガイドの軽量プレビューリソースは、プレーヤープレビューのコンテンツではなく、メタデータです。

## 認証領域と書き込みの安全性

アカウント領域とエンドポイントの付与に対して発行された有効なOAuthベアラートークンを使用します。 アプリケーションのOAuth付与、呼び出し元の有効なAPI役割、および個人のUI役割は異なります。 ワークフローに必要なアクセス権のみを付与します。

<a id="test-in-the-swagger-api-reference"></a>

### Swagger APIリファレンスのテスト

| アカウント領域 | Swagger APIリファレンス | APIホスト |
| --- | --- | --- |
| 米国 | [US Swagger API参照を開く](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| EU | [EU Swagger API参照を開く](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [APAC Swagger API参照を開く](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| フランス | [France Swagger API参照を開く](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

アカウントに割り当てられた参照とホストを使用します。 上記のリンクは地域参照を選択します。アカウントを移動したり、地域間リクエストを承認したりすることはありません。

1. **役割を選択**&#x200B;で、操作に&#x200B;**学習者**&#x200B;または&#x200B;**管理者**&#x200B;を選択します。 「**許可**」を選択し、対応するアカウント/ユーザーを許可します。 セレクターは、既存のトークンの権限ではなく、表示されているエンドポイントを変更します。
2. **学習目標**&#x200B;を展開し、メソッドとパスを開いて、必要なIDとクエリ値を入力します。 第6条の検出エンドポイントを使用してIDを取得します。
3. JSON本文を持つ操作の場合は、サンプル値を置き換えた後、個別のJSONサンプルのみをbodyフィールドにペーストします。 クエリのみのリクエストまたは本文なしのリクエストの場合は、本文を空白のままにします。
4. 「**Try it Out!**」を選択します。 これは本当のリクエストを送ります。 テストアカウントとテスト学習者を使用して変更を行います。
5. Inspect **リクエストURL**、生成された&#x200B;**Curl**&#x200B;の値、応答のステータス、および応答の本文。 地域ホストと正確な方法/パス/クエリを確認します。
6. 要求URL、カール、スクリーンショット、または応答を共有する前に、アクセストークン、署名済みURL、個人データ、およびアカウントに依存する情報を墨消しします。 Curl値は診断出力であり、このガイドで必要なスニペットではありません。

### ヘッダー

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

上の例はreadです。 JSON本文のPOSTまたはPATCHの場合、エンドポイントの例に示すように、`Content-Type: application/vnd.api+json;charset=UTF-8`も設定します。 これらのワークフローでは、GET、DELETE、ブックマーク、完了の更新、管理者の登録作成にJSON本文は必要ありません。

### プライバシーと最小権限

- ログイン済みの登録済み学習者に対しては、学習者APIを使用します。 学習者トークンを無関係な訪問者と共有したり、デベロッパーガイドを匿名APIアクセスと見なしたりしないでください。
- ブラウザーバンドル、モバイルパッケージ、URL、分析、およびクライアントに表示されるログから管理者の資格情報を削除します。 任意のターゲットユーザーまたはLO IDをadminトークンの下に転送する前に、認証を強制します。
- 登録、進捗状況、成績、フィードバック、提出、バッジ、および含まれるユーザーレコードは、個人情報である場合があります。 承認されたデータのみを返し、ストレージとログ記録を最小限に抑えます。
- コンテンツ、ダウンロード、提出、証明、起動に関するURLは、大文字と小文字を区別して扱ってください。 永続的な匿名リンクとして公開したり、再利用したりしないでください。
- `include`は応答の拡張を変更します。関連するユーザーデータの共有に対するアクセス権または同意は付与されません。

### 意図的に変更する

1. 変更前に、LO、インスタンス、および既存の登録を読み取ります。 アプリケーションに目的のターゲットとアクションを記録します。
2. そのエンドポイントについて文書化されている書き込み可能なフィールドのみを使用してください。 GET応答全体をPATCHとして返信しないでください。
3. 変更を1回送信します。 タイムアウトが終わったら、繰り返すかどうかを決める前にターゲットを読みます。登録、送信、フィードバック、評価、完了の変更を盲目的に再試行しないでください。
4. JSONの解析を試みることなく、成功した空のボディを処理します。 エンドポイントについて説明されているサポートされているフォローアップ読み取りにより、変更された状態を確認します。
5. コースインスタンスの切り替え後、返された登録IDを保持し、以降のアクションで使用します。 以前のIDは、履歴コンテキストとしてのみ保持してください。
6. 意図的な学習者ワークフローのために適応完了更新を予約します。 完了ステータスを削除して進捗状況を更新できますが、進捗状況を報告するGETではありません。

## 「回答を依頼」ページの番号と次の項目を含む

### シェイプをリクエスト

| ワークフロー | シェイプをリクエスト | 基本ルール |
| --- | --- | --- |
| 読み取り専用LOクエリ | フラットなJSONフィルターキーと配列 | `data.attributes`ラッパーがありません。URLコントロールには、カーソル、ページサイズ、および並べ替えが含まれます |
| 学習者コース/資格認定/作業計画書の登録 | クエリ内の`loId`と`loInstanceId`、**本文なし** | NULL以外のJSON本文は適用できません。 コースの場合、`allowMultiEnrollment`はオプションで、デフォルトは`true`です |
| 柔軟な学習プログラムの登録と更新 | フラット`enroll`マップ | コースIDは選択したコースインスタンスIDにマップされます。柔軟なプログラムワークフローを使用します |
| コースインスタンスの切り替え | `PATCH /enrollments?enrollmentId=...`のフラット`enroll`マップ | 同じコースに対して異なる1つのターゲットインスタンスのみ |
| 外部資格認定による証明 | JSON:API-style `data.id`、`type`、`attributes.url` | `learningObjectInstanceEnrollment`を使用してください。これはコースの進捗PATCHではありません |
| アクティビティ提出 | JSON:API-styleモジュールID/型および`attributes.submissionUrl` | コンテンツ`resource` IDではなく`learningObjectResource`を使用する |
| L1フィードバック | `questions`属性と`score`属性を持つJSON:API-style `feedback` | 現在のインスタンスフォームと完了済みの適格登録を使用 |
| 星評価 | フラット`rating` 整数 | ラップされた登録またはL1フィードバックペイロードではなく、1 ～ 5 |
| 管理者の登録の作成 | クエリパラメーター； **本文なし** | `allowMultiEnrollment`を明示的に選択してください。既定値はfalseです |
| 管理者登録PATCH | `attributes.lastAccessDate`を使用したJSON:API-style登録 | コースコンテンツアクセス終了日のみ |
| ブックマーク、登録解除、完了更新 | **ボディがありません** | 正確な方法/パスとフォローアップ読み取りを使用 |

### 応答シェイプ

ほとんどのリソース読み取りは、`data`、`attributes`および`relationships`を使用します。 リストには`data[]`があります。詳細には、`data`の下に1つのリソースがあります。 展開されたリソースはトップレベル`included[]`にあり、リンケージ内の入れ子になった完全なオブジェクトではありません。 具体例はイラストの短縮表記であり、完全なフィールドや州の保証ではありません。

| 操作 | 反応解釈 |
| --- | --- |
| LO/カタログメンバーシップチェック | パブリックコースIDをブール値にマッピングする直接オブジェクト。`data`ラッパーがありません |
| キャンセル待ちの位置 | Raw番号テキストです。`-1`は有効なキャンセル待ちの結果を確立するには十分ではありません |
| 評価 | 小さいオブジェクト（オプションで`awardedPoints`）。登録ではありません |
| しおり | 本文が空のHTTP 201 |
| L1フィードバックの送信 | 本文が空のHTTP 204 |
| アクティビティの送信と完了の更新 | 本文が空のHTTP 200 |
| 登録解除 | 空の本文です。JSONリソースは必要ありません。 |

### ページ割り当てと並べ替え

| 操作 | ページング | 正しく続行 |
| --- | --- | --- |
| GET /learningObjects | カーソル | 最初に`page[cursor]`を省略します。ロール、フィルター、並べ替えを保持し、続行するときに含めます |
| POST /learningObjects/query | カーソル | 同じフィルター本体とコントロールでPOSTを繰り返し、返されたカーソルを追加します。次のリンクだけでは本体は移動しません |
| 学習者/管理者登録リスト | カーソル | 同じターゲットユーザーおよび`filter.loTypes`で返された継続を使用します |
| GET /推奨事項 | カーソル | `filter.recType`、LOの種類、および`strip`を変更せずに保持 |
| GETの競合セッション | オフセット | `page[offset]=0`から開始し、`page[limit]=10`を使用して、指定された場所で次のリンクに従います |
| GET relatedLO | 上位N `limit` | デフォルトは5です。recommendations/related-program modes cap results at 10; this is not cursor paging |
| プレビュー、メンバーシップ、および詳細操作 | なし | 別のエンドポイントからページングスキームを追加しないでください |

新しい同期の実行のために新しいスキャンを開始します。 **カーソルは、永続的な同期チェックポイント、安定したスナップショット、1回限りのフィードまたは削除ストリームではありません。** リクエストのコンテキストを変更した後は、カーソルを編集/デコードしたり、再開したりしないでください。 返された継続と診断を確認します。リソースタイプとIDで重複除外し、繰り返されるカーソルループを停止します。

`GET /learningObjects`の既定値は`filter.loTypes=course`と`sort=name`です。 学習者の期日または登録日の並べ替えには、明示的な`filter.learnerState=enrolled,started,completed`のサブセットが必要です。暗黙的なセットには、`notenrolled`も含まれます。 管理者`dueDate`は、許可された値の一覧に含まれていますが、使用できる順序ではありません。 すべてのソートトークンにマイナス記号を追加するのではなく、エンドポイントルールに従います。

### 制限

| 入力 | ルール |
| --- | --- |
| 標準の開始ページサイズ | 10 |
| 注釈付きのLO/登録/推奨リストに含まれるもの： | 最大100、ポータブル例には10を使用 |
| 同じリストに空でないinclude | 最大10 |
| conflictingSessions | 最大ページサイズ10、含めるかどうかを指定。オフセットは負でない値にする必要があります |
| 標準の明示的IDバッチ | 送信された値の最大数は10です。重複しても上限は増えません |
| バッチのプレビュー | 最大100件の送信済みLO ID |
| Visible-catalogメンバーシップバッチ | 最大10件のコースIDが送信されました |
| 各点線のインクルードパス | 最大7つのセグメント |
| 学習者のLO検索でのsortLanguage | 最大4つの値 |
| 高度なタグ/ラベル式 | 最大で10行および20行のORの代替 |

含めないページを大きくしても、`ids`キャップは表示されません。 100レコードのリクエストにincludeを追加すると、リクエストが無効になる場合があります。最初にページを10に減らします。 正のページサイズを使用してください。 明示的ID読み取りは、すべての検索フィルターとの任意の交差ではなく、直接参照を選択します。

<a id="use-include-to-retrieve-related-information"></a>

### 操作とロールによるサポートを含める

includeは、パブリッシュされている場所でのみ使用します。 リレーションシップを含む応答では、書き込みに対するサポートが追加されません。 未公開とは、そのパラメータに依存しないことを意味します。サポートされていないパラメータがすべて同じ方法で拒否されることをアサートするものではありません。

| # | 操作 | 学習者 | 管理者 | さらに深い拡張 | Inspectへのリンク |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /learningObjects` | サポート | サポート | `instances`、その後`instances,skills.skillLevel.skill` | `data[].relationships.instances.data[]` |
| 2 | `GET /learningObjects/{id}` | サポート | サポート | `instances`、その後`instances.loResources.resources,skills.skillLevel.skill` | `data.relationships.instances.data[]` |
| 3 | `POST /learningObjects/query` | サポート | サポートされていない役割 | `instances`、その後`instances,skills.skillLevel.skill` | `data[].relationships.skills.data[]` |
| 4 | `GET /learningObjects/isMemberOfVisibleCatalogs` | 未公開 | サポートされていない役割 | この操作には含めないでください。文書化されたフォローアップの読み取りを使用してください。 | 指定されたプライマリ応答または成功した空の本文を読み取ります。 |
| 5 | `GET /learningObjects/{id}/relatedLOs` | サポート | サポートされていない役割 | `instances`、その後`instances.badge` | `data[].relationships.instances.data[]` |
| 6 | `GET /learningObjects/{loId}/applicableCertification` | サポート | サポートされていない役割 | `instances`、その後`subLOs.instances` | `data.relationships.subLOs.data[]` |
| 7 | `GET /learningObjects/{loId}/instances/{loInstanceId}` | サポート | サポート | `loResources`、その後`loResources.resources` | `data.relationships.loResources.data[]` |
| 8 | `GET /learningObjects/{loId}/instances/{loInstanceId}/conflictingSessions` | サポート | サポートされていない役割 | `learningObjectResource`、その後`learningObjectResource.resources` | `data[].relationships.learningObjectResource.data` |
| 9 | `GET /learningObjects/{loId}/instances/{loInstanceId}/l1Feedback` | 未公開 | サポートされていない役割 | この操作には含めないでください。文書化されたフォローアップの読み取りを使用してください。 | 指定されたプライマリ応答または成功した空の本文を読み取ります。 |
| 10 | `POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion` | 未公開 | サポートされていない役割 | この操作には含めないでください。文書化されたフォローアップの読み取りを使用してください。 | 指定されたプライマリ応答または成功した空の本文を読み取ります。 |
| 11 | `GET /learningObjects/{loId}/instances/{loInstanceId}/summary` | 未公開 | 未公開 | この操作には含めないでください。文書化されたフォローアップの読み取りを使用してください。 | 指定されたプライマリ応答または成功した空の本文を読み取ります。 |
| 12 | `GET /preview/learningObjects` | 未公開 | サポートされていない役割 | この操作には含めないでください。文書化されたフォローアップの読み取りを使用してください。 | 指定されたプライマリ応答または成功した空の本文を読み取ります。 |
| 13 | `GET /preview/learningObjects/{id}` | 未公開 | 未公開 | この操作には含めないでください。文書化されたフォローアップの読み取りを使用してください。 | 指定されたプライマリ応答または成功した空の本文を読み取ります。 |
| 14 | `GET /recommendations` | サポート | サポートされていない役割 | `learningObject`、その後`learningObject.instances` | `data[].relationships.learningObject.data` |
| 15 | `POST /learningObjects/{id}/bookmark` | 未公開 | サポートされていない役割 | この操作には含めないでください。文書化されたフォローアップの読み取りを使用してください。 | 指定されたプライマリ応答または成功した空の本文を読み取ります。 |
| 16 | `DELETE /learningObjects/{id}/bookmark` | 未公開 | サポートされていない役割 | この操作には含めないでください。文書化されたフォローアップの読み取りを使用してください。 | 指定されたプライマリ応答または成功した空の本文を読み取ります。 |
| 17 | `PATCH /learningObjects/{id}/loResources/{loResourceId}` | 未公開 | サポートされていない役割 | この操作には含めないでください。文書化されたフォローアップの読み取りを使用してください。 | 指定されたプライマリ応答または成功した空の本文を読み取ります。 |
| 18 | `GET /enrollments` | サポート | サポートされていない役割 | `learningObject`、その後`loInstance,loResourceGrades.loResource` | `data[].relationships.learningObject.data` |
| 19 | `POST /enrollments` | 未公開 | サポートされていない役割 | この操作には含めないでください。文書化されたフォローアップの読み取りを使用してください。 | 指定されたプライマリ応答または成功した空の本文を読み取ります。 |
| 20 | `PATCH /enrollments` | 未公開 | サポートされていない役割 | この操作には含めないでください。文書化されたフォローアップの読み取りを使用してください。 | 指定されたプライマリ応答または成功した空の本文を読み取ります。 |
| 21 | `GET /enrollments/{id}` | サポート | サポートされていない役割 | `loInstance`、その後`loResourceGrades.loResource.resources` | `data.relationships.loResourceGrades.data[]` |
| 22 | `PATCH /enrollments/{id}` | 未公開 | サポートされていない役割 | この操作には含めないでください。文書化されたフォローアップの読み取りを使用してください。 | 指定されたプライマリ応答または成功した空の本文を読み取ります。 |
| 23 | `DELETE /enrollments/{id}` | 未公開 | サポートされていない役割 | この操作には含めないでください。文書化されたフォローアップの読み取りを使用してください。 | 指定されたプライマリ応答または成功した空の本文を読み取ります。 |
| 24 | `POST /enrollments/{id}/l1Feedback` | 未公開 | サポートされていない役割 | この操作には含めないでください。文書化されたフォローアップの読み取りを使用してください。 | 指定されたプライマリ応答または成功した空の本文を読み取ります。 |
| 25 | `PATCH /enrollments/{id}/rate` | 未公開 | サポートされていない役割 | この操作には含めないでください。文書化されたフォローアップの読み取りを使用してください。 | 指定されたプライマリ応答または成功した空の本文を読み取ります。 |
| 26 | `GET /enrollments/{id}/waitlistPosition` | 未公開 | サポートされていない役割 | この操作には含めないでください。文書化されたフォローアップの読み取りを使用してください。 | 指定されたプライマリ応答または成功した空の本文を読み取ります。 |
| 27 | `GET /users/{id}/enrollments` | サポートされていない役割 | サポート | `learningObject`、その後`loInstance.badge` | `data[].relationships.loInstance.data` |
| 28 | `POST /users/{id}/enrollments` | サポートされていない役割 | 未公開 | この操作には含めないでください。文書化されたフォローアップの読み取りを使用してください。 | 指定されたプライマリ応答または成功した空の本文を読み取ります。 |
| 29 | `GET /users/{id}/enrollments/{enrollmentId}` | サポートされていない役割 | サポート | `loInstance`、その後`loInstance.badge` | `data.relationships.loInstance.data` |
| 30 | `PATCH /users/{id}/enrollments/{enrollmentId}` | サポートされていない役割 | 未公開 | この操作には含めないでください。文書化されたフォローアップの読み取りを使用してください。 | 指定されたプライマリ応答または成功した空の本文を読み取ります。 |
| 31 | `DELETE /users/{id}/enrollments/{enrollmentId}` | サポートされていない役割 | 未公開 | この操作には含めないでください。文書化されたフォローアップの読み取りを使用してください。 | 指定されたプライマリ応答または成功した空の本文を読み取ります。 |

`loResources`を含むLOリスト/クエリモジュールパスは制限されています。 モジュールやコンテンツの拡張には、以下のようにLO **detail**&#x200B;またはインスタンスの詳細を使用します。 管理者のLO/インスタンスの応答は、単に要求しても学習者の`enrollment`関係を取得できません。

### JSONリンケージの正確な読み取り

| 質問 | JSONロケーション |
| --- | --- |
| プライマリの種類とID | `data.type`と`data.id`。各`data[index]`を使用してリストを作成します。 |
| スカラー/ローカライズされたフィールド | `data.attributes`または一致する含まれるリソースの`attributes` |
| 1つの関連付け | `data.relationships.<name>.data` （`{type,id}`オブジェクトまたはnull） |
| 対多関連付け | `data.relationships.<name>.data[]`。関連オブジェクトが完了していません |
| 展開されたオブジェクト | **型とIDの両方**&#x200B;で一致した最上位レベル`included[]` |
| モジュールコンテンツ | インスタンス`relationships.loResources.data[]`、モジュール`relationships.resources.data[]` |
| 学習者モジュールの結果 | 登録`relationships.loResourceGrades.data[]`、次に等級`relationships.loResource.data` |
| 獲得バッジの獲得リソース | `userBadge.relationships.model.data`および`attributes.modelType` |

### 詳しい電話で始める

この学習者のリクエストは含まれておらず、`learner:read`が必要です。

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341",
    "type": "learningObject",
    "attributes": {
      "loType": "course",
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Fundamentals"
        }
      ]
    }
  }
}
```

`data.id`と`data.attributes.localizedMetadata[].name`を読み取ります。 省略された例では、リンクが省略されています。 この省略は、例やスキルが存在しないという証拠ではありません。 同じロールモデルをInspectし、必要なサポートされているリレーションシップをリクエストします。

### 1つの関連付けを追加

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341",
    "type": "learningObject",
    "attributes": {
      "loType": "course",
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Fundamentals"
        }
      ]
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:77341_88001",
            "type": "learningObjectInstance"
          }
        ]
      },
      "skills": {
        "data": [
          {
            "id": "course:77341_4101",
            "type": "learningObjectSkill"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "course:77341_88001",
      "type": "learningObjectInstance",
      "attributes": {
        "isDefault": true,
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Default Instance"
          }
        ]
      },
      "relationships": {
        "loResources": {
          "data": [
            {
              "id": "course:77341_88001_99001_0",
              "type": "learningObjectResource"
            }
          ]
        }
      }
    }
  ]
}
```

`data.relationships.instances.data[0]`を読み取りました。このペアは`(learningObjectInstance, course:77341_88001)`です。 `included`内の任意の場所でペアを検索します。 `included[0]`に依存したり、`data.attributes`内のインスタンスを検索したりしないでください。 この短縮された例では、追加のスキルリンケージは含まれるスキルレコードではありません。

### モジュールのコンテンツとスキルの拡張

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances.loResources.resources,skills.skillLevel.skill
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341",
    "type": "learningObject",
    "attributes": {
      "loType": "course",
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Fundamentals"
        }
      ]
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:77341_88001",
            "type": "learningObjectInstance"
          }
        ]
      },
      "skills": {
        "data": [
          {
            "id": "course:77341_4101",
            "type": "learningObjectSkill"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "course:77341_88001",
      "type": "learningObjectInstance",
      "attributes": {
        "isDefault": true,
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Default Instance"
          }
        ]
      },
      "relationships": {
        "loResources": {
          "data": [
            {
              "id": "course:77341_88001_99001_0",
              "type": "learningObjectResource"
            }
          ]
        }
      }
    },
    {
      "id": "course:77341_88001_99001_0",
      "type": "learningObjectResource",
      "attributes": {
        "resourceType": "Activity",
        "loResourceType": "Content",
        "submissionEnabled": true
      },
      "relationships": {
        "resources": {
          "data": [
            {
              "id": "course:77341_88001_99001_0_resource",
              "type": "resource"
            }
          ]
        }
      }
    },
    {
      "id": "course:77341_88001_99001_0_resource",
      "type": "resource",
      "attributes": {
        "name": "Security Review Activity",
        "locale": "en-US"
      }
    },
    {
      "id": "course:77341_4101",
      "type": "learningObjectSkill",
      "relationships": {
        "skillLevel": {
          "data": {
            "id": "4101_2",
            "type": "skillLevel"
          }
        }
      }
    },
    {
      "id": "4101_2",
      "type": "skillLevel",
      "attributes": {
        "name": "Practitioner"
      },
      "relationships": {
        "skill": {
          "data": {
            "id": "4101",
            "type": "skill"
          }
        }
      }
    },
    {
      "id": "4101",
      "type": "skill",
      "attributes": {
        "name": "Cloud Security"
      }
    }
  ]
}
```

1. LOの`instances`リンケージを、含まれる`learningObjectInstance`と一致させます。
2. そのインスタンスから、`relationships.loResources.data[]`を`learningObjectResource`に解決します。 アクティビティの送信に使用するモジュールIDです。
3. モジュールから`relationships.resources.data[]`を`resource`に解決します。 リソースの名前、ロケール、および該当するコンテンツ/配信フィールドを読み取ります。
4. 個別に、LOの`skills`リンケージを`learningObjectSkill`、`skillLevel`、`skill`に解決します。 一致したスキルの`attributes.name`を読み取ります。
5. プライマリ・アレイと組み込みアレイを別々に保持します。 深い回答でも、トップレベルのコレクションが1つ含まれています。

管理者の詳細呼び出しで使用できるコンテンツやスキルのパスは`admin:read`です。 公開されたフィールドは学習者コンテキストとは異なります。学習者のみの登録関係や、学習者が試行するすべてのフィールドが表示されるわけではありません。

### 登録の進行状況を展開

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213?include=loResourceGrades
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213?include=loResourceGrades.loResource.resources
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

クリーンコールで開始し、`data.relationships.loResourceGrades.data[]`を確認してから、`(learningObjectResourceGrade,id)`までに各グレードを解決してください。 存在する場合は、`attributes.progressPercent`、`completed`、`hasPassed`、およびスコアフィールドを読み取ります。 その`loResource`リレーションシップに従って、モジュールを識別します。 インスタンスの設定済みバッジ、モジュール名、またはメンバーシップのみから完了を推測しないでください。

### 多形バッジモデルの処理

登録は`learnerBadge`にリンクできます。 報奨の収益リソースを検査するには、最初に`include=learnerBadge`を要求し、次に`include=learnerBadge.model`を要求します。

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "relationships": {
      "learnerBadge": {
        "data": {
          "id": "example-earned-badge-id",
          "type": "userBadge"
        }
      }
    }
  },
  "included": [
    {
      "id": "example-earned-badge-id",
      "type": "userBadge",
      "attributes": {
        "modelType": "learningObject"
      },
      "relationships": {
        "model": {
          "data": {
            "id": "course:77341",
            "type": "learningObject"
          }
        }
      }
    },
    {
      "id": "course:77341",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Cloud Security Fundamentals"
          }
        ]
      }
    }
  ]
}
```

最初にバッジリンケージを一致させ、次に`relationships.model.data`を一致させます。 `learningObject`モデルは、`instances`や`skills`などのLO関係に従うことができます。 `skillLevel`モデルは代わりに`skill`または`badge`に従います。 `modelType`は属性のヒントであり、インクルードセグメントではありません。また、リンケージの正確な型の代用でもありません。 獲得したすべてのバッジにスキルレベルの分岐を適用しないでください。

### リンケージの欠落および無効なパス

- クリーンな呼び出しの`included`キーが正常ではありません。 リンケージが見つからない場合、関連オブジェクトが存在しないことを証明することはできません。
- リンケージが存在するが、関連オブジェクトが使用できない場合は、属性を作成するのではなく、未解決のままにします。
- JSONコンテナーではなく、リレーションシップ名を使用してください： `instances.loResources`はパスです。`data.relationships.instances`と`included.instances`はパスではありません。
- `localizedMetadata`、`catalogs`、`questions`および通常のスカラーフィールドは属性であり、含めるために追加する関係ではありません。
- 有効なパスは、アカウントの権限、ライフサイクル、適応モジュールの表示、構成の欠落などを上書きしません。 関連するコレクションは、無制限の完全な書き出しの約束ではありません。
- 新しい最初のページのリクエストに含めるパスを変更した後、継続のためにそれらを変更しないでおきます。 POST問い合わせを呼び出すときに正しい本文を維持する。
- セクション39の`MODEL_PATH_DOESNT_EXIST`、`TOO_LONG_MODEL_PATH`、`BAD_REQUEST`および`PAGE_LIMIT_OVER_MAX`に関連する手順を使用します。

## 識別子リソースフィールドとリレーションシップ

### 別のエンドポイントを呼び出す前にIDを取得する

すべてのサンプル識別子は架空のものです。 トークンが要求を行っているアカウントで返されるIDを使用します。 これらは文字列として扱い、正確に保持し、パス/クエリ値をエンコードします。 別のリソースのIDを作成するために、接頭辞を分割、連結、または変更しないでください。

| 識別子または入力 | 検出エンドポイント | 使い方 |
| --- | --- | --- |
| パブリックLO ID | `GET /learningObjects?filter.loTypes=course,learningProgram,certification,jobAid` | data[].idを読み取ります。目的の属性.loTypeを選択します。 また、親/子IDは、subLOまたはprerequisiteLOリンケージから取得することもできます。 |
| ルート証明書ID | `Learner GET /learningObjects/{certificationId}` | data.attributes.rootCertificationIdを読み取り、正確なパブリックIDをapplicableCertificationに渡します。 最新のバージョン番号からルートを推測しないでください。 |
| インスタンス ID | `GET /learningObjects/{id}?include=instances` | 含まれる型learningObjectInstanceに対してdata.relationships.instances.data[]を解決します。 意図するスケジュールと状態を確認します。 |
| 登録 ID | `Learner GET /enrollments; Admin GET /users/{id}/enrollments` | data[].idを読み取りました。 filter.loTypesは意図的に設定します。デフォルトはcourseです。 LOプライマリ登録関係は、すべての複数登録とは異なります。 学習者の追加登録の場合は、学習者リストで`includeMultiInstanceEnrollments=true`を送信するか、登録作成時に返されたIDを保持します。 |
| 対象ユーザーID | `GET /user for self; authorized Admin GET /users for another learner` | メールや表示名ではなく、返されたユーザーIDを使用します。 管理者が選択したパスでは、トークンの所有者は変更されません。 |
| モジュール/ LOリソースID | `LO detail with include=instances.loResources` | 選択したインスタンスloResourcesリンケージに従います。リソースIDではなく、learningObjectResource IDを使用します。 |
| コンテンツリソースID | `LO detail with include=instances.loResources.resources` | モジュールリソースとリソースの関係を解決します。 ローカライズされたリソースまたは配信リソースがモジュールと異なります。 |
| リソース等級ID | `Learner GET /enrollments/{id}?include=loResourceGrades` | learningObjectResourceGradeリンケージを読み取ります。 loResourceに従って、グレードIDを分割するのではなく、モジュールを特定します。 |
| 設定済みバッジID | `LO detail with include=instances.badge; or skills.skillLevel.badge` | タイプバッジを解決します。 これは定義であり、獲得された賞ではありません。 |
| 獲得済みバッジID | `Enrollment detail with include=learnerBadge; or the supported userBadges endpoints` | タイプuserBadgeを解決します。 そのモデル関係は、learningObjectまたはskillLevelをターゲットにすることができます。 |
| スキルおよびスキルレベルID | `GET /skills; GET /skills/{id}?include=levels; or LO detail include=skills.skillLevel.skill` | スキルAPIにスキルIDを使用します。 filter.skillNameの場合は名前を使用し、 filter.skill.levelの場合は、スキルレベルの複合IDではなく、設定されたレベル値を使用します。 |
| カタログ ID | `GET /catalogs in the matching authorized role` | 返されたカタログIDをfilter.catalogIdsで使用します。IDをリストしても、カタログの共有は追加されません。 |
| 内部/外部の作成者識別子 | `Learner LO detail authorDetails and the authors relationship` | クエリ作成者フィルターには、authorIdとそのauthorTypeを使用します。 外部の作成者の識別子は、自動的にはユーザーIDになりません。 |
| アナウンスグループID | `Learner GET /users/{userId}/userGroups?filter.announcedGroupsOnly=true` | アナウンスフィルタリングには、学習者が利用できるグループを使用します。任意の管理者グループを使用することはできません。 |
| カタログラベル値の識別子 | `Learner GET /data/filters?type=catalogLabel` | 返されたラベル値の識別子は、詳細ラベルフィルタで使用します。ラベルはカタログIDではありません。 |
| 構造化された場所のフィルター値 | `Learner GET /data/filters?type=structuredLocations` | 返された国、国、または国、都道府県または市区町村階層の値を使用してください。これは、教室の名前でも発明番号でもありません。 |
| 市区町村、タグ、スキル名のフィルター値 | `Learner GET /data with filter.cityName, filter.tagName or filter.skillName` | 正確に設定された文字列を使用します。 これらのフィルターは、オブジェクトIDではなく、名前を使用します。 |
| 推奨基準 | `Learner GET /recommendationProducts and GET /recommendationRoles` | クエリオブジェクトに設定済みの条件名/レベルを使用します。 |
| フィードバック質問ID | `GET /learningObjects/{loId}/instances/{loInstanceId}/l1Feedback` | data.attributes.questions[].questionIdと一致する型、必須、および範囲/テキストの設定を読み取ります。 |
| 部屋ID | `LO detail with include=instances.loResources.resources.room` | 返された場所のリソースルームリンケージを読み取ります。リソースの種類を複数化してルームエンドポイントを構築しないでください。 |

### パブリックLOの種類

| attributes.loType | 製品用語 | LO IDの例 |
| --- | --- | --- |
| course | コース | `course:77341` |
| learningProgram | 学習プログラム/学習パス | `learningProgram:9102` |
| certification | 資格認定 | `certification:2201` |
| 作業計画書 | 作業計画書 | `jobAid:8801` |

上のすべての行は、JSONリソースの種類`learningObject`を使用しています。 インスタンス、登録、LOリソース、およびコンテンツリソースは、それぞれ返されたIDとタイプを保持します。 次の例では、ID生成形式は確立されていません。

### コンテキスト内のフィールドの読み取り

- 応答属性は書き込み可能な要求フィールドではありません。 エンドポイントの個別の本文サンプルおよび書き込み規則を使用します。
- `duration`と`creditDuration`は異なるフィールドです。クレジット期間の単位は、アカウントに設定された用語に従います。 すべての期間をライブセッションの経過時間として再ラベル付けしないでください。
- LOの`enrollment`は学習者コンテキストであり、管理者名簿ではありません。 目的の学習者およびインスタンスの登録エンドポイントを使用します。
- `products`と`roles`は古い推奨属性です。新しい拡張には`recommendationProducts`と`recommendationRoles`のリレーションシップを使用してください。
- 省略、空、またはnullの関係は、含まれるオブジェクトが使用できないリンケージとは異なる処理が必要です。 セクション5のチュートリアルに従います。
- 起動/ダウンロード/プルーフURLは、認証または有効期限を運ぶことができます。 ドキュメントを公開したり、ドキュメントが永続的に有効であることを前提にしないでください。

### 応答フィールドの参照

### `learningObject`

以下のフィールドは、応答モデルを記述する権限ではなく、応答モデルを記述します。 リソースの種類、登録状態、アカウント設定、または使用可能な関係によって、返される値が決まります。 参照にモデルが存在しても、すべての操作がそのロールで使用できるわけではありません。

**意味の列のタグとプレフィックスを読み取っています。** `[enforced]`は、`enforcedFields`クエリパラメーターで要求しない限り、APIが応答から除外するフィールドをマークします。たとえば、`enforcedFields[learningObject]=catalogLabels` （1つのリソースの種類のフィールド名をコンマで区切ったリスト）などです。 タグ付きフィールドが要求されることなく返された場合は、オプションとして扱います。 `[DEPRECATED]`は、互換性のために保持されているフィールドをマークします。メモで指定された置換名を使用してください。 先頭の`name::`は、関連する値または入れ子になった値のリソースまたはオブジェクト型を示します。たとえば、`user::`は`user`リソースを意味します。

| 属性 | JSONの種類 | 公開されたモデルコンテキスト | 意味 |
| --- | --- | --- | --- |
| `adaptiveConfigs` | オブジェクトの配列 | 管理者 | [enforced] adaptiveConfig::コースに対するper-(module, user-group)アダプティブルールのフラットリスト。 各エントリは、loResourceを必須フラグを持つユーザーグループにバインドします。 管理者のみ。 |
| `analysisLaunchUrl` | string | 学習者 | 作業計画書のみ、loSubTypeがAI_COACHの場合のみ：以前に生成されたAIコーチ分析を表示するためのLTI再起動URL、またはまだ存在しない場合は空の文字列 |
| `authorDetails` | オブジェクトの配列 | 学習者 | 作成者：学習目標の作成者の詳細 |
| `authorNames` | 文字列の配列 | 学習者/管理者 | 学習目標の作成者名。 従来の作成者も含む |
| `bannerUrl` | string | 学習者/管理者 | 学習目標のバナーURL |
| `catalogLabels` | オブジェクトの配列 | 学習者/管理者 | [enforced] catalogLabel:：指定された学習目標に関連付けられたカタログラベル |
| `catalogs` | 文字列の配列 | 学習者/管理者 | カタログメンバーシップ属性。 カタログという名前のリレーションシップではなく、インクルードパスでもありません。 |
| `completionDateSameAsApprovalDate` | ブール値 | 学習者/管理者 | 学習目標の完了日 |
| `creditDuration` | BigDecimal | 学習者 | 学習目標のクレジット期間。 勘定科目の名称によって定義された単位を持つ未処理数値。 |
| `dateCreated` | string | 学習者/管理者 | 学習目標の作成日。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです |
| `datePublished` | string | 学習者/管理者 | 学習目標の公開日。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです |
| `dateUpdated` | string | 学習者/管理者 | 学習目標の変更日。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです |
| `downloadable` | ブール値 | 学習者/管理者 | 学習目標がダウンロード可能かどうかを示します。 |
| `duration` | integer | 学習者 | 学習目標の期間（秒）。 現在、このフィールドには、コース内のすべてのセルフペースモジュールの合計期間が表示されます。 |
| `effectiveModifiedDate` | string | 学習者/管理者 | 学習目標が変更された最終日付。 |
| `effectivenessData` | string | 学習者/管理者 | 学習目標の[実施]有効性データ |
| `effectivenessIndex` | integer | 学習者/管理者 | 学習目標の有効性の指標 |
| `enrollmentType` | string | 学習者/管理者 | 学習目標の登録タイプ。 セルフ登録、マネージャーによりノミネート、マネージャーによる承認、および自動登録 |
| `extensionOverrides` | オブジェクトの配列 | 学習者/管理者 | [enforced] nativeExtension:: LOの拡張機能のオーバーライド |
| `externalSkillNames` | 文字列の配列 | 学習者/管理者 | 学習目標に関連付けられた外部スキル名 |
| `gracePeriod` | integer | 学習者/管理者 | 認定の猶予 |
| `gradebookAllModules` | ブール値 | 学習者/管理者 | 成績表をコースのすべてのモジュールに適用するかどうか |
| `gradebookEnabled` | ブール値 | 学習者/管理者 | コースで成績表が有効になっているかどうか |
| `gradebookPassingScore` | integer | 学習者/管理者 | コースの成績表に対して設定された合格スコア |
| `gradebookVisibleLearner` | ブール値 | 学習者/管理者 | コースの学習者に成績表を表示するかどうか |
| `hasOptionalLoResources` | ブール値 | 学習者/管理者 | 指定されたLOのloResourceにオプションのモジュールが存在するかどうか |
| `hasPreview` | ブール値 | 学習者/管理者 | 学習目標にプレビューモジュールが含まれているかどうか |
| `imageUrl` | string | 学習者/管理者 | 学習目標のサムネイルURL |
| `instanceSwitchEnabled` | ブール値 | 学習者（コースのみ） | 学習者が別のインスタンスに切り替えられるかどうかをコースで指定します。 APIリファレンスには両方の役割のフィールドが一覧表示されますが、管理者の応答には含まれません |
| `isAdaptive` | ブール値 | 学習者/管理者 | LOがアダプティブかどうか |
| `isAlternateComplete` | ブール値 | 学習者 | LOが別のLOによって代替完了されたかどうか |
| `isBookmarked` | ブール値 | 学習者/管理者 | 学習目標がブックマークされているかどうか。 |
| `isEnhancedLP` | ブール値 | 学習者/管理者 | 学習プランが強化された学習目標かどうか |
| `isExternal` | ブール値 | 学習者/管理者 | 学習目標が内部か外部か |
| `isMqaEnabled` | ブール値 | 学習者/管理者 | 複数クイズ試行を有効にするかどうかを指定します |
| `isPrerequisiteEnforced` | ブール値 | 学習者/管理者 | 必須の学習目標の順序が学習目標に適用されるかどうか |
| `isSubLoOrderEnforced` | ブール値 | 学習者/管理者 | 学習目標にサブ学習目標の順序を適用するかどうか |
| `loFormat` | string | 学習者/管理者 | LOの配信タイプ（オンライン/ミックス済み/F2F/アクティビティ/VCなど） |
| `loResourceCompletionCount` | integer | 学習者/管理者 | コースを完了するために消費するローリソースの最小数 |
| `loSubType` | string | 学習者/管理者 | ONLINE、F2F、BLENDED、VC、ACTIVITYベースなどの学習目標のタイプ |
| `loType` | string | 学習者/管理者 | コース、学習プログラム、資格認定、作業計画書などの学習目標のタイプ |
| `localizedMetadata` | オブジェクトの配列 | 学習者/管理者 | ローカライズされたメタデータオブジェクト。 希望するロケールとその名前/説明を読み取ります。配列インデックスの0が希望する言語であると仮定しないでください。 |
| `moduleResetEnabled` | ブール値 | 学習者/管理者 | このアカウントのモジュール進行状況のリセットを有効にする |
| `modulesMandatory` | ブール値 | 学習者/管理者 | 資格認定に必須のモジュール |
| `multienrollmentEnabled` | ブール値 | 学習者（コースのみ） | コースで学習者に対して複数の登録インスタンスを許可するかどうか。 APIリファレンスには両方の役割のフィールドが一覧表示されますが、管理者の応答には含まれません |
| `prequisiteConstraints` | オブジェクトの配列 | 学習者/管理者 | 前提条件の制約。 prequisiteConstraintsスペルチェックは公開JSONキーです。 |
| `price` | 数値 | 学習者/管理者 | 学習目標の価格 |
| `products` | オブジェクトの配列 | 学習者/管理者 | [非推奨] [実施]推奨製品：: LOの推奨製品 |
| `rating` | オブジェクト | 学習者/管理者 | 評価：学習目標の評価 |
| `recurVersion` | integer | 学習者/管理者 | 資格認定の繰り返しバージョン |
| `recurred` | ブール値 | 学習者/管理者 | 資格認定が再発したかどうか |
| `recurringMonths` | integer | 学習者/管理者 | 資格認定の毎月 |
| `retireOn` | string | 学習者/管理者 | 学習目標が廃止された日付。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです |
| `roles` | オブジェクトの配列 | 学習者/管理者 | [非推奨] [実施] recommendationRole:: LOの推奨ロール |
| `rootCertificationId` | string | 学習者/管理者 | 資格認定チェーンの公開ルート資格認定ID。applicableCertificationの学習者の詳細結果を使用します。 |
| `sections` | オブジェクトの配列 | 学習者/管理者 | [強制]セクション：:: LPのセクション |
| `showAggregatedResources` | ブール値 | 学習者/管理者 | 学習パスレベルに集約された構成員のコースリソースを表示する |
| `state` | string | 学習者/管理者 | 学習目標の現在の状態。 有効な値はPublishedおよびExpiredです |
| `tags` | 文字列の配列 | 学習者/管理者 | 学習目標に関連付けられたタグ |
| `unenrollmentAllowed` | ブール値 | 学習者/管理者 | 学習者が自身の登録解除を許可されているかどうか |
| `uniqueId` | string | 学習者/管理者 | 作成者/管理者がlearningObjectに割り当てた一意のID |
| `whoShouldTake` | 文字列の配列 | 学習者/管理者 | LOを適用できるユーザーに関する説明。 これは現在、コースのみに限定されています |

| 関連付け | 公開されたモデルコンテキスト | 目標と意味 |
| --- | --- | --- |
| `alternateCompletions` | 学習者 | learningObject:：このLOが代替で完了したLO。 最新のLOのみを返します。 |
| `authors` | 学習者/管理者 | ユーザー：学習目標の作成者 |
| `enrollment` | 学習者 | learningObjectInstanceEnrollment::ユーザーのこの学習オブジェクトのプライマリ登録ID。 |
| `instances` | 学習者/管理者 | [enforced] learningObjectInstance:：学習目標に関連付けられたインスタンス |
| `prerequisiteLOs` | 学習者/管理者 | [enforced] learningObject:：学習目標の前提条件 |
| `recommendationProducts` | 学習者/管理者 | recommendationProduct:: LOの推奨製品 |
| `recommendationRoles` | 学習者/管理者 | recommendationRole:: LOの推奨製品 |
| `skills` | 学習者/管理者 | learningObjectSkill：学習目標に関連するスキル。 学習プログラムと資格認定の場合、すべてのsubLoスキルが付与されます。 |
| `subLOs` | 学習者/管理者 | [enforced] learningObject:：この学習目標に含まれるサブ学習目標です。 |
| `supplementaryLOs` | 学習者/管理者 | [enforced] learningObject:：学習目標の補助作業計画書のコンテンツ |
| `supplementaryResources` | 学習者/管理者 | [enforced]リソース：：学習目標の補足コンテンツ |

### `learningObjectInstance`

以下のフィールドは、応答モデルを記述する権限ではなく、応答モデルを記述します。 リソースの種類、登録状態、アカウント設定、または使用可能な関係によって、返される値が決まります。 参照にモデルが存在しても、すべての操作がそのロールで使用できるわけではありません。

| 属性 | JSONの種類 | 公開されたモデルコンテキスト | 意味 |
| --- | --- | --- | --- |
| `completionDeadline` | string | 学習者/管理者 | 学習目標インスタンスの完了期日。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです。 資格認定インスタンスの場合は、登録日から完了までの日数が表示されます。 |
| `dateCreated` | string | 学習者/管理者 | 学習目標インスタンスの作成日。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです |
| `enabledL1FeedbackForEachCourse` | ブール値 | 学習者/管理者 | 学習プログラムの各コースでL1フィードバックを有効にするかどうかは、コースレベルで適用される設定に従います |
| `enrollmentDeadline` | string | 学習者/管理者 | 学習目標インスタンスの登録期限。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです。 |
| `gamificationEnabled` | ブール値 | 学習者/管理者 | 学習目標インスタンスでゲーミフィケーションが有効になっているかどうか |
| `isAET` | ブール値 | 学習者 | AETインスタンス |
| `isDefault` | ブール値 | 学習者/管理者 | デフォルトの学習目標インスタンスかどうか |
| `isFlexible` | ブール値 | 学習者/管理者 | 学習者が使用可能なサブローインスタンスから選択できるかどうかを示します |
| `locale` | string | 学習者/管理者 | インスタンスに関連付けられたロケール |
| `localizedMetadata` | オブジェクトの配列 | 学習者/管理者 | ローカライズされたメタデータオブジェクト。 希望するロケールとその名前/説明を読み取ります。配列インデックスの0が希望する言語であると仮定しないでください。 |
| `seatLimit` | integer | 学習者/管理者 | 指定されたlearningObjectに割り当てられている最大シート数。 |
| `startDate` | string | 学習者/管理者 | 学習目標インスタンスの開始日。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです。 |
| `state` | string | 学習者/管理者 | 学習目標インスタンスの現在の状態。 有効な値はActiveとRetiredです |
| `timeZoneCode` | string | 学習者 | 学習目標インスタンスのタイムゾーンコード |
| `type` | string | 学習者/管理者 | type |
| `unenrollmentDeadline` | string | 学習者/管理者 | 学習目標インスタンスの登録解除期日。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです。 |
| `validity` | string | 学習者/管理者 | 学習目標の有効期間。 存在しない場合、有効性は永遠です。 形式は、 numberの後にdurationを指定します。 例：- 8d（8日）または12m（12か月）または1y（1年）など |

| 関連付け | 公開されたモデルコンテキスト | 目標と意味 |
| --- | --- | --- |
| `badge` | 学習者/管理者 | バッジ:：学習目標インスタンスに関連付けられたバッジ |
| `enrollment` | 学習者 | [enforced] learningObjectInstanceEnrollment::ユーザーのこの学習オブジェクトインスタンスの登録ID。 現在、このフィールドはコースに対してのみ使用できます。 |
| `l1FeedbackInfo` | 学習者/管理者 | feedbackInfo:: L1フィードバック情報 |
| `learningObject` | 学習者/管理者 | learningObject:：学習目標インスタンスに関連付けられた学習目標 |
| `loResources` | 学習者/管理者 | learningObjectResource:：学習目標インスタンスに関連付けられた学習目標リソース |
| `subLoInstances` | 学習者/管理者 | learningObjectInstance:：この学習目標インスタンスに関連付けられたサブ学習目標インスタンス |

### `learningObjectInstanceEnrollment`

以下のフィールドは、応答モデルを記述する権限ではなく、応答モデルを記述します。 リソースの種類、登録状態、アカウント設定、または使用可能な関係によって、返される値が決まります。 参照にモデルが存在しても、すべての操作がそのロールで使用できるわけではありません。

| 属性 | JSONの種類 | 公開されたモデルコンテキスト | 意味 |
| --- | --- | --- | --- |
| `completionDeadline` | string | 学習者/管理者 | 学習目標の登録の完了期日 |
| `dateCompleted` | string | 学習者/管理者 | 学習目標の登録が完了した日付。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです |
| `dateEnrolled` | string | 学習者/管理者 | 学習目標の登録の登録日。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです |
| `dateStarted` | string | 学習者/管理者 | 学習目標の登録の開始日です。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです |
| `enrollmentSource` | string | 学習者/管理者 | 学習目標登録のソース。 指定できる値はSELF_ENROLL、ADMIN_ENROLL、MGR_ENROLL、MGR_APPROVAL、AUTO_ENROLL、およびLMS_MIGRATIONです |
| `hasPassed` | ブール値 | 学習者/管理者 | [enforced]学習目標の登録に合格したかどうか |
| `lastAccessDate` | string | 学習者/管理者 | コンテンツアクセス終了日。 学習者が最後にコンテンツにアクセスした時刻ではありません。管理者のコースPATCHがこのフィールドを更新します。 |
| `previousExpiryDate` | string | 学習者/管理者 | 証明書の[実施]前の有効期限 |
| `previousState` | string | 学習者/管理者 | 以前の証明書の状態を[実施] |
| `progressPercent` | integer | 学習者/管理者 | [強制]学習目標登録の進捗率 |
| `purchasedPrice` | 数値 | 学習者/管理者 | 学習目標の購入価格 |
| `rating` | 数値 | 学習者/管理者 | 学習者から提供された学習目標の[実施]評価 |
| `score` | 数値 | 学習者/管理者 | この学習目標の登録で[実施]のスコアが達成されました |
| `state` | string | 学習者/管理者 | 学習目標登録の現在の状態。 取り得る値は、 STARTED 、 ENROLLED 、 WAITING 、 PENDING_APPROVAL 、 PENDING_ACCEPTANCE 、 COMPLETED 、 EXPIRED 、 REJECTED 、 EXPIRINGです |
| `url` | string | 学習者/管理者 | 外部資格認定の証明URL。 学習者の校正提出では、この公開鍵を使用します。 |

| 関連付け | 公開されたモデルコンテキスト | 目標と意味 |
| --- | --- | --- |
| `learner` | 学習者/管理者 | ユーザー：学習目標登録の学習者ID |
| `learnerBadge` | 学習者/管理者 | userBadge：学習目標の登録に関連付けられたバッジ |
| `learningObject` | 学習者/管理者 | learningObject:：学習目標登録の学習目標ID |
| `loInstance` | 学習者/管理者 | learningObjectInstance:：学習目標登録用の学習目標インスタンス |
| `loResourceGrades` | 学習者/管理者 | [enforced]learningObjectResourceGrade:：この学習オブジェクトに対して有効な学習オブジェクトリソースのグレードIDです。 コースでのみ使用できます。 |

### `learningObjectResource`

以下のフィールドは、応答モデルを記述する権限ではなく、応答モデルを記述します。 リソースの種類、登録状態、アカウント設定、または使用可能な関係によって、返される値が決まります。 参照にモデルが存在しても、すべての操作がそのロールで使用できるわけではありません。

| 属性 | JSONの種類 | 公開されたモデルコンテキスト | 意味 |
| --- | --- | --- | --- |
| `analysisLaunchUrl` | string | 学習者 | 作業計画書のみ、loSubTypeがAI_COACHの場合のみ：以前に生成されたAIコーチ分析を表示するためのLTI再起動URL、またはまだ存在しない場合は空の文字列 |
| `checklistComment` | string | 学習者 | チェックリスト評価に対するレビュー担当者のコメント |
| `checklistEvaluationStatus` | string | 学習者/管理者 | チェックリスト評価ビューのステータス。 PENDING、PASSED、FAILED |
| `creditDuration` | BigDecimal | 学習者/管理者 | モジュールまたはセッションのクレジット期間。 勘定科目の名称によって定義された単位を持つ未処理数値。 |
| `externalReporting` | ブール値 | 学習者/管理者 | trueの場合、Primeでの再生時にモジュールがレポート情報を送信しません |
| `hasContentDrivenAttemptTracking` | ブール値 | 学習者/管理者 | リソースでコンテンツ駆動試行の追跡が有効になっているかどうか |
| `isChecklistMandatory` | ブール値 | 学習者/管理者 | リソースタイプが「ACTIVITY」で、リソースの「サブタイプ」が「CHECKLIST」の場合、チェックリストタイプは「必須」または「非必須」のいずれかになります |
| `isExpiredSubmission` | ブール値 | 学習者 | 送信が期限切れの場合 |
| `launchMode` | string | 学習者/管理者 | モジュール起動モード：プレーヤー内でEMBEDが起動し、新しいウィンドウでPOPUPが起動します。 |
| `learnerAttemptInfo` | オブジェクト | 学習者 | learnerAttemptInfo：指定されたloResource内の学習者に関する情報を試行します |
| `loResourceType` | string | 学習者/管理者 | 学習目標リソースのタイプ。 設定可能な値は、コンテンツ、事前作業、事前テスト、テストアウトです |
| `localizedMetadata` | オブジェクトの配列 | 学習者/管理者 | ローカライズされたメタデータオブジェクト。 希望するロケールとその名前/説明を読み取ります。配列インデックスの0が希望する言語であると仮定しないでください。 |
| `mandatory` | ブール値 | 学習者 | LOResourceが必須かどうか |
| `multipleAttempt` | オブジェクト | 学習者/管理者 | multipleAttempt::モジュールの情報を複数試行しました |
| `multipleAttemptEnabled` | ブール値 | 学習者/管理者 | モジュールレベルで複数試行を有効にするかどうかを指定します。 |
| `previewEnabled` | ブール値 | 学習者/管理者 | プレビューモジュールであるかどうか |
| `resourceSessionState` | string | 学習者 | 学習者がリソースセッションのキャンセル待ちの場合にのみ表示されます。 |
| `resourceSubType` | string | 学習者/管理者 | 活動のタイプ。 有効な値はNone、Submissionです |
| `resourceType` | string | 学習者/管理者 | リソースのタイプ。 設定可能な値は、ELEARNING、ACTIVITY、F2F、VCです |
| `sessionRecordingInfo` | オブジェクトの配列 | 学習者/管理者 | sessionRecordingInfo:セッション記録の詳細。 |
| `showChecklistComment` | ブール値 | 学習者 | レビュー担当者のコメントを学習者に表示するかどうか |
| `showReviewerNameToLearner` | ブール値 | 学習者 | 学習者にレビューアーの名前を表示するかどうかを指定します |
| `submissionDate` | string | 学習者/管理者 | 提出日 |
| `submissionEnabled` | ブール値 | 学習者/管理者 | アクティビティのファイル送信が有効かどうかを示します |
| `submissionState` | string | 学習者/管理者 | 提出Vizの状態。 PENDING_SUBMISSION、PENDING_APPROVAL、APPROVED |
| `submissionUrl` | string | 学習者/管理者 | resourceSubType SUBMISSIONのアクティビティloResourceのファイル送信URL |
| `timeSlot` | オブジェクト | 学習者/管理者 | timeSlot::タイムスロットが競合しています |
| `vcHostingSystem` | string | 学習者/管理者 | VCホスティングシステム – Adobe Connect、BJ、コネクターなど |
| `version` | integer | 学習者/管理者 | 学習目標リソースのバージョン |
| `weight` | 数値 | 学習者/管理者 | LOリソースの割合(0-100) |

| 関連付け | 公開されたモデルコンテキスト | 目標と意味 |
| --- | --- | --- |
| `checklistReviewedBy` | 学習者 | ユーザー：チェックリストを評価したユーザー |
| `learningObject` | 学習者/管理者 | learningObject:：学習目標リソースの学習目標（コース/作業計画書）ID |
| `loInstance` | 学習者/管理者 | learningObjectInstance:：学習オブジェクトリソースの学習オブジェクトインスタンス |
| `resources` | 学習者/管理者 | リソース：このモジュールのロケールベースのリソース |

### `resource`

以下のフィールドは、応答モデルを記述する権限ではなく、応答モデルを記述します。 リソースの種類、登録状態、アカウント設定、または使用可能な関係によって、返される値が決まります。 参照にモデルが存在しても、すべての操作がそのロールで使用できるわけではありません。

| 属性 | JSONの種類 | 公開されたモデルコンテキスト | 意味 |
| --- | --- | --- | --- |
| `CCCriteria` | string | 学習者/管理者 | リソースコンテンツのURL。 埋め込み型プレーヤーを使用して再生する必要があります。 F2Fの場合、教室の場所になります |
| `authorDesiredDuration` | integer | 学習者/管理者 | 作成者が設定した学習目標の期間 |
| `avatarUrls` | 文字列の配列 | 管理者 | インストラクターのアバターURL |
| `captionData` | 文字列の配列 | 学習者/管理者 | 言語、URL、メタデータなどのビデオリソースのキャプションデータ |
| `captionSourceUrl` | string | 学習者/管理者 | キャプションソースUrl |
| `clearStateOnCmiExitNormal` | ブール値 | 学習者/管理者 | [強制] cmi.exit=normalの状態データをクリアします |
| `completionDeadline` | string | 学習者/管理者 | VCの完了期日、F2Fリソースの種類 |
| `contentStructureInfoUrl` | string | 学習者/管理者 | CAPIリソースのコンテンツ構造情報URL |
| `contentType` | string | 学習者/管理者 | リソースに関連付けられているコンテンツタイプです。 設定可能な値は、AICC、CP、DOC、OFFLINE、PDF、PPT、PR、SCORM12、SCORM2004、TINCAN、ビデオ、バーチャルクラスルーム、アクティビティ、クラスルーム、Adobe Connectです。 |
| `contentZipSize` | integer | 学習者/管理者 | リソースコンテンツのZipサイズ（利用可能な場合） |
| `contentZipUrl` | string | 学習者/管理者 | リソースコンテンツのZIP URL（利用可能な場合） |
| `dateCreated` | string | 学習者/管理者 | リソースの作成日です。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです |
| `dateStart` | string | 学習者/管理者 | VCの開始時間、F2Fタイプのリソース |
| `desiredDuration` | integer | 学習者/管理者 | リソースの希望期間 |
| `downloadUrl` | string | 学習者/管理者 | リソースコンテンツのダウンロードURL（利用可能な場合） |
| `extraData` | string | 学習者/管理者 | リソースを再生するためのその他の追加データ。 |
| `hasQuiz` | ブール値 | 学習者/管理者 | リソースにクイズコンテンツがあるかどうか |
| `hasToc` | ブール値 | 学習者/管理者 | リソースに目次があるかどうか |
| `inferPassOnComplete` | ブール値 | 学習者/管理者 | [強制]完了ステータスに基づいて、クイズscorm以外のリソースに対するパスを想定 |
| `instructorNames` | 文字列の配列 | 学習者/管理者 | VCおよびF2Fリソースのインストラクター名 |
| `isDefault` | ブール値 | 学習者/管理者 | リソースが既定かどうか |
| `isExternalUrl` | ブール値 | 学習者/管理者 | attachmentが外部URLの場合 |
| `launchUrl` | string | 学習者/管理者 | LOのモジュールに関連付けられている起動URL |
| `locale` | string | 学習者/管理者 | リソースのロケール |
| `location` | string | 学習者/管理者 | リソースコンテンツのURL。 埋め込み型プレーヤーを使用して再生する必要があります。 F2Fの場合、教室の場所になります |
| `name` | string | 学習者/管理者 | リソースの名前 |
| `onlyQuiz` | ブール値 | 学習者/管理者 | リソースにクイズコンテンツのみがあるかどうか |
| `reportingInfo` | string | 学習者/管理者 | このリソースのレポート情報 |
| `reportingType` | string | 学習者/管理者 | レポートのタイプ。 指定可能な値はNONE、AICC、CAPI、SCORM12、SCORM2004、TINCANです。 |
| `roomLocation` | string | 学習者/管理者 | バーチャルクラスルームの場所情報 |
| `seatLimit` | integer | 学習者/管理者 | F2fの場合、教室の座席数になります |
| `timeZoneCode` | string | 学習者/管理者 | VCのセッションのタイムゾーンコード、リソースのF2Fタイプ |
| `type` | string | 学習者/管理者 | type |

| 関連付け | 公開されたモデルコンテキスト | 目標と意味 |
| --- | --- | --- |
| `room` | 学習者/管理者 | ルーム：リソースに関連付けられているルーム |

### `learningObjectResourceGrade`

以下のフィールドは、応答モデルを記述する権限ではなく、応答モデルを記述します。 リソースの種類、登録状態、アカウント設定、または使用可能な関係によって、返される値が決まります。 参照にモデルが存在しても、すべての操作がそのロールで使用できるわけではありません。

| 属性 | JSONの種類 | 公開されたモデルコンテキスト | 意味 |
| --- | --- | --- | --- |
| `completed` | ブール値 | 学習者/管理者 | loResourceの完了済グレード |
| `dateCompleted` | string | 学習者/管理者 | 学習目標リソースの登録が完了した日付。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです |
| `dateStarted` | string | 学習者/管理者 | 学習目標リソース登録の開始日。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです |
| `dateSuccess` | string | 学習者/管理者 | 学習オブジェクトリソース登録の成功日。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです |
| `duration` | 数値 | 学習者/管理者 | この学習目標リソースに費やされた時間（秒） |
| `hasPassed` | ブール値 | 学習者/管理者 | 学習目標リソースの登録に合格するかどうか |
| `highestScore` | 数値 | 学習者/管理者 | この学習目標リソース登録で獲得した最高スコア |
| `maxScore` | 数値 | 学習者/管理者 | この学習目標リソース登録で達成できる最大スコア |
| `progressPercent` | integer | 学習者/管理者 | 学習目標リソース登録の進捗率 |
| `score` | 数値 | 学習者/管理者 | この学習目標リソース登録で達成したスコア |

| 関連付け | 公開されたモデルコンテキスト | 目標と意味 |
| --- | --- | --- |
| `loResource` | 学習者/管理者 | learningObjectResource:：学習オブジェクトリソース登録の学習オブジェクトリソースID |

### `feedbackInfo`

以下のフィールドは、応答モデルを記述する権限ではなく、応答モデルを記述します。 リソースの種類、登録状態、アカウント設定、または使用可能な関係によって、返される値が決まります。 参照にモデルが存在しても、すべての操作がそのロールで使用できるわけではありません。

| 属性 | JSONの種類 | 公開されたモデルコンテキスト | 意味 |
| --- | --- | --- | --- |
| `questions` | オブジェクトの配列 | 学習者/管理者 | feedbackQuestion:フィードバックに関する質問 |
| `score` | integer | 学習者/管理者 | フィードバックスコア |
| `showAutomatically` | ブール値 | 学習者/管理者 | 完了後にフィードバックを自動的に表示するかどうか |

この応答モデルにはリレーションシップの拡張が定義されていません。

### `feedbackQuestion`

以下のフィールドは、応答モデルを記述する権限ではなく、応答モデルを記述します。 リソースの種類、登録状態、アカウント設定、または使用可能な関係によって、返される値が決まります。 参照にモデルが存在しても、すべての操作がそのロールで使用できるわけではありません。

| 属性 | JSONの種類 | 公開されたモデルコンテキスト | 意味 |
| --- | --- | --- | --- |
| `answer` | string | 学習者/管理者 | フィードバックに関する質問への回答 |
| `localizedMetadata` | オブジェクトの配列 | 学習者/管理者 | ローカライズされたメタデータオブジェクト。 希望するロケールとその名前/説明を読み取ります。配列インデックスの0が希望する言語であると仮定しないでください。 |
| `mandatory` | ブール値 | 学習者/管理者 | この質問は必須ですか |
| `order` | integer | 学習者/管理者 | フィードバック質問のリスト全体での質問の順序 |
| `questionId` | string | 学習者/管理者 | フィードバック質問の質問ID |
| `questionType` | string | 学習者/管理者 | フィードバック質問の質問タイプ。 指定できる値は、l1Qualitative、likeability、scaleTenです |
| `rangeEnd` | integer | 学習者/管理者 | NPSタイプの質問の範囲の終了（新しいフィードバックフォームワークフローでのみ適用） |
| `rangeStart` | integer | 学習者/管理者 | NPSタイプの質問の範囲の開始（新しいフィードバックフォームワークフローでのみ適用） |
| `textMaxLength` | integer | 学習者/管理者 | 定性的/テキスト形式の質問に許可される最大解答の長さ（新しいフィードバックフォームワークフローでのみ適用可能） |

この応答モデルにはリレーションシップの拡張が定義されていません。

### `sessionConflict`

以下のフィールドは、応答モデルを記述する権限ではなく、応答モデルを記述します。 リソースの種類、登録状態、アカウント設定、または使用可能な関係によって、返される値が決まります。 参照にモデルが存在しても、すべての操作がそのロールで使用できるわけではありません。

このモデルのパブリッシュされたシェイプにはビジネスアトリビュートがありません。リレーションシップを使用してください。

| 関連付け | 公開されたモデルコンテキスト | 目標と意味 |
| --- | --- | --- |
| `course` | 学習者/管理者 | learningObject:：競合するセッションのコース |
| `courseInstance` | 学習者/管理者 | learningObjectInstance:：競合するセッションのコースインスタンス |
| `learningObjectResource` | 学習者/管理者 | learningObjectResource:：競合するセッションのLOリソース |
| `rootLearningObject` | 学習者/管理者 | learningObject: ：競合するコースのルート学習目標 |
| `rootLearningObjectInstance` | 学習者/管理者 | learningObjectInstance:：学習オブジェクトリソースの学習オブジェクトインスタンス |

### `recommendation`

以下のフィールドは、応答モデルを記述する権限ではなく、応答モデルを記述します。 リソースの種類、登録状態、アカウント設定、または使用可能な関係によって、返される値が決まります。 参照にモデルが存在しても、すべての操作がそのロールで使用できるわけではありません。

| 属性 | JSONの種類 | 公開されたモデルコンテキスト | 意味 |
| --- | --- | --- | --- |
| `externalSkills` | オブジェクト | 学習者/管理者 | 学習目標の推奨原因となった外部スキルの詳細 |
| `internalSkills` | オブジェクト | 学習者/管理者 | 学習目標の推奨原因となった内部スキルの詳細 |
| `reason` | 文字列の配列 | 学習者/管理者 | 推奨事項の理由 |
| `reasonModel` | オブジェクトの配列 | 学習者/管理者 | recommendationReasonModel: ：推奨事項の理由 |

| 関連付け | 公開されたモデルコンテキスト | 目標と意味 |
| --- | --- | --- |
| `learningObject` | 学習者/管理者 | 学習目標：：推奨される学習目標ID |

### `learningObjectPreview`

以下のフィールドは、応答モデルを記述する権限ではなく、応答モデルを記述します。 リソースの種類、登録状態、アカウント設定、または使用可能な関係によって、返される値が決まります。 参照にモデルが存在しても、すべての操作がそのロールで使用できるわけではありません。

| 属性 | JSONの種類 | 公開されたモデルコンテキスト | 意味 |
| --- | --- | --- | --- |
| `catalogLabels` | オブジェクトの配列 | 学習者/管理者 | [enforced] catalogLabel:：指定された学習目標に関連付けられたカタログラベル |
| `imageUrl` | string | 学習者/管理者 | 学習目標のサムネイルURL |
| `localizedMetadata` | オブジェクトの配列 | 学習者/管理者 | ローカライズされたメタデータオブジェクト。 希望するロケールとその名前/説明を読み取ります。配列インデックスの0が希望する言語であると仮定しないでください。 |

この応答モデルにはリレーションシップの拡張が定義されていません。

### `loInstanceSummary`

以下のフィールドは、応答モデルを記述する権限ではなく、応答モデルを記述します。 リソースの種類、登録状態、アカウント設定、または使用可能な関係によって、返される値が決まります。 参照にモデルが存在しても、すべての操作がそのロールで使用できるわけではありません。

| 属性 | JSONの種類 | 公開されたモデルコンテキスト | 意味 |
| --- | --- | --- | --- |
| `asOf` | string | 学習者/管理者 | 最新の応答のタイムスタンプ |
| `completionCount` | integer | 学習者/管理者 | 指定されたlearningObjectインスタンスを既に完了している学習者の数 |
| `enrollmentCount` | integer | 学習者/管理者 | 指定されたlearningObjectインスタンスの登録数 |
| `seatLimit` | integer | 学習者/管理者 | 指定されたlearningObjectインスタンスで許可される席の最大数 |
| `waitlistCount` | integer | 学習者/管理者 | 登録待ちキューの学習者の数 |
| `waitlistLimit` | integer | 学習者/管理者 | 学習目標インスタンスで構成されているキャンセル待ちの最大数 |

この応答モデルにはリレーションシップの拡張が定義されていません。

## エンドポイント1

**GET /learningObjects**

**目的：**&#x200B;学習目標を一覧表示します。

### 利用可能性と評価

| コンテキスト | 利用可能性とOAuth付与 | 公開料金 |
| --- | --- | --- |
| 学習者 | `learner:read` | 70 rpm |
| 管理者 | `admin:read` | 500 rph |

**要求本文：**&#x200B;なし。 この操作にはJSON要求本文がありません。

### パラメーター

| パラメーター | 場所 | タイプ | 学習者 | 管理者 | 意味 |
| --- | --- | --- | --- | --- | --- |
| `include` | クエリ | string | オプション | オプション | 関連リソースパス。 このエンドポイントおよびセクション5で、ロール固有のパスを使用します。 |
| `page[cursor]` | クエリ | string | オプション | オプション | 前の要求によって返された継続。 最初の要求では省略します。ロール、フィルター、並べ替えを保持し、変更せずに含めます。 |
| `page[limit]` | クエリ | integer | オプション、既定`10` | オプション、既定`10` | ページサイズ：デフォルトは10です。空白でないincludeを含む場合の最大10とincludeを含まない場合の最大100です。 例として10を使用してください。 |
| `filter.loTypes` | クエリ | コンマ区切り文字列 | オプション、既定`"course"`、許可： `course`、`learningProgram`、`jobAid`、`certification` | オプション、既定`"course"`、許可： `course`、`learningProgram`、`jobAid`、`certification` | 学習目標のタイプに基づいてフィルターを選択します。 |
| `filter.catalogIds` | クエリ | コンマ区切り文字列 | オプション | オプション | 結果をフィルター処理するカタログIDを指定してください |
| `filter.learnerState` | クエリ | コンマ区切り文字列 | オプション、許可： `enrolled`、`completed`、`started`、`notenrolled` | 未公開 | 使用可能なオプションから、学習者の状態に基づいてフィルターを選択します。 |
| `filter.bookmarks` | クエリ | ブール値 | オプション | オプション | しおりに基づいてフィルターするかどうかを選択します。 page_limit、page_offset、includes以外を選択した場合、他のフィルターやフィールドは適用されません。 |
| `sort` | クエリ | string | オプション、既定`"name"`、許可： `name`、`date`、`dateCreated`、`dateEnrolled`、`-name`、`-date`、`dueDate`、`-dateCreated`、`-dateEnrolled`、`effectiveness`、`rating`、`-rating`、`-recommendationScore` | オプション、既定`"name"`、許可： `name`、`date`、`-name`、`-date`、`dueDate`、`effectiveness`、`rating`、`-rating` | 結果に適用する並べ替えの種類を選択します。 推奨スコアに基づく並べ替えは、PRL対応のLOにのみ適用されます |
| `filter.cityName` | クエリ | コンマ区切り文字列 | オプション | 未公開 | 結果をフィルター処理するには、正確な都市名を指定してください。 |
| `filter.lo.locationId` | クエリ | コンマ区切り文字列 | オプション | 未公開 | 場所ID（アカウントのデフォルトロケール）でLOをフィルタリングします。 1つ以上の階層パス値（国のみ、国の州、または国の州の市）を受け入れます。 Idは/data/filters?type=structuredLocationsによって返されます。 |
| `filter.announcedGroups` | クエリ | コンマ区切り文字列 | オプション | 未公開 | 結果を絞り込むには、アナウンスグループIDをお伝えください。 |
| `filter.skillName` | クエリ | コンマ区切り文字列 | オプション | 未公開 | 結果をフィルタリングするには、正確なスキル名を指定してください。 |
| `filter.skill.level` | クエリ | コンマ区切り文字列 | オプション | 未公開 | 結果をフィルタリングするには、正確なスキルレベルを記載してください。 |
| `filter.tagName` | クエリ | コンマ区切り文字列 | オプション | 未公開 | 結果をフィルタリングするには、正確なタグ名を指定してください。 |
| `language` | クエリ | コンマ区切り文字列 | オプション | 未公開 | 考慮すべき言語。 例：- en、fr、jaなど |
| `ids` | クエリ | コンマ区切り文字列 | オプション | オプション | このリソースの最大10個の公開ID。 直接検索。フィルタリング検索の例と組み合わせたり、通常のページングに依存したりしないでください。 |
| `filter.duration.range` | クエリ | コンマ区切り文字列 | オプション | 未公開 | メンションの期間の範囲をコンマで区切ります（例：「filter.duration.range=0-200,300-1200」）。 |
| `filter.priceRange` | クエリ | コンマ区切り文字列 | オプション | 未公開 | 価格範囲はコンマで区切って指定してください（例：「filter.priceRange=0-200,300-1200」）。 |
| `filter.price` | クエリ | string | オプション、許可： `free`、`paid` | 未公開 | 有料の学習目標のみを取得する場合は、 filter.price=paidを設定します。 filter.price=無料学習オブジェクトを入手 |
| `filter.loFormat` | クエリ | コンマ区切り文字列 | オプション、許可： `Activity`、`Blended`、`Classroom`、`Self Paced`、`Virtual Classroom` | 未公開 | フィルターとして適用する1つ以上の配信タイプを指定してください |
| `filter.jobAidType` | クエリ | string | オプション、許可： `AI_COACH` | 未公開 | 作業計画書の種類で学習目標をフィルタリング（フィルタリング作業計画書の場合にのみ適用） |
| `filter.ignoreHigherOrderLOEnrollment` | クエリ | ブール値 | オプション | 未公開 | filter.ignoreHigherOrderLOEnrollment=trueを設定すると、上位LOに含まれ、学習者が登録しているコースが一覧表示されます。 デフォルト値はfalseで、上位のLOに含まれるコースのうち、学習者が登録されていないコースは表示されません。 |
| `filter.ignoreEnhancedLP` | クエリ | ブール値 | オプション、既定`true` | オプション、既定`true` | filter.ignoreEnhancedLP=falseを設定して、拡張学習プログラムをリストします。デフォルト値はtrueです。 |
| `sortLanguage` | クエリ | コンマ区切り文字列 | オプション | オプション | 言語別に並べ替える検索結果の順序。 nameなどのソートパラメーターとともに使用します。 最大4つの値を渡すことができます |
| `filter.creationDate.range` | クエリ | コンマ区切り文字列 | オプション | オプション | CreationDate時間範囲フィルター。 1つの時間範囲（配列[startTime、endTime]）のみを渡すことができます。開始時刻と終了時刻の両方はISO 8601形式である必要があります |
| `filter.excludeAdaptiveLps` | クエリ | ブール値 | オプション | オプション | 検索結果から適応LPを除外する |
| `filter.alternateCompleteLo.mode` | クエリ | string | オプション、許可： `union`、`intersection` | オプション、許可： `union`、`intersection` | 代替完了ステータスに基づいて学習目標をフィルタリングします。 使用できる値： union（通常の結果と一緒に代替の完了LOを含む）、intersection（代替の完了LOのみを返す） |
| `filter.alternateCompleteLo.exclude` | クエリ | string | オプション、許可： `completed` | オプション、許可： `completed` | 別の完了結果から学習者状態を除外する。 filter.alternateCompleteLo.modeが設定されている場合にのみ適用されます。 許可された値： completed |

### 明確なリストから始める

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&page[limit]=10&sort=name
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "course:77341",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Cloud Security Fundamentals"
          }
        ]
      }
    }
  ]
}
```

各`data[]`レコードは`learningObject`です。 `attributes.name`ではなく`attributes.localizedMetadata[].name`を読み取ります。 成功したページが空の場合は、一致するアクセシビリティコンテンツがないことを意味します。スキャン完了を宣言する前に続行を確認します。

### 学習者のフィルターと並べ替え

- 既定のLOの種類は`course`で、4種類すべてではありません。 学習パスを含めるには`learningProgram`を使用します。拡張プログラムにも`filter.ignoreEnhancedLP=false`が必要です。
- `GET /catalogs`からカタログIDを、学習者`GET /data`からスキル/タグ/都市名を、学習者`GET /data/filters`から構造化された場所とラベルの値を取得します。 第6条の識別子参照では、名前、階層値、およびIDを区別しています。
- `filter.bookmarks=true`は、呼び出し元の個人用ブックマークを選択します。 ページングのみを保持し、コントロールを含めます。他のフィルターと組み合わせないでください。
- `ids`は、最大10個の既知のLO IDを直接参照したもので、すべての検索フィルターの共通部分ではありません。 返されたIDを保持し、入力順序を想定しません。

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&filter.learnerState=enrolled,started,completed&sort=dueDate&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=learningProgram&filter.ignoreEnhancedLP=false&page[limit]=10&sort=name
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

`dueDate`、`dateEnrolled`および`-dateEnrolled`には、`enrolled`、`started`および`completed`の明示的な学習者状態のサブセットが必要です。 `jobAid`が要求されると、`dateCreated`と`-dateCreated`は拒否されます。 ロールのパラメーターテーブルで並べ替えトークンのみを使用してください。`-dueDate`は一覧表示されていません。

### 管理者のリクエスト

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course,learningProgram,certification,jobAid&filter.ignoreEnhancedLP=false&page[limit]=10&sort=-date
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

管理者リストに対しては、有効な管理者フィルターのみを使用してください。 参照内に表示される場合でも、`sortLanguage`、`filter.creationDate.range`、`filter.excludeAdaptiveLps`または`filter.alternateCompleteLo`オプションを使用して管理者の結果を絞り込むことはできません。 `dueDate`は管理者の期限の順序を提供していないため、HTTP 200のメタデータ警告を返す可能性があります。 `name`、`-name`、`date`、`-date`または別の適用可能なサポートされている順序を優先します。

管理者リストは、選択した学習者のビューではありません。 学習者のみの登録関係は追加されません。 学習者の検出には対応する学習者トークンを使用し、特定の学習者の割り当てには管理者登録パスを使用します。

### サポートされている拡張の追加

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&page[limit]=10&sort=name&include=instances,skills.skillLevel.skill
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

セクション5を使用して`instances`と`skills`リンクを解決します。 このリストではなくLO詳細を使用して、モジュールを`instances.loResources.resources`に展開します。

### エラーと注意事項

| 条件 | HTTPと診断 | 注文トラブルシューティング |
| --- | --- | --- |
| 互換性のないブックマークフィルター | 400; INCORRECT_FIELD_VALUE | &#x200B;1. 開発者：ブックマーク呼び出しから、カタログ、学習者の状態、スキル、タグ、言語、ID、価格、期間、配信、その他のフィルターを削除します。 2.開発者：ページ/含めるコントロールのみでクリーンなブックマーク要求を開始します。 3.管理者/作成者： UIの変更を行っても、互換性のないパラメーターの組み合わせが修正されない。 |
| 必須の学習者状態を指定しない場合の期日/登録日ソート | 400; INCORRECT_FIELD_VALUE | &#x200B;1. 開発者： filter.learnerState=enrolled、started、completedを追加するか、別の許可された並べ替えを選択します。 2.開発者：クエリを変更した後にページングを再開します。 3.管理者/作成者：この書式ルールではUIの変更は必要ありません。 |
| 不明な市区町村または利用できないアナウンスグループ | 400; BAD_REQUEST | &#x200B;1. 開発者：学習者のuserGroupsリクエストで、 /dataおよびアナウンスグループを通じて都市値を取得します。 2.管理者：グループが見つからない場合に、学習者のグループとアナウンスオーディエンスを確認します。 3.作成者：フィルターの値と対象ユーザーが正しいことを確認してから、目的のコンテンツのみを確認します。 |
| ページまたはIDバッチが大きすぎます。含める項目が無効です。 | 400; PAGE_LIMIT_OVER_MAX、BAD_REQUESTまたはモデルパス診断 | &#x200B;1. 開発者：ページサイズ10、最大10個のIDを使用し、サポートされるインクルードを使用します。 2.開発者：モジュール拡張をLO詳細に移動します。 3.統合管理者：応答が承認エラーを個別に示す場合にのみ、「許可」をオンにします。 |

ポジティブなメンバーシップ、推奨、または可視性の結果が、セルフ登録、有償の使用権限、利用可能なシート、満たされた前提条件、または起動権限の証明ではない。 パブリケーション、共有、インスタンスの設定は引き続き適用されます。

### ページ番号割り当ての並べ替えと含める

- **ページ割り付け：**&#x200B;カーソル。最初の要求ではページ[カーソル]を省略してください。 IDを使用する場合は、通常のリスト・ページングに依存しません。 しおりのパスには、セクション5のルールを個別に使用します。
- **並べ替え：**&#x200B;ロール固有の値と既定値がパラメーターテーブルにあります。 上記の日付/登録状態の制限が適用されます。
- **含める：**&#x200B;学習者と管理者のサポートLOの関係。 インスタンスから開始し、次にskills.skillLevel.skillを選択します。 loResourcesを含むモジュールパスは、詳細リクエストに属します。

### 一般的なリクエストチェック

認証エラーまたはアクセス許可エラーの場合は、[アクセスとトークン](#error-access)を使用してください。 形式が正しくないID、パラメーター、またはJSONの場合は、[要求形式](#error-format)を使用してください。 含めるまたはページングエラーの場合は、[含めるまたはページング](#error-include)を使用します。 これらのトラブルシューティングセクションでは、開発者および該当する統合管理者、管理者、作成者のチェックについて説明します。 変更されていない無効な要求を再試行しないでください。

## エンドポイント2

**GET /learningObjects/{id}**

**目的：**&#x200B;学習目標を取得します。

### 利用可能性と評価

| コンテキスト | 利用可能性とOAuth付与 | 公開料金 |
| --- | --- | --- |
| 学習者 | `learner:read` | 15 rpm |
| 管理者 | `admin:read` | 500 rph |

**要求本文：**&#x200B;なし。 この操作にはJSON要求本文がありません。

### パラメーター

| パラメーター | 場所 | タイプ | 学習者 | 管理者 | 意味 |
| --- | --- | --- | --- | --- | --- |
| `include` | クエリ | string | オプション | オプション | 関連リソースパス。 このエンドポイントおよびセクション5で、ロール固有のパスを使用します。 |
| `id` | パス | string | 必須 | 必須 | データが要求される学習目標のIDを指定します。このIDには必要な権限が適用されます。 |

### 学習者および管理者の呼び出しを消去

一致するロールの`GET /learningObjects`の結果からLO IDを取得します。

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341",
    "type": "learningObject",
    "attributes": {
      "loType": "course",
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Fundamentals"
        }
      ]
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:77341_88001",
            "type": "learningObjectInstance"
          }
        ]
      },
      "skills": {
        "data": [
          {
            "id": "course:77341_4101",
            "type": "learningObjectSkill"
          }
        ]
      }
    }
  }
}
```

この短縮された応答は、完全に拡張されたインスタンスやスキルではなく、リンケージを示します。 学習者リクエストは、学習者の表示対象となります。 管理コンテキストは、他の学習者の個人的なビューではありません。

### 詳細ページを展開する

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances.loResources.resources,skills.skillLevel.skill,enrollment
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances.loResources.resources,skills.skillLevel.skill
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

5節で説明した正確なリンクトラバーサルを使用します。 学習者のみの`enrollment`関係はプライマリ登録であり、複数インスタンスの登録の完全な履歴ではありません。 管理者コールは意図的に省略しています。

名前と説明については、`attributes.localizedMetadata`の目的のエントリを選択してください。 有効なロケールまたはインクルードパスは、翻訳の欠落や権限の放棄を作成しません。 構成済みの`instances.badge`と`skills.skillLevel.badge`はバッジ定義であり、報奨の証明ではありません。

### エラーと注意事項

| 条件 | HTTPと診断 | 注文トラブルシューティング |
| --- | --- | --- |
| むき出しの、形式が正しくない、または種類が間違っているLO 識別子 | 400; BAD_REQUEST | &#x200B;1. 開発者： GET /learningObjectsの正確なパブリックIDを使用してください（型接頭辞が含まれます）。 2.開発者： IDをパス値としてエンコードし、ケースを保持します。 3.管理者/作成者： UIを設定しない場合、誤った形式の識別子が修正されます。 |
| 学習者のコンテキストで不明または非表示のLO | 400; OBJECT_DOESNT_EXIST | &#x200B;1. 開発者：目的の学習者トークンと地域のホストを使用して、項目を再検出します。 2.管理者：カタログのコンテンツ、有効化された状態、共有および学習者グループメンバーシップを確認します。 3.作成者：公開/ライフサイクルと対象のインスタンスを確認します。 |
| 間違ったインクルード名または過剰な深度 | 400; MODEL_PATH_DOESNT_EXISTまたはTOO_LONG_MODEL_PATH | &#x200B;1. 開発者： include=instancesで始まり、一度に1つのリレーションシップを拡張します。 2.開発者：属性/コンテナ名を削除し、各点線パスを7つのセグメント内に維持します。 3.管理者/作成者：有効な関係に関連するデータがない場合にのみ、コンテンツ設定を確認します。 |

この要求を別の学習者の表示に切り替える`userId`を追加しないでください。 返された起動/ダウンロードURLは大文字と小文字を区別して、許可されたコンテキストでのみ使用してください。

### ページ番号割り当ての並べ替えと含める

- **ページ割り付け：**&#x200B;なし；これは単一リソース読み取りです。
- **並べ替え：**&#x200B;並べ替えパラメーターは公開されていません。追加しないでください。
- **含める：**&#x200B;両方のロールが、公開されたLO グラフをサポートしています。学習者の登録およびその他のロール制限フィールドは、ロール固有のままです。 クリーンコール、インスタンス、instances.loResources.resourcesの順に示します。

### 一般的なリクエストチェック

認証エラーまたはアクセス許可エラーの場合は、[アクセスとトークン](#error-access)を使用してください。 形式が正しくないID、パラメーター、またはJSONの場合は、[要求形式](#error-format)を使用してください。 含めるまたはページングエラーの場合は、[含めるまたはページング](#error-include)を使用します。 これらのトラブルシューティングセクションでは、開発者および該当する統合管理者、管理者、作成者のチェックについて説明します。 変更されていない無効な要求を再試行しないでください。

## エンドポイント3

**POST/learningObjects/query**

**目的：**&#x200B;学習目標を照会します。

### 利用可能性と評価

| コンテキスト | 利用可能性とOAuth付与 | 公開料金 |
| --- | --- | --- |
| 学習者 | `learner:read` | 70 rpm |
| 管理者 | この操作ではサポートされていません | 適用外 |

**要求本文：**&#x200B;オプションのフラットフィルターJSON。 上記の個別のサンプルは、サポートされているシェイプを示しています。ボディは登録またはLOリソースではありません。

### パラメーター

| パラメーター | 場所 | タイプ | 学習者 | 管理者 | 意味 |
| --- | --- | --- | --- | --- | --- |
| `include` | クエリ | string | オプション | 未公開 | 関連リソースパス。 このエンドポイントおよびセクション5で、ロール固有のパスを使用します。 |
| `page[cursor]` | クエリ | string | オプション | 未公開 | 前の要求によって返された継続。 最初の要求では省略します。ロール、フィルター、並べ替えを保持し、変更せずに含めます。 |
| `page[limit]` | クエリ | integer | オプション、既定`10` | 未公開 | ページサイズ：デフォルトは10です。空白でないincludeを含む場合の最大10とincludeを含まない場合の最大100です。 例として10を使用してください。 |
| `sort` | クエリ | string | オプション、既定`"name"`、許可： `name`、`date`、`dateCreated`、`dateEnrolled`、`-name`、`-date`、`dueDate`、`-dateCreated`、`-dateEnrolled`、`effectiveness`、`rating`、`-rating`、`-recommendationScore` | 未公開 | 結果に適用する並べ替えの種類を選択します。 推奨スコアに基づく並べ替えは、PRL対応のLOにのみ適用されます |
| `body` | 本文 | JSONオブジェクト | オプション | 未公開 | 以下に個別に説明するJSON本文。 応答フィールドリストは書き込み許可リストではありません。 |

### 本文フィールド

このPOSTはデータを読み取りますが、LOは作成しません。 本文は、リテラルのドットキーを含む&#x200B;**フラットJSONオブジェクト**&#x200B;です。 `include`、`page[cursor]`、`page[limit]`および`sort`をURLに配置します。 JSON:APIラッパーまたは`pageLimit`本文フィールドを使用して要求を制御しないでください。

| 本文キー | JSONの種類 | 意味と入力ソース |
| --- | --- | --- |
| `filter.loTypes` | 文字列配列 | course, learningProgram, certification, jobAid; default course. |
| `filter.catalogIds` | 文字列配列 | 学習者コンテキストのGET/カタログからカタログIDを取得します。 |
| `filter.learnerState` | 文字列配列 | enrolled（登録済み）、started（開始）、completed（完了）、notenrolled（未登録） |
| `filter.bookmarks` | ブーリアン | trueの場合は、個人のしおりが選択されます。他のフィルターと組み合わせることはできません。 |
| `filter.cityName` | 文字列配列 | 学習者のGET/データから市区町村の値を正確に取得します。 |
| `filter.lo.locationId` | 文字列配列 | /data/filters?type=structuredLocationsからの階層値。 |
| `filter.announcedGroups` | 文字列配列 | 利用可能な学習者アナウンスグループID。 |
| `filter.skillName` | 文字列配列 | スキルIDではなく、設定されたスキル名。 |
| `filter.skill.level` | 文字列配列 | 複合スキルレベルIDではなく、設定されたレベル値（2など）。 |
| `filter.tagName` | 文字列配列 | 正確に設定されたタグ名。 |
| `language` | 文字列配列 | enやfr；などの検索言語では、コンテンツは移動されません。 |
| `ids` | 文字列配列 | 最大10個のパブリックLO ID。検索交差ではなく直接参照。 |
| `filter.duration.range` | 文字列配列 | 0 ～ 200や300 ～ 1200などの数値の範囲。 |
| `filter.priceRange` | 文字列配列 | 数値による価格範囲。 このキーのスペルを正確に保ちます。 |
| `filter.price` | 文字列 | 無料または有料。 |
| `filter.loFormat` | 文字列配列 | アクティビティ、ミックス済み、教室、セルフペース、バーチャルクラスルーム |
| `filter.jobAidType` | 文字列 | AI_COACH。作業計画書のクエリに使用します。 |
| `filter.ignoreHigherOrderLOEnrollment` | ブーリアン | アクセス権ではなく、構成員のコースを学習者の検索に含めるかどうかを制御します。 |
| `filter.ignoreEnhancedLP` | ブーリアン | デフォルトはtrue、拡張された学習プログラムを含める場合はfalseです。 |
| `filter.excludeAdaptiveLps` | ブーリアン | 適応型学習プログラムを学習者の検索から除外する。 |
| `filter.excludeIgnoredRecommendations` | ブーリアン | 学習者が無視した推奨LOを除外します。 |
| `filter.creationDate.range` | 2つのタイムスタンプ文字列の配列 | ISO-8601の作成時間の開始範囲と終了範囲を1つ指定します。 |
| `sortLanguage` | 文字列配列 | 最大4つの言語順の値。 |
| `filter.alternateCompleteLo.mode` | 文字列 | 和または交差 |
| `filter.alternateCompleteLo.exclude` | 文字列 | 完了。モードが必要です。 |
| `filter.authors` | オブジェクトの配列 | authorIdとauthorType。内部と外部。1つのリクエストで混在しません。 |
| `filter.recommendationProducts` | オブジェクトの配列 | 設定された製品名とレベル。 |
| `filter.recommendationRoles` | オブジェクトの配列 | 設定されたロール名とレベル。 |
| `filter.advanced.catalogLabel` | アレイの配列 | ラベル値の識別子、または各行内および複数の行にわたるOR。 |
| `filter.advanced.tagName` | アレイの配列 | 正確なタグ文字列、または各行内および複数の行にわたるOR。 |
| `filter.availability` | 文字列配列 | seatAvailableおよび/またはwaitlistAvailable；最大2つの値。 |
| `filter.session.range` | 文字列配列 | タイムスタンプの範囲はstartTime_endTime形式。開始の後に終了し、過去ではなく開始します。最大スパンは365日です。 |

学習者GETリストの並べ替え/フィルターの制限が適用されます。 高度なタグ/ラベル式では、外側のAND行を最大10行、代替文字を行ごとに最大20行まで使用できます。 例えば、2つの行は両方の条件が一致する必要があることを意味し、1つの行の中の値は代替値であることを意味します。 ターゲットアカウントの実タグ文字列またはカタログラベル値IDを使用します。

### 読み取り専用クエリの準備

**アクセス許可：** `learner:read` **前提条件：**&#x200B;登録済みの学習者、適切なカタログアクセス、および公開されたコンテンツ。 以下の最初の本文には、サンプルのアカウントIDは必要ありません。返されるデータは、引き続き学習者のアクセス権に依存します。

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/query?page[limit]=10&sort=name
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**サンプル要求本文(JSON)**

```json
{
  "filter.loTypes": [
    "course"
  ]
}
```

**実例的な回答**

```json
{
  "data": [
    {
      "id": "course:77341",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Cloud Security Fundamentals"
          }
        ]
      }
    }
  ]
}
```

**確認：**&#x200B;返されたLOの種類とIDを読み取り、続行を検査し、`GET /learningObjects/{id}`を使用して選択したレコードを開きます。 空の結果は、一致するアクセシビリティコンテンツがない場合の有効な結果です。

### 次を含むカタログフィルターを追加

`123`を学習者`GET /catalogs`から返されたカタログIDに置き換えます。 同じ学習者のコンテキストを維持する

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/query?page[limit]=10&sort=name&include=instances,skills.skillLevel.skill
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**サンプル要求本文(JSON)**

```json
{
  "filter.loTypes": [
    "course",
    "learningProgram"
  ],
  "filter.catalogIds": [
    "123"
  ],
  "filter.ignoreEnhancedLP": false
}
```

セクション5を使用して`data[].relationships.instances`と`skills`を解決します。 IDでは異なる参照パスが選択されるため、結合された検索フィルターを示す例に`ids`を追加しないでください。 モジュール/コンテンツの詳細については、返されたLO IDに`GET /learningObjects/{id}`を付けて従ってください。

### メモを入力

- URLコントロールは本文コントロールよりも優先されます。POSTの問い合わせを続ける場合でも、一貫してURLを使用してください。
- 作成者フィルターでは、文字列リストではなく、オブジェクトを使用できます。 学習者のLO作成者メタデータから作成者ID/タイプを取得します。 1つのフィルターに内部と外部の作成者タイプを混在させないでください。
- 「市区町村/所在地/ラベル値」は、第6条で設定した値です。 `filter.cityName=["true"]`は意味のある都市の例ではありません。
- 利用可能性は、利用可能な結果を示します。座席は予約されていません。 セッションフィルターは、可視性または登録ポリシーを上書きしません。
- これはフリーテキスト検索エンドポイントではありません。 `q`または入れ子になったクエリオブジェクトを作成しないでください。

### エラーと注意事項

| 条件 | HTTPと診断 | 注文トラブルシューティング |
| --- | --- | --- |
| ボディラッパーまたはフィールドの種類が正しくありません | 400または適用されていないフィルター（拒否に依存しない） | &#x200B;1. 開発者：リテラルの点線キーと実際のJSON配列/ブール値を含むフラットオブジェクトを送信します。 2.開発者： URLにページング/含む/並べ替えのコントロールを配置し、返されたLOタイプとカタログコンテキストを確認します。 3.管理者/作成者：UIの変更を行わず、間違った形状のボディを修正します。 |
| 作成者のタイプが混在しています | 400; INCORRECT_FILTER | &#x200B;1. 開発者： 1つのクエリで内部または外部の作成者オブジェクトのみを送信します。 2.デベロッパー：LOの作成者のメタデータに返された識別子と型を使用します。 3.作成者/管理者：有効な作成者フィルターに一致するコンテンツがない場合、作成するコンテンツを確認します。 |
| 無効な詳細ラベル/タグ式 | 400；入力/フィルタ診断 | &#x200B;1. 開発者：1行あたり最大10個のAND行と20個のOR値を保持し、有効な文字列/IDを使用します。 2.管理者：設定されたカタログラベルとその使用方法を確認します。 3.作成者：公開されたコンテンツに適用されているタグ/ラベルを確認します。 |
| 市区町村、利用可能時間、または範囲が無効です | 400; BAD_REQUESTまたはINCORRECT_FIELD_VALUE | &#x200B;1. 開発者：設定された市区町村/所在地値を取得します。使用可能な値と有効な範囲の境界のみを使用します。 2.管理者/作成者：関連するインスタンス/セッションと場所の設定を確認します。 3.開発者：フィルターを修正した後で、新しいクエリを開始します。 |

### ページ番号割り当ての並べ替えと含める

- **ページ割り付け：**&#x200B;カーソル。 最初に省略します。続けるときは、同じ本体と他のコントロールを使用してPOSTを繰り返します。 次のURLはPOST本体に代わるものではありません。
- **並べ替え：**&#x200B;エンドポイント1からの学習者のLO並べ替え値。URLで並べ替えを渡します。 期日/登録日でソートする場合は、本文に必要な学習者状態サブセットを設定します。
- **含める：**&#x200B;学習者のみ インクルードなしで開始し、インスタンスを追加してから、skills.skillLevel.skillを追加します。 このクエリではloResourcesパスを使用しないでください。

### 一般的なリクエストチェック

認証エラーまたはアクセス許可エラーの場合は、[アクセスとトークン](#error-access)を使用してください。 形式が正しくないID、パラメーター、またはJSONの場合は、[要求形式](#error-format)を使用してください。 含めるまたはページングエラーの場合は、[含めるまたはページング](#error-include)を使用します。 これらのトラブルシューティングセクションでは、開発者および該当する統合管理者、管理者、作成者のチェックについて説明します。 変更されていない無効な要求を再試行しないでください。

## エンドポイント4

**GET /learningObjects/isMemberOfVisibleCatalogs**

**目的：**&#x200B;可視カタログメンバーシップを確認してください。

### 利用可能性と評価

| コンテキスト | 利用可能性とOAuth付与 | 公開料金 |
| --- | --- | --- |
| 学習者 | `learner:read` | 15 rpm |
| 管理者 | この操作ではサポートされていません | 適用外 |

**要求本文：**&#x200B;なし。 この操作にはJSON要求本文がありません。

### パラメーター

| パラメーター | 場所 | タイプ | 学習者 | 管理者 | 意味 |
| --- | --- | --- | --- | --- | --- |
| `ids` | クエリ | コンマ区切り文字列 | 必須 | 未公開 | 空でないコンマ区切りのコースIDが必要です。最大10個の送信値（重複も含む）が必要です。 |

### リクエスト

`GET /learningObjects?filter.loTypes=course`からコースIDを取得します。 URLには、JSON配列ではなく、コンマ区切りのリストを送信します。

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/isMemberOfVisibleCatalogs?ids=course:77341,course:77342
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### 回答

```json
{
  "course:77341": true,
  "course:77342": false
}
```

一意の要求された整形式の各コースIDがキーです。 `true`は、アカウントのデフォルトカタログルートを含む、学習者に表示されるカタログ内のメンバーシップを示します。 `false`は、非メンバーシップ、見つからないコース、またはアカウント外のコースを対象としています。コースがグローバルに存在しない証拠ではありません。 出力で重複が折りたたまれますが、submitted-IDキャップは引き続き送信された値をカウントします。

これは、完全なLO権限または登録適格チェックではありません。 肯定的な結果は、出版物、利用可能な席、オープン期限、前提条件、セルフ登録、または有償の使用権限を確立しません。

### エラーとチェック

| 条件 | HTTPと診断 | 注文トラブルシューティング |
| --- | --- | --- |
| IDが見つからないか、空であるか、クエリ構文が正しくありません | 400;パラメーターまたはBAD_REQUESTがありません | &#x200B;1. 開発者：コンマで区切られたパブリックIDとして、空ではないIDを指定します。角かっこや引用符、二重のコンマは使用しません。 2.デベロッパー：学習者コースリストで返されたIDを使用します。 3.管理者/作成者：UI変更フィックスがないか、入力が欠落しているか形式が正しくありません。 |
| コース以外のLOの種類 | 400; BAD_REQUEST | &#x200B;1. 開発者：このコースのみの呼び出しから、学習プログラム、資格認定、作業計画書IDを削除します。 2.デベロッパー：代わりに、サポートされているLO詳細ワークフローを使用します。 3.管理者：カタログの共有で、有効なコースIDを確認する必要があります。 |
| 10を超える送信済みID | 400; BAD_REQUEST | &#x200B;1. 開発者：リクエストを、重複を含む最大10個の送信済み値のバッチに分割します。 2.開発者：失敗した各リクエストをエラーとして保存します。成功した偽マップを作成しないでください。 3.統合管理者：このバッチキャップは、追加の付与によって増加することはありません。 |

調査する必要がある有効な間違った結果について、**管理者**&#x200B;はカタログ/コンテンツ、有効化された状態、共有、およびテスト学習者のグループを確認します。 **作成者**&#x200B;は、パブリケーションとインスタンスを個別にチェックします。メンバーシップだけでは、これらの質問には回答しません。

### ページ番号割り当ての並べ替えと含める

- **ページ割り付け：**&#x200B;なし、バッチキャップ10。
- **並べ替え：**&#x200B;並べ替えパラメーターは公開されていません。追加しないでください。
- **Include:**&#x200B;いずれのロールにも公開されていません。応答は直接のブール型マップです。 管理者の役割はサポートされていません。

### 一般的なリクエストチェック

認証エラーまたはアクセス許可エラーの場合は、[アクセスとトークン](#error-access)を使用してください。 形式が正しくないID、パラメーター、またはJSONの場合は、[要求形式](#error-format)を使用してください。 含めるまたはページングエラーの場合は、[含めるまたはページング](#error-include)を使用します。 これらのトラブルシューティングセクションでは、開発者および該当する統合管理者、管理者、作成者のチェックについて説明します。 変更されていない無効な要求を再試行しないでください。

## エンドポイント5

**GET /learningObjects/{id}/relatedLOs**

**目的：**&#x200B;関連する学習を取得します。

### 利用可能性と評価

| コンテキスト | 利用可能性とOAuth付与 | 公開料金 |
| --- | --- | --- |
| 学習者 | `learner:read` | 15 rpm |
| 管理者 | この操作ではサポートされていません | 適用外 |

**要求本文：**&#x200B;なし。 この操作にはJSON要求本文がありません。

### パラメーター

| パラメーター | 場所 | タイプ | 学習者 | 管理者 | 意味 |
| --- | --- | --- | --- | --- | --- |
| `include` | クエリ | string | オプション | 未公開 | 関連リソースパス。 このエンドポイントおよびセクション5で、ロール固有のパスを使用します。 |
| `limit` | クエリ | integer | オプション、既定`5` | 未公開 | これは、返されるRelatedLOの数の上限です |
| `id` | パス | string | 必須 | 未公開 | データが要求される学習目標のIDを指定します。このIDには必要な権限が適用されます。 |
| `type` | クエリ | string | オプション、既定`"recommendations"`、許可： `recommendations`、`learningPrograms`、`sourceAlternateLOs` | 未公開 | 取得する関連LOのタイプ。 推奨は推奨LOを返しますが、学習プログラムは関連する学習プログラムを返します |

### 関連する学習の取得

学習者のLOリスト/詳細からLO IDを使用します。 `sourceAlternateLOs`の対象は、コースまたは学習プログラムである必要があります。

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=recommendations&limit=5
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "course:77342",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Secure Cloud Operations"
          }
        ]
      }
    }
  ],
  "meta": {
    "count": 1
  }
}
```

### 関連付けモード

| type | 意味 | 重要な区別 |
| --- | --- | --- |
| おすすめ | 推奨される関連学習、デフォルト | 推奨データと学習者の可視性によって候補が決定されます |
| 学習プログラム | 関連学習プログラム | 推奨ランキングの同義語ではありません |
| sourceAlternateLOs | ターゲットLOを完了できる目に見える代替案 | コース/学習プログラムのターゲットのみ。設定は学習者の完了履歴ではありません。 |

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=learningPrograms&limit=5
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=sourceAlternateLOs&limit=5
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=recommendations&limit=5&include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

必要に応じて、構成済みのバッジ定義に`instances.badge`を追加します。 返されたLOとインスタンスIDに従います。関連項目は登録になりません。 `meta.count`は、制限を適用した後に返された数を超える可能性があります。表示される候補が0の場合、空の成功したリストを返すことができます。

### エラーとチェック

| 条件 | HTTPと診断 | 注文トラブルシューティング |
| --- | --- | --- |
| 無効なソースIDまたはサポートされていない型値 | 400; BAD_REQUESTまたはFIELD_TYPE_INCORRECT | &#x200B;1. 開発者：ソースLOを再検出し、公開されたタイプ値のいずれかを選択します。 2.管理者：学習者カタログ/オーディエンスへのアクセスを確認します。 3.作成者：出版物と、目的の親子または代替学習構成を確認します。 |
| ソースの代替案の認定または作業計画書のターゲット | 400; BAD_REQUEST | &#x200B;1. 開発者： sourceAlternateLOにコースまたは学習プログラムターゲットを使用します。 2.作成者/管理者：そのターゲットに対して代替完了関係が設定されていることを確認します。 3.開発者：空の、または無関係の推奨リストから代替完了を推測しないでください。 |
| 結果がありません | 200；空のデータリスト | &#x200B;1. 開発者：学習者とリクエストされたモードを確認し、空のリストとエラーを区別します。 2.管理者：関連する推奨事項とカタログの共有を確認します。 3.作成者：公開された関連コンテンツまたは代替コンテンツを確認します。オプションリストを入力するためにアクセスを広げないでください。 |

正の`limit`を使用してください。 Recommendationsおよび関連プログラムモードでは、結果の上限は10です。 ソースの代替文字は、最大で50の表示可能な候補を検討します。いずれのモードでも、カーソル書き出しは可能です。

### ページ番号割り当ての並べ替えと含める

- **ページ割り付け：** Top-Nの制限、既定5。 カーソル/オフセットの継続は公開されません。meta.countはページシーケンスの証拠ではありません。
- **並べ替え：**&#x200B;並べ替えパラメーターがありません。モード固有の返された順序を使用してください。
- **含める：**&#x200B;学習者のみ インスタンス、次にinstances.badgeから始めます。コンテンツのニーズが高い場合は、LO詳細を使用してください。

### 一般的なリクエストチェック

認証エラーまたはアクセス許可エラーの場合は、[アクセスとトークン](#error-access)を使用してください。 形式が正しくないID、パラメーター、またはJSONの場合は、[要求形式](#error-format)を使用してください。 含めるまたはページングエラーの場合は、[含めるまたはページング](#error-include)を使用します。 これらのトラブルシューティングセクションでは、開発者および該当する統合管理者、管理者、作成者のチェックについて説明します。 変更されていない無効な要求を再試行しないでください。

## エンドポイント6

**GET /learningObjects/{loId}/applicableCertification**

**目的：**&#x200B;適用可能な資格認定を解決します。

### 利用可能性と評価

| コンテキスト | 利用可能性とOAuth付与 | 公開料金 |
| --- | --- | --- |
| 学習者 | `learner:read` | 70 rpm |
| 管理者 | この操作ではサポートされていません | 適用外 |

**要求本文：**&#x200B;なし。 この操作にはJSON要求本文がありません。

### パラメーター

| パラメーター | 場所 | タイプ | 学習者 | 管理者 | 意味 |
| --- | --- | --- | --- | --- | --- |
| `include` | クエリ | string | オプション | 未公開 | 関連リソースパス。 このエンドポイントおよびセクション5で、ロール固有のパスを使用します。 |
| `loId` | パス | string | 必須 | 未公開 | GET /learningObjectsからのパブリックLO ID。 次の「サポートされているLOの種類と前提条件」を参照してください。 |

### ルートIDを選択

1. 学習者のLO詳細エンドポイントを使用して資格認定を取得します。
2. `data.attributes.rootCertificationId`を読み取ります。 返された公開証明書IDを変更せずに使用します。
3. 同じ学習者コンテキストで解決エンドポイントを呼び出します。 インスタンス/登録IDを置き換えたり、最新バージョンをルートと想定したりしないでください。

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/certification:2201/applicableCertification
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "certification:2202",
    "type": "learningObject",
    "attributes": {
      "loType": "certification",
      "rootCertificationId": "certification:2201",
      "recurVersion": 2,
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Certification"
        }
      ]
    }
  }
}
```

この例では、入力ルートと異なる解決済みバージョンを示しています。 チェーン内の学習者の非再帰登録が、繰り返しのバージョン順に最初に考慮されます。 それ以外の場合は、繰り返しまたは削除されていない最新の資格認定バージョンが選択されます。 選択したLOは学習者の表示に合格する必要があります。これは、最新の公開済みバージョンまたは古い表示バージョンを返すという無条件の約束ではありません。

### 解決された資格認定を展開する

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/certification:2201/applicableCertification?include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/certification:2201/applicableCertification?include=subLOs.instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

応答のプライマリ`data.id`は解決された証明IDです。 後続のインスタンス操作には`instances`リンクを使用し、構成コースを特定するには`subLOs`を使用します。 戻されたバージョンのインスタンスを識別するようにルートIDを使用し続けないでください。

### エラーとチェック

| 条件 | HTTPと診断 | 注文トラブルシューティング |
| --- | --- | --- |
| IDの形式が正しくないか、種類が間違っているか、ルート証明書ではありません。 | 400; BAD_REQUESTまたは入力診断 | &#x200B;1. 開発者：学習者の資格認定の詳細からrootCertificationIdを取得し、資格認定のプレフィックスを保持します。 2.デベロッパー：コース、インスタンス、または登録IDを渡さない。 3.管理者：返されたルート/バージョンが予期されたものでない場合は、目的の認証チェーンを確認します。 |
| 該当する、または目に見える認定なし | 400; OBJECT_DOESNT_EXIST | &#x200B;1. 開発者：ログインしている学習者とアカウントを確認し、その学習者を使用して資格認定を再発見してください。 2.管理者：カタログの共有と、証明書/バージョンの設定を確認します。 3.作成者/管理者：ライフサイクルと使用可能なコンテンツを確認します。管理者のIDを学習者の上書きとして使用しないでください。 |

### ページ番号割り当ての並べ替えと含める

- **ページ番号：**&#x200B;なし。該当するLOが1つ解決されます。
- **並べ替え：**&#x200B;並べ替えパラメーターは公開されていません。追加しないでください。
- **含める：**&#x200B;学習者のみ インスタンスから始めます。subLOs.instancesは構成員の学習を識別できます。 data.idは、入力ルートではなく、解決バージョンとして読み取ります。

### 一般的なリクエストチェック

認証エラーまたはアクセス許可エラーの場合は、[アクセスとトークン](#error-access)を使用してください。 形式が正しくないID、パラメーター、またはJSONの場合は、[要求形式](#error-format)を使用してください。 含めるまたはページングエラーの場合は、[含めるまたはページング](#error-include)を使用します。 これらのトラブルシューティングセクションでは、開発者および該当する統合管理者、管理者、作成者のチェックについて説明します。 変更されていない無効な要求を再試行しないでください。

## エンドポイント7

**GET /learningObjects/{loId}/instances/{loInstanceId}**

**目的：**&#x200B;インスタンスを取得します。

### 利用可能性と評価

| コンテキスト | 利用可能性とOAuth付与 | 公開料金 |
| --- | --- | --- |
| 学習者 | `learner:read` | 15 rpm |
| 管理者 | `admin:read` | オペレーションごとのレートが公開されていません |

**要求本文：**&#x200B;なし。 この操作にはJSON要求本文がありません。

### パラメーター

| パラメーター | 場所 | タイプ | 学習者 | 管理者 | 意味 |
| --- | --- | --- | --- | --- | --- |
| `include` | クエリ | string | オプション | オプション | 関連リソースパス。 このエンドポイントおよびセクション5で、ロール固有のパスを使用します。 |
| `loId` | パス | string | 必須 | 必須 | GET /learningObjectsからのパブリックLO ID。 次の「サポートされているLOの種類と前提条件」を参照してください。 |
| `loInstanceId` | パス | string | 必須 | 必須 | include=instancesを指定したLO詳細のインスタンスID。 同じLOのインスタンスを選択します。 |

### LOのインスタンスを選択

`GET /learningObjects/{id}?include=instances`から`loId`と`loInstanceId`を取得します。 登録IDまたは推測されたスケジュール番号ではなく、返された完全なインスタンスIDを使用します。

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341_88001",
    "type": "learningObjectInstance",
    "attributes": {
      "isDefault": true,
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Default Instance"
        }
      ]
    },
    "relationships": {
      "loResources": {
        "data": [
          {
            "id": "course:77341_88001_99001_0",
            "type": "learningObjectResource"
          }
        ]
      }
    }
  }
}
```

この短縮インスタンス応答は、モジュールにリンクしますが、モジュールを展開しません。 Inspectは、登録者の選択肢を提示する前に、日付/期限、人数構成、および利用可能な関係を作成しました。 インスタンス定義が、学習者の登録またはライブシートの予約ではありません。

### モジュールを展開

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001?include=loResources
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001?include=loResources.resources
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

`data.relationships.loResources.data[]`を`learningObjectResource`に解決し、次に各モジュールの`resources`リレーションシップを`resource`に解決します。 構成されたバッジを取得するには、`include=badge`を使用します。 学習者の登録が可能な場合は、学習者モデルの`enrollment`関係を使用します。これは管理者関係ではありません。 インスタンスモデルは、コースの登録リンケージを記述します。すべてのLOタイプが同じリンケージを持つとは限りません。

### エラーとチェック

| 条件 | HTTPと診断 | 注文トラブルシューティング |
| --- | --- | --- |
| LO/インスタンスのペアの形式が正しくないか、一致しません | 400; BAD_REQUEST | &#x200B;1. 開発者：同じLO詳細応答から両方のIDを取得し、変更せずにエンコードします。 2.デベロッパー：ユーザーの登録IDをloInstanceIdに置き換えないでください。 3.管理者/作成者：古いIDを保持していた場合、目的のLOで選択したインスタンスを確認します。 |
| 学習者にLOが表示されない | 400; OBJECT_DOESNT_EXIST | &#x200B;1. 開発者：目的の学習者とアカウントを使用してニーズ発見をテストします。 2.管理者：カタログのコンテンツ/共有およびグループメンバーシップを確認します。 3.作成者：公開済み/ライフサイクルの状態と対象のインスタンスを確認します。 |
| 空または部分的な詳細データ | 正常に応答すると、使用可能なインスタンスリソースが不足する可能性があります | &#x200B;1. 開発者：データおよび診断を検査し、現在のインスタンスを再検出します。 2.管理者/作成者：インスタンスが廃止、置換、または削除されたかどうかを確認し、利用可能なインスタンスを選択します。 3.開発者： HTTP 200のみを、インスタンスを登録または起動できる証拠として扱わないでください。 |

### ページ番号割り当ての並べ替えと含める

- **ページ割り付け：**&#x200B;なし、単一インスタンス。
- **並べ替え：**&#x200B;並べ替えパラメーターは公開されていません。追加しないでください。
- **含める：**&#x200B;両方のロールが適用可能なインスタンスリレーションシップをサポートしています。 クリーンな呼び出し、loResources、loResources.resourcesが表示されます。 学習者の登録は学習者のみとなります。

### 一般的なリクエストチェック

認証エラーまたはアクセス許可エラーの場合は、[アクセスとトークン](#error-access)を使用してください。 形式が正しくないID、パラメーター、またはJSONの場合は、[要求形式](#error-format)を使用してください。 含めるまたはページングエラーの場合は、[含めるまたはページング](#error-include)を使用します。 これらのトラブルシューティングセクションでは、開発者および該当する統合管理者、管理者、作成者のチェックについて説明します。 変更されていない無効な要求を再試行しないでください。

## エンドポイント8

**GET /learningObjects/{loId}/instances/{loInstanceId}/conflictingSessions**

**目的：**&#x200B;競合するセッションを取得します。

### 利用可能性と評価

| コンテキスト | 利用可能性とOAuth付与 | 公開料金 |
| --- | --- | --- |
| 学習者 | `learner:read` | 15 rpm |
| 管理者 | この操作ではサポートされていません | 適用外 |

**要求本文：**&#x200B;なし。 この操作にはJSON要求本文がありません。

### パラメーター

| パラメーター | 場所 | タイプ | 学習者 | 管理者 | 意味 |
| --- | --- | --- | --- | --- | --- |
| `include` | クエリ | string | オプション | 未公開 | 関連リソースパス。 このエンドポイントおよびセクション5で、ロール固有のパスを使用します。 |
| `page[offset]` | クエリ | integer | オプション、既定`0` | 未公開 | 負でない開始位置、既定は0。 この操作では、カーソルではなくオフセットページングを使用します。 |
| `page[limit]` | クエリ | integer | オプション、既定`10` | 未公開 | ページサイズ： includeが指定されていない場合を含め、1 ～ 10の範囲で指定します。 |
| `loId` | パス | string | 必須 | 未公開 | GET /learningObjectsからのパブリックLO ID。 次の「サポートされているLOの種類と前提条件」を参照してください。 |
| `loInstanceId` | パス | string | 必須 | 未公開 | include=instancesを指定したLO詳細のインスタンスID。 同じLOのインスタンスを選択します。 |

### 重複するセッションの検索

LOおよびLO詳細から選択したインスタンスIDを使用します。 これは学習者のコンテキストチェックであり、場所の予約や学習者の登録は行われません。

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/conflictingSessions?page[offset]=0&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "example-conflict-id",
      "type": "sessionConflict",
      "relationships": {
        "course": {
          "data": {
            "id": "course:77342",
            "type": "learningObject"
          }
        },
        "courseInstance": {
          "data": {
            "id": "course:77342_88003",
            "type": "learningObjectInstance"
          }
        },
        "learningObjectResource": {
          "data": {
            "id": "course:77342_88003_99002_0",
            "type": "learningObjectResource"
          }
        },
        "rootLearningObject": {
          "data": {
            "id": "learningProgram:9102",
            "type": "learningObject"
          }
        },
        "rootLearningObjectInstance": {
          "data": {
            "id": "learningProgram:9102_91021",
            "type": "learningObjectInstance"
          }
        }
      }
    }
  ]
}
```

コースのタイトルやセッション時間をルート属性として指定するのではなく、競合の関係を読み取ります。 `course`は競合するコースを識別します。`rootLearningObject`は学習プログラムまたは他のルートLOを含むコースを識別できます。 競合を表示する場合は、特定のインスタンスとモジュールのリンクを維持します。

### 競合の詳細を展開

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/conflictingSessions?page[offset]=0&page[limit]=10&include=learningObjectResource
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/conflictingSessions?page[offset]=0&page[limit]=10&include=learningObjectResource.resources,course,courseInstance
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

該当するセッション情報については、モジュールのコンテンツ/配信リソースを解決してください。 空の成功リストは、そのリクエストコンテキストに対して返される競合がないことを意味します。これは、利用可能なシート、有料の使用権限、または登録資格の証明ではありません。 競合データは、スケジュールと登録の変更に伴って変更される可能性があります。

### エラーとチェック

| 条件 | HTTPと診断 | 注文トラブルシューティング |
| --- | --- | --- |
| 不正なLO/インスタンスペアまたは作業計画書ターゲット | 400; BAD_REQUEST | &#x200B;1. 開発者：同じLOのインスタンスを使用し、作業計画書のターゲットを送信しません。 2.管理者/作成者：対象のコース/プログラムインスタンスとそのセッションマッピングを確認します。 3.開発者：正しいIDで読み取りを繰り返します。 |
| 負のオフセット、無効な上限または含む | 400; BAD_REQUEST、PAGE_LIMIT_OVER_MAXまたはモデルパス診断 | &#x200B;1. 開発者：オフセットを0から開始し、ページ制限を1から10に保ち、公開されたリレーションシップを使用します。 2.開発者：後続の要求に対して、同じロール/インスタンスおよび通常のページングコントロールを使用します。 3.管理者/作成者： UIを変更しないと、負のページ番号や無効な関係名が修正される。 |
| 競合の取得に失敗する | 入力/サービス診断です。空の競合リストではありません | &#x200B;1. 開発者：ステータスと不要な応答の詳細を保持します。競合せずにエラーを置き換えないでください。 2.管理者/作成者：エラーが1つの構成済みインスタンスに固有のものであれば、関連するインスタンスセッションを確認します。 3.開発者：不要なIDを削除し、有効な読み取りが失敗し続ける場合にサポートに応答します。 |

### ページ番号割り当ての並べ替えと含める

- **ページ割り付け：**&#x200B;オフセット、既定0、ページサイズの既定値/最大10。 指定されている場合は次に進み、指定されていない場合は要求されたページサイズだけ進み、空のターミナルページで停止します。
- **並べ替え：**&#x200B;構成可能な並べ替えは公開されていません。カスタムの並べ替えに依存しないでください。
- **含める：**&#x200B;学習者のみ learningObjectResource、learningObjectResource.resourcesの順に操作を開始します。 courseおよびcourseInstanceは、対応するコンテキストを指定できます。

### 一般的なリクエストチェック

認証エラーまたはアクセス許可エラーの場合は、[アクセスとトークン](#error-access)を使用してください。 形式が正しくないID、パラメーター、またはJSONの場合は、[要求形式](#error-format)を使用してください。 含めるまたはページングエラーの場合は、[含めるまたはページング](#error-include)を使用します。 これらのトラブルシューティングセクションでは、開発者および該当する統合管理者、管理者、作成者のチェックについて説明します。 変更されていない無効な要求を再試行しないでください。

## エンドポイント9

**GET /learningObjects/{loId}/instances/{loInstanceId}/l1Feedback**

**目的：** L1フィードバックフォームを取得します。

### 利用可能性と評価

| コンテキスト | 利用可能性とOAuth付与 | 公開料金 |
| --- | --- | --- |
| 学習者 | `learner:read` | 15 rpm |
| 管理者 | この操作ではサポートされていません | 適用外 |

**要求本文：**&#x200B;なし。 この操作にはJSON要求本文がありません。

### パラメーター

| パラメーター | 場所 | タイプ | 学習者 | 管理者 | 意味 |
| --- | --- | --- | --- | --- | --- |
| `loId` | パス | string | 必須 | 未公開 | GET /learningObjectsからのパブリックLO ID。 次の「サポートされているLOの種類と前提条件」を参照してください。 |
| `loInstanceId` | パス | string | 必須 | 未公開 | include=instancesを指定したLO詳細のインスタンスID。 同じLOのインスタンスを選択します。 |

### 回答を送信する前にフォームを取得する

コースまたは学習プログラムと、LO詳細から選択したインスタンスIDを使用します。 インスタンスでフィードバックが有効になっている必要があります。 必要な学習を完了する前にフォームを送信する権限は、フォーム自体にはありません。

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/l1Feedback
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "example-feedback-form-id",
    "type": "feedbackInfo",
    "attributes": {
      "score": 0,
      "showAutomatically": true,
      "questions": [
        {
          "questionId": "1",
          "questionType": "scaleTen",
          "mandatory": true,
          "order": 1,
          "rangeStart": 1,
          "rangeEnd": 10
        }
      ]
    }
  }
}
```

`data.attributes.questions[]`を直接読み取ります。 これらは埋め込み質問オブジェクトであり、`questions`という名前のリレーションシップではありません。 返された各`questionId`と`questionType`を保持します。 `mandatory`、`rangeStart`、`rangeEnd`および`textMaxLength`のフィールドが返されたら尊重します。 この例は、1つの尺度質問を持つフォームです。この質問は、別のフォームを持つインスタンスに再利用しないでください。

`showAutomatically`は、フィードバックプレゼンテーションの設定を記述します。 このフォームのIDは、`POST /enrollments/{id}/l1Feedback`で使用されている学習者の登録IDの代わりにはなりません。 学習者の登録リスト/詳細から登録IDを取得します。

### UIでのフィードバックの設定

1. **管理者：**&#x200B;は、特定のコースや学習プログラムのインスタンスに割り当てられたフォームを確認します。
2. 再利用可能なフォームを使用しているアカウントで、**フィードバックフォーム**&#x200B;とコースの&#x200B;**学習者フィードバック**&#x200B;の設定を確認します。 既存のインスタンスは、割り当てられたフォームを保持できます。
3. 既存のフィードバックUIで、**設定/フィードバック**&#x200B;とインスタンスのL1フィードバック設定を確認します。
4. 学習プログラム内のコースの場合、プログラムのコースごとのフィードバック設定とコースインスタンスフィードバック設定を確認します。一方のトグルがもう一方のトグルと置き換わるわけではありません。
5. **開発者：**&#x200B;は、構成が変更された後、回答を作成する前に再度フォームを取得します。

### エラーとチェック

| 条件 | HTTPと診断 | 注文トラブルシューティング |
| --- | --- | --- |
| フィードバックが無効になっているか、使用できるフォームがありません | 400; OBJECT_DOESNT_EXIST；要求されたlearningObjectのフィードバックが有効になっていません | &#x200B;1. 開発者：コース/プログラムとインスタンスIDを正確に確認します。 2.管理者：そのインスタンスでフィードバックを有効/確認し、該当するフィードバックUIで割り当てられたフォームを確認します。 3.デベロッパー：このGETを繰り返してから送信します。不足している質問を作成しないでください。 |
| サポートされていないLOの種類または無効なペア | 400; INCORRECT_FIELD_VALUEまたはBAD_REQUEST | &#x200B;1. 開発者：コースまたはlearningProgramとそれに属するインスタンスを使用します。 2.管理者：目的のトレーニングとインスタンスの選択を確認します。 3.デベロッパー：UIのほかの場所で提供されているフィードバック機能から、資格認定APIサポートを推測しないでください。 |
| 学習者がLOを取得できない | 400; OBJECT_DOESNT_EXIST | &#x200B;1. 開発者：対象の学習者と正しい地域/アカウントを使用します。 2.管理者：カタログの共有/オーディエンスを確認します。 3.作成者：出版物と意図する例を確認します。 |

### ページ番号割り当ての並べ替えと含める

- **ページ番号：**&#x200B;なし、1つのフォーム。
- **並べ替え：**&#x200B;並べ替えパラメーターは公開されていません。追加しないでください。
- **含める：**&#x200B;どちらのロールでも公開されていません。 質問を属性として読み取り、個別のフィードバック送信エンドポイントを回答に使用します。

### 一般的なリクエストチェック

認証エラーまたはアクセス許可エラーの場合は、[アクセスとトークン](#error-access)を使用してください。 形式が正しくないID、パラメーター、またはJSONの場合は、[要求形式](#error-format)を使用してください。 含めるまたはページングエラーの場合は、[含めるまたはページング](#error-include)を使用します。 これらのトラブルシューティングセクションでは、開発者および該当する統合管理者、管理者、作成者のチェックについて説明します。 変更されていない無効な要求を再試行しないでください。

## エンドポイント10

**POST/learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion**

**目的：**&#x200B;アダプティブ完了を更新します。

### 利用可能性と評価

| コンテキスト | 利用可能性とOAuth付与 | 公開料金 |
| --- | --- | --- |
| 学習者 | `learner:write` | 10 rpm |
| 管理者 | この操作ではサポートされていません | 適用外 |

**要求本文：**&#x200B;なし。 この操作にはJSON要求本文がありません。

### パラメーター

| パラメーター | 場所 | タイプ | 学習者 | 管理者 | 意味 |
| --- | --- | --- | --- | --- | --- |
| `loId` | パス | string | 必須 | 未公開 | GET /learningObjectsからのパブリックLO ID。 次の「サポートされているLOの種類と前提条件」を参照してください。 |
| `loInstanceId` | パス | string | 必須 | 未公開 | include=instancesを指定したLO詳細のインスタンスID。 同じLOのインスタンスを選択します。 |

### 対象となるアダプティブ学習にのみ使用

この操作により、**アダプティブコースまたはアダプティブ学習プログラム**&#x200B;でサインインした学習者の完了がロールバックされます。 これにより、そのインスタンスの完了とパス結果がクリアされます。 コースの場合は、学習者の非アクティブなモジュール登録がアクティブ状態または待機状態に戻り、進捗通知が送信され、それに依存する別の完了のロールバックがトリガーされます。 これは、読み取り、一般的なマークコンプリートコマンド、モジュールリセットまたはキャッシュ更新ではありません。

**アクセス許可：** `learner:write` **本文：**&#x200B;なし。 **サポートされているLOの種類：** `course`および`learningProgram`と、アダプティブコンテンツの前提条件です。

### 前提条件

1. **管理者/作成者：**&#x200B;ターゲットが、テスト学習者に対して構成された適応型学習であることを確認します。この通話を利用可能にするためだけに、関連のないコース構成を変更しないでください。
2. **開発者：**&#x200B;学習者のLO詳細からLO/インスタンスIDを取得し、現在の学習者の登録を`GET /enrollments`またはその詳細から確認します。
3. 学習者は、関連するインスタンスに登録して完了する必要があります。 コースの場合、その学習者に対して適用可能な必須モジュールが存在する必要があります。
4. 完了更新の実施要件は、変更前にチェックされます。 完了したレコードによって、すべての更新リクエストが自動的に有効になるわけではありません。
5. テストアカウントと、学習者の故意の確認を使用します（アクションによって学習の進行状況が変わるためです）。

### リクエストと回答

両方のIDを、目的のアダプティブコースとそのインスタンスで置き換えます。 体は空にしておきなさい。

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/refreshCompletion
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 200 OK
```

学習プログラムの場合は、独自のLOおよびインスタンスIDを使用します。

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/learningProgram:9102/instances/learningProgram:9102_91021/refreshCompletion
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### 結果の確認

1. 応答/検出で現在の登録が変わっていなければ、変更前に取得した登録IDを使用して、同じ学習者の登録をもう一度読み取ります。
2. HTTPステータスだけでなく、Inspect `state`、`dateCompleted`、`progressPercent`および適用可能なモジュール評価。
3. 学習者に適用できるコンテンツのLO/インスタンスの詳細を再度読みます。 完了した学習を示すアプリケーションビューを更新します。
4. バッジやすべての下流レポートが変更されないことを約束しないでください。 このアクションでは、進捗通知が送信され、この完了に依存する代替完了がロールバックされます。 使用する前に、管理者と一緒に目的の学習者ワークフローを確認します。

### エラーとチェック

| 条件 | HTTPと診断 | 注文トラブルシューティング |
| --- | --- | --- |
| 未登録 | 400; errorId ERROR_NOT_ENROLLED when returned | &#x200B;1. 開発者：現在の学習者の登録を取得し、LO IDとインスタンスIDの両方を確認します。 2.管理者：ターゲットコース/プログラムおよび選択したインスタンスの下で学習者を確認します。 3.開発者：実際の登録コンテキストを使用します。この自己専用操作に別のユーザーIDを追加しないでください。 |
| 未完了 | 400; errorId ERROR_NOT_COMPLETED when returned | &#x200B;1. 開発者： refreshを呼び出す前に、登録状態/dateCompletedを読み取ります。 2.管理者：学習者の完了レコードと選択したインスタンスを確認します。 3.開発者：refreshCompletionを使用して、未完了の学習が完了したことをマークしないでください。 |
| 完了の更新の対象外 | 400; errorId ERROR_NOT_ELIGIBLE_FOR_ROLLBACKが返された場合 | &#x200B;1. 開発者：自動再試行を停止し、学習者の登録/コンテンツを再度読み取ります。 2.管理者/作成者：アダプティブ設定および適用可能な完了要件を確認します。 3.開発者：意図された対象のワークフローを介してのみ更新をリクエストします。学習ルールをオーバーライドするものではありません。 |
| ターゲットがアダプティブでないか無効です | 400。適応型ではないコースまたは学習プログラムは、タイトル`An internal error occurred`を返します。 | &#x200B;1. 開発者：パブリックIDの種類と、インスタンスがそのIDに属していることを確認します。 2.管理者/作成者：意図するコンテンツがアダプティブであることを確認します。 3.デベロッパー：通常のコース、資格認定や作業計画書に置き換えないでください。 |

これらのパブリックエラーのカテゴリの状態は400ですが、アップストリーム名が`code`ではなく`errorId`に表示される可能性があります。 拒否された要求には、タイトル`An internal error occurred`を含めることもできます。したがって、大文字の名前ではなく、HTTPステータス`title`と`source.info`で一致します。 セクション39で説明されているように、完全な応答を使用します。

### ページ番号割り当ての並べ替えと含める

- **ページ番号：**&#x200B;なし。
- **並べ替え：**&#x200B;並べ替えパラメーターは公開されていません。追加しないでください。
- **含める：**&#x200B;は公開されていません。 成功した応答は空です。後で登録/詳細GETを使用してください。

### 一般的なリクエストチェック

認証エラーまたはアクセス許可エラーの場合は、[アクセスとトークン](#error-access)を使用してください。 形式が正しくないID、パラメーター、またはJSONの場合は、[要求形式](#error-format)を使用してください。 含めるまたはページングエラーの場合は、[含めるまたはページング](#error-include)を使用します。 これらのトラブルシューティングセクションでは、開発者および該当する統合管理者、管理者、作成者のチェックについて説明します。 変更されていない無効な要求を再試行しないでください。

## エンドポイント11

**GET /learningObjects/{loId}/instances/{loInstanceId}/summary**

**目的：**&#x200B;インスタンスの概要を取得します。

### 利用可能性と評価

| コンテキスト | 利用可能性とOAuth付与 | 公開料金 |
| --- | --- | --- |
| 学習者 | `learner:read` | 80 rpm |
| 管理者 | `admin:read` | オペレーションごとのレートが公開されていません |

**要求本文：**&#x200B;なし。 この操作にはJSON要求本文がありません。

### パラメーター

| パラメーター | 場所 | タイプ | 学習者 | 管理者 | 意味 |
| --- | --- | --- | --- | --- | --- |
| `loId` | パス | string | 必須 | 必須 | GET /learningObjectsからのパブリックLO ID。 次の「サポートされているLOの種類と前提条件」を参照してください。 |
| `loInstanceId` | パス | string | 必須 | 必須 | include=instancesを指定したLO詳細のインスタンスID。 同じLOのインスタンスを選択します。 |
| `excludeCompletionCount` | クエリ | ブール値 | オプション | 未公開 | LOInstanceサマリーの一部として完了数を除外するかどうかを指定します。除外すると、パフォーマンスが向上します |

### インスタンスのカウントの取得

登録IDではなく、LO詳細から返されたインスタンスIDを使用します。

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/summary
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/summary
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "example-summary-id",
    "type": "loInstanceSummary",
    "attributes": {
      "seatLimit": 30,
      "enrollmentCount": 18,
      "waitlistCount": 2,
      "completionCount": 8,
      "waitlistLimit": 10
    }
  }
}
```

概要では、インスタンスレベルの情報が報告されます。 フィールドの適用性は、LOの種類と使用可能な構成によって異なります。 人数制限/人数制限は、予約や、後の登録が成功することを保証するものではありません。 他のインスタンス・オペレーションでは、実インスタンスIDとLO詳細を維持してください。サマリー・レコードIDは、自分自身を構築するための登録またはインスタンス識別子ではありません。

### 学習者の完了数オプション

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/summary?excludeCompletionCount=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

`excludeCompletionCount`は学習者パラメーターです。 完了数の省略は、ゼロ完了と同じではありません。 管理者クエリコントロールとしては公開されません。

### エラーとチェック

| 条件 | HTTPと診断 | 注文トラブルシューティング |
| --- | --- | --- |
| LO/インスタンス識別子が正しくありません | 400または使用できない詳細結果 | &#x200B;1. 開発者：目的のLOでインスタンスを再検出し、両方の完全なIDを保持します。 2.管理者/作成者：選択したインスタンスとライフサイクルを確認します（古い識別子が解決されなくなった場合）。 3.開発者：データおよび診断を検査し、エラーの代わりにゼロカウントを使用します。 |
| 学習者がアクセス可能または利用できないコンテンツ | 診断/アクセスがないか、使用可能な概要がありません | &#x200B;1. 開発者：学習者のコンテキストと地域ホストを確認します。 2.管理者：カタログ/オーディエンスと選択したインスタンスを確認します。 3.作成者：必要に応じてコンテンツライフサイクルを確認します。利用できない概要をライブ容量として扱わないでください。 |

### ページ番号割り当ての並べ替えと含める

- **ページ割り付け：**&#x200B;なし、1つの概要。
- **並べ替え：**&#x200B;並べ替えパラメーターは公開されていません。追加しないでください。
- **含める：**&#x200B;は公開されていません。 カウントは属性であり、拡張する関係ではありません。 リンクされたリソースにLO/インスタンス詳細を使用します。

### 一般的なリクエストチェック

認証エラーまたはアクセス許可エラーの場合は、[アクセスとトークン](#error-access)を使用してください。 形式が正しくないID、パラメーター、またはJSONの場合は、[要求形式](#error-format)を使用してください。 含めるまたはページングエラーの場合は、[含めるまたはページング](#error-include)を使用します。 これらのトラブルシューティングセクションでは、開発者および該当する統合管理者、管理者、作成者のチェックについて説明します。 変更されていない無効な要求を再試行しないでください。

## エンドポイント12

**GET /preview/learningObjects**

**目的：**&#x200B;バッチでプレビューメタデータを取得します。

### 利用可能性と評価

| コンテキスト | 利用可能性とOAuth付与 | 公開料金 |
| --- | --- | --- |
| 学習者 | `learner:read` | 15 rpm |
| 管理者 | この操作ではサポートされていません | 適用外 |

**要求本文：**&#x200B;なし。 この操作にはJSON要求本文がありません。

### パラメーター

| パラメーター | 場所 | タイプ | 学習者 | 管理者 | 意味 |
| --- | --- | --- | --- | --- | --- |
| `ids` | クエリ | コンマ区切り文字列 | 必須 | 未公開 | カンマで区切られた必須のパブリックLO ID。最大100の送信IDです。 ページングやインクルードを行わない。 |

### 既知のLOの軽量メタデータを取得する

学習者`GET /learningObjects`から公開LO IDを取得します。 この操作は、コンテンツプレーヤープレビュー、オーサリングプレビューまたは無制限のドラフト書き出しではありません。

```http
GET https://learningmanager.adobe.com/primeapi/v2/preview/learningObjects?ids=course:77341,learningProgram:9102
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "example-course-preview-id",
      "type": "learningObjectPreview",
      "attributes": {
        "imageUrl": "https://example.com/images/cloud-security.png",
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Cloud Security Fundamentals"
          }
        ]
      }
    },
    {
      "id": "example-program-preview-id",
      "type": "learningObjectPreview",
      "attributes": {
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Cloud Security Learning Path"
          }
        ]
      }
    }
  ]
}
```

プレビューモデルには、軽量の`imageUrl`、`catalogLabels`および`localizedMetadata`属性が含まれています。 LOの詳細、インスタンスまたは登録操作の場合は、入力LO IDを保持します。プレビューリソースIDは置き換えないでください。

バッチでは、最大&#x200B;**100件の送信済みLO ID**&#x200B;を受け入れます。 API参照の汎用IDの説明は10です。このプレビュー操作には100-IDの制限があります。 この例では、バッチを小さく保ちます。 非表示または使用不可のレコードはバッチ結果から除外できるため、配列の位置を使用するのではなく、返されたレコードを要求されたセットと比較します。

### エラーとチェック

| 条件 | HTTPと診断 | 注文トラブルシューティング |
| --- | --- | --- |
| IDが見つからない、IDの形式が正しくない、バッチが多すぎる | 400；必須パラメーターまたはBAD_REQUEST診断 | &#x200B;1. 開発者：カンマで区切られた有効なパブリックLO IDを指定します。最大100個の送信済み値を指定できます。 2.開発者： JSONの括弧、引用符、空のトークン、識別子を別のリソースファミリーから削除します。 3.管理者/作成者： UIを設定せずに続行すると、誤った形式または大きなサイズのバッチが修正されます。 |
| 要求よりも少ないプレビューレコード | 200;データリストの短縮 | &#x200B;1. 開発者：元のLO IDを保持し、学習者の発見や詳細情報によるアクセスを確認します。 2.管理者：カタログの共有と学習者オーディエンスを確認します。 3.作成者：必要に応じて、公開やライフサイクルを確認します。プレビューが欠落していても、グローバルに削除されていると見なさないでください。 |

### ページ番号割り当ての並べ替えと含める

- **ページ番号：**&#x200B;なし、IDバッチのみ、最大100。 カーソル/オフセット/ページコントロールを追加しないでください。
- **並べ替え：**&#x200B;並べ替えパラメーターは公開されていません。追加しないでください。
- **含める：**&#x200B;は公開されていません。 このワークフローでは、プレビューメタデータにリレーションシップの拡張はありません。

### 一般的なリクエストチェック

認証エラーまたはアクセス許可エラーの場合は、[アクセスとトークン](#error-access)を使用してください。 形式が正しくないID、パラメーター、またはJSONの場合は、[要求形式](#error-format)を使用してください。 含めるまたはページングエラーの場合は、[含めるまたはページング](#error-include)を使用します。 これらのトラブルシューティングセクションでは、開発者および該当する統合管理者、管理者、作成者のチェックについて説明します。 変更されていない無効な要求を再試行しないでください。

## エンドポイント13

**GET /preview/learningObjects/{id}**

**目的：**&#x200B;プレビューメタデータを取得します。

### 利用可能性と評価

| コンテキスト | 利用可能性とOAuth付与 | 公開料金 |
| --- | --- | --- |
| 学習者 | `learner:read` | 15 rpm |
| 管理者 | `admin:read` | オペレーションごとのレートが公開されていません |

**要求本文：**&#x200B;なし。 この操作にはJSON要求本文がありません。

### パラメーター

| パラメーター | 場所 | タイプ | 学習者 | 管理者 | 意味 |
| --- | --- | --- | --- | --- | --- |
| `id` | パス | string | 必須 | 必須 | データが要求される学習目標のIDを指定します。このIDには必要な権限が適用されます。 |

### リクエスト

許可されたLO検出のLO IDを使用します。 pathは、プレビューリソース識別子ではなく、LO IDを受け入れます。

```http
GET https://learningmanager.adobe.com/primeapi/v2/preview/learningObjects/course:77341
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/preview/learningObjects/course:77341
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "example-course-preview-id",
    "type": "learningObjectPreview",
    "attributes": {
      "imageUrl": "https://example.com/images/cloud-security.png",
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Fundamentals"
        }
      ]
    }
  }
}
```

軽量なプレゼンテーションのメタデータを読み取ります。 登録設定、インスタンス、モジュール、スキル関係、または学習者の進捗状況については、対応するLO、インスタンス、および登録操作を使用します。 プレビューが可能かどうかは、学習者が項目を登録または起動できることを示すものではありません。

### エラーとチェック

| 条件 | HTTPと診断 | 注文トラブルシューティング |
| --- | --- | --- |
| 不正な形式のLO ID | 400; BAD_REQUEST | &#x200B;1. 開発者：一致する許可されたLOリストから返されたパブリックLO IDを使用します。 2.デベロッパー：インスタンス、登録、またはプレビューリソースIDを使用しないでください。 3.管理者/作成者：UIの変更を行わない場合、入力形式が修復されます。 |
| 不明または非表示の学習者ターゲット | 400; OBJECT_DOESNT_EXIST、または利用不可の応答データ | &#x200B;1. 開発者：目的の学習者トークンを使用してLOを再検出し、応答データを確認します。 2.管理者：カタログのオーディエンス/共有を確認します。 3.作成者：公開/ライフサイクルを確認してください。メタデータのエンドポイントは、ドラフトプレビューの回避策ではありません。 |

### ページ番号割り当ての並べ替えと含める

- **ページ番号：**&#x200B;なし、1つのプレビューメタデータレコードです。
- **並べ替え：**&#x200B;並べ替えパラメーターは公開されていません。追加しないでください。
- **含める：**&#x200B;は公開されていません。 LO詳細を使用して、サポートされる関係を取得します。

### 一般的なリクエストチェック

認証エラーまたはアクセス許可エラーの場合は、[アクセスとトークン](#error-access)を使用してください。 形式が正しくないID、パラメーター、またはJSONの場合は、[要求形式](#error-format)を使用してください。 含めるまたはページングエラーの場合は、[含めるまたはページング](#error-include)を使用します。 これらのトラブルシューティングセクションでは、開発者および該当する統合管理者、管理者、作成者のチェックについて説明します。 変更されていない無効な要求を再試行しないでください。

## エンドポイント14

**GET /レコメンデーション**

**目的：**&#x200B;学習者の推奨事項を取得します。

### 利用可能性と評価

| コンテキスト | 利用可能性とOAuth付与 | 公開料金 |
| --- | --- | --- |
| 学習者 | `learner:read` | 25 rpm |
| 管理者 | この操作ではサポートされていません | 適用外 |

**要求本文：**&#x200B;なし。 この操作にはJSON要求本文がありません。

### パラメーター

| パラメーター | 場所 | タイプ | 学習者 | 管理者 | 意味 |
| --- | --- | --- | --- | --- | --- |
| `include` | クエリ | string | オプション | 未公開 | 関連リソースパス。 このエンドポイントおよびセクション5で、ロール固有のパスを使用します。 |
| `page[cursor]` | クエリ | string | オプション | 未公開 | 前の要求によって返された継続。 最初の要求では省略します。ロール、フィルター、並べ替えを保持し、変更せずに含めます。 |
| `page[limit]` | クエリ | integer | オプション、既定`10` | 未公開 | ページサイズ：デフォルトは10です。空白でないincludeを含む場合の最大10とincludeを含まない場合の最大100です。 例として10を使用してください。 |
| `filter.recType` | クエリ | string | オプション、既定`"standard"`、許可： `standard`、`announcement`、`skill_interest`、`peer_group`、`multi_skill_interest` | 未公開 | 様々な種類の推奨事項を許可するフィルター |
| `filter.loTypes` | クエリ | コンマ区切り文字列 | オプション、既定`"course"`、許可： `course`、`learningProgram`、`certification`、`jobAid` | 未公開 | 学習目標のタイプに基づいてフィルターを選択します。 |
| `strip` | クエリ | integer | オプション、既定`1` | 未公開 | 対応するストリップの推奨を取得するには、1から5までのストリップの値を指定してください |

### 学習者の推奨事項の取得

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendations?filter.recType=standard&filter.loTypes=course&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "example-recommendation-id",
      "type": "recommendation",
      "attributes": {
        "reason": [
          "Recommended learning for you"
        ]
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
  ]
}
```

指定された理由テキストに`data[].attributes.reason`を読み取り、推奨されるLO IDに`relationships.learningObject.data`を読み取ります。 推奨IDがLO IDや登録ではありません。 返されるリストは学習者コンテキストであり、管理インベントリではありません。

### 推奨モード

| filter.recType | 使用状況 |
| --- | --- |
| 標準 | 標準の推奨設定；デフォルト |
| アナウンス | 発表に関する推奨事項 |
| skill_interest | スキルの関心事に基づく推奨事項 |
| peer_group | ピアグループベースの推奨事項 |
| multi_skill_interest | ストリップごとのスキルの関心事の推奨。ストリップ1 ～ 5を選択してください |

既定のLOの種類は`course`です。 パラメータテーブルで許可された種類を使用します。 `strip`の既定値は1です。ストリップ内の継続の場合は変更しないでください。 関心のある項目、お知らせ、おすすめのデータ、学習者の可視性によって、利用可能な結果が決まります。 空のリストが成功しても、別の学習者からコンテンツを表示するわけではありません。

### 推奨されるLOを展開します

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendations?filter.recType=standard&filter.loTypes=course&page[limit]=10&include=learningObject
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendations?filter.recType=standard&filter.loTypes=course&page[limit]=10&include=learningObject.instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

組み込まれた各LOリンケージを`(learningObject,id)`で一致させ、そのインスタンスを検査します。 この推奨事項では、セルフ登録、利用可能な席、完了した前提条件、有料アクセスは確立されていません。

### エラーとチェック

| 条件 | HTTPと診断 | 注文トラブルシューティング |
| --- | --- | --- |
| 不明な推奨/LOの種類または無効なストリップ | 400; FIELD_TYPE_INCORRECTまたはBAD_REQUEST | &#x200B;1. 開発者：パブリッシュされたモードとLO値のみを使用します。multi_skill_interestの場合は、ストリップ1から5を選択します。 2.開発者：古いカーソルを再利用する代わりに、モードまたはストリップを変更するときに要求を再起動します。 3.管理者：リクエストの値が正しい場合にのみ、関連する推奨事項/関心事の設定を検査します。 |
| ページが大きすぎる、または拡張が無効です | 400; PAGE_LIMIT_OVER_MAXまたはモデルパス診断 | &#x200B;1. 開発者：「含める」を使用する場合は、ページサイズを10に縮小します。 2.デベロッパー：まずlearningObject、次にlearningObject.instancesの順に操作します。 3.作成者/管理者：有効なリンクされたLOが利用できない場合は、設定された公開済みコンテンツを確認してください。 |
| 空の推奨リスト | 200；空のデータリスト | &#x200B;1. 開発者：ログインした学習者、モード、LOの種類および継続を確認します。 2.管理者：関連するアナウンス/関心/推奨事項の設定を確認します。 3.作成者：適用可能な公開されたコンテンツとメタデータを確認します。空のオプションの推奨リストは、表示をバイパスする理由ではありません。 |

### ページ番号割り当ての並べ替えと含める

- **ページ割り付け：**&#x200B;カーソル。 最初にカーソルを省略します。recType、LOの種類、strip、includeおよびページサイズは変更しないでください。 カーソルは同期チェックポイントではありません。
- **並べ替え：**&#x200B;並べ替えパラメーターが発行されていません。推奨順序を使用してください。
- **含める：**&#x200B;学習者のみ learningObject、learningObject.instancesの順に処理を開始し、LO IDとは別に推奨ルートIDを解析します。

### 一般的なリクエストチェック

認証エラーまたはアクセス許可エラーの場合は、[アクセスとトークン](#error-access)を使用してください。 形式が正しくないID、パラメーター、またはJSONの場合は、[要求形式](#error-format)を使用してください。 含めるまたはページングエラーの場合は、[含めるまたはページング](#error-include)を使用します。 これらのトラブルシューティングセクションでは、開発者および該当する統合管理者、管理者、作成者のチェックについて説明します。 変更されていない無効な要求を再試行しないでください。

## エンドポイント15

**POST/learningObjects/{id}/ブックマーク**

**目的：** LOブックマークを追加します。

### 利用可能性と評価

| コンテキスト | 利用可能性とOAuth付与 | 公開料金 |
| --- | --- | --- |
| 学習者 | `learner:read` | 15 rpm |
| 管理者 | この操作ではサポートされていません | 適用外 |

**要求本文：**&#x200B;なし。 この操作にはJSON要求本文がありません。

### パラメーター

| パラメーター | 場所 | タイプ | 学習者 | 管理者 | 意味 |
| --- | --- | --- | --- | --- | --- |
| `id` | パス | string | 必須 | 未公開 | データが要求される学習目標のIDを指定します。このIDには必要な権限が適用されます。 |

### 個人のLOブックマークを追加

**アクセス許可：** `learner:read`、これはデータ変更POSTであるにもかかわらず **本文：**&#x200B;なし。 学習者のLOの検出/詳細からLO IDを取得します。 このブックマークはLO用であり、コンテンツプレーヤー内のトピックブックマークではありません。

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/bookmark
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 201 Created
```

### ブックマークを確認

1. 同じ学習者トークンを使用して同じLOを取得し、返されたら`attributes.isBookmarked`を確認します。
2. または、呼び出し元のブックマークを一覧表示して、正確なLO IDを見つけます。

   ```http
   GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.bookmarks=true&page[limit]=10
   Authorization: Bearer <learner-token>
   Accept: application/vnd.api+json;charset=UTF-8
   ```

3. 必要に応じて続きを続けます。 しおりフィルターを、カタログ、学習者の状態、スキル、タグ、価格、言語、ID、その他の検索フィルターと組み合わせないでください。
4. 読み取り時にブックマーク属性が省略された場合は、省略をfalseと解釈せずに、サポートされているブックマークリストを使用します。

### エラーとチェック

| 条件 | HTTPと診断 | 注文トラブルシューティング |
| --- | --- | --- |
| IDが間違っているか、付与が見つかりません | 401または承認の診断 | &#x200B;1. 開発者：管理者トークンや共有ユーザートークンではなく、目的の学習者トークンを使用します。 2.統合管理者：アプリケーションおよびアカウント領域で、学習者の読み取り権限を確認します。 3.管理者/作成者：カタログまたはコースの設定で、無効なトークンが修復されない。 |
| LO 識別子の形式が正しくないか、使用できません | 400；入力/サービス診断 | &#x200B;1. 開発者：学習者検出によって返された公開LO IDを選択し、その接頭辞を保持します。 2.管理者：学習者がアイテムを検出できない場合は、共有/オーディエンスを確認してください。 3.作成者：出版物/ライフサイクルを確認します（該当する場合）。IDは作成しないでください。 |

API参照で生成された成功のリストには200と表示されますが、この操作ではリソース本文なしで201が返されます。 JSONや登録結果は不要です。 タイムアウトが経過したら、ブックマークの状態を読んでから、アクションを繰り返すかどうかを判断します。

### ページ番号割り当ての並べ替えと含める

- **ページ番号：** POST上に何も表示されません。別のブックマークの一覧では、カーソルの続きが使用されます。
- **並べ替え：**&#x200B;並べ替えパラメーターは公開されていません。追加しないでください。
- **含める：**&#x200B;は書き込みに公開されていません。 後でLO詳細またはサポートされているブックマークリストを使用してください。

### 一般的なリクエストチェック

認証エラーまたはアクセス許可エラーの場合は、[アクセスとトークン](#error-access)を使用してください。 形式が正しくないID、パラメーター、またはJSONの場合は、[要求形式](#error-format)を使用してください。 含めるまたはページングエラーの場合は、[含めるまたはページング](#error-include)を使用します。 これらのトラブルシューティングセクションでは、開発者および該当する統合管理者、管理者、作成者のチェックについて説明します。 変更されていない無効な要求を再試行しないでください。

## エンドポイント16

**DELETE/learningObjects/{id}/ブックマーク**

**目的：** LOブックマークを削除します。

### 利用可能性と評価

| コンテキスト | 利用可能性とOAuth付与 | 公開料金 |
| --- | --- | --- |
| 学習者 | `learner:read` | 15 rpm |
| 管理者 | この操作ではサポートされていません | 適用外 |

**要求本文：**&#x200B;なし。 この操作にはJSON要求本文がありません。

### パラメーター

| パラメーター | 場所 | タイプ | 学習者 | 管理者 | 意味 |
| --- | --- | --- | --- | --- | --- |
| `id` | パス | string | 必須 | 未公開 | データが要求される学習目標のIDを指定します。このIDには必要な権限が適用されます。 |

### 個人のLOブックマークの削除

**アクセス許可：** `learner:read` **本文：**&#x200B;なし。 同じ学習者に対して検出されたLO IDを使用します（例えば、呼び出し元のブックマークリストから）。

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/bookmark
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 201 Created
```

ブックマークを削除した場合でも、成功ステータスは201です。これはLOが作成されたことを意味するものではありません。 JSONリソース本文は必要ありません。 API参照によって生成された200リストに、この空の201応答が記述されていません。

### 削除の確認

1. 同じ学習者コンテキストでLOを読み取り、存在する場合は`isBookmarked`を確認します。
2. `GET /learningObjects?filter.bookmarks=true&page[limit]=10`を読み、続きを読んで、目的のIDが表示されていないことを確認します。
3. 失敗したブックマークリスト要求を空の成功リストとして扱わないでください。 エラーは個別に記録してください。
4. ブックマークを削除しても、学習者の登録は解除されず、LOが削除されたり、進行状況がリセットされたりすることはありません。

### エラーとチェック

| 条件 | HTTPと診断 | 注文トラブルシューティング |
| --- | --- | --- |
| コンテキストが正しくないか、識別子が無効です | Authorizationまたは400入力診断 | &#x200B;1. 開発者：登録やプレイヤーのトピックの識別子ではなく、学習者のコンテキストと正確なLO IDを保持します。 2.統合管理者：学習者の読み取り権限のみをチェックして、認証エラーを確認します。 3.管理者/作成者：LOが検出できない場合、対象ユーザー/公開を確認してください。UIの変更がない場合、間違った形式の入力が修正されます。 |
| タイムアウトまたはあいまいな書き込みの結果 | 確実な最終回答がない | &#x200B;1. 開発者：DELETEを繰り返す前に、現在のブックマークのステートを読み取ります。 2.開発者：ブックマークリストで同じ学習者と正確なLO IDを確認します。 3.管理者：しおりを削除する代わりにコンテンツの登録を解除したり、コンテンツを削除したりしないでください。 |

### ページ番号割り当ての並べ替えと含める

- **ページ割り付け：** DELETE上のページ割り付けなし。
- **並べ替え：**&#x200B;並べ替えパラメーターは公開されていません。追加しないでください。
- **含める：**&#x200B;は公開されていません。 サポートされている学習者のLO読み取りを使用して、ブックマークの状態を確認します。

### 一般的なリクエストチェック

認証エラーまたはアクセス許可エラーの場合は、[アクセスとトークン](#error-access)を使用してください。 形式が正しくないID、パラメーター、またはJSONの場合は、[要求形式](#error-format)を使用してください。 含めるまたはページングエラーの場合は、[含めるまたはページング](#error-include)を使用します。 これらのトラブルシューティングセクションでは、開発者および該当する統合管理者、管理者、作成者のチェックについて説明します。 変更されていない無効な要求を再試行しないでください。

## エンドポイント17

**PATCH/learningObjects/{id}/loResources/{loResourceId}**

**目的：**&#x200B;アクティビティ送信URLをリンクします。

### 利用可能性と評価

| コンテキスト | 利用可能性とOAuth付与 | 公開料金 |
| --- | --- | --- |
| 学習者 | `learner:write` | 15 rpm |
| 管理者 | この操作ではサポートされていません | 適用外 |

**要求本文：**&#x200B;一致するdata.id、type=learningObjectResource、およびattributes.submissionUrlを持つ必須のJSON:API-styleモジュールオブジェクト。

### パラメーター

| パラメーター | 場所 | タイプ | 学習者 | 管理者 | 意味 |
| --- | --- | --- | --- | --- | --- |
| `id` | パス | string | 必須 | 未公開 | ファイル提出が必要なlearningObject IDを指定します |
| `loResourceId` | パス | string | 必須 | 未公開 | include=instances.loResourcesを指定したLO詳細のモジュール/LOリソースID。 これはコンテンツリソースIDではありません。 |
| `body` | 本文 | JSONオブジェクト | 必須 | 未公開 | 以下に個別に説明するJSON本文。 応答フィールドリストは書き込み許可リストではありません。 |

### アクティビティ提出の準備

**アクセス許可：** `learner:write` このPATCHは、送信URLをコースアクティビティモジュールにリンクします。 バイトはアップロードされず、送信は承認されません。

1. **開発者：**&#x200B;は、`include=instances.loResources`を使用して、学習者のLO発見からコースIDを取得し、LO詳細から正確なモジュールIDを取得します。 学習者の登録済みコースインスタンス内のモジュールを選択します。
2. **作成者：**&#x200B;アクティビティモジュール/セッションでファイル送信が許可されていることを確認してください。 セッションは、開始時刻が適用されたときに開始されている必要があります。
3. **開発者：**&#x200B;は、サポートされているファイルアップロードワークフローを完了し、結果のURLを保持します。 `/uploadInfo`や`/uploadSignature`などのアップロードエンドポイントについては、[regional API reference](#test-in-the-swagger-api-reference)で個別に説明されています。
4. `course:77341`を置き換えます。完全なLOリソースIDと下の例のURLです。 例のhostはプレースホルダであり、任意の外部URLが受け入れられるという約束ではありません。

### リクエスト

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/loResources/course:77341_88001_99001_0
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**サンプル要求本文(JSON)**

```json
{
  "data": {
    "id": "course:77341_88001_99001_0",
    "type": "learningObjectResource",
    "attributes": {
      "submissionUrl": "https://example.com/submissions/security-review.pdf"
    }
  }
}
```

`data.id`はパスの`loResourceId`と等しくなければなりません。 このアクションには`type=learningObjectResource`と`attributes.submissionUrl`のみを使用してください。 フラグ、完了、承認、試行情報、またはモジュール全体の応答を本文にコピーしないでください。

### 回答と確認

```http
HTTP/1.1 200 OK
```

成功本文は空ですが、リファレンスに学習オブジェクトとリソースの応答モデルが記載されています。

1. 選択したモジュール拡張（`include=instances.loResources`など）を使用して、学習者のLO/インスタンスの詳細を再度読み取ります。
2. 同じモジュールIDを解決し、返される送信URL、状態、日付フィールドが存在する場合はそれを確認します。
3. 提出物を承認、合格状況、コースの完了と同一視しないでください。 学習者のモジュール/登録の進行状況を個別に確認します。
4. タイムアウト後、書き込みを繰り返す前に送信状態を確認します。

### エラーとチェック

| 条件 | HTTPと診断 | 注文トラブルシューティング |
| --- | --- | --- |
| パス/本文/モジュールIDの不一致 | 400; BAD_REQUEST; loResourceIdsが一致しないか、loResourceがloに属していません | &#x200B;1. 開発者：選択したインスタンスのlearningObjectResource IDを使用し、data.idをパス値と同じにします。 2.デベロッパー：コンテンツリソースやグレードIDを置き換えないでください。 3.作成者/管理者：コンテンツが置き換えられた場合、モジュールが目的のコース/インスタンスに属していることを確認します。 |
| コース/インスタンスに登録されていません | 400; BAD_REQUEST；登録が見つかりません | &#x200B;1. 開発者：現在の学習者登録を取得し、モジュールインスタンスを確認します。 2.管理者：コースを確認/選択したコース/学習者と選択したインスタンスを選択します。 3.デベロッパー：登録済みモジュールコンテキストを使用します。可視性のみでは登録はできません。 |
| 送信が許可されていないか、セッションが開始されていません | 400; BAD_REQUEST | &#x200B;1. 開発者：返されたモジュール/セッションのタイミングと送信設定を確認します。 2.作成者：アクティビティモジュールのタイプと送信設定を確認します。 3.管理者/作成者：選択したインスタンス/セッションの開始時間を確認します。タイミングルールをバイパスしないでください。 |

### ページ番号割り当ての並べ替えと含める

- **ページ番号：**&#x200B;なし。
- **並べ替え：**&#x200B;並べ替えパラメーターは公開されていません。追加しないでください。
- **インクルード：**&#x200B;は、このPATCHで公開されていません。 サポートされているLO/インスタンスの詳細を使用して、後でモジュールの状態を取得します。

### 一般的なリクエストチェック

認証エラーまたはアクセス許可エラーの場合は、[アクセスとトークン](#error-access)を使用してください。 形式が正しくないID、パラメーター、またはJSONの場合は、[要求形式](#error-format)を使用してください。 含めるまたはページングエラーの場合は、[含めるまたはページング](#error-include)を使用します。 これらのトラブルシューティングセクションでは、開発者および該当する統合管理者、管理者、作成者のチェックについて説明します。 変更されていない無効な要求を再試行しないでください。

## エンドポイント18

**GET /登録**

**目的：**&#x200B;学習者の登録を一覧表示します。

### 利用可能性と評価

| コンテキスト | 利用可能性とOAuth付与 | 公開料金 |
| --- | --- | --- |
| 学習者 | `learner:read` | 38 rpm |
| 管理者 | この操作ではサポートされていません | 適用外 |

**要求本文：**&#x200B;なし。 この操作にはJSON要求本文がありません。

### パラメーター

| パラメーター | 場所 | タイプ | 学習者 | 管理者 | 意味 |
| --- | --- | --- | --- | --- | --- |
| `include` | クエリ | string | オプション | 未公開 | 関連リソースパス。 このエンドポイントおよびセクション5で、ロール固有のパスを使用します。 |
| `page[cursor]` | クエリ | string | オプション | 未公開 | 前の要求によって返された継続。 最初の要求では省略します。ロール、フィルター、並べ替えを保持し、変更せずに含めます。 |
| `page[limit]` | クエリ | integer | オプション、既定`10` | 未公開 | ページサイズ：デフォルトは10です。空白でないincludeを含む場合の最大10とincludeを含まない場合の最大100です。 例として10を使用してください。 |
| `filter.loTypes` | クエリ | コンマ区切り文字列 | オプション、既定`"course"`、許可： `course`、`learningProgram`、`jobAid`、`certification` | 未公開 | 学習目標のタイプに基づいてフィルターを選択します。 |
| `filter.states` | クエリ | string | オプション、許可： `active` | 未公開 | 「有効」を選択すると、有効な登録のみが取得されます。 |
| `filter.hasDeadline` | クエリ | ブール値 | オプション | 未公開 | 期限のある登録のみを選択します。 作業計画書には適用されません |
| `filter.completed` | クエリ | ブール値 | オプション | 未公開 | 完了状態に基づいて登録をフィルタ処理します。 作業計画書には適用されません |
| `includeHierarchicalEnrollments` | クエリ | ブール値 | オプション、既定`false` | 未公開 | subLOが最初に登録された場合にのみ、応答にsubLOの登録を含めます。 |
| `includeMultiInstanceEnrollments` | クエリ | ブール値 | オプション、既定`false` | 未公開 | `true`の場合、リストはコースの他のインスタンスにおける学習者の追加登録も返します（複数インスタンス登録）。 コースの登録に適用されるため、`filter.loTypes`には`course`を含める必要があります。 `ids`が指定されている場合は無効です。 |
| `ids` | クエリ | コンマ区切り文字列 | オプション | 未公開 | このリソースの最大10個の公開ID。 直接検索。フィルタリング検索の例と組み合わせたり、通常のページングに依存したりしないでください。 |
| `sort` | クエリ | string | オプション、既定`"dateEnrolled"`、許可： `dateEnrolled`、`-dateEnrolled`、`dueDate` | 未公開 | 結果に適用する並べ替えの種類を選択します。 推奨スコアに基づく並べ替えは、PRL対応のLOにのみ適用されます |

### ログインした学習者の登録の表示

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "course:77341_88001_48213",
      "type": "learningObjectInstanceEnrollment",
      "attributes": {
        "state": "ENROLLED",
        "dateEnrolled": "2026-10-15T10:00:00.000Z",
        "progressPercent": 0
      },
      "relationships": {
        "learner": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "learningObject": {
          "data": {
            "id": "course:77341",
            "type": "learningObject"
          }
        },
        "loInstance": {
          "data": {
            "id": "course:77341_88001",
            "type": "learningObjectInstance"
          }
        }
      }
    }
  ]
}
```

エンドポイントは、現在の学習者を解決します。ターゲットユーザーを受け入れません。 `filter.loTypes`のデフォルトは`course`であるため、完全な種類の相互トランスクリプトを想定するのではなく、目的のLO種類を設定します。

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments?filter.loTypes=course,learningProgram,certification,jobAid&page[limit]=10&sort=-dateEnrolled
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### フィルターとID

- `filter.states=active`はアクティブなコース登録を選択します。すべてのLOの種類に対する一般的な状態名フィルターとして扱わないでください。
- `filter.hasDeadline`と`filter.completed`は、作業計画書の履歴ではなく、関連する登録に適用されます。
- `includeHierarchicalEnrollments`の既定値はfalseです。 デフォルトでは、学習者の学習プログラムや資格認定の登録にリンクされているコースが省略されています。 trueに設定すると、独立した登録など、別の理由で存在するコース登録のみが表示されます。ただし、親プログラムまたは資格認定を通じてのみ作成された登録は表示されません。 登録を作成したり、完全なLOサブツリーを返したりすることはありません。
- `includeMultiInstanceEnrollments`の既定値はfalseです。 この条件が満たされていない場合、コースリストには各コースの主要登録のみが返されます。 `includeMultiInstanceEnrollments=true`に`course`を含む`filter.loTypes`を送信すると、学習者の追加インスタンスの登録も受け取ることができます。 このパラメーターは、学習者リストでのみ使用できます。
- `ids`は最大10個の登録IDを受け入れ、直接参照を使用します。 呼び出し元に返された実際のIDを使用します。別の学習者のレコードは承認されません。

### 関連付けの追加

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled&include=learningObject
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled&include=loInstance,loResourceGrades.loResource
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

登録IDとして`data[].id`を読み取ります。 `learningObject`をLOに、`loInstance`を実際のインスタンスに、および`loResourceGrades`を学習者の結果に解決します。 デフォルトのコースリストでは、プライマリ登録のみが返されます。 学習者リストに追加のインスタンス登録を含めるには、`includeMultiInstanceEnrollments=true`に`course`を含む`filter.loTypes`を送信します。 また、個別の登録処理で返された登録IDを保持し、IDを使用してそのレコードを取得することもできます。

### エラーとチェック

| 条件 | HTTPと診断 | 注文トラブルシューティング |
| --- | --- | --- |
| 登録ID形式が無効か、IDが過剰です | 400; BAD_REQUEST | &#x200B;1. 開発者：この学習者リストから取得した正確な登録IDを最大10個使用できます。 2.開発者： LOまたはインスタンスIDをIDに渡さないでください。 3.管理者：対象ユーザーまたはコースの変更により、無効な識別子の形状が修復されることはありません。 |
| 無効なフィルター、ページまたは含む | 400; FIELD_TYPE_INCORRECT、BAD_REQUEST、PAGE_LIMIT_OVER_MAXまたはモデルパス診断 | &#x200B;1. 開発者：関係を展開する場合は、公開されたフィルター値とページサイズ10のみを使用します。 2.デベロッパー： includeなしで開始してから、learningObjectまたはloInstanceを追加します。 3.統合管理者：応答が承認エラーを個別に示す場合にのみ、「許可」をオンにします。 |
| 必要な登録がありません | 200；一致するレコードがないか、空のリストが返されました | &#x200B;1. 開発者：学習者トークン、要求されたLOの種類および継続を確認します。 2.管理者：実際のコース/プログラム/資格認定およびインスタンスの下で学習者を確認します。 3.作成者/管理者：削除/ライフサイクルおよび階層型登録コンテキストをレビューします。グローバルな削除や完了を省略から推測しないでください。 |

### ページ番号割り当ての並べ替えと含める

- **ページ割り付け：**&#x200B;カーソル、カーソルなしの最初の要求。LOの種類、フィルター、並べ替え、含みを保持します。 ID検索で通常のページ番号が使用されない。
- **並べ替え：**&#x200B;既定ではdateEnrolledです。-dateEnrolledとdueDateは公開された代替手段です。
- **含める：**&#x200B;学習者のみ learningObjectまたはloInstanceから始めます。モジュール結果にはloResourceGrades.loResourceを使用し、該当する獲得バッジにはlearnerBadge.modelを使用します。

### 一般的なリクエストチェック

認証エラーまたはアクセス許可エラーの場合は、[アクセスとトークン](#error-access)を使用してください。 形式が正しくないID、パラメーター、またはJSONの場合は、[要求形式](#error-format)を使用してください。 含めるまたはページングエラーの場合は、[含めるまたはページング](#error-include)を使用します。 これらのトラブルシューティングセクションでは、開発者および該当する統合管理者、管理者、作成者のチェックについて説明します。 変更されていない無効な要求を再試行しないでください。

## エンドポイント19

**POST/登録**

**目的：**&#x200B;現在の学習者を登録します。

### 利用可能性と評価

| コンテキスト | 利用可能性とOAuth付与 | 公開料金 |
| --- | --- | --- |
| 学習者 | `learner:write` | 15 rpm |
| 管理者 | この操作ではサポートされていません | 適用外 |

**リクエストの本文：**&#x200B;コース/資格認定/作業計画書や通常の柔軟性のないプログラム登録の本文がありません。 柔軟な学習プログラムのために、オプションのフラットな登録マップがサポートされています。

### パラメーター

| パラメーター | 場所 | タイプ | 学習者 | 管理者 | 意味 |
| --- | --- | --- | --- | --- | --- |
| `loId` | クエリ | string | 必須 | 未公開 | GET /learningObjectsからのパブリックLO ID。 次の「サポートされているLOの種類と前提条件」を参照してください。 |
| `loInstanceId` | クエリ | string | 必須 | 未公開 | include=instancesを指定したLO詳細のインスタンスID。 同じLOのインスタンスを選択します。 |
| `allowMultiEnrollment` | クエリ | ブール値 | オプション、既定`true` | 未公開 | コースのみ。 学習者がコースの別のインスタンスにプライマリ登録を持っている場合に、リクエストで追加登録を作成できるかどうかを制御します。 既定の`true`は、コースで複数登録が許可されている場合に許可されます。代わりに`false`を送信して、このような要求を拒否します。 学習プログラム、資格認定および作業計画書では無視されます。 このパラメーターは、学習者の役割のSwagger APIのリファレンスに記載されていません。 [複数登録](#multi-enrollment)を参照してください。 |
| `body` | 本文 | JSONオブジェクト | オプション | 未公開 | 以下に個別に説明するJSON本文。 応答フィールドリストは書き込み許可リストではありません。 |

### コース認定または作業計画書の登録：機関なし

**アクセス許可：** `learner:write` サインインした学習者の&#x200B;**ターゲット：**。 リクエストを行う前に、学習者のLO詳細とそのインスタンスから`loId`と`loInstanceId`を取得します。

1. **作成者/管理者：**&#x200B;コンテンツの公開、インスタンスの状態、登録の種類、期限、容量、および該当する前提条件を確認してください。
2. **開発者：**&#x200B;目的の学習者と既存の登録を確認して、間違ったインスタンスを割り当てたり、完了したアクションを繰り返したりしないようにします。
3. 有料の学習の場合は、サポートされている購入/登録フローを使用します。可視性は支払い権限ではありません。 アダプティブコンテンツでは、学習者のオーディエンスへのアクセスも重要です。
4. 両方のサンプルIDを置き換え、コース、資格認定、作業計画書の場合は本文を空白のままにします。

```http
POST https://learningmanager.adobe.com/primeapi/v2/enrollments?loId=course:77341&loInstanceId=course:77341_88001
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**実例的な回答**

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "dateEnrolled": "2026-10-15T10:00:00.000Z",
      "progressPercent": 0
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88001",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

この例は、登録された結果の1つです。 承認、待機中、およびその他の適格な状態は、実際の応答から読み取る必要があります。成功とは、必ずしも即座に登録された、または新たに割り当てられた状態を意味しません。 有効な既存のコース登録を返すことができます。 フォローアップの読み取り/アクションのために、返された登録IDを保持します。

### コースの別のインスタンスへの登録

学習者がコースの別のインスタンスにプライマリ登録を持っており、コースで複数登録が許可されている場合は、異なる`loInstanceId`で同じリクエストを使用してください。 リクエストにより追加の登録が作成されます。 学習者のインスタンスは切り替えられません。

**前提条件：**&#x200B;学習者は、別のインスタンスでアクティブなプライマリ登録を保持しています。コースの`multienrollmentEnabled`の値は`true`で、要求されたインスタンスに学習者の登録がありません。 `allowMultiEnrollment=true`は、この学習者操作のデフォルトであるため、このパラメーターはオプションです。 アプリケーションで追加の登録を作成できない場合は、`allowMultiEnrollment=false`を送信してください。

```http
POST https://learningmanager.adobe.com/primeapi/v2/enrollments?loId=course:77341&loInstanceId=course:77341_88002&allowMultiEnrollment=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

応答は、要求されたインスタンスの登録リソースです（例： `course:77341_88002_48213`）。 学習者が既に登録を持っているインスタンスに対してリクエストを行うと、エラーではなく既存の登録が返されます。 すべてのルール、各状況の結果、およびエラーテーブルについては、[複数登録](#multi-enrollment)を参照してください。

### 柔軟な学習プログラム：オプションの選択機関

この本文は、柔軟な学習プログラムでのみ使用できます。 **管理者/作成者**&#x200B;は、プログラムインスタンスが柔軟であり、選択したコースインスタンスがそのカリキュラムに属していることを確認します。 `subLOs`と該当するインスタンスマッピングを含むLO/インスタンス詳細から、プログラム/インスタンスIDとコースID/インスタンスを取得します。

`learningProgram:9102`とそのインスタンス、およびマップ内のすべてのコースとインスタンスのペアを置き換えます。

```http
POST https://learningmanager.adobe.com/primeapi/v2/enrollments?loId=learningProgram:9102&loInstanceId=learningProgram:9102_91021
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**サンプル要求本文(JSON)**

```json
{
  "enroll": {
    "course:77341": "course:77341_88001"
  }
}
```

`enroll`は、パブリックコースのIDから選択したパブリックコースのインスタンスIDへのフラットマップです。 `data`で囲んだり、通常のコース/資格認定/作業計画書の登録に送信したりしないでください。 柔軟性のないプログラムはこの選択本体を受け付けません。

### 結果の確認

1. `GET /enrollments/{id}`を使用して返された登録を取得し、`state`、`learningObject`および`loInstance`のリンケージを検査します。
2. 柔軟なプログラムの場合は、選択したプログラムとコースの登録を読み、コースごとの結果/エラー情報を確認してから、もう一度やり直してください。
3. **管理者：**&#x200B;承認またはキャパシティの決定で調査が必要な場合、トレーニングの「学習者」ページで学習者と選択したインスタンスを確認します。
4. コースの場合、この学習者操作での`allowMultiEnrollment`のデフォルトは`true`です。 管理者操作の既定値は`false`です。 コースおよびアカウントの複数登録設定では、追加登録を作成できるかどうかが引き続き決定されます。
5. **1つのコースに複数のインスタンスがあります。** 学習者がコースの1つのインスタンスにプライマリ登録を持っていて、コースで複数登録が許可されている場合、別のインスタンスの`POST`がそのインスタンスに追加の登録を作成します。 学習者のインスタンスは切り替えられません。切り替えるには`PATCH /enrollments`を使用します（[エンドポイント20](#endpoint-20)を参照）。 追加の登録は、既定の登録リストに表示されません。 登録IDで取得するか、学習者の登録リストで`includeMultiInstanceEnrollments=true`を送信してください。 コースで複数登録が許可されていない場合、または`allowMultiEnrollment=false`を送信した場合、リクエストは拒否され、登録エラーが表示されます。応答ステータス`title`、`errorId`および`source.info`を確認してください。 学習者が既に登録を持っているインスタンスに対してリクエストを行うと、別の登録が作成されるのではなく、その既存の登録が返されます。 完全なルールとエラーテーブルについては、[複数登録](#multi-enrollment)を参照してください。

### エラーとチェック

| 条件 | HTTPと診断 | 注文トラブルシューティング |
| --- | --- | --- |
| 該当しない場合はJSONが提供されます | 400; PAYLOAD_NOT_APPLICABLE | &#x200B;1. 開発者：コース、資格認定、作業計画書、または柔軟性のないプログラムの本体を削除します。 2.デベロッパー： loIdとloInstanceIdをURLクエリに保持します。 3.管理者/作成者：柔軟なプログラムの選択が実際に意図されている場合にのみ、柔軟性を確認します。 |
| 無効なフレキシブル選択 | 400; INVALID_PAYLOADまたは入力診断 | &#x200B;1. 開発者：検出されたIDを使用して、空ではないコースとインスタンスのペアを指定します。 2.管理者/作成者：選択した各インスタンスが柔軟なプログラムのコースにマッピングされ、廃止されていないことを確認します。 3.開発者：ペアを修正し、別のPOSTの前に既存の登録ステータスを読み込みます。 |
| 柔軟なプログラム依存の登録エラー | 424; CREATION_FAILED （コースごとのエラー情報あり） | &#x200B;1. 開発者：返された各コースの結果を確認し、プログラム/コースの登録を読みます。 2.管理者：影響を受けるインスタンス、学習者、期限、または容量を調査します。作成者はカリキュラム/インスタンスマッピングを確認します。 3.デベロッパー：再試行する前に結果を調整します。全か無かのトランザクションを想定しないでください。 |
| 登録ポリシーまたはコンテンツにより登録が制限されています | 400；登録/入力診断 | &#x200B;1. 開発者：学習者、LO、インスタンスを正確に確認し、特定の応答を保持します。 2.管理者：登録タイプ、承認、シート、締め切り、対象ユーザーを確認します。 3.作成者：パブリケーション、前提条件、および適応モジュール構成を必要に応じて確認します。 |
| 追加登録は作成されません | 400; CREATION_FAILED with `errorId` ERROR_CRS_DOESNT_SUPPORT_ME, ERROR_LEARNER_ALREADY_ENROLLEDまたはERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE | &#x200B;1. 開発者： `errorId`と`source.info`を読み取り、`includeMultiInstanceEnrollments=true`に学習者の登録をリストします。 2.開発者：追加の登録を拒否する必要がある場合にのみ`allowMultiEnrollment=false`を送信します。 3.管理者/作成者：コースとアカウントの複数登録の設定、およびプライマリ登録の状態を確認します。 [複数登録エラー](#multi-enrollment-errors)を参照してください。 |

### ページ番号割り当ての並べ替えと含める

- **ページ割り付け：** POST上のページ割り付けなし。 返された登録IDを使用して追加の割り当てを確認するか、`includeMultiInstanceEnrollments=true`で学習者の登録リストを読み取ってください。
- **並べ替え：**&#x200B;並べ替えパラメーターは公開されていません。追加しないでください。
- **含める：**&#x200B;この書き込みに公開されていません。 サポートされている含めるオプションを使用して、返された登録を後で取得します。

### 一般的なリクエストチェック

認証エラーまたはアクセス許可エラーの場合は、[アクセスとトークン](#error-access)を使用してください。 形式が正しくないID、パラメーター、またはJSONの場合は、[要求形式](#error-format)を使用してください。 含めるまたはページングエラーの場合は、[含めるまたはページング](#error-include)を使用します。 これらのトラブルシューティングセクションでは、開発者および該当する統合管理者、管理者、作成者のチェックについて説明します。 変更されていない無効な要求を再試行しないでください。

## エンドポイント20

**PATCH/登録**

**目的：**&#x200B;コースインスタンスを切り替えるか、柔軟な学習プログラムを更新してください。

### 利用可能性と評価

| コンテキスト | 利用可能性とOAuth付与 | 公開料金 |
| --- | --- | --- |
| 学習者 | `learner:write` | 15 rpm |
| 管理者 | この操作ではサポートされていません | 適用外 |

**要求本文：**&#x200B;必要なフラット登録マップです。 query enrollmentIdはソース登録を識別します。これはJSON:API登録PATCHではありません。

### パラメーター

| パラメーター | 場所 | タイプ | 学習者 | 管理者 | 意味 |
| --- | --- | --- | --- | --- | --- |
| `enrollmentId` | クエリ | string | 必須 | 未公開 | 登録IDが返されました。 管理者パスの場合、URLでターゲット学習者を指定する必要があります。 |
| `body` | 本文 | JSONオブジェクト | 必須 | 未公開 | 以下に個別に説明するJSON本文。 応答フィールドリストは書き込み許可リストではありません。 |

### コースインスタンスの切り替え

**アクセス許可：** `learner:write` この操作では、`/enrollments/{id}`ではなく、**クエリパラメーター**&#x200B;の登録IDを使用します。 後者のPATCHは、外部資格認定の証明書の提出です。

1. 現在のコース登録IDを`GET /enrollments`またはその詳細から取得します。
2. `GET /learningObjects/{id}?include=instances`から候補インスタンスを取得し、同じコースの廃止されていない別のインスタンスを選択します。
3. **作成者/管理者：**&#x200B;コースのインスタンスの切り替え設定が、対象の学習者のワークフローを許可していることを確認します。 切り替えは、登録ポリシーをバイパスする方法ではありません。
4. ソース登録IDとターゲットコースインスタンスIDを置き換えます。 コースマップでは、コースを切り替えるエントリを1つだけ指定する必要があります。

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/enrollments?enrollmentId=course:77341_88001_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**サンプル要求本文(JSON)**

```json
{
  "enroll": {
    "course:77341": "course:77341_88002"
  }
}
```

**実例的な回答**

```json
{
  "data": {
    "id": "course:77341_88002_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "STARTED",
      "progressPercent": 40
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88002",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

ターゲット登録IDはソースと異なる場合があります。 返されたIDを保持します。 コースインスタンスの切り替えでは、サポートされているワークフローの進捗状況が保持されます。新しい登録が必要になった場合に削除しないでください。

**追加の登録がある学習者。** 切り替えにより、コース内の学習者の&#x200B;**プライマリ**&#x200B;登録が移動します。 `enrollmentId`のインスタンスは、同じインスタンスであるターゲットを拒否するために使用されますが、どの登録の移動が選択されません。追加の登録のIDを送信すると、代わりにプライマリ登録が切り替わります。 プライマリ登録のIDをソースとして使用し、保存されているすべてのIDを返されるターゲットIDから最新のIDに維持します。 [複数登録](#multi-enrollment)を参照してください。

### 柔軟な学習プログラムのアップデート

APIリファレンスの説明では、柔軟なプログラムを強調しています。この操作では、上記のコーススイッチもサポートしています。 柔軟なプログラムを更新するには、そのプログラムの登録IDとコース選択のフラットマップを使用します。

**前提条件：** **管理者/作成者**&#x200B;は、柔軟なインスタンスと有効なコースインスタンスマッピングを確認します。 **開発者**&#x200B;は、`GET /enrollments?filter.loTypes=learningProgram`からプログラムの登録を取得し、各コースやインスタンスをプログラムやLOの詳細から取得します。 選択を変更する前に、関連する学習への影響を確認してください。

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/enrollments?enrollmentId=learningProgram:9102_91021_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**サンプル要求本文(JSON)**

```json
{
  "enroll": {
    "course:77341": "course:77341_88001"
  }
}
```

### 結果の確認

1. コースの切り替えの場合、**が対象の登録ID**&#x200B;を返し、そのLO/インスタンスのリンクと進捗状況をGETします。
2. 柔軟なプログラムの更新を行うには、プログラムと影響を受けるコースの登録を読み、コースごとのエラー結果を確認します。
3. **管理者：**&#x200B;サポートが必要な場合は、対象のトレーニングおよびインスタンスの下で学習者を確認します。 **作成者**&#x200B;は、柔軟なカリキュラムとインスタンスマッピングを確認します。
4. タイムアウトまたは部分的なエラーが発生した後、現在の登録を調整してから、PATCHを繰り返します。

### エラーとチェック

| 条件 | HTTPと診断 | 注文トラブルシューティング |
| --- | --- | --- |
| 登録が別の学習者に属している | 401; UNAUTHORIZED_ACCESS | &#x200B;1. 開発者：現在の学習者トークンを使用して登録を取得し、目的のIDを比較します。 2.統合管理者：別のユーザーに対してトークンが発行された場合、承認された学習者コンテキストを確認します。 3.管理者/作成者：共有を変更して登録所有権をバイパスしないでください。 |
| 空の、複数入力の、またはコース切り替えボディが一致しない | 400; INVALID_PAYLOADまたはUNEXPECTED_PARAM | &#x200B;1. 開発者：有効なソース登録とそのコースの登録エントリを1つだけ使用します。 2.開発者：別のターゲットインスタンスを選択します。コースIDとターゲットインスタンスは正しくマッピングしたままにします。 3.管理者/作成者：ターゲットインスタンスがアクティブ/廃止されておらず、コースに属していることを確認します。 |
| サポートされていない資格認定/作業計画書の更新 | 400; UNSUPPORTED_PUT_CERTIFICATEまたはUNSUPPORTED_PUT_JOBAID | &#x200B;1. 開発者：このアクションは、サポートされているコースの切り替えまたは柔軟なプログラムの更新にのみ使用してください。 2.開発者： PATCH /enrollments/{id}は、外部の資格認定の証明にのみ使用し、切り替えは行いません。 3.管理者：代わりに、サポートされている適切な登録管理ワークフローを選択します。 |
| 柔軟なプログラム依存エラー | 424; CREATION_FAILED、コースの結果 | &#x200B;1. 開発者：報告された成果と影響を受けるプログラム/コースの登録を読みます。 2.管理者/作成者：影響を受けるインスタンスのマッピングと登録の前提条件を確認します。 3.開発者：全体の選択を盲目的に繰り返さずに、やり直す前に調整します。 |

### ページ番号割り当ての並べ替えと含める

- **ページ番号：**&#x200B;なし。
- **並べ替え：**&#x200B;並べ替えパラメーターは公開されていません。追加しないでください。
- **含める：**&#x200B;はPATCHに公開されていません。 更新後にサポートされている学習者の登録詳細/リスト読み取りを使用します。

### 一般的なリクエストチェック

認証エラーまたはアクセス許可エラーの場合は、[アクセスとトークン](#error-access)を使用してください。 形式が正しくないID、パラメーター、またはJSONの場合は、[要求形式](#error-format)を使用してください。 含めるまたはページングエラーの場合は、[含めるまたはページング](#error-include)を使用します。 これらのトラブルシューティングセクションでは、開発者および該当する統合管理者、管理者、作成者のチェックについて説明します。 変更されていない無効な要求を再試行しないでください。

## エンドポイント21

**GET /enrollments/{id}**

**目的：**&#x200B;学習者の登録を取得します。

### 利用可能性と評価

| コンテキスト | 利用可能性とOAuth付与 | 公開料金 |
| --- | --- | --- |
| 学習者 | `learner:read` | 10 rpm |
| 管理者 | この操作ではサポートされていません | 適用外 |

**要求本文：**&#x200B;なし。 この操作にはJSON要求本文がありません。

### パラメーター

| パラメーター | 場所 | タイプ | 学習者 | 管理者 | 意味 |
| --- | --- | --- | --- | --- | --- |
| `include` | クエリ | string | オプション | 未公開 | 関連リソースパス。 このエンドポイントおよびセクション5で、ロール固有のパスを使用します。 |
| `id` | パス | string | 必須 | 未公開 | 現在の学習者のGET /登録から返される登録ID。 |

### 特定の登録の取得

`GET /enrollments`様がサインインした学習者に対して返した登録IDを使用します。 コースIDまたはインスタンスIDが登録IDではありません。

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "dateEnrolled": "2026-10-15T10:00:00.000Z",
      "progressPercent": 0
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88001",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

学習者は登録の所有者と一致する必要があります。学習者LOの表示は引き続き適用されます。 実際の回答から`state`、日付、および該当する進捗状況/スコアのフィールドを読み取ります。 設定済みのLO、ブックマーク、インスタンスバッジで100%をこの登録の完了として扱わないでください。

追加の登録を読み取るには、独自の登録IDを送信します。 既定の登録リストでは、追加の登録が省略されます。`GET /enrollments`の`includeMultiInstanceEnrollments=true`で取得するか、登録の作成時に返されたIDを保持します。 [複数登録](#multi-enrollment)を参照してください。

### インスタンスとモジュールの結果を展開します

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213?include=loInstance
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213?include=loInstance.badge,loResourceGrades.loResource.resources
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

LOのデフォルトのインスタンスではなく、割り当てられたインスタンスに`loInstance`を使用します。 `loResourceGrades`はコース結果に適用されます。各成績は`loResource`を通してそのモジュールにリンクします。 `completed`、`hasPassed`およびスコアを個別に解釈し、サービスから返されたモジュールまたはバージョンのコンテキストを維持します。

獲得バッジの場合は、`learnerBadge`から`learnerBadge.model`で始まります。 学習モデルは`learningObject`または`skillLevel`です。セクション5の説明に従って、返された型で詳細なパスを選択してください。

### エラーとチェック

| 条件 | HTTPと診断 | 注文トラブルシューティング |
| --- | --- | --- |
| 他の学習者を対象とした登録 | 400; USER_MISMATCH | &#x200B;1. 開発者：別の学習者アカウントや管理者の回答をセルフコールにコピーするのではなく、現在の学習者トークンを使用してIDを取得します。 2.統合管理者：間違った学習者トークンが発行された場合は、承認されたユーザーコンテキストを確認します。 3.管理者/作成者：共有を変更して所有権をバイパスしないでください。 |
| 不明または非表示のLO | 400; OBJECT_DOESNT_EXIST | &#x200B;1. 開発者：LO/登録が同じ地域/アカウント/学習者のコンテキストで検出されたことを確認します。 2.管理者：学習者の割り当てとカタログオーディエンスを確認します。 3.作成者：出版物/ライフサイクルと意図するコンテンツを確認します。 |
| IDの形式が正しくないか、含めるのが無効か、使用可能な登録がありません | 400 input/model-path diagnosticまたは空/部分リソースデータ | &#x200B;1. 開発者：正確な返された登録IDを使用し、includeなしで開始します。 2.デベロッパー：応答データおよび診断を検査します。ユニバーサル404を必要としたり、空のグレードに置き換えたりしないでください。 3.管理者：レコードが使用できなくなった場合は、選択した学習者/インスタンスの割り当てを確認します。 |

### ページ番号割り当ての並べ替えと含める

- **ページ割り付け：**&#x200B;なし；単一の登録。
- **並べ替え：**&#x200B;並べ替えパラメーターは公開されていません。追加しないでください。
- **含める：**&#x200B;学習者のみ loInstanceまたはlearningObjectから開始し、コースモジュールの結果のloResourceGrades.loResource.resources、または該当するlearnerBadge.modelブランチの順に選択します。

### 一般的なリクエストチェック

認証エラーまたはアクセス許可エラーの場合は、[アクセスとトークン](#error-access)を使用してください。 形式が正しくないID、パラメーター、またはJSONの場合は、[要求形式](#error-format)を使用してください。 含めるまたはページングエラーの場合は、[含めるまたはページング](#error-include)を使用します。 これらのトラブルシューティングセクションでは、開発者および該当する統合管理者、管理者、作成者のチェックについて説明します。 変更されていない無効な要求を再試行しないでください。

## エンドポイント22

**PATCH/enrollments/{id}**

**目的：**&#x200B;社外の資格認定の証明を送信してください。

### 利用可能性と評価

| コンテキスト | 利用可能性とOAuth付与 | 公開料金 |
| --- | --- | --- |
| 学習者 | `learner:write` | 15 rpm |
| 管理者 | この操作ではサポートされていません | 適用外 |

**リクエスト本文：**&#x200B;一致するdata.id、type=learningObjectInstanceEnrollment、および意図されたattributes.urlを持つ必要なJSON:API-style登録本文。

### パラメーター

| パラメーター | 場所 | タイプ | 学習者 | 管理者 | 意味 |
| --- | --- | --- | --- | --- | --- |
| `id` | パス | string | 必須 | 未公開 | 現在の学習者のGET /登録から返される登録ID。 |
| `body` | 本文 | JSONオブジェクト | 必須 | 未公開 | 以下に個別に説明するJSON本文。 応答フィールドリストは書き込み許可リストではありません。 |

### 外部資格認定のテストを準備する

**アクセス許可：** `learner:write` このPATCHは、学習者の&#x200B;**社外の資格認定**&#x200B;登録の証明にリンクされます。 コースの進捗状況、スコア、登録インスタンスを変更することはできません。

1. 学習者のLO検出/詳細から、外部資格認定のLO IDを取得します。 認証チェーンの場合は、必要に応じて、まず該当するバージョンを解決してください。
2. `GET /enrollments?filter.loTypes=certification`から実際の登録IDを取得します。 資格認定IDだけでなく、返されたIDを使用します。
3. **管理者：**&#x200B;資格認定の発行者が社外であることを確認し、学習者の提出/承認の状態を確認します。 学習者が別のURLを入力したというだけでなく、ワークフローを拒否した場合に、以前に送信した証明をこのワークフローで置き換えることができます。
4. **開発者：**&#x200B;は、サポートされているアップロードワークフローを完了し、そのファイル参照URLを保持します。 以下のサンプル登録IDとURLを置き換えてください。 この例のURLはプレースホルダーであり、任意の外部ホストが受け入れられるという約束ではありません。

### リクエスト

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/enrollments/certification:2202_33002_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**サンプル要求本文(JSON)**

```json
{
  "data": {
    "id": "certification:2202_33002_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "url": "https://example.com/certificates/cloud-security-proof.pdf"
    }
  }
}
```

証明書の証明に`attributes.url`を使用します。`submissionUrl`はアクティビティエンドポイントに属しています。 `data.id`はパス登録IDと等しくなければならず、`type`は`learningObjectInstanceEnrollment`です。

### 承認された証明フィールド

| フィールド | JSON型 | 用途 |
| --- | --- | --- |
| data.id | 文字列 | パスと同じ返された外部資格認定登録ID |
| data.type | 文字列 | learningObjectInstanceEnrollment |
| data.attributes.url | 文字列 | サポートされているアップロードワークフローのファイル参照URL |
| data.attributes.dateCompleted | タイムスタンプ文字列、オプション | 資格認定に規定されている完了日ポリシーに従います。学習者の完了日を指定した場合は、ISO-8601を使用します。 |

この証明ワークフローでサポートされているファイル名拡張子は、`pdf`、`doc`、`docx`、`png`、`jpeg`、`jpg`、`gif`、`mp4`および`mov`です。 サポートされる小文字の拡張子およびアップロードワークフローの想定する参照を保持します。トラッキングテキストや署名情報の編集を追加しないでください。 URLはファイルのバイトではありません。

### 回答と確認

```json
{
  "data": {
    "id": "certification:2202_33002_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "url": "https://example.com/certificates/cloud-security-proof.pdf"
    }
  }
}
```

短縮された応答には、証明の承認ではなく、証明URLフィールドが表示されます。 返されるURLは、セキュリティ保護されているか、送信された参照とは異なるプレゼンテーションを使用できます。

1. 同じ登録を再度GETし、その証明URLと返されたステータスを調べます。
2. **管理者：**&#x200B;資格認定の学習者/提出記録と該当する承認ワークフローを確認します。
3. PATCHが200を返したかURLをエコーしただけで、資格認定を承認済みまたは完了済みとして報告しないでください。
4. `url`を省略するか空のままにすると、証明を変更せずに残すことができます。 意図した空ではない参照を常に送信し、新しい読み取りで確認してください。

### エラーとチェック

| 条件 | HTTPと診断 | 注文トラブルシューティング |
| --- | --- | --- |
| パス/本文または学習者の不一致 | 400; BAD_REQUESTまたはUSER_MISMATCH | &#x200B;1. 開発者：現在の学習者登録を使用し、data.idをパスIDと同じにします。 2.デベロッパー：登録にルート証明、LO、またはインスタンスIDを使用しないでください。 3.統合管理者：対象となる学習者が異なる場合は、トークンのユーザーコンテキストを確認します。 |
| 社外の資格認定または欠席登録 | 400; BAD_REQUEST | &#x200B;1. 開発者：学習者リストにある既存の資格認定登録を使用します。 2.管理者：資格認定で外部発行者と学習者の割り当てを確認します。 3.デベロッパー：この証明エンドポイントにコース、プログラム、作業計画書のターゲットを送信しないでください。 |
| 既に提出された証明 | 400; BAD_REQUEST；証明書は既に送信されています | &#x200B;1. 開発者：エンロールメントをGETし、書き込みを繰り返す前に既存のプルーフ/ステートを確認します。 2.管理者：実際のレビュー結果を確認します。必要に応じて、許可されている却下済み提出ワークフローを使用します。 3.開発者：未完了の再試行を行っても、保留中または承認された証明を上書きまたは複製しないでください。 |
| サポートされていないファイル参照か、完了日が無効です | 400; BAD_REQUESTまたはINCORRECT_FIELD_VALUE | &#x200B;1. 開発者：サポートされているアップロード済みファイル参照と、指定された場合は有効なISO-8601日付を使用します。 2.管理者：学習者が指定した日付が意図されている場合は、資格認定完了日のポリシーを確認します。 3.開発者：著者/UIの変更点を修正せず、誤った形式のURL/日付の入力を修正してから、再試行してください。 |

### ページ番号割り当ての並べ替えと含める

- **ページ番号：**&#x200B;なし。
- **並べ替え：**&#x200B;並べ替えパラメーターは公開されていません。追加しないでください。
- **含める：**&#x200B;はPATCHに公開されていません。 変更後に学習者の登録の詳細とサポートされる関係を使用します。

### 一般的なリクエストチェック

認証エラーまたはアクセス許可エラーの場合は、[アクセスとトークン](#error-access)を使用してください。 形式が正しくないID、パラメーター、またはJSONの場合は、[要求形式](#error-format)を使用してください。 含めるまたはページングエラーの場合は、[含めるまたはページング](#error-include)を使用します。 これらのトラブルシューティングセクションでは、開発者および該当する統合管理者、管理者、作成者のチェックについて説明します。 変更されていない無効な要求を再試行しないでください。

## エンドポイント23

**DELETE/enrollments/{id}**

**目的：**&#x200B;現在の学習者の登録を解除します。

### 利用可能性と評価

| コンテキスト | 利用可能性とOAuth付与 | 公開料金 |
| --- | --- | --- |
| 学習者 | `learner:write` | 10 rpm |
| 管理者 | この操作ではサポートされていません | 適用外 |

**要求本文：**&#x200B;なし。 この操作にはJSON要求本文がありません。

### パラメーター

| パラメーター | 場所 | タイプ | 学習者 | 管理者 | 意味 |
| --- | --- | --- | --- | --- | --- |
| `id` | パス | string | 必須 | 未公開 | 現在の学習者のGET /登録から返される登録ID。 |

### ログインした学習者の登録を解除

**アクセス許可：** `learner:write` **本文：**&#x200B;なし。 現在の学習者の登録リスト/詳細から正確な登録IDを取得し、削除前に目的のインスタンスを確認します。

1. **開発者：**&#x200B;は、現在の登録とそのLO/インスタンスリンケージを読み取りました。
2. **管理者/作成者：**&#x200B;トレーニングの学習者の登録解除設定と、インスタンスの登録解除期限を確認してください。 表示されているコースは自動的に削除されません。
3. 現在の状態を確認します。 完了、期限切れ、拒否、期限切れなどのトレーニング登録は、このワークフローの通常の学習者の登録解除候補ではありません。
4. 削除する内容を学習者に確認し、DELETEを送信します。

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 200 OK
```

空っぽのボディの成功は正常である。 本文が空の場合は、204を要求したり、JSONの解析を試みたりしないでください。 このアクションでは、学習目標やユーザーのアカウントは削除されません。

**コースに複数の登録があります。** 登録IDのインスタンスによって、削除される項目が選択されます。 追加登録を削除すると、プライマリ登録と他の追加登録は削除されません。 追加の登録がある場合にプライマリ登録を削除すると、その登録の1つがプライマリに昇格します。 `includeMultiInstanceEnrollments=true`を使用して学習者の登録を再度表示し、保存したIDを置き換えます。 [複数登録](#multi-enrollment)を参照してください。

### 結果の確認

1. 関連するLOの種類の学習者登録リストを読み、ターゲットレコード/状態および診断を確認します。
2. 詳細読み取りが使用可能なレコードを返さなくなった場合、1つのユニバーサルミッシングレコードステータスは必要ありません。必要に応じて、リストと管理者の選択インスタンス学習者ビューを使用します。
3. コース、プログラム、資格認定および作業計画書の履歴の削除セマンティクスが同じであると想定しないでください。 特に、学習者の作業計画書の削除は、管理者の作業計画書の削除ワークフローではありません。
4. DELETE後、タイムアウトを繰り返す前に現在のステートを確認します。

### エラーとチェック

| 条件 | HTTPと診断 | 注文トラブルシューティング |
| --- | --- | --- |
| 所有者が正しくないか、登録IDの形式が正しくありません | 400; USER_MISMATCHまたは入力診断 | &#x200B;1. 開発者：ログインした学習者について返された完全な登録IDを使用します。 2.統合管理者：間違った学習者が承認された場合は、トークンコンテキストを確認します。 3.管理者/作成者：所有権をバイパスするためにオーディエンスの共有を変更しないでください。 |
| 学習者の登録解除は許可されていないか、状態により禁止されています | 400; BAD_REQUEST；指定されたLOの登録解除は許可されていません | &#x200B;1. 開発者：削除を試みる前に、実際の登録状態を読み取ってください。 2.管理者/作成者：トレーニングの登録解除設定と関連するポリシーを確認します。 3.管理者：学習者の削除が許可されていない場合は、適切な権限のある管理ワークフローを使用します。学習者APIルールをバイパスしないでください。 |
| 登録解除期限を超過しました | 400; BAD_REQUEST；登録解除の期限を超過しました | &#x200B;1. 開発者：選択したインスタンスと現在の登録コンテキストを確認します。 2.管理者/作成者：そのインスタンスの登録解除期限と承認されたトレーニングポリシーを確認します。 3.開発者：日付をシフトしたり、拒否された同じ要求を自動的に再試行したりしないでください。 |
| LO、インスタンス、または登録が利用できません | 400; OBJECT_DOESNT_EXIST、BAD_REQUESTまたはDELETION_FAILED | &#x200B;1. 開発者：現在の学習者レコードを再検出し、特定の応答を確認します。 2.管理者：学習者の割り当てと選択したインスタンスの確認 3.作成者/管理者：トレーニング/インスタンスのライフサイクルまたは置き換えを確認します。 |

### ページ番号割り当ての並べ替えと含める

- **ページ割り付け：** DELETE上のページ割り付けなし。
- **並べ替え：**&#x200B;並べ替えパラメーターは公開されていません。追加しないでください。
- **含める：**&#x200B;は公開されていません。 サポートされている学習者の登録/LO読み取りを使用して確認します。正常に完了した場合、含まれるグラフは必要ありません。

### 一般的なリクエストチェック

認証エラーまたはアクセス許可エラーの場合は、[アクセスとトークン](#error-access)を使用してください。 形式が正しくないID、パラメーター、またはJSONの場合は、[要求形式](#error-format)を使用してください。 含めるまたはページングエラーの場合は、[含めるまたはページング](#error-include)を使用します。 これらのトラブルシューティングセクションでは、開発者および該当する統合管理者、管理者、作成者のチェックについて説明します。 変更されていない無効な要求を再試行しないでください。

## エンドポイント24

**POST/enrollments/{id}/l1Feedback**

**目的：** L1フィードバックを送信します。

### 利用可能性と評価

| コンテキスト | 利用可能性とOAuth付与 | 公開料金 |
| --- | --- | --- |
| 学習者 | `learner:write` | 15 rpm |
| 管理者 | この操作ではサポートされていません | 適用外 |

**要求本文：**&#x200B;現在のフォームの質問とスコアを含む必須のJSON:API-styleフィードバックオブジェクト。 フラット評価や登録進行状況オブジェクトを送信しないでください。

### パラメーター

| パラメーター | 場所 | タイプ | 学習者 | 管理者 | 意味 |
| --- | --- | --- | --- | --- | --- |
| `id` | パス | string | 必須 | 未公開 | 現在の学習者のGET /登録から返される登録ID。 |
| `body` | 本文 | JSONオブジェクト | 必須 | 未公開 | 以下に個別に説明するJSON本文。 応答フィールドリストは書き込み許可リストではありません。 |

### 現在のインスタンスの回答を準備

**アクセス許可：** `learner:write` **サポートされているLOの種類：**&#x200B;コースと学習プログラム。 **ターゲット：**&#x200B;現在の学習者が完了した対象登録です。

1. `GET /enrollments`または登録の詳細から、登録IDとLO/インスタンスリンケージを取得します。
2. その正確なインスタンスの`GET /learningObjects/{loId}/instances/{loInstanceId}/l1Feedback`を取得します。
3. **管理者：**&#x200B;フィードバックが有効になっており、目的のフォームが割り当てられていることを確認します。 学習プログラム内のコースに対して、該当するプログラムとコースインスタンスフィードバックの設定を確認します。
4. 学習者は、登録の完了/合格チェックを満たす必要があります。 学習者がコースを見られるという理由だけでフォームを送信しないでください。
5. サンプルの登録ID、質問ID/タイプ、解答、スコアを、現在のフォームでサポートされている値に置き換えます。 以下の1つの質問の例は、マッチングスケールフォームにのみ適用されます。これは、普遍的なアンケートやスコアリングの式ではありません。

### リクエスト

```http
POST https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213/l1Feedback
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**サンプル要求本文(JSON)**

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "feedback",
    "attributes": {
      "questions": [
        {
          "answer": "8",
          "questionId": "1",
          "mandatory": true,
          "questionType": "scaleTen"
        }
      ],
      "score": 80
    }
  }
}
```

`data.id`をパスの登録に合わせておきます。 `type=feedback`と必要な`attributes.questions`および`attributes.score`を使用します。 解答はこの形の文字列です。 各質問で返されるタイプ、必須、および範囲やテキストの設定を使用します。質問IDを作成したり、すべてのフォームで10個のポイントを含む質問を使用したりしないでください。

`score`はフィードバック情報であり、クイズスコア、星評価、またはコースの完了をマークする指示ではありません。 ここに星評価の本文を配置しないでください。

### 回答と確認

```http
HTTP/1.1 204 No Content
```

リファレンスで生成された200リストに対して、この操作はボディなしで204を返します。 フィードバックリソースや登録JSON応答は不要です。

1. 204を、同じ回答を繰り返し送信する許可ではなく、受け入れられた提出応答として扱います。
2. **管理者：**&#x200B;トレーニングのL1フィードバックビュー/レポートを使用し、目的のインスタンスを選択して、必要に応じて保存されている応答を確認します。
3. フォームGETはフォーム情報を取得します。フォーム情報は、個別の提出確認でも、保存された回答を返すという確約でもありません。
4. タイムアウトがあいまいになった後、承認された学習者/管理者のワークフローを通じて保存した結果を確認してから、POSTを繰り返してください。

### エラーとチェック

| 条件 | HTTPと診断 | 注文トラブルシューティング |
| --- | --- | --- |
| 登録が別の学習者に属している | 401; UNAUTHORIZED_ACCESS | &#x200B;1. 開発者：現在の学習者トークンで検出された登録を使用します。 2.統合管理者：対象となる学習者が異なる場合、トークンのユーザーコンテキストを確認します。 3.管理者/作成者：カタログ設定なしで、フィードバック送信の所有権が上書きされます。 |
| 未登録、未完了、フィードバックが適用されない | 400; BAD_REQUEST | &#x200B;1. 開発者：登録状態、完了/パス、インスタンスリンケージの読み取り。 2.管理者：そのコース/プログラムおよび選択したインスタンスで学習者を確認します。 3.管理者：コースが学習プログラムに属しているプログラム/コースのフィードバックルールを確認します。 |
| フィードバックが無効になっているか、フォームが利用できません | 400; BAD_REQUESTまたはOBJECT_DOESNT_EXIST | &#x200B;1. 開発者：同じインスタンスの現在のフォームを再度GETします。 2.管理者：該当するフィードバックUIで、割り当てられたインスタンスフィードバックフォームを有効にして/確認します。 3.デベロッパー：そのフォームから解答の本文を再構築します。質問を捏造しないでください。 |
| 無効な回答または既に与えられたフィードバック | 400；入力/フィードバック診断 | &#x200B;1. 開発者：正確な回答を保持し、質問ID/タイプ、必要な回答、および提供されたスコアを現在のフォームと比較します。 2.管理者：再試行する前に、インスタンスに対して保存されているレスポンス/フォームを確認します。 3.デベロッパー：設定されたアンケートを回避するために、本文の必須フラグを変更しないでください。 |

### ページ番号割り当ての並べ替えと含める

- **ページ番号：**&#x200B;なし。
- **並べ替え：**&#x200B;並べ替えパラメーターは公開されていません。追加しないでください。
- **インクルード：**&#x200B;は送信時に公開されていません。 現在のフォームは個別に取得されます。成功したPOSTの本文は空です。

### 一般的なリクエストチェック

認証エラーまたはアクセス許可エラーの場合は、[アクセスとトークン](#error-access)を使用してください。 形式が正しくないID、パラメーター、またはJSONの場合は、[要求形式](#error-format)を使用してください。 含めるまたはページングエラーの場合は、[含めるまたはページング](#error-include)を使用します。 これらのトラブルシューティングセクションでは、開発者および該当する統合管理者、管理者、作成者のチェックについて説明します。 変更されていない無効な要求を再試行しないでください。

## エンドポイント25

**PATCH/enrollments/{id}/rate**

**目的：**&#x200B;星評価を送信します。

### 利用可能性と評価

| コンテキスト | 利用可能性とOAuth付与 | 公開料金 |
| --- | --- | --- |
| 学習者 | `learner:write` | 10 rpm |
| 管理者 | この操作ではサポートされていません | 適用外 |

**リクエスト本文：** 整数評価が1から5のフラットJSONオブジェクトが必要です。

### パラメーター

| パラメーター | 場所 | タイプ | 学習者 | 管理者 | 意味 |
| --- | --- | --- | --- | --- | --- |
| `id` | パス | string | 必須 | 未公開 | 現在の学習者のGET /登録から返される登録ID。 |
| `body` | 本文 | JSONオブジェクト | 必須 | 未公開 | 以下に個別に説明するJSON本文。 応答フィールドリストは書き込み許可リストではありません。 |

### コースまたは学習プログラムの評価

**アクセス許可：** `learner:write` 学習者は、コースまたは学習プログラムで有効な登録を所有している必要があります。 単に星評価を提出するために完了する必要はありません。 **管理者**&#x200B;は、関連する評価の設定が学習者エクスペリエンスに対して有効になっていることを確認します。

学習者の登録リスト/詳細から登録IDを取得します。 下のボックスに入力し、1 ～ 5の範囲で整数を選んでください。

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213/rate
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**サンプル要求本文(JSON)**

```json
{
  "rating": 4
}
```

フラットオブジェクトを使用します： `data`、`attributes`、または`type`ラッパーがありません。 1 ～ 5以外の小数値、文字列、または値は評価としてサポートされていません。 資格認定と作業計画書の評価は、この操作ではサポートされていません。

### 回答と確認

```json
{}
```

空のオブジェクトを使用すると正しく処理されます。 `awardedPoints`が返された場合は、このアクションからのポイントが記述されます。すべての評価でポイントが付与されると想定したり、登録リソースが返されたりしないでください。

1. 学習者の登録を取得し、評価の設定で返されたら`attributes.rating`を確認します。
2. アプリケーションに平均/カウントが表示されている場合は、返されたLOの集計評価を個別に読みます。学習者の評価とLOの平均は異なる値です。
3. 学習者は、サポートされているワークフローを通じて更新された評価を送信できます。現在の結果を読まずに、タイムアウトから再試行までの戦略として複数の変更を投稿しないでください。
4. **管理者：**&#x200B;学習者UIに評価が表示されない場合は、アカウントの評価設定を確認してください。 星評価のリクエストを修復するためにL1フィードバックの設定を変更しないでください。

### エラーとチェック

| 条件 | HTTPと診断 | 注文トラブルシューティング |
| --- | --- | --- |
| LOの種類、所有者または登録が無効です | 400; INCORRECT_FIELD_VALUEまたはUSER_MISMATCH | &#x200B;1. 開発者：LO IDや別の学習者レコードではなく、現在の学習者コース/プログラム登録IDを使用します。 2.管理者：登録がない場合は、意図する学習者/インスタンスの割り当てを確認します。 3.統合管理者：間違った学習者が承認されたときに、トークンのユーザーコンテキストを確認します。 |
| 不明、整数なし、または範囲外の評価 | 400; INCORRECT_FIELD_VALUEまたは入力診断 | &#x200B;1. 開発者： 1から5までの整数評価を含むフラットなJSONオブジェクトを送信します。 2.デベロッパー： null、引用数、分数、L1スコア本文を送信しないでください。 3.管理者/作成者： JSONの形状または数値の範囲を修正するUIの変更はありません。 |
| リクエストが成功した後、評価が表示されない | プレゼンテーションまたは応答フィールドの問題（自動リクエストの失敗ではない） | &#x200B;1. 開発者：登録を読み取り、個々の評価をLO集計値と区別します。 2.管理者：アカウントの星評価の設定を確認します。 3.デベロッパー：付与されたポイントを主張したり、捏造された骨材を表示したりしないでください。 |

### ページ番号割り当ての並べ替えと含める

- **ページ番号：**&#x200B;なし。
- **並べ替え：**&#x200B;並べ替えパラメーターは公開されていません。追加しないでください。
- **含める：**&#x200B;は公開されていません。 登録とLO GETを使用して、個々のレーティングデータおよび集計レーティングデータを検査します。

### 一般的なリクエストチェック

認証エラーまたはアクセス許可エラーの場合は、[アクセスとトークン](#error-access)を使用してください。 形式が正しくないID、パラメーター、またはJSONの場合は、[要求形式](#error-format)を使用してください。 含めるまたはページングエラーの場合は、[含めるまたはページング](#error-include)を使用します。 これらのトラブルシューティングセクションでは、開発者および該当する統合管理者、管理者、作成者のチェックについて説明します。 変更されていない無効な要求を再試行しないでください。

## エンドポイント26

**GET /enrollments/{id}/waitlistPosition**

**目的：**&#x200B;キャンセル待ちの位置を取得します。

### 利用可能性と評価

| コンテキスト | 利用可能性とOAuth付与 | 公開料金 |
| --- | --- | --- |
| 学習者 | `learner:read` | 15 rpm |
| 管理者 | この操作ではサポートされていません | 適用外 |

**要求本文：**&#x200B;なし。 この操作にはJSON要求本文がありません。

### パラメーター

| パラメーター | 場所 | タイプ | 学習者 | 管理者 | 意味 |
| --- | --- | --- | --- | --- | --- |
| `id` | パス | string | 必須 | 未公開 | 現在の学習者のGET /登録から返される登録ID。 |

### コース登録の職位を要求します

現在の学習者のコース登録IDを`GET /enrollments`または詳細から取得します。 コースのキャンセル待ちリストを表示する場合は、そのステータスをInspectします。コースまたはインスタンスIDを置き換えないでください。

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213/waitlistPosition
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 200 OK

2
```

本文は、`data`、登録、またはJSON:APIオブジェクトではなく、生の数値テキストです。 例として示した値を使用します。キューの移動や保証された登録時間は、1つの位置から取得しないでください。

### -1を不確定な参照として扱う

このワークフロー内の検証、所有権、および参照のエラーは、HTTP 200で`-1`を返す可能性があります。 キャンセル待ち、待機中のユーザーなし、または有効な登録が確認されているとして、すべての`-1`にラベルを付けないでください。 正しい登録コンテキストが確認されるまで、このポジションを使用不可/結論の出ないポジションのままにします。

1. **開発者：**&#x200B;は、学習者の登録を再度取得し、呼び出し元を確認して、LO/インスタンスのリンケージを比較します。
2. **管理者：** **コース/選択したコース/キャンセル待ち**&#x200B;と、キャンセル待ちの結果の調査が必要な場合に選択したインスタンスまたは学習者を確認します。
3. **管理者：**&#x200B;現在の登録/待機状態とインスタンスシート/キャンセル待ちの構成を確認してください。
4. **開発者：**&#x200B;は、確定された数値キューの位置とは異なる決定的でない位置を保持します。 ゼロや作り上げた成功記録に置き換えてはいけません。

### エラーとチェック

| 条件 | HTTPと診断 | 注文トラブルシューティング |
| --- | --- | --- |
| 未加工–1または予期しない空/数値以外の本体です | それでも200は決定的ではない可能性があり、検索/検証が失敗する可能性がある | &#x200B;1. 開発者：正確な現在の学習者登録IDを使用し、文書化された数値結果として本文を解析します。 2.管理者：キャンセル待ち/学習者で、学習者と選択したコースインスタンスを確認します。 3.デベロッパー：確認できないポジションを表示し、キャンセル待ちを推測しないでください。 |
| 認証エラー | 401または承認の診断 | &#x200B;1. 開発者：トークンと地域ホストを確認します。 2.統合管理者：学習者が「付与および承認されたユーザー」を読み取れるかどうかを確認します。 3.管理者/作成者：無効または期限切れのトークンを修正するトレーニング設定はありません。 |

### ページ番号割り当ての並べ替えと含める

- **ページ番号：**&#x200B;なし； 1つの職位の参照。
- **並べ替え：**&#x200B;並べ替えパラメーターは公開されていません。追加しないでください。
- **含める：**&#x200B;は公開されていません。 登録の状態と関連に対して、学習者の登録の詳細を個別に使用します。

### 一般的なリクエストチェック

認証エラーまたはアクセス許可エラーの場合は、[アクセスとトークン](#error-access)を使用してください。 形式が正しくないID、パラメーター、またはJSONの場合は、[要求形式](#error-format)を使用してください。 含めるまたはページングエラーの場合は、[含めるまたはページング](#error-include)を使用します。 これらのトラブルシューティングセクションでは、開発者および該当する統合管理者、管理者、作成者のチェックについて説明します。 変更されていない無効な要求を再試行しないでください。

## エンドポイント27

**GET /users/{id}/enrollments**

**目的：**&#x200B;管理者が選択した学習者の登録を一覧表示します。

### 利用可能性と評価

| コンテキスト | 利用可能性とOAuth付与 | 公開料金 |
| --- | --- | --- |
| 学習者 | この操作ではサポートされていません | 適用外 |
| 管理者 | `admin:read` | 500 rph |

**要求本文：**&#x200B;なし。 この操作にはJSON要求本文がありません。

### パラメーター

| パラメーター | 場所 | タイプ | 学習者 | 管理者 | 意味 |
| --- | --- | --- | --- | --- | --- |
| `include` | クエリ | string | 未公開 | オプション | 関連リソースパス。 このエンドポイントおよびセクション5で、ロール固有のパスを使用します。 |
| `id` | パス | string | 未公開 | 必須 | 登録IDではなく、許可されたGET/ユーザーの結果からターゲット学習者ユーザーID |
| `page[cursor]` | クエリ | string | 未公開 | オプション | 前の要求によって返された継続。 最初の要求では省略します。ロール、フィルター、並べ替えを保持し、変更せずに含めます。 |
| `page[limit]` | クエリ | integer | 未公開 | オプション、既定`10` | ページサイズ：デフォルトは10です。空白でないincludeを含む場合の最大10とincludeを含まない場合の最大100です。 例として10を使用してください。 |
| `filter.loTypes` | クエリ | コンマ区切り文字列 | 未公開 | オプション、既定`"course"`、許可： `course`、`learningProgram`、`jobAid`、`certification` | 学習目標のタイプに基づいてフィルターを選択します。 |
| `filter.states` | クエリ | string | 未公開 | オプション、許可： `active` | 「有効」を選択すると、有効な登録のみが取得されます。 |
| `sort` | クエリ | string | 未公開 | オプション、既定`"dateEnrolled"`、許可： `dateEnrolled`、`-dateEnrolled` | 結果に適用する並べ替えの種類を選択します。 推奨スコアに基づく並べ替えは、PRL対応のLOにのみ適用されます |

### ターゲット学習者を選択

`admin:read`と、承認された`GET /users`要求によって返されたユーザーIDを使用します。 対象ユーザーIDが、コース、電子メールアドレス、または登録IDではありません。 学習者トークンは、自身のユーザーIDを置き換えることによってこのパスにアクセスすることはできません。

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "course:77341_88001_48213",
      "type": "learningObjectInstanceEnrollment",
      "attributes": {
        "state": "ENROLLED",
        "dateEnrolled": "2026-10-15T10:00:00.000Z",
        "progressPercent": 0
      },
      "relationships": {
        "learner": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "learningObject": {
          "data": {
            "id": "course:77341",
            "type": "learningObject"
          }
        },
        "loInstance": {
          "data": {
            "id": "course:77341_88001",
            "type": "learningObjectInstance"
          }
        }
      }
    }
  ]
}
```

既定のLOの種類は`course`です。 他のサポートされている種類を要求するには、フィルターを意図的に設定します。

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course,learningProgram,certification,jobAid&page[limit]=10&sort=-dateEnrolled
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

管理者リストには、学習者リストよりも少ない数のクエリフィルターが公開されます。 学習者の期日、完了、階層のコントロールをこのドキュメントにコピーしないでください。 `filter.states=active`はアクティブなコース登録に関連しています。すべてのLOの種類に対する自由形式の汎用状態フィルターとして扱わないでください。

登録が複数あるコースの場合、通常の管理者リストにプライマリ登録が表示されます。 これは、完全な複数登録のエクスポートではありません。 割り当てアクションの登録IDを保持し、管理者の登録 – 詳細エンドポイントを使用して特定の追加登録を検査します。

### 関連する学習を拡張

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled&include=learningObject
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled&include=learningObject,loInstance.badge
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

ターゲット登録の`learningObject`と`loInstance`のリンケージを型とIDで解決します。 設定済みのインスタンスバッジは、ターゲットの学習者が獲得したことを証明するものではありません。審査が必要な場合に、実際の`learnerBadge`レコードを確認します。

### エラーとチェック

| 条件 | HTTPと診断 | 注文トラブルシューティング |
| --- | --- | --- |
| 認証または役割の失敗 | 401または承認の診断 | &#x200B;1. 開発者：このパスにはadmin-contextトークンを使用します。 2.統合管理者：アプリケーションの「付与およびアカウント」領域で、管理者の読み取りを確認します。 3.管理者：統合がターゲットアカウントに対して承認されていることを確認します。作成者はOAuth付与を変更できません。 |
| 無効なフィルター、ページサイズ、カーソルまたは含む | 400；入力、PAGE_LIMIT_OVER_MAXまたはモデルパス診断 | &#x200B;1. 開発者： 「含める」には、管理者パラメータ・セットとページ・サイズ10のみを使用します。 2.デベロッパー：ターゲットの学習者、フィルター、または包含を変更した後、新しい最初のページを開始します。 3.管理者/作成者：無効なクエリ名または関係名を修正するトレーニング設定はありません。 |
| 結果に予期された登録がありません | 200；一致する登録が返されませんでした | &#x200B;1. 開発者：正確なターゲットユーザー、アカウント、LOの種類および返された継続を確認します。 2.管理者： 「学習者」で、ターゲット学習者と選択したトレーニング/インスタンスを確認します。 3.作成者/管理者：ライフサイクルと実際の割り当てコンテキストを確認します。学習者にコースのみの最初のページからの学習履歴がないと結論しないでください。 |

### ページ番号割り当ての並べ替えと含める

- **ページ割り付け：**&#x200B;カーソル。 最初にページ[カーソル]を省略し、同じターゲット学習者、LOの種類、フィルター、並べ替えを保持し、続行するときに含めます。
- **並べ替え：**&#x200B;既定で登録済みdateEnrolledまたは – dateEnrolled 学習者の期日は、公開された並べ替えではありません。
- **含める：**&#x200B;管理者のみ。 learningObject、loInstance.badgeの順に読み込みます。 LOデフォルトインスタンスではなく、正確な登録リンケージを使用します。

### 一般的なリクエストチェック

認証エラーまたはアクセス許可エラーの場合は、[アクセスとトークン](#error-access)を使用してください。 形式が正しくないID、パラメーター、またはJSONの場合は、[要求形式](#error-format)を使用してください。 含めるまたはページングエラーの場合は、[含めるまたはページング](#error-include)を使用します。 これらのトラブルシューティングセクションでは、開発者および該当する統合管理者、管理者、作成者のチェックについて説明します。 変更されていない無効な要求を再試行しないでください。

## エンドポイント28

**POST/users/{id}/enrollments**

**目的：**&#x200B;学習者を管理者として登録します。

### 利用可能性と評価

| コンテキスト | 利用可能性とOAuth付与 | 公開料金 |
| --- | --- | --- |
| 学習者 | この操作ではサポートされていません | 適用外 |
| 管理者 | `admin:write` | オペレーションごとのレートが公開されていません |

**要求本文：** **本文がありません。** パスにターゲットユーザーを指定し、クエリパラメーターでloId、loInstanceId、および適切なコースの複数登録の選択を指定します。

### パラメーター

| パラメーター | 場所 | タイプ | 学習者 | 管理者 | 意味 |
| --- | --- | --- | --- | --- | --- |
| `id` | パス | string | 未公開 | 必須 | 登録IDではなく、許可されたGET/ユーザーの結果からターゲット学習者ユーザーID |
| `loId` | クエリ | string | 未公開 | 必須 | GET /learningObjectsからのパブリックLO ID。 次の「サポートされているLOの種類と前提条件」を参照してください。 |
| `loInstanceId` | クエリ | string | 未公開 | 必須 | include=instancesを指定したLO詳細のインスタンスID。 同じLOのインスタンスを選択します。 |
| `allowMultiEnrollment` | クエリ | ブール値 | 未公開 | オプション、既定`false` | コースの複数登録の選択。省略された場合はデフォルトのfalseです。 明示的に含めます。 コースやアカウントのポリシーを上書きすることはありません。 |

### 管理者の割り当ての準備

**アクセス許可：** `admin:write` **本文：**&#x200B;なし。 これは、学習プログラムに柔軟性がある場合を含め、クエリ専用です。学習者の`enroll`選択マップをここに送信しないでください。

1. 認証管理者ユーザー検出からターゲットユーザーIDを取得します。
2. 管理者のLO/detailリクエストを使用して、LO IDとそのインスタンスIDを取得します。 登録IDや推測されたデフォルトではなく、トレーニングとインスタンスを選択します。
3. **管理者：**&#x200B;対象の学習者、割り当てポリシー、対象のインスタンス、期限、および容量を確認してください。 **作成者**&#x200B;は、公開されたコンテンツと関連する前提条件/モジュール構成を確認します。
4. 新しい割り当ての前に既存の登録を確認してください。
5. コースに`allowMultiEnrollment`を明示的に選択します。 省略した場合のデフォルトはfalseですが、必須フィールドはリファレンスでマークされます。 これはアカウント/コースポリシーを上書きせず、すべてのLOタイプに共通するルールではありません。 別のインスタンスに既にプライマリ登録を持つ学習者の場合、2番目のインスタンスに登録を追加するには、`allowMultiEnrollment=true`を送信します。既定の`false`を使用して、要求が拒否されます。 [複数登録](#multi-enrollment)を参照してください。

### リクエスト：本文なし

3つのIDをすべて置き換えます。 体を空にしておきなさい。

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?loId=course:77341&loInstanceId=course:77341_88001&allowMultiEnrollment=false
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### 実例的反応

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "dateEnrolled": "2026-10-15T10:00:00.000Z",
      "progressPercent": 0
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88001",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

有効な既存のコース登録を返すことができます。 HTTP 200だけでは、新しい割り当てが作成されたこと、新しい複数登録が発生したこと、または学習者の進行状況がリセットされたことは証明されません。 実際に返された登録IDを保持します。

### 結果の確認

1. ターゲットユーザーを使用して`GET /users/{id}/enrollments/{enrollmentId}`を読み取り、登録IDを返しました。
2. Inspect `state`、`learningObject`および`loInstance`。 通常の管理者リストでは、プライマリコースの登録が返されます。保持されている登録IDと詳細エンドポイントを使用して、追加の割り当てを比較します。
3. **管理者：**&#x200B;トレーニングの「学習者」ページで、学習者と選択したインスタンスを確認します。
4. タイムアウト後、POSTを繰り返す前に読み取ります。 アクションジャーナルは、新しく作成された200という想定から分離してください。

### エラーとチェック

| 条件 | HTTPと診断 | 注文トラブルシューティング |
| --- | --- | --- |
| ターゲットユーザー、LOまたはインスタンスの値が間違っています | 400；入力/登録診断 | &#x200B;1. 開発者：管理者アカウント内のすべてのIDを再検出し、同じLOのインスタンスを使用します。 2.管理者：対象の学習者とトレーニング/インスタンスの割り当てを確認します。 3.作成者：選択したトレーニングが利用できない場合は、コンテンツやライフサイクルを確認します。 |
| 登録ポリシー、インスタンス状態、または容量ブロックの割り当て | 400；特定の登録の診断 | &#x200B;1. 開発者：完全な不要になった回答を保持して読みます。 2.管理者：インスタンス、学習者、シート/期限の設定、割り当てポリシーを確認します。 3.作成者/管理者：修正するリクエストの前に、公開されたコンテンツと該当する前提条件を確認します。 |
| 追加登録は作成されません | 400; CREATION_FAILED with `errorId` ERROR_LEARNER_ALREADY_ENROLLED, ERROR_CRS_DOESNT_SUPPORT_MEまたはERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE | &#x200B;1. 開発者： `errorId`と`source.info`を読み取り、ターゲットユーザーの登録を一覧表示します。 2.開発者：追加の登録が意図されている場合にのみ`allowMultiEnrollment=true`を送信します。既定は`false`です。 3.管理者/作成者：コースとアカウントの複数登録の設定、およびプライマリ登録の状態を確認します。 [複数登録エラー](#multi-enrollment-errors)を参照してください。 |
| 成果が曖昧または課題の繰り返し | 返された登録は既に存在する可能性があります | &#x200B;1. 開発者：別のPOSTの前にターゲット・ユーザーの登録をGET/リストします。 2.管理者：対象のインスタンス、およびコースに複数登録が設定されているかどうかを確認します。 3.デベロッパー：成功したステータスからのみ新しい割り当てや進行状況のリセットを推測しないでください。 |

### ページ番号割り当ての並べ替えと含める

- **ページ割り付け：** POST上のページ割り付けなし。 返された登録IDを使用して追加の割り当てを確認します。通常の管理者リストは、完全な複数登録インベントリではありません。
- **並べ替え：**&#x200B;並べ替えパラメーターは公開されていません。追加しないでください。
- **含める：**&#x200B;は作成時に公開されていません。 管理者の詳細エンドポイントを使用して、返された登録を後で読み取ります。

### 一般的なリクエストチェック

認証エラーまたはアクセス許可エラーの場合は、[アクセスとトークン](#error-access)を使用してください。 形式が正しくないID、パラメーター、またはJSONの場合は、[要求形式](#error-format)を使用してください。 含めるまたはページングエラーの場合は、[含めるまたはページング](#error-include)を使用します。 これらのトラブルシューティングセクションでは、開発者および該当する統合管理者、管理者、作成者のチェックについて説明します。 変更されていない無効な要求を再試行しないでください。

## エンドポイント29

**GET /users/{id}/enrollments/{enrollmentId}**

**目的：**&#x200B;管理者が選択した登録を取得します。

### 利用可能性と評価

| コンテキスト | 利用可能性とOAuth付与 | 公開料金 |
| --- | --- | --- |
| 学習者 | この操作ではサポートされていません | 適用外 |
| 管理者 | `admin:read` | 500 rph |

**要求本文：**&#x200B;なし。 この操作にはJSON要求本文がありません。

### パラメーター

| パラメーター | 場所 | タイプ | 学習者 | 管理者 | 意味 |
| --- | --- | --- | --- | --- | --- |
| `include` | クエリ | string | 未公開 | オプション | 関連リソースパス。 このエンドポイントおよびセクション5で、ロール固有のパスを使用します。 |
| `id` | パス | string | 未公開 | 必須 | 登録IDではなく、許可されたGET/ユーザーの結果からターゲット学習者ユーザーID |
| `enrollmentId` | パス | string | 未公開 | 必須 | 登録IDが返されました。 管理者パスの場合、URLでターゲット学習者を指定する必要があります。 |

### ターゲット学習者の登録の取得

認証管理者ユーザー検出で取得したユーザーIDと、そのユーザーの登録リストで返された登録IDを使用します。 ユーザーと登録所有者の一貫性を維持します。 リソースIDは、アカウント間の読み取り権限ではありません。

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_88001_48213
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "dateEnrolled": "2026-10-15T10:00:00.000Z",
      "progressPercent": 0
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88001",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

応答は`learningObjectInstanceEnrollment`で、LOまたはインスタンス定義ではありません。 実際の割り当ての`learningObject`と`loInstance`のリンク、状態、日付、および適用可能なフィールドを読み取ります。 管理者トークン所有者の登録やLOのデフォルトインスタンスを置き換えないでください。

### 割り当てられたインスタンスを展開します

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_88001_48213?include=loInstance
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_88001_48213?include=learningObject,loInstance.badge
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

含まれている`learningObjectInstance`レコードに`data.relationships.loInstance.data`を解決します。 取得した資格情報ではなく、`badge`に従って構成します。 モデルの公開された関連フィールドには、使用可能なリソース形状が記述されます。データの可用性は、特定の登録とアカウント権限に従います。

### エラーとチェック

| 条件 | HTTPと診断 | 注文トラブルシューティング |
| --- | --- | --- |
| USER_MISMATCH診断 | 400; USER_MISMATCH when returned | &#x200B;1. 開発者：登録リストで登録IDが戻されたユーザーIDを使用します。 2.管理者：その学習者と、トークンの所有者ではなく選択したトレーニング/インスタンスを確認します。 3.開発者：パスと所有者の一貫性を維持します。検出メカニズムとして不一致を使用しないでください。 |
| 誤った識別子、データの欠落または使用不可 | 400 input diagnostic、または使用可能なリソースデータがない | &#x200B;1. 開発者：ターゲットユーザーの登録リストから開始し、返されたIDを保持します。 2.管理者：現在の割り当てとインスタンス/ライフサイクルを確認します。 3.デベロッパー：ユニバーサル404を必要としたり、空の登録を作成したりするのではなく、ステータス、データ、および診断を検査します。 |
| 無効なincludeまたは過剰なinclude深度 | 400、モデル・パス診断 | &#x200B;1. 開発者： loInstanceで始め、必要に応じてloInstance.badgeに拡張します。 2.開発者：関係名を使用し、パスごとに最大7つのセグメントを使用します。 3.管理者/作成者：パスが有効になった後にのみ、関連するバッジ/インスタンス設定を確認します。 |

### ページ番号割り当ての並べ替えと含める

- **ページ割り付け：**&#x200B;なし；単一の登録。
- **並べ替え：**&#x200B;並べ替えパラメーターは公開されていません。追加しないでください。
- **含める：**&#x200B;管理者のみ。 きれいな読み取り、loInstance、loInstance.badgeの順に表示されます。 一般的な学習者のプライマリ登録ではなく、ターゲット登録関連を使用します。

### 一般的なリクエストチェック

認証エラーまたはアクセス許可エラーの場合は、[アクセスとトークン](#error-access)を使用してください。 形式が正しくないID、パラメーター、またはJSONの場合は、[要求形式](#error-format)を使用してください。 含めるまたはページングエラーの場合は、[含めるまたはページング](#error-include)を使用します。 これらのトラブルシューティングセクションでは、開発者および該当する統合管理者、管理者、作成者のチェックについて説明します。 変更されていない無効な要求を再試行しないでください。

## エンドポイント30

**PATCH/users/{id}/enrollments/{enrollmentId}**

**目的：**&#x200B;コースコンテンツアクセス終了日を更新します。

### 利用可能性と評価

| コンテキスト | 利用可能性とOAuth付与 | 公開料金 |
| --- | --- | --- |
| 学習者 | この操作ではサポートされていません | 適用外 |
| 管理者 | `admin:write` | オペレーションごとのレートが公開されていません |

**リクエスト本文：**&#x200B;一致するdata.idおよびattributes.lastAccessDateを持つ必要なJSON:API-styleコース登録オブジェクト。

### パラメーター

| パラメーター | 場所 | タイプ | 学習者 | 管理者 | 意味 |
| --- | --- | --- | --- | --- | --- |
| `id` | パス | string | 未公開 | 必須 | 登録IDではなく、許可されたGET/ユーザーの結果からターゲット学習者ユーザーID |
| `enrollmentId` | パス | string | 未公開 | 必須 | 登録IDが返されました。 管理者パスの場合、URLでターゲット学習者を指定する必要があります。 |
| `body` | 本文 | JSONオブジェクト | 未公開 | 必須 | 以下に個別に説明するJSON本文。 応答フィールドリストは書き込み許可リストではありません。 |

### コースコンテンツアクセス終了日のみを更新

**アクセス許可：** `admin:write` **サポートされているLOの種類：**&#x200B;コース。 公開フィールド`lastAccessDate`は&#x200B;**コンテンツアクセス終了日**&#x200B;であり、学習者の最後のアクティビティ時刻ではありません。 このアクションは、一般的な進行状況、スコア、ステータス、期限、インスタンス切り替えのPATCHではありません。

1. 管理者ユーザー検出からターゲットユーザーIDを取得し、そのユーザーの登録リスト/詳細からコース登録IDを取得します。
2. 現在の登録を読み、そのコースとインスタンスを確認します。
3. **管理者：**&#x200B;は、その学習者/コースインスタンスに対して承認されたコンテンツアクセス期間を確認します。 **作成者**&#x200B;は、アプリケーションの付与を変更したり、このAPIを使用してポリシーをバイパスしたりすることはありません。
4. ユーザー/登録IDとサンプルタイムスタンプを置き換えます。 `data.id`をパス登録IDと正確に一致させます。
5. `2038-01-19T03:14:07.000Z`以降の有効なISO-8601タイムスタンプを使用してください。 送信前に日付をローカルで検証します。

### リクエスト

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_88001_48213
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**サンプル要求本文(JSON)**

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "lastAccessDate": "2027-01-31T23:59:59.000Z"
    }
  }
}
```

`progressPercent`、`score`、`hasPassed`、`state`、`completionDeadline`、または進捗状況の更新を必要とする他のフィールドを追加しないでください。 その他の解析済みフィールドは、GETまたは広範なモデルサンプルに表示されるだけで、書き込み可能にはなりません。

### 回答と確認

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "lastAccessDate": "2027-01-31T23:59:59.000Z"
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88001",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

1. 管理者がPATCH後に選択した登録と同じGETです。
2. 返された`attributes.lastAccessDate`と目的のアクセス終了日を比較します。
3. ターゲットのユーザー/コース/インスタンスリンケージが、引き続き目的の割り当てであることを確認します。 書き込みを完了、グレーディング、またはインスタンス切り替えとして解釈しないでください。
4. **管理者：**&#x200B;結果として生じるアクセス動作で調査が必要な場合は、学習者の割り当て/コンテンツアクセスポリシーを確認します。

### エラーとチェック

| 条件 | HTTPと診断 | 注文トラブルシューティング |
| --- | --- | --- |
| Body/id/dateが見つからないか、形式が正しくありません | 400;フィールド/入力の診断；該当する場合、lastAccessDateを空のままにすることはできません | &#x200B;1. 開発者： data.id、正しい登録タイプ、および空でないISO-8601 lastAccessDateを送信します。 2.デベロッパー：本文IDとパスIDを同じにし、ターゲットユーザーを保持します。 3.管理者/作成者：UI変更の修復機能なし形式の正しくないJSONまたは失われた日付。 |
| アクセス日がサポートされている上限を超えています | 400; BAD_REQUEST; lastAccessDateを確認してください。 | &#x200B;1. 開発者： 2038-01-19T03:14:07.000Z以前の有効なタイムスタンプを使用してください。 2.管理者：任意の将来価値を置き換えるのではなく、意図される許可されたアクセス期間に同意します。 3.開発者：修正されたリクエストの後、フィールドを読み返します。 |
| コース以外の登録 | 400; BAD_REQUEST；学習プログラム、資格認定、作業計画書の登録の更新は、ここでは許可されていません | &#x200B;1. 開発者：ターゲット登録からLOの種類を確認します。 2.管理者：そのトレーニングタイプでサポートされている適切な製品ワークフローを使用します。 3.開発者：接頭辞を変更したり、別のLOタイプ用のコースサンプルを再利用したりしないでください。 |
| ターゲットユーザーが登録所有者と一致しません | 400; USER_MISMATCH | &#x200B;1. 開発者：目的のユーザー・リスト/詳細を使用して登録を取得します。 2.管理者：学習者の割り当てを確認します。 3.開発者：再試行する前に、URLユーザー、登録ID、および本文IDの配置を維持します。 |

### ページ番号割り当ての並べ替えと含める

- **ページ番号：**&#x200B;なし。
- **並べ替え：**&#x200B;並べ替えパラメーターは公開されていません。追加しないでください。
- **含める：**&#x200B;はPATCHに公開されていません。 管理者の登録GETを使用して、アクセス終了日を確認します。

### 一般的なリクエストチェック

認証エラーまたはアクセス許可エラーの場合は、[アクセスとトークン](#error-access)を使用してください。 形式が正しくないID、パラメーター、またはJSONの場合は、[要求形式](#error-format)を使用してください。 含めるまたはページングエラーの場合は、[含めるまたはページング](#error-include)を使用します。 これらのトラブルシューティングセクションでは、開発者および該当する統合管理者、管理者、作成者のチェックについて説明します。 変更されていない無効な要求を再試行しないでください。

## エンドポイント31

**DELETE/users/{id}/enrollments/{enrollmentId}**

**目的：**&#x200B;学習者を管理者として登録解除します。

### 利用可能性と評価

| コンテキスト | 利用可能性とOAuth付与 | 公開料金 |
| --- | --- | --- |
| 学習者 | この操作ではサポートされていません | 適用外 |
| 管理者 | `admin:write` | オペレーションごとのレートが公開されていません |

**要求本文：**&#x200B;なし。 この操作にはJSON要求本文がありません。

### パラメーター

| パラメーター | 場所 | タイプ | 学習者 | 管理者 | 意味 |
| --- | --- | --- | --- | --- | --- |
| `id` | パス | string | 未公開 | 必須 | 登録IDではなく、許可されたGET/ユーザーの結果からターゲット学習者ユーザーID |
| `enrollmentId` | パス | string | 未公開 | 必須 | 登録IDが返されました。 管理者パスの場合、URLでターゲット学習者を指定する必要があります。 |

### 管理者が選択した登録の削除

**アクセス許可：** `admin:write` **本文：**&#x200B;なし。 認証済み管理者検出からユーザーIDと登録IDを取得し、削除する前に関係を確認します。

1. ターゲット登録とそのコース/プログラム/資格認定、選択したインスタンスおよび現在の状態を読み取ります。
2. **管理者：**&#x200B;トレーニングの「学習者」ページで、承認された削除リクエストと対象の学習者を確認します。
3. このDELETEは、サポートされているトレーニング登録の場合にのみ送信してください。 管理者の作業計画書の登録解除はこの操作によって拒否されました。
4. タイムアウトしたリクエストを繰り返すかどうかを判断する前に、目的のユーザー/登録を記録し、結果を読んでください。

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_88001_48213
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 200 OK
```

リクエストや正常な応答にJSON本文は必要ありません。 別のALM DELETEが使用しているからといって、204と決めてはいけません。 このアクションでは、学習者アカウントやトレーニングの定義は削除されません。

### 結果の確認

1. 関連するLOの種類についてユーザーの登録を読み取り/リストし、返された状態/データおよび診断を検査します。
2. **管理者：**&#x200B;は、選択したトレーニングの学習者ページと対象のインスタンスを確認します。
3. 不足している詳細、履歴データ、および読み取りに失敗したデータを異なる方法で扱います。トレーニングの種類ごとに1つのユニバーサルミッシングレコードステータスを必要としないでください。
4. 他の場所で行われた学習者の作業計画書の削除アクションは、ここで管理者トークンが作業計画書を削除する可能性があることを示すものではありません。

### エラーとチェック

| 条件 | HTTPと診断 | 注文トラブルシューティング |
| --- | --- | --- |
| ターゲットユーザー/登録が一致しません | 400; USER_MISMATCH | &#x200B;1. 開発者：ターゲット・ユーザー・リストを介して登録を取得し、パス・ユーザーの一貫性を維持します。 2.管理者：統合トークンの所有者ではなく、目的の学習者の割り当てを確認します。 3. DELETE者：他の開発者の前に識別子を修正します。 |
| 作業計画目標 | 400; BAD_REQUEST；管理者の作業計画書の登録解除が拒否されました | &#x200B;1. 開発者：この管理者操作に作業計画書の登録を送信しないでください。 2.管理者：関連するサポートされている作業計画書の製品ワークフローを使用します。登録解除をシミュレートするためにコンテンツを削除しないでください。 3.開発者：学習者の作業計画書のセマンティクスを管理者にコピーしないでください。 |
| 登録またはポリシーにより削除できません | 400；特定の登録解除/入力診断 | &#x200B;1. 開発者：完全な不要な応答を保持し、現在のターゲット割り当てを読み取ります。 2.管理者：学習者、トレーニングインスタンス、承認された削除ポリシーを確認します。 3.作成者/管理者：トレーニング/インスタンスを置き換えたとき、または廃止したときにライフサイクルを確認します。盲目的に再試行しないでください。 |

### ページ番号割り当ての並べ替えと含める

- **ページ割り付け：** DELETE上のページ割り付けなし。
- **並べ替え：**&#x200B;並べ替えパラメーターは公開されていません。追加しないでください。
- **含める：**&#x200B;は公開されていません。 サポートされている管理者の登録読み取りを使用して確認します。含まれている応答グラフは必要ありません。

### 一般的なリクエストチェック

認証エラーまたはアクセス許可エラーの場合は、[アクセスとトークン](#error-access)を使用してください。 形式が正しくないID、パラメーター、またはJSONの場合は、[要求形式](#error-format)を使用してください。 含めるまたはページングエラーの場合は、[含めるまたはページング](#error-include)を使用します。 これらのトラブルシューティングセクションでは、開発者および該当する統合管理者、管理者、作成者のチェックについて説明します。 変更されていない無効な要求を再試行しないでください。

## 複数登録

1つのコースで複数のインスタンスの登録を同時に保持できる場合 この項では、このガイドの操作を通じてそれらの登録がどのように動作するかを説明します。 コースにのみ適用されます。 学習プログラム、資格認定および作業計画書では、追加の登録は作成されません。

### 利用条件と設定

| 用語 | 意味 |
| --- | --- |
| プライマリ登録 | コースにおける学習者の最初の登録。 学習者が受講できるメイン登録は、コースごとに最大1つです。 既定の学習者および管理者の登録リストに返され、学習目標の学習者のみの`enrollment`関係が学習目標を指します。 |
| 追加登録 | 同じコースの別のインスタンスに登録が存在する場合（プライマリ登録の存在時に作成されます）。 独自の登録IDがあります。 |
| `multienrollmentEnabled` | 学習者の学習目標読み取りのコースに関するブーリアン（コースのみ）。 1人の学習者に対して複数の登録が許可されているかどうかを示します。 アカウントリソースには、アカウントレベル設定と同じ名前のフィールドがあります。 |
| `allowMultiEnrollment` | `POST /enrollments` （学習者）と`POST /users/{id}/enrollments` （管理者）のクエリパラメーター。 学習者が別のインスタンスにプライマリ登録を持っている場合は、サービスに追加の登録を作成するように求められます。 |
| `includeMultiInstanceEnrollments` | 学習者`GET /enrollments`リストのクエリパラメーターです。 これにより、学習者の追加登録が応答に追加されます。 |

各登録には独自のIDがあります。 1人の学習者とコースの場合、プライマリ登録は`course:77341_88001_48213`で、追加の登録は`course:77341_88002_48213`です。 登録IDを不透明として扱う： APIが返すIDとそのインスタンスを格納します。コース、インスタンス、およびユーザーからIDを構築しないでください。

複数登録には、アカウントレベルの設定と、作成者または管理者が構成したコースごとの&#x200B;**複数登録**&#x200B;設定があります。 追加の登録を作成すると、コース設定が確認されます。 追加の登録の読み取りと登録解除はアカウント設定にも依存するため、学習者が追加の登録を保持している間、両方の設定を有効にしておきます。

### 追加登録の作成

追加の登録は、これらがすべてtrueの場合にのみ作成されます。

1. 学習者は既にプライマリ登録を持っており、リクエストされた登録とは異なるインスタンスにあります。
2. プライマリ登録がアクティブです。 承認待ちまたは座席待ちの場合、またはアクティブでない場合、要求は`ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE`で失敗します。
3. コースでは複数登録が可能です（`multienrollmentEnabled`は`true`です）。
4. リクエストでリクエストが送信されます。 `allowMultiEnrollment`のデフォルトは`true`であるため、学習者の操作はデフォルトで実行されます。 管理者操作では、`allowMultiEnrollment`の既定値が`false`であるため、管理者操作では実行されません。
5. リクエストされたインスタンスに、学習者の登録はまだありません。
6. 新しい登録がすぐに有効になります。 追加の登録を作成する代わりに、学習者をキャンセル待ちリストに追加したり、承認状態にしたりするリクエストが拒否されます。 期限、登録ウィンドウ、キャパシティなどのインスタンスルールでも、リクエストを拒否することができます。

`allowMultiEnrollment`はコースにのみ適用され、他のLO種類では無視されます。 学習者パラメーターは、学習者の役割のSwagger API参照に一覧表示されていませんが、`POST /enrollments`は受け入れます。 アプリケーションで追加の登録を作成できない場合は、学習者の操作で`allowMultiEnrollment=false`を送信します。これにより、別のインスタンスに既にプライマリ登録を持つ学習者に対して、要求が拒否されます。

### 状況に応じた結果

この表は、1つのインスタンス(`loInstanceId`)に対するコース登録リクエストを示しています。 学習者と管理者の操作は同じルールに従います。デフォルト値`allowMultiEnrollment`のみが異なります。

| コースへの学習者の登録 | `allowMultiEnrollment` | 結果 |
| --- | --- | --- |
| なし | 任意 | 登録は、通常のインスタンスルールに従ってプライマリ登録として作成されます。 |
| リクエストされたインスタンスの登録（プライマリまたは追加、任意の状態） | 任意 | その既存の登録に対する成功レスポンス。 何も作成されず、切り替えられたり、リセットされたりしません。 `state`と`loInstance`を読み取ります。 |
| 別のインスタンスでアクティブなプライマリ登録が行われ、コースで複数登録が可能に | `true` | 追加の登録がすぐにアクティブになる場合は、要求されたインスタンスに追加の登録が作成されます。 |
| 別のインスタンスにプライマリ登録を行い、コースで複数登録を許可している場合 | `false` | HTTP 400、`Creation failed. Check inputs.`、`errorId` `ERROR_LEARNER_ALREADY_ENROLLED`。 |
| 別のインスタンスのプライマリ登録で、コースが複数登録を許可しない。 | 任意 | HTTP 400、`Creation failed. Check inputs.`、`errorId` `ERROR_CRS_DOESNT_SUPPORT_ME`。 |
| アクティブではない別のインスタンスへのプライマリ登録で、コースで複数登録が可能 | `true` | HTTP 400、`Creation failed. Check inputs.`、`errorId` `ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE`。 |

**学習者の例** 学習者は既にプライマリ登録`course:77341_88001_48213`を保持しています。 両方のIDをアカウントの値に置き換えます。

```http
POST https://learningmanager.adobe.com/primeapi/v2/enrollments?loId=course:77341&loInstanceId=course:77341_88002&allowMultiEnrollment=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341_88002_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "dateEnrolled": "2026-10-15T10:30:00.000Z",
      "progressPercent": 0
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88002",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

応答の形は登録と同じです。 別のインスタンスの新しいIDは、追加の登録が作成されたことを示します。 既に保持しているIDは、そのインスタンスの既存の登録がリクエストによって返されたことを意味します。

**管理者の例** 応答の形は同じです。 追加の登録を作成するには、管理者操作に`allowMultiEnrollment=true`が必要です。

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?loId=course:77341&loInstanceId=course:77341_88002&allowMultiEnrollment=true
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### 複数登録エラー

これらの作成エラーは、HTTP 400とタイトル`Creation failed. Check inputs.`を使用しています。 作成エラーごとにタイトルが同じであるため、`errorId`と`source.info`で一致します。

| 条件 | `errorId` | `source.info` | 原因と対処法 |
| --- | --- | --- | --- |
| コースで複数登録が許可されていません | `ERROR_CRS_DOESNT_SUPPORT_ME` | `Course doesn't support Multi enrollments` | 学習者が別のインスタンスにプライマリ登録を持っており、コースで許可されている登録は1つのみです。 このチェックは`allowMultiEnrollment`が読み取られる前に実行されるので、`true`は役に立ちません。 `PATCH /enrollments`を使用してインスタンスを切り替えるか、作成者または管理者にコースで複数登録を許可するかどうかを問い合わせます。 |
| 要求は追加登録からオプトアウトしました | `ERROR_LEARNER_ALREADY_ENROLLED` | `Learner is already enrolled into this instance` | コースでは複数登録が可能ですが、`allowMultiEnrollment`は`false`でした。 パラメーターを省略すると、管理者操作で`false`が使用されます。 追加の登録を行う場合は、`allowMultiEnrollment=true`を送信してください。 `errorId`を使用してこのケースを認識します。既存の登録は別のインスタンスにありますが、メッセージテキスト名は「このインスタンス」です。 |
| プライマリ登録がアクティブではありません | `ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE` | `Learner is already enrolled into another instance` | コースでは複数登録が可能で、リクエストが送信されましたが、メイン登録は待機中、承認待ち、その他の理由でアクティブではありません。 管理者がプライマリ登録の状態を確認します。 |
| 追加の登録がすぐにアクティブにならないか、別の登録ルールが失敗しました | 未返信 | `Given (Course, Learning Path OR Certification) is not available for enrollment.` | 例えば、要求されたインスタンスには承認またはキャンセル待ちの場所が必要です。 管理者または作成者がインスタンスの登録タイプ、容量、期限を確認します。 |

登録期間が終了したり、期限を超過したりするなどの他の登録ルールでは、独自の`errorId`および`source.info`と同じタイトルを使用します。

```json
{
  "title": "Creation failed. Check inputs.",
  "errorId": "ERROR_CRS_DOESNT_SUPPORT_ME",
  "source": {
    "info": "Course doesn't support Multi enrollments"
  }
}
```

### 追加登録の読み取り

| 操作 | プライマリ登録 | 追加登録 |
| --- | --- | --- |
| 学習者`GET /enrollments` | 返却済み | `includeMultiInstanceEnrollments=true`と`filter.loTypes`に`course`が含まれている場合にのみ返されます。 `ids`が指定されている場合、このパラメーターは無効です。 |
| 学習者`GET /enrollments/{id}` | 返されるID | 独自のIDで返される |
| 学習目標（学習者）に対する`enrollment`関係 | ポイント先 | 非搭載 |
| 管理者`GET /users/{id}/enrollments` | 返却済み | 未返信 |
| 管理者`GET /users/{id}/enrollments/{enrollmentId}` | 返されるID | 独自のIDで返される |

### 切り替え、登録解除、その他の操作

**インスタンス(`PATCH /enrollments`)を切り替えます。** 切り替えにより、学習者の&#x200B;**プライマリ**&#x200B;登録が移動します。 APIは`enrollmentId`のインスタンスを使用して、ターゲットが同じインスタンスであるリクエストを拒否し、そのコースの学習者のプライマリ登録を切り替えるようLearning Managerに依頼します。 `enrollmentId`のインスタンスは、どの登録を移動するかを選択しないため、追加の登録のIDを送信すると、追加の登録ではなくプライマリ登録が切り替わります。 プライマリ登録のIDをソースとして使用します。 API参照には、追加の登録を別のインスタンスに移動する操作はありません。

**登録解除（`DELETE /enrollments/{id}`と`DELETE /users/{id}/enrollments/{enrollmentId}`）。** 登録IDのインスタンスによって、削除する登録が選択されます。

- 追加の登録を削除すると、その登録のみが削除されます。 プライマリ登録とその他の追加登録は保持されます。
- 学習者が追加登録を行っている間に主要登録を削除しても、主要登録なしではコースを終了できません。1つ追加の登録が行われます。 プライマリ登録を削除した後、学習者の登録を`includeMultiInstanceEnrollments=true`にリストし、保存したプライマリIDと追加IDを置き換えます。
- 通常の登録解除ルールは、トレーニングの学習者の登録解除設定やインスタンスの登録解除期限など、削除した登録に適用されます。

**xAPI.** 学習者がコースに複数の登録を持っている場合、Learning Managerでモジュールの結果を目的のインスタンスに適用できるように、各xAPIステートメントと一緒に`courseInstanceId`拡張機能を送信します。 xAPI開発者ガイドでは、インスタンスの選択方法について説明しています。

### 推奨されるアプローチ

1. `GET /learningObjects/{id}?include=instances`でコースを読んでください。 `multienrollmentEnabled`が`true`であることを確認し、学習者が登録していないインスタンスを選択してください。
2. `filter.loTypes=course&includeMultiInstanceEnrollments=true`を使用して学習者の登録を一覧表示します。 プライマリ登録がアクティブで、選択したインスタンスが返された`loInstance`でないことを確認してください。
3. 登録リクエストを送信します。 既定に依存しない：両方の操作に明示的に`allowMultiEnrollment`を設定します。
4. 返された登録IDとそのインスタンスを格納します。 新しいIDとして扱う前に、既に保持しているIDと比較してください。
5. 各登録を独自のIDで読み取り、`state`と`loInstance`を確認してください。
6. プライマリ登録の切り替えまたは登録解除の後、登録を再度リストし、保存されているすべてのIDを更新します。

## エラーのトラブルシューティング

実際の応答フィールドとともにHTTPステータスを使用します。 1つのエラーエンベロープを想定したり、すべてのHTTP 200を完全な成功リソースとして扱ったりしないでください。 このガイドの診断名は、エラーカテゴリを識別します。診断名は、すべての名前が`code`プロパティに表示される見込みではありません。

### 回答を読む

エラーには、オプションの`code`、`errorId`、または`errors`を含むトップレベルの`title`と`source.info`を含めることができます。 リソースの応答の中には、代わりにメタデータの警告/エラーが含まれているものがあります。 ゲートウェイ応答またはトランスポート応答は、空または非JSONにできます。 不足しているフィールドがエラーを意味しないと仮定することなく、診断のためにステータスと不要な応答を保持します。

**欠落オブジェクトの短縮例； HTTPステータス400:**

```json
{
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {
    "info": "course:77341"
  }
}
```

**ページ制限の短縮の例； HTTPステータス400:**

```json
{
  "title": "Page limit exceeded",
  "source": {
    "info": "10"
  }
}
```

これらの例では、リクエスト固有の診断を意図的に省略しています。 アクセストークン、署名されたURL、個人レコード、内部診断の詳細をエラーから共有しないでください。

<a id="error-access"></a>

### アクセスとトークン

**対象：** HTTP 401、`UNAUTHORIZED_ACCESS`およびアクセス許可エラー。返された403に対しては、同じアクセス許可の調査に従ってください。

1. **開発者：**&#x200B;は、地域ホストと正しい形式の`Authorization: Bearer <access-token>`ヘッダーを確認します。 目的のアプリケーション/アカウント/ユーザーに有効なトークンを使用します。 トークンをサポートメッセージに貼り付けないでください。
2. **開発者：**&#x200B;は、正確なメソッド/パスとその学習者/管理者テーブルを比較します。 管理者トークンはすべての学習者エンドポイントで受け入れられるわけではなく、ロールセレクターによってトークンの権限が変更されることはありません。
3. **統合管理者：** **アプリケーション**&#x200B;を開き、登録されたアプリケーションの学習者/管理者の読み取り/書き込み権限と承認されたアカウントコンテキストを確認し、サポートされている承認フローを使用して必要なアクセス権を取得します。
4. **管理者：**&#x200B;トークンは有効ですが、アプリケーションが間違ったコンテキストで使用されている場合は、目的のターゲットアカウント/ユーザーを確認してください。
5. **作成者：**&#x200B;コンテンツ編集では、期限切れのトークン、ベアラーヘッダーの欠落、不正な付与、または間違ったトークンIDを修復できません。 正しい認証を最初に行い、認証が成功した後にのみコンテンツ・アクセスを調査します。

<a id="error-format"></a>

### 形式をリクエスト

**適用対象：** HTTP 400入力エラー； `BAD_REQUEST`、`MISSING_PARAM`、`UNEXPECTED_PARAM`、`PARAM_NOT_AS_EXPECTED`、`INCORRECT_FIELD_KEY`、`INCORRECT_FIELD_VALUE`、`FIELD_TYPE_INCORRECT`、`DATA_OBJECT_MISSING`、フィールドが見つからない、または予期しない診断、または無効な本文のタイトル。

1. **開発者：**&#x200B;メソッド/パス、必要な値、および本文の形状をエンドポイントのサンプルと比較します。 GET/クエリ配列の値はコンマで区切られ、JSON本体の配列は実際の配列になります。 リテラルのドット付きクエリ本文キーはフラットに保ちます。
2. **開発者：**&#x200B;セクション6からIDを取得し、その種類/プレフィックス/ケースを保持し、各パス/クエリ値をエンコードします。 LO、インスタンス、登録、モジュール、コンテンツリソース、または成績IDを交換しないでください。
3. JSON:API-styleの本文の&#x200B;**開発者：**&#x200B;は、`data.type`を正しくし、本文IDをパスIDと同じにしてください。 フラットな評価または`enroll`マップの場合、JSON:APIラッパーを追加しないでください。
4. **開発者：**&#x200B;は、リストにある許可された値と適切なJSON型を使用します。 送信URLや評価など、アクションに明示的な値が必要な場合は、nullまたは省略した値を使用しないでください。
5. **管理者/作成者：**&#x200B;正しくない形式のJSON、サポートされていないクエリ構文、または間違った数値範囲を修復するUI設定はありません。 カタログ、市区町村、タグ、作成者など、アカウントに存在する必要のある正しい形式の値がリクエストで使用されている場合にのみ、設定された値を確認するように依頼します。
6. 入力を訂正してから、もう一度実行してください。 同じ400要求を繰り返し送信しないでください。

<a id="error-include"></a>

### 含めるおよびページング

**適用対象：** `MODEL_PATH_DOESNT_EXIST` （モデルパスが存在しません）、`TOO_LONG_MODEL_PATH` （モデルパスが長すぎます）、`PAGE_LIMIT_OVER_MAX` （ページの制限を超えました）、アクセスできないパス`BAD_REQUEST`、無効な並べ替え/ページング診断。

1. **開発者：**&#x200B;操作を確認し、ロールの公開に含めてください。 最初にクリーンコールを実行し、次にモデルから1つの第1レベルの関係を作成します。
2. **開発者：**&#x200B;はリレーションシップ名のみを使用します。 `data`、`included`、`attributes`および属性名をインクルードパスから削除します。各ドットパスは7つのセグメント内に保持します。
3. **開発者：**&#x200B;は、拡張リストと競合セッションページングにページサイズ10を使用します。 100レコードのno-includeリストでは、includeまたは100の明示的なIDを持つ100は許可されません。
4. **開発者：**&#x200B;は、LOリスト/クエリではなく、LOまたはインスタンスの詳細からモジュール/コンテンツのパスを要求します。 カーソルシーケンスを続行しながら、リクエストの本文、フィルター、並べ替えを変更せず、含めます。
5. **開発者：**&#x200B;は、ロールの公開された並べ替えトークンのみを使用します。 学習者のLOの期日/登録日でソートする場合は、必要な学習者状態のサブセットを指定します。 管理者`dueDate`を実際の順序として使用しないでください。
6. **管理者/作成者：**&#x200B;有効なパスに関連するデータがない場合にのみ、インスタンス/モジュール/バッジ/スキルの構成を確認してください。 UIを編集しても、パスのスペルミスやパスの深さ、またはページサイズの増加は修正されません。

### リソースの表示が見つからないか、ユーザーが一致しません

**適用対象：** `OBJECT_DOESNT_EXIST`、`USER_MISMATCH`、リソースが見つからないか使用できない、または必要なレコードを省略したリストが成功した場合。

1. **開発者：**&#x200B;は、同じアカウント/地域/役割でアイテムを再検出します。 セルフ操作の場合、ログインした学習者に返されるIDを使用します。 管理者パスの場合は、選択したターゲットユーザーのリストから登録を取得し、パス所有者の一貫性を維持します。
2. **開発者：**&#x200B;継続とフィルターを検査します。 コースのみの最初のページは、完全な学習履歴にはなりません。また、ダイレクトID検索は、無制限のクロスアカウント検索ではありません。
3. **管理者：**&#x200B;学習者アカウント/グループ、有効なカタログ、カタログコンテンツ/共有、および選択したインスタンスの割り当てを確認してください。
4. **作成者/管理者：**&#x200B;公開/ライフサイクル、廃止/置き換えられたインスタンス、および意図された親/子関係を確認してください。
5. 学習者の非表示または欠落からグローバル削除を推測しないでください。 欠損オブジェクトや非表示オブジェクトは、HTTP 400を使用することが多く、一部のワークフローは空のデータまたは一部のデータを返します。 確認済みの空のリレーションシップとは異なる未解決の結果を保持します。

### 登録の作成または更新

**適用対象：** `PAYLOAD_NOT_APPLICABLE`、`INVALID_PAYLOAD`、`CREATION_FAILED`、サポートされていない更新プログラム診断、コースごとの依存関係エラー、または特定の登録ポリシーのエラー。

1. **開発者：**&#x200B;学習者の問い合わせのみの登録、柔軟なプログラム`enroll`マップ、コースの切り替え、校正提出、管理者のアクセス日のPATCHなど、正しいパスと本文ファミリーを選択してください。
2. **開発者：**&#x200B;は、現在の登録と返されたコースごとの`errors`を検査してから、別の書き込みを行います。 返された既存のコース登録は、新しい割り当ての証明ではありません。
3. **管理者：**&#x200B;登録タイプ、承認/待機状態、学習者オーディエンス、シート、期限、および選択したインスタンスを検査します。
4. **作成者/管理者：**&#x200B;出版物、前提条件、柔軟なプログラムカリキュラム/マッピング、コースのインスタンス切り替え設定、および適応構成を必要に応じて確認してください。
5. 報告されたHTTP 424フレキシブルプログラムの障害については、影響を受ける各コースとプログラム登録を調整してください。 全か無かの振る舞いを仮定したり、すべての割り当てを盲目的に繰り返したりしないでください。
6. **開発者：**&#x200B;修正後、結果の登録ID、状態、およびLO/インスタンスリンケージを読み取ります。 応答全体を書き込み可能なペイロードとして使用しないでください。

### 複数登録

**適用対象：** `CREATION_FAILED` `errorId` `ERROR_CRS_DOESNT_SUPPORT_ME`、`ERROR_LEARNER_ALREADY_ENROLLED`または`ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE`。予期しない登録を返す登録要求。既定のリストにない追加の登録です。

1. **開発者：**&#x200B;は、最初に`errorId`と`source.info`を読み取りました。 タイトルは、すべての作成失敗で同じです。 サポート案件は[複数登録エラー](#multi-enrollment-errors)に記載されています。
2. **開発者：**&#x200B;コースに対する学習者の登録を`includeMultiInstanceEnrollments=true`と一覧表示し、返された各`loInstance`と要求されたインスタンスを比較します。 返されたIDが既に保持されている場合、そのインスタンスに学習者が既に登録されており、新しい登録は作成されていないことを意味します。
3. **管理者/作成者：**&#x200B;コースの&#x200B;**複数登録**&#x200B;設定とアカウント設定、および学習者のプライマリ登録の状態を確認してください。 承認待ちまたは承認待ちのプライマリ登録は、追加の登録をブロックします。
4. **開発者：**&#x200B;は、追加の登録が目的のビジネス結果でない限り、別の`allowMultiEnrollment`値で再試行しないでください。 `PATCH /enrollments`は、プライマリ登録を移動する場合にのみ使用します。
5. `GET /enrollments`に追加の登録がない場合は、`includeMultiInstanceEnrollments=true` （`course`を含む`filter.loTypes`）を追加するか、独自の登録IDで読み取ります。 管理者リストでは、追加の登録は返されません。

### 登録解除

**適用対象：** `DELETION_FAILED`、登録解除ポリシーや期限のエラー、間違った所有者、管理者の作業計画書の制限。

1. **開発者：**&#x200B;対象の学習者/DELETEを確認し、登録する前に、その学習者の実際のステータスと選択したインスタンスを読み取ります。
2. **管理者/作成者：**&#x200B;学習者の登録解除権限とインスタンスの期限を確認します。 学習者の完了/期限切れ/拒否/期限切れ間近のトレーニング状態は、通常のセルフ登録解除候補ではありません。
3. **管理者：**&#x200B;は、学習者の削除が拒否された場合に、承認され、サポートされている管理者の削除ワークフローのみを使用します。 管理者の作業計画書の登録解除がこのファミリによって拒否されました。
4. **開発者：**&#x200B;タイムアウト後、DELETEを繰り返す前に対象を読み取り/一覧表示してください。 空のボディが成功するのは正常です。空のボディをfailed-JSONエラーに変換しないでください。

### フィードバックと評価

1. **開発者：**&#x200B;は、L1フィードバックを星評価と区別します。 フィードバックには、現在のフォームの質問とスコアが使用されます。評価には、1 ～ 5のフラットな整数`rating`が使用されます。
2. **開発者：**&#x200B;は、学習者が登録を所有していることを確認します。 L1提出には、該当する完了/パス状態が必要です。評価は、このAPIによってのみ完了した学習に限定されるものではありません。
3. **管理者：** L1エラーの場合は、**フィードバックフォーム/学習者フィードバック**&#x200B;または既存の&#x200B;**設定/フィードバック** UIで、正確なインスタンスに割り当てられたフォーム、有効な状態、および適用されるプログラム/コース設定を確認してください。
4. **管理者：**&#x200B;さんが評価プレゼンテーションを行うには、L1フィードバックの構成ではなく、星評価の設定を確認してください。
5. **開発者：**&#x200B;現在のフォームを取得し、実際の質問ID/型を使用します。 設定されたフォームを回避するための必須フラグは編集しないでください。 フィードバックが既に保存されている可能性がある場合は、繰り返す前にレコードを確認してください。
6. 正しくない形式のJSON/型をローカルで修正します。 「作成者UIなし」編集では、分数評価、誤った本文ラッパー、または無効なベアラートークンが修正されます。

### アクティビティまたは資格認定

1. **開発者：**&#x200B;アクションを確認してください：アクティビティはモジュール`submissionUrl`を使用し、外部の資格認定は登録`url`を使用します。 どちらも、バイトをアップロードするのではなく、ファイル参照をリンクします。
2. **開発者：**&#x200B;は、サポートされている検出チェーンを介してモジュールIDまたは登録IDを取得し、サポートされているアップロードワークフローのURLを使用します。 ボディIDとパスIDを一致させます。
3. **作成者：**&#x200B;アクティビティについては、送信可能なモジュール/セッションの構成と開始時刻を確認してください。 **管理者**&#x200B;は、学習者が選択したインスタンスの登録を確認します。
4. **管理者：**&#x200B;証明については、社外の資格認定発行者、学習者の登録、現在の証明/レビューの状態、完了日のポリシーを確認してください。 別のURLを送信するだけで、提出された証明を置き換えないでください。
5. **開発者：**&#x200B;は、サポートされている校正用拡張機能と、指定された日付を使用します。 証明URLが見つからない場合、データが変更されず、エコーされたURLは承認の証明になりません。 もう一度レコードを読み込んでください。

### アダプティブ完了の更新

1. **開発者：**&#x200B;コースまたは学習プログラムの種類、返されたLO/インスタンスのペア、および現在の学習者の登録を確認してください。 この突然変異は意図的に使用してください。
2. **管理者/作成者：**&#x200B;適応コンテンツおよび適用可能な必須学習構成を確認してください。通常のコンテンツで代用することはできません。
3. `ERROR_NOT_ENROLLED`に対して、実際の割り当てを確認します。 `ERROR_NOT_COMPLETED`について、現在の完了した状態を確認します。 `ERROR_NOT_ELIGIBLE_FOR_ROLLBACK`の場合、再試行を停止し、該当する完了要件を管理者/作成者と確認してください。
4. **開発者：**&#x200B;は、`code`のアップストリーム名を予期せずに、パブリック応答の`errorId`、タイトル、および情報を読み取りました。 これらのパブリック障害カテゴリはHTTP 400を使用します。
5. 成功した後、登録/進捗状況を再度読み取り、学習者ビューを更新します。 200 emptyを新しい完了済み賞または無害な既読として扱わないでください。

### キャンセル待ちまたは能力の結果

1. **開発者：**&#x200B;は、キャンセル待ちの数値の位置を集計カウントまたは引当と区別します。 HTTP 200を使用している場合でも、`-1`は検索の結果が不確定または失敗になる可能性があります。
2. **開発者：**&#x200B;現在の学習者の登録と選択したインスタンスを正確に確認してください。
3. **管理者：**&#x200B;コース&#x200B;**キャンセル待ち**&#x200B;と&#x200B;**学習者**&#x200B;のビュー、学習者のキャンセル待ち状態、インスタンスのキャンセル待ち/キャンセル待ち設定を確認します。
4. 使用不可の位置/容量データを、ゼロまたは競合なしと区別して保持します。 登録を決定する前に再読み込みします。読み込みによって場所が予約されることはありません。

### スロットリングと一時的なエラー

1. **開発者：**&#x200B;はHTTPの状態を読み取り、指定された場合は`Retry-After`を読み取ります。 エンドポイントのパブリッシュされた単位のペース。500 rphは1分ではなく1時間です。
2. 同時実行性、バインドされた読み取り再試行を減らし、ジッターに伴う遅延の増加を使用します。 失敗した読み取りを成功した空のリストに変形しないでください。
3. タイムアウトまたは一時的なエラーが発生した後に変更を再試行する前に、変更がすでに発生しているかどうかを確認してください。
4. **統合管理者：**&#x200B;アプリケーションと操作アクセスの要件を確認してください。 **管理者**&#x200B;は、問題がアカウント固有のものである場合、アカウントのコンテキストを確認します。作成者のコンテンツ編集は、調整のための手段ではありません。
5. 正しい形式のリクエストが引き続き失敗する場合は、Adobeサポートに連絡して、不要なメソッド/パス、ステータス、関連ID、エラー情報を提供してください。 トークン、署名済みURL、個人応答レコードは含めないでください。

## 重要な使用上の注意

### 推奨される統合の選択肢

- **ページサイズ10から開始します。** 必要に応じて、サポートされている含めないリストのみを上げます。IDバッチ制限とプレビューの個別の例外を区別したままにします。
- **一度見つける、意図的に拡張する。** リストビューにはリストデータを使用し、モジュール、コンテンツ、スキル関係には選択したLO詳細を使用します。 適切なリスト/インクルードが必要なデータを提供する場合は、リスト・カード1枚につき1つの詳細要求を回避してください。
- **入力された識別子レジストリを保持します。** アカウント/地域、リソースの種類、返されたIDを一緒に格納します。 登録のインスタンスをLOデフォルトインスタンスで置き換えることはできません。また、コンテンツリソースIDはモジュールIDではありません。
- **学習者と管理者のワークフローを分離します。** 管理者トークンの下で任意のユーザーIDを転送しないでください。また、管理者を学習者の可視性テストとして扱わないでください。
- **最小限の書き込みボディを使用してください。** 完全なリソースモデルではなく、エンドポイントの要求サンプルをコピーします。 書き込み可能なフィールドは、応答モデルが同じ場合でも、アクションによって異なります。
- **更新された登録IDを保持します。** コースを切り替えると、新しいターゲット登録IDが返される場合があります。 後で評価、フィードバック、および詳細をリクエストする場合に使用します。
- **プライマリ登録と追加登録を分離します。** すべての登録IDとそのインスタンスを格納します。 切り替えによってプライマリ登録が移動し、プライマリ登録の登録を解除すると、さらにプライマリ登録が昇格する場合があります。 いずれかのアクションを実行した後、登録を再度表示します。 [複数登録](#multi-enrollment)を参照してください。
- **変更内容を読み取り戻します。** 空の200/201/204応答は有効な成功形式です。存在しない本文を解析したり、新しい割り当てを想定したりするのではなく、サポートされているフォローアップを通じて状態を確認します。
- **エラーと空の結果を区別します。** 誤ったメンバーシップ値、空の推奨リスト、省略されたプレビューレコード、未解決のインクルードおよび失敗した要求の意味は異なります。
- **実際の構成を尊重します。** 可視性、登録資格、前提条件、シート、有料アクセス、セッションのタイミング、提出権限および完了は、個別の決定です。
- **適応完了更新を突然変異として扱います。** 完了/進行状況を変更できます。 単に画面を更新するためだけにポーリング・スケジュールで実行しないでください。
- **同期に新しいスキャンを使用します。** 返されたカーソルは永続的なチェックポイントではありません。 タイプ/IDによる重複除外、スキャン内の要求コンテキストの維持、次の実行のための新しいシーケンスの開始
- **個人データとURLの最小化** 関連する学習者/バッジ/送信レコードは機密性が高い場合があり、起動/ダウンロードURLに認証が含まれる場合があります。 トークンと管理アクセスを、アプリケーションの適切な信頼側に維持します。

### 一般的なフィールドを慎重に解釈する

| フィールドまたはリレーションシップ | 正しい解釈 |
| --- | --- |
| localizedMetadata[].name | ローカライズされたLO名。ルート名の属性または保証された第1言語の一致ではありません。 |
| enrollment | LOでの学習者のプライマリ登録（すべての複数登録や管理者名簿ではない） |
| インスタンス | 使用可能な関連インスタンスID。現在の学習者の登録が確認されていません |
| isBookmarked | 個人のLOブックマークの状態が返されました。登録やプレイヤーのトピックブックマークではありません。 |
| lastAccessDate | 管理者PATCHのコースコンテンツアクセス終了日（最後のアクティビティではない） |
| hasPassedおよびcompleted/dateCompleted | 個別の合格/完了フィールド。実際のリソースと設定された条件を検査します。 |
| の評価 | L1スコアではなく、モデルに応じた個々の登録評価またはLO評価構造 |
| URL | 一般的なコース開始フィールドではなく、登録に関する外部資格認定の証明参照 |
| submissionUrl | アクティビティモジュール送信参照。承認またはアップロードされたバイト数ではありません。 |
| バッジとlearnerBadge | 設定済みの定義と獲得したuserBadgeレコード |
| カタログ | LO属性。含めるカタログという名前の関係ではありません。 |
| prequisiteConstraints | 正確な公開スペルチェック。APIキーの名前を自動的に変更しないでください。 |

### 変更とは別に確認を保持

送信する前に、目的のアクションとターゲットを保存します。 その後、承認されたGET/リストを使用して、リソースの実際のステータスを読み取ります。 これは、書き込みが既存の登録、空の本文、エコーされた送信値、またはコースごとの結果を返す場合に特に重要です。 確認メカニズムにブラインド書き込みを再試行しないでください。

## 共通ワークフローの作成

### 学習者の発見と詳細ページ

1. エクスペリエンスがカタログ対象の場合は、`GET /catalogs`から学習者が確認できるカタログIDを取得します。
2. `GET /learningObjects`または読み取り専用POSTクエリを使用して、意図的なLOの種類、フィルター、ページサイズ、および並べ替えを行います。
3. `data[].attributes.localizedMetadata`から表示フィールドを読み取ります。 各パブリックLO IDとその`loType`を保持します。
4. `GET /learningObjects/{id}`を使用して選択したLOを開きます。最初にインクルードを行わずに、次に`instances`と`skills.skillLevel.skill`を追加し、その他の必要なリレーションシップを追加します。
5. モジュールまたはコンテンツの場合、LO詳細`instances.loResources.resources`またはインスタンス詳細`loResources.resources`を使用します。 タイプとIDを使用してすべてのリンケージを解決します。
6. 登録/容量/有料アクセスは、検出の結果ではなく、個別の決定として表示します。

### 学習プログラムと構成要素インスタンス

1. `filter.loTypes=learningProgram`でプログラムを検索します。必要な場合は、強化されたプログラムを意図的に含めてください。
2. プログラムの`subLOs`とインスタンスのリレーションシップを読み取ります。 返された実際のコースIDと、各コースで想定されるデフォルトのインスタンスではなく、適用可能な`subLoInstances`のマッピングを使用します。
3. セッションの選択肢を提示する前に、選択したコース/インスタンスを読みます。
4. 柔軟なプログラムを選択する場合は、フラットな`enroll`マップと実際に選択したコースインスタンスIDを使用して、学習者の登録/更新フローを実行します。
5. 書き込み後、プログラムと影響を受けるコースの登録、およびコースごとの結果を確認します。 選択に失敗した場合は、管理者/作成者でカリキュラム/マッピングを確認します。

### セルフ登録と進捗状況

1. 現在の学習者のLOとインスタンスを確認し、正しいLOタイプの既存の登録を読みます。
2. 設定された登録タイプ、インスタンスのタイミング/キャパシティ、前提条件、および該当する有料/アダプティブアクセスを確認します。
3. `loId`および`loInstanceId`を使用したPOSTの学習者登録。通常のコース/資格認定/作業計画書の登録には本体がありません。
4. 返された登録IDを保存し、その状態を確認します。 キャンセル待ちまたは承認は、即時のアクティブ登録ではありません。
5. モジュールの結果が必要な場合に`include=loInstance,loResourceGrades.loResource`の登録を取得します。
6. 進捗状況を、返されたモジュール/リソースコンテキストと一致させます。設定済みのバッジやブックマークから派生させないでください。

### コースインスタンスの切り替え

1. 現在の学習者コース登録と利用可能なコースインスタンスを読み取ります。
2. 作成者/管理者でインスタンスの切り替え設定を確認し、同じコースの廃止されていない別のインスタンスを選択します。
3. コースからターゲットインスタンスへのマッピングを1つだけ使用して、PATCH `/enrollments?enrollmentId=...`を作成しました。
4. 返されたターゲット登録IDを保存し、もう一度読み取って、インスタンスのリンクと進行状況を確認します。
5. 登録を削除して再作成することで、切り替えをシミュレートしないでください。

### コースの2つ目のインスタンスへの学習者の登録

1. `GET /learningObjects/{id}?include=instances`でコースを読んでください。 `multienrollmentEnabled`が`true`であることを確認し、学習者が登録していないインスタンスを選択してください。
2. `filter.loTypes=course&includeMultiInstanceEnrollments=true`を使用して学習者の登録を一覧表示します。 プライマリ登録がアクティブで、選択したインスタンスが返された`loInstance`でないことを確認してください。
3. `allowMultiEnrollment`が明示的に設定された登録要求を送信します：学習者`POST /enrollments`または管理者`POST /users/{id}/enrollments`は`allowMultiEnrollment=true`です。
4. 返された登録IDとそのインスタンスを格納します。 返されたIDが既に保持されている場合、その学習者はインスタンスに既に登録されています。
5. プライマリ登録と追加登録を独自のIDで読み取り、各`loInstance`を確認します。
6. `PATCH /enrollments`は、プライマリ登録を移動する場合にのみ使用します。 プライマリ登録の切り替えまたは登録解除の後、登録を再度リストし、保存されているIDを更新します。

### アクティビティまたは外部の証明を送信

1. アクションの対象がモジュールか社外の資格認定の登録かを決定します。
2. LO/インスタンスの詳細からモジュールIDを取得するか、学習者の登録検出から社外の資格認定の登録IDを取得します。
3. サポートされているアップロードワークフローを完了し、返されたファイル参照を使用します。
4. 正しいリソースの種類と一致する本文/パスIDを維持して、`submissionUrl`のアクティビティまたは`url`の校正登録をPATCHします。
5. ターゲットをもう一度読み取ります。 提出は承認、合格ステータス、または資格認定の完了ではありません。
6. 作成者はアクティビティ/セッション設定を確認します。管理者は学習者の割り当てまたは資格認定/証明レビューポリシーを確認します。 間違った形式のJSONまたはトークンエラーを修復するUI変更はありません。

### フィードバックとA評価を収集

1. 現在の学習者の登録を読み、正しいコースまたはプログラムインスタンスを特定します。
2. 該当する完了/パスの状態とフィードバックが利用可能であることを確認した後、そのインスタンスのL1フォームを取得します。
3. 返された質問ID/タイプおよびサポートされている設定から回答を構築します。フィードバックJSONを登録フィードバックエンドポイントに送信します。
4. リソースを要求せずに空の204を処理します。 管理者のフィードバックビュー/レポートを使用して、必要に応じて保存されている回答を確認します。
5. 星評価を個別に扱う：有効なコース/プログラムの登録では、整数評価を1から5に変えることができます。 個々の評価とLO集計情報を個別に読み取ります。

### 管理者の登録管理

1. 管理者の読み取りにより、許可されたターゲットユーザー、LO、および目的のインスタンスを検出します。
2. 別のLOを割り当てる前に、ユーザーの登録を慎重にLOの種類と継続をリストします。
3. クエリのみの割り当てに、JSON本体を持たない、明示的なコースの複数登録の選択をPOSTします。
4. 同じターゲットユーザーで返された登録を読み取り、状態とインスタンスを確認します。
5. 承認された場合は、コースのアクセス終了日の`lastAccessDate`のみをPATCHします。任意の進捗状況フィールドや状態フィールドは含めません。
6. 承認済みの削除の場合、サポートされているコース/プログラム/資格認定の登録をDELETEし、読み取り/管理者学習者ビューで結果を確認します。 管理者の作業計画書のターゲットを送信しないでください。

### アダプティブ完了の対象を更新

1. 学習者のLO/インスタンスと登録読み取りを使用して、目的のアダプティブコンテンツと完了した登録を特定します。
2. 該当する構成を管理者/作成者と確認します。 実施要件はアクションによってチェックされます。完了しただけでは成功の保証にはなりません。
3. 学習者に進捗状況の変更操作を確認してもらい、本文のないPOST `refreshCompletion`を確認します。
4. 必要に応じて、影響を受ける関連学習を含め、200件の空の登録/進捗状況を処理します。
5. この操作は、読み取り更新、汎用完了コマンド、または適格性拒否後の自動再試行ループとして実行しないでください。

### 定期承認インベントリ

1. 意図したロールと明示的なLOの種類を使用して、各実行に対して新しいLOリストシーケンスを開始します。
2. フィルター、並べ替え、ページサイズを維持し、そのシーケンス内で変更せずに含めます。 POSTクエリの場合、各ページの本文を保持します。
3. 続行に従い、カーソル繰り返しループを拒否し、アカウント/タイプ/IDによってレコードを調整します。
4. 失敗したページ、空の成功したページ、省略/不可視のリソースを区別して維持します。 自動的にエラーを削除に変換しないでください。
5. エンドカーソルを永続的な次回実行チェックポイントとして保存したり、作成日フィルターによって完全な変更/削除フィードが提供されることを要求したりしないでください。

## 起動の準備

実稼働学習データを接続する前に、これらのチェックを独自のテストアカウントと設定で使用します。 学習者コンテキストと管理者コンテキストを別々にテストします。

| Check | 所有者 | 予想される準備または確認 |
| --- | --- | --- |
| 地域と最小権限 | 統合管理者/開発者 | 登録されたアプリケーション、正しいOAuth認可、割り当てられた地域ホスト。クライアントから見えるログに機密は含まれない |
| 対象ユーザーとコンテンツ | 管理者/作成者 | 公開されたコンテンツ、有効/共有カタログ、正しい学習者グループ、意図するインスタンス |
| 識別子処理 | 開発者 | IDは検出テーブルから取得されます。本文/パスIDは一致します。ソースとターゲットのインスタンス/登録IDは異なったままです。 |
| デフォルトのフィルター | 開発者 | コースのみのデフォルトおよび目的のLO種類/拡張プログラムオプションを明示的にテストします |
| ページネーション | 開発者 | 変更されていないリクエストコンテキストで複数のページを完了します。POST本体を保持します。繰り返されたカーソルを停止します。後でスキャンを再実行します。 |
| 制限と内容 | 開発者 | 開始ページ10。有効な最初のインクルードまたはより深いインクルードをテストします。サイレントフォールバックなしでオーバーサイズのバッチ/パスを処理します。 |
| 学習者/管理者の違い | 開発者/統合管理者 | サポートされていない役割パスは使用されません。管理者の対応は、学習者のアクセスや個人の登録を意味しません |
| 登録の結果 | 管理者/開発者 | 既存、登録済み、待機/承認、選択インスタンスの結果は、実際に返された状態で処理されます |
| インスタンス切り替え | 作成者/管理者/開発者 | サポートされているコース構成、別の有効なターゲット、返されたターゲット登録IDは保持されています、進捗状況が確認されています |
| 複数登録 | 作成者/管理者/開発者 | コースおよびアカウントの複数登録設定、プライマリおよび追加の登録に対する個別のストアドID、2つの登録を保持する学習者のテスト済みの作成、切り替え、登録解除 |
| アクティビティ提出 | 作成者/管理者/開発者 | 正しいモジュール/セッション、自分の登録、送信権限、サポートされているアップロード済みファイル参照、フォローアップ読み取り |
| 外部校正 | 管理者/開発者 | 外部発行者、学習者の登録が正しい、レビューの状態/日付ポリシーが許可されている、承認を前提とせずにURLを証明して読み取る |
| フィードバックと評価 | 管理者/開発者 | 現在のインスタンスフォーム、フィードバックの完了/パス、正解のシェイプ、個別のフラットな星評価のリクエスト |
| 空の成功 | 開発者 | Bookmark201、feedback204、activity/refresh200および登録解除の空のボディにより、JSONパーサーエラーがトリガーされない |
| アダプティブ完了の更新 | 管理者/作成者/開発者 | 適応コンテンツと対象となる適任性ワークフロー、意図的な確認、変更された進行状況の読み返し |
| 診断と再試行 | 開発者 | HTTPステータスに加え、実際のエラーフィールド、メタデータ警告、スロットリング遅延、およびブラインド書き込みの再試行なし |
| プライバシー | 統合管理者/管理者/開発者 | 承認されたデータ収集/共有および衛生化トークン、署名済みURL、ユーザーレコード、提出およびフィードバック |

### 運用環境の変更前

1. コンテンツアクセスの日付や選択したターゲットインスタンスなど、学習者、トレーニング、インスタンス、アクションを正確に特定します。
2. 該当するロールのGET/リストを使用して、業務承認と現在のレコードを確認します。
3. エンドポイントでサポートされている本文/クエリフィールドのみを1回だけ送信します。
4. 結果を読み返し、実際の結果の状態/IDを記録します。
5. 不正なリクエスト、適格性の拒否、または部分的な依存の結果を停止して調査します。失敗したリクエストを成功させるために、権限を広げたり、コンテンツの構成を変更したりしないでください。

## CSV に関する FAQ

**admin tokenは学習者操作ごとに呼び出せますか？**
掲示板で 管理者アクセスはスーパーセットではありません。 可用性テーブルを使用して、正確なメソッド/パスと正しいOAuth認可を確認します。 API参照ロールセレクターはトークンを変更しません。

**このファミリはコース定義を作成または編集しますか？**
一般的なLOオーサリングCRUDインターフェイスは提供されません。 `POST /learningObjects/query`は読み取りです。登録/送信/フィードバックの書き込みにはそれぞれ固有の目的があります。 コンテンツ設定に、サポートされているオーサリング/製品ワークフローを使用します。

**最初のリストに学習パスが表示されません。なぜですか？**
LOリストとクエリの既定値は`course`です。 `learningProgram`を明示的に要求し、拡張プログラムが必要な場合は`filter.ignoreEnhancedLP=false`を設定してください。 対象ユーザー/出版物のルールは引き続き適用されます。

**LO名はどこにありますか？**
目的のロケールの`attributes.localizedMetadata[].name`を読み取ります。 LO `attributes.name`フィールドがフラットではなく、ロケールの順序は、最初のエントリが学習者の言語と一致することを保証するものではありません。

**コースインスタンスモジュールまたは登録IDを取得する方法を教えてください。**
6節の識別子表を使用します。 `include=instances`のLO詳細はインスタンスを提供します。モジュールには`instances.loResources`を追加してください。 学習者または管理者の登録に、入力した登録IDがリストされます。 IDを分割したり、IDを構築したりしないでください。

**オブジェクト全体を返さない理由は含まれていますか？**
操作/ロールがincludeをサポートし、パスがリレーションシップを使用し、各リンケージがタイプとIDの両方によって一致していることを確認してください。 リンケージがないか、または未解決のインクルードデータが見つからない場合、オブジェクトが存在しないことが自動的に証明されません。 アカウントの表示と設定は引き続き適用されます。

**LOリストを使用して、すべてのモジュールを展開できますか？**
`loResources`パスの詳細/インスタンス要求を使用します。 リスト/クエリで制限されたモジュールパスに依存せずに、選択したLOから開始して`instances.loResources.resources`を展開します。

**真のメンバーシップまたは推奨の結果によって加入が保証されますか？**
掲示板で カタログのメンバーシップ、可視性、適格性、容量、前提条件、有料アクセス、および実際の登録は別になっています。 読み取りは、座席を予約したり、学習を完了しません。

**どのPATCHがインスタンスを切り替えますか？**
サポートされているコースや柔軟なプログラムのワークフローでは、フラットな`enroll`マップで`PATCH /enrollments?enrollmentId=...`を使用します。 `PATCH /enrollments/{id}`は外部の証明です。 管理者の登録PATCHで変更されるのは、コースコンテンツアクセス終了日のみです。

**同じコースの2番目のインスタンスに学習者を登録するにはどうすればよいですか？**
もう一方のインスタンスのIDを使用して、同じ登録リクエストを送信します。 コースとアカウントで複数登録を許可し、学習者のプライマリ登録がアクティブになっている必要があります。 学習者の操作では、デフォルトで追加の登録が作成されます。管理者の操作には`allowMultiEnrollment=true`が必要です。 [複数登録](#multi-enrollment)を参照してください。

**登録要求で登録が返されましたが、新しい登録が表示されませんでした。なぜですか？**
学習者がリクエストされたインスタンス（任意の状態のプライマリまたは追加）に既に登録している場合、APIはエラーではなく、その登録を返します。 返されたIDと`state`を、既に保持している登録と比較します。

**学習者が複数ある場合、切り替えを行う登録はどれですか？**
プライマリ登録。 `enrollmentId`のインスタンスは移動する登録を選択していません。また、このガイドの操作は追加の登録を移動しません。 [複数登録](#multi-enrollment)を参照してください。

**管理者PATCHのlastAccessDateの意味を教えてください。**
これはコンテンツアクセスの終了日であり、学習者の最後のアクティビティではありません。 サポートされているタイムスタンプバインドを使用して、フィールドを読み取り直します。 進捗状況、採点、または完了の状態は更新されません。

**フィードバックと評価は同じですか？**
掲示板で L1フィードバックでは、現在のフォームの質問/スコア、および該当する完了/合格チェックを使用し、204を空白で返します。 評価では、有効なコース/プログラムの登録に1から5までの平坦な整数を使用し、空のオブジェクトまたは付与されたポイントを返すことができます。

**ファイルURLをリンクすると、提出または証明が承認されますか？**
掲示板で アクティビティ/プルーフエンドポイントは、サポートされているファイル参照をリンクします。 レビュー/承認と完了は別個に行われます。 ターゲットを読み取り、該当する管理者/作成者ワークフローを使用します。エコーされたURLまたは200ステータスは承認の証拠ではありません。

**変更が成功した後、JSONが存在しないのはなぜですか？**
いくつかの操作は、意図的に空の成功本文を返します。 ブックマークは201、フィードバックは204、アクティビティの送信/更新は200を使用します。 JSONリソースを要求するのではなく、エンドポイントの確認読み取りに従います。

**キャンセル待ちのポジション–1とはどういう意味ですか？**
学習者の登録とキャンセル待ちが確認されるまで、結論が出ない/利用不可として扱います。 検証およびルックアップの失敗でも、HTTP 200で–1が生成されることがあります。 これは、信頼できる普遍的なキャンセル待ちでない結果ではありません。

**完了したコースを更新して、進捗状況を再計算できますか？**
掲示板で 完了の更新は、対象となる適応コースや学習プログラムの学習者の突然変異です。 登録、完了、適格性をチェックし、完了ステータスをロールバックできます。 これは無害なキャッシュされた読み込みではありません。

**インクリメンタル同期チェックポイントとしてカーソルを使用できますか？**
掲示板で 同じ要求シーケンスを続行する場合にのみ使用します。 後で実行するために新しいスキャンを開始します。安定したスナップショット、永続的なチェックポイント、または削除フィードとして扱わないでください。

**サンプルIDとURLを再利用できますか？**
掲示板で それらは架空のものです。 リストされているエンドポイントで実際のアカウントIDを確認し、サポートされているアップロードワークフローを関連する場所で完了して、変更を独自の承認済みレコードでテストします。

## その他のリソース

### API参照

- [米国Swagger APIリファレンス](https://learningmanager.adobe.com/docs/primeapi/v2/)
- [EU Swagger APIリファレンス](https://learningmanagereu.adobe.com/docs/primeapi/v2/)
- [APAC Swagger APIリファレンス](https://learningmanagerapac.adobe.com/docs/primeapi/v2/)
- [フランスのSwagger APIリファレンス](https://learningmanagerfr.adobe.com/docs/primeapi/v2/)
- [アプリケーションデベロッパーマニュアル](https://experienceleague.adobe.com/ja/docs/learning-manager/using/integration/developer-manual)

アカウントに割り当てられた地域ホストを使用して、承認およびAPI要求を行います。 参照で必要なロールを選択し、新しいワークフローを追加する前に、正確な操作、モデル、および許可された値を確認します。

### 製品の設定と学習者のエクスペリエンス

- [コースの作成、変更、公開](https://experienceleague.adobe.com/ja/docs/learning-manager/using/authors/courses)
- [コースインスタンスの作成、学習者の登録、フィードバックの設定](https://experienceleague.adobe.com/ja/docs/learning-manager/using/admin/courses)
- [資格認定の作成と管理](https://experienceleague.adobe.com/ja/docs/learning-manager/using/admin/certifications)
- [カタログと共有の管理](https://experienceleague.adobe.com/ja/docs/learning-manager/using/admin/catalogs)
- [学習者コース、インスタンスの切り替えと評価](https://experienceleague.adobe.com/ja/docs/learning-manager/using/learner/courses)
- [再利用可能なL1フィードバックフォームの設定](https://experienceleague.adobe.com/ja/docs/learning-manager/using/admin/l1-feedback-form)

これらの製品ページでは、UIの設定とサポートされているエクスペリエンスについて説明します。 メソッド、許可、書き込み可能なフィールド、要求パラメーターをAPI操作に追加することはありません。 これらのエクスペリエンスをアプリケーションに接続する場合は、このガイドのエンドポイントおよび役割固有の要求ルールを使用してください。
