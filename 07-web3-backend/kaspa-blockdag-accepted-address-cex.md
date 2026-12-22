# Kaspa：UTXO 加 blockDAG，交易「入咗塊」唔等於「已接受」，地址係 kaspa: 前綴，對 CEX 充值掃描

> 銜接：你識 BTC 嘅 UTXO 充值：交易入咗主鏈一個塊，之後數確認。Kaspa 都係 UTXO，1 KAS = 100,000,000 sompi，但佢唔係一條單鏈，而係 **blockDAG**：多個塊可以同時存在，再由 GHOSTDAG 排出一條骨幹鏈。所以一筆交易出現喺某個塊，唔代表已經被接受；要等佢被合併入骨幹鏈，先開始計確認。

來源（2026-12-22 讀取）：[Kaspalytics：Addresses](https://www.kaspalytics.com/developer-docs/core-concepts/addresses)、[Kaspalytics：Confirmations & Finality](https://www.kaspalytics.com/learn/blockdag/confirmations)、[Kaspalytics：Network Parameters](https://www.kaspalytics.com/learn/network-parameters)、[Kaspalytics：Transaction Model](https://www.kaspalytics.com/learn/transactions/model)、[KasLens：KRC-20 Tokens and Kasplex](https://kaspa-lens.com/kaspa/wiki/kaspa-ecosystem-and-tools/krc-20-tokens-and-kasplex)。鏈上數據用 Kaspa 公共 API api.kaspa.org。

## 基本參數

- 目標出塊：**每秒 10 個塊**（約 100 ms 一個），由 2025-05-05 Crescendo 升級將 1 BPS 提升到 10 BPS。
- 工作量證明：kHeavyHash。
- Coinbase maturity：**1,000 個塊**，大約 100 秒。
- Finality depth：約 432,000 個塊，大約 12 小時；深過呢個深度嘅歷史，節點會拒絕改寫。
- Toccata 硬分叉：2026-06-30，加入 covenants、ZK precompile 等，交易版本 1。
- 今日（約 10:16 HKT）：virtual DAA score 約 **624846383**，blue score 約 **622729004**。兩個數唔同，因為 DAA score 同 blue score 計法唔一樣；確認數用 **blue score**。

## 地址

- 格式：網絡前綴 + base32（cashaddr 系列編碼，同 Bitcoin Cash 同一類）內容，內容包括版本、payload 同 checksum。
- 主網前綴 \`kaspa:\`，測試網 \`kaspatest:\`。前綴計入 checksum。
- 全部細楷，冇大小寫混合。
- 版本 0：Schnorr x-only 公鑰，預設，地址 payload 後通常以 \`q\` 開頭，例如文件例子 \`kaspa:qr0lr4…skewva\`。
- 版本 1：壓縮 ECDSA 公鑰。
- 版本 8：Script hash（P2SH）。

## 入塊、接受、確認

- Kaspalytics：交易可以出現喺 DAG 任何塊，包括 red block。交易要被一個 chain block 合併入骨幹鏈（VSPC），先叫 **accepted**；嗰個 chain block 係佢嘅 accepting block。10 BPS 下，接受通常喺入塊後約一秒內發生。
- 確認數：\`confirmations = sink blue score − accepting block blue score\`。10 BPS 下大約每秒增加 10 個確認。
- 所以掃描器如果見到交易喺某個塊出現就入帳，可能處理咗未被接受嘅交易。應該以 **accepted** 為準，再按 blue score 計確認。

## Payload 同 KRC-20

- 交易有 \`payload\` 欄位，可以放任意資料；Crescendo 之後普通交易都可以帶 payload。
- KRC-20 係 Kasplex 喺 Kaspa 之上做嘅代幣標準。Kasplex 文件說明：KRC-20 操作係寫入普通 Kaspa 交易嘅 JSON 文字，可以放喺帶 \`kasplex\` 標記嘅 P2SH script，或者放喺 payload。Kaspa 節點只檢查簽名同 KAS 金額，唔檢查代幣文字。代幣餘額記喺 indexer 資料庫，唔係 Kaspa 共識狀態。
- 今日抽樣（約 10:00–10:02 HKT，blue score 622719651–622720509，269 個塊）：519 筆交易，其中 269 筆係 coinbase。非 coinbase 250 筆入面，**86** 筆帶 payload。輸出類型：pubkey 281、scripthash 6、pubkeyecdsa 6。交易版本：v0 176、v1 74。
- 抽樣入面冇見到 payload 含 \`krc-20\` 字樣。見到一個文字 payload：\`k402-attest/1 anchor 2026-12-22T01 …\`。其他 payload 係二進制，唔係可讀文字。即係「有 payload」唔等於 KRC-20，亦唔等於 memo。

## 對 CEX 充提

1. **以 accepted 入帳**：唔好因為交易出現喺某個塊就當充值。用節點或 indexer 提供嘅 accepted 資料，搵 accepting block，再用 blue score 計確認。
2. **確認數唔好照搬 BTC 數字**：Kaspa 每秒大約 10 個確認，同樣數量嘅確認代表嘅時間同 BTC 差好遠。按時間同風險政策定確認數。
3. **Coinbase 輸出要等成熟**：礦工獎勵輸出要等 1,000 個塊先可以花。如果充值嚟自未成熟 coinbase，唔好太早當可用，亦唔好用嚟做歸集輸入。
4. **地址校驗**：要求 \`kaspa:\` 主網前綴，拒絕 \`kaspatest:\`，拒絕大楷或大小寫混合，驗證 checksum。唔好自動改正。
5. **UTXO 入帳鍵**：同 BTC 一樣用 transaction id 加 output index。
6. **Payload 唔好當用戶識別**：Kaspa 冇好似 memo／destination tag 咁嘅標準充值備註。如果產品想支援，要自己定義規則；唔好將任意 payload 當成用戶 ID。KRC-20 餘額要靠 indexer，唔好以為鏈上 payload 就係代幣餘額。
7. **同一交易可能出現喺多過一個塊**：DAG 入面唔同塊可以包含同一筆交易。今日抽樣輸出入面，同一 transaction id 出現多過一次。掃描時按 transaction id 去重，並以接受結果為準。

## 人話（從你熟的 CEX）

BTC 好似一條單行路，塊一個跟一個。Kaspa 好似好多條路同時行，之後再揀一條做主幹。一筆交易可能先出現喺一條「旁路」塊入面；要等佢被併入主幹，先叫接受。

所以交易所唔可以見到「某個塊有呢筆交易」就入帳，要睇「已接受」，再用 blue score 數確認。因為每秒大約 10 個塊，確認數加得好快，但每個確認代表嘅時間好短。

## 面試短答

Kaspa 係 UTXO 鏈，用 blockDAG 同 GHOSTDAG，目標每秒 10 個塊。地址係 \`kaspa:\` 前綴加 cashaddr 類 base32，預設 Schnorr。交易入塊唔等於接受：要被 chain block 合併入骨幹鏈先係 accepted。確認數等於 sink blue score 減 accepting block blue score。Coinbase 要 1,000 個塊先成熟。KRC-20 係鏈外 indexer 規則，寫喺 payload 或 P2SH，節點唔驗證代幣邏輯。CEX 應以 accepted 為準、按 transaction id 去重、校驗主網前綴同 checksum，唔好將 payload 當作用戶 memo。

## 常見追問（連答案）

1. **Kaspa 確認數可唔可以直接用 BTC 嘅 2 或 6？**
   答：唔好直接照搬。Kaspa 大約每秒 10 個確認，6 個確認可能只係一秒左右。應該按等待時間同金額風險換算。

2. **交易已經喺一個塊入面，點解仲未接受？**
   答：因為嗰個塊可能未成為骨幹鏈嘅一部分，甚至係 red block。要等 chain block 將佢合併入 VSPC。

3. **blue score 同 DAA score 可唔可以撈亂用？**
   答：唔好。今日兩者相差大約兩百萬。確認數公式用 blue score。

4. **見到交易 payload 有文字，係咪用戶填咗充值 memo？**
   答：唔一定。Payload 可以係任意資料，例如今日見到 \`k402-attest/1 …\`，亦可以係 KRC-20 或其他協議資料。Kaspa 冇標準充值 memo，唔好自動當作用戶 ID。

5. **KRC-20 轉帳失敗，KAS 交易會唔會失敗？**
   答：KasLens 說明，KRC-20 操作可以喺 indexer 判定失敗，但底層 Kaspa 交易仍然留喺網絡，手續費照付。代幣狀態睇 indexer，唔好只睇 KAS 交易成功。

## 小練習（題目後即刻有參考答案）

**練習 1**：掃描器見到交易 T 出現喺塊 B，就將 KAS 記入用戶餘額。有咩問題？

參考答案：B 可能唔係骨幹鏈上嘅 accepting block，T 未必已被接受。應等 T 被接受，記錄 accepting block 嘅 blue score，再用 sink blue score 減去佢嚟計確認，達到政策門檻先入帳。

**練習 2**：用戶提 KAS，填 \`Kaspa:QR0...\`。點處理？

參考答案：Kaspa 地址係細楷，冇大小寫混合。應拒絕並請用戶重新貼上，唔好自動轉細楷後照發，因為可能掩蓋輸入錯誤。之後再驗證 \`kaspa:\` 前綴同 checksum。

**練習 3**：一筆充值交易 payload 係 \`{"p":"krc-20","op":"mint","tick":"ABC"}\`，同時有 KAS 輸出去用戶充值地址。應唔應該當作用戶充值咗 KRC-20？

參考答案：唔應該只靠 payload 判斷。KRC-20 規則由 indexer 執行，mint 可能失敗但 KAS 交易仍然成功。KAS 充值按已接受嘅 KAS 輸出處理；如果交易所支援 KRC-20，要另外查 indexer 嘅接受結果。Payload 亦唔好當作用戶識別。
