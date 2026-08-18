---
title: "毎朝、無人でレポートが届く——Windowsタスクスケジューラ＋Pythonで作る「壊れたら気づく」自動化"
emoji: "⏰"
type: "tech"
topics: ["python", "windows", "自動化", "タスクスケジューラ", "運用"]
published: false
---

こんな事故を見たこと、ありませんか。

ある日、上流のシステム改修で入力CSVの列名が「金額」から「売上金額」に変わりました。毎朝の集計スクリプトはエラー通知ひとつ出さず、中身の欠けたレポートを生成し続け——**3週間、誰も気づきませんでした**。

自動化の失敗の大半は「作れない」ことではありません。**「壊れたことに誰も気づかない」**ことです。

この記事では、Windows PC 1台とPython標準ライブラリだけで、「毎朝、無人でレポートが届く」仕組みを作ります。ただし本題はレポート生成そのものではなく、**本体と同じ日に「見張り役」まで作って初めて完成**という設計の話です。コードは3ファイル全文を掲載し、実行ログは正常系・異常系とも実測をそのまま貼ります。コピペで最後まで再現できます。

- 対象読者: 毎朝の集計・報告を手作業でやっている方。Pythonは入門書レベルでOK
- 環境: Windows 10/11 ＋ Python 3.10以上。**pip installは1回も使いません**（サーバー・クラウドも不要）

# 自動化は「静かに壊れる」——本当の敵はサイレント失敗

手作業の集計は、実は壊れにくい仕組みです。人間が毎日ファイルを開くので、列名が変わればその場で「あれ？」と気づきます。

自動化すると、この「毎日見る人」がいなくなります。スクリプトは律儀に動き続けますが、次のような壊れ方はエラーとして表面化しません。

- 入力CSVの列名・形式が変わり、集計対象が0件になった（0件でもレポートは生成される）
- 共有フォルダの権限変更で古いファイルを読み続けている（昨日と同じ数字が出続ける）
- タスクスケジューラのタスク自体が、Windows Updateやパスワード変更を機に起動しなくなった（そもそも何も実行されない）

3つ目が特に厄介です。スクリプトがどれだけ堅牢でも、**起動されなければログすら残りません**。だからスクリプト内のtry/exceptでは原理的に防げない。これがサイレント失敗です。

対策は1つだけ。**本体とは別のプロセスが、毎日「成果物そのもの」を検査する**ことです。

# 設計の考え方——本体と見張りを分ける

## 最小パイプライン: 読込→検証→集計→検算→生成

本体（daily_report.py）は「CSV読込 → 入力検証 → 集計 → 検算 → HTML生成」の一本道です。ポイントは検算の位置で、**検算に失敗したらレポートを作らずに非0終了**します。

「異常でも動き続ける」は自動レポートでは悪です。壊れたまま動き続けると、**間違ったレポートが定時に届く装置**になります。届いたレポートは正しそうに見えるので、手作業のミスより発見が遅れます。止まって沈黙する方がずっと安全です——沈黙を検知する見張りがいれば。

## 見張り役は本体と別プロセスにする

見張り（watchdog.py）は本体の1時間後に、別タスクとして起動します。本体のコードを1行も参照せず、**成果物のHTMLファイルだけ**を検査します。

1. ファイルが存在するか
2. 更新時刻が24時間以内か（＝今朝ちゃんと生成されたか）
3. ファイルサイズが下限以上か（＝中身が空の殻ではないか）
4. 必須セクションの文字列が含まれているか（＝途中で欠けていないか）

本体がどんな死に方をしても——例外・ハング・タスク自体の消滅でも——見張りは無関係に起動して「今朝のレポートはあるか？」だけを問います。本体に検査機能を内蔵しない理由はここです。**本体が起動しなかった朝、内蔵の検査も一緒に起動しない**からです。

## 通知は「異常時のみ」

毎日の成功通知は3日で読まれなくなります。読まれなくなると、「通知が来ない」が「正常」なのか「見張りごと死んでいる」のか区別がつかなくなり、見張りの意味が消えます。通知は異常時だけに絞り、代わりに見張り自身の生存確認は月1回の手動チェックに寄せます（後述の落とし穴⑤）。

