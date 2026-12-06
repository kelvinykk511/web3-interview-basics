# EIP-7981：Access list 按資料加收，對 CEX 帶 list 嘅出金／歸集

> 銜接：交易裡嘅 EIP-2930 `accessList` 見 [../03-ethereum/access-list-eip2930.md](../03-ethereum/access-list-eip2930.md)，calldata 地板見 [eip7976-increase-calldata-floor-cex.md](./eip7976-increase-calldata-floor-cex.md) 同 [eip7623-calldata-cost-floor-cex.md](./eip7623-calldata-cost-floor-cex.md)，資源制 intrinsic 見 [eip2780-resource-based-intrinsic-gas-cex.md](./eip2780-resource-based-intrinsic-gas-cex.md)。**唔好**同 [eip7928-block-access-lists-cex.md](./eip7928-block-access-lists-cex.md) 嘅區塊級 BAL 混，亦唔好同 EIP-8038 執行期狀態訪問重定價混。今日講 **帶 access list 嘅交易要額外按 byte 付地板價，`gasLimit` 唔夠就會無效**。

官方（以 2026-12-06 文件為準）：[EIP-7981](https://eips.ethereum.org/EIPS/eip-7981)、[EIP-7773](https://eips.ethereum.org/EIPS/eip-7773)、[ethereum.org Glamsterdam](https://ethereum.org/roadmap/glamsterdam/)、[EF 2026-12-01 Hoodi 重排期](https://blog.ethereum.org/2026/12/01/glamsterdam-hoodi-reschedule)。**已列入 Glamsterdam Scheduled for Inclusion**。時間線同 7778／2780／7976：Sepolia 已於 2026-10-06 13:53:36 UTC 激活；Hoodi 2026-12-15 19:12:24 UTC（香港時間 2026-12-16 03:12:24）；**主網未排期**。依賴 EIP-2930、EIP-7623、EIP-7976。

參數（EIP-7981 原文）：

| 參數 | 值 | 說明 |
| --- | --- | --- |
| `ACCESS_LIST_ADDRESS_COST` | 2,400 | EIP-2930，**不變** |
| `ACCESS_LIST_STORAGE_KEY_COST` | 1,900 | EIP-2930，**不變** |
| 資料附加費 | 每 byte **64** gas（對齊 7976 地板） | 每個地址 **1,280**（20×64），每個 storage key **2,048**（32×64） |

即係 list 入面每個地址總共 2,400＋1,280＝**3,680**，每個 key 1,900＋2,048＝**3,948**；舊嘅 2,400／1,900 仍然在，新加嘅係資料附加費。EIP 把呢筆附加費做成 **flat surcharge**，加喺 gas 計算上，**唔改** 2930 嘅 `access_list_cost`，亦**唔改** 7976 對 calldata 本身嘅地板算法。參考實作把附加費同時加進 intrinsic 同 floor，再取較大者（另加執行用量）。規格寫：用 `execution_gas_used = 0` 計出嘅 `tx.gasUsed` 若高過 `gasLimit`，交易**無效**。

EIP 文首條公式仍寫底座 `21000`；同 2780 一齊生效時，底座要跟 2780 拆開後嘅 intrinsic base，**唔好把 21000 寫死返去**。EIP 聲稱呢樣可以把最壞區塊大小降低約 **21%**——呢個係提案自己嘅估算，唔好當成主網保證實測。

冇帶 access list 嘅普通 ETH／ERC-20 出金，**7981 唔加價**。

## 人話（從你熟的 CEX）

你已經識 access list：出金／sweep 可以預先聲明會摸邊啲地址同 slot，冷訪問改按暖訪問計，estimate 更貼。呢份 list 本身都要上鏈，以前只收 2930 嗰筆「聲明費」（地址 2,400、key 1,900），**唔按資料 byte 收**。7976 把 calldata 地板抬到每 byte 64 gas 之後，若 list 仍然相對平，就可以用「少少 calldata ＋好長 access list」去繞過地板，堆出更肥嘅最壞區塊。

7981 補呢個洞：list 裡每個地址 20 bytes、每個 key 32 bytes，一律再收 64 gas/byte。呢筆係附加費，折扣同 2930 原價都仲在。對 CEX 嚟講，高頻、已快取模板嘅 USDT sweep／批次路徑最受影響——舊嘅 `gasLimit` 快取可能低過新嘅「零執行都要付」嘅下限，交易會被當成**無效、入唔到池**。呢個同 7976 一樣：bump tip 救唔到，要重估重簽。list 亂加無用地址，而家更貴，更加唔應該灌水。

## 面試短答

EIP-7981 列入 Glamsterdam（時間線同上）：喺不變嘅 EIP-2930 聲明費之外，按 access list 資料收 64 gas/byte（地址 1,280、storage key 2,048），避免用 list 繞過 7976 calldata 地板。附加費加進 gas 計算；`gasLimit` 低過「執行當 0」時嘅用量，交易無效，要 `eth_estimateGas` 後重簽，唔係 bump。冇帶 list 嘅普通出金唔受呢條加價。唔好同區塊級 BAL（7928）或執行期狀態訪問重定價（8038）混淆。主網未排期，而家用 Sepolia／即將到來嘅 Hoodi 更新估費同 list 模板。

## 常見追問（連答案）

**Q1：係咪所有 L1 出金都會貴？同 2930 原價點加？**  
A：只有**帶 access list** 嘅交易先要付附加費。2930 嘅 2,400／1,900 唔刪，上面再加 1,280／2,048。冇 list 嘅純 ETH 轉帳或普通 ERC-20 `transfer`，7981 本身唔加價。唔好因為「access list 變貴」就全面調整全部出金費率。

**Q2：`gasLimit` 唔夠會點？可唔可以 bump tip？**  
A：規格把「執行當 0 都已經高過 `gasLimit`」視為**無效交易**，入唔到池。呢個同 7976 地板一樣，同 2780「入到塊但幣冇走」相反，亦同 7778「打包會計改變」唔同。值班見到拒收，要重估重簽，唔好先 bump。

**Q3：同 EIP-7928 BAL、EIP-8038 有咩分別？**  
A：7981 改嘅係交易字段 `accessList` 嘅**資料價錢**。7928 係區塊級 access list，方便並行讀狀態／驗證，係另一份協議物件。8038 改執行期摸狀態幾貴（cold／warm 等），唔係呢個字段嘅附加費。面試最忌把「交易 access list 加價」講成「BAL 要收費」或「所有狀態訪問都加咗 64／byte」。

**Q4：同 7976、2780 一齊生效時，公式點睇？**  
A：7981 附加費係獨立 surcharge，calldata 地板算法本身不變。EIP 示例仍寫 21000 底座；實際要跟 2780 嘅拆開 intrinsic base。穩陣做法係對已支援分叉嘅節點跑 `eth_estimateGas`，唔好把舊快取 `21000 + 2400×地址 + 1900×key` 當最終 limit。

**Q5：list 仲值唔值得用？而家要做咩？**  
A：固定路徑（同一 USDT `transfer`／sweep）仍然可能值得帶準確 list，只係要重新算成本同失效條件。亂填無用地址而家更貴，快取要繼續跟合約／implementation 版本失效。激活前用 Sepolia／Hoodi 把「有 list／無 list」路徑跑過；更新 `gasLimit` 下限同告警。主網日以官方公告為準。

## 小練習（題目 + 參考答案）

**題目：** 歸集 bot 對已知 USDT 路徑快取咗 type-2 ＋ access list 模板，並寫死舊公式算出嚟嘅 `gasLimit`（只計 2930 嘅 2,400／1,900，無 64／byte 附加費）。Glamsterdam 主網上線後，呢批 sweep 被節點拒收。值班先按卡 nonce／低 tip 去做 RBF bump，之後又判斷「L1 全面變貴」準備加所有出金費，並把問題歸因到 7928 BAL。問題喺邊？點改？

**參考答案：**

- **先分清失敗模式：** 舊 `gasLimit` 低過 7981 附加費之後「執行當 0」都要付嘅下限，交易無效，入唔到池。呢個唔係 tip 太低，RBF bump 救唔到；要重估重簽。亦唔係 7928 BAL，BAL 唔係呢個拒收原因。
- **唔好全面加價：** 7981 只加喺帶 list 嘅交易。冇 list 嘅普通出金唔好一齊加。先量度有 list 路徑嘅新成本，再決定模板仲值唔值得用。
- **改估費同快取：** 刪寫死嘅舊 intrinsic 公式，簽名前用已升級節點 `eth_createAccessList`（或已審核模板）再 `eth_estimateGas`。回歸覆蓋「有 list／無 list／list 灌水／proxy 升級後舊模板」。
- **模板衛生：** 每個多餘地址多 1,280、每個多餘 key 多 2,048，更加唔好灌水。implementation 一變就要失效重生成。
- **Playbook：** 激活前喺 Sepolia／Hoodi 跑上述路徑；激活後監控「帶 list 被拒收」同「limit 低於新 intrinsic」。拒收同「入塊但失敗」（2780）要分開 SOP。
