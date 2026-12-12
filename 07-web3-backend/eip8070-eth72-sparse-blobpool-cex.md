# EIP-8070：eth/72 稀疏 blobpool，對 CEX L2 blob 節點／自建節點頻寬

> 銜接：PeerDAS 本身見 [eip7594-peerdas-cex.md](./eip7594-peerdas-cex.md)；blob 手續費見 [../03-ethereum/eip4844-blob-fees.md](../03-ethereum/eip4844-blob-fees.md)；同一系列網絡協議見 [eip7975-eth70-partial-receipts-cex.md](./eip7975-eth70-partial-receipts-cex.md)、[eip8159-eth71-bal-exchange-cex.md](./eip8159-eth71-bal-exchange-cex.md)。今日講：執行層節點之間傳 **blob 交易** 嘅方式點樣變。

官方（以 2026-12-12 文件為準）：狀態 **Last Call**，列喺 [EIP-7773 Glamsterdam meta](https://eips.ethereum.org/EIPS/eip-7773) 嘅 **Networking EIPs**。時間線：Sepolia 已於 **2026-10-06 13:53:36 UTC** 激活 Glamsterdam；Hoodi 排 **2026-12-15 19:12:24 UTC**（epoch 143,616；香港時間 **2026-12-16 03:12:24**）；ethereum.org（2026-12-02 更新）寫主網日期未定。

官方：[EIP-8070](https://eips.ethereum.org/EIPS/eip-8070)。依賴 EIP-4844、EIP-7594、EIP-7870、EIP-8159。

## 規格要點

- 推出新 p2p 協議版本 **eth/72**。**唔改共識規則，唔一定要硬分叉**；規格建議喺硬分叉時一齊部署，亦會評估逐步推出。
- 而家嘅 EL blobpool 係「全複製」：每個節點都會攞齊 blob 交易嘅完整 blob 資料。blob 數量隨 BPO 增加後，呢部分會食晒頻寬，甚至搶走區塊同 attestation 傳播。
- 稀疏 blobpool：收到一個未見過嘅 type 3（帶 blob）交易 hash 時，節點以機率 **p = 0.15** 做 **provider**，攞齊完整 blob；否則做 **sampler**，只抽樣，而且同自己共識層嘅 custody 欄位對齊。
- Validator 最少抽 8 個欄位，所以平均頻寬約 **0.15 + 0.85/8 ≈ 0.25**，即係大約減少 4 倍。
- 可靠性（mesh 50 個 peer、p = 0.15）：至少 3 個鄰居有完整資料嘅機率 98.6%；完全攞唔到嘅機率只有約 0.03%。
- 訊息改動：
  - `NewPooledTransactionHashes (0x08)` 尾加 16 bytes 嘅 `cell_mask`，表示公告者對呢批 type 3 交易有邊啲欄位。
  - `GetPooledTransactions`／`PooledTransactions`：type 3 交易嘅 `blobs` 欄位改為 RLP 空列表 `0xc0`（唔係 `0x80`）。blob 資料改經新訊息攞。
  - 新增 `GetCells (0x14)` 同 `Cells (0x15)`，按 `cell_mask` 攞指定欄位。每個 cell 2048 bytes。
- Sampler 應該先見到至少 **2 個**唔同 provider 嘅公告，並收到、驗證咗簽名交易，先再抽樣。
- **Block builder 預設長期做 eager mode**，即係對每筆打算收入塊嘅 type 3 交易都做 provider（p = 1.0），保證手上有完整 blob。
- Engine API：`engine_forkchoiceUpdatedV4` 加可選 `custodyColumns`，等 CL 話俾 EL 知自己保管邊啲欄位；新增 `engine_getBlobsV4`，CL 可以按欄位向 EL blobpool 攞 cell 同 proof。
- 節點可以斷開成日要求完整資料、唔公平嘅 peer，但呢啲規則唔標準化。

## 人話（從你熟的 CEX）

CEX 如果支援 blob L2（例如用 blob 做 DA 嘅 OP Stack 鏈），一般唔直接接觸 blobpool。但你哋跑嘅節點、或者你哋睇嘅 L2 出塊速度，會受網絡傳播影響。

好似交易所內部：以前每部行情伺服器都收齊所有交易所嘅完整深度快照，頻寬好大。而家大部分伺服器只收一部分，少數伺服器收齊，要完整資料時再向佢哋攞或者拼返出嚟。只要「收齊」嘅伺服器夠多，整體仍然攞得到。

對 CEX 三個位：

1. **自建 EL 節點升級**：如果節點要支援 eth/72，要更新客戶端；舊節點仍可用 eth/71，唔會即刻斷。
2. **依賴本地 blobpool 完整資料嘅工具要檢查**：eth/72 之後，一般節點經 `PooledTransactions` 攞到嘅 type 3 交易唔再帶 blob，而且 sampler 本身只保管部分欄位。如果你有自己寫嘅程式從交易池攞 blob，要確認佢對住嘅節點係咪 provider 或 builder 類型。
3. **唔好將佢當成充值規則改變**：佢唔改區塊有效性、最終性、確認數，亦唔改用戶交易。

## 面試短答

EIP-8070 推出 eth/72 稀疏 blobpool：執行層節點收到新嘅 blob 交易時，只有約 15% 機率攞齊完整 blob 做 provider，其餘做 sampler，只抽樣同自己共識層 custody 對齊嘅欄位。咁樣將 PeerDAS 嘅抽樣思路帶到 EL，平均頻寬大約減 4 倍，避免 blobpool 食晒頻寬、影響區塊傳播。協議上，交易公告加 `cell_mask`，`PooledTransactions` 唔再帶 blob，新增 `GetCells`／`Cells` 按欄位攞資料；builder 預設長期攞齊。佢唔改共識規則，唔一定要硬分叉。對 CEX，影響自建節點升級同依賴本地 blobpool 嘅工具，唔改充值確認規則。

## 常見追問（連答案）

**Q1：大部分節點都唔攞齊，會唔會有 blob 交易冇人有完整資料？**  
A：設計上用 p = 0.15 保持有一批 provider。按 mesh 50 計，至少 3 個鄰居有完整資料嘅機率約 98.6%；就算 provider 唔肯俾，仲可以從 sampler 手上嘅部分欄位拼返（64 個欄位可重建）。

**Q2：點解要同 CL custody 對齊？**  
A：等 EL blobpool 預先傳好嘅資料，啱啱好係 CL 之後抽樣要嘅欄位。CL 可以經 `engine_getBlobsV4` 直接攞，唔使喺驗塊嗰陣先臨時下載。

**Q3：builder 會唔會都只攞一部分？**  
A：規格話 builder 預設長期做 eager mode，對打算收入塊嘅 blob 交易都攞齊，確保出塊時有完整資料。

**Q4：eth/72 係咪硬分叉？**  
A：唔改共識規則，唔一定要硬分叉；但規格建議跟硬分叉一齊部署。舊節點可以繼續用 eth/71。

**Q5：會唔會令 L2 提款或者充值確認變快？**  
A：唔會直接變。佢係傳播效率優化，唔改最終性或者 L2 提款挑戰期。

## 小練習（題目 + 參考答案）

**題目：** 團隊有個內部工具，會經 `eth_getPooledTransactions` 類接口攞 type 3 交易，再用入面嘅 blob 做 L2 批次資料分析。節點升級支援 eth/72 之後，工具發現 blob 欄位變咗空。同事話「L2 冇再發 blob」。你點睇？

**參考答案：**

- **唔係 L2 冇發 blob。** eth/72 規定 `PooledTransactions` 回應嘅 type 3 交易 `blobs` 欄位係空列表，blob 資料改經 `GetCells` 攞。
- **先分清層次。** 呢個係節點之間 p2p 傳播改動；如果工具其實係用 JSON-RPC 讀已上鏈資料，要另外確認受唔受影響。
- **檢查節點角色。** 一般節點可能只係 sampler，手上只有部分欄位；需要完整 blob 嘅工具，要對住有完整資料嘅來源，例如 builder／provider 節點或者專門保留 blob 嘅服務。
- **留意保存期。** blob 本身有約 18 日窗口，歷史分析唔好依賴交易池。
- **確認數不變。** 呢條唔改最終性，入帳規則照舊。
