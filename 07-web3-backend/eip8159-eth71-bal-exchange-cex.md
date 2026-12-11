# EIP-8159：eth/71 交換 Block Access List，對 CEX 節點同步／BAL 入帳對帳

> 銜接：BAL 本身同入帳點用，見 [eip7928-block-access-lists-cex.md](./eip7928-block-access-lists-cex.md)；非交易入帳見 [eth-non-tx-balance-changes.md](./eth-non-tx-balance-changes.md)；同一日講嘅 eth/70 見 [eip7975-eth70-partial-receipts-cex.md](./eip7975-eth70-partial-receipts-cex.md)。今日講：同步緊嘅節點點樣**向其他節點攞** BAL。

官方（以 2026-12-11 文件為準）：[EIP-8159](https://eips.ethereum.org/EIPS/eip-8159)，狀態 **Last Call**，列喺 [EIP-7773 Glamsterdam meta](https://eips.ethereum.org/EIPS/eip-7773) 嘅 **Networking EIPs**。依賴 EIP-7928、EIP-7975。時間線：Sepolia 已於 **2026-10-06 13:53:36 UTC** 激活 Glamsterdam；ethereum.org（2026-12-02 更新）寫 Hoodi **2026-12-15 19:12:24 UTC**（epoch 143,616；香港時間 **2026-12-16 03:12:24**），同一 epoch Hoodi 區塊 gas limit 升到 200M；主網日期未定。

## 規格要點

- 加兩個 p2p 訊息：`GetBlockAccessLists (0x12)` 同 `BlockAccessLists (0x13)`，新協議版本叫 **eth/71**。
- `GetBlockAccessLists`：`[request-id, [blockhash₁, blockhash₂, ...]]`。一次可以請求幾多個，由實作自己限制。
- `BlockAccessLists`：按請求順序回應。某個塊冇 BAL 可用，就回 RLP 空字串 `0x80`。
- 回應建議軟上限 **2 MiB**。軟上限係話「幾時停止再塞多啲項目」，單一個 BAL 超過 2 MiB 仍然合法。
- 塊頭喺 `requests-hash` 之後加 `block-access-list-hash`，即 `keccak256(rlp.encode(block-access-list))`。Amsterdam 之後嘅塊**必須有**呢個欄位，之前嘅塊**冇**。
- 驗證：收到 BAL 之後，計 `keccak256(rlp.encode(bal))`，同塊頭嘅 `block-access-list-hash` 比對。
- 點解唔將 BAL 塞入 block body：BAL 平均大約 70 KiB，塞埋會明顯增加塊傳播負擔；唔係每種同步都需要 BAL（snap sync 可以唔靠 BAL 重建狀態）；BAL 可能按 EIP-7928 被剪走，而 block body 保留得耐啲。
- 正常運作時，執行層經 Engine API 由共識層攞 BAL；**歷史 BAL 同靠 peer 同步**先需要呢個網絡協議。
- 兼容：eth/71 唔會令舊節點斷，舊節點可以繼續用 eth/69 或 eth/70。但塊頭欄位要等 Amsterdam 硬分叉；新訊息只對 Amsterdam 之後嘅塊有意義。
- 安全：請求細、回應大，有放大風險，實作應該限流。對方回空，可能係對方行為異常，亦可能係佢已經合法剪走資料。

## 人話（從你熟的 CEX）

BAL 好似每個塊附帶嘅「呢個塊改過邊啲帳戶、改完餘額係幾多」清單。之前講過，佢可以幫 CEX 對原生 ETH 入帳，包括冇普通交易嘅 validator withdrawal。

但清單唔會自動去到你部機。正常跟鏈嗰陣，你嘅執行層客戶端經 Engine API 收到。如果你要**重新同步**一部節點，或者補返歷史資料，就要向其他節點攞。8159 就係加呢條「攞 BAL」嘅通道。

好似內部系統：日結報表每日自動推送；但如果你要補歷史報表，就要有另一個按日期查詢嘅接口。

對 CEX 三個位：

1. **節點重建／同步**：如果打算用 BAL 做並行執行或者補狀態，節點客戶端要支援 eth/71，而且對方要仲保留嗰段 BAL。
2. **BAL 對帳**：歷史 BAL 可能已經被剪走，查唔到唔等於嗰個塊冇餘額變化。對帳仍然要保留 receipt／log／withdrawal 掃描做後備。
3. **驗證**：攞返嚟嘅 BAL 要用塊頭 hash 驗過先信，唔好因為係自己節點攞返嚟就當一定啱。

## 面試短答

EIP-8159 喺 `eth` p2p 協議加 `GetBlockAccessLists (0x12)` 同 `BlockAccessLists (0x13)`，推出 eth/71，令節點可以向 peer 攞 EIP-7928 嘅區塊級 access list，用嚟同步同並行執行。BAL 唔放入 block body，因為平均大約 70 KiB 會加重塊傳播、唔係所有同步策略都需要、而且 BAL 可能被剪走。收到 BAL 要用 `keccak256(rlp.encode(bal))` 對塊頭嘅 `block-access-list-hash` 驗證；冇資料就回空字串 `0x80`。新訊息唔會斷舊節點，但塊頭欄位要等 Amsterdam 硬分叉。對 CEX，佢影響自建節點同步同歷史 BAL 可用性，唔改充值確認規則。

## 常見追問（連答案）

**Q1：BAL 唔係已經喺塊入面？點解要另外傳？**  
A：BAL 唔放喺 block body。塊頭只有佢嘅 hash。正常跟鏈時經 Engine API 傳；歷史資料同 peer 同步就要 8159 呢類訊息。

**Q2：peer 回空，係咪即係嗰個塊冇狀態變化？**  
A：唔係。空字串代表嗰個塊冇 BAL 可用：可能係 Amsterdam 之前嘅塊、已經被剪走，或者對方冇提供。要另外判斷原因。

**Q3：點樣知道攞返嚟嘅 BAL 冇被改？**  
A：計 BAL RLP 編碼嘅 keccak256，同已驗證塊頭入面嘅 `block-access-list-hash` 比對。對唔上就拒絕。

**Q4：eth/71 會唔會令舊節點連唔到？**  
A：唔會。多個協議版本可以並存，舊節點可以繼續用 eth/69 或 eth/70。

**Q5：有 BAL 之後，ERC-20 充值可以唔再掃 log？**  
A：唔好咁做。BAL 嘅 storage 係原始 slot，唔等於代幣金額；ERC-20 仍然以 `Transfer` event 為準。BAL 主要幫原生 ETH 餘額變化對帳。

## 小練習（題目 + 參考答案）

**題目：** 團隊重建一部歸檔節點，想用 BAL 對返過去幾個月嘅 ETH 入帳。某段舊塊 peer 回空 BAL，同事話「呢段冇入帳，可以跳過」。另外佢建議將所有 peer 回傳嘅 BAL 直接寫入對帳庫。問題喺邊？

**參考答案：**

- **空唔等於冇變化。** 空回應可能係塊早過 Amsterdam、BAL 已被剪走，或者 peer 冇提供。要查塊頭有冇 `block-access-list-hash`、資料係咪仲喺保留期，再換 peer 試。
- **要驗證。** 每個 BAL 計 keccak256，對塊頭 hash；對唔上就唔可以入庫。
- **保留原有掃描。** 補歷史時用 receipt、7708 log、withdrawal 記錄做後備，BAL 只係輔助。
- **注意保留期。** 如果之後仲要靠歷史 BAL，要確認自己節點有冇保留，唔好假設 peer 永遠有。
- **確認數不變。** 呢條唔改最終性，入帳仍然按既定確認／finalized 規則。
