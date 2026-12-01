# Linea：Consensys 嘅 zkEVM L2，對 CEX 上架／充提

> 銜接：你已經識 [EVM 兼容鏈接入差異](./evm-compatible-chain-integration-differences.md)、[L2 充值最終性](./l2-deposit-finality.md)、[USDC CCTP](./usdc-cctp-cross-chain-rebalancing.md)、[USDT0](./usdt0-omnichain-listing-deposit.md)，亦溫過幾條 OP Stack／Superchain L2（Ink／World Chain／Unichain／Soneium）。Linea 係 Consensys 孵化嘅 **zkEVM zk-rollup**，用嘅係 Lineth（前稱 Linea Stack）——**唔係** OP Stack，**唔係** Superchain，亦唔能複用 `0x4200…` 預部署。最大陷阱：官方有時會講「ZK 所以可以即時、免費出金」，但官方最終性頁自己寫，**CEX 充值要等 hard finality**；另外 Linea 上嘅 USDC 已由橋接升級成 Circle **原生 USDC**（地址不變），可以走 CCTP，但 domain 係 **11** 而唔係 chainId 59144。

官方（以 2026-12-01 文件為準）：[Connect／網絡參數](https://docs.linea.build/network/build/connect)、[Transaction finality](https://docs.linea.build/network/overview/transaction-finality)、[Contracts](https://docs.linea.build/network/build/contracts)、[Canonical token bridge](https://docs.linea.build/protocol/architecture/bridge/canonical-token-bridge)、[Canonical message service](https://docs.linea.build/protocol/architecture/bridge/canonical-message-service)、[Forced transactions](https://docs.linea.build/protocol/forced-transactions)、[官方 token shortlist](https://github.com/Consensys/linea-token-list)（`linea-mainnet-token-shortlist.json`，寫作日 updatedAt 2026-08-29）。公開主網 Alpha：[L2BEAT milestone 2023-07-12](https://l2beat.com/scaling/projects/linea)。原生 USDC／CCTP：[Circle 公告 2025-03-26](https://www.circle.com/blog/now-live-native-usdc-and-cctp-v2-on-linea)、[USDC 合約表](https://developers.circle.com/stablecoins/usdc-contract-addresses)、[CCTP domains／合約](https://developers.circle.com/cctp/references/contract-addresses)。階段同風險：[L2BEAT Linea](https://l2beat.com/scaling/projects/linea)。USDT0 官方 deployments 頁寫作日**沒有** Linea。

## 人話（從你熟的 CEX）

Linea 係一條 **EVM 等價嘅 zkEVM L2**，由 Consensys 孵化，主網 Alpha 喺 **2023-07-12** 上線。Gas／原生貨幣係 **ETH**（唔係 LINEA 代幣），數據可用性走 **以太坊 L1**（2024-03-26 起用 blob，必要時仍可用 calldata）。對你哋嚟講，某啲對手所已經支援「提到 Linea」，只代表**嗰邊**接咗呢條鏈，唔代表可以複用佢哋嘅充值地址，更唔等於 Linea 上嘅 ETH／USDC 同主網係同一筆餘額。

網絡參數（官方 Connect／最終性頁）：

| | Mainnet | Testnet（Linea Sepolia） |
| --- | --- | --- |
| Chain ID | **59144** | **59141** |
| Parent／finalization layer | Ethereum | Sepolia |
| Gas／Currency | ETH | ETH |
| 出塊／soft finality | 官方寫約 **1 秒** | 同樣架構；以官方測試網為準 |
| 公共 RPC | `https://rpc.linea.build`（官方寫公共 endpoint 可能被限速，建議 Infura 或自建） | `https://rpc.sepolia.linea.build` |
| Explorer | lineascan.build | Lineascan 測試網 |

官方把交易分成兩層最終性，CEX 入帳要跟呢個模型，**唔好數「12 個 1 秒塊」**：

- **Soft finality：** sequencer 已把交易封進 L2 塊，大約 1 秒。官方寫：一旦達到 soft finality，Linea **唔會**再自己撤掉或重排呢筆交易；L1 reorg 據官方說法唔會改已經確認嘅 L2 狀態。呢層夠應用內轉帳／swap 用，**唔夠**做 CEX 入帳。
- **Hard finality：** 覆蓋呢筆交易嘅批次，已喺以太坊上嘅 Linea rollup 合約通過 ZK 證明，而且**包含呢筆證明嘅 L1 塊本身已經被以太坊 finalized**（官方寫兩個 epoch／約 12.8 分鐘）。官方最終性頁明確寫：**CEX 充值同跨層出金要等 hard finality**。寫作日官方數字：中位大約 **2 小時**；計劃改到 30 分鐘內；正常情況下不應超過 **16 小時**。用 RPC 嘅 `finalized` 標籤，唔好用 `latest`。官方亦提醒：喺 Etherscan 讀 `currentL2BlockNumber` 可能稍為領先真正嘅 hard-finalized 高度。

L1／L2 橋合約（官方 Contracts，以太坊主網；唔好同測試網搞亂）：

- `LineaRollup`（rollup ＋ L1 Message Service）：`0xd19d4B5d358258f05D7B411E21A1460D11B0876F`
- L2 Message Service：`0x508Ca82Df566dCD1B0DE8296e70a96332cD644ec`
- L1 Token bridge：`0x051F1D88f0aF5763fB888eC4378b4D8B29ea3319`
- L2 Token bridge：`0x353012dc4a9A6cF55c941bADC267f82004A8ceB9`

原生 ETH 唔走 token bridge，而係經 **canonical message service** 附帶 value。ERC-20 走 lock-and-mint 嘅 canonical token bridge，訊息要等對應 L2 塊 **finalize 之後**先可以在 L1 claim。Claim 係許可制？唔係——官方寫 claim **permissionless**：任何人都可以提交。但「可以 claim」≠ 已經到帳：L2 發起成功只係開始，CEX／金庫要等 hard finality 再認 L1 實收。

官方首頁有「ZK 所以冇七日挑戰期、資金可以即時免費提取」呢類說法，**唔好直接抄進充提政策**。沒有樂觀卷軸嗰種 7 日 challenge，唔等於 1 秒 soft finality 就可以出金或者入 CEX 帳。

鏈風險（L2BEAT，截至 2026-12-01）：Linea 被列為 **Stage 0** ZK rollup。合約**即時升級、無用戶退出窗口**（0 秒 delay）。Sequencer／operator 審查或停機時，L2BEAT 評估為**沒有**可用嘅強制納入機制；proposer 故障時出金會凍結（Cannot withdraw）。兩種情況都寫：若連續 **6 個月**沒有 finalized 塊，Operator 角色先理論上公開，之後先有人可以帶有效證明繼續推進。官方 [Forced transactions](https://docs.linea.build/protocol/forced-transactions) 頁寫嘅 L1 強制送交易係**預期設計，寫作日尚未上線**（2026-07 左右合約已預留欄位，但 gateway 未作為生產機制啟用）——**唔好**把它當成而家嘅逃生門。L2BEAT 亦記過：2025-09-10 停機約 1 小時；2026-09-02 03:12 UTC 至 2026-09-04 11:15 UTC（香港時間 09-02 11:12 至 09-04 19:15）約 **2 日 8 小時**沒有 state update／data submission。上架要把「許可制 sequencer／proposer、即時升級、強制交易尚未上線」寫入鏈風險，大額同 L2→L1 金庫調撥尤其要當成有運營風險。

代幣合約是高頻陷阱（Circle 表 ＋ 官方 shortlist，主網）：

- **USDC（Circle 原生）：** `0x176211869cA2b568f2A7D4EE941E073a821EE1ff`。2025-03-26 Circle 宣布，Linea 係第一條由 Bridged USDC Standard **原地升級**成原生 USDC 嘅鏈，**合約地址不變**。舊整合唔使遷地址，但科目要改成原生 USDC，並且可以走 **CCTP V2**。CCTP domain 係 **11**（**唔係** chainId 59144）。TokenMessengerV2 等 V2 合約地址同多數 EVM 鏈相同（`0x28b5…cf5d` 等），但一定要用 domain 11。官方 native bridge 對 USDC 亦改走 CCTP，而唔係 canonical token bridge。
- **USDT：** 官方 shortlist 嘅 Tether USD 係 canonical-bridge `0xA219439258ca9da29E9Cc4cE5596924745e12B93`（root 係以太坊 USDT）。寫作日 USDT0 官方 deployments **沒有** Linea，唔好發明一條 USDT0 科目，更唔好同呢個 USDT 併科。
- **WETH：** `0xe5D7C2a44FfDDf6b295A15c148167daaAf5Cf34f`（官方標 native）。**唔係** OP Stack 預部署 `0x4200…0006`，唔好抄。
- **LINEA 代幣：** `0x1789e0043623282D5DCc7F213d703C6D8BAfBB04`，官方寫呢個地址在 Linea 同以太坊主網**相同**——係代幣，**唔係** gas。熱錢包要備 ETH。
- 另外還有 canonical 橋接嘅 WBTC、wstETH 等，一律按 `(59144, contract)` 開科，唔好複用以太坊／Base／OP 地址（LINEA 呢個「兩鏈同址」係官方例外，科目仍然要分鏈）。

第三方橋／聚合器（Li.Fi 等）入帳只認**目標鏈、目標合約、CEX 地址上嘅實收淨額**；源鏈 lock／burn 成功 ≠ 已入帳，更唔可以按源鏈金額預入。Native bridge 同「All Bridges」可能係唔同路徑、唔同到帳資產。

費用仍係 L2 執行費 + 發上以太坊嘅 L1 data／blob fee；熱錢包備 **ETH**。公共 RPC 有限速，掃鏈同出金要用自建或生產級供應商，游標跟 `finalized`。

## 面試短答

Linea 係 Consensys 嘅 zkEVM zk-rollup（Lineth／Linea Stack，唔係 OP Stack／Superchain），主網 Alpha 2023-07-12，chainId **59144**（測試網 Linea Sepolia **59141**），gas 係 ETH（唔係 LINEA），DA 走以太坊（blob）。官方最終性：soft 約 1 秒（官方稱 L2 確認後唔會自己再撤），hard 要等 ZK 證明在 L1 被驗證而且該 L1 塊 finalized；官方要 CEX 跟 hard，寫作日中位約 2 小時，正常情況不應超過 16 小時，用 `finalized` 標籤。L1 rollup／訊息合約 `0xd19d…876F`，L2 message service `0x508C…44ec`。冇樂觀卷軸嗰種 7 日挑戰，但「即時出金」係行銷說法，L2 發起 ≠ L1 可花。寫作日 L2BEAT 評為 Stage 0：即時升級、無退出窗口、許可制 sequencer／proposer 故障會令納入或出金停擺，強制交易尚未上線；6 個月無 finalize 先理論上公開 Operator。USDC 已原地升級成 Circle 原生 `0x1762…E1ff`，CCTP domain **11**（唔係 59144）；USDT 用官方 shortlist `0xA219…2B93`，寫作日沒有官方 USDT0。WETH 唔係 `0x4200…0006`。公共 RPC 有限速，唔用於生產。

## 常見追問（連答案）

**Q1：1 秒一塊，係咪 12 個確認就等於主網 12 塊？官方又話唔會 reorg，可唔可以 soft 就入帳？**  
A：唔可以當 CEX 最終性。12 秒只係 sequencer 視角嘅 soft finality。官方最終性頁自己把「CEX deposits」列在 hard finality：要證明上 L1，而且該 L1 塊 finalized。中位約 2 小時，正常情況不應超過 16 小時。亦唔好同 OP Stack 嘅 unsafe／safe／finalized，或者 Base Denim／Flashblocks 預確認混為一談。大額同不可逆操作等 `finalized`。

**Q2：ZK rollup 係咪真係可以即時、免費提到主網？**  
A：相對樂觀卷軸，的確冇 7 日 fraud proof 挑戰期，但仍然要等批次證明、L1 驗證、以太坊最終性，之後仲要 claim。官方中位約 2 小時。L2 發起成功 ≠ 主網已到帳。第三方「幾分鐘到帳」係另一條橋、可能係另一個資產，只認目標鏈實收。

**Q3：點解而家可以開 CCTP？domain 填咩？舊嘅橋接 USDC 點算？**  
A：2025-03-26 起，舊 Bridged USDC 已在同一地址原地升級成 Circle 原生 USDC `0x1762…E1ff`，Circle 主網表有列出。CCTP domain 係 **11**，千萬唔好填 chainId 59144。唔使為「原生」再開第二個 USDC 合約；舊地址就係而家嘅原生。Native bridge 對 USDC 走 CCTP，唔係 canonical token bridge。

**Q4：USDT 同 USDT0？WETH 可唔可以抄 OP Stack？LINEA 係唔係 gas？**  
A：官方 shortlist 嘅 USDT 係 `0xA219…2B93`。寫作日 USDT0 官方 deployments 沒有 Linea，唔好發明或合併。WETH 係 `0xe5D7…f34f`，**唔係** `0x4200…0006`。LINEA 代幣地址官方在 L1 同 Linea 相同，但 gas 仍然係 ETH。

**Q5：Sequencer 停機或者審查時，可唔可以用強制交易出金？**  
A：寫作日官方寫 forced transactions **尚未上線**，只係預期設計。L2BEAT 仍然評 sequencer failure 為 no mechanism、proposer failure 為 cannot withdraw，要等 6 個月無 finalize 先理論上公開 Operator。2026-09 仲出現過約 2 日 8 小時無 state update。唔好把未上線嘅逃生門寫進現行 SOP；大額 L2→L1 要當成有運營風險。

**Q6：公共 RPC 夠唔夠用？可唔可以當 Superchain／複用其他 L2 地址？**  
A：官方寫公共 endpoint 可能被限速，建議 Infura 或自建，生產唔好只打 `https://rpc.linea.build`。Linea 唔係 Superchain，唔能複用 OP／Base／Unichain 嘅代幣地址或充值地址。Sepolia `59141` 嘅合約更不能進主網庫。

## 小練習（題目 + 參考答案）

**題目：** 產品要上 Linea。方案係：(1) 當佢係 Superchain／OP Stack，複用 Base 嘅 USDC、USDT 同 WETH（`0x4200…0006`）地址；(2) 開 CCTP，但 domain 填 chainId 59144，另外再部署一個「原生 USDC」科目，舊橋接地址當廢址；(3) 充值確認用「12 個 L2 塊」（12 秒），因為官方話 soft finality 之後唔會 reorg；用戶在 Linea 發起原生橋出金後即刻在主網入帳，理由係「ZK 冇七日挑戰」；(4) SOP 寫 sequencer 審查時改走 L1 forced transaction；(5) 掃鏈同出金都打去 `https://rpc.linea.build`。邊啲要拒？點改？

**參考答案：**

- **拒 Superchain／複用地址：** 資產鍵係 `(59144, contract)`。USDC 用原生 `0x1762…E1ff`，USDT 用 `0xA219…2B93`，WETH 用 `0xe5D7…f34f`。唔係 OP／Base 地址，WETH 更唔係 `0x4200…0006`。LINEA 唔係 gas。
- **CCTP 要改對：** 可以開 CCTP，domain 係 **11**，唔係 59144。舊 USDC 地址已原地升級，唔好再開第二個原生科目。寫作日沒有官方 USDT0。
- **拒 12 秒入帳同 L2 發起即入主網帳：** 跟官方 hard finality／`finalized`；中位約 2 小時，正常不應超過 16 小時。冇 7 日挑戰 ≠ 即時可花。把 Stage 0、即時升級、無退出窗口寫入風險評估。
- **拒把尚未上線嘅 forced tx 當 SOP：** 官方標明未 live；現行仍然依賴許可制 operator。2026-09 嘅 2 日 8 小時停擺要當成真實運營風險。
- **拒公共 RPC 做生產：** 有限速。用自建／生產供應商，游標跟 `finalized`，唔好用 explorer 上可能領先嘅 `currentL2BlockNumber` 當最終值。
- **回歸：** Linea Sepolia 地址不能進主網庫；對手所已支援 ≠ 可借用充值地址；第三方橋只認目標鏈實收；熱錢包備 ETH。
