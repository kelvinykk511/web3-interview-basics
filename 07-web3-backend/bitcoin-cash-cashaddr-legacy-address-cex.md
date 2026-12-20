# Bitcoin Cash：UTXO 似 BTC，但舊式地址同 BTC 一模一樣，另有 CashAddr 同 CashTokens

> 銜接：你已經識 [BTC UTXO 充值／出金](./btc-utxo-deposit-withdrawal.md)、[BTC 地址類型同校驗](./btc-address-types-bech32m-validation.md)，前兩日亦睇過 [Litecoin MWEB](./litecoin-mweb-hogex-pegout-cex.md) 同 [Dogecoin 地址](./dogecoin-address-no-segwit-cex.md)。Bitcoin Cash（BCH）係 2017 年由 Bitcoin 分叉出嚟，一樣係 UTXO 模型，入帳鍵一樣係 `txid:vout`。對 CEX 最實際嘅分別係：**BCH 嘅舊式（legacy）地址同 BTC 地址格式完全一樣**，所以單睇地址字串分唔到係 BTC 定 BCH。BCH 後來推出 **CashAddr**，就係為咗避開呢個衝突。

來源（2026-12-20 讀取）：[reference.cash：Address Types](https://reference.cash/protocol/blockchain/addresses)、[CashAddr 規格](https://github.com/bitcoincashorg/bitcoincash.org/blob/master/spec/cashaddr.md)、[Replay-protected sighash 規格](https://github.com/bitcoincashorg/bitcoincash.org/blob/master/spec/replay-protected-sighash.md)、[CHIP-2022-02 CashTokens](https://github.com/cashtokens/cashtokens/blob/master/readme.md)。鏈上數據用 Blockchair Bitcoin Cash API。

## 基本參數

- 出塊：目標大約 **10 分鐘**一個塊，同 BTC 一樣。Blockchair 顯示過去 24 小時 **146** 個塊，即平均大約 9.9 分鐘。係統計，唔係保證。
- 今日（2026-12-20 09:45 HKT）Blockchair 顯示最佳高度 **982495**。
- 金額單位：同 BTC 一樣，1 BCH = 100,000,000 個最小單位（satoshi）。

## 地址格式：兩套寫法

**舊式 base58（legacy）**：同 BTC 一樣。

- P2PKH：開頭 **`1`**
- P2SH：開頭 **`3`**

reference.cash 寫明，BCH 嘅 P2PKH 舊式地址一定以 `1` 開頭，P2SH 一定以 `3` 開頭。即係話，一條 `1…` 地址字串，喺 BTC 同 BCH 都可能係合法地址，而且對應同一個公鑰 hash。

**CashAddr**：base32 編碼，用 BCH 碼做 checksum。規格寫明設計目的係「避免同已有嘅 BTC 地址衝突」。

- 格式：`<前綴>:<payload>`。主網前綴係 **`bitcoincash`**，測試網 `bchtest`，regtest `bchreg`。
- 規格：顯示畀用戶時，前綴**可以省略**，因為前綴本身已經參與 checksum 計算。所以用戶可能只貼 `q…` 或 `p…`。
- P2PKH：payload 開頭 **`q`**
- P2SH：payload 開頭 **`p`**
- 規格例子：舊式 `1BpEi6DfDAUFd7GtittLSdBeYJvcoaVggu` 對應 CashAddr `bitcoincash:qpm2qsznhks23z7629mms6s4cwef74vcwvy22gdx6a`；舊式 `3CWFddi6m4ndiGyKqzYvsFYagqDLPVMTzC` 對應 `bitcoincash:ppm2qsznhks23z7629mms6s4cwef74vcwvn0h829pq`。
- 大小寫：小寫優先，全大寫都接受，但**大小寫混合必須拒絕**。
- 錯誤更正：BCH 碼可以做錯誤更正，但規格建議**唔好自動更正**，改錯可能令資金永久遺失。只可以用嚟提示用戶可能打錯。

## 重放保護（replay protection）

- 2017 年分叉時，BCH 加入 `SIGHASH_FORKID = 0x40`，簽名摘要算法改咗，令 BCH 交易喺 BTC 上無效，反過來都一樣。
- 重點：**重放保護保護嘅係「交易」唔會喺另一條鏈被重播，唔係保護「地址」**。地址格式撞樣嘅問題依然存在。

## CashTokens：UTXO 上面可以帶代幣

- CHIP-2022-02 CashTokens 狀態 Final，建議喺 **2023 年 5 月**升級啟用（主網 MTP `1684152000`，即 2023-05-15 12:00 UTC）。
- 一個交易輸出可以帶 CashTokens：輸出序列化前面加 token prefix，以 `0xef` 開頭，後面係 32-byte category ID 同數量。
- 規格：token 可以因為**冇出現喺交易輸出而被銷毀**（implicitly destroyed by omission）。
- CashTokens 另外定義兩種 token-aware CashAddr 類型：type bits 2 = Token-Aware P2PKH，type bits 3 = Token-Aware P2SH。
- 抽樣：Blockchair 最近輸出（高度 982495–982497，887 個輸出）入面冇見到 `0xef` 開頭嘅 token 輸出；類型係 pubkeyhash 704、scripthash 165、nulldata 18。只係細抽樣，唔代表冇。

## 對 CEX 充提

1. **舊式 `1…`／`3…` 地址要當成「可能係 BTC」**：提 BCH 時如果用戶填舊式地址，要提示確認係 BCH 地址；提 BTC 時如果用戶填嘅其實係 BCH 舊式地址，BTC 網絡一樣會接受，幣會去到 BTC 鏈上同一個 key 控制嘅地址。
2. **提幣地址接受 CashAddr**，包括省略 `bitcoincash:` 前綴嘅寫法；要驗 checksum，前綴計入 checksum。
3. **拒絕大小寫混合嘅 CashAddr**；唔好自動做錯誤更正。
4. **拒絕其他前綴**：`bchtest:` 係測試網；BTC 嘅 `bc1…` 唔係 BCH 地址。
5. **入帳鍵用 `txid:vout`**。歸集時留意 UTXO 有冇帶 CashTokens，唔好將帶 token 嘅輸出當普通 BCH 亂花。
6. **確認數**：BCH 大約 10 分鐘一塊，可以參考 BTC 思路，但按 BCH 算力同金額分開定。

## 人話（從你熟的 CEX）

BCH 好似 BTC 嘅「分家兄弟」：一樣係 UTXO，大約 10 分鐘一個塊。分別係佢保留咗同 BTC 一模一樣嘅舊地址寫法（`1…`、`3…`），後來先加咗一套新寫法 CashAddr（`bitcoincash:q…`、`bitcoincash:p…`），等大家一眼分到係 BCH。

交易所後台如果只驗「地址格式啱唔啱」，舊式地址係驗唔出用戶揀錯鏈。好似銀行轉帳，兩個國家用同一種帳號格式，帳號本身睇唔出係邊個國家。

## 面試短答

Bitcoin Cash 係 BTC 分叉出嚟嘅 UTXO 鏈，大約 10 分鐘一個塊。佢有兩套地址：舊式 base58 同 BTC 一樣，P2PKH 係 `1…`、P2SH 係 `3…`；CashAddr 係 base32，主網前綴 `bitcoincash:`，P2PKH 開頭 `q`、P2SH 開頭 `p`，前綴可以省略。CashAddr 就係為咗避免同 BTC 地址撞樣。分叉時加咗 `SIGHASH_FORKID` 做交易重放保護，但佢唔解決地址撞樣。CEX 要接受 CashAddr、處理省略前綴、拒絕大小寫混合、唔好自動更正，並對舊式地址提示用戶確認網絡；入帳鍵用 `txid:vout`，歸集要留意 CashTokens。

## 常見追問（連答案）

1. **點解 BCH 要搞 CashAddr？**
   答：因為舊式地址同 BTC 一樣，用戶容易將 BTC 同 BCH 搞亂。CashAddr 規格寫明係為咗避免同已有 BTC 地址衝突，用唔同寫法令地址一眼睇得出係 BCH。

2. **BCH 有重放保護，係咪即係唔會錯鏈？**
   答：唔係。`SIGHASH_FORKID` 令一筆已簽名交易唔會喺另一條鏈被重播。但舊式地址格式一樣，用戶仍然可以喺 BTC 網絡將幣發去一個 BCH 舊式地址，或者相反。

3. **用戶貼 `qpm2qszn…`，冇 `bitcoincash:`，係咪無效？**
   答：唔一定。CashAddr 規格容許顯示時省略前綴，前綴仍然參與 checksum。要用主網前綴 `bitcoincash` 計 checksum 驗證；如果寫住 `bchtest:` 就要拒絕。

4. **CashAddr 打錯一個字，系統可唔可以自動改正？**
   答：唔好。規格話 BCH 碼可以錯誤更正，但自動更正可能令資金永久遺失，只可以提示用戶可能打錯。

5. **CashTokens 同 CEX 有咩關係？**
   答：BCH 嘅 UTXO 可以帶 token。交易所如果唔支援呢啲 token，歸集程式都應該識得認出 `0xef` token prefix，避免將帶 token 嘅輸出當普通 BCH 處理。規格亦寫明 token 冇出現喺輸出就會被銷毀。

## 小練習（題目後即刻有參考答案）

**練習 1**：用戶申請提 BCH，填地址 `1KXrWXciRDZUpQwQmuM1DbwsKDLYAYsVLR`。點處理？

參考答案：格式上係合法舊式 P2PKH 地址，但呢個寫法同 BTC 一樣，單靠字串分唔到網絡。唔好靜靜雞照出；應該提示用戶確認呢個係 BCH 地址，或者建議用戶改用 CashAddr（`bitcoincash:q…`）。最後按交易所政策決定係咪容許舊式地址提幣。

**練習 2**：用戶提 BCH，填 `Bitcoincash:QPM2QSZNHK…` 大小寫混合。點處理？

參考答案：拒絕。CashAddr 規格規定大小寫混合必須拒絕；全小寫或全大寫先接受。提示用戶重新複製地址，唔好幫佢自動轉細楷再出幣。

**練習 3**：充值掃描器見到一個 BCH 輸出，script 以 `ef` 開頭。有咩要注意？

參考答案：`ef` 係 CashTokens 嘅 token prefix，代表呢個輸出帶住 token。唔好只睇 BCH 金額就當普通輸出歸集；要按 token-aware 規則處理，避免 token 因為冇出現喺輸出而被銷毀。BCH 金額本身仍然按 `txid:vout` 同確認數入帳。
