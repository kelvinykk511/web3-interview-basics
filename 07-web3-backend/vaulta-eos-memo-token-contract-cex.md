# Vaulta（原 EOS）：帳戶名 + memo；core.vaulta 的 A 同 eosio.token 的 EOS 唔好撈亂

> 銜接：你熟 XRPL destination tag、Cosmos memo。Vaulta 都係交易所用一個共用帳戶收款，再用 memo 分用戶。分別係：地址係可讀帳戶名，例如 `bybitdeposit`；同一條鏈上，舊 EOS 同新 A 係兩個 token contract。

來源（2026-12-30 讀取）：
- [Vaulta FAQ](https://vaulta.gitbook.io/vaulta-guides/user-guides/support/faqs/vaulta)：$A 取代 $EOS 做原生代幣。唔係新鏈，仍然係原本 EOS 主網，狀態歷史保留。
- [Upgrading to Vaulta from EOS](https://docs.eosnetwork.com/docs/latest/advanced-topics/upgrading-to-vaulta)：系統合約同 token 合約係 `core.vaulta`，符號 A，precision 4，同 EOS 1:1。舊系統合約係 `eosio`。

## 今日例子

2026-12-30 約 09:50 HKT，`https://eos.greymass.com`：

- chain id `aca376f206b8fc25a6ed44dbdc66547c36c6c33e3a119ffbeaef943642f0e906`
- head 538557159，last irreversible block 538557157
- head 時間 2026-12-30 01:49:51 UTC，即 09:49:51 HKT
- 當時 LIB 只落後 head 2 塊

充值例子 `7e992d0a134085d3aa9da0878a93d795e0aff9fcb50858b8be34eead8e0430e5`：

- 塊 538454020，時間 2026-12-29 11:30:21.500 UTC，即 19:30:21 HKT
- `irreversible` 係 true
- action：`core.vaulta` `transfer`
- from `bitgeteosdep`，to `bybitdeposit`
- quantity `14441.8816 A`
- memo `14251786`
- 同一筆 action 有 3 條 trace，receiver 分別係 `core.vaulta`、`bitgeteosdep`、`bybitdeposit`

同一個 `bybitdeposit` 當時餘額：

- `core.vaulta`：331313.5625 A
- `eosio.token`：1220.1211 EOS

兩個合約的 supply 都顯示 2100000000。A 的 issuer 係 `core.vaulta`，EOS 的 issuer 係 `eosio`。

出帳例子 `b1a2eda9501470731e27e6831eb0120cbcc729be8e2ed9be3b5b9cc3aa98224a`：塊 538557229，2026-12-30 09:50:26 HKT，`bybitdeposit` 轉 438461.1000 A 去 `eosdididada3`，memo 係空。呢筆係由充值帳戶轉出，唔係用戶充值。

## 掃描時容易錯的地方

- 收款地址係帳戶名，唔係 `0x`。
- 用戶識別靠 memo。memo 空、或者 memo 對唔到用戶，唔好自動入帳。
- 只認 `to` 係交易所充值帳戶的 transfer。`from` 係充值帳戶的，係出帳或內部調撥。
- 一筆 transfer 會通知 token 合約、付款人、收款人，所以 history 可以見到 3 條 trace。用交易 id 加 action 序號去重，唔好入三次。
- 一筆交易可以有多個 action。今日見到一筆 `eosio.token` 交易有 30 個 transfer action。要逐個 action 睇，唔好只睇第一個。
- 原生上架如果係 A，就要認 `core.vaulta` 的 `A`。`eosio.token` 的 `EOS` 係舊代幣，唔好當 A 入帳。
- `executed` 只代表已執行。入帳應等 irreversible。今日抽樣 LIB 只落後 head 2 塊，但呢個差距會變，唔好寫死。
- 數量字串已經帶精度，例如 `14441.8816 A`，precision 係 4。

## 面試短答

Vaulta 即以前的 EOS 主網。交易所通常用一個帳戶名收款，再用 memo 對用戶。掃描要睇 transfer action 的 `to`、quantity、memo，同埋 token contract。而家原生代幣係 `core.vaulta` 的 A，precision 4；舊 EOS 仍然喺 `eosio.token`。同一 action 會出現多條 trace，要去重。入帳等 last irreversible block，唔好只因為交易 executed。

## 常見追問

**問：Vaulta 係咪另一條新鏈？**
答：唔係。官方說明係同一條 EOS 主網改名，狀態歷史保留。原生代幣由 EOS 換成 A。

**問：用戶轉咗 EOS 去充值帳戶，可唔可以直接當 A 入帳？**
答：唔好自動當。要睇 contract 同 symbol。`eosio.token` 的 EOS 同 `core.vaulta` 的 A 係兩個資產。除非產品明確支援舊 EOS 並做兌換，否則應分開處理。

**問：點解一筆充值會見到三次？**
答：transfer 會通知合約、from、to。三條 trace 係同一個 action，唔係三筆充值。

**問：memo 可唔可以當普通備註忽略？**
答：喺共用充值帳戶模型入面，memo 就係用戶識別。冇 memo 或者 memo 錯，唔好估係邊個用戶。

## 小練習

**題目：** 交易 `7e992d0a…` 的 transfer 係 `bitgeteosdep` 轉 `14441.8816 A` 去 `bybitdeposit`，memo `14251786`，history 有 3 條 trace。如果 `bybitdeposit` 係交易所充值帳戶，應入幾多次、幾多、入邊個資產？

**參考答案：** 只入一次，14441.8816 A，按 memo `14251786` 對用戶。3 條 trace 係同一個 action 的通知。要確認 contract 係 `core.vaulta`，而且交易已 irreversible。如果同一帳戶收到 `eosio.token` 的 EOS，唔好當成呢筆 A。
