# Monero：公開鏈睇唔到收款人同金額，充值要靠 view key

> 銜接：你熟 XRPL destination tag、Stellar memo。嗰啲鏈雖然用共用地址，但 explorer 仍然睇到邊個地址收咗幾多。Monero 唔同：鏈係 opaque，公開資料冇收款地址，轉帳金額亦係 0。交易所要自己用錢包同 private view key 先知道邊筆入帳屬於邊個用戶。

來源（2026-12-30 讀取）：
- [View Key](https://www.getmonero.org/resources/moneropedia/viewkey.html)：private view key 可以睇到該地址所有入帳；官方頁仍寫，截至 2017 年 6 月，出帳唔能夠可靠咁睇到，所以只靠 view key 顯示的餘額唔好直接信。
- [Subaddress](https://docs.getmonero.org/public-address/subaddress/)：預設用 subaddress 收款。每個預期付款用一個獨立 subaddress，就可以知道筆錢係為咩而付。
- [Integrated Address](https://docs.getmonero.org/public-address/integrated-address/)：integrated address 內嵌 8-byte payment ID，適合交易所自動對帳。交易入面的 payment ID 會加密，只有收款人解得到。主網 integrated address 以 4 開頭，長 106 字元。文件話 subaddress 一般較好。
- 確認數：Monero 目標約 2 分鐘一塊。錢包通常要 10 個確認先解鎖普通入帳；礦工 coinbase 要 60 塊。交易所自己定入帳確認數，唔好把 10 當成所有交易所的固定規則。

## 今日例子

2026-12-30 約 09:55 HKT，公開 explorer `xmrchain.net` 高度 3838975，`current_hf_version` 16，目標出塊 120 秒。

交易 `ae725e5b5c88e040fb79cdb589c0a3e7975c24d9f699e58160faa28f072bc9c7`：

- 塊 3838970，時間 2026-12-30 01:48:15 UTC，即 09:48:15 HKT
- 唔係 coinbase
- `mixin` 16
- 1 個 input，金額顯示 0
- 2 個 output，金額都顯示 0
- `payment_id` 係空，`payment_id8` 係 `2585863c4f16cfae`
- 手續費 6132000000 atomic units。1 XMR = 1,000,000,000,000 atomic units，所以手續費係 0.000006132 XMR
- 冇收款地址欄位

`payment_id8` 出現，只代表交易帶咗加密短 payment ID，常見於 subaddress 或 integrated address。公開 explorer 解唔到佢屬於邊個用戶。

## 掃描時容易錯的地方

- 唔好用公開 explorer 的 `to`、`value` 做充值掃描。呢筆交易根本冇收款地址，金額係 0。
- 入帳偵測要靠交易所自己的 Monero wallet，並持有 private view key。view key 睇到入帳，但唔使交出 spend key。
- 只靠 view key 唔能夠可靠知道 output 之後有冇被花走。對帳出金同熱錢包餘額，唔好只信 view-only balance。
- 每位用戶派一個 subaddress，比全所共用一個地址再靠 payment ID 清楚。主網標準地址以 4 開頭，subaddress 以 8 開頭，都係 95 字元。integrated address 都係 4 開頭，但長 106 字元。
- 舊式 64 字元 payment ID 曾經放喺 extra，而且冇加密。而家唔好再要求用戶手動填嗰種 payment ID。
- 錢包見到入帳，同筆錢可以花，係兩件事。普通收款通常鎖 10 塊；coinbase 鎖 60 塊。交易所入帳確認數另外設定。
- FCMP++ 仍未上主網。2026-12-29 的社群整理寫開發者仍朝 2027 硬分叉推進，未有確定日期。今日掃描模型唔使因為 FCMP++ 改。

## 面試短答

Monero 公開鏈隱藏收款人同金額，所以 CEX 唔可以好似 ETH 咁掃 `to` 同 `value`。要用自己的 wallet 加 private view key 先認到入帳。用戶識別通常用每人一個 subaddress，或者 integrated address 入面的加密 payment ID。見到入帳之後，仍要等確認，而且普通 output 有解鎖期。view-only 餘額唔好直接當可花餘額。

## 常見追問

**問：explorer 見到交易 hash，係咪已經知道邊個用戶充值？**
答：唔係。hash 只證明有一筆交易入咗塊。收款地址同金額唔公開。要用 view key 掃描先對得上自己的 subaddress。

**問：view key 可唔可以拎嚟出金？**
答：唔可以。view key 用嚟睇入帳，唔係 spend key。出金要簽名權限，而且 view-only 餘額唔可靠反映已花走的 output。

**問：subaddress 同 integrated address 點揀？**
答：兩者都可以分辨付款屬於邊個用戶。官方文件建議預設用 subaddress。integrated address 內嵌加密 payment ID，主網長 106 字元、以 4 開頭。

**問：10 個確認係咪交易所一定要等的數？**
答：唔係。10 塊係錢包普通入帳的解鎖窗口，大約 20 分鐘。交易所可以要求更多確認。coinbase 要 60 塊先解鎖。

## 小練習

**題目：** 交易 `ae725e5b…` 有 2 個 output，金額都係 0，`payment_id8` 係 `2585863c4f16cfae`，手續費 6132000000。可唔可以直接把呢筆當某個用戶的 XMR 充值入帳？

**參考答案：** 唔可以。公開資料冇收款地址，output 金額係 0，`payment_id8` 係加密值，對唔到用戶。要交易所 wallet 用 view key 認出係咪轉入自己派俾用戶的 subaddress，再按確認數入帳。手續費 0.000006132 XMR 唔係充值金額。
