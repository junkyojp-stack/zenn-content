---
title: "WordPress/Elementorで頻発するWCAG 2.2 AA・JIS違反5選と追加CSS修正集"
emoji: "🎨"
type: "tech"
topics: ["wordpress", "accessibility", "wcag", "css", "elementor"]
published: true
---

企業のコーポレートサイトや店舗・採用サイトで最もシェアが高い **WordPress + Elementor（ページビルダー）** 環境を Headless Chromium + `axe-core` + WCAG 2.2 拡張ルールで自動診断すると、驚くほど共通したパターンでアクセシビリティ違反（および予約・問い合わせ離脱要因）が見つかります。

本記事では、実務で頻発する **5つの典型的なつまずきポイント** と、制作現場ですぐ使える修正方法をまとめます。

---

## 1. 薄いグレーの本文・予約ボタン（WCAG 1.4.3 / JIS 7.1.4.3 コントラスト比不足）

洗練されたデザインを意識するあまり、白背景 `#ffffff` に薄いグレー `#868686` の本文（**対比 3.64:1**）や、白文字 `#ffffff` × グレーボタン `#a4a4a4`（**対比 2.49:1**）が使われがちです。通常テキストは **4.5:1 以上** が必須基準です。

### 解決策
雰囲気を壊さず基準を通すなら、文字色・背景色のグレーを **`#595959`〜`#666666`** 程度へ少しだけ引き締めます。

```css
/* 白背景に対する文字色は #666666 以下で 5.74:1 以上に */
.readable-body {
  color: #595959;
}
/* 白文字ボタンの背景を #666666 以上に調整 */
.accessible-btn {
  background-color: #666666;
  color: #ffffff;
}
```

配色の微調整には [Junkyo 無料カラーコントラスト比チェッカー](https://junkyo.jp/tools/contrast-checker.html) でリアルタイムに 4.5:1 合格ラインを確認できます。

---

## 2. フォーム `<select>` のラベル欠如（Critical / WCAG 3.3.2 / JIS 7.3.3.2）

Elementor の問い合わせ・採用フォームで、プレースホルダー（「ご希望店舗を選択」等）に頼って「ラベル」項目を空欄にすると、`<select>` に `<label>` や `aria-label` が一切付かず、スクリーンリーダー利用者が何の選択肢か判別不能になります。

### 解決策
Elementor フォーム設定で各項目に**必ず分かりやすいラベルを入力**してください。見た目上ラベルを隠したい場合でも、入力欄を空にするのではなく「ラベルを表示：オフ」設定を使えば支援技術向けの不可視ラベルが出力されます。

---

## 3. ギャラリー画像・SNS アイコンリンクの名称漏れ（WCAG 1.1.1 / 2.4.4）

- ギャラリーウィジェットで `<div role="img" aria-label="">` が出力され、リンクテキストも画像 `alt` も空のままになる
- プリローダー画像に `alt` 属性自体が出力されていない
- Instagram やブランドロゴバナーだけの `<a>` にリンクテキストがない

### 解決策
- WordPress メディアライブラリで写真ごとに「代替テキスト」を設定（画像検索 SEO にも有効です）。
- 装飾目的のプリローダーロゴ等には `alt=""` を明示。
- アイコンやバナーだけのリンクには Elementor のリンク属性（カスタム属性）で `aria-label|公式Instagramへ` のように設定します。

---

## 4. ボタン・ページネーションの高さ/幅が 24px 未満（WCAG 2.2 AA 2.5.8 ターゲットサイズ）

WCAG 2.2（Level AA）では、インタラクティブな操作要素の最小サイズとして **24×24 CSS px 以上** が基準になりました（スマホ推奨は 44×44px）。Elementor の小サイズボタン（`elementor-size-sm`）で高さ 21px、あるいはブログ一覧のページ番号 `2`・`3` リンクが幅 7〜15px になっているケースが非常に多く見られます。

### 解決策（外観 → カスタマイズ → 追加 CSS）
```css
/* 小ボタンの最小高さを確保 */
.elementor-button.elementor-size-sm {
  min-height: 36px;
  display: inline-flex;
  align-items: center;
}

/* ページネーション数字リンクの最小幅・高さを確保 */
a.page-numbers,
span.page-numbers {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 32px;
  min-height: 32px;
  padding: 4px 8px;
}
```

※ なお、WordPress 標準の `.screen-reader-text`（スキップリンク用 `1x1px` 非表示クラス）やブラウザ標準の `<input type="radio">` / `checkbox` は WCAG 2.2 SC 2.5.8 の仕様上例外（User Agent Control Exception 等）となるため、サイズ変更は不要です。

---

## 5. 「コンテンツにスキップ (`#content`)」の飛び先と `<main>` ランドマーク欠如（JIS 7.2.4.1 / 7.1.3.1）

多くの WordPress テーマが自動で `<a class="skip-link screen-reader-text" href="#content">コンテンツにスキップ</a>` を出力する一方、Elementor で固定ページ・アーカイブテンプレートを組むと本文側に `<main id="content">` が存在せず、`skip-link` 違反と `landmark-one-main` 違反が全ページ一斉に出ます。

### 解決策
Elementor のテーマビルダー（ヘッダー/フッター/本文テンプレート）側で、メインコンテンツセクションの HTML タグを `main` にし、CSS ID に `content` を 1 回設定するだけでサイト全ページが一括解消します。

---

## まとめ：自分のサイト・制作案件を無料チェックする

自分の WordPress サイトに上記の問題が何件あるかは、**[Junkyo（準拠）の無料ライブ診断](https://junkyo.jp/#scanner)** に URL を入力するだけで数秒で検査できます。

制作会社や複数サイト管理では、サイト全体のクロール・目視チェックリスト管理・自社ロゴ入りクライアント納品レポート作成・CI 自動ゲートも活用できます。
* [Junkyo（準拠）無料診断＆ワークスペース](https://junkyo.jp/)
* [GitHub Actions 用無料アクセシビリティチェック (`junkyo-action@v1`)](https://github.com/junkyojp-stack/junkyo-action)
* [制作会社向け JIS X 8341-3 ガイド・開発記録（note）](https://note.com/junkyojp)
