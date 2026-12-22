---
title: コマンドリファレンス
description: プレイヤー向け・管理者向けコマンドの一覧
---

Kenkoku Plugin が提供するコマンドを、プレイヤー向けと管理者向けに分けてまとめます。

## 記法

- `<...>` は必須、`[...]` は任意の引数です。
- `|` は選択肢です。
- プレイヤーは名前・セレクタ（`@s` など）・UUID で指定できます。`@s` は実行者自身です。
- コマンドを実行できるのは、特に断りがない限りプレイヤーまたはコンソールです。「プレイヤーのみ」と書いたコマンドはゲーム内のプレイヤーが実行します。

## プレイヤー向け

| コマンド | 用途 | 権限 |
|---|---|---|
| `/ptp <ポイント名> [料金] [プレイヤー]` | 保存済みポイントへ移動します。料金・対象者を指定できるのは運営だけです（料金は 0〜1000000）。 | なし（料金・対象者の指定は `kenkoku.point.admin`） |
| `/ptlist [半径]` | 近隣のポイントを一覧します。半径の既定値は 50 ブロックです。 | なし |
| `/kenkoku-points [raw]` | 近隣ポイントのチェスト GUI を開きます（Skript と `kenkoku-points.sk` の導入時のみ使えます）。`raw` を付けると検索結果をチャットに表示します。 | なし |

- `/ptp`・`/ptlist` はプレイヤーのみ実行できます。
- お財布・紙幣・NPC との会話はアイテム操作や画面から使う機能で、コマンドではありません。詳細は[通貨・財布・紙幣](/docs/currency-wallet-banknotes/)と[NPC・取引](/docs/npc-trading/)を参照してください。

## 管理者向け

すべて既定では OP のみ実行できます。

| コマンド | 用途 | 権限 |
|---|---|---|
| `/pts <ポイント名> <料金\|-> [国名\|-]`<br>`/pts remove <ポイント名>` | 現在位置をポイントとして保存・更新、または削除します。料金の `-` は既存値を維持、国名は省略で既存を維持、`-` で解除します。プレイヤーのみ実行できます。 | `kenkoku.point.admin` |
| `/kbalance <get\|set\|add\|take> <プレイヤー> [金額]` | 共通通貨の残高を確認・補正します。金額は 0〜9223372036854775807 の整数です。 | `kenkoku.balance.admin` |
| `/krecovery list`<br>`/krecovery trade <プレイヤー> <取引ID>`<br>`/krecovery banknote <プレイヤー> <DEPOSIT\|WITHDRAWAL> <金額>` | 保留中の取引・紙幣を一覧し、対象を完全一致で指定した場合だけ保留を解除します。決済・返金・再実行は行いません。 | `kenkoku.recovery.admin` |
| `/npcspawn <egg\|place> <NPC ID>` | NPC のスポーンエッグを取得、または NPC を配置します。NPC ID は読み込まれた定義の ID です。 | `kenkoku.npc.spawn` |
| `/npcupdate` | NPC・取引の定義ファイルを再読込し、配置済みの NPC を置き換えます。 | `kenkoku.npc.spawn` |
| `/kupdate` | アイテム（システムアイテムを含む）・NPC・取引・役職の定義を再読込し、配置済みの NPC を置き換えます。 | `kenkoku.npc.spawn` |
| `/kitem give <プレイヤー> <識別子> [値] [データ...]` | アイテムを付与します。`wallet`・`banknote`・`spawn_egg` はプラグイン自身が使うアイテムで、`wallet` は値なし、`banknote` は金額、`spawn_egg` は NPC ID を値に指定します。それ以外はオリジナルアイテムとして `[値]` を個数、以降をデータとして扱います。 | `kenkoku.item.admin` |
| `/kembed <acquire\|pickup\|cursor\|move\|use\|consume\|drop>[,...] [--consume\|--keep] <command...>`<br>`/kembed clear` | 手に持ったアイテムへトリガー別のコマンドを設定・削除します。トリガーはカンマ区切りで複数指定できます。`--consume` は1件でもコマンドが実行された場合にアイテムを1個削除します。プレイヤーのみ実行できます。 | `kenkoku.item.admin`（実質コンソール実行権限） |
| `/kcountry create\|rename <ID> <名前>`<br>`/kcountry delete <ID>`<br>`/kcountry king <add\|remove> <ID> <プレイヤー>`<br>`/kcountry item [プレイヤー]`<br>`/kcountry manage`<br>`/kcountry import`<br>`/kcountry export` | 国と国王を管理します。`item` は国管理の帳簿を渡し、`manage` は国王メニューを開きます（プレイヤーのみ）。`import` は国定義ファイルを取り込み、`export` は有効な国をファイルへ書き出します（バックアップ）。`delete` は所属者を解除して履歴を残します。ID は整数です。 | `kenkoku.country.admin` |
| `/knationality set <プレイヤー> <国ID>`<br>`/knationality leave <プレイヤー>` | プレイヤーの所属国を設定・解除します。 | `kenkoku.country.admin` |
| `/krole list [国名]`<br>`/krole assign <プレイヤー> <役職>`<br>`/krole remove <プレイヤー> <役職>`<br>`/krole reload` | 役職を一覧・付与・解除・再読込します。一覧は国名で絞り込めます。オフラインの既知名も指定できます。 | `kenkoku.role.admin` |

