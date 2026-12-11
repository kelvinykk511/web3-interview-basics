# EIP-7975：eth/70 分頁攞區塊 receipts，對 CEX 節點同步／充值掃鏈

> 銜接：充值確認同 reorg 見 [deposit-reorg-confirmation-depth.md](./deposit-reorg-confirmation-depth.md)；事件 log 掃鏈陷阱見 [event-log-indexing-pitfalls.md](./event-log-indexing-pitfalls.md)；單筆交易 gas 上限見 [eip7825-tx-gas-limit-cap-cex.md](./eip7825-tx-gas-limit-cap-cex.md)；節點故障切換見 [rpc-multi-node-failover.md](./rpc-multi-node-failover.md)。之前講嘅 Glamsterdam 項目多數係**共識規則**（硬分叉）。今日講**網絡協議**：節點同節點之間點樣傳資料。佢唔改 EVM，但會影響自建節點同步得順唔順。

官方（以 2026-12-11 文件為準）：[EIP-7975](https://eips.ethereum.org/EIPS/eip-7975)，狀態 **Last Call**，列喺 [EIP-7773 Glamsterdam meta](https://eips.ethereum.org/EIPS/eip-7773) 嘅 **Networking EIPs**。依賴 EIP-7642、EIP-7825。時間線：Sepolia 已於 **2026-10-06 13:53:36 UTC** 激活 Glamsterdam；ethereum.org（2026-12-02 更新）寫 Hoodi **2026-12-15 19:12:24 UTC**（epoch 143,616；香港時間 **2026-12-16 03:12:24**），同一 epoch Hoodi 區塊 gas limit 升到 200M；主網日期未定。

## 規格要點

- 以太坊節點之間有一套叫 `eth` 嘅 p2p 協議，而家常見版本係 **eth/69**。7975 推出新版本 **eth/70**。新舊版本可以同時支援，舊節點繼續用 eth/69。
- **呢條唔係硬分叉。** 佢係客戶端軟件之間嘅傳輸格式，唔改共識規則。
- 改兩個訊息：
  - `GetReceipts (0x0f)`：eth/70 喺 block hash 列表前面加一個 `firstBlockReceiptIndex`。伺服器對**列表第一個塊**，會跳過前面嗰啲 receipt，由呢個 index 開始俾。
  - `Receipts (0x10)`：eth/70 喺回應加一個 `lastBlockIncomplete`（0 或 1）。等於 1，即係回應入面**最後一個塊**嘅 receipt 列表唔完整，要再開一個請求攞剩低嘅。
- 點解要咁：客戶端通常會拒收超過 **10 MiB** 嘅 p2p 訊息，因為要收晒成個訊息先知道佢合唔合法。區塊 gas limit 越高，一個塊入面所有 receipt 加埋就越大。EIP 寫：gas limit 大約 83M 時，Receipts 訊息**可能**超過 10 MiB，令同步失敗。
- EIP-7825 將單筆交易 gas 上限封喺約 16.7M，所以**單筆** receipt 最多大約 2 MiB log（16,777,216 ÷ 8）。但一個塊有好多筆交易，整個塊嘅 receipts 仍然可以好大。
- 驗證問題：成個塊嘅 receipt 列表，可以用塊頭入面嘅 receipts root 驗。**分頁攞**嘅時候，未收齊之前驗唔到，客戶端可能要暫存超過 10 MB **未驗證**嘅資料。所以規格要求：回應 `lastBlockIncomplete = 1` 時，最後嗰個列表要另外做幾項檢查：
  1. 收到嘅 receipt 數量要同交易數量對得上；
  2. 每個 receipt 大小唔可以超過**對應交易 gas limit ÷ 8**；
  3. 下載到嘅 receipts 總大小唔可以超過區塊 gas limit 容許嘅上限。

## 人話（從你熟的 CEX）

你做 CEX 後台，充值服務通常係用 JSON-RPC 問自己嘅節點（或者供應商）：`eth_getBlockReceipts`、`eth_getLogs`，睇 ERC-20 `Transfer`。**你嘅 Java 服務唔會直接講 p2p。** 但你嘅節點要同步鏈，就要同其他節點用 `eth` 協議攞塊、交易、receipts。

可以咁比喻：JSON-RPC 係你公司內部 API；p2p 係後台系統之間嘅批量同步通道。內部 API 冇壞，但如果同步通道因為單個回應太大而被拒收，節點就會落後，你嘅充值掃描就會慢、甚至停。

區塊 gas limit 一路升（Hoodi 升級嗰陣會去到 200M），最壞情況下「一個塊嘅全部 receipts」會大過節點願意收嘅訊息上限。7975 嘅做法就好似分頁查詢：一次攞唔晒，就帶住「由第幾條開始」，分幾次攞，最後再砌返成個列表。

對 CEX 三個位：

1. **自建節點同步**：升級客戶端版本時，留意佢支援邊個 `eth` 版本。新節點可以同時支援多個版本，舊版本唔會即刻斷。
2. **充值延遲監察**：節點落後可能係同步問題，唔一定係掃描程式 bug。監察要分「節點最新塊 vs 鏈上最新塊」同「掃描進度 vs 節點最新塊」。
3. **唔好改確認數**：呢條唔改最終性，唔改充值確認規則。

## 面試短答

EIP-7975 係 Glamsterdam 相關嘅網絡協議改動，推出 `eth/70`，唔係硬分叉。區塊 gas limit 上升之後，一個塊嘅 receipts 列表最壞情況可能超過客戶端常用嘅 10 MiB 訊息上限，令同步失敗。所以 `GetReceipts` 加 `firstBlockReceiptIndex`，可以由某個位置開始攞；`Receipts` 回應加 `lastBlockIncomplete`，話俾對方知最後一個塊未畀齊，要再請求。因為分頁未收齊之前驗唔到 receipts root，規格要求對未完整嘅列表檢查 receipt 數量、每個 receipt 大小（不超過對應交易 gas limit ÷ 8）同總大小。對 CEX，佢影響自建節點同步，唔直接改 JSON-RPC 或者充值確認。

## 常見追問（連答案）

**Q1：eth/70 係咪要等硬分叉先生效？**  
A：唔係。EIP 寫明佢唔改 EVM 共識規則，唔需要硬分叉。佢係推出新協議版本，新舊版本可以並存。

**Q2：點解唔直接將 10 MiB 上限加大？**  
A：EIP 嘅理由係，訊息要收晒先知道合唔合法，所以客戶端限制訊息大小係為咗唔好緩衝太多未驗證資料。加大上限只係推後問題，而且會令未驗證資料更多。分頁可以控制每次傳輸大小。

**Q3：單筆交易 receipt 會唔會大過 10 MiB？**  
A：按 EIP，唔會。EIP-7825 將單筆交易 gas 上限封喺約 16.7M，單筆 receipt 嘅 log 最多大約 2 MiB。問題係一個塊入面好多筆交易加埋。

**Q4：`firstBlockReceiptIndex` 對列表入面每個塊都生效？**  
A：唔係。規格寫明只對請求列表入面**第一個**塊生效。

**Q5：分頁攞到嘅 receipts 可以唔驗就用？**  
A：唔可以。收齊成個塊之後，仍然要用塊頭嘅 receipts root 驗。未收齊期間，就用規格列嘅數量、單個大小、總大小檢查，限制未驗證資料。

## 小練習（題目 + 參考答案）

**題目：** Hoodi 升級後 gas limit 升到 200M。內部 Hoodi 測試節點有時同步停住，充值掃描跟唔上。同事建議：(a) 將充值確認數減半，補返延遲；(b) 直接改 Java 掃描程式，因為佢用 `eth_getLogs`。你點睇？

**參考答案：**

- **唔好減確認數。** 同步慢唔代表鏈更安全或者更危險；確認數係防 reorg，同節點同步速度係兩件事。
- **先分清層次。** `eth_getLogs` 係節點對後台嘅 JSON-RPC。節點本身同步唔到，掃描程式點改都攞唔到新資料。先睇節點 log：有冇拒收過大訊息、peer 協議版本、客戶端版本。
- **檢查客戶端版本。** 確認節點版本支援 eth/70 同 Hoodi 升級所需版本，再睇同步係咪恢復。
- **監察分層。** 分開告警「節點落後鏈頭」同「掃描落後節點」，避免將節點問題當成掃描 bug。
- **主網。** 主網未升級、gas limit 亦唔同測試網，Hoodi 現象唔好直接當成主網結論；上線前再對規格同客戶端公告。
