# MultiversX：EGLD 同 ESDT 分開睇；MultiESDTNFTTransfer 的 receiver 可以係發送者自己；合約付出的 EGLD 可能只喺 Smart Contract Result

> 銜接：你熟 EVM 掃描，通常睇交易的 `to` 同 `value`，代幣再睇 ERC-20 `Transfer` log。MultiversX 地址係 `erd1`，原生幣係 EGLD。ESDT 轉帳的交易 `value` 通常係 0，金額寫喺 data。有一種多代幣轉帳，交易上的 receiver 係發送者自己，真正收款人寫喺 data。合約之後再轉出的 EGLD，唔一定係一筆用戶簽名交易，而係 Smart Contract Result（SCR）。

來源（2026-12-26 讀取）：[EGLD integration guide](https://docs.multiversx.com/integrators/egld-integration-guide)、[ESDT tokens integration guide](https://docs.multiversx.com/integrators/esdt-tokens-integration-guide)、[ESDT Operations Events](https://docs.multiversx.com/developers/event-logs/esdt-events/)、[operations index](https://docs.multiversx.com/sdk-and-tools/indices/es-index-operations)、[Supernova for builders](https://supernova.multiversx.com/builders)、[Preparing SCs for Supernova](https://docs.multiversx.com/developers/best-practices/prepare-sc-supernova)。鏈上數據用 `https://gateway.multiversx.com` 同 `https://api.multiversx.com`。

## 基本參數

- 主網 chain id 係 `1`。EGLD 小數位 `erd_denomination` 係 **18**。
- 網絡設定 `erd_num_shards_without_meta` 係 **3**，另外有 metachain。今日 metachain status 的 shard id 係 **4294967295**。
- Supernova 主網喺 **2026-09-10** 啟用。官方寫 round 由 6000ms 改為 **600ms**，每個 epoch 的 round 數由 14400 改為 144000，epoch 仍然係 24 小時。
- 今日 network config：`erd_round_duration` **600**，`erd_rounds_per_epoch` **144000**，軟件版本 `v2.1.11.0`。
- 今日約 09:41 HKT，metachain epoch **2335**，round **47467209**。抽樣 metachain 50 個 nonce，時間差 29.4 秒，平均每個 nonce 約 **0.6 秒**。
- 舊整合指南仍寫一個 round 係 6 秒。掃描間隔唔好再按 6 秒設計。
- 官方：公開 API 的 `/blocks` 時間戳仍然係秒。原始 block header 時間戳喺 Supernova 之後改為毫秒。一秒可以跨過幾個塊，唔好用秒級時間戳當塊的唯一編號。分片之間合併時要保留 shard id。
- 官方亦提醒：round 可以過去但冇出塊，所以唔好用 nonce 差乘 round 時長去計經過時間。

## EGLD 直接轉帳

普通 EGLD 轉帳的 `value` 就係金額，`function` 可以係 `transfer`。

今日例子 `08334b5ab518c288e03733ef5deb0ce0d40c19097e94ce3c69a25ec8cc7233a9`：

- sender `erd1ts0g6r0hn2tme5t53epyp9lurm7893v52c30xp5zur05mm92r4hqx6jd26`，shard 2
- receiver `erd12h90evzx90yfmeyegqglnqjwrn8qtdef04kgjh4r2n96u5ls257q48cmlx`，shard 0
- value `198958023300000000000`，即 **198.9580233 EGLD**
- status success
- 呢筆冇 SCR

跨 shard 本身唔代表失敗。來源 shard 同目的 shard 可以唔同。

## ESDT：value 係 0

官方 ESDT 整合：成功的 fungible 轉帳，data 格式係 `ESDTTransfer@<tokenID hexadecimal>@<amount hexadecimal>`。交易 value 係 0。要再睇 logs／events，確認轉帳成功，並取出 token、金額同收款人。

今日例子 `ed64a0b6b339bf980f86c6cacaf1db40134aec047ca4075e6c26c7bcaccd04ee`：

- function `ESDTTransfer`
- sender `erd1lxxwcx8ps5v5l05vdzy4sx4pu9r7ugctlvy7zy776ku4j9l6ah6sqawt06`
- receiver `erd155gvq05hudhyyqtepqh4ugp2zupt90wzw48gvjh2eemg05nh6v9qhdt6ur`
- value **0**
- data `ESDTTransfer@464f5853592d356435663365@5c283d410394100000`
- token `FOXSY-5d5f3e`，18 位小數，金額 `1700000000000000000000`，即 **1700 FOXSY**
- logs 有 identifier `ESDTTransfer`，同埋 `completedTxEvent`
- status success

如果只掃 EGLD 的 value，呢類 ESDT 充值會當成 0。

## MultiESDTNFTTransfer：交易 receiver 可以係自己

NFT、SFT，或者一次過轉多個 ESDT，常用 `MultiESDTNFTTransfer`。呢種交易的 receiver 欄位係發送者自己。真正收款人係 data 入面、函數名之後的第一個地址。

今日例子 `513084277e1cade29f687be035700fafb109fd4ec9b50e1f6ca59fd18b55374f`：

- sender 同交易 receiver 都係 `erd13wk8pgzglf5mhd8jmvk55rar5lusupqdmaaxvse58w7thchd43qsgr5zcm`
- value 0
- data 以 `MultiESDTNFTTransfer@ec0a76b12b57f027d345908f040ad9b084cdff3e9a896cc61b382b73d4ce7e66@01@...` 開始
- API action 顯示真正 receiver 係 `erd1as98dvft2lcz0569jz8sgzkekzzvmle7n2yke3sm8q4h84xw0enqzmww7z`
- 轉的是 NFT `BAXC1-3891cd-62`，數量 1

如果用「receiver 等於交易所地址」過濾，而交易所地址唔係發送者，就會漏。如果見到 receiver 等於 sender 就當自轉，亦會錯。

官方事件說明：舊格式每個 token 一個 `MultiESDTNFTTransfer` event。由 `rc/v1.6.0` 起，當 `ScToScLogEventEnableEpoch` 啟用後，一次多 token 轉帳可以只產生一個 event，topics 改為成組排列，最後一個 topic 先係 receiver。解析 event 唔好寫死「第 4 個 topic 一定係收款人」而忽略新格式。

## Smart Contract Result

Elasticsearch operations 索引同時收錄交易同 SCR。`type` 為 `normal` 係交易，`unsigned` 係 SCR。SCR 可以用 `originalTxHash` 連返原本交易。

今日例子：用戶交易 `53833cf1a5bb911ebdeb42f126b7c2a1926c36667672429db4a3af3cbc559935`

- function `claim`
- sender `erd17ljmaaluvqg9ad4tr2rfmag47junxmynfh59c2zz5g76yqheuwks0h3z30`
- receiver 係合約 `erd1qqqqqqqqqqqqqpgqeu0tkupaqr64h95jtnk7pnhjnjs4sn9l7y9smjl4n9`
- 交易 value **0**
- status success

對應 SCR `cb9dd5d75f7a8cbc441144605a8934f0ea2ea191b49774591235156f6a56ea6d`：

- sender 係上述合約
- receiver 係原本用戶
- value `16550840000000`，即 **0.00001655084 EGLD**
- data `@6f6b`，即 `@ok`
- `originalTxHash` 等於上面嗰筆 claim

另一個 transfers 列表例子 `a68dd9f46c0612a35d7e7bdc97df2d5e6f7fa018738da866544d8272574885a4`，type 係 `SmartContractResult`，由合約轉出 value `49208970000000`。

所以 EGLD 入帳唔可以只睇用戶簽名交易的 receiver 同 value。合約付出、退款、跨 shard 結果都可能係 SCR。入帳前仍要確認原本交易成功，並分清楚係用戶充值定係自己出金的退款。

合約亦可以用 SCR 轉 ESDT。今日 swap `cdbb7689132dd7d29d41608cddda7c6d16ded0f311611e84b2b7a154a25fc0b5` 的交易 value 係 0，其中一個 SCR 的 data 係 `MultiESDTNFTTransfer@...`，將代幣轉返用戶。ESDT 掃描都要包括 SCR，唔好只解析外層交易 data。

## 對 CEX 充提

1. 分開 EGLD 同各個 ESDT。ESDT 唔好用交易 value 判斷金額。
2. `ESDTTransfer` 的 receiver 通常就係收款人；`MultiESDTNFTTransfer` 要由 data 或 event 取出真正收款人。
3. 掃描要包括 SCR，入帳鍵用 SCR hash，並保留 `originalTxHash`。
4. 成功先入帳。官方建議從 logs 確認 ESDT 轉帳成功。
5. 按 hyperblock nonce 順序處理，處理同保存進度要一齊成功，避免重複入帳。
6. Supernova 之後 round 約 0.6 秒。舊的 6 秒假設要改。秒級時間戳唔好當塊 ID。
7. 地址係 `erd1`。同一個用戶喺其他鏈的 `0x` 唔好直接當 MultiversX 地址。

## 人話

MultiversX 好似一條有幾個分片的帳戶鏈。EGLD 係原生幣，ESDT 係上面的代幣。

轉 ESDT 時，交易上面的 value 通常係 0，因為金額寫喺附言 data。

有啲轉帳更易睇錯：交易寫住收款人係自己，真正收款人藏喺 data。

合約之後再俾錢，可能唔會再出現一筆用戶簽名交易，而係一張系統產生的結果單，叫 SCR。

## 面試短答

MultiversX 主網有 3 個 shard 加 metachain，地址係 `erd1`，EGLD 係 18 位小數。Supernova 喺 2026-09-10 之後 round 係 600ms。EGLD 直接轉帳睇 value。ESDT 轉帳 value 通常係 0，要解析 `ESDTTransfer` data 同 logs。`MultiESDTNFTTransfer` 的交易 receiver 係發送者，真正收款人喺 data。合約轉出的 EGLD 或 ESDT 可能只出現喺 SCR，要用 `originalTxHash` 連返原交易，並確認成功。

## 常見追問（連答案）

1. **交易 value 係 0，係咪冇轉資產？**
   答：唔係。ESDT 轉帳的 value 通常係 0。今日 FOXSY 例子 value 係 0，但 data 入面轉咗 1700 FOXSY。

2. **交易 receiver 等於 sender，係咪自轉？**
   答：唔一定。`MultiESDTNFTTransfer` 會將交易 receiver 設成發送者。今日例子真正收款人係另一個 `erd1` 地址。

3. **只掃 transactions，會唔會漏 EGLD 充值？**
   答：會。合約付出的 EGLD 可以只喺 SCR。今日 claim 交易 value 係 0，SCR 先轉出 0.00001655084 EGLD。

4. **SCR 入帳可唔可以只用原本交易 hash？**
   答：唔好只靠原交易 hash 做唯一鍵。一筆原交易可以有多個 SCR。用 SCR 自己的 hash，再記 `originalTxHash`。

5. **仲可唔可以當 6 秒一個 round？**
   答：唔好。官方寫 Supernova 將 round 由 6 秒改為 0.6 秒。今日設定同抽樣都係約 0.6 秒。

## 小練習（題目後即刻有參考答案）

**練習 1**：掃描規則係「value 大於 0 先當充值」。用戶用 `ESDTTransfer` 存 FOXSY。會唔會入帳？點改？

參考答案：會漏，因為 ESDT 轉帳 value 通常係 0。要解析 data 的 token 同金額，並用 logs 確認成功。

**練習 2**：規則係「交易 receiver 係交易所地址先入帳」。用戶用 `MultiESDTNFTTransfer` 轉 NFT 去交易所。交易 receiver 係用戶自己。會唔會入帳？

參考答案：會漏。要由 data 或 `MultiESDTNFTTransfer` event 取出真正 receiver，再判斷係咪交易所地址。

**練習 3**：用戶 call 合約 claim，交易 value 係 0，但合約用 SCR 轉 EGLD 去交易所充值地址。只掃簽名交易會點？

參考答案：會漏。要一併掃描 SCR，確認原交易成功，入帳鍵用 SCR hash。如果 SCR 係交易所自己出金的退款，唔好當作用戶充值。
