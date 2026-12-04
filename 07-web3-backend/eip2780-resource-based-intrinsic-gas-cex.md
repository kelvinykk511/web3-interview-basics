# EIP-2780：資源制 intrinsic gas，對 CEX ETH 出金

> 銜接：狀態 gas 分帳同首次收款見 [glamsterdam-eip8037-8038-state-gas-cex.md](./glamsterdam-eip8037-8038-state-gas-cex.md)，合約收款寫死 21000／2300 見 [eth-withdrawal-to-contract-wallet.md](./eth-withdrawal-to-contract-wallet.md)，出金 bump 見 [withdrawal-gas-bump-ops.md](./withdrawal-gas-bump-ops.md)，ETH 轉帳 log 見 [eip7708-eth-transfer-logs-cex.md](./eip7708-eth-transfer-logs-cex.md)，升級熔斷見 [chain-upgrade-halt-playbook.md](./chain-upgrade-halt-playbook.md)。今日講 **點解「轉 ETH 寫死 21000」喺 Glamsterdam 之後會上鏈但幣冇走**。calldata 地板加價見 [eip7976-increase-calldata-floor-cex.md](./eip7976-increase-calldata-floor-cex.md)。

官方（以 2026-12-04 文件為準）：[EIP-2780](https://eips.ethereum.org/EIPS/eip-2780)、[EIP-7773 Hardfork Meta](https://eips.ethereum.org/EIPS/eip-7773)、[ethereum.org Glamsterdam](https://ethereum.org/roadmap/glamsterdam/)、[EF 2026-12-01 Hoodi 重排期](https://blog.ethereum.org/2026/12/01/glamsterdam-hoodi-reschedule)。**已列入 Glamsterdam Scheduled for Inclusion**。Sepolia 已於 **2026-10-06 13:53:36 UTC**（香港時間 21:53:36）激活；Hoodi 訂於 **2026-12-15 19:12:24 UTC**（epoch 143,616；香港時間 **2026-12-16 03:12:24**），同期 gas limit 升至 200M。**主網日期仍未定**，唔好自創激活日。EF 寫：先前因 EIP-8037 同主網合約互動而延期，ACDC #192 決定不改協議繼續升級。183,600 呢個 state-gas 數字係 `STATE_BYTES_PER_NEW_ACCOUNT × CPSB`（EIP-8037），CPSB 若更新會一齊變。

規格常數（EIP-2780 原文，部分來自 8037／8038）：

| 常數 | 值 | 含義 |
| --- | --- | --- |
| `TX_BASE_COST` | 12,000 | 簽名還原、發送方帳戶讀寫、納入區塊 |
| `COLD_ACCOUNT_ACCESS` | 3,000 | 收款方按冷帳戶計（intrinsic 固定冷價，access list 都唔減） |
| `TX_VALUE_COST` | 6,000 | 非零轉帳：收款方餘額寫入 ＋ EIP-7708 transfer log |
| `STATE_BYTES_PER_NEW_ACCOUNT × CPSB` | **183,600** | 新建帳戶葉嘅 state gas（runtime；可隨 CPSB 變） |

常見路徑（省略 calldata／access list；執行另外計）：

| 案例 | Intrinsic（execution） | Runtime | 合計 |
| --- | --- | --- | --- |
| 轉 ETH 去已存在 EOA | 21,000 | 0 | **21,000**（同舊） |
| 轉 ETH 去**全新帳戶** | 21,000 | 183,600 state | **21,000 + 183,600** |
| 轉 ETH 去 EIP-7702 已授權帳戶 | 21,000 | 3,000 ＋合約執行 | **24,000 + 執行** |
| 自轉（`from == to`） | 12,000 | 0 | 12,000 |
| 零值交易去另一個 EOA／空帳戶 | 15,000 | 0 | 15,000 |

## 人話（從你熟的 CEX）

好多出金 bot 對「純轉 ETH」寫死 `gasLimit = 21000`，因為十年嚟呢條都係標準轉帳價。用戶提到一個**從未上過鏈**嘅新錢包，以前都係 21000，幣會到。

EIP-2780 把呢筆「一律 21000」拆開：簽名同發送方 12,000、收款方冷訪問 3,000、轉帳寫餘額同 transfer log 6,000——轉去**已存在**嘅 EOA，加起來仍然係 21,000，日常舊地址出金表面唔變。但轉去一個**鏈上仲未有帳戶**嘅地址，等於永遠寫多一筆狀態，要另外俾 EIP-8037 嘅新建帳戶 state gas（寫作日 183,600）。ethereum.org 將總價寫成大約 **204,600**，約十倍。

更關鍵嘅係計費時機。可以唔讀狀態就算到嘅部分叫 **intrinsic gas**，只呢部分用嚟決定交易**合唔合法、可唔可以入塊**。新帳戶、解析 7702 授權呢啲要睇狀態嘅，叫 **runtime gas**，喺已經判定有效、進入第一個 EVM frame **之前**先扣。所以：你用 21000 提到新地址，intrinsic 過關，交易**會被打包**；但 runtime 不夠，執行被跳過、預執行狀態回滾。結果係：上鏈、發送方 nonce 加、手續費照扣、**ETH 冇轉走**。呢個唔係「節點拒收」，亦唔可以用 RBF 把同一張已上鏈嘅失敗單救返。

用戶提到全新地址係常態，唔係角落案例。另外，收款方若已做 EIP-7702 授權，表面仍係 EOA，但要再俾至少 3,000 去載入委託目標，再加合約執行；寫死 21000 同樣會 runtime OOG。

## 面試短答

EIP-2780 把扁平 21,000 intrinsic 拆成按實際資源計嘅組件，列入 Glamsterdam（Sepolia 已激活，Hoodi 2026-12-15 19:12:24 UTC，主網未排期）。轉 ETH 去已存在 EOA 仍然 21,000；轉去全新帳戶要另加當時嘅新建帳戶 state gas（寫作日 183,600）。Intrinsic 只決定可唔可以入塊；新帳戶／7702 解析等 runtime 費用唔夠時，交易仍然入塊，狀態回滾，手續費扣除，ETH 唔會到帳。CEX 唔可以再對純 ETH 出金寫死 21000，要以 `eth_estimateGas`（對已支援分叉嘅節點）加 buffer，並用 receipt／收款餘額（以及 7708 transfer log）確認成功——**已打包 ≠ 出金成功**。數字隨 CPSB 可變，主網日未定，而家做回歸同 playbook，唔好提前把主網常數當已生效。

## 常見追問（連答案）

**Q1：同 11 月講嘅 EIP-8037／8038 係咪同一件事？**  
A：唔係，但係一套。8037／8038 改「狀態有幾貴、execution gas 同 state gas 點分帳」。2780 改「交易入場費 21,000 點拆、邊啲算 intrinsic、邊啲留到 runtime」。全新帳戶嘅 183,600 就係 8037 嘅價，經 2780 加喺頂級轉帳上。只識「首次 ERC-20 收款會貴」唔夠，要另外講：寫死 21000 嘅 ETH 出金，會以「上鏈但幣冇走」嘅方式爆。

**Q2：已打包係咪就可以把出金標成成功？**  
A：唔可以。以前純 ETH 轉去 EOA，打包幾乎等於到帳；2780 之後，gasLimit 只夠 intrinsic、唔夠 runtime 嘅單同樣會入塊。要以 receipt 顯示執行成功，再核對收款地址餘額（或 7708 transfer log）。值班唔好見到 tx hash 已上鏈就當用戶已收到，否則會重複出金或客訴「鏈上都有單但錢包冇幣」。

**Q3：估少 gas，係咪同 EIP-7976 一樣被交易池拒絕？**  
A：唔同，面試好易混。7976／7623 嘅 calldata 地板係 **validity**：`gasLimit` 低過地板，交易無效，入唔到池，bump tip 冇用，要重簽。2780 嘅新建帳戶費係 **runtime**：21000 已經通過 intrinsic，交易會入塊但回滾。一個「只更新咗地板、ETH 出金仲寫死 21000」嘅系統，地板路徑睇落正常，新地址 ETH 出金卻會默默失敗。

**Q4：點樣判斷對方係全新帳戶？7702 點處理？**  
A：空帳戶通常係 nonce=0、餘額=0、無 code。但唔好只靠呢個分檔就寫死 204,600：CPSB 可能改，而且 7702 已授權帳戶有 code，走嘅係「21,000 + 冷訪問 + 合約執行」，唔係新建帳戶價。穩陣做法係每次簽名前用已升級節點做 `eth_estimateGas`，再加 buffer 同單筆上限；Sepolia 已經可以做回歸。

**Q5：主網未排期，而家要做咩？**  
A：清出金／歸集路徑上所有寫死 21000／「打包即成功」；用 Sepolia（已激活）同即將到來嘅 Hoodi 跑「舊 EOA／全新地址／7702 授權地址／合約收款」四組案例；失敗要入鏈上失敗態，唔好當 pending 去 bump。主網日以客戶端同 EF 公告為準，唔好估日切生產參數。

## 小練習（題目 + 參考答案）

**題目：** ETH 出金 bot 寫死 `gasLimit = 21000`，監控把「已入塊」當成成功。Glamsterdam 主網上線後第一日，多筆提到全新地址嘅出金：explorer 見到交易，熱錢包 nonce 已加、手續費已扣，但用戶冇收到 ETH。值班先按卡 nonce／低 tip 去做 RBF，然後對同一 `client_oid` 再簽一筆 21000 重試。問題喺邊？點改？

**參考答案：**

- **先分清失敗模式：** 呢批單通過咗 intrinsic，所以會入塊，唔係交易池拒收，亦唔係 tip 太低。RBF 救唔到一筆已經上鏈、runtime OOG、狀態已回滾嘅交易。再簽同一 21000，只會再燒手續費，幣仍然唔到。
- **確認要以執行結果為準：** 查出金狀態機，「已打包」唔等於成功。要睇 receipt 同收款餘額（或 7708 log）。呢批應標成鏈上失敗，而唔係已完成或仍 pending。
- **改估算：** 刪寫死 21000，簽名前 `eth_estimateGas` ＋ buffer。回歸至少覆蓋舊 EOA（應仍約 21,000）、全新地址（要預留 state gas）、7702 授權同合約收款。
- **重試策略：** 對已上鏈失敗單，用新估算重簽新交易；唔好 bump 舊單。同時核對熱錢包實際餘額，避免以為已付而重複或漏補。
- **Playbook：** 主網激活前用 Sepolia／Hoodi 跑上述案例；激活後監控「入塊但未到帳」比率，必要時暫停 ETH 出金而唔係盲目重試。