# 動くコード全文（3ファイルで完結）

コードはGitHubにも置いています（https://github.com/masumiyamamoto76-pixel/unattended-report-starter）。フォルダ構成は次のとおりです。`data` `output` `logs` は実行時に自動作成されます。

```
report/
├── make_dummy_orders.py   # ① 練習用ダミーCSV生成
├── daily_report.py        # ② レポート本体（検算付き）
└── watchdog.py            # ③ 見張り役
```

## ① ダミーデータ生成 make_dummy_orders.py

実データがなくても再現できるよう、架空の受注CSV（30日分・約500行）を乱数で作ります。シードを固定しているので、誰が実行しても同じ内訳になります。

```python
# -*- coding: utf-8 -*-
"""
make_dummy_orders.py — 練習用のダミー受注CSVを生成する

実在のデータは一切使わず、乱数で架空の受注データを作る。
実行するたびに「今日から過去30日分」を生成するので、
daily_report.py / watchdog.py の鮮度チェックの練習にそのまま使える。

使い方:
    python make_dummy_orders.py
出力:
    data/orders.csv （約500行・UTF-8 BOM付き。Excelでそのまま開ける）
"""
from __future__ import annotations

import csv
import random
from datetime import date, timedelta
from pathlib import Path

BASE_DIR = Path(__file__).resolve().parent
OUT_PATH = BASE_DIR / "data" / "orders.csv"

# 乱数シードを固定 → 誰が実行しても同じ行数・同じ内訳になる（再現性）
random.seed(42)

DAYS = 30  # 今日を含む過去30日分

# すべて架空のマスタ（実在の商品・取引先とは無関係）
CATEGORIES = {
    "文具": (300, 1500),  # (単価の下限, 上限)
    "日用品": (200, 2500),
    "飲料": (100, 800),
    "菓子": (150, 1200),
    "衣料": (1000, 6000),
}
CHANNELS = ["店頭", "電話", "Web"]


def main() -> None:
    OUT_PATH.parent.mkdir(parents=True, exist_ok=True)

    today = date.today()
    rows = []
    order_no = 1
    for i in range(DAYS - 1, -1, -1):  # 古い日付から順に
        d = today - timedelta(days=i)
        # 1日あたり10〜25件（乱数）
        for _ in range(random.randint(10, 25)):
            cat = random.choice(list(CATEGORIES))
            lo, hi = CATEGORIES[cat]
            unit = random.randrange(lo, hi + 1, 10)  # 10円刻み
            qty = random.randint(1, 5)
            rows.append(
                {
                    "注文日": d.isoformat(),
                    "注文ID": f"ORD-{d:%y%m%d}-{order_no:04d}",
                    "経路": random.choice(CHANNELS),
                    "カテゴリ": cat,
                    "数量": qty,
                    "単価": unit,
                    "金額": unit * qty,
                }
            )
            order_no += 1

    # utf-8-sig（BOM付き）: 日本語CSVをExcelで文字化けさせないための定番
    with OUT_PATH.open("w", newline="", encoding="utf-8-sig") as f:
        writer = csv.DictWriter(f, fieldnames=list(rows[0].keys()))
        writer.writeheader()
        writer.writerows(rows)

    print(f"OK: {OUT_PATH} に {len(rows)} 行を書き出しました（{rows[0]['注文日']}〜{rows[-1]['注文日']}）")


if __name__ == "__main__":
    main()
```

## ② レポート本体 daily_report.py（読込→検算→HTML生成）

心臓部です。「検算に失敗したらレポートを作らない」を終了コードで表現しています。

