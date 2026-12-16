# Berachain：獨立 EVM L1，PoL Next 之後嘅代幣模型，對 CEX 上架／充提

> 銜接：你已經識 [L2 充值最終性](./l2-deposit-finality.md)、[原生 ETH 同 ERC-20 充值分別](./native-eth-vs-erc20-deposit.md)，同昨日嘅 [Sonic](./sonic-cex-deposit.md)。Sonic 同 Berachain 都係**獨立 L1**，唔係以太坊 L2，所以唔好套「等以太坊 finalized」。Berachain 要留意嘅係：2026 年中之後，佢嘅代幣模型改咗，舊面試題講嘅 BGT 已經唔再係重點。

官方（2026-12-16 讀取）：[Connect to Berachain](https://docs.berachain.com/general/introduction/connect-to-berachain)、[Common Resources](https://docs.berachain.com/build/getting-started/common-resources)、[Deployed Contract Addresses](https://docs.berachain.com/build/getting-started/deployed-contracts)、[BeaconKit Consensus](https://docs.berachain.com/nodes/architecture/beaconkit-consensus)、[BERA](https://docs.berachain.com/general/tokens/bera)、[BGT](https://docs.berachain.com/general/tokens/bgt)、[BUSD](https://docs.berachain.com/general/tokens/busd)、[What's New（PoL changelog）](https://docs.berachain.com/general/proof-of-liquidity/changelog)、[How to Get BERA](https://docs.berachain.com/general/introduction/how-to-get-bera)。穩定幣：[Circle USDC 合約表](https://developers.circle.com/stablecoins/usdc-contract-addresses)、[CCTP domains](https://developers.circle.com/cctp/concepts/supported-chains-and-domains)、[USDT0 deployments](https://docs.usdt0.to/technical-documentation/deployments)。

## 網絡參數

| | Mainnet | Bepolia Testnet |
| --- | --- | --- |
| Chain ID | **80094** | **80069** |
| 原生幣／gas | **BERA** | BERA |
| RPC | https://rpc.berachain.com | https://bepolia.rpc.berachain.com |
| Explorer | berascan.com | testnet.berascan.com |

- 2026-12-16 抽樣公共 RPC：最近 1000 個塊平均 **2.00 秒**一個。係抽樣，唔係官方保證。
- 同一次查詢，`safe`、`finalized` 同 `latest` 貼住（差距喺一兩塊內，受查詢時間影響）。

## 最終性：CometBFT，單 slot 最終

官方 BeaconKit 頁寫：共識用 **CometBFT**，執行層係 EVM（Bera-Reth），兩者經 Engine API 溝通。對比表寫 BeaconKit 係 **Single Slot（Instant）finality**，以太坊大約 13 分鐘。

對 CEX：

1. Berachain 充值確認睇 **Berachain 自己嘅最終狀態**，唔好等以太坊上出現 batch 或證明。
2. 「即時最終」係協議設計描述。交易所仍然要確認節點冇落後、交易 receipt 成功、log 屬於正確合約，並做對帳。
3. 原生幣係 **BERA**，唔係 ETH。熱錢包要預留 BERA 做 gas。官方寫交易手續費會 burn。原生 BERA 轉帳冇 ERC-20 `Transfer` log，要睇交易 `value`。

## 橋

官方 How to Get BERA 寫：Berachain 嘅 canonical bridge 係 **Berachain Bridge，由 LayerZero 支援**；亦可以用 LayerZero Superbridge。即係唔係 OP Stack／zk rollup 嗰種「L2→L1 等挑戰期或證明」流程。跨鏈調撥仍然要等目標鏈實收，源鏈發出成功唔等於到帳。

## 代幣模型：PoL Next 之後

舊講法：Berachain 用 Proof of Liquidity，有 **BERA**（gas）同 **BGT**（不可轉讓嘅治理／獎勵代幣）兩個代幣。

官方而家寫：

- **BGT 已於 2026-07-08 棄用**。唔再影響驗證者獎勵分配、出塊獎勵或治理。
- PoL Next 之後，每塊排放改用 **WBERA**：官方寫 base rate **0.4 WBERA** 畀驗證者營運方，reward rate **1.305 WBERA** 經 BeraChef 去 Reward Vaults。
- 仍然持有 BGT 嘅用戶，可以經 Hub unboost、贖回做 BERA。
- **HONEY 已於 2026-08-19 改名做 Bera USD（BUSD）**，**合約地址不變**，唔需要遷移、兌換或 claim。舊 HONEY 餘額、授權同整合繼續以 BUSD 運作；錢包同瀏覽器顯示名可能遲啲先更新。

對 CEX：如果內部資料、舊筆記或第三方列表仲寫 HONEY，要對返同一個合約 `0xFCBD14DC51f0A4d49d5E53C2E0950e0bC26d0Dce`，唔好因為改名開多一個科目。BGT 唔好當成一般可自由轉帳嘅上架資產處理，要先核實。

## 合約地址

官方 Deployed Contracts（主網）：

| 代幣 | 地址 | 2026-12-16 鏈上 name／symbol |
| --- | --- | --- |
| WBERA | `0x6969696969696969696969696969696969696969` | Wrapped Bera／WBERA，18 位 |
| BUSD（前 HONEY） | `0xFCBD14DC51f0A4d49d5E53C2E0950e0bC26d0Dce` | Bera USD／BUSD，18 位 |
| BGT（已棄用） | `0x656b95E550C07a9ffe548bd4085c72418Ceb1dba` | Bera Governance Token／BGT |
| sWBERA（WBERA Staker Vault） | `0x118D2cEeE9785eaf70C15Cd74CD84c9f8c3EeC9a` | POL Staked WBERA／sWBERA |

穩定幣：

- **USDC**：2026-12-16 讀 Circle 主網 USDC 表同 CCTP domain 表，**都冇 Berachain**。唔好開 Circle CCTP 路線，亦唔好假設有 Circle 原生 USDC。
- 鏈上常見嘅 USDC 係 **Bridged USDC (Stargate)**，symbol **USDC.e**，`0x549943e04f40284185054145c6e4e9568c1d3241`，6 位小數。呢個地址係鏈上讀到，唔係 Circle 官方表。
- **USDT0**：官方 deployments 有 Berachain，Chain ID 80094，LZ EID 30362，Token `0x779Ded0c9e1022225f8E0630b35a9b54bE713736`，6 位小數，鏈上 symbol `USD₮0`。
- WETH：最近約 2 萬個塊嘅 Transfer log 入面，`0x2f6f07cdcf3588944bf4c42ac74ff24bf56e7590` 顯示 WETH。上架前仍要對官方或項目方來源核實。

2026-12-16 掃最近約 2 萬個塊，見到仿冒顯示：

- `0x4cf48b577698374c8050e87b60a0963c99eca075`：symbol 顯示 `BUSD`，name 入面有組合字元。
- `0xf4d51cec853c97e739fb0404a3ba1f8e0903dec5`：symbol 顯示似 `UṢD₮0`，有組合字元。
- `0xadfb1e05789dc8aafbe0838e89520a14d167e6e0`：symbol 顯示 `BERA`，係合約，唔係原生 BERA。

另外有好多收據／LP 代幣名入面有 BUSD、USDC.e、USDT0，例如 `Re7 BUSD`、`Dolomite: USDC.e`。上架同掃充值要按 **合約地址**。

## 掃鏈

公共 RPC `eth_getLogs` 只篩 Transfer topic：1,000 個塊已經有約 1.3 萬條結果；10,000 個塊約 12 萬條；50,000 個塊回 **HTTP 413 Request Entity Too Large**。所以要細分段，失敗要重試，唔好當冇充值。

## 人話（從你熟的 CEX）

Berachain 好似另一間獨立交易所：自己撮合、自己結算，唔使等以太坊。佢用 CometBFT，官方講一個塊就最終。

但上架資料要跟 2026 年嘅改動：

1. 舊題目講 BGT，官方已經棄用 BGT，排放改用 WBERA。
2. HONEY 改名 BUSD，地址冇變，好似交易所將一個幣改 ticker，但合約冇換。
3. USDC 唔係 Circle 原生，常見係 Stargate 橋接嘅 USDC.e；USDT 就有官方 USDT0。

## 面試短答

Berachain 係獨立 EVM L1，主網 chainId **80094**，測試網 Bepolia **80069**，gas 係 **BERA**。共識用 BeaconKit 包住 CometBFT，官方寫 single slot／instant finality，所以充值唔好套 L2 等以太坊 finalized 嘅模型，但交易所仍要有自己嘅確認同對帳。原生 BERA 轉帳冇 Transfer log。Canonical bridge 官方寫由 LayerZero 支援。2026-07-08 BGT 棄用，PoL 排放改用 WBERA；2026-08-19 HONEY 改名 BUSD，地址 `0xFCBD14DC51f0A4d49d5E53C2E0950e0bC26d0Dce` 不變。Circle USDC 同 CCTP 表冇 Berachain；鏈上常見 USDC.e 係 `0x5499…3241`。USDT0 官方表有 Berachain，`0x779D…3736`。WBERA 係 `0x6969…6969`。

## 常見追問（連答案）

**Q1：Berachain 充值可唔可以等以太坊 finalized？**  
A：唔好咁套。Berachain 係獨立 L1，唔係以太坊 rollup。確認睇 Berachain 自己狀態同交易所政策。跨鏈橋調撥另計，要等目標鏈實收。

**Q2：官方話 instant finality，可唔可以零確認入帳？**  
A：唔建議直接零確認。仍然要確認節點同步、交易成功、合約地址正確，並保留重組或節點異常嘅監控同對帳。

**Q3：Berachain 仲係 BERA＋BGT 雙代幣嗎？**  
A：官方寫 BGT 已於 2026-07-08 棄用，唔再影響獎勵分配、出塊獎勵或治理；排放改用 WBERA。面試如果講舊模型，要補呢個更新。

**Q4：用戶充值顯示 HONEY，係咪另一隻幣？**  
A：官方寫 HONEY 於 2026-08-19 改名 BUSD，合約地址不變。要對地址 `0xFCBD14DC51f0A4d49d5E53C2E0950e0bC26d0Dce`，唔好因為顯示名唔同就當新資產，亦唔好同仿冒 BUSD 混淆。

**Q5：Berachain USDC 可唔可以用 CCTP 調撥？**  
A：2026-12-16 讀 Circle USDC 表同 CCTP domain 表，都冇 Berachain。唔好開 CCTP。鏈上常見係 Stargate 橋接 USDC.e `0x549943e04f40284185054145c6e4e9568c1d3241`，要同其他 USDC 類合約分開記。

## 小練習（題目 + 參考答案）

**題目：** 團隊準備上架 Berachain。方案係：(1) 充值等以太坊 finalized；(2) gas 用 ETH；(3) 按舊文件將 BGT 當成現行獎勵代幣寫入上架資料；(4) 將 HONEY 同 BUSD 開兩個科目；(5) 用 CCTP 調撥 Berachain USDC；(6) 見到 symbol 係 BUSD 就入帳；(7) getLogs 一次拉 50,000 個塊，失敗就當冇充值。邊啲要改？

**參考答案：**

1. 要改。Berachain 係獨立 L1，按 Berachain 自己狀態同交易所政策確認。
2. 要改。gas 係 **BERA**。原生 BERA 充值睇 `value`。
3. 要改。BGT 已於 2026-07-08 棄用，排放改用 WBERA。
4. 要改。HONEY 改名 BUSD，地址 `0xFCBD14DC51f0A4d49d5E53C2E0950e0bC26d0Dce` 不變，同一個合約一個科目。
5. 要改。Circle CCTP 表冇 Berachain。USDC 路線要另行核實，常見係 Stargate USDC.e。
6. 要改。按合約地址。有仿冒合約 symbol 都顯示 BUSD。
7. 要改。50,000 個塊今次 HTTP 413。要分段重試，失敗唔當空結果。
