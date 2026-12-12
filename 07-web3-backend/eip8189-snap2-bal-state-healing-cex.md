# EIP-8189：snap/2 用 BAL 做狀態追趕，對 CEX 新節點同步／節點恢復

> 銜接：BAL 本身見 [eip7928-block-access-lists-cex.md](./eip7928-block-access-lists-cex.md)；eth/71 交換 BAL 見 [eip8159-eth71-bal-exchange-cex.md](./eip8159-eth71-bal-exchange-cex.md)；全節點同歸檔節點見 [../03-ethereum/full-vs-archive-node.md](../03-ethereum/full-vs-archive-node.md)。今日講：snap 同步嘅 **healing** 階段點樣改用 BAL。

官方（以 2026-12-12 文件為準）：狀態 **Last Call**，列喺 [EIP-7773 Glamsterdam meta](https://eips.ethereum.org/EIPS/eip-7773) 嘅 **Networking EIPs**。時間線：Sepolia 已於 **2026-10-06 13:53:36 UTC** 激活 Glamsterdam；Hoodi 排 **2026-12-15 19:12:24 UTC**（epoch 143,616；香港時間 **2026-12-16 03:12:24**）；ethereum.org（2026-12-02 更新）寫主網日期未定。

官方：[EIP-8189](https://eips.ethereum.org/EIPS/eip-8189)。依賴 EIP-7928。

## 規格要點

- snap 協議由 **snap/1 升到 snap/2**，喺 RLPx 握手時協商版本。
- **刪除** `GetTrieNodes (0x06)`／`TrieNodes (0x07)`。
- **新增** `GetBlockAccessLists (0x08)`／`BlockAccessLists (0x09)`。
- `GetBlockAccessLists`：`[request-id, [blockhash...], bytes]`，`bytes` 係願意一次收幾多 BAL 資料。
- `BlockAccessLists`：按請求順序回應；冇資料嗰個位置回 RLP 空字串 `0x80`；可以因為大小或者 QoS 限制，由尾截短。冇指定時建議軟上限 **2 MiB**。
- 驗證：`keccak256(rlp.encode(bal))` 對塊頭嘅 `block-access-list-hash`。
- 同步流程：
  1. 揀一個離鏈頭有段距離嘅 pivot（例如 HEAD-64）。
  2. 用 `GetAccountRange`、`GetStorageRanges`、`GetByteCodes` 大量下載 pivot 嘅狀態。
  3. 下載期間鏈繼續前進，pivot 會換成新嘅；舊做法係逐個搵 trie node 修補，snap/2 改為下載中間嗰幾個塊嘅 BAL，按順序套用狀態差異。
  4. 最後重算 state root，同最新塊頭比對。
- **重組處理**：如果重組越過 pivot，節點要有舊分叉嘅 BAL，搵出舊分叉改過、新分叉冇改嘅狀態，刪走再重新攞，然後套用新分叉嘅 BAL。如果攞唔到舊分叉 BAL，就要丟棄狀態、重新同步。所以節點應該喺保留期內保留 orphaned 塊嘅 BAL。
- 只對 Amsterdam 之後嘅塊有意義，因為之前嘅塊頭冇 `block-access-list-hash`。
- 同時支援 snap/1 同 snap/2 嘅節點，同步時應該揀其中一個，唔建議兩個一齊跑。
- 點解放喺 snap 而唔係 eth/71：snap 係可選、獨立版本嘅同步協議；同步功能放喺衛星協議，eth 長期只負責跟鏈。

## 人話（從你熟的 CEX）

新開一部全節點，唔會由創世塊逐個重播，而係用 snap sync：先揀一個較新嘅塊做基準，下載嗰個塊嘅全部狀態。問題係下載要時間，期間鏈會出新塊，基準嘅狀態已經過時。

舊做法好似：下載緊一個大型資料庫快照，期間有新寫入，之後要逐個 key 去問「呢個位改咗未」，來回好多轉。snap/2 好似：每個塊都有一份變更記錄（BAL），下載完直接按順序套用呢幾份變更記錄，要補邊幾個塊一開始就知道。

對 CEX 三個位：

1. **新節點／災難恢復**：如果要快速重建掃鏈節點，客戶端要支援 snap/2，peer 亦要保留相關 BAL。恢復時間影響充值掃鏈幾時追返最新。
2. **BAL 保留期**：BAL 只保留一段時間；peer 回空唔等於嗰個塊冇變化。
3. **唔改入帳規則**：同步方式改咗，充值確認數同最終性唔變。同步未完成嘅節點唔應該用嚟入帳。

## 面試短答

EIP-8189 將 snap 協議升到 snap/2：刪除 `GetTrieNodes`／`TrieNodes`，新增 `GetBlockAccessLists (0x08)`／`BlockAccessLists (0x09)`，用 EIP-7928 嘅 BAL 取代逐個 trie node 嘅 healing。snap sync 下載 pivot 狀態期間鏈會前進，節點就下載中間塊嘅 BAL，按順序套用狀態差異；每個 BAL 要用 keccak256 對塊頭 `block-access-list-hash` 驗證，最後再驗 state root。如果重組越過 pivot，要靠舊分叉 BAL 修正，攞唔到就要重新同步。只對 Amsterdam 之後嘅塊有意義。對 CEX，影響自建節點重建同恢復速度，唔改充值確認規則。

## 常見追問（連答案）

**Q1：snap/2 同 eth/71 都有攞 BAL 嘅訊息，係咪重複？**  
A：功能相似，但屬於唔同協議。snap 係可選嘅同步協議，獨立版本；放喺 snap 係為咗等 eth 長期只負責跟鏈，同步功能放喺衛星協議。兩者嘅 message ID 都唔同。

**Q2：點解要刪走 GetTrieNodes？**  
A：有 BAL 之後，狀態修補唔再需要逐個攞 trie node，刪走可以避免同時維護兩套 healing 機制。

**Q3：peer 對某個塊回空，會點？**  
A：空字串代表對方冇嗰個塊嘅 BAL，可能係已剪走、對方異常，或者塊早過 Amsterdam。實作應該記錄 peer 可靠性，降低唔可靠 peer 嘅優先次序。

**Q4：BAL 套用次序錯咗點算？**  
A：BAL 必須按塊順序套用，而且每個都要先驗證。次序錯或者用錯分叉嘅 BAL 會得出錯誤 state root，最後驗證 state root 時會發現。

**Q5：同步快咗，係咪可以早啲入帳？**  
A：唔係。佢只係令節點追到最新狀態快啲，唔改確認數或者最終性。

## 小練習（題目 + 參考答案）

**題目：** 一部掃鏈節點磁碟壞咗，團隊用 snap/2 重建。同步期間發生一次較深重組，節點報錯要重新同步。同事建議「重組唔常見，直接用同步到一半嘅狀態開掃鏈」。你點處理？

**參考答案：**

- **唔好用未完成狀態。** 同步未完成、state root 未驗證之前，節點資料可能唔一致，唔應該用嚟判斷充值。
- **理解重組失敗原因。** 如果重組越過 pivot，而舊分叉 BAL 已經攞唔到，snap/2 會要求丟棄狀態重新同步。
- **切換後備。** 重建期間用其他已同步節點或者可靠 RPC 掃鏈，並對帳。
- **檢查保留。** 確認 peer 同客戶端有冇保留所需 BAL，包括 orphaned 塊。
- **確認數不變。** 恢復後仍然按既定確認／finalized 規則入帳，重組相關塊要重新核對。
