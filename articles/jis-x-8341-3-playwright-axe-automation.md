---
title: "JIS X 8341-3:2016の40ページ一括診断と附属書JBチェックリストをPlaywright + axe-coreで自動化する実践構成"
emoji: "🛡️"
type: "tech"
topics: ["accessibility", "wcag", "playwright", "nodejs", "jisx8341"]
published: true
---

2024年4月の改正障害者差別解消法により、民間事業者にも合理的配慮の提供が義務化されました。これに連動し、自治体・大学・コーポレートサイトやWeb制作会社において **JIS X 8341-3:2016（適合レベルAA / 全38達成基準）** の対応・試験結果表示（附属書JB）の実装ニーズが急増しています。

しかし実務の現場では、以下のようなボトルネックが頻発します。

1. **単ページ検証の限界**：総務省 `miChecker` やブラウザ拡張機能（WAVE / axe DevTools）は優れていますが、代表15ページ＋ランダム25ページ（計40ページ）へ拡大すると、手動実行とExcel集計に十数時間かかります。
2. **「1行オーバーレイ」では規格適合にならない**：JavaScriptを1行貼ってツールバーを追加するウィジェット型は、DOM構造・`alt`漏れ・ラベル欠如・フォーカス順序などの根本不備を修正できず、法的・調達審査を通過しません。
3. **「自動診断＝100%準拠」の誤認**：一方、`axe-core` のような自動エンジンだけで判定できるのは全38〜55達成基準の約30〜50%程度です。残りの目視・キーボード確認を「自動で合格」と偽るツールはコンプライアンス上のリスクになります。

この記事では、**Node.js + Headless Chromium（Playwright）+ `axe-core` + SQLite** を組み合わせて「高速な自動クロール検査」と「誠実な目視チェックリスト管理・附属書JB出力」を両立するアーキテクチャを解説します。

---

## 1. まず押さえる規格マッピング：JIS X 8341-3（38項目）と WCAG 2.2（55項目）

日本の公的・法人案件で求められる JIS X 8341-3:2016 は、WCAG 2.0 ベースの **レベルA（25項目）＋レベルAA（13項目）＝計38項目** です。一方、欧州アクセシビリティ法（EAA / EN 301 549）や北米B2B SaaS調達の VPAT® 2.5Rev では、WCAG 2.2 AA（全55項目）が求められます。

設計上は **WCAG ID（例: `1.1.1`, `1.4.3`, `2.5.8`）を主キーにした単一カタログ** を持ち、各項目に以下を紐付けると1システムで国内JIS・海外VPATの両方へ出力できます。

- `jisId`（例：`7.1.1.1` / WCAG 2.1・2.2追加基準は `null`）
- `en301549Id`（例：`9.1.1.1`）
- `automationCoverage`（`full` / `partial` / `manual`）
- `axeRules`（対応する `axe-core` ルールID群）

Excel管理にもそのまま使える全項目CSV・JSONデータセットは以下のリポジトリでMITライセンス公開しています：
* [JIS X 8341-3:2016 (38項目) & WCAG 2.2 AA (55項目) 公式データセット / CSV](https://github.com/junkyojp-stack/jis-x-8341-3-checklist)

---

## 2. Playwright + `axe-core` だけだと見落とす WCAG 2.2 / JIS 重要項目の補完

実ブラウザ（`playwright-core` + Chromium）へローカルの `axe.min.js` を `page.addScriptTag()` で注入して実行すれば外部CDN依存なしで高速検査できますが、さらに以下の **拡張DOMチェック** を同じブラウザ評価コンテキスト内で補完すると実用度が大きく跳ね上がります。

1. **ピンチズーム禁止の検出（JIS 7.1.4.4 / WCAG 1.4.4）**
   `<meta name="viewport">` に `user-scalable=no` や `maximum-scale < 2` が含まれていないかを検査。
2. **スキップリンクと `<main>` ランドマーク検証（JIS 7.2.4.1 / WCAG 2.4.1）**
   先頭リンクが有効な `#main` 等へ飛び、`<main>` が存在するかを確認。
3. **ターゲットサイズ `< 24x24 CSS px` の実寸計測（WCAG 2.2 AA 2.5.8）**
   `getBoundingClientRect()` で全コントロールを計測しつつ、規格上の例外（`.screen-reader-text` 等の不可視要素、インライン本文リンク、ネイティブ `<input type="radio">` / `checkbox`）は誤検知しないよう正確に除外します。

---

## 3. 安全なクローラー設計（SSRF対策）とコンプライアンス配慮

SaaS や CI ツールとして任意 URL をクロールする場合、**SSRF（Server-Side Request Forgery）対策** は必須です。

- DNS解決（`dns.lookup({ all: true })`）後に `127.0.0.0/8`・`10.0.0.0/8`・`172.16.0.0/12`・`192.168.0.0/16`・リンクローカル `169.254.0.0/16`（AWS/GCPメタデータ）・IPv6 `::1` / `fc00::/7` をすべて拒否
- HTTPリダイレクトを手動検証するか、各リクエスト先IPを再検証
- WordPress等の `<select>` ラベル漏れ、ボタン色コントラスト不足、ページネーション幅不足を `Before / After` コード付きで返却

---

## 4. 自動結果 × 目視記録を合算する「誠実な対応度判定ロジック」

附属書JBやVPAT出力では、自動検査と目視確認を混ぜて誤解を生まない設計が重要です。

| 自動ステータス (`auto_status`) | 目視結果 (`manual_status`) | 最終対応度 (`effectiveStatus`) |
| --- | --- | --- |
| `fail` | `untested` | **不適合 / Does Not Support**（自動エラーが残存） |
| `fail` または `partial` | `pass`（開発者が手動再検証・確認済） | 目視記録と整合（再スキャン推奨を併記） |
| `manual`（自動対象外） | `pass` / `na` | **適合** / **非適用** |
| `manual` | `untested` | **未検証（一部準拠または要検証として扱う）** |

全38項目（非適用除く）が明確に検証済・適合になって初めて「準拠」、未検証または一部違反がある場合は「一部準拠」と誠実に表示することで、WAICの「ウェブアクセシビリティ方針策定ガイドライン」に沿った信頼性の高い試験結果表示HTMLが出力できます。

---

## 5. GitHub Actions（5行）＆ Web版で今すぐ試す

上記の仕組みをすべて統合し、ブラウザ上で目視チェックリスト管理・JIS附属書JB HTML・VPAT 2.5（HTML / Word）・制作会社向け自社ロゴ入りホワイトラベルレポート出力まで行えるツール **[Junkyo（準拠）](https://junkyo.jp/)** を公開・運用しています。

* **CI/CD 用の無料 GitHub Action / CLI（MIT License）**：[junkyojp-stack/junkyo-action](https://github.com/junkyojp-stack/junkyo-action)

```yaml
- name: Run Junkyo Accessibility Check
  uses: junkyojp-stack/junkyo-action@v1
  with:
    url: 'https://example.com'
    standard: 'jis2016' # または wcag22
    fail-on: 'serious'
```

* **登録不要の無料ツール集**：
  * [ライブ無料アクセシビリティ診断（Headless Chrome + axe-core）](https://junkyo.jp/#scanner)
  * [JIS X 8341-3 / EAA ウェブアクセシビリティ方針HTMLジェネレーター](https://junkyo.jp/#statement)
  * [WCAG 2.2 / JIS 7.1.4.3 カラーコントラスト比チェッカー](https://junkyo.jp/tools/contrast-checker.html)
  * [Web制作会社向けホワイトラベル診断・ROI試算](https://junkyo.jp/agencies.html)
