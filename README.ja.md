[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextAgro

**状況：計画とリポジトリのひな型のみ。実装、デプロイ、研究成果、調達の実績を示すものではありません。初回パイロットは機関と倫理の承認を前提にハラン大学を予定し、まず合成データを用い、その後農業者に任意参加を呼びかけます。**

## 目的
人を中心とした大学と農業者のプラットフォーム。学術知識と使用許可を得た現場の根拠が実際の生産活動と測定可能な便益を支える。初回のパイロットは機関の承認を前提にハラン大学を想定し、その後の外部利用者は農業者とする。

## 構成と対象範囲
大学用画面（研究施設、審査済み相談、同意済みデータセット、実験、結果の確認）。農業者用画面（農場、土壌、水、気候、画像、エネルギー、助言、サポート、市場、成績）。学術研究と、多言語でアクセシブルなモバイル／オフライン利用。

## 議論・研究上の問い
- 大学が審査し説明できる助言によって、現在の方法に比べ、生産の改善や水・エネルギー・資材の無駄の削減が可能か。
- センサーの有無を問わず、テキスト・音声、低速回線、人への引き継ぎを含めて公平な支援をどう提供するか。
- データに対する農業者の管理権を奪わず、因果関係の証拠を誇張しないまま、助言、助成の資格に関する公式資料、結果をどう追跡するか。

## 境界と責任
農業上の文脈（農場・区画、作物・季節、作業、助言、サポート事例、成果）を担当し、NextIoT、NextEnergy、NextVision、NextGeo、NextWater の API を再利用する。NextAI は助言のみ。検査室で確認した土壌分析とセンサー推定を区別する。農薬や肥料の自動投与、助成の保証、申請提出、無許可の共有は行わない。大学と農業者の記録はテナントごとに分離し、研究利用は明示許可されたデータ、撤回の機会、必要最小限の開示を前提にする。

## 最初のマイルストーン案
ハラン大学の合成温室と農業者の模擬事例を、役割別に認可した画面で示す。土壌、水、エネルギー、画像の観測に出所を付ける。NextVoice で相談を作成し、専門家が確認した分かりやすい助言、追跡、NextResult による評価まで扱う。支援ポータルへのリンクは資料の日付と人によるレビューを添える。実機、実際の農業者データ、助成申請は扱わない。

## 評価と受け入れ基準の案
農業者と大学の役割が互いの制限データを読めないこと。模擬相談を依頼から独立審査による終了まで1件通す。すべての助言に根拠と信頼度を、助成に日付のある公式資料を付ける。有用な応答までの時間、kg/m²、水 m³/kg、エネルギー kWh/kg、資材の純費用を事前基準と不確実性に照らして比較する。アクセシビリティ、誤報、結果の不平等、作業負担を確認する。

## 設計上の依存先（実行時の連携ではない）
[NextIoT](https://github.com/human-centered-computing/nextiot) · [NextEnergy](https://github.com/human-centered-computing/nextenergy) · [NextVision](https://github.com/human-centered-computing/nextvision) · [NextGeo](https://github.com/human-centered-computing/nextgeo) · [NextWater](https://github.com/human-centered-computing/nextwater) · [NextAI](https://github.com/human-centered-computing/nextai) · [NextData](https://github.com/human-centered-computing/nextdata) · [NextID](https://github.com/human-centered-computing/nextid) · [NextRole](https://github.com/human-centered-computing/nextrole) · [NextOrg](https://github.com/human-centered-computing/nextorg) · [NextVoice](https://github.com/human-centered-computing/nextvoice) · [NextApproval](https://github.com/human-centered-computing/nextapproval) · [NextNotify](https://github.com/human-centered-computing/nextnotify) · [NextReport](https://github.com/human-centered-computing/nextreport) · [NextResult](https://github.com/human-centered-computing/nextresult) · [NextArticle](https://github.com/human-centered-computing/nextarticle) · [NextEthics](https://github.com/human-centered-computing/nextethics)

## 関連する取り組みと参考資料
- 独立した製品リポジトリ: [NextAgro](https://github.com/human-centered-computing/nextagro)
- 正本となる分析: [NAGRO-A01](https://github.com/human-centered-computing/nextroadmap/blob/main/NextAgro/ANALYSIS.md)
- 研究の議論: [NextAgora / NextAgro](https://github.com/human-centered-computing/nextagora/tree/main/discussions/next-agro)
- フレームワーク仕様: [NextAgro](https://github.com/human-centered-computing/nextlife-framework/tree/main/NextAgro)

関連する文書のプルリクエストが一通りレビュー・マージされた後、main の正本へのリンクが利用可能になります。

**参考資料（2026-12-06に確認。候補であり承認済みの版ではない）:**
- [FAO WaPOR agricultural productivity](https://www.fao.org/land-water/resources/tools/databases/wapor/en)
- [FAO Crop Water Requirements](https://www.fao.org/land-water/land/land-governance-and-planning/land-resources-planning-toolbox/detail/crop-water-and-irrigation-requirements-program-of-fao-%28cropwat%29/en)
- [Türkiye Ministry of Agriculture rural development portal](https://kirsalkalkinma.tarimorman.gov.tr/)

実装前に、責任を負うメンテナーと独立したレビュアーを記録します。AI の支援を利用して作成しました。研究上の問いと受け入れ目標は提案であり、研究結果ではありません。

HCC のソフトウェアの既定ライセンスは AGPL-3.0 です。モデル、データセット、取り込む素材には別のライセンスや許可が適用される場合があります。第三者のコードやデータは複製していません。
