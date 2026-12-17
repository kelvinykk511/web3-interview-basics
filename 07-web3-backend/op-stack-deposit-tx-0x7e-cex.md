# OP Stack 存款交易（deposited transaction，type `0x7E`）：L1 橋入 L2 嘅 ETH 點樣入 CEX 帳

> 銜接：你已經識 [原生 ETH 同 ERC-20 充值分別](./native-eth-vs-erc20-deposit.md)：原生 ETH 冇 `Transfer` log，要睇 tx `value` 同 internal call。今日補一個 OP Stack L2（OP Mainnet、Base、Ink、Unichain、Soneium、World Chain 等）先有嘅情況：用戶**由以太坊 L1 經官方橋**存 ETH 入 L2，喺 L2 出現嘅唔係一筆普通轉帳，而係一種特殊交易。Base Denim 筆記提過每個塊 `tx[0]` 係 L1 資訊 deposit，今日講清楚呢類交易本身。

官方規格：[OP Stack Specs — Deposits](https://specs.optimism.io/protocol/deposits.html)（2026-12-17 讀取）。

## 人話（從你熟的 CEX）

好似用戶由另一個系統「內部劃轉」入嚟：嗰筆入帳唔係用戶喺你系統簽嘅單，而係上游系統通知之後，由系統代為寫入。所以佢冇用戶簽名、唔使喺呢邊再俾手續費，而且格式同普通單唔同。

OP Stack 就係咁：用戶喺 L1 向 OptimismPortal（存款合約）存 ETH，L1 發出 `TransactionDeposited` 事件；L2 嘅推導程序根據呢個事件，喺 L2 生成一筆 **deposited transaction**，交易類型前綴係 **`0x7E`**。

如果你嘅掃鏈器係照以太坊寫，預設只識 type 0／1／2／3／4，見到 `0x7E` 可能：

1. 解析失敗，成個塊跳過或者報錯；
2. 見到簽名 `v`／`r`／`s` 係 0，當佢係壞交易過濾走；
3. 只掃「用戶自己簽嘅普通交易」，漏咗橋入金。

結果：用戶喺 L2 瀏覽器見到 ETH 到咗充值地址，交易所冇入帳。

## 呢類交易有咩唔同（規格重點）

| 項目 | 普通交易 | 存款交易 `0x7E` |
| --- | --- | --- |
| 來源 | 用戶簽名廣播 | 由 L1 區塊推導，協議強制包含 |
| 簽名 | 有 | **冇**；API 為咗兼容會回傳全 0 嘅 `v`／`r`／`s`，`from` 直接寫喺交易入面 |
| nonce | 有 | 交易本身冇 nonce，用 `sourceHash` 唯一識別；API 回傳嘅 `nonce` 係 receipt 嘅 `depositNonce` |
| L2 手續費 | 要俾 | **唔使喺 L2 俾**，gas 已喺 L1 買 |
| 金額欄位 | `value` | 多一個 **`mint`**：喺 L2 鑄造幾多 ETH |

其他重點：

1. **每個 L2 塊第一筆交易一定係 L1 attributes deposit**（系統交易）：`from` 係 `0xdeaddeaddeaddeaddeaddeaddeaddeaddead0001`，`to` 係 L1 attributes 預部署合約 `0x4200000000000000000000000000000000000015`，`mint = 0`、`value = 0`。佢唔係用戶充值。Base Denim 之後，`tx[1]` 仲有 BaseTime 系統交易。
2. **用戶存款交易只會出現喺一個 L2 epoch 嘅第一個塊**（規格原文：only present in the first block of a L2 epoch）。
3. **`mint` 一定會鑄造，就算執行失敗都保留。** 規格：執行前先無條件將 `mint` 加到 `from` 嘅餘額；如果之後執行失敗，狀態回滾到「鑄造之後」，`mint` 留喺 `from`，唔會去到 `to`。
4. **合約發起嘅存款會變地址（address aliasing）。** 如果 L1 上發起存款嘅係合約，L2 見到嘅 `from` 會加上 `0x1111000000000000000000000000000000001111`（uint160 溢位）。EOA 就唔變。原因係防止 L1 合約同 L2 上同地址但唔同代碼嘅合約混淆。
5. **執行失敗都會上鏈。** 存款交易一定會被包含，失敗只係 receipt 顯示失敗。
6. **舊塊有特殊 gas 記帳。** Regolith 之前，非系統存款交易嘅 gas used 記做 `gasLimit`。掃歷史塊計費用時要留意，日常入帳唔使理。

## 面試短答

OP Stack 上，用戶由 L1 經官方橋存入 L2 嘅交易，會以 deposited transaction 出現，類型係 `0x7E`。佢冇簽名、冇自己嘅 nonce（用 `sourceHash` 識別）、唔喺 L2 付 gas，並多一個 `mint` 欄位，代表喺 L2 鑄造嘅 ETH。每個 L2 塊第一筆係 L1 attributes 系統存款，唔係用戶充值。CEX 掃 L2 原生 ETH 充值時，要認得 `0x7E`，唔好因為簽名係 0 就丟棄；入帳要睇 receipt 成功、`to` 係充值地址、`value` 金額，並用 `(chainId, txHash)` 冪等。如果執行失敗，`mint` 會留喺 `from`，唔可以當充值地址收到錢。如果 L1 發起方係合約，L2 嘅 `from` 係 alias 地址，唔好直接用 `from` 對應用戶。

## 常見追問（連答案）

**Q1：點解存款交易冇簽名都可信？**
A：授權唔靠簽名，而係靠 L2 推導：正確推導只會由 L1 存款合約嘅 log 產生呢啲交易，`from` 由 L1 事件證明。API 回傳全 0 簽名只係兼容舊格式。

**Q2：L1 橋交易成功，L2 係咪即刻到帳？**
A：唔係。L1 存款成功只代表事件已發出，要等 L2 推導並執行嗰筆存款交易。CEX 入帳以 L2 上嗰筆交易嘅 receipt 為準，再按該 L2 嘅最終性規則等確認。

**Q3：存款交易 receipt 失敗，錢去咗邊？**
A：`mint` 喺執行前已經無條件加到 `from`，失敗後回滾到鑄造之後，所以 ETH 留喺 `from`，冇轉到 `to`。充值地址冇收到，唔可以入帳；之後要點處理屬人工個案，唔好自動入。

**Q4：橋入 L2 嘅 ERC-20 係咪都係咁？**
A：ERC-20 經標準橋入 L2，通常係一筆存款交易去呼叫 L2 橋合約，再由代幣合約發出 `Transfer` log。掃 ERC-20 仍然以白名單合約嘅 `Transfer` 為主；今日講嘅盲點主要係**原生 ETH**，因為佢冇 log。

**Q5：`from` 唔等於用戶 L1 地址，點解？**
A：如果 L1 發起存款嘅係合約（例如用戶用合約錢包或路由），L2 嘅 `from` 係 alias，即原地址加 `0x1111…1111`。所以唔好用 L2 `from` 去對 L1 發送者或者用戶身份；入帳睇 `to` 係咪充值地址。

**Q6：Scroll 都有 type `0x7E`，係咪一樣？**
A：Scroll 嘅 L1→L2 訊息交易都叫 `L1MessageTx`、類型 `0x7E`，同樣冇簽名、唔再付 L2 費。但 Scroll 係 zkEVM，最終性規則唔同，細節按 Scroll 筆記，唔好當兩個系統完全一樣。

## 小練習（題目 + 參考答案）

**題目：** Base 掃鏈器用以太坊解析庫逐塊讀交易。上線後有用戶投訴：佢由以太坊經官方橋存 1 ETH 去 Base 充值地址，Base 瀏覽器顯示成功，但交易所冇入帳。另外監控見到每個塊第一筆交易簽名都係 0，有同事建議「簽名係 0 嘅一律當異常丟棄」。點排查、點改？

**參考答案：**

- 先用 txHash 喺 Base RPC 查嗰筆交易，睇 `type` 係咪 `0x7e`。如果係，就係 L1 存款交易。
- 檢查解析庫有冇因為未知類型 `0x7E` 拋錯或跳過，或者因為 `v/r/s = 0` 被過濾。
- 唔好「簽名 0 一律丟棄」：存款交易本身冇簽名。要丟棄嘅係系統存款，例如每個塊 `tx[0]` 由 `0xdead…0001` 發去 `0x4200…0015`、`value = 0`，同 Base 嘅 `tx[1]`。
- 改法：支援解析 `0x7E`；原生 ETH 入帳條件係 receipt `status = 1`、`to` 係充值地址、`value > 0`，唔係系統交易；冪等用 `(chainId, txHash)`。
- 如果 receipt 失敗，`mint` 留喺 `from`，充值地址冇收到，唔入帳。
- `from` 可能係合約 alias，唔用嚟認用戶。
- 補掃歷史：由游標回看，搵返之前漏咗嘅 `0x7E` 存款，按冪等補入。
