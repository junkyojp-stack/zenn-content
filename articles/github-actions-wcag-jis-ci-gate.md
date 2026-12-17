---
title: "GitHub ActionsでPRごとにWCAG 2.2 AA・JIS違反を自動ブロックするCI設計"
emoji: "🚀"
type: "tech"
topics: ["githubactions", "accessibility", "wcag", "jisx8341", "cicd"]
published: true
---

Web サイトや SaaS のアクセシビリティ対応（**JIS X 8341-3:2016** や **WCAG 2.2 AA**）で最も起きがちな失敗は、**「リリース直前に苦労して 100 点にしたのに、2 週間後の機能追加 PR でコントラスト比不足や `alt` 欠落が再発する（デグレ）」**というパターンです。

人の目で毎回すべての PR のアクセシビリティをレビューし続けるのは現実的ではありません。そこで有効なのが、**GitHub Actions 上で PR ごと・またはステージング／本番デプロイ直後に自動スキャンを走らせ、重大な違反（Critical / Serious）が混入したら CI を落とす「アクセシビリティ・ゲート」**の設計です。

本記事では、MIT ライセンスで公開しているゼロ依存の GitHub Action（`junkyojp-stack/junkyo-action@v1`）とローカル Playwright テストを組み合わせた、実務で回る CI 設計を解説します。

---

## 1. なぜ「PR ごと」と「毎日定時」の 2 段構えが必要なのか？

自動チェックを CI に組み込む場合、次の 2 つのタイミングを分けると運用が安定します。

1. **デプロイ後スモークチェック（PR マージ／ステージング反映後）**
   - 公開 URL やプレビュー環境に対して `junkyojp-stack/junkyo-action@v1` を実行し、本番相当のレンダリング結果（CSS・Webフォント・JS 実行後）で WCAG 2.2 AA / JIS X 8341-3 違反が混入していないか検証します。
2. **毎日定時の本番監視（`schedule` トリガー）**
   - コード変更がなくても、CMS（WordPress 等）の入稿ミスや外部スクリプト更新でアクセシビリティが崩れることがあります。毎日定時に本番 URL を巡回し、失敗時だけ Issue を自動起票する仕組みにしておくと「気づいたら 1 ヶ月壊れていた」を防げます。

---

## 2. 最小 15 行で導入できる GitHub Actions ワークフロー

公開 URL（プレビュー URL や本番 URL）に対して検査する場合は、MIT OSS の **`junkyojp-stack/junkyo-action@v1`** をそのままステップに追加するだけで動きます。ブラウザバイナリを毎回 CI ランナーにインストールする必要がありません。

```yaml
name: Accessibility CI Gate

on:
  deployment_status:
  workflow_dispatch:

jobs:
  a11y-gate:
    if: github.event_name == 'workflow_dispatch' || github.event.deployment_status.state == 'success'
    runs-on: ubuntu-latest
    steps:
      - name: Run Junkyo Accessibility Gate (JIS X 8341-3)
        uses: junkyojp-stack/junkyo-action@v1
        with:
          url: ${{ github.event.deployment_status.target_url || 'https://example.com/' }}
          standard: jis2016        # jis2016 または wcag22
          fail-on: serious         # critical / serious / moderate / minor
```

### 主な入力オプション

| パラメータ | 必須 | デフォルト | 説明 |
| --- | :-: | --- | --- |
| `url` | ○ | — | 検査対象の公開 URL（ステージング／プレビュー／本番） |
| `standard` | — | `jis2016` | `jis2016`（JIS X 8341-3:2016）または `wcag22`（WCAG 2.2 A/AA） |
| `fail-on` | — | `serious` | CI を失敗（`exit 1`）させる最低重要度（`critical` / `serious` / `moderate` / `minor`） |
| `api-key` | — | `""` | Pro / Agency プランの API キー（`jk_live_...`）。未指定時は無料枠の即時スキャンを実行 |

---

## 3. 実務で「CI が厳しすぎて止まる」を防ぐ運用ルール

最初から `fail-on: minor` にしてしまうと、既存サイトの軽微なランドマーク警告などで開発が止まり、チームが CI を無効化してしまいがちです。導入時は次の 2 段階が現実的です。

1. **導入初週〜1 ヶ月目: `fail-on: serious` で致命的・重大違反だけ確実に止める**
   - コントラスト比 4.5:1 未満（1.4.3）、`img` の `alt` 欠落（1.1.1）、フォームの `label` 欠落（1.3.1 / 4.1.2）、空ボタン・空リンク（2.4.4）など、実ユーザーの利用を直接妨げるバグを確実にブロックします。
2. **安定後: 自社サイト（全公開ページ）を「0 違反」でテスト固定する（ドッグフーディング）**
   - 実際に Junkyo 本番（`https://junkyo.jp/`）では、`npm test` の中に `/sitemap.xml` 収録の全 14 ページを Headless Chromium + `axe-core` + WCAG 2.2 ルールで巡回するテストを組み込み、**全ページ違反 0（100/100）を通過しない限り本番デプロイできない設計**にしています。

---

## 4. 毎日 10:00 JST の本番定時監視＋異常時自動 Issue 起票の例

CMS 更新や外部ウィジェット変更によるデグレを拾うための、無料枠で回る `schedule` ワークフロー例です。

```yaml
name: Daily Production A11y Monitor

on:
  schedule:
    - cron: '0 1 * * *' # 毎日 10:00 JST
  workflow_dispatch:

permissions:
  issues: write

jobs:
  monitor:
    runs-on: ubuntu-latest
    steps:
      - name: Check production top page (WCAG 2.2 AA)
        id: scan
        uses: junkyojp-stack/junkyo-action@v1
        with:
          url: https://example.com/
          standard: wcag22
          fail-on: serious

      - name: Open incident issue on failure
        if: failure()
        uses: actions/github-script@v7
        with:
          script: |
            await github.rest.issues.create({
              owner: context.repo.owner,
              repo: context.repo.repo,
              title: `[A11y Incident] Production WCAG 2.2 check failed`,
              body: `定時監視で重大なアクセシビリティ違反が検出されました。\nRun: ${context.serverUrl}/${context.repo.owner}/${context.repo.repo}/actions/runs/${context.runId}`,
              labels: ['bug']
            });
```

---

## 5. 自動チェックの限界と、制作会社・QA チームでの組み合わせ方

CI ゲートは非常に強力ですが、**自動検査だけで JIS X 8341-3 / WCAG 2.2 の 100% 準拠を証明することはできません**。代替テキストの文脈妥当性やキーボード操作の論理順序などは、人間の目視・操作確認が不可欠です。

そのため、実務では次のように役割分担するのが最も効率的です。

- **GitHub Actions（CI）**: PR ごとに機械的エラー（コントラスト比・ラベル欠落・ターゲットサイズ等）を自動ブロック
- **一括スキャン＋目視台帳（Junkyo 等）**: リリースや年次点検時に 40〜500 ページを一括診断し、目視確認結果を統合して「JIS 附属書JB HTML」「VPAT 2.5」「制作会社ロゴ入りホワイトラベル報告書」を出力

まずは以下のリポジトリ・無料診断から試してみてください。

- **GitHub Action 本体（MIT OSS）**: https://github.com/junkyojp-stack/junkyo-action
- **JIS 38項目／WCAG 55項目 CSV チェックリスト（MIT OSS）**: https://github.com/junkyojp-stack/jis-x-8341-3-checklist
- **Junkyo（準拠）1ページ無料診断・継続監視（Pro 月額 ¥9,800 / Agency ¥29,800）**: https://junkyo.jp/
