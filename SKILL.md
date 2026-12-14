---
name: spss-stream-build
description: SPSS Modeler のストリームを Jython スクリプトで作って実行して、と依頼されたときに使う。「CSVを読んで集計・結合・派生するストリームを作って」「需要予測ストリームを作って」「分類モデルを作りたい」「回帰分析のストリームを生成して」「Expert Modelerで時系列予測して」「クラスタリングのモデルをSPSSで作って」「CSVからモデルを構築して」など。CSV を入力に、データの読み込み・加工（集計、結合、派生、フラグ展開など）と、目的に応じたモデルノードでストリームを構築し、実行・保存まで行う。
---

# SPSS Modeler ストリーム構築スキル

CSV データを入力に、データの読み込み・加工と、必要に応じて目的に合ったモデルノードの選定を行い、Jython スクリプトでストリームを構築して実行・保存まで行う。モデルを作らない（集計・結合・出力だけの）ストリームにも使う。

---

## Step 1 — CSV 構造を把握する

`read_file` で CSV の先頭 10〜20 行を読む。以下を把握する：

- フィールド名の一覧
- 日付・時刻フィールドの有無と形式
- 数値フィールドと文字列フィールドの区別
- 大まかなレコード数（行数）

---

## Step 2 — モデル種別を決定する

ユーザーの依頼内容と CSV 構造から、以下の表でモデル種別とノードを選ぶ。  
不明な場合は `ask_followup_question` で確認する。

| 目的 | ノード名（スクリプト名）| ナゲット名 | Target の型 |
|------|------------------------|------------|-------------|
| **時系列予測**（需要予測・売上予測など）| `ts` | `applyts` | Range（連続） |
| **回帰**（数値を予測）| `regression` | `applyregression`（予測列 `$E-<目的変数>`）| Range |
| **ランダムフォレスト回帰/分類** | `randomtrees` | `applyrandomtrees` | Range / Flag / Set |
| **ニューラルネット回帰/分類** | `neuralnet` | `applyneuralnet` | Range / Flag / Set |
| **二値分類** | `logistic` | `applylogistic` | Flag |
| **多値分類（決定木）** | `c50` | `applyc50` | Flag / Set |
| **決定木 CHAID** | `chaid` | `applychaid` | Flag / Set |
| **勾配ブースティング** | `gbm` | `applygbm` | Range / Flag / Set |
| **SVM** | `svm` | `applysvm` | Range / Flag / Set |
| **k-means クラスタリング** | `kmeans` | `applykmeansnode` | （Target なし）|
| **2 段階クラスタリング** | `twostep` | `applytwostep` | （Target なし）|

> **時系列データの判定基準**: 日付フィールドが存在し、予測対象が時間軸上の将来値 → `ts` ノードを選ぶ。

---

## Step 3 — 入力情報を確定する

CSV 読み取りで不明な項目のみ `ask_followup_question` で確認する。

**全モデル共通**
- CSV ファイルの絶対パス
- Target フィールド名（クラスタリングは不要）
- Input フィールド名（省略時: Target 以外の全数値フィールド）
- 出力 `.str` ファイルパス（デフォルト: CSV 同ディレクトリの `model.str`）

**時系列専用**
- 日付フィールド名 と フォーマット（例: `YYYY-MM-DD`）
- データ間隔（Day / Week / Month / Quarter / Year）
- 予測期間（デフォルト: 30）

---

## Step 4 — Jython スクリプトを生成する

`write_file` でスクリプトを CSV と同ディレクトリに保存する。

### 共通ヘッダー

> ⚠️ **`# -*- coding: utf-8 -*-` を先頭に書いてはいけない。** Jython は Unicode 文字列内のエンコーディング宣言を構文エラーとして扱う（`SyntaxError: encoding declaration in Unicode string`）。

```python
import modeler.api
import os

stream     = modeler.script.stream()
taskrunner = modeler.script.session().getTaskRunner()

# ⚠️ __file__ はバッチモード（clemb.exe -script）では未定義。絶対パスを直接指定すること。
# ⚠️ パスに日本語が含まれる場合は r"" ではなく u"" を使うこと。
#    r"" (バイト文字列) だと variablefile がファイルを開けず saveStreamToFile も失敗する。
# ⚠️ u"" を使う場合も、パス末尾に数字が続く場合は Unicode エスケープが 6 桁として誤認識される。
#    例: u"\u53162" は「化」(U+5316) + "2" ではなく「剆」(U+53162/6桁) として解釈される。
#    回避策: 文字列リテラルを分割する → u"\u5316" u"2"  または  u"可視化" u"2"
base_dir    = u"<絶対パス>"
csv_path    = u"<絶対パス>\\<ファイル名>.csv"
output_path = u"<絶対パス>\\<ファイル名>.str"
```

### ノード配置（重なり防止・可読性）

> ⚠️ **clemb のバッチ実行ではノード座標が最大 (1680, 1050) に丸められる。**
> `createAt(type, label, x, y)` や `setXYPosition` に大きな値（例: x=3000）を指定しても (1680, 1050) に張り付き、多数のノードが同一座標に潰れる。
> 「間隔を広げれば直る」わけではなく、**上限内の格子に収める**必要がある。

**推奨レイアウト（横 12 列 × 縦 7 行前後、約 50 ノードまで）**

- 横 12 列（`DX=120`）、行間 `DY=120`。メインの流れは **左→右**に並べ、12 列を超えたら **次の行（帯）へ折り返す**。
- **同じ行のノードは水平に揃える。隣り合う列を上下にずらす「ジグザグ配置」は読みにくいので使わない。**
  代わりに **ラベルを短く（8 文字程度）** して列間隔に収める。
- **結合ノード（`merge` / `append`）に合流する側の枝（サイド枝）は、メイン行の 1 つ上の行に置く**。結合の手前で終わらせ、結合ノードはメイン行に置く。
  結合が一直線に並ぶと「どれとどれが合流しているか」が読み取れないため、サイド枝を段違いにして合流を視覚化する。
- 座標は `P(col, row)` で明示指定し（自動採番しない）、サイド枝・メイン・折り返しの位置を設計できるようにする。

```python
COLS, DX, DY = 12, 120, 120
X0, Y0 = 50, 40

def P(col, row):
    assert 0 <= col < COLS
    return X0 + col * DX, Y0 + row * DY

def mk(typ, label, pos, src=None):
    n = stream.createAt(typ, label, pos[0], pos[1])
    if src is not None:
        stream.link(src, n)
    return n

# 例: データB（サイド枝, 行0）がデータA（メイン, 行1）のジョインに合流する
vf_d = mk("variablefile", u"データBCSV", P(0, 0))
# ... データBの加工 P(1,0)〜P(4,0) ...
vf_p = mk("variablefile", u"データACSV", P(2, 1))
# ... データAの加工 P(3,1)〜P(4,1) ...
mg = mk("merge", u"A_B結合", P(5, 1))           # メイン行で結合
stream.link(rn_p, mg); stream.link(rn_d, mg)    # 先にリンクしたAが入力1（主）
```

- ラベルは **8 文字程度まで**に短くする（「グループ別:指標A当たり量_全期間平均比」のような長い名前は隣に被る）。内部名・出力列名は長くてよく、ノードのラベルだけ短縮名（例: `指標A当たり量` → `A速度`）にする。
- 「グループ別」と「全体」のように同じ処理を繰り返す分岐は 1 本に統合してノード数を減らす（E 節の実例参照）。
- 保存後に `strcodec decode` した `stream.py` の `createAt(...)` 座標を `group x,y` で集計すれば、重複の有無を確認できる。


---

### データ入力・操作ノード

#### A. データ入力（`variablefile`）

```python
vf_node = stream.createAt("variablefile", u"CSVインポート", 50, 100)
vf_node.setPropertyValue("full_filename", csv_path)
vf_node.setPropertyValue("encoding", "UTF-8")
# タブ区切り: vf_node.setPropertyValue("delimit_tab", True)
```

