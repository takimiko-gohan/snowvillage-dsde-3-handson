# 需要予測ハンズオン（東京23区 × SNOW BAKERY）

架空のカフェ・ベーカリーチェーン「SNOW BAKERY」の店ごとの毎日の売上を、Snowflakeで予測します。

- **ハンズオン①**（`01_forecast_ml_functions.ipynb`）：ML関数 `FORECAST`を使って店ごとの売上を予測する
- **ハンズオン②**（`02_global_model_ds.ipynb`）：Snowflake MLを使ってより高度なML環境を構築する
---

## 参加者の方へ：事前準備（約5分）

ハンズオン当日までに、次の **ステップ1〜3** を済ませてください。

### 必要なもの
- Snowflake アカウント（**トライアルアカウントで大丈夫です**。https://signup.snowflake.com/ から作れます）
- ACCOUNTADMIN ロールを使えるユーザー（トライアルで作ったユーザーなら使えます）

### ステップ1：データを作る（ワークシートで1回実行するだけ）
1. Snowsight にログインし、左のメニューから **Projects » Workspaces** を開く
2. **＋ Add new » SQL File** で新しい SQL ファイルを作る
3. [`setup/setup.sql`](setup/setup.sql) の中身を**すべて**コピーして貼り付ける
4. 右上の **▶ の横の ▼ » Run All**（すべて実行）をクリックする（Mac は ⌘+Shift+Enter、Windows は Ctrl+Shift+Enter）
5. 2〜3分待つ。**最後の結果が 0 行**なら準備完了です

このスクリプトがすること：
| 順番 | 内容 |
|---|---|
| 1 | GitHub の公開リポジトリにつなぐ設定を作る（`DSDE3_GIT_API`。ここだけ ACCOUNTADMIN を使います） |
| 2 | データベース `DF_HANDSON` を作り、このリポジトリを Snowflake に取り込む |
| 3 | `sql/` の SQL を順に実行して、駅・人口などの公開データ、合成した売上データ、学習用のビューを作る |
| 4 | データのチェック結果を表示する（エラーが 0 行なら OK） |

### ステップ2：ノートブックを Workspace に入れる
GitHub のこのリポジトリから、`01_forecast_ml_functions.ipynb` と `02_global_model_ds.ipynb` をダウンロードします。Workspace の **＋ Add new » Upload Files** でアップロードしてください。

### ステップ3：ノートブックがデータを読めるか確かめる
1. `01_forecast_ml_functions.ipynb` を開く
2. 右上の **Connect** から、ノートブックのサービス（Container Runtime）に接続する（初回は数分かかります）
3. 上から **「ロールを切り替え」「ウェアハウスを指定」「データ準備」** の3つのセルを実行する
4. 「**データは準備できています**」と表示されれば完了です。ハンズオン当日は、この続きから始めます

---

## 1. 題材

| 項目 | 内容 |
|---|---|
| 舞台 | 東京23区にある架空のカフェ・ベーカリーチェーン「SNOW BAKERY」（約100店＋10月開業予定の2店） |
| 予測対象 | 店舗 × 日の売上 |
| 業態 | 駅ナカ（乗降客数の上位駅）／駅前（駅から 80〜250m）／住宅街（駅から 600m 以上・人口の多いメッシュ） |
| 期間 | 売上 2024-10-01〜2026-09-30（2年）、カレンダー・天気・販促は 2026-10-31 まで |
| ①（初学者） | `FORECAST`（12店 × 日次、外生変数つき）と特徴量の重要度 |
| ②（DS） | XGBoost のグローバルモデル（全店を1モデル）。ホライズンを考えたラグ、期間をずらしたバックテスト、**Experiment Tracking で特徴量追加の効果を比較**、FORECAST との比較、新店・開業予定店の予測、SHAP、Model Registry → SQL 推論 |

### 実データと合成データの区別

| 種類 | データ | 出典 |
|---|---|---|
| 実データ | 駅の位置・乗降客数、500m メッシュ人口（2020年）、23区の境界、鉄道路線 | 国土交通省「国土数値情報」（S12 / N02 / N03 / 500mメッシュ別将来推計人口） |
| 実データ | 祝日 | 内閣府（`11_ref_holiday.sql`。公開前に内閣府の CSV と突き合わせる） |
| 合成 | 店舗・日次売上・販促 | `20_src_synth.sql`。店の位置と売上の大きさは上の実データ（乗降客数・人口）から決める |
| 合成（当面） | 天気（東京） | 気象庁の過去データに差し替える前提（気象庁は国交省の外局） |



## 2. ファイル

| ファイル | 内容 |
|---|---|
| `setup/setup.sql` | **参加者が最初に実行するファイル**。Git 連携 → `sql/` を `EXECUTE IMMEDIATE FROM` で順に実行 |
| `01_forecast_ml_functions.ipynb` | ハンズオン①（FORECAST） |
| `02_global_model_ds.ipynb` | ハンズオン②（グローバルモデル＋Experiment Tracking） |
| `sql/00_setup.sql` | DB `DF_HANDSON` とスキーマ（REF / SRC_SYNTH / CONTRACT / ML） |
| `sql/10_ref_mlit.sql` | 国土数値情報の REF テーブル。**`tools/prepare_mlit.py` で生成する（現在は未生成の仮ファイル）** |
| `sql/11_ref_holiday.sql` | 祝日（2024-10〜2026-12）と特別期間（年末年始・お盆） |
| `sql/20_src_synth.sql` | 合成データ（店舗・天気・販促・日次売上） |
| `sql/30_contract_adapter_synth.sql` | 合成データ → CONTRACT。契約の仕様もここに記載 |
| `sql/31_contract_adapter_template.sql` | 実データ用アダプターのひな形（実行されない） |
| `sql/40_contract_check.sql` | 契約チェック（`CONTRACT.CHECK_RESULTS`） |
| `sql/50_ml_inputs.sql` | ML の入力（CONFIG、立地特徴量、日次の背骨、FORECAST/グローバルモデルの入力） |
| `tools/prepare_mlit.py` | 国土数値情報の zip → `sql/10_ref_mlit.sql`（講師が事前に1回だけ実行） |
| `mlit_raw/` | 国土数値情報の zip の置き場所 |

データは `setup/setup.sql` で作る。ノートブックの「データ準備」セルは、データがあるかと契約チェックの結果を確かめるだけ。
