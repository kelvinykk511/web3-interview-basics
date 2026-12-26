# Filecoin：同一個帳戶可以有 f0、f1／f3、f410；頂層 message value 係 0 仍可能有內部 FIL 轉帳

> 銜接：你熟 EVM 時，一個帳戶通常只有一個 `0x`。Filecoin 係帳戶模型，但同一個 actor 可以有幾個地址寫法。普通轉帳 method 係 Send。合約內部再轉出的 FIL，唔一定寫喺頂層 message 的 value。官方交易所整合建議用執行軌跡，捕捉包括 msig 在內的餘額轉移。

來源（2026-12-26 讀取）：[Exchange integration](https://docs.filecoin.io/reference/exchanges/exchange-integration)、[Addresses](https://docs.filecoin.io/protocol/addresses)。鏈頭用 `https://api.node.glif.io/rpc/v1`，訊息詳情用 Filfox API。

## 基本參數

- 官方：時間切成 epoch，每個 epoch **30 秒**。每個 epoch 產生一組塊，叫 tipset。
- 官方：訊息喺 **900** 個 epoch 之後完全不可逆。等 **200** 個 epoch 確認，官方寫係可以接受。
- 換算：200 × 30 秒 = 6000 秒，約 **100 分鐘**。900 × 30 秒 = 27000 秒，即 **7.5 小時**。
- 今日約 09:42 HKT，ChainHead 高度 **6664765**，tipset 時間戳對應 09:42:30 HKT。當時 tipset 有 9 個塊。呢個只係當時樣本。
- 主網地址前綴係 `f`，測試網係 `t`。
- FIL 最小單位係 attoFIL，18 位小數。
- 官方：receipt 的 `ExitCode` 為 **0** 表示訊息成功。

## 地址類型

官方列出：

- `f0`：ID 地址。actor 建立時得到的短整數 ID。
- `f1`：secp256k1 錢包地址。
- `f2`：冇公鑰的 actor 地址。
- `f3`：BLS 錢包地址。
- `f4`：delegated address。`f410` 係 Ethereum 相容空間，每個地址對應一個 `0x`。

`f1`、`f2`、`f3` 叫 account address。已啟用的 account address 會對應一個 `f0`。

官方提醒：`f0` 依賴鏈上狀態。未最終確定前，同一個 ID 喺不同分叉可以指向不同 actor。未 settled 之前唔好靠 `f0` 做穩定身份。

只有 `f0` 同 `f410f` 有 `0x` 形式：

- `f0`：將 actor ID 編成 16 個 hex，前面加 `0xff0000000000000000000000`。
- `f410f`：去掉前綴，按 base32 解碼，去掉最後 4 bytes checksum，餘下 20 bytes 就係 `0x` 地址。

用戶喺 MetaMask 見到的 `0x`，喺 Filecoin 可以顯示成 `f410f...`。同一個帳戶亦可以有 `f0`。充值對帳要統一到同一個 actor，唔好當成兩個地址、兩個用戶。

今日例子 `bafy2bzacea4zcbpj2g6cvjdsifbm6kw4wvpnsha4sr7tipnetlaiybv2n3ahq`，高度 6664778：

- method Send，exitCode 0
- from `f122rn7spicibansqupuqfl7tq5243nmqykaa222a`，fromId `f03650927`
- to `f3waqhsynu4a3w2a4mcwfaprd4fu6rgd3uuvt7mwj5v24br7u6vcb37xbvgbdgekaav3vcc3m6spz6etuh4aja`，toId `f08391`
- value `1000000000000` attoFIL，即 **0.000001 FIL**

同一筆收款，地址可以寫成 `f3...`，亦可以寫成 ID `f08391`。如果充值地址庫只存其中一種寫法，另一種寫法入嚟會對唔上。

另一筆 `bafy2bzaceco7s3lmnpc44yi6m2xufgijqlueyu2okiggy7lf7xxjcv5ucsrvw`：

- to `f410fledz3a7xrxvizg3ifjng5pmnwf3y753qjtdqbzq`，toId `f03891477`
- value 同樣係 `1000000000000` attoFIL
- exitCode 0

`f410` 同佢的 `f0` ID 都係同一個收款 actor 的兩種寫法。

## 內部轉帳

官方交易所整合 FAQ：要確保捕捉所有餘額轉移，包括 msig 轉帳，應呼叫 `StateCompute` 或 `StateReplay`，走過執行軌跡。當 value 唔等於 0，而且 exit code 等於 0，就表示發生咗餘額轉移。

今日例子 `bafy2bzacea3fsk7gixvtcosbwu32wfiqdixirktd57s44dpaq37e6ubdwfjfe`，高度 6664773：

- method `InvokeContract`，method number **3844450837**
- 頂層 value **0**
- from `f1gadbmntndpv5uoipdrwejug5xqlw77qd3hohiti`，fromId `f03847998`
- to `f410f742ckt3naf2qhnpr4rcdheccvnvd4qzdatnxdpq`，toId `f03609030`
- receipt exitCode **0**
- subcallCount 3

Filfox 列出的 transfers 入面，除咗 miner-fee 同 burn-fee，有一筆 type `transfer`：

- from 合約 `f410f742ckt3naf2qhnpr4rcdheccvnvd4qzdatnxdpq`
- to 呼叫者 `f1gadbmntndpv5uoipdrwejug5xqlw77qd3hohiti`
- value `67200021000000000` attoFIL，即 **0.067200021 FIL**

如果掃描只睇頂層 message 的 value，呢筆內部 FIL 會當成 0。

費用同燃燒唔好當充值。同一列表入面 miner-fee 去 `f03233000`，burn-fee 去 `f099`。`f099` 係官方例子入面的 burn account。

## 提到 f410／0x

官方：向 Filecoin EVM 收款地址（`f410f` 或 `0x`）轉帳時，建議一律用 InvokeEVM method **3844450837**，避免收款人係智能合約時可能損失資金。`lotus send 0x` 預設就用呢個 method。

提幣如果用戶俾 `0x`，要先確認呢個 `0x` 係 Filecoin FEVM 地址，唔係 Ethereum 主網地址。同一個 `0x` 外形唔代表同一條鏈。

## 對 CEX 充提

1. 將 `f0`、`f1`、`f3`、`f410` 正規化到同一個 actor 再匹配充值地址。
2. 未最終確定前，唔好只用 `f0` 當永久身份。
3. 掃描要走執行軌跡，包括內部 transfer。頂層 value 係 0 唔代表冇 FIL 移動。
4. miner-fee、burn-fee、burn 唔好當作用戶充值。
5. 成功睇 exitCode 0。
6. 確認深度按 epoch 計。官方話 200 epoch 可以接受，900 epoch 先完全不可逆。
7. 提到 `f410f` 或 `0x` 時，用 InvokeEVM method 3844450837。
8. 測試網前綴係 `t`，唔好當主網地址入帳。

## 人話

Filecoin 一個帳戶可以有幾塊名牌。短號碼係 `f0`，錢包地址可以係 `f1` 或 `f3`，以太坊樣式的地址會變成 `f410`。

名牌唔同，帳戶可以係同一個。

另外，頂層轉帳單寫住金額 0，合約入面仍然可以再轉 FIL 出去。要睇執行過程，唔好只睇張單封面。

## 面試短答

Filecoin 係帳戶模型，epoch 30 秒。地址有 `f0` ID、`f1` secp256k1、`f2` actor、`f3` BLS、`f4` delegated，其中 `f410` 對應 `0x`。同一個 actor 可以有幾種寫法，對帳要正規化。`f0` 喺 reorg 未 settled 前唔穩定。普通 Send 睇頂層 value 唔夠，內部轉帳包括 msig 要睇 execution trace，value 非 0 且 exit code 0 先當餘額轉移。官方話 200 epoch 確認可以接受，900 epoch 完全不可逆。向 `f410f` 或 `0x` 轉帳建議用 InvokeEVM method 3844450837。

## 常見追問（連答案）

1. **用戶充值地址顯示 `f08391`，鏈上 to 係 `f3...`，係咪唔同帳戶？**
   答：唔一定。今日例子 to 係 `f3waqhsy...`，toId 係 `f08391`。要查 ID 對應，唔好只比字串。

2. **頂層 value 係 0，可唔可以跳過？**
   答：唔可以。今日 InvokeContract 例子頂層 value 係 0，但內部 transfer 由合約轉出 0.067200021 FIL。

3. **trace 入面所有 value 非 0 都係充值？**
   答：唔係。miner-fee 同 burn-fee 都會出現。只將真正的 transfer，而且成功，先考慮入帳。

4. **見到 `0x` 就可以當 Ethereum 提幣？**
   答：唔可以。Filecoin 的 `f410f` 可以轉成 `0x`。要靠用戶選擇的網絡判斷。提到 FEVM 地址時，官方建議用 method 3844450837。

5. **200 個確認係咪已經完全不可逆？**
   答：官方將 200 epoch 寫成可以接受的確認等待，完全不可逆係 900 epoch。大額可以按內部風險再加深，唔好把 200 講成 hard finality。

## 小練習（題目後即刻有參考答案）

**練習 1**：地址庫只存 `f3` 地址。掃描結果的收款人係對應的 `f0`。會唔會匹配到用戶？點改？

參考答案：如果只比字串，會對唔上。要將 `f0`、`f1`、`f3`、`f410` 轉成同一個 actor ID 再匹配。未 settled 前要小心 `f0` 可能因分叉改變指向。

**練習 2**：掃描只讀頂層 message value。一筆 InvokeContract 頂層 value 係 0，內部合約轉咗 0.067200021 FIL 去交易所地址。會唔會入帳？

參考答案：會漏。要用 StateReplay 或 StateCompute 走執行軌跡，收集 value 非 0 且 exit code 0 的 transfer，並排除手續費同燃燒。

**練習 3**：用戶要求提 FIL 去一個 `0x` 地址，並話呢個係 Filecoin 地址。出金用普通 Send method 0，可以嗎？

參考答案：如果目標係 `f410f` 或對應的 `0x`，官方建議用 InvokeEVM method 3844450837，避免收款人係合約時可能損失資金。同時確認網絡係 Filecoin，唔好送到 Ethereum。
