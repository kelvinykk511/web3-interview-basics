# Sei：一個帳戶兩個地址（0x 同 sei1），SIP-03 之後 IBC 雙向關閉，對 CEX 充提

> 銜接：你已經識 [Cosmos memo／IBC denom 充值](./cosmos-memo-ibc-denom-deposit.md) 同 [Sonic](./sonic-cex-deposit.md)、[Berachain](./berachain-cex-deposit.md) 呢類獨立 EVM L1。Sei 特別之處係：佢本身係 Cosmos SDK 出身，每個帳戶同時有一個 EVM 地址（`0x…`）同一個 Cosmos 地址（`sei1…`）；2026 年 SIP-03 之後，佢轉向 EVM-only，IBC 雙向關閉。

官方（2026-12-18 讀取）：[Sei Docs 概覽（llms.txt）](https://docs.sei.io/llms.txt)、[Sei Network Accounts：Dual Address System](https://docs.sei.io/learn/accounts)、[SIP-03 Migration Guide](https://docs.sei.io/learn/sip-03-migration)、[Cosmos SDK（Deprecated）](https://docs.sei.io/cosmos-sdk)、[USDC on Sei](https://docs.sei.io/evm/usdc-on-sei)、[Pointer Contracts](https://docs.sei.io/learn/pointers)。穩定幣：[Circle USDC 合約表](https://developers.circle.com/stablecoins/usdc-contract-addresses)、[CCTP domains](https://developers.circle.com/cctp/concepts/supported-chains-and-domains)、[USDT0 deployments](https://docs.usdt0.to/technical-documentation/deployments)。

## 網絡參數

| | Mainnet | Testnet |
| --- | --- | --- |
| EVM Chain ID | **1329** | **1328** |
| Cosmos chain ID | pacific-1 | atlantic-2 |
| 原生幣／gas | **SEI**（18 位） | SEI |
| RPC | https://evm-rpc.sei-apis.com | https://evm-rpc-testnet.sei-apis.com |

- 2026-12-18 09:43 HKT 查公共 RPC：`eth_chainId` = `0x531`（1329）；最近 1000 個塊平均約 **0.48 秒**一個；`safe`、`finalized` 同 `latest` 同一個塊號。係抽樣，唔係官方保證。
- 官方寫 400ms finality，EVM 跟 Pectra（冇 blob 交易）。
- Giga testnet（chain ID 1330）係另一條臨時 EVM-only 測試鏈，唔係 Sei Testnet。
- 瀏覽器：Seiscan（seiscan.io）、Seistream（seistream.app）。舊 Seitrace（seitrace.com）2026 年 4 月退役，唔好再用佢嘅連結。

## 概念一：一個帳戶，兩個地址

官方 Accounts 頁：每個 Sei 帳戶有一條 secp256k1 公鑰，可以도출兩個地址：

- `0x…`：EVM 地址，用以太坊方法（keccak256）。
- `sei1…`：Cosmos bech32 地址，用 Cosmos 方法（SHA256 再 RIPEMD160）。

**兩個地址唔可以用編碼互換。** 由地址反推唔到公鑰，所以淨係睇 `0x…` 字串，計唔到對應嘅 `sei1…`。

### 關聯（association）之前 vs 之後

- **關聯之前**：兩個地址當**兩個獨立帳戶**，**餘額分開**。
- 如果 EVM 地址喺關聯前收到 Cosmos 幣，會由一個臨時 Cosmos 地址暫存，關聯之後先轉去關聯咗嘅地址。
- **關聯之後**：兩個地址顯示同一個餘額，查邊個格式都得。
- 關聯係一次性鏈上步驟，令鏈知道公鑰。官方列四種方法：廣播一筆交易（自動關聯，任何向外發出嘅 EVM 交易都會登記）、直接用私鑰、簽指定訊息、提交壓縮公鑰。全部經 `addr` precompile `0x0000000000000000000000000000000000001004` 或 EVM ante handler。舊 `sei_associate` JSON-RPC 已經冇。
- 查關聯：對 `0x…1004` 做 `eth_call`，`getSeiAddr(address)`（selector `0x0c3c20ed`）或 `getEvmAddr(string)`。**未關聯會 revert**，要當「未關聯」處理，唔好當節點壞。

### 對 CEX

1. **充值地址**：用 EVM `0x…` 格式派畀用戶，掃鏈用標準 EVM 方法（交易 `value`、ERC-20 `Transfer` log）。
2. **用戶用 `sei1…` 充值**：用戶可能將原生 SEI 轉去你充值地址對應嘅 `sei1…`。如果嗰個充值地址從未向外發過交易，可能未關聯，兩個格式餘額分開，淨係用 `eth_getBalance(0x…)` 可能睇唔到。對帳要以**實際可控制嘅餘額**為準，並喺內部流程決定點樣關聯（例如該地址之後發出交易就會自動關聯）。
3. **提幣地址**：用戶填 `sei1…` 時，唔好自己估對應 `0x…`。可以查 `getEvmAddr`；未關聯就 revert，呢時唔好亂提。建議提幣只接受 `0x…`，或者要求先驗證。
4. **coin type 陷阱**（官方 SIP-03 頁）：Sei 嘅 Cosmos 帳戶用 coin type **118**（`m/44'/118'/0'/0/0`），EVM 錢包用 coin type **60**。同一組助記詞導入 MetaMask 會得出另一個帳戶。交易所自己管理助記詞／硬體錢包時要記低用邊條路徑。

## 概念二：SIP-03 之後

官方：

- **IBC 雙向關閉**。Proposal #116、#120 將 `InboundEnabled` 設為 false；Proposal #121 喺 **2026-07-31** 將 `OutboundEnabled` 設為 false。
- 已經喺 Sei 嘅 IBC 資產，例如 **USDC.n（經 Noble 嘅 USDC）**、**USDT.kava**、ATOM、WBTC，**冇路贖回或橋返原鏈**。餘額仍然存在，可以喺 Sei 地址之間轉，亦可以喺 Sei DEX 換，但流動性有限。
- IBC precompile `0x0000000000000000000000000000000000001009` 唔再有效。
- Wormhole 橋接資產（USDCso、USDCet 等）唔係 IBC，但 Portal Bridge（legacy）已經唔再係離開 Sei 嘅路線。
- v6.8 主網高度 **245131382** 刪除 IBC 等 store；tokenfactory 移除；pointer 建立喺 v6.8.0 退役。Cosmos SDK／CosmWasm 轉向 EVM-only。

### 穩定幣

| 代幣 | 地址 | 來源 |
| --- | --- | --- |
| 原生 USDC（Circle） | `0xe15fC38F6D8c56aF07bbCBe3BAf5708A2Bf42392`，6 位 | Sei Docs、Circle 主網表都有 |
| USDT0 | `0x9151434b16b9763660705744891fA906F660EcC5` | USDT0 deployments，Chain ID 1329，LZ EID 30280 |
| USDC.n（已棄用） | 唔好當 USDC 上架 | 官方：USDC.n deprecated，冇路經 Noble 或 CCTP 贖回 |

- CCTP：**Sei domain 16**，Circle 表顯示 Sei 支援 CCTP。
- 2026-12-18 鏈上讀 `0xe15f…2392`：name 同 symbol 都係 `USDC`，decimals 6。
- 同日讀 USDT0 地址 `0x9151…EcC5` 嘅 `symbol()`／`name()` 冇返回可解碼字串，所以上架前要再核實合約本身，唔好只靠列表。

對 CEX：

1. USDC 充值只認 Circle 原生 USDC 合約。用戶如果存 USDC.n，唔好自動當 USDC 入帳。
2. 資金調度唔好設計「經 IBC 由 Sei 出去」嘅路線。跨鏈用 CCTP 或其他仍然運作嘅橋，並以目標鏈實收為準。
3. 如果用戶或舊系統仲持有 USDC.n，官方講只可以喺 Sei 上換，唔可以贖回。

## 人話（從你熟的 CEX）

Sei 好似一個帳戶有兩個「用戶名」：一個 `0x…`，一個 `sei1…`。未做關聯之前，兩個用戶名似兩個戶口，錢分開；關聯之後先係同一個戶口。兩個名唔可以互相換算，因為都係由公鑰算出嚟，但由名推唔返公鑰。

另外，Sei 以前可以用 IBC 同其他 Cosmos 鏈搬幣。2026-07-31 之後 IBC 出入都關咗，留喺 Sei 嘅 USDC.n 等 IBC 幣出唔返去，亦唔可以當 Circle USDC。

## 面試短答

Sei 係平行化 EVM L1，主網 EVM chainId **1329**（Cosmos pacific-1），測試網 **1328**，gas 係 SEI，官方寫約 400ms finality。每個帳戶有 `0x…` 同 `sei1…` 兩個地址，由同一公鑰用唔同 hash 導出，**唔可以互相編碼轉換**。關聯之前兩個地址係獨立帳戶、餘額分開；關聯之後共用餘額。關聯經 `addr` precompile `0x…1004`，查 `getSeiAddr`／`getEvmAddr`，未關聯會 revert。SIP-03 之後 IBC 雙向關閉（出方向 2026-07-31，Proposal #121），USDC.n、USDT.kava 等冇路贖回。Circle 原生 USDC 係 `0xe15f…2392`，CCTP domain 16。

## 常見追問（連答案）

1. **可唔可以由用戶嘅 `0x` 地址計出 `sei1` 地址？**
   答：唔可以。兩個地址都由公鑰導出，但地址本身冇公鑰。只有關聯之後，先可以用 `addr` precompile 查到對應關係；未關聯查詢會 revert。

2. **用戶話佢轉咗 SEI 去我哋充值地址嘅 `sei1` 格式，但 `eth_getBalance` 係 0，點處理？**
   答：先查該充值地址有冇關聯（`getSeiAddr` 是否 revert）。未關聯時兩個格式餘額分開，而且 EVM 地址關聯前收到嘅 Cosmos 幣可能暫存在臨時 Cosmos 地址。要按鏈上實際狀態核實，唔好直接話用戶冇轉，亦唔好未核實就入帳。

3. **USDC.n 同 USDC 有咩分別？**
   答：USDC.n 係經 Noble 用 IBC 到 Sei 嘅憑證資產，官方已列為 deprecated；IBC 出方向關閉後冇路贖回。USDC 係 Circle 原生發行，合約 `0xe15fC38F6D8c56aF07bbCBe3BAf5708A2Bf42392`。上架同入帳按合約地址。

4. **Sei 充值要唔要等以太坊 finalized？**
   答：唔使。Sei 係獨立 L1，唔係以太坊 L2。確認睇 Sei 自己嘅最終狀態，同時確認節點冇落後、receipt 成功、合約地址正確，並做對帳。

## 小練習（題目後即刻有參考答案）

**練習 1**：提幣審核收到一個 `sei1…` 地址。後端應該點做？

參考答案：唔好自行換算成 `0x…`。如果產品容許 `sei1…`，用 `addr` precompile 嘅 `getEvmAddr` 查；revert 即係未關聯，就拒絕或要求用戶提供 `0x…` 並驗證。最簡單係提幣只接受 `0x…`。

**練習 2**：充值掃描器只掃 ERC-20 `Transfer`，見到一個 symbol 係 USDC 嘅轉帳入充值地址。要點確認先入帳？

參考答案：睇 log 嘅合約地址係咪 `0xe15fC38F6D8c56aF07bbCBe3BAf5708A2Bf42392`，唔好靠 symbol。確認 receipt 成功、`to` 係我哋充值地址、金額同 decimals（6），並達到內部確認要求。如果係 USDC.n 或其他合約，唔好當 USDC 入帳。

**練習 3**：資金調度同事提議將 Sei 上嘅 USDC 經 IBC 轉去 Noble。得唔得？

參考答案：唔得。官方寫 IBC 雙向關閉，冇資產可以經 IBC 橋入或橋出 Sei。要用仍然運作嘅路線，例如 CCTP（Sei domain 16），並以目標鏈實收確認到帳。
