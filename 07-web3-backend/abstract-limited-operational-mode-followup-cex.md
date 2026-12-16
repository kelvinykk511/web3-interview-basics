# Abstract 倒數過後跟進：進入 limited operational mode，鏈未停

> 銜接：[Abstract 關網當日跟進](./abstract-shutdown-day-followup-cex.md)（2026-12-15）、[關網前一日跟進](./abstract-shutdown-eve-followup-cex.md)（2026-12-14）、[Abstract L2 永久關網](./abstract-l2-winddown-cex.md)（2026-12-03）。昨日記低：Migration Hub 倒數目標改為 **17:00 GMT = 香港 2026-12-16 01:00**，當時鏈仲出緊塊。今日（2026-12-16）喺目標時間之後再查。

## 今日查到咩（2026-12-16 09:49–10:11 HKT）

來源：[Migration Hub](https://migration.abs.xyz/)（[migrate.abs.xyz](https://migrate.abs.xyz/) 一樣）、Abstract 官方 X 文章 [On December 15 at 12pm EST, Abstract Will Enter Limited Operational Mode.](https://x.com/AbstractChain/status/2132610390798590071)（2026-12-14 22:55 UTC 發出，即香港 12-15 06:55）、公共 RPC `https://api.mainnet.abs.xyz`。

1. **Hub 頁面改咗講法。** 而家標題係「**Abstract has entered limited operational mode.**」，正文：「The chain will remain operational for a limited amount of time.」用戶仍然可以經 **native-bridge.abs.xyz** 橋走 **ETH**，經 **stargate.finance** 橋走 **USDC 同 PENGU**。
2. **昨日見到嘅 17:00 GMT 目標，官方文章講明係「進入 limited operational mode」，唔係最終關網。** 12pm EST = 17:00 UTC = 香港 12-16 01:00。
3. **最終停止服務日期未公布。** 文章寫 Abstract 會**預先公布** final service cutoff；到時 sequencer、prover、RPC、oracle 會關，Abstract 停止出塊，之後唔可以再交易，最終狀態凍結並做 snapshot。
4. **關網後有「建議中」嘅 L1 claim，但未落地。** 文章寫 Abstract 會同 Matter Labs 準備 ZKsync governance proposal，設以太坊 L1 claim 合約，對象係 **ETH 同 PENGU**。要等提案通過、部署、由 Abstract 注資、測試、claim 網站可用。**而家冇 claim 網站。**
5. **USDC 唔喺 claim 範圍。** 文章寫：如果最終停止前未橋走 USDC，**可能永久失去存取**。
6. **其他代幣、NFT、第三方合約入面嘅資產**，只支援 ETH／USDC／PENGU 兩條橋走路線；其他要問各項目方。
7. **時間**：官方寫提款 **可能要 24 小時或以上**。官方亦叫用戶唔好等 claim，盡快橋走。
8. **鏈仲出緊塊，但慢咗。** 香港 01:00 前後連續出塊：90331799 時間 00:59:59，90331800 時間 01:00:00。**10:10:49 HKT** 最新塊 90335080。每 100 個塊抽樣：01:00 前大約 0.3–1.7 秒一個塊；01:05 之後明顯變慢，之後多段平均大約 **4–19 秒**一個塊。呢個係抽樣，唔係官方公布嘅出塊參數，但同「limited capacity」描述一致。
9. @AbstractChain 時間線上，12-14 嗰篇之後未見新嘅最終 cutoff 公告（截至今日 09:51 HKT 讀取）。

## 人話（從你熟的 CEX）

好似交易所公告「某日下架」，到咗嗰日其實只係轉做「只出不入、服務縮減」，正式關系統嘅日子話之後再通知。系統仲行緊，但慢咗。

之前兩日我哋將倒數當成「關網時間」。今日官方講清楚：嗰個時間係**轉入有限期運作**。對 CEX 要改三點：

1. **鏈未停**：唔好將 Abstract 記做已關網，亦唔好當佢回復正常。充提通道維持關閉。
2. **仲有窗口，但冇截止日期**：最終 cutoff 會預先公布，公布之前唔知仲有幾耐。剩餘庫存要趁仲橋得走就處理，並預留 24 小時或以上。
3. **事後追討唔同資產唔同**：ETH、PENGU 有建議中嘅 L1 claim，但要治理投票，未有網站；**USDC 冇**。所以 USDC 唔可以留到最後。

## 面試短答

Abstract 喺 2026-12-15 12pm EST（香港 2026-12-16 01:00）進入 **limited operational mode**，唔係最終關網。Migration Hub 今日寫鏈會有限期繼續運作，ETH 仍可經 native bridge 橋走，USDC 同 PENGU 仍可經 Stargate 橋走。最終 cutoff 會預先公布，之後停止出塊並凍結狀態。鏈上 01:00 前後冇停，10:10 HKT 仍出塊，但抽樣顯示出塊間隔變長。官方提出關網後為 ETH、PENGU 設 L1 claim，但要 ZKsync 治理投票，未有網站；USDC 不在 claim 範圍。CEX 應維持 Abstract 充提關閉，核對庫存，剩餘 ETH／PENGU／USDC 趁窗口橋走並預留 24 小時以上，USDC 優先；在途只記在途，唔承諾用戶可以事後 claim。

## 常見追問（連答案）

**Q1：倒數時間過咗，鏈仲出塊，Abstract 係咪冇關？**  
A：倒數對應嘅係進入 limited operational mode，唔係最終關網。最終 cutoff 未公布，會預先通知。鏈仲出塊唔代表可以重開充提。

**Q2：之前講關網後冇承諾回收，而家仲係咪？**  
A：有更新。官方文章提出為剩餘 **ETH 同 PENGU** 準備 L1 claim，但依賴 ZKsync 治理提案通過，而且未部署、未注資、未有網站。**USDC 唔包括**。所以唔可以向用戶承諾救得返，亦唔可以將建議當成已有保障。

**Q3：點解 USDC 要優先？**  
A：官方寫 USDC 唔喺建議嘅 L1 claim 範圍，最終停止前冇橋走，可能永久失去存取。

**Q4：出塊變慢對掃鏈有咩影響？**  
A：如果用「固定塊數」估時間，例如回看 N 個塊，覆蓋嘅牆鐘時間會變長；如果用心跳「幾耐冇新塊」判斷節點故障，門檻要按而家較慢嘅出塊調整，唔好用舊嘅約 1 秒節奏。以塊時間戳為準。

**Q5：而家仲可唔可以將 Abstract 庫存橋走？**  
A：官方寫 ETH 仍可經 native bridge，USDC、PENGU 仍可經 Stargate。但提款可能要 24 小時或以上，最終 cutoff 日子未知。要盡早處理，並以目標鏈實收為準。

## 小練習（題目 + 參考答案）

**題目：** 今日 10:00 HKT，同事話：「Abstract 過咗 1 點都未停，而且官方而家話之後可以喺以太坊 claim，咁我哋唔使急，等佢哋出 claim 網站先算。順便見到仲出緊塊，不如重開細額充值。」財務又問 Abstract 上面剩低嘅 USDC 可唔可以等 claim。點回應？

**參考答案：**

- 唔重開充值。而家係 limited operational mode，最終 cutoff 未公布，但會關。
- 唔好等 claim 網站。L1 claim 只係建議，要 ZKsync 治理投票，未部署、未有網站；官方叫用戶盡快橋走。
- USDC **唔喺** claim 範圍，最終停止前冇橋走可能永久失去。USDC 優先經 Stargate 橋走。
- ETH、PENGU 都可以趁窗口橋走；提款可能要 24 小時或以上。
- 在途橋出只記在途，目標鏈實收先記入庫存。
- 掃鏈心跳門檻要按變慢咗嘅出塊調整。
