# THORChain：memo 可以係協議指令，亦可以係普通轉帳備註

> 銜接：你見過 Cosmos、Stellar、XRP 用共用地址加 memo／tag 認用戶。THORChain 都係 Cosmos 系，主網 chain id `thorchain-1`，地址以 `thor1` 開頭，原生幣 RUNE。分別係：THORChain 好多 memo 係寫俾協議睇的指令，例如 swap。普通帳戶之間的轉帳亦可以帶 memo，嗰個 memo 可以只係備註。掃描時要先睇收款地址同訊息類型，再決定 memo 係咪用戶編號。

來源（2026-12-28 讀取）：[Transaction Memos](https://dev.thorchain.org/concepts/memos.html)、[Asset Notation](https://dev.thorchain.org/concepts/asset-notation.html)、[BitGo Rune](https://assets.bitgo.com/coins/rune)。鏈上數據用 `https://gateway.liquify.com/chain/thorchain_api`。

## 基本參數

- RUNE 係帳戶模型。1 RUNE = 100,000,000 tor，即 **8** 位小數。銀行 denom 係 `rune`。
- 今日約 09:51–10:05 HKT，高度大約 29287813 至 29287956。抽樣相隔 100 塊，時間差約 615.7 秒，平均約 **6.2 秒**一塊。
- 原生交易費 `NativeTransactionFee` 係 **2000000** tor，即 **0.02 RUNE**。今日例子入面，呢筆費轉去 reserve module `thor1dheycdevq39qlkxs2a6wuuzyn4aqxhve4qxtxt`，同轉帳金額分開。
- THORChain 用 CometBFT，塊提交之後唔會好似 PoW 咁重組。仍然要用自己可信節點。
- 資產寫法有分隔符分別：L1 係 `CHAIN.ASSET`，例如 `BTC.BTC`；trade asset 係 `CHAIN~ASSET`；secured asset 係 `CHAIN-ASSET`。原生 RUNE 係 `THOR.RUNE`。

## memo 兩種用法

官方文件寫，送到 THORChain 的交易用 memo 表達意圖，格式係 `FUNCTION:PARAM1:...`。swap 可以用 `=` 開頭。memo 上限 250 bytes。無效 memo 可能令資產被退回。

但文件亦分開講：`MsgDeposit`，或者送到 THORChain module 的 send，同普通帳戶之間的 send，唔係同一類。

今日普通轉帳例子 `D433A1E5C73B02CE3FE8D3138DE5A09D440560500CA31D15816962A70DFD2311`：

- 高度 29287847，code 0，時間 2026-12-28 09:54:15 HKT
- 類型 `/types.MsgSend`
- from `thor166n4w5039meulfa3p6ydg60ve6ueac7tlt0jws`
- to `thor1l8hvnr2rec39qnk5365hppywtwr8p8qwq3z3yw`
- amount `587308800000` rune，即 **5873.088 RUNE**
- memo `10170251`
- 另外有 2000000 rune 手續費去 reserve

同一個收款地址喺附近高度仲有兩筆，memo 都係 `10170251`：

- `D364682128C199789F226CB1E49B9AC06F64C4D3506FC0B269D02E5B5ECA32D5`，3473401400000 rune，即 34734.014 RUNE
- `C55D2BD6CBAE6E14067005356B427BD6B47057ED72C4DE008DE41AC879CF2BAD`，同樣 34734.014 RUNE

呢個 memo 係數字，唔係 `SWAP` 指令。公開數據冇標明呢個地址屬於邊間交易所，所以只可以講：普通 `MsgSend` 可以帶一個好似用戶編號的 memo。如果交易所用共用地址，入帳鍵係地址加 memo。冇 memo 就唔好估用戶。

之後同一地址轉出 `B3F6A2222512DA5B73479427559AEAF884C28916457B32AB285F1452E18EFEE9`：

- 高度 29287907，code 0，memo 空白
- 轉 587306800000 rune，即 **5873.068 RUNE**，去 `thor1mtqtupwgjwn397w3dx9fqmqgzrfzq3240frash`
- 5873.088 − 0.02 = 5873.068。轉出金額可以扣咗 0.02 RUNE 手續費。

## 送到 module 的 memo

另一類係 `/cosmos.bank.v1beta1.MsgSend`。今日例子 `3C1AA68DF7B4EFBE86E27BDD512FFFAD8F7C7ABFB042A77DA8167797369A5258`：

- 高度 29287794，code 0
- from `thor1afvpgqf3k52z96haa0xw30jsfzjpeamyqjcupw`
- to `thor1v8ppstuf6e3x0r4glqc68d5jqcs2tf38cg2q6y`
- 呢個 to 係 module account，名稱 `thorchain`
- denom `eth-usdc-0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48`，amount `9999999926`
- memo `=:ZEC-ZEC:thor1afvpgqf3k52z96haa0xw30jsfzjpeamyqjcupw:12711163/1/1`

呢個 memo 係 swap 指令，收款係協議 module，唔係用戶充值地址。denom 亦唔係 `rune`。如果掃描器只認「有轉入就入帳」，會將協議內部資產當成用戶充值。

另外，區塊入面好多交易係 `MsgObservedTxQuorum`。呢啲係節點觀察外鏈之後寫入 THORChain 的交易。THORChain 交易 hash 唔等於外鏈嗰筆交易的 hash。外鏈 memo 喺 observed tx 入面，例如今日見到 XRP observed tx memo `=:a:0x18789C94642C5295CFC1B344F60A3A24fD7eCc39`。

事件名 `refund` 亦唔好直接當失敗退款。今日一個 `refund` 事件的 reason 係 `swap has been completed.`。

## CEX 做法

1. RUNE 充值先掃成功的原生轉帳，核對 denom 係 `rune`，金額用 8 位小數。
2. 先判斷收款地址係咪交易所地址，同埋係咪 module。送到 `thorchain` module 的交易唔好當用戶充值。
3. 如果用共用地址，用 memo 認用戶。memo 空白、對唔上、或者似協議指令，入人工，唔好自動歸戶。
4. 手續費 0.02 RUNE 係另一筆去 reserve 的轉帳，唔好加埋入用戶充值，亦唔好當另一筆充值。
5. 外鏈觀察交易要用外鏈 tx id 做冪等，唔好只用 THORChain hash 對外鏈入帳。
6. secured asset、trade asset 同 RUNE 唔好混。分隔符 `.`、`~`、`-` 代表唔同資產。

## 面試短答

THORChain 係 Cosmos 系，RUNE 有 8 位小數。memo 唔一定係用戶編號：協議用 memo 表達 swap 等指令。普通帳戶之間的 `MsgSend` 可以帶備註型 memo；送到 THORChain module 的 send 就要按協議指令理解。CEX 要同時核對訊息類型、收款地址、denom、code，同埋 memo 格式。

## 常見追問

- **見到 memo 就當作用戶編號得唔得？** 唔得。要睇係咪普通轉帳去交易所地址。`=`、`SWAP`、`OUT:` 呢類係協議用途。
- **手續費喺邊？** 原生費係 0.02 RUNE，事件入面係另一筆轉去 reserve 的 2000000 rune。
- **失敗交易？** 入帳要 code 0。觀察交易亦可能失敗，例如今日見到 code 6，log 係 must have at least 1 gas coin。
- **外鏈 swap 出嚟的幣點入帳？** 如果目的地係交易所喺 BTC、ETH 等外鏈的地址，要掃嗰條外鏈，唔好只掃 THORChain 原生 `MsgSend`。

## 小練習

**題：** 掃描器見到一筆成功交易，memo 係 `=:ZEC-ZEC:thor1afv...`，收款地址係 `thor1v8ppstuf6e3x0r4glqc68d5jqcs2tf38cg2q6y`，denom 係 `eth-usdc-...`。同時另一筆成功 `MsgSend` 轉 5873.088 RUNE 去交易所地址，memo 係 `10170251`。兩筆點處理？

**參考答案：** 第一筆收款係 `thorchain` module，memo 係 swap 指令，denom 唔係 rune，唔好當用戶 RUNE 充值。第二筆先核對收款地址係咪交易所、denom 係 rune、code 0。如果交易所用共用地址，用 memo `10170251` 認用戶；對唔上就人工處理。手續費 0.02 RUNE 唔好當充值。