#### B. 集計（`aggregate`）

```python
agg_node = stream.createAt("aggregate", u"日次集計", 200, 100)
stream.link(vf_node, agg_node)
agg_node.setPropertyValue("inc_record_count", False)
agg_node.setPropertyValue("keys", [u"<KEY1>", u"<KEY2>"])
# フィールドごとにキー付きで指定。出力フィールド名は「フィールド名_Sum」等になる
agg_node.setKeyedPropertyValue("aggregates", u"<FIELD>",  [u"Sum"])
agg_node.setKeyedPropertyValue("aggregates", u"<FIELD2>", [u"Mean"])
# 使える集計関数（ドキュメント確認済み）: Sum / Mean / Min / Max / SDev / Median / Count / Variance / FirstQuartile / ThirdQuartile
# ⚠️ "DistinctCount" / "CountDistinct" は存在しない
# ⚠️ "First" / "Last" はドキュメント未掲載（使用不可）
# ユニーク値数が必要な場合: 対象フィールド＋キーで aggregate → レコード数カウントの2段階方式で代替
```

#### C. 結合（`merge`）

```python
merge_node = stream.createAt("merge", u"マスタ結合", 350, 100)
stream.link(agg_node, merge_node)
stream.link(master_node, merge_node)
merge_node.setPropertyValue("method",      u"Keys")
merge_node.setPropertyValue("key_fields",  [u"<KEY_FIELD>"])  # keys ではなく key_fields
merge_node.setPropertyValue("common_keys", True)              # True = Inner join 相当
# 外部結合: merge_node.setPropertyValue("join", "FullOuter")
```

##### 外部結合（左外部結合など）の指定 — 実機確認済み（Modeler 19）

`join` の有効値は `Inner` / `FullOuter` / `PartialOuter`（`Outer` は無効）。
**片側の行を全て残す（左外部結合）** には `PartialOuter` + `outer_join_tag` を使う。タグ番号は **リンクした順（最初にリンクした入力が "1"）**。

```python
# データA（rn_p）を主、データB（rn_d）を従にして、Bに無いキーもA側の行を残す
mg = stream.createAt("merge", u"A_B結合", 0, 0)
stream.link(rn_p, mg)     # 入力1: 主（行を全て残したい側）
stream.link(rn_d, mg)     # 入力2: 従
mg.setPropertyValue("method", "Keys")
mg.setPropertyValue("key_fields", [u"日付", u"グループ"])
mg.setPropertyValue("common_keys", True)          # 外部結合でもキー重複を避けるため True のまま
mg.setPropertyValue("join", "PartialOuter")
mg.setKeyedPropertyValue("outer_join_tag", "1", True)    # 入力1の行を全て残す
mg.setKeyedPropertyValue("outer_join_tag", "2", False)
# 従側の項目は結合後に欠損になる → filler(replace_mode="Null", replace_with=u"0") で埋める
```

動作の傾向: `Inner` は両方にあるキーのみ / `FullOuter` は両側の全キー / `PartialOuter`(タグ1のみ True) は入力1の全キー / `PartialOuter`(タグ2のみ True) は入力2の全キーを残す。

> ⚠️ `primary_dataset` は `method="Rankedcondition"` のときだけ有効。`method="Keys"` では使えない（入力ノード名を渡すと「プロパティー 'primary_dataset' に対して有効ではありません」）。
> ⚠️ 縦結合（`append`）＋再集計で欠落を防ぐ回避策は読みにくいため、キーが揃う横結合はジョイン（外部結合）で表現する。`append` は「グループ別の下に全体行を足す」など行を積み上げる用途に使う。
> ⚠️ Jython の `print` に日本語の例外メッセージ（`str(e)`）や `u"..." % ...` の日本語混在文字列を渡すと `Cannot create PyString with non-byte value` で落ちる。検証用スクリプトの出力は ASCII にする。

#### C-2. 構成比・全体比率の算出

全体に対する割合（シェア %）を算出する場合、**パターン A（集計 ＋ レコード結合）を第一推奨**とします。データフローが自己完結し、更新漏れや実行順序の依存がありません。

##### パターン A（第1推奨）：全体集計 ＋ レコード結合（順序結合）

```python
# 1. グループ別に集計
agg_group = stream.createAt("aggregate", u"グループ別集計", 300, 100, source_node)
agg_group.setPropertyValue("keys", [u"group_key"])
agg_group.setKeyedPropertyValue("aggregates", u"value_x", [u"Sum"])

# 2. 全体合計を集計（keys を空リストに指定 → 1レコードの全体合計値が得られる）
agg_total = stream.createAt("aggregate", u"全体合計", 300, 200, source_node)
agg_total.setPropertyValue("keys", [])
agg_total.setKeyedPropertyValue("aggregates", u"value_x", [u"Sum"])
rename_node = stream.createAt("filter", u"合計改名", 400, 200, agg_total)
rename_node.setKeyedPropertyValue("new_name", u"value_x_Sum", u"total_value_x")

# 3. レコード結合（Order: 順序結合 / 1行の合計値を全グループ行に結合）
merge_node = stream.createAt("merge", u"全体合計結合", 500, 150)
stream.link(agg_group, merge_node)
stream.link(rename_node, merge_node)
merge_node.setPropertyValue("method", "Order")

# 4. 派生ノードで構成比（%）を算出
derive_node = stream.createAt("derive", u"構成比", 600, 150, merge_node)
derive_node.setPropertyValue("new_name", u"share_pct")
derive_node.setPropertyValue("formula_expr", u"round((value_x_Sum / total_value_x * 100) * 10) / 10")
```

##### パターン B（第2選択肢 / 大規模データ・パフォーマンス重視時）：グローバル値（`setglobals`）

レコード結合のオーバーヘッドを削減したい大規模データでは、`setglobals` ノードでグローバル値を算出し CLEM 式 `@GLOBAL_SUM` で参照します。

```python
# ⚠️ 注意: 後続ノードの実行前に glob_node.run([]) で事前計算が必要
glob_node = stream.createAt("setglobals", u"全体合計設定", 400, 100, agg_group)
glob_node.setKeyedPropertyValue("globals", u"value_x", [u"Sum"])
glob_node.run([])  # @GLOBAL_SUM を有効化するために先に実行

derive_node = stream.createAt("derive", u"構成比", 500, 100, agg_group)
derive_node.setPropertyValue("new_name", u"share_pct")
derive_node.setPropertyValue("formula_expr", u"round((value_x / @GLOBAL_SUM(value_x) * 100) * 10) / 10")
```

#### D. フィールド型・ロール定義（`type`）

```python
type_node = stream.createAt("type", u"フィールド型定義", 500, 100)
stream.link(merge_node, type_node)

# フィールドをインスタンス化（一時テーブルを実行して削除）
tmp = stream.createAt("table", u"_tmp", 650, 200)
stream.link(type_node, tmp)
tmp.run([])
stream.delete(tmp)

type_node.setKeyedPropertyValue(u"direction", u"<TARGET>", u"Target")
type_node.setKeyedPropertyValue(u"type",      u"<TARGET>", u"Range")

for f in [<INPUT_FIELDS_LIST>]:
    type_node.setKeyedPropertyValue(u"direction", f, u"Input")
    type_node.setKeyedPropertyValue(u"type",      f, u"Range")

for f in [<FLAG_FIELDS_LIST>]:
    type_node.setKeyedPropertyValue(u"direction", f, u"Input")
    type_node.setKeyedPropertyValue(u"type",      f, u"Flag")

# 日付フィールド（ts ノード用）
type_node.setKeyedPropertyValue(u"direction", u"<DATE_FIELD>", u"Input")
type_node.setKeyedPropertyValue(u"type",      u"<DATE_FIELD>", u"Range")

# splitFields のグループ分割フィールド: direction="Split" に設定する
type_node.setKeyedPropertyValue(u"direction", u"<SPLIT_FIELD>", u"Split")
type_node.setKeyedPropertyValue(u"type",      u"<SPLIT_FIELD>", u"Set")
```

