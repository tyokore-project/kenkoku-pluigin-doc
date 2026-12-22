---
title: オリジナルアイテム
description: 独自アイテムの定義と使い方
---

オリジナルアイテムは、`items/` フォルダの定義ファイルで作ります。お財布・紙幣・NPC スポーンエッグなど、プラグイン自身が使うアイテムは `items/system-items/` に別途生成されます。

## 定義ファイル

- `items/`（`config.yml` の `items.directory`）に置きます。
- 形式は `master-data.format` に従います（HOCON / JSON / YAML。CSV は非対応）。
- `_` で始まるファイル（テンプレートの `_example.conf`）は読み込まれません。
- 定義の反映は [`/kupdate`](/docs/commands/) で行います。

```hocon
# items/miner_potato.conf
id = 1
identifier = "miner_potato"
material = "minecraft:diamond_sword"
display_name = "鉱夫のポテト"
lore = [ "説明の1行目", "説明の2行目" ]
custom_data = { "kenkoku:example" = "value" }
enchantments = [ { key = "minecraft:sharpness", level = 5 } ]
```

## 定義の項目

| キー | 必須 | 意味 |
|---|---|---|
| `id` | 任意 | 内部 ID。省略すると自動採番されます |
| `identifier` | 必須 | アイテムの識別子。付与コマンドや取引で使います |
| `material` | 必須 | 元になるバニラのアイテムキー（`minecraft:diamond_sword` など） |
| `display_name` | 必須 | アイテムの表示名 |
| `lore` | 任意 | 説明文の行のリスト。上から順に表示されます |
| `custom_data` | 任意 | アイテムに保存する追加データ（キーと値） |
| `enchantments` | 任意 | エンチャントのリスト（`key` と `level`） |

## 識別子の規則

- 英小文字で始まり、英小文字・数字・アンダースコアだけを使います（例: `miner_potato`）。
- 一意にしてください。
- 識別子はアイテムの永続データ（`kenkoku:original_item_id`）に保存されます。同じ `material` でも識別子が違えば別のアイテムとして扱われます。

## custom_data の値

`custom_data` の値は基本的に文字列として保存されます。次の接頭辞を付けると型付きで保存されます。

```hocon
custom_data = {
  "kenkoku:example" = "value"
  "kenkoku:count" = "integer:7"
  "kenkoku:big" = "long:100"
  "kenkoku:flag" = "byte:1"
}
```

| 接頭辞 | 保存される型 |
|---|---|
| （なし） | 文字列 |
| `integer:` | 整数 |
| `long:` | 長整数 |
| `byte:` | バイト |

紙幣の金額など、数値として扱う値に使います。

## 埋め込みコマンドを定義に書く

`/kembed` と同じ設定を `custom_data` の次のキーで定義できます。

```hocon
custom_data = {
  "kenkoku:embedded_command_trigger" = "PICKUP"
  "kenkoku:embedded_commands" = "say @s hello\nsay done"
  "kenkoku:embedded_consume" = "byte:1"
}
```

| キー | 内容 |
|---|---|
| `kenkoku:embedded_command_trigger` | 実行するトリガー。カンマ区切りで複数指定できます |
| `kenkoku:embedded_commands` | 実行するコマンド。改行で区切ります |
| `kenkoku:embedded_consume` | `1` なら1件でもコマンドが実行された場合にアイテムを1個削除（0件なら削除しない） |

## システムアイテム

初回起動時に `items/system-items/` へ次のファイルが生成されます。これらは常に HOCON（`.conf`）で、`master-data.format` の対象外です。

| ファイル | アイテム | 使えるプレースホルダー |
|---|---|---|
| `wallet.conf` | お財布 | — |
| `banknote.conf` | 紙幣 | `%currency%`（通貨名）、`%value%`（金額）、`%unit%`（単位） |
| `npc_spawn_egg.conf` | NPC スポーンエッグ | `%id%`（NPC 定義 ID） |

