# Dogecoin：似 BTC 嘅 UTXO 鏈，但地址前綴唔同、冇 SegWit 地址

> 銜接：你已經識 [BTC UTXO 充值／出金](./btc-utxo-deposit-withdrawal.md)，昨日亦睇過 [Litecoin MWEB](./litecoin-mweb-hogex-pegout-cex.md)。Dogecoin 一樣係 UTXO 模型，入帳鍵一樣係 `txid:vout`。對 CEX 最實際嘅分別係：**地址前綴唔同**，同埋 **Dogecoin 冇啟用 SegWit**，所以冇 `doge1…` 呢類 bech32 地址。

來源（2026-12-19 讀取）：[Dogecoin Core v1.14.9 src/chainparams.cpp](https://github.com/dogecoin/dogecoin/blob/v1.14.9/src/chainparams.cpp)、[doc/bips.md](https://github.com/dogecoin/dogecoin/blob/master/doc/bips.md)、[Dogecoin Core releases](https://github.com/dogecoin/dogecoin/releases)、[Discussion #4015：SegWit activation on Dogecoin](https://github.com/dogecoin/dogecoin/discussions/4015)、[Issue #1760：native SegWit bech32 addresses](https://github.com/dogecoin/dogecoin/issues/1760)。鏈上數據用 Blockchair Dogecoin stats。

## 基本參數

- 目標出塊時間：chainparams 寫 `nPowTargetSpacing = 60`，即大約 **1 分鐘**一個塊。Blockchair 顯示過去 24 小時 1350 個塊，平均大約 64 秒。係統計，唔係保證。
- 今日（2026-12-19 09:49 HKT）Blockchair 顯示最佳高度 **6504377**。
- 金額單位：同 BTC 一樣，1 DOGE = 100,000,000 個最小單位。
- 最新正式版本仍然係 **v1.14.9**（2024-12-01 發布）。

## 地址格式

Dogecoin Core v1.14.9 主網 base58 版本字節：

- `PUBKEY_ADDRESS = 30`：P2PKH 地址，開頭係 **`D`**，例如交易所最常見嘅 DOGE 充值地址。
- `SCRIPT_ADDRESS = 22`：P2SH 地址，開頭係 **`9`** 或 **`A`**。

對比：BTC P2PKH 係 `1…`，P2SH 係 `3…`；Litecoin P2PKH 係 `L…`，P2SH 係 `M…` 或 `3…`。

**冇 bech32 地址**：

- Discussion #4015（2026-06-18）解釋點解 Dogecoin 冇好似 Bitcoin 咁啟用 SegWit：Dogecoin 用區塊頭 `nVersion` 嘅高位放 AuxPoW chain ID（`0x0062`），同 BIP9 versionbits 要求嘅訊號位衝突，所以礦工一直出 version 4 嘅塊，冇訊號。討論當時仍然係「點樣啟用」嘅方案討論，未有啟用決定。
- Issue #1760（2021 年）有人提議 native SegWit bech32 地址，例如 `doge1…`，但冇合併。
- 所以到今日，Dogecoin 主網用戶地址係 base58 嘅 `D…`、`9…`、`A…`。如果見到 `doge1…`，唔好當有效 Dogecoin 地址。

注意：P2SH 地址（`9…`／`A…`）係腳本地址，唔等於 SegWit 已經啟用。

## 合併挖礦（AuxPoW）

- doc/bips.md：AuxPoW 由 v1.8.0 起係有效嘅工作量證明。
- chainparams：主網高度 **371337** 之後只接受 AuxPoW 塊（`fAllowLegacyBlocks = false`）。
- 意思係礦工可以用同一份工作量同時挖 Litecoin 同 Dogecoin。對 CEX 嚟講，實際影響係：**Dogecoin 嘅安全性依賴合併挖礦嘅算力**，確認數政策唔好照抄 BTC 嘅數字，要按 DOGE 嘅風險同金額分開定。今日一個塊大約 1 分鐘，同樣嘅確認數等嘅時間比 BTC 短好多。

## 對 CEX 充提

1. **地址校驗要按 Dogecoin 嘅版本字節**，唔好用 BTC 或 LTC 嘅校驗器。`D…` 開頭唔代表一定有效，要驗 base58 checksum 同版本字節。
2. **提幣地址拒絕 `doge1…`、`bc1…`、`ltc1…`** 等 bech32 地址，並提示用戶用 `D…`／`9…`／`A…`。
3. **用戶錯鏈**：BTC 嘅 `1…`／`3…`、LTC 嘅 `L…`／`M…` 唔係 DOGE 地址格式，提幣前拒絕。反向亦一樣，唔好將 DOGE 地址當 BTC 地址處理。
4. **入帳鍵用 `txid:vout`**，同 BTC／LTC 一樣。
5. **確認數**：按確認數入帳，唔好 0 確認；確認數同 DOGE 出塊快、合併挖礦嘅風險一齊考慮。

## 人話（從你熟的 CEX）

Dogecoin 好似 BTC 嘅「簡化表兄弟」：一樣係一張張未花費嘅輸出（UTXO），但大約 1 分鐘一個塊，而且同 Litecoin 一齊挖礦。

地址方面，BTC 用 `1`／`3`／`bc1`，Dogecoin 用 `D`／`9`／`A`。Bitcoin 後來加咗 `bc1` 呢類 SegWit 地址，但 Dogecoin 到今日都未啟用 SegWit，所以冇 `doge1` 地址。交易所地址校驗如果直接抄 BTC 規則，就會出錯。

## 面試短答

Dogecoin 係 UTXO 鏈，目標大約 1 分鐘一個塊，由高度 371337 起只接受 AuxPoW 合併挖礦塊。主網地址係 base58：P2PKH 版本字節 30，即 `D…`；P2SH 版本字節 22，即 `9…` 或 `A…`。因為 AuxPoW 佔用區塊頭版本位，同 BIP9 訊號衝突，Dogecoin 未啟用 SegWit，所以冇 bech32 地址。CEX 要按 Dogecoin 版本字節校驗地址，拒絕 bech32 同其他鏈嘅地址，入帳鍵用 `txid:vout`，確認數按 DOGE 自己嘅風險定。

## 常見追問（連答案）

1. **點解 Dogecoin 冇 `doge1…` 地址？**
   答：`doge1…` 係 native SegWit 嘅 bech32 地址，要 SegWit 啟用先有意義。Dogecoin 嘅 AuxPoW chain ID 同 BIP9 訊號共用區塊頭版本位，冇好似 Bitcoin 咁啟用 SegWit，所以主網地址仍然係 base58。

2. **Dogecoin P2SH 地址開頭係 `9` 或 `A`，係咪即係 SegWit？**
   答：唔係。P2SH 只係「付款去一個腳本」嘅地址格式，Dogecoin 好早就支援。SegWit 係另一套共識規則，未啟用。

3. **合併挖礦對交易所確認數有咩影響？**
   答：Dogecoin 嘅工作量證明由合併挖礦礦工提供，安全性同獨立挖礦唔同。所以確認數唔好照抄 BTC，要按 DOGE 嘅算力情況、金額同交易所風險政策決定。另外 DOGE 大約 1 分鐘一塊，同樣確認數等嘅時間比 BTC 短。

4. **可以用 BTC 嘅地址校驗庫驗 DOGE 地址嗎？**
   答：要睇個庫係咪可以設定版本字節。如果寫死 BTC 版本字節，`D…` 地址會被當成無效，或者其他鏈地址可能誤判。應該用 Dogecoin 嘅版本字節 30 同 22，並驗 checksum。

## 小練習（題目後即刻有參考答案）

**練習 1**：用戶提 DOGE，填地址 `doge1qwowjaupmkyaynr5230387p67q5246sfsrp7tuy`。點處理？

參考答案：拒絕。Dogecoin 主網未啟用 SegWit，冇 bech32 地址，唔好嘗試解碼或者廣播。提示用戶改用 `D…`、`9…` 或 `A…` 地址。

**練習 2**：地址校驗服務沿用 BTC 規則，版本字節只接受 `1…` 同 `3…`。上 DOGE 會有咩問題？

參考答案：正常 `D…` DOGE 地址會被當成無效而拒絕提幣；如果規則太寬鬆，亦可能接受唔屬於 DOGE 嘅地址。應為 DOGE 設定版本字節 30（P2PKH）同 22（P2SH），並驗 checksum。

**練習 3**：DOGE 充值掃描器想照用 BTC 嘅「6 個確認」政策。有咩要諗？

參考答案：可以參考，但唔好直接照抄。DOGE 大約 1 分鐘一塊，6 個確認大約 6 分鐘，比 BTC 大約 1 小時短好多；而且 DOGE 靠合併挖礦。確認數應按 DOGE 風險同金額分開評估，大額可以用更多確認。
