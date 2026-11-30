# EIP-7623：calldata 成本地板，對 CEX 出金／L2 報價

> 銜接：你已經識 [EIP-7934 區塊 RLP 大小上限](./eip7934-block-rlp-size-cap-cex.md)、[EIP-7825 單筆交易 gas 上限](./eip7825-tx-gas-limit-cap-cex.md)、[Blob base fee／BPO／L2 報價](./blob-base-fee-bpo-l2-quote.md)、[出金 Gas Bump](./withdrawal-gas-bump-ops.md)。EIP-7623 講嘅係**calldata 點計 gas（尤其係「幾乎只貼數據、好少 EVM 執行」嘅交易）**，**唔係**執行層區塊有幾多 byte（7934），**唔係**單筆 `gasLimit` 上限（7825），亦**唔係** blob 費市場（4844／7918／BPO）。

官方（以 2026-11-30 文件為準）：[EIP-7623](https://eips.ethereum.org/EIPS/eip-7623)、[Pectra 說明（ethereum.org，頁面更新 2026-10-16）](https://ethereum.org/roadmap/pectra/)。已隨 Pectra 於 **2025-05-07 10:05 UTC**（香港時間 2025-05-07 18:05）主網生效，epoch **364032**。呢篇係生產知識，唔係未上線路線圖。OP Stack 對 calldata DA 鏈嘅費用影響見 [Optimism 嘅 Pectra fees 通告](https://docs.optimism.io/notices/archive/pectra-fees)。

規格常數（EIP 原文）：

| 常數 | 值 |
| --- | --- |
| `STANDARD_TOKEN_COST` | **4**（舊價，執行夠重時仍然用呢條） |
| `TOTAL_COST_FLOOR_PER_TOKEN` | **10**（數據為主時嘅地板） |
| calldata token | `zero_bytes + nonzero_bytes * 4`（非零 byte 計 4 個 token） |

當地板生效，等價於數據為主嘅交易按 **10／40 gas per byte**（零／非零）計，而唔係 EIP-2028 以嚟嘅 **4／16**。

## 人話（從你熟的 CEX）

CEX 後台計 L1 出金 gas，好多時仲停喺「21000 + 4 × 零byte + 16 × 非零byte + 執行」。呢條對**普通轉 ETH、轉 ERC-20、授權、合約呼叫**通常仍然成立，因為呢類交易有足夠 EVM 執行，唔會踩中新地板。

Pectra 嘅 EIP-7623 針對另一類交易：**幾乎只係把數據貼上 L1、執行好少**（典型係仲用 calldata 做 DA 嘅 rollup 批次，或者備援／手動把一大段 bytes 當普通交易送出去）。舊價太便宜，最壞可以堆出遠超平均大小嘅執行層區塊，同 blob 一齊傳會擠爆 p2p。7623 唔係「所有 calldata 一律加價」，而係加一條**地板**：`tx.gasUsed` 取「舊公式」同「21000 + 10 × calldata tokens」嘅較大者。執行夠多，你仍然俾 4／16；數據為主，就要按 10／40 俾。ethereum.org 寫，呢條令最壞區塊大小有上限、鼓勵 L2 走 blob，而且超過 99% 交易不受影響。

更關鍵嘅操作細節：交易嘅 `gasLimit` **必須預留得起呢個地板**（至少 `21000 + 10 × tokens`，再同固有 gas 取較大）。低過呢條嘅交易係**無效**，可以被交易池直接拒絕——唔係「執行到一半 gas 用完」。呢種失敗**唔能夠靠 RBF／bump 手續費修好**，要重新估算並重簽更高嘅 `gasLimit`。錢包同節點嘅 `eth_estimateGas` 必須把地板計入。

對 CEX 最實際嘅影響：

- **普通熱錢包出金／歸集：** 多數唔使改用戶手續費。唔好因為「Pectra 加咗 calldata 價」就全面加價。
- **自訂 gas 計算器／預簽名：** 如果仲寫死 4／16、又唔走 `eth_estimateGas`，數據重嘅運維交易（calldata 備援、大量證明、超長 payload）會被當成無效。預簽低 `gasLimit` 要重簽，唔係 bump。
- **L2 出金報價：** 用 blob DA 嘅鏈，DA 成本跟嘅係 blob 費而唔係呢條地板。仍然用 calldata DA、或者 blob 故障要 fallback 去 calldata 嘅鏈，calldata 成分可以明顯變貴；Optimism 通告寫過，呢類鏈可能要調 Ecotone scalar，否則會少收用戶或長期虧 DA。
- **唔好同隔壁規則混：** 7934 係 RLP **byte 硬上限**；7825 係單筆 `gasLimit` 數字上限；blob base fee／7918／BPO 係另一條 1559。7623 令「單靠便宜 calldata 堆大塊」更難，但**唔等於**已經有 7934 嘅 8 MiB cap，亦唔改最終性。
- **呢個係 L1 規則。** 唔好假設所有 L2 都已經套用同一個地板。

## 面試短答

EIP-7623 已隨 Pectra 於 2025-05-07 10:05 UTC（香港時間 18:05）上主網，epoch 364032。佢為 calldata 設咗按 token 計嘅地板（每 token 10 gas；token = 零byte + 4 × 非零byte），只喺「執行 gas 相對 calldata 太少」時生效；普通有實質 EVM 工作嘅交易仍然按 4／16 計。`gasLimit` 必須預留地板，否則交易無效，要重估／重簽而唔係 bump tip。CEX 含義：(1) 常規 ETH／ERC-20 出金多數不受影響；(2) 自訂 gas 公式同預簽名要改用含地板嘅估算；(3) L2 報價要把「仲用 calldata DA／fallback」同 blob 費分開睇；(4) 唔好同 7934 大小 cap、7825 單筆 gas cap、blob 費市場混為一談。呢條係 L1 定價規則，唔改確認數，亦唔自動套去所有 L2。

## 常見追問（連答案）

**Q1：Pectra 之後，CEX 每筆 L1 出金都貴咗？**  
A：唔係。普通轉 ETH、轉 ERC-20、approve 通常有足夠執行 gas，仍然走舊嘅 4／16，唔會僅僅因為 7623 就貴 2.5 倍。全面加用戶手續費係答錯題。要加價嘅，係數據為主、幾乎冇執行嘅交易。

**Q2：同昨日講嘅 EIP-7934 有咩分別？有 7623 係咪就唔使理 8 MiB？**  
A：7623 係 **gas 定價**（令數據為主嘅交易更貴，從而縮小最壞區塊）；7934 係 **RLP 大小硬上限**（超 8,388,608 bytes 嘅執行層區塊無效）。兩條一齊都係為咗限制過大塊，但判斷標準完全唔同。有地板唔等於可以忽略 byte cap；超 cap 嘅塊仍然必須拒絕。亦唔好把 10／40 gas 當成 7934 嘅 8 MiB／10 MiB。

**Q3：廣播失敗，係咪加 tip／做 RBF 就得？**  
A：要先分清失敗原因。如果 `gasLimit` 低於 `21000 + 10 × tokens`（或低於固有 gas），交易本身無效，節點可以拒絕入池。呢種情況加 `maxFeePerGas` **唔會**令佢變合法，要按 `eth_estimateGas` 重簽更高 `gasLimit`。只有 fee 偏低、limit 其實夠嘅 pending，先輪到平常嘅 bump 流程。

**Q4：我哋支援嘅 L2 出金報價要唔要改？**  
A：先問嗰條鏈而家用 blob 還是 calldata 做 DA。Blob DA（而家大多數 OP Stack 鏈）嘅 DA 成本跟 blob base fee，7623 本身唔改呢條曲線。若鏈仍配 calldata DA，或 `blobBaseFeeScalar = 0` 卻實際在用 blob／auto，就可能少收或多收，要檢查 scalar。Fallback 去 calldata 嗰陣，成本可以跳，報價同熔斷要單獨覆蓋呢條路徑，唔好只盯 blob 告警。

**Q5：可唔可以同 7825、7935 一齊理解成「gas 上限」？**  
A：唔可以並成一條。7825 卡嘅係單筆簽署嘅 `gasLimit` 不能超過 16,777,216；7935 講區塊 gas 預設可以更高；7623 改變嘅係**點樣為 calldata 計 gas**。一筆數據特重嘅交易可能 gasLimit 遠低於 7825 cap，但已經踩中 7623 地板，或者再被 7934 嘅 byte 預算卡住。面試要講得出每條卡住咩。

**Q6：`eth_call`／模擬通過，係咪一定可以廣播？**  
A：唔一定。`eth_call` 唔等於交易池會收；若你手寫嘅 `gasLimit` 低於地板，模擬即使「邏輯上成功」都唔代表呢張已簽交易合法。以更新後、會計地板嘅 `eth_estimateGas` 為準，再留合理 buffer。

## 小練習（題目 + 參考答案）

**題目：** 有一條運維任務要在 L1 用普通交易貼一大段 calldata（blob 路徑臨時唔用，當備援）。工程把 `gasLimit` 寫死成 `21000 + 4×零byte + 16×非零byte`，因為「2028 之後一直都係咁計」，亦冇走 `eth_estimateGas`。廣播被節點拒收。值班當 ordinary pending，連續 bump `maxFeePerGas`。同時產品見 L1 execution base fee 同 blob base fee 都平，就宣佈「所有 L2 出金成本不變」；但其實有一條仍配 calldata DA 嘅鏈開始少收 DA 費。問題喺邊？點改？

**參考答案：**

- **踩中 7623 地板：** 呢筆幾乎只貼數據，應按 10 gas／token 預留 `gasLimit`。舊 4／16 公式會簽出低於地板嘅無效交易。拒絕原因唔係 tip 低，bump 冇用，要 `eth_estimateGas`（含地板）後重簽。
- **普通出金唔好跟住加價：** 常規 ETH／ERC-20 出金多數仍走舊價。把「備援 calldata 交易貴咗」推廣成全站 L1／L2 加價，係錯診。
- **L2 報價要分路徑：** blob DA 嘅鏈跟 blob 費；calldata DA／fallback 要檢查 fee scalar，否則會少收。兩邊告警分開，唔好只睇 execution／blob base fee。
- **分清相鄰 EIP：** 呢次失敗唔係 7825 cap、唔係 7934 8 MiB、亦唔係 7918 地板。回歸測試應包括：數據為主交易喺舊公式下被拒、用估算後可入池；普通轉帳估算唔應無故膨脹 2.5 倍；calldata DA 鏈喺 7623 後要證明報價覆蓋成本。