```python
# -*- coding: utf-8 -*-
"""
daily_report.py — 受注CSVを集計してHTMLレポートを生成する（検算付き）

処理の流れ:
    1. data/orders.csv を読み込む
    2. 入力検証（必須列がそろっているか／カテゴリに未知の値がないか）
    3. 集計（日別・カテゴリ別）
    4. 検算（内訳の合計 = 全体の合計 が一致するか）
    5. 検算を通過した場合のみ output/daily_report.html を生成

設計方針:
    - 検算に失敗したらレポートを「作らない」で非0終了する。
      間違ったレポートが定時に届き続けるのが最悪の事故だから。
    - タスクスケジューラの pythonw.exe から動かす前提。
      pythonw では標準出力が存在しない（sys.stdout が None）ため、
      記録はすべて logs/report_log.txt に書く。

終了コード:
    0 = 正常 / 2 = 入力ファイルなし・列不足 / 3 = 未知カテゴリ / 4 = 検算不一致
"""
from __future__ import annotations

import csv
import sys
from collections import defaultdict
from datetime import datetime
from html import escape
from pathlib import Path

BASE_DIR = Path(__file__).resolve().parent
CSV_PATH = BASE_DIR / "data" / "orders.csv"
OUT_PATH = BASE_DIR / "output" / "daily_report.html"
LOG_PATH = BASE_DIR / "logs" / "report_log.txt"

# ---- 集計の定義（ここが唯一の正。変更は必ずレビューを通す） ----
REQUIRED_COLUMNS = ["注文日", "注文ID", "カテゴリ", "数量", "金額"]
KNOWN_CATEGORIES = ["文具", "日用品", "飲料", "菓子", "衣料"]


def log(msg: str) -> None:
    """ログファイルに追記する。コンソールがあれば画面にも出す。"""
    line = f"{datetime.now():%Y-%m-%d %H:%M:%S} {msg}"
    LOG_PATH.parent.mkdir(parents=True, exist_ok=True)
    with LOG_PATH.open("a", encoding="utf-8") as f:
        f.write(line + "\n")
    if sys.stdout is not None:  # pythonw.exe では None になる
        print(line)


def fail(code: int, msg: str) -> None:
    log(f"NG(exit={code}): {msg}")
    sys.exit(code)


def main() -> None:
    log("---- daily_report 開始 ----")

    # 1. 読み込み
    if not CSV_PATH.exists():
        fail(2, f"入力ファイルがありません: {CSV_PATH}")
    with CSV_PATH.open(encoding="utf-8-sig") as f:
        rows = list(csv.DictReader(f))
    if not rows:
        fail(2, "入力CSVが空です")

    # 2-1. 必須列の検証 —— 列名の変更はここで止める
    missing = [c for c in REQUIRED_COLUMNS if c not in rows[0]]
    if missing:
        fail(2, f"必須列が見つかりません: {missing} / 実際の列: {list(rows[0].keys())}")

    # 2-2. カテゴリの全数監査 —— 未知の値を黙って「その他」に流さない
    unknown = sorted({r["カテゴリ"] for r in rows} - set(KNOWN_CATEGORIES))
    if unknown:
        fail(3, f"未知のカテゴリがあります: {unknown}（分類表に追加するかデータを確認）")

    # 3. 集計
    daily_amount: dict[str, int] = defaultdict(int)
    daily_count: dict[str, int] = defaultdict(int)
    cat_amount: dict[str, int] = defaultdict(int)
    cat_count: dict[str, int] = defaultdict(int)
    total_amount = 0
    for r in rows:
        amount = int(r["金額"])
        daily_amount[r["注文日"]] += amount
        daily_count[r["注文日"]] += 1
        cat_amount[r["カテゴリ"]] += amount
        cat_count[r["カテゴリ"]] += 1
        total_amount += amount

    # 4. 検算 —— 内訳を全部足すと全体に一致するか（合わないなら集計ロジックが壊れている）
    checks = [
        ("カテゴリ別件数の合計 = 総行数", sum(cat_count.values()), len(rows)),
        ("カテゴリ別金額の合計 = 総金額", sum(cat_amount.values()), total_amount),
        ("日別金額の合計 = 総金額", sum(daily_amount.values()), total_amount),
    ]
    for name, left, right in checks:
        if left != right:
            fail(4, f"検算不一致: {name} → {left:,} != {right:,}")
        log(f"検算OK: {name} → {left:,}")

    # 5. HTML生成（検算をすべて通過した場合のみ）
    days = sorted(daily_amount)
    daily_tr = "\n".join(
        f"<tr><td>{escape(d)}</td><td>{daily_count[d]}</td>"
        f"<td>{daily_amount[d]:,} 円</td></tr>"
        for d in days
    )
    cat_tr = "\n".join(
        f"<tr><td>{escape(c)}</td><td>{cat_count[c]}</td>"
        f"<td>{cat_amount[c]:,} 円</td></tr>"
        for c in KNOWN_CATEGORIES
    )
    html = f"""<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="utf-8">
<title>日次レポート {days[-1]}</title>
<style>
 body {{ font-family: "Yu Gothic UI", sans-serif; margin: 2rem; }}
 table {{ border-collapse: collapse; margin-bottom: 2rem; }}
 th, td {{ border: 1px solid #999; padding: 4px 12px; text-align: right; }}
 th {{ background: #eee; }}
</style>
</head>
<body>
<h1>日次レポート（{days[0]} 〜 {days[-1]}）</h1>
<p>生成時刻: {datetime.now():%Y-%m-%d %H:%M:%S} ／
   対象 {len(rows):,} 件 ／ 総額 {total_amount:,} 円</p>

<h2>日別推移</h2>
<table><tr><th>日付</th><th>件数</th><th>金額</th></tr>
{daily_tr}
</table>

<h2>カテゴリ別集計</h2>
<table><tr><th>カテゴリ</th><th>件数</th><th>金額</th></tr>
{cat_tr}
</table>

<h2>検算</h2>
<p>内訳合計と全体の突合 3 項目をすべて通過しています。</p>
</body>
</html>
"""
    OUT_PATH.parent.mkdir(parents=True, exist_ok=True)
    OUT_PATH.write_text(html, encoding="utf-8")
    log(f"OK: {OUT_PATH} を生成（{len(rows):,}件 / 総額 {total_amount:,}円）")
    log("---- daily_report 正常終了 ----")


if __name__ == "__main__":
    main()
```

