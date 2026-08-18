---
title: "AIの集計ミスを機械で捕まえる——検算をコードに埋める設計"
emoji: "🧮"
type: "tech"
topics: ["python", "データ分析", "csv", "品質管理", "運用"]
published: false
---

こんな集計ミス、見たことありませんか。

AIに「受付データを種別ごとに集計して」と頼み、返ってきた集計表の合計が入力の行数とぴったり一致していた。だから疑わなかった。ところが後日、内訳を見た現場の担当者が言います——「折り返し不要のお客さんが一人もいないのは、ありえません」。

原因はたった1行。分類を `startswith()` で書いていたのです。日本語では「希望」が「希望しない」の接頭辞になるので、否定が肯定に吸い込まれます。**総数は変わらない**ため、合計の突合では絶対に捕まりません。

集計ミスでいちばん怖いのはこの形です。**エラーも出ず、合計も合う。** 目視レビューを何度通しても残ります。

この記事では、こういう間違いを機械で捕まえる検算モジュールを作ります。コードは4ファイル全文、ログは正常系・異常系とも実測を貼るので、コピペで再現できます。なお本文・ログに出てくる数値は、すべてこの記事のスクリプトが生成する**架空のダミーデータ**のものです（実在の業務データは使っていません）。

- 対象読者: CSVやスプレッドシートを集計して人に渡している方。AIに集計コードを書かせている方
- 環境: Python 3.10以上。**pip install は1回も使いません**（標準ライブラリのみ）
- 前編: [毎朝、無人でレポートが届く——Windowsタスクスケジューラ＋Pythonで作る「壊れたら気づく」自動化](https://zenn.dev/masumi_yamamoto/articles/unattended-daily-report-windows)（未読でも問題ありません）

前編では「レポートがそもそも作られたか」を別プロセスの見張り役に検査させました。今回はその内側、**「中身の数字が正しいか」**を扱います。

# 目視レビューはなぜ効かないのか

集計ミスは「レビューすれば防げる」と思われがちですが、実際にはほとんど防げません。理由は3つあります。

**1つ目。人は合計と外れ値しか見ません。** 内訳が静かに歪んでいても、その歪みが「ありそうな形」なら素通りします。

**2つ目。集計の間違いは一貫しています。** 手作業のミスは1件ずつバラバラに出ますが、コードのミスは全行に同じ方向で効きます。全部きれいに倒れているぶん、かえって自然に見えます。

**3つ目。表を受け取る人は正解を知りません。** 「折り返し不要が0件」に違和感を持てるのは業務を知る人だけで、集計を頼む人ほど元データを見ていません。

AIに集計させると、この3つが加速します。コードは数秒で出て、説明も理路整然としていて、エラーも出ません。読むべきコード量だけが増え、レビューの密度は下がる。私自身、AIに書かせた集計コードを「読んで確認した」つもりで通し、同じ型の取り違えを後から見つけたことがあります。

だから**チェックの主体を「人が読む」から「機械が実行する」へ移します。** 検算をコードに埋め込み、落ちたら成果物を作らせない。判定は終了コードで表す。前編と同じ考え方です。

# 検算の4つの型

実務で効くものを4つに絞りました。この4つを1つのライブラリ（`audit.py`）にまとめ、集計スクリプトから呼びます。

## 型1: 分類の全数監査（完全一致のみ）

分類は「生の値 → 表示ラベル」の**表**で持ち、判定は完全一致だけで行います。表にない値が1件でもあれば、そこで止めます。

一番やってはいけないのが、**未知の値を黙って「その他」に流す**ことです。「その他」バケツは、間違いを人の目から隠す装置になります。現場で新しい区分が増えても表記がゆれても、コードは何も言わずに動き続け、内訳だけが静かに歪みます。

「1件でも止める」は厳しすぎるようで、逆です。止まれば5分で直せます。流し続けると3ヶ月後、「その他が12%あるのはなぜ？」という原因不明の問いが残ります。

## 型2: 内訳の合計＝全体の突合

内訳を全部足したら全体に一致するか。古典的ですが、集計ループの取りこぼしや二重計上はこれでほぼ捕まります。

ひとつだけコツがあります。**全体は内訳とは別の経路で計算してください。** 同じループで足した値どうしを比べても、検算ではなく同語反復です。今回は内訳を分類ごとのループ、全体を全行の単純合計と、独立に出しています。

## 型3: 欠損率のチェック

欠損は「あるかないか」ではなく「率」で見ます。実務のデータで欠損ゼロはまずないので、しきい値を決め、超えたら警告、さらに超えたら停止にします。

見落としがちなのは、**欠損は空欄だけではない**点です。「未回答」「不明」「-」といった“欠損を表す文字列”を数えないと、欠損率を過小評価します。今回のダミーデータも空欄36件＋「未回答」11件で、空欄だけなら5.5%、両方で7.2%です。

そしてもう一点。欠損率が高いときは成果物の隅に注記を書いて済ませず、**「要確認事項」としてデータの持ち主に聞く**。注記は読まれません。

## 型4: 分類コードの静的検査（前方一致の禁止）

4つ目だけ毛色が違います。データではなく**コードを検査**します。

冒頭の事故がこれです。日本語では「希望」⊂「希望しない」のように肯定形が否定形の接頭辞になるため、`startswith()` で分類すると否定が肯定に吸い込まれます。しかも**総数は変わらない**ので、型2の合計突合は涼しい顔でPASSする（詳しくは後述）。

そこで `startswith` / `endswith` / 部分一致を**分類コードから機械的に締め出します**。Python標準の `ast` でソースを構文解析し、該当する書き方が残っていればNG。「気をつける」ではなく「書けないようにする」——これが4つ目の型です。

# 動くコード全文（4ファイル）

コードは [aggregation-audit-starter](https://github.com/masumiyamamoto76-pixel/aggregation-audit-starter) にも置いています。

```
aggregation-audit-starter/
├── audit.py                  # ① 検算ライブラリ（4つの型）
├── make_dummy_inquiries.py   # ② 練習用ダミーCSV生成
├── aggregate_inquiries.py    # ③ 検算つきの集計サンプル
└── legacy_classify.py        # ④ ★悪い例★ 前方一致で分類するモジュール
```

## ① 検算ライブラリ audit.py

本体です。4つの型と、検算レポートの書き出しだけを持ちます。集計の意味は一切知りません（＝どんな集計にも使い回せます）。

```python
# -*- coding: utf-8 -*-
"""
audit.py — 集計結果を機械で検算する最小ライブラリ（Python 3.10+ / 標準ライブラリのみ）

「集計した数字が間違っていた」を人間の目視で防ぐのは無理がある。
目視の代わりに、集計スクリプトの中へ検算を埋め込み、
おかしければ成果物を作らせずに止める——そのための道具。

用意している検算の型は4つ:

  1. classify_exact()        分類の全数監査。**完全一致だけ**で分類し、
                             分類表にない値が1件でもあれば NG（黙って「その他」に流さない）
  2. check_total()           内訳の合計 = 全体 の突合
  3. check_missing_rate()    欠損率のチェック。警告としきい値の2段構え
  4. check_no_partial_match() 分類コードの静的検査。startswith / endswith /
                             文字列の部分一致による分類を機械的に禁止する

使い方:
    from audit import Audit

    a = Audit("問い合わせ集計")
    counts = a.classify_exact(rows, "種別", TYPE_TABLE)
    a.check_total("種別別の件数合計 = 総行数", counts, len(rows))
    a.check_missing_rate(rows, "満足度")
    a.check_no_partial_match(__file__)
    a.finish("output/qa_report.txt")   # NGが1件でもあれば非0終了

終了コード（finish の既定）: 0 = OK（WARNは許容） / 5 = NGあり
"""
from __future__ import annotations

import ast
import sys
from collections.abc import Iterable, Mapping
from datetime import datetime
from pathlib import Path

OK = "OK"
WARN = "WARN"
NG = "NG"

# 欠損とみなす値の既定リスト（前後の空白を落としてから「完全一致」で判定する）
DEFAULT_MISSING_VALUES = (
    "", "-", "ー", "未回答", "未入力", "不明", "NA", "N/A", "null", "NULL",
)

# 分類に使ってはいけない文字列メソッド（静的検査で検出する）
FORBIDDEN_METHODS = ("startswith", "endswith")

# 行末にこのマーカーがあれば静的検査の対象外にする（分類以外の正当な用途のため）
ALLOW_MARKER = "audit: allow-partial"


def count_exact(
    rows: Iterable[Mapping[str, str]],
    column: str,
    table: Mapping[str, str],
) -> tuple[dict[str, int], dict[str, int]]:
    """完全一致だけで分類して (分類ごとの件数, 未知の値ごとの件数) を返す。

    table は {生の値: 表示ラベル} の辞書。判定は dict のキー照合＝完全一致のみで、
    startswith や部分一致は一切使わない。分類表にない値は「未知」として別に数える。
    """
    counts: dict[str, int] = {label: 0 for label in dict.fromkeys(table.values())}
    unknown: dict[str, int] = {}
    for row in rows:
        raw = (row.get(column) or "").strip()
        label = table.get(raw)  # ← 完全一致（キー照合）だけで決める
        if label is None:
            unknown[raw] = unknown.get(raw, 0) + 1
        else:
            counts[label] += 1
    return counts, unknown


class Audit:
    """検算の結果を貯めて、最後にレポート化＋終了コードで表現する。"""

    def __init__(self, title: str, *, ng_exit_code: int = 5) -> None:
        self.title = title
        self.ng_exit_code = ng_exit_code
        self.started_at = datetime.now()
        self.results: list[tuple[str, str, str]] = []

    # ---------------- 記録 ----------------

    def _say(self, text: str) -> None:
        # pythonw.exe から動かすと sys.stdout が None になる（定時実行の定番の罠）
        if sys.stdout is not None:
            print(text)

    def _record(self, level: str, name: str, detail: str) -> str:
        self.results.append((level, name, detail))
        self._say(f"[{level:<4}] {name} … {detail}")
        return level

    def has_ng(self) -> bool:
        """NGが1件でもあれば True。分類が壊れたまま集計を続けないための早期判定に使う。"""
        return any(level == NG for level, _, _ in self.results)

    # ---------------- 型1: 分類の全数監査 ----------------

    def classify_exact(
        self,
        rows: list[Mapping[str, str]],
        column: str,
        table: Mapping[str, str],
    ) -> dict[str, int]:
        """完全一致だけで分類し、分類表にない値が1件でもあれば NG にする。

        「未知の値を黙って『その他』に流す」設計だと、表記ゆれや新しい区分が
        増えたときに内訳だけが静かに歪む。1件でも止めて、人間に判断させる。
        """
        name = f"全数監査[{column}]"
        if not rows:
            self._record(NG, name, "行が0件です")
            return {}
        if column not in rows[0]:
            self._record(NG, name, f"列がありません。実際の列: {list(rows[0].keys())}")
            return {}

        counts, unknown = count_exact(rows, column, table)
        if unknown:
            listed = "、".join(
                f"「{value or '(空欄)'}」{n}件"
                for value, n in sorted(unknown.items(), key=lambda kv: -kv[1])
            )
            self._record(
                NG,
                name,
                f"分類表にない値が {sum(unknown.values())}件: {listed}"
                " → 「その他」に流さず、分類表に足すかデータ側を直す",
            )
        else:
            self._record(
                OK,
                name,
                f"{len(rows):,}件すべてが分類表の {len(counts)} 分類に完全一致",
            )
        return counts

    # ---------------- 型2: 内訳の合計 = 全体 ----------------

    def check_total(
        self,
        name: str,
        parts: Mapping[str, int] | Iterable[int],
        total: int,
    ) -> bool:
        """内訳を全部足すと全体に一致するかを見る。合わなければ集計ロジックが壊れている。"""
        values = parts.values() if isinstance(parts, Mapping) else parts
        subtotal = sum(values)
        if subtotal == total:
            self._record(OK, f"突合[{name}]", f"{subtotal:,} で一致")
            return True
        self._record(
            NG,
            f"突合[{name}]",
            f"内訳合計 {subtotal:,} ≠ 全体 {total:,}（差 {subtotal - total:+,}）",
        )
        return False

    # ---------------- 型3: 欠損率 ----------------

    def check_missing_rate(
        self,
        rows: list[Mapping[str, str]],
        column: str,
        *,
        missing_values: Iterable[str] = DEFAULT_MISSING_VALUES,
        warn_pct: float = 5.0,
        ng_pct: float = 20.0,
    ) -> float:
        """欠損率を測り、warn_pct 超で警告、ng_pct 以上で NG にする。

        空欄だけを数えると欠損を過小評価する。「未回答」「不明」のような
        “欠損を表す文字列”も同じ扱いにするのが実務では効く。
        """
        name = f"欠損率[{column}]"
        if not rows:
            self._record(NG, name, "行が0件です")
            return 100.0

        markers = {m.strip() for m in missing_values}
        missing = sum(1 for r in rows if (r.get(column) or "").strip() in markers)
        pct = missing / len(rows) * 100
        detail = f"{missing:,}/{len(rows):,}件 = {pct:.1f}%"
        if pct >= ng_pct:
            self._record(NG, name, f"{detail}（NG基準 {ng_pct}%以上）→ 集計の前にデータを直す")
        elif pct > warn_pct:
            self._record(
                WARN, name,
                f"{detail}（警告基準 {warn_pct}%超）→ 注記ではなく「要確認事項」として持ち主に聞く",
            )
        else:
            self._record(OK, name, f"{detail}（警告基準 {warn_pct}%以下）")
        return pct

    # ---------------- 型4: 分類コードの静的検査 ----------------

    def check_no_partial_match(self, *py_paths: str | Path) -> int:
        """分類コードに startswith / endswith / 文字列の部分一致が混ざっていないか調べる。

        日本語では「希望」と「希望しない」のように**肯定形が否定形の接頭辞**になる。
        前方一致で分類すると肯定と否定を取り違え、しかも合計は合ってしまうので
        数値の突合では捕まらない。だから書き方そのものをコードで禁止する。

        分類以外の正当な用途（拡張子の判定など）は、その行に
        「# audit: allow-partial」と書けば対象外になる。
        """
        name = "静的検査[分類コード]"
        hits: list[str] = []
        checked: list[str] = []
        for raw_path in py_paths:
            path = Path(raw_path).resolve()
            if path == Path(__file__).resolve():
                continue  # このライブラリ自身は対象外
            try:
                source = path.read_text(encoding="utf-8")
            except OSError as e:
                self._record(NG, name, f"{path.name} を読めません: {e}")
                return -1
            checked.append(path.name)
            lines = source.splitlines()
            for node in ast.walk(ast.parse(source, filename=str(path))):
                lineno = getattr(node, "lineno", 0)
                line = lines[lineno - 1] if 0 < lineno <= len(lines) else ""
                if ALLOW_MARKER in line:
                    continue
                snippet = line.strip()[:60]
                if (
                    isinstance(node, ast.Call)
                    and isinstance(node.func, ast.Attribute)
                    and node.func.attr in FORBIDDEN_METHODS
                ):
                    hits.append(f"{path.name} L{lineno}: .{node.func.attr}() … {snippet}")
                elif _is_substring_test(node):
                    hits.append(f"{path.name} L{lineno}: 文字列の部分一致 … {snippet}")

        if hits:
            self._record(
                NG, name,
                f"前方一致・部分一致による分類が {len(hits)}箇所: " + " ／ ".join(hits),
            )
        else:
            self._record(
                OK, name,
                f"{', '.join(checked) or '(対象なし)'} に前方一致・部分一致の分類なし",
            )
        return len(hits)

    # ---------------- 仕上げ ----------------

    def finish(
        self,
        report_path: str | Path | None = None,
        *,
        exit_on_ng: bool = True,
    ) -> int:
        """結果をレポートに書き出し、NGがあれば非0終了する。"""
        ng = [r for r in self.results if r[0] == NG]
        warn = [r for r in self.results if r[0] == WARN]
        ok_count = len(self.results) - len(ng) - len(warn)
        verdict = "NG" if ng else ("PASS（警告あり）" if warn else "PASS")
        elapsed = (datetime.now() - self.started_at).total_seconds()

        summary = (
            f"判定: {verdict} ／ 検査 {len(self.results)}件"
            f" = OK {ok_count} / WARN {len(warn)} / NG {len(ng)}"
        )
        body = [
            f"検算レポート: {self.title}",
            f"実行時刻: {self.started_at:%Y-%m-%d %H:%M:%S}（所要 {elapsed:.2f}秒）",
            summary,
            "-" * 60,
        ]
        body += [f"[{level:<4}] {name} … {detail}" for level, name, detail in self.results]
        text = "\n".join(body) + "\n"

        if report_path is not None:
            out = Path(report_path)
            out.parent.mkdir(parents=True, exist_ok=True)
            out.write_text(text, encoding="utf-8")

        self._say("-" * 60)
        self._say(summary)
        if report_path is not None:
            self._say(f"検算レポート: {Path(report_path)}")
        if ng and exit_on_ng:
            self._say(f"NG {len(ng)}件のため、成果物を作らずに終了します（exit={self.ng_exit_code}）")
            sys.exit(self.ng_exit_code)
        return 0


def _is_substring_test(node: ast.AST) -> bool:
    """`"文字列" in 変数` の形（＝部分一致の判定）かどうか。

    `raw in ("希望", "希望しない")` のような**リテラルの集合への所属判定**は
    完全一致なので対象外にする。誤検知でチェックが嫌われると、
    いずれ丸ごと外されてしまう。
    """
    if not isinstance(node, ast.Compare) or len(node.ops) != 1:
        return False
    if not isinstance(node.ops[0], ast.In):
        return False
    if not (isinstance(node.left, ast.Constant) and isinstance(node.left.value, str)):
        return False
    right = node.comparators[0]
    return not isinstance(right, (ast.Tuple, ast.List, ast.Set, ast.Dict))
```

`finish()` が `sys.exit()` を呼ぶのは意図的です。呼び出し側から「検算に落ちたら、この行から先は実行されない」と読めます。成果物の書き出しは必ず `finish()` より後ろへ。

## ② ダミーデータ生成 make_dummy_inquiries.py

架空の問い合わせ受付データ（30日分・650行）を乱数で作ります。シード固定なので誰が実行しても同じ内訳です。`--inject-unknown` で、分類表にない区分と表記ゆれを混ぜた「壊れたCSV」も作れます。

```python
# -*- coding: utf-8 -*-
"""
make_dummy_inquiries.py — 練習用のダミー「問い合わせ受付」CSVを生成する

実在のデータは一切使わず、乱数で架空の受付記録を作る。
乱数シードを固定しているので、誰が実行しても同じ行数・同じ内訳になる。

使い方:
    python make_dummy_inquiries.py
        → data/inquiries.csv（正常なデータ）

    python make_dummy_inquiries.py --inject-unknown
        → data/inquiries_unknown.csv（未知の区分と表記ゆれを混ぜた壊れたデータ）

列の意味:
    受付日 / 受付ID / 種別 / 折り返し希望 / 保証 / 対応時間分 / 満足度
    ※「折り返し希望」と「保証」は、肯定形が否定形の接頭辞になっている
      （希望 ⊂ 希望しない、保証適用 ⊂ 保証適用外）。前方一致で分類すると事故る形。
"""
from __future__ import annotations

import argparse
import csv
import random
from datetime import date, timedelta
from pathlib import Path

BASE_DIR = Path(__file__).resolve().parent
DATA_DIR = BASE_DIR / "data"

SEED = 20260818
DAYS = 30

# すべて架空の区分（実在の企業・製品・取引とは無関係）
TYPES = ["操作方法", "故障", "見積", "納期", "解約"]
TYPE_WEIGHTS = [30, 26, 17, 15, 12]

CALLBACK = ["希望", "希望しない"]
CALLBACK_WEIGHTS = [55, 45]

WARRANTY = ["保証適用", "保証適用外"]
WARRANTY_WEIGHTS = [62, 38]

SCORES = ["5", "4", "3", "2", "1"]
SCORE_WEIGHTS = [22, 33, 27, 12, 6]

BLANK_RATE = 0.05        # 満足度が空欄になる割合
NO_ANSWER_RATE = 0.02    # 満足度が「未回答」になる割合

FIELDS = ["受付日", "受付ID", "種別", "折り返し希望", "保証", "対応時間分", "満足度"]


def build_rows() -> list[dict[str, str]]:
    """シード固定で架空の受付データを作る（何度実行しても同じ結果）。"""
    random.seed(SEED)
    today = date.today()
    rows: list[dict[str, str]] = []
    serial = 1
    for i in range(DAYS - 1, -1, -1):  # 古い日付から順に
        d = today - timedelta(days=i)
        for _ in range(random.randint(15, 30)):
            r = random.random()
            if r < BLANK_RATE:
                score = ""
            elif r < BLANK_RATE + NO_ANSWER_RATE:
                score = "未回答"
            else:
                score = random.choices(SCORES, weights=SCORE_WEIGHTS)[0]
            rows.append(
                {
                    "受付日": d.isoformat(),
                    "受付ID": f"INQ-{d:%y%m%d}-{serial:04d}",
                    "種別": random.choices(TYPES, weights=TYPE_WEIGHTS)[0],
                    "折り返し希望": random.choices(CALLBACK, weights=CALLBACK_WEIGHTS)[0],
                    "保証": random.choices(WARRANTY, weights=WARRANTY_WEIGHTS)[0],
                    "対応時間分": str(random.randrange(5, 95, 5)),
                    "満足度": score,
                }
            )
            serial += 1
    return rows


def inject_unknown(rows: list[dict[str, str]]) -> list[str]:
    """未知の区分と表記ゆれを決まった位置に混ぜる（再現性のため乱数を使わない）。"""
    notes = []
    n_type = 0
    n_callback = 0
    for idx, row in enumerate(rows):
        if idx % 57 == 0:
            row["種別"] = "返品"       # 分類表に無い新区分（現場で勝手に増えるやつ）
            n_type += 1
        if idx % 83 == 0:
            row["折り返し希望"] = "希望あり"  # 表記ゆれ（意味は「希望」と同じ）
            n_callback += 1
    notes.append(f"種別を「返品」に変更: {n_type}件")
    notes.append(f"折り返し希望を「希望あり」（表記ゆれ）に変更: {n_callback}件")
    return notes


def write_csv(rows: list[dict[str, str]], path: Path) -> None:
    path.parent.mkdir(parents=True, exist_ok=True)
    # utf-8-sig（BOM付き）: 日本語CSVをExcelで文字化けさせないための定番
    with path.open("w", newline="", encoding="utf-8-sig") as f:
        writer = csv.DictWriter(f, fieldnames=FIELDS)
        writer.writeheader()
        writer.writerows(rows)


def main() -> None:
    parser = argparse.ArgumentParser(description="ダミーの問い合わせCSVを生成する")
    parser.add_argument(
        "--inject-unknown",
        action="store_true",
        help="分類表に無い区分と表記ゆれを混ぜた壊れたCSVを作る",
    )
    args = parser.parse_args()

    rows = build_rows()
    if args.inject_unknown:
        notes = inject_unknown(rows)
        out = DATA_DIR / "inquiries_unknown.csv"
    else:
        notes = []
        out = DATA_DIR / "inquiries.csv"

    write_csv(rows, out)

    print(f"OK: {out} に {len(rows):,} 行を書き出しました"
          f"（{rows[0]['受付日']}〜{rows[-1]['受付日']}）")
    for note in notes:
        print(f"  ※混入: {note}")

    # 内訳を表示しておく（記事に貼る「正解の数字」はここが唯一の正）
    for column in ("種別", "折り返し希望", "保証"):
        tally: dict[str, int] = {}
        for row in rows:
            tally[row[column]] = tally.get(row[column], 0) + 1
        breakdown = " / ".join(f"{k} {v:,}" for k, v in sorted(tally.items(), key=lambda kv: -kv[1]))
        print(f"  {column}: {breakdown}")
    blanks = sum(1 for row in rows if row["満足度"] == "")
    no_ans = sum(1 for row in rows if row["満足度"] == "未回答")
    print(f"  満足度: 空欄 {blanks}件 + 未回答 {no_ans}件 = 欠損 {blanks + no_ans}件"
          f"（{(blanks + no_ans) / len(rows) * 100:.1f}%）")


if __name__ == "__main__":
    main()
```

「折り返し希望」（希望／希望しない）と「保証」（保証適用／保証適用外）は、わざと接頭辞の関係にしてあります。実務の項目名はだいたいこうなります。

## ③ 集計サンプル aggregate_inquiries.py

検算を実際に組み込んだ集計です。`--bug` オプションで、わざとバグを入れた状態を再現できます。

```python
# -*- coding: utf-8 -*-
"""
aggregate_inquiries.py — ダミーの問い合わせCSVを集計する（検算つき）

処理の流れ:
    1. CSV読込 → 必須列の確認
    2. 分類の全数監査（完全一致のみ。分類表にない値があればここで打ち切る）
    3. 集計
    4. 検算（内訳合計＝全体 ／ 欠損率 ／ 分類コードの静的検査）
    5. 全部通過したときだけ output/summary.md を書き出す

設計方針:
    検算に落ちたら成果物を「作らない」。
    間違った集計表が定時に出回るのが最悪の事故だから、止まって沈黙するほうが安全。

使い方:
    python aggregate_inquiries.py                            # 正常系
    python aggregate_inquiries.py data/inquiries_unknown.csv # 未知の区分が混ざったCSV
    python aggregate_inquiries.py --bug subtotal             # 内訳合計が合わないバグを再現
    python aggregate_inquiries.py --bug prefix               # 前方一致で分類するバグを再現

終了コード:
    0 = 正常（警告は許容） / 2 = 入力ファイルなし・必須列の欠落 / 5 = 検算NG
"""
from __future__ import annotations

import argparse
import csv
import sys
from collections import defaultdict
from pathlib import Path

from audit import Audit, count_exact

BASE_DIR = Path(__file__).resolve().parent
DEFAULT_CSV = BASE_DIR / "data" / "inquiries.csv"
OUT_PATH = BASE_DIR / "output" / "summary.md"
REPORT_PATH = BASE_DIR / "output" / "qa_inquiries.txt"

# ---- 集計の定義（ここが唯一の正。変更はレビューを通す） ----
REQUIRED_COLUMNS = ["受付日", "受付ID", "種別", "折り返し希望", "保証", "対応時間分", "満足度"]

# 分類表は {生の値: 表示ラベル}。左が生データに現れうる値の"全部"で、判定は完全一致のみ。
TYPE_TABLE = {
    "操作方法": "操作方法",
    "故障": "故障",
    "見積": "見積",
    "納期": "納期",
    "解約": "解約",
}
CALLBACK_TABLE = {
    "希望": "折り返しあり",
    "希望しない": "折り返しなし",
}
WARRANTY_TABLE = {
    "保証適用": "保証内",
    "保証適用外": "保証外",
}


def fail(code: int, msg: str) -> None:
    print(f"NG(exit={code}): {msg}")
    sys.exit(code)


def read_rows(csv_path: Path) -> list[dict[str, str]]:
    if not csv_path.exists():
        fail(2, f"入力ファイルがありません: {csv_path}")
    with csv_path.open(encoding="utf-8-sig") as f:
        rows = list(csv.DictReader(f))
    if not rows:
        fail(2, "入力CSVが空です")
    missing = [c for c in REQUIRED_COLUMNS if c not in rows[0]]
    if missing:
        fail(2, f"必須列が見つかりません: {missing} / 実際の列: {list(rows[0].keys())}")
    return rows


def show_prefix_damage(rows: list[dict[str, str]], column: str, table: dict[str, str]) -> None:
    """前方一致と完全一致で件数がどれだけズレるかを並べて表示する。"""
    from legacy_classify import classify_by_prefix

    exact, unknown = count_exact(rows, column, table)
    prefix = classify_by_prefix(rows, column, table)
    print(f"  【{column}】")
    labels = list(prefix.keys())
    for label in labels:
        got = prefix.get(label, 0)
        truth = exact.get(label, 0)
        mark = "" if got == truth else f"  ← {got - truth:+,}件のズレ"
        print(f"    {label:<8} 前方一致 {got:>5,}件 / 完全一致 {truth:>5,}件{mark}")
    if unknown:
        listed = "、".join(f"「{v}」{n}件" for v, n in unknown.items())
        print(f"    ※完全一致なら未知として止まる値: {listed}")
    print(f"    合計はどちらも {sum(prefix.values()):,}件（合計突合では捕まらない）")


def main() -> None:
    parser = argparse.ArgumentParser(description="問い合わせCSVを検算つきで集計する")
    parser.add_argument("csv_path", nargs="?", default=str(DEFAULT_CSV), help="入力CSV")
    parser.add_argument(
        "--bug",
        choices=["subtotal", "prefix"],
        help="わざとバグを入れて検算が捕まえる様子を再現する",
    )
    args = parser.parse_args()

    csv_path = Path(args.csv_path)
    rows = read_rows(csv_path)
    print(f"入力: {csv_path.name}（{len(rows):,}行）"
          + (f" ／ 注入したバグ: {args.bug}" if args.bug else ""))

    a = Audit(f"問い合わせ集計 {csv_path.name}")

    # ---- 2. 分類の全数監査（完全一致のみ） ----
    type_counts = a.classify_exact(rows, "種別", TYPE_TABLE)
    if args.bug == "prefix":
        # ★バグ: 前方一致の分類モジュールに差し替える（全数監査を通らない経路）
        from legacy_classify import classify_by_prefix

        callback_counts = classify_by_prefix(rows, "折り返し希望", CALLBACK_TABLE)
        warranty_counts = classify_by_prefix(rows, "保証", WARRANTY_TABLE)
    else:
        callback_counts = a.classify_exact(rows, "折り返し希望", CALLBACK_TABLE)
        warranty_counts = a.classify_exact(rows, "保証", WARRANTY_TABLE)

    # 分類が信用できない状態で集計を続けても意味がないので、ここで打ち切る
    if a.has_ng():
        a.finish(REPORT_PATH)

    # ---- 3. 集計 ----
    minutes_by_type: dict[str, int] = defaultdict(int)
    for row in rows:
        if args.bug == "subtotal" and (row["満足度"] or "").strip() == "":
            continue  # ★バグ: 満足度が空欄の行を落としてしまう（内訳だけが減る）
        minutes_by_type[TYPE_TABLE[row["種別"].strip()]] += int(row["対応時間分"])

    # 全体は内訳と**別の経路**で計算する（同じループで足すと検算にならない）
    total_minutes = sum(int(row["対応時間分"]) for row in rows)

    # ---- 4. 検算 ----
    a.check_total("種別別の件数合計 = 総行数", type_counts, len(rows))
    a.check_total("折り返し別の件数合計 = 総行数", callback_counts, len(rows))
    a.check_total("保証別の件数合計 = 総行数", warranty_counts, len(rows))
    a.check_total("種別別の対応時間合計 = 総対応時間", minutes_by_type, total_minutes)
    a.check_missing_rate(rows, "満足度")

    # 静的検査は「この集計で実際に使ったモジュール」にかける
    scan_targets: list[str | Path] = [__file__]
    if args.bug == "prefix":
        scan_targets.append(BASE_DIR / "legacy_classify.py")
    a.check_no_partial_match(*scan_targets)

    if args.bug == "prefix":
        print("前方一致でどれだけ数字が狂うか:")
        show_prefix_damage(rows, "折り返し希望", CALLBACK_TABLE)
        show_prefix_damage(rows, "保証", WARRANTY_TABLE)

    a.finish(REPORT_PATH)  # NGがあればここで非0終了する（＝下の成果物は作られない）

    # ---- 5. 成果物（検算を通過したときだけ） ----
    lines = [
        f"# 問い合わせ集計 {rows[0]['受付日']}〜{rows[-1]['受付日']}",
        "",
        f"対象 {len(rows):,}件 ／ 総対応時間 {total_minutes:,}分",
        "",
        "## 種別別",
        "",
        "| 種別 | 件数 | 対応時間 |",
        "|---|---:|---:|",
    ]
    for label in dict.fromkeys(TYPE_TABLE.values()):
        lines.append(f"| {label} | {type_counts[label]:,} | {minutes_by_type[label]:,}分 |")
    lines += ["", "## 折り返し希望", "", "| 区分 | 件数 |", "|---|---:|"]
    for label, n in callback_counts.items():
        lines.append(f"| {label} | {n:,} |")
    lines += ["", "## 保証", "", "| 区分 | 件数 |", "|---|---:|"]
    for label, n in warranty_counts.items():
        lines.append(f"| {label} | {n:,} |")
    lines += ["", f"検算レポート: `{REPORT_PATH.name}`", ""]

    OUT_PATH.parent.mkdir(parents=True, exist_ok=True)
    OUT_PATH.write_text("\n".join(lines), encoding="utf-8")
    print(f"OK: {OUT_PATH} を生成しました")


if __name__ == "__main__":
    main()
```

注目してほしいのは2箇所です。

- **分類表がコードの上部に固まっている**こと。定義を散らかさない。ここが唯一の正です。
- **`a.has_ng()` での早期打ち切り**。分類が信用できない状態で集計を続けても、数字に意味がありません。

検算に落ちた回は `output\summary.md` が更新されず、前回の正常な集計表がそのまま残ります。

## ④ 悪い例 legacy_classify.py

静的検査に引っかかる見本です。現場でよく見かける書き方そのままです。

```python
# -*- coding: utf-8 -*-
"""
legacy_classify.py — ★悪い例★ 前方一致で分類するモジュール

「だいたい合っていればいい」で書かれた、よくある分類コード。
静的検査（audit.check_no_partial_match）に引っかかる見本として置いてある。

問題は3つ:
    1. 日本語は肯定形が否定形の接頭辞になる（希望 ⊂ 希望しない、保証適用 ⊂ 保証適用外）
       → 否定が肯定に吸い込まれて、意味が正反対の集計になる
    2. 分類表の並び順で結果が変わる（辞書の順番を入れ替えると答えが反転する）
    3. 表記ゆれや新しい区分が黙って「その他」に落ちる（誰も気づかない）

このファイルは本番では使わない。aggregate_inquiries.py の --bug prefix でだけ読み込む。
"""
from __future__ import annotations

from collections.abc import Iterable, Mapping

OTHER = "その他"


def classify_by_prefix(
    rows: Iterable[Mapping[str, str]],
    column: str,
    table: Mapping[str, str],
) -> dict[str, int]:
    """前方一致で分類して件数を返す（★やってはいけない書き方★）。"""
    counts: dict[str, int] = {label: 0 for label in dict.fromkeys(table.values())}
    counts[OTHER] = 0
    for row in rows:
        raw = (row.get(column) or "").strip()
        for key, label in table.items():
            if raw.startswith(key):  # ← 事故のもと。「希望しない」も「希望」で一致する
                counts[label] += 1
                break
        else:
            counts[OTHER] += 1  # ← 未知の値を黙って飲み込む
    return counts
```

# 実行結果（実測ログ）

ここからは実際の実行ログです。フルパスを `C:\...\` に短縮し、コマンド行の `$` と末尾の（終了コード: N）は読みやすさのために付記しました。それ以外は出力をそのまま貼っています。

## 準備: ダミーデータの生成

```
$ python make_dummy_inquiries.py
OK: C:\...\data\inquiries.csv に 650 行を書き出しました（2026-07-20〜2026-08-18）
  種別: 操作方法 190 / 故障 173 / 見積 102 / 納期 102 / 解約 83
  折り返し希望: 希望 369 / 希望しない 281
  保証: 保証適用 407 / 保証適用外 243
  満足度: 空欄 36件 + 未回答 11件 = 欠損 47件（7.2%）
```

この内訳が「正解」です。以降のログは、これと一致しているかで読んでください。

※日付は実行日から遡る30日ぶんなので、実行日によって変わります（件数と内訳はシード固定で常に同じです）。

## A: 正常系（検算9項目 → 成果物を生成）

```
$ python aggregate_inquiries.py
入力: inquiries.csv（650行）
[OK  ] 全数監査[種別] … 650件すべてが分類表の 5 分類に完全一致
[OK  ] 全数監査[折り返し希望] … 650件すべてが分類表の 2 分類に完全一致
[OK  ] 全数監査[保証] … 650件すべてが分類表の 2 分類に完全一致
[OK  ] 突合[種別別の件数合計 = 総行数] … 650 で一致
[OK  ] 突合[折り返し別の件数合計 = 総行数] … 650 で一致
[OK  ] 突合[保証別の件数合計 = 総行数] … 650 で一致
[OK  ] 突合[種別別の対応時間合計 = 総対応時間] … 30,800 で一致
[WARN] 欠損率[満足度] … 47/650件 = 7.2%（警告基準 5.0%超）→ 注記ではなく「要確認事項」として持ち主に聞く
[OK  ] 静的検査[分類コード] … aggregate_inquiries.py に前方一致・部分一致の分類なし
------------------------------------------------------------
判定: PASS（警告あり） ／ 検査 9件 = OK 8 / WARN 1 / NG 0
検算レポート: C:\...\output\qa_inquiries.txt
OK: C:\...\output\summary.md を生成しました
（終了コード: 0）
```

欠損率7.2%だけがWARNです。**WARNでは止めません。** 止めるべきは「間違い」であって「不完全さ」ではないからです。ただし記録には残ります。

## B: 分類表にない区分・表記ゆれが混ざった（→ 停止）

現場で新しい区分「返品」が使われ始め、さらに「希望」が「希望あり」と書かれた行が混ざったCSVです。

```
$ python make_dummy_inquiries.py --inject-unknown
OK: C:\...\data\inquiries_unknown.csv に 650 行を書き出しました（2026-07-20〜2026-08-18）
  ※混入: 種別を「返品」に変更: 12件
  ※混入: 折り返し希望を「希望あり」（表記ゆれ）に変更: 8件
  種別: 操作方法 186 / 故障 169 / 納期 101 / 見積 100 / 解約 82 / 返品 12
  折り返し希望: 希望 365 / 希望しない 277 / 希望あり 8
  保証: 保証適用 407 / 保証適用外 243
  満足度: 空欄 36件 + 未回答 11件 = 欠損 47件（7.2%）

$ python aggregate_inquiries.py data/inquiries_unknown.csv
入力: inquiries_unknown.csv（650行）
[NG  ] 全数監査[種別] … 分類表にない値が 12件: 「返品」12件 → 「その他」に流さず、分類表に足すかデータ側を直す
[NG  ] 全数監査[折り返し希望] … 分類表にない値が 8件: 「希望あり」8件 → 「その他」に流さず、分類表に足すかデータ側を直す
[OK  ] 全数監査[保証] … 650件すべてが分類表の 2 分類に完全一致
------------------------------------------------------------
判定: NG ／ 検査 3件 = OK 1 / WARN 0 / NG 2
検算レポート: C:\...\output\qa_inquiries.txt
NG 2件のため、成果物を作らずに終了します（exit=5）
（終了コード: 5）
```

集計に入る前、分類の段階で打ち切られました。ここで出る問いは「返品はどの分類に入れるか」「『希望あり』は『希望』と同じか」——どちらもコードでは決められない、**人に聞くべきこと**です。検算の役目は、これを納品後ではなく実行時に出すことです。

## C: 内訳の合計が全体と合わない（→ 停止）

「満足度が空欄の行を、内訳の集計ループでだけ落としてしまう」という、条件分岐でよくあるバグを注入しました。

```
$ python aggregate_inquiries.py --bug subtotal
入力: inquiries.csv（650行） ／ 注入したバグ: subtotal
[OK  ] 全数監査[種別] … 650件すべてが分類表の 5 分類に完全一致
[OK  ] 全数監査[折り返し希望] … 650件すべてが分類表の 2 分類に完全一致
[OK  ] 全数監査[保証] … 650件すべてが分類表の 2 分類に完全一致
[OK  ] 突合[種別別の件数合計 = 総行数] … 650 で一致
[OK  ] 突合[折り返し別の件数合計 = 総行数] … 650 で一致
[OK  ] 突合[保証別の件数合計 = 総行数] … 650 で一致
[NG  ] 突合[種別別の対応時間合計 = 総対応時間] … 内訳合計 29,175 ≠ 全体 30,800（差 -1,625）
[WARN] 欠損率[満足度] … 47/650件 = 7.2%（警告基準 5.0%超）→ 注記ではなく「要確認事項」として持ち主に聞く
[OK  ] 静的検査[分類コード] … aggregate_inquiries.py に前方一致・部分一致の分類なし
------------------------------------------------------------
判定: NG ／ 検査 9件 = OK 7 / WARN 1 / NG 1
検算レポート: C:\...\output\qa_inquiries.txt
NG 1件のため、成果物を作らずに終了します（exit=5）
（終了コード: 5）
```

件数側の突合3項目はすべてPASSしています。落ちたのは対応時間の1項目だけ。**検算は多いほど網が細かくなります。** 件数だけ突合していたら、この1,625分（全体の5.3%）は見逃していました。

## D: 前方一致で分類していた（→ 停止）

冒頭の事故そのものです。分類を前方一致のモジュールに差し替えました。

```
$ python aggregate_inquiries.py --bug prefix
入力: inquiries.csv（650行） ／ 注入したバグ: prefix
[OK  ] 全数監査[種別] … 650件すべてが分類表の 5 分類に完全一致
[OK  ] 突合[種別別の件数合計 = 総行数] … 650 で一致
[OK  ] 突合[折り返し別の件数合計 = 総行数] … 650 で一致
[OK  ] 突合[保証別の件数合計 = 総行数] … 650 で一致
[OK  ] 突合[種別別の対応時間合計 = 総対応時間] … 30,800 で一致
[WARN] 欠損率[満足度] … 47/650件 = 7.2%（警告基準 5.0%超）→ 注記ではなく「要確認事項」として持ち主に聞く
[NG  ] 静的検査[分類コード] … 前方一致・部分一致による分類が 1箇所: legacy_classify.py L34: .startswith() … if raw.startswith(key):  # ← 事故のもと。「希望しない」も「希望」で一致する
前方一致でどれだけ数字が狂うか:
  【折り返し希望】
    折り返しあり   前方一致   650件 / 完全一致   369件  ← +281件のズレ
    折り返しなし   前方一致     0件 / 完全一致   281件  ← -281件のズレ
    その他      前方一致     0件 / 完全一致     0件
    合計はどちらも 650件（合計突合では捕まらない）
  【保証】
    保証内      前方一致   650件 / 完全一致   407件  ← +243件のズレ
    保証外      前方一致     0件 / 完全一致   243件  ← -243件のズレ
    その他      前方一致     0件 / 完全一致     0件
    合計はどちらも 650件（合計突合では捕まらない）
------------------------------------------------------------
判定: NG ／ 検査 7件 = OK 5 / WARN 1 / NG 1
検算レポート: C:\...\output\qa_inquiries.txt
NG 1件のため、成果物を作らずに終了します（exit=5）
（終了コード: 5）
```

ここが今回いちばん見てほしいログです。**数値の検算は4項目すべてPASSしています。** 合計は650件で合い、対応時間も一致し、欠損率も変わりません。それでも「折り返しなし」281件と「保証外」243件——全体の43%と37%——が**0件**になり、静かに消えました。捕まえたのは、データを見た検算ではなく**コードを見た静的検査**です。

# 前方一致の何が本当に怖いのか

3点あります。どれも「気をつける」では防げない種類のものです。

**① 日本語では肯定形が否定形の接頭辞になる。** 書き手の不注意ではなく、言語の構造です。実際に確かめると、こうなります。

```
>>> "希望".startswith("希望")
True
>>> "希望しない".startswith("希望")
True
>>> "希望あり".startswith("希望")
True
>>> "保証適用外".startswith("保証適用")
True
```

**② 分類表の並び順で答えが変わる。** 前方一致は表を上から試し、最初に当たったものを採用します。`{"希望": ..., "希望しない": ...}` の順なら全部「希望」、入れ替えれば結果も変わる。**分類が定義ではなく、辞書の並び順という偶然に依存している**わけです。レビューで見抜くのは現実的ではありません。

**③ 表記ゆれを黙って飲み込む。** 「希望あり」も `startswith("希望")` で一致します。完全一致なら「知らない値がある」と止まる場面を、前方一致は何事もなかったように通します。**エラーが出ないほうが危険**という典型です。

対策は「注意する」ではなく、**分類を表で持ち、完全一致だけで引く**設計です。そのうえで書き方そのものを静的検査で禁止する。この2つはセットです。

# 落とし穴5つ

**① 「その他」バケツを作らない。** 未知の値の受け皿を用意した瞬間、そこは「見なくていい場所」になります。1件でも止めて、分類表に足すかデータを直すか、人が決める。止まるコストより、静かに歪むコストのほうが高いです。

**② 内訳と全体を同じループで作らない。** 同じループで足した値どうしは一致するに決まっています。検算になっていない検算は、安心感だけを供給するぶん有害です。

**③ しきい値は実測で決め、WARNとNGを分ける。** 全部NGにすると「毎回落ちるチェック」として真っ先に外されます。実データで一度測り、平常値より少し上を警告、異常な水準をNGに。今回は欠損率5%超で警告、20%以上でNGです。

**④ 静的検査には穴がある。** 検出できるのは `startswith` / `endswith` と `"文字列" in 変数` の2パターンだけで、正規表現、`find()`、pandas の `str.contains()`、SQLの `LIKE` は素通りします。だからこそ「分類は表を完全一致で引く」設計とセットで初めて意味を持ちます。なお正当な用途は行末に `# audit: allow-partial` と書けば対象外にできます。**誤検知で嫌われたチェックは、いずれ丸ごと外される**からです。

**⑤ 検算の定義そのものをAIに書かせない。** 集計コードをAIに書かせるのは構いません。しかし「検算も付けておいて」と頼むと、**集計と同じ誤解を前提にした検算**が生成され、当然ながら必ずPASSします。分類表・母数の定義・しきい値は人が決め、AIには「この定義どおりに書く」作業だけを渡す。書く側と裁く側が同じ理解でいるなら、それは検算ではありません。

# まとめ——検算は「レビュー」ではなく「実行」にする

- 集計ミスの怖い形は、**エラーも出ず、合計も合う**間違い。目視レビューでは構造的に捕まらない
- 検算はコードに埋め込み、落ちたら**成果物を作らずに非0終了**する（間違った表を配らない）
- 4つの型: **分類の全数監査（完全一致）／内訳合計＝全体／欠損率／分類コードの静的検査**
- 日本語では肯定形が否定形の接頭辞になる。**分類は表を完全一致で引く**。前方一致は書けないようにする
- 検算の定義（分類表・母数・しきい値）は人が決める。AIに丸投げすると必ずPASSする検算ができあがる

まずは `classify_exact()` と `check_total()` の2つだけでも、手元のスクリプトに差し込んでみてください。5分で入って、たいてい何か1つ見つかります。

次回は、この考え方を数字以外へ広げます。AIが書いた文章・資料・コードのような**「正解が1つに決まらない成果物」を、別の役割のAIと機械チェックで検品し、基準を満たさなければ出荷を止める仕組み**です（公開後にリンクを追加します）。その先は、AIエージェントに仕事を任せるための最小ガバナンス——禁止パスのフック・出荷前スキャン・承認ゲートの3点へ続きます。

コード全文は [aggregation-audit-starter](https://github.com/masumiyamamoto76-pixel/aggregation-audit-starter) からどうぞ。質問・「ここで動かない」報告はコメント欄へ。全部読んで返信します。
