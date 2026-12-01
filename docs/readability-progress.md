# 読みやすさの部品 追加作業の進み具合（2026-12-01 開始）

試作: sites/desk-lab/src/content/articles/standing-desk-comparison.md
方針: 新しい事実は足さない／文章は削らず囲む・折りたたむ／updated: 2026-12-01／1本ごとに npm run build

| # | 記事 | 状態 | quickPicks | flow | メモ |
|---|---|---|---|---|---|
| 1 | portable-power-station-osusume | 完了・build OK | 3行 | あり（3問） | warning: PSE・リコール／details: 計算式 |
| 2 | portable-power-1000wh-hikaku | 完了・build OK | 3行 | あり（3問） | warning: 安全面の節全体／details: 計算式／point: 定格出力・使用頻度 |
| 3 | portable-power-2000wh-hikaku | 完了・build OK | 3行 | あり（3問） | warning: 分電盤・安全面の節／details: 計算式・計算例2か所／check: 防災チェックリスト／note: 選定条件 |
| 4 | ups-portable-power-hikaku | 完了・build OK | 3行 | あり（3問・最初にPC用UPS/医療機器の分岐） | warning: 医療機器・安全面の節／details: 計算式・計算例／check: 冷蔵庫の確認表 |
| 5 | shachuhaku-portable-power-erabikata | 完了・build OK | 3行 | あり（2問） | warning: 車内温度・PSE・リコール／details: 係数0.9・計算式／保証の段落を分割 |
| 6 | solar-panel-osusume-hatsudenryou | 完了・build OK | 3行（電源メーカー別） | あり（電源メーカー→2問目） | warning: 変換アダプター・設置と安全／check: 電源側の3点／details: 係数0.7・公表値照合 |
| 7 | denki-moufu-portable-power-nanjikan | 完了・build OK | 3行 | あり（2問・必要な容量の節の末尾） | warning: 冬の車内・毛布の使い方（たたむ・低温やけど）／details: 効率0.8・効率比較／check: 停電チェックリスト |
| 8 | teiden-reizouko-nanjikan | 完了・build OK | 3行 | なし（計算型の入門記事。容量は計算で決まり、商品の分岐が主題でない） | details: 変換効率・計算例・効率比較／check: 停電対策チェックリスト／point: 定格消費電力 |
| 9 | lifepo4-sankeikei-chigai | 完了・build OK | 3行 | なし（電池の種類の解説記事。選び方は使い方→電池の表で完結） | warning: 安全性の節2か所／details: 計算式・計算例／note: 一般論・換算の目安 |
| 10 | solar-panel-denkidai-motowotoreru | 完了・build OK | 3行 | なし（計算型。結論は「元は取りにくい」で商品の分岐が主題でない） | point: 冒頭の結論・使い切れるか／details: 等価日照時間の求め方 |

## 全10本 完了（2026-12-01）
- 最終 `npm run build`：⚠️ なし。出力HTMLに `:::` の残りなし。
- 追加修正：lifepo4 の :::point が段落の途中から始まっていたのを直した／lifepo4 末尾の注記（5文）を2段落に分けた。
- 未対応・要判断：
  - つまずき・FAQ・買わなくてよいケースの箇条の中にある安全の一文（denki-moufu のガス機器の換気、shachuhaku のエンジン停止中の充電など）は箇条のまま残した。
  - teiden-reizouko と solar-panel-denkidai には安全の節自体がない（:::warning なし）。
  - 価格はブラックフライデー中の値。セール終了後に価格を見直すときは、quickPicks・flow の「1Wh単価が最も低い」などの理由文も合わせて確認すること。
| 追補 | レビュー指摘の修正（ups・shachuhaku・denki-moufu・lifepo4＋任意3本＋240 New の cons） | 完了・build OK | | | docs/review-readability.md の末尾を参照 |