補足を2点。

- **必須列の検証**を集計より前に置いています。冒頭の「列名が変わった」事故は、`KeyError` の分かりにくいスタックトレースではなく、「何が無いか・実際は何か」を1行で言うログとして止まります。
- **未知カテゴリの検査**も入れています。分類に無い値を黙って「その他」に流すと、内訳が静かに歪みます。集計ミスを機械で捕まえる話は連載の次回に深掘りします。

## ③ 見張り役 watchdog.py（鮮度・サイズ・必須セクション）

```python
# -*- coding: utf-8 -*-
"""
watchdog.py — レポートが「今日も正しく作られたか」を外から検査する見張り役

本体（daily_report.py）とは別プロセス・別時刻で動かすのが最大のポイント。
本体がどんな死に方をしても（例外・ハング・タスク自体の消滅）、
見張りは無関係に起動して「成果物そのもの」を検査できる。

検査項目:
    1. レポートファイルが存在するか
    2. 更新時刻が24時間以内か（= 今朝ちゃんと生成されたか）
    3. ファイルサイズが下限以上か（= 中身が空っぽの殻ではないか）
    4. 必須セクションの文字列が含まれているか（= 途中で欠けていないか）

通知ポリシー:
    異常時のみWindowsトースト通知を出す。毎日の成功通知は3日で読まれなくなり、
    「通知が来ないこと」と「見張りが死んでいること」の区別がつかなくなるため。

終了コード: 0 = 全項目OK / 1 = 異常あり（通知済み）
"""
from __future__ import annotations

import subprocess
import sys
import tempfile
from datetime import datetime
from pathlib import Path

BASE_DIR = Path(__file__).resolve().parent
TARGET = BASE_DIR / "output" / "daily_report.html"
LOG_PATH = BASE_DIR / "logs" / "watchdog_log.txt"

MAX_AGE_HOURS = 24          # これより古いレポートは「今朝作られていない」とみなす
MIN_SIZE_BYTES = 2000       # 正常時の実測（約2.9KB）の3分の2を下限に設定
REQUIRED_SECTIONS = ["日別推移", "カテゴリ別集計", "検算"]


def log(msg: str) -> None:
    line = f"{datetime.now():%Y-%m-%d %H:%M:%S} {msg}"
    LOG_PATH.parent.mkdir(parents=True, exist_ok=True)
    with LOG_PATH.open("a", encoding="utf-8") as f:
        f.write(line + "\n")
    if sys.stdout is not None:  # pythonw.exe では None になる
        print(line)


def notify(title: str, body: str) -> None:
    """Windowsトースト通知（追加インストール不要・PowerShell標準機能のみ）。"""
    ps = f"""
$ErrorActionPreference = 'Stop'
[Windows.UI.Notifications.ToastNotificationManager, Windows.UI.Notifications, ContentType = WindowsRuntime] | Out-Null
$xml = New-Object Windows.Data.Xml.Dom.XmlDocument
$xml.LoadXml(@'
<toast><visual><binding template="ToastGeneric"><text>{title}</text><text>{body}</text></binding></visual></toast>
'@)
$toast = New-Object Windows.UI.Notifications.ToastNotification $xml
$appid = '{{1AC14E77-02E7-4E5D-B744-2EB1AE5198B7}}\\WindowsPowerShell\\v1.0\\powershell.exe'
[Windows.UI.Notifications.ToastNotificationManager]::CreateToastNotifier($appid).Show($toast)
"""
    # 日本語を確実に通すため、UTF-8 BOM付きの一時.ps1に書いてから実行する
    with tempfile.NamedTemporaryFile(
        "w", suffix=".ps1", encoding="utf-8-sig", delete=False
    ) as f:
        f.write(ps)
        ps1_path = f.name
    try:
        subprocess.run(
            ["powershell", "-NoProfile", "-ExecutionPolicy", "Bypass", "-File", ps1_path],
            capture_output=True, timeout=30,
        )
    finally:
        Path(ps1_path).unlink(missing_ok=True)


def main() -> None:
    log("---- watchdog 開始 ----")
    problems: list[str] = []

    if not TARGET.exists():
        problems.append(f"レポートが存在しません: {TARGET.name}")
    else:
        stat = TARGET.stat()

        age_h = (datetime.now() - datetime.fromtimestamp(stat.st_mtime)).total_seconds() / 3600
        if age_h > MAX_AGE_HOURS:
            problems.append(f"レポートが古すぎます: 最終更新から {age_h:.1f} 時間（許容 {MAX_AGE_HOURS}h）")
        else:
            log(f"鮮度OK: 最終更新から {age_h:.1f} 時間")

        if stat.st_size < MIN_SIZE_BYTES:
            problems.append(f"ファイルサイズが小さすぎます: {stat.st_size} bytes（下限 {MIN_SIZE_BYTES}）")
        else:
            log(f"サイズOK: {stat.st_size:,} bytes")

        text = TARGET.read_text(encoding="utf-8", errors="replace")
        lacking = [s for s in REQUIRED_SECTIONS if s not in text]
        if lacking:
            problems.append(f"必須セクションが欠落: {lacking}")
        else:
            log(f"セクションOK: {REQUIRED_SECTIONS} すべて存在")

    if problems:
        for p in problems:
            log(f"異常: {p}")
        notify("日次レポート異常", f"{len(problems)}件の異常: " + " / ".join(problems)[:150])
        log(f"NG: 異常 {len(problems)} 件 → トースト通知を送信して終了(exit=1)")
        sys.exit(1)

    log("OK: 全項目正常（通知なし）")
    log("---- watchdog 正常終了 ----")


if __name__ == "__main__":
    main()
```

