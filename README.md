# PowerPlatform-DataverseAPI-PowerAutomate-GetTableMetadata

---

Dataverse のテーブル一覧を取得するクラウドフロー

表示名、論理名、種類などを、JSON と CSV で返します。Power Apps やほかのフローから呼び出せます。

## パッケージ

| ファイル | 内容 |
|---|---|
| `Solutions/GetDataverseTables_1_1_0_0.zip` | ソリューション `GetDataverseTables` (アンマネージド)。通常はこちらを使う |
| `Solutions/src/` | 上のソリューションのソース。`pac solution pack` でパッケージに戻せる |
| `Solutions/GetDataverseTables_1_0_0_0.zip` | 以前のソリューション。HTTP with Microsoft Entra ID で Dataverse Web API を呼び出す |
| `Flows/GetDataverseTables_20230315103103.zip` | 以前のフロー |
| `Schemas/` | 以前のフローの [JSON の解析] で使うスキーマ |

## 導入の手順

1. インポート先の環境に、次の接続を作ります。
   - Microsoft Dataverse
   - Power Apps for Makers
   - Office 365 Outlook
2. `Solutions/GetDataverseTables_1_1_0_0.zip` をインポートし、接続参照に接続を割り当てます。
3. フローの失敗をメールで受け取る場合は、環境変数 `GetDataverseTables 管理者のメール` に宛先を設定します。既定値の「なし」では通知しません。
4. フロー `GetDataverseTables` がオンになっていることを確認します。

Microsoft Dataverse は Premium コネクタです。

## 使い方

### 入力

| 名前 | 必須 | 内容 |
|---|---|---|
| `Environment` | いいえ | テーブルを調べる環境の URL、ID、または表示名。省略すると、フローがある環境を調べる |
| `CustomOnly` | いいえ | [はい] にすると、標準のテーブルを除く |
| `Prefix` | いいえ | 論理名の接頭辞 (`ya_` など)。指定すると、この文字列で始まるテーブルだけを返す |

`CustomOnly` を [はい] にしても、Microsoft のソリューションが追加したテーブルは残ります。自分で作ったテーブルだけを調べるときは、ソリューションの発行者の接頭辞を `Prefix` に指定します。

多対多のリレーションシップのために作られる中間テーブルは、一覧に含みません。

### 出力

| 名前 | 内容 |
|---|---|
| `tables` | テーブルの一覧。JSON の文字列 |
| `csv` | テーブルの一覧。見出しの行がある CSV。テーブルがないときは空 |
| `count` | テーブルの数 |
| `message` | 失敗したときの理由。成功したときは空 |

`tables` と `csv` には、次の列があります。

| 列 | 内容 |
|---|---|
| `displayname` | 表示名 |
| `logicalname` | 論理名 |
| `schemaname` | スキーマ名 |
| `entitysetname` | Web API の URL で使う名前 |
| `tabletype` | テーブルの種類。`Standard`、`Virtual` など |
| `iscustom` | カスタムテーブルのときは `true` |
| `ismanaged` | マネージドソリューションのテーブルのときは `true` |

### CSV ファイルに保存する例

呼び出し元のフローに、OneDrive for Business か SharePoint の [ファイルの作成] を追加し、[ファイル コンテンツ] に次の式を指定します。先頭に BOM を付けると、Excel で開いたときに文字化けしません。`GetDataverseTables` は、このフローを呼び出すアクションの名前に置き換えます。

```text
concat(decodeUriComponent('%EF%BB%BF'), outputs('GetDataverseTables')?['body/csv'])
```

## 1.0.0.0 からの変更

- 環境を指定できるようにしました。以前は、環境の一覧の先頭にある環境を調べていました。
- 環境の一覧を管理者として取得する処理と、HTTP with Microsoft Entra ID の接続をなくしました。
- 必要な列だけを、JSON と CSV で返すようにしました。以前は、取得した結果を返していませんでした。
- フローが失敗したときに、理由を返し、指定した宛先にメールで通知するようにしました。

---

Copyright (c) 2023 YA-androidapp(https://github.com/YA-androidapp) All rights reserved.
