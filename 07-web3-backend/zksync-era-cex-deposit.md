# ZKsync Era：ZK Stack 嘅 EraVM L2，對 CEX 上架／充提

> 銜接：你已經識 [EVM 兼容鏈接入差異](./evm-compatible-chain-integration-differences.md)、[L2 充值最終性](./l2-deposit-finality.md)、[USDC CCTP](./usdc-cctp-cross-chain-rebalancing.md)、[USDT0](./usdt0-omnichain-listing-deposit.md)，亦溫過 Linea、Scroll，同幾條 OP Stack／Superchain L2。ZKsync Era 係 Matter Labs 嘅 **ZK rollup**，跑喺 **EraVM**（ZK 優化 VM，唔等於原裝 EVM，亦**唔係** OP Stack／Superchain／Linea Stack），主網 chainId **324**。最大陷阱有四：官方最終性／出金延遲文仲會寫「約 3 小時」，但 **ZIP-17 之後 Era 嘅 execution delay 最少 24 小時**；Circle **有原生 USDC，但寫作日 CCTP 表沒有 Era**，唔好發明 domain；L2 上仲有橋接 **USDC.e**，唔能同原生 USDC 併科；官方已宣布 **EraVM 將會退役、過渡去 Atlas**，合約／協議資金要跟官方後續步驟，唔好當一勞永逸。

