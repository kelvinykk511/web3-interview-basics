# Avalanche C-Chain Helicon：Continuous Execution 令「已接受」唔等於「已執行」，對 CEX 充值掃鏈

> 銜接：你已經識 [EVM 兼容鏈接入差異](./evm-compatible-chain-integration-differences.md) 同 [RPC 與最終性](../03-ethereum/rpc-and-finality.md)。以太坊上，一個塊被接受時已經執行完，`latest` 就係最新執行完嘅狀態。Avalanche C-Chain 喺 **Helicon 升級（主網 2026-09-22 15:00 UTC，即香港 2026-09-22 23:00）** 之後唔再係咁：共識接受同執行分開。

官方（2026-12-17 讀取）：[Helicon Upgrade](https://docs.avax.network/docs/primary-network/helicon-upgrade)、[Continuous Execution](https://docs.avax.network/docs/nodes/architecture/execution/continuous-execution)、[AvalancheGo C-Chain RPC](https://docs.avax.network/docs/rpcs)、[ACP-194](https://github.com/avalanche-foundation/ACPs/blob/main/ACPs/194-continuous-execution/README.md)、[Primary Network](https://docs.avax.network/docs/primary-network)。

## 網絡參數

| | Mainnet C-Chain | Fuji C-Chain |
| --- | --- | --- |
| Chain ID | **43114** | **43113** |
| 原生幣／gas | **AVAX** | AVAX |
| RPC | https://api.avax.network/ext/bc/C/rpc | https://api.avax-test.network/ext/bc/C/rpc |

Helicon 之後 C-Chain 行 Continuous Execution VM；Helicon 之前由 Coreth 執行。Continuous Execution 只喺 C-Chain 行，Subnet-EVM 嘅 Avalanche L1 仍然同步執行。

## 人話（從你熟的 CEX）

好似撮合引擎先確認「呢批單已排序、已接受」，但清算入帳由另一條流水線稍後做。單已經唔會被撤銷，但你而家去查餘額，可能仲未反映呢批單。

Continuous Execution（ACP-194）將 C-Chain 塊分成幾個階段：

1. **Proposed**：出塊者組塊。
2. **Validated**：驗證者只做輕量檢查，例如發送者餘額夠唔夠付最壞情況手續費，**唔執行交易**。所以「可以付款」唔代表交易唔會 revert 或 out of gas。
3. **Accepted**：共識接受，排入執行隊列。
4. **Executed**：執行流水線執行，產生 receipt 同狀態。
5. **Settled**：之後某個塊將執行結果（state root、receipts root）記錄落鏈。ACP-194 參數：執行到結算嘅固定延遲 **τ = 5 秒**。

Snowman 共識接受即最終，所以 ACP-194 寫明 `safe` 同 `finalized` 冇分別，而且 `latest` 冇 reorg 風險。重點唔係會唔會回滾，而係**你查到嘅係邊個階段**。

## RPC 行為變咗（官方 C-Chain RPC 頁）

- `latest`：最後**已執行**嘅塊。
- `pending`：最後已執行嘅塊；如果節點設定 `api-resolve-pending-to-last-executed` 係 `false`，`pending` 係最後**已接受**嘅塊，`eth_getBalance`、`eth_call` 等狀態讀取會拒絕佢。
- `safe` 同 `finalized`：最後**已結算**嘅塊，即執行結果已被記錄喺某個已接受塊入面嘅最新塊。
- 狀態同 receipt 讀取會等已接受嘅塊執行完；但 **`eth_getLogs` 同 log filter 唔會等**：對未執行嘅塊，佢哋回傳冇 log，或者（查詢冇 address／topic 過濾時）報錯。
- Avalanche 專用訂閱 **`newAcceptedTransactions`**：交易**被接受時**推送，**早過執行**。
- 區塊頭意思改咗：
  - `stateRoot` 係呢個塊所結算嘅最後一個塊執行後嘅 state root；如果冇結算任何塊，就等於父塊嘅 `stateRoot`。
  - `receiptsRoot` 同 `logsBloom` 覆蓋嘅係佢所結算嘅塊嘅 receipts。
  - `gasUsed` 係佢啲交易 gas limit 之和；`baseFeePerGas` 係執行時 base fee 嘅上限。
  - receipts 入面嘅 `gasUsed` 同 `effectiveGasPrice` 係執行結果。
- ACP-194 規定 `eth_getBlockReceipts` 仍然回傳**該塊自己交易**嘅 receipts，唔係該塊結算嘅 receipts。

## 手續費：gas charged

ACP-194 引入 gas charged：**`g_C = max(g_U, g_L / λ)`**，C-Chain **λ = 2**，`g_L / λ` 向上取整。即係如果 gas limit 超過實際用量兩倍，收費會按 gas limit 一半計，防止預留大量 gas 而唔付代價。ACP 寫明之後 gas 會計用 gas charged 而唔係 gas used，例如 base fee 嘅 excess 用 gas charged 更新。

對 CEX 出金：唔好為咗「保險」將 gas limit 開到好大；超過實際用量兩倍就可能多付。對帳時以實際餘額變動核對手續費。

另外 Helicon 包含 ACP-283：C-Chain 最低 gas price 改為動態，由按權益加權嘅驗證者偏好決定。出金 fee 估算唔好寫死最低價。

## 對 CEX 掃鏈嘅影響

1. **唔好用 `newAcceptedTransactions` 入帳。** 佢喺執行前推送，嗰陣未有 receipt，亦未知道交易會唔會 revert。只可以當「快將有交易」嘅提示。
2. **`eth_getLogs` 回傳空，唔等於冇充值。** 如果查詢範圍去到未執行嘅塊，可能回傳空。游標應該只推進到已執行嘅高度，例如 `latest`，並對同一範圍補掃。
3. **入帳以 receipt 為準。** 攞到 receipt、`status = 1`、`to`／log 對得上充值地址，先入帳。Avalanche 接受即最終，唔使再等以太坊式確認數；但要確保讀到嘅係執行結果。
4. **`finalized` 比 `latest` 落後。** 喺 C-Chain，`finalized` 係已結算，唔係「比 latest 更安全嘅另一種最終」。如果系統一律等 `finalized`，會多等結算延遲，但唔代表 `latest` 會回滾。用邊個要寫清楚原因。
5. **唔好用區塊頭嘅 `stateRoot`／`receiptsRoot` 對該塊本身。** 佢哋描述嘅係被結算嘅較早塊。自己砌校驗或者對帳邏輯時，唔可以用以太坊「塊頭對應本塊」嘅假設。
6. **節點版本**：主網節點要 AvalancheGo v1.15.0 或以上，舊版本跟唔到 Helicon 之後嘅主網。

## 面試短答

Avalanche C-Chain 喺 2026-09-22 嘅 Helicon 升級啟用 Continuous Execution（ACP-194），共識接受同執行分開：塊先被接受並排入隊列，之後先執行，再由之後嘅塊結算執行結果，結算延遲參數係 5 秒。RPC 上 `latest` 係最後已執行塊，`safe`／`finalized` 係最後已結算塊；Snowman 接受即最終，所以重點係執行進度而唔係 reorg。`eth_getLogs` 唔會等塊執行，未執行嘅塊可能回傳冇 log；`newAcceptedTransactions` 喺執行前推送。CEX 應該用已執行高度做游標、以 receipt 成功作為入帳依據，唔好用接受事件直接入帳，亦唔好用區塊頭嘅 stateRoot 對應該塊本身。手續費方面，gas charged 係 `max(gasUsed, gasLimit/2)`，gas limit 開太大可能多付。

## 常見追問（連答案）

**Q1：C-Chain 會唔會 reorg？**
A：ACP-194 寫明 Snowman 最終性令 `safe` 同 `finalized` 冇分別，`latest` 亦冇 reorg 風險。Helicon 之後要處理嘅係「已接受但未執行」同「已執行但未結算」嘅時間差。

**Q2：交易已被接受，係咪一定成功？**
A：唔係。接受前只做輕量檢查，確保交易付得起費用，唔保證唔會 revert 或 out of gas。要睇執行後嘅 receipt `status`。

**Q3：`eth_getLogs` 回傳空，點判斷係真係冇定係未執行？**
A：比較查詢範圍同 `latest`（最後已執行塊）。如果範圍超出 `latest`，空結果唔可信；將游標限制喺 `latest` 以內，之後再補掃。冇過濾條件嘅查詢對未執行塊可能直接報錯。

**Q4：等 `finalized` 入帳係咪更安全？**
A：喺 C-Chain，`finalized` 係已結算。接受已經係最終，所以等結算主要係多等一段時間，唔係防止回滾。無論用 `latest` 定 `finalized`，都要以 receipt 成功為前提。

**Q5：區塊頭 `gasUsed` 可以攞嚟計網絡繁忙程度嗎？**
A：Helicon 之後區塊頭 `gasUsed` 係交易 gas limit 之和，唔係實際用量。要睇實際用量應該用 receipts。

**Q6：出金 gas limit 開大啲有冇問題？**
A：有成本。gas charged 係 `max(gasUsed, gasLimit/2)`，gas limit 超過實際用量兩倍就會按一半 gas limit 收費。用 `eth_estimateGas` 加合理 buffer，唔好亂加大。

## 小練習（題目 + 參考答案）

**題目：** C-Chain 充值掃描器咁做：訂閱 `newAcceptedTransactions`，一收到就查 `eth_getLogs`，範圍由上次游標到最新已接受塊；如果冇 log 就將游標推到最新已接受塊。另外對帳程式用區塊頭 `stateRoot` 對比自己計嘅該塊餘額。Helicon 之後出現：部分 USDC 充值漏咗，對帳又成日報 stateRoot 唔一致。點解釋、點改？

**參考答案：**

- `newAcceptedTransactions` 喺執行前推送，唔可以做入帳依據。
- 查詢去到已接受但未執行嘅塊時，`eth_getLogs` 唔會等執行，可能回傳冇 log；掃描器再將游標推過去，嗰段之後唔會再掃，就漏咗充值。
- 改法：游標只推進到 `latest`（最後已執行塊）；對最近範圍保留補掃；入帳要有 receipt 且 `status = 1`，log 屬於白名單合約、`to` 係充值地址；冪等用 `(chainId, txHash, logIndex)`。
- 對帳：Helicon 之後區塊頭 `stateRoot` 係該塊所結算嘅較早塊執行後嘅狀態，唔係本塊。唔好直接同本塊餘額比較；改用指定已執行塊高嘅 `eth_getBalance` 做對帳，並記錄所用塊高。
- 漏咗嘅歷史範圍要回掃補入，靠冪等防止重複入帳。
