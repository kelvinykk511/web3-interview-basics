# EIP-7843：SLOTNUM opcode，對 CEX 節點／掃鏈對齊 slot

> 銜接：proposer 名單按 slot 排，見 [eip7917-proposer-lookahead-cex.md](./eip7917-proposer-lookahead-cex.md)；質押產品見 [eth-staking-product-backend.md](./eth-staking-product-backend.md)。今日講執行層多一個 opcode，直接讀**當前塊對應嘅共識 slot**。唔好同 `block.number` 畫等號，亦唔好當成確認數可以減少。

官方（以 2026-12-08 文件為準）：[EIP-7843](https://eips.ethereum.org/EIPS/eip-7843)、[EIP-7773 Hardfork Meta](https://eips.ethereum.org/EIPS/eip-7773)。**已列入 Glamsterdam Scheduled for Inclusion**（頁面仍標 Last Call，deadline 2026-11-01）。Sepolia 已於 **2026-10-06 13:53:36 UTC**（香港時間 21:53:36）激活；Hoodi 訂於 **2026-12-15 19:12:24 UTC**（epoch 143,616；香港時間 **2026-12-16 03:12:24**）。主網目標見 ACDE **2026-12-03** 擬定嘅 **2027-01-26**（epoch 505600），條件係 Hoodi 順利；EIP-7773 激活表同 ethereum.org（2026-12-02）仍未把主網寫成已排期。

規格（EIP-7843 原文）：

- 新 opcode `SLOTNUM`，編號 `0x4b`。向 stack 推一個值：當前塊對應嘅 slot number。編碼係 big-endian `uint64`。
- Gas：**固定 2**，同 `W_base` 一類 opcode。
- 執行層區塊頭（header）編碼**擴展**，加入 `slotNumber`（`uint64`）。Slot 由共識層計算，經 Engine API 交給執行層。放喺 header，而唔係只做 Engine API 參數，係為咗塊本身自包含，方便證明。
- Engine API 新增物件 `ExecutionPayloadV4`、`PayloadAttributesV4`，都加 `slotNumber`。新方法：`engine_newPayloadV5`、`engine_getPayloadV6`、`engine_forkchoiceUpdatedV4`。

動機：而家鏈上要知 slot，一係用 `block.timestamp` 再除以寫死嘅 slot 長度（而家 12 秒）；一係把 slot 放入 calldata，再用 beacon block root（EIP-4788）證明。前者若未來改 slot 長度，合約會壞；後者貴。Opcode 把 slot 長度對應用抽象掉。

## 人話（從你熟的 CEX）

交易所後台好熟「流水號」。鏈上其實有兩條唔同嘅流水號：

- **執行區塊高度 `block.number`**：有產出執行塊先加一。由執行層創世（2015）計。
- **共識 slot**：信標鏈每 12 秒一格，由信標鏈創世計。某一格可以冇人出塊（missed slot）。冇塊，就冇執行塊頭。

所以 `block.number` **唔等於** slot。中間差咗創世時間差，亦會因為 missed slot 繼續拉開。下一個有塊嘅 slot，slot 號會跳過多過 1。

而家有人用 `(timestamp − 信標創世時間) / 12` 反推 slot。只要 slot 長度一直係 12 秒、而且 timestamp 就係該 slot 嘅預定時間，呢條式成立。EIP 擔心嘅正正係：以後若改 slot 長度，寫死 12 嘅合約同後台會一齊錯。`SLOTNUM` 直接畀共識層計好嘅 slot。

對 CEX 後台，三個實際位：

- **節點配對：** EL 同 CL 要一齊識新 Engine API 版本。只升級一邊，`newPayload`／`forkchoiceUpdated` 對唔上，節點跟唔到鏈。掃鏈、出金廣播都會停。
- **索引／區塊頭：** header 多咗 `slotNumber`。區塊哈希係 header RLP 嘅 keccak。自己重算哈希、或者用舊 decoder 拆 header 嘅索引器，分叉後會對唔上。EIP 冇寫呢個欄位喺 RLP 列表邊個位置，亦冇寫 JSON-RPC 一定多一個欄位——唔好自己發明位置。以客戶端實作為準。
- **對帳：** 質押、proposer lookahead、beacon API 用 slot；充值確認通常用執行塊數同 `finalized`。可以用 header 入面嘅 slot 把「呢個執行塊」對上「呢個共識 slot」，但 missed slot 冇對應執行塊。唔好用 slot 差當確認數，亦唔好因為多咗 opcode 就縮短入帳確認。

分叉前 `0x4b` 係未定義 opcode。帶住呢個 opcode 嘅合約，分叉前執行會失敗；分叉後先有意義。L2 有自己嘅出塊間隔，唔好把 L1 嘅 `SLOTNUM` 語意直接套去 L2。

## 面試短答

EIP-7843 列入 Glamsterdam（Sepolia 已激活，Hoodi 2026-12-15 19:12:24 UTC；主網目標 2027-01-26 未鎖定）：加 opcode `SLOTNUM`（`0x4b`），gas 2，返回當前塊對應嘅共識 slot（uint64）。執行層 header 加 `slotNumber`，Engine API 新增 payload V4 同 `engine_newPayloadV5`／`engine_getPayloadV6`／`engine_forkchoiceUpdatedV4`。目的係唔使喺合約寫死 12 秒，亦唔使貴嘅 4788 證明。CEX 要記住 slot ≠ `block.number`，missed slot 冇執行塊；EL／CL 要一齊升級 Engine API；索引器拆 header、重算 block hash 要識新欄位。呢條唔改最終性，唔好縮短充值確認。

## 常見追問（連答案）

**Q1：`SLOTNUM` 同 `block.number` 有咩分別？**  
A：`block.number` 係執行塊高度，只喺有執行塊時增加。Slot 係共識層時間格，包括冇出塊嘅 missed slot，而且由信標鏈創世起計。兩條序列起點唔同，missed slot 又會令 slot 走得快過「合併後執行塊數」。對帳要用 header 裡嘅 `slotNumber` 做連接鍵，唔好相減當漏塊。

**Q2：用 timestamp 除 12 唔係一樣？點解要 opcode？**  
A：而家 slot 長度係 12 秒，而且塊 timestamp 對應該 slot 嘅預定時間，所以公式暫時可用。EIP 嘅動機係未來若改 slot 長度，寫死 12 會壞。另一條路係 calldata 加 EIP-4788 證明，但貴。Opcode 固定 2 gas，由共識層提供 slot。後台若快取「除以 12」做 slot 標籤，升級後要能改除數，或者改讀 header 嘅 `slotNumber`。

**Q3：CEX 節點要改咩？**  
A：執行客戶端同共識客戶端都要支援新 Engine API：payload／attributes V4，以及 `engine_newPayloadV5`、`engine_getPayloadV6`、`engine_forkchoiceUpdatedV4`。版本唔夾就交換唔到 payload。呢個係運維配對問題，唔係業務掃鏈多聽一個 event。

**Q4：可唔可以用 slot 提早確認充值？**  
A：唔可以。知道當前塊係邊個 slot，唔代表之後嘅 slot 一定有塊，亦唔代表最終性提前。大額入帳仍然跟確認政策（多數 `finalized`，或已啟用嘅 FCR `safe`）。同 7917 一樣：名單或 slot 編號穩定，唔等於你筆交易已被包容、更唔等於不可逆。

**Q5：L2 同舊合約？**  
A：L2 出塊間隔可以係 2 秒或其他，唔係信標 slot。除非該 L2 自己實作並定義 `SLOTNUM`，唔好假設同 L1 一樣。舊合約唔會自動改用 opcode；未升級嘅合約繼續用舊算法。分叉前 `0x4b` 無效。

## 小練習（題目 + 參考答案）

**題目：** 索引器用 `block.number` 當 slot，去對 beacon 質押獎勵。另一條任務用 `(timestamp − genesis) / 12` 計 slot。Glamsterdam 之後，節點只升級咗執行客戶端，共識客戶端仍用舊 Engine API，節點停止跟鏈。同時有同事見到執行塊之間 slot 跳咗兩格，當成漏掃一個執行塊，準備重放充值；又建議「既然合約可以讀 slot，確認數由 12 個塊改成等 1 個 slot」。問題喺邊？點改？

**參考答案：**

- **`block.number` ≠ slot：** 起點唔同，missed slot 亦令兩者唔 1:1。對 beacon 獎勵要用 slot。分叉後優先用執行 header 嘅 `slotNumber`，唔好用塊高代替。
- **除以 12 係暫時公式：** 而家可以用，但寫死 12 就係 EIP 想避免嘅耦合。做成可配置，或者改讀 `slotNumber`。
- **slot 跳格唔等於漏掃執行塊：** missed slot 根本冇執行塊。用執行塊哈希／塊高檢查掃鏈是否連續；slot 跳格只說明中間共識格冇塊。唔好因此重放充值。
- **Engine API 要成對升級：** 只升 EL 會令 `newPayloadV5` 等同 CL 對唔上。跟鏈停咗先查客戶端版本配對，唔好當 RPC 負載。
- **唔好縮確認：** opcode 只係讀當前塊嘅 slot，唔改變最終性。充值確認政策不變。
- **Playbook：** EL＋CL 版本矩陣；索引器 header 解碼回歸（新欄位、block hash）；掃鏈連續性用執行塊，slot 只用來對共識側；L2 分開查。