しきい値は「実測から」決めてください。実は私も最初、サイズ下限を勘で3,000バイトにして、正常なレポート（実測2,956バイト）を異常判定する誤検知をやりました。**正常時に一度動かして実測し、その3分の2程度を下限にする**のが安全です。

# タスクスケジューラへの登録（ここでハマる）

## pythonw.exe を直接指定する

登録コマンドは2本。本体を07:00、見張りを08:00に動かす例です（パス・時刻はご自身の環境に合わせてください）。

```bat
schtasks /Create /TN "DailyReport" /TR "\"C:\Python312\pythonw.exe\" \"C:\tools\report\daily_report.py\"" /SC DAILY /ST 07:00
schtasks /Create /TN "ReportWatchdog" /TR "\"C:\Python312\pythonw.exe\" \"C:\tools\report\watchdog.py\"" /SC DAILY /ST 08:00
```

ポイントは3つです。

- **`pythonw.exe` を直接指定する**。`python.exe` だと毎朝黒いコンソール窓が一瞬開きます（在席中だと地味にストレスですし、「怪しい画面が出る」と問い合わせが来ます）。`pythonw.exe` の場所は `where pythonw` で確認できます。
- **バッチファイルやVBScriptのラッパーを挟まない**。ラッパーを挟むと「手動では動くのにタスク経由では動かない」「終了コードがラッパーのもので上書きされる」型のトラブルが増えます。実行ファイルとスクリプトを直接指定するのが一番壊れにくい構成です。
- **パスは必ず絶対パスで**。タスクスケジューラの作業ディレクトリは期待と違う場所になりがちです。スクリプト側も `Path(__file__).resolve().parent` 基準で書いておくと二重に安全です（上のコードはそうしてあります）。

