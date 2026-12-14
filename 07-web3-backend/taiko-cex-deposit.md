# Taiko：based rollup ＋ 預確認，對 CEX 上架／充提

> 銜接：你已經識 [L2 充值最終性](./l2-deposit-finality.md)、[L2 sequencer 風險](../03-ethereum/l2-sequencer-risk.md)、[MegaETH mini-blocks](./megaeth-miniblocks-cex-deposit.md)、[原生 ETH 同 ERC-20 充值分別](./native-eth-vs-erc20-deposit.md)。Taiko 嘅特點：自稱 **based rollup**，冇單一中心化 sequencer；而家由白名單 **preconfer（預確認者）** 先出塊，用戶好快收到 receipt，但呢個 receipt 只係「已排序」，未等於 L1 上已證明。

官方（2026-12-14 讀取）：[Agent Reference](https://docs.taiko.xyz/SKILL.md)、[Contract Addresses](https://docs.taiko.xyz/network/contract-addresses)、[Bridge Tokens](https://docs.taiko.xyz/guides/bridge-tokens)、[Bridging](https://docs.taiko.xyz/protocol/bridging)、[Proving System](https://docs.taiko.xyz/protocol/proving-system)、[Protocol Overview](https://docs.taiko.xyz/protocol/overview)、[Preconfirmations](https://docs.taiko.xyz/protocol/preconfirmations)、[Differences from Ethereum](https://docs.taiko.xyz/network/differences-from-ethereum)、[Unzen Fork](https://docs.taiko.xyz/protocol/unzen-fork)。風險：[ETHBEAT Taiko Alethia](https://l2beat.com/scaling/projects/taiko)。Circle：[USDC 合約表](https://developers.circle.com/stablecoins/usdc-contract-addresses)、[CCTP domains](https://developers.circle.com/cctp/concepts/supported-chains-and-domains)。USDT0：[deployments API](https://docs.tenet.network/api/deployments)。

## 網絡參數

| | Mainnet（Alethia） | Testnet（Hoodi） |
| --- | --- | --- |
| Chain ID | **167000** | **167013** |
| 原生幣／gas | ETH | ETH |
| RPC | https://rpc.mainnet.taiko.xyz | https://rpc.hoodi.taiko.xyz |
| Explorer | taikoscan.io | hoodi.taikoscan.io |

- 舊測試網 **Hekla（167009）已標 deprecated**，唔好用佢嘅合約。
- 出塊：官方寫每 **2 秒**一個塊。2026-12-14 由公共 RPC 抽樣，連續塊相隔 2 秒，1000 個塊用咗 2000 秒。
- 類型：type-1 ZK-EVM，EVM 版本 Osaka。L2 **拒絕 blob（type-3）交易**。
- 公共 RPC 嘅 \`eth_getLogs\` 單次範圍上限係 **30,000 個塊**（錯誤資料寫 \`maxAllowedRange: 30000\`），掃鏈分頁要按呢個上限切。

## 最終性：預確認 receipt ≠ 已證明

官方 Protocol Overview 將 Taiko 塊分成兩個協議狀態：

1. **Proposed**：已提交去 L1 \`Inbox\`，節點可以推導同執行，但**未最終**（soft）。
2. **Proved and Finalized**：證明被接受，\`Inbox\` 寫 checkpoint，推進已最終 proposal。Unzen 之下，證明成功就直接最終，冇另外一步。

預確認：指定 preconfer 喺鏈下出塊並廣播，官方寫用戶可以「即刻」收到 receipt。而家係 **Stage 1 白名單預確認**，三個 launch partner（Nethermind、Chainbound、Gattaca）。每個 preconfer 一個 32-slot epoch（約 6.4 分鐘）。

證明：每個 proposal range 要兩個子證明，而且**至少一個係 ZK**（RISC0 或 SP1）；純 TEE 組合唔接受。官方寫 proving window 目標 **4 小時**；L2→L1 提款要等包含該訊息嘅 proposal 喺 L1 被證明，「正常路徑至少幾個鐘」。ERC20Vault 支援 solver 快速提款（ERC-20）。

2026-12-14 抽樣公共 RPC：\`safe\` 同 \`latest\` 一樣；\`finalized\` 落後大約 1,025 個塊、約 34 分鐘。呢個只係 RPC 標籤觀察，**唔好直接當成官方入帳規則**；大額入帳應以協議「已證明並最終」同交易所政策為準。

## 橋合約

- L1 Bridge：\`0xd60247c6848B7Ca29eDdF63AA924E53dB6Ddd8EC\`
- L1 ERC20Vault：\`0x996282cA11E5DEb6B5D122CC3B9A1FcAAD4415Ab\`
- L1 Inbox（Unzen）：\`0x6f21C543a4aF5189eBdb0723827577e1EF57ef1f\`
- L2 Bridge：\`0x1670000000000000000000000000000000000001\`
- L2 ERC20Vault：\`0x1670000000000000000000000000000000000002\`
- 舊 \`TaikoInbox\` \`0x06a9Ab27c7e2255df1815E6CC0168d7755Feb19a\` 已列 Legacy，唔好再讀佢做狀態來源。

橋訊息狀態：NEW、RETRIABLE、DONE、FAILED、RECALLED。ETHBEAT 記錄 **2026-10-12 起 bridge recall 停用**：失敗訊息仍可重試，但**冇源鏈退款路徑**，可能令資金卡住。

## 代幣

官方文件列出（主網 L2）：

- USDC（官方標 native）：\`0x07d83526730c7438048D55A4fc0b850e2aaB6f0b\`，鏈上 symbol \`USDC\`，6 位。
- WETH：\`0xA51894664A773981C6C112C43ce576f315d5b1B6\`（**唔係** OP Stack 嘅 \`0x4200…0006\`）。
- TAIKO（bridged）：\`0xA9d23408b9bA935c230493c40C73824Df71A0975\`；L1 TaikoToken \`0x10dea67478c5F8C5E2D90e5E9B26dBe60c54d800\`。TAIKO 唔係 gas。

要注意：

- 官方 Bridge Tokens 頁寫：經 ERC20Vault 橋 L1 USDC 會得到 **BridgedERC20**，唔係上面嗰個 native USDC；並叫人用 Circle CCTP 攞 native USDC。但 2026-12-14 讀 Circle 主網 USDC 表同 CCTP domain 表，**都冇 Taiko**。所以唔好開 Taiko CCTP 通道，亦唔好淨係因為 Taiko 文件寫「native」就當 Circle 發行。
- 鏈上見到另一個 \`USDC.e\`：\`0x19e26b0638bf63aa9fa4d14c6baf8d52ebe86c5c\`，name 係 \`Bridged USDC (Stargate)\`。同 \`0x07d8…6f0b\` 係兩個合約，要分開記帳。
- 最近約 30 萬個塊嘅 Transfer log 入面，有**兩個** symbol 都係 \`USDT\` 嘅合約：\`0x2def195713cf4a606b49d07e520e22c17899a736\` 同 \`0x9c2dc7377717603eb92b2655c5f2e7997a4945bd\`。USDT0 官方 deployments（2026-12-14）冇 Taiko。上架 USDT 前要逐個核實發行方，唔好按 symbol 揀。

## 風險

- ETHBEAT：Stage 0；合約可即時升級，冇退出窗口；只有白名單 proposer 可以喺 L1 發佈狀態；升級可被惡意利用嘅風險列為 critical。
- ETHBEAT 記錄 2026-11-26 13:10 UTC 至 11-27 00:39 UTC 約 11.5 小時冇 state update；2026-06-22 至 06-29／06-30 有約 7 日冇交易資料提交同狀態更新。
- Unzen 另有區塊級 **zk gas** 上限：交易令區塊超過上限會被中止、狀態丟棄，就算普通 gas 仲有剩。一般 ETH／ERC-20 轉帳通常唔會撞到，但批量合約操作要留意。

## 人話（從你熟的 CEX）

喺 CEX，撮合引擎話「已成交」唔等於清算完成。Taiko 都有兩層：preconfer 好快俾你 receipt，好似「已成交」；但要等 proposal 上 L1 並被證明，先似「清算完成」。所以：

1. 見到 receipt 成功，只代表已被排序執行。
2. 入帳要按協議最終狀態同交易所確認政策。
3. 從 Taiko 提返 L1，要等證明，官方講正常路徑至少幾個鐘。

## 面試短答

Taiko Alethia 係以太坊 based rollup，主網 chainId 167000，測試網 Hoodi 167013，gas 係 ETH，約 2 秒出塊。佢冇單一中心化 sequencer，而家由白名單 preconfer 先出塊，用戶可以好快收到 receipt，但 receipt 只係已排序。協議上要等 proposal 喺 L1 被證明先算 finalized，證明要兩個子證明且至少一個係 ZK。L2→L1 提款官方講正常路徑至少幾個鐘。USDC 官方列 \`0x07d8…6f0b\`，但 Circle 表冇 Taiko，鏈上另有 Stargate USDC.e，要分開。ETHBEAT 列 Stage 0，而且 2026-10-12 起橋 recall 停用。

## 常見追問（連答案）

**Q1：Taiko 冇中心化 sequencer，係咪即係冇預確認風險？**  
A：唔係。而家預確認由三個白名單 partner 做。佢哋俾嘅係早期承諾，唔係 L1 證明。最終仍要等 proposal 被證明。

**Q2：用戶喺 Taiko 充值，receipt 成功可唔可以即刻入帳？**  
A：唔好只靠 receipt。receipt 可以喺預確認階段出現。要按協議最終狀態、L1 錨定同交易所政策決定確認深度，大額更要保守。

**Q3：Taiko 嘅 USDC 係咪 Circle 原生？可唔可以開 CCTP？**  
A：Taiko 文件將 \`0x07d83526730c7438048D55A4fc0b850e2aaB6f0b\` 標做 native USDC，並提到 CCTP。但 2026-12-14 Circle 主網 USDC 表同 CCTP domain 表都冇 Taiko。未有 Circle 確認前唔好開 CCTP，資產要按 \`(167000, contract)\` 管理。

**Q4：橋訊息失敗，可唔可以 recall 退款？**  
A：ETHBEAT 記錄 2026-10-12 起 bridge recall 停用，失敗訊息可以重試，但冇源鏈退款路徑。營運上要跟進重試，唔好假設可以撤回。

**Q5：掃鏈用 getLogs 一次拉好多塊得唔得？**  
A：公共 RPC 單次上限 30,000 個塊，超過會報錯。要分段查，並保存游標。

## 小練習（題目 + 參考答案）

**題目：** 團隊準備上架 Taiko。方案係：(1) 見到充值 receipt 成功就入帳，因為冇中心化 sequencer；(2) 將 \`0x07d8…6f0b\` 當 Circle 原生 USDC，開 CCTP；(3) 將 Stargate \`USDC.e\` 同 \`0x07d8…6f0b\` 合埋一個 USDC 科目；(4) 兩個 symbol 係 USDT 嘅合約揀流動性大嗰個就得；(5) 掃鏈一次 getLogs 拉 50,000 個塊；(6) WETH 用 \`0x4200…0006\`。邊啲要改？

**參考答案：**

1. 要改。receipt 可以只係預確認。要等協議證明最終，並按交易所確認政策。
2. 要改。2026-12-14 Circle USDC 表同 CCTP 表冇 Taiko，唔好開 CCTP。
3. 要改。\`USDC.e\` \`0x19e26b0638bf63aa9fa4d14c6baf8d52ebe86c5c\` 係 Stargate bridged，同 \`0x07d83526730c7438048D55A4fc0b850e2aaB6f0b\` 分開記帳。
4. 要改。兩個 USDT 合約 \`0x2def195713cf4a606b49d07e520e22c17899a736\`、\`0x9c2dc7377717603eb92b2655c5f2e7997a4945bd\` 要先核實發行方；USDT0 官方表冇 Taiko。
5. 要改。公共 RPC getLogs 上限 30,000 個塊，要分段。
6. 要改。Taiko WETH 係 \`0xA51894664A773981C6C112C43ce576f315d5b1B6\`。