旧コマンド（`/countryupdate`・`/kgive`・`/ksystemitem`）は廃止され、エイリアスはありません。`/countryupdate` は `/kcountry import`・`/kcountry export`、`/kgive`・`/ksystemitem` は `/kitem give` を使います。

## 権限一覧

| 権限 | 既定 | 用途 |
|---|---|---|
| `kenkoku.point.admin` | OP | ポイントの管理、`/ptp` の料金・対象者指定 |
| `kenkoku.balance.admin` | OP | 残高の確認・補正 |
| `kenkoku.npc.spawn` | OP | NPC の配置、`/npcupdate`、`/kupdate` |
| `kenkoku.item.admin` | OP | オリジナルアイテムの付与、埋め込みコマンドの編集 |
| `kenkoku.country.admin` | OP | 国・国王・国籍の管理 |
| `kenkoku.recovery.admin` | OP | 保留中の取引・紙幣の確認と解除 |
| `kenkoku.role.admin` | OP | 役職の管理 |

役職に設定した権限は、`roles.apply-permissions: true` の場合に `PermissionAttachment` で対象プレイヤーへ適用されます。同梱の `roles/system/king.conf` は国王用の目印として `kenkoku.role.king` を持ちます。役職ごとの権限名は定義ファイルの `permissions` で決まります。

## 実行例

```text
/ptp 王城
/ptlist 30
/kbalance get Steve
/kbalance add Steve 100
/npcspawn egg 8
/krole assign Steve king
```

## 運営コマンドの危険性

- `kenkoku.item.admin` は実質的にコンソールコマンド実行権限です。`/kembed` で埋め込んだコマンドはコンソール権限で実行され、実行できるコマンド名は `config.yml` の `items.embedded-command-allowlist` に限定されますが、引数までは制限されません。付与先を限定し、許可リストを安易に広げないでください。
- `/kbalance set` と `/kbalance take` は残高を直接変更します。確認なしで反映されるため、対象プレイヤーと金額を確認してください。
- `/krecovery` は保留を解除するだけで、決済・返金・再実行を行いません。結果を確認してから解除してください。
- `/kcountry delete` は所属者を解除し、履歴を残します。
- `/kcountry import` は定義ファイルを国データへ反映します。実行前にバックアップを取り、必要なら `/kcountry export` で現在のデータを書き出してください。
- `/npcupdate` と `/kupdate` は配置済みの NPC を置き換え、開いている取引画面を閉じます。プレイヤーが少ない時間帯に実行してください。
- `/kitem give <プレイヤー> banknote <金額>` は任意の金額の紙幣を作れます。通貨の価値に直結するため、実行できる人を限定してください。
