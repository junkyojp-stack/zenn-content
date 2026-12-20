---
title: "WCAG 2.2 SC 2.5.8「ターゲットサイズ 24×24px」をデザイン崩さず直す実務CSS集"
emoji: "🎯"
type: "tech"
topics: ["css", "accessibility", "wcag", "frontend", "uiux"]
published: true
---

WCAG 2.2（Level AA）で新たに追加された達成基準の中でも、実サイトの自動診断で特に多く検出されるのが **SC 2.5.8「ターゲットのサイズ（最小）」** です。

ルール自体は「クリック・タップできる領域を **24×24 CSS px 以上** にする」とシンプルに見えますが、実際の制作現場では次のような悩みにぶつかります。

- デザイナーから「アイコンやドットを大きくすると見た目が野暮ったくなる」と言われた
- パンくず・ページネーション・フッターリンクの行間が詰まっていて一斉に落ちた
- どれが **例外（修正不要）** で、どれが **本当に直す必要がある違反** なのか判断しづらい

本記事では、SC 2.5.8 の正確な判定ルールと 5 つの例外を整理したうえで、**デザインを崩さずに合格させる実務 CSS パターン** を紹介します。

---

## 1. まず押さえるべき SC 2.5.8 の基本ルールと 5 つの例外

WCAG 2.2 SC 2.5.8（Level AA）は、ポインター入力のターゲットサイズが **最低 24×24 CSS px** であることを求めます。ただし、次の **5 つの例外** のいずれかに該当すれば適合とみなされます。

| 例外 | 内容 | 実務での具体例 |
| --- | --- | --- |
| **1. 間隔（Spacing）** | 24×24px 未満でも、各ターゲットの中心に直径 24px の円を描いたとき、**他の円やターゲットと重ならない** | 16×16px のアイコン同士に十分な余白（`gap`）がある場合 |
| **2. 同等のコントロール** | 同じページ上に同じ機能を持つ 24×24px 以上の操作要素が別にある | 小さな編集アイコンとは別に「編集」ボタンが用意されている場合 |
| **3. インライン** | 文章やテキストブロックの行内に配置され、行の高さ（`line-height`）に制約される | 段落内のリンク `<p>詳しくは<a href="...">こちら</a></p>` |
| **4. ユーザーエージェント制御** | ブラウザ既定の見た目・サイズで、制作者側が変更していない | 素の `<input type="checkbox">` や `<input type="radio">` |
| **5. 必須（Essential）** | 特定のサイズ・位置での表示が情報伝達上どうしても不可欠 | 地図上のピン、密集したグラフの座標点など |

> **実務の判断コツ**: 「例外 1（間隔）」はレスポンシブ幅で折り返したり画面幅が狭くなったりすると簡単に崩れます。**基本は 24×24px（スマホ主体の主要ボタンは 44×44px 推奨）を CSS で確保する** のが最も事故が少なく保守しやすい設計です。

---

## 2. 見た目をほぼ変えずに通す！実務 CSS 修正 5 パターン

### パターンA：ヘッダーの「×」閉じる・検索・SNS アイコンボタン

最も多い違反パターンです。`16px` や `18px` の SVG アイコンをそのまま `<button>` や `<a>` に入れると、ターゲットサイズがアイコンサイズそのままになってしまいます。

**解決策**: SVG 本体のサイズ（見た目）は `16px〜20px` のまま、外側のボタンだけ `min-width` / `min-height` と `inline-flex` で `24px` 以上（推奨 `32px〜40px`）にします。

```css
/* NG: ボタンが SVG と同じ 16x16px になる */
.icon-btn {
  padding: 0;
  border: none;
  background: transparent;
}

/* OK: アイコンの見た目は変えず、操作領域だけ 32x32px に広げる */
.icon-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 32px;
  min-height: 32px;
  padding: 0;
  border: none;
  background: transparent;
  cursor: pointer;
}

.icon-btn svg {
  width: 18px;
  height: 18px;
}
```

### パターンB：カルーセルのドットインジケーター（超定番）

`8px` の丸いドットを並べたスライダーは、デザイン上大きくしにくい代表的な要素です。

**解決策**: ドットの見た目は `<span class="dot">` や `::before` で `8×8px` のまま描き、クリック領域の `<button>` 側を `24×24px` にします。

