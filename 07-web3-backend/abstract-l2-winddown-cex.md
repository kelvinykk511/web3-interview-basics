# Abstract L2 永久關網：對 CEX 充提／庫存退出

> 銜接：你已經有 [鏈升級／硬分叉／停擺 Playbook](./chain-upgrade-halt-playbook.md)（計劃升級或**臨時**停擺）、[錯鏈／錯幣充值找回](./wrong-chain-token-recovery.md)、[L2 充值最終性](./l2-deposit-finality.md)。今日唔係再講「鏈卡住幾日再恢復」，而係 **L2 宣布永久關網**：正常交易處理會喺截止日期永遠停，官方**不承諾**關網後仲可以救出資產。寫作日最即時嘅例子係 **Abstract**（Pudgy Penguins／Igloo 生態嘅 ZK Stack L2，chainId **2741**）：官方 [Migration Hub](https://migration.abs.xyz/) 寫 **2026-12-15** 關網，未遷走嘅資產會失去存取。呢個同「節點升級窗口暫停充提」係兩種 SOP。

官方（以 2026-12-03 文件為準）：關網同出口：[Migration Hub](https://migration.abs.xyz/)、[Native Bridge](https://native-bridge.abs.xyz/)、[Terms of Service（2026-10-06 更新，含 wind-down）](https://abs.xyz/terms-of-service)。網絡參數：[Connect to Abstract](https://docs.abs.xyz/connect-to-abstract)、[What is Abstract?](https://docs.abs.xyz/what-is-abstract)、[Transaction Lifecycle](https://docs.abs.xyz/how-abstract-works/architecture/transaction-lifecycle)、[Bridges](https://docs.abs.xyz/tooling/bridges)、[Deployed Contracts](https://docs.abs.xyz/tooling/deployed-contracts)、[L1 Rollup Contracts](https://docs.abs.xyz/how-abstract-works/architecture/components/l1-rollup-contracts)。風險同關網提示：[L2BEAT／ETHBEAT Abstract](https://l2beat.com/scaling/projects/abstract)。原生 USDC／CCTP：[Circle USDC 合約表](https://developers.circle.com/stablecoins/usdc-contract-addresses)、[CCTP domains／合約](https://developers.circle.com/cctp/references/contract-addresses)（寫作日都**沒有** Abstract）。USDT0 官方 [deployments](https://docs.usdt0.to/technical-documentation/deployments) 寫作日**沒有** Abstract。

## 人話（從你熟的 CEX）

交易所最怕兩種「鏈出事」：一種係硬分叉／意外停擺——通常會恢復，你暫停充提、對好 head hash、補掃就得；另一種係**運營方宣布永久關網**。Abstract 屬於後者。官方 Migration Hub 寫：Abstract 將於 **December 15** 關網；用戶可經 Migration Hub 或官方 native bridge（`native-bridge.abs.xyz`）把資產橋走；**2026 年 12 月 15 日之前**要遷完，否則「will lose access to their funds」。Hub 無公佈精確到幾點幾分（亦無寫死時區），所以 CEX **唔好自己發明「UTC 0 點」當 SOP**，而係當成「必須喺呢個日之前完成，而且要預留橋延遲同 claim」，並盯官方頻道（ToS 寫主要係 X 嘅 `@Abstract_Eco`、`@AbstractChain` 同 Discord）有冇改期。

條款（Cube, Inc.，2026-10-06 更新）把 **Service Discontinuation Date** 定義成「正常交易處理永久結束」嗰日，而且寫明：關網後**不承諾**仲有回收程序；瀏覽器睇到餘額 ≠ 仲可以轉走；源鏈提交成功或確認 **唔等於** 轉移已完成；部分路線嘅發起／完成／claim 截止**可以早過**鏈停擺日。對 CEX 嚟講，呢幾句已經夠寫進 incident playbook。

Abstract 本身係建喺 **ZK Stack** 上嘅 **ZK rollup**（L2BEAT 另外標它屬 Elastic Chain），EVM compatible，gas 係 **ETH**，DA 走以太坊 blob。主網 chainId **2741**，測試網 **11124**（測試網地址不能進主網庫）。官方公共 RPC `https://api.mainnet.abs.xyz`，explorer `https://abscan.org/`。L2BEAT 寫作日評為 **Stage 0**：緊急升級路徑 **無退出窗口**，常規升級約 5 日；validity proof 有約 **1 日 execution delay**。關網當下更重要嘅唔係再討論上架，而係：**庫存同用戶在途單，趕唔趕得切喺截止前完整離開呢條 L2。**

官方把交易生命週期分成四層，入帳同「橋出是否完成」都要跟呢個模型，**唔好把 L2 soft confirmation 當成最終**：

1. **Abstract (Processed)：** sequencer 已執行，給用戶 soft confirmation（成功／失敗）。呢層只係 L2 視角。
2. **Ethereum (sending)：** sequencer 用 `commitBatches` 把多個 batch 以 **state diff** 交上 L1，資料放喺 EIP-4844 blob。
3. **Ethereum (validating)：** prover 交 ZK-SNARK，L1 用 `proveBatches` 驗證。
4. **Ethereum (executing)：** 官方寫 validation 之後不久會呼叫 `executeBatches`，**此時狀態先 finalized**，L2 logs 嘅 Merkle tree 亦會被保存。CEX 認 L2→L1 到帳，要等呢一層（再加 L1 塊本身 finalized），而唔係 L2 發起成功。

官方 Bridges 頁：L1→L2 入金大約 **15 分鐘**；L2→L1 出金因為內建 withdrawal delay，**目前可達 24 小時**；native bridge 收 ETH 同 ERC-20，除 gas 外唔另收橋費。亦即係：你 12 月 14 日先喺 L2 發起，好可能趕唔切喺 15 日之前完成 L1 claim。條款又寫部分路線截止可以更早——庫存退出要**提早好多日**，唔好卡死線。

官方 Deployed Contracts（主網；唔好同測試網搞亂）：

- WETH9：`0x3439153EB7AF838Ad19d56E1571FBD09333C2809`（**唔係** OP Stack 嘅 `0x4200…0006`，亦唔係 Scroll 嘅 `0x5300…0004`）
- USDC：`0x84A71ccD554Cc1b02749b35d22F684CC8ec987e1`
- USDT：`0x0709F39376dEEe2A2dfC94A58EdEb2Eb9DF012bD`

寫作日 Circle 原生 USDC 表同 CCTP domain 表都**沒有** Abstract，USDT0 官方 deployments 亦**沒有** Abstract。官方雖然把呢個地址標成「USDC」，**唔好當 Circle 原生、唔好開 CCTP、唔好發明 USDT0 科目**。橋出只認目標鏈實收嘅幣同淨額。

官方 L1 合約頁列出 Diamond Proxy `0x2EDc71E9991A962c7FE172212d1aA9E50480fBb9`、BridgeHub `0x303a465b659cbb0ab36ee643ea362c509eeb5213`、Shared Bridge L1 `0xd7f9f54194c633f36ccd5f3da84ad4a1c38cb2cb`、L2 Shared Bridge `0x954ba8223a6BFEC1Cc3867139243A02BA0Bc66e4`。但 L2BEAT 記錄 sharedBridge 嘅 commit／prove／execute 合約 historically 換過幾次（寫作日 prove／execute 用 `0xC62BDE55caaB102714c6b9F7e29e05D9237EfD83`，由 2026-06-29 起）。庫存退出應走**官方 native bridge／Migration Hub 介面**，唔好自己硬編碼一份可能過期嘅 sharedBridge 地址去「手動 redeem」。

## 面試短答

**永久關網 ≠ 臨時停擺。** 官方宣布 Abstract 於 **2026-12-15** 關網（Migration Hub 無寫精確鐘點／時區），到期後正常交易處理永久結束，**不承諾**關網後回收。CEX 應立即：**停接受提到 Abstract、停該鏈充值入帳通道**；公告叫用戶把 Abstract 網絡餘額提到交易所已支援嘅鏈（或自行經官方 Migration Hub／native bridge 橋去以太坊）；同時把自身熱／冷錢包喺 Abstract 嘅庫存，經**官方 native bridge** 盡早橋回以太坊。官方寫 L2→L1 目前可達 **24 小時** delay，條款又寫部分路線截止可早過關網日，所以要預留遠大於 24 小時嘅緩衝，而且只認 L1 `executeBatches`／claim 後嘅**實收淨額**。源鏈交易成功 ≠ 已到主網。關網後瀏覽器仲見到餘額，亦不代表可轉。Circle／CCTP／USDT0 官方表寫作日都沒有 Abstract，唔好開呢啲通道。呢個 SOP 同「升級窗口暫停、恢復後補掃」唔能混用。

## 常見追問（連答案）

**Q1：可唔可以當臨時停擺，暫停幾日等官方「救人」？12 月 15 日當日先發起橋出得唔得？**  
A：唔可以。官方同條款都當呢日係正常交易處理永久結束，而且**不承諾**關網後回收。native bridge 出金目前可達 24 小時，再加上 L1 claim、擠塞、同「路線截止可以更早」，15 日當日先發起隨時趕唔切。要提早退出庫存，並盯官方頻道有冇改期，但唔好把「可能改期」寫成可以等到最後一日。

**Q2：用戶喺我哋凍結充值之後，仍然轉咗幣入 Abstract 充值地址，點算？explorer 關網後仲顯示有餘額呢？**  
A：鏈喺停擺前仍然可能收款，凍結只係交易所唔再入帳。要提早公告、關閉充值地址展示、拒絕新充值入帳。若凍結前已入帳，呢筆庫存一樣要喺截止前橋走。關網後 explorer 餘額唔代表可轉，條款明確唔承諾回收——唔好同用戶承諾「到時一定救到」。已發起但未完成嘅橋，跟官方狀態同 L1 實收，唔好見到 L2 成功就當完成。

**Q3：可唔可以開 CCTP／當 Circle 原生 USDC，或者用第三方橋「快啲」清空金庫？WETH／USDT 抄其他 L2？**  
A：寫作日 Circle USDC 表同 CCTP 表都沒有 Abstract，官方 USDC 地址 `0x84A7…87e1` **唔好當原生、唔好開 CCTP**。USDT 用官方 `0x0709…12bD`，USDT0 官方表沒有 Abstract。WETH 係 `0x3439…2809`，唔好抄 `0x4200…0006`。第三方橋（Hub 可引導去其他路線）安全模型同官方 native 唔同；金庫優先官方 native bridge，若用第三方只認目標鏈實收淨額，而且要確認嗰條路線喺截止前仍然支援 **From = Abstract**。

**Q4：L2 soft confirmation 係咪已經夠穩？強制納入／自己交證明可唔可以喺截止後再救？**  
A：官方生命週期寫狀態要到 L1 `executeBatches` 先 finalized；soft confirmation 只係 Processed。L2BEAT 仲寫 validity proof 約有 1 日 execution delay。關網 SOP 更關鍵：一旦正常交易處理結束，官方不承諾仲有出口。唔好把 Stage 0 嘅逃生門、或者「ZK 終會喺 L1 完結」寫成關網後一定救到嘅程序。

**Q5：測試網、Abstract Global Wallet、NFT／鎖在應用內嘅倉，對 CEX 有冇影響？**  
A：測試網 chainId 11124 同測試網合約不能進主網庫。AGW 係用戶側錢包產品，同交易所分配嘅充值地址唔同學，唔好假設關網後官方會代為恢復 AGW 資產。NFT、質押、應用內餘額，條款要求跟各項目自己嘅遷出指示，可能要先從應用提出再橋；CEX 若只上咗 ETH／ERC-20，就集中清自己控制嘅地址，並喺公告講清楚唔代遷應用內倉。

## 小練習（題目 + 參考答案）

**題目：** 產品已經上咗 Abstract。而家官方宣布 2026-12-15 關網。方案係：(1) 當普通停擺，只暫停充提，等官方「一定會出回收程序」再處理庫存；(2) 12 月 15 日先從熱錢包發起 native bridge，理由係官方寫最多 24 小時，一日夠；(3) 用戶 L2 橋出交易已成功，即刻喺主網入帳／記庫存已轉出；(4) 把官方 USDC 當 Circle 原生，開 CCTP domain = 2741，WETH 複用 `0x4200…0006`；(5) 凍結充值後仍然入帳遲到嘅 Abstract 充值，並且向客服承諾關網後 explorer 仲見到餘額就可以救；(6) 自己按一份舊文件嘅 Shared Bridge 地址寫 redeem 腳本，並把測試網 11124 嘅 USDC 一併寫進主網庫當備用。邊啲要拒？點改？

**參考答案：** 全部都要拒，改法如下。

1. 呢個係**永久關網**，唔係臨時停擺。官方同條款不承諾關網後回收。立即停「提到 Abstract」同該鏈充值通道，同時開始把自身庫存經官方 native bridge／Migration Hub 橋回以太坊。
2. 官方寫 L2→L1 **目前可達 24 小時**，再加 L1 claim、擠塞、同路線截止可早過 15 日。要提早好多日完成，唔好 15 日當日先發起。Hub 無寫死鐘點，唔好自訂一個 UTC 午夜當保證。
3. 源鏈成功 ≠ 已到主網。要等 L1 `executeBatches`／官方 claim 完成，只認目標鏈實收淨額。
4. 寫作日 Circle／CCTP／USDT0 都沒有 Abstract。USDC／USDT／WETH 用官方主網地址 `0x84A71ccD554Cc1b02749b35d22F684CC8ec987e1`、`0x0709F39376dEEe2A2dfC94A58EdEb2Eb9DF012bD`、`0x3439153EB7AF838Ad19d56E1571FBD09333C2809`，按 `(2741, contract)` 開科，唔好開 CCTP。
5. 凍結後嘅遲到鏈上轉入唔好默認入帳；提前公告。關網後 explorer 餘額 ≠ 可轉，唔好承諾一定救到。
6. sharedBridge 合約歷史上換過，唔好硬編碼舊地址。走官方介面。**11124 測試網地址絕對不能進主網庫。**
