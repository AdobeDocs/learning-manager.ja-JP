---
description: Open Agent2Agent(A2A)プロトコルを使用して、独自のAIアシスタントおよびアジェンティックツールをAdobe Learning Managerの学習者アシスタント機能に直接接続できます。
jcr-language: en_us
title: A2Aサポート
exl-id: 888e7b3c-f22c-433a-abc7-8a51890b77bd
contentowner: mmanuel
internal-label: Learning Manager
source-git-commit: 06b32934ea1219574ed03ec605520f97f8f35d31
workflow-type: tm+mt
source-wordcount: '4195'
ht-degree: 1%
---

# Adobe Learning ManagerのAgent2Agent(A2A)サポート

Adobe Learning Managerは、オープンA2Aプロトコルを介して学習者アシスタントエージェント`almLearnerAssistant`を表示します。 A2Aと互換性のあるクライアント（独自のカスタムエージェントまたはサポートされているサードパーティのAIアシスタントを含む）は、組織の既存のAdobe Learning Manager OAuth資格情報を使用して、その機能を検出し、直接呼び出すことができます。

標準の見つけやすいインターフェイスを通じて、組織独自のカタログに基づいた学習問題への回答、パーソナライズされたマルチコース学習パスの構築、Adobe Learning Managerを使用した学習者のガイドを行うことができます。

## A2Aとは何ですか。またなぜここで重要なのですか？

Agent2Agent(A2A)は、オープンでベンダーに依存しないプロトコルであり、独自のポイントツーポイント統合作業を行うことなく、独立したAIエージェントがお互いの機能を検出し、直接通信することができます。 組織が使用するすべてのAIアシスタント用にオーダーメイドのコネクターを構築する代わりに、A2Aプロトコルに対して1回統合すると、A2A互換のクライアントは、Adobe Learning Managerの学習者アシスタントと対話できるようになります。

つまり、組織独自のAIイニシアチブ（内部アシスタント、エージェントオーケストレーションプラットフォーム、サポートされているサードパーティツール）によって、既に使用しているツールを離れることなく、ユーザーに学習関連のヘルプを提供できます。

## 統合によって実現できること

Adobe Learning Managerのパブリックエージェントカードには、3つの異なるスキルが表示されます。 各エージェントは、シーンの背後にある特殊な機能に対応しますが、一貫性のある1つのエージェントとして表示されます。


### ラーニングに関するQ&amp;A

**answer_assistant**

組織独自のAdobe Learning Managerカタログ（コース、資格認定、学習プラン、作業計画書）に基づいて、事実、概念、コンテンツに固有の学習に関する質問に回答します。 特定の項目を要約したり、2つの項目を並べて比較したりできます。

「Agile FoundationsコースとScrum Master認定の違いは何ですか？」

### パーソナライズされた学習パス

**learning_path_assistant**

ガイド付き会話を実行して、学習者の目標、ターゲットの役割、スキルギャップを理解し、1回限りの回答ではなく、保存された構造化された複数コースの学習パスを作成します。

「製品マネージャの役割の準備」

### ハウツーガイダンス

**knowledge_assistant**

Adobe Learning Managerそのものを学習者として使用するためのステップバイステップのガイダンスです。コースの登録、進捗状況の追跡、バッジおよび証明書が含まれます。 公式Experience Leagueのドキュメントから取得されます。

「Adobe Learning Managerのコースに登録するにはどうすればよいですか？」

## はじめに

1. エージェントカードを見つける

   Adobe Learning Managerドメインの既知の検出パスから、認証されていないパブリックエージェントカードを取得します。 エージェントの名前、スキル、サポートされているプロトコルのバージョン、エンドポイント、および認証方法をA2Aクライアントに通知します。

   `<your-alm-domain>`は、組織がログインするAdobe Learning Managerのホストです（例： `learningmanager.adobe.com`）。またはリージョナルホスト（`learningmanagereu.adobe.com`など）。 検索APIに同じホストを使用し、自分で構築するのではなく、カードからA2Aエンドポイントを取得します。

   ```
   GET https://<your-alm-domain>/.well-known/agent-card.json
   Accept: application/json
   ```

2. Adobe Learning Manager OAuthトークンで認証します。

   検出後のすべての呼び出しでは、`Authorization`ヘッダーに有効なAdobe Learning Managerアクセストークンが必要です。 担当者が代理で行動する学習者&#x200B;*に対して、トークンを*&#x200B;発行する必要があります。 組織にトークン発行統合がない場合は、「[学習者アクセストークンの取得](#obtain-token)」を参照してください。

   ```
   Authorization: oauth <your-access-token>
   ```

3. メッセージを送信

   JSON-RPCリクエストをエージェントカードの`supportedInterfaces`内のURLにPOSTします。 次の例では、A2A 1.0 (`SendMessage`)を使用しています。 `SendStreamingMessage`と`Accept: text/event-stream`を使用して、段階的に回答を受け取ります。 従来のA2A 0.3クライアントは、`message/send` / `message/stream`を引き続き使用できます。

   ```
   POST <endpoint from supportedInterfaces>
   Content-Type: application/json
   Accept: application/json
   A2A-Version: 1.0
   Authorization: oauth <your-access-token>
   
   {
     "jsonrpc": "2.0",
     "id": "<unique-request-id>",
     "method": "SendMessage",
     "params": {
       "message": {
         "messageId": "<unique-message-id>",
         "role": "ROLE_USER",
         "parts": [{ "text": "What courses are available on leadership?" }]
       }
     }
   }
   ```

4. 答えを読んで会話を続けなさい

   担当者のテキストに順に参加し、引用文献を表示して、返された`contextId` （担当者が入力を待っている場合は`taskId`）のフォローアップを送信します。

## 担当者カード、スキル、拡張カード

`/.well-known/agent-card.json`のエージェントカードはパブリックであり、トークンは必要ありません。 これをキャッシュしますが、定期的に、またはアドバタイズされたエンドポイントが動作を停止するたびに更新するので、エンドポイントと機能の変更にクライアントリリースは必要ありません。 認識できないフィールドは無視します。

