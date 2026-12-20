# Kaia：EVM 相容 L1，但有「代付 gas」交易，eth_* 介面會收埋 feePayer

> 銜接：你已經識 EVM 鏈嘅充值掃描（交易、receipt、`Transfer` log），昨日亦睇過 [Celo 用 USDT 付 gas](./celo-fee-abstraction-usdt-gas-cex.md)。Kaia 係 Klaytn 同 Finschia 合併而成嘅 EVM 相容 L1，chainId 沿用 Klaytn 嘅 **8217**，gas 代幣係 **KAIA**。對 CEX 最實際嘅分別係：Kaia 有自己一套交易類型，包括 **fee delegation（代付 gas）**，一筆交易可以有 sender 同 feePayer 兩個角色；而用 Ethereum 格式嘅 `eth_*` RPC 睇，呢啲交易會顯示成普通 type `0x0`。

來源（2026-12-20 讀取）：[Kaia Docs：Transactions](https://docs.kaia.io/learn/transactions/)、[Fee Delegation](https://docs.kaia.io/learn/transactions/fee-delegation/)、[Kaia Overview](https://docs.kaia.io/learn/)、[Kaia Hard Fork History](https://docs.kaia.io/misc/kaia-history/)、[Kaia v3.0.1 Release Notice](https://blog.kaia.io/kaia-v3-0-1-release-notice-mainnet/)、[Kaia：Tether 合作頁](https://www.kaia.io/partners/tether)。鏈上數據用 Kaia 公共 RPC `https://public-en.node.kaia.io`。

## 基本參數

- chainId：**8217**（`0x2019`），今日 RPC `eth_chainId` 回傳 `0x2019`。
- 出塊：官方寫目標 **1 秒**一個塊。今日抽樣最近 300 個塊，時間跨度 299 秒，平均約 1.0 秒。
- 共識：優化版 Istanbul BFT，官方寫可以做到即時最終性（immediate finality），塊要委員會超過三分之二簽名。
- 今日高度：約 **235525155**（09:49 HKT）。
- 原生 USDT：Kaia 官方合作頁寫 2025 年 5 月同 Tether 推出 Kaia 原生 USD₮，地址 `0xd077a400968890eacc75cdc901f0356c943e4fdb`。

## Kaia 交易類型

Kaia 除咗支援 Ethereum 格式交易，仲有自己嘅交易類型，例如：

- `TxTypeLegacyTransaction`（typeInt 0）
- `TxTypeValueTransferMemo`（typeInt 16）
- `TxTypeSmartContractExecution`（typeInt 48）
- `TxTypeFeeDelegatedSmartContractExecution`（typeInt 49，即 `0x31`）
- `TxTypeEthereumDynamicFee`（typeInt 30722，即 `0x7802`）

官方說明：Kaia 交易會**明確寫低 sender（`from`）**，因為 Kaia 將 key pair 同地址分開（decoupling）。

## Fee delegation（代付 gas）

- 官方：第三方可以代用戶付交易手續費，需要**兩個簽名**，一個係 sender，一個係 feePayer。
- 以 `TxTypeFeeDelegatedValueTransfer`（`0x09`）為例，官方列出嘅效果：
  1. **feePayer 嘅餘額**減少交易手續費。
  2. **sender 嘅 nonce** 加一。
  3. `value` KAIA 由 sender 轉去收款人。
- 呢個類型只接受 `to` 係 EOA；轉 KAIA 去合約要用 `TxTypeFeeDelegatedSmartContractExecution`。

## 抽樣（2026-12-20 早上，高度 235524877–235525176，300 個塊）

- 248 筆交易，137 個塊冇交易。
- 類型分佈：
  - `TxTypeFeeDelegatedSmartContractExecution`：142
  - `TxTypeEthereumDynamicFee`：38
  - `TxTypeLegacyTransaction`：30
  - `TxTypeValueTransferMemo`：22
  - `TxTypeSmartContractExecution`：16
- 即係呢段抽樣入面，**代付 gas 交易佔多數**。只係抽樣，唔代表長期比例。

例子：交易 `0x475e757578ba4390437ddc1ca6aeec431a7c6a1f5d3516a189e0eb19a064bcd0`

- `klay_getTransactionReceipt`：type `TxTypeFeeDelegatedSmartContractExecution`，`from` = `0xb181…a156`，`feePayer` = `0xa054…616e`，status 成功。
- 同一筆用 `eth_getTransactionByHash` 同 `eth_getTransactionReceipt`：type 顯示 **`0x0`**，冇 `feePayer` 欄位。
- receipt logs 入面有 USDT 合約 `0xd077…4fdb` 嘅 `Transfer`（topic0 `0xddf252ad…`）。即係代付 gas 交易一樣可以帶正常嘅代幣轉帳。

## 即將升級：Permissionless hardfork

- 官方：主網 **block 237081600**，預計 **2027-01-07 10:52（UTC+9）**，即香港時間 2027-01-07 09:52。
- 內容係驗證者生命週期：驗證者經 AddressBookV2 合約加入、暫停、恢復、離開；VRank 評分；取消 Proxy Node（PN）角色。
- v3.0.1 係唔向下相容嘅硬分叉，所有主網節點要喺目標塊之前升級。
- 公告冇講地址格式或代幣合約改變。CEX 主要係確保自己節點升級，避免分叉後跟唔到鏈。

## 對 CEX 充提

1. **唔好用 tx type 過濾交易**：`eth_*` 會將 Kaia 原生類型顯示成 `0x0`，而 `klay_*` 先顯示真正類型同 `feePayer`。代幣充值應該以 receipt 嘅 `Transfer` log 為準，原生 KAIA 充值以交易 `to` 同 `value`、以及內部轉帳為準。
2. **唔好將 `feePayer` 當成充值來源或用戶**：充值來源係 `from`（sender）。
3. **KAIA 對帳要計 feePayer**：如果交易所自己做 feePayer，熱錢包 KAIA 會因為代付 gas 而減少，但嗰筆交易嘅 `from` 唔係交易所。對帳時要用 `klay_*` receipt 嘅 `feePayer`。
4. **nonce**：代付交易消耗嘅係 sender 嘅 nonce，唔係 feePayer 嘅 nonce。
5. **最終性**：官方講即時最終性，但 CEX 仍然要按自己風險政策定確認規則，並監控鏈有冇停。
6. **節點升級**：2027-01-07 前將 Kaia 節點升級到 v3.0.1 或以上。

## 人話（從你熟的 CEX）

喺 Ethereum，邊個發交易，邊個就用自己 ETH 付 gas。Kaia 多咗一個選擇：可以由另一個地址（feePayer）幫手俾 gas，好似公司幫員工報銷車費，搭車嘅係員工，俾錢嘅係公司。

問題係，如果你用 Ethereum 格式嘅 RPC 去睇 Kaia，呢筆「公司報銷」交易會睇落好似普通交易，報銷嗰個人嘅名會唔見咗。做充值未必錯，但做 KAIA 對帳就會計唔到。

## 面試短答

Kaia 係 Klaytn 同 Finschia 合併嘅 EVM 相容 L1，chainId 8217，gas 係 KAIA，大約 1 秒一個塊，用 Istanbul BFT，官方講即時最終性。Kaia 有自己嘅交易類型，包括 fee delegation：sender 簽名交易，feePayer 另外簽名付 gas，手續費由 feePayer 扣，nonce 由 sender 加一。用 `eth_*` RPC 查詢時，呢類交易會顯示成 type `0x0`，亦冇 `feePayer`；要用 `klay_*` 先睇到真正類型同 feePayer。CEX 代幣充值應以 `Transfer` log 為準，唔好按 tx type 過濾；KAIA 對帳要計 feePayer 付出嘅 gas；充值來源用 `from`，唔用 `feePayer`。

## 常見追問（連答案）

1. **Fee delegation 同昨日 Celo 用 USDT 付 gas 有咩分別？**
   答：Celo 係同一個人用另一種代幣（例如 USDT）付 gas。Kaia fee delegation 係由**另一個地址** feePayer 用 KAIA 付 gas，要兩個簽名。

2. **用 `eth_getTransactionReceipt` 掃描，會唔會漏咗代付 gas 交易入面嘅 USDT 充值？**
   答：如果掃描器係睇 receipt 入面嘅 `Transfer` log，唔會漏，因為例子入面 logs 仍然有 USDT `Transfer`。但如果掃描器按 tx type 過濾，或者以為 `eth_*` 顯示嘅 `0x0` 就係全部資料，就可能處理錯，尤其係 KAIA 手續費對帳。

3. **代付 gas 交易，邊個嘅 nonce 會加？**
   答：sender 嘅 nonce 加一。手續費就由 feePayer 嘅 KAIA 餘額扣。

4. **交易所熱錢包如果做 feePayer，對帳點做？**
   答：要將熱錢包作為 feePayer 付出嘅 gas 計入 KAIA 支出。因為 `eth_*` receipt 冇 `feePayer`，要用 `klay_getTransactionReceipt` 睇 `feePayer`，或者用餘額差額對帳。

5. **Permissionless hardfork 會唔會改充值地址？**
   答：官方公告講嘅係驗證者生命週期、VRank 同取消 Proxy Node，冇講地址或代幣合約改變。CEX 要做嘅係喺 block 237081600 之前升級節點到 v3.0.1 或以上。

## 小練習（題目後即刻有參考答案）

**練習 1**：充值掃描器用 `eth_getBlockByNumber` 攞交易，只處理 type `0x0` 同 `0x2`。喺 Kaia 有咩風險？

參考答案：抽樣見到 `eth_*` 會將 Kaia 代付 gas 交易顯示成 `0x0`，所以未必直接漏；但呢個做法依賴 `eth_*` 嘅顯示方式，而且會失去真正類型同 feePayer 資料。應該唔好靠 tx type 決定係咪處理，代幣充值以 receipt `Transfer` log 為準，原生 KAIA 以 `to`／`value` 同內部轉帳為準。

**練習 2**：每日 KAIA 對帳發現熱錢包餘額少過預期，但搵唔到熱錢包發出嘅交易。可能係咩原因？

參考答案：熱錢包可能做咗 feePayer，代其他 sender 付 gas。呢啲交易嘅 `from` 唔係熱錢包，所以按 `from` 搵會搵唔到。用 `klay_getTransactionReceipt` 睇 `feePayer`，將代付 gas 計入支出。

**練習 3**：一筆代付 gas 交易將 USDT 轉入用戶充值地址，`from` 係用戶錢包，`feePayer` 係某個代付服務。充值應該記喺邊個用戶？

參考答案：按充值地址判斷屬於邊個用戶，因為充值地址係交易所分配畀用戶嘅。來源記錄用 `from`，唔好用 `feePayer`；`feePayer` 只係付 gas 嘅人，唔代表資金來源。
