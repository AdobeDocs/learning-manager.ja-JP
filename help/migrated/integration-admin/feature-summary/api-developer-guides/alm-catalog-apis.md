---
title: Adobe Learning Manager Catalog API – 開発者ガイド
description: 学習者が関連する学習を見つけたり、ALMカタログやコンテンツとアプリケーションを連携させたりできるようにします。
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: catalog
endpoint_count: 7
http_methods:
  - GET
  - POST
source-git-commit: 1d7ceca0f955199c48a1511f3cf96b0f8c34d916
workflow-type: tm+mt
source-wordcount: '17049'
ht-degree: 1%
---

# Adobe Learning ManagerカタログAPI

**地域の要求URL:**&#x200B;このガイドの要求例では、米国の地域を使用しています。 アカウントの地域を確認し、対応する地域のリクエストURLを使用します。 これらの例は米国の地域アカウントでテストされており、他の地域で個別にテストされたわけではありません。

**このガイドのすべての操作に適用される回答と制限**

* **エラーの形式。** APIエラー応答には、HTTPステータス、英語の`title`、および詳細を含む`source.info`メッセージが含まれます。 「オブジェクトが存在しません」というエラーの場合にのみ、`code`フィールドが返されます。 状態と`title`で一致します。
* **予期しないエラーです。** 予期しないサーバー側エラーが発生すると、タイトル`Generic Error. Check your input.`のHTTP 400が返されます
* **アクセストークンが拒否されました。** 無効、期限切れ、またはスコープが不十分なアクセストークンを持つ要求は、APIに到達する前に、HTTP 401およびタイトル`Execution Error`を持つ認証サービスによって拒否されます。
* **要求が多すぎます。** APIリファレンスに示されているリクエストレートは情報ラベルです。 強制レートはAdobe Learning Managerによって設定され、アカウント、アプリケーション、ユーザーによって異なる場合があります。 独自のレートを持たないオペレーションは、各ユーザーとHTTPメソッドに対して1つのリクエスト予算を共有できます。 制限を超える要求は、上記のエラー形式に従わないHTTP 429および本文`{"message":"429 Too many requests"}`で拒否されます。 応答には、`Retry-After` （待機する秒数）、`x-rate-limit` （設定された速度）、および`x-burst` （設定されたバースト）が含まれます。 `Retry-After`を待ってから、同時実行性を低くして、より低速で再試行してください。

**このガイドで使用されているエラー名です。** このガイドで大文字のエラー名を使用している場合は、応答で一致する`title`を探してください。 一部のエラーでは、英語のテキストがなく、大文字の名前そのものをタイトルとして返します（例： `FORBIDDEN`）。

| このガイドで使用されている名前 | 応答の`title` |
| --- | --- |
| `UNAUTHORIZED_ACCESS` | `Unauthorized Access` (HTTP 401) |
| `OBJECT_DOESNT_EXIST` | `Object doesn't exist` （`code`として返される） |
| `PAGE_LIMIT_OVER_MAX` | `Page limit exceeded` |
| `INCORRECT_FIELD_VALUE` | `Incorrect field value` |
| `FIELD_TYPE_INCORRECT` | `Field Type incorrect` |
| `BAD_REQUEST` | `Bad request. Check url, params and headers` |
| `ERROR_INTERNAL`, `ERROR_OTHER` | `An internal error occurred` |
| `MODEL_PATH_DOESNT_EXIST` | `Model path doesn't exist` |
| `TOO_LONG_MODEL_PATH` | `Model path too long` |

学習者が毎日使用するアプリケーションで適切な学習項目を見つけるよう支援する。 Adobe Learning Manager Catalog APIを使用すると、カタログの表示、利用可能なコースや学習プログラムの調査、学習コンテンツとポータルまたは業務アプリケーションとの連携を行うことができます。

このガイドを使用して、カタログとコンテンツの準備、学習者または管理者のアクセス権の選択、`include`に関する関連情報の取得、および要求のトラブルシューティングを行います。 読み取り専用の学習目標クエリを含む、7つのカタログ操作と学習目標操作が対象となります。

**開始する前に、**&#x200B;コンテンツが発行されていること、カタログが有効になっており、意図された対象ユーザーと共有されていること、およびエンドポイントに必要なアクセス許可がアプリケーションにあることを確認してください。

