# EIP-8061：提高退出與合併 churn，對 CEX 質押贖回／合併排期

> 銜接：質押生命週期同 exit 隊，見 [eth-staking-product-backend.md](./eth-staking-product-backend.md)；合併同 0x02，見 [eip7251-validator-consolidation.md](./eip7251-validator-consolidation.md)；執行層觸發退出見 [eip7002-el-triggerable-withdrawals.md](./eip7002-el-triggerable-withdrawals.md)。今日講 Glamsterdam 把**退出 churn 加大、合併 churn 獨立並加大**，但**激活上限維持**。

官方（以 2026-12-09 文件為準）：[EIP-8061](https://eips.ethereum.org/EIPS/eip-8061)、[EIP-7773](https://eips.ethereum.org/EIPS/eip-7773)、[Gloas beacon-chain](https://ethereum.github.io/consensus-specs/specs/gloas/beacon-chain/)。**已列入 Glamsterdam Scheduled for Inclusion**。依賴 **EIP-7251**（Pectra）。時間線同 8045：Sepolia 已激活；Hoodi **2026-12-15 19:12:24 UTC**（香港時間 2026-12-16 03:12:24）；主網目標 **2027-01-26**（epoch 505600）**未鎖定**。

規格要點（Gloas 常數）：

| 參數 | 值 | 意思 |
| --- | --- | --- |
| `CHURN_LIMIT_QUOTIENT_GLOAS` | `2**15` = 32,768 | 由 `2**16` 減半，專門畀激活同退出嘅比例計算 |
| `CONSOLIDATION_CHURN_LIMIT_QUOTIENT` | `2**16` = 65,536 | 合併用獨立商，方便以後單獨調 |
| `MAX_PER_EPOCH_ACTIVATION_CHURN_LIMIT_GLOAS` | `Gwei(2**8 * 10**9)` = **256 ETH** | 激活上限維持；**退出唔再食呢個上限** |

- `get_exit_churn_limit`：`max(最低 churn, 總活躍餘額 / 2**15)`，**無 256 ETH 上限**。
- `get_activation_churn_limit`：同樣比例，但再 `min` 256 ETH。
- `get_consolidation_churn_limit`：總活躍餘額 / `2**16`，無另外嘅 min／max。
- 弱主觀期公式把三種 churn 分開加權：退出每單位權重 4/3，激活 2/3，合併 2（合併等於一次退出加一次激活）。

EIP 用總質押約 **36M ETH** 做例子：

- 而家：激活同退出都被封頂，`A = E = 256 ETH`；合併 `C ≈ 293 ETH`。弱主觀期約 **15.7 日**。
- 8061 之後：退出 `E ≈ 1,098 ETH`（相對而家封頂大約 **4 倍**）；激活仍 **256 ETH**；合併 `C ≈ 549 ETH`（大約 **2 倍**）。弱主觀期約 **7.0 日**。

動機（EIP 原文）：退出隊曾經因為 Kiln 大規模退出拉長到 **四十日以上**。用而家參數，只靠激活／退出把大量 0x01 質押收細，最好情況都要約 **1.5 年**；合併隊全滿都要約 **1.3 年**。存款容量亦要留給新質押。

## 人話（從你熟的 CEX）

用戶贖回質押 ETH，後台其實有幾段隊，唔好合成一條：

1. **Exit 隊**：每個 epoch 只放行一定餘額嘅退出。8061 加大呢段，而且退出額度跟總質押比例走，唔再被 256 ETH 封頂。
2. **固定可提延遲**：排到 exit 之後，仲有 `MIN_VALIDATOR_WITHDRAWABILITY_DELAY` = **256 epochs ≈ 27 小時**。8061 **冇改**呢段。
3. **Sweep**：之後先輪到把錢打去提款地址。8061 冇把 sweep 改成立即到帳。
4. **激活隊**：新存款變成 active。上限仍係每 epoch **256 ETH**。用戶「存入質押」唔會因為 8061 變快。
5. **合併隊**：consolidation 有自己嘅 churn。8061 大約加倍，所內把大量 32 ETH validator 併成 0x02，排期可以短啲，但唔係一晚完成。

好似提款有「審批放行額度」同「放行後固定冷靜期」。加大放行額度，只縮短排隊；冷靜期照舊。若對外文案寫「贖回快 4 倍」，會把 27 小時同 sweep 忽略掉。擁擠時 exit 隊可以係幾日，空閒時 exit 隊本身好短，樽頸反而係嗰 27 小時。

弱主觀期由約 15.7 日降到約 7 日：離線太耐嘅共識節點，更早需要一個可信檢查點先安全跟上鏈。呢個係**節點運維**，唔係用戶贖回到帳時間。唔好把「弱主觀期 7 日」講成「贖回 7 日」。

## 面試短答

EIP-8061 列入 Glamsterdam，依賴 EIP-7251。退出 churn 取消 256 ETH 上限，並把商由 `2**16` 減半到 `2**15`，相對而家封頂大約 4 倍，並恢復跟總質押成比例。合併 churn 獨立成 `CONSOLIDATION_CHURN_LIMIT_QUOTIENT = 2**16`，大約加倍。激活上限維持 256 ETH。以約 36M ETH 計，弱主觀期約 15.7 日 → 約 7 日。CEX：用戶贖回只係 exit 隊可能變短；exit 之後 256 epochs（約 27 小時）同 sweep 不變；新質押激活唔加速。弱主觀期縮短係節點離線後要用檢查點嘅運維約束，唔好寫入用戶到帳 SLA。

## 常見追問（連答案）

**Q1：退出快 4 倍，用戶贖回係咪快 4 倍？**  
A：唔係。4 倍係相對「而家被 256 ETH 封頂嘅每 epoch 退出額度」。總時間仲包括固定約 27 小時可提延遲、sweep、同所內流動性墊付政策。Exit 隊本身唔長時，4 倍幾乎睇唔到。對外用「預計 exit 排隊 + 約 27 小時 + sweep」，唔好一個倍數。

**Q2：激活、退出、合併係咪同一條隊？**  
A：8061 之後唔係。激活有自己嘅函數同 256 ETH 上限；退出用無上限、跟總質押比例嘅 exit churn；合併用獨立 quotient。監控要三條分開。EIP-7002 提交成功只係 EL 排隊，唔代表已離開 exit 隊。

**Q3：合併加倍，係咪可以即日把所內 validator 併完？**  
A：唔係即日。EIP 講而家全滿合併隊都要約 1.3 年先收細大量 0x01；加倍係縮短，唔係取消 churn。而且合併完成前 source 仍在，被 slash 可以取消合併。EL 交易成功 ≠ 餘額已撥去 target。

**Q4：弱主觀期減半，對交易所節點有咩影響？**  
A：弱主觀期係：節點離線超過呢段時間，唔好盲信自己同步到嘅鏈，要用可信檢查點。由約 15.7 日降到約 7 日，長時間離線嘅 CL 節點更早要檢查點。呢個唔改變充值確認數，亦唔係贖回天數。

**Q5：部分提款會唔會一齊加快？**  
A：EIP-8061 改嘅係 exit 同 consolidation 嘅 churn 計算，同激活上限嘅歸屬。唔好假設 0x02 部分提款（7002 `amount > 0`）自動快 4 倍。部分提款有自己嘅 pending 處理；要以該升級嘅規格同 beacon 狀態為準，唔好同 full exit 隊混為一談。

## 小練習（題目 + 參考答案）

**題目：** 產品想把質押贖回頁改成「升級後贖回快 4 倍，大約 7 日到帳」。同時運維把激活隊、退出隊、合併隊合成一個「churn 監控」，見到激活仍然慢就話 8061 失效。合併計劃寫「加倍後今晚併完」。問題喺邊？點改？

**參考答案：**

- **唔好承諾 4 倍到帳：** 4 倍只係 exit churn 相對舊上限。固定 256 epochs ≈ 27 小時、sweep、內部審批都在。7 日係弱主觀期量級，唔係用戶到帳承諾。
- **三條隊分開：** 激活仍封頂 256 ETH／epoch。激活慢唔等於退出冇加大。合併有獨立 quotient。
- **合併唔係今晚：** 大約 2 倍 consolidation churn，大批 0x01 仍然要排期。以 beacon 嘅 pending consolidation／餘額轉移為準。
- **節點：** 弱主觀期縮短，長離線恢復要用可信檢查點；同用戶贖回 SLA 分開寫。
- **Playbook：** 贖回 ETA = exit 排隊估計 + 約 27h + sweep；儀表板三條 churn；合併目標 pubkey 白名單同 slash 取消路徑照舊。
