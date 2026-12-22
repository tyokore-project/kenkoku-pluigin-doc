---
title: 設定
description: config.yml の設定項目
---

`config.yml` はプラグインのデータフォルダ（`plugins/KenkokuPlugin/config.yml`）にあります。初回起動時に同梱の既定値で生成されます。

## 変更の反映方法

`config.yml` を再読込するコマンドはありません。編集したらサーバーを再起動してください。

定義ファイル（`npcs/`・`trades/`・`items/`・`countries/`・`roles/`）は、サーバーを止めずにコマンドで再読込できます。

| 変更したもの | 反映方法 |
|---|---|
| `config.yml` | サーバーを再起動 |
| `npcs/`・`trades/` | `/npcupdate`（NPC と取引）または `/kupdate`（[対象範囲](/docs/commands/)） |
| `items/` | `/kupdate` |
| `items/system-items/`（お財布・紙幣・スポーンエッグの見た目） | サーバーを再起動（`/kupdate` でも再読み込み） |
| `countries/` | `/kcountry import`・`/kcountry export` |
| `roles/` | `/krole reload`（役職だけを再読込）。`/kupdate` でも再読込されます |

## currency

通貨の名称と表示単位です。

| キー | 既定値 | 意味 |
|---|---|---|
| `name` | `共通通貨` | 通貨名。紙幣などの表示に使われます |
| `unit` | `G` | 金額に付ける単位 |

## master-data

| キー | 既定値 | 意味 | 注意 |
|---|---|---|---|
| `format` | `hocon` | 定義ファイルの形式（`hocon` / `json` / `csv` / `yaml`） | `npcs` / `trades` / `items` / `countries` の全フォルダに適用されます。形式に合う拡張子のファイルだけを読みます。CSV は NPC 定義でのみ使えます |

## npc

NPC 関連の設定です。定義の書き方は[NPC・取引](/docs/npc-trading/)のページを参照してください。

| キー | 既定値 | 意味 | 注意 |
|---|---|---|---|
| `directory` | `npcs` | NPC 定義ファイルを置くフォルダ（データフォルダ基準） | |
| `gui` | `normal` | NPC 画面の描画方法（`normal` / `skript` / `original`） | サーバー単位の設定です |
| `teleport-display-command` | 空 | テレポート専用 NPC に話しかけたとき実行するコマンド | `gui: skript` のときに使います。空だと一覧を表示しません |
| `trade-display-command` | 空 | 取引 NPC に話しかけたとき実行するコマンド | `gui: skript` のときに使います。空だと取引画面を開けません |

`gui` の値の意味は次のとおりです。

| 値 | 内容 |
|---|---|
| `normal` | バニラの画面。取引は村人の取引画面、テレポートは近隣ポイントを商人画面に表示 |
| `skript` | Skript のチェスト GUI。`npc.teleport-display-command` と `npc.trade-display-command` を実行 |
| `original` | プラグイン内の Dialog GUI（Java 版）。統合版はリソースパック側で対応 |

## trades

| キー | 既定値 | 意味 |
|---|---|---|
| `directory` | `trades` | 取引定義ファイルを置くフォルダ（データフォルダ基準） |

## items

| キー | 既定値 | 意味 | 注意 |
|---|---|---|---|
| `directory` | `items` | オリジナルアイテム定義を置くフォルダ | システムアイテムは `items/system-items/` に生成されます |
| `embedded-command-allowlist` | `give`, `tellraw`, `say`, `title`, `playsound`, `particle`, `effect` | `/kembed` で埋め込んだコマンドのうち実行を許可するコマンド名（先頭の `/` なし） | ここにないコマンドは実行せず警告ログを出します。空のリストにするとすべて拒否します。キー自体がない場合は同梱の既定リストが有効です |

`kenkoku.item.admin` は実質的にコンソールコマンド実行権限になります。付与先を限定してください。

## storage

| キー | 既定値 | 意味 | 注意 |
|---|---|---|---|
| `driver` | `sqlite` | 保存先（`sqlite` / `mysql` / `postgresql`） | |
| `file` | `kenkoku.db` | SQLite のファイル名（データフォルダ内） | `driver: sqlite` のときに使います |
| `host` | 未設定（config.yml ではコメント） | MySQL / PostgreSQL のホスト | 外部 DB を使うときだけ設定します。未指定時の既定は `127.0.0.1` |
| `port` | 未設定（config.yml ではコメント） | 接続ポート | 利用する DB サーバーに合わせます。未指定時の既定は MySQL `3306` / PostgreSQL `5432` |
| `database` | 既定では未設定（例: `kenkoku`） | データベース名 | |
| `user` | 既定では未設定（例: `kenkoku`） | 接続ユーザー | |
| `password` | 既定では未設定（例: `${KENKOKU_DB_PASSWORD}`） | 接続パスワード | 平文で書かず、環境変数を参照します |

`host` から `password` までは既定でコメントアウトされています。MySQL / PostgreSQL を使うときだけコメントを外して設定してください。

パスワードは `password: ${KENKOKU_DB_PASSWORD}` のように環境変数で渡し、起動環境に `KENKOKU_DB_PASSWORD` を設定します。`${名前}` の部分は起動時に環境変数の値へ置き換わります。

## countries

| キー | 既定値 | 意味 | 注意 |
|---|---|---|---|
| `directory` | `countries` | 国データの import / export に使うフォルダ | `/kcountry import` で取り込み、`/kcountry export` で書き出します。国籍は変動データなので DB で管理されます。国王は `kings` を書いたファイルだけ置き換えます |

## roles

| キー | 既定値 | 意味 | 注意 |
|---|---|---|---|
| `directory` | `roles` | 役職定義フォルダ（データフォルダ基準） | 1ファイル=1役職。役職ファイルは常に HOCON（`.conf`）で、`master-data.format` の対象外です。`_` で始まるファイルは読みません |
| `apply-permissions` | `true` | 付与済み役職の権限を `PermissionAttachment` で適用するか | `false` の場合は何も適用しません |

役職ファイルの例です。

```hocon
# roles/king.conf
id = "king"
name = "国王"
permissions = ["kenkoku.role.king", "kenkoku.country.admin"]
```

## migration

| キー | 既定値 | 意味 | 注意 |
|---|---|---|---|
| `source-file` | 空 | 既存 SQLite データを現在の保存先へ移行するときの移行元ファイル（データフォルダ基準） | 起動時に一度だけ実行され、成功すると空に戻ります。プレイヤーが1人もいない状態で実行してください |

## 設定例

MySQL へ保存先を変える例です。パスワードは環境変数から読みます。

```yaml
storage:
  driver: mysql
  host: 127.0.0.1
  port: 3306
  database: kenkoku
  user: kenkoku
  password: ${KENKOKU_DB_PASSWORD}
```
