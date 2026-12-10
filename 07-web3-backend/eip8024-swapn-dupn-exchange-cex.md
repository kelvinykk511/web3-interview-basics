# EIP-8024：向後兼容嘅 SWAPN、DUPN、EXCHANGE，對 CEX 合約錢包出金／上架 bytecode 審核

> 銜接：出金打去合約錢包見 [eth-withdrawal-to-contract-wallet.md](./eth-withdrawal-to-contract-wallet.md)；代幣合約怪癖見 [non-standard-erc20-token-listing.md](./non-standard-erc20-token-listing.md)；上架清單見 [token-listing-onchain-checklist.md](./token-listing-onchain-checklist.md)。今日講 Glamsterdam 三個新 EVM 指令：可以直接複製、交換**棧上深過 16 格**嘅資料。普通 ETH／ERC-20 出金 gas 唔變，重點係**合約 bytecode 點解讀**。

官方（以 2026-12-10 文件為準）：[EIP-8024](https://eips.ethereum.org/EIPS/eip-8024)、[EIP-7773 Hardfork Meta](https://eips.ethereum.org/EIPS/eip-7773)。**已列入 Glamsterdam Scheduled for Inclusion**。Sepolia 已於 **2026-10-06 13:53:36 UTC**（香港時間 21:53:36）激活；ethereum.org（2026-12-02）同 EF Blog（2026-12-01）：Hoodi **2026-12-15 19:12:24 UTC**（epoch 143,616；香港時間 **2026-12-16 03:12:24**）；主網未排期，ACDE 2026-12-03 擬定目標 **2027-01-26**，**未鎖定**。

規格要點：

- 三個新 opcode：`DUPN` `0xe6`、`SWAPN` `0xe7`、`EXCHANGE` `0xe8`。每條固定 **3 gas**，同現有 `DUP*`／`SWAP*` 一樣。
- 每條後面跟 **1 byte 即時運算元**（immediate）。執行時 `pc` 跳 2（opcode 本身加嗰 1 byte）。
- 語義（1-based）：
  - `DUPN n`：複製由頂計第 `n` 格到棧頂。`n` 範圍 **17–235**。
  - `SWAPN n`：棧頂同由頂計第 `n+1` 格交換。`n` 範圍 **17–235**。
  - `EXCHANGE n m`：由頂計第 `n+1` 格同第 `m+1` 格交換（兩格都唔一定係棧頂）。`1 ≤ n ≤ 14`，而且 `n < m ≤ 30 − n`，即最深到第 30 格。
- 舊嘅 `DUP1`–`DUP16`、`SWAP1`–`SWAP16` 冇改。
- 棧本身最深 1024 格，但以前只有頂 16 格可以直接 `DUP`／`SWAP`。深過 16 格，編譯器要搬去 memory 再搬返，代碼又長又貴。

## 點解叫「向後兼容」

EVM 有個性質：唔可以跳入一條指令嘅中間。所以 `PUSH*` 後面嗰幾 byte 嘅資料，喺 JUMPDEST 分析入面會被遮住，免得資料入面剛好有 `0x5b` 被當成合法跳轉目標。

如果新指令都係「opcode 後面跟一個可以係任何值嘅 byte」，又改 JUMPDEST 分析去遮住佢，舊合約就可能**多咗或者少咗**合法跳轉目標，行為改變。

8024 嘅做法：唔改 JUMPDEST 分析，改為**禁止即時運算元係某啲值**：

- `DUPN`／`SWAPN`：即時 byte 喺 `91–127`（`0x5b`–`0x7f`，即 `JUMPDEST` 同 `PUSH1`–`PUSH32`）→ 當成無效指令，**異常中止**。
- `EXCHANGE`：即時 byte 喺 `82–127`（`0x52`–`0x7f`）→ 異常中止。

所以舊 bytecode `e6 5b` 以前解讀係 `INVALID JUMPDEST`，之後解讀係 `INVALID_DUPN JUMPDEST`：`5b` 仍然係合法跳轉目標。保證係：**冇執行過未定義 opcode 嘅執行路徑，升級後效果一樣；同一段 bytecode 唔會多或者少 `JUMPDEST`**。

反過來：如果舊合約**真係執行**到 `0xe6`／`0xe7`／`0xe8`，而跟住嗰 byte 係合法運算元、棧又夠深，以前一定異常中止，之後就會成功做棧操作。呢類合約極少（本身就係「執行到就死」），但理論上存在。

## 人話（從你熟的 CEX）

交易所後台有啲「只讀」嘅分析工具：上架審核會反組譯代幣合約，睇有冇黑名單、有冇隱藏 mint、owner 可以唔可以改稅；風控會用 trace 睇一筆出金入到合約之後做咗咩。呢啲工具都要識**逐 byte 切開 bytecode**。

以前 `0xe6`、`0xe7`、`0xe8` 係未定義，切開好簡單：一個 byte 一條指令。而家佢哋後面**一定跟 1 個運算元 byte**。如果反組譯器唔識呢三個 opcode：

- 會把運算元 byte 當成下一條指令；
- 如果運算元剛好係 `0x5b` 以外嘅值，後面成段指令邊界都會錯位，反組譯出嚟嘅「邏輯」係假嘅；
- 審核結論（例如「冇 mint 函數」）就可能建基於錯位嘅反組譯。

另一邊，出金去合約錢包（Safe、智能帳戶）：如果嗰個合約係用新版編譯器編、入面用咗 `DUPN`，**未升級**嘅節點會當佢係無效指令，`eth_call` 模擬同 `eth_estimateGas` 會 revert 或者估錯。主網未升級之前，唔會有呢個問題；但測試網（Sepolia、Hoodi）先升級，內部測試環境要跟。

對 CEX 三個位：

1. **出金 gas 同確認**：呢條唔改普通轉帳嘅 intrinsic gas，唔改區塊 gas limit，唔改最終性。唔好因為「有新 opcode」去調出金 fee 或者確認數。
2. **反組譯／上架審核工具**：要更新到識 `0xe6`／`0xe7`／`0xe8` 同佢哋嘅 1 byte 運算元，包括「運算元喺禁用範圍＝無效」呢條規則。
3. **節點版本**：內部模擬、trace、estimateGas 用嘅節點，要同網絡升級同步；測試網先行。

## 面試短答

EIP-8024 列入 Glamsterdam（Sepolia 已激活，Hoodi 2026-12-15 19:12:24 UTC，主網未排期）。佢加三個 EVM 指令 `DUPN`、`SWAPN`、`EXCHANGE`（`0xe6`–`0xe8`），每條 3 gas，後面跟 1 byte 即時運算元，令編譯器可以直接存取棧上深過 16 格嘅位置（`DUPN` 最深第 235 格；`SWAPN` 交換嘅係第 `n+1` 格，最深第 236 格；`EXCHANGE` 最深第 30 格）。「向後兼容」係指唔改 JUMPDEST 分析：禁用運算元入面出現 `JUMPDEST` 同 `PUSH` 嘅 byte 值，令舊 bytecode 嘅合法跳轉目標唔會多亦唔會少。對 CEX，普通出金 gas 同確認唔變；要注意反組譯同審核工具要識新 opcode 加運算元，同埋模擬／estimateGas 用嘅節點要跟升級。

## 常見追問（連答案）

**Q1：呢三個指令會令出金 gas 變貴？**  
A：唔會。佢哋本身 3 gas，同舊 `DUP*`／`SWAP*` 一樣；普通 ETH、ERC-20 轉帳唔會用到佢哋。只有用新編譯器編出嚟、而且真係執行到深棧操作嘅合約先會有分別，而且通常係**慳** gas，因為唔使搬去 memory。

**Q2：「向後兼容」係咪即係舊合約行為一定一樣？**  
A：準確講係：冇執行過未定義 opcode 嘅路徑，效果一樣；`JUMPDEST` 唔會多亦唔會少。如果舊合約真係執行到 `0xe6`／`0xe7`／`0xe8`，而運算元合法、棧夠深，以前異常中止，之後會成功。呢種合約極少，但審核時唔好講成「絕對冇任何舊合約受影響」。

**Q3：點解運算元要禁用一段範圍？**  
A：為咗保住「唔可以跳入指令中間」。如果運算元可以係 `0x5b`，或者係 `PUSH1`–`PUSH32`（會遮住後面嘅 byte），JUMPDEST 分析就會受影響。禁用之後，`e6 5b` 呢類舊 bytecode 仍然係「無效指令 + JUMPDEST」，跳轉目標不變。

**Q4：反組譯器點樣處理？**  
A：見到 `0xe6`／`0xe7`／`0xe8` 要連後面 1 byte 一齊讀。運算元喺禁用範圍就標做 `INVALID_DUPN` 等，後面嗰 byte 照常當獨立指令。測試例子：`e680` 係 `[DUPN 17]`；`e75b` 係 `[INVALID_SWAPN, JUMPDEST]`；`e89d` 係 `[EXCHANGE 2 3]`。

**Q5：L2 會唔會一齊有？**  
A：唔一定。8024 係以太坊主網 Glamsterdam 嘅規則。各 L2 有自己嘅升級時間表，有啲 L2 嘅 VM 亦未必完全跟 L1。上架或者出金去某條 L2 嘅合約，要睇嗰條鏈自己嘅版本。

## 小練習（題目 + 參考答案）

**題目：** Glamsterdam 上主網後，上架審核同事反組譯一個新 ERC-20，報告寫「合約冇隱藏 mint」。另一位同事發現出金去某個新合約錢包，Sepolia 測試環境 `eth_estimateGas` 失敗，建議把主網出金 gas 預留加大 20%。問題喺邊？點改？

**參考答案：**

- **先查反組譯器版本：** 如果工具唔識 `0xe6`–`0xe8` 後面嘅 1 byte 運算元，指令邊界可能錯位，「冇隱藏 mint」嘅結論唔可靠。用支援 8024 嘅反組譯器重跑，再人手核對關鍵函數。
- **分清網絡：** Sepolia 已升級，主網未升級。Sepolia 失敗可能係測試節點版本或者合約本身問題，唔代表主網出金會失敗。
- **唔好一律加大 20%：** 8024 唔改普通轉帳 gas。用 `eth_estimateGas` 對實際目標合約估，再加合理 buffer；先查 estimate 失敗原因（目標合約 revert、節點版本、參數）。
- **節點：** 確認內部模擬、trace、estimateGas 節點嘅版本同網絡一致。
- **Playbook：** 審核工具版本清單加入「支援 Glamsterdam opcode」；測試網同主網結果分開記錄。
