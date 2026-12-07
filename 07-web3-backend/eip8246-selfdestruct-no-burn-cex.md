# EIP-8246：移除 SELFDESTRUCT 燒 ETH，對 CEX 充值掃鏈／對帳

> 銜接：而家 SELFDESTRUCT 強制轉帳、唔觸發 receive，見 [eth-non-tx-balance-changes.md](./eth-non-tx-balance-changes.md)；Cancun 之後多數情況唔再刪舊合約 code，見 EIP-6780。ETH 轉帳出系統 Transfer log 見 [eip7708-eth-transfer-logs-cex.md](./eip7708-eth-transfer-logs-cex.md)（7708 依賴 8246，唔再處理「燒俾自己」呢類舊邊緣）。今日講 **剩餘嘅 SELFDESTRUCT 燒幣路徑都會冇**，唔好同 EIP-7778（區塊 refund 會計）或者「ETH 再亦唔會被銷毀」（EIP-1559 base fee 仍然燒）混為一談。

官方（以 2026-12-07 文件為準）：[EIP-8246](https://eips.ethereum.org/EIPS/eip-8246)、[EIP-7773 Hardfork Meta](https://eips.ethereum.org/EIPS/eip-7773)、[ethereum.org Glamsterdam](https://ethereum.org/roadmap/glamsterdam/)、[EF 2026-12-01 Hoodi 重排期](https://blog.ethereum.org/2026/12/01/glamsterdam-hoodi-reschedule)。**已列入 Glamsterdam Scheduled for Inclusion**（頁面仍標 Last Call，deadline 2026-11-04）。Sepolia 已於 **2026-10-06 13:53:36 UTC**（香港時間 21:53:36）激活；Hoodi 訂於 **2026-12-15 19:12:24 UTC**（epoch 143,616；香港時間 **2026-12-16 03:12:24**）。**主網日期仍未定**，唔好自創激活日。

規格（EIP-8246 原文）只改「同一筆交易入面先創建、再 `SELFDESTRUCT`」呢條剩餘燒幣路徑；**唔係同一筆交易創建**嘅合約，行為同 EIP-6780 一樣，呢條 EIP 唔改：

1. 同一筆交易、beneficiary 係自己：帳戶餘額**維持不變**（唔再燒）。
2. 交易結束做 finalization 時，被標記要 selfdestruct 嘅帳戶**唔再成個刪走**，而係：
   - nonce 重設為 0
   - **balance 不變**
   - code 清空
   - storage 全部清空
3. 若最終餘額係 0，帳戶按 EIP-161 視為空帳戶，仍然會從 state 刪除。
4. 若最終餘額 > 0，帳戶會留喺 state，變成「淨係得餘額」嘅帳戶：空 code、空 storage、nonce 0。

EIP 用主網重放到大約區塊 25M 嘅結果：Cancun 之後得 **2** 筆行呢條剩餘燒幣路徑；交易結束先燒走餘額嘅個案係 **0**；Cancun 前歷史自燒合共 54 筆。影響面好窄，但語意要改對。EIP 亦寫：呢個改動會拿掉「ETH 可以經 EVM 離開總供應」嘅最後一條路徑——**唔包括** EIP-1559 嘅 base fee 銷毀，面試唔好講成「ETH 以後都唔會被燒」。

## 人話（從你熟的 CEX）

可以咁想：以前有一條好偏門嘅「燒幣通道」——合約喺**同一筆交易入面剛被創建**，再 `SELFDESTRUCT`，beneficiary 填自己，或者之後仲有人打 ETH 入呢個已標記要銷毀嘅帳戶，交易結束時呢啲 ETH 會從總供應消失。Cancun（EIP-6780）已經令多數舊合約 `SELFDESTRUCT` 只係轉走餘額、唔再刪 code；8246 把剩低嗰啲同一筆交易嘅燒幣個案都關掉。

對 CEX 掃鏈，重點唔係「而家會成日見到燒幣」，而係模型要改：

- 同一筆交易自毀之後，地址上可能**仲有 ETH**，只係 code／storage 空咗、nonce 變 0，睇落似「合約沒了」。只認 `getCode` 空、或者當 ETH 已被燒，對帳就會對唔返。
- 呢類「淨餘額帳戶」之後仍然可以用 `CREATE2` 喺同一地址重新部署。`(sender, salt, initcode)` 係公開數據；若 sender 係**任何人都可以用嘅 factory**（包括 [EIP-7997](./eip7997-deterministic-factory-cex.md) 嗰個），別人可以重新部署並取走呢筆留下來嘅餘額。
- 呢條係 **L1 規則**。EIP 明文寫：有啲 L2 經常靠呢個燒幣行為，要自己做遷移。OP Stack 嘅 `L2ToL1MessagePasser`（`0x4200000000000000000000000000000000000016`）有 permissionless `burn()`，做法就係創建一個建構函式會 `SELFDESTRUCT` 俾自己嘅合約，以免 L2 上嘅 ETH 供應膨脹。用呢套 codebase 嘅鏈（唔限於大家口中嘅 OP 鏈）都會繼承呢個依賴，除非改 predeploy。呢類係用 `CREATE` 部署，唔係 `CREATE2`，所以留下嚟嘅淨餘額帳戶**唔能**用上面講嘅 CREATE2 模式重建。CEX 唔好假設「L1 一升級，L2 出金／銷毀會計自動跟住正確」。

## 面試短答

EIP-8246 列入 Glamsterdam（Sepolia 已激活，Hoodi 2026-12-15 19:12:24 UTC，主網未排期）：拿走 `SELFDESTRUCT` 剩餘嘅燒 ETH 路徑。同一筆交易入面創建再自毀時，餘額保留；交易結束只清空 code／storage、nonce 歸 0，有餘額就變成淨餘額帳戶，零餘額先按 EIP-161 刪帳戶。非同一筆交易創建嘅合約，行為同 EIP-6780，呢條唔改。CEX 掃鏈要靠餘額差異兜底，唔好把「code 空咗」當成 ETH 已燒或已轉走；呢類地址之後可能被 CREATE2 重建並取走餘額。唔好同 7778、亦唔好同「1559 都唔燒」搞亂。L2（尤其 OP Stack `burn()`）要獨立遷移計劃，唔好直接套 L1。

## 常見追問（連答案）

**Q1：係咪代表 SELFDESTRUCT 完全沒了，再亦轉唔到 ETH？**  
A：唔係。6780 之後、唔係同一筆交易創建嘅合約，`SELFDESTRUCT` 仍然係「把餘額強制轉去 beneficiary、唔執行對方 receive／fallback」，呢點 8246 唔改。改嘅只係同一筆交易創建後再自毀時，唔再把餘額燒走。掃鏈仍然要 trace 捉 `SELFDESTRUCT`，beneficiary 入帳仍然唔能只靠對方合約 event。

**Q2：之後 ETH 係咪再亦唔會被銷毀？**  
A：唔好咁答。EIP 講嘅係 **EVM 入面**最後一條令 ETH 離開總供應嘅機制沒了。EIP-1559 嘅 base fee 仍然會燒。面試如果答「協議以後都唔燒 ETH」就偏咗。

**Q3：淨餘額帳戶同普通未部署地址有咩分別？對充值有無影響？**  
A：都係空 code，但呢個帳戶**已經喺 state 入面、仲有餘額**，nonce 係 0。ETH 其實仲喺呢個地址，唔係燒咗。若佢剛好運係 CEX 要掃嘅地址，餘額對帳會見到「無 tx／無 code 但多咗錢」或者「合約沒了但錢仲在」。應走人工審核＋餘額差異兜底，唔好自動當已燒或已入用戶帳。之後若有人用同一 `CREATE2` 參數重建合約，呢筆餘額可以被新 code 控制。

**Q4：同 EIP-7708、EIP-7778 點分？**  
A：7708 係「非零、轉去另一個帳戶嘅 ETH」出系統 `Transfer` log，依賴 8246 先唔使處理自燒呢類舊邊緣；自燒本身本來就唔會出「轉去另一帳戶」嘅 log。7778 改嘅係區塊 gas 會計唔再扣 refund，同燒唔燒 ETH 無關。值班唔好把「對帳少咗 ETH」安到 7778。

**Q5：L2、主網未排期，而家要做咩？**  
A：L1 主網未生效前，用 Sepolia（已激活）同即將到來嘅 Hoodi 對一下：同一筆交易自毀後，地址係咪仲有餘額、code 係咪空、之後 CREATE2 能不能重建。盤點依賴 OP Stack `burn()` 或「L2 ETH 供應會被燒走」嘅出金／對帳假設，等官方遷移方案，唔好自行當 L2 已跟 L1。主網日以客戶端同 EF 公告為準。

## 小練習（題目 + 參考答案）

**題目：** 主網激活後，掃鏈見到一筆同一交易內 `CREATE2`＋`SELFDESTRUCT`（beneficiary 係自己）嘅合約，`getCode` 變空，值班當 ETH 已燒、對帳不記呢個地址。數個區塊後，同一地址突然有 code，餘額被轉走。另一組同事把呢件事解釋成「1559 都唔燒了，總供應對唔到」，又把一條 OP Stack L2 出金記錄嘅 L2 側 `burn()` 當已經同 L1 一樣唔再銷毀、直接改 L2 供應會計。問題喺邊？點改？

**參考答案：**

- **先分清燒同留：** 8246 之後，同一筆交易自毀唔再燒 ETH。code 空只代表 code／storage 被清、nonce 歸 0；有餘額就會留低成淨餘額帳戶。當「已燒」會令對帳少記一筆仍在鏈上嘅 ETH。
- **後面嗰筆轉走唔係無主：** `(factory, salt, initcode)` 公開，permissionless factory 上任何人都可以 `CREATE2` 重建並控制呢筆餘額。要告警嘅係「空 code 但仍有餘額嘅地址」，同後續重建，而唔係當佚失。
- **唔好改 1559 供應模型：** 8246 只收掉 EVM `SELFDESTRUCT` 燒幣路徑，base fee 仍然燒。總供應對唔到要分開查，唔好併成同一結論。
- **L2 唔能直接套：** OP Stack `burn()` 靠嘅正正係呢條會被 8246 拿掉嘅路徑；EIP 要求 L2 獨立遷移。未有官方方案前，唔好假設 L2 出金／供應會計已經同 L1 一齊改。呢類 `burn()` 用 `CREATE` 留下嘅淨餘額帳戶，亦唔能用 CREATE2 重建去「執返」。
- **Playbook：** 餘額差異兜底繼續留；SELFDESTRUCT 後仍有餘額嘅地址入人工隊列；用 Sepolia／Hoodi 回歸「自毀 → 淨餘額 → 可被 CREATE2 重建」；L2 跟各鏈公告，唔跟 L1 日期一刀切。
