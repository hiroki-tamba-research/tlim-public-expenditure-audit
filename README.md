# TLIMによる公共支出の構造的検証

財務省を含む府省庁の支出・資金管理・評価制度に関する試験分析です。2026年12月3日付の報告書では、会計検査院等が公表した事例を対象に、制度の目的、支給・保有の判定基準、実際の利用状況を照合しています。TLIM改訂版の公開要旨を参照した適用例です。[報告書（PDF、全7ページ）](TLIM_Public_Expenditure_Audit_2026.pdf)

## 収録ファイル

| ファイル | 内容 |
| --- | --- |
| [TLIM_Public_Expenditure_Audit_2026.pdf](TLIM_Public_Expenditure_Audit_2026.pdf) | 試験報告書 |
| [cases.csv](cases.csv) | 3ページの検証対象9案件。報告書の表記、金額の意味、資料番号を収録 |
| [ministry_findings.csv](ministry_findings.csv) | 2ページのFigure 2に掲載された13府省庁区分の不当事項の件数と金額 |
| [sources.csv](sources.csv) | 7ページの参照資料16件。資料番号は両CSVと共通 |
| [SHA256SUMS](SHA256SUMS) | 収録ファイルのSHA-256 |

## CSVの読み方

- `cases.csv` の `reported_value` は報告書の表記です。`amount_qualifier` は表示どおりの円換算値（`exact`）、概算（`approximate`）、掲載値を超える金額（`over`）を区別します。案件09の `amount_yen` は徴収不足額、`secondary_amount_yen` は過大徴収額です。資料番号が複数ある場合は `|` で区切っています。
- `ministry_findings.csv` の金額単位は億円です。財務省の欄には租税徴収の過不足が含まれます。個別案件04・06・07・09はこの集計の一部と重なります。案件リストには、返納余地、口座残高、関連交付金額、台帳価格など、意味の異なる数字が含まれます。
- 報告書の範囲は既公表事例の試験分析です。全府省庁の行政事業レビューCSVを用いた独立検出は今後の検証項目として6ページに記載されています。

リポジトリ管理者　Hiroki Tamba　[ORCID 0009-0004-7635-0741](https://orcid.org/0009-0004-7635-0741)
