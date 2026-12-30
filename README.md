# 🎯 ロト6統計分析プロジェクト（loto6-analysis）

> ⚠️ **免責事項 / 면책 사항**
>
> 🇯🇵 本プロジェクトは、日本の宝くじ「ロト6」の過去当せんデータを統計的に分析・可視化することを目的とした学術的なオープンソースプロジェクトです。ダッシュボードには、過去の統計パターン（直近のホット/コールド番号、番号合計の分布、奇数/偶数比、高低比など）を参考に組合を生成する「番号推薦」タブがありますが、これは**統計的な参考値を提示する機能であり、当せん番号を予測・保証するものではありません。** 本分析結果は統計的傾向の可視化に過ぎず、将来の当せんを保証するものではありません。宝くじの購入は自己責任で行ってください。
>
> 🇰🇷 이 프로젝트는 일본 복권 「로토6」의 과거 당첨 데이터를 통계적으로 분석·시각화하는 것을 목적으로 하는 학술적 오픈소스 프로젝트입니다. 대시보드에는 과거 통계 패턴(최근 핫/콜드 번호, 번호 합계 분포, 홀짝 비율, 고저 비율 등)을 참고해 조합을 생성하는 「번호 추천」 탭이 있지만, 이는 **통계적 참고값을 제시하는 기능이며 당첨 번호를 예측·보장하지 않습니다.** 본 분석 결과는 통계적 경향의 시각화일 뿐이며, 향후 당첨을 보장하지 않습니다. 복권 구매는 본인 책임 하에 진행하시기 바랍니다.

---

## 📌 概要 / 개요

`loto6-analysis`は、日本のロト6の当せんデータを公開ソースから収集・整形し、番号出現頻度・組合傾向・当せん金推移などを統計的に分析して、インタラクティブチャートとStreamlitダッシュボードで可視化するPythonプロジェクトです。データの取得から分析・可視化までを4つのスクリプト（`fetch_data.py` → `merge_data.py` → `analyze.py` → `visualize.py`）で段階的に実行でき、GitHub Actionsの月次ワークフローも用意しています。

- **ライセンス**: MIT License（本リポジトリのコードのみ。データソースのライセンスは下記参照）
- ⚠️ **ライセンス制約データは同梱していません**: SOURCE B（KYO's LOTO6）は個人利用のみ許可・Web上での再配布禁止のため、SOURCE BのCSVおよびそこから生成されるデータ・分析結果・チャート（`data/raw/loto6_numbers.csv`、`data/raw/loto6_all.csv`、`data/analysis/`、`charts/`）はリポジトリに含めていません。いずれも `.gitignore` で除外されており、手元で生成して実行する構成です。

---

## 🗂️ データソース

### SOURCE A — みずほ銀行 ロト6データ（公開データ）