官方（以 2026-12-05 文件為準）：[Network details／RPC](https://docs.zksync.io/zksync-network/zksync-era/network-details)、[Finality](https://docs.zksync.io/zksync-protocol/rollup/finality)、[Withdrawal delay](https://docs.zksync.io/zksync-protocol/security/withdrawal-delay)、[Bridging assets](https://docs.zksync.io/zksync-protocol/rollup/bridging-assets)、[ZKsync Chain addresses](https://docs.zksync.io/zksync-protocol/contracts/l1-contracts/zk-chain-addresses)、[L1 contracts](https://docs.zksync.io/zksync-network/environment/l1-contracts)、[Transaction lifecycle](https://docs.zksync.io/zksync-protocol/era-vm/transactions/transaction-lifecycle)、[L1↔L2 communication](https://docs.zksync.io/zksync-protocol/era-vm/transactions/l1_l2_communication)、[EVM Interpreter](https://docs.zksync.io/zksync-protocol/era-vm/evm-interpreter/overview)。時間線同風險：[Hardening EraVM（2026-09-04）](https://www.zksync.io/blog/eravm-security-update)、[ZIP-17 生效通知（2026-10-02）](https://forum.zknation.io/t/update-on-zip-17-zksync-era-execution-delay-increasing-to-24-hours/1152)、[測試網改 chain 312（2026-11-20）](https://www.zksync.io/blog/zksync-era-testnet-chain-312)。代幣：[Circle USDC 合約表](https://developers.circle.com/stablecoins/usdc-contract-addresses)、[Circle 原生 USDC on ZKsync 說明](https://www.circle.com/blog/what-you-need-to-know-native-usdc-on-zksync)、[CCTP 支援鏈／domain](https://developers.circle.com/cctp/concepts/supported-chains-and-domains)、[USDT0 deployments](https://docs.usdt0.to/api/deployments)。階段同風險：[L2BEAT ZKsync Era](https://l2beat.com/scaling/projects/zksync-era)。

## 人話（從你熟的 CEX）

ZKsync Era 係一條 **ZK rollup L2**，用 **ZK Stack**，執行環境係 **EraVM**。官方 hardening 文把 Era 嘅 Alpha 放在 **2023 年 3 月**。Gas／原生貨幣係 **ETH**（唔係 ZK 代幣），數據可用性走 **以太坊 L1**（state diff，可用 blob 或 calldata）。對你哋嚟講，對手所已經「提到 zkSync／ZKsync Era」，只代表**嗰邊**接咗 chainId 324，唔代表可以複用佢哋嘅充值地址，更唔等於 Era 上嘅 ETH／USDC 同主網係同一筆餘額。其他 Elastic／ZK Stack 鏈即使共用 L1 Bridgehub，都係**另一條 chainId、另一本帳**。

網絡參數（官方 Network details）：

| | Mainnet | 現行測試網（ZKsync Era Testnet） | 舊測試網（ZKsync Era Sepolia） |
| --- | --- | --- | --- |
| Chain ID | **324** | **312** | **300**（Deprecated） |
| L1 | Ethereum | Ethereum Sepolia（11155111） | Ethereum Sepolia |
| Gas／Currency | ETH | ETH | ETH |
| 公共 RPC | `https://mainnet.era.zksync.io` | `https://rpc.zksync-era-testnet.zksync.dev` | `https://sepolia.era.zksync.dev` |
| Explorer | explorer.zksync.io | block-explorer.zksync-era-testnet.zksync.dev | sepolia.explorer.zksync.io |

官方 2026-11-20 宣布：chain **312** 取代已無法跟主網升級嘅 Sepolia 測試網 **300**；**只影響測試網，主網 324 不受影響**。官方 Network details 寫作日把 300 標為 Deprecated，**shutdown date December 11, 2026**（未寫具體時刻）。關網後 `sepolia.era.zksync.dev` 會改為服務 312，仲用舊 hostname 配 chainId 300 會斷。兩條測試網**沒有互橋**，合約同餘額唔遷移。**300／312 嘅合約絕對不能進主網庫**。官方「ZKsync Chain addresses」頁寫作日仲列出 300 嘅測試網合約，唔好抄去 312；312 嘅 L1 地址要以 11-20 公告為準：

- L1 Bridgehub：`0xF49C690785b9fE5261d786237348A66896e2F477`
- L1 diamond proxy：`0xbB94d8F4080d5CD34d6215399f26771990f38A1d`
- L1 shared bridge：`0x2B64aa3d5AEcA9AC4BbF04a48d671da7d6909C03`

最終性唔好數「幾個 L2 塊」，亦**唔好再抄官方 Finality 頁嗰句「全程大約 3 小時」做而家嘅 SLA**。官方把流程拆成：組 batch（文案寫一般幾分鐘）→ commit 上 L1 → 出證明（文案寫大約一小時）→ 提交證明 → **execution delay 之後**先 `execute`／finalize。交易狀態（lifecycle 頁）係 `Pending` → `Included`（已入 L2 塊，但 batch 尚未 commit）→ `Verified`（batch 已在 L1 **commitment + execution**）或 `Failed`。RPC `zks_getBlockDetails` 仲可以睇 `committed`／`proven`／`executed`。官方同時提供「即時確認」：UI／API 會好快顯示、資產可以喺 L2 上繼續花——呢層只係 **soft confirmation**，**不夠 CEX 入帳**。

出金延遲係關鍵變更。官方 Withdrawal delay 頁仍然用 ZIP-4 嘅說法：最低一度由 21 小時減到 **3 小時**，而且 3 小時只係最低、唔保證準時（組 batch／證明／聚合仲可以再加 1–2 小時）。但 **ZIP-17 已通過並執行**：Matter Labs 2026-10-02 通知，ZKsync Era 由 **2026-10-07 13:00 UTC**（香港時間 **21:00**）起，execution delay 由 3 小時加到 **24 小時**。含義（以官方通知為準）：

- L2→L1 訊息（包括官方橋出金）最少要 **24 小時**先可以在以太坊 finalize，而唔係 3 小時。
- 24 小時係**最低**，唔係保證；實際仲要等證明同聚合，可以更長。
- **已 commit 但未 execute 嘅 batch 都跟新延遲**。
- **Era 上嘅交易處理、包括從以太坊嘅入金，唔受呢個 24 小時影響**。其他 EraVM 鏈要自己決定，冇改就仍係 3 小時預設——**唔好把 24 小時套去所有 ZK Stack 鏈**。

所以 CEX 政策要分開兩條路徑：

- **用戶在 Era 上轉去 CEX 充值地址（L2 轉帳）：** `Included`／即時確認不夠。大額同不可逆入帳，應等對應 batch **executed**，而且包含呢筆 execute 嘅 **L1 塊本身 finalized**。用 `finalized` 游標，唔好用 `latest`。
- **L2→L1 金庫調撥／用戶提到主網：** L2 發起成功 ≠ 主網可花。要等 batch executed（最少 24 小時）再在 L1 `finalizeWithdrawal`（任何人都可以提交 inclusion proof）。官方提醒：L1 到帳多數係 BridgeHub 嘅 **internal transaction**，Etherscan 普通 Transactions 列表可能睇唔到。

主網 L1 合約（官方 Chain addresses ＋ 官方主網 RPC `zks_getBridgehubContract`／`zks_getMainContract`／`zks_getBridgeContracts`，2026-12-05）：

- DiamondProxy／主合約（亦即 Era 喺官方 CTM 下嘅 chain 合約）：`0x32400084c286cf3e17e7b677ea9583e60a000324`
- Bridgehub：`0x303a465B659cBB0ab36eE643eA362c509EEb5213`
- Shared Bridge（官方地址表）：`0xD7f9f54194C633F36CCD5F3da84ad4a1c38cB2cB`
- L1AssetRouter（RPC 回傳嘅 `l1SharedDefaultBridge`）：`0x8829AD80E425C646DAB305381ff105169FeEcE56`
- L1NativeTokenVault：`0xbeD1EB542f9a5aA6419Ff3deb921A372681111f6`
- 官方 CTM：`0xc2eE6b6af7d616f6e27ce7F4A451Aedc2b0F5f5C`
- L1 預設 ERC-20 bridge（RPC `l1Erc20DefaultBridge`）：`0x57891966931Eb4Bb6FB81430E6cE0A03AAbDe063`
- L2 預設 shared／ERC-20 bridge（系統合約）：`0x0000000000000000000000000000000000010003`
- L2 legacy shared bridge：`0x11f943b2c77b743ab90f4a0ae7d5a4e7fca3e102`

官方寫：L2 代幣地址**一定同** L1 原合約唔同。預設橋只保證標準 ERC-20 行為，rebase／怪幣唔好假設可原樣橋。L1→L2 係 lock + 優先隊列上嘅 L1 交易，喺 L2 mint；如果 L2 部分失敗，可以證明失敗再叫橋退回 L1 資金——所以 **L1 鎖倉成功 ≠ L2 已入帳**。用戶可經 L1 請優先交易做審查抵抗，但 L2BEAT 寫作日評估係 **Enqueue via L1**：可以入 L1 隊列，**唔能強制** sequencer 一定處理；sequencer 停處理隊列就係對所有人停。呢個係逃生設計，**唔係**日常出金 SLA。

EraVM 唔係原裝 EVM。官方有 **EVM Bytecode Interpreter**，可以跑未重編譯嘅 EVM bytecode，但底層仍係 EraVM；部分 opcode（如 `CALLCODE`、`SELFDESTRUCT`）唔支援，EVM↔EraVM 之間冇 `delegatecall`，解釋執行費可能高 1.5x–4x。CEX 出金／掃鏈唔好寫死 gas 21000。ZKsync 有**原生 AA 同 paymaster**（EIP-712 交易類型 `0x71`／113），**唔等於** ERC-4337 EntryPoint；入帳仍然只認目標地址上嘅 native value／ERC-20 `Transfer` 實收，唔好拿 paymaster／自訂簽名交易當入帳憑證。官方仲寫：Era **冇 priority fee 概念**，`maxPriorityFeePerGas` 建議設 0。

鏈風險（L2BEAT，截至 2026-12-05）：Era 被列為 **Stage 0** ZK rollup。緊急路徑（EmergencyUpgradeBoard／而家叫 Instant Upgrade）**可以即時升級、無退出窗口**；常規升級大約 5 日延遲。Sequencer 故障時只有 L1 隊列、不能強制納入；proposer 故障時出金會凍，要靠治理換 proposer。L2BEAT 亦寫：validator 可以唔批准 execute、operator 可無延遲加 TransactionFilterer、chain admin 可無延遲暫停 L1 隊列。里程碑：2026-11-20 **ZIP-19 解散 Guardians**，升級角色改由 ZK Foundation Multisig 接手。Liveness：2026-11-04 11:42 UTC 至 2026-11-05 12:15 UTC（香港時間 11-04 19:42 至 11-05 20:15）約 **1 日沒有 state update**（平時平均約 56 分鐘一次）。上架要把「Stage 0、即時升級、許可制 operator、24 小時出金延遲、EraVM→Atlas 過渡」寫入鏈風險。

EraVM 退役（官方 2026-09-04）：**未來六個月內**，跑 EraVM 嘅鏈會**開始**過渡；繼承者係 **ZKsync Atlas**（ZKsync OS），新協議開發改喺嗰邊。當時官方寫：普通 EOA 錢包裡嘅資金**暫時唔使做**；**智能合約**裡嘅資金（多簽、smart account、DEX／借貸存款等）**將會要行動**，確切步驟同日期會喺官方頻道公佈（@zksync、ZKsync blog、ZK Nation forum）。CEX 要盤點合約錢包、充值合約、協議內庫存，訂過渡 runbook，跟官方公告，**唔好**把「EOA 暫時唔使郁」理解成永遠唔使遷，更唔好同已經跑 Atlas 嘅鏈混為同一套最終性／延遲。

代幣合約是高頻陷阱（Circle 表 ＋ 官方 explorer，主網 324）：

- **USDC（Circle 原生）：** `0x1d17CBcF0D6D143135aE902365D2E5e2A16538D4`。呢個先係官方 USDC 科目。
- **USDC.e（橋接）：** `0x3355df6D4c9C3035724Fd0e3914dE96A5a83aaf4`。Circle 2024 年已說明兩者唔同，**絕對不能併科**。入帳只認用戶選嘅那一個合約。
- **CCTP：** 寫作日 Circle 嘅 CCTP 支援鏈／domain 表同 TokenMessengerV2 表**都沒有** ZKsync Era。有原生 USDC **唔等於**可以開 CCTP，更唔好把 324 填成 domain。金庫調撥唔好當 CCTP 路由。
- **USDT：** 官方 explorer 記為 Tether USD `0x493257fD37EDB34451f62EDf8D2A0C418852bA4C`（L2BEAT／ETHBEAT 亦列為 canonical）。寫作日 USDT0 官方 deployments **沒有** Era，唔好發明 USDT0 科目，更唔好同呢個 USDT 併科。
- **WETH：** 官方 explorer 嘅 Wrapped Ether `0x5AEa5775959fBC2557Cc8789bC1bf90A239D9a91`。**唔係** OP Stack 預部署 `0x4200…0006`。鏈上可能仲有其他名似 WETH 嘅合約，一律按 `(324, contract)` 開科，唔好按符號合併。
- **ZK 代幣：** 官方 L1 contracts 頁列出 L1 `0x66A5cFB2e9c529f14FE6364Ad1075dF3a649C0A5`（頁面本身有免責聲明，上架要再核官方來源）。**ZK 唔係 gas**，熱錢包要備 ETH。

第三方橋／聚合器（Across 等）入帳只認**目標鏈、目標合約、CEX 地址上嘅實收淨額**；源鏈 lock／burn 成功 ≠ 已入帳，更唔可以按源鏈金額預入。官方 Portal 同第三方路徑可能係唔同資產（尤其 USDC vs USDC.e）。

費用仍係 L2 執行費 + 發上以太坊嘅 L1 data／blob fee；熱錢包備 **ETH**。公共 RPC 可用於連通性，掃鏈同出金要用自建或生產級供應商，游標跟 `finalized`／executed，唔好跟即時確認。

## 面試短答

ZKsync Era 係 ZK Stack 上嘅 ZK rollup，執行環境係 EraVM（唔係 OP Stack／Superchain／Linea Stack，亦唔等於原裝 EVM），官方把 Alpha 放在 2023 年 3 月，chainId **324**（現行測試網 **312**，舊 Sepolia **300** 官方寫 2026-12-11 關網），gas 係 ETH（唔係 ZK），DA 走以太坊。最終性：L2 `Included` 只係 soft confirmation；要等 batch 在 L1 commit、證明、再 **execute**。官方舊文案嘅「約 3 小時」已過時：ZIP-17 之後，Era 由 **2026-10-07 13:00 UTC**（香港時間 21:00）起，L2→L1 execution delay **最少 24 小時**（最低，唔保證準時）；L1→L2 入金同 L2 內交易處理不受呢 24 小時影響。L1 主合約 DiamondProxy `0x3240…0324`，Bridgehub `0x303a…5213`。冇樂觀卷軸 7 日挑戰，但 L2 發起出金 ≠ L1 可花。寫作日 L2BEAT 評為 Stage 0：緊急即時升級、無退出窗口、許可制 operator，L1 隊列不能強制納入。官方 2026-09-04 宣布六個月內 EraVM 開始過渡去 Atlas，合約資金將要跟後續步驟。Circle 原生 USDC `0x1d17…38D4` 同橋接 USDC.e `0x3355…aaf4` 要分科；寫作日 **沒有 CCTP、沒有官方 USDT0**。WETH 唔係 `0x4200…0006`。測試網 300／312 不能進主網庫。

## 常見追問（連答案）

**Q1：官方 Finality 頁話大約 3 小時，係咪等 3 小時就可以入帳、出金？即時確認又係乜？**  
A：即時確認只係 sequencer／UI 層，狀態最多到 `Included`，CEX 唔能入帳。3 小時係 ZIP-4 時期嘅最低 execution delay，而且官方自己都話唔保證準時。ZIP-17 之後，Era 從 2026-10-07 13:00 UTC 起最少 **24 小時**先可以 execute；官方 Withdrawal delay／Finality 頁寫作日可能仍寫 3 小時，**要以 ZIP-17 通知為準**。入帳等 executed 而且該 L1 塊 finalized。L2→L1 出金再加 L1 claim。

**Q2：從以太坊經官方橋充去 Era，係唔係都要等 24 小時？用戶喺 Era 內轉帳呢？**  
A：官方 ZIP-17 通知寫：呢個延遲**不影響** Era 上嘅交易處理，**包括從以太坊嘅 deposits**。L1 鎖倉成功仍然 ≠ L2 已 mint，要等 L1→L2 交易在 L2 執行；但唔使為呢筆入金再等 24 小時 execute delay。用戶在 Era 內轉去 CEX 地址，係 L2 轉帳：即時確認不夠，大額應等 batch executed + L1 finalized，避免只信尚未 commit 嘅 soft inclusion。

**Q3：有 Circle 原生 USDC，可唔可以好似 Linea 噉開 CCTP？USDT 係咪 USDT0？**  
A：唔可以。寫作日 Circle CCTP 支援鏈同 domain 表都沒有 Era，唔好發明 domain，亦唔好把 324 填進去。原生 USDC `0x1d17…38D4` 同橋接 USDC.e `0x3355…aaf4` 係兩個科目。USDT 用官方 explorer 嘅 `0x4932…bA4C`；USDT0 官方 deployments 沒有 Era，唔好發明或合併。第三方橋只認目標鏈實收淨額，尤其要分辨收到嘅係 USDC 定 USDC.e。

**Q4：可唔可以當 EVM 等價／Superchain，抄 Base 地址同 21000 gas？Paymaster 充值點入帳？**  
A：Era 係 EraVM，唔係 OP Stack。WETH 用 `0x5AEa…9a91`，唔係 `0x4200…0006`，亦唔係 Linea／Scroll 嗰個。官方寫 L2 代幣地址一定同 L1 唔同。唔好寫死 21000；原生 AA／paymaster 係 EIP-712 `0x71`，唔好當 4337 EntryPoint。入帳只認實收 Transfer／value。

**Q5：EraVM 要退役，CEX 要唔要即刻暫停充提？EOA 熱錢包係咪永遠唔使遷？**  
A：官方 2026-09-04 寫「六個月內**開始**過渡」，當時 EOA **暫時**唔使做，合約資金將要行動，步驟同日期後續先公佈。唔等於即日關網，但亦唔等於永遠唔使遷。要盤點合約錢包／協議庫存，訂 runbook，只跟 @zksync、官方 blog、ZK Nation。唔好同已跑 Atlas 嘅鏈共用最終性假設。L2BEAT 仍然係 Stage 0，加上 24 小時出金延遲同許可制 operator，大額 L2→L1 要當有升級／運營風險。

**Q6：測試網用 300 定 312？官方 L1 contracts 頁嘅測試網地址可唔可以用？強制 L1 排隊係咪一定到帳？**  
A：現行測試網係 **312**。300 官方寫 2026-12-11 關網，之後舊 RPC hostname 會指向 312。官方地址表寫作日可能仲留住 300 嘅合約，312 要用 11-20 公告嗰組 L1 地址。全部測試網合約都不能進主網庫。L1 優先隊列係審查抵抗設計，L2BEAT 評估不能強制 sequencer 一定處理，唔好寫成「排隊就一定到帳」嘅 SOP。

## 小練習（題目 + 參考答案）

**題目：** 產品要上 ZKsync Era。方案係：(1) 當佢係 Superchain／「即 EVM」，複用 Base 嘅 USDC、WETH（`0x4200…0006`）同 21000 gas；(2) 見到 Circle 有原生 USDC，就開 CCTP，domain 填 324，并把 USDC.e 當廢址併入原生科目；(3) 充值確認跟官方 Finality 頁「大約 3 小時」或者 UI 即時確認，出金 SLA 亦寫 3 小時到主網；(4) 用戶在 Era 發起官方橋出金後即刻在主網入帳，理由係「ZK 冇七日挑戰」；(5) 測試網繼續用 chain 300，並把官方 L1 contracts 頁嘅 Sepolia 地址寫進主網備用庫；(6) 當 EraVM 退役公告等於今日關網，立即全面暫停，或者相反：因為官方話 EOA 暫時唔使郁，就唔做任何合約資金盤點。邊啲要拒？點改？

**參考答案：** 全部都要拒，改法如下。

1. Era **唔係** OP Stack／Superchain。WETH 用官方 explorer `0x5AEa5775959fBC2557Cc8789bC1bf90A239D9a91`；USDC／USDT 用下面第 2 點嘅地址，按 `(324, contract)` 開科。Gas 唔寫死 21000，熱錢包備 ETH。
2. 原生 USDC `0x1d17CBcF0D6D143135aE902365D2E5e2A16538D4` 同 USDC.e `0x3355df6D4c9C3035724Fd0e3914dE96A5a83aaf4` **分科**。寫作日 **唔好開 CCTP**，更唔好把 324 當 domain。USDT 用 `0x493257fD37EDB34451f62EDf8D2A0C418852bA4C`；沒有官方 USDT0。
3. 即時確認／`Included` 不夠入帳。官方「約 3 小時」已過時：ZIP-17 之後 L2→L1 **最少 24 小時**。L2 充值等 executed + L1 finalized。
4. 冇 7 日挑戰 ≠ 即時到主網。要等 24 小時最低 delay 再在 L1 claim，只認 L1 實收（可能係 internal tx）。
5. 測試網用 **312**；300 官方寫 2026-12-11 關網。測試網地址，包括官方頁上可能仍列出嘅 300 合約，**絕對不能進主網庫**。
6. 退役係「六個月內開始過渡」，唔係即日關網；但合約／協議資金要盤點同跟官方後續步驟，唔好當永遠唔使遷。同時把 Stage 0、即時升級、2026-11 無 state update 一日、同 24 小時出金延遲寫進鏈風險。
