# Injective：`inj1` 同 `0x` 係同一個帳戶；原生 bank 轉帳用 EVM RPC 查唔到；EVM hash 同 Cosmos hash 唔同

> 銜接：你熟 EVM 掃描，通常用 `eth_getTransactionByHash`、receipt 同 ERC-20 `Transfer` log。亦見過 Cosmos 鏈用 memo 認共享充值地址。Injective 係同一條鏈，但有兩個入口：原生 Cosmos（chain id `injective-1`，地址 `inj1...`）同 EVM JSON-RPC（chain id `1776`，地址 `0x...`）。兩個地址可以互換，餘額唔係兩份。原生 bank 轉帳唔會出現喺 EVM 的交易查詢。EVM 交易自己有一個 Ethereum hash，外面再包一層 Cosmos 交易，兩個 hash 唔同。

來源（2026-12-27 讀取）：[EVM Network Information](https://docs.injective.network/developers-evm/network-information)、[Convert addresses](https://docs.injective.network/developers/convert-addresses)、[MultiVM Token Standard](https://docs.injective.network/developers-evm/multivm-token-standard)。鏈上數據用 `https://sentry.lcd.injective.network` 同 `https://sentry.evm-rpc.injective.network/`。

## 基本參數

- 原生 chain id 係 `injective-1`。EVM chain id 係 **1776**（`eth_chainId` 返回 `0x6f0`）。官方寫兩者唔同，但係同一條網絡。
- 今日約 09:49 HKT，原生高度 **197776637**，時間 `2026-12-27T01:49:55Z`。高度 197776537 的時間係 `01:48:55Z`。100 塊相差約 59.8 秒，平均每塊約 **0.6 秒**。
- 同一時間附近，`eth_blockNumber` 係 `0xbc9d500`，即 **197776640**，同原生高度同一個數量級，唔好當成另一條鏈的獨立高度。
- INJ 的 bank denom 係 `inj`，**18** 位小數。
- `inj1` 係同一組 20 bytes 的 bech32。今日例子：`inj10fsvjv2qvwazklmklx3x9rhvtnmnhpw927l7am` 解碼後係 `0x7a60c9314063ba2b7f76f9a2628eec5cf73b85c5`，同該帳戶 EVM 交易的 `from` 一致。
- 官方：Injective 地址同 Ethereum 地址相容，可以用 `getInjectiveAddress`／`getEthereumAddress` 互換。但 `cosmos1` 地址唔可以只改前綴變成 `inj1`，因為 derivation path 唔同，要用 public key。
- Cosmos 交易成功係 `code = 0`。EVM receipt 成功係 `status = 0x1`。兩個成功碼唔好共用。

## 原生 bank 轉帳：EVM RPC 查唔到

普通 INJ 轉帳可以係 `/cosmos.bank.v1beta1.MsgSend`。呢類交易冇 Ethereum hash。

今日例子 `DA11E9AFF6C35768BE096E167B8417B619A2DE05BF8AF886C1C9040916F37B63`：

- height 197776270，`code` 0
- from `inj1e0eftpa2q7y7n5fnyg52y0p8u8nefve2pzfly5`
- to `inj1vmqxkjmruu2q06qlfg7sjqe8chhsejy7mh6j6n`
- amount `32489848166000000000inj`，即 **32.489848166 INJ**
- memo `10251910`
- 用 `0x` 加呢個 hash 去 `eth_getTransactionByHash` 同 `eth_getTransactionReceipt`，結果都係 `null`

如果掃描器只行 EVM RPC，呢類原生充值會漏。memo 喺 Cosmos 交易 body，唔喺 EVM 交易入面。

另一筆 `BAF284451ACD0022A79D829C754337DC601C2502793CCE5E07EA49D72396AB42` 都係 MsgSend，memo 係空，同樣用 EVM hash 查詢返回 `null`。

一筆 Cosmos 交易可以有多個 message。例子 `0F9D03967182C86F528669EF80A0EBEA80089A563CEEB32EDB281A88680BB9C2` 同時有 MsgSend 同 `MsgExecuteContract`。MsgSend 轉 `10000` 個 `erc20:0xa00C59fF5a080D2b954d0c75e46E22a0c371235a`。後面合約執行又產生多次 bank transfer，包括轉返發送者。要逐個 transfer event 睇，唔好只睇第一個 message。

## EVM 交易：兩個 hash

EVM 交易喺 Cosmos 側係 `/injective.evm.v1.MsgEthereumTx`。event `ethereum_tx` 同時有：

- `ethereumTxHash`：EVM RPC 用的 hash
- `txHash`：Cosmos 交易 hash

今日例子：

- EVM hash `0x76f2dc933fc638a5a22b37a315032317b4d0cf046e100a1c432c87a8737e4e91`
- Cosmos hash `9FFAA2B2053D44154DDE37F3E8C544591E7EFC3919E313CFC6FF43070EEBE198`
- from `0x7a60c9314063ba2b7f76f9a2628eec5cf73b85c5`，to `0x0876fe93935eff7f37bf425dc326da8c06e065da`
- value `3000000000000000`，即 **0.003 INJ**
- receipt status `0x1`
- Cosmos `code` 0，height 197776974

用 Cosmos hash 去 EVM RPC 查，或者用 EVM hash 去 Cosmos LCD 的 `/cosmos/tx/v1beta1/txs/{hash}` 查，都會對唔上。要用 `ethereum_tx.ethereumTxHash` 對返。

原生 INJ 轉帳唔會因為 value 大於 0 就自動出一條 ERC-20 `Transfer` log。上面呢筆 value 0.003 INJ 的 receipt 有 1 條 log，但唔係標準 `Transfer`。INJ 入帳要睇交易 value，或者 Cosmos 側的 bank transfer event。

## MTS：一個餘額，兩個視角

官方 MultiVM Token Standard：bank module 係餘額同總供應的來源。MTS ERC-20 合約自己唔存餘額，而係經 Bank precompile `0x0000000000000000000000000000000000000064` 讀寫 bank。所以原生 bank send 同 EVM 上的 ERC-20 `transfer` 郁的係同一個餘額，唔使橋，亦唔係 wrapped 表示。

自己喺合約 storage 記餘額的普通 ERC-20 唔屬於 MTS，bank module 睇唔到。

EVM 直接部署的 MTS token，bank denom 係 `erc20:` 加 checksum 合約地址。TokenFactory、Peggy、IBC 就分別係 `factory/...`、`peggy0x...`、`ibc/...`。`all_token_pairs` 只列明確登記的配對，唔包括直接喺 EVM 部署的 token。

今日例子，EVM hash `0xe8b120da03f19909a610a269b30dbda7febaf414ffc3ebe1e74b20b71580e691`：

- value 0，receipt status `0x1`
- `Transfer` log 由 `0x3edb0925ea916cb5b97001b68a5e800efef2006e` 發出
- from `0x7c827530ede8fa5d0c38501ce1babe2b48cfbd69`，to `0xb776a8982f816b9203ebf3d00a51b7ac772fb6aa`
- 金額 `1000000000`

對應 Cosmos hash `F2B8871B17313A1F05257761B88D762B9123420B0F6D5146994DE7FC5457800B`，`code` 0。bank transfer：

- sender `inj10jp82v8dara96rpc2qwwrw479dyvl0tfpm9p5v`，解碼即 `0x7c827530ede8fa5d0c38501ce1babe2b48cfbd69`
- recipient `inj1kam23xp0s94eyqlt70gq55dh43mjld42d00f52`，解碼即 `0xb776a8982f816b9203ebf3d00a51b7ac772fb6aa`
- amount `1000000000factory/inj19w9el92e4xtrx9dg8fzqpk5xsf6tufkqwum47n/AST`

同一筆資產移動，EVM log 同 bank event 各出現一次。兩邊都掃的話，要用兩個 hash 的對應關係去重，唔好入帳兩次。

## CEX 做法

1. 地址先正規化：`inj1` 同 `0x` 轉成同一組 20 bytes。唔好當成兩個用戶地址，亦唔好由 `cosmos1` 直接改前綴。
2. 充值掃描要同時睇原生 Cosmos 交易同 EVM 交易。只行 `eth_*` 會漏 MsgSend。
3. 交易編號要分開存 Ethereum hash 同 Cosmos hash，並保存對應關係。
4. 成功碼分開：Cosmos `code = 0`，EVM `status = 0x1`。
5. 如果充值靠 memo 認用戶，memo 只喺 Cosmos 交易 body。EVM 交易冇呢個欄位。共享地址加 memo 的模型，要確認入金路徑，或者改為每個用戶一個地址。
6. MTS token 唔好把 bank event 同 ERC-20 log 當成兩筆充值。非 MTS ERC-20 就唔會出現喺 bank。
7. 出金如果對方交易所要求 memo，要用可以寫 memo 的原生交易，並核對 memo。

## 面試短答

Injective 原生 chain id 係 injective-1，EVM chain id 係 1776，係同一條網絡。`inj1` 同 `0x` 係同一個帳戶的兩種寫法。原生 bank 轉帳唔會出現喺 `eth_getTransactionByHash`。EVM 交易有 Ethereum hash，外面的 Cosmos 交易另有一個 hash，兩者唔同。MTS token 的餘額喺 bank module，ERC-20 只係視角，所以同一筆轉帳可以同時出現喺 bank event 同 Transfer log。Cosmos 成功碼係 0，EVM 成功係 status 1。

## 常見追問

**問：用戶用 MetaMask 轉 INJ 去交易所，同用 Keplr 轉，掃描方法一樣嗎？**  
答：唔一樣。MetaMask 走 EVM 交易，可以用 EVM hash 同 value 睇。Keplr 可以走原生 MsgSend，EVM RPC 用同一個 Cosmos hash 查會係 null。兩邊都要掃。

**問：`inj1` 同 `0x` 可以當兩個網絡嗎？**  
答：唔可以。官方寫地址相容，可以互換。今日例子解碼後同 EVM `from` 一致。餘額喺同一個帳戶。`cosmos1` 就唔可以只改前綴。

**問：見到 ERC-20 Transfer，再見到 bank transfer，係咪兩筆充值？**  
答：如果係 MTS，bank 係唯一餘額，ERC-20 係視角。今日例子兩邊金額都係 1000000000，地址解碼後相同。要按 hash 對應去重。如果係自己存 storage 的普通 ERC-20，就唔屬於 MTS。

## 小練習

**練習 1：** 掃描器只用 EVM RPC，用戶用原生 MsgSend 轉 32.489848166 INJ，memo 係 `10251910`。會唔會見到？  
**參考答案：** 唔會。例子 `DA11E9AF…` 用 EVM RPC 查係 null。要掃 Cosmos 交易，並讀 memo。

**練習 2：** 客服攞住 EVM hash `0x76f2dc93…`，後台只存咗 Cosmos hash `9FFAA2B2…`。點對？  
**參考答案：** 兩個都係同一筆 EVM 交易的不同編號。用 `ethereum_tx` event 的 `ethereumTxHash` 同 `txHash` 對應，唔好要求兩個字串相同。

**練習 3：** 同一筆 MTS 轉帳，EVM log 同 bank event 都見到 1000000000。入帳一次定兩次？  
**參考答案：** 一次。MTS 係同一個 bank 餘額。用 Ethereum hash 同 Cosmos hash 的對應去重。
