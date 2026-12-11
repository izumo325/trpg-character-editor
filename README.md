# TRPG Character Editor

クトゥルフ神話TRPG第6版・第7版向けの無料の非公式ファン制作ツールです。サイト版 v0.3.4 は TRPG Terminal v0.3.4 の TC1 転送形式に対応します。探索者作成とセッションへの持ち込みを補助します。プレイには対応する版のルールを参照してください。

## 使い方

1. サイトをブラウザーで開き、使用ルールの版を選びます。能力値は一括ロール、個別ロール、手入力のいずれでも設定できます。
2. 必要に応じて「初期値を計算」を押し、技能配分を行います。初期値の計算は空欄を埋めます。年齢補正は手動です。
3. 「JSONを保存」で控えを作ります。「JSONを開く」で読み戻すか、「複製」で別の探索者IDを発行できます。
4. 「VRChat転送」でコードを生成し、VRChatの「キャラクターシート → データ入出力 → 確認」で内容を確認します。「新規登録」または「上書き」で反映します。長い場合は分割コードを発行し、パートごとに確認します。
5. VRChatから戻す場合は端末の「出力」で転送コードを表示し、サイトの「コードを読み込む」に入力します。VRChat実機での長文貼り付け・外部コピーは端末と入力環境に依存します。

## 保存とプライバシー

入力、JSONファイルの読み書き、転送コードの生成はブラウザー内で処理します。編集内容はJSONで控えを作れます。ホスティング時のアクセス情報はGitHubのプライバシー方針に従います。 [GitHub General Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)

## ファイル

- `index.html` に画面、CSS、JavaScript、版別の技能情報が含まれます。
- `.nojekyll` はGitHub Pagesの静的配信用です。
- `.gitignore` は公開対象4ファイル以外の追加を防ぎます。

## 権利表記

権利表記はサイト本体のフッターに掲載しています。既存の技能ID、技能の短い名称、初期値、計算処理を自作の画面で使用しています。公式商品の著作権・商標は各権利者に帰属します。 [Chaosium Fan Material Policy](https://www.chaosium.com/fan-material-policy/) [KADOKAWAの二次創作ガイドライン](https://product.kadokawa.co.jp/cthulhu/guideline.html) [アークライトの二次創作活動ガイドライン](https://www.arclight.co.jp/trpg-rights/secondary-creation-guidelines/)
