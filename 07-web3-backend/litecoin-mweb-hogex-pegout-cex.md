# Litecoin MWEB：隱私擴展塊同 HogEx，peg-out 充值可能唔喺普通交易入面

> 銜接：你已經識 [BTC UTXO 充值／出金](./btc-utxo-deposit-withdrawal.md)。Litecoin 都係 UTXO 模型，地址格式似 BTC，但多咗 **MWEB**（MimbleWimble Extension Block）。對 CEX 最實際嘅問題係：由 MWEB 出返透明鏈嘅付款（peg-out），會出現喺每個塊**最後一筆**叫 **HogEx** 嘅交易，而唔係用戶自己廣播嗰筆交易。

來源（2026-12-18 讀取）：[Litecoin：MWEB 介紹](https://litecoin.com/learning-center/litecoin-and-mweb-what-it-is-and-how-to-use-it)、[doc/mweb/consensus.md](https://github.com/litecoin-project/litecoin/blob/master/doc/mweb/consensus.md)、[doc/mweb/mining-changes.md](https://github.com/litecoin-project/litecoin/blob/master/doc/mweb/mining-changes.md)、[doc/mweb/serialization.md](https://github.com/litecoin-project/litecoin/blob/master/doc/mweb/serialization.md)、[src/chainparams.cpp](https://github.com/litecoin-project/litecoin/blob/master/src/chainparams.cpp)、[Litecoin Core releases](https://github.com/litecoin-project/litecoin/releases)。鏈上抽樣用 litecoinspace.org API。

## 基本參數

- 主網地址：chainparams 寫 base58 版本 48、5、50，即 `L…`、`3…`、`M…`；bech32 前綴 `ltc`（`ltc1…`）；MWEB 地址前綴 `ltcmweb`（`ltcmweb1…`）。
- 官方介紹寫 Litecoin 大約每 **2.5 分鐘**一個塊。2026-12-18 09:43 HKT 抽樣最近 144 個塊，平均約 **152 秒**。係抽樣。
- 當日 tip 高度 **3231766**。

## MWEB 係咩

官方介紹：MWEB 係可選嘅隱私層，係一條平行嘅私密擴展塊，由同一批礦工保護。入去叫 **peg-in**，出返透明主鏈叫 **peg-out**。MWEB 入面用 stealth address，金額唔公開。以 soft fork 啟用，舊客戶端仍然兼容。

consensus 文件：

- **Peg-in**：每個 peg-in kernel 要對應透明鏈上一個 peg-in 輸出，witness version **9**，witness program 係 kernel ID。
- **Peg-out**：kernel 可以帶 peg-out，包含金額同一個 `scriptPubKey`。礦工要喺該塊嘅 **HogEx** 交易入面，為每個 peg-out 放入金額同 script 完全相同嘅輸出。
- HogEx 係 MWEB 整合交易。

mining 文件：HogEx 係塊入面**最後一筆**交易。佢承諾 MWEB 數據，將 peg-in 嘅幣移去 HogAddr（存放所有 MWEB 幣嘅地址），並將 peg-out 嘅幣送到 peg-out 指定地址。礦池唔可以改動或移除 HogEx。

serialization 文件：交易 flag `0x08` 表示帶 MWEB 數據；HogEx 編碼係 MWEB flag 之下 `mweb_tx_present == 0x00`。

## 鏈上抽樣（2026-12-18）

睇 tip 附近幾個塊嘅最後一筆交易：

- 每個塊最後一筆都有一個大額輸出，地址係 `ltc1g…`，瀏覽器標類型 `unknown`，script 以 `5820` 開頭。金額大約 482,263 LTC（以 litoshi 顯示 48226275112385）。呢個符合「HogAddr 存放 MWEB 幣」嘅描述，但瀏覽器冇直接寫 HogEx 字樣，所以當係觀察，唔係官方標籤。
- 高度 **3231764** 最後一筆 tx `173419ad97bcb0b7cf8ca3cb20acc8012e9dde996a96836604a46ba7f0ef4e8a`，除咗 `ltc1g…` 輸出，仲有 4 個普通 `ltc1q…` P2WPKH 輸出（例如 2.40630014 LTC、3.60945020 LTC）。呢啲就係 peg-out 送到透明地址嘅樣式。
- 高度 3231762、3231758 最後一筆亦有額外 `ltc1q…` 輸出。

## 對 CEX 充值掃描

1. **唔好跳過每個塊最後一筆交易。** 如果掃描器假設「最後一筆係特殊交易」或者只處理用戶廣播嘅交易，就會漏咗 peg-out 充值。
2. **HogEx 唔係 coinbase。** 抽樣見到佢嘅 input 唔係 coinbase（`is_coinbase` false），而且會花費之前交易嘅輸出。用「coinbase 就跳過」過濾唔會誤殺佢，但亦唔好用「最後一筆」當過濾條件。
3. **入帳唯一鍵仍然用 `txid:vout`。** peg-out 輸出係 HogEx 嘅其中一個 vout，同一筆 HogEx 可以有幾個 peg-out 去唔同地址。
4. **MWEB 地址 `ltcmweb1…` 唔好當普通充值地址派出。** MWEB 入面金額唔公開，要有 MWEB 錢包掃描能力先睇到收款。交易所如果唔支援 MWEB，提幣地址校驗應拒絕 `ltcmweb1…`，並向用戶講清楚。
5. **確認數**：同 BTC 一樣，按確認數同 reorg 風險決定入帳，唔好 0 確認入帳。

## 節點升級（交易所要留意）

- **v0.21.5.6**（2026-08-02 發布）：主網高度 **3,154,440** 起，拒絕「kernel 標記 pegout 但 pegout 列表為空」嘅 MWEB 塊。soft fork。
- **v0.21.5.8**（2026-09-12 發布）：主網高度 **3,172,640** 起，拒絕「kernel 標記 extra data 但 extra-data 為空」嘅 MWEB 塊。soft fork。發布說明寫明特別建議交易所升級；並包含只派畀礦池嘅 v0.21.5.7 修正。
- 兩個高度都已經低過今日 tip 3231766，即係已經生效。節點應保持喺 v0.21.5.8 或之後。

## 人話（從你熟的 CEX）

Litecoin 好似 BTC，但有一個「後巷」叫 MWEB。人喺後巷入面轉帳，外面睇唔到金額。有人由後巷出返大街，付款唔係由佢自己嗰筆交易直接寫出去，而係由礦工喺該塊最後一筆 HogEx 交易度，幫佢放入對應輸出。

所以交易所掃大街（透明鏈）時，要連每個塊最後一筆都睇，否則用戶由 MWEB peg-out 入嚟嘅充值會漏。

## 面試短答

Litecoin 係 UTXO 鏈，約 2.5 分鐘一塊。MWEB 係可選隱私擴展塊，進入叫 peg-in，離開叫 peg-out。peg-in 對應透明鏈上 witness version 9 嘅輸出；peg-out 由該塊最後一筆 **HogEx** 交易建立相同金額同 script 嘅透明輸出。CEX 掃鏈要檢查 HogEx 嘅輸出，入帳鍵用 `txid:vout`。MWEB 地址前綴 `ltcmweb1`，唔支援就唔好接受。節點要升級到包含 2026 年 MWEB soft fork 規則嘅版本（v0.21.5.8）。

## 常見追問（連答案）

1. **點解 peg-out 唔會喺用戶自己嘅交易出現？**
   答：MWEB 入面嘅交易唔係透明交易格式，金額都係保密。共識要求礦工喺 HogEx 為每個 peg-out 放入對應透明輸出，所以收款出現喺 HogEx。

2. **HogEx 入面第一個大額 `ltc1g…` 輸出係咪充值？**
   答：唔係當充值。佢係 MWEB 幣嘅存放輸出（HogAddr 樣式），唔係用戶付款。只對我哋充值地址嘅輸出入帳。

3. **用 txid 做冪等鍵得唔得？**
   答：唔得。一筆 HogEx 可以有多個 peg-out，亦可能有其他輸出。用 `txid:vout`。

4. **交易所節點唔升級會點？**
   答：soft fork 下，舊節點可能接受新節點會拒絕嘅塊，造成節點之間對鏈嘅看法唔一致。交易所應跟發布說明升級，避免用落後節點入帳。

## 小練習（題目後即刻有參考答案）

**練習 1**：掃描器為咗避開特殊交易，跳過每個 Litecoin 塊最後一筆。有咩風險？

參考答案：最後一筆係 HogEx。peg-out 充值嘅輸出喺 HogEx 入面，跳過就會漏單。應該逐個輸出檢查係咪我哋嘅充值地址，只係唔好將 HogAddr 嗰個輸出當充值。

**練習 2**：用戶提幣地址係 `ltcmweb1…`，交易所冇 MWEB 支援。點做？

參考答案：拒絕並提示用戶改用透明地址（例如 `ltc1…`、`L…`、`M…`）。唔好當普通地址廣播，因為冇 MWEB 能力就無法正確處理。

**練習 3**：同一筆 HogEx 有兩個 peg-out 去同一個用戶充值地址。點入帳？

參考答案：兩個輸出係兩個 vout，分別用 `txid:vout` 記錄，金額各自入帳，唔好因為 txid 相同就當重複而丟棄其中一個。