#### E. フィールド派生（`derive`）

```python
# --- 1. 通常の派生（数値・文字列・カテゴリ） ---
derive_node = stream.createAt("derive", u"フィールド派生", 300, 100)
stream.link(prev_node, derive_node)
derive_node.setPropertyValue("new_name",     u"新フィールド名")
derive_node.setPropertyValue("formula_expr", u"<CLEM式>")   # formula は無効
# result_type は省略推奨。数値を返す式では設定不要（"Continuous" は実際には無効エラーになる）
# 文字列を返す式: 省略する / カテゴリ: "Nominal"

# --- 2. フラグフィールドの派生（result_type="Flag"） ---
# ⚠️ フラグ型派生の場合は formula_expr ではなく flag_expr を使用する
derive_flag = stream.createAt("derive", u"フラグ派生", 350, 100)
stream.link(prev_node, derive_flag)
derive_flag.setPropertyValue("new_name",    u"週末フラグ")
derive_flag.setPropertyValue("result_type", "Flag")
derive_flag.setPropertyValue("flag_expr",   u"曜日 >< [\"土\", \"日\"]")
derive_flag.setPropertyValue("true_value",  "T")
derive_flag.setPropertyValue("false_value", "F")

# --- 3. 複数フィールドの一括派生（mode="Multiple" + @FIELD） ---
# 複数フィールドに対して同一のCLEM式（前レコード参照など）を一括適用する
derive_mult = stream.createAt("derive", u"前日値一括取得", 400, 100)
stream.link(prev_node, derive_mult)
derive_mult.setPropertyValue("mode",           "Multiple")
derive_mult.setPropertyValue("fields",         [u"日付", u"指標A(t)", u"指標B(%)", u"指標C(分)"])
derive_mult.setPropertyValue("add_as",         "Prefix")          # "Prefix" または "Suffix"
derive_mult.setPropertyValue("name_extension", u"前日")           # 例: "前日" + "日付" → "前日日付"
derive_mult.setPropertyValue("formula_expr",   u"@OFFSET(@FIELD, 1)")
# ※ グループ内一括参照の場合:
# derive_mult.setPropertyValue("formula_expr", u"if 'グループ' = @OFFSET('グループ', 1) then @OFFSET(@FIELD, 1) else undef endif")
```

##### 実例: 複数指標の「前日値・差・比・過去7日平均・差・比」を 1 ノードずつで一括生成

KPI ごとに derive を作ると「KPI 数 × 比較指標数」のノードになり、ノード座標の上限（後述「ノード配置」節）に収まらず重なる。
`mode="Multiple"` + `@FIELD` で **比較指標ごとに 1 ノード**（KPI 数に依存しない）にまとめる。出力名は `<KPI名><name_extension>`（`add_as="Suffix"`）。

```python
KPI_NAMES = [u"指標A", u"指標B", u"指標C"]                # 比較したい KPI（事前にソート済み：グループ・日付昇順）
G1   = u"'グループ' = @OFFSET('グループ', 1)"              # 直前行が同一グループか
G7   = u"'グループ' = @OFFSET('グループ', 7)"              # 7行前まで同一グループか
AVG7 = u"round(((@SUM(@FIELD, 8) - @FIELD) / 7) * 100) / 100"   # 当日を除く過去7日平均

def multi(src, label, suffix, expr):
    d = stream.createAt("derive", label, 0, 0)
    stream.link(src, d)
    d.setPropertyValue("mode",           "Multiple")
    d.setPropertyValue("fields",         KPI_NAMES)
    d.setPropertyValue("add_as",         "Suffix")
    d.setPropertyValue("name_extension", suffix)
    d.setPropertyValue("formula_expr",   expr)
    return d

n = multi(sorted_node, u"前日値",       u"_前日値",
          u"if %s then @OFFSET(@FIELD, 1) else undef endif" % G1)
n = multi(n, u"前日差",       u"_前日差",
          u"if %s then round((@FIELD - @OFFSET(@FIELD, 1)) * 100) / 100 else undef endif" % G1)
n = multi(n, u"前日比",       u"_前日比",       # 比は「当日÷基準×100」。0 除算回避に /= 0
          u"if %s and @OFFSET(@FIELD, 1) /= 0 then round(@FIELD / @OFFSET(@FIELD, 1) * 1000) / 10 else undef endif" % G1)
n = multi(n, u"過去7日平均",   u"_過去7日平均",
          u"if %s then %s else undef endif" % (G7, AVG7))
n = multi(n, u"過去7日平均差", u"_過去7日平均差",
          u"if %s then round((@FIELD - %s) * 100) / 100 else undef endif" % (G7, AVG7))
n = multi(n, u"過去7日平均比", u"_過去7日平均比",
          u"if %s and %s /= 0 then round(@FIELD / %s * 1000) / 10 else undef endif" % (G7, AVG7, AVG7))
```

> ⚠️ 全期間平均のように **比較対象が別フィールド**（`merge` で結合した `<KPI>_全期間平均` など）の場合は `@FIELD` で表現できないため、KPI ごとに通常の derive で差・比を作る。
> ⚠️ `@OFFSET` / `@SUM` はレコード順依存。必ず `sort`（グループキー → 日付）の後段に置く。最初の行・先頭 7 行は `undef`（空欄）になる。
> ⚠️ 括弧付きフィールド名（例: `指標C(分)`）は CLEM 内でシングルクォートが必要。内部名を括弧なしにしてから、最後の `filter` で `指標C(分)` へリネームすると簡単。

##### 設計指針: 「グループ別」と「全体（全グループ）」は 1 本の処理にまとめる

グループ別 CSV と全体 CSV を別分岐で同じ派生を繰り返すとノード数が倍になる。
全体（日付単位に再集計し `グループ="全体"` を付与）を `append` でグループ別に縦結合 → KPI・比較指標を **1 本の処理で算出** → 最後に `select` で `グループ = "全体"` を Include / Discard に分けて、それぞれ `outputfile` に出す。

```python
# all_line: 日付のみで再集計 + derive グループ = "全体"
ap2 = stream.createAt("append", u"グループ別と全体を縦結合", 0, 0)
stream.link(base_line, ap2)
stream.link(all_line,  ap2)
ap2.setPropertyValue("match_by", "Name")
ap2.setPropertyValue("include_fields_from", "All")
# ...（KPI算出 → 比較指標 → 列名整形）...
sel_line = stream.createAt("select", u"グループ別抽出", 0, 0); sel_line.setPropertyValue("mode", "Discard"); sel_line.setPropertyValue("condition", u"グループ = \"全体\"")
sel_all  = stream.createAt("select", u"全体抽出",       0, 0); sel_all.setPropertyValue("mode",  "Include"); sel_all.setPropertyValue("condition",  u"グループ = \"全体\"")
```

> 比率系の指標は、全体行も **合計値（分子・分母となる元の値）から再計算**する（グループ別の比率を平均しない）。
> 「全期間平均」を `aggregate`（キー=グループ）で作る場合、全体行も同じキーで処理されるため、グループ別・全体それぞれの平均が得られる。

> 💡 **使い分けの指針**:
> - **1フィールドずつ複雑な条件式** でフラグを作る場合 → `derive`（`result_type="Flag"` + `flag_expr`）
> - **1つのカテゴリフィールドの値をすべて（または複数）一括** でフラグ化する場合 → `settoflag`

#### E-2. フラグの設定（`settoflag`）

名義型（カテゴリ）フィールドの各値を、複数のフラグフィールドに一括展開する（ダミー変数化・One-hot展開）。
グループ単位での集計（`aggregate=True`）と同時にフラグ化を行うことも可能。