[アカウント地域のSwagger API参照を開きます](#test-in-the-swagger-api-reference)。

## 目次

1. [クイックリファレンスとロールマトリックス](#quick-reference-and-role-matrix)
2. [カタログと学習目標とは](#what-catalogs-and-learning-objects-represent)
3. [管理者と作成者の設定の依存関係](#admin-and-author-setup-dependencies)
4. [認証、地域、および公開範囲](#authentication-regions-and-public-use-boundaries)
5. [リクエスト、回答、ID、ページ割り当て、制限](#requests-responses-ids-pagination-and-limits)
6. [リソースフィールドと関係](#resource-fields-and-relationships)
7. [エンドポイント1: GET /カタログ](#endpoint-1-get-catalogs)
8. [エンドポイント2: GET /catalogs/{id}](#endpoint-2-get-catalogsid)
9. [エンドポイント3: GET /learningObjects](#endpoint-3-get-learningobjects)
10. [エンドポイント4: GET /learningObjects/{id}](#endpoint-4-get-learningobjectsid)
11. [エンドポイント5: GET /learningObjects/{id}/relatedLOs](#endpoint-5-get-learningobjectsidrelatedlos)
12. [エンドポイント6: GET /learningObjects/isMemberOfVisibleCatalogs](#endpoint-6-get-learningobjectsismemberofvisiblecatalogs)
13. [エンドポイント7: POST /learningObjects/query](#endpoint-7-post-learningobjectsquery)
14. [エラーのトラブルシューティング](#troubleshoot-errors)
15. [重要な使用上の注意](#15-important-usage-notes)
16. [共通ワークフローの作成](#build-common-workflows)
17. [問題を解決してローンチの準備をする](#resolve-issues-and-prepare-for-launch)
18. [CSV に関する FAQ](#faq)
19. [その他のリソース](#additional-resources)

正確なJSONキーとクリーンコールの拡張手順については、[includeを使用した関連情報の取得](#use-include-to-retrieve-related-information)を参照してください。

## クイックリファレンスとロールマトリックス

以下のすべてのパスは、地域ホストを基準とし、**/primeapi/v2**&#x200B;が続きます。 パスとパラメーター名では、大文字と小文字が区別されます。 IDの前にスラッシュを含めて、/Catalogsではなく&#x200B;**/catalogs**&#x200B;と&#x200B;**/learningObjects/{id}**&#x200B;を使用してください。

| # | 方法とパス | 学習者の範囲 | 管理者の範囲 | 目的 | ページング |
| --- | --- | --- | --- | --- | --- |
| 1 | GET/カタログ | 学習者:read | 管理者:read | 呼び出し元のコンテキストで使用可能なカタログ定義 | オフセット |
| 2 | GET /catalogs/{id} | 学習者:read | 管理者:read | 可視性に応じて1つのカタログ定義 | なし |
| 3 | GET /learningObjects | 学習者:read | 管理者:read | LOの参照/クエリ。フィルターとデータはロールによって異なります。 | カーソル |
| 4 | GET /learningObjects/{id} | 学習者:read | 管理者:read | 1つのLO。許可されたロール固有のフィールドが含まれます。 | なし |
| 5 | GET /learningObjects/{id}/relatedLOs | 学習者:read | 未サポート | 現在の学習者のRecommendations、関連する学習プログラム、またはソースの代替 | カーソル・ページングではなくNでの上限 |
| 6 | GET /learningObjects/isMemberOfVisibleCatalogs | 学習者:read | 未サポート | コースのみのカタログメンバーシップのバッチチェック | なし。最大10個の要求されたID |
| 7 | POST /learningObjects/query | 学習者:read | 未サポート | JSON本文にフィルターを設定した読み取り専用の学習者クエリ | カーソル |

### 管理者と学習者の違い

| 懸念 | 学習者のコンテキスト | 管理コンテキスト |
| --- | --- | --- |
| 誰の遠近法? | 認証された学習者。これらのパスはターゲットユーザーIDを受け入れません。 | 管理アカウントインベントリ（任意の学習者の遠近法ではありません） |
| カタログの表示 | カタログ共有と学習者の表示ルールの適用 | 管理アクセスは異なります。結果が学習者のカタログリストを再現するとは限りません |
| LOリスト | 学習者に表示されるコンテンツ、個人の登録やブックマークのコンテキスト、幅広いフィルターセット | 管理リスト。公開されたフィルタセットの幅を狭くする |
| 個人の登録関係 | 学習者モデルに存在する（該当する場合） | 管理者LOモデルにはありません |
| duration/creditDuration | 学習者モデルで公開 | 管理者のLOモデルで公開されていません |
| authorDetails / analysisLaunchUrl / isAlternateComplete | Swagger APIリファレンスの学習者専用モデルフィールド | 管理者モデルで公開されていません |
| adaptiveConfigs | 学習者モデルで公開されていません | 管理者専用モデルフィールド |
| 関連するLO、カタログ表示メンバーシップ、POSTクエリー | サポート | サポートされていません。管理者による上書きではなく、正しく承認された学習者ワークフローを使用します。 |

>[!IMPORTANT]
>
>ユーザーのUIロール、OAuthアプリケーションの付与されたスコープ、およびAPIリクエストに使用される有効なロールは、関連していますが異なります。 学習者コンテキストトークンを使用している管理者は、引き続き学習者のセマンティクスを取得します。 有効なAPIコンテキストは、アカウントを所有するユーザーからのみ推測しないでください。

## カタログと学習目標とは

**カタログ**&#x200B;は、管理者が管理する学習コンテンツのコレクションで、視聴者と共有されます。 これは学習者の登録ではなく、それ自体もコースではありません。 1つの学習目標が複数のカタログに属している可能性があります。

**learningObject**&#x200B;は、次の共有パブリックリソース表現です：

| パブリックloType | 一般的なUI用語 | 公開IDの例 |
| --- | --- | --- |
| course | コース | course:77341 |
| learningProgram | 学習プログラム（学習パス） | learningProgram:9102 |
| certification | 資格認定 | 証明：2201 |
| 作業計画書 | 作業計画書 | jobAid:8801 |

APIは、学習プログラム（一部の製品テキストでは学習パスとも呼ばれます）に&#x200B;**learningProgram**&#x200B;という名前を使用します。 IDやフィルターでlearningPathと置き換えないでください。 このガイドでも同じことが「学習プログラム」を使っています。

### 混同してはならない4つの質問

1. **カタログメンバーシップ：**&#x200B;は、この学習者が見ることができるカタログ内のコースですか？
2. **LOの表示：**&#x200B;この発信者はこの学習目標を取得できますか？
3. **登録資格：**&#x200B;この学習者は特定のインスタンスに今すぐ登録できますか？
4. **使用/完了：**&#x200B;学習者がモジュールを起動する可能性がありますが、完了しましたか？

最初の質問に対する肯定的な答えは、他の3つを立証するものではありません。 パブリケーション/リタイアメントポリシー、前提条件、登録タイプ、期限、シート、承認、有料アクセス、インスタンス設定は、引き続き問題となる場合があります。

### これら7つの操作では、カタログは構成されません

管理者または作成者アプリケーション、または個別にサポートされているAPIを使用して、カタログや学習コンテンツを作成および設定します。 この7つの操作は、カタログ/コンテンツ情報を読み取ります。`POST /learningObjects/query`はクエリを実行し、学習目標を作成しません。

## 管理者と作成者の設定の依存関係

### 認証された学習者カタログの最小設定

1. **学習コンテンツを作成します。** 作成者アプリケーションで、コースまたはその他のLOを作成し、モジュール、ローカライズされた名前/説明、スキル、タグ、および関連設定を追加します。
2. **Publishします。** 下書きを保存しても公開されません。 学習者APIは、オーサリングプレビューでもドラフトコンテンツの書き出しでもありません。
3. **使用可能なインスタンスを構成します。** インスタンスの状態、日付、期限、人数制限、セッションの詳細、登録ポリシーを確認します。 パブリッシュされたコースと開いているインスタンスは、コンセプトを交換することはできません。
4. **カタログを作成または選択します。** 管理アプリケーションで、**カタログ**&#x200B;を開き、適切なカタログを選択または作成します。
5. **コンテンツを追加します。** カタログの「**コンテンツ**」領域で、関連するコース、学習プログラム、資格認定または作業計画書を追加して保存します。
6. **カタログを有効にします。** チュートリアルを作成し、コンテンツを追加するだけで、学習者に対してコンテンツが有効になるわけではありません。
7. **対象ユーザーと共有します。** **内部共有**&#x200B;と適切なユーザーグループを使用します。 テスト学習者の実際のグループメンバーシップ（外部ユーザーの作成ルールを含む）を確認します。
8. **既定のカタログを確認してください。** アカウントが作成するデフォルトカタログでは、デフォルトで学習者とコンテンツが共有されます。 アクセスを選択的にする必要がある場合は、そのルートも確認してください。カスタムカタログのみを制限しても、すべての代替アクセスが削除されたことを示す十分な証拠にはなりません。
9. **対象の学習者の許可されたコンテキストでテストします。** 管理者UIビューと学習者API応答を比較することは、有効な権限テストではありません。

### 設定からAPIへの依存関係マップ

| 構成所有者/領域 | 確認する内容 | APIの効果/統合の結果 |
| --- | --- | --- |
| 管理者：カタログ | コンテンツメンバーシップ、有効/無効の状態、共有 | 検出可能なカタログ/コンテンツセットを変更します。カタログの存在のみが表示されることはありません。 |
| 管理者：ユーザーグループとアクティブフィールド | 学習者の現在のオーディエンスメンバーシップ | 正しいカタログIDを使用しても、共有オーディエンス以外の学習者にはアクセスできません |
| 管理者：デフォルトのカタログ | その表示ポリシーと代替アクセス・パス | 変更したカスタムカタログ以外でもコースにアクセスできる理由を説明します |
| 管理者：カタログプレゼンテーション | isListable、isInternalSearchable、画像、ローカライズされたメタデータ | プレゼンテーション/リスト/検索フラグは、完全な認証決定と同義ではありません |
| 作成者：公開/ライフサイクル | ドラフトと公開の違い；廃止と再公開 | 学習者の利用可能性と、返されるメタデータの鮮度/状態を確認します。 |
| 管理者： **廃止**&#x200B;設定 | 登録済み学習者が廃止されたコンテンツへのアクセスを保持するかどうか | 廃止されたすべてのLOが全員に表示されるか、または全員に表示されないことをハードコードしないでください |
| 作成者/管理者：登録タイプ | セルフ登録、マネージャーの承認、マネージャーのノミネーション、自動登録 | 表示に自分自身の直接登録が許可されていません |
| 作成者/管理者：インスタンス構成 | 登録/完了期限、シート、セッション時間、インスタンスの状態 | 表示されているLOには、現在登録できるインスタンスがない場合があります |
| 著者：前提条件と順序 | 必須の前提条件LO、サブLO/モジュールの順序 | prerequisiteLOsと実施フィールドを使用します。コンテンツのレンダリングは要件を免除しません |
| 作成者：ローカライズされたメタデータ | 実際に作成された翻訳 | languageとsortLanguageでは、見つからないコンテンツは移動されません |
| 著者：タグ、スキル、クレジット | 正確なタグ/スキル名とレベルの割り当て | 対応するフィルターとスキルの関係を制御します。存在しないタグをコースタイトルから推測することはできません。 |
| 管理者：カタログラベル | カタログラベルを表示するかどうか（**設定/一般/カタログラベルを表示**）、**設定/カタログラベル**&#x200B;で定義されたラベル | ラベルが存在しないか、ラベルが使用されていない場合、ラベルフィルタが失敗することがあります |
| 管理者/作成者：推奨基準 | おすすめの製品/役割/レベルと適切な学習コンテンツの設定 | おすすめのフィルターとおすすめのスコアの並べ替えには、関連する機能/データが必要です |
| Admin: commerceの設定、Author: price | Commerceのコネクター/設定および有料/無料コンテンツ | 価格フィルターは、商用コンテンツが設定されている場合にのみ役立ちます。表示から支払い権限を推測しないでください |
| 管理者/作成者：教室の場所 | 有効なアカウントの場所の階層とセッションの割り当て | 有効な市区町村/場所フィルター値を使用します。場所IDは階層値であり、任意のテキストではありません。 |
| 作成者/管理者：学習プログラム | 拡張/適応型構成と構成LO | 拡張プログラムは、デフォルトのignoreEnhancedLP設定では省略されます。子コンテンツでは、親学習プログラムまたは資格認定の処理が必要となる場合があります |
| 管理者：外部カタログの共有 | 承認された共有、有効期限、登録上限、受信アカウントの構成 | ソースアカウントカタログは、アカウントを受け取った学習者が自動的に使用することはできません |
| 作成者/管理者：バッジ | 適切なLOインスタンスまたはスキルレベルに添付されたバッジ | instances.badgeは設定です。獲得バッジは、別のユーザーバッジの懸念事項です。 |

### 外部共有は匿名アクセスではありません

公開製品ドキュメントでは、ALMアカウント間でのカタログの共有について説明します。受信側の管理者が共有を受け入れます。 カタログは、内部または外部で共有されます。両方で共有することはできません。既定のカタログを外部で共有することはできません。 共有には、登録の上限と有効期限を設定できます。 所有権、編集制限、更新の伝達は、取得されるコンテンツによって異なります。 有効期限と共有解除では、既存の学習者に対して同じ動作を示すことなく、取得したLOを廃止して新しい登録をブロックできます。

トークンが要求を行っているアカウントで返されるIDを使用します。 取得したカタログの場合は、受信アカウントの管理者に、共有、同意、およびコンテンツの利用可能性の確認を依頼します。 構成を変更した後で、関連する読み取りを繰り返します。接続されているアカウントが正確に同時に更新されない場合があります。

### 組み込みの学習者UIで、これらのエンドポイントが行わないこと

ALM UIは、カタログとホームページ設定、登録データ、推奨事項、インスタンス/セッションの可用性、コマース、ブランディング、その他のサービスを組み合わせたものです。 APIリストは、完全なUIページのシリアル化されたコピーではありません。 UI/APIの不一致は、自動的に欠落したレコードのバグではなく、最初に設定/コンテキストの調査として扱います。

## 認証、地域、および公開範囲

7つすべての操作に、有効なOAuthベアラートークンが必要です。 サポートされている範囲のうち、最も権限の少ない範囲（学習者エクスペリエンスの場合は&#x200B;**学習者:read**、サポートされている管理者読み取りの場合は&#x200B;**管理者:read**）を使用してください。 正しいアカウント、アプリケーション権限、および地域のデプロイメントに対してトークンを発行する必要があります。

### Swagger APIリファレンスのテスト

Adobe Learning Managerアカウントをホストする地域の参照を開きます。 承認とAPI要求には同じ地域ホストを使用します。 使用する地域が不明な場合は、管理者にアカウントのログイン地域の確認を依頼してください。

| アカウント領域 | Swagger APIリファレンス | APIホスト |
| --- | --- | --- |
| 米国 | [US Swagger API参照を開く](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| EU | [EU Swagger API参照を開く](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [APAC Swagger API参照を開く](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| フランス | [France Swagger API参照を開く](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

1. **役割の選択**&#x200B;で、エンドポイントに指定されている&#x200B;**学習者**&#x200B;または&#x200B;**管理者**&#x200B;を選択します。 「**認証**」を選択し、一致するアカウントにログインします。 API参照で役割を選択すると、表示されるエンドポイントが変更されます。アプリケーションに追加の権限が付与されることはありません。
2. **カタログ**&#x200B;を展開し、テストするエンドポイントを開きます。 必要なパスとクエリの値を入力します。 JSON本文を受け入れるエンドポイントの場合は、サンプル値をテストアカウントの詳細に置き換えた後に、リクエスト本文フィールドにサンプル本文を貼り付けます。
3. **Try it Out!**&#x200B;を選択します。 をクリックしてリクエストを送信します。 役割とアカウントで使用できるエンドポイントを試すことができます。 **URLの要求**、生成された&#x200B;**Curl**&#x200B;の値、および応答の状態と本文を同じページで確認してください。 リクエストURLがアカウントの地域ホストを使用していることを確認します。
4. 共有する前に、リクエストURL、Curl値、または応答からアクセストークンと個人データを削除します。

`POST /learningObjects/query`は変更せずにデータを取得します。 本文フィールドにフィルターのJSONを貼り付け、クエリフィールドに`include`、並べ替え、およびページングの値を入力します。

### パブリック匿名カタログフィードではなく、認証された学習者

この参照では、学習者APIは、完全ライセンス/登録済み学習者に有効なユーザートークンを使用するワークフローに明示的に制限されます。 匿名ビジター、非ログインユーザー、または共有ユーザーアクセスに対して、これらのユーザーをそのままの状態で使用しないでください。 公開された開発者ガイドを読んでも、認証なしでAPIを公開された状態で読めるわけではありません&#x200B;**not**。

管理者トークンとOAuthクライアントの秘密を保持して、ブラウザーコード、モバイルアプリケーションバンドル、URL、分析、スクリーンショット、例を排除します。 バックエンドプロキシは、制限付きコンテンツの再公開や、無関係な訪問者に対する1人の学習者のトークンの使用を独自に許可することはありません。 サポートされているログインなしの適切な製品機能を、そのユースケースに対するAdobeとともに確認します。

### ヘッダー

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

POSTクエリの場合は、次も送信します。

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

GET要求には要求本文がありません。 アプリケーションに適したOAuth設定を使用します。ドキュメントの役割セレクターでAdminを選択すると、既存のトークンの権限ではなく、表示されるAPI参照が変更されます。

## リクエスト、回答、ID、ページ割り当て、制限

### 公開識別子

- カタログIDは文字列で、**123**&#x200B;のように一般的に数値で表示されます。 エイリアスを合成するのではなく、APIから返されたIDを使用します。
- LO IDには、**course:77341**&#x200B;や&#x200B;**learningProgram:9102**&#x200B;などのパブリック型のプレフィックスが含まれています。 ベアデータベース番号はパブリックLO IDではありません。
- リソースの種類は、JSON応答の&#x200B;**learningObject**&#x200B;のままです。 コースではありません。特定の種類は&#x200B;**attributes.loType**&#x200B;にあります。
- LOインスタンス、登録、スキルレベル、リソースIDは個別の識別子です。 インスタンスIDを他から派生させたり、LOエンドポイントにインスタンスIDを渡したりしないでください。
- すべてのIDを文字列として扱い、URLビルダーを使用してパス/クエリ値をエンコードします。 サービスから返された正確なIDを保持します。

### JSON:API-styleリソース構造

カタログおよびLO GET/クエリの応答でレコードが&#x200B;**data**&#x200B;に置かれます。 スカラーのビジネスフィールドは&#x200B;**属性**&#x200B;の下にあり、関連リソースのリンクは&#x200B;**リレーションシップ**&#x200B;の下にあります。 含まれるリソースは、通常、最上位の&#x200B;**含まれる**&#x200B;コレクションに配置されます。

```json
{
  "data": {
    "id": "course:77341",
    "type": "learningObject",
    "attributes": {
      "loType": "course",
      "state": "Published",
      "localizedMetadata": [
        {
          "locale": "en_US",
          "name": "Cloud Security Fundamentals",
          "description": "Core security practices"
        }
      ]
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:77341_81401",
            "type": "learningObjectInstance"
          }
        ]
      }
    }
  }
}
```

これは、意図的に短縮された実例的な詳細な応答であり、完全なフィールド保証ではありません。 リストはデータ内の配列を返します。 単一レコードの読み取りが成功すると、1つのリソースが返されます。 オプションの属性/リレーションシップが見つからないため、NULL値を処理する必要があります。

**例外：** isMemberOfVisibleCatalogsは、データ/リソースではなく、直接&#x200B;**IDからブール値へのJSONオブジェクト**&#x200B;を返します。 汎用のJSON:APIリストデコーダーにフィードしないでください。

含まれるレコードを、配列の位置やIDのみではなく、**（型、ID）**&#x200B;によって解決します。 includeは余分なスカラー列ではなく、関連するリソースを要求します。localizedMetadataは属性であり、relationship includeではありません。

### エンドポイントによるページ割り付け

| エンドポイント | 最初のリクエスト | 続行 | 決して仮定しない |
| --- | --- | --- | --- |
| /catags | page\[offset]=0およびpage\[limit]=10 | 指定された次のリンクがある場合はそのリンクに従います。それ以外の場合は、空のターミナルページになるまで、要求されたページサイズだけオフセットを進めます | カーソルのサポート。1ページがカタログインベントリ全体になります。 |
| GET /learningObjects | 最初のリクエストでpage\[cursor]を省略します。 | 同じ役割、フィルター、包含、および並べ替えで、返された次のカーソル/リンクを使用します | page\[offset]サポート、数値カーソル、安定したスナップショット、または後で同期するために保存された位置 |
| POST /learningObjects/query | カーソルのない最初のPOST | 同じbodyオプションとqueryオプションを指定してPOSTを繰り返し、返されたpage\[cursor]を追加します。 | 返されたリンクはGETとして安全に追跡できます。POST本体は次のリンクでエンコードされません |
| /relatedLOs | デフォルトではlimit=5 | 公開されたカーソル/オフセットの継続なし | meta.countは、すべての結果をページで送信できることを意味します。 |
| 単一レコードおよびメンバーシップの操作 | ページ割り付けなし | 適用外 | ページパラメーターを追加すると、それらのスコープが拡張されます |

ページが短くても、必ずしもスキャンが完了するとは限りません。表示やリソースの読み込みを行うと、返されるレコードが減少する可能性があります。 実際の次のカーソル/リンクを優先します。 カーソルの繰り返し、IDの重複、無限ループを防ぎます。 カーソルはリクエストコンテキスト固有です。ロール間または変更されたフィルター間でカーソルを分割、変更、または再利用しないでください。

スケジュールされた完全なインベントリの場合は、実行ごとに新しい要求シーケンスを開始し、（タイプ、ID）で追加または更新します。 これら7つの操作では、変更または削除フィードの保存されたストリームは確立されません。 実行の終了カーソルを保存せず、次の実行を保証付き増分同期として記述します。

### ページサイズとリクエストの制限

| 制限 | 公開された参照/控えめな統合設定 | 使用上の注意 |
| --- | --- | --- |
| デフォルトのページサイズ | 10 | page\[limit]が省略された場合に適用されます。 |
| 空白以外のインクルードを含むページサイズ | 最大10個を使用 | これより大きな値はPAGE\_LIMIT\_OVER\_MAXで拒否されます。 |
| 含まないページサイズ | API参照テキストには、最大10個の値が記述されます | リストおよびクエリの操作では、includeが指定されていない場合や空の場合は、最大100まで指定できます。 これを無条件の可搬性制限ではなく、使用上の注意として扱います |
| カタログ/LO IDバッチ | 最大10 | 明示的ID読み取りはID参照パスを使用します。リストページ化はこの上限を増やす方法ではありません |
| メンバーシップIDバッチ | 必須、最大10個の送信されたID | 出力キーは重複排除されます。送信されたIDはカンマで区切られたIDとしてカウントされるため、重複した場合に大きな要求を送信することは正当化されません。 |
| 各点線のインクルードパス | 最大7つのセグメント | 上限はコンマ区切りのパス単位です |
| sortLanguage | 最大4つの値 | 超過値は拒否されます |
| 高度なタグ/ラベル式 | 「POSTクエリー」を参照 | 最大で10行まで、最大で20行まで |
| 関連する推奨事項/学習プログラム | 制限のデフォルトは5です | APIはこれらの2つの結果モードを10に制限します |

ポータブルな例については、このガイドでは&#x200B;**page\[limit]=10**&#x200B;を使用しています。 オペレーションで100のページ・サイズが許可される場合、そのサイズはリクエストにincludeが含まれていない場合にのみ適用されます。 includeの場合、最大値は10であり、大きい値はPAGE\_LIMIT\_OVER\_MAX （タイトル`Page limit exceeded`）を返します。 このルールはAPIに組み込まれており、アカウントや地域によって異なることはありません。 以前に動作していた大きなページのリクエストにincludeを追加すると、そのリクエストは無効になります。 100レコードのページが100 IDを許可していると推測しないでください。

### 通知された要求率

以下のレートは、各操作および役割のAPIリファレンスに示されている値です。 これらは情報ラベルであり、強制された制限ではありません。Adobe Learning Managerが設定し、アカウント、アプリケーション、またはユーザーによって異なる可能性があります（このガイドの冒頭のリクエスト制限に関するメモを参照）。 **rpm**&#x200B;は1分あたりのリクエスト数、**rph**&#x200B;は1時間あたりのリクエスト数を意味します。 統合を控えめに進め、HTTP 429を尊重します。

| 操作 | 学習者リファレンス | 管理者リファレンス |
| --- | --- | --- |
| GET/カタログ | 10 rpm | このビューに公開された操作ごとの割合はありません |
| GET /catalogs/{id} | 15 rpm | このビューに公開された操作ごとの割合はありません |
| GET /learningObjects | 70 rpm | 500 rph |
| GET /learningObjects/{id} | 15 rpm | 500 rph |
| GET /learningObjects/{id}/relatedLOs | 15 rpm | 非対応 |
| GET /learningObjects/isMemberOfVisibleCatalogs | 15 rpm | 非対応 |
| POST /learningObjects/query | 70 rpm | 非対応 |

公開済みの番号が存在しない場合、アクセスは無制限ではありません。 独自の制限を持たない操作は、各ユーザーおよびHTTPメソッドに対して1つの要求バジェットを共有するため、同じメソッドを使用する異なるエンドポイントへの呼び出しは、同じ制限に対してカウントされます。 指定された場合はリトライ後を優先し、制限にはジッター付きの制限されたバックオフを使用します。 リスト結果と対象となるインクルードが十分である場合は、各カードに対して個別のレコードごとの詳細呼び出しを使用しないでください。

### パスとフィールドを含める

LOエンドポイントには、**インスタンス**、**スキル。スキルレベル。スキル**、**作成者**、**前提条件LO**&#x200B;などの関係が含まれます。 学習者の詳細リクエストでは、**enrollment**&#x200B;を使用することもできます。 関連するリソースモデルと現在のロールに対して、より深いパスを検証します。

例：

```text
include=instances,skills.skillLevel.skill
include=instances.badge
include=prerequisiteLOs,subLOs
include=enrollment
```

**loResources**&#x200B;パスは、LO **listおよびPOSTクエリ**&#x200B;操作に対して非推奨またはアクセス不能とマークされています。これをinstances.loResourcesなどのネストされたパスとして含めて使用すると、拒否される可能性があります。 代わりに適切な詳細/インスタンスリソースを取得し、エンドポイントにAPI参照が含まれていることを確認します。 モジュールの関連付けがグラフ内の他の場所に存在する場合にのみ、すべてのコースモジュールのリストがサポートされることを約束しないでください。

カタログフィールドリストでページのリレーションシップが表示されている場合でも、カタログリスト/詳細要求は&#x200B;**includeパラメーター**&#x200B;を公開しません。 リソースモデルに含まれているという理由だけで包含が受け入れられると仮定しないでください。

選択したフィールドが必要な場合は、`fields[learningObject]=loType,localizedMetadata`を使用します。 Swagger API参照のフィールド名を確認し、追加の値または使用できない値を安全に処理します。 フィールドを選択しても、呼び出し元のアクセス権は変更されません。

### 関連情報を取得するにはincludeを使用します

> **注意：**&#x200B;例では、サンプルIDを使用し、応答を短縮しています。 IDをアカウントの値に置き換えます。 使用可能なフィールドおよび関連情報は、呼び出し元の権限およびアカウント設定によって異なります。

#### includeを追加する前に読み取るJSONキー

| 質問 | 単一リソースの応答 | リストの応答 |
| --- | --- | --- |
| 主なリソースはどこにありますか？ | **データ** | **data\[]**&#x200B;の各エントリ。data\[0]は例であり、結果全体ではありません |
| これはどんなリソースですか？ | **data.type** | **data\[インデックス].type** |
| IDはどこにありますか？ | **data.id** | **data\[インデックス].id** |
| 通常のフィールド値はどこにありますか？ | **data.attributes** | **data\[index].attributes** |
| 関係の結び付きはどこにありますか？ | `data.relationships.<relationship>.data` | `data[index].relationships.<relationship>.data` |
| 完全に含まれる関連リソースはどこにありますか？ | 最上位レベルの&#x200B;**含まれています\[]** | 同じ最上位レベルの&#x200B;**が含まれています\[]**。すべてのプライマリレコードによって共有されています |
| LOの表示名はどこにありますか？ | **data.attributes.localizedMetadata\[].name** | **data\[index].attributes.localizedMetadata\[].name** |

リレーションシップのデータには、1つの&#x200B;**{type,id}**&#x200B;オブジェクトか、これらのオブジェクトの配列、またはnullまたは空を指定できます。 タイプ/IDリンケージオブジェクトは完全な関連オブジェクトではありません。 返された場合、include\[0]を使用するのではなく、includedに含まれる&#x200B;**typeとid**&#x200B;の両方に一致することで、その完全な属性が検出されます。 learningObjectは、スキル、インスタンス、作成者、subLOなどの関係を使用します。localizedMetadataは属性であるため、`include`で展開することはできません。

#### 最初にクリーンコールを行い、その後で意図的に拡張する

1. サポートされているエンドポイント&#x200B;**をinclude**&#x200B;なしで呼び出し、ロール/アカウント、プライマリデータ型、必要な属性、および実際に返されたリレーションシップリンケージを確認します。
2. 目的の関係が存在しない場合、関連するレコードが存在しないという結論を直ちに下さないでください。 一部のデフォルト/部分的な応答ではリンケージが省略されます。 **同じロール**&#x200B;の下にある参照のリソースモデルをInspectし、エンドポイントが公開するリソースモデルに含まれていることを確認してください。
3. 有効な関係名を1つ要求します（例：learningObjectのinclude=instances）。 既存のフィルター、並べ替え、ページサイズおよびロールを変更せずに保持します。 クエリパラメーターがない場合は、**?include=...**&#x200B;を使用します。クエリ文字列が既に存在する場合は、**\&amp;include=...**&#x200B;を使用します。
4. プライマリリソースの`relationships.<name>.data`を読み取ります。 ペア&#x200B;**(type,id)**&#x200B;を使用して、フラットなインクルード配列に対する各リンケージを解決してから、一致したリソースの属性を読み取ります。
5. 一致したリソースのリレーションシップまたはフィールドリストをInspectします。 元のインクルードパスを、型、ID、または属性名ではなく、ドットと&#x200B;**次のリレーションシップ名**&#x200B;で拡張します。
6. 実際に必要な情報に対してのみ、この手順を繰り返します。 「パスを含める」の深度は7つのセグメントで制限されています。構文的に有効なパスでも、アクセス権、利用不可能なデータ、エンドポイント制限、フィーチャー設定はオーバーライドされません。

親パスと、読みやすくするための深いパスを明示した例。 含まれている想定される順序に依存しないでください。 より深い複合応答は、含まれる最上位レベルで&#x200B;**フラットな状態を維持します**。ALMは、完全なskillLevelオブジェクト内に完全なskillオブジェクトをネストする必要はありません。

#### パスの文法：関係名のみ

| 値を含める | 解釈 |
| --- | --- |
| **インスタンス，作成者** | プライマリlearningObjectからの2つの兄弟の関係 |
| **skills.skillLevel.skill** | LO skills、learningObjectSkill.skillLevel、skillLevel.skillの順に実行します。 |
| **instances.badge** | LOインスタンスをフォローした後、各インスタンスのバッジ関係をフォローする |
| **data.relationships.instances** | 間違い： JSON応答コンテナキーがinclude-pathセグメントではありません |
| **instances.attributes.state** | 間違い：関連オブジェクトを解決した後に読み取る属性がstateです |
| **included.instances** | 間違っています：含まれているのは応答コンテナーであり、リレーションシップではありません |

コンマは「この個別のパスも含める」という意味です。 ドットは、「この関係チェーンに沿って続行」を意味します。

#### リクエストを変更せずにインクルードを追加

`include`を追加するときに、元のフィルター、並べ替え、およびページサイズを維持します。 インクルードパスを変更するときは最初のページから開始し、残りのページを読み取るときは同じパスを維持します。

`POST /learningObjects/query`の場合、URLに`include`を追加します。 POSTメソッドとJSONフィルター本文は変更しないでください。

#### データが見つからないため、サポートされていません

- 正常な応答に含まれるキーはありません。 クリーンな応答に対するリレーションシップのリンクがない場合は、普遍的な「リレーションシップなし」の保証ではありません。
- リレーションシップが明示的にNULLまたは空の場合、このコンテキストには関連するレコードがない可能性があります。 有効なリンクが存在するが、そのオブジェクト全体が見つからない場合は、属性が存在するふりをするのではなく、未解決として処理します。
- リレーションシップを持つモデルは、**このエンドポイント/ロール**&#x200B;が含めることを単独では証明しません。 最初に終点パラメータテーブルを確認してください。
- タイプIDを複数化したりIDを分割したりして、フォローアップのエンドポイントを構築しないでください。 返されたリソースファミリーと許可された役割、またはサポートされている関連リンクに関して、個別に文書化された詳細APIのみを使用してください。 返されたURLにベアラートークンを送信する前に、承認された発信元と承認ポリシーを強制します。
- 無効な関係名はMODEL\_PATH\_DOESNT\_EXISTを生成します。深すぎるパスはTOO\_LONG\_MODEL\_PATHを生成します。 他のエンドポイント制限は、BAD\_REQUESTとして失敗する可能性があります。 すべての応答にフラットなエラープロパティがあると想定するのではなく、Inspectの実際のエラーフィールドを使用します。
- インクルードを使用すると、許容される大きなページを通常の10レコードキャップまで減らすことができます。 page\[limit]=10から開始し、通常のページ番号を保持します。関連するコレクションを含めても証明にはなりません。関連するすべてのレコードが、独自の制限なしで返されます。
- これらは、読み取り形式のウォークスルーであり、完了した学習の証明、資格の取得、現在の資格、データを公開で表示する権限ではありません。

#### カタログAPIインクルードサポートマップ

| 操作 | 公開対象を含める | クリーンコール/最初の拡張 | 有用なより深い道または選択肢 |
| --- | --- | --- | --- |
| GET/カタログ | どちらの役割も | GET /catalogs?page\[limit]=10 | カタログ属性の読み取り； filter.catalogIdsを使用してlearningObjectsのコンテンツのクエリ |
| GET /catalogs/{id} | どちらの役割も | GET/カタログ/123 | このフィールドリストのページ関係では、インクルードパラメータは作成されません |
| GET /learningObjects | 学習者と管理者 | 許可リストへのinclude=skillsの追加 | skills.skillLevel.skill; instances.badge;リスト制限の確認 |
| GET /learningObjects/{id} | 学習者と管理者 | include=instancesをLO詳細に追加します。 | instances.badge; skills.skillLevel.skill |
| GET /learningObjects/{id}/relatedLOs | 学習者のみ | include=skillsを関連リストに追加 | skills.skillLevel.skill、表示対象 |
| GET /learningObjects/isMemberOfVisibleCatalogs | どちらの役割も | コースIDのクエリー；直接ブールマップ | JSON:APIリソースリストではなく、includeパラメーターがありません |
| POST /learningObjects/query | 学習者のみ | フィルター本文ではなく、URLにインクルードを追加します | skills.skillLevel.skill；継続に関するメソッドおよびフィルターの本文を維持 |

LOの&#x200B;**カタログ**&#x200B;と&#x200B;**ローカライズされたメタデータ**&#x200B;は属性であり、含めるリレーションシップではありません。 カタログの定義や翻訳を依頼する場合は、include=catalogsやinclude=localizedMetadataを送信しないでください。 attributes.localizedMetadataを読み取り、カタログ定義が必要なときに読み取った個別に文書化されたカタログを使用します。 エンドポイントは、モデルに何らかのリレーションシップが含まれている場合でも、includeをサポートしている必要があります。

#### カタログの例A：学習目標リストのクリーン化

この例は、許可された役割に対して表示されるコースの1ページです。 すべての値は実例的に表示されます。デフォルトの出力は異なる場合があります。 主なリソースタイプはlearningObjectですが、 attributes.loTypeはcourseです。

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&page[limit]=10&sort=name
```

```json
{
  "data": [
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
      }
    }
  ]
}
```

**data\[index].attributes.localizedMetadata\[]**&#x200B;を読み取り、表示名を取得するために必要なロケールを選択します。 既に存在する属性を読み取るためにincludeを使用する必要はありません。 省略形の応答は意図的にスキルのリンクを持っていません。 learningObjectモデルを確認してください。このモデルの&#x200B;**skills**&#x200B;関係は、スキルではなくlearningObjectSkillをターゲットにしています。

#### カタログの例B：スキルタグレコードを含める

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&page[limit]=10&sort=name&include=skills
```

```json
{
  "data": [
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
    }
  ],
  "included": [
    {
      "id": "course:77341_410",
      "type": "learningObjectSkill",
      "attributes": {
        "credits": 10
      }
    }
  ]
}
```

パス&#x200B;**data\[0].relationships.skills.data\[0]**&#x200B;はlearningObjectSkillレコードを識別します。 type=learningObjectSkillおよびid=course:77341_410に一致するものを含めます。 **attributes.credits**&#x200B;はLOの貢献度を示します。スキルの名前ではありません。 レベルとスキルの定義を確認するには、そのリソースの&#x200B;**skillLevel**&#x200B;関係と、そのskillLevelの&#x200B;**skill**&#x200B;関係をフォローします。

#### カタログの例C：レベルとスキルの定義を展開する

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&page[limit]=10&sort=name&include=skills,skills.skillLevel,skills.skillLevel.skill
```

```json
{
  "data": [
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
    }
  ],
  "included": [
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

| 開始 | 関係のリンク | オブジェクト全体を一致 | 値の読み取り |
| --- | --- | --- | --- |
| 各プライマリLO | relationships.skills.data\[] | learningObjectSkill、一致するID | attributes.credit |
| 一致した各スキルタグ | relationships.skillLevel.data | skillLevel、一致するID | attributes.name /レベル |
| 一致した各レベル | relationships.skill.data | スキル、一致するid | attributes.name |

data\[0].relationships.skills.data\[0].skillLevel.skillに完全にネストされたスキルオブジェクトがありません。 これらのデータ項目は&#x200B;**識別子**&#x200B;であり、含まれるオブジェクト全体はフラットなままです。

各学習オブジェクトと、リンクされた各スキルタグに対して、これらの手順を繰り返します。 アイテムが`included`にない場合は、その詳細を利用不可として表示します。 欠落した値を0クレジットまたは欠落したスキルとして扱わないでください。

#### 別のブランチ：LOインスタンスに設定されたバッジ

| 開始 | 最初の展開 | より深い拡張 | 意味 |
| --- | --- | --- | --- |
| LOの詳細 | include=instances | include=instances,instances.badge | インスタンス設定とその設定済みバッジ定義 |
| 学習者LOの詳細 | include=enrollment | 拡張機能を使用する前に、学習者のみの登録モデルをInspectする | アカウント全体の名簿ではなく個人の登録 |
| LOリスト/クエリ | include=skill | include=skills,skills.skillLevel,skills.skillLevel.skill | スキルタグからレベルへ、リストの制限は引き続き適用されます |

設定済みのインスタンスバッジは、学習者が獲得した証拠ではありません。 獲得済み賞には、適切なuserBadge readを使用します。 管理者LOモデルでは、学習者のみの登録関係は公開されません。URLが同じだからというだけで、学習者パスを管理者LOモデルにコピーしないでください。

**重要：**&#x200B;学習目標リストまたはPOSTクエリで`loResources`または`instances.loResources`を使用しないでください。 モジュール情報が必要な場合は、サポートされている詳細リクエストまたはインスタンスリクエストを使用し、Swagger APIリファレンスで許可されている関係を確認します。

#### 本文の形状を変えずにPOSTクエリーを展開する

クリーンな読み取り専用クエリには、フラットなJSONオブジェクト内にフィルターがあり、展開されたクエリにより、URLにincludeが追加されます。 以下は展開されたフォームです。これをクリーンにするには、includeクエリパラメータのみを削除し、メソッド/本文は変更しないでおきます。

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/query?page[limit]=10&sort=name&include=skills,skills.skillLevel,skills.skillLevel.skill
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**サンプル要求本文(JSON)**

```json
{
  "filter.loTypes": [
    "course"
  ],
  "filter.catalogIds": [
    "123"
  ]
}
```

include inside data.attributesを指定したり、フィルター本体をJSON:APIリソース応答構造に変換したりしないでください。 返されたPOSTクエリカーソルを追跡する場合は、同じbody/method、role、sort、includeを保持します。

## リソースフィールドと関係

以下のフィールド表は、公開されている2つのロールモデルのスナップショットです。 **両方**&#x200B;は、フィールドが両方のモデルで公開されることを意味し、すべてのLOにNULL以外の値が含まれるわけではありません。 機能依存、LOタイプ固有、存在しない、および空の値は正常です。

### カタログ

リソースには、トップレベルのID （文字列）、型（カタログ）、属性、および返される関係リンケージがあります。 カタログ状態のボキャブラリは&#x200B;**有効/無効**&#x200B;です。LOの&#x200B;**公開済み/期限切れ**&#x200B;のボキャブラリとは異なります。

| 属性 | タイプ | 意味 |
| --- | --- | --- |
| `contentImageUrl` | string | カタログのコンテンツ画像URL |
| `dateCreated` | string | カタログが作成された日付。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです |
| `dateUpdated` | string | カタログの変更日。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです |
| `description` | string | カタログの説明 |
| `imageUrl` | string | カタログのサムネイルURL |
| `isDefault` | ブール値 | これはデフォルトのカタログですか？ |
| `isInternallySearchable` | ブール値 | カタログは社内で検索できますか？ |
| `isListable` | ブール値 | 表示目的で使用できますか？ |
| `name` | string | カタログ名 |
| `state` | string | カタログの現在の状態。 有効な値はEnabledおよびDisabledです |
| `localizedMetadata` | 配列 | localizationMetadataオブジェクトの配列：カタログのローカライズされたメタデータ |

カタログモデルは、**ページ**&#x200B;リレーションシップも表示します。 どちらのカタログ操作も公開されません。 カタログリソースはメタデータであり、含まれるすべてのコースの埋め込みリストではありません。 コンテンツを取得するには、**/learningObjects?filter.catalogIds=...**&#x200B;をクエリし、目的のLOの種類を明示的に要求します。

isListable、isInternalSearchable、isDefault、およびstateを交換可能として扱わないでください。 加入資格が設定されるのは、1つのみです。 表示ロケールおよび文書化されたアプリケーションフォールバックに一致するlocalizedMetadataを優先。カタログ名および説明は、公開されたモデルにフラットな属性として存在します。

### 学習目標フィールド

最上位のIDは接頭辞がパブリックのLO IDで、タイプはlearningObjectです。 この表は、Swagger APIリファレンスの学習者と管理者属性の統合を示しています。 ネストされたオブジェクトには独自のフィールドリストがあります。フィールドは親オブジェクトに統合されません。

| 属性 | タイプ | 役割 | 概要 |
| --- | --- | --- | --- |
| `adaptiveConfigs` | 配列 | 管理者 | \[enforced] adaptiveConfigオブジェクトの配列：コースのper-(module, user-group)アダプティブルールのフラットリスト。 各エントリは、loResourceを必須フラグを持つユーザーグループにバインドします。 管理者のみ。 |
| `analysisLaunchUrl` | string | 学習者 | 作業計画書のみ、loSubTypeがAI\_COACHの場合のみ：以前に生成されたAIコーチ分析を表示するためのLTI再起動URL、またはまだ存在しない場合は空の文字列 |
| `authorDetails` | 配列 | 学習者 | 作成者オブジェクトの配列：学習オブジェクトの作成者の詳細 |
| `authorNames` | 配列 | 両方 | 学習目標の作成者名。 従来の作成者も含む |
| `bannerUrl` | string | 両方 | 学習目標のバナーURL |
| `catalogLabels` | 配列 | 両方 | \[enforced] catalogLabelオブジェクトの配列：指定された学習オブジェクトに関連付けられたカタログラベル |
| `catalogs` | 配列 | 両方 | \[enforced]学習オブジェクトが属するカタログ |
| `completionDateSameAsApprovalDate` | ブール値 | 両方 | 完了日と承認日が同じかどうか |
| `creditDuration` | 数値 | 学習者 | 学習目標のクレジット期間。 勘定科目の名称によって定義された単位を持つ未処理数値。 |
| `dateCreated` | string | 両方 | 学習目標の作成日。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです |
| `datePublished` | string | 両方 | 学習目標の公開日。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです |
| `dateUpdated` | string | 両方 | 学習目標の変更日。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです |
| `downloadable` | ブール値 | 両方 | 学習目標がダウンロード可能かどうかを示します。 |
| `duration` | integer | 学習者 | 学習目標の期間（秒）。 現在、このフィールドには、コース内のすべてのセルフペースモジュールの合計期間が表示されます。 |
| `effectiveModifiedDate` | string | 両方 | 学習目標が変更された最終日付。 |
| `effectivenessData` | string | 両方 | \[enforced]学習目標の有効性データ |
| `effectivenessIndex` | integer | 両方 | 学習目標の有効性の指標 |
| `enrollmentType` | string | 両方 | 学習目標の登録タイプ。 セルフ登録、マネージャーによりノミネート、マネージャーによる承認、および自動登録 |
| `extensionOverrides` | 配列 | 両方 | \[enforced] nativeExtensionオブジェクトの配列： LOの拡張オーバーライド |
| `externalSkillNames` | 配列 | 両方 | 学習目標に関連付けられた外部スキル名 |
| `gracePeriod` | integer | 両方 | 認定の猶予 |
| `gradebookAllModules` | ブール値 | 両方 | 成績表をコースのすべてのモジュールに適用するかどうか |
| `gradebookEnabled` | ブール値 | 両方 | コースで成績表が有効になっているかどうか |
| `gradebookPassingScore` | integer | 両方 | コースの成績表に対して設定された合格スコア |
| `gradebookVisibleLearner` | ブール値 | 両方 | コースの学習者に成績表を表示するかどうか |
| `hasOptionalLoResources` | ブール値 | 両方 | 指定されたLOのloResourceにオプションのモジュールが存在するかどうか |
| `hasPreview` | ブール値 | 両方 | 学習目標にプレビューモジュールが含まれているかどうか |
| `imageUrl` | string | 両方 | 学習目標のサムネイルURL |
| `instanceSwitchEnabled` | ブール値 | 両方 | アカウントでインスタンスの切り替えが有効になっている場合 |
| `isAdaptive` | ブール値 | 両方 | LOがアダプティブかどうか |
| `isAlternateComplete` | ブール値 | 学習者 | LOが別のLOによって代替完了されたかどうか |
| `isBookmarked` | ブール値 | 両方 | 学習目標がブックマークされているかどうか。 |
| `isEnhancedLP` | ブール値 | 両方 | 学習プログラムが強化された学習プログラムかどうか |
| `isExternal` | ブール値 | 両方 | 学習目標が内部か外部か |
| `isMqaEnabled` | ブール値 | 両方 | 複数クイズ試行を有効にするかどうかを指定します |
| `isPrerequisiteEnforced` | ブール値 | 両方 | 学習目標で前提条件の学習目標の順序を強制するかどうか |
| `isSubLoOrderEnforced` | ブール値 | 両方 | 学習目標にサブ学習目標の順序を適用するかどうか |
| `localizedMetadata` | 配列 | 両方 | localizationMetadataオブジェクトの配列：名前、説明、概要など、ローカライズされたすべての文字列 |
| `loFormat` | string | 両方 | LOの配信タイプ（オンライン/ミックス済み/F2F/アクティビティ/VCなど） |
| `loResourceCompletionCount` | integer | 両方 | コースを完了するために消費するローリソースの最小数 |
| `loSubType` | string | 両方 | ONLINE、F2F、BLENDED、VC、ACTIVITYベースなどの学習目標のタイプ |
| `loType` | string | 両方 | コース、学習プログラム、資格認定、作業計画書などの学習目標のタイプ |
| `moduleResetEnabled` | ブール値 | 両方 | このアカウントのモジュール進行状況のリセットを有効にする |
| `modulesMandatory` | ブール値 | 両方 | 資格認定に必須のモジュール |
| `multienrollmentEnabled` | ブール値 | 両方 | アカウントで複数登録が有効になっている場合 |
| `prequisiteConstraints` | 配列 | 両方 | \[enforced] prerequisiteConstraintsオブジェクトの配列：前提条件がオプションか必須か。 APIフィールド名のスペルはprequisiteConstraintsです。 |
| `price` | 数値 | 両方 | 学習目標の価格 |
| `products` | 配列 | 両方 | \[DEPRECATED] \[enforced] recommendationProductオブジェクトの配列： LOの推奨製品 |
| `rating` | オブジェクト | 両方 | 評価オブジェクト：学習オブジェクトの評価 |
| `recurred` | ブール値 | 両方 | 資格認定が再発したかどうか |
| `recurringMonths` | integer | 両方 | 資格認定の毎月 |
| `recurVersion` | integer | 両方 | 資格認定の繰り返しバージョン |
| `retireOn` | string | 両方 | 学習目標が廃止された日付。 日付はISO 8601形式yyyy-MM-ddTHH:mm:ss.fffZです |
| `roles` | 配列 | 両方 | \[DEPRECATED] \[enforced] recommendationRoleオブジェクトの配列： LOの推奨ロール |
| `rootCertificationId` | string | 両方 | これは、チェーンのルート証明のIDです。 この属性は、資格認定loTypeにのみ適用されます |
| `sections` | 配列 | 両方 | \[enforced] sectionsオブジェクトの配列：学習プログラムのセクション |
| `showAggregatedResources` | ブール値 | 両方 | 学習プログラムレベルに集約された構成員のコースリソースを表示 |
| `state` | string | 両方 | 学習目標の現在の状態。 有効な値はPublishedおよびExpiredです |
| `tags` | 配列 | 両方 | 学習目標に関連付けられたタグ |
| `unenrollmentAllowed` | ブール値 | 両方 | 学習者が自分で登録解除を許可されているかどうか |
| `uniqueId` | string | 両方 | 作成者/管理者がlearningObjectに割り当てた一意のID |
| `whoShouldTake` | 配列 | 両方 | LOを適用できるユーザーに関する説明。 これは現在、コースのみに限定されています |

### 学習目標の関係

| 関連付け | 役割 | 対象/公開済みの意味 |
| --- | --- | --- |
| `alternateCompletions` | 学習者 | learningObject：このLOが代替で完了したLO。 最新のLOのみを返します。 |
| `authors` | 両方 | ユーザー：学習目標の作成者 |
| `enrollment` | 学習者 | learningObjectInstanceEnrollment:ユーザーのこの学習オブジェクトのプライマリ登録ID。 |
| `instances` | 両方 | \[enforced] learningObjectInstance：学習目標に関連付けられたインスタンス |
| `prerequisiteLOs` | 両方 | \[enforced] learningObject：学習目標の前提条件 |
| `recommendationProducts` | 両方 | recommendationProduct: LOの推奨製品 |
| `recommendationRoles` | 両方 | recommendationRole: LOの推奨ロール |
| `skills` | 両方 | learningObjectSkill：学習目標に関連するスキル。 学習プログラムまたは資格認定の場合は、すべてのサブLOスキルが付与されます。 |
| `subLOs` | 両方 | \[enforced] learningObject：この学習オブジェクトに含まれるサブ学習オブジェクト。 |
| `supplementaryLOs` | 両方 | \[enforced] learningObject：学習目標の補助的な作業計画書のコンテンツ |
| `supplementaryResources` | 両方 | \[enforced]リソース：学習目標の補足コンテンツ |

**解釈に関する重要な注意：**

- learningObject **に**&#x200B;フラット名の属性がありません。 localizedMetadata\[].nameを読み取ります。 目的のロケールを選択した後、アプリケーションまたはアカウントのフォールバックを選択します。配列の位置0が常に学習者の言語と一致すると想定しないでください。
- `catalogLabels`はラベルを記述し、`catalogs`はカタログメンバーシップ情報を記述します。 また、`include=catalogs`を追加する理由でもありません。 詳細が必要な場合は、サポートされているカタログエンドポイントを介してカタログ定義を取得します。
- 期間は秒で、現在はセルフペースモジュールの合計期間として記述されています。 教室/ミックス済み学習の場合、壁時計の表示時間は保証されません。 creditDurationには、アカウントで定義された命名単位があります。その設定を確認せずに秒としてラベル付けしないでください。
- 登録は、学習者の主要な登録関係であり、組織全体の名簿ではなく、完全なマルチインスタンス登録履歴でもありません。 複数登録ワークフローの場合は、個別のインスタンス/登録APIを参照してください。
- LOのisExternalは、LOの外部性に関係します。学習者の内部/外部ユーザー分類ではありません。
- APIスペルチェック&#x200B;**prequisiteConstraints**&#x200B;は公開されたフィールド名です。 パブリッシュされた内容を正確に保持し、独自のコードでprerequisiteConstraintsの名前に変更しないでください。
- 参照は、いくつかの属性/リレーションシップ&#x200B;**\[強制]**&#x200B;をマークします。 強制されたフィールドは、`enforcedFields`クエリパラメーターで要求しない限り、応答から除外されます。たとえば、`enforcedFields[learningObject]=catalogLabels` （1つのリソースの種類のフィールド名をコンマで区切ったリスト）などです。 一部のタグ付きフィールドは要求されることなく返されるので、オプションとして扱います。 すべての参照先リレーションシップに必ず完全なオブジェクトが含まれていること、またはすべての配列にデータが入力されていることを推測しないでください。 防御的に解析します。
- 製品とロールは、このリファレンスで非推奨とマークされています。 新しい統合では、recommendationProductsとrecommendationRolesの関係が優先されます。
- 成績表のフィールドには、コースの設定に関する説明が表示されます。 「gradebookEnabled」フィールドが表示されても、学習者の成績レポートにはなりません。学習者の表示は、コースおよびアカウントの表示設定によっても異なります。
- extensionOverridesと起動関連のURLは機能に依存します。 返された任意のテキスト/HTMLをコードとして実行しないでください。また、保存されているlaunch URLを永続的なパブリックURLとして扱わないでください。

### サンプルで使用されるサポートリソース

| リソース | 主な属性/関係 | 重要な理由 |
| --- | --- | --- |
| learningObjectInstance | startDate、enrollmentDeadline、completionDeadline、unenrollmentDeadline、seatLimit、state、timeZoneCode、ロケール、localizedMetadata、バッジ、learningObject、loResources、subLoInstances | コース定義には、実行可能なすべてのセッション/インスタンスの詳細が含まれているわけではありません |
| learningObjectSkill | クレジット、learningObjectId、タイプ；skillLevel | LOとクレジットされたスキルレベルのリンク |
| skillLevel | 名前、レベル、maxCredits；スキル、バッジ | スキル名/レベルおよび設定済みのスキルバッジを解決できます |
| skill | skills.skillLevel.skillを介してスキルの定義に到達 | スキルフィルタリングが、推測されたコースタイトルキーワードではなく、設定された値を使用している |
| user | 作成者から到達した作成者ユーザー | 作成者名とユーザーレコードは、従来の表示/外部の作成者表示と同一である必要はありません |
| learningObjectInstanceEnrollment | 学習者の登録/進捗状況の表示 | LOからリソースを分離します。学習者のLO関係コンテキスト内でのみ公開されます。 |
| badge | インスタンスまたはスキルレベルを介して、設定されたバッジ定義に到達しました | 設定は、現在の学習者が獲得した証明ではありません |
| catalogLabel | 名前、説明、必須、値、catalogLabelValueIds | ラベルの定義/値は、カタログメンバーシップとは異なります |

## エンドポイント1: GET /カタログ

**目的：**&#x200B;カタログ定義を一覧表示します。 **役割：**&#x200B;学習者:readおよび管理者:read。 **カタログリソースの**&#x200B;データ配列を返します。 **include:**&#x200B;は公開されていません。 **要求本文：**&#x200B;なし。

### パラメーター

| パラメーター | タイプ | 必須/デフォルト | 役割 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `page[offset]` | integer | オプション、`0` | 両方 | ページに表示されるレコードの開始インデックス |
| `page[limit]` | integer | オプション、`10` | 両方 | 1ページあたりに表示されるレコードの最大数です。 API参照の状態は最大10です。`include`を使用しない場合、より大きなページ（最大100）を使用できます |
| `sort` | string | オプション、`"name"` | 両方 | 結果に適用される並べ替えの種類です。 許可： `name`、`-name`、`dateCreated`、`-dateCreated`、`dateUpdated`、`-dateUpdated` |
| `ids` | 配列 | オプション | 両方 | データが要求されているカタログのID。 最大10個のID |

一般的な並べ替えの説明では推奨スコアが示されますが、カタログの並べ替えは、上記の実際のカタログで許可された値に制限されます。 ここで – recommendationScoreを送信しないでください。

### 学習者と管理者

学習者のリクエストは、その学習者に表示されるカタログと交差します。IDはこのチェックをバイパスしません。 管理要求には管理コンテキストが使用され、学習者の結果とは異なる場合があります。 このエンドポイントは、すべてのトークンに対して、制限されていないアカウント全体のカタログリストとして記述しないでください。 カタログの「無効」状態またはプレゼンテーションフラグを、学習者の権限結果と混同しないでください。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. 管理者に、学習者のグループのカタログステータス、コンテンツ、内部共有を確認するように依頼します。
3. カタログ内のコンテンツに関する問題の場合にのみ、文書を確認するように作成者に依頼します。

### 例

```http
GET https://learningmanager.adobe.com/primeapi/v2/catalogs?page[offset]=0&page[limit]=10&sort=name
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/catalogs?ids=123,124&sort=-dateUpdated
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### 実例的反応

```json
{
  "data": [
    {
      "id": "123",
      "type": "catalog",
      "attributes": {
        "name": "Engineering Learning",
        "description": "Engineering courses and paths",
        "state": "Enabled",
        "isDefault": false,
        "isListable": true,
        "isInternallySearchable": true,
        "dateCreated": "2026-10-01T10:00:00.000Z",
        "dateUpdated": "2026-11-10T09:00:00.000Z"
      }
    }
  ]
}
```

この省略形の応答では、オプションのフィールドとページ割り付けメタデータが省略されています。 一致する表示されているカタログがない学習者に対しては、空の成功リストが表示されることがあります。 バッチフィルタでは、返されるレコード数が要求されるレコード数よりも少ない場合があります。位置関係を仮定するのではなく、返されるIDと要求したIDを比較します。

### 不正なリクエストと注意事項

サポートされているソートおよび負でないページ値を使用し、IDは10個以下にしてください。 許可リスト外の`sort`値は`FIELD_TYPE_INCORRECT`を返します。 `page[limit]=10`から始めます（`include`を追加する場合は特に）。 エンドポイントのページング手順に従って、追加の結果を取得します。

## エンドポイント2: 1つのカタログのメタデータを取得します。

**GET /カタログ/{id}**

**目的：** 1つのカタログのメタデータを取得します。 **役割：**&#x200B;学習者:readおよび管理者:read。 **データの下に1つのカタログリソースを**&#x200B;返します。 **include/pagination/sort/body:**&#x200B;はこの操作に対して公開されていません。

| パラメーター | 場所 | タイプ | 必須 | 意味 |
| --- | --- | --- | --- | --- |
| id | パス | 文字列 | 可 | APIから取得したカタログID |

学習者トークンと管理者トークンの両方を使用して、カタログの詳細を取得できます。 学習者アクセスは、カタログの共有ルールに従います。 カタログIDを知っていても、そのカタログへのアクセス権は付与されません。

```http
GET https://learningmanager.adobe.com/primeapi/v2/catalogs/123
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

管理者リクエストでは、同じパスとadmin:readトークンを使用します。 成功した場合も同じカタログモデルが返されますが、アクセスコンテキストが異なる場合があります。

**エラー警告：**&#x200B;は、不明またはアクセスできないカタログに対して均一な404を約束しません。 学習者の場合、非表示または不明のカタログは、`ERROR_INTERNAL`や`ERROR_OTHER`などの一般的なエラーを伴うHTTP 400を返します。 この条件は一時的なものではないので、同じ要求を再試行する代わりに、IDまたはカタログの共有を修正してください。 見つからないカタログに対する通常の管理者の詳細要求は、タイトル`Object doesn't exist`のHTTP 400 `OBJECT_DOESNT_EXIST`を返します。 学習者の表示エラーで、タイトル`An internal error occurred`のHTTP 400 `ERROR_INTERNAL`が使用されています。これらは異なる条件です。 応答によって十分な情報が提供される場合は、不正な入力、アクセスできない/欠落したデータ、および一般的な障害を明確に処理します(401)。 IDを調査するのではなく、学習者の/catalogsリストを使用して検索を優先します。

このカタログに属するコンテンツを一覧表示するには、 filter.catalogIdsを指定して/learningObjectsを使用します。この詳細呼び出しでは、すべてのLOが埋め込まれるわけではありません。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. カタログと対象ユーザーを確認するように管理者に依頼します。
3. その役割のカタログリストから返されたIDを使用します。推測されたIDを修正するために共有を広げないでください。

## エンドポイント3: GET /learningObjects

**目的：**&#x200B;学習目標のリストとクエリ。 **役割：**&#x200B;学習者:readおよび管理者:read。フィルターや結果が大幅に異なります。 **返されるデータ配列：** learningObjectリソース、オプションで含まれるリソース、および指定された場合はページ割り当て/メタ。 **既定のLOの種類：**&#x200B;コースのみ。 **本文：**&#x200B;なし。

### 完全なパブリッシュ済みクエリパラメータマトリックス

| パラメーター | タイプ | 必須/デフォルト | 役割 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `include` | string | オプション | 両方 | 各学習目標とともに返される追加の関連リソース（[インクルードを使用して関連情報を取得](#use-include-to-retrieve-related-information)を参照） |
| `page[cursor]` | string | オプション | 両方 | 前のページから返されたカーソル。同じ要求を継続するために使用されます。 |
| `page[limit]` | integer | オプション、`10` | 両方 | 1ページあたりに表示されるレコードの最大数です。 API参照の状態は最大10です。`include`を使用しない場合、より大きなページ（最大100）を使用できます |
| `filter.loTypes` | 配列 | オプション、`"course"` | 両方 | 学習目標のタイプに基づくフィルター。 許可： `course`、`learningProgram`、`jobAid`、`certification` |
| `filter.catalogIds` | 配列 | オプション | 両方 | 結果をフィルターするカタログID |
| `filter.learnerState` | 配列 | オプション | 学習者 | 学習者の状態に基づいてフィルターします。 許可： `enrolled`、`completed`、`started`、`notenrolled` |
| `filter.bookmarks` | ブール値 | オプション | 両方 | しおりに基づいてフィルターするかどうかを指定します。 これを選択した場合、`page[limit]`、`page[cursor]`、`include`を除き、他のフィルターまたはフィールドは適用されません |
| `sort` | string | オプション、`"name"` | 両方 | 結果に適用される並べ替えの種類です。 学習者： `name`、`date`、`dateCreated`、`dateEnrolled`、`-name`、`-date`、`dueDate`、`-dateCreated`、`-dateEnrolled`、`effectiveness`、`rating`、`-rating`、`-recommendationScore`；管理者： `name`、`date`、`-name`、`-date`、`dueDate`、`effectiveness`、`rating`、`-rating` |
| `filter.cityName` | 配列 | オプション | 学習者 | 結果をフィルター処理する正確な都市名 |
| `filter.lo.locationId` | 配列 | オプション | 学習者 | 場所ID（アカウントのデフォルトロケール）でLOをフィルタリングします。 1つ以上の階層パス値（国のみ、国の州、または国の州の市）を受け入れます。 Idは/data/filters?type=structuredLocationsによって返されます。 |
| `filter.announcedGroups` | 配列 | オプション | 学習者 | 結果をフィルター処理するためのアナウンスグループID |
| `filter.skillName` | 配列 | オプション | 学習者 | 結果をフィルタリングする正確なスキル名 |
| `filter.skill.level` | 配列 | オプション | 学習者 | 結果をフィルタリングするための正確なスキルレベル |
| `filter.tagName` | 配列 | オプション | 学習者 | 結果をフィルタリングする正確なタグ名 |
| `language` | 配列 | オプション | 学習者 | 考慮する言語（例： en、fr、ja） |
| `ids` | 配列 | オプション | 両方 | データが要求されている学習目標ID。 このフィールドが指定されている場合、`page[limit]`と`page[offset]`は適用されません。 最大10個のID |
| `filter.duration.range` | 配列 | オプション | 学習者 | コンマで区切られた期間の範囲（例： `filter.duration.range=0-200,300-1200`） |
| `filter.priceRange` | 配列 | オプション | 学習者 | コンマで区切られた価格範囲（例： `filter.priceRange=0-200,300-1200`） |
| `filter.price` | string | オプション | 学習者 | `filter.price=paid`を設定すると有料の学習目標のみが取得され、`filter.price=free`を設定すると無料の学習目標が取得されます。 許可： `free`、`paid` |
| `filter.loFormat` | 配列 | オプション | 学習者 | フィルタとして適用する1つ以上の配信タイプ。 許可： `Activity`、`Blended`、`Classroom`、`Self Paced`、`Virtual Classroom` |
| `filter.jobAidType` | string | オプション | 学習者 | 作業計画書の種類で学習目標をフィルタリングします（フィルタリング作業計画書の場合にのみ適用）。 許可： `AI_COACH` |
| `filter.ignoreHigherOrderLOEnrollment` | ブール値 | オプション | 学習者 | 学習者が登録されている上位のLOに含まれるコースを一覧表示するには、`filter.ignoreHigherOrderLOEnrollment=true`を設定します。 デフォルトはfalseです。学習者が登録されていない上位LOの一部であるコースは表示されません |
| `filter.ignoreEnhancedLP` | ブール値 | オプション、`true` | 両方 | `filter.ignoreEnhancedLP=false`を設定して拡張学習プログラムを一覧表示します。既定値はtrueです |
| `sortLanguage` | 配列 | オプション | 両方 | 言語別に並べ替える検索結果の順序。 nameなどのソートパラメーターとともに使用します。 最大4つの値を渡すことができます |
| `filter.creationDate.range` | 配列 | オプション | 両方 | CreationDate時間範囲フィルター。 配列[startTime, endTime]として渡すことができる時間範囲は1つだけです。開始時刻と終了時刻の両方がISO 8601形式である必要があります |
| `filter.excludeAdaptiveLps` | ブール値 | オプション | 両方 | 検索結果から適応型学習プログラムを除外する |
| `filter.alternateCompleteLo.mode` | string | オプション | 両方 | 代替完了ステータスに基づいて学習目標をフィルタリングします。 許可： `union` （通常の結果と共に代替の完了LOを含む）、`intersection` （代替の完了LOのみを返す） |
| `filter.alternateCompleteLo.exclude` | string | オプション | 両方 | 別の完了結果から学習者状態を除外する。 `filter.alternateCompleteLo.mode`が設定されている場合にのみ適用されます。 許可： `completed` |

配列クエリの値は、通常はカンマで区切ります。 URLエンコーダーを使用します。IDにJSON配列リテラルを送信しないでください。 POSTクエリは、代わりに実際のJSON配列を使用します。

### 並べ替え順序の選択

| 並べ替え | 学習者 | 管理者 |
| --- | --- | --- |
| name / -name | サポート。ローカライズされた名前の動作ではsortLanguageを使用できます。 | 公開/サポートされています。学習者の言語ランキングの動作を想定しないでください。 |
| 日付/ – 日付 | 公開された日付ソートのエイリアス | 最終更新日でソートします。LOリストで許可されている値ではない、リテラルdateUpdatedソートトークンは置き換えないでください。 |
| dateCreated / -dateCreated | 公開。作業計画書がloTypesに含まれている場合は拒否されます。 | Not in the admin sort allowed値 |
| dueDate | 登録済み/開始/完了の明示的なlearnerStateサブセットが必要 | API参照に表示されますが、管理者にはサポートされていません。応答のメタデータにSORT\_FIELD\_NOT\_SUPPORTEDが含まれているため、管理者の有効期限日の順序として使用できません |
| dateEnrolled / -dateEnrolled | 登録済み/開始/完了の明示的なlearnerStateサブセットが必要 | Not in the admin sort allowed値 |
| 有効性 | 公開済み | 公開済み |
| 評価/ – 評価 | 公開済み | 公開済み |
| -recommendationScore | 学習者のみ。関連する推奨機能/データが必要 | 未公開 |

**-dueDate**&#x200B;と&#x200B;**-effectiveness**&#x200B;という命名規則に従って、すべての並べ替えにマイナス記号を追加しないでください。 dueDateまたはenrollment-dateソートの場合、learnerStateを省略するだけでは不十分です。暗黙的な状態セットにはロールが含まれておらず、INCORRECT\_FIELD\_VALUEをトリガーする可能性があります。 filter.learnerState=enrolled,started,completedを使用します。 許可リスト外のソート値は、FIELD\_TYPE\_INCORRECTを返します。

### 役割固有のフィルタリング上の注意事項

- 学習者の検索では、学習者の可視性が尊重されます。 filter.catalogIdsまたはidが提供されるだけで、すべてのアカウントコンテンツが表示されるわけではありません。
- 管理者の学習目標リストの要求で、学習者指向のフィルターは&#x200B;**無視され、拒否されません**。 管理者トークンの場合、`filter.tagName`、`filter.skillName`、`filter.learnerState`、`filter.cityName`、`filter.priceRange`、`filter.duration.range`、`filter.loFormat`および`language`は結果を絞り込みません。そのため、これらに依存するエクスポートは、HTTP 200によってフィルター処理されずに戻ります。 ロールテーブルの管理者パラメーター（`filter.loTypes`、`filter.catalogIds`、`ids`、`sort`、ページングなど）のみが有効になります。 アプリケーションで返されるレコードに他のフィルターを適用します。 フィルターが無効な`filter.learnerState`、`filter.loFormat`、または`filter.price` （タイトル`Field Type incorrect`）と無効な形式の`filter.duration.range` （メッセージ「無効な範囲」）を持つ場合でも、一部の無効な値はHTTP 400で拒否されます。 正しくない形式の`filter.tagName`、`filter.skillName`、`filter.cityName`、`filter.priceRange`、または`language`値が受け入れられ、無視されます。
- **重要：**&#x200B;管理者の学習目標リストの結果を絞り込むには、`sortLanguage`、`filter.creationDate.range`、`filter.excludeAdaptiveLps`、または`filter.alternateCompleteLo.mode` / `filter.alternateCompleteLo.exclude`に依存しないでください。 サポートされている管理者フィルターを使用するか、アプリケーションで許可されている結果をフィルターします。 無効な値（形式の正しくない`filter.creationDate.range`や4つ以上の`sortLanguage`値など）は、オプションに影響がないにもかかわらずHTTP 400で拒否されるため、これらのオプションは必要のないときに管理者の要求から削除してください。
- filter.ignoreEnhancedLPのデフォルトはtrueで、両方のロールに適用されます。 強化された学習プログラムをリクエストするには、 filter.loTypes=learningProgramとfilter.ignoreEnhancedLP=falseを送信します。 それでも、アカウントの権限や機能の可用性は上書きされません。
- filter.ignoreHigherOrderLOEnrollmentは、構成員のコースに対する学習者の検索コントロールです。 親学習プログラムまたは資格認定LOに埋め込まれているコースが存在しない場合は、親登録の状況とこの設定の両方を確認してください。アクセス権限として扱わないでください。
- filter.bookmarks=trueは、個別の個人ブックマークパスを選択し、1つのロールに限定されません。 他のフィルターと組み合わせないでください。 このAPIは、カタログ、learnerState、スキル、タグ、言語、ID、期間、価格、配信タイプ、親学習プログラムまたは資格認定の登録、および適応除外フィルター(`INCORRECT_FIELD_VALUE`)との組み合わせを拒否します。 `filter.loTypes`、`sort`、`filter.ignoreEnhancedLP`などの他のパラメーターは、拒否されずに黙って無視されます。 このパス上のカーソルは数字です。ページは短くすることも空にすることもできます。したがって、カーソルが返されなくなるまで続行します。 この操作はpage\[cursor]を公開します。
- idsは直接参照パスを選択します。 これは、フィルタされた検索交差を要求する方法ではありません。いくつかの検索フィルタ/並べ替えパスはバイパスされます。 最大10個の既知のIDを取得し、返されたIDとエラーを確認します。 応答順序が入力順序と等しいと想定しないでください。 学習者の場合、不明なIDや形式の正しくないIDは、報告されずに結果から自動的に除外されます。 管理者の場合、idは学習者の可視性に対してチェックされず、カーソルは返されません。
- この操作には自由形式のq/queryパラメーターがありません。 フルテキスト検索が必要な場合は、個別にドキュメント化された検索APIを使用してください。ドキュメント化されたフィールドによるPOST /learningObjects/queryフィルターがあり、フリーテキスト検索ではありません。

### フィルターの構文と依存関係

| フィルターファミリー | 正しい解釈 | よくある間違い |
| --- | --- | --- |
| filter.loTypes | コース，学習プログラム，資格認定，作業計画書；デフォルトコース | 4つすべてがデフォルトで返されると仮定するか、learningPathを使用します。 |
| filter.learnerState | 登録済み、開始済み、完了済み、未登録 | 「進行中」や「未登録」などのUIテキストの使用 |
| filter.duration.range | 数値範囲の配列/リスト（例：0 ～ 200,300 ～ 1200）。LO時間は秒単位で示されます。 負の境界は0になり、反転された境界は入れ替えられます；数値以外の値はBAD\_REQUEST 「無効な範囲」を返します | タイムスタンプを渡すか、ライブセッションの壁時計の長さをセルフペースのデュレーションと同じように処理する |
| filter.priceRange | 正確なパラメータのスペル；数値範囲 | 間違ったスペルのフォームfilter.price.rangeの使用 |
| filter.price | 無料または有料 | 表示中の有料品目を購入済みまたは自動登録可能として扱う |
| filter.loFormat | アクティビティ、ミックス済み、教室、セルフペース、バーチャルクラスルーム | 出力loFormat値が公開入力の許容値であると仮定します |
| filter.skillName / filter.tagName | 正確に設定された名前 | 名前を要求するスキルIDを渡す |
| filter.skill.level | 設定されたレベル値 | レベル番号を単独で仮定すると、1つのグローバルスキルレベルが識別されます |
| filter.cityName | 有効な勘定科目市区町村の値 | 都市を発明しています。不明な値は拒否されます。 |
| filter.lo.locationId | Account-default-locale階層値：country, country\|state, country\|state\|city | 教室の名前を渡すか、数値の場所IDを指定します。/data/filters?type=structuredLocationsを使用して値を検索します。 |
| filter.announcedGroups | この学習者が利用できるお知らせグループID | 任意のアカウントユーザーグループに対するフィルターとして扱う |
| 言語 | 学習者の検索で考慮される言語（例： en、fr） | メタデータの移動または認証の変更が行われた場合 |
| sortLanguage | 言語順序の環境設定（最大4つ）。例： fr-FR サポートされていない値は拒否されます | fr\_FRのようなローカライズされたMetadataロケール文字列と混乱させる、または翻訳が作成されると仮定する |
| filter.creationDate.range | 1つの範囲に2つのISO 8601タイムスタンプを収めます。 | 3つ以上の値、無効なタイムスタンプ、反転された境界、または変更後以降のフィルターとして使用されています |
| filter.jobAidType | AI\_COACH。作業計画書に関する問い合わせに有効 | コースクエリがAIコーチジョブエイドに変わることを期待 |
| filter.alternateCompleteLo.mode | 代替完了結果と正常な結果の和または交差 | これを完了変更として扱う |
| filter.alternateCompleteLo.exclude | 完了のみが公開されます。モードも設定する必要があります | モードなしの除外を指定しています |

負でない、整形式の範囲境界を使用して、ローカルで検証します。 一部の不正な値は拒否されますが、一部のフィルター値はロール/パスに応じて正規化されるか、適用されない場合があります。 HTTP 200だけでは、スペルミスやサポートされていないフィルターによってデータが意図したとおりに制約されたことが証明されません。

### 学習者の例

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.catalogIds=123&filter.loTypes=course,learningProgram,certification,jobAid&filter.ignoreEnhancedLP=false&page[limit]=10&include=instances,skills.skillLevel.skill&sort=name
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&filter.learnerState=enrolled,started,completed&sort=dueDate&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.bookmarks=true&page[limit]=10&include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

リストされているコースについて、学習者の個人的な登録を読み取るには、学習目標の詳細リクエスト（エンドポイント4）で`include=enrollment`を使用します。

### 管理者例

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.catalogIds=123&filter.loTypes=course,learningProgram,certification,jobAid&filter.ignoreEnhancedLP=false&sort=-date&page[limit]=10
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?ids=course:77341,learningProgram:9102&include=instances
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

管理者リクエストは、学習者固有の可用性監査ではなく、学習者のみの登録関係は返されません。 関連する学習者のコンテキストを使用するか、または個別にドキュメント化されたその質問の管理者登録/レポート作成操作を使用します。

### 応答と空の結果

各リスト要素は、セクション5のLO構造を使用しています。 含まれるリソースは、タイプとIDで結合されます。 学習者の結果にはカウントが含まれる場合があります。すべての管理リストに同じカウントが含まれていること、またはdata.lengthと常に等しいと仮定しないでください。 成功したページが空の場合は、アクセシブルなコンテンツが一致せず、不正なトークンが存在しない可能性があります。

### 一般的なエラー

許可された値が正しくない、無効なID、IDが多すぎる、ページ割り付けが無効/負である、インクルードパスのエラー、非推奨/アクセスできないloResourcesパス、無効な市区町村/アナウンスフィルター、互換性のないブックマーク、4つ以上のソート言語、無効な日付範囲、適切なlearnerStateを使用していない期日/登録日の並べ替え、サポートされていない作業計画作成日の並べえ。 14章のエラーテーブルと不正リクエストの例を参照してください。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. 管理者に依頼して、カタログ/コンテンツと共有を確認します。
3. 作成者に、公開物、インスタンスの可用性、タグ/スキル、および要求された言語エントリを確認するように依頼します。

## エンドポイント4: 1つのLO定義と選択した関連リソースを取得します

**GET /learningObjects/{id}**

**目的：** 1つのLO定義と選択した関連リソース。 **役割：**&#x200B;学習者:readおよび管理者:read。 このガイドでは、この2つの権限について説明します。 API定義に表示されるその他のロールスコープについては、ここでは説明しません。これらのロールが他の6つの操作を呼び出せるわけではありません。

| パラメーター | 場所 | 必須 | 意味 |
| --- | --- | --- | --- |
| id | パス | 可 | 公開LO ID（例：course:77341） |
| include | クエリ | 不可 | 有効な役割の有効なLO関係パス |

この操作で公開されるリストフィルター、並べ替え、ページ割り当てはありません。 ユーザーIDを追加して読み取った詳細読み取りを、学習者固有の管理者に変換することはできません。

### 学習者の例

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances,instances.badge,skills.skillLevel.skill,enrollment,prerequisiteLOs
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### 管理者例

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances,instances.badge,skills.skillLevel.skill,prerequisiteLOs
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

学習者のアクセス権が表示されているかどうかがチェックされます。 非表示のLOは、隠しレコードが存在するかどうかを表示するのではなく、OBJECT\_DOESNT\_EXISTとして報告される場合があります。 管理者が読み取る操作は、アカウント間ではなく、許可されたアカウント内で行われます。学習者のみのフィールドを含めることで、学習者のみのフィールドが取得されることはありません。

この操作を使用すると、リスト・カードごとに詳細呼出しを1回発行するのではなく、リストの後に選択した詳細ページをロードできます。 設定済みのバッジを検査するには、instances.badgeに従います。**獲得**&#x200B;したバッジを検査するには、このファミリーの外部にあるuserBadgeエンドポイントを使用します。

### 一般的なエラー

ベア数値ID、間違ったプレフィックス/大文字/小文字、間違った形式のLO ID、無効なインクルードパス、過剰な深さのインクルード、間違ったアカウント/領域、不明またはアクセスできないLO、および不十分な役割/スコープ。 LOが見つからないか見えないエラーは、通常RESTスタイル404ではなく、OBJECT\_DOESNT\_EXISTでHTTP 400を使用します。 実際のエラー応答構造の注意事項については、14章を参照してください。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. 目的のカタログ/コンテンツへの学習者のアクセス権を確認するように管理者に依頼します。
3. パブリッシュ、ライフサイクル、および選択したコースまたは学習プログラムインスタンスを確認するように作成者に依頼します。

## エンドポイント5：認証された学習者の関連学習目標を取得する

**GET /learningObjects/{id}/relatedLOs**

**目的：**&#x200B;認証された学習者の関連する学習目標を取得します。 **範囲：**&#x200B;学習者:readのみ **管理者：**&#x200B;は、Swagger API参照ではサポートされていません。 **返されるLOリスト：**、オプションで含まれるリソースおよびmeta.count。

### パラメーター

| パラメーター | タイプ | 必須/デフォルト | 役割 | 意味/許可された値 |
| --- | --- | --- | --- | --- |
| `include` | string | オプション | 学習者 | 各学習目標とともに返すその他の関連リソース |
| `limit` | integer | オプション、`5` | 学習者 | 返される関連LO数の上限 |
| `id` | string | 必須 | 学習者 | 学習者の権限に基づいて、データが要求される学習目標のID |
| `type` | string | オプション、`"recommendations"` | 学習者 | フェッチされる関連LOのタイプ。 `recommendations`は推奨LOを返し、`learningPrograms`は関連する学習プログラムを返します。 許可： `recommendations`、`learningPrograms`、`sourceAlternateLOs` |

### 関連付けモード

| type | 意味 | 依存関係/注意事項 |
| --- | --- | --- |
| おすすめ | 推奨される関連学習目標；デフォルト | 推奨データが存在する必要があります。 候補者は、学習者が参照できる、登録の対象となっている学習目標です。ソースの学習プログラムや資格認定に既に含まれているコースと、別の学習プログラムに埋め込まれている学習プログラムは削除されます |
| 学習プログラム | 関連学習プログラム | 実際に設定された関係と学習者の可視性によって異なり、推奨コンテンツのシノニムではありません。 |
| sourceAlternateLOs | ターゲットLOを完了できる可視ソース代替LO | コースおよびlearningProgramターゲットのみが受け入れられます。 代替完了構成が存在する必要があります。 最大50個の表示可能な代替文字が考慮されます |

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. 管理者に、学習者の可視性と関連する推薦機能を確認するように依頼します。
3. 作成者に、公開済みのアイテム、スキル/タグの割り当て、該当する学習プログラムまたは代替完了設定を確認するように依頼します。

### 例

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=recommendations&limit=5&include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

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

### カウント、制限、空の結果

- page\[limit]ではなく&#x200B;**limit**&#x200B;が上位N個の結果を制御します。 デフォルトは5です。
- このAPIは、要求される制限が大きい場合でも、推奨事項とlearningProgramsの結果を10に制限します。 この操作に対して公開されたカーソル/オフセット要求シーケンスはありません。
- sourceAlternateLOでは、最大50個の表示可能な代替文字が考慮され、同じ無条件の10結果キャップによって制御されることはありません。 このガイドでは、移植可能な最大の上限を大きくしません。小さな正の制限を使用し、大きな代替リストが必要な場合はターゲットの展開を確認してください。
- meta.countは、結果が制限に達する前に計算されます。これは、data.lengthを超える可能性があります。 ソースの代替文字については、アカウント全体のカウント数が網羅的であることの証拠ではありません。
- 関連する候補がないか、表示される候補がない場合、カウント0の空のリストが生成されることがあります。 これは、それ自体で認証の失敗ではありません。 `limit=0`は空のデータリストを返しますが、`meta.count`は候補の数を報告しています。
- 返されたアイテムには、引き続き独自のインスタンス/登録チェックが必要です。 推奨事項は、登録、完了した前提条件、または購入資格ではありません。
- ソース代替LOは&#x200B;**alternateCompletions**&#x200B;とは異なります。これは、LO上での学習者の実際の代替完了関係を表します。

### 不正なリクエスト

形式の正しくないLO ID、不明なタイプ値、無効なソースID、無効なインクルードパス、およびサポートされていないtype=sourceAlternateLOを持つ証明/作業計画書ターゲットは、失敗する可能性があります。 代替ターゲットエラーでBAD\_REQUESTが使用されている場合、代替がサポートされるのはコースと学習プログラムに限られることが説明されます。 不明なソースLO IDは、type=recommendationsに対してHTTP 400 「無効なLoId」を返します。 正の整数制限を使用します。負の制限は、候補が存在する場合に汎用のHTTP 400を返します。これは、すべての結果をリクエストするためにサポートされている方法ではありません。 管理者トークンは、所有者がUIで学習者の役割も持っているため、受け入れられません。

## エンドポイント6: GET /learningObjects/isMemberOfVisibleCatalogs

公開されている&#x200B;**コースID**&#x200B;のバッチの&#x200B;**目的：**&#x200B;では、認証された学習者が見ることができるカタログのメンバーが各コースであるか、共有されている有効なカタログ内で直接であるか、アカウントの既定のカタログを介して各コースを報告します。

**範囲：**&#x200B;学習者:readのみ **管理者：**&#x200B;はサポートされていません。 **これはメンバーシップのみで、完全なLO権限または登録チェックではありません。**

| パラメーター | 場所 | タイプ | 必須 | 規則 |
| --- | --- | --- | --- | --- |
| id | クエリ | パブリックコースのID（コンマ区切り） | 可 | 空ではありません。送信済みIDは最大10個です。各IDには有効なコースが必要です： `<id>`形式 |

include、sort、pagination、body、またはtarget userIdは公開されません。

### リクエスト

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/isMemberOfVisibleCatalogs?ids=course:77341,course:77342
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### 回答：直接マップ

```json
{
  "course:77341": true,
  "course:77342": false
}
```

これは、カタログリソース、LOリソース、またはデータ配列ではありません。 キーの順序は何の意味もない。

### 正確な解釈

- 要求された固有の整形式コースIDは、結果キーとして保持されます。重複するキーは1つに集約されます。
- メンバーではない、見つからない、または別のアカウントに属している有効な形式のIDは、**false**&#x200B;にマップされます。 APIは、メンバシップの結果が見つからなかった場合、キーを削除したりnullを返したりするのではなく、falseを返します。
- この意図的なあいまいさにより、falseは&#x200B;**コースがグローバルに存在しないという証明にはなりません**。
- trueの場合は、コースが公開されているか、現在登録可能か、自己登録可能か、有料か、シートがあるか、登録期限が未定か、前提条件を満たしているか、この学習者がコースを起動できることを証明できません。
- これは、learningProgram、資格認定、作業計画書の一般的なバッチ表示APIではありません。 これらのプレフィックスは、他のLOエンドポイントでサポートされている場合でも拒否されます。

### 検証順序と一般的な不良要求

1. IDが見つからない場合は、必須パラメータエラーとして拒否されます。 ids=は無効/空の入力として明示的に拒否されます。
2. APIは、各IDの形式とタイプを確認する前に、重複する値を削除します。 不正な形式のトークンまたはコース以外のプレフィックスが、バッチサイズの検証の前に拒否されます。
3. IDキャップは、送信されたカンマ区切りのIDをカウントします。 重複を含め、**送信済みリスト**&#x200B;を10以下に維持します。重複除去を使用して上限を回避しないでください。
4. その場合のみ、呼び出し元のアカウントと学習者のコンテキストでカタログメンバーシップが解決されます。

| 不正なリクエスト | なぜそれが間違っているのか |
| --- | --- |
| ?ids=\[&quot;course:77341&quot;,&quot;course:77342&quot;] | JSON配列構文がクエリリスト形式ではありません。角かっこ/引用符が正しくないトークンになります。 |
| ?ids=77341 | 公開コースのプレフィックスがありません |
| ?ids=learningProgram:9102 | 他の場所に有効なLOファミリーがありますが、このコースのみのエンドポイントではサポートされていません |
| ?ids=course:77341,,course:77342 | トークンが空か、形式が正しくありません。カンマを2回生成しないでください。 |
| 送信された値が10を超えています | 重複が存在する場合でもバッチ・キャップ |
| Add userId=someoneElse | ターゲットユーザーパラメーターは公開されません。これにより、認証された学習者が変更されることはありません |

URL/クエリビルダーを使用して、検証したIDをコンマで結合します。 リクエスト400全体を、すべてのコースがfalseに設定されているマップではなく、入力エラーとして扱います。 失敗したコールを、作成された正常なfalseマップと置き換えないでください。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. 管理者に、カタログメンバーシップ、有効ステータス、共有、学習者のデフォルトカタログルートを確認するように依頼します。
3. コースのIDを確認します。メンバーシップは、公開や登録が可能かどうかを保証するものではありません。

## エンドポイント7: POST /learningObjects/query

**目的：** JSON本文のフィルターを使用して、読み取り専用の学習者LOクエリを実行します。 これは、GET URLに対して扱いにくい、または長すぎる複雑なフィルターおよびペイロードで役立ちます。 新しく作成されたリソースではなく、学習者GETリストと同じLOリソースファミリーを返します。

**範囲：**&#x200B;学習者:readのみ **管理者：**&#x200B;はサポートされていません。 サポートされている管理者クエリについては、GET /learningObjectsと管理者パラメーターセットを使用してください。 この操作に管理者トークンを送信しないでください。管理者エクスポートが必要になります。

### URLパラメーターと本文フィールド

| 対象 | 名前 | ルール |
| --- | --- | --- |
| URLクエリ | include, page\[cursor], page\[limit], sort | これらのコントロールをURLに配置します。 URLの値は、本文で一致する値を置き換えます |
| JSON本文 | ドット形式のフラットなフィルターキー、ID、言語、sortLanguage、サポートされている複雑なフィルター | フィールド自体が文字列でない限り、コンマ区切りの文字列ではなく、実際のJSON配列/ブール値/オブジェクトを使用します |
| ヘッダー | Authorization, Accept, Content-Type | セクション4のメディアタイプを使用します。 |

**本文はフラットなJSONオブジェクトであり、JSON:API data/type/attributes応答構造ではありません。** filter.catalogIdsという名前のプロパティは1つのリテラルキーです。ネストされたフィルターオブジェクトに変換しないでください。

APIではbodyはオプションです。フィルターがないので、デフォルトのLOタイプとしてコースを含めたデフォルトとなります。 拒否される不明なボディキーに依存しない。 フィールドのスペルミスやボディのラップが正しくないと、意図したフィルターを一部のデプロイでサイレントに適用できない場合があります。

例に示すように、学習オブジェクトクエリをフラットなJSONオブジェクトとして送信します。 URLに`include`、`sort`、`page[cursor]`および`page[limit]`を挿入します。 `data.attributes`ラッパーや`pageLimit`という名前の本文フィールドを使用して、このクエリを制御しないでください。

### メインフィルターフィールド

共有学習者のGETフィルターは、セクション9で説明されている意味と制約を保持します。 主なJSONフォームは次のとおりです。

| 本文キー | JSON型 | 値/ルール |
| --- | --- | --- |
| filter.loTypes | 文字列配列 | course, learningProgram, certification, jobAid; defaults to course |
| filter.catalogIds | 文字列配列 | 学習者のアカウント/コンテキスト内のカタログID |
| filter.learnerState | 文字列配列 | 登録済み、開始済み、完了済み、未登録 |
| filter.bookmarks | ブーリアン | trueの場合は、個別のしおりのパスが選択されます。他のフィルターと結合しないでください |
| filter.cityName | 文字列配列 | 有効なアカウントの市区町村名 |
| filter.lo.locationId | 文字列配列 | structuredLocationsからの階層位置の値 |
| filter.announcedGroups | 文字列配列 | この学習者が利用できるお知らせグループID |
| filter.skillName | 文字列配列 | 正確に設定されたスキル名 |
| filter.skill.level | 文字列配列 | スキルレベル（例： \[&quot;2&quot;]） |
| filter.tagName | 文字列配列 | 正確に設定されたタグ名 |
| 言語 | 文字列配列 | 言語の値を検索します(例： \[&quot;en&quot;,&quot;fr&quot;] |
| id | 文字列配列 | 最大10個のパブリックLO ID。任意検索の交差ではなく、直接検索 |
| filter.duration.range | 文字列配列 | 期間の数値範囲（例： \[&quot;0-200&quot;,&quot;300-1200&quot;]） |
| filter.priceRange | 文字列配列 | 数値価格範囲（例： \[&quot;0-200&quot;]） |
| filter.price | 文字列 | 無料または有料 |
| filter.loFormat | 文字列配列 | アクティビティ、ミックス済み、教室、セルフペース、バーチャルクラスルーム |
| filter.jobAidType | 文字列 | AI\_COACH；作業計画書で有効 |
| filter.ignoreHigherOrderLOEnrollment | ブーリアン | 親学習プログラムまたは資格認定内のコースを学習者の検索に表示するかどうかを制御します |
| filter.ignoreEnhancedLP | ブーリアン | デフォルトはtrue、拡張学習プログラムを含める場合はfalse |
| filter.excludeAdaptiveLps | ブーリアン | サポートされている学習者検索で適応型学習プログラムを除外 |
| filter.excludeIgnoredRecommendations | ブーリアン | 学習者が無視した推奨LOを除外 |
| filter.creationDate.range | 2つのタイムスタンプ文字列の配列 | ISO 8601の開始/終了。これはインクリメンタル変更日チェックポイントではなく、作成時刻です。 |
| sortLanguage | 文字列配列 | 最大4つの言語順序の値 |
| filter.alternateCompleteLo.mode | 文字列 | 和集合または交差 |
| filter.alternateCompleteLo.exclude | 文字列 | 完了のみ。モードが必要 |

### 複雑なフィルターと依存関係

| 本文キー | シェイプ | ルール/注意事項 |
| --- | --- | --- |
| filter.authors | authorIdとauthorTypeを持つオブジェクトの配列 | 内部または外部を使用します。 文字列のリストではなく、作成者オブジェクトを送信します。 このAPIは、1つのリクエストで内部と外部の作成者の混在を拒否します(INCORRECT\_FILTER) |
| filter.recommendationProducts | 製品オブジェクトの配列 | パブリックな例では、名前とレベルを使用します。有効な設定済みの条件が必要です |
| filter.recommendationRoles | ロールオブジェクトの配列 | パブリックな例では、名前とレベルを使用します。有効な設定済みの条件が必要です |
| filter.advanced.catalogLabel | カタログラベル値識別子の配列の配列 | ORは行内、ANDは行間で使用されます。ラベルが存在し、使用されている必要があります。 |
| filter.advanced.tagName | 正確なタグ文字列の配列の配列 | OR行の中、AND行の間 |
| filter.availability | 文字列配列 | seatAvailableおよび/またはwaitlistAvailable；最大2つの値。 空室状況が予約席または登録トランザクションではありません |
| filter.session.range | 文字列配列 | ISO 8601では、各値は開始時刻と終了時刻をアンダースコアで結合します(startTime_endTime)。 終了は開始より後でなければならず、開始は過去のものであってはならず、2つは最大365日離れていてもかまいません；そうでない場合、リクエストはBAD\_REQUESTを返します。 テストアカウントに依存する前に、テストアカウントで正確なタイムスタンプ形式を確認してください。 |

高度なタグ/ラベルの検証では、任意の行&#x200B;**に最大** 10個のAND行&#x200B;**と** 20個のOR値を使用できます。 空でない行を使用します。外側の配列は、カタログではなく条件をグループ化します。 例えば、\[\[A,B],\[C,D]]は&#x200B;**（AまたはB）および（CまたはD）**&#x200B;を意味します。

`filter.effectiveModifiedDate.fromDate`と`filter.effectiveModifiedDate.toDate`を学習者同期ショートカットとして使用しないでください。 これらは受け入れられますが、学習者のクエリには適用されません。したがって、変更されたレコードのみを取得するわけではありません。 新しいスキャンまたは個別にサポートされている同期ワークフローを使用します。

エンドポイントとロールについて説明されているパラメーターのみを使用してください。 書式が指定されていないフィルターを使用する前に、Swagger APIのリファレンスを確認するか、Adobe Learning Managerサポートにお問い合わせください。

### コースを検索

[地域のSwagger API参照](#test-in-the-swagger-api-reference)の&#x200B;**学習者**&#x200B;ビューで、このリクエストを開始してください。 登録学習者として認証します。 クエリフィールドに`page[limit]`と`sort`を入力し、JSONのみを本文フィールドにペーストします。 この最初のクエリでは、カタログID、タグ、またはその他のアカウント固有の値は必要ありません。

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

応答に、その学習者が利用できるコースが一覧表示されます。 空のリストは、学習者が一致するコースや利用できたコースがないことを意味します。 フィルタリングされたクエリをテストするには、`"filter.catalogIds": ["123"]`を同じJSONオブジェクトに追加し、同じ学習者の`GET /catalogs`によって返されたIDで`123`を置き換えます。

### 詳細および/またはタグ

残りの例では、同じPOSTエンドポイントと学習者アクセスを使用します。 一度に1つのJSON本文をペーストします。 サンプルタグ、ラベルID、作成者IDを同じアカウントの値に置き換えます。

```json
{
  "filter.loTypes": ["course"],
  "filter.advanced.tagName": [
    ["Security", "Privacy"],
    ["Foundation", "Intermediate"]
  ]
}
```

学習者の可視性に応じて、コースマッチング（セキュリティまたはプライバシー）と（基礎または中級）が必要になります。 タグを作成したり、コースを変更したりすることはありません。

### 詳細なカタログラベル

```json
{
  "filter.loTypes": ["course", "learningProgram"],
  "filter.ignoreEnhancedLP": false,
  "filter.advanced.catalogLabel": [
    ["catalogLabel:1934_3990", "catalogLabel:1934_3991"],
    ["catalogLabel:1934_3992"]
  ]
}
```

上記のラベル識別子は、アカウントの既存のIDではなく、公開例の書式を示しています。 有効な値を検出し、カタログラベルが設定され使用中であることを確認します。 学習者がコースを他の方法で取得できる場合でも、ラベルクエリが失敗することがあります。

### 作成者と可用性の例

作成者でフィルターするには、実際の作成者IDと一致する`authorType`を使用します。 すべての作成者に対して同じタイプの要求を維持します。

```json
{
  "filter.loTypes": ["course"],
  "filter.authors": [
    {"authorId": "123", "authorType": "Internal"},
    {"authorId": "124", "authorType": "Internal"}
  ]
}
```

```json
{
  "filter.loTypes": ["course"],
  "filter.loFormat": ["Classroom", "Virtual Classroom"],
  "filter.availability": ["seatAvailable", "waitlistAvailable"]
}
```

この可用性例は単独で使用します。 管理者または作成者に、学習者がシートまたはキャンセル待ちリストを持つ教室またはバーチャルクラスルームコースにアクセスできることを確認するように依頼します。 有効な要求は一致を返しません。

### POSTクエリのページ割り付け

すべてのページで元のフィルター本文を維持し、同じ並べ替え/含める設定を維持します。 応答の次のリンクからカーソルを展開し、そのカーソルを使用してPOST URLを再構築します。 GETとしてリンクをフォローし、誤って体を失うことはありません。

結果を保存する場合は、レコードをタイプとIDで一致させ、応答エラーを確認し、同じレコードを2回保存しないようにします。 ページ割り付けによって、永続的なスナップショットが提供されたり、各レコードが正確に1回表示されることが保証されたりすることはありません。

### 一般的なエラー

間違ったロール/スコープ、間違った形式のJSON、間違った体型、間違ったJSON値の型、無効なLOタイプ/状態/価格/配信可能な値、過剰なIDバッチ、非推奨のリソースパス、無効な都市/アナウンスフィルター、混合した作成者のタイプ、利用できないラベルアクセス、サイズが大きいAND/OR式、多すぎるソート言語、無効な日付/セッション範囲、無効な可用性値、互換性のないブックマークフィルター。

### リクエストエラーの解決

1. 応答の状態/メッセージを確認し、[エラーのトラブルシューティング](#troubleshoot-errors)の一致する手順に従います。 エンドポイントのアクセス許可を確認し、再試行する前に例を要求してください。
2. クエリーで使用するカタログ・アクセス、ラベル、場所、通知グループを確認するよう管理者に依頼します。
3. 作成者に、作成するコンテンツのタグ、スキル、出版物、言語の設定を確認します。

## エラーのトラブルシューティング

リクエストで返されたHTTPステータスとエラー情報を確認します。 エラー応答には、HTTPステータス、`title`、および詳細を含む`source.info`メッセージが含まれています。 `code`フィールドは、タイトルが`Object doesn't exist`の場合にのみ返されます。いくつかの応答では、`meta`または`errors`の詳細が追加されます。 状態と`title`を以下の手順に一致させてください。

リクエスト検証エラーは通常HTTP 400を使用し、API役割チェックはHTTP 401を使用します。 サービス障害は、HTTP 503を含むその他のステータスを返すことがあります。5xxごとにゲートウェイのみの応答として分類しないでください。 実際のHTTPステータスと使用可能なエラーフィールドをInspectします。

>[!IMPORTANT]
>
>再試行前に、特定できる検証エラーを修正します。 一般的なHTTP 400は、それ自体が原因を特定するものではありません。そのようなすべての障害が永続的なものであると仮定するのではなく、メッセージとターゲットの設定を検査します。

### アクセストークンまたはサインインの問題（HTTP 401、タイトル`Unauthorized Access`または`Execution Error`）

1. 要求に`Authorization: Bearer <access-token>`が含まれていること、およびトークンが正しい地域アカウントに属していることを確認してください。 サポートされているOAuthフローで期限切れのトークンを更新します。
2. **統合管理者**&#x200B;に依頼して&#x200B;**アプリケーション**&#x200B;を開き、アプリケーションを選択して、学習者または管理者の権限を確認してください。 **管理者**&#x200B;に連絡して、アプリケーションを承認するユーザーが必要な役割とアクティブなアカウントを持っていることを確認してください。
3. トークンを使用して`GET /user`を呼び出し、元の要求を繰り返す前にサインインしたユーザーを確認します。 作成者は、トークンの問題を解決するためにコースコンテンツを変更する必要はありません。

### アプリケーションはこの操作を使用できません（HTTP 401またはHTTP 403）

1. エンドポイント権限テーブルを確認します。 URLでユーザーIDを変更しても、学習者トークンが管理者トークンにはなりません。 エンドポイントが必要とするロールと権限が一致しないトークンは、HTTP 401で拒否されます。
2. **統合管理者**&#x200B;に依頼して、**アプリケーション**&#x200B;でのアプリケーションのアクセス許可を確認してください。 **管理者**&#x200B;に依頼して、**ユーザー**&#x200B;で意図するユーザーの役割と、この統合に対して承認されたアクセス権を確認してください。
3. そのロールでサポートされている操作を使用します。 エンドポイントの制限を回避するためだけに、より広範な学習者アクセスを許可したり、カタログの共有を変更したりしないでください。

### レコードが利用できません（HTTP 400;タイトル`Object doesn't exist`）

1. 地域のホストとアカウントを確認し、許可されたリスト応答からIDをコピーします。 完全なIDと正しいリソースタイプを使用します。 存在しないレコードまたは非表示のレコードは、404ではなくHTTP 400を返します。
2. **管理者**&#x200B;に、ユーザーまたは項目がアカウントに存在し、学習者が意図したアクセス権を持っていることを確認するように依頼します。 カタログコンテンツについては、**カタログ/コンテンツ**&#x200B;を確認し、カタログの状態を確認して、適切なユーザーグループと&#x200B;**社内で共有**&#x200B;してください。
3. **作成者**&#x200B;に、コンテンツが公開されていること、および目的のインスタンスが利用可能であることを確認します。 レコードが意図的に削除された場合、レコードが廃止された場合、またはその学習者と共有されていない場合は、同じIDを再試行するのではなく、適切な使用可能なレコードを使用します。

### 必要な情報がありません（タイトル`Data object missing`、`Field Missing`、`Missing Param`、または`Missing Parameter`）

1. リクエストとエンドポイントの例を比較します。 必要なパス/クエリ値を指定し、`POST /learningObjects/query`の場合はフラットなJSON本文を指定してください。
2. コースまたはインスタンスの情報が不足している場合は、**作成者**&#x200B;または&#x200B;**管理者**&#x200B;に連絡して、目的のコンテンツとインスタンスを確認してください。
3. 訂正した要求を送信します。 パラメーターまたは本文フィールドが省略されているだけの問題の場合、UI設定の変更は必要ありません。

### 値またはデータ型を使用できません（タイトル`Field Type incorrect`または`Incorrect field value`、または別のHTTP 400）

1. エンドポイントテーブルのフィールド名、大文字・小文字、許可される値、およびJSON型を確認します。 数値を数値として、ブール値を`true`または`false`として、IDを文字列として送信します。
2. 値がアカウント設定から取得されている場合は、**管理者**&#x200B;にフィールド名と許可された選択を確認するように依頼してください。 コース、モジュール、スキル、またはインスタンスを指している場合は、**作成者**&#x200B;に対して、項目が意図したとおりに設定されていることを確認してください。
3. 適切な読み取りAPIを介して新しいIDを取得し、リクエストが修正されたら再試行します。 関連のないアカウント設定を変更して、無効な値を渡さないでください。

### 関連情報のパスが使用できません（タイトル`Model path doesn't exist`）

1. `include`を削除し、基本呼び出しが成功したことを確認します。 エンドポイントとロールが`include`をサポートしていることを確認してください。
2. 応答関係とSwagger API参照のモデルを使用して、一度に1つの関係を追加します。 リレーションシップ名のみを使用してください。`data`、`included`、属性名、またはIDは使用できません。
3. パスは有効ですが、関連する値が空の場合は、**作成者**&#x200B;に連絡して、該当するスキル、バッジ、インスタンス、またはコンテンツの関連付けを確認してください。 **管理者**&#x200B;に連絡して、アクセスを確認してください。 構成の変更によって、サポートされていないリレーションシップ名を有効にすることはできません。

### インクルードパスが長すぎます（タイトル`Model path too long`）

1. カンマで区切られた各インクルードパス内のドットで区切られた関係名をカウントします。 各パスは7つのセグメント内に収めてください。
2. 長いリクエストを、より小さいincludeおよび個別にサポートされるdetail呼び出しに分割します。 同じアカウントとユーザー権限を維持する。
3. パスの長さに対して、管理者UIや作成者UIを変更する必要はありません。 短いリクエストでも関連アイテムを取得できない場合は、アクセスを個別に確認します。

### 指定されたIDが多すぎます（タイトル`Bad request. Check url, params and headers`; `source.info`：一度に渡すことができるIDの最大数は10です）

1. 重複を含め、送信されたIDをカウントします。 各リクエストを最大10個のIDにし、エンドポイントに必要な正確なリスト形式を使用します。
2. カンマで区切られたクエリリストから空のエントリ、角かっこ、引用符を削除します。 実際のJSON配列は、リクエスト本文が想定する場所にのみ保持してください。
3. 大きなルックアップをバッチに分割します。 管理者や作成者の設定なしでは、この要求の制限は増加しません。

### 要求されたページサイズが大きすぎます（タイトル`Page limit exceeded`）

1. `page[limit]=10`を設定して再試行してください。 `include`の要求は、1ページあたり10レコードに制限されています。
2. 後続のページを読み取る際に、同じロール、フィルター、サポートされている継続の値を維持します。 `include`を含まない大きなページを使用する前に、Swagger APIの参照を確認してください。
3. 管理者や作成者がコンテンツの設定を変更する必要はありません。

### 選択したフィールドが認識されません（タイトル`Incorrect field key`または`Incorrect field value`）

1. `fields[resourceType]`とSwagger APIの参照で選択したフィールド名を確認してください。 属性は`attributes`から読み取られます。これは自動的には`include`リレーションシップではありません。
2. 移動されたコンテンツが見つからない場合は、**作成者**&#x200B;にコースや学習プログラムの言語を確認するよう依頼してください。
3. 選択範囲を修正するか削除して、標準応答を確認してください。 スペルミスやリソースタイプのエラーは、学習者の権限を変更するのではなく、リクエストで修正する必要があります。

### 選択した並べ替え順序はサポートされていません（タイトル`Incorrect sort field`、`Sort field not supported`、`Incorrect field value`、または`Field Type incorrect`）

1. エンドポイントおよびロールに対して、リストされたソート値のいずれかを使用します。 許可リスト外の並べ替え値は、タイトル`Field Type incorrect`を返します。 すべてのソートが先頭のマイナス記号をサポートしていると仮定したり、すべての学習目標タイプで機能すると仮定しないでください。
2. 登録済み/開始/完了していない`dueDate`または`dateEnrolled` `filter.learnerState`はタイトル`Incorrect field value`を返し、`dateCreated`と`jobAid`はタイトル`Incorrect sort field`を返します。 サポートされている学習者の期日または登録日で並べ替える場合は、適切な登録済み/開始/完了フィルターを使用します。 **管理者**&#x200B;に学習者の登録を確認するよう依頼し、**作成者**&#x200B;に対して想定日付がない場合に関連するインスタンスの日付を確認するよう依頼します。
3. サポートされていない組み合わせについては、サポートされている並べ替えの種類を選択してください。 コースの期限を変更しても、そのエンドポイントまたは役割で利用できない並べ替えは有効になりません。

### フィルターを組み合わせることができないか、フィルター値が拒否されています（タイトル`Incorrect filter`、`Field Unexpected`、`Incorrect field value`、または`Bad request. Check url, params and headers`）

1. 基本的な呼び出しから開始し、フィルターを1つずつ追加します。 ID、ブックマーク、作成者タイプ、学習者の状態に関するエンドポイントルールに従います。 タイトルは領域を示します。内部と外部の作成者が混在すると`Incorrect filter`が返されます。`filter.availability`と4つ以上の`sortLanguage`の値が`Incorrect field value`を返します。不明な市区町村、アナウンスグループ、ラベル、タグ、形式の正しくない期間、IDの問題、負のページング値、または無効な日付範囲は`Bad request. Check url, params and headers`を返します。
2. **管理者**&#x200B;に、ユーザーグループ、アナウンス配信者、ラベルなど、フィルターで使用されるアカウント値を確認するように依頼します。 **作成者**&#x200B;に、関連するタグ、スキル、または作成者の割り当てを確認するように依頼します。
3. 互換性のない選択には個別の要求を使用します。 UI設定では、サポートされていないフィルターの組み合わせを有効にすることはできません。

### リクエスト本文、メソッド、またはヘッダーが正しくありません（HTTP 400、その他のHTTPステータスも発生する可能性があります）。

HTTP 400では、`Method Not Supported`、`Unsupported Media Types`、`Missing Parameter`、または`Invalid format supplied for attributes/body, please check your input payload`を使用できます。 返されたタイトルと情報に従ってリクエストを修正します。

1. HTTPメソッド、URL、`Accept`ヘッダー、およびエンドポイントの要求例を確認してください。 POSTクエリには、必要なコンテンツタイプと有効なJSONを使用します。
2. クエリパラメーターをJSON本文に移動したり、POSTクエリのフラット本文に`data`ラッパーを追加したりしないでください。
3. 作成者や管理者のコンテンツを変更する必要はありません。 メソッド、ヘッダー、または本文を書き換える場合にのみ、**統合管理者**&#x200B;にプロキシまたはミドルウェアの確認を依頼してください。

### リクエストが制限されています(HTTP 429)

1. 要求を一時停止し、返された`Retry-After` （待機する秒数）に従います。 調整された要求は、本文`{"message":"429 Too many requests"}`とヘッダー`Retry-After`、`x-rate-limit`、および`x-burst`を含むHTTP 429を返します。標準のエラー形式は使用されません。 [アドバタイズされた要求レート](#advertised-request-rates)のレートは参照ラベルであり、適用される制限は異なる場合があります。
2. **統合管理者**&#x200B;に、同じアカウントを使用している並列ジョブ、繰り返しポーリング、およびその他のアプリケーションを確認するように依頼します。 並列要求を減らし、サポートされる制限内でページングまたはバッチを使用します。
3. 制限遅延で再試行してください。 作成者は学習コンテンツを変更する必要はありません。

### 要求を完了できませんでした（タイトル`An internal error occurred`、またはHTTP 5xx）

1. 応答ステータス、エラーメッセージ、および要求IDを記録します。 診断を共有する前に、トークン、シークレット、署名済みURL、個人データを削除します。
2. HTTP 5xx応答の場合は、短い制限待ち時間を置いてから再試行してください。 タイトル`An internal error occurred`のHTTP 400 （たとえば、非表示または不明のカタログに対する学習者のリクエスト）の場合、IDまたは共有の設定を修正してください。リクエストを変更せずに繰り返しても役に立ちません。 予期しないエラーが発生した場合も、タイトル`Generic Error. Check your input.`のHTTP 400が返される可能性があります
3. メッセージでコンテンツの問題が特定されたら、**管理者**&#x200B;にターゲットレコードを確認するように依頼し、**作成者**&#x200B;に関連するコンテンツを確認するように依頼します。 問題が解決しない場合は、墨消しされたリクエストと回答をAdobe Learning Managerサポートにお問い合わせください。

### 学習者の結果にカタログまたはコースがありません

1. `GET /user`で発信者を確認します。 簡単なクエリで開始し、目的の`filter.loTypes`を要求し、拡張された学習プログラムが必要な場合は`filter.ignoreEnhancedLP=false`を使用します。
2. **管理者**&#x200B;に対して、**カタログ/コンテンツ**&#x200B;を確認し、カタログが有効であることを確認し、学習者の実際のグループについて&#x200B;**内部共有**&#x200B;を確認するように依頼します。 また、デフォルトのカタログと、アクセスを提供するその他のカタログも確認してください。
3. **作成者**&#x200B;に、コースまたは学習プログラムが公開されていること、および対象のインスタンスが利用可能であることを確認します。 意図した設定が保存された後も学習者のリクエストを繰り返します。管理者の結果は学習者プレビューではありません。

### 表示されているコースは次の場所に登録できません：

1. 意図するコースとインスタンスを読みます。 `true`のカタログメンバーシップの結果では、登録が可能かどうかが確認されません。
2. **管理者**&#x200B;に、学習者の既存の登録、インスタンスの利用可能性、人数制限、期日、および有料アクセスや承認のワークフローを確認するように依頼します。
3. **作成者**&#x200B;に、コース設定で登録の種類と必要な前提条件を確認するように依頼します。 これらの設定には、サポートされている登録フローを使用します。カタログまたは表示呼び出しでは、これらの設定をバイパスしないでください。

### カタログラベル、場所、アナウンスフィルターが拒否される

1. アカウントで使用可能な値を使用します。 テスト中に正確なフィルター名を確認し、関連のないフィルターを削除してください。 詳細なラベル/タグの場合、ANDグループを10個、グループごとに20個の選択肢から選択してください。
2. **管理者**&#x200B;に、構成されたカタログラベル（**設定/カタログラベル**）と、ラベルが表示されているか（**設定/一般/カタログラベルを表示**）、または要求に関連する教室の場所とアナウンスの配信先を確認するように依頼します。
3. タグまたはスキルフィルターの場合は、**作成者**&#x200B;に対して、コンテンツに割り当てられているタグとスキルを確認するように依頼します。 リクエストに含まれている不明な値を修正します。コースを変更しても、サポートされていないフィルターは有効になりません。

### 応答の例

HTTPステータスと応答の詳細を使用して、適切なトラブルシューティング手順を選択します。 次の例は、エラー応答を示しています。 空の正常な応答は、JSONとして解析する必要はありません。

```json
{
  "status": "BAD_REQUEST",
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {"info": "course:77341"}
}
```

## &#x200B;15. 重要な使用上の注意

1. **カタログタグは、単一のアクセス許可モデルではなく、操作をグループ化します。** 学習者と管理者のサポートは4つ、学習者のみサポートは3つです。 トークンの変更時に役割マトリックスを再確認してください。
2. **既定のLOクエリでは、コースのみが返されます。** 不完全に見えるカタログには、filter.loTypes値がないことがよくあります。
3. **学習プログラムは、学習パスのAPI名です。** UIの命名規則で、learningProgramを維持しているリソースのID、パラメーターで許可された値、またはloTypeの名前が変更されない。
4. **既知のIDはアクセスを許可しません。** 学習者IDクエリは表示フィルター処理されるため、詳細の読み取りによって、非表示のLOが存在しないことが報告される場合があります。
5. **メンバーシップ、可視性、資格、および消費は、個別のチェックです。** membership=trueのみを登録または起動を有効にする理由として使用しないでください。
6. **メンバーシップはコース専用であり、意図的にfalseであいまいになっています。** 不明なアカウントIDやその他のアカウントIDでは、コースが存在するかどうかが明らかになりません。
7. **管理者の回答は学習者のプレビューではありません。** 個人登録と一部の学習者フィールドは、管理モデルで公開されません。
8. **パブリケーションはインスタンスの可用性ではありません。** 登録の期限、リタイアメントポリシー、シート、承認、有料アクセス、前提条件、およびコースインスタンスの状態は、引き続き適用されます。
9. **カタログの表示には、複数のルートを指定できます。** カスタムカタログを変更した後は、デフォルトのカタログ、別の共有カタログ、既存の学習者の登録で違いが説明されます。
10. **削除は構成可能です。** パブリックUIドキュメントには、登録済み学習者がアクセスを保持するかどうかを制御する&#x200B;**Retire**&#x200B;設定が記述されています。
11. **カタログフラグは置き換えできません。** enabled、listable、internal searchable、defaultはそれぞれ異なる内容を記述します。1つのbooleanから認可を構築しないでください。
12. **翻訳は暗黙的に示されません。** ロケールに対してメタデータを作成する必要があります。言語フィルタリングとsortLanguageでは移動されません。
13. **LO名はローカライズされた属性です。** カタログにフラット名が含まれていても、LOでフラット属性.name検索が正しくありません。
14. **公開されたページサイズのテキストと実際の動作が異なります。** 10個は移植可能に使用してください。大きい場合は含めないページ（最大100個）がアカウントでの確認とフォールバックが必要です。 includeを追加すると、以前に有効だったページサイズが失敗することがあります。
15. **バッチIDの上限は10のままです。** 含めないページが大きくなっても、バッチ参照の許容値は大きくなりません。
16. **明示的ID検索は、フィルター検索と同等ではありません。** そのパスに適用される他のすべてのフィルターや並べ替えに依存しないでください。
17. **カーソルは継続トークンであり、サブスクリプションではありません。** 永続的な増分同期、安定したスナップショット、またはアカウント全体の削除フィードは確立されません。
18. **POSTページのページ割り付けでは、POST本体を保持する必要があります。** 次のリンクは、元のフィルターペイロードの置き換えではありません。
19. **関連するLOは上位N個です。ページ分割されたカタログではありません。** カウントが返された配列を超える可能性があります。結果は関連するデータと可視性によって異なります。
20. **存在しないか空の値が正常です。** **\[enforced]**&#x200B;とマークされているフィールドを含む、関連する未解決のレコードが存在しないか、NULLまたは空であるか、確認してください。
21. **LOリソースをリストに無差別に含めることはできません。** loResourcesのパスは非推奨か、アクセスできません。サポートされている操作をターゲットとして使用してください。
22. **一部の管理パラメーターがアドバタイズされていますが、フィルターとして適用されていません。** 完全なレポートをアサートするために使用する前に9.3を参照してください。無効な値は拒否されます。
23. **HTTP 200は全体の成功基準ではありません。** Inspectのメタデータ/リソースエラー、次のリンク、および要求されたIDの欠落。
24. **HTTP 400は、形式が正しくない構文ではありません。** これは、非表示または不足しているリソースまたは一般的なエラーを表す場合があります。 エラー応答の図形が均一ではありません。
25. **画像/起動リンクは、セキュリティで保護することも、一時的に保護することもできます。** 一部のメディアURLは署名されています。 永続的なパブリックアセットとして保持したり、クエリ署名を削除したりしないでください。
26. **リストおよび詳細の読み取りは、異なる時間に変更される可能性があります。** コンテンツの更新、グループの変更、インデックス作成、キャッシュにより、一時的な不一致が発生する場合があります。 詳細を読み直し、結果を比較します。ここでは、更新に関する固定のコミットメントは公開されていません。
27. **読み取り専用APIは、無制限のデータ再利用を意味しません。** キャッシュ/書き出し時には、学習者ライセンス、オーディエンスの可視性、プライバシー、コンテンツの使用権限を尊重します。
28. **コンテンツの読み取りは書き込みAPIではありません。** POSTクエリでは、何も作成、登録、公開、共有、審査、または完了しません。

### UIビヘイビアーとAPIビヘイビアー

| UI観察 | APIの解釈 | 正しい統合対応 |
| --- | --- | --- |
| 管理者にはコースが表示されますが、学習者リストには表示されません。 | コンテキスト、公開/共有、インスタンス/リタイアメントポリシー、検索の鮮度が異なる | テストを行う学習者とテストし、設定を確認します |
| コースがカタログに表示されます | メンバーシップは、そのビューで確立されますが、必ずしもセルフ登録の権限ではありません | Inspect LO/インスタンス/登録ポリシー |
| 学習プログラムはUIには表示されますが、デフォルトのクエリには表示されません | デフォルトのloTypes=courseおよびignoreEnhancedLP=trueでは、目的のタイプ/バリアントを非表示にすることができます | loTypesと拡張プログラムの動作を明示的に設定する |
| UIでは、コースに設定済みのバッジが表示されます | バッジ定義/インスタンス構成が存在します | 設定のinstances.badgeを読み取り、獲得したレコードのuserBadges |
| UIはフランス語で表示されますが、APIは最初に英語のメタデータを表示します | メタデータにロケールエントリが含まれています。配列順序はロケールセレクターではありません | 正しいlocalizedMetadataエントリとフォールバックを意図的に選択してください |
| このUIでは、作成者が下書きを編集またはプレビューできます | オーサリングワークフローは学習者発見ではありません | 学習者カタログAPIをドラフトプレビュー/書き出しとして使用しない |
| コースに複数のインスタンス/登録がある | 1つのLO定義とプライマリ学習者の登録がすべての試行を表しているわけではありません | 完全なワークフローにインスタンス/登録APIを使用する |
| 学習者が新しいカタログを表示できない | コンテンツは存在しますが、有効化/共有/グループメンバーシップが不完全な場合があります | 同じ要求を無期限に再試行するのではなく、すべての設定手順を確認します |
| 外部で共有されているカタログが予期せず変更されました | 所有者の更新、ローカルでの編集、共有の同意/有効期限、または制限は、取得したコンテンツに影響します | アカウントの共有設定と受信アカウントIDの読み取りを確認します |
| カタログリストと関連リストが一致しません | 異なる目的：参照インベントリと参照可能な上位Nリレーション | 同一の対象範囲または順序を期待しないでください。 |

## 共通ワークフローの作成

### 学習者カタログブラウザー

1. ライセンスを取得した学習者を認証し、 GET /catalogsを呼び出します。
2. 適切なカタログエントリのみをレンダリングします。権限の決定としてプレゼンテーションフラグを再解釈しないでください。
3. カタログを選択する場合は、filter.catalogIdsと明示的なloTypesを使用してGET /learningObjectsを呼び出します。 拡張された学習プログラムを含めるかどうかを決定します。
4. ローカライズされたメタデータ、アートワーク、使用可能な概要フィールドをレンダリングします。 タイプ/IDでターゲットのインクルードを解決します。
5. リピートカーソルと重複レコードのガードを使用して、次のページが残らないまで戻されたカーソルを使用し続けます。
6. アイテムを選択すると、提供するアクションを決定する前に、詳細と関連するインスタンス/登録情報を取得します。

**依存関係：**&#x200B;カタログの有効化/共有、対象ユーザーの学習者、公開されたコンテンツ、使用可能なインスタンスおよび構成された機能。 **使用不可：**&#x200B;学習者のようなUIの背後に1つの管理者トークンを配置し、カードごとに詳細なリクエストを送信して、登録資格としてメンバーシップを提示します。

### 管理カタログインベントリ

1. サポートされているカタログおよびLO GETエンドポイントでadmin:readを使用します。
2. オフセットページ割り付けを使用してカタログを列挙し、カーソルページ割り付けを使用してLOを列挙し、目的のLOタイプを要求します。
3. （タイプ、ID）でレコードを正規化します。1つのLOが複数のカタログに表示されることがあるため、カタログごとのカウントを合計して個別のLOカウントとしないでください。
4. カタログの状態、LOの状態、ロケールエントリ、および返された警告を保持します。 期間など、不足している学習者専用フィールドは作成しないでください。
5. 後続の実行で新しい要求シーケンスを開始し、（タイプ、ID）でレコードを追加または更新します。これらのエンドポイントだけでは、前回の実行以降に変更/削除が行われることは保証されません。

**依存関係：**&#x200B;は管理コンテキストおよび適用可能なアカウントアクセスをサポートしました。 **避ける：**&#x200B;管理者のPOSTクエリ、学習者専用フィルター、および管理者レコードが特定の学習者に表示されることを証明していると仮定します。

### 学習者ウィジェットのコースメンバーシップのプリフライト

1. 候補IDをパブリックコースIDとしてローカルで検証します。
2. 重複したIDをローカルで削除し、リクエストごとに最大10個のバッチを実行します。
3. isMemberOfVisibleCatalogsを呼び出し、返された各キーを目的の候補にマップします。
4. これらの結果は、カタログのメンバーシップのみを確認する場合に使用します。 サポートされている詳細および登録ワークフローを使用して、可視性、登録または起動の可用性を確認します。
5. リクエストが失敗した場合は、すべてのアイテムをfalseとして扱うのではなく、利用不可/エラー状態を表示します。

**依存関係：**&#x200B;有効な承認済み学習者コンテキスト。 **避ける：**&#x200B;資格認定、作業計画書、または学習プログラムにこのエンドポイントを適用する。

### スキル指向の学習の発見

1. 正確に設定されたスキル名/レベルまたはサポートされているPOSTの複雑なフィルターを使用して、学習者のLOをクエリします。
2. 実際のスキルグラフを解決するには、 skills.skillLevel.skillを含めます。
3. 学習プログラムと資格認定では、LOスキルの関係はサブLOスキルを集約するために文書化されています。同じセットを再構築するためだけに、すべての子どもを盲目的に歩かせることは避けてください。
4. コンテンツスキルタグではなく個人クレジット/進捗状況が必要な場合は、このガイドの外部にある専用のユーザースキルAPIを使用します。

**依存関係：**&#x200B;がスキルの関連付けと有効なレベルを作成しました。 **回避：**&#x200B;構成済みのスキルバッジと獲得したバッジを混同しないでください。

### 強化された学習プログラム検出

1. filter.loTypes=learningProgramをリクエストします。
2. 拡張プログラムを使用する場合は、filter.ignoreEnhancedLP=falseを設定します。
3. isEnhancedLP、sections、subLOs、および返される順序付け/前提条件フィールドを読みます。
4. 構成要素コースの可視性は個別に調査してください。コンポーネントコースをリストするかどうかには、親学習プログラムまたは資格認定学習者の検索制御が影響する場合があります。

**依存関係：**&#x200B;アカウント機能、作成されたプログラム構成、公開、および共有。 **回避：** API構文でlearningProgramをlearningPathに置き換えます。

### 関連コンテンツパネル

1. 選択したLOに対して、明示的なタイプとそこそこの制限でrelatedLOsを呼び出します。
2. 関連する結果が表示されない場合は、通常、空の状態をレンダリングします。
3. 製品ロジックでは、推奨事項、関連する学習プログラム、およびソース代替LOを分離しておくことができます。
4. 代替補完オプションを表示する場合は、サポートされているターゲット・タイプを使用します。 代替案を取得しても、ターゲット学習目標が完了しません。

**依存関係：**&#x200B;関連/推奨/代替データおよび学習者の可視性。 **上位N個のリレーションシップエンドポイントから一括カタログエクスポートを作成しないようにしてください：**。

### 詳細なタグまたはラベルファセットブラウジング

1. 有効な設定値を検出し、カタログラベルが設定されていて使用中であることを確認します。
2. ブーリアン式にネストされた配列を持つリテラルのドット付きキーとしてPOSTフィルター本体を構築します。
3. 1行につき10行および20OR行の範囲内に収めてください。
4. URLの並べ替え、含める、ページ割り当てを送信します。すべての続きPOSTでフィルター本文は維持されます。
5. 既知の除外/含まれるアイテムが予期したとおりに動作することを確認します。200応答は、フィルタのセマンティクスをチェックする代わりにはなりません。

**依存関係：**&#x200B;がタグ/ラベルを作成し、関連する学習者機能へのアクセスを許可しました。 **避けてください：**&#x200B;空の行、推測された識別子、作成者の種類が混在しているオブジェクト、およびサイレントに入れ子になっているフィルターオブジェクト。

### 完了前のバッジのプレビューと完了後の資格情報の確認

1. LOの詳細で、 instances.badgeまたは関連するスキルレベルのバッジを読み、設定された報酬を表示します。
2. 実際に学習者が完了したら、別途文書化されたバッジAPI権限を使用して、学習者のユーザーバッジを問い合わせます。
3. 獲得したバッジを定義/学習者/モデルの関係に結合します。LO IDに対してuserBadge IDを解析しないでください。

**依存関係：**&#x200B;正しいインスタンスまたはスキルレベルで構成されたバッジと、基になる達成によって実際に獲得されたバッジ。 **回避：**&#x200B;バッジの添付ファイルを発行証明書として扱うか、アサーションのJSON URLを既製のベイクされた画像/PDFのダウンロードとして扱います。

## 問題を解決してローンチの準備をする

### トラブルシューティングの表

| 現象 | 考えられる説明 | 確認事項 |
| --- | --- | --- |
| POSTクエリーで管理者トークンが失敗する | この操作には管理範囲がありません | サポートされている管理者GETまたは適切な学習者ワークフローの使用 |
| 管理者に表示されるコンテンツが学習者に表示されるコンテンツと異なる場合 | 異なる役割/可視性セマンティクス | 学習者オーディエンス、カタログ共有、公開、実際の学習者トークン |
| 学習プログラム/資格認定/作業計画書がありません | デフォルトloTypes=course | 目的のタイプを明示的に設定します |
| 強化されたプログラムが見つからない | ignoreEnhancedLP defaults true | falseを設定し、機能/可視性を確認します |
| カタログは存在しますが、学習者は取得できません | 共有/有効化/グループのルール | 学習者/カタログリストと管理者カタログの設定 |
| カスタムカタログを変更しても、コースは表示されたままになります | デフォルトまたは別のカタログ/既存の登録ルート | すべての適用可能なアクセスルートと廃棄ポリシー |
| 表示中のコースを次の場所に登録できません： | 可視性は適格性ではありません | 登録タイプ、マネージャーの承認/ノミネーション、前提条件、期限、シート、価格/使用権限、インスタンスの状態 |
| 既知のIDの場合、メンバーシップはfalseを返します | このアカウント/コンテキストに表示されているカタログメンバーではないか、存在しない/その他のアカウントです | 学習者、アカウント、地域、パブリックコースのIDを修正します。グローバルな不在を推測しないでください。 |
| 会員は四百になる | 空のID、形式が正しくないID、サポートされていないID、またはサイズ超過の要求 | カンマで区切られたコースIDのみ（最大10） |
| メンバシップ応答にデータフィールドがありません | ダイレクトマップ応答が必要です | 応答をIDからブールへのマップとして読み取ります |
| 1ページのみが表示されます | クライアントによって実装されていないページ割り当て | カタログのオフセット；LOリストのカーソル |
| POSTの次のページがフィルター処理されない | クライアントがGETとして次に続くか、本体を失った | 元のボディと抽出されたカーソルでPOSTを繰り返す |
| インクルードを追加すると、より大きなページで失敗します | 有効なインクルードキャップは10 | ページサイズを縮小してバッチIDを個別に保持 |
| フィルターは無視されました | サポートされていない役割/パス、誤字、id参照分岐、ラップされた本文、またはアドバタイズされたが適用されていない管理者パラメーター | 正確な役割のAPI参照を比較し、既知のコンテンツと照らし合わせて確認します |
| 他のフィルターでブックマークの要求に失敗する | 相互に互換性のないAPIパス | スタンドアロンのブックマーククエリを実行する |
| dueDate/dateEnrolledソートに失敗する | notenrolledは暗黙的または明示的に含まれていませんでした | learnerStateサブセットをenrolled/started/completedに設定 |
| Admin dueDateが警告または奇妙な注文を返す | アドバタイズされているが、管理パスで意味がない | サポートされている順序を使用します。メタ警告を検査します。 |
| jobAidでdateCreatedソートが失敗する | サポートされていない並べ替え/種類の組み合わせ | 公開された別の並べ替えを選択 |
| 含めることができない | リレーションシップとして使用される属性、無効なパス/ケース、過剰な深度、アクセスできないloResources | 各関係チェーンとエンドポイント/ロールを確認してください |
| 管理者に期間/登録がありません | 学習者専用モデルフィールド | ロールごとに同じ応答フィールドを想定しない |
| バッジプレビューは表示されますが、獲得バッジは表示されません | 構成と審査 | 実際の完了とuserBadgeレコードの確認 |
| 誤った言語 | オーサリングされた翻訳が見つからない、ロケールが正しく選択されていない、ソートやフィルターが混同されている | localizedMetadataロケールの選択とフォールバック |
| 作成者が混在するクエリが失敗する | 内部/外部作成者を学習者クエリで混在させることはできません | authorType別にリクエストを分割 |
| 詳細ラベルが失敗しました | ラベルが存在しないか、ラベルが使用されていないか、またはサイズが大きい式です | アカウント設定、設定値、10 x 20の境界 |
| 変更後の一時的なリスト/詳細の不一致 | 検索/キャッシュの更新タイミングが異なる | 再読み取りと比較を行います。完全な整合性を即座に実現しません。 |
| 非JSONエラー本文 | ゲートウェイ/認証/インフラストラクチャ応答 | ステータスを保持し、診断を墨消しします。コンテキストなしでJSONの解析に失敗しないでください |
| 外部共有コンテンツは廃止されたか、利用できません | 「共有は承認されていません」、「期限切れ」、「共有されていません」、「上限が設定されました」、「ローカルで変更されました」 | ソースと受入アカウントカタログの設定 |
| 予期しないスロットルの要求 | 時間単位のクォータか、共有制限か | 正確なアドバタイズされたユニット、制限の共有方法、同時実行/バックオフ |

### 生きる前に

統合を開始する前に、このチェックリストをテストアカウントで使用します。 サポートする予定のワークフローを表すユーザーとコンテンツを含めます。

- [ ]地域ホスト、OAuthアプリケーション権限、有効な学習者/管理者コンテキスト、およびライセンスされた学習者の使用を修正してください。
- [ ]共有オーディエンスの学習者が必要なカタログを確認しています。オーディエンス外の2人目の学習者は、推測されたIDを介してアクセスすることはできません。
- [ ]既定のカタログルートと代替カタログルートは、制限のテスト時に考慮されます。
- [ ]対象となるすべてのLOの種類が照会されます。拡張学習プログラムは意図したとおりに動作します。
- [ ] 2つ以上のカタログページと2つのLOページは、レコードを削除したり、無期限に繰り返したりすることなくスキャンされます。
- [ ] POSTの続きは、body、role、sort、およびincludeを保持します。
- [ ]ページサイズ10は意図されたインクルードで機能します。オプションの大きなインクルードなしモードは検証され、フォールバックがあります。
- [ ] 11-IDバッチが正常に失敗しました。IDは10でローカルにバッチされます。
- [ ]メンバーシップでは、一意の整形式のコースキーがすべて保持され、要求の失敗による誤った結果と区別されます。
- [ ]不足/非表示のLO、形式が正しくないID、間違ったロール呼び出し、無効なインクルード、および期限切れのトークンにより、適切なユーザー向けの状態が生成されます。
- [ ]無効なフィルタの形状や入力ミスは、重要なエクスポートを自動的に拡張できません。既知の包含/除外の例をテストします。
- [ ]の管理者専用フィールドと学習者専用フィールドは、共有応答モデルではオプションであり、作成されません。
- [ ]ローカライズされた名前、翻訳なし、NULLまたは存在しないリレーションシップ、および空のリストが正しく表示されます。
- [ ]の登録/起動コントロールでは、カタログメンバーシップのみではなく、関連するサポートされている実施要件のワークフローが使用されます。
- [ ]制限と一時的なエラーのポリシーが制限されています。資格情報と署名されたURLが墨消しされます。
- [ ]選択したキャッシュ/エクスポートポリシーでは、可視性の変更、プライバシー、およびコンテンツライセンスが考慮されます。

## CSV に関する FAQ

**管理者は7つのエンドポイントをすべて呼び出せますか？**
掲示板で 公開役割API参照は、カタログのリスト/詳細およびLOのリスト/詳細の管理者読み取りをサポートします。 関連するLO、カタログに表示されるコースメンバーシップ、POSTの問い合わせは、学習者のみ対象です。

**API参照でAdminを選択すると、既存のトークンが承認されますか？**
掲示板で 表示されるAPI参照が変更されます。 トークン/権限/実効ロールは、引き続き実際のリクエストを制御します。

**POSTが読み取りに使用される理由**
複雑なフィルタを体内に持ち運ぶ。 この操作では、LOの作成、学習者の登録、クエリの保持は行われません。

**POSTフィルタをdata.attributesでラップしますか？**
掲示板で 13節に示すように、リテラルの点線キーを含むフラットなJSONオブジェクトを使用します。 URLにinclude、sortおよびpaginationを入れます。

**ユーザーIDを追加して、他の学習者に代わってカタログを照会することはできますか？**
これらのパスを使用することはできません。 学習者セマンティクスとは、認証された学習者を指します。 管理者インベントリ呼び出しは、学習者のビューと同等ではありません。

**カタログ内のすべてのコースを取得するにはどうすればよいですか？**
filter.catalogIds 、 filter.loTypes=course 、およびカーソル要求シーケンスで/learningObjectsを使用します。 /catalogs/{id}はカタログメタデータであり、埋め込まれた完全なコンテンツリストではありません。

**学習プログラムが見つからない理由**
learningProgramを明示的に要求し、filter.ignoreEnhancedLPをチェックします。この場合、デフォルトはtrueです。 次に、公開、共有、学習者の表示を確認します。

**最大ページサイズは10または100ですか？**
標準のページサイズとして10を使用します（特に`include`の場合）。 一部のリスト/クエリ要求では、`include`なしで最大100まで許可できます。 Swagger API参照のエンドポイントを確認し、大きなリクエストを使用する前にテストします。 IDバッチは10に制限されています。

**最後のカーソルを保存して、明日の新しいオブジェクトのみを取得できますか？**
スケジュールされた実行ごとに新しいスキャンを開始するか、サポートされている変更/同期ワークフローを使用します。 作成日フィルターでは、後の変更や削除の完全なレコードは提供されません。

**membership=trueの場合、[登録]ボタンを表示する必要がありますか？**
それだけではダメだ。 学習者に表示されるカタログにコースが属することのみが示されます。 インスタンスの利用可能性と、サポートされている登録/適格ワークフローを確認します。

**membership=falseでオブジェクトが見つからないというエラーが返されないのはなぜですか？**
エンドポイントは、非メンバー、不明、および他のアカウントのコースIDを意図的にfalseにマップし、コースが他に存在するかどうかを明らかにすることなく、要求されたキーを保持します。

**学習プログラムのメンバーシップ操作を使用できますか？**
掲示板で パブリックコースのIDのみを受け付けます。

**管理者フィールドと学習者フィールドが異なる理由**
公開されるモデルはロール固有です。 例えば、LOの登録関係と期間は学習者のみに適用されます。adaptiveConfigsはSwagger APIリファレンスの管理者のみに適用されます。

**不明の既知のLOが400を返す理由**
APIは通常、HTTP 400で見つからないオブジェクトまたは見えないオブジェクトを報告します。 応答の詳細と任意のコードをInspectします。404だけに依存しないでください。

**すべてのエラーはエラーと詳細だけですか？**
掲示板で 参照の形状と実際のエラーの形状が異なります。 実際のステータスと利用可能なトップレベルのコード/タイトル/ソースまたはメタ診断を処理し、ゲートウェイ/非JSONエラーを許容します。

**1つの学習者トークンを使用して、匿名サイト訪問者にカタログを表示できますか？**
この公開参照では、ログインしていない/共有ユーザーアクセスに対して、学習者APIをそのままの状態で使用することは禁じられています。 適切にサポートされている製品/ワークフローを使用して、ライセンス/セキュリティ要件をAdobeに確認してください。

**languageまたはsortLanguageでコース名を移動しますか？**
掲示板で 作成者のワークフローで翻訳を指定する必要があります。 UIでlocalizedMetadataエントリが選択され、意図的なフォールバックが適用されます。

**返された画像または起動URLからすべてのコンテンツをダウンロードできますか？**
返されるURLは、コンテンツを再配布するための包括的な許可ではなく、一部のメディア/起動URLは署名されているか、一時的である可能性があります。 関連するコンテンツ/プレーヤーAPIおよびライセンス規則に従います。

**sourceAlternateLOを取得すると、ターゲットLOが完了しますか？**
掲示板で 構成済みの代替案が検出されます。完了は、学習者の達成ワークフローとは別のものです。

**カタログの共有とコースのオーサリングは、これら7つの操作で設定できますか？**
掲示板で 検出/クエリ・データを読み取ります。 変更には、関連する管理者/作成者UIまたは個別にドキュメント化されたサポートされているAPIを使用します。

## その他のリソース

次のAdobe Learning Managerリソースを使用して、引き続き連携を構築してください。

- [デベロッパーマニュアル：認証、APIモデル、パラメーター、および例](https://experienceleague.adobe.com/ja/docs/learning-manager/using/integration/developer-manual)。
- [地域ごとのSwagger API参照](#test-in-the-swagger-api-reference)。 アプリケーションに一致するロールを選択します。
- [ユーザーの追加と管理](https://experienceleague.adobe.com/ja/docs/learning-manager/using/admin/user-management/add-users-user-groups)。
- [カタログと共有を設定します](https://experienceleague.adobe.com/ja/docs/learning-manager/using/admin/catalogs)。
- [コースを作成し、インスタンスを構成します](https://experienceleague.adobe.com/ja/docs/learning-manager/using/authors/courses)。
- [ゲーミフィケーションの設定](https://experienceleague.adobe.com/ja/docs/learning-manager/using/admin/gamification)。

永続的なエラーが発生する場合は、Adobe Learning Managerサポートに連絡して、エンドポイント、影響を受けるアカウント/レコードID、返答のステータス、墨消しされたエラーの詳細を確認してください。 アクセストークンやクライアントシークレットを含めないでください。
