# EIP-7954：提高合約大小上限，對 CEX 部署／上架審核

> 銜接：同一 Glamsterdam 嘅狀態 gas 分開計量見 [glamsterdam-eip8037-8038-state-gas-cex.md](./glamsterdam-eip8037-8038-state-gas-cex.md)；Fusaka 單筆交易 gas 上限見 [eip7825-tx-gas-limit-cap-cex.md](./eip7825-tx-gas-limit-cap-cex.md)；CREATE2 派充值地址見 [create2-deposit-addresses.md](./create2-deposit-addresses.md)。今日講 **上限本身放寬**，唔好同「部署變平」或者「一塊一定塞得落 64KiB」混為一談。

官方（以 2026-12-08 文件為準）：[EIP-7954](https://eips.ethereum.org/EIPS/eip-7954)、[EIP-7773 Hardfork Meta](https://eips.ethereum.org/EIPS/eip-7773)。**已列入 Glamsterdam Scheduled for Inclusion**（頁面仍標 Last Call，deadline 2026-11-01）。同一條時間線：Sepolia 已於 **2026-10-06 13:53:36 UTC**（香港時間 21:53:36）激活；Hoodi 訂於 **2026-12-15 19:12:24 UTC**（epoch 143,616；香港時間 **2026-12-16 03:12:24**）。主網：EIP-7773 嘅激活表仍未填主網；ethereum.org（2026-12-02 更新）仍寫主網日期未定。ACDE 於 **2026-12-03** 擬定主網目標 **2027-01-26**（epoch 505600），條件係 Hoodi 順利。**呢個係目標，未鎖定**，唔好寫成已排期。

規格（EIP-7954 原文）只改兩條上限，冇其他協議改動：

1. EIP-170 嘅**已部署 runtime code** 上限：24KiB（24,576 bytes，`0x6000`）→ **64KiB（65,536 bytes，`0x10000`）**。
2. EIP-3860 嘅 **initcode** 上限：48KiB（49,152 bytes，`0xC000`）→ **128KiB（131,072 bytes，`0x20000`）**。

比例仍然係 2:1。Initcode 係創建交易帶埋嘅建構 bytecode（包括 constructor）；runtime 係 constructor 交返、真正存入 state 嘅 code。兩條都係共識有效性檢查：超過就部署失敗。舊合約唔會自動變大；要更大邏輯，只能重新部署（或者換一個更大嘅 proxy implementation）。

## 人話（從你熟的 CEX）

可以咁想：以前合約「可執行檔」最多 24KiB，複雜產品就要拆成多個合約或者靠 proxy／diamond。7954 把呢個天花板抬到 64KiB，initcode 抬到 128KiB。對交易所，日常 ETH／ERC-20 出金唔會因為呢條而變大或變細——出金交易嘅 calldata 唔係合約 code。

真正要改嘅係三類後台假設：

- **部署工具／工廠：** 自己寫死「bytecode > 24KiB 就拒」嘅校驗，分叉後會誤殺本來合法嘅部署。CREATE2 充值地址公式本身唔變，但若 factory 嘅 initcode 變長，要確認鏈上真係接受。
- **上架審核／掃鏈存 code：** 若緩衝、反編譯或者「code 長度」欄位按 24KiB 截斷，大於 24KiB 嘅新代幣合約會被睇成較短，漏睇後面嘅邏輯（黑名單、稅、hook）。
- **部署成本唔係 7954 減價：** 7954 明文只改大小上限。同一升級嘅 EIP-8037 把 code deposit 改成按狀態字節計，`CPSB = 1530` gas／byte。64KiB runtime 單係 code deposit 狀態 gas 就係 `65,536 × 1,530 = 100,270,080`。另外，8037 令 EIP-7825 嘅 **16,777,216** 只卡 **execution gas**；狀態 gas 由 `tx.gas` 支付，`tx.gas` 上限係 `TX_MAX_TOTAL_GAS_LIMIT = 2^32 − 1`。所以「單筆 gasLimit 超過 16,777,216 一律非法」呢條 Fusaka 後台規則，喺 Glamsterdam 之後唔可以再一刀切套落部署交易。

區塊仍然有預算。區塊層以瓶頸維度（execution 或 state）對區塊 gas limit。若主網區塊 gas limit 仍係約 60M 量級，單係 100.3M 嘅 code-deposit 狀態 gas 已經放唔入一塊。Hoodi 同期把區塊 gas limit 升到 200M，係**測試網設定**，唔好當成主網下限。結論：上限 64KiB 係「協議允許咁大嘅合約存在」，唔係「任何一塊都部署到咁大」。

## 面試短答

EIP-7954 列入 Glamsterdam（Sepolia 已激活，Hoodi 2026-12-15 19:12:24 UTC；主網只有 2027-01-26 目標、未鎖定）：把可部署 runtime 從 24KiB 提到 64KiB，initcode 從 48KiB 提到 128KiB。舊合約不變。呢條唔改 gas 價。同一升級嘅 8037 令存 code 按 1,530 gas／byte 計狀態 gas，滿 64KiB 單係 code deposit 約 1.003 億狀態 gas；7825 嘅 16,777,216 只再限制 execution gas。CEX 要拆走部署腳本同審核工具裡寫死嘅 24KiB，亦唔好把「tx.gasLimit > 16,777,216」一律當非法。上限提高 ≠ 一塊塞得落，要睇區塊 gas limit 同狀態 gas 預算。

## 常見追問（連答案）

**Q1：上限變大，係咪代表部署合約平咗？**  
A：唔係。7954 自己寫明只改大小上限，冇其他協議改動。同一 Glamsterdam 嘅 8037 反而把新建狀態（包括 code deposit）加價，而且同 execution gas 分開計。面試如果答「合約可以更大所以更平」就偏咗。

**Q2：Fusaka 之後單筆最多 16,777,216，點樣部署一個要成億狀態 gas 嘅大合約？**  
A：8037 之後，16,777,216 只卡 execution gas。狀態 gas **先**用 `tx.gas` 高過呢個 execution 上限嘅部分（reservoir）；reservoir 用完，先再扣 execution 嗰邊嘅 `gas_left`。所以狀態 gas 唔係只能用超出 16,777,216 嘅部分，但大額 code deposit 通常仍要把 `tx.gas` 設高過 16,777,216 先夠。`tx.gas` 本身可以大過 16,777,216，協議上限係 `2^32 − 1`。但成筆交易仍然要放得入**區塊**嘅狀態 gas 預算。後台若繼續用「gasLimit > 16,777,216 就拒簽／拒廣播」，會擋住協議其實接受嘅大部署。出金批量仍然唔好無故加大 execution；呢度講嘅係部署／建狀態，唔係叫你拆掉出金嘅安全邊際。

**Q3：Initcode 128KiB、runtime 64KiB，點解兩個數？**  
A：Initcode 包含 constructor，constructor 跑完先 return 真正要存嘅 runtime。EIP-3860 允許 initcode 係 runtime 上限嘅兩倍，7954 保持呢個 2:1。Initcode 喺交易數據入面，唔會成份存入 state；存入 state 嘅係 runtime，而且 runtime 仍然不能超過 64KiB。審核時要分開睇「交易帶咗幾長 initcode」同「鏈上 code 幾長」。

**Q4：舊合約、L2、CREATE2 充值地址有冇變？**  
A：舊合約 code 唔會變長。L2 有自己嘅升級節奏，唔好假設所有 EVM 鏈喺 L1 Glamsterdam 同日改上限。CREATE2 地址公式仍然係 `keccak256(0xff ++ deployer ++ salt ++ initcodeHash)`；上限放寬唔改公式，只係允許更長嘅 initcode 參與哈希。用戶充值歸屬仍然用本鏈派址記錄。

**Q5：主網目標 2027-01-26，而家要做咩？**  
A：當目標，唔當已鎖定。Hoodi 2026-12-15 19:12:24 UTC 順利先會確認。而家可以：盤點寫死 24KiB／48KiB 嘅部署同審核校驗；盤點「gasLimit > 16,777,216 一律拒」有冇誤傷部署；用 Sepolia（已激活）睇大於 24KiB 嘅部署係咪成功、狀態 gas 同區塊預算點樣卡住。

## 小練習（題目 + 參考答案）

**題目：** 部署服務寫死兩條規則：runtime 超過 24,576 bytes 就拒；任何交易 `gasLimit > 16,777,216` 就拒簽。上架審核把合約 bytecode 存入 24KiB 緩衝。Glamsterdam 主網之後，一隻新代幣 runtime 約 40KiB 部署成功，但審核只存到前 24KiB，漏咗後面嘅黑名單邏輯。另一組想部署接近 64KiB 嘅合約，被「超過 16,777,216」擋咗，同事解釋成「7954 冇生效」同「部署應該更平」。問題喺邊？點改？

**參考答案：**

- **24KiB 校驗要跟分叉：** 7954 之後 runtime 上限係 65,536，initcode 係 131,072。寫死 24,576 會誤殺合法部署。改成按網絡／分叉配置，唔好寫死一個歷史常數。
- **審核緩衝截斷：** 鏈上合約可以大過 24KiB。存 code、反編譯、比對 bytecode 都要能放下 64KiB，否則黑名單／稅／hook 會喺截斷之後。上架清單加「code 長度」同完整 code hash。
- **16,777,216 唔再係成筆交易嘅總上限：** 8037 之後佢只卡 execution gas。大部署用較高 `tx.gas` 付狀態 gas。被後台拒簽 ≠ 7954 冇生效。要分開：協議拒，定係自己 signer 拒。
- **唔好講部署更平：** 7954 唔改價。code deposit 狀態 gas 係 1,530／byte；64KiB 單係呢部分約 100,270,080。再睇區塊狀態 gas 預算：60M 量級嘅區塊放唔落滿額 64KiB 部署。
- **Playbook：** 部署校驗、審核儲存、signer 嘅 gasLimit 上限三處分開改；用 Sepolia 回歸「>24KiB 部署」同「tx.gas 超過 16,777,216 但 execution 未超」；主網日以 Hoodi 之後嘅官方確認為準。