> ⚠️ **生成フィールド名の命名規則（仕様・制約）**
> `extension` や `add_as` の指定にかかわらず、出力フィールド名は常に **`元フィールド名_値名`** の形式になります（例: 元フィールド `時間帯`、値 `朝` の場合は `時間帯_朝`）。
> また、`aggregate=True` を組み合わせた場合は `時間帯_朝_Mean` のように末尾に集計関数名が付与されます。

```python
flag_node = stream.createAt("settoflag", u"フラグ設定", 400, 100)
stream.link(prev_node, flag_node)

# 元フィールドと展開するカテゴリ値リストの指定（"all" で全値自動展開）
flag_node.setKeyedPropertyValue("fields_from", u"カテゴリ", [u"種別A", u"種別B", u"種別C"])
# または全カテゴリ値を展開する場合:
# flag_node.setKeyedPropertyValue("fields_from", u"カテゴリ", "all")

# True / False の値設定（デフォルトは "T" / "F"）
flag_node.setPropertyValue("true_value", "T")
flag_node.setPropertyValue("false_value", "F")

# キーフィールドによる集計を同時に行う場合（任意）
# flag_node.setPropertyValue("aggregate", True)
# flag_node.setPropertyValue("keys", [u"取引ID", u"顧客ID"])
```

#### F. 縦結合（`append`）

```python
append_node = stream.createAt("append", u"縦結合", 500, 100)
stream.link(node_a, append_node)
stream.link(node_b, append_node)
append_node.setPropertyValue("match_by",            "Name")  # match は無効
append_node.setPropertyValue("include_fields_from", "All")
```

#### G. CSV エクスポート（`outputfile`）

```python
# スクリプト名は "outputfile"（"variablefileexport" / "flat_file_export" は存在しない）
export_node = stream.createAt("outputfile", u"CSV出力", 600, 100)
stream.link(prev_node, export_node)
export_node.setPropertyValue("full_filename",   output_csv)
export_node.setPropertyValue("inc_field_names", True)           # write_field_names は無効
export_node.setPropertyValue("write_mode",      "Overwrite")    # Overwrite / Append
# encoding の選択:
#   "SystemDefault" → Windows の場合 Shift-JIS。Excel で直接開ける（推奨）
#   "UTF-8"         → UTF-8。テキストエディタ・Python での後処理向き。Excel では文字化けする
export_node.setPropertyValue("encoding",        "SystemDefault")
```

#### H-2. フィールドリネーム（`filter` ノード）

`aggregate` 後の `"フィールド名_Sum"` など自動生成された名前を変更する場合は `filter` ノードの `setKeyedPropertyValue("new_name", ...)` を使う。
> ⚠️ `setPropertyValue("renamed_fields", [...])` というプロパティは存在しない。

```python
rename_node = stream.createAt("filter", u"フィールドリネーム", 500, 100)
stream.link(prev_node, rename_node)
# setKeyedPropertyValue("new_name", 元のフィールド名, 新しいフィールド名)
rename_node.setKeyedPropertyValue("new_name", u"値_Sum",   u"全体合計")
rename_node.setKeyedPropertyValue("new_name", u"値_Sum_1", u"グループ1合計")
```

#### H-3. フィールド除外（`filter` ノード）

`filter` ノードでフィールドを出力から除外するには `include` キーを使う。

> ⚠️ `setKeyedPropertyValue("selected", ...)` は存在しない。正しくは `"include"` を使う。

```python
filter_node = stream.createAt("filter", u"フィールド除外", 500, 100)
stream.link(prev_node, filter_node)
# include=False でフィールドを除外（デフォルトは True で通過）
filter_node.setKeyedPropertyValue("include", u"<除外したいフィールド名>", False)
```

#### H. 条件抽出（`select`）

```python
select_node = stream.createAt("select", u"対象期間抽出", 800, 100)
stream.link(nugget, select_node)
select_node.setPropertyValue("mode",      "Include")
# 文字列型フィールドの場合: 文字列比較
select_node.setPropertyValue("condition", u"SDATE >= \"2025-12-01\"")
# Date 型フィールドの場合: to_date() でリテラルを Date 型に変換して比較
# select_node.setPropertyValue("condition", u"SDATE >= to_date(\"2025-12-01\")")
```

#### I. ソート（`sort`）

```python
sort_node = stream.createAt("sort", u"ソート", 700, 100)
stream.link(prev_node, sort_node)
# keys: [[フィールド名, "Ascending" or "Descending"], ...]
sort_node.setPropertyValue("keys", [[u"グループ", "Ascending"], [u"年月", "Ascending"]])
```

#### J. ストリーム内のノード探索・接続の取得・削除（既存ストリームを編集するとき）

`openStreamFromFile` で開いたストリームを編集する場合の API。

```python
stream = taskrunner.openStreamFromFile(str_path, True)

# 上流・下流ノードの取得は stream のメソッド（node のメソッドではない）
ups   = stream.predecessors(node)    # list
downs = stream.successors(node)      # list
# ⚠️ node.predecessorCount() は 'int' object is not callable になる

# 同名ラベルのノードが多いので、ラベルではなくプロパティで探す
def find_derive(new_name):
    for n in stream.iterator():
        if n.getTypeName() == "derive" and n.getPropertyValue("new_name") == new_name:
            return n

# 削除は1ノードずつ探し直す
# ⚠️ iterator() を回しながら stream.delete() すると一部が削除されず残る
for lab in [u"旧ノードA", u"旧ノードB"]:
    while True:
        hit = None
        for n in stream.iterator():
            if n.getLabel() == lab:
                hit = n
                break
        if hit is None:
            break
        stream.delete(hit)
```

> `table` ノードは `run()` すると「No executable nodes found」になることがある。ファイル出力は `outputfile` / `plot`（`output_mode="File"`）を実行する。

---

### モデルノード別テンプレート

#### A. 時系列予測（`ts` / Expert Modeler）

##### A-1. splitFields 方式（推奨）— 1 ノードで全グループ同時予測

> **前提条件**: TSノードで `splitFields` を指定してグループ分割予測を行う場合、事前にTypeノードにおいて、対象の分割フィールドのロール（`direction` プロパティ）を `"Split"` に設定しておく必要があります。
> ```python
> type_node.setKeyedPropertyValue(u"direction", u"<SPLIT_FIELD>", u"Split")
> ```

```python
model_node = stream.createAt("ts", u"時系列", 400, 100)
stream.link(type_node, model_node)

model_node.setPropertyValue("custom_fields",   True)
model_node.setPropertyValue("splitFields",     [u"<SPLIT_FIELD>"])
model_node.setPropertyValue("date_time_field", u"<DATE_FIELD>")
model_node.setPropertyValue("input_interval",  u"<INTERVAL>")
model_node.setPropertyValue("targets",              [u"<TARGET>"])
model_node.setPropertyValue("includeTargets",       [u"<TARGET>"])
model_node.setPropertyValue("targetField",          [u"<TARGET>"])
model_node.setPropertyValue("candidateTargets",     [u"<TARGET>"])
model_node.setPropertyValue("inputAndTargetFields", [u"<TARGET>"])
# フラグ類は events に指定。candidate_inputs と重複させると AEQTD0041W 警告が多発する
model_node.setPropertyValue("events",               [u"<FLAG1>", u"<FLAG2>"])
model_node.setPropertyValue("extend_records_into_future", True)
model_node.setPropertyValue("cal_PI",   True)
model_node.setPropertyValue("use_weight", True)
model_node.setPropertyValue("isOutputIntervalControlEnabled", True)
model_node.setPropertyValue("futureValue_type_method", u"specify")

print(u"時系列モデルを構築中...")
model_node.run([])
print(u"モデル構築完了")

nugget = stream.findByType("applyts", None)
```

##### A-2. select 分割 + ts 複数回方式

