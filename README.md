# ゲームROOM405 ポータル

Litehost 1プロジェクト（fast-sun-69）に全ゲームをまとめた構成。

- `index.html` — ポータル（ゲーム一覧＋検索）。ゲーム定義はファイル内の `GAMES` 配列。
- `perfect-words.html` — 405-01 パーフェクトワーズ（元: ~/workspace/perfect-words-browser/perfect-words.html、表示名と戻るリンクのみ変更）
- `dice-town.html` — 405-99 星屑タウン（試作）（元: ~/workspace/dice-town-game/index.html、戻るリンクのみ追加）
- `block-territory.html` — 405-02 カラーブロック陣取り（元: ~/workspace/block-territory-game/index.html、戻るリンクのみ追加）
- `the-mind.html` — 405-03 ザ・マインド（元: ~/workspace/the-mind-game/index.html、そのままコピー）
- `scout.html` — 405-04 SCOUT（スカウト）（元: ~/workspace/scout-game/index.html、そのままコピー。ポーカー卓風の深紅フェルト）
- `jump-coop.html` — 405-90 みんなでジャンプ大作戦（検証中）（外部AI作成。90番台は検証用。GitHub Pages版のみ、Litehost版には含めない）
- `spire-coop.html` — 405-05 星屑の塔のぼり（外部AI作成。2026-12-29に検証を外して405-91から405-05へ昇格。GitHub Pages版のみ）

## ゲーム追加手順
1. ゲームHTMLをこのフォルダに置く（戻るリンク `<a href="index.html">← ゲームROOM405</a>` を付ける）。
2. `index.html` の `GAMES` 配列に番号・名前・ファイル名・人数・説明・キーワードを1件追加。
3. Litehostプロジェクト 5d09b781-437a-44ea-93bf-8657a12b356b を update_project_files で全ファイル更新。

注意: 各ゲームの元ソースを更新したら、こちらのコピーにも反映して再公開すること。

## 公開時の圧縮について
Litehost CLIは引数128KB上限があるため、3ゲーム合計をそのまま渡せない。
`make-publish.py` が各ゲームHTMLをgzip+base85符号化した自己展開ラッパーに変換し、
ポータルと合わせて約131KB以内に収めて `/tmp/publish405/args.json` を生成する。
公開はそのJSONを update_project_files の --arguments-json に渡す。
星屑タウンのポータル用コピーは容量対策で画像を縮小・再圧縮済み。
2026-12-27に `make-publish.py` へCSS最小化＋JS最小化（terser、`test/node_modules` に導入。トップレベル名は保持）を追加し、公開JSONは約127KBまで下がった。最小化版でもザ・マインド通しテスト43/43と全ページ読み込み確認済み。

## 共通ロビー（2026-12-27追加）
- ポータルで名前＋部屋コードを1回入力してロビーに入る（MQTTトピック room405/v1/<room>-k7x3q9w2z8/、部屋主が正の状態を配信）。
- 部屋主がゲームを選ぶと全員が `ゲーム.html?room=コード&name=名前&host=1/0&lobby=1&go=nonce` へ自動遷移し、各ゲームが自動で部屋作成/参加する。
- 各ゲームの「← ロビーに戻る」で `index.html?lobby=コード&name=名前&host=1/0` に戻り、ロビーへ自動再参加する。
- 自動参加スニペットは各ゲームの元ソースとポータル用コピーの両方に入っている。元ソースを更新したらコピーにも反映すること。
- 通しテスト: `test/lobby-test.mjs`（実ブラウザ2人、3ゲーム全て）、スクリーンショット: `test/screenshot.mjs`。
- 公開サイズ対策でポータル自体もgzip自己展開ラッパー化し、星屑タウンの画像はさらに圧縮済み（合計JSON約126KB）。

## 2026-12-27 SCOUT追加時の圧縮強化
- update_project_files は部分更新ではなく全体置換（ダミープロジェクトで確認済み）。全ファイルを1回の引数（128KB上限）に収める必要がある。
- `make-publish.py` を強化: 全script結合＋terserトップレベルmangle（inline onclick参照名は予約）、パーフェクトワーズの単語/アイコンデータ圧縮、星屑タウン画像の半分サイズ化（公開時のみ）、base92符号化。公開JSON約131KB弱。
- 注意: 属性引用符の除去はHTML属性名に限定すること（JSの文字列代入を壊すため）。

## 番号ルール（2026-12-28）
- 01〜: 完成度順の通常ゲーム。90番台: 検証用（405-90 ジャンプ大作戦・検証中）。星屑の塔のぼりは2026-12-29に405-05へ昇格。405-99: 星屑タウン試作。

## 素材クレジット（星屑の塔のぼり No.405-05）
- キャラクター・モンスター: LuizMelo（itch.io）Wizard Pack / Evil Wizard / Evil Wizard 2 / Evil Wizard 3 / Hero Knight / Huntress / Huntress 2 / Martial Hero 3 / Fantasy Warrior / Medieval King Pack 2 / Monsters Creatures Fantasy — CC0 1.0（商用利用・再配布可、クレジット任意）
- 戦闘背景: ansimuz（Forest / SunnyLand / Gothicvania / Mountain at Dusk / Warped Caves）、PWL（Seamless cave）— OpenGameArt経由 CC0 1.0
- 魔法・斬撃エフェクト: ぴぽや倉庫 https://pipoya.net/ 無料素材（商用利用可、クレジット任意。素材データ自体の販売・有料再配布は不可のため、本リポジトリではゲームに組み込んだ形でのみ使用）
- 採用しなかった素材: CraftPix・みんちりえ・BDragon1727（itch.io）・Rド/シアンのゆりかご は、素材ファイル自体の再配布禁止または規約未確認のため、公開リポジトリに置けないと判断して不採用。
