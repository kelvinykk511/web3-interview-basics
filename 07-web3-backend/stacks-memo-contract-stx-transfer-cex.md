# Stacks：STX 充值可以靠 memo 認用戶；合約呼叫轉出的 STX 唔係 token_transfer，亦冇 memo

> 銜接：你見過 XRP destination tag、Cosmos／Stellar memo：交易所用一個共享地址，再用附加欄位認用戶。Stacks 的 STX 都有 memo。主網地址常見 `SP`，合約或多簽常見 `SM`。普通 STX 轉帳係 `token_transfer`，memo 喺呢筆交易入面。合約呼叫亦可以轉 STX，但呢啲移動喺 event，唔係 `token_transfer`，亦冇同樣的 memo 欄位。

來源（2026-12-27 讀取）：[Accounts & Addresses](https://docs.stacks.co/learn-stacks.js/accounts-and-addresses)、[Nakamoto in 10 Minutes](https://docs.stacks.co/reference/nakamoto-upgrade/nakamoto-in-10-minutes)、[Kraken：Memo for Stacks (STX) deposits](https://support.kraken.com/articles/10902306995860-memo-for-stacks-stx-deposits)（頁面寫 last updated December 11, 2026）。鏈上數據用 `https://api.mainnet.hiro.so`。

## 基本參數

- STX 以 microSTX 記帳，**6** 位小數。1 STX = 1,000,000 microSTX。
- 主網標準地址以 `SP` 開頭。主網多簽地址以 `SM` 開頭。測試網標準地址以 `ST` 開頭，測試網多簽以 `SN` 開頭。合約地址都可以係 `SM`，唔好見到 `SM` 就當無效。
- 今日約 09:5x HKT，`/v2/info`：stacks tip **9833793**，burn block height **981775**，tenure height **266382**，node `stacks-node 4.1.0`。
- Nakamoto 之後，官方寫 Stacks 塊大約每 **5 秒**一個。Bitcoin 塊開啟一個 tenure，同一個 miner 喺 tenure 入面可以出多個 Stacks 塊。官方亦寫，交易確認之後，逆轉難度至少同逆轉一筆 Bitcoin 交易一樣。
- 今日抽樣高度 9833780 到 9833800，時間差 166 秒，20 個間隔平均約 **8.3 秒**。出塊唔係固定 5 秒，掃描唔好用塊數直接當秒數。
- stacks tip height 同 burn block height 唔同。唔好用 Bitcoin 高度當 Stacks 高度。

## memo 喺 token_transfer

普通 STX 轉帳的 `tx_type` 係 `token_transfer`。memo 係 34 bytes，後面用 0 填滿。API 返回 hex，要去掉尾部 0 再解碼。

今日例子 `0xa179e46c199c4ad13eb488d740d902f34afb8fd35edb7d07022e6dd77db50d80`：

- success，block 9833790
- sender `SP2HNB72R28B9DDH7CSY93EN176XK3VX1ASQPHN0Y`
- recipient `SP1C3KMXENTGR517DFWRC3X4AKN4ESS5YJDEY4E97`
- amount `10000` microSTX，即 **0.01 STX**
- memo hex `0x32633830653838336632...`，解碼係 `2c80e883f2`

Kraken 支援頁寫：所有 Kraken 帳戶共用一個 STX 充值地址 `SP111MNWTSXGTD0ESMV59WX4KHQA93RTV9F82EK0K`，memo 係 9 或 10 位數字，必須附上。漏 memo 會延遲入帳，某些情況資金可能無法取回。頁面亦寫唔支援 pay-to-anyone Coinbase transactions。

今日呢個共享地址的公開交易：

- `0x1236a3314ed2d0808eaabd75634d5e78b6ada30ad91d46fe2442233e9c8706a4`：轉入該地址，amount `3886315494` microSTX，即 **3886.315494 STX**，memo `1135527386`
- `0x2ba45b67041c50f9c7ac57040669ca02b0f3a2521f2da9fe1eb9e236a898a5e1`：轉入該地址，amount `100` microSTX，即 **0.0001 STX**，memo 空白

地址收到幣，唔等於可以自動入某個用戶。冇 memo 就要入人工處理，唔好估一個用戶。

## 合約呼叫轉出的 STX

合約呼叫的 `tx_type` 係 `contract_call`。交易本身冇 `token_transfer` 物件。STX 移動出現喺 `stx_asset` event，類型係 `transfer`。

今日例子 `0x14e2037a9075527df1d039187ef36d82f6121488330f0723c52611d34fabcab6`：

- success，block 9833796
- function `create-retroactive-gig`
- contract `SP2GW18TVQR75W1VT53HYGBRGKFRV5BFYNAF5SS5J.ZADAO-V2-Retro-Gigs`
- sender `SP27MSX997WGGPXJABEQ4YVDWKDM4VAD6RAACV6JN`
- event：sender 轉 **3000000000** microSTX，即 **3000 STX**，去 `SP3KF338F5A6KNCVBFANM08AKNVNV4ZZKT12HEBXH`
- 另一個 event：同一個 sender 轉 **90000000** microSTX，即 **90 STX**，去 `SP2GW18TVQR75W1VT53HYGBRGKFRV5BFYNAF5SS5J`

如果只掃 `token_transfer`，呢 3000 STX 會漏。合約轉帳亦冇普通轉帳嗰個 memo，所以就算收款地址係共享充值地址，都未必有 memo 可以認用戶。

SIP-010 代幣亦唔係 STX `token_transfer`。佢哋出現喺 `fungible_token_asset` event。今日例子 `0xa3bb191374737cf75ea828c03fec87bcc13c0f3a9ce73e6f4dd55ef824341ec6` 的 `process-rewards` 轉出 sBTC，asset id 係 `SM3VDXK3WZZSA84XXFKAFAF15NNZX32CTSG82JFQ4.sbtc-token::sbtc-token`。代幣要用合約加 asset 名識別，唔好只睇收款地址。

合約呼叫可以失敗。今日列表見到 `abort_by_response`。失敗交易唔好入帳。

## CEX 做法

1. 如果用共享地址，入帳鍵係地址加 memo。memo 要由 hex 去掉尾部 0 之後再讀。
2. 冇 memo、memo 錯、或者合約轉入而冇 memo，進入人工，唔好自動歸戶。
3. STX 掃描要包括 `token_transfer`，同埋成功合約呼叫的 `stx_asset` transfer event。
4. SIP-010 用 `fungible_token_asset`，並核對 asset id。
5. `SP` 同 `SM` 都可以係主網地址。出金地址校驗唔好只接受 `SP`。
6. 確認時分開 Stacks 高度同 Bitcoin burn 高度。快塊只代表較快入塊，唔好把幾秒確認當成 Bitcoin 最終性。
7. 出金去其他要求 memo 的交易所時，要帶正確 memo。

## 面試短答

Stacks 主網標準地址係 `SP`，多簽或合約可以係 `SM`。STX 係 6 位小數。交易所可以用一個共享地址，再用 memo 認用戶。memo 喺 `token_transfer`。合約呼叫亦可以轉 STX，但要睇 `stx_asset` event，而且冇同樣的 memo。Nakamoto 之後 Stacks 塊大約每 5 秒，但最終性仍然綁 Bitcoin，唔好把快速入塊當成已經不可逆。

## 常見追問

**問：共享地址收到 STX，但 memo 係空，可唔可以直接入帳？**  
答：唔可以自動歸戶。Kraken 呢類模型用 memo 認用戶。今日共享地址確實有 memo 空白的轉入。要人工處理。

**問：只掃 token_transfer 夠唔夠？**  
答：唔夠。合約呼叫可以轉 STX，例如 `0x14e2037a…` 轉出 3000 STX，呢筆唔係 token_transfer。要讀成功交易的 `stx_asset` event。

**問：Stacks 幾秒一個塊，係咪即係可以好快當最終？**  
答：唔係。官方寫 Nakamoto 大約 5 秒一個塊，但確認之後的逆轉難度係按 Bitcoin 最終性嚟講。今日抽樣平均約 8.3 秒，亦唔係固定 5 秒。大額仍要按 Bitcoin 錨定去定確認政策。

## 小練習

**練習 1：** 共享地址收到 3886.315494 STX，memo 係 `1135527386`。另一筆收到 0.0001 STX，memo 空白。點處理？  
**參考答案：** 第一筆用 memo 對用戶，確認交易成功先入帳。第二筆冇 memo，唔好估用戶，轉人工。

**練習 2：** 合約呼叫 `create-retroactive-gig` 成功，event 顯示轉出 3000 STX。掃描器只睇 token_transfer。會唔會漏？  
**參考答案：** 會漏。要掃 `stx_asset` 的 transfer event。呢類轉帳冇普通 memo，如果去到共享地址，唔好自動歸戶。

**練習 3：** 用戶地址係 `SM...`，校驗只接受 `SP`。得唔得？  
**參考答案：** 唔得。主網多簽地址以 `SM` 開頭，合約地址亦可以係 `SM`。要按主網版本檢查，唔好只認 `SP`。