```python
model_node = stream.createAt("ts", u"時系列予測モデル", 400, 100)
stream.link(type_node, model_node)

model_node.setPropertyValue("custom_fields",   True)
model_node.setPropertyValue("use_period",      False)
model_node.setPropertyValue("date_time_field", u"<DATE_FIELD>")
model_node.setPropertyValue("input_interval",  "<INTERVAL>")
model_node.setPropertyValue("targets",              [u"<TARGET>"])
model_node.setPropertyValue("includeTargets",       [u"<TARGET>"])
model_node.setPropertyValue("targetField",          [u"<TARGET>"])
model_node.setPropertyValue("candidateTargets",     [u"<TARGET>"])
model_node.setPropertyValue("inputAndTargetFields", [u"<TARGET>"])
model_node.setPropertyValue("candidate_inputs", [u"<INPUT1>", u"<INPUT2>"])  # events と重複不可
model_node.setPropertyValue("events",           [u"<FLAG1>", u"<FLAG2>"])
model_node.setPropertyValue("method",            "ExpertModeler")
model_node.setPropertyValue("consider_seasonal", True)
model_node.setPropertyValue("detect_outliers",   True)
model_node.setPropertyValue("forecastperiods",   <FORECAST_PERIODS>)
model_node.setPropertyValue("extend_records_into_future", True)
model_node.setPropertyValue("conf_limits",    True)
model_node.setPropertyValue("conf_limit_pct", 95.0)

# 1 回目実行後: ナゲット ID を記録
results1 = []
model_node.run(results1)
nugget1 = stream.findByType("applyts", None)
nugget1_ids = set([id(nugget1)]) if nugget1 else set()

# 2 回目実行後: id() 差分で新ナゲットを識別
results2 = []
model_node2.run(results2)
nugget2 = None
cur = stream.findByType("applyts", None)
if cur and id(cur) not in nugget1_ids:
    nugget2 = cur
if nugget2 is None:
    nugget2 = nugget1  # 同一ノードが再利用された場合のフォールバック
```

---

#### B. 線形回帰（`regression`）

> ⚠️ スクリプト名は `regression`（ナゲットは `applyregression`）。`linearregression` / `applylinearregression` はこの環境では「不明なノード タイプ」になる（実機確認済み）。
> 予測値の列名は `$E-<目的変数>`（例: `$E-減速率_rpm_per_sec`）。CLEM 式では `'$E-減速率_rpm_per_sec'` とシングルクォートで囲む。

```python
model_node = stream.createAt("regression", u"線形回帰モデル", 400, 100)
stream.link(type_node, model_node)

results = []
model_node.run(results)

nugget = stream.findByType("applyregression", None)
```

##### 学習データと評価（スコアリング）データを分ける

ナゲットは学習時の入力（type ノード）に自動接続される。
「正常データのみで学習 → 異常を含む全データをスコアリング」のように入力を分けたいときは、ナゲットの接続を付け替える。

```python
nugget = stream.findByType("applyregression", None)
stream.disconnect(nugget)       # 学習側 (type ノード) との接続を外す
stream.link(all_data_node, nugget)   # スコアリング対象 (全データ) を接続
# ⚠️ disconnect は出力側のリンクも切る。下流ノードがある場合は先に stream.successors(nugget) を控えて再接続する
```

---

#### C. ランダムフォレスト（`randomtrees`）

```python
model_node = stream.createAt("randomtrees", u"ランダムフォレスト", 400, 100)
stream.link(type_node, model_node)
model_node.setPropertyValue("num_trees", 100)

results = []
model_node.run(results)

nugget = stream.findByType("applyrandomtrees", None)
```

---

#### D. ニューラルネット（`neuralnet`）

```python
model_node = stream.createAt("neuralnet", u"ニューラルネット", 400, 100)
stream.link(type_node, model_node)
model_node.setPropertyValue("hidden_layers",  [[10]])  # 隠れ層: 1層 10ユニット
model_node.setPropertyValue("max_iterations", 250)

results = []
model_node.run(results)

nugget = stream.findByType("applyneuralnet", None)
```

---

#### E. 決定木 C5.0（`c50`）

```python
model_node = stream.createAt("c50", u"C5.0 決定木", 400, 100)
stream.link(type_node, model_node)
model_node.setPropertyValue("output_type", "DecisionTree")  # or "RuleSet"

results = []
model_node.run(results)

nugget = stream.findByType("applyc50", None)
```

---

#### F. ロジスティック回帰（`logistic`）

```python
model_node = stream.createAt("logistic", u"ロジスティック回帰", 400, 100)
stream.link(type_node, model_node)
model_node.setPropertyValue("procedure", "Multinomial")  # or "Binomial"

results = []
model_node.run(results)

nugget = stream.findByType("applylogistic", None)
```

---

#### G. k-means クラスタリング（`kmeans`）

```python
# クラスタリング: Target 不要。全特徴フィールドを Input に設定する
model_node = stream.createAt("kmeans", u"k-meansクラスタ", 400, 100)
stream.link(type_node, model_node)
model_node.setPropertyValue("num_clusters",   4)        # ⚠️ "k" は無効。正しくは "num_clusters"
model_node.setPropertyValue("stop_on",        "Custom") # "Default" or "Custom"
model_node.setPropertyValue("max_iterations", 20)

results = []
model_node.run(results)

nugget = stream.findByType("applykmeansnode", None)  # ⚠️ "applykmeans" ではなく "applykmeansnode"
```

---

### モデルナゲット — SPV ファイル出力

`taskrunner.exportModelSummaryToFile` にナゲットノード自体を渡すと、モデルサマリーを SPV ファイルとして保存できる。

```python
spv_path = os.path.join(base_dir, "model_output.spv")

if nugget:
    taskrunner.exportModelSummaryToFile(nugget, spv_path, modeler.api.FileFormat.SPV)
    print(u"SPV保存完了: " + spv_path)
```

> - 第1引数は **ナゲットノード自体**（`applyts` 等）。`run()` で取り出した `DocumentOutput` ではない
> - `nugget.run(results)` → `results[0]` で `DocumentOutput` を取得して `exportDocumentToFile` に渡す方法では `results` が空になり 0 バイトの空ファイルになる
> - `modeler.api.FileFormat.SPV` を使う（文字列 `"SPV"` ではない）
> - `applyts` に限らず `exportModelSummaryToFile` が受け付けるナゲット全般に適用可能
> - SPV は SPSS Statistics ビューワーまたは Modeler のモデルビューワーで開ける
> - `FileFormat` には他に `HTML` / `PDF` / `RTF` / `MS_EXCEL2007` / `PNG` 等も利用可能

---

### グラフ出力テンプレート

> 💡 **グラフノード選定の指針**:
> スクリプトからの自動生成では `plot` / `timeplot` / `multiplot` / `distribution` などの標準グラフノードを使用してください。`graphboard`（グラフボード）ノードはスクリプトからのプロパティ設定が環境依存で失敗しやすいため（`AEQMJ0100E` エラー）、自動化スクリプトでの使用は避けることを推奨します。

#### 画像ファイル（PNG）としての保存設定

グラフノードを画像としてファイル保存する場合は、`output_mode` / `output_format` / `full_filename` を指定して `run([])` を実行します。

```python
graph_node = stream.createAt("plot", u"指標推移", 650, 100)
stream.link(prev_node, graph_node)
graph_node.setPropertyValue("x_field", u"date")
graph_node.setPropertyValue("y_field", u"yield_pct")
graph_node.setPropertyValue("style",   "Line")

# 画像ファイル出力設定（バッチ実行では output_mode="Screen" だとハングや警告の要因になるため "File" を指定）
graph_node.setPropertyValue("output_mode",   "File")
graph_node.setPropertyValue("output_format", "PNG")
graph_node.setPropertyValue("full_filename", u"C:/path/to/output/chart.png")
graph_node.run([])
```

#### `plot`（散布図・折れ線）