なお、指定時刻にPCが起動していなければタスクは実行されません（既定では後から追い掛け実行もされません）。実行時刻は「毎朝必ずPCが点いている時刻」に置くか、電源設定でスリープを見直してください。

## 登録後は「成果物の更新時刻」で実測検証する

登録したら `schtasks /Run /TN "DailyReport"` で1回手動起動し、**`output\daily_report.html` の更新時刻が今になっているか**を見てください。

タスクスケジューラの画面に出る「前回の実行結果: 0x0」を成功の証拠にしてはいけません。「pythonw.exe の起動に成功した」ことしか意味しない場面があり、スクリプトが一瞬で異常終了しても 0x0 に見えるケースがあるからです。**信じてよいのは成果物のタイムスタンプとログファイルだけ**です。

# 実行結果（実測ログ）

ここからは実際の実行ログです（整形せずそのまま。フォルダのフルパスのみ `C:\...\` に短縮しています）。

## 正常稼働時のログ

```
$ python make_dummy_orders.py
OK: C:\...\data\orders.csv に 518 行を書き出しました（2026-07-17〜2026-08-15）

$ python daily_report.py
2026-08-15 03:49:09 ---- daily_report 開始 ----
2026-08-15 03:49:09 検算OK: カテゴリ別件数の合計 = 総行数 → 518
2026-08-15 03:49:09 検算OK: カテゴリ別金額の合計 = 総金額 → 2,143,750
2026-08-15 03:49:09 検算OK: 日別金額の合計 = 総金額 → 2,143,750
2026-08-15 03:49:09 OK: C:\...\output\daily_report.html を生成（518件 / 総額 2,143,750円）
2026-08-15 03:49:09 ---- daily_report 正常終了 ----

