# Cronos EVM：同一個帳戶有 crc1 同 0x；IBC 充值唔會出現喺 eth_getBlockByNumber

> 銜接：你熟 EVM 掃描，通常用 `eth_getBlockByNumber` 同 receipt 睇轉帳。Cronos EVM 對外係 EVM，chain ID 25，原生幣 CRO。同一個帳戶同時有 Ethereum 格式 `0x…` 同 Cosmos 格式 `crc1…`，兩者係同一條 20-byte 地址嘅兩種編碼。另一條鏈 Cronos POS（Crypto.org Chain）地址係 `cro1…`，唔係同一個網絡。由 Cronos POS 經 IBC 入 Cronos EVM 嘅 CRO，係 Cosmos 交易 `MsgRecvPacket`，唔係 Ethereum 交易，所以只掃 eth JSON-RPC 會漏。

來源（2026-12-24 讀取）：[Cronos docs：Address Conversion](https://docs.cronos.com/for-dapp-developers/chain-integration/adress-conversion)、[Cronos docs：Chain ID and Address Format](https://docs.cronos.com/cronos-chain-protocol/chain-id)、[Cronos docs：IBC Bridge Activity API](https://docs.cronos.com/for-dapp-developers/cronos-ibc-bridge-activity-api)。鏈上數據用 `https://rpc.cronos.com`（CometBFT）同 `https://evm.cronos.org`、`https://evm.cronos.com`（EVM JSON-RPC）。Bridge indexer：`https://cronos.org/indexing/api/v1/bridges/activities`。

## 基本參數

- EVM `eth_chainId` 今日返回 `0x19`，即 **25**。
- CometBFT network：`cronosmainnet_25-1`。
- 抽樣高度 113703344 到 113705344，共 2000 個塊，時間跨度約 1011 秒，平均約 **0.51 秒**一個塊。
- 今日高度約 **113705344**（09:49 HKT）。
- CometBFT 提交之後係即時最終性，唔會好似 PoW 咁 reorg；仍然要用自己可信節點。

## 地址

- 官方轉換例子：`crc1gwqac243g2z3vryqsev6acq965f9ttwhw9r7vk` ↔ `0x4381dc2ab14285160c808659aee005d51255add7`。今日用同一規則解碼，結果一致。
- 主網帳戶 bech32 HRP 係 `crc`。測試網係 `tcrc`。
- Cronos POS 地址 HRP 係 `cro`（測試網 `tcro`）。Bridge API 文件將 `cro1…` 標做 Cronos POS，`crc1…` 同 `0x…` 標做 Cronos EVM 同一個帳戶。
- Bridge API 文件：用錯地址格式去查，會返回空列表而唔報錯。例如用 `0x` 去查要求 `crc1` 嘅網絡參數，會以為冇 IBC 活動。

今日例子收款地址 `crc1ssslzcglracyc3vauk7ynsh35vhwtdjrkntw5u` 解碼為 `0x8421f1611f1f704c459de5bc49c2f1a32ee5b643`。之後用 `eth_getBalance` 查呢個 `0x`，餘額約 38.99 CRO，說明 EVM 側睇到嘅係同一個帳戶。呢個餘額係查詢當時嘅值，唔等於下面嗰筆 555 CRO 仍然全部留喺地址。

## IBC 入金唔喺 eth 區塊交易列表

Bridge indexer 今日一筆：

- 來源：Crypto.org-Chain（Cronos POS），高度 33491905，時間 2026-12-24 09:09 HKT，來源地址 `cro1rcvrpcwmak5z9a33z02pyy7g70aecp02jhqm97`。
- 目的：Cronos，高度 **113701052**，時間 09:14 HKT。
- 目的交易 ID：`82FA930BA16330036339C61A04BFDB965A491B27AEB0D1E60E179DA23DBC66D2`。
- 金額：`55500000000`，denom `basecro`，顯示 555 CRO。狀態 `CounterpartyConfirmed`。channel `channel-44`。

同一個高度 113701052：

- Tendermint 塊有 **2** 筆交易。
- 第 0 筆 code 0，動作包括 `/ibc.core.client.v1.MsgUpdateClient` 同 `/ibc.core.channel.v1.MsgRecvPacket`。呢筆冇 `ethereum_tx` 事件。
- 第 1 筆係 `/ethermint.evm.v1.MsgEthereumTx`，ethereum tx hash `0xb273f72c9d0ec6ae43d04e545507ee2d76b9bfa6cbb162f987635691bb4b49ff`。
- `eth_getBlockByNumber(0x6c6f0bc, true)` 喺兩個 EVM endpoint 都只返回 **1** 筆交易，就係上面嗰筆 eth hash。
- 用 `0x82fa930b…66d2` 查 `eth_getTransactionByHash` 同 `eth_getTransactionReceipt`，兩個 endpoint 都返回 `null`。

所以 indexer 俾嘅 destination transaction id 係 Tendermint 交易 hash，唔係 EVM 交易 hash。

## 事件同小數位

`MsgRecvPacket` 入面 `fungible_token_packet`：

- sender `cro1rcvrpcwmak5z9a33z02pyy7g70aecp02jhqm97`
- receiver `crc1ssslzcglracyc3vauk7ynsh35vhwtdjrkntw5u`
- denom `basecro`，amount `55500000000`
- memo 空白，`success` 為 `true`

過程：

1. 先 mint IBC voucher `ibc/6411AE2ADA1E73DB59DB151A8988F9B7D5E7E233D8414DB6817F8F1A01611F86`，金額 `55500000000`，轉去 receiver。
2. 之後 receiver 將呢張 voucher 轉走，再收到 `555000000000000000000basecro`。
3. `55500000000 × 10^10 = 555000000000000000000`。IBC 事件入面嘅 `basecro` 係 **8** 位小數；EVM 原生 CRO 係 **18** 位小數。
4. `write_acknowledgement` 嘅 ack 解碼係 `{"result":"AQ=="}`，`AQ==` 係 `0x01`，即 ICS-20 成功。

Bridge API 文件亦寫，呢個 API 會將 `x/cronos` 由 IBC voucher 自動轉做原生 `basecro` 嘅兩段，顯示成一筆活動。

呢筆 packet memo 係空。用戶 memo 如果有，會喺 packet data，唔會喺 relayer 交易自己嘅 memo。呢點同已寫過嘅 Cosmos IBC memo 規則一樣，今日重點係 Cronos 嘅 eth RPC 會漏交易，同埋小數位。

## 對 CEX 充提

1. **地址正規化**：`crc1` 同 `0x` 轉成同一內部鍵。`cro1` 係 Cronos POS，唔好當成 Cronos EVM 充值或提幣地址。
2. **充值掃描唔可以只靠 eth JSON-RPC**。IBC 入金要讀 CometBFT `block_results`，搵 `MsgRecvPacket`，並確認 tx code 0、packet success、ack 成功。
3. **入帳金額**：如果讀 IBC 事件嘅 `basecro`，單位係 8 位小數；如果讀 EVM 餘額，單位係 18 位小數。入帳前要換算。
4. **交易 hash**：對帳時分清 Tendermint tx hash 同 ethereum tx hash。IBC 嗰筆用 eth hash 查會係 null。
5. **自動轉換**：用戶最終收到嘅係原生 CRO，唔好因為中間出現 `ibc/6411…` 就當未知幣種拒絕；但要確認轉換完成，而且 denom 路徑係支援嘅 CRO 來源。
6. **提幣**：用戶如果填 `crc1`，轉成 `0x` 再簽 EVM 交易。填 `cro1` 要提示係另一條鏈。

## 人話

Cronos EVM 好似一個帳戶有兩個寫法：錢包顯示 `0x`，Cosmos 工具顯示 `crc1`。兩個寫法係同一個人。

但 `cro1` 係另一條鏈 Cronos POS 嘅地址，只係開頭都有 cro，容易撈亂。

如果你用平時掃 ETH 嘅方法掃 Cronos，只會見到 Ethereum 交易。由 POS 經 IBC 過嚟嘅 CRO，係 relayer 提交嘅 Cosmos 交易，eth 接口唔會列出，用嗰個 hash 去 eth 查交易亦係空。

而且 IBC 事件寫 55500000000，EVM 入面同一筆係 555 個 CRO 乘 10 的 18 次方。唔換小數位，金額會差 10 的 10 次方。

## 面試短答

Cronos EVM 係 EVM 鏈，chain ID 25，原生幣 CRO，出塊大約半秒，CometBFT 即時最終。同一個帳戶有 `0x` 同 `crc1` 兩種編碼。`cro1` 屬於 Cronos POS，係另一條鏈。由 POS 經 IBC 存入嘅 CRO 係 `MsgRecvPacket`，唔會出現喺 `eth_getBlockByNumber`，Tendermint hash 用 `eth_getTransactionByHash` 會返回 null。掃描要讀 `block_results`，確認 code、packet success 同 ack。IBC 事件入面 `basecro` 係 8 位小數，之後會自動轉成 EVM 18 位小數嘅原生 CRO。

## 常見追問（連答案）

1. **`crc1` 同 `0x` 係咪兩個餘額？**
   答：唔係。官方轉換係將同一 20 bytes 用 bech32 HRP `crc` 或 hex 表示。今日例子 `crc1sssl…` 解碼為 `0x8421f161…b643`。

2. **`cro1` 可唔可以當 Cronos 充值地址？**
   答：唔好直接當 Cronos EVM 地址。`cro1` 係 Cronos POS。要經 IBC 先會到 EVM 側，而且到咗之後地址會變成 `crc1`／`0x`。

3. **點解 eth 區塊交易數少過 Tendermint？**
   答：因為塊入面可以有 Cosmos 交易。今日高度 113701052，Tendermint 有 2 筆，eth 只返回 1 筆 EVM 交易。漏咗嗰筆就係 IBC `MsgRecvPacket`。

4. **IBC 充值點先算成功？**
   答：`MsgRecvPacket` 所在交易 code 0，`fungible_token_packet` 的 success 為 true，而且 ack 係成功結果。今日 ack 解碼係 `{"result":"AQ=="}`。

5. **見到 `ibc/6411…` 係咪另一隻幣？**
   答：今日呢筆係 POS 嘅 `basecro` 經 `transfer/channel-0` 過嚟嘅 voucher，之後自動轉成原生 `basecro`。Bridge API 會將兩段顯示成一筆 CRO 活動。唔好只憑中間 denom 就當未知資產，但要核對路徑。

## 小練習（題目後即刻有參考答案）

**練習 1**：充值掃描只用 `eth_getBlockByNumber`。用戶由 Cronos POS 經 IBC 轉 555 CRO 去交易所 Cronos EVM 地址。會唔會入帳？點改？

參考答案：唔會。今日高度 113701052 嘅 IBC 接收交易唔喺 eth 區塊交易列表，用佢嘅 Tendermint hash 查 eth 交易亦係 null。要掃 CometBFT `block_results` 的 `MsgRecvPacket`，用 receiver（轉成 `0x` 之後）對充值地址，並確認 success 同 ack。

**練習 2**：IBC 事件金額係 `55500000000basecro`。如果直接當 EVM wei 入帳，會變成幾多 CRO？正確係幾多？

參考答案：EVM 18 位小數之下，`55500000000 / 10^18 = 0.0000000555` CRO。正確係 IBC 8 位小數：`55500000000 / 10^8 = 555` CRO。轉換後鏈上寫 `555000000000000000000basecro`，先係 18 位小數的 555 CRO。

**練習 3**：用戶提 CRO，分別填 `crc1ssslzcglracyc3vauk7ynsh35vhwtdjrkntw5u` 同 `cro1rcvrpcwmak5z9a33z02pyy7g70aecp02jhqm97`。點處理？

參考答案：`crc1sssl…` 轉成 `0x8421f1611f1f704c459de5bc49c2f1a32ee5b643`，喺 Cronos EVM 出金。`cro1rcvr…` 係 Cronos POS 地址，唔好當成同一個網絡的 `0x` 地址直接轉；應拒絕，或走明確支援的 IBC 出金流程。
