# Zcash：透明同屏蔽地址，TEX 地址，同 NU8 之後 zs1 提幣可能失敗

> 銜接：你已經識 BTC 呢類 UTXO 鏈嘅充值（`txid:vout`、確認數），之前亦睇過 [Bitcoin Cash 地址格式](./bitcoin-cash-cashaddr-legacy-address-cex.md)。Zcash 都係 UTXO 思路，但多咗**屏蔽（shielded）**交易：用零知識證明驗證交易，唔公開發送方、收款方同金額。對 CEX 最實際嘅係：交易所通常要知道錢由邊度嚟，所以偏好透明來源；而 2026-12-17 嘅 NU8 升級令 Sapling 屏蔽池只可以出、唔可以入，提幣去 `zs1` 地址可能失敗。

來源（2026-12-21 讀取）：[ZIP 320：TEX 地址](https://zips.z.cash/zip-0320)、[ZIP 316：Unified Addresses](https://zips.z.cash/zip-0316)、[ZIP 273：Post-Quantum Transparent Protocol](https://zips.z.cash/zip-0273)、[ZecHub：TEX 地址](https://zechub.wiki/using-zcash/transparent-exchange-addresses)、[ZecHub：網絡升級](https://zechub.wiki/start-here/network-upgrades)、[Zcash 地址格式一覽](https://zeczcash.com/tools/address-checker)、[ZEC Guide：NU7](https://zec.guide/nu7-upgrade)、[ZEC Guide：Bonsai](https://zec.guide/zcash-bonsai)、[NU8：需唔需要搬 ZEC](https://zcashupdates.com/guide-nu8.html)。鏈上統計用 [Blockchair Zcash stats](https://api.blockchair.com/zcash/stats)。

## 基本參數

- 出塊：NU7 喺 2026-11-06、block 3,543,405 啟用，目標出塊由 75 秒改做 **25 秒**。
- 今日 Blockchair：高度約 **3698621**，過去 24 小時 **3470** 個塊，即平均約 **24.9 秒**一個塊（約 09:57 HKT）。
- NU8 喺 2026-12-17、block **3,685,000** 啟用。
- 節點：zcashd 已停止支援；NU8 之後要 Zebra **8.0.0** 或以上。

## 地址種類

| 前綴 | 種類 | 編碼 |
| --- | --- | --- |
| `t1` | 透明 P2PKH | Base58Check |
| `t3` | 透明 P2SH | Base58Check |
| `zs1` | Sapling 屏蔽地址 | Bech32 |
| `u1` | Unified Address，一條字串包幾個 receiver | Bech32m |
| `tex1` | TEX，只接受透明來源 | Bech32m |

- 透明地址好似 BTC：發送方、收款方、金額全部公開。
- 屏蔽地址：發送方、收款方、金額加密，冇 viewing key 就睇唔到。
- Unified Address（ZIP 316）：將幾個 receiver 包埋一齊，發送方錢包揀佢支援嘅 receiver。
- Bonsai：NU8 新增、可選嘅透明收款方式，用抗量子嘅 hash 簽名。舊 `t1`／`t3` 照用。ZIP 273 寫明呢個 ZIP 只定義 Unified Address 入面嘅 PQ receiver，冇定義單個 PQ 目的地嘅獨立地址編碼。Bonsai 仍然係透明，金額同轉帳公開。

## TEX 地址（ZIP 320）

- 背景：ZIP 320 寫，2023 年 11 月 Binance 通知 Zcash 社群，如果冇辦法拒絕來自屏蔽地址嘅充值並退返畀存款人，ZEC 有機會被下架。
- TEX 係透明 P2PKH 地址嘅 Bech32m 重新編碼。主網前綴 `tex`，長度 42 個字元；測試網前綴 `textest`。
- 規則：發送去 TEX 地址嘅錢包**必須**只用透明 UTXO 嚟建立交易。
- 呢個限制**唔係共識規則**。ZIP 320 寫，如果發送方唔遵守，就要自己承擔資金損失風險。即係鏈本身唔會阻止一筆由屏蔽資金付出嘅交易。
- ZecHub：喺佢嘅託管交易所列表入面，Binance 係發 TEX 充值地址嘅交易所；Coinbase 喺 2024 年 10 月宣布用戶可以提去 TEX 地址。

## NU8 之後 Sapling 只出唔入

- ZecHub：NU8 部署 ZIP 219，Sapling 唔再接受新資金，已經喺入面嘅幣仍然可以花。
- zcashupdates（2026-12-20 檢查）：NU8 之後，`zs` 開頭地址只可以由另一個 Sapling 餘額付款，提幣去 `zs` 地址可能失敗；建議用戶改用 `u1` Unified Address。

## 對 CEX 充提

1. **充值地址**：如果交易所要知道充值來源，應該發透明地址或者 TEX 地址，唔好發包含屏蔽 receiver 嘅地址，否則可能收到睇唔到來源嘅屏蔽付款。
2. **TEX 唔係鏈上強制**：收到錢之後仍然要檢查交易係咪真係透明來源，唔好假設 TEX 一定令來源可見。
3. **提幣地址校驗**：分開處理 `t1`、`t3`、`zs1`、`u1`、`tex1`，各自驗 checksum。
4. **`zs1` 提幣**：NU8 之後提去 `zs1` 可能失敗。提幣前檢查地址前綴，提示用戶改用 `u1`，避免交易失敗同人手處理。
5. **屏蔽充值**：如果系統冇 viewing key，就掃描唔到屏蔽收款。唔支援就要喺充值頁講清楚。
6. **確認數**：而家約 25 秒一個塊，舊資料寫 75 秒。確認數要按時間目標換算，唔好照抄舊設定，亦要按 Zcash 算力風險另外定。
7. **節點升級**：NU8 之後節點要 Zebra 8.0.0 或以上，舊節點會停喺升級前。

## 人話（從你熟的 CEX）

透明 Zcash 好似 BTC，帳簿公開。屏蔽 Zcash 好似將轉帳放入密封信封，外面睇唔到邊個畀邊個、畀幾多。

交易所做合規同退款時，想知道錢由邊個地址嚟。TEX 地址就好似喺櫃枱貼張紙：「只收透明信封」。但張紙係叫錢包自律，鏈唔會幫你檢查。

## 面試短答

Zcash 有透明池同屏蔽池。透明地址 `t1`／`t3` 好似 BTC，公開可見；屏蔽付款唔公開發送方、收款方同金額；`u1` Unified Address 可以包幾個 receiver；`tex1` 係 ZIP 320 定義嘅透明地址重新編碼，叫支援嘅錢包只用透明資金付款，方便交易所識別來源同退款，但唔係共識強制。NU7 之後約 25 秒一個塊。NU8 之後 Sapling 只出唔入，提幣去 `zs1` 可能失敗。CEX 要按地址種類校驗，偏好透明來源，並處理 `zs1` 提幣。

## 常見追問（連答案）

1. **TEX 地址係咪保證充值一定來自透明地址？**
   答：唔係鏈上保證。ZIP 320 寫限制唔係共識規則，唔守規則嘅發送方自己承擔損失風險。交易所仍然要檢查實際交易。

2. **用戶提 ZEC 去 `u1` 地址，交易所要做咩？**
   答：先驗 Unified Address 格式同 checksum。付款時由錢包按 receiver 規則處理；交易所要確認自己嘅出幣系統支援 Unified Address。

3. **點解 NU8 之後提去 `zs1` 會有問題？**
   答：ZIP 219 令 Sapling 唔再接受新資金。由透明熱錢包或者其他池付款去 `zs1`，即係將新資金放入 Sapling，所以可能失敗。

4. **Bonsai 會唔會令透明地址唔再公開？**
   答：唔會。Bonsai 係透明地址嘅抗量子簽名，金額同轉帳仍然公開。

## 小練習（題目後即刻有參考答案）

**練習 1**：用戶申請提 ZEC，填一個 `zs1...` 地址。點處理？

參考答案：先驗格式同 checksum。NU8 之後 Sapling 只出唔入，提去 `zs1` 可能失敗。應該提示用戶提供 `u1` Unified Address 或透明地址；如果交易所政策唔支援 `zs1` 提幣，就拒絕並說明原因。

**練習 2**：交易所想確保 ZEC 充值來源睇得到，應該畀用戶邊種充值地址？

參考答案：透明地址或 TEX 地址。TEX 會叫支援嘅錢包只用透明資金付款。但 TEX 唔係共識強制，入帳時仍要檢查來源係咪透明。

**練習 3**：舊設定按 75 秒一個塊計確認數。NU7 之後要點調整思路？

參考答案：而家目標約 25 秒一個塊，同樣確認數代表嘅時間大約縮短到三分之一。應該按想等幾耐、鏈嘅算力同金額風險重新定確認數，唔好直接沿用舊數字。
