---
title: "B2B SaaS・EC向けのVPAT 2.5Revと欧州アクセシビリティ法(EAA)実務対応まとめ"
emoji: "📘"
type: "tech"
topics: ["accessibility", "wcag", "vpat", "saas", "frontend"]
published: true
---

B2B SaaS の海外エンタープライズ商談や EU 向けデジタルサービス・EC 展開において、セキュリティチェックシートと並んで提出を求められるケースが急増しているのが **Accessibility Conformance Report（ACR / VPAT® 2.5Rev 形式）** と **欧州アクセシビリティ法（EAA / EN 301 549）に基づくアクセシビリティ声明（Accessibility Statement）** です。

また日本国内でも、2024年4月の改正障害者差別解消法による合理的配慮義務化を受け、大手企業・自治体・大学の調達仕様書で JIS X 8341-3:2016 や WCAG 2.2 AA への対応度説明が求められるようになりました。

この記事では、エンジニア・PM・制作会社が最小工数で**調達審査に通る誠実なドキュメントと実装品質**を揃える実務フローを整理します。

---

## 1. 調達担当者・法務審査がチェックする 3 つの成果物

1. **VPAT® 2.5Rev (WCAG 2.2 / EN 301 549 / Section 508) ACR**
   - 製品の各画面・フローが全55達成基準（Level A 31項目 / Level AA 24項目）に対し `Supports` / `Partially Supports` / `Does Not Support` / `Not Applicable` のどれに該当し、どういう補足（Remarks and Explanations）があるかをまとめたレポート。
   - **重要**：Word 編集用（`.doc`）またはブラウザ閲覧・印刷できるクリーンな HTML 形式での提出が求められます。
2. **ウェブアクセシビリティ方針 / Accessibility Statement**
   - 対象スコープ、目標適合レベル（例：WCAG 2.2 AA / JIS X 8341-3:2016 AA）、連絡窓口、既知の課題を明記してフッターからリンクする公開ページ。
3. **継続的な回帰テスト（CI / E2E 記録）**
   - リリースのたびにコントラスト不足・ボタン名漏れ・キーボード操作不能が再発していないことを自動検知できる仕組み。

---

## 2. なぜ「1行オーバーレイウィジェット」では調達・法務審査を通過できないのか

`<script src="..."></script>` を1行貼るだけでページ上にツールバーを表示するオーバーレイ製品は、実際の HTML / ARIA / フォーカス管理 / `<select>` ラベル欠如そのものを修正できません。

結果として、エンタープライズ企業のアクセシビリティ審査や EAA チェックでは**「セマンティクスが修復されていないため不適合」**とみなされ、商談の最後に作り直しになるケースが多発しています。コード自体を検査・修復し、手動検証の結果と合わせて正直に ACR へ記載する方が、結果的に手戻りがなく安全です。

---

## 3. 最短4ステップのエンジニアリング実践ワークフロー

### Step 1：自動診断で機械判定できる欠陥をまとめて潰す
Playwright (Headless Chromium) + `axe-core` + WCAG 2.2 拡張チェックを使い、ログイン前後・主要導線を一括スキャンして以下を解消します：
- 通常テキスト 4.5:1 / UI境界 3.0:1 のコントラスト比不足（[無料カラーコントラスト比チェッカー](https://junkyo.jp/tools/contrast-checker.html) で事前確認可能）
- `<html lang>`・`<main>`・スキップリンク・`alt`・`<label>`・ボタン名の欠落
- モバイルズーム禁止（`user-scalable=no`）や `< 24x24 CSS px` の小ターゲットサイズ（WCAG 2.2 SC 2.5.8）

### Step 2：自動検査で判定できない項目だけ目視・キーボード検証する
`axe-core` 等が判定できるのは全基準の約 30〜50% です。残る以下を手動チェックして記録を残します：
- `Tab` / `Shift+Tab` だけで全操作が完結し、フォーカストラップがないこと
- エラー表示の分かりやすさと修正提案文言
- 動画の字幕・代替手段の有無（なければ `Not Applicable` を記録）

### Step 3：VPAT 2.5Rev / Accessibility Statement を出力する
自動結果と目視メモを突き合わせ、未検証の項目を勝手に「適合」とせず誠実に対応度を出力します。

### Step 4：GitHub Actions に 5 行の回帰ゲートを組み込む
プルリクエストや本番公開のたびに自動チェックが回るようにすれば、新機能追加時のデグレードを即座に防げます。

```yaml
- name: Run Junkyo WCAG 2.2 Check
  uses: junkyojp-stack/junkyo-action@v1
  with:
    url: 'https://example.com'
    standard: 'wcag22'
    fail-on: 'serious'
```

---

## 4. VPAT 2.5・JIS附属書JB・ホワイトラベルレポート出力を1本化する

**[Junkyo（準拠）](https://junkyo.jp/)** では、上記 Step 1〜4 を 1 画面で完結できます：

* **[1ページ無料診断＆方針HTMLジェネレーター（登録不要）](https://junkyo.jp/)**
* **[VPAT® 2.5Rev (WCAG 2.2 / EN 301 549) 詳細ガイド](https://junkyo.jp/guides/vpat-2-5-guide.html)**
* **[改正障害者差別解消法・EAA 実務対応ガイド](https://junkyo.jp/guides/eaa-web-accessibility-2026.html)**
* **[Web制作会社向け：自社ロゴ入りホワイトラベル納品＆ROI試算](https://junkyo.jp/agencies.html)**
* **[CI/CD GitHub Action (`junkyojp-stack/junkyo-action@v1`)](https://github.com/junkyojp-stack/junkyo-action)**
