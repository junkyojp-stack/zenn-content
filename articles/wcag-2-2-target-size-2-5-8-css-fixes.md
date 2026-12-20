---
title: "WCAG 2.2新基準「ターゲットサイズ 24×24px (SC 2.5.8)」で落ちる実務CSSと例外ルール"
emoji: "🎯"
type: "tech"
topics: ["accessibility", "wcag", "css", "frontend", "jisx8341"]
published: true
---

WCAG 2.2 で新しく追加された適合レベル AA 基準 **SC 2.5.8（ターゲットサイズ・最低限 / Target Size (Minimum)）** では、ボタンやリンクなどの操作可能な要素（ポインター入力のターゲット）が **原則 24×24 CSS px 以上** のサイズ、または十分な間隔（24px の円が隣接ターゲットに重ならない余白）を持つことが求められます。

しかし実際に **Junkyo（準拠）** の自社サイトや WordPress などの企業サイトを Headless Chromium で診断してみると、**「見た目には普通のサイトなのに SC 2.5.8 で一気に減点される」** ケースや、**「逆に例外ルールを知らずに誤検知に悩まされる」** ケースが頻繁に発生します。

本記事では、実務で実際に踏んだ **典型的な NG CSS・即効修正パターン・SC 2.5.8 の 5 つの例外ルール** を整理します。

---

## 1. 実務で一番よく落ちる 3 つの NG パターンと修正 CSS

### パターン①：テーブル内やフッターの `<a>` テキストリンク（高さ 24px 未満）
実際に Junkyo 本番（`https://junkyo.jp/legal/tokushoho.html`）を公開直前に自社スキャナーでセルフチェックした際、特定商取引法ページのテーブル（`<td>`）内にあった `mailto:` リンクの高さが 24px 未満になり、**SC 2.5.8 違反でスコアが 92 点に落ちました**。

```html
<!-- よくあるNG: デフォルト inline 要素で高さ 18〜20px 程度になる -->
<td><a href="mailto:support@example.com">support@example.com</a></td>
```

**修正 CSS（上下にタップ領域を確保して 28px 以上にする）**:
```css
/* テーブルやフッターの独立テキストリンク */
td a,
.footer-links a {
  display: inline-flex;
  align-items: center;
  min-height: 28px; /* 24px 基準を余裕をもってクリア */
  padding-inline: 2px;
}
```

### パターン②：アイコンだけのボタン・閉じるボタン（`×`）・SNS リンク
ヘッダーのハンバーガーメニュー、モーダルの閉じるボタン、SNS シェアアイコンなどは SVG や文字サイズ（`16px`）に引っ張られて `16×16px` や `20×20px` になりやすい代表格です。

**修正 CSS**:
```css
.icon-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 28px;   /* モバイル重視なら 44px 推奨（WCAG 2.2 AAA SC 2.5.5） */
  min-height: 28px;
  padding: 6px;
}
```

### パターン③：カルーセルのページネーションドット・小さなチェックボックス周囲
スライダーの下に並ぶ `8×8px` の丸いドットが `gap: 8px` で並んでいると、サイズ（8px）も間隔（直径24pxの円が隣に重なる）も基準違反になります。

**修正 CSS（見た目のドットは小さく保ったまま当たり判定だけ広げる）**:
```css
.carousel-dot {
  position: relative;
  width: 24px;
  height: 24px;
  padding: 0;
  border: 0;
  background: transparent;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}
.carousel-dot::before {
  content: "";
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #64748b;
}
```

---

## 2. 知っておきたい SC 2.5.8 の「5 つの例外ルール」

すべての要素を無条件に 24×24px にすると本文中のリンクまでレイアウトが壊れてしまうため、WCAG 2.2 には明確な **5 つの例外** が定義されています。

1. **間隔（Spacing）**: 24×24px 未満でも、そのターゲットの中心に直径 24px の円を描いたとき、**他の操作可能ターゲット（または他の小さいターゲットの円）と重ならなければ適合**。
2. **同等機能（Equivalent）**: 同一ページ内に、同じ操作ができる 24×24px 以上の別ボタン・別リンクが存在する。
3. **インライン（Inline）**: **段落や文章の中に埋め込まれたテキストリンク**（本文の行間制約を受けるリンク）。※ ただし、フッターやテーブルのセルに単独で置かれているリンクはインライン例外にならない点に注意。
4. **ユーザーエージェント制御（User Agent Control）**: ブラウザ標準の `<input type="radio">` や `<input type="checkbox">` など、サイト側がサイズを指定していない標準 UI。
5. **不可欠（Essential）**: 地図上のピンなど、サイズや位置の表現自体が情報として不可欠なもの。

---

## 3. 自動診断ツール実装時にハマる「誤検知パターン」

Headless Chromium で独自に SC 2.5.8 チェックを書くと、次の 2 つが大量に誤検知として出ます（Junkyo の診断エンジンでも実運用で遭遇し、即除外ロジックを追加しました）。

1. **`.screen-reader-text` / `.sr-only`（視覚非表示リンク）**:
   - WordPress 等のテーマに含まれる `width: 1px; height: 1px; clip: rect(1px, 1px, 1px, 1px);` の要素はスクリーンリーダー専用なので、ターゲットサイズ判定から除外する必要があります。
2. **デフォルトスタイルの `<input type="radio">` / `<input type="checkbox">`**:
   - Chrome 標準のラジオボタンは `13×13px` で描画されます。User Agent Control 例外として扱うか、`<label>` ごとクリック可能であればラベル側のサイズで判定するのが正確です。

---

## 4. 自社サイトを 10 秒でチェック＆CI で再発防止

自分のサイトに 24×24px 未満の押しにくいリンク・ボタンが残っていないかは、**Junkyo（準拠）** の無料ライブ診断から登録不要ですぐ確認できます。

- **専門用語なしで 10 秒無料診断（やさしい版）**: https://junkyo.jp/start.html
- **JIS X 8341-3 / WCAG 2.2 技術診断＆方針生成**: https://junkyo.jp/
- **PR ごとの CI 自動チェック（GitHub Actions MIT OSS）**: https://github.com/junkyojp-stack/junkyo-action
- **JIS 38項目／WCAG 55項目 CSV チェックリスト（MIT OSS）**: https://github.com/junkyojp-stack/jis-x-8341-3-checklist
