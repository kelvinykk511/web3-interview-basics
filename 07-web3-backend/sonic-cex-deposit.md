# Sonic：獨立 EVM L1（前身 Fantom 生態），對 CEX 上架／充提

> 銜接：你已經識 [L2 充值最終性](./l2-deposit-finality.md)、[原生 ETH 同 ERC-20 充值分別](./native-eth-vs-erc20-deposit.md)、[USDC CCTP 跨鏈調撥](./usdc-cctp-cross-chain-rebalancing.md)。之前溫習好多條係 L2：入帳要等資料上以太坊、再等證明或挑戰期。**Sonic 唔係 L2**。官方寫佢係自己嘅 L1，**唔依賴以太坊狀態**。所以唔好將「等 L1 finalized」嗰套直接套落 Sonic 充值。

官方（2026-12-15 讀取）：[Getting Started](https://docs.soniclabs.com/sonic/build-on-sonic/getting-started)、[Contract Addresses](https://docs.soniclabs.com/sonic/build-on-sonic/contract-addresses)、[Sonic Gateway](https://docs.soniclabs.com/sonic/sonic-gateway)、[Consensus](https://docs.soniclabs.com/technology/consensus)、[Technology Overview](https://docs.soniclabs.com/technology/overview)。USDC：[Circle USDC 合約表](https://developers.circle.com/stablecoins/usdc-contract-addresses)、[CCTP domains](https://developers.circle.com/cctp/concepts/supported-chains-and-domains)、[Circle：Native USDC and CCTP V2 on Sonic（2025-05-13）](https://www.circle.com/blog/now-live-native-usdc-and-cctp-v2-on-sonic)。USDT0：[deployments](https://docs.usdt0.to/technical-documentation/deployments)。

## 網絡參數

| | Mainnet | Testnet |
| --- | --- | --- |
| Chain ID | **146** | **14601** |
| 原生幣／gas | **S** | S |
| RPC | https://rpc.soniclabs.com | https://rpc.testnet.soniclabs.com |
| Explorer | sonicscan.org | testnet.sonicscan.org |

- 官方寫公共 RPC 有每秒請求上限，同每次 batch 大小上限。
- 2026-12-15 抽樣公共 RPC：最近 1000 個塊平均大約 **2.3 秒**一個；相鄰塊時間差見到 2 秒同 4 秒。呢個係抽樣，唔係官方保證出塊時間。
- 同一次抽樣，`safe`、`finalized` 同 `latest` 基本貼住（差距喺一兩塊內，受查詢時間影響）。呢個符合「好快最終」，但**唔好單靠 RPC 標籤訂入帳政策**。

## 最終性：L1 自己共識，唔係以太坊結算

官方 Technology Overview 寫：Sonic 有 **sub-second finality**，並稱沒有回滾或重組風險。Consensus 頁寫用 **Asynchronous Byzantine Fault Tolerance（aBFT）** 加 DAG，對比比特幣式概率最終性要等多個確認。

官方 Gateway 頁亦寫：Sonic **獨立運作，唔依賴以太坊狀態**。Gateway 只係定期將兩邊嘅 Merkle root 同塊高寫入合約，唔係將 Sonic 交易資料存去以太坊做 L2 式挑戰。

對 CEX：

1. Sonic 充值嘅確認，睇 **Sonic 自己嘅最終狀態**，唔好等以太坊上出現對應 batch。
2. 官方「冇重組」係項目方描述。交易所仍然要有自己嘅確認數、節點健康檢查同對帳，唔好寫成零確認入帳。
3. 原生幣係 **S**，唔係 ETH，亦唔係 FTM。熱錢包要預留 S 做 gas。原生 S 轉帳冇 ERC-20 `Transfer` log，要睇交易 `value`。

## Sonic Gateway（官方橋）

官方寫 Gateway 係以太坊同 Sonic 之間嘅原生橋，分三步：Deposit → Heartbeat → Claim。

- 存款最終：以太坊側大約 **15 分鐘**，Sonic 側大約 **1 秒**。
- Heartbeat 批次處理：以太坊 → Sonic 大約每 **10 分鐘**；Sonic → 以太坊大約每 **1 小時**。可以付 **Fast Lane** 費觸發即時 heartbeat。
- 之後要喺目標鏈 **Claim**。源鏈存入成功，唔等於目標鏈已經到帳。
- Fail-safe：如果 Gateway 或 Sonic 連續 **14 日**失效，用戶可以喺以太坊取回經 Gateway 橋出、而且未花掉嘅資產。官方寫呢個 14 日不可改。只保障經 Gateway 橋嘅資產，唔保障第三方橋。
- USDC 經 Gateway 嘅轉移，官方寫用 **Circle CCTP V2**。

庫存由 Sonic 調返以太坊，要預留 heartbeat、claim，同埋 relay 可能停頓。官方 troubleshooting 寫：卡喺 heartbeat 超過一小時，要睇官方頻道。

## 代幣

官方合約頁（主網）：

- USDC：`0x29219dd400f2Bf60E5a23d13Be72B486D4038894`
- USDT（官方標 Bridged）：`0x6047828dc181963ba44974801ff68e538da5eaf9`
- WETH：`0x50c42dEAcD8Fc9773493ED674b675bE577f2634b`（**唔係** OP Stack `0x4200…0006`）
- wS（Wrapped S）：`0x039e2fB66102314Ce7b64Ce5Ce3E5183bc94aD38`，唔好當原生 S
- EURC（Bridged）：`0xe715cba7b5ccb33790cebff1436809d36cb17e57`，鏈上 symbol `EURC.e`

USDC：

- Circle 主網 USDC 表**有 Sonic**，地址同上 `0x29219dd4…8894`。
- Circle 2025-05-13 寫：bridged USDC **原地升級**做 native USDC，**地址不變**。當時合約顯示名仍係 Bridged USDC (Sonic)、symbol `USDC.e`，之後會改。2026-12-15 鏈上查到呢個地址 name／symbol 都係 `USDC`，6 位小數。
- CCTP domain 係 **13**，**唔係** chainId 146。
- 所以 Sonic USDC **唔好再開一個獨立 USDC.e 科目**去對同一個地址；但鏈上其他名似 USDC 嘅合約要分開。

2026-12-15 掃最近約 6 萬個塊嘅 Transfer log，見到例如：

- `0x0973b1925e32f0fa917bea500087ac5944e38146`：name／symbol 係 `USD Coin`，唔係官方 USDC 地址。
- `0xc35a5a5f1df28a878df102ef4db95ec292256a27`：symbol 顯示似 `USḌC`，入面有組合字元，唔好靠顯示名判斷。

上架同掃充值要按 **合約地址**，唔好按 symbol 或 name。

USDT：官方列 `0x6047…eaf9` 為 Bridged USDT。2026-12-15 讀 USDT0 官方 deployments，**冇 Sonic**。唔好發明 USDT0 科目，亦唔好將 bridged USDT 當成 USDT0。

測試網：Circle 表將 `0x0BA304580ee7c9a980CF72e55f5Ed2E9fd30Bc51` 列做 Sonic Testnet，`0xA4879Fed32Ecbef99399e5cbC247E533421C4eC6` 列做 Sonic Blaze Testnet。測試網地址唔好入主網庫。

## 掃鏈

公共 RPC `eth_getLogs` 今次見到嘅限制係**結果數量**：錯誤寫 `too many results ... the limit is 5000`。1,000 個塊可以成功；10,000 個塊因為結果太多被拒。所以要按結果數分段，唔好假設有一個固定塊數上限就一定成功。

## 人話（從你熟的 CEX）

L2 好似券商：成交好快，但要等上手清算所確認。Sonic 係另一間獨立交易所，自己嘅共識話最終就最終，唔使等以太坊。

但「最終」都唔代表流程一步完成：

1. 用戶轉 S 或 USDC 入充值地址：睇 Sonic 上嘅交易同最終狀態。
2. 交易所經 Gateway 將資產搬去以太坊：要等 heartbeat，再 Claim，先睇以太坊實收。
3. 穩定幣入帳：認合約地址。Circle 原生 USDC 係 `0x2921…8894`。

## 面試短答

Sonic 係獨立 EVM L1，主網 chainId **146**，測試網 **14601**，gas 係 **S**。官方寫 aBFT 共識、sub-second finality，而且 Sonic 唔依賴以太坊狀態，所以充值確認唔好套 L2「等以太坊 finalized」模型；但交易所仍要有自己嘅確認同對帳政策。原生 S 轉帳冇 Transfer log。官方 Gateway 用 heartbeat 批次橋接，以太坊去 Sonic 大約 10 分鐘一次，反方向大約 1 小時一次，之後要 Claim；連續 14 日失效先有以太坊 fail-safe，而且只保障 Gateway 資產。USDC `0x29219dd400f2Bf60E5a23d13Be72B486D4038894` 喺 Circle 主網表，2025-05-13 由 bridged 原地升級，地址不變；CCTP domain 13。USDT 官方標 bridged `0x6047…eaf9`，USDT0 表冇 Sonic。

## 常見追問（連答案）

**Q1：Sonic 充值可唔可以好似 OP Stack L2，等以太坊 finalized 先入帳？**  
A：唔好咁套。Sonic 係獨立 L1，官方寫唔依賴以太坊狀態。確認睇 Sonic 自己嘅最終狀態同交易所政策。Gateway 跨鏈調撥就另計，要等目標鏈 Claim 後實收。

**Q2：官方話冇重組，可唔可以零確認入帳？**  
A：唔建議。嗰句係官方描述。CEX 仍要確認交易所在規範鏈、節點冇落後、交易成功，並保留對帳。可以用較短確認，但唔好取消檢查。

**Q3：Sonic USDC 係咪仲係 USDC.e？**  
A：Circle 2025-05-13 寫 bridged USDC 原地升級做 native USDC，地址不變，即 `0x29219dd400f2Bf60E5a23d13Be72B486D4038894`。Circle 主網表有 Sonic。2026-12-15 鏈上 symbol 係 USDC。CCTP domain 13，唔好填 146。

**Q4：用戶轉咗一個叫 USD Coin 嘅幣入嚟，可唔可以當 USDC 入帳？**  
A：唔可以只睇名。要對合約地址。例如 `0x0973…8146` 顯示 USD Coin，但唔係官方 USDC 地址。

**Q5：由 Sonic 經 Gateway 調返以太坊，幾耐？**  
A：官方寫反方向 heartbeat 大約每 1 小時，之後要 Claim。可以付 Fast Lane。源鏈成功唔等於以太坊已收到，庫存只認目標鏈實收淨額。

## 小練習（題目 + 參考答案）

**題目：** 團隊準備上架 Sonic。方案係：(1) 充值等以太坊 finalized 先入帳，因為所有 EVM 鏈都係咁；(2) gas 用 ETH；(3) 將 `0x2921…8894` 開做 USDC.e，另外再開 native USDC；(4) CCTP domain 填 146；(5) 見到 symbol 係 USD Coin 就當 USDC；(6) getLogs 一次拉 10,000 個塊，失敗就當冇充值；(7) WETH 用 `0x4200…0006`。邊啲要改？

**參考答案：**

1. 要改。Sonic 係獨立 L1，唔好等以太坊 finalized。按 Sonic 最終狀態同交易所政策。
2. 要改。gas 係 **S**。熱錢包要備 S。原生 S 充值睇 `value`，唔好只掃 Transfer log。
3. 要改。`0x29219dd400f2Bf60E5a23d13Be72B486D4038894` 已原地升級做 Circle native USDC，同一個地址唔好拆兩個科目。
4. 要改。CCTP domain 係 **13**，chainId 先係 146。
5. 要改。按合約地址，唔按 name／symbol。
6. 要改。公共 RPC 可能因為結果超過 5000 條而報錯。要分段重試，唔好當空結果。
7. 要改。Sonic WETH 係 `0x50c42dEAcD8Fc9773493ED674b675bE577f2634b`。