```python
scatter_node = stream.createAt("plot", u"散布図", 650, 100)
stream.link(prev_node, scatter_node)
scatter_node.setPropertyValue("x_field",     u"<X_FIELD>")
scatter_node.setPropertyValue("y_field",     u"<Y_FIELD>")
scatter_node.setPropertyValue("color_field", u"<COLOR_FIELD>")  # 任意: 色分けフィールド
scatter_node.setPropertyValue("style",       "Line")            # "Line" / "Point" / "Both"
scatter_node.setPropertyValue("x_mode",      "Sort")            # X軸をソート順に並べる場合

scatter_node.run([])
```

> ⚠️ `scatterplot` というノード名は存在しない。散布図・折れ線は `plot` ノードを使う。
> プロパティは `x_field` / `y_field` / `color_field`（`overlay_color` は無効）。

##### Flag 型フィールドで 2 色に色分けする場合

`color_field` に指定するフィールドが Flag 型でないと 2 色に色分けされない。
`plot` ノードの前に `type` ノードを挟んで Flag 型を明示する。

```python
# type ノードを挟んで色分けフィールドを Flag 型に設定
type_node = stream.createAt("type", u"型定義", 575, 100)
stream.link(prev_node, type_node)

# フィールドをインスタンス化するために一時 table を実行して削除
tmp = stream.createAt("table", u"_tmp", 575, 200)
stream.link(type_node, tmp)
tmp.run([])
stream.delete(tmp)

type_node.setKeyedPropertyValue(u"type",      u"<FLAG_FIELD>", u"Flag")
type_node.setKeyedPropertyValue(u"direction", u"<FLAG_FIELD>", u"Input")

scatter_node = stream.createAt("plot", u"散布図", 650, 100)
stream.link(type_node, scatter_node)   # type_node → scatter_node に接続
scatter_node.setPropertyValue("x_field",     u"<X_FIELD>")
scatter_node.setPropertyValue("y_field",     u"<Y_FIELD>")
scatter_node.setPropertyValue("color_field", u"<FLAG_FIELD>")

scatter_node.run([])
```

#### `multiplot`（推奨）— グループ別パネル表示対応

```python
sel_node = stream.createAt("select", u"期間フィルタ", 700, 100)
stream.link(nugget, sel_node)
sel_node.setPropertyValue("condition",       u"SDATE >= \"<DATE>\"")
sel_node.setPropertyValue("use_custom_name", True)
sel_node.setPropertyValue("custom_name",     u"SDATE >= \"<DATE>\"")

mp_node = stream.createAt("multiplot", u"線グラフ", 850, 100)
stream.link(sel_node, mp_node)
mp_node.setPropertyValue("panel_field", u"<SPLIT_FIELD>")
mp_node.setPropertyValue("x_field",    u"<DATE_FIELD>")
mp_node.setPropertyValue("y_fields",   [u"<TARGET>", u"$TS-<TARGET>"])

mp_node.run([])
```

#### `timeplot`（単一系列）

```python
sel_node = stream.createAt("select", u"期間フィルタ", 800, 100)
stream.link(nugget, sel_node)
sel_node.setPropertyValue("condition", u"date_before(<DATE_FIELD>, DATE(\"YYYY-MM-DD\")) = 0")
sel_node.setPropertyValue("mode", "Include")

tp_node = stream.createAt("timeplot", u"需要予測グラフ", 950, 100)
stream.link(sel_node, tp_node)
tp_node.setPropertyValue("y_fields", [u"<TARGET>", u"$TS-<TARGET>"])
tp_node.setPropertyValue("line",     True)
```

> `$TS-<TARGET>` = 予測値、`$TSLCI-<TARGET>` = 95% 信頼区間下限、`$TSUCI-<TARGET>` = 上限

---

### 共通フッター

```python
if nugget:
    table_node = stream.createAt("table", u"予測結果テーブル", 600, 100)
    stream.link(nugget, table_node)
else:
    print(u"警告: ナゲットが見つかりません")

taskrunner.saveStreamToFile(stream, output_path)
print(u"保存完了: " + output_path)
```

---

### エラー発生時の API ドキュメント照会

`mcp__ibm-docs__search_ibm_docs` で正確なプロパティ名・値を確認してから修正する。

```
product_id: "spss-modeler"
keyword:    "<ノード名> property"  # 例: "ts node property" / "variablefile encoding"
```

---

## Step 5 — スクリプトを実行する

`mcp__spss-clemb-mcp__execute_clemb` ツールを使って実行する。MCP サーバーが JAVA_TOOL_OPTIONS を自動設定するため、`.bat` ファイルや `cmd.exe` の準備は不要。

```
mcp__spss-clemb-mcp__execute_clemb
  script_file: "<SCRIPT_PATH>"
  log_file:    "<LOG_PATH>"
```

実行後は返却された `=== LOG FILE ===` セクションを確認する（別途 `read_file` は不要）。

---

## Step 6 — ログを確認して結果を報告する

`read_file` でログを読み、以下を確認する：

| 確認ポイント | OK の目安 |
|---|---|
| エラーなし | ログに `AEQMJ` エラーがない |
| モデル構築完了 | `ストリーム実行の成功` が 2 回以上（型定義実行 + モデル実行）|
| 時系列の場合 | `モデル '...' の構築に、X 分 Y 秒かかりました`（Expert Modeler は全候補評価のため数分かかる）|

---

## よくあるエラーと対処

