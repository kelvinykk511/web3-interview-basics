# Conflux：Core Space 用 cfx 地址，eSpace 用 0x 地址；兩邊餘額分開，跨空間唔係直接轉帳

> 銜接：你熟 EVM 的 `0x` 地址。Conflux 同一條網絡有兩個空間。Core Space 主網地址係 `cfx:…` base32。eSpace 係 EVM 空間，地址係 `0x…`。官方寫明：同一個私鑰可以同時用喺兩個空間，但兩邊地址唔同，餘額同狀態亦分開。唔可以直接由 `cfx` 地址轉去 `0x` 地址。

來源（2026-12-25 讀取）：[eSpace Mapped Addresses](https://doc.confluxnetwork.org/docs/espace/build/accounts)、[Base32 Addresses](https://doc.confluxnetwork.org/docs/core/core-space-basics/addresses)、[Accounts and Addresses](https://doc.confluxnetwork.org/docs/general/conflux-basics/accounts)、[CrossSpaceCall](https://doc.confluxnetwork.org/docs/core/core-space-basics/internal-contracts/crossSpaceCall)、[Internal Contracts](https://doc.confluxnetwork.org/docs/core/core-space-basics/internal-contracts/)。Core RPC `https://main.confluxrpc.com`，eSpace RPC `https://evm.confluxrpc.com`。

## 基本參數

- Core `cfx_getStatus` 今日：`chainId` `0x405`，即 **1029**；`ethereumSpaceChainId` `0x406`，即 **1030**。
- eSpace `eth_chainId` 返回 `0x406`，即 **1030**。
- 今日約 10:10 HKT：Core epoch **163242196**，`blockNumber` **396669086**。兩個數字唔好撈亂。Conflux 係樹圖，一個 epoch 可以包含多個塊，所以累計 block number 大過 epoch。
- 抽樣 100 個 epoch，時間跨度 94 秒，平均約 **0.94 秒**一個 epoch。
- 同一時間 `latestFinalized` epoch **163242000**，落後當時 epoch **196**。`latestConfirmed` **163242141**。入帳規則要跟自己揀的最終性欄位，唔好把 epoch 同 block number 當成同一條確認軸。

## 地址

- Core 主網前綴 `cfx:`。測試網前綴 `cfxtest:`。
- 舊 Core 地址曾經用 `0x` hex。官方警告：呢種寫法好似 Ethereum，但同一個私鑰計出嚟的地址通常同 Ethereum 唔同，容易令人轉錯。後來 CIP-37 改用 base32，減少同 Ethereum 地址混淆。
- Core hex 地址有類型指示：`0x1` 開頭係用戶，`0x8` 開頭係合約，`0x0` 係內部合約或零地址。
- eSpace 地址係 Ethereum 格式 `0x`，可以用 Ethereum 錢包導入。
- 官方例子：Core `cfx:aak2rra2njvd77ezwjvx04kkds9fzagfe6ku8scz91` 的 mapped eSpace 地址係 `0x12Bf6283CcF8Ad6ffA63f7Da63EDc217228d839A`。Mapped 地址係將 Core 地址轉成 hex 之後 keccak，再取最後 160 bit。**唔好**將 base32 直接轉做 hex40 當成 mapped 地址，官方寫咁做會令資產損失。

今日 Core 原生轉帳例子：

- tx `0x7d50b00f3ab2eb6c550b746162f2160061d9ba1de9281236652b0e4c14de04ae`
- from `cfx:aara421audx4ev6t7c40a3f6vzjwf5a3apxbm53nxc`
- to `cfx:aat4e2zgs9b9399fjnrnf9majm9p90320y6g5z8r9d`
- value `0x20be6c24c6e16000`，即 **2.35944216 CFX**
- receipt `outcomeStatus` `0x0`，即成功
- 交易 `epochHeight` 163242081，receipt `epochNumber` 163242084。兩個 epoch 欄位唔一定相同。

今日 eSpace 轉帳例子：

- tx `0xa598b86ffb054874c5d31a56400e4f95df2b12fa1fb058bd2768b32af09f3f61`
- from `0x37f3bdffaa0a07856efb86d08a99606d55613848`
- to `0xb8ec88d2e0b199b7d1a7024fd9ba467dc9a18df0`
- value `0x44b79df71dd3000`，即 **0.309475 CFX**
- receipt status `0x1`，即成功
- 塊高 163242060

注意成功碼唔同：今日 Core receipt 成功係 `outcomeStatus = 0x0`，eSpace receipt 成功係 `status = 0x1`。唔好用同一套成功碼掃兩邊。

## 跨空間

CrossSpaceCall 只部署喺 Core Space。

- hex `0x0888000000000000000000000000000000000006`
- 主網 base32 `cfx:aaejuaaaaaaaaaaaaaaaaaaaaaaaaaaaa2sn102vjv`

官方流程：

- Core 去 eSpace：喺 Core 呼叫 `transferEVM(bytes20 to)`，並附上 CFX。一次過原子完成。
- eSpace 去 Core：先喺 eSpace 將 CFX 轉去目標 Core 帳戶的 mapped 地址，再喺 Core 呼叫 `withdrawFromMapped`。

事件：

- `Call(bytes20 indexed sender, bytes20 indexed receiver, uint256 value, uint256 nonce, bytes data)`
- `Withdraw(bytes20 indexed sender, address indexed receiver, uint256 value, uint256 nonce)`
- `Outcome(bool success)`

今日 CrossSpaceCall 日誌例子：

- `Call` 類事件 topic0 `0x124d1efd3ac32fa6aadb7a06e066c113471e0411fb56a5079cedbc3cdf7796e4`，後面跟 `Outcome` topic0 `0xbc11eabb6efd378a0a489b58a574c6e0d0403060e8a8c7b8eab45db47900edfe`，data 為 1，即成功。
- 有啲 Call 的 value 係 0，只係跨空間呼叫，唔係 CFX 充值。
- 有 value 的例子：tx `0x51012714b5290232fcb86579502d095b8e262d5a2503bfc5f4d1d2d5b620284e`，事件 value 約 **21.812501861798047 CFX**。呢筆外層交易 `to` 係 `cfx:acazezswwhe87nkb749g8kcmcdm59ynpfp5r4pa8pj`，value 係 0，selector `0xddbbce3b`。即係外層唔係直接轉去 CrossSpaceCall，跨空間動作喺內部發生。只睇外層 `to` 同 `value` 會漏。
- Withdraw 類事件 topic0 `0x31328e08abcc622b23d8be96d45b371b10e42989dafc8ac56c85b33bb3584b92`。例子 tx `0xce4307fb89ecd2a577dc32aaf5d21d5beb1ba27fc3d459655481166d4492f3a6`，receiver topic 係左邊補零的地址 `0x8098ad6ca907cee2cd64ecfc90f30a8e21311c87`，value 約 **1.919554576616934 CFX**。外層 `to` 係另一個合約 `cfx:acakvnnpzed6720rpx0t3ehxbmhccpj6u6hfyfr390`，value 0。

## 對 CEX 充提

1. 產品上分開 Core 同 eSpace。用戶揀錯空間，地址格式都唔同，餘額亦唔互通。
2. 提幣地址：Core 只接受 `cfx:`。eSpace 接受 `0x`。見到 `0x` 唔好自動當成 Ethereum，亦唔好自動當成 Conflux Core。
3. `cfxtest:` 係測試網，唔好當主網。
4. Core 充值掃 Core RPC。eSpace 充值掃 eSpace 的 eth RPC。跨空間入帳要睇 CrossSpaceCall 事件，而且要睇內部日誌，唔好只睇外層交易的 `to` 同 `value`。
5. 跨空間事件 value 為 0 唔好入帳。Outcome 要成功。
6. 唔好將 `cfx` 地址直接轉 hex 當 eSpace 地址。
7. Core 成功碼同 eSpace 成功碼唔好共用。

## 人話

Conflux 好似同一間銀行有兩個櫃位。Core 櫃位的戶口號碼寫 `cfx:`，eSpace 櫃位寫 `0x`。同一個人可以兩邊都開戶，但錢唔會自動共用。

你唔可以喺 Core 直接填一個 `0x` 地址當普通轉帳。要經 CrossSpaceCall 呢個跨空間通道。由 eSpace 返 Core，仲要先轉去一個 mapped 地址，再喺 Core 提取。Mapped 地址唔係將 `cfx` 字串直接改寫成 `0x`。

## 面試短答

Conflux 有 Core Space 同 eSpace。Core chain ID 1029，主網地址 `cfx:`；eSpace chain ID 1030，地址 `0x`。同一個私鑰喺兩邊係唔同地址、分開餘額。兩邊唔可以直接互轉，要經 Core 上的 CrossSpaceCall `cfx:aaejuaaaaaaaaaaaaaaaaaaaaaaaaaaaa2sn102vjv`。Core 去 eSpace 用 `transferEVM`；eSpace 去 Core 要先轉去 mapped 地址，再 `withdrawFromMapped`。Mapped 地址由 Core 地址 keccak 得出，唔係 base32 直接轉 hex。跨空間充值要讀 CrossSpaceCall 事件，因為外層交易可以 `to` 係其他合約、`value` 係 0。Core receipt 成功係 `outcomeStatus` 0，eSpace 成功係 `status` 1。

## 常見追問（連答案）

1. **同一個私鑰，Core 同 eSpace 係咪同一個餘額？**
   答：唔係。官方寫兩邊地址唔同，餘額同狀態分開。

2. **用戶提 CFX，填咗 `0x`，可唔可以直接當 Core 地址？**
   答：唔好。`0x` 係 eSpace 格式，亦都似 Ethereum。舊 Core hex 地址雖然曾經係 `0x`，但而家 Core 生態用 `cfx:`。要用戶確認空間，唔好自行轉換。

3. **mapped 地址可唔可以將 `cfx:` 解碼做 `0x`？**
   答：唔可以。官方 mapped 規則係 hex 之後 keccak 再取最後 160 bit，並警告直接轉 hex40 會損失資產。

4. **外層交易 value 係 0，係咪一定冇 CFX 跨空間？**
   答：唔一定。今日 tx `0x51012714…` 外層 value 0，但 CrossSpaceCall 事件 value 約 21.81 CFX。

5. **Core 同 eSpace 的 epoch／塊高可唔可以一齊用？**
   答：要分開記。今日 Core epoch 約 163242196，Core `blockNumber` 約 396669086。eSpace 塊高接近 epoch，但 chain ID 係 1030，唔係 1029。

## 小練習（題目後即刻有參考答案）

**練習 1**：用戶話將 Core 的 CFX 提到 eSpace 的 `0x` 地址，後台用普通 Core 轉帳直接填呢個 `0x`。得唔得？

參考答案：唔得。官方寫唔可以直接由 base32 地址轉去 hex 地址。Core 去 eSpace 要經 CrossSpaceCall 的 `transferEVM`。而且要確認用戶揀的係 eSpace，唔係 Ethereum。

**練習 2**：掃描只睇 Core 外層交易 `to` 係咪充值地址、`value` 係咪大於 0。一筆經合約呼叫 CrossSpaceCall 的跨空間轉入，外層 `to` 係其他合約、`value` 係 0。會唔會入帳？

參考答案：會漏。要讀 receipt 入面 CrossSpaceCall `cfx:aaejuaaaaaaaaaaaaaaaaaaaaaaaaaaaa2sn102vjv` 的事件，確認 value 大於 0、收款人係交易所地址、Outcome 成功。

**練習 3**：Core receipt `outcomeStatus` 係 `0x0`，eSpace receipt `status` 係 `0x1`。如果用「status 等於 1 先算成功」掃 Core，會點？

參考答案：會將成功的 Core 交易當失敗。今日 Core 成功例子 `outcomeStatus` 係 `0x0`；eSpace 成功例子 `status` 係 `0x1`。兩邊要用各自的成功欄位。
