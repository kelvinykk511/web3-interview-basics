# EIP-7778：區塊 gas 會計唔再扣 refund，對 CEX 出金納入／監察

> 銜接：用戶側 calldata 地板見 [eip7976-increase-calldata-floor-cex.md](./eip7976-increase-calldata-floor-cex.md) 同 [eip7623-calldata-cost-floor-cex.md](./eip7623-calldata-cost-floor-cex.md)，寫死 21000／runtime 不夠見 [eip2780-resource-based-intrinsic-gas-cex.md](./eip2780-resource-based-intrinsic-gas-cex.md)，區塊容量預設見 [eip7935-default-block-gas-limit-cex.md](./eip7935-default-block-gas-limit-cex.md)，出金 bump 見 [withdrawal-gas-bump-ops.md](./withdrawal-gas-bump-ops.md)。今日講 **refund 仍然退俾用戶，但唔再幫區塊「慳位置」**。唔好同「取消 refund」或者 EIP-8246（移除 SELFDESTRUCT burn）混為一談。

官方（以 2026-12-06 文件為準）：[EIP-7778](https://eips.ethereum.org/EIPS/eip-7778)、[EIP-7773 Hardfork Meta](https://eips.ethereum.org/EIPS/eip-7773)、[ethereum.org Glamsterdam](https://ethereum.org/roadmap/glamsterdam/)、[EF 2026-12-01 Hoodi 重排期](https://blog.ethereum.org/2026/12/01/glamsterdam-hoodi-reschedule)。**已列入 Glamsterdam Scheduled for Inclusion**。Sepolia 已於 **2026-10-06 13:53:36 UTC**（香港時間 21:53:36）激活；Hoodi 訂於 **2026-12-15 19:12:24 UTC**（epoch 143,616；香港時間 **2026-12-16 03:12:24**），同期 gas limit 升至 200M。**主網日期仍未定**，唔好自創激活日。

規格（EIP-7778 原文）：

| 層 | 公式 | 變咗未 |
| --- | --- | --- |
| 用戶交易費 | `gas_spent = max(tx_gas_used - gas_refund, calldata_floor_gas_cost)` | **不變**；用戶仍然收到合資格 refund |
| 區塊 gas 會計 | `block.gas_used += max(tx_gas_used, calldata_floor_gas_cost)` | **改咗**：唔再減 refund |
| 反映真實少做功嘅折扣 | 例如 warm storage access | **仍然計入**區塊會計 |
| refund 計數器 | 包括「把 slot 改返原值」嘅 refund | **全部唔從區塊會計扣走** |

EIP 用過主網區塊 `20878522` 做歷史例子：淨用量 28.5 MGas，但含 4.01 MGas refund，毛用量 32.51 MGas，當時已超過區塊 gas limit 2.51 MGas。呢個係提案寫作時（約 30M 量級）嘅例子，**唔好當成而家 60M 預設或 Hoodi 200M 嘅現況**。London 起 EIP-3529 已把用戶 refund 上限收窄到所用 gas 嘅 1/5；7778 **唔改**呢條用戶上限，只改區塊點樣加總。

## 人話（從你熟的 CEX）

可以咁想：用戶手續費係一條帳單，區塊容量係另一本帳。以前清 storage（例如 `SSTORE` 寫成 0）不但可以退一部分 gas 俾發送方，呢筆退款仲會令交易喺區塊入面「顯得較細」，等於同一塊可以再塞多啲計運算。EIP 指出呢個差距可以被利用，令區塊實際做嘅功超過 gas limit 原本想限制嘅量。

7778 只改第二本帳。用戶該退仍然退，出金 bot 計用戶費、`eth_estimateGas`、receipt 上用戶實付，語意不變。但 builder／proposer 檢查「呢塊仲有冇位」時，用嘅係**未減 refund**（再同 calldata 地板取較大值）嘅用量。refund 多嘅交易，對用戶仍然可能平一截，但對區塊預算就佔滿它真正做過嘅功。

對 CEX 最實際嘅，唔係把所有出金加價，而係納入模型同監察：唔好用「各筆 receipt 實付 gas 加總」去估塊仲有幾空；亦唔好預期「清倉／清 slot 嘅合約互動會更容易被塞進將滿嘅塊」。用戶費唔變，唔代表打包行為唔變。

## 面試短答

EIP-7778 列入 Glamsterdam（Sepolia 已激活，Hoodi 2026-12-15 19:12:24 UTC，主網未排期）：用戶側 gas 會計不變，合資格 refund 仍然退；區塊為咗執行 gas limit，改為把未減 refund 嘅用量（再同 calldata 地板取 max）加進 `block.gasUsed`。Warm 訪問等「真係少做功」嘅折扣仍算；refund 計數器一律唔扣區塊。CEX 唔好因此全面加出金費，亦唔好處裡「refund 已取消」。要改嘅係納入／擁堵模型，同「`block.gasUsed` 同 receipt 實付加總可以對得起」嘅假設。呢條係 L1 規則，唔改最終性，唔好直接套去所有 L2。

## 常見追問（連答案）

**Q1：係咪代表 Glamsterdam 之後冇 refund，用戶會貴一截？**  
A：唔係。規格寫明用戶會計不變，仍然 `max(用量 − refund, calldata 地板)`。變嘅只係區塊點樣加總，用嚟執行區塊 gas limit。面試如果答「refund 取消、全面加價」就偏咗。EIP-3529 嘅 1/5 上限都仲在。

**Q2：receipt 嘅 `gasUsed` 同區塊嘅 `gasUsed` 仲可唔可以當同一把尺？**  
A：唔好再假設兩者加得返一齊。用戶 receipt 跟嘅係扣咗 refund（再同地板取 max）之後嘅實付；區塊加嘅係未減 refund 嘅用量（同樣有地板）。refund 多嘅塊，`block.gasUsed` 會高過各 receipt 實付之和，看起來「更滿」。擁堵預警、自建 builder 選單、用區塊利用率估費，都要改用毛用量，唔好再用實付加總去推「仲有位」。

**Q3：同 2780、7976 有咩分別？**  
A：7976 係 validity：`gasLimit` 低過 calldata 地板，交易無效、入唔到池。2780 嘅新建帳戶費係 runtime：21000 單可以入塊但幣唔到。7778 **唔改單筆出金成唔成功**，改嘅係塊點樣計滿。值班唔好把「出金遲咗入塊」當成估 gas 失敗，就去改 `gasLimit` 或當成交 extra 失敗。

**Q4：Warm access、清 storage、把 slot 改返原值，邊啲仲影響區塊？**  
A：Warm 訪問呢類「實際少做功」嘅折扣，仍然反映喺區塊會計。refund 計數器——包括清零同改返原值——一律唔再幫區塊慳位。所以「呢筆會 refund，可以當它比較易塞進將滿嘅塊」呢個假設要丟掉。

**Q5：主網未排期，而家要做咩？**  
A：清納入／擁堵／費用預警有冇把 refund 當成區塊多餘空間；若有自建選單或「塊利用率 → 小費」模型，用 Sepolia（已激活）同即將到來嘅 Hoodi 對一下 `block.gasUsed` 同 receipt 加總嘅差距。用戶出金估費路徑通常唔使為 7778 單獨加價。主網日以客戶端同 EF 公告為準。

## 小練習（題目 + 參考答案）

**題目：** 主網激活後第一個繁忙時段，一批會大量清 storage 嘅合約互動（用戶側仍有 refund）遲遲入唔到塊。值班看到近期區塊 `gasUsed` 接近 limit，但把各 receipt 嘅 `gasUsed` 加起來仲有一截「空位」，就判斷係 tip 不夠，同時向產品建議「refund 沒了，L1 出金要全面加價」。另一邊，監控用 receipt 加總同區塊 limit 做擁堵預警，顯示仲未滿。問題喺邊？點改？

**參考答案：**

- **先分清兩本帳：** 用戶仍然收到 refund，receipt 實付會細過交易實際做過嘅功。7778 之後，區塊用毛用量（未減 refund，再同地板取 max）去執行 limit，所以 receipt 加總睇落有空位，塊其實可能已經滿。呢個唔係估 gas 失敗，亦唔係 refund 被取消。
- **唔好全面加價：** 用戶費規則不變，單單 7778 唔構成「全部 L1 出金加價」嘅理由。遲入塊要查嘅係納入競爭同毛用量，而唔係把用戶報價整盤抬高。
- **改模型：** 擁堵預警、自建選單、利用率圖，改對 `block.gasUsed`／未減 refund 嘅用量。唔好再用 receipt 實付加總去推剩餘容量。
- **重試：** 卡喺 mempool 嘅單先確認 `gasLimit` 仍然合法、不是 7976／7981 嗰類無效單，先再考慮 bump tip。已入塊但業務失敗，先按 2780 嗰套查 receipt，唔好同「塊計滿方式變咗」混成同一 SOP。
- **Playbook：** 激活前用 Sepolia／Hoodi 對一次 refund 多嘅交易；激活後監控 `block.gasUsed` 同 receipt 加總嘅差距，而唔係先改用戶費率。
