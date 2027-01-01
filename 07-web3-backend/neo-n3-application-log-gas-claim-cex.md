# Neo N3：交易入塊唔等於轉帳成功，GAS 亦可能係領取而唔係用戶轉入

> 銜接：EVM 交易有 receipt，`status = 1` 先當成功。Neo N3 嘅 NEO、GAS 同其他 NEP-17 都係合約資產。交易可以已經入塊，但轉帳失敗。交易所要再讀 `getapplicationlog`，睇執行結果同 `Transfer` 通知。另外，持有 NEO 會產生 GAS；領取時都會出現一條 GAS `Transfer`，但來源可以係空。

來源（2027-01-01 讀取）：
- [Dealing with Asset Transactions](https://developers.neo.org/docs/n3/exchange/transaction)：交易所掃每個區塊的交易，再對調用交易讀 `getapplicationlog`。成功轉帳會有 `Transfer` 通知，執行停在 `HALT`，stack 為 True。轉帳失敗可以冇 `Transfer`，但仍然係 `HALT`，stack 為 False。NeoVM 異常則係 `FAULT`，通知可能有亦可能冇。NEO 合約 `0xef4073a0f2b305a38ec4050e4d3d28bc40ea63f5`，decimals 0。GAS 合約 `0xd2a4cff31913016155e38e474a2c06d08be276cf`，decimals 8。
- [Wallet Interfaces：Claiming GAS](https://developers.neo.org/docs/n3/develop/tool/sdk/wallet)：Neo N3 在 NEO 轉移時自動領取 GAS，亦可以轉 0 NEO 給自己來領取。
- [CoinEx N3 遷移公告](https://coinex-announcement.zendesk.com/hc/en-us/articles/8098890512788-CoinEx-Will-Support-NEO-N3-Network-Migration-and-Deposit-Addresses-Upgrade)：N3 充值地址以 `N` 開頭。

## 今日例子

2027-01-01 早上，公開 RPC `http://seed1.neo.org:10332`：
- `getversion`：address version 53，network 860833102，約 3000 ms 一塊
- NEO `symbol` 解碼係 NEO，`decimals` 係 0
- GAS `symbol` 解碼係 GAS，`decimals` 係 8

成功 GAS 轉帳 `0x4fe043815ef14ede47b49e40cd0dd4981fac489c47badad941feef1659206a5c`：
- 區塊 16191191，2027-01-01 09:46:03 HKT
- sender `NawwrhtPn16KS7vN3WA7GvKo8Zqpr4NNtZ`
- vmstate `HALT`，stack 係 Boolean True
- GAS `Transfer`：由 `NawwrhtPn16KS7vN3WA7GvKo8Zqpr4NNtZ` 去 `NcrhQoW3a5FrB1mUUKAwvWXhPt9cUWU5qr`，金額 241936312585，即 2419.36312585 GAS
- sysfee 184429 + netfee 7371 = 191800，即手續費 0.001918 GAS

另一筆 GAS 轉帳 `0x5104c66496c3f31b53ffc5e09c2e8d8e5b7ea7a04ebbd03fb12ac09e0a436ebc`：
- 區塊 16191172，2027-01-01 09:45:04 HKT
- 由 `NRkkvXHMbBLR96KnKRsDmu4xpWjMSU3hs7` 去 `NiPVQ3Zgh3SfQEDfBAeyjKa64vFFzo6HbH`，1080000000，即 10.8 GAS
- vmstate `HALT`，stack True

領取 GAS 例子 `0x20a855cf888b33a9903a71252fa6e7592a58da5aeb0dd46e64c8dca93499e3d0`：
- 區塊 16191157，2027-01-01 09:44:17 HKT
- sender `NRkkvXHMbBLR96KnKRsDmu4xpWjMSU3hs7`
- 第一條係 NEO `Transfer`：from 同 to 都係 `NRkkvXHMbBLR96KnKRsDmu4xpWjMSU3hs7`，金額 0
- 第二條係 GAS `Transfer`：from 係 `Any`（空），to 係同一個地址，金額 1086920335，即 10.86920335 GAS
- vmstate `HALT`，stack True
- 手續費 sysfee 184428 + netfee 7211 = 0.00191639 GAS

## 掃描時容易錯的地方

- 交易入塊唔等於 NEP-17 轉帳成功。要 `HALT` 而且返回 True，並有對應的 `Transfer` 通知。
- `FAULT` 時即使見到通知，都唔好入帳。
- 資產身份係發出通知的合約 script hash，唔好只靠 symbol。
- 通知裡的地址係 Base64 的 20-byte script hash，要轉成 `N` 開頭地址再同充值地址比。
- 一筆交易可以有多條通知。唯一鍵用 txid 加通知序號，唔好只用 txid。
- NEO 不可分割，decimals 係 0。GAS 係 8 位小數。
- from 為空的 GAS `Transfer` 係領取持有 NEO 期間產生的 GAS，唔係另一個用戶轉入。如果落在交易所地址，鏈上 GAS 餘額仍然會增加，對帳要記，但唔好當成用戶充值。
- 手續費由 system fee 加 network fee 組成，單位係 GAS，唔好從收款金額再扣。
- N3 地址以 `N` 開頭。舊 Legacy 地址以 `A` 開頭，唔好當成同一個可充值地址。

## 面試短答

Neo N3 上 NEO 同 GAS 都係 NEP-17。掃充值唔可以只睇交易有冇入塊，要讀 application log。成功係 `HALT` 加返回 True，再解析 `Transfer` 的 from、to、amount，並用發出通知的合約分辨資產。失敗可以仍然係 `HALT`，但返回 False，而且通常冇 `Transfer`。領取 GAS 都會出現 GAS `Transfer`，來源可以為空，要同用戶轉入分開。

## 常見追問

**問：交易已經在區塊裡，可唔可以直接入帳？**
答：唔可以。要再查 `getapplicationlog`。只有執行成功、返回 True，而且有目標資產的 `Transfer`，先考慮入帳。

**問：vmstate 係 HALT，係咪一定成功？**
答：唔一定。轉帳失敗都可以係 `HALT`，但 stack 係 False，而且通常冇 `Transfer`。

**問：見到 GAS Transfer 入咗交易所地址，係咪用戶充值？**
答：未必。如果 from 為空，多數係領取持有 NEO 產生的 GAS。餘額會增加，但來源唔係用戶轉帳。

**問：同一 txid 有兩條 Transfer，點樣避免漏記或重複？**
答：逐條通知處理，用 txid 加通知序號做唯一鍵，並按合約 hash 分開 NEO、GAS 同其他 NEP-17。

## 小練習

**題目：** 交易 `0x20a855cf…` 已入塊，vmstate 係 `HALT`。裡面有一條金額 0 的 NEO 自轉，同埋一條 from 為空、金額 10.86920335 GAS 的 Transfer，收款係 sender 自己。如果這個地址係交易所熱錢包，可唔可以把 10.86920335 GAS 當成用戶充值？

**參考答案：** 唔可以當成用戶充值。這是轉 0 NEO 給自己來領取 GAS，from 為空。鏈上 GAS 餘額會增加 10.86920335，對帳要記這筆庫存變動，但唔好記成某個用戶的充值。手續費約 0.00191639 GAS 另外計。