| フィールド | 内容 |
| --- | --- |
| `name` | `almLearnerAssistant` |
| `supportedInterfaces[]` | プロトコルバージョンごとに1つのエントリです。各エントリには、`url`、`protocolBinding` (`JSONRPC`)および`protocolVersion` （`1.0`および`0.3`）が含まれます。 現在、両方のエントリが同じURLを指しています。クライアントのバージョンに一致するものを選択してください。 |
| `capabilities` | `streaming: true`, `extendedAgentCard: true`. プッシュ通知は通知されません。 |
| `defaultInputModes` | `text/plain`、`application/json` （JSONは[学習オブジェクト参照](#entities)に使用） |
| `defaultOutputModes` | `text/plain` （引用文献などの構造化データは、JSONデータ部分として配信されます） |
| `securitySchemes` / `securityRequirements` | Adobe Learning Managerアクセストークンを使用したHTTP `bearer`認証 – [認証](#auth)を参照してください。 このスキームには、現在、`bearerFormat: "JWT"`も含まれています。Adobe Learning Managerアクセストークンは、JWT **ではなく、**&#x200B;不透明な文字列であるため、JWTとしてデコードまたは検証しないでください。 |
| `skills[]` | `id`、`name`、`description`、`tags`および`examples`の3つのスキルです。 拡張カードには、ログインした学習者のアカウントで有効になっているスキルが一覧表示されます。 |

| スキルID | 名前 | 用途： |
| --- | --- | --- |
| `answer_assistant` | アンサーアシスタント | カタログに基づいた学習質問。トピック、スキル、役割によるコンテンツの検索。1つの学習目標の概要を作成したり、複数の学習目標を比較したりすることができます。 |
| `learning_path_assistant` | 学習パスアシスタント | 目標または役割に向けてパーソナライズされた複数コースの学習パスを構築する、複数ターンの会話。 |
| `knowledge_assistant` | Knowledge Assistant | Experience Leagueから取得したAdobe Learning Manager *を学習者として使用する方法* （登録、進捗状況、バッジ、証明書、ナビゲーション）。 管理者、作成者、マネージャーのタスクには使用できません。 |

**スキルを選択していません。** すべてのリクエストは同じエンドポイントに送信されます。 担当者は、学習者の最新のメッセージと会話履歴を読み取り、正しい機能にルーティングします。 学習者の単語を入力したとおりに転送する – 「これを学習パスアシスタントに送信する」などのルーティング指示を追加しないでください。

### パブリックカードと拡張（認証済み）カード

`capabilities.extendedAgentCard`は`true`であるため、認証されたクライアントは、学習者のトークンを使用して、エージェントエンドポイントで`GetExtendedAgentCard` (A2A 1.0)を呼び出すことができます。

```
{ "jsonrpc": "2.0", "id": "<unique-request-id>", "method": "GetExtendedAgentCard", "params": {} }
```

|  | 公開カード | 拡張カード |
| --- | --- | --- |
| 入手方法 | `GET /.well-known/agent-card.json`、トークンなし | 学習者のアクセストークンが割り当てられている`GetExtendedAgentCard` |
| リストされているスキル | 学習者アシスタントの機能の一般的な説明 | 学習者のアカウントで有効になっている機能のみ |
| 用途： | ログイン前の検出 | 学習者がログインした後に提供する機能の決定 |

拡張カードのスキル`id`、`name`、`description`、`tags`および`examples`は、パブリックカードと異なる場合があり、アカウントで異なる場合があります。 これは予期される動作です。 認証後は、拡張カードを使用し、パブリックカードからスキルIDをハードコードしないでください。 スキルは、次のいずれかの方法で情報を提供します。リクエストは常に同じエンドポイントに送信され、担当者がルーティングを行います。

## 認証 {#auth}

| プロパティ | 値 |
| --- | --- |
| ヘッダー | `Authorization: oauth <access-token>` （推奨）。 `Authorization: Bearer <access-token>`も受け入れられ、エージェントカードでアドバタイズされているHTTPベアラースキームに一致します。 |
| トークンの種類 | アシスタントを使用するユーザーの&#x200B;**学習者** （ユーザーコンテキスト）アクセストークン。 担当者は、カタログの表示、登録、保存された学習パスを使用して、その学習者として回答します。 |
| トークン形式 | 不透明な文字列 秘密として扱い、解析しないでください（エージェントカードの`bearerFormat: "JWT"`ヒントは適用されません）。 |
| トークンソース | アカウント内のAdobe Learning Manager OAuthアプリケーション – [学習者アクセストークンの取得](#obtain-token)を参照してください |
| 電話の相手は誰ですか。 | アカウントと学習者は、アクセストークンから&#x200B;**のみ**&#x200B;取得されます。 ヘッダーやリクエスト本文にアカウントまたはユーザー識別子を含める必要はありません。送信されたエントリは無視されます。 |
| 検出 | `/.well-known/agent-card.json`にはトークンが必要ありません。 |

**期限切れのトークンを処理しています。** 認証エラーは、JSON-RPCエラーではなく&#x200B;**HTTP 401**&#x200B;を返します。 応答の本文は、トークンが拒否された理由によって異なります。

| 状況 | 401本文 |
| --- | --- |
| `Authorization`ヘッダーがないか、正しい形式のトークンではない値です | HTMLエラーページ(`Content-Type: text/html`) |
| 有効期限切れ、失効または不明の整形式トークン | JSON (`Content-Type: application/json`) （例： `{"status":"UNAUTHORIZED","title":"Execution Error","source":{"info":"Invalid token", ...}}`） |

同じことがストリーミングリクエストにも当てはまります。401はストリームイベントとしてではなく、通常のHTTPレスポンスとして返されます。 ステータス・コードのみに基づいてロジックを実行します。任意の401でトークンを更新または再取得し、リクエストを1回再試行します。 再試行でも401が返される場合は、を停止して、学習者に再度ログインするように依頼します。 ヘッダーが見つからないか、形式が正しくないために発生する401は、更新しても修正されないため、ヘッダーのビルド方法を確認してください。 本文を解析したり、本文のフィールドに依存したり、`WWW-Authenticate`ヘッダーが存在することを信頼したりしないでください。

ブラウザーのCookie、ブラウザーセッションの資格情報、またはその他のブラウザーで生成されたヘッダーをA2A統合にコピーしないでください。また、トークンをハードコードしたり、トークンをログに書き込んだり、URLに入れたりしないでください。 学習者がログアウトしたり、アカウントを切り替えたりした場合は、キャッシュされている拡張カードと会話状態をすべてクリアします。

### 学習者アクセストークンの取得 {#obtain-token}

A2Aエンドポイントでは、標準のAdobe Learning Manager OAuth 2.0認可コードフローを使用します。 すべてのOAuth URLで、エージェントカードと同じ`<your-alm-domain>`が使用されます。 詳細については、[デベロッパーマニュアル](https://experienceleague.adobe.com/ja/docs/learning-manager/using/integration/developer-manual)を参照してください。

1. **アプリケーションの登録** 統合管理者は、リダイレクトURLとスコープ`learner:read`および`learner:write`を使用して、Adobe Learning Manager (*Integration Admin → Applications → Register*)にアプリケーションを作成します。 `learner:write`は、パーソナライズされた学習パスの保存など、学習者のデータを変更するアクションに必要です。 `client_id`と`client_secret`に注意してください。
2. **学習者にログインを依頼します。**

   ```
   GET https://<your-alm-domain>/oauth/o/authorize?client_id=<client_id>&redirect_uri=<redirect_uri>&state=<random>&scope=learner:read,learner:write&response_type=CODE
   ```

   サインイン後、学習者は`code`を使用して`redirect_uri`にリダイレクトされます。 `state`が一致することを確認してください。
3. **トークンのコードの交換** （サーバー側）:

   ```
   curl -X POST 'https://<your-alm-domain>/oauth/token' \
     --data-urlencode 'client_id=<client_id>' \
     --data-urlencode 'client_secret=<client_secret>' \
     --data-urlencode 'code=<code>'
   ```

   応答に`access_token`、`refresh_token`および`expires_in` （秒）が含まれています。 その学習者の更新トークンを安全に保存します。
4. **有効期限の前または有効期限の更新** （およびエージェントからのHTTP 401）:

   ```
   curl -X POST 'https://<your-alm-domain>/oauth/token/refresh' \
     --data-urlencode 'client_id=<client_id>' \
     --data-urlencode 'client_secret=<client_secret>' \
     --data-urlencode 'refresh_token=<refresh_token>'
   ```

   応答の`expires_in`を使用して、固定有効期間ではなく、次の更新をスケジュールします。 更新に失敗した場合は、サインインして学習者に再度送信します。

`client_secret`を保持し、サーバーのトークンを更新します。 迅速なテストのみを目的として、統合管理者は&#x200B;*テストおよび開発用の開発者向けリソース→アクセストークン*&#x200B;から一時的な学習者トークンを生成できます。これらのトークンは運用環境で使用しないでください。

## プロトコル・バージョン（1.0および0.3）

同じエンドポイントが両方のバージョンに対応しています。 バージョンは`A2A-Version`要求ヘッダーによって選択されます： A2A 1.0の場合は`A2A-Version: 1.0`を送信します。ヘッダーのない要求、または`A2A-Version: 0.3`を含む要求は、A2A 0.3として扱われます。 会話内で一貫して1つのバージョンを使用する。 新しい統合では1.0を使用する必要があります。互換性のために0.3のサポートが提供されており、今後のリリースで撤回される可能性があります。

| Concept | A2A 1.0推奨 | A2A 0.3（レガシー） |
| --- | --- | --- |
| バージョンヘッダー | `A2A-Version: 1.0` | 省略する |
| 送信（ブロック） | `SendMessage` | `message/send` |
| 送信（ストリーミング） | `SendStreamingMessage` | `message/stream` |
| タスクの取得/キャンセル | `GetTask`, `CancelTask` | `tasks/get`, `tasks/cancel` |
| ユーザーロール | `"role": "ROLE_USER"` | `"role": "user"` |
| テキスト部分 | `{"text": "..."}` | `{"kind": "text", "text": "..."}` |
| JSONデータ部分 | `{"data": {...}, "mediaType": "application/json"}` | `{"kind": "data", "data": {...}}` |
| ストリームイベントラッパー | `result.task`, `result.statusUpdate`, `result.artifactUpdate` | `result.kind` = `task`, `status-update`, `artifact-update` |
| タスクの状態 | `TASK_STATE_WORKING`、`TASK_STATE_INPUT_REQUIRED`、`TASK_STATE_COMPLETED`、... | `working`、`input-required`、`completed`、... |
| 非ストリーミング応答 | `result.task`のタスク | `"kind": "task"`の`result`で直接タスクを実行します。メッセージには`"kind": "message"`が含まれます |
| 拡張エージェントカード | `GetExtendedAgentCard` | `agent/getAuthenticatedExtendedCard` |
| ターン終了時 | 状態が`TASK_STATE_COMPLETED`、`TASK_STATE_INPUT_REQUIRED`、`TASK_STATE_FAILED`、`TASK_STATE_CANCELED`または`TASK_STATE_REJECTED`である状態の更新が行われ、ストリームが閉じます | `"final": true`による状態の更新 |

このページの残りの部分では、A2A 1.0の例を示しています。0.3については、上記のマッピングを適用してください。

## リクエストの送信

### ストリーミング要求

```
curl --no-buffer '<endpoint from supportedInterfaces>' \
  --request POST \
  --header 'Authorization: oauth <access-token>' \
  --header 'Content-Type: application/json' \
  --header 'Accept: text/event-stream' \
  --header 'A2A-Version: 1.0' \
  --data-raw '{
    "jsonrpc": "2.0",
    "id": "<unique-request-id>",
    "method": "SendStreamingMessage",
    "params": {
      "message": {
        "messageId": "<unique-message-id>",
        "contextId": "<contextId from a previous turn, or omit>",
        "role": "ROLE_USER",
        "parts": [{ "text": "<learner message>" }]
      }
    }
  }'
```

### 非ストリーミング要求

`"method": "SendMessage"`と`Accept: application/json`を使用します。 この呼び出しは、ターンが終了すると戻ります。 回答には通常5～30秒かかるため、クライアントのタイムアウトを120秒以上に設定します。

### リクエストフィールド

| フィールド | 必須 | メモ |
| --- | --- | --- |
| `id` | 可 | JSON-RPC要求ID。 すべてのリクエストの新しい値。 |
| `message.messageId` | 可 | あらゆるターンに対応する新しいユニークな価値。 |
| `message.role` | ○ | `ROLE_USER` |
| `message.parts` | ○ | 学習者のメッセージを含むテキスト部分と、学習目標参照用のオプションのJSONデータ部分。 その他のパーツタイプ（ファイル、イメージ、未加工バイト）は拒否されます。 |
| `message.contextId` | 不可 | 最初の順番では省略します。担当者が最初の順番を作成して返します。 すべてのフォローアップに送信します。 |
| `message.taskId` | 不可 | 入力を待っているタスク(`INPUT_REQUIRED`)に応答するには、このタスクを送信します。 終了したタスクのIDを送信しないでください。 |
| `configuration` | 不可 | オプションのA2A 1.0リクエスト設定。 `historyLength`は`history`が返した制限を返します（`0`は何も返しません）。 `returnImmediately: true`は、`TASK_STATE_WORKING`の仕事を`SendMessage`にすぐに戻し、その後`GetTask`に投票します。 `acceptedOutputModes`は無視されます（出力は常にテキストとJSONデータ部分です）。 0.3フィールド`blocking`は1.0要求に対して無効です。 |

## 会話、タスク、タスクの状態

作業は、**会話** (`contextId`)内で&#x200B;**タスク** (`taskId`)として処理されます。 会話には多くのタスクを含めることができ、1つのタスクが入力を待つ間に数ターンにわたることがあります。 両方のIDは、ストリーミング応答の最初のイベントで返され、非ストリーミング応答の場合は`result.task`で返されます。

| ステート | 意味 | クライアントが行うべきこと |
| --- | --- | --- |
| `TASK_STATE_WORKING` | 解答は生成中です。 | ストリームを読み続けます。 |
| `TASK_STATE_COMPLETED` | 番がきまった。 | 答えを見せなさい。 フォローアップのために、同じ`contextId`および&#x200B;**いいえ** `taskId`の新しいメッセージを送信します。 |
| `TASK_STATE_INPUT_REQUIRED` | 担当者が学習者に何か質問し、待機しています（学習パスの会話では一般的）。 | 質問を表示します。 学習者の返信を、同じ`contextId`と&#x200B;**および**&#x200B;で同じ`taskId`に送信します。 |
| `TASK_STATE_FAILED` / `TASK_STATE_REJECTED` / `TASK_STATE_CANCELED` | 順番は無回答で終わった。 | エラーを表示して、学習者に再試行を許可します。 |
| その他の状態（`TASK_STATE_AUTH_REQUIRED`、`TASK_STATE_UNSPECIFIED`など） | このエージェントでは現在使用されていません。 | 受け取った場合は、ターンの終了として扱い、エラーを表示します。 |

`contextId`のみを含むフォローアップでも会話履歴は保持されますが、新しいタスクを開始します。 `TASK_STATE_COMPLETED`は1つのターンの終わりであり、必ずしも複数のターンの会話の終わりではありません。

後で`GetTask` (`{"id": "<taskId>"}`)を使用してタスクを取得できます。この場合、完全な`history`と`artifacts`を持つタスクが返されます。 現在の状態のみが必要な場合は、`"historyLength": 0`を追加します： `history`は空であるか、存在しません。 `CancelTask` (`{"id": "<taskId>"}`)で実行中のタスクを取り消します。`TASK_STATE_CANCELED`でタスクを返します。

**応答図形がメソッドによって異なります。** `GetTask`と`CancelTask`は、`result`のタスク&#x200B;*を直接返します。* `SendMessage`はそれを`result.task`で折り返します：

```
// GetTask / CancelTask
{ "jsonrpc": "2.0", "id": "1",
  "result": { "id": "<taskId>", "contextId": "<contextId>", "status": { "state": "TASK_STATE_COMPLETED" }, "history": [ … ], "artifacts": [ … ] } }

// SendMessage
{ "jsonrpc": "2.0", "id": "1", "result": { "task": { "id": "<taskId>", … } } }
```

`GetTask`の結果（`returnImmediately: true`の後など）から応答を構築するには、「ストリーミング以外の応答の読み取り」を参照してください。

## ストリーミング応答の読み取り

応答はサーバー送信イベントです。 各イベントは、`data:`で始まる1行で、1つのJSON-RPC応答を含みます。イベントは空白行で区切られます。 イベントは`\r\n`行末を使用できます – `\n\n`と`\r\n\r\n`の両方を区切り文字として処理します。 ネットワーク読み取りは、イベントを分割または結合できるため、イベントが完了するまでバッファーし、そのJSONを解析します。

以下の省略例では、長いイベントがラップされ、読みやすさを考慮して`…`がコンテンツを省略されています。 ネットワーク上では、各イベントは完全なJSONを含む単一の`data:`行です。

```
data: {"jsonrpc":"2.0","id":"1","result":{"task":{"id":"<taskId>","contextId":"<contextId>","status":{"state":"TASK_STATE_WORKING"}}}}

data: {"jsonrpc":"2.0","id":"1","result":{"statusUpdate":{"taskId":"<taskId>","contextId":"<contextId>",
       "status":{"state":"TASK_STATE_WORKING","message":{"messageId":"…","role":"ROLE_AGENT",
       "parts":[{"text":"The following"}],
       "metadata":{"isFullResponse":false,"respondingEntity":["…"]}}}}}}

data: {"jsonrpc":"2.0","id":"1","result":{"statusUpdate":{… "parts":[{"text":" courses are available"}] …}}}

data: {"jsonrpc":"2.0","id":"1","result":{"artifactUpdate":{"taskId":"<taskId>","artifact":{"artifactId":"…","name":"citations",
       "parts":[{"data":{"metadata":{"1":[{"lo_id":"1234567","lo_type":"course","lo_name":"…"}]}}}],
       "metadata":{"isFullResponse":false}}}}}

data: {"jsonrpc":"2.0","id":"1","result":{"statusUpdate":{"taskId":"<taskId>","contextId":"<contextId>",
       "status":{"state":"TASK_STATE_COMPLETED","timestamp":"…"}}}}
```

### 解答テキストの作成

1. 各`statusUpdate`のメッセージには、回答の小さい&#x200B;**部分**&#x200B;が含まれます（いくつかの単語）。 `text`個のパーツを着荷順に追加します。
2. **`metadata.isFullResponse`が`true`であるフレーム内のテキストおよび構造化されたメッセージをスキップします。** ターンの終了時に、担当者は回答の統合コピーを再送信し、それを追加すると回答が2回表示されます。 （コピーは空にすることもできます）。
3. **`citations`個のアイテムを常に結合します（マーカー番号でキー設定された`isFullResponse: true`、**&#x200B;のアイテムを含む）。 統合コピーは既に存在する可能性のある引用を繰り返し、キーによる統合は重複を削除します。 一部の回答では、統合コピーで引用文献が&#x200B;*のみ*&#x200B;配信されるので、これをスキップすると失われます。 [引用文献](#structured)を参照してください。
4. 一部の状態の更新には空の`message`があります。無視します。
5. `"type": "reasoning"`を含むデータ部分は、エージェントが行っている処理に関する進捗情報です。 `text`を進行状況インジケーターとして表示するか、または無視します。これらは応答の一部ではありません。 例： `{"type": "reasoning", "reasoningType": "thinking", "text": "Searching for the right courses…"}`。 `reasoningType`は情報であり、新しい値が表示される可能性があります。
6. 「プロトコルバージョン」にリストされているターンエンドステートの1つで、ステータスの更新でターンが終了します。その後、ストリームが閉じます。

## 非ストリーミング応答の読み取り

`SendMessage`はターンが完了すると`result.task`を返します（省略形。`messageId`や`artifactId`などのフィールドは省略され、`…`はコンテンツを省略します）:

```
{
  "jsonrpc": "2.0",
  "id": "1",
  "result": {
    "task": {
      "id": "<taskId>",
      "contextId": "<contextId>",
      "status": { "state": "TASK_STATE_COMPLETED", "timestamp": "…" },
      "history":   [ { "role": "ROLE_AGENT", "parts": [{ "text": "The following" }], "metadata": { "isFullResponse": false } },
                     { "role": "ROLE_AGENT", "parts": [{ "text": " courses are" }],  "metadata": { "isFullResponse": false } },
                     {},
                     … ],
      "artifacts": [ { "name": "citations", "parts": [ { "data": { "metadata": { "1": [ … ] } }, "mediaType": "application/json" } ],
                       "metadata": { "isFullResponse": true } } ]
    }
  }
}
```

回答は`status.message`の&#x200B;**ではなく**&#x200B;です。 ストリーミングと同じ方法でビルドする： `metadata.isFullResponse: true`のエントリと空のエントリをスキップして、`history`の`ROLE_AGENT`エントリの`text`個の部分を順番に結合します（`history`は、`role`または`parts`のないベア`{}`オブジェクトを含むことができます）。 引用番号でマージして、**すべての** `citations`アーティファクトから引用文献を読み取ります。 非ストリーミング応答では、引用アーティファクトはすべて通常`isFullResponse: true`を伝送するため、**それらをスキップしないでください**。これを行わないと、応答に発信元が含まれません。

**複数ターンのタスク。** 入力待ち（同じ`taskId`）のタスクに返信すると、返された`history`には、そのタスクの以前の順番のエージェントメッセージが引き続き含まれます。 学習者自身のメッセージは含まれません。 新しい回答のみを表示するには、そのタスクの前の回答の`history`件のエントリの数を記憶し、その位置の後のエントリのみを処理します。

## 引用文献と構造化データ

### 引用文献

応答テキストに`[^1]`や`[^8][^9]`などのマーカーが含まれています。 各マーカーは、`citations`という名前の成果物によって解決されます。 データ部分は、マーカー番号をソースの&#x200B;**配列**&#x200B;にマップします（1つのマーカーが複数のソースを参照できます）。 ストリーミングの場合、引用文は通常2回受信されます。1回は応答ストリームとして受信され、もう1回は統合コピー(`isFullResponse: true`)に受信されます。 非ストリーミング応答では、統合コピーに&#x200B;*のみ*&#x200B;と表示される場合があります。 マーカー番号でキー設定された`isFullResponse`に関係なく、常に`citations`個のアイテムを処理するので、重複したアイテムは折りたたまれ、何も失われません。

ソースフィールドは、解答が何に基づいているかによって異なります。

| 解答の種類 | ソースフィールド | 表示方法 |
| --- | --- | --- |
| カタログコンテンツ（コース、学習プログラム、資格認定、作業計画書） | `lo_id`, `lo_type`, `lo_name` | `lo_name`を表示します。 詳細については、`GET /primeapi/v2/learningObjects/{lo_type}:{lo_id}` （例： `course:1234567`）を呼び出してください。 `lo_id`は数値文字列（`"1234567"`など）ですが、エンティティ参照は接頭辞付きのフォームを使用します。 |
| ハウツーガイダンス(Experience League) | `document_name`, `document_url`, `url`, `document_id` | `document_name`を表示します。`document_url` （フォールバック`url`）へのリンクです。 どちらか`null`である可能性があります。リンクなしで名前を表示します。 |

```
{ "artifactUpdate": { "taskId": "<taskId>", "contextId": "<contextId>",
  "artifact": { "artifactId": "…", "name": "citations",
    "parts": [ { "data": { "metadata": {
      "1": [ { "lo_id": "1234567", "lo_type": "course", "lo_name": "Introduction to Data Analytics" } ]
    } } } ] } } }
```

引用データパーツには`"mediaType": "application/json"`を含めることもできません。`mediaType`ではなく、アーティファクト名`citations`で識別してください。 引用符内の他のフィールドは内部として扱い、表示しません。

### 構造化フレーム

テキストと引用文献に加え、構造化フレームをステータスメッセージ内のJSONデータ部分として、または名前付きアーティファクトとして送信できます。 成果物`name`または`data.type`にディスパッチし、テキストとフレームを到着順に維持します。 認識できない型は無視してください。 フレームは、ターンの最後に連結された`isFullResponse: true`コピーでも繰り返されます。テキストの場合は、そのコピーをスキップすると、2回表示されなくなります。 （引用文献は例外です。上記参照）。

| タイプ | 対象 | 目的 |
| --- | --- | --- |
| `citations` | アーティファクト名 | 回答マーカーのソース（上記） |
| `reasoning` | ステータスメッセージのデータ部分 | 進行状況メモ（表示する場合は任意）: `{"type": "reasoning", "reasoningType": "…", "text": "…"}` |
| `TOPIC_TREE_CARD` | ステータスメッセージのデータ部分 | 学習パスに関して提案するトピック（学習者が確認または変更できるように設定） |
| `LEARNING_PATH` | ステータスメッセージのデータ部分 | 生成された学習パス |
| `PERSONALIZED_PATH_SAVED` | ステータスメッセージのデータ部分 | パスが保存されたかどうかの確認 |

## 特定の学習目標について尋ねる

特定の学習目標の概要を作成、確認、または比較するには、まずAdobe Learning Manager検索APIを使用して学習目標を特定し、次にプレースホルダー`{1}`、`{2}`、...および各プレースホルダーを定義するJSONデータ部分を使用してメッセージ内で参照します。

### &#x200B;1. 学習目標を見つける

```
curl --get 'https://<your-alm-domain>/primeapi/v2/search' \
  --header 'Authorization: oauth <access-token>' \
  --data-urlencode 'query=<search text>' \
  --data-urlencode 'page[limit]=5' \
  --data-urlencode 'autoCompleteMode=true' \
  --data-urlencode 'sort=relevance' \
  --data-urlencode 'matchType=phrase' \
  --data-urlencode 'filter.loTypes=course,learningProgram,certification,jobAid' \
  --data-urlencode 'filter.ignoreEnhancedLP=false' \
  --data-urlencode 'filter.snippetTypes=courseName,lpName,certificationName,jobAidName' \
  --data-urlencode 'include=model.instances' \
  --data-urlencode 'persistSearchHistory=false' \
  --data-urlencode 'highlightResults=false'
```

`query`のみが必要で、`instanceId`を取得するには`include=model.instances`が必要です。 その他のパラメーターは、学習者向けピッカーの推奨設定です。`filter.loTypes`/`filter.snippetTypes`結果をサポートされている学習オブジェクトの種類とその名前に制限し、`autoCompleteMode`と`matchType=phrase`は先行入力の一致を調整し、`persistSearchHistory=false`はこれらの参照を学習者の検索履歴から除外します。

| エンティティフィールド | 検索応答から取得 | 例 |
| --- | --- | --- |
| `loId` | `data[].relationships.model.data.id` （フォールバック`data[].id`） | `course:1234567` |
| `loType` | `data[].attributes.modelSubType` | `course` |
| `name` | `data[].attributes.name` | Data Analyticsの概要 |
| `instanceId` | `type: "learningObject"`と`loId`と同じ`id`を持つ`included[]`エントリを検索します。 その`relationships.instances.data[].id`値は、そのインスタンスを識別します。 `type: "learningObjectInstance"`の`included[]`エントリの中からこれらのIDを検索し、`isDefault: true`と`state: "Active"`のエントリが好ましいIDを選びます。 推奨ですがオプション：既定のアクティブなインスタンスがない場合は、アクティブなインスタンスを使用するか、`instanceId`を省略します。エージェントは引き続き学習目標から回答します。 | `course:1234567_7654321` |

### &#x200B;2. メッセージ内で参照してください

```
"message": {
  "messageId": "<unique-message-id>",
  "contextId": "<contextId, or omit>",
  "role": "ROLE_USER",
  "parts": [
    { "text": "Summarize {1}." },
    { "mediaType": "application/json",
      "data": { "entities": {
        "1": { "type": "LO", "loId": "course:1234567", "loType": "course",
               "instanceId": "course:1234567_7654321",
               "name": "Introduction to Data Analytics" } } } }
  ]
}
```

テキスト内のすべてのプレースホルダーに、`entities`の一致するキーが必要です。 その他の例： 「{1}の前提条件は何ですか？」、「{1}を完了した後に何を学べますか？」、「{1}からトピックを説明してください」、「{1}に基づく改訂計画を作成してください。」

### &#x200B;3. 2つの学習目標の比較

同じデータ部分の学習目標ごとに1つのキーを使用：

```
"parts": [
  { "text": "Which of {1} and {2} is more suitable if I want to learn advanced computer architecture?" },
  { "mediaType": "application/json",
    "data": { "entities": {
      "1": { "type": "LO", "loId": "<first loId>",  "loType": "<loType>", "instanceId": "<instanceId>", "name": "<name>" },
      "2": { "type": "LO", "loId": "<second loId>", "loType": "<loType>", "instanceId": "<instanceId>", "name": "<name>" } } } }
]
```

## パーソナライズされた学習パスの会話

「データエンジニアになるためのパーソナライズされた学習パスを作成する」などの通常のメッセージから始めます。 特別なパラメータは必要ありません。 その後、会話は何度か繰り返されます。

1. **目標発見** – エージェントは、学習者の役割、目標、期間、週の時間、以前の経験について質問します。 ターンは`INPUT_REQUIRED`で終了します。
2. **トピックの確認** – 担当者が`TOPIC_TREE_CARD`を送信します。学習者は確認するか、変更を依頼します。
3. **習熟度チェック** – 学習者は簡単なクイズを受けたり、以前の経験を説明したり、スキップしたりできます。
4. **パスの確認** – 担当者が`LEARNING_PATH`を送信します。通常、最初のテキストと保存/調整プロンプトの間に送信します。 学習者は質問をしたり、コースの追加、削除、置換、並べ替えを行ったり、目標を変更したりすることができます。
5. **保存** — 「この学習パスを保存します。」 `PERSONALIZED_PATH_SAVED`を返します。 保存に失敗した場合（使用可能なコンテンツがない、保存されたパスの上限に達している、サービスが利用できない）、担当者が理由をテキストで説明します。表示します。

学習者の返信ごとに、同じエンドポイントに送信し、`contextId` （状態が`INPUT_REQUIRED`の場合は`taskId`）を再利用し、新しい`id`/`messageId`値を使用して、学習者の単語を書き換えずに転送します。

「私は現在ソフトウェアエンジニアであり、週に5時間を費やすことができます」、「私はすでに基本的なPythonとSQLを知っています」、「これらのトピックは良い見えます。 続行」、「2番目のコースをApache Sparkに焦点を当てたコースに置き換えます」、「この学習パスを保存します。」

```
{ "type": "TOPIC_TREE_CARD",
  "title": "Cloud Data Engineering Foundations",
  "topics": [ { "title": "ETL/ELT Architecture and Ingestion Patterns",
                "description": "…", "target_level": "Intermediate",
                "subtopics": [ { "title": "ETL vs ELT" }, { "title": "CDC patterns" } ] } ] }

{ "type": "LEARNING_PATH",
  "pathName": "…", "pathDescription": "…", "totalDurationSecs": 14400, "timeframe": "…",
  "courses": [ { "courseID": "…", "courseName": "…", "courseDescription": "…", "loDuration": 3600,
                 "thumbnailUrl": "…", "courseType": "…",
                 "modules": [ { "moduleId": "…", "moduleName": "…", "contentType": "…",
                               "loResourceType": "…", "resourceType": "…", "duration": 1200 } ] } ] }

{ "type": "PERSONALIZED_PATH_SAVED", "title": "…", "pathId": "…" }
```

カタログ外のコースには`null` `courseID`を含めることができ、`externalUrl`、`externalProvider`、`channel`が含まれます。

## 診断： `respondingEntity`

エージェントのメッセージおよび成果物には、応答を生成した内部機能の名前を指定する配列`metadata.respondingEntity`が含まれます。 これは、統合テストおよびテレメトリで、質問が予期したとおりにルーティングされたことを確認するのに役立ちます。

| 表示される可能性のある値 | 通常のリクエスト |
| --- | --- |
| `yukonGenAiAgent` （引用の斑点は`yukon_genai_agent`を示す場合があります） | 学習コンテンツに関する質問。トピック、スキル、または役割別にコース、認定資格、学習プラン、作業計画書を検索すること。学習目標の概要または比較を行うこと。`entities`で送信される質問 |
| `knowledgeAgent` | Adobe Learning Managerの使用方法に関する質問 |
| `plpAgent` | 学習パスの会話 |
| `orchestratoragent` | 挨拶と一般的な「できること」に関する質問に直接回答 |

診断のみを行う：値を変更でき、同じ応答でイベント間で値のスペルが異なる場合があります（たとえば、メッセージでは`yukonGenAiAgent`、引用アーティファクトでは`yukon_genai_agent`、または`knowledgeAgent`と`knowledgeagent`）。したがって、比較する前に正規化します（小文字にして`_`を削除します）。 これは存在しない可能性があり（それ以外の理由で有効な応答を拒否しないでください）、認可やクライアント側での要求のルーティングには決して使用しないでください。

## エラー {#errors}

プロトコルエラーは、**HTTP 200**&#x200B;を含むJSON-RPC `error`オブジェクトとして返されます。 `error.data`に`google.rpc.ErrorInfo`エントリが含まれている場合、その`reason`はコンピューターで読み取り可能な安定したコードであり、メッセージテキストよりも優先されます。

これは`SendStreamingMessage`にも適用されます。要求が拒否された場合（無効なパラメーターや、完了したタスクに送信されたメッセージなど）、応答はイベントストリームではなく、`Content-Type: application/json`を持つ単一のJSON-RPCエラーになります。 サーバー送信イベントとして解析する前に、応答`Content-Type`を確認してください。

```
{ "jsonrpc": "2.0", "id": "1",
  "error": { "code": -32001, "message": "Task not found",
    "data": [ { "@type": "type.googleapis.com/google.rpc.ErrorInfo",
                "reason": "TASK_NOT_FOUND", "domain": "a2a-protocol.org", "metadata": {} } ] } }
```

| コード | 理由 | xAPI |
| --- | --- | --- |
| HTTP 401 | － | トークンが見つからないか、形式が正しくないか、期限切れか、または不明です。 見つからないか形式が正しくないトークンの場合は本文がHTMLになり、期限切れまたは不明なトークンの場合はJSONが生成されます（[Authentication](#auth)を参照）。 ステータスコードのみを使用：ヘッダーが存在し、適切な形式であることを確認し、トークンを更新して、もう一度再試行してください。再び失敗する場合は、学習者にログインを依頼します。 |
| HTTP 429 | － | リクエストが多すぎます。 `Retry-After`ヘッダーが存在する場合は、それ以上待ちます。それ以外の場合は、指数関数的に元に戻します。 ぎりぎりまで繰り返さないでください。 |
| `-32601` | － | メソッド名が不明です（プロトコルバージョンのメソッド名を確認してください）。 |
| `-32602` | `INVALID_PARAMS` | 無効な要求です（`message`が見つからないなど）。 フィールドの詳細は`error.data`にあります。 |
| `-32001` | `TASK_NOT_FOUND` | 不明なタスクの`GetTask`/`CancelTask`。 |
| `-32002` | `TASK_NOT_CANCELABLE` | 既に終了したタスクを取り消しています。 |
| `-32004` | `UNSUPPORTED_OPERATION` | 完了したタスクにメッセージを送信しています（完了したターンの`taskId`を再利用するなど）。 `contextId`のみによるフォローアップを送信します。 |
| `-32005` | `CONTENT_TYPE_NOT_SUPPORTED` | サポートされていないパーツタイプ（ファイルやイメージパーツなど）。 |
| `-32009` | `VERSION_NOT_SUPPORTED` | `A2A-Version`ヘッダーが`1.0`または`0.3`以外のバージョンに設定されているか、0.3と呼ばれる1.0専用のメソッド（`GetExtendedAgentCard`など）に設定されています。 |

上記のコードは、A2A 1.0のリクエストに適用されます。 A2A 0.3の要求は、このようなケースの一部（完了したタスクをキャンセルするなど）で、一般的な`-32603`を受け取ることができます。

担当者自身が回答できない場合（例えば、依存サービスが一時的に利用できない場合）、通常はエラーではなく説明テキストメッセージで返信し、学習者に表示します。

## 制限とサポートされない機能

| Topic | 詳細 |
| --- | --- |
| レート制限 | リクエストは、学習者ごとにレートが制限されます。 正確な制限は公開されず、変更される可能性があります。単一のインタラクティブな学習者（一度に1つのリクエスト、各回答の待機中）をデザインし、[エラー](#errors)で説明されているようにHTTP 429を処理します。 |
| 応答時間 | 通常、5 ～ 30秒です。学習パスのステップには時間がかかる場合があります。 クライアントのタイムアウトを120秒以上に設定してください。 |
| 入力 | テキストに加え、学習オブジェクト参照用のJSONデータ部分。 ファイル、画像、およびRAWバイト部分はサポートされていません。 |
| 輸送 | JSON-RPC over HTTPSのみ。 RESTおよびgRPCバインディングは提供されません。 |
| プッシュ通知 | サポートされていません。 ストリーミングまたは`GetTask`を使用して、後でタスクを確認します。 |
| 範囲 | 学習者の使用例のみ。 ハウツーガイダンスでは、管理者、作成者、管理者のタスクではなく、学習者としてAdobe Learning Managerを使用する方法について説明します。 |

## プロトコルとテクニカルリファレンス

| 能力 | 詳細 |
| --- | --- |
| 公代理人 | `almLearnerAssistant` |
| プロトコルバージョン | A2A 1.0 （現在、`A2A-Version: 1.0`）。 従来の0.3スタイルの呼び出しも、古いA2Aクライアントとの互換性のために受け入れられます。 |
| 輸送 | JSON-RPC 2.0 over HTTPS |
| メソッド(1.0) | `SendMessage`, `SendStreamingMessage`, `GetTask`, `CancelTask`, `GetExtendedAgentCard` |
| ストリーミング | `SendStreamingMessage` (1.0)または`message/stream` (0.3)経由でサポート – 応答は生成時に段階的に配信されます |
| 入力形式 | `text/plain`, `application/json` |
| 出力形式 | `text/plain`、JSONデータ部分および成果物に構造化データが含まれています |
| 認証 | Adobe Learning Manager OAuthアクセストークン(`Authorization: oauth <token>`) |
| プロバイダー | Adobe |

## クライアント実装チェックリスト

1. `/.well-known/agent-card.json`を取得し、プロトコルバージョンの`supportedInterfaces`のエンドポイントを使用します。ハードコードしないでください。 サインイン後、`GetExtendedAgentCard`に電話して、学習者のアカウントで有効になっている機能を確認してください。
2. HTTP 401で`Authorization: oauth <token>`を送信します。トークンを更新して再試行してから、学習者にサインインを依頼してください。 トークンのハードコードやログ、URLへの保存、ブラウザのクッキーのコピーは絶対に行わないでください。
3. `A2A-Version: 1.0`を送信し、1.0のメソッド名とメッセージ形式を使用します（または、一貫して0.3）。
4. 要求ごとに新しい`id`と`messageId`を生成します。
5. 最初のターンで`contextId`を省略し、返されたターンをフォローアップに再利用します。 `INPUT_REQUIRED`に返信するときにのみ`taskId`を追加します。
6. 各SSE `data:`イベントを個別に解析します。`\r\n`行末を受け入れます。
7. 回答テキストを順に追加し、`isFullResponse: true`のテキストとフレームをスキップします。
8. マーカー番号をキーとする&#x200B;**ごと**&#x200B;個の`citations`アーティファクト（`isFullResponse: true`個を含む）を使用して`[^n]`個のマーカーを解決します。学習オブジェクトと文書の引用の両方をサポートします。
9. OAuthアプリケーションの学習者アクセストークンを使用し、リフレッシュトークンで更新して、不透明（JWTではない）として扱います。
10. `result.task`から`SendMessage`のタスクを読み取りますが、`result`から`GetTask`/`CancelTask`のタスクを直接読み取ります。
11. アーティファクト名または`data.type`で構造化フレームをディスパッチします。順番は維持し、不明な型は無視します。
12. `TASK_STATE_COMPLETED`、`TASK_STATE_INPUT_REQUIRED`、`TASK_STATE_FAILED`、`TASK_STATE_CANCELED`および`TASK_STATE_REJECTED`をターンの終了点として扱います(0.3: `"final": true`)。
13. ErrorInfo `reason`が存在する場合は`error.code`までにエラーを処理します。HTTP 429で元に戻します。少なくとも120秒のタイムアウトを使用します。
14. 学習者の単語は変更せずに転送します。ルーティング指示やクライアント側ルーティングは追加しないでください。
15. `respondingEntity`は診断のみに使用します。

## ブラウザーベースのクライアント

A2Aエンドポイントは、Webページからのクロスオリジン(CORS)要求をサポートしていません。 サーバーまたは別のバックエンドコンポーネントから呼び出し、アクセストークンをブラウザーコードではなくサーバー側に保持します。

統合に関する質問については、Adobe Learning Managerアカウントチームにお問い合わせください。