$ python watchdog.py
2026-08-15 03:49:39 ---- watchdog 開始 ----
2026-08-15 03:49:39 鮮度OK: 最終更新から 0.0 時間
2026-08-15 03:49:39 サイズOK: 2,956 bytes
2026-08-15 03:49:39 セクションOK: ['日別推移', 'カテゴリ別集計', '検算'] すべて存在
2026-08-15 03:49:39 OK: 全項目正常（通知なし）
2026-08-15 03:49:39 ---- watchdog 正常終了 ----
```

518件、総額2,143,750円。検算3項目を通過してHTMLが生成され、見張りも全項目OK。通知は何も出ません。これが毎朝の定常状態です。

## わざと列名を変えて壊してみる → 見張りが検知するまで

冒頭の事故を再現します。CSVのヘッダーを「金額」から「売上金額」に書き換えました。

```
before: 注文日,注文ID,経路,カテゴリ,数量,単価,金額
after : 注文日,注文ID,経路,カテゴリ,数量,単価,売上金額
```

この状態で本体を実行すると——

```
$ python daily_report.py
2026-08-15 03:50:12 ---- daily_report 開始 ----
2026-08-15 03:50:12 NG(exit=2): 必須列が見つかりません: ['金額'] / 実際の列: ['注文日', '注文ID', '経路', 'カテゴリ', '数量', '単価', '売上金額']
（終了コード: 2）
```

入力検証で即停止し、**壊れたレポートは生成されません**。前日の正常なレポートがそのまま残ります。

では翌朝、見張りはこれに気づけるでしょうか。「本体が止まったまま24時間後」を再現するため、レポートの更新時刻を25時間前に設定して見張りを実行します。

```
$ python watchdog.py
2026-08-15 03:50:21 ---- watchdog 開始 ----
2026-08-15 03:50:21 サイズOK: 2,956 bytes
2026-08-15 03:50:21 セクションOK: ['日別推移', 'カテゴリ別集計', '検算'] すべて存在
2026-08-15 03:50:21 異常: レポートが古すぎます: 最終更新から 25.0 時間（許容 24h）
2026-08-15 03:50:22 NG: 異常 1 件 → トースト通知を送信して終了(exit=1)
（終了コード: 1）
```

サイズも中身も正常なのに「古い」ことだけが検知され、デスクトップにトースト通知が届きます。冒頭の「3週間気づかない」が「翌朝気づく」に変わりました。これがこの記事で作りたかったものの全部です。

# 落とし穴5つ

**① タスクの戻り値0を信じる。** 前述のとおり「0x0」は成功の証拠になりません。検証は成果物の更新時刻とログで。見張りが検査しているのも戻り値ではなく成果物そのものです。

**② pythonw では標準出力が存在しない。** `pythonw.exe` 実行時は `sys.stdout` が `None` になり、`print()` を呼ぶだけでクラッシュします。手動テストでは `python` で動くのに本番の定時実行だけ落ちる、という一番嫌な形で発症します。この記事のコードは全部 `if sys.stdout is not None:` でガードした上で、記録の本線をログファイルにしています。

**③ 「毎月30日」指定は2月に発火しない。** 月次タスクを日付指定で組むときの古典的な罠です。2月には30日が存在しないため、その月だけ静かにスキップされます。月末実行なら「最終日（Last）」指定を使ってください。これもエラーが出ない失敗、つまりサイレント失敗の一種です。

**④ 検算なしで配ると「間違ったレポートが定時に届く装置」になる。** 自動化すると人間の目視チェックが消えるので、代わりの検算をコードに埋める必要があります。最低限「内訳の合計＝全体の合計」の突合だけでも入れてください。今回の3項目の検算はコピペでそのまま流用できます。

**⑤ 見張り自身の死活は月1回手動で確認する。** 「見張りの見張り」を作り始めると無限後退します。どこかで手動に切り替えるのが現実解です。私は月初に1回、`logs\watchdog_log.txt` の最終行の日付を見る、をカレンダーの繰り返し予定にしています。10秒で終わります。

# まとめ——「作る」より「回り続ける」が難しい

- 自動化の本当の敵はエラーではなく**サイレント失敗**（エラーすら出ずに壊れる）
- 対策は**本体と見張りの分離**。見張りは別プロセスで「成果物そのもの」を検査する
- 本体は**検算に失敗したら作らない**。間違ったレポートを定時配信する装置にしない
- 通知は**異常時のみ**。タスク登録は pythonw.exe 直接指定、検証は成果物の更新時刻で

今回の見張りは「作られたか」を検査しました。次のステップは「中身が正しいか」——集計ロジック自体のミスを機械で捕まえる検算の設計です。次回「AIの集計ミスを機械で捕まえる——検算をコードに埋める設計」で深掘りします（公開後にリンクを追加します）。その先には、AIに書かせた成果物を別のAIが審査する“検品”の仕組み、エージェント運用の最小ガバナンスと続きます。この連載で順に公開します。

コード全文はGitHubリポジトリ（https://github.com/masumiyamamoto76-pixel/unattended-report-starter）からどうぞ。質問・「ここで動かない」報告はコメント欄へ。全部読んで返信します。
