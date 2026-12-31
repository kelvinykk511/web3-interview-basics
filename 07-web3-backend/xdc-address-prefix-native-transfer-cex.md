# XDC：`xdc` 同 `0x` 係同一個帳戶，RPC 通常回 `0x`

> 銜接：你熟 EVM 地址都係 `0x` 加 40 個 hex。XDC Network 係 go-ethereum 路線，帳戶一樣係 20 bytes，但官方顯示前綴改成 `xdc`，用嚟同其他 EVM 鏈分開。JSON-RPC 仍然回 `0x`。如果充值庫存 `0x`，explorer 或用戶填 `xdc`，字串直接比較會對唔上，可能漏充值，或者提現時話地址格式錯。

來源（2026-12-31 讀取）：
- [XinFin Releases New Address Prefix Starting With XDC](https://medium.com/xdcnetwork/xinfin-releases-new-address-prefix-starting-with-xdc-75750a444f77)（2019-03-25）：地址改為以 XDC 取代 0x。產生方法同以太坊一樣：公鑰 Keccak-256 之後取最後 20 bytes，再加前綴。冇轉 Base58，仍然係 hex。
- [OneKey：XDC Address Format Description](https://help.onekey.so/en/articles/12910432-xdc-address-format-description)（2026-11-19）：OneKey 顯示 `0x`，有啲交易所提現要求 `xdc`。兩種寫法係同一個地址，只係前綴不同。只換前綴，後面 40 個字元不要改。

## 今日例子

2026-12-31 約 09:42 HKT，公開 RPC `https://rpc.xinfin.network`：
- `eth_chainId` = `0x32` = 50
- 交易 `0x31b9fd9a256eec310096ed59c88c7b9511256a2fc4b387f646f74aea8cfac161`
- 區塊 110887106，時間 2026-12-31 09:41:57 HKT
- receipt status `0x1`，gasUsed 21000，logs 0
- from `0x86c334119af88d8daa1dbbd4e982b24c410a0301`
- to `0x84402d6b2af0383d9fa854fb07489f5eb859c112`
- value 4874455750120000000000 wei = 4874.45575012 XDC
- effectiveGasPrice 13887500000 wei，手續費 0.0002916375 XDC
- 收款地址 `eth_getCode` 回 `0x`，係普通帳戶，唔係合約
- 交易 `v` = `0x87` = 135。legacy 交易 chain id = (v - 35) / 2 = 50，同 `eth_chainId` 一致
- RPC 回的地址都係 `0x` 前綴。同一個收款帳戶的顯示寫法係 `xdc84402d6b2af0383d9fa854fb07489f5eb859c112`

## 掃描時容易錯的地方

- 入庫前把前綴正規化。比較時去掉 `0x`、`xdc` 或 `XDC`，只比後面 20 bytes。保留一種內部格式。
- 唔好因為前綴唔同就當兩個用戶地址，亦唔好因此拒絕一筆有效充值。
- 提現校驗要接受交易所對外要求的前綴，但轉成 RPC 時用 `0x`。只換前綴，不要改後面字元。
- EIP-55 大小寫校驗睇的是 hex 本身。換前綴唔等於可以改大小寫。
- 呢筆係原生 XDC 轉帳：value 非零、input 係 `0x`、冇 logs。唔好只掃 ERC-20 Transfer log，否則會漏原生充值。
- chain id 50 要用喺簽名同網絡判斷，唔好同 Ethereum mainnet 的 1 撈亂。
- 成功 receipt 先考慮入帳，再按交易所確認數。

## 面試短答

XDC 地址同以太坊地址係同一種 20-byte 帳戶，分別係顯示前綴。官方用 `xdc` 取代 `0x`，方便認出係 XDC。RPC 通常仍回 `0x`。後端要正規化前綴再匹配充值地址。原生 XDC 轉帳同 ETH 一樣睇交易的 `to` 同 `value`，唔會有 Transfer log。chain id 係 50。

## 常見追問

**問：用戶俾 `xdc8440…`，資料庫係 `0x8440…`，係咪唔同地址？**
答：唔係。後面 40 個 hex 相同，就係同一個 20-byte 帳戶。先正規化再查。

**問：提現頁話 invalid address format，係咪地址本身錯？**
答：未必。有啲錢包顯示 `0x`，有啲交易所要求 `xdc`。只替換前綴，後面不要改。改了後面字元就會轉去另一個帳戶。

**問：點解掃 log 見唔到呢筆 4874.45575012 XDC？**
答：因為係原生幣轉帳，receipt logs 係 0。要睇交易本身的 `to`、`value` 同 receipt status。

**問：點確認呢筆係 XDC 網絡，唔係另一條 EVM？**
答：查節點 `eth_chainId`，今日係 50。呢筆 legacy 交易的 `v` 係 135，按 EIP-155 計返 chain id 都係 50。

## 小練習

**題目：** RPC 顯示交易 `0x31b9fd9a…` 成功轉 4874.45575012 XDC 去 `0x84402d6b2af0383d9fa854fb07489f5eb859c112`，logs 係空。用戶充值地址登記做 `xdc84402d6b2af0383d9fa854fb07489f5eb859c112`。可唔可以因為前綴不同、又冇 Transfer log，就當冇充值？

**參考答案：** 唔可以。`xdc` 同 `0x` 只係前綴，後面相同就係同一個帳戶。原生轉帳冇 logs，要睇 `to`、`value` 同 status `0x1`。確認網絡係 chain id 50，再按確認數入帳。手續費 0.0002916375 XDC 唔係充值金額。