`material` はバニラのアイテムキーです。`name` と `lore` を書き換えた場合は、サーバーを再起動してください（[`/kupdate`](/docs/commands/) でも再読み込みされます）。

## アイテムを付与する

`/kitem give` には `kenkoku.item.admin` が必要です。

### /kitem give

```text
/kitem give <プレイヤー> <識別子> [値] [{キー=値,...} | データキー 値 ...]
```

- プレイヤーは名前・セレクタ（`@s` は実行者自身）・UUID で指定できます。
- オリジナルアイテムの場合、値は個数で1〜64です（省略時は1）。
- 個数の後に、`custom_data` を追加・上書きできます。`{キー=値,...}` の形式か、`キー 値` の組を並べます。
- 未登録の識別子は拒否されます。

```text
/kitem give @s miner_potato 1 {kenkoku:example=hello}
```

### システムアイテムを付与する

識別子に `wallet`・`banknote`・`spawn_egg` を指定すると、プラグイン自身が使うアイテムを付与できます。

```text
/kitem give <プレイヤー> <wallet|banknote|spawn_egg> [値]
```

| 識別子 | 値 | 内容 |
|---|---|---|
| `wallet` | 不要 | お財布を付与 |
| `banknote` | 金額（正の整数） | 指定額の紙幣を付与 |
| `spawn_egg` | NPC ID | 指定 NPC のスポーンエッグを付与 |

プレイヤーは必須です。名前・セレクタ（`@s` は実行者自身）・UUID で指定できます。

## /kembed でアイテムにコマンドを埋め込む

手に持っているアイテム（メインハンド）へ、トリガー別のコマンドを設定します。プレイヤー専用のコマンドです。

```text
/kembed <acquire|pickup|cursor|move|use|consume|drop>[,...] [--consume|--keep] <command...>
/kembed clear
```

| トリガー | 実行されるタイミング |
|---|---|
| `acquire` | アイテムがインベントリに入ったとき（拾った・移動した・付与された） |
| `pickup` | 地面から拾い上げたとき |
| `cursor` | カーソルでアイテムを持ち上げたとき |
| `move` | インベントリ内で移動・整理したとき |
| `use` | 右クリック（空中・ブロック）したとき |
| `consume` | アイテムを消費したとき（食べた等） |
| `drop` | アイテムを捨てたとき |

- トリガーはカンマ区切りで複数指定でき、コマンド列は共通です。
- `--consume` は、1件でもコマンドが実行された場合にアイテムを1個削除します。1件も実行されなかった場合は削除しません。`--keep` は削除しません。省略すると既存の設定を維持します（初回は削除しません）。
- 同じトリガーで実行し直すと、コマンドが追加されます。
- `/kembed clear` で埋め込みコマンドを削除します。

### 実行できるコマンド（allowlist）

実行できるのは `config.yml` の `items.embedded-command-allowlist` に載っているコマンド名だけです。

- 既定は `give`、`tellraw`、`say`、`title`、`playsound`、`particle`、`effect` です。
- キーがない場合は同梱の既定リストが有効です。
- 明示的に空のリストにすると、すべて拒否されます。
- 許可されていないコマンドは実行されず、警告ログが出ます。
- 実際に有効な許可リストは起動時の INFO ログに出ます。

### 権限の注意

埋め込みコマンドはコンソール権限で実行されます。つまり `kenkoku.item.admin` を持つことは、実質的にコンソールコマンドを実行できることと同じです。付与先は限定してください。

## 表示の扱い

- `display_name` がアイテム名、`lore` が説明文になります。
- `lore` はリストの順にそのまま表示されます。`[key.use]` のようなトークンは、キーボード・スマホ・コントローラーそれぞれの操作キー名に置き換わります。
- 色コード（`&` など）は解釈されません。

## 注意点

- 識別子を変えると別のアイテムになります。既存のアイテムの識別子を書き換えないでください。
- `material` を変えても識別子が同じなら、同じアイテムとして扱われます。
- 定義ファイルの不正は、そのファイルだけが失敗します。[`/kupdate`](/docs/commands/) の結果で失敗件数を確認してください。
