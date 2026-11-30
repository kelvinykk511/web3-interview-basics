# Soneium：Sony 嘅 OP Stack L2，對 CEX 上架／充提

> 銜接：你已經識 [EVM 兼容鏈接入差異](./evm-compatible-chain-integration-differences.md)、[L2 充值最終性](./l2-deposit-finality.md)、[Ink／World Chain／Unichain 等 Superchain L2](./unichain-cex-deposit.md)、[OP Superchain Interop](./op-superchain-interop-cex.md)、[USDT0](./usdt0-omnichain-listing-deposit.md)、同 [USDC CCTP](./usdc-cctp-cross-chain-rebalancing.md)。Soneium 係 Sony Block Solutions Labs 推出嘅獨立 OP Stack／Superchain L2——唔係 Ethereum、唔係 OP Mainnet，亦唔係「有 Superchain 就共用餘額」。最大陷阱：Soneium 上嘅 USDC 係 **USDC.e（橋接）**，唔係 Circle 原生 USDC；官方合約表嘅 USDT 同 Stargate 到帳嘅 USDT0 係兩個合約，不能併科。

官方（以 2026-11-30 文件為準）：[Network Information](https://docs.soneium.org/docs/builders/overview)、[Contracts](https://docs.soneium.org/docs/builders/contracts)、[Bridge funds](https://docs.soneium.org/docs/users/bridging)、[Superbridge](https://docs.soneium.org/docs/users/bridging/superbridge)、[Stargate](https://docs.soneium.org/docs/users/bridging/stargate)、[FAQ（出塊同確認層級）](https://docs.soneium.org/docs/builders/faq)。公開主網：[官方 Blog 2025-01-14](https://soneium.org/en/blog/soneium-mainnet-is-live/)。Circle 原生 USDC 地址表：[USDC contract addresses](https://developers.circle.com/stablecoins/usdc-contract-addresses)（寫作日呢張主網表**沒有** Soneium）。階段同出金窗口：[L2BEAT／ETHBEAT Soneium](https://l2beat.com/scaling/projects/soneium)。

## 人話（從你熟的 CEX）

Soneium 係一條 **EVM 兼容、OP Stack、Superchain** 嘅以太坊 L2，由 Sony Block Solutions Labs 推出，定位偏創作者同大眾鏈上應用。Gas／原生貨幣係 **ETH**（唔係 ASTR，亦唔係某個 Sony 代幣），數據可用性走 **以太坊 L1 blob**。對你哋嚟講，某啲對手所或者 Startale App 已經可以「從交易所提到 Soneium」，只代表**嗰邊**接咗呢條鏈，唔代表你可以複用佢哋嘅充值地址，或者把用戶「從別所／App 提到 Soneium」當成已經入咗你哋帳。

網絡參數（官方 Network Information／FAQ）：

| | Mainnet | Testnet（Soneium Minato） |
| --- | --- | --- |
| Chain ID | **1868** | **1946** |
| Parent chain | Ethereum | Sepolia |
| Gas／Currency | ETH | ETH |
| 出塊時間 | **2 秒**（官方 FAQ） | 同樣架構；以官方測試網為準 |
| 公共 RPC | `https://rpc.soneium.org/`（有速率限制；官方寫不適合高需求／索引。**WebSocket 尚未提供**） | `https://rpc.minato.soneium.org/`（同樣不適合生產） |
| Explorer | soneium.blockscout.com | soneium-minato.blockscout.com |

官方 FAQ 把交易分成三層，CEX 入帳要跟呢個模型，唔好數「12 個 2 秒塊」：

- **Unsafe：** sequencer 已處理，但**尚未寫上以太坊**；batcher 出錯可以導致呢批交易被丟。唔好入可用。
- **Safe：** 已處理並且已寫上以太坊，但仍可能因 **L1 reorg** 被丟。
- **Finalized：** 所屬嘅以太坊塊已經舊到極難再被重组。大額、出金對沖、不可逆操作跟呢一層。

FAQ 亦寫：mempool **只有 sequencer 可見**，交易按 **priority fee 由高到低** 排（唔係 FCFS）。出金可以合理用 tip 爭納入，但 tip 再高都唔等於最終性。

L1 標準 OP Stack 橋合約（官方 Contracts，以太坊主網；checksum 同 Superchain registry 一致）：

- L1 Standard Bridge：`0xeb9bf100225c214Efc3E7C651ebbaDcF85177607`
- OptimismPortal：`0x88e529A6ccd302c948689Cd5156C83D4614FAE92`
- DisputeGameFactory：`0x512A3d2c7a43BD9261d2B8E8C9c70D4bd4D503C0`
- 官方還單列咗 L1 OP USDC Bridge Adapter：`0xC67A8c5f22b40274Ca7C4A56Db89569Ee2AD3FAb`（呢條係橋接 USDC 路徑，**唔係** Circle CCTP）

L2 側 Standard Bridge 等係 OP Stack 預部署（`0x4200…0010` 等），主網同 Minato 嘅 L2 預部署地址相同；**代幣合約則主網／測試網不同**，唔好把 Minato 嘅 Bridged USDC `0xE9A1…0391` 寫進主網庫。

經典 L2→L1 出金：官方 Superbridge 文檔寫，經原生橋從 Soneium 退回以太坊大約要 **7 日**——先在以太坊 prove，等 challenge period，再 finalize。想快就要走第三方路由，而且到帳資產／路徑同原生橋唔一定同一個合約。ETHBEAT／L2BEAT（寫作日）寫得更細：狀態根 settled 之後，資金喺 L1 再等 **3 日 12 小時** 先可領；可以提前 prove，但要過 **7 日** 先 actionable。同時寫明：而家被尊重嘅 game type **沒有鏈上挑戰過程**，settlement 只係等上述延遲，最後用 Merkle proof 喺 L1 claim。總之：**L2 發起成功 ≠ 主網已到帳**。

鏈風險（L2BEAT／ETHBEAT，截至 2026-11-30）：Soneium 被列為 Type **Other**，評估為 **尚未達 Stage 0**。Fault proof 系統「已部署但無功能」：被尊重嘅係 super permissioned game，冇 VM、冇 challenger、冇 challenge clock，不能靠執行來爭議；安全完全靠許可制 proposer，Guardian 可以 blacklist game 同改 respected game type。升級即時、**無用戶退出窗口**；proposer 故障時出金會凍結（Cannot withdraw）；sequencer 故障時可經 L1 強制送交易，最多 **12 小時** 延遲。上架要把呢啲寫入鏈風險評估，但不能單憑「未達 Stage 0」一句就決定接唔接——要產品同風控一齊看。L2BEAT 亦記過 2025-01-14 上線當日，有 RPC 供應商審查侵權代幣（自建節點或經 L1 強制送交易仍可用）：生產不要只靠公共／單一託管 RPC。

代幣合約是高頻陷阱（官方 Contracts／橋頁，主網）：

- WETH：`0x4200000000000000000000000000000000000006`（OP Stack 預部署）
- Bridged USDC／**USDC.e**：`0xbA9986D2381edf1DA03B0B9c1f8b00dc4AacC369`。官方橋頁寫得很清楚：用 Startale App 或 Stargate 橋 USDC，到帳係 USDC.e。寫作日 Circle 原生 USDC 主網表**沒有** Soneium，**唔好**當原生 USDC 上架，亦**唔好**為此開 CCTP domain 或複用其他鏈嘅 Circle USDC 地址。
- 官方合約表嘅 **USDT**：`0x3A337a6adA9d885b6Ad95ec48F9b75f197b5AE35`
- 官方 Stargate 文檔嘅 **USDT0**：`0x102d758f688a4C1C5a80b116bD945d4455460282`——**另一個合約**。上架／入帳必須用 `(1868, contract)` 分開；不能因為 ticker 都叫 USDT 就併科。寫作日查 USDT0 官方 deployments 頁時，該頁未列出 Soneium，生產上架前要再核對 USDT0 官方列表，但無論如何都不能同 `0x3A33…AE35` 混用。
- ASTR：`0x2CAE934a1e84F693fbb78CA5ED3B0A6893259441`——係代幣，**唔係** gas。
- 另外仲有官方列出嘅 wstETH、stETH 等，同樣要按合約地址而唔係 ticker 開科。

資產鍵一律 `(1868, contract)`，**唔好複用** Ethereum／OP Mainnet／Base／Unichain 嘅 USDC、USDT 地址。第三方橋（Stargate、Across、Relay、Startale App）入帳只認**目標鏈、目標合約、CEX 地址上嘅實收淨額**；源鏈 lock／burn 成功 ≠ 已入帳，更唔可以按源鏈金額預入。Superchain 成員身分 **唔等於** 統一 ETH 餘額。

費用仍係 L2 執行費 + 發上以太坊嘅 L1 data／blob fee；熱錢包要備 **ETH**。公共 RPC 無 WS、有速率限制，掃鏈同出金要用自建或生產級供應商。公開主網宣布係 **2025-01-14**。

## 面試短答

Soneium 係 Sony Block Solutions Labs 嘅 OP Stack／Superchain L2，公開主網 2025-01-14，chainId **1868**（測試網 Minato **1946**），gas 係 ETH，DA 走以太坊 blob，密封塊 **2 秒**。官方確認層級係 unsafe（未上 L1，可被 batcher 丟掉）／safe（已上 L1，仍受 L1 reorg 影響）／finalized（繼承以太坊最終性）；大額跟 finalized，唔好數 12 個 L2 塊。L1 Standard Bridge `0xeb9b…7607`／Portal `0x88e5…AE92`。官方原生橋出金約 7 日；ETHBEAT 寫 settled 後再 3d12h，prove 後要滿 7 日先可 claim。寫作日 L2BEAT／ETHBEAT 評為尚未達 Stage 0（Type Other）：fault proof 已部署但無功能、即時升級、無退出窗口、許可制 proposer 故障會凍結出金。USDC 係 USDC.e `0xbA99…C369`，唔係 Circle 原生、唔好開 CCTP；官方 USDT `0x3A33…AE35` 同 USDT0 `0x102d…0282` 要分開。Superchain ≠ 統一餘額；對手所或 Startale 已支援 ≠ 可借用充值地址。公共 RPC 有限速且無 WS，唔用於生產。

## 常見追問（連答案）

**Q1：2 秒一塊，係咪 12 個確認就等於主網 12 塊？可唔可以當最終性？**  
A：唔可以。12 × 2 秒只係大約 24 秒嘅 sequencer 視角，連「已上 L1」都未保證。官方分 unsafe／safe／finalized：未寫上以太坊嘅 unsafe 可以被 batcher 故障丟掉；safe 仍受 L1 reorg 影響。大額同不可逆操作等 finalized。亦唔好同 Base Denim 嘅 200ms 密封塊、或者 Unichain／Ink 嘅預確認混為一談——Soneium 官方寫嘅係 2 秒塊，未見同等 Flashblocks 產品化描述，唔好發明一層預確認政策。

**Q2：點解唔能把 Soneium USDC 當 Circle 原生、走 CCTP 調撥？**  
A：官方橋頁寫到帳係 USDC.e `0xbA99…C369`；寫作日 Circle 原生 USDC 主網表沒有 Soneium。CCTP domain 同原生 mint／burn 只適用於 Circle 發行嘅原生 USDC。把橋接 USDC.e 當成可 CCTP，或者複用 Base／OP／以太坊嘅 USDC 地址，會入錯科甚至凍住用戶資金。若將來官方升級成原生 USDC，要另跟 Circle／官方公告再改，不能提前假設。

**Q3：官方合約表有 USDT，Stargate 又寫 USDT0，可唔可以合成一個 USDT 科目？**  
A：唔可以。兩個合約地址不同：官方表 `0x3A33…AE35` 對 Stargate 文檔嘅 USDT0 `0x102d…0282`。入帳、出金、庫存都要用 `(chainId, contract)`。第三方路由到帳係邊個合約就入邊個科；源鏈 USDT／USDT0 成功 ≠ Soneium 已收到你以為嗰個資產。

**Q4：用戶喺 Soneium 發起原生橋出金，可唔可以即刻在主網給他加餘額？**  
A：唔可以。官方都寫大約 7 日；其間仲要 prove、等延遲、再 L1 claim。L2 發起只係開始。第三方「幾分鐘到帳」係另一條橋、可能係另一個資產，只認目標鏈實收。另外，寫作日嘅許可制 prover／無功能 fault proof 代表：出金能否推進依賴許可角色，角色故障會凍結提款——金庫調撥同大額 L2→L1 要當成有運營風險，而唔係「標準 7 日一定自動過」。

**Q5：同屬 Superchain，可唔可以共用熱錢包或當成同一筆 ETH？**  
A：唔可以。Superchain 成員身分唔等於統一餘額，更唔等於可以複用 OP／Base／Unichain／Ink 嘅充值地址或代幣合約。互通要跟官方範圍同目標鏈實收，細節見 [OP Superchain Interop](./op-superchain-interop-cex.md)。

**Q6：公共 RPC 夠唔夠用？mempool 係公開嘅嗎？**  
A：官方寫公共 endpoint 有速率限制，不適合高需求同索引，而且主網 WS **尚未提供**。生產要自建或付費供應商，並做多節點。Mempool 只對 sequencer 可見，按 priority fee 排序——出金可以用 tip，但唔好假設你喺公開 mempool 看得到其他人嘅 pending。L2BEAT 亦記過 RPC 層審查事件，更加說明不能只信單一公共節點。

## 小練習（題目 + 參考答案）

**題目：** 產品要上 Soneium。方案係：(1) 複用 OP Mainnet 嘅 USDC 同 USDT 地址，因為「都係 Superchain、都係官方 ticker」；(2) 開 CCTP，domain 先填 chainId 1868；(3) 把官方 USDT 同 Stargate USDT0 合成一個 USDT 科；(4) 充值確認用「12 個 L2 塊」（24 秒），出金在 L2 發起成功就先在主網入帳；(5) 掃鏈同出金都打去 `https://rpc.soneium.org/`。邊啲要拒？點改？

**參考答案：**

- **拒複用地址同 Superchain 統一餘額：** 資產鍵係 `(1868, contract)`。USDC 用 USDC.e `0xbA99…C369`，唔係 OP／Base／以太坊嘅 Circle USDC。ASTR 唔係 gas。
- **拒 CCTP／原生 USDC：** 寫作日官方同 Circle 表都指出呢條鏈係橋接 USDC.e，沒有原生 Circle USDC 可走 CCTP。domain 更唔能填 chainId。
- **拒合併 USDT 同 USDT0：** `0x3A33…AE35` 同 `0x102d…0282` 分開記帳；第三方橋只認目標合約實收。
- **拒 12 個 L2 確認同 L2 發起即入主網帳：** 跟 official unsafe／safe／finalized；大額等 finalized。原生橋 L2→L1 約 7 日，發起 ≠ 可花。把尚未達 Stage 0、無功能 fault proof、即時升級寫入風險評估。
- **拒公共 RPC 做生產：** 有限速、無 WS，唔適合掃鏈。用自建／生產供應商，游標跟 finalized／L1 派生，而唔係公開 endpoint 嘅 latest。
- **回歸：** Minato 地址不能進主網庫；Startale／對手所已支援 ≠ 可借用充值地址；熱錢包備 ETH 唔係 ASTR。