```css
.carousel-dots {
  display: flex;
  align-items: center;
  gap: 4px;
}

/* ボタン自体は 24x24px を確保 */
.carousel-dot-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 24px;
  height: 24px;
  padding: 0;
  border: none;
  background: transparent;
  cursor: pointer;
}

/* 見た目の丸は 8x8px のまま */
.carousel-dot-btn::before {
  content: "";
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background-color: #94a3b8;
}

.carousel-dot-btn[aria-current="true"]::before {
  background-color: #0f172a;
}
```

### パターンC：狭いレイアウトで余白を変えずに判定だけ通す `::after` 拡張

どうしても既存レイアウトの `margin` や高さを 1px も動かしたくない場合は、疑似要素で透明なヒットエリアを外側へ広げます。

```css
.compact-control {
  position: relative;
  display: inline-block;
  width: 16px;
  height: 16px;
}

/* 見た目 16x16px のまま、上下左右に +4px して計 24x24px の操作領域を作る */
.compact-control::after {
  content: "";
  position: absolute;
  inset: -4px;
}
```

> **注意**: 隣接するボタン同士で `::after` の領域が重なると、意図しないボタンが押される原因になります。**隣り合う要素が 24px 以上離れている場面** に限定して使ってください。

### パターンD：ページネーション・フッターリンク・タグ一覧

数字だけのページネーション（`1` `2` `3`）や、小さめのフッターリンクを縦に並べると、高さ `18px〜20px`・幅 `8px〜14px` になりがちです。

```css
/* ページネーション */
.pagination a,
.pagination span {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 32px;
  min-height: 32px;
  padding: 0 8px;
}

/* フッターの縦並びリスト */
.footer-links {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.footer-links a {
  display: inline-flex;
  align-items: center;
  min-height: 24px;
  padding: 2px 0;
}
```

### パターンE：管理画面テーブル行内の「編集・削除」アイコン群

一覧テーブルの操作列に `18px` アイコンを `gap: 4px` で並べると、中心間距離が `22px` になり **SC 2.5.8 の「間隔例外」も通りません**。

```css
.table-actions {
  display: inline-flex;
  align-items: center;
  gap: 8px; /* 間隔も明示的に取る */
}

.table-actions button,
.table-actions a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 28px;
  min-height: 28px;
}
```

---

## 3. 自動テスト（Playwright 等）で確認するときの落とし穴

ブラウザ上の要素サイズを自動で測る場合、**次の 2 点で誤検知（または見逃し）** が起きやすくなります。

1. **「間隔の例外」を無視して単純に `width < 24 || height < 24` だけで落とす**
   - 本文中のインラインリンク（`<a>`）やスクリーンリーダー専用テキスト（`.sr-only` / `.screen-reader-text`）まで違反扱いになります。
   - **対処**: `getComputedStyle(el)` でインライン要素・不可視クリップ要素・ネイティブ `<input type="checkbox|radio">` を除外しつつ、24px 未満の要素については近傍のインタラクティブ要素との中心間距離をチェックするのが正確です。
2. **デスクトップ幅だけでテストして、モバイル幅での折り返しを見逃す**
   - PC 幅（1280px）では横に十分な余白があったタグ・リンク群が、スマホ幅（375px）で折り返して上下に密着するケースが頻発します。
   - **対処**: CI やスキャンではデスクトップとモバイル（375px 幅）の両方を確認するか、最初から要素自体に `min-height: 24px` + `gap: 4px〜8px` を指定しておきます。

---

## 4. 自分のサイトに 24×24px 未満のボタンがないか確認する

WCAG 2.2 SC 2.5.8 の違反は、目視で全ページを 1 つずつ測るのが大変な項目です。

まずは公開 URL を入力して、ボタンサイズ・コントラスト比・ラベル欠落などを一括チェックしてみてください。

- **Junkyo（準拠）1ページ無料診断**: https://junkyo.jp/#scanner
- **専門用語ゼロのやさしい版トップ**: https://junkyo.jp/start.html
- **無料カラーコントラスト比チェッカー**: https://junkyo.jp/tools/contrast-checker.html
- **GitHub Actions 用自動ゲート（MIT OSS）**: https://github.com/junkyojp-stack/junkyo-action
- **導入事例・開発記録（note）**: https://note.com/junkyojp