| エラーメッセージ | 原因 | 対処 |
|---|---|---|
| `プロパティー 'delimiters' が定義されていません` | プロパティ名誤り | `delimit_other=True, other=","` を使う |
| `不明なノード タイプ 'streamingtimeseries'` | ノード名誤り | 時系列ノードのスクリプト名は `ts` |
| `'module' に、属性 'taskrunner' がありません` | taskrunner 取得方法誤り | `modeler.script.session().getTaskRunner()` を使う |
| `String incompatible with Measure` | type 値誤り | `"Continuous"` ではなく `"Range"` を使う |
| `ノードを作成できません: 不明なノード タイプ` | ノード名誤り | モデルノード対応表のスクリプト名を使う |
| `String incompatible with DateFormat` | `custom_date_format` 使用 | `stream.setPropertyValue("date_format", "YYYY-MM-DD")` + `custom_storage="Date"` を使う |
| `プロパティー 'agg_fields' が定義されていません` | aggregate プロパティ名誤り | `setKeyedPropertyValue("aggregates", field, ["Sum"])` を使う |
| `プロパティー 'keys' が定義されていません`（merge） | merge プロパティ名誤り | `setPropertyValue("key_fields", [...])` を使う（`keys` ではない） |
| `プロパティー 'join_type' が定義されていません` | merge プロパティ名誤り | `setPropertyValue("common_keys", True)` を使う |
| フラグ変数が時系列モデルで無視される | `custom_fields` 未設定 | `ts_node.setPropertyValue("custom_fields", True)` を指定する |
| グループ・カテゴリ別のモデルが作られない | splitFields 未設定 / Type ノードで direction が Split 以外になっている | A-1 の方式: Type ノードで `direction="Split"` + ts ノードで `splitFields=[u"<SPLIT_FIELD>"]` |
| `findByType(): 2nd arg can't be coerced to String` | `findByType` 第2引数誤り | 第2引数は常に `None`。複数ナゲット取得は `id()` 差分で識別する |
| `'ExtensionBuildM' has no attribute 'getOutputLinks'` | ts ノードに `getOutputLinks()` 呼び出し | `results` リストか `id()` 差分で取得する |
| CLEM 式の日本語が文字化け（`蠎苓` など） | JVM が UTF-8 でない | `JAVA_TOOL_OPTIONS="-Dfile.encoding=UTF-8"` を設定して実行する（Step 5 の MCP ツール経由なら自動設定される） |
| `AEQTD0041W: metricFieldList のフィールドが重複` | `candidate_inputs` と `events` に同じフィールド | フラグ類は `events` のみに指定し `candidate_inputs` と重複させない |
| `プロパティー 'formula' が定義されていません` | derive プロパティ名誤り | `formula_expr` を使う（`formula` は無効）|
| `値 'String' はプロパティー 'result_type' に対して有効ではありません` | derive の result_type 誤り | 有効値は `"Flag"` / `"Nominal"` / `"Continuous"` のみ。文字列を返す場合は省略する |
| `引数の型に演算子または関数を適用できませんでした: substring(日付, 整数, 整数)` | 日付型フィールドに文字列関数を適用 | `datetime_year()` / `datetime_month()` を使い `to_string()` で変換する |
| `関数 'year' は定義されていません` / `関数 'month' は定義されていません` | CLEM 日付関数名誤り | `year()` / `month()` は存在しない。正しくは `datetime_year()` / `datetime_month()` |
| `関数 'round' の引数数が誤っています` | `round(x, n)` は無効 | CLEM の `round` は1引数のみ（整数に丸める）。小数桁指定は不可 |
| `次の式に空の '()' があります` | `undef()` と書いた | `undef` はキーワード。括弧不要。`else undef endif` と書く |
| `プロパティー 'match' が定義されていません`（append） | append プロパティ名誤り | `match_by` を使う（`match` は無効）|
| `プロパティー 'write_field_names' が定義されていません` | outputfile プロパティ名誤り | `inc_field_names` を使う |
| CSV 出力が Shift-JIS になる / Excel で文字化け | outputfile のエンコーディング選択 | Excel で開くなら `"SystemDefault"`、UTF-8 テキスト処理なら `"UTF-8"` を指定する |
| `プロパティー 'renamed_fields' が定義されていません` | filter ノードのリネームプロパティ名誤り | `setKeyedPropertyValue("new_name", 元名, 新名)` を使う |
| `NameError: name '__file__' is not defined` | バッチモードで `__file__` を使用 | `base_dir = r"<絶対パス>"` を直接指定する（`__file__` はバッチモードで未定義）|
| `SyntaxError: encoding declaration in Unicode string` | スクリプト先頭に `# -*- coding: utf-8 -*-` を記述 | この行は Jython では書いてはいけない。削除する |
| `プロパティー 'k' が定義されていません`（kmeans） | kmeans のクラスタ数プロパティ名誤り | `"num_clusters"` を使う（`"k"` は無効）|
| `プロパティー 'stop_on_cycles' が定義されていません`（kmeans） | kmeans の反復停止プロパティ名誤り | `"stop_on"` + `"max_iterations"` を使う |
| `値 'Continuous' はプロパティー 'result_type' に対して有効ではありません` | derive の result_type に `"Continuous"` を指定 | `result_type` は省略する（数値返しは設定不要）|
| `値 '[DistinctCount]' はプロパティー 'aggregates' に対して有効ではありません` | 存在しない集計関数を指定 | 有効値は `Sum/Mean/Min/Max/SDev/Median/Count/Variance/FirstQuartile/ThirdQuartile` のみ。ユニーク数は2段階集計で代替 |
| ファイルを開けない / 保存失敗（パスに `åå¥` 等の文字化け） | パスに日本語フォルダ名を `r""` で指定している | `r""` を `u""` に変更する（例: `u"C:\\作業\\data.csv"`）|
| `プロパティー 'formula_expr' が定義されていません` / フラグ派生が動作しない | `derive` で `result_type="Flag"` 時に `formula_expr` を使用している | フラグ型派生では `flag_expr` プロパティを使用する（`formula_expr` は無効） |
| `プロパティー 'keys' が定義されていません`（settoflag 以外） | ノードタイプによるプロパティ名の混同 | `merge` ノードは `key_fields`、`sort` や `settoflag`（集計時）は `keys` を使用する |
| `settoflag` でサフィックスが付かない / `朝フラグ` にならない | Modeler の仕様上、`add_as`/`extension` 設定に関わらず `元フィールド名_値名` 形式で固定生成される | 想定されるフィールド名（`時間帯_朝` など）で後続ノード（Type / Aggregate / モデルなど）を記述する。必要に応じて `filter` ノードでリネームする |
| `ノードを作成できません: 不明なノード タイプ 'scatterplot'` | 散布図ノード名誤り | 散布図のスクリプト名は `plot`（`scatterplot` は存在しない）|
| `プロパティー 'overlay_color' が定義されていません`（plot） | plot ノードのプロパティ名誤り | 色分けは `color_field` を使う（`overlay_color` は無効）|
| `AEQMJ0424E: 関数 'not' の引数数が誤っています` / `AEQMJ0430E: 演算子 '~' は定義されていません` | `@NULL` の否定を括弧なしで書いた | `not(@NULL(x))` と括弧で包む。スペースなしの `not @NULL(x)` / `~@NULL(x)` / `@NULL(x)=0` は全て無効 |
| `AEQMJ0100E: グラフのための要求されたフィールドが選択されていません` | `graphboard` ノードのプロパティ設定不備 | `graphboard` ではなく `plot` / `timeplot` / `multiplot` / `distribution` などの標準グラフノードを使用する |
| バッチ実行で clemb がハングする / 警告が出る | グラフノードの `output_mode` が `"Screen"` になっている | `graph_node.setPropertyValue("output_mode", "File")` に設定し、`full_filename` を指定する |
| `IOError: [Errno 2] No such file or directory`（パスに日本語が含まれる） | JVM のデフォルト文字コードが CP932 で Jython のパスデコードに失敗 | 実行環境で環境変数 `JAVA_TOOL_OPTIONS="-Dfile.encoding=UTF-8"` を設定する |
| `makedirs() got an unexpected keyword argument 'exist_ok'` | Jython 2.x は Python 3 の `exist_ok` 引数に非対応 | `if not os.path.exists(dir): os.makedirs(dir)` に変更する |
| `プロパティー 'selected' が定義されていません`（filter ノード） | filter ノードのフィールド除外に誤ったプロパティ名を使用 | `setKeyedPropertyValue("include", フィールド名, False)` を使う（`selected` は無効）|
| `重複するフィールド名: <FIELD>`（merge ノード） | `common_keys=False` を指定すると結合キーが両側に残り重複する | `common_keys=True` にする（Inner join 相当。外部結合が必要な場合は `join` プロパティを別途確認）|
| `関数 '<フィールド名>' は定義されていません` / `フィールド '<単位>' は定義されていません`（括弧付きフィールド名） | CLEM 式内で `指標C(分)` のような括弧付きフィールド名が関数呼び出しと誤認識される | 中間フィールド名を括弧なしにするか、CLEM 式内でシングルクォートで囲む（例: `'指標C(分)'`）|
| Unicode エスケープ末尾の数字が 6 桁として誤認識（例: `u"\u53162"` → 「剆」） | `u"\u5316"` の直後に数字が来ると `\u53162`（6桁）として解釈される | 文字列リテラルを分割する → `u"\u5316" u"2"` または `u"可視化" u"2"` |
| ノードが重なって見える（座標が同一になる）。間隔を広げるほど悪化する | clemb のバッチ実行ではノード座標が **最大 (1680, 1050)** に丸められる（`createAt` / `setXYPosition` とも。大きい値を指定しても上限に張り付き、全ノードが同一座標に潰れる） | 座標を広げるのではなく、上限内の格子に収まるよう配置する（「ノード配置」節）。ノード数が多すぎる場合は複数フィールド派生（`mode="Multiple"`）等でノード数自体を減らす |
| `演算子 '<>' は定義されていません`（`AEQMJ0430E`） | CLEM に `<>` は無い | 「等しくない」は `/=` を使う |
| `ノードを作成できません: 不明なノード タイプ 'linearregression'` | 線形回帰のノード名誤り | `regression`（ナゲットは `applyregression`、予測列は `$E-<目的変数>`）を使う |
| `'int' object is not callable`（`predecessorCount`） | `node.predecessorCount()` はメソッドではない | `stream.predecessors(node)` / `stream.successors(node)` を使う |

