# Kadena：同一個 k: 帳戶名在 20 條 chain 上，餘額分開；跨 chain 要等目標 chain 的 continuation

> 銜接：CEX 的一個幣種通常只有一本帳。Kadena 的 Chainweb 有 20 條平行 chain。`k:<公鑰>` 帳戶名可以在每條 chain 上都存在，但每條 chain 有自己的狀態和餘額。充值地址如果只記帳戶名、不記 chain id，就會把不同 chain 的入帳混在一起。跨 chain 轉帳也不是一筆交易完成。

來源（2027-01-02 讀取）：
- [Kadena exchange integration](https://github.com/kadena-io/kda-exchange-integration)：20 條 chain 各自獨立狀態；交易所建議只用 k-account；提現要指定 chain。
- 公開節點 `https://api.chainweb-community.org`，network `mainnet01`。
- Kadena LLC 已停止營運，但社群維護的網絡今日仍在出塊。抽樣時 cut 顯示 20 條 chain。

## 今日例子

同一個帳戶 `k:f5cb898c1a34680787a0ec35ae01a45bd0e9526c010362730162c9e93a9e3436`，2027-01-02 早上用 `coin.details` 查 20 條 chain，帳戶都存在，而且 guard 都是同一把公鑰，但餘額不同。例如：
- chain 0：0.0000069 KDA
- chain 1：3.59542662 KDA
- chain 2：6.292003485 KDA
- chain 6：2.6965239 KDA

同 chain 轉帳 `CurTqfdaHFu25Ri207-SzWWNB39OwEpLYeU3z2pLejc`：
- chain 1，高度 7543354，2027-01-02 07:56:50 HKT，success
- `(coin.transfer "k:f5cb898c…" "c:-bH3t3VtuliFjFIxkp5Wzf09fTFcVsM9n-47ztjkKyE" 149.20766459)`
- TRANSFER：由該 k 帳戶去 `c:-bH3t3VtuliFjFIxkp5Wzf09fTFcVsM9n-47ztjkKyE`，149.20766459 KDA
- 另一個 TRANSFER 是手續費 0.00000268 KDA，收款人是礦工帳戶，不是這筆轉帳的收款人

跨 chain，來源成功但錢還在路上：
- chain 6，高度 7543347，2027-01-02 07:52:52 HKT
- request key `7SA5QF4izDwCaeoMhJWDBhzOghxVHthzFMtUEbk8nw4`，success
- `(coin.transfer-crosschain … "1" 7.1907089)`，同一個 k 帳戶由 chain 6 轉去 chain 1
- TRANSFER_XCHAIN 帶目標 chain "1"
- 同時有一筆 TRANSFER，收款人是空字串，金額 7.1907089。這是來源 chain 扣款，不是用戶在目標 chain 收到

跨 chain，目標 chain 完成：
- chain 1，高度 7543350，2027-01-02 07:53:40 HKT
- request key `WmNqSzrIarxAZ-CatPUcmj-EfoqvDZuY-F5tFJMhZ2E`，success
- continuation 的 pactId 等於來源 request key `7SA5QF4izDwCaeoMhJWDBhzOghxVHthzFMtUEbk8nw4`
- TRANSFER：由空字串去該 k 帳戶，7.1907089 KDA
- TRANSFER_XCHAIN_RECD 記錄來源 chain 是 6

失敗的 continuation 仍可能有 TRANSFER：
- 例如 chain 0 高度 7543000，request key `AxjbR0hreqq0N3QGMOL1L2_08zo43cz64GyTgULURxA`，status failure
- 事件裡仍有 TRANSFER，由 `xwallet-xchain-gas` 付出 0.000011 KDA，這是失敗交易仍收取的 gas，不是充值

## 掃描時容易錯的地方

- 帳戶名相同，不代表餘額相同。入帳鍵至少要有 chain id、request key 和事件序號。
- 20 條 chain 都要掃。只掃 chain 0 會漏掉其他 chain 的充值。
- `coin.transfer` 的 TRANSFER 才是同 chain 入帳。同一筆交易裡付給礦工的小額 TRANSFER 是 gas。
- 來源 chain 的 `transfer-crosschain` 成功，只代表來源已扣款。要等目標 chain 出現成功的 continuation，並且有 TRANSFER_XCHAIN_RECD，才算目標 chain 收到。
- 來源 chain 那筆收款人為空的 TRANSFER，不要當成某個用戶地址收到幣。
- 目標 chain 的 continuation 是另一個 request key。用 pactId 對回來源 request key。
- 失敗交易仍可能留下 gas 的 TRANSFER。先看 status 是 success。
- `k:` 帳戶由公鑰保留，同一名字在各 chain 由同一把 key 控制。非 k 的舊帳戶名，可能在不同 chain 由不同 key 控制。交易所整合文件建議充值只用 k-account。
- 提現要指定目標 chain。用戶在 chain 1 收款，不代表 chain 6 的餘額可以直接付出。

## 面試短答

Kadena 有 20 條 chain，同一個 `k:` 帳戶名可以在每條 chain 上存在，但餘額分開。充值掃描要帶 chain id，並逐條 chain 看成功交易的 coin TRANSFER。跨 chain 轉帳分兩步：來源 chain 的 transfer-crosschain 成功只是扣款；目標 chain 的 continuation 成功並出現 TRANSFER_XCHAIN_RECD，收款帳戶才真正收到。失敗交易裡的 gas TRANSFER 不要入帳。

## 常見追問

**問：用戶給了一個 k: 地址，沒有寫 chain，可以入帳嗎？**
答：不能只靠帳戶名。要看這筆交易在哪條 chain。同一個 k: 帳戶在 20 條 chain 上的餘額可以不同。

**問：來源 chain 的跨 chain 交易已經 success，可唔可以入帳？**
答：如果交易所地址是目標 chain 的收款人，不可以只看來源。來源成功只表示扣款。要等目標 chain 的 continuation 成功。

**問：點樣把兩邊交易對上？**
答：目標 chain continuation 的 pactId，等於來源交易的 request key。今日例子來源是 `7SA5QF4i…`，目標 continuation 是 `WmNqSzrI…`，pactId 就是來源那個 key。

**問：失敗交易有 TRANSFER，係咪都有人收到？**
答：不一定是充值。失敗的 continuation 仍可能支付 gas，事件裡會有小額 TRANSFER。先確認 status 是 success，再判斷事件是不是真正的收款。

## 小練習

**題目：** chain 6 上 request key `7SA5QF4izDwCaeoMhJWDBhzOghxVHthzFMtUEbk8nw4` 已 success，內容是把 7.1907089 KDA 從 `k:f5cb898c…` 跨 chain 轉去 chain 1 的同一個帳戶。如果這個 k 帳戶在 chain 1 是用戶充值地址，這時可唔可以入 7.1907089 KDA？

**參考答案：** 只看到來源 chain 6 成功，還不可以入帳。要再看到 chain 1 上對應的 continuation 成功。今日這筆在 chain 1 高度 7543350，continuation request key `WmNqSzrIarxAZ-CatPUcmj-EfoqvDZuY-F5tFJMhZ2E`，pactId 等於來源 request key，並有 TRANSFER_XCHAIN_RECD，由空字串轉入該帳戶 7.1907089 KDA。這時才按確認規則入 chain 1 的這筆充值。
