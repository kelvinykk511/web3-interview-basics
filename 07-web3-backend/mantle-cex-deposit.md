# Mantle：原生幣係 MNT 嘅 OP Stack 系 L2，對 CEX 上架／充提

> 銜接：你已經識 [EVM 兼容鏈接入差異](./evm-compatible-chain-integration-differences.md)、[原生 ETH 同 ERC-20 充值分別](./native-eth-vs-erc20-deposit.md)、[L2 充值最終性](./l2-deposit-finality.md)、[USDT0](./usdt0-omnichain-listing-deposit.md)。Mantle 最大陷阱：**gas 同原生幣係 MNT，唔係 ETH**；ETH 喺 Mantle 上面反而係一個 ERC-20。

官方（以 2026-12-13 文件為準）：[Quick Access](https://docs.mantle.xyz/network/for-developers/quick-access)、[L1 合約](https://docs.mantle.xyz/network/system-information/on-chain-system/key-l1-contract-address)、[L2 合約](https://docs.mantle.xyz/network/system-information/off-chain-system/key-l2-contract-address)、[Mantle API](https://docs.mantle.xyz/network/for-developers/resources-and-tooling/mantle-api)、[OP Succinct 升級同提款期轉變](https://docs.mantle.xyz/network/introduction/updated-notices/mantle-op-succinct-mainnet-upgrade-and-withdrawal-period-transition)、[Arsia 升級](https://docs.mantle.xyz/network/introduction/updated-notices/arsia-upgrade-mantles-new-fee-model-and-op-stack-alignment)、[Mantle token list](https://token-list.mantle.xyz/mantle.tokenlist.json)（timestamp 2026-10-15）。階段：[L2BEAT／ETHBEAT Mantle](https://l2beat.com/scaling/projects/mantle)。

## 網絡參數

| | Mainnet | Testnet（Mantle Sepolia） |
| --- | --- | --- |
| Chain ID | **5000** | **5003** |
| 原生幣／gas | **MNT** | MNT |
| RPC | https://rpc.mantle.xyz（官方有限流） | https://rpc.sepolia.mantle.xyz |
| Explorer | mantlescan.xyz | sepolia.mantlescan.xyz |

- 出塊：2026-12-13 由公共 RPC 抽樣，1000 個塊用咗 2000 秒，即約 **2 秒一個塊**。
- 類型：OP Stack 系（L2 預部署用 `0x4200…` 地址）。2025-09-16 升級到 **OP Succinct**，用 ZK validity proof（SP1）驗證狀態；L1 `L2OutputOracleProxy` 嘅實作係 `OPSuccinctL2OutputOracle`。2026-04-16 Arsia 升級後，DA 只用以太坊（EigenDA 路徑移除），ETHBEAT 將佢重新分類為 rollup。

## 資產陷阱：MNT 係原生，ETH 係代幣

- **原生 MNT**：直接轉帳（交易 `value`）就會轉到，**冇 ERC-20 Transfer log**。2026-12-13 抽樣最近 60 個塊，見到成功嘅原生 MNT 轉帳，receipt 入面 logs 係空。掃鏈如果只睇 `eth_getLogs`，會漏咗 MNT 充值，要逐塊睇交易 `value` 同 `to`。
- **ETH 喺 Mantle**：token list 將 Mantle 上嘅 ETH 對應到 `0xdEAddEaDdeadDEadDEADDEAddEADDEAddead1111`，鏈上 symbol 係 `ETH`、18 位小數，係 **ERC-20**，有 Transfer log。最近 2000 個塊有 167 條呢個合約嘅 Transfer log。
- **MNT 嘅 ERC-20 表示**：token list 列 `0xDeadDeAddeAddEAddeadDEaDDEAdDeaDDeAD0000`（symbol `MNT`），但最近 2000 個塊冇 Transfer log。唔好將佢當成 MNT 充值嘅掃描來源。
- **WMNT**：`0x78c1b0C915c4FAA5FffA6CAbf0219DA63d7f4cb8`，係 wrapped 版本，同原生 MNT 唔同。
- 熱錢包要準備 **MNT** 俾 gas，唔係 ETH。

## 穩定幣

Mantle token list（chainId 5000）：

- USDC：`0x09Bc4E0D864854c6aFB6eB9A9cdF58aC190D0dF9`（6 位），經官方標準橋。
- USDT（BRIDGED）：`0x201EBa5CC46D216Ce6DC03F6a759e8E766e956aE`（6 位）。
- USDT（USDT0）：`0x779Ded0c9e1022225f8E0630b35a9b54bE713736`（6 位），鏈上 symbol `USDT0`。同 bridged USDT 係**兩個合約**，要分開記帳。
- 資產鍵用 `(5000, contract)`，唔好複用以太坊地址。

## 橋同提款

- L1 Standard Bridge：`0x95fC37A27a2f68e3A647CDc081F0A89bb47c3012`
- L1 OptimismPortal：`0xc54cb22944F2bE476E02dECfCD7e3E7d3e15A8Fb`
- L2 Standard Bridge：`0x4200000000000000000000000000000000000010`
- 官方公告：升級 OP Succinct 之後，經典橋提款期由 7 日縮短到 **12 小時**（2025-09-23 起）。官方話揀 12 小時係刻意留安全緩衝。
- L2 發起提款成功 ≠ L1 已到帳。

## 風險

- ETHBEAT：Mantle 係 **Stage 0**；合約升級冇延遲，冇用戶退出窗口；sequencer 故障時用戶可經 L1 強制送交易，最多有 12 小時延遲。
- 手續費：Arsia 之後總費用 = L2 執行費 + L1 資料費 + operator fee；新增 `eth_estimateTotalFee`。`eth_getBlockRange` 已棄用，公共 RPC 唔接受。

## 人話（從你熟的 CEX）

平時你接入以太坊或者 Base，原生幣就係 ETH，掃原生充值就睇交易 `value`。Mantle 嘅「原生幣位置」換成咗 MNT，而 ETH 變成好似一個普通代幣咁用合約記帳。所以：

1. 用戶充 MNT：睇原生轉帳，唔好等 log。
2. 用戶充 ETH 到 Mantle：睇 `0xdEAd…1111` 嘅 Transfer log，唔好當原生轉帳。
3. 熱錢包冇 MNT，就發唔到任何提款，就算有 ETH 都冇用。

## 面試短答

Mantle 係 OP Stack 系嘅以太坊 L2，主網 chainId 5000，測試網 5003，約 2 秒出塊。最大分別係原生幣同 gas 係 MNT，唔係 ETH；原生 MNT 轉帳冇 Transfer log，要睇交易 value。ETH 喺 Mantle 上係 ERC-20 `0xdEAd…1111`，要靠 log 掃。2025-09 升級 OP Succinct 用 ZK 證明，經典橋提款期縮到 12 小時；2026-04 Arsia 之後 DA 只用以太坊。ETHBEAT 列為 Stage 0，升級冇延遲。上架時資產鍵用 (chainId, contract)，bridged USDT 同 USDT0 要分開。

## 常見追問（連答案）

**Q1：點解 Mantle 掃 MNT 充值唔可以只用 getLogs？**
A：原生 MNT 轉帳同以太坊原生 ETH 一樣，唔經合約，唔會發 Transfer log。要用區塊交易嘅 value、to、receipt status 判斷；內部交易轉 MNT 仲要睇 trace。

**Q2：用戶話充咗 ETH 到 Mantle，但掃原生交易冇見到，係咪漏咗？**
A：可能唔係漏。Mantle 上 ETH 係 ERC-20 `0xdEAd…1111`，要查呢個合約嘅 Transfer log，同 receipt status。

**Q3：Mantle 經典橋提款要等幾耐？**
A：官方公告話 OP Succinct 升級後由 7 日縮到 12 小時（2025-09-23 起）。L2 發起成功只係開始，要等 L1 完成先算到帳。

**Q4：熱錢包要準備咩 gas？**
A：MNT。冇 MNT 就發唔到提款或者歸集，就算熱錢包有 ETH 都唔可以用嚟付 gas。

**Q5：Mantle 係咪同 Base 一樣安全假設？**
A：唔好直接等同。ETHBEAT 列 Mantle 為 Stage 0，合約可以即時升級，冇退出窗口。上架要放入鏈風險評估。

## 小練習（題目 + 參考答案）

**題目：** 團隊將 Base 嘅充值掃鏈程式搬去 Mantle。程式只掃 ERC-20 Transfer log，並且假設原生幣係 ETH。上線後，有用戶投訴充 MNT 冇入帳，另一個用戶充 ETH 都話冇入帳。你點排查？

**參考答案：**

- **MNT 冇入帳：** MNT 係原生幣，普通轉帳冇 Transfer log。要逐塊睇交易 `value > 0`、`to` 係咪充值地址、receipt status 係咪成功；合約內部轉帳要睇 trace。
- **ETH 冇入帳：** 喺 Mantle，ETH 係 ERC-20 `0xdEAd…1111`。確認程式有冇將呢個合約加入 ETH 掃描名單，同埋 decimals 係 18。
- **唔好掃錯 MNT 合約：** token list 嘅 `0xDead…0000` 唔係原生 MNT 充值來源；WMNT `0x78c1…4cb8` 又係另一個資產。
- **熱錢包 gas：** 檢查熱錢包有冇 MNT，唔係 ETH。
- **確認政策：** 按 Mantle 嘅最終性同交易所規則入帳，唔好直接套用其他鏈嘅確認數。
