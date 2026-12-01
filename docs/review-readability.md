# 読みやすさの部品 公開前レビュー（2026-12-01）

対象: 未コミットの変更（記事10本＋scripts/build.mjs の ::: 残りチェック）
確認方法: git diff、記事本文・まとめ・比較表・products との突き合わせ、`npm run build`、dist の HTML

## 全体の結果

| 確認項目 | 結果 |
|---|---|
| 文章の削除 | なし。全10本で、`:::` 行と `<!-- FLOW -->` を除いた本文は変更前と1文字も違わない（空白を除いて比較）。段落を分けただけの箇所あり |
| 商品データ | ASIN・価格・rating・spec・pros・cons・chart の変更なし。frontmatter は quickPicks・flow の追加だけ |
| build | `npm run build` で ⚠️ なし |
| 出力 HTML | dist/articles/*/index.html に `:::` の残りなし。囲み枠・折りたたみの中の表も `<table>` として正しく出力されている |
| 折りたたみの中身 | 計算式・係数・計算例だけ。結論・注意・価格の留保は外に出ている（lifepo4・2000wh・ups では、留保や結論の文を details の外に出して段落を分けてある） |
| 安全の注意 | 各記事の安全の節は :::warning で囲まれている（teiden・solar-denkidai は安全の節がないため対象外） |

**判定: 合格 6本、要修正 4本（ups・shachuhaku・denki-moufu・lifepo4）。** どれも frontmatter の数行を直せば済む。

---

## 記事ごとの判定

### 1. portable-power-station-osusume — 合格（推奨あり）
- quickPicks・flow の理由文は本文の「条件別の結論」「用途別のおすすめ容量」と一致。product の番号も正しい（1=1000 New V3、2=C1000 Gen 2、5=2000 New V2、6=500 New）。価格に頼る表現にはすべて「確認時点（セール中）」が付いている。
- 推奨（任意）: flow の `r_small` は見出しが「Jackery 500 New / 240 New」なのに、text が「定格500Wのため…使えません」。240 New は定格300W。→「500 Newは定格500Wのため」などに直すとよい。あわせて `product: [6, 7]` にする。
- 推奨（任意）: `r_c1000` の見出しは2機種なので `product: [2, 4]` にすると、BLUETTI のボタンも出る。

### 2. portable-power-1000wh-hikaku — 合格（推奨あり）
- flow の分岐（拡張→EcoFlow、毎日→Jackery、大きい家電→BLUETTI、それ以外→Anker）は、選び方の表・FAQ Q1・まとめと合っている。product の番号も正しい（1=Jackery、2=Anker、3=BLUETTI、4=EcoFlow）。
- 推奨: quickPicks の「防災用・予算優先」が Anker（約67円）だけになっていて、最安の BLUETTI（約62円）が出てこない。本文（FAQ Q1・まとめ）は2機種を並べている。→ reason の末尾に「（BLUETTI AORA 100 V2は約62円でさらに安い）」を足す（flow の `r_anker` と同じ扱いにする）。

### 3. portable-power-2000wh-hikaku — 合格
- flow の結論は「どれを選ぶか」の節・まとめと一致。product の番号も正しい（1=Jackery、2=Anker、3=Max Plus、5=Pro 3）。分電盤の注意と安全の節は :::warning で囲まれている。
- 推奨（任意）: `r_jackery` で DELTA 3 Max も候補に挙げているので、`product: [1, 4]` にしてもよい。

### 4. ups-portable-power-hikaku — 要修正
- **要修正①** flow `r_ups` の見出し「ポータブル電源ではなく、PC用UPSなど」は、医療機器を選んだ人にも出る。これでは医療機器に PC用UPS を勧めているように読めるが、本文は「メーカーと主治医に相談」としか書いていない（意味が変わっている）。
  → 直し方A: q1 を「サーバー・NAS・重要なデータを扱うPC？」と「医療機器？」の2問に分け、医療機器は見出し「ポータブル電源のUPS機能には頼らない」、text は「医療機器の停電対策は、必ず医療機器のメーカーと主治医に相談してください。」だけの結論にする。
  → 直し方B: 見出しを「ポータブル電源のUPS機能は向きません」に変え、text は今のままにする。
- **要修正②** flow `r_cheap` の text の「（Ankerは商品カード1番）」は、読者に見える内部向けのメモ。→ この括弧を消し、`product: [4, 1]` にする（2機種ぶんのボタンが出る）。
- その他は問題なし。quickPicks の番号（4=BLUETTI、2=1000 New V3、5=2000 New V2）と理由文は pros・本文と一致。

### 5. shachuhaku-portable-power-erabikata — 要修正（軽微）
- **要修正** flow `r_1000` の text の「（商品カード3番）」は内部向けのメモ。→ この括弧を消し、`product: [2, 3]` にする。
- それ以外は「スタイル別の結論」と一致。番号も正しい（1=500 New、2=1000 New V3、4=DELTA 3 Plus、5=240 New）。車内の温度・PSE・リコールは :::warning で囲まれている。

### 6. solar-panel-osusume-hatsudenryou — 合格
- flow（電源メーカー→2問目）の結論は「組み合わせ別の結論」と1対1で対応。product の番号6つもすべて正しい（1=SolarSaga 100W、2=EcoFlow 220W、3=EcoFlow 160W、4=PS100、5=SolarSaga 200W、6=PS200）。「1Wあたり最も低い」には「確認時点（セール期間中）」が付いている。変換アダプターと設置の注意は :::warning で囲まれている。

### 7. denki-moufu-portable-power-nanjikan — 要修正
- **要修正** quickPicks 2行目のラベル「二人・かけしき毛布」は「二人で、かけしき毛布を使う」と読める。本文の表では、二人・かけしき（強）・一晩には約1,100Whが必要で、1,024Whの 1000 New V3 では足りない。本文は「二人**や**かけしき毛布なら」（どちらか一方）と書いている。
  → 直し方: ラベルを「二人、またはかけしき毛布」にし、reason を「敷き毛布2枚（強）なら必要な容量は約640Whで、一晩使っても余裕が残る計算。充電・放電とも-10℃まで対応するとメーカーが案内している」にする（どちらも本文の表と pros にある値）。
- flow（q1「二人で使う、または大判のかけしき毛布を強で使う？」）は本文と同じ書き方なので、そのままでよい。番号も正しい（1=500 New、2=1000 New V3、4=240 New）。
- 参考（今回の変更ではない）: 240 New の cons「強で使うと4時間前後で切れる計算」は、本文の表（敷き・強 約6.4時間、かけしき・強 約3.7時間）と合わない。flow `r_240` は本文どおり「6時間あまり」なので、直すなら cons のほうを直す。

### 8. teiden-reizouko-nanjikan — 合格
- quickPicks の3行は pros・本文と一致。番号も正しい（1=1000 New V3、4=2000 New V2、3=DELTA 3 Plus）。「1Wh単価が約54円」には留保が付いている。flow はなし（計算型の記事なので妥当）。

### 9. lifepo4-sankeikei-chigai — 要修正
- **要修正** quickPicks 2行目の reason「公表どおり残容量70%まで使う前提なら、1kWhあたりのコストが4機種で最も低い」に価格の留保がない。本文は「確認時点（セール中）の価格では、公表値のまま比べると…」と書いている。
  → 直し方: 先頭に「確認時点（セール中）の価格では、」を足す。
- それ以外の番号（1=Anker、2=1000 New V3、4=500 New）と理由文は「リン酸鉄の主な候補」の節と一致。安全性の2か所は :::warning で囲まれている。

### 10. solar-panel-denkidai-motowotoreru — 合格
- quickPicks の3行は「防災用に選ぶならこの組み合わせ」の節と一致（「電源側のソーラー入力が200W以上か確認」も本文にある）。番号も正しい（3=PS100、1=EcoFlow 220W、4=1000 New V3）。冒頭の結論は :::point で外に見えている。

---

## 参考（直さなくても公開できる点）
- 箇条書きの中にある安全の一文（denki-moufu の屋内でのガス機器の換気、shachuhaku・denki-moufu のエンジン停止中の充電・アイドリング）は囲まれていない。本文の削除はなく、作業メモ（docs/readability-progress.md）にも理由が書いてあるので、今回は問題にしない。
- portable-power-1000wh-hikaku.md と portable-power-station-osusume.md は、作業中のファイルの改行が LF になっている（git が CRLF への変換を警告）。表示には影響しない。

---

## 修正内容（2026-12-01・編集担当）

### 要修正4本
- **ups**：flow `r_ups` の見出しを「ポータブル電源のUPS機能は向きません」に変更（直し方B。text は「PC用UPSのほうが向いている／医療機器はメーカーと主治医に相談」のまま）。`r_cheap` の「（Ankerは商品カード1番）」を削除し、`product: [4, 1]` に変更。
- **shachuhaku**：flow `r_1000` の「（商品カード3番）」を削除し、`product: [2, 3]` に変更。
- **denki-moufu**：quickPicks 2行目のラベルを「二人、またはかけしき毛布」に変更。reason は「敷き毛布2枚（強）なら必要な容量は約640Whで、一晩使っても余裕が残る計算。充電・放電とも-10℃まで対応するとメーカーが案内している」に変更（本文の表と pros の値）。
- **lifepo4**：quickPicks 2行目の reason の先頭に「確認時点（セール中）の価格では、」を追加。

### 任意の改善
- **osusume**：`r_small` の text を「500 Newは定格500Wのため…」にし、`product: [6, 7]` に変更。`r_c1000` を `product: [2, 4]` に変更。
- **1000wh**：quickPicks「防災用・予算優先」の reason の末尾に「（BLUETTI AORA 100 V2は約62円でさらに安い）」を追加。
- **2000wh**：`r_jackery` を `product: [1, 4]`（DELTA 3 Max）、`r_anker` を `product: [2, 3]`（DELTA 3 Max Plus）に変更。

### 既存の食い違い
- **denki-moufu**：240 New の cons「強で使うと4時間前後で切れる計算で、一晩はもたない」を、本文の表（256Wh・敷き・強 約32W → 256×0.8÷32＝約6.4時間）に合わせて「敷き毛布を強で使うと約6.4時間で切れる計算で、一晩（8時間）はもたない」に変更。

### 確認
- `npm run build`：⚠️ なし。
- dist/articles/*/index.html に `:::` の残りなし。
- ups の `r_cheap` の結論に BLUETTI と Anker の2機種ぶんのボタンが出ることを出力 HTML で確認。
- 残る点：denki-moufu の 240 New の pros「敷き毛布を弱めの設定で使うなら約10時間の計算」は、本文の表では約10.8時間（概数としては食い違わないため、今回は変えていない）。
