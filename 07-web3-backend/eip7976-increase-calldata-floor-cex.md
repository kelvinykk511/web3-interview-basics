# EIP-7976：calldata 地板由 10／40 升到 64／64，對 CEX 出金／備援交易

> 銜接：Pectra 已生效嘅地板見 [eip7623-calldata-cost-floor-cex.md](./eip7623-calldata-cost-floor-cex.md)（而家生產仍係 10／40）。區塊 RLP cap 見 [eip7934-block-rlp-size-cap-cex.md](./eip7934-block-rlp-size-cap-cex.md)，單筆 gas cap 見 [eip7825-tx-gas-limit-cap-cex.md](./eip7825-tx-gas-limit-cap-cex.md)，Blob／BPO 報價見 [blob-base-fee-bpo-l2-quote.md](./blob-base-fee-bpo-l2-quote.md)。同日嘅 EIP-2780（寫死 21000 會上鏈但幣冇走）見 [eip2780-resource-based-intrinsic-gas-cex.md](./eip2780-resource-based-intrinsic-gas-cex.md)——兩條都改 gas，但失敗模式相反。

官方（以 2026-12-04 文件為準）：[EIP-7976](https://eips.ethereum.org/EIPS/eip-7976)、[EIP-7773](https://eips.ethereum.org/EIPS/eip-7773)、[ethereum.org Glamsterdam](https://ethereum.org/roadmap/glamsterdam/)、[EF 2026-12-01 Hoodi 重排期](https://blog.ethereum.org/2026/12/01/glamsterdam-hoodi-reschedule)。**已列入 Glamsterdam Scheduled for Inclusion**。時間線同 2780：Sepolia 已於 2026-10-06 13:53:36 UTC 激活；Hoodi 2026-12-15 19:12:24 UTC（香港時間 2026-12-16 03:12:24）；**主網未排期**。

參數對照：

| 參數 | EIP-7623（Pectra，已上主網） | EIP-7976（Glamsterdam） |
| --- | --- | --- |
| `STANDARD_TOKEN_COST` | 4 | **4**（不變；執行夠重時仍係 4／16） |
| `TOTAL_COST_FLOOR_PER_TOKEN` | 10 | **16** |
| 數據為主時每 byte | 10／40（零／非零） | **64／64**（零同非零一視同仁） |
| 地板 token | `zero + 4 × nonzero` | `(zero + nonzero) × 4`（每 byte 一律 4 個地板 token） |

`gasUsed` 仍然取「標準公式」同「地板」嘅較大者；標準路徑嘅 calldata 價唔變，只係地板抬高。EIP-7976 公式裡地板底座仍寫 `21000`；同 2780 一齊生效時，2780 規定呢個底座改為拆開後嘅 intrinsic base（轉帳就係 `TX_BASE_COST + COLD_ACCOUNT_ACCESS + TX_VALUE_COST` 等），**runtime 嘅新建帳戶 state gas 唔入地板 validity**。

EIP 用 45M 區塊 gas 做例子：數據為主最壞負載大約由 `45_000_000/40 ≈ 1.07 MB` 降到 `45_000_000/64 ≈ 0.67 MB`（約少 37%）。實際上限跟當時區塊 gas limit 變；Hoodi 同期升至 200M，更加要靠更高地板限制數據膨脹。唔好把 45M 例子當成而家或 Hoodi 嘅硬頂。

## 人話（從你熟的 CEX）

你已經識 EIP-7623：Pectra 之後，幾乎只貼數據、好少 EVM 執行嘅交易，calldata 唔再按 4／16 咁平，而係有 10／40 地板；`gasLimit` 預留唔夠，交易**無效、入池都會被拒**，bump tip 冇用。

Glamsterdam 嘅 EIP-7976 係把呢條地板再抬高：每 token 由 10 升到 16，等價每 byte **一律 64 gas**（唔再分零／非零）。目的係配合往後提高區塊 gas limit 時，唔好讓「淨貼數據」嘅最壞區塊再脹大。普通有實質執行嘅 ETH／ERC-20 出金，多數仍然走 4／16，唔好因此全面加用戶手續費。

對 CEX 最實際嘅，仍然係自訂 gas 公式同預簽名：如果仲用 7623 嘅「21000 + 10 × tokens」去簽數據為主嘅備援／批次交易，分叉後可能再一次簽出**低於新地板**嘅無效單。要改用會計 `TOTAL_COST_FLOOR_PER_TOKEN = 16` 嘅 `eth_estimateGas`。

同 2780 對住記：7976 估少 → **入唔到鏈**；2780 新地址 ETH 出金估少 → **入到鏈但幣冇走**。兩種監控同重試策略完全唔同。

## 面試短答

EIP-7976 列入 Glamsterdam，把 EIP-7623 嘅 calldata 地板由每 token 10 gas（10／40 per byte）改成每 token 16 gas（64／64 per byte）。執行夠重嘅交易仍然按 4／16。`gasLimit` 必須預留新地板，否則交易無效，要 `eth_estimateGas` 後重簽，唔係 bump。CEX：常規出金多數唔使加價；自訂計算器、calldata 備援、數據重嘅運維交易要更新估算。唔好同 2780 嘅 runtime 失敗、7934 嘅 8 MiB cap、7825 單筆 cap、blob 費市場混為一談。主網日未定，Sepolia 已可回歸。

## 常見追問（連答案）

**Q1：7623 之後仲要再改一次，係咪所有出金又貴 1.6 倍？**  
A：唔係。7976 抬嘅係**地板**，唔係標準 4／16。普通轉 ETH、ERC-20、approve 通常執行夠，仍然走舊價。全面加 L1 手續費係答錯。要重估嘅，係數據為主、幾乎冇執行嘅交易，以及任何手寫地板公式。

**Q2：同 EIP-2780 一齊上線，全新地址嘅 183,600 會唔會算入 calldata 地板？**  
A：唔會。2780 寫明：地板同佢嘅 validity 只用拆開後、同狀態無關嘅 intrinsic base；新建帳戶、7702 解析等 runtime 費用唔入呢條。所以只把地板公式改啱，但 ETH 出金仲寫死 21000，新地址仍然會「上鏈但幣冇走」。兩邊都要改，而且告警要分開。

**Q3：廣播被拒，點判斷係 7976 還係 2780？**  
A：7976／7623：交易常喺入池／validity 就被拒，explorer 可能根本冇 hash，bump 無效，要加大 `gasLimit` 重簽。2780 runtime：交易已經入塊，nonce 同手續費都變咗，幣冇到，重簽新單而唔係 RBF 舊單。先問「到底有冇入塊」。

**Q4：L2 報價要唔要跟住改？**  
A：同 7623 一樣，先問嗰條鏈用 blob 還是 calldata 做 DA。Blob DA 嘅成本跟 blob 費，唔好用 L1 calldata 地板去改所有 L2 報價。仍走 calldata DA 或 fallback 去 calldata 嘅路徑，地板抬高後更貴，fee scalar 同熔斷要單獨核對。呢條係 L1 規則，唔自動套去所有 L2。

## 小練習（題目 + 參考答案）

**題目：** Glamsterdam 主網激活後，值班見到兩類異常：(1) 一筆 calldata 好重、幾乎冇執行嘅 L1 備援發布被節點拒收，有人建議 bump `maxFeePerGas`；(2) 同時有幾筆寫死 21000 嘅 ETH 出金已入塊，但用戶冇收到幣。產品想因為「calldata 貴咗」而全面提高 L1 出金手續費。你點診斷？

**參考答案：**

- **(1) 係 7976／地板 validity：** 舊 10／token 公式喺 16／token 之下會簽出無效單。拒收原因唔係 tip 低，bump 冇用，要用含新地板嘅 `eth_estimateGas` 重簽。
- **(2) 係 2780 runtime，唔係地板：** 已入塊證明 intrinsic 過關。寫死 21000 唔夠新帳戶 state gas，狀態回滾。要改估算同「打包≠成功」嘅狀態機，唔好同 (1) 用同一套 bump SOP。
- **唔好全面加價：** 常規 ETH／ERC-20 出金多數仍走 4／16。把備援發布變貴，推廣成全站加價，係錯診。
- **回歸清單要分兩組：** 數據為主交易喺舊地板公式下被拒、用新估算可入池；全新地址 ETH 出金喺 21000 下會入塊但失敗、用 `estimateGas` 後先到帳。
