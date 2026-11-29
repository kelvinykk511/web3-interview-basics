# Unichain：Uniswap 嘅 OP Stack L2，對 CEX 上架／充提

> 銜接：你已經識 [EVM 兼容鏈接入差異](./evm-compatible-chain-integration-differences.md)、[L2 充值最終性](./l2-deposit-finality.md)、[Base Denim 200ms 出塊](./base-denim-200ms-blocks-cex.md)、[Ink（同樣 1 秒塊 + 約 200ms 預確認）](./ink-op-stack-cex-deposit.md)、[OP Superchain Interop](./op-superchain-interop-cex.md)、[USDT0](./usdt0-omnichain-listing-deposit.md)、同 [USDC CCTP](./usdc-cctp-cross-chain-rebalancing.md)。Unichain 係 Uniswap 推出嘅獨立 OP Stack／Superchain L2——唔係 Ethereum、唔係 OP Mainnet、亦唔係 Base。最大陷阱：1 秒密封塊之外仲有約 200ms 嘅 Flashblocks 預確認；以及 Unichain 上嘅 UNI／USDC／USDT0 不能複用其他鏈地址。

官方（以 2026-11-29 文件為準）：[Unichain Overview](https://developers.uniswap.org/docs/unichain)、[Network Information](https://developers.uniswap.org/docs/unichain/technical-information/network-information)、[Contract Addresses](https://developers.uniswap.org/docs/unichain/technical-information/contract-addresses)、[Flashblocks](https://developers.uniswap.org/docs/unichain/technical-information/flashblocks)、[從 L1 提交／出金](https://developers.uniswap.org/docs/unichain/technical-information/submitting-transactions-from-l1)。公開主網：[Uniswap Blog 2025-02-11](https://blog.uniswap.org/unichain-mainnet-is-here)。原生 USDC：[Circle USDC 地址](https://developers.circle.com/stablecoins/usdc-contract-addresses)、[CCTP domains／合約](https://developers.circle.com/cctp/references/contract-addresses)。階段同出金窗口：[ETHBEAT Unichain](https://ethbeat.org/layer2s/projects/unichain)、[L2BEAT Unichain](https://l2beat.com/scaling/projects/unichain)（寫主網里程碑 2025-02-12；Stage 1）。

## 人話（從你熟的 CEX）

Unichain 係一條 **EVM 兼容、OP Stack、Superchain** 嘅以太坊 L2，由 Uniswap 推出，定位偏 DeFi 同鏈上流動性。Gas／原生貨幣係 **ETH**（唔係 UNI），數據可用性走 **以太坊 L1**（blob／eth-da）。對你哋嚟講，Coinbase、OKX 等已經支援某啲 Unichain 充提，只代表**對手所**接咗呢條鏈，唔代表你可以複用佢哋嘅充值地址，或者把用戶「從別所提到 Unichain」當成已經入咗你哋帳。

網絡參數（官方 Network Information／Overview）：

| | Mainnet | Testnet（Unichain Sepolia） |
| --- | --- | --- |
| Chain ID | **130** | **1301** |
| Gas／Currency | ETH | ETH |
| 出塊時間（密封塊） | **1 秒** | 同樣架構；以官方測試網為準 |
| 預確認 | Flashblocks 約 **200ms** | 官方寫 Sepolia 同樣支援 Flashblocks |
| 公共 RPC 例子 | `https://mainnet.unichain.org`（有速率限制，官方寫不適合生產） | `https://sepolia.unichain.org`（同樣不適合生產） |
| Explorer | uniscan.xyz | sepolia.uniscan.xyz |

官方把 **Flashblocks** 定義為協議外（out-of-protocol）擴展：喺 1 秒密封塊之前，大約每 200ms 提供預確認，可用標準 JSON-RPC 嘅 `pending` 標籤（例如 `eth_getBlockByNumber`、`eth_call`、`eth_getBalance`、`eth_getTransactionCount`）去讀。佢**唔改變** Unichain 嘅核心共識。公共 RPC 官方寫係 Flashblocks-aware，但有速率限制；生產要用支援 Flashblocks 嘅供應商。呢點同 Base Denim 唔好混：Base 已經把**密封塊本身**改到約 200ms，並讓舊嘅 Flashblocks 退役；**Unichain 嘅密封塊仍然係 1 秒**，200ms 嘅係預確認。同 Ink 嘅 subblocks 係同一類風險：最多當「sequencer 話接咗」，唔好入可用。

確認層級建議：

- **Flashblocks／`pending` 預確認：** 亞秒級 UX，唔係密封塊，更加唔係最終性。CEX 唔好入可用。
- **1 秒密封 L2 塊（unsafe／latest）：** 已封塊，但仍受 sequencer 同之後 L1 派生影響。零售小額若產品批准，都要清楚風險。
- **安全／最終性：** 要等派生到 L1、再繼承以太坊最終性。大額、出金對沖、不可逆操作跟呢一層，唔好數「12 個 L2 確認」呢套主網啟發式。

L1 標準 OP Stack 橋合約（官方 Contract Addresses，以太坊主網）：

- L1 Standard Bridge：`0x81014f44b0a345033bb2b3b21c7a1a308b35feea`
- OptimismPortal：`0x0bd48f6B86a26D3a217d0Fa6FfE2B491B956A7a2`
- DisputeGameFactory：`0x2F12d621a16e2d3285929C9996f478508951dFe4`

經典 L2→L1 出金係三步。官方「Submitting Transactions from L1」寫：L2 發起之後，要等 L1 有 output 被 propose 先可以 relay（文檔寫大約可喺發起後約 1 小時進行）；**finalize 最早要喺 relay 之後 7 日**，因為 fault challenge period。ETHBEAT／L2BEAT 把證明窗口拆成挑戰期 **3 日 12 小時** + execution delay **3 日 12 小時**。總之：L2 發起成功 ≠ 主網已到帳。L2BEAT 亦寫 sequencer 故障時可經 L1 強制送交易，最多有 **12 小時** 延遲；upgrade 冇用戶退出窗口（Security Council／Foundation 可即時升級）——上架時要放入鏈風險評估，但不能單憑呢句接受或拒絕。官方 FAQ 同 ETHBEAT 都寫 Unichain 已係 **Stage 1** Optimistic Rollup，有 permissionless fault proof。

代幣合約是高頻陷阱。官方 Token／Contract 頁同 Circle 地址表（主網）：

- WETH9：`0x4200000000000000000000000000000000000006`（OP Stack 預部署）
- 原生 USDC（Circle 發行）：`0x078D782b760474a361dDA0AF3839290b0EF57AD6`（Sepolia 測試網 `0x31d0220469e10c4E71834a79b1f276d740d3768F`，唔好寫進主網庫）
- USDT0：`0x9151434b16b9763660705744891fa906f660ecc5`
- UNI（Unichain 主網）：`0x8f187aa05619a017077f5308904739877ce9ea21`——**唔係**以太坊主網嗰份 UNI 合約
- wBTC 有兩個：OFT `0x0555e30da8f98308edb960aa94c0db47230d2b9c`，同 bridged `0x927b51f251480a681271180da4de28d44ec4afb8`，不能合成一個 BTC 科目

CCTP V2 用 domain **10**（測試網 Unichain Sepolia 同樣係 domain 10，唔好同 chainId 130／1301 搞亂）。TokenMessengerV2 地址 `0x28b5a0e9C621a5BadaA536219b3a228C8168cf5d` 同好多鏈相同，所以更要核對 domain。源鏈 burn 成功 ≠ Unichain 已 mint 入帳；入帳只認目標鏈實收。資產鍵一律 `(130, contract)`，**唔好複用** Ethereum／OP Mainnet／Base 嘅 USDC、USDT 或 UNI 地址。

費用仍係 L2 執行費 + 發上以太坊嘅 L1 data／security fee；熱錢包要備 **ETH**，唔係備 UNI。Superchain 成員身分 **唔等於** 統一 ETH 餘額：互通要跟官方範圍同目標鏈實收，細節見已有嘅 [OP Superchain Interop](./op-superchain-interop-cex.md) 筆記，唔好把「同屬 Superchain／即將互通」當成已經入咗 Unichain 帳。

公開主網宣布係 **2025-02-11**（Uniswap Blog）；L2BEAT 里程碑寫 **2025-02-12**。對面試同對帳，用 chainId 130 同合約地址即可，唔使糾結「11 號定 12 號先算上線」。

## 面試短答

1. **Unichain 係 Uniswap 推出嘅獨立 OP Stack／Superchain L2，主網 chainId 130，測試網 1301，gas 係 ETH，DA 走以太坊 L1。** 唔係 Ethereum，亦唔係 OP Mainnet（10）或 Base（8453）。公開主網 2025-02-11；官方同 ETHBEAT 寫已係 Stage 1。
2. **密封塊 1 秒；Flashblocks 約 200ms，只係協議外預確認。** 用 `pending` 可以提早見到，但不能當最終性。大額入帳等密封塊再跟 L1 最終性。唔好當成 Base Denim 已經把密封塊改到 200ms。
3. **經典出金要 L2 發起 → L1 relay（官方寫約 1 小時，等 output propose）→ relay 後最早 7 日先 finalize。** ETHBEAT：3d12h 挑戰 + 3d12h execution delay。L2 成功 ≠ 主網已到帳。
4. **原生 USDC、USDT0、UNI、兩種 wBTC 都要分開。** Circle 原生 USDC 係 `0x078D…7AD6`，CCTP domain **10**。UNI 用 Unichain 合約 `0x8f18…ea21`，唔好複用主網 UNI 地址。
5. **對手所已支援 ≠ 你哋已經接入。** 充值地址、確認政策、資產鍵都要自己建；亦唔好把 Superchain 當成統一餘額。

## 常見追問（連答案）

**Q1：Flashblocks／`pending` 已經見到成功，可唔可以入可用？**  
A：唔可以當最終性。官方寫 Flashblocks 係協議外預確認，唔改核心共識，只係比 1 秒密封塊更早嘅反饋。零售小額若產品批准，最多當「已預確認、未結算」。大額等 1 秒密封塊，再按 L1 派生／最終性入帳。掃鏈游標要用密封塊嘅 tx hash／block hash。

**Q2：點解唔可以當 Base Denim 咁，用 200ms 塊掃鏈？同 Ink 又有咩分別？**  
A：Base Denim 把密封塊時間本身改到約 200ms，並讓舊 Flashblocks 退役。Unichain 官方密封塊仍係 1 秒，200ms 係 Flashblocks 預確認，風險模型更接近 Ink 嘅 subblocks。掃鏈、對帳、確認數要以密封塊為準；預確認只適合加速偵測，之後必須用密封塊回補同去重。

**Q3：用戶話已經從以太坊過嚗，但 Unichain 帳戶係 0；或者從 Unichain 提回主網，L2 成功就要求入現貨帳。點處理？**  
A：先分路線。經典 OP 橋：L1 存款成功可能仲未喺 L2 mint／完成；L2 提款發起後仲要等 output propose 先 relay，再等至少約 7 日（ETHBEAT：3d12h + 3d12h）先能喺 L1 finalize。合作快橋、CCTP、USDT0／OFT 各有自己嘅「源成功／目標實收」語義。一律只認目標鏈實收，源鏈成功只記在途。

**Q4：見到 ticker 係 USDC／UNI／WBTC，或者同以太坊一樣嘅地址，可唔可以開充提？**  
A：唔可以假設同址。原生 USDC 用 Circle 地址 `0x078D…7AD6`；UNI 用 `0x8f18…ea21`；USDT0 用 `0x9151…ecc5`。wBTC 官方列咗 OFT 同 bridged 兩個合約，要分科目。測試網 USDC `0x31d0…768F` 唔好寫進主網庫。資產鍵 `(130, contract)`。

**Q5：CCTP domain 10 burn 成功，係咪可以入帳？Domain 同 chainId 130 係咪同一件事？**  
A：唔可以先入帳，要等目標鏈 mint／Transfer 實收。Domain 10 ≠ chainId 130；測試網 Sepolia 嘅 CCTP domain 同樣係 10，但 chainId 係 1301，更加唔能混用。TokenMessenger 地址同好多鏈相同，搞錯 domain 會對錯鏈。

**Q6：同屬 Superchain，可唔可以共用 OP Mainnet 嘅掃鏈、合約同 ETH 餘額？別所都已開 Unichain，我哋係咪只差開個網絡選項？**  
A：唔可以。chainId、橋合約、token 地址、確認政策都要獨立接入。對手所開咗只代表佢哋自己嘅託管同產品；你哋嘅充值地址必須係自己控制嘅熱錢包或賦址。Superchain interop 唔等於所有 OP Chain 統一餘額，未核對官方互通範圍之前，跨鏈入帳只認本鏈實收。

## 小練習（題目 + 參考答案）

**題目：** 組員打算開 Unichain 充提，方案係：(1) 複用以太坊／OP／Base 嘅 USDC、UNI 地址，確認用「Flashblocks 成功 + 12 個 L2 確認」；(2) 把 OFT wBTC 同 bridged wBTC 合成一個 WBTC 科目；(3) 用戶經經典橋從 Unichain 提回以太坊，L2 成功即入主網現貨；(4) 認為 Superchain 已等於同 OP Mainnet 統一 ETH 餘額；(5) 因為別所已支援，就複用公開文檔或對手所嘅充值地址。有咩問題？點改？

**參考答案：**

- **獨立鏈、獨立資產鍵。** chainId 130（測試網 1301）。WETH 用 `0x4200…0006`；原生 USDC 用 `0x078D…7AD6`，USDT0 用 `0x9151…ecc5`，UNI 用 `0x8f18…ea21`。兩種 wBTC 分科目。唔複用 Ethereum／OP／Base 地址。
- **Flashblocks 唔係密封塊，更加唔係最終性。** 大額等 1 秒密封塊再跟 L1 最終性。「12 確認」係主網啟發式，唔適用。
- **經典出金要等 relay 後至少約 7 日先 L1 finalize。** L2 成功只係發起。CCTP domain 10、快橋、OFT 分開流水，目標鏈實收先入帳。
- **Superchain ≠ 統一餘額。** 未驗證官方互通範圍之前，跨鏈入帳只認本鏈實收。
- **對手所已上線 ≠ 可以借用地址。** 充值地址必須係你哋自己嘅託管地址；公共 RPC 有速率限制，生產要有冗餘供應商或自建節點。
