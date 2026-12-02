# Scroll：zkEVM L2，對 CEX 上架／充提

> 銜接：你已經識 [EVM 兼容鏈接入差異](./evm-compatible-chain-integration-differences.md)、[L2 充值最終性](./l2-deposit-finality.md)、[USDC CCTP](./usdc-cctp-cross-chain-rebalancing.md)、[USDT0](./usdt0-omnichain-listing-deposit.md)，亦剛溫過 Linea、Soneium、Unichain 等 L2。Scroll 同樣係 **zkEVM zk-rollup**，但**唔係** OP Stack／Superchain，亦**唔係** Linea 嘅 Lineth／Linea Stack——唔能複用 `0x4200…` 預部署，更唔能複用 Linea 嘅 USDC／WETH 地址。最大陷阱有三個：(1) 官方把交易分成 Confirmed／Committed／Finalized，**只有 Finalized 先有絕對保證**；(2) Scroll 上嘅 USDC 係官方 token-list 嘅**橋接** USDC，Circle 主網表同 CCTP domain 表寫作日**都沒有** Scroll，唔好比照 Linea 開 CCTP；(3) Scroll Sepolia 已於 **2026-07-30 之後關網**，測試網 RPC／合約不能進主網庫。

官方（以 2026-12-02 文件為準）：[Developer FAQ／網絡參數](https://docs.scroll.io/en/developers/)、[Scroll Contracts](https://docs.scroll.io/en/developers/scroll-contracts/)、[Transaction life cycle](https://docs.scroll.io/en/technology/chain/transactions/)、[Ethereum & Scroll Differences](https://docs.scroll.io/en/developers/ethereum-and-scroll-differences/)（含 DarwinV2 最多 17 塊 reorg）、[Deposit Gateways](https://docs.scroll.io/en/technology/bridge/deposit-gateways/)、[Withdraw Gateways](https://docs.scroll.io/en/technology/bridge/withdraw-gateways/)、[Enforced transactions](https://docs.scroll.io/en/developers/l1-and-l2-bridging/enforced-transactions/)、[Transaction Fees](https://docs.scroll.io/en/developers/transaction-fees-on-scroll/)、[Euclid Upgrade](https://docs.scroll.io/en/technology/overview/scroll-upgrades/euclid-upgrade/)、[Upgrades／timelock](https://docs.scroll.io/en/technology/overview/scroll-upgrades/)、[官方 token-list](https://github.com/scroll-tech/token-list)（`scroll.tokenlist.json`，檔案 timestamp 2026-02-06）。主網宣布：[Founder letter 2023-10-17](https://scroll.ghost.io/founder-letter/)。原生 USDC／CCTP：[Circle USDC 合約表](https://developers.circle.com/stablecoins/usdc-contract-addresses)、[CCTP domains／合約](https://developers.circle.com/cctp/references/contract-addresses)（寫作日都**沒有** Scroll）。USDT0 官方 [deployments](https://docs.usdt0.to/technical-documentation/deployments) 寫作日**沒有** Scroll。階段同風險：[L2BEAT／ETHBEAT Scroll](https://l2beat.com/scaling/projects/scroll)。驗證器緊急修復：[官方論壇 2026-11-10](https://forum.scroll.io/t/report-scroll-mainnet-emergency-upgrade-on-2026-11-10/1586)。

## 人話（從你熟的 CEX）

Scroll 係一條 **EVM 等價嘅 zkEVM L2**（官方稱 fully EVM-equivalent，部分 opcode 仍有差異），用 validity proof 結算到以太坊。團隊 2023-10-17 宣布主網上線；L2BEAT 記錄嘅 L1 rollup 活動由 2023-10-08 16:25 UTC 起。Gas／原生貨幣係 **ETH**（唔係 SCR 代幣），數據可用性走 **以太坊 blob**（Bernoulli 升級 2024-04-29 起）。對你哋嚟講，對手所已經支援「提到 Scroll」，只代表**嗰邊**接咗呢條鏈，唔代表可以複用佢哋嘅充值地址，更唔等於 Scroll 上嘅 ETH／USDC 同主網係同一筆餘額。

網絡參數（官方 Developer FAQ／Contracts）：

| | Mainnet | Scroll Sepolia（已關） |
| --- | --- | --- |
| Chain ID | **534352** | **534351**（歷史參考） |
| Parent／finalization layer | Ethereum | 曾用 Sepolia |
| Gas／Currency | ETH | ETH |
| 出塊 | 官方：正常約 **3 秒**；繁忙時塊滿就封，動態出塊 | 已關網 |
| 公共 RPC | `https://rpc.scroll.io/`（官方另外指向 ChainList 供應商同自建節點） | `https://sepolia-rpc.scroll.io/` **已停回應** |
| Explorer | scrollscan.com | 歷史參考 |

**Scroll Sepolia 已於 2026-07-30 之後關網**：官方寫 RPC、橋同網絡都不再出塊，合約地址只留作歷史參考，**唔好用於新工作**，更唔好寫進主網充提庫。舊嘅 chainId `534353`（更早測試網）同樣不能進主網。

官方把交易生命週期分成三層，CEX 入帳要跟呢個模型，**唔好數「17 個 3 秒塊」就算完**：

- **Confirmed：** 交易已被 sequencer 執行並打進 L2 塊。呢層只係 sequencer 視角，官方 [Differences](https://docs.scroll.io/en/developers/ethereum-and-scroll-differences/) 寫，由 DarwinV2 起**最大 reorg 深度係 17 塊**；過咗呢個深度排序理論上唔會再改，但同一段亦寫：**唯一絕對保證係 Finalized**（證明已交上 L1）。
- **Committed：** 包含呢筆交易嘅 batch，其資料已用 commit 交易交上 L1，而且**呢筆 L1 commit 本身已經 finalized**。此時你可以單靠 L1 資料重建 L2 狀態，但**尚未**通過 validity proof。歷史教訓：L2BEAT 記過 2024-07-05 為修壓縮 bug，**55 個已經 committed 嘅 batch 被 revert**——所以 Committed ≠ 不可逆。
- **Finalized：** 呢個 batch 嘅 validity proof 已在 L1 驗證，而且**finalize 交易本身已在 L1 finalized**。官方寫，此時交易先成為 Scroll L2 鏈嘅 canonical 部分。CEX 入帳、不可逆出金、L2→L1 認款都應該等呢一層。RPC 用 `finalized`，唔好用 `latest`。

官方主網文件**沒有**公佈固定嘅 Finalized SLA。Scroll SDK FAQ 用過「大約 1 分鐘組 batch、約 50 分鐘 finalize」做說明，而且係 2024-06 左右、面向 **SDK 鏈參數** 嘅例子——**唔好當成而家主網保證**。證明同組 batch 嘅節奏會變，只能跟 L1 上嘅 finalize 狀態。

L1／L2 合約（官方 Contracts，以太坊主網／Scroll 主網；唔好同已關嘅 Sepolia 搞亂）：

- L1 Rollup（`ScrollChain`）：`0xa13BAF47339d63B743e7Da8741db5456DAc1E556`
- L1 Gateway Router：`0xF8B1378579659D8F7EE5f3C929c2f3E332E41Fd6`
- L2 Gateway Router：`0x4C0926FF5252A435FD19e10ED15e5a249Ba19d79`
- L1 Scroll Messenger：`0x6774Bcbd5ceCeF1336b5300fb5186a12DDD8b367`
- L2 Scroll Messenger：`0x781e90f1c8Fc4611c9b7497C3B47F99Ef6969CbC`
- L1 ETH Gateway：`0x7F2b8C31F88B6006c382775eea88297Ec1e3E905`
- L2 ETH Gateway：`0x6EA73e05AdC79974B931123675ea8F78FfdacDF0`
- L1 Message Queue V2（Euclid 之後用）：`0x56971da63A3C0205184FEF096E9ddFc7A8C2D18a`
- 舊 L1 Message Queue（官方標 deprecated from Euclid）：`0x0d7E906BD9cAFa154b048cFa766Cc1E54E39AF9B`
- L2 WETH 預部署：`0x5300000000000000000000000000000000000004`
- L2 Gas Price Oracle：`0x5300000000000000000000000000000000000002`

L1→L2 入金：用戶在 L1 gateway／messenger 鎖資產，訊息入 `L1MessageQueue`，sequencer 再喺 L2 出一筆 **`L1MessageTx`（type `0x7E`）** 去 `relayMessage`／`finalizeDeposit*`。呢類交易冇簽名（L1 已驗證過）、唔再付 L2／L1 data fee（費用已在 L1 付）。注意：`QueueIndex` 唔等於 sender 嘅 `Nonce`，但官方寫 sender nonce 仍然會 +1。對 CEX 嚟講：L1 鎖倉成功 ≠ L2 已到帳，L2 見到 Confirmed 都仲唔等於 Finalized。

L2→L1 出金：L2 gateway 把訊息寫入 `L2MessageQueue` 嘅 Withdraw Trie；呢個 root 連同 L2 state root 一齊在 L1 finalize。之後任何人都可以用 Merkle inclusion proof 在 L1 執行 claim。冇樂觀卷軸嗰種 7 日 fraud proof 挑戰，但「ZK 所以即時出金」仍然係行銷說法：L2 發起成功 ≠ L1 可花，要等對應 batch **Finalized** 再認 L1 實收。

強制納入：官方有 `EnforcedTxGateway`，EOA 可以從 L1 發起、L2 嘅 `msg.sender` 仍係同一個地址，用來在 sequencer 無回應時出金或呼叫 L2 合約。Euclid（主網 2025-04-16／04-22）亦引入 permissionless batch submission。L2BEAT 寫作日評估：強制納入可以等最多 **7 日**；proposer 故障時用戶可以自己用開源 prover 交證明。呢啲係逃生門，**唔係**日常出金路徑，亦唔保證 7 日內一定完結。

鏈風險（L2BEAT／ETHBEAT，截至 2026-12-02）：Scroll 被列為 **Stage 0** ZK rollup。Exit window 評為 **None**：合約**即時可升級**，用戶沒有退出窗口。Sequencer failure 評 Self sequence（最多 7 日延遲）；Proposer failure 評 Self propose。2025-04-24 Euclid 一度靠權限同 enforced batch mode 升到 Stage 1；但 **2026-06-01** 獨立 9-of-12 Security Council 被換成團隊 **3-of-4 admin multisig**，重新跌回 Stage 0。官方升級頁仍列出兩週 timelock 路徑（L1 Scroll Multisig `0xEfc9D1096fb65c832207E5e7F13C2D1102244dbe`、L1 Timelock `0x1A658B88fD0a3c82fa1a0609fCDbD32e7dd4aB9C`），但 L2BEAT 寫緊急 timelock **無執行延遲**，而且 6 月之後由呢個團隊 admin 控制——上架要把「即時升級、無退出窗口、許可制運營、7 日強制納入」寫入鏈風險，大額同 L2→L1 金庫調撥尤其要當成有升級／運營風險。

近期驗證器事件（官方論壇，2026-11-10）：白帽報告 `ZkEvmVerifierPostFeynman` 可以把 caller 提供嘅 proof 前綴當 selector，令舊嘅有效證明被接受做新嘅 public input，從而 finalize **任意 state root 同 withdraw root**。利用條件係許可制 prover，或者 7 日無 finalize 之後先打開嘅 enforced batch mode。官方寫已核實**未被利用**（enforced mode 從未打開，748 筆 finalize 都係常規證明），並註冊新 verifier `0xb15417122fB6E853d84e498517268d33d7301e74`。面試同運營都要記：ZK Finalized 仍然假設 verifier 合約正確；CEX 要監控緊急升級同異常 finalize，唔好以為「有證明就絕對安全」。

代幣合約是高頻陷阱（官方 token-list 主網 `chainId 534352`，檔案 timestamp 2026-02-06；再對 Circle／USDT0 表，以 2026-12-02 為準）：

- **USDC：** 官方 token-list `0x06eFdBFf2a14a7c8E15944D1F4A48F9F95F663A4`（6 decimals），係原生橋橋接資產。寫作日 Circle 主網 USDC 表**沒有** Scroll，CCTP 合約／domain 表亦**沒有** Scroll——**唔好**當 Circle 原生 USDC，**唔好**開 CCTP，更唔好把 chainId 534352 填成 domain。第三方橋可能帶到另一個 USDC 合約，入帳只認目標鏈、目標合約、CEX 地址上嘅實收淨額。
- **USDT：** 官方 token-list `0xf55BEC9cafDbE8730f096Aa55dad6D22d44099Df`（6 decimals）。寫作日 USDT0 官方 deployments **沒有** Scroll，唔好發明一條 USDT0 科目，更唔好同呢個 USDT 併科。
- **WETH：** 官方預部署／token-list `0x5300000000000000000000000000000000000004`。**唔係** OP Stack 嘅 `0x4200000000000000000000000000000000000006`，亦唔係 Linea 嗰個 WETH，唔好抄。
- **WBTC／wstETH／DAI：** `0x3C1BCa5a656e69edCD0D4E36BEbb3FcDAcA60Cf1`、`0xf610A9dfB7C89644979b4A0f27063E9e7d7Cda32`、`0xcA77eB3fEFe3725Dc33bccB54eDEFc3D9f764f97`。一律按 `(534352, contract)` 開科。
- **SCR：** 係管治／生態代幣，**唔係** gas。官方 Contracts 頁同 token-list 未把它列作預部署或橋接清單；要上架先用官方公告核對合約，熱錢包仍然要備 **ETH**。

第三方橋／聚合器入帳只認**目標鏈、目標合約、CEX 地址上嘅實收淨額**；源鏈 lock／burn 成功 ≠ 已入帳，更唔可以按源鏈金額預入。Native bridge 同第三方路徑可能係唔同資產。

費用係 L2 執行費 + L1 data／blob fee，全部用 **ETH**。官方係改過嘅 EIP-1559：sequencer 按 L1 base fee 定 L2 base fee，**ETH 唔會燒**。L1 發起嘅交易唔收 L1 data fee。估 L1 fee 用 L2 預部署 `L1GasPriceOracle` `0x5300…0002` 嘅 `getL1Fee`。公共 RPC 可以連，但掃鏈同出金應用自建或生產級供應商；游標跟 `finalized`。Euclid 之後一筆 L1 commit 可以帶多個 batch，indexer 唔能假設 1 tx = 1 batch。

## 面試短答

Scroll 係 zkEVM zk-rollup（官方稱 EVM-equivalent，唔係 OP Stack／Superchain），2023-10-17 宣布主網，chainId **534352**（測試網 Scroll Sepolia **534351** 已於 2026-07-30 之後關網），gas 係 ETH（唔係 SCR），DA 走以太坊 blob。官方最終性分三層：Confirmed（已入 L2 塊）、Committed（batch 資料已在 L1 finalized）、Finalized（validity proof 已在 L1 驗證且該 L1 finalize 交易 finalized）。DarwinV2 起最大 reorg 17 塊，但官方寫**唯一絕對保證係 Finalized**；2024-07-05 曾 revert 55 個已 committed batch，所以唔能在 Committed 入帳。L1 `ScrollChain` `0xa13B…E556`，L1／L2 Gateway Router `0xF8B1…1Fd6`／`0x4C09…9d79`。冇樂觀卷軸 7 日挑戰，但 L2 發起 ≠ L1 可花。寫作日 L2BEAT 評為 Stage 0：即時升級、無退出窗口；2026-06-01 獨立 Security Council 換成團隊 3-of-4 admin。強制納入最多約 7 日。2026-11-10 官方修復 verifier 選擇器漏洞（可令舊證明對新 public input 通過），並稱未被利用——ZK 最終性仍取決於 verifier 正確。USDC 係橋接 `0x06eF…63A4`，Circle／CCTP 表沒有 Scroll；USDT 用 token-list `0xf55B…99Df`，寫作日沒有官方 USDT0。WETH 係 `0x5300…0004`，唔係 `0x4200…0006`。Sepolia 地址同 RPC 不能進主網庫。

## 常見追問（連答案）

**Q1：官方話最多 reorg 17 塊，3 秒一塊，係咪等 17 個確認就可以入帳？Committed 係咪已經夠穩？**  
A：唔可以。17 塊只係官方寫嘅最大 reorg 深度，同一頁明確寫唯一絕對保證係 Finalized（證明已上 L1）。Committed 只代表資料已在 L1，證明尚未通過；2024-07-05 就曾 revert 55 個已 committed batch。CEX 入帳用 `finalized`，大額同不可逆操作尤其唔好用 `latest` 或者「17 個 L2 塊」。

**Q2：ZK rollup 係咪可以即時、免費提到主網？強制交易係咪日常逃生門？**  
A：相對樂觀卷軸，的確冇 7 日 fraud proof 挑戰期，但仍然要等 batch 證明、L1 驗證、以太坊最終性，之後仲要在 L1 claim。L2 發起成功 ≠ 主網已到帳。官方沒有公佈固定主網 finalize 時限。`EnforcedTxGateway` 同 permissionless batch 係給 sequencer／proposer 停擺時用，L2BEAT 寫強制納入最多可等 7 日，而且要自己出 ZK 證明先推進狀態，唔好寫成「7 日內一定到帳」嘅 SOP。

**Q3：可唔可以好似 Linea 噉開 CCTP？USDC／USDT 用邊個地址？**  
A：唔可以照抄 Linea。寫作日 Circle 原生 USDC 表同 CCTP domain 表都沒有 Scroll，官方 token-list 嘅 USDC `0x06eF…63A4` 係橋接資產，唔好當原生，更唔好把 534352 填成 CCTP domain。USDT 用 token-list `0xf55B…99Df`；USDT0 官方 deployments 沒有 Scroll，唔好發明或合併科目。第三方橋只認目標鏈實收淨額。

**Q4：WETH 可唔可以抄 OP Stack 或者 Linea？SCR 係唔係 gas？**  
A：WETH 係預部署 `0x5300…0004`，**唔係** `0x4200…0006`，亦唔係 Linea 嗰個。SCR 係代幣，唔係 gas；熱錢包要備 ETH。官方 Contracts 頁同 token-list 未列 SCR 預部署，上架要另核官方公告。

**Q5：2026-11-10 嗰次 verifier 修復，對 CEX 有咩含義？而家仲係咪 Stage 1？**  
A：漏洞可以令舊證明對新嘅 state／withdraw root 通過，理論上能把錯嘅根 finalize。官方稱未被利用，並已換新 verifier。呢件事說明：Finalized 仍然信任 L1 verifier 合約。CEX 要盯緊急升級、異常 finalize、以及 7 日無 finalize 會唔會打開 enforced batch mode。另外，Scroll 喺 Euclid 一度到過 Stage 1，但 2026-06-01 換走獨立 Security Council 之後，L2BEAT 寫作日係 Stage 0，即時可升級、無退出窗口。

**Q6：公共 RPC 夠唔夠用？可唔可以當 Superchain／複用其他 L2 地址？Sepolia 仲用得唔得？**  
A：官方公開 RPC 係 `https://rpc.scroll.io/`，另外建議 ChainList 供應商或自建；生產掃鏈／出金唔好只打一條公共 endpoint。Scroll 唔係 Superchain，唔能複用 OP／Base／Linea 嘅代幣或充值地址。Sepolia 已於 2026-07-30 之後關網，RPC 停回應，測試網合約只係歷史參考，絕對不能進主網庫。Euclid 之後一筆 L1 commit 可以帶多個 batch，indexer 要跟新事件，唔好用已棄用嘅舊 Message Queue。

## 小練習（題目 + 參考答案）

**題目：** 產品要上 Scroll。方案係：(1) 當佢係 Superchain／OP Stack，複用 Base 嘅 USDC、USDT 同 WETH（`0x4200…0006`），或者直接用 Linea 嗰套地址同 CCTP domain 11；(2) 開 CCTP，domain 填 chainId 534352，把官方 token-list 嘅 USDC 當廢址，另開一個「原生 USDC」科目；(3) 充值確認用「17 個 L2 塊」（約 51 秒），因為官方寫最大 reorg 17 塊；或者在 Committed 就入帳，理由係資料已經上咗 L1；(4) 用戶在 Scroll 發起原生橋出金後即刻在主網入帳，理由係「ZK 冇七日挑戰」；(5) SOP 寫 sequencer 審查時 7 日內一定可以用 forced tx 出金；(6) 掃鏈同出金都打去 `https://rpc.scroll.io/`，並且把 Scroll Sepolia（534351）嘅橋接 USDC 地址一併寫進主網庫，當備用。邊啲要拒？點改？

**參考答案：** 全部都要拒，改法如下。

1. Scroll **唔係** OP Stack／Superchain，亦唔係 Linea。WETH 用預部署 `0x5300000000000000000000000000000000000004`；USDC／USDT 用官方 token-list 主網地址 `0x06eFdBFf2a14a7c8E15944D1F4A48F9F95F663A4`、`0xf55BEC9cafDbE8730f096Aa55dad6D22d44099Df`，按 `(534352, contract)` 開科，唔好抄 Base／Linea。
2. 寫作日 Circle USDC 表同 CCTP 表都沒有 Scroll，**唔好開 CCTP**，更唔好把 534352 當 domain，亦唔好把橋接 USDC 當廢址另造「原生」科目。
3. 17 塊只係最大 reorg 深度，官方寫唯一絕對保證係 **Finalized**。Committed 都唔夠：2024-07-05 曾 revert 55 個已 committed batch。充值跟 `finalized`，等 proof 上 L1 而且該 L1 塊 finalized。
4. 冇 7 日挑戰 ≠ 即時到主網。L2 發起後要等 batch Finalized，再用 Merkle proof 在 L1 claim，只認 L1 實收。
5. Forced tx／permissionless batch 係逃生門，L2BEAT 寫最多可等 7 日，仲要有人交證明；唔好寫成「7 日內一定到帳」。同時要把 Stage 0、即時升級、2026-06-01 Security Council 被換走、同 2026-11-10 verifier 修復寫進鏈風險。
6. 公共 RPC 只適合連通性，生產用自建或生產級供應商，游標跟 `finalized`。**Scroll Sepolia 已關網**，534351／舊測試網地址絕對不能進主網庫。
