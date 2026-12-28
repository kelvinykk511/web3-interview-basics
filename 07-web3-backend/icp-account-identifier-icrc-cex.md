# Internet Computer：ICP 帳戶識別係 64 位 hex，同 principal 唔係同一個寫法

> 銜接：你熟悉 EVM 地址係 `0x` 加 40 個 hex。ICP 原生帳本唔係咁。交易所常見的 ICP 地址係 **AccountIdentifier**：32 bytes，顯示成 **64** 個 hex 字元。佢係由 principal 加一個 32-byte subaccount 計出嚟的單向 hash。同一個 principal 可以有好多 subaccount，所以可以有好多個 account identifier。另一套 ICRC-1 帳戶就直接用 principal，非預設 subaccount 會寫成 `principal-checksum.subaccount`。

來源（2026-12-28 讀取）：[Ledgers](https://docs.internetcomputer.org/concepts/ledgers/)、[Ledger canister accounts](https://internetcomputer.org/docs/current/references/ledger)、[ICRC-1 textual encoding](https://github.com/dfinity/ICRC-1/blob/main/standards/ICRC-1/TextualEncoding.md)、[ICP CLI：Many exchanges use account identifier format](https://cli.internetcomputer.org/1.1/guides/managing-identities/)。鏈上數據用 Rosetta `https://rosetta-api.internetcomputer.org`。

## 兩種帳戶寫法

ICP ledger 管理原生 ICP。AccountIdentifier 的算法係：

```
h = SHA224("\x0Aaccount-id" || principal || subaccount)
account_identifier = CRC32(h) || h
```

前面 4 bytes 係 SHA224 結果的 CRC32，後面 28 bytes 係 SHA224，合共 32 bytes，即 64 個 hex。呢個係單向 hash，唔能夠由 account identifier 反推 principal。

全 0 的 subaccount 係該 principal 的預設帳戶。subaccount 改一個 byte，account identifier 就唔同。

ICRC-1 帳戶係 `(principal, subaccount)`。預設 subaccount 的文字寫法就係 principal 本身，例如匿名 principal `2vxsx-fae`。非預設 subaccount 的格式係：

```
<principal>-<checksum>.<subaccount hex，去掉前面的 0>
```

ckBTC、ckETH 等同大多數 ICRC 資產有自己的 ledger canister，唔好同 ICP ledger 混成一個地址簿。ICP CLI 亦寫，好多交易所的 ICP 提現用 account identifier 格式。

## 今日鏈上例子

Rosetta 網絡係 `Internet Computer` / `00000000000000020101`。今日約 09:50 HKT，ledger 高度 **41185762**。

區塊 **41185878**，block hash `cfdff4ed9010e71dfd16f0c575a5ef36501423c169cb0e7fb569ffde998adc2a`，交易 `df2b6fa05ac7736373c05644bc251adf2b352e4db6a4bb8c3d8c90e12c04f7f8`：

- metadata memo 係 **0**。ICP memo 係 64-bit 數字，唔係 THORChain 嗰種文字指令。
- operation 0：類型 `TRANSACTION`，狀態 `COMPLETED`，地址 `db6b0753b8e1677f3be66b02f669be0db4b07e4b42aa8ad379d97225bd23188c`，金額 **-358900**
- operation 1：類型 `TRANSACTION`，狀態 `COMPLETED`，地址 `22f206b3dfcf324c3eb18e84bd7e9791122f8a28d9108306fee6dfca2ff9bc94`，金額 **358900**
- operation 2：類型 `FEE`，狀態 `COMPLETED`，同一個付款地址，金額 **-10000**
- 幣種 ICP，decimals **8**。358900 e8s = **0.003589 ICP**。10000 e8s = **0.0001 ICP**，即官方寫的 ICP 轉帳費。

Rosetta 入面，付款同收款的 operation 類型都叫 `TRANSACTION`，靠正負號分開。`FEE` 係另一個 operation，由付款方支付。

同一個掃描窗口亦見到 `BURN`。

## CEX 做法

1. ICP 充值地址如果係 account identifier，校驗長度 64 hex，並核對前面 CRC32。唔好用 EVM 的 40 hex 規則。
2. 用戶如果俾 principal，要知佢係咪指預設 subaccount。principal 本身唔係 account identifier。
3. 同一個 principal 的唔同 subaccount 係唔同帳戶。內部如果用 subaccount 分用戶，入帳要對準嗰個 account identifier。
4. Rosetta 入帳睇正數 `TRANSACTION`，而且狀態 `COMPLETED`。負數係付出，`FEE` 唔好當充值。
5. memo 係數字。如果產品冇用 memo 認用戶，唔好因為 memo 係 0 就當漏填。
6. ckBTC、ckETH 要查各自 ledger，唔好只掃 ICP ledger。
7. 舊區塊可能喺 archive canister。只查主 ledger 最近記錄，可能漏歷史。index canister 係讀取視圖，唔會改餘額。

## 面試短答

ICP 交易所地址通常係 64 hex 的 account identifier，由 principal 同 subaccount 單向 hash 出嚟。ICRC-1 就用 principal 加可選 subaccount。掃描 Rosetta 時，轉帳兩邊的類型都可以叫 `TRANSACTION`，收款係正數；手續費係獨立 `FEE`，一般 0.0001 ICP。

## 常見追問

- **可唔可以由 account identifier 還原 principal？** 唔可以，因為係 hash。
- **principal 同 account identifier 可唔可以互換做提現地址？** 唔可以直接互換。principal 對應預設 subaccount 的帳戶，但寫法唔同；有 subaccount 時更加唔係同一個帳戶。
- **點解一筆交易有三個 operation？** 付款負數、收款正數、手續費負數。
- **ICP 同 ckBTC 係咪同一個地址格式？** 唔一定。ckBTC 係 ICRC ledger，帳戶係 principal 加 subaccount。

## 小練習

**題：** 用戶提現填咗 `2vxsx-fae`。另一筆 Rosetta 記錄有三個 operation：-358900、+358900、-10000，類型分別係 TRANSACTION、TRANSACTION、FEE，memo 0。點處理？

**參考答案：** `2vxsx-fae` 係 principal，唔係 64 hex account identifier。如果提現通道要求 account identifier，要先換做該 principal 預設 subaccount 的 account identifier，或者拒絕並叫用戶提供正確格式；唔好當 EVM 地址。Rosetta 嗰筆：正數 358900 e8s 即 0.003589 ICP 先係收款；-358900 係付款；-10000 即 0.0001 ICP 係手續費，唔好入帳。memo 0 唔代表呢筆無效。
