# Celo：L2 之後嘅 Fee Abstraction，用戶可以用 USDT 付 gas，gas 會以 USDT Transfer 出現

> 銜接：你已經識 [ERC-20 充值掃描](./native-eth-vs-erc20-deposit.md) 同 [OP Stack 存款交易 0x7E](./op-stack-deposit-tx-0x7e-cex.md)。Celo 已經由獨立 L1 遷移成 Ethereum L2，chainId 仍然係 **42220**。Celo 特有嘅係 **Fee Abstraction**：用戶可以用白名單入面嘅 ERC-20（例如 USDT、USDC）付 gas，唔使持有 CELO。對 CEX 最實際嘅影響係：**一筆交易可以令發送方嘅 USDT 餘額，除咗轉帳之外再少一筆 gas**，而呢筆 gas 會以 USDT 合約嘅 `Transfer` log 出現。

來源（2026-12-19 讀取）：[Celo Docs：Fee abstraction specification](https://docs.celo.org/specs/fee-abstraction)、[Celo Docs：Fee currency contracts](https://docs.celo.org/build/tools/contracts/fee-currencies)、[Celo Docs：L1 to L2 Migration](https://docs.celo.org/specs/l2-migration)。鏈上抽樣用官方 RPC `https://forno.celo.org`。

## 基本參數

- `eth_chainId` 回傳 `0xa4ec`，即 **42220**。
- 今日 09:48 HKT 最新塊 **85744159**，抽樣連續幾個塊時間戳每塊相差 **1 秒**。係抽樣。
- 遷移之後係 OP Stack 架構：抽樣每個塊第一筆交易都係 type `0x7e`，由 `0xdead…0001` 去 `0x4200…0015`，即係系統存款，唔係用戶充值（同 12-17 講嘅 OP Stack 規則一樣）。

## Fee Abstraction 係咩

官方規格：

- 用戶可以用 ERC-20 付 gas，唔使花 CELO。要用 **CIP-64** 交易，類型 **`0x7b`**，多一個 **`feeCurrency`** 欄位，指定用邊隻幣付 gas。
- 只有經治理登記喺 `FeeCurrencyDirectory` 嘅幣先可以用。
- `feeCurrency` 省略或者 `null` 先代表用原生 CELO 付 gas。**零地址唔係 CELO 嘅別名**，節點會當成未登記嘅 fee currency 拒絕。
- 少過 18 位小數嘅幣（例如 USDC、USDT）經 **adapter** 登記，所以 **`feeCurrency` 地址同代幣合約地址唔同**。

主網官方表（節錄）：

| 代幣 | feeCurrency 地址 | 代幣合約地址 |
| --- | --- | --- |
| USDT | `0x0E2A3e05bc9A16F5292A6170456A710cb89C6f72` | `0x48065fbBE25f71C9282ddf5e1cD6D6A887483D5e` |
| USDC | `0x2F25deB3848C207fc8E0c34035B3Ba7fC157602B` | `0xcebA9300f2b948710d2653dD7B07f33A8B32118C` |
| USDm | `0x765DE816845861e75A25fCA122bb6898B8B1282a` | 同左 |

## 鏈上抽樣（2026-12-19）

- 最近約 2000 個塊、每隔 4 塊抽樣：type `0x7b`（CIP-64）2753 筆、`0x2` 1526 筆、`0x7e` 501 筆、`0x0` 159 筆、`0x4` 3 筆。即係用 ERC-20 付 gas 嘅交易好常見。
- 最近 300 個塊、每隔 2 塊抽樣嘅 `0x7b` 交易：`feeCurrency` 係 USDT adapter `0x0e2a…6f72` 795 筆，USDm 1 筆。
- 例子 tx `0x3cc47b0705964f95562244c240676f0fccbea7e24c709029f816922ad0a30a3c`：`to` 係 USDT 合約 `0x4806…3d5e`，`feeCurrency` 係 adapter `0x0e2a…6f72`。USDT 合約嘅 log：
  - 發送方 → `0x0000…0ce106a5`：1551（最小單位），即係 gas 費。
  - 發送方 → 收款人：527854，即係真正轉帳。
  - 之後 `0x0000…0ce106a5` 再分發費用（例如去 `0x4200…0011`、另一地址、退回發送方一部分）。
  - `0x0000…0ce106a5` 冇合約代碼（`eth_getCode` 回傳 `0x`），呢度只當係觀察到嘅收費地址。
- 抽樣嘅 `0x7b` receipt **冇** `feeCurrency` 欄位，但有 `baseFee` 欄位。要知用邊隻幣付 gas，要睇交易本身嘅 `feeCurrency`。

## 對 CEX 嘅影響

1. **熱錢包／出金錢包餘額**：如果交易所喺 Celo 用 USDT 付 gas，每筆出金會令 USDT 餘額少「出金金額 + gas」。對帳時唔可以假設 USDT 只會因轉帳而減少。
2. **歸集充值地址**：用戶充值地址如果只有 USDT、冇 CELO，可以用 USDT 付歸集 gas，唔使先打 CELO 入去。代價係歸集到嘅 USDT 會少咗 gas。
3. **充值掃描**：用戶用 USDT 付 gas 時，會多一條發送方 → 收費地址嘅 USDT `Transfer`。入帳只認 **`to` 係我哋充值地址** 嘅 `Transfer`，所以唔會將 gas 當充值；但如果你哋嘅收費地址或者熱錢包被誤當成用戶地址，就要小心。
4. **唔好用 `feeCurrency` 地址認代幣**：`feeCurrency` 係 adapter 地址，唔係 USDT／USDC 合約。入帳認代幣要睇發出 `Transfer` log 嘅合約地址。
5. **交易類型**：解析器唔好假設交易類型只有 `0x0`、`0x1`、`0x2`。Celo 有 `0x7b`，亦有 OP Stack 嘅 `0x7e`。

## 人話（從你熟的 CEX）

喺 Ethereum，gas 一定用 ETH 俾。Celo 好似一個「可以用穩定幣俾手續費」嘅收銀台：用戶冇 CELO，都可以用 USDT 俾 gas。

問題係，呢筆 gas 唔係喺另一個幣種扣，而係直接喺 USDT 餘額度扣，而且會寫成一條 USDT `Transfer`。交易所如果用 USDT 對帳，就要知道 USDT 減少唔一定係轉咗俾人，可能係俾咗 gas。

## 面試短答

Celo 已遷移成 Ethereum L2，chainId 42220，出塊大約 1 秒。佢支援 Fee Abstraction：CIP-64 交易（type `0x7b`）用 `feeCurrency` 指定用白名單 ERC-20 付 gas。少過 18 位小數嘅 USDT、USDC 經 adapter 登記，所以 `feeCurrency` 地址唔等於代幣合約地址。用 USDT 付 gas 時，發送方會有一條去收費地址嘅 USDT `Transfer`。CEX 對帳要將呢筆 gas 計入 USDT 餘額變動；充值入帳只認轉入充值地址嘅 `Transfer`；認代幣用發出 log 嘅合約地址。

## 常見追問（連答案）

1. **點樣知一筆交易係用咩幣付 gas？**
   答：睇交易本身嘅 `feeCurrency`。省略或 `null` 代表用 CELO。抽樣嘅 receipt 冇 `feeCurrency` 欄位，所以唔好只靠 receipt。

2. **`feeCurrency` 係 `0x0e2a…6f72`，係咪代表轉帳嘅代幣係呢個合約？**
   答：唔係。`0x0e2a…6f72` 係 USDT 嘅 fee currency adapter，只代表用 USDT 付 gas。USDT 合約係 `0x4806…3d5e`。

3. **用 USDT 付 gas，USDT `Transfer` log 會點樣出現？**
   答：抽樣見到發送方先轉一筆 gas 去收費地址 `0x0000…0ce106a5`，再有真正轉帳去收款人，之後收費地址再分發。所以一筆交易可以有多條 USDT `Transfer`。

4. **歸集只有 USDT 嘅充值地址，一定要先打 CELO 入去嗎？**
   答：唔一定。可以用 CIP-64 交易指定用 USDT 付 gas，但歸集金額會扣咗 gas，對帳要記錄呢筆費用。

## 小練習（題目後即刻有參考答案）

**練習 1**：Celo 熱錢包今日 USDT 鏈上餘額少咗，但出金記錄總額對唔上。可能原因係咩？

參考答案：熱錢包可能用 USDT 付 gas（CIP-64），每筆交易會額外扣 USDT。對帳要將 `feeCurrency` 係 USDT adapter 嘅交易嘅 gas 費用計入，唔好只計出金轉帳。

**練習 2**：解析器見到交易 type `0x7b` 就丟棄，因為唔識呢個類型。有咩風險？

參考答案：`0x7b` 係 Celo 常見嘅 CIP-64 交易，入面可以有正常嘅 USDT 轉帳去充值地址。丟棄會漏充值。應該正常解析，並用 receipt 狀態同 `Transfer` log 判斷入帳。

**練習 3**：一筆 USDT 充值交易入面有兩條 USDT `Transfer`：一條去 `0x0000…0ce106a5`，一條去用戶充值地址。入帳邊條？

參考答案：只入帳去用戶充值地址嗰條，金額用嗰條嘅數值。去 `0x0000…0ce106a5` 嗰條係發送方俾嘅 gas，唔係充值。
