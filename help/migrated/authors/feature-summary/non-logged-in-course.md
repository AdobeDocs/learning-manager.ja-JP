---
title: 学習目標の検索メタデータの管理
description: メタタイトルとメタ説明を編集して、Adobe Learning Managerの検索エンジンとAIアシスタントでコース、学習パス、資格認定を表示する方法を制御します。
source-git-commit: d0e6ca1bc7e74c18b555ee253caae2ee4b7c8943
workflow-type: tm+mt
source-wordcount: '426'
ht-degree: 0%
---
<!--
# Create a course for non-logged-in Learners

Adobe Learning Manager allows Authors to make selected self-paced modules available to visitors without requiring them to sign in. This helps prospective learners preview course content before creating an account and allows organizations to make learning content accessible to a wider audience.

As an Author, you can control which supported course modules are publicly consumable, restrict public access when needed, and manage metadata for courses, learning paths and certifications to improve discoverability through search engines and AI assistants.
-->

# 学習目標の検索メタデータの管理

Adobe Learning Managerを使用すると、作成者はコース、学習パス、資格認定のメタデータを管理し、検索エンジンとAIアシスタントを使用して検出可能性を高めることができます。 これにより、将来の学習者が関連する学習の機会を見つけることができます。

作成者は、学習目標のメタタイトルとメタ記述を管理して、学習目標の情報を検索結果にどのように表示するかを制御できます。

>[!NOTE]
> 
> 学習目標が公開で検出されるのは、管理者が公開カタログを有効にし、関連するカタログを公開した場合のみです。 カスタムメタデータの編集には、管理者の設定が必要です。 検索とAI検出は、カスタムドメインを持つアカウントでのみ使用できます。

## 学習目標の検索およびAIメタデータの編集

管理者がメタデータの自動生成を有効にすると、Adobe Learning Managerは、メタタイトル、メタデータの説明、構造化データを含む、コース、学習パス、資格認定のメタデータを自動的に生成します。 検索エンジンとAIアシスタントは、この情報を使用して学習目標の詳細を検出し、表示します。 モジュールの内容を受信しません。

**検索とAIメタデータ**&#x200B;ページは、管理者が&#x200B;**公開カタログ**&#x200B;の設定で&#x200B;**各学習目標の入力**&#x200B;を有効にしている場合に、公開されたコース、学習パス、資格認定に対してのみ使用できます。 このオプションが有効になっていない場合、Adobe Learning Managerは自動生成されたメタデータを使用します。

作成者は、コース、学習パス、資格認定のメタタイトルとメタ説明を入力できます。 デフォルト値は次のとおりです。

- **メタタイトル**：学習目標のタイトルを使用します。

- **メタ説明**：学習目標の簡単な説明を使用します。

パブリッシュしたコースのメタデータをカスタマイズするには：

1. **コースカタログ**&#x200B;ページに移動します。

2. メタデータを編集するコースを開きます。

   ![コースの検索メタデータページ](./assets/course-search-metadata-page.png)

3. **メタデータの検索**&#x200B;を選択します。

   コースについて、次の詳細を含む&#x200B;**メタデータの検索**&#x200B;ページが開きます。

   1. **メタタイトル**：学習目標のタイトルを表示します。

   2. **メタ説明**：学習目標の簡単な説明を表示します。

4. 「**編集**」を選択します。

   ![コース検索メタデータの編集](./assets/edit-course-search-metadata.png)

5. コースの&#x200B;**メタタイトル**&#x200B;と&#x200B;**メタ説明**&#x200B;を入力します。

6. 「**保存**」を選択します。

   検索エンジンとAIアシスタントでは、編集するフィールドの値を自動生成するのではなく、カスタマイズした値を使用します。 メタタイトルまたはメタディスクリプションのみをカスタマイズした場合、他のフィールドは自動生成された値を保持します。

### よくある質問

<!--
+++ Why cannot an Author see the public consumption option?

The public consumption controls are available to Authors only after the Administrator enables public content playback in the Public Catalog settings. The Administrator must verify that public content playback is enabled in **Admin Settings** > **Public Catalog**.

+++
-->

+++ 作成者が検索メタデータを追加または編集できないのはなぜですか？

メタタイトルとメタの説明を編集するオプションは、学習目標の公開後にのみ使用できるようになります。 作成者は、検索メタデータを追加または編集する前に、学習オブジェクトを公開する必要があります。

+++
