# Nervos CKB：餘額喺 Cell 的 capacity，唔係帳戶餘額；普通 Cell 最少 61 CKB

> 銜接：你熟 Bitcoin 的 UTXO。Nervos CKB 係 PoW，模型叫 Cell，可以當成廣義 UTXO。一筆交易消耗舊 Cell，產生新 Cell。每個 Cell 的 `capacity` 既係鎖住的 CKB 數量，亦係呢個 Cell 可以佔用的鏈上空間。地址係 lock script 的編碼，唔係 Ethereum 帳戶。

來源（2026-12-29 讀取）：
- [Cell](https://docs.nervos.org/docs/tech-explanation/cell)：`capacity` 單位係 shannon，1 CKB = 100,000,000 shannon。
- [Capacity](https://docs.nervos.org/docs/tech-explanation/capacity)：普通 Cell 最少 61 CKBytes；實務建議 62 或以上，方便付手續費。
- [CKB Address](https://docs.nervos.org/docs/ckb-fundamentals/ckb-address)：主網前綴 `ckb`，測試網 `ckt`；地址編碼 lock script 的 `code_hash`、`hash_type`、`args`。同一個帳戶可以有多個地址。
- [Anyone Can Pay](https://docs.nervos.org/docs/ecosystem-scripts/anyone-can-pay)：ACP lock 可以收低過 61 CKB 的轉入。
- [How to integrate CKB into Exchanges](https://talk.nervos.org/t/how-to-integrate-ckb-into-exchanges/5294)（2021）：建議交易所自己跑節點同 indexer；已入塊的交易都係有效交易；預設轉帳同找續最少 61 CKB。文中寫 24 個確認，係 2021 年的整合建議，唔好當成今日固定規則。

## 今日例子

2026-12-29 約 09:56 HKT，`https://mainnet.ckb.dev/rpc` tip 高度 21380524。抽樣相隔 100 塊，平均大約 7.9 秒一塊。

普通轉帳 `0x8682034663d4fb5069c2639f68cf7b4c3b204ca2664043c7fe46cbadf62da783`：

- 塊 21380482，時間 2026-12-29 09:51:58 HKT
- `tx_status.status` 係 `committed`
- 1 個 input，2 個 output
- input 消耗之前交易 `0x48637efa7a5133de6f7d348e264a3a08a82ae05cfac04b4436678f2c3d8d36c0` 的 index 1，capacity 818642.39085398 CKB，lock args `0x3a02fae062092a3b1272f73a1373709dbf86c5fd`
- output 0：62 CKB，lock args `0x9e9ccb2d2d22371248b3599f4799d6656c3497b4`，type 係 null，outputs_data 係 `0x`
- output 1：818580.39082398 CKB，lock args 同 input 一樣，即找續返付款人
- 差額大約 0.00003 CKB，係手續費，唔好入帳
- 兩個 output 的 lock code_hash 都係 `0x9bd7e06f3ecf4be0f2fcd2188b23f1b9fcc88e5d4b65a8637b17723bbda3cce8`，hash_type 係 `type`

用文件的 full address 格式編碼後：

- 62 CKB 收款：`ckb1qzda0cr08m85hc8jlnfp3zer7xulejywt49kt2rr0vthywaa50xwsqv7nn9j6tfzxufy3v6enaren4n9ds6f0dqvkwddv`
- 找續：`ckb1qzda0cr08m85hc8jlnfp3zer7xulejywt49kt2rr0vthywaa50xwsqf6qtawqcsf9ga3yuhh8gfhxuyah7rvtlgzn95vl`

同一個 lock 先對得上地址。只比 args 唔夠，因為 `code_hash` 同 `hash_type` 都係 lock 的一部分。

## 掃描時容易錯的地方

- 冇 `from`／`to` 帳戶欄位。要睇 output Cell 的 lock 係咪交易所充值地址，再睇 capacity。
- input 係被消耗的舊 Cell。唔好把 input 當成新充值。
- 找續 output 如果返交易所自己的地址，唔好再入一次用戶帳。
- `outputs_data` 唔係 memo。呢個例子係 `0x`。
- 塊入面第一筆通常係 cellbase，即礦工獎勵，唔係用戶充值。
- 有 type script 的 Cell 可能係 sUDT 或其他資產。嗰個 capacity 主要係儲存空間，唔好直接當 CKB 充值金額；代幣數量喺 data。
- 普通 secp256k1 lock 的 Cell 最少 61 CKB。ACP lock 可以低過 61。如果交易所地址用 ACP，唔好用 61 做拒收線。
- `committed` 只代表已經入塊。CKB 係 PoW，仍然要等確認深度，並處理 reorg。

## 面試短答

CKB 用 Cell。充值掃描睇新產生、lock 屬於交易所地址的 output，金額係 capacity，單位 shannon，1 CKB = 10^8 shannon。普通 Cell 最少 61 CKB。找續會產生另一個 output，可能返付款人。有 type script 時要先分清楚係咪代幣 Cell。地址由 lock script 編碼，主網係 `ckb1`。

## 常見追問

**問：點解唔可以好似 ETH 咁睇 `to` 同 `value`？**
答：CKB 交易冇呢兩個帳戶欄位。收款條件喺 output 的 lock，金額喺 capacity。

**問：見到 62 CKB 的 output，係咪一定係用戶充值？**
答：唔一定。要 lock 對得上交易所分配俾用戶的地址，交易已入塊並達到確認數，而且唔係找續、cellbase 或帶 type script 的資產 Cell。

**問：用戶轉少過 61 CKB 得唔得？**
答：普通 lock 的新 Cell 最少要 61 CKB。ACP lock 可以收更細金額。要睇充值地址實際用邊種 lock。

**問：outputs_data 可唔可以當作用戶編號？**
答：唔好預設可以。普通轉帳的 data 可以係空。交易所應每位用戶一個地址，或者用自己明確支援的識別方式。

## 小練習

**題目：** 交易 `0x86820346…` 有兩個 output：62 CKB 去一個 lock，818580.39082398 CKB 去另一個 lock，兩個 outputs_data 都係 `0x`。input 原本有 818642.39085398 CKB。如果只有 62 CKB 嗰個 lock 係用戶充值地址，入幾多？

**參考答案：** 入 62 CKB。另一個 output 係找續，lock 同 input 相同，唔好入用戶帳。差額約 0.00003 CKB 係手續費。outputs_data 係空，唔好當成 memo。狀態 `committed` 之後仍要等交易所設定的確認數。