- URL: [`https://www.mizuhobank.co.jp/retail/takarakuji/loto/loto6/csv/loto6.csv`](https://www.mizuhobank.co.jp/retail/takarakuji/loto/loto6/csv/loto6.csv)
- 内容: 回号・抽せん日・抽せん場所（当せん番号・当せん金は含まない）
- ライセンス: 公開データ
- 取得済みデータ（`data/raw/loto6_mizuho.csv`、第2022回〜第2129回・108回分、UTF-8）を同梱しています。みずほ銀行サイトはWAFにより自動取得が403になりやすいため、`src/fetch_data.py` は自動ダウンロードを行わず、この同梱CSVを読み込みます。

### SOURCE B — KYO's LOTO6（⚠️ 手動ダウンロード必須・再配布禁止）

- URL: [`https://loto6.thekyo.jp/download/index`](https://loto6.thekyo.jp/download/index)
- 内容: 回号・当せん番号1〜6・ボーナス数字・当せん金全等級
- **ライセンス制約: 個人利用のみ許可。商用利用・Web上での再配布は禁止されています。**
- このリポジトリには、SOURCE BのCSVファイルおよびそこから生成されるデータ・分析結果・チャートを**一切含めていません**（`.gitignore` で除外済み）。

> 🇯🇵 **重要**: 当せん番号・当せん金を含む分析を実行するには、上記URLから **手動で1回CSVをダウンロード**し、`data/raw/loto6_numbers.csv` として保存してください。このファイルおよび生成物（`data/raw/loto6_all.csv`、`data/analysis/`、`charts/`）は絶対にコミット・公開しないでください。
>
> 🇰🇷 **중요**: 당첨번호·당첨금이 포함된 분석을 실행하려면, 위 URL에서 **직접 1회 CSV를 다운로드**하여 `data/raw/loto6_numbers.csv`로 저장해야 합니다. 이 파일과 생성물(`data/raw/loto6_all.csv`, `data/analysis/`, `charts/`)은 절대 커밋하거나 공개하지 마세요.

---

## ✨ 主な機能

### データパイプライン
- **`src/fetch_data.py`**: SOURCE A（みずほ銀行）の取得済みCSV `data/raw/loto6_mizuho.csv` を読み込んで保存
- **`src/merge_data.py`**: SOURCE B（`data/raw/loto6_numbers.csv`、Shift-JIS・ヘッダーなし）を読み込み、当せん金・口数のカンマや「-」を数値化したうえで、SOURCE A と回号（`round`）で LEFT JOIN し、`data/raw/loto6_all.csv` を生成
- **`src/analyze.py`**: 7種の統計分析を `data/analysis/*.csv` に出力（各ファイル先頭行に免責コメントを付与）
  1. 番号別出現頻度（`freq_all.csv`）
  2. 直近30回のホット/コールド番号（`hot_cold.csv`: 3回以上=hot、0回=cold、それ以外=normal）
  3. 回号別の奇数/偶数・低(1〜21)/高(22〜43)比率（`odd_even_high_low.csv`）
  4. 同時出現ペア頻度の43×43行列（`pair_matrix.csv`）
  5. 番号合計の分布（`sum_distribution.csv`）
  6. 1等当せん金の推移と20回移動平均（`jackpot_trend.csv`）
  7. ボーナス番号の出現頻度（`bonus_freq.csv`）
- **`src/visualize.py`**: 5種のPlotlyチャートをインタラクティブHTMLとPNGの両方で `charts/` に出力
  - 番号別出現頻度バー（hot/cold/normalで色分け）／同時出現ペアヒートマップ／1等当せん金額推移＋20回移動平均／奇数・偶数・高低ドーナツ／番号合計ヒストグラム（正規分布近似付き）

### Streamlit ダッシュボード（`app.py`）
- サイドバー: 回号範囲フィルター、ホット/コールド判定の直近N回（10〜100、既定30）、推薦モード、生成する組合数（1〜20）
- タブ構成: 📊 番号頻度 ／ 🔗 組合分析 ／ 💰 当せん金推移 ／ 🎲 番号推薦 ／ 📋 データテーブル
- Google Analytics 4: Measurement Protocol で画面表示・推薦生成・チャート表示などのイベントを送信します（`GA4_MEASUREMENT_ID`・`GA4_API_SECRET` を環境変数で設定した場合のみ有効。未設定でも動作します）
- `data/raw/loto6_all.csv` が無い場合は、セットアップ手順を案内する画面を表示して停止します

### 🎲 番号推薦タブの実際の動作
- 直近N回（既定30回）の出現回数で番号を分類: **hot**（3回以上）／**normal**／**cold**（0回）
- 推薦モード
  - `balanced`: hot 2〜3個 + normal 3〜4個
  - `hot`: hot 4〜5個 + 残り normal
  - `cold`: cold 1〜2個 + 残りランダム
  - `random`: 1〜43から完全ランダムに6個
- 生成は `random.sample` による**無作為抽出**で、以下の統計フィルターを満たすまで再抽選します
  - 6個の合計が、過去の当せん番号合計の10〜90パーセンタイル範囲内
  - 奇数が2〜4個（偶数は4〜2個）
  - 低い番号（1〜21）が2〜4個（高い番号は4〜2個）
  - ボーナス番号は、過去のボーナス出現回数上位10個からランダム（`bonus` 列が無い場合は1〜43からランダム）
- つまり「過去データの統計的な傾向に合わせた条件付きランダム生成」であり、当せん番号の予測モデルや当せん保証ではありません。画面上にも常時、注意書きを表示しています。

---

## 🗺️ プロジェクト構成

```
loto6-analysis/
├── .github/workflows/update_data.yml
├── src/
│   ├── fetch_data.py
│   ├── merge_data.py
│   ├── analyze.py
│   └── visualize.py
├── app.py
├── data/
│   ├── raw/
│   │   ├── loto6_mizuho.csv    # SOURCE A（同梱・公開データ）
│   │   ├── loto6_numbers.csv   # ⚠️ SOURCE B 手動配置・.gitignore対象
│   │   └── loto6_all.csv       # ⚠️ 生成物・.gitignore対象
│   ├── analysis/               # ⚠️ 生成物・.gitignore対象
│   └── last_updated.txt
├── charts/                     # ⚠️ 生成物・.gitignore対象
├── requirements.txt
├── .gitignore / .env.example
└── LICENSE (MIT)
```

---

## ⚙️ セットアップ / 설치

```bash
git clone https://github.com/bumssi12-ship-it/loto6-analysis
cd loto6-analysis
cp .env.example .env          # GA4 を使う場合のみ設定（任意）
pip install -r requirements.txt
python src/fetch_data.py      # SOURCE A を読み込み
# https://loto6.thekyo.jp/download/index から手動ダウンロード → data/raw/loto6_numbers.csv として保存
python src/merge_data.py
python src/analyze.py
python src/visualize.py
streamlit run app.py
```

---

## ☁️ Streamlit Cloudへのデプロイ

このリポジトリには、ライセンス制約のある SOURCE B データおよびその生成物（`data/raw/loto6_all.csv`、`data/analysis/`、`charts/`）を含めていません。そのため、公開リポジトリをそのまま Streamlit Cloud にデプロイしても分析結果は表示されず、セットアップ手順の案内画面が出ます。手元でパイプラインを実行してデータを生成した環境で `streamlit run app.py` を実行してください。

---

## 🤖 GitHub Actions（月次ワークフロー）

`.github/workflows/update_data.yml` は、毎月1日 09:00 JST のスケジュール実行と手動実行（workflow_dispatch）に対応したデータ更新用のワークフロー定義です。SOURCE A（みずほ銀行データ）の読み込みを確認したうえで、`data/raw/loto6_numbers.csv`（SOURCE B）が配置されている環境では、マージ → 統計分析 → チャート生成 → 生成物のコミットまでを実行する構成です。

公開リポジトリにはライセンス制約のある SOURCE B のCSVおよび生成物を置けないため、この公開リポジトリではスケジュール実行を無効化しています。データ更新の自動化を利用する場合は、手元環境に `data/raw/loto6_numbers.csv` を配置し、`.gitignore` の `data/analysis/`・`charts/` の除外設定を見直したうえで有効化してください。

---

## 🔒 セキュリティとライセンス

- `.env`、`data/raw/loto6_numbers.csv`、`data/raw/loto6.csv`、`data/raw/loto6_all.csv`、`data/analysis/`、`charts/` は `.gitignore` により除外済みです。
- 本リポジトリのソースコードは **MIT License** です。
- SOURCE B（KYO's LOTO6）のデータは各利用者が個人利用の範囲でダウンロード・保管してください。
