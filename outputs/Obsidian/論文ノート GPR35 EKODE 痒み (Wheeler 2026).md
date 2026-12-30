---
title: "Metabolic sensor Gpr35 links dietary lipids to itch mediating neural circuits"
authors: [Wheeler JJ, Lyfenko A, Zurek NA, Song K, Wangzhou A, Kim BS, Alles SRA, Mishra SK]
journal: "Communications Biology"
year: 2026
volume: 9
pages: 1393
published: 2026-10-29
doi: 10.1038/s42003-026-11087-x
pmid: 42957844
pmcid: PMC13720025
url: https://doi.org/10.1038/s42003-026-11087-x
oa: "gold (CC BY-NC-ND)"
species: mouse
verified: 2026-12-30
retraction_status: none
verdict: "引用可 / 主張は限定付き"
tags: [論文ノート, 痒み, GPR35, 脂質代謝, 乾癬, 皮膚科, 批判的吟味]
---

# Gpr35 と EKODE：食餌脂質と痒み回路

> [!abstract] 一行要約
> 食用油に多いリノール酸の酸化代謝物 **EKODE** が感覚神経の **GPR35** を介して痒みを起こす、とするマウス研究。新規性は高いが、食餌介入は未実施で、先行研究とは薬理の向きが逆。

## 検証ログ（3つの関門）

| 関門 | 結果 | 根拠 |
|---|---|---|
| ① 実在するか | ✅ 一致 | PMID 42957844 で題名・筆頭(Wheeler JJ)・責任(Mishra SK)・2026-10-29 が一致。PMC13720025 で全文公開 |
| ② 主張を支えるか | ⚠️ 一部要確認 | 「乾癬病変で EKODE 高値」→ 原典 [[Ramsden 2017 Sci Signal]] の抄録に "30-fold higher" と明記、確認済み。／「GPR35 変異と乾癬の GWAS」は PubMed で乾癬特異的報告を確認できず **保留** |
| ③ 今も引用してよいか | ✅ 問題なし | 2026-12-30 時点で撤回・erratum・Expression of Concern なし。OpenAlex でも pulled 扱いなし |

## 主張と証拠

```mermaid
flowchart LR
  LA["リノール酸<br/>（食用油・皮膚）"] -. 未検証 .-> EK["EKODE<br/>酸化代謝物"]
  EK --> GP["GPR35<br/>感覚神経 GPCR"]
  GP --> TR["TRPA1 / TRPV1<br/>興奮性↑"]
  TR --> NP["NPPB → 脊髄<br/>痒み labeled line"]
```

1. **EKODE は GPR35 のリガンド** — HEK293 で Gpr35＋Trpa1 共発現時のみカルシウム応答。cKO で応答低下 (p=0.022)。※直接結合の実験は未提示
2. **GPR35 は痒み神経に発現** — マウス DRG で Trpa1/Trpv1/Nppb と共発現、GPR35 陽性の約50%が Nppb 陽性 (N=5)。ヒト DRG の FISH は N=2
3. **遮断で掻破・皮膚厚が減少** — cKO で EKODE 誘発掻破↓ (p=0.0238)、IMQ 乾癬モデルで皮膚厚↓・掻破↓ (p=0.0451)、拮抗薬 CID2745687 静注で掻破↓ (p=0.0473)、MC903 アトピーモデルでも↓
4. **IL-17/IL-23 とは独立** — cKO でも Il17a (p=0.0124) / Il23a (p=0.0033) mRNA はむしろ**増加**。著者自身 "paradoxical" と記載

## 批判的メモ

- [!] **題名と中身の乖離** — "dietary lipids" を掲げるが、**食餌内容を変える実験は一切ない**。EKODE は合成品の皮内投与。著者も考察で「低LA食の検討は本研究の範囲外」と明記
- [!] **薬理の向きが逆** — 先行研究は GPR35 **作動薬**で痒み・痛みが改善（[[Kim 2023 BJP パモ酸 GPR35]]、[[Gupta 2025 Pain GPR35 agonist]]、PMID 20826425 / 21110987）。本論文は**拮抗薬**で改善。著者の説明は「EKODE は Gq 偏向型作動薬」（FR900359 で応答減）だが、本論文自身がパモ酸を GPR35 活性化の陽性対照に使っている点は内的な緊張
- [!] **ツール化合物の限界** — CID2745687 はプローブ・アッセイ依存性が報告される（PMID 42445037）。単回静注のみで PK・用量反応なし
- [!] **「炎症が減った」の解釈** — 掻破減少 → 掻き壊し減少 → 見かけの皮膚厚減少、という順路の可能性。サイトカイン mRNA は増えている
- [!] **規模と系統** — 各群 N=3〜9。電気生理は BALB/cJ、行動は C57BL/6。参照したヒト DRG アトラスは**査読前プレプリント**
- [i] **COI** — 資金源に製薬企業が複数（Amgen, BMS, Lilly, Pfizer, Sanofi, Regeneron, Galderma, LEO, Genentech 等）と NIH (R01AR077692)
- [i] **DOI の罠** — 末尾がチェック文字の `x`（`10.1038/s42003-026-11087-x`）。ファイル名から機械的に DOI を組むと解決しない

## 自分の研究への含意

- 痒みスコア予測モデルに食事ログを特徴量として入れる根拠には、**まだならない**（因果の矢印に実験的裏づけのない区間がある）
- 創薬標的としては「GPR35 を上げるのか下げるのか」が未決着。偏向シグナル（biased signaling）を前提にした評価系が必要
- 文献自動収集の運用：要旨のみの取り込みでは「先行研究との不一致」「limitations」が落ちる。本文の該当段落は人が読む線引きを維持する

## 関連ノート

- [[Ramsden 2017 Sci Signal]] — EKODE 同定と乾癬病変での30倍高値（本論文の土台）
- [[Kim 2023 BJP パモ酸 GPR35]] — 逆向きの報告
- [[Gupta 2025 Pain GPR35 agonist]] — 逆向きの報告
- [[GPR35 総説 2026 Biochem Pharmacol]] — 文脈依存の多重センサー説（PMID 42269986）
- [[Nppb 痒み labeled line]]
- [[IL-17 IL-23 軸と乾癬治療]]

## アウトプット

- note 記事: [[note サラダ油が痒みを呼ぶか GPR35]]（2026-12-30 下書き）