---

## CLEM 式 リファレンス

CLEM 式は `derive` の `formula_expr`、`select` の `condition`、`filler` の置換条件など複数ノードで使用する。

### 文字列演算

| 演算・関数 | 説明 | 例 |
|---|---|---|
| `ITEM1 >< ITEM2` | 文字列連結 | `"prefix" >< to_string(num)` |
| `substring(STR, start, len)` | 部分文字列（文字列型のみ） | `substring(code, 1, 3)` |
| `to_string(ITEM)` | 数値→文字列変換 | `to_string(123)` → `"123"` |

> `substring` は**文字列型フィールドにしか使えない**。日付型フィールドに適用するとエラー。

### フィールド名に括弧が含まれる場合

CLEM 式内で括弧を含むフィールド名（例: `指標C(分)`）を使用すると、関数呼び出しと誤認識される。

| 記法 | 動作 |
|---|---|
| `指標C(分)` | 関数 `指標C` の引数 `分` と解釈 → エラー |
| `'指標C(分)'` | シングルクォートで囲むことでフィールド名として正しく認識 ✅ |
| 中間フィールド名を `metric_c_min` などに変更 | CLEM 式内で括弧を使わずに済む代替案 ✅ |

### 日付関数

`variablefile` が日付と自動認識したフィールドは Date 型になる。文字列関数は使えないため、以下の専用関数を使う。

| 関数 | 返り値 | 説明 |
|---|---|---|
| `datetime_year(DATE)` | 整数 | 年を返す（`year()` は存在しない）|
| `datetime_month(DATE)` | 整数 | 月を返す（`month()` は存在しない）|
| `datetime_day(DATE)` | 整数 | 日を返す |
| `datetime_weekday(DATE)` | 整数 | 曜日を返す |
| `date_months_difference(D1, D2)` | 実数 | D1 から D2 までの月数差 |
| `to_date(STRING)` | Date | 文字列 `"YYYY-MM-DD"` を Date 型に変換。select の condition で Date 型フィールドと日付リテラルを比較するときに使う（例: `SDATE >= to_date("2025-12-01")`）|

**YYYY-MM 文字列を生成する例**（`select` の condition や `derive` の `formula_expr` で使用）:

```python
# 月が1桁のとき "0" を前置して 2 桁に揃える
u"to_string(datetime_year(SDATE)) >< \"-\" >< "
u"(if datetime_month(SDATE) < 10 "
u"then \"0\" >< to_string(datetime_month(SDATE)) "
u"else to_string(datetime_month(SDATE)) endif)"
```

### 条件式

```
if <条件> then <真の値> else <偽の値> endif
```

> `end` ではなく **`endif`** で閉じる。

### 比較演算子

| 意味 | 記法 | 備考 |
|---|---|---|
| 等しい / より大 / 以上 など | `=` `>` `>=` `<` `<=` | |
| **等しくない** | **`/=`** | `<>` は無効（`AEQMJ0430E: 演算子 '<>' は定義されていません`）。`!=` も使わない |

```
if '前日値' /= 0 then 当日 / '前日値' else undef endif
```



### NULL・欠損値

| 記法 | 説明 |
|---|---|
| `undef` | NULL 値リテラル（キーワード）。`undef()` と括弧を付けるとエラー |
| `@NULL(FIELD)` | フィールドが NULL なら true を返す述語 |
| `@BLANK(FIELD)` | フィールドが空白（ユーザー欠損値）なら true |

> ⚠️ **`@NULL` の論理否定には括弧が必要。**
> `not @NULL(x)` / `~@NULL(x)` / `@NULL(x)=0` / `@NULL(x)='F'` はいずれもエラー。
> `not(...)` と括弧で包む形 `not(@NULL(x))` が正しい。
> または `mode="Discard"` + `condition="@NULL(フィールド名)"` でも同等。
>
> ```python
> # ✅ 推奨: Include モード + not() で包む
> sel_node.setPropertyValue("mode",      "Include")
> sel_node.setPropertyValue("condition", u"not(@NULL(フィールド名))")
>
> # ✅ 代替: Discard モード + @NULL をそのまま使う
> sel_node.setPropertyValue("mode",      "Discard")
> sel_node.setPropertyValue("condition", u"@NULL(フィールド名)")
> ```

### 前レコード参照（`@OFFSET`）

ソート済みデータで n 行前の値を参照する。主に `derive` で前月比・前日比の算出に使用。

```
@OFFSET(FIELD, n)   # n 行前の FIELD の値
@INDEX              # 現在の行番号（1 始まり）
```

**複数フィールドの一括前レコード参照（`@FIELD` 変数）**:
`mode="Multiple"` の derive ノードと組み合わせることで、複数フィールドの前レコード値を1ノードで一括生成できる。

```python
# 単純な前レコード参照（1ノードで全対象フィールドに適用）
u"@OFFSET(@FIELD, 1)"

# グループ内 前レコード参照（1ノードで全対象フィールドに適用）
u"if 'グループ' = @OFFSET('グループ', 1) then @OFFSET(@FIELD, 1) else undef endif"
```

**グループ内 前レコード参照（個別フィールド指定）**:
異なるグループ（拠点・カテゴリなど）の値と混ざらないよう、グループキーの一致を条件にする。

```python
# 1行前の同一グループの値を参照
u"if grp = @OFFSET(grp, 1) then @OFFSET(metric_min, 1) else undef endif"
```

**グループ内 移動平均の算出（当日を除く過去7日平均）**:

```python
# 7行前まで同一グループの場合、過去8日合計から当日を引いて7で割る
u"if grp = @OFFSET(grp, 7) then round(((@SUM(metric_min, 8) - metric_min) / 7) * 10) / 10 else undef endif"
```

**前月比（%）を整数で算出する例**（グループキー＝グループ、集計フィールド＝値_Sum）:

```python
u"if @INDEX > 1 and @OFFSET(グループ, 1) = グループ and @OFFSET(値_Sum, 1) > 0 "
u"then round((値_Sum / @OFFSET(値_Sum, 1)) * 100) "
u"else undef endif"
```

### 数値関数

| 関数 | 説明 |
|---|---|
| `round(x)` | 最近接整数に丸める（**1引数のみ**。`round(x, n)` は無効）|
| `int(x)` | 小数点以下を切り捨て |
| `abs(x)` | 絶対値 |

---

## クイックリファレンス

### 日付フィールドの読み込み

**パターン 1（推奨）**: type ノードで `direction="Input"` + `type="Range"` に設定するだけ。variablefile 側の設定は不要。

**パターン 2（必要な場合のみ）**:

```python
stream.setPropertyValue("date_format", "YYYY-MM-DD")
vf_node.setKeyedPropertyValue("use_custom_values", u"<DATE_FIELD>", True)
vf_node.setKeyedPropertyValue("custom_storage",    u"<DATE_FIELD>", "Date")
```

### `type` ノード プロパティ値

| `type` 値 | 意味 | `direction` 値 | 意味 |
|---|---|---|---|
| `"Range"` | 連続型（数値）| `"Target"` | 目的変数 |
| `"Flag"` | フラグ（2 値）| `"Input"` | 説明変数 |
| `"Set"` | 名義型（カテゴリ）| `"None"` | 除外 |
| `"OrderedSet"` | 順序型 | `"Partition"` | データ分割 |

### `ts` ノード `input_interval` 値

| 値 | データ間隔 |
|---|---|
| `"Day"` | 日次 |
| `"Week"` | 週次 |
| `"Month"` | 月次 |
| `"Quarter"` | 四半期 |
| `"Year"` | 年次 |

### `ts` ナゲットが生成するフィールド名

| フィールド名 | 内容 |
|---|---|
| `$TS-<TARGET>` | 予測値 |
| `$TSLCI-<TARGET>` | 信頼区間 下限（95%）|
| `$TSUCI-<TARGET>` | 信頼区間 上限（95%）|
