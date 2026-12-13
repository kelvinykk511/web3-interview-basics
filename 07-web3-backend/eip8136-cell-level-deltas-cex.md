# EIP-8136：PeerDAS 資料欄位按 cell 差異廣播，對 CEX 共識節點／L2 blob 節點頻寬

> 銜接：PeerDAS 本身見 [eip7594-peerdas-cex.md](./eip7594-peerdas-cex.md)；執行層交易池嗰邊見 [eip8070-eth72-sparse-blobpool-cex.md](./eip8070-eth72-sparse-blobpool-cex.md)。今日講：共識層節點之間傳 **data column（資料欄位）** 嘅方式點樣慳頻寬。

官方（以 2026-12-13 文件為準）：[EIP-8136](https://eips.ethereum.org/EIPS/eip-8136) 狀態 **Last Call**（Last Call Deadline 2026-11-01），列喺 [EIP-7773 Glamsterdam meta](https://eips.ethereum.org/EIPS/eip-7773) 嘅 **Networking EIPs**，依賴 EIP-7594。時間線：Sepolia 已於 2026-10-06 13:53:36 UTC 激活 Glamsterdam；Hoodi 排 **2026-12-15 19:12:24 UTC**（香港時間 2026-12-16 03:12:24）；主網仍係目標 2027-01-26，要等 Hoodi 順利同客戶端版本發出先確認。

## 規格要點

- **唔需要硬分叉**，可以逐步部署、可以回滾。兩個 peer 都支援先用呢個優化；任何一邊唔支援，就照舊傳完整 data column。
- 背景：PeerDAS 將 blob 資料拆成 **128 個 column**，節點按自己 custody 訂閱部分 column。而家 gossip 嘅單位係**成個 column**。
- 大多數情況下，一個塊引用嘅 blob 其實已經喺節點本地嘅交易池（mempool）入面。而家就算只有一個 blob 唔喺本地，共識層都要等成個 column 由網絡傳過嚟，先過到資料可用性檢查。
- 優化：用 gossipsub 嘅 **Partial Messages Extension**，peer 之間先交換 cell 嘅 bitmap（我有邊啲 cell），再只傳對方未有嘅 cell。
- 預設由「推送」（push）改為「拉取」（pull）：先知道對方缺乜，再補。仍然容許 eager push，但唔係預設。
- 代價：預設情況下，cell 傳播可能比原本推送**多少少延遲**，換取慳頻寬。EIP 寫明會監察傳播延遲。
- 安全注意：實作**唔應該**因為 peer 支援 partial messages 就偏好佢哋，否則網絡可能分裂；peer 分數唔應該因為「逐個 cell 俾」定「一次過俾」而有分別；要防備 peer 用唔同 Group ID 洗版。

## 客戶端現況（按 release notes）

- **Lighthouse**：v8.2.0（2026-06-22）開始支援；v8.2.1（2026-07-21）寫明 partial data columns 喺 Hoodi、Sepolia 預設開啟；**v8.3.0（2026-10-19）起所有網絡包括主網預設開啟**，可用 `--enable-partial-columns false` 關閉。
- **Prysm**：v7.2.1（2026-10-05）預設開啟；**v7.3.2（2026-11-18）改返預設關閉**（`--disable-partial-data-columns` 預設 true），要 cell 級傳播就要自己設 `--disable-partial-data-columns=false`。
- 即係：網路上唔係所有節點都用緊，而且因為向後兼容，兩種傳法會並存。

## 人話（從你熟的 CEX）

好似交易所內部同步行情：每個服務本來已經收過大部分交易嘅逐筆資料。以前同步一個區塊，就算只差一筆，都要對方成個區塊重傳一次。而家先問「你有邊啲、我有邊啲」，然後只補缺少嗰幾筆。

三個容易混淆嘅位：

1. **同 EIP-8070 分開。** 8070 係執行層（eth/72）交易池點樣傳 blob 交易；8136 係共識層之間點樣傳 PeerDAS 嘅 data column。兩者都係用「本地已有資料」慳頻寬，但層次唔同。
2. **唔改資料可用性規則。** 節點最後仍然要有齊自己負責嘅 column 先當可用；只係攞嘅方法慳啲。
3. **唔改確認數。** 佢唔改區塊有效性、最終性，亦唔改用戶交易。

## 面試短答

EIP-8136 係 PeerDAS 嘅網絡優化：共識層節點之間唔再一定傳成個 data column，而係用 gossipsub Partial Messages Extension 交換 cell bitmap，只傳對方未有嘅 cell。因為大部分 blob 喺出塊前已經喺節點本地交易池，咁可以避免為咗少數缺失 cell 重傳成個 column。佢向後兼容，唔需要硬分叉，兩邊都支援先用，否則照傳完整 column。預設改為拉取式，可能多少少傳播延遲。對 CEX，主要係自建共識節點或者 L2 blob 相關節點嘅升級同設定問題，唔改充值確認規則。

## 常見追問（連答案）

**Q1：只傳部分 cell，會唔會令節點以為資料可用但其實唔齊？**
A：唔會改變可用性規則。節點仍然要集齊自己 custody 嘅 column 內容，先通過資料可用性檢查；只係缺嘅部分可以用 cell 補，唔使等成個 column。

**Q2：舊節點會唔會斷線？**
A：唔會。任何一邊唔支援 partial messages，雙方就照舊傳完整 column；mesh 同 gossip 規則不變。

**Q3：係咪 Glamsterdam 主網先會生效？**
A：唔係一定。佢唔需要硬分叉，可以逐步部署。Lighthouse v8.3.0 已經喺主網預設開啟；Prysm v7.3.2 就改返預設關閉。實際覆蓋率視乎各客戶端設定。

**Q4：同 EIP-8070 有咩分別？**
A：8070 係執行層 eth/72，處理交易池入面嘅 blob 交易，按機率分 provider／sampler。8136 係共識層 gossip，處理 PeerDAS data column，按 cell 差異補資料。

**Q5：會唔會加快 L2 充值確認？**
A：唔會直接加快。佢係傳播頻寬優化；確認政策仍然跟鏈嘅最終性同交易所自己嘅規則。

## 小練習（題目 + 參考答案）

**題目：** 運維話：「我哋 Lighthouse 已經預設開咗 partial columns，但監控見到同某啲 peer 之間仍然傳緊完整 column，係咪節點有 bug？」另外有人提議「將所有唔支援 partial columns 嘅 peer 降分，迫佢哋升級」。你點睇？

**參考答案：**

- **唔一定係 bug。** EIP-8136 向後兼容：只要對方唔支援，或者對方客戶端預設關閉（例如 Prysm v7.3.2 之後），雙方就會照傳完整 column。
- **先查 peer 客戶端同版本。** 睇對方係邊個客戶端、有冇開啟 partial columns，再判斷係咪正常回退。
- **唔好降分迫升級。** EIP 明確建議唔好偏好支援 partial messages 嘅 peer，亦唔好因為逐個 cell 定一次過傳而改變分數，否則有機會令網絡分裂。
- **留意延遲。** 預設拉取式可能多少少傳播延遲，要監察 blob 傳播時間，但唔好因此改充值確認規則。
- **確認數不變。** 呢個係網絡層優化，唔影響最終性同入帳。
