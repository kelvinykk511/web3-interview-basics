# Dash：InstantSend 鎖輸入唔等於 ChainLock 鎖區塊；Platform 提返 L1 嘅 Asset Unlock 冇 inputs

> 銜接：你熟 BTC 嘅 UTXO、確認數同 reorg。Dash 都係 UTXO，主網普通付款地址以 `X` 開頭，P2SH 以 `7` 開頭。同 BTC 最大分別係兩層「鎖」：InstantSend 由 masternode quorum 鎖住交易輸入，令未入塊嘅雙花唔容易被挖走；ChainLock 鎖住某個高度嘅區塊，令呢個塊以下唔可以 reorg。另外，Dash Platform 提款返 L1 會出現一種冇 inputs 嘅交易（Asset Unlock，type 9），如果掃描器假設「有輸入先係付款」，就會漏。

來源（2026-12-24 讀取）：[Dash docs：InstantSend](https://docs.dash.org/en/stable/docs/core/guide/dash-features-instantsend.html)、[Dash docs：ChainLocks](https://docs.dash.org/en/stable/docs/core/guide/dash-features-chainlocks.html)、[Dash docs：Address Conversion](https://docs.dash.org/en/stable/docs/core/reference/transactions-address-conversion.html)、[Dash docs：Special Transactions](https://docs.dash.org/en/stable/docs/core/reference/transactions-special-transactions.html)。鏈上數據用 Dash Insight（insight.dash.org）。

## 基本參數

- 今日 Insight：高度約 **2593820**，protocol version **70242**，節點版本 **240006**（Dash Core 24）。
- 抽樣高度 2593619 到 2593819，共 200 個塊，時間跨度 30642 秒，平均約 **153 秒**一個塊（約 2.6 分鐘）。
- ChainLocks 由 block **1088640**（2019 年 6 月）開始生效。

## 兩層鎖

### InstantSend

- 網絡會自動嘗試將符合條件嘅交易升級做 InstantSend，發送錢包唔使特別要求。
- 輸入要符合其中一項先可以鎖：已經被 InstantSend 鎖住；所在區塊已有 ChainLock；或者達到確認數。主網普通交易要 **6** 個確認，挖礦／masternode 獎勵要 **100** 個確認。
- 鎖定過程喺 LLMQ quorum 入面完成，之後向全網廣播 `isdlock`。
- 交易要已鎖定，或者喺 mempool 逗留至少 10 分鐘（`WAIT_FOR_ISLOCK_TIMEOUT`），先會入 `getblocktemplate`。礦工仍可以自行打包其他交易。
- 自 Dash Core 23.1.9 起，provider transactions（ProRegTx、ProUpServTx、ProUpRegTx、ProUpRevTx，以及 24.0.0 新增嘅 shared masternode 交易）**永遠唔會**被 InstantSend 鎖。要等 ChainLock 或確認數。
- 文件：有 ChainLock 嘅區塊，優先過同佢衝突嘅 InstantSend lock。所以 InstantSend 鎖係「輸入已被指定俾呢筆交易」，唔等於「呢筆交易所在區塊已經唔可以 reorg」。

### ChainLock

- 每個高度揀一個大約 300–400 個 masternode 嘅 LLMQ。成員簽署佢喺該高度見到、延伸當前鏈嘅第一個塊。至少 **240** 個成員見到同一個塊，先可以產生 `clsig`。
- 節點收到有效 `clsig` 之後，必須拒絕同一高度其他塊同佢哋嘅後代。因此呢個塊以下嘅 reorg 變得不可能。
- 錯過 `clsig` 嘅節點，可以從之後區塊 coinbase（CbTx）入面嘅 ChainLock 簽名恢復。
- 如果塊入面有未鎖定交易，masternode 會先嘗試補鎖，先做 ChainLock。含有永不鎖定嘅 provider transaction 嘅塊，ChainLock 可能要等大約 10 分鐘。

## 地址

| 形式 | 意思 |
| --- | --- |
| `X…` | 主網 P2PKH，version byte `0x4c`，Base58Check |
| `7…` | 主網 P2SH，version byte `0x10` |
| `dash1k…` | Platform 地址，P2PKH hash 用 bech32m，HRP `dash`，type byte `0xb0` |
| `dash1s…` | Platform 地址，P2SH，type byte `0x80` |

- 今日抽樣最近 41 個塊，輸出地址前綴：`X` 1368 次，`7` 3 次，冇見到 `dash1`。
- P2SH 例子：交易 `dbd810db9b3abc4fa5a9d46c198893d8f67247dafe1ee3770ffd80da6a7fc637` 有輸出去 `7YSaxf6pd7SJ6aWMRy9xp5Jy2qLDBURU41` 同 `7pdAQC8U7HXRGChX1yE5R8PRzqT8EjKMMZ`。
- 文件：付去 Platform 地址會產生 version 2 asset lock。Version 2 asset lock 目前係 non-standard，主網錢包預設唔會咁樣廣播。提幣地址唔好把 `dash1…` 當成普通 `X` 地址直接轉。

## Asset Lock 同 Asset Unlock

- **Asset Lock（type 8）**：將 L1 嘅 DASH 鎖入 Platform credits。今日例子 `6d81926840b1ed779e69fb85f5f9c00a7d707c21be30e9fddb0f61797da7ead9`，輸出係 `OP_RETURN`，金額 126.77380480，冇普通收款地址。呢筆唔係用戶充值。
- **Asset Unlock（type 9）**：文件寫明 **冇 inputs**，用嚟將 Platform credits 提返 Dash L1。今日例子 `cdf7f7f2bf99e4b01d2e7b2d6d99f8f4fb515d0c8b6a6bfbf29698b7374601e2`，`vin` 0 個，輸出 0.05 DASH 去 `XbfsBvghkCjvk2q74KFKWEthkQPfgFH58C`。
- Version 2 asset unlock 嘅 TXID 計算會將最後 132 bytes 簽名資料當零，所以 Platform 重新簽名之後 TXID 唔變；完整序列化嘅 hash 叫 instance hash。Platform 目前仍然建立 version 1 提款。Version 1 永遠唔會被 InstantSend 鎖；version 2 可以。

今日抽樣 41 個塊共 311 筆交易，Insight 嘅 `txlock` 全部係 true。呢個欄位喺已入塊交易上唔足以分開「InstantSend 鎖」同「之後嘅 ChainLock」，所以上線判斷要用節點自己嘅 InstantSend／ChainLock 狀態，唔好只信 explorer 呢個布林值。

特殊類型抽樣見到：type 5（CbTx，coinbase）41、type 6（QcTx）4、type 8 有 4、type 9 有 2、type 2 有 1。

## 對 CEX 充提

1. **未入塊都可以有 InstantSend 鎖**，但鎖輸入唔等於區塊已 ChainLock。入帳政策要寫清楚：見到已驗證嘅 InstantSend 可以提早記「待確認」，可提現／可用餘額仍應等 ChainLock，或者等自己規定嘅確認數。
2. **ChainLock 之後**，該高度以下唔可以 reorg，比單純數確認更接近最終。
3. **獎勵輸出**要 100 個確認先符合 InstantSend 輸入條件。唔好用普通交易嘅 6 確認去套 coinbase。
4. **地址校驗**：主網收款接受 `X` 同 `7`。`7` 係 P2SH，可以收，但唔好當成格式錯誤。`dash1k`／`dash1s` 係 Platform 地址，唔好當普通 L1 提幣地址。
5. **掃描要包括 type 9**：Asset Unlock 冇 inputs，但輸出可以係普通 `X` 地址。如果用戶由 Platform 提返交易所充值地址，只睇「有 vin 嘅付款」會漏帳。入帳鍵仍然用 txid 加 vout。
6. **type 8 嘅 OP_RETURN** 唔係充值地址收款。

## 人話

BTC 入帳通常等幾個確認，因為後面嘅塊可能被重組。Dash 多咗兩把鎖。

InstantSend 似風控先凍結呢筆交易用到嘅輸入：其他人唔可以再用同一批輸入去做另一筆交易。但呢個唔代表包含佢嘅區塊已經唔可以換。

ChainLock 似結算完成通知：masternode 多數同意某個高度就係呢個塊之後，呢個塊以下唔可以 reorg。

另外，Platform 提款返主鏈嘅交易冇輸入，好似系統直接開一筆付款。收款地址仍然可以係交易所嘅 `X` 地址。

## 面試短答

Dash 係 UTXO 鏈，主網 P2PKH 地址以 `X` 開頭，P2SH 以 `7` 開頭，出塊大約 2.5 分鐘。InstantSend 由 masternode quorum 鎖交易輸入，可以喺入塊前發生，防止同一輸入被雙花，但唔等於區塊已最終。ChainLock 由至少 240 個 quorum 成員簽署某個高度嘅第一個塊，之後同一高度其他塊會被拒絕，該塊以下唔可以 reorg。CEX 可以將已驗證 InstantSend 當早期信號，可用餘額應等 ChainLock 或足夠確認。Platform 提返 L1 嘅 Asset Unlock（type 9）冇 inputs，掃描要照計佢嘅輸出；Asset Lock（type 8）常見係 OP_RETURN，唔係充值。

## 常見追問（連答案）

1. **InstantSend 同 0 確認有咩分別？**
   答：普通 0 確認只係交易喺 mempool，輸入仍可能被另一筆衝突交易花掉。InstantSend 鎖住輸入之後，衝突交易唔應該再被接受。但文件亦寫，有 ChainLock 嘅區塊優先過衝突嘅 InstantSend lock。所以 InstantSend 唔好講成「絕對最終」。

2. **點解 ChainLock 可以防 51% reorg？**
   答：因為決定邊個塊係該高度嘅塊，唔再只靠最長工作量鏈。quorum 對第一個見到嘅塊簽名，至少 240 個成員一致先成立。節點之後拒絕同一高度其他塊。

3. **Coinbase 點解要 100 確認先可以做 InstantSend 輸入？**
   答：文件列明主網 mining／masternode rewards 要 100 個確認，普通交易係 6 個。獎勵輸出成熟期更長。

4. **用戶提幣填 `7…`，係咪錯地址？**
   答：唔係。主網 `7` 係 P2SH。要校驗 checksum 同網絡，但唔好因為唔係 `X` 就拒絕。`dash1` 就唔同，嗰個係 Platform 地址。

5. **冇 inputs 嘅交易點解會有輸出？**
   答：Asset Unlock（type 9）係 Platform 將 credits 提返 L1，文件寫明冇 inputs。今日例子輸出 0.05 DASH 去一個 `X` 地址。如果嗰個地址係充值地址，就要入帳。

## 小練習（題目後即刻有參考答案）

**練習 1**：掃描器見到一筆去充值地址嘅交易，mempool 入面已有 InstantSend 鎖，但仲未入塊。可唔可以即刻加可用餘額？

參考答案：唔好即刻當可用。InstantSend 鎖住輸入，降低雙花風險，但唔等於 ChainLock。可以記做待確認；可用或可提現應等交易所在區塊有 ChainLock，或者等內部規定嘅確認數。

**練習 2**：用戶由 Dash Platform 提 0.05 DASH 去交易所 `X` 充值地址。掃描器只處理有 inputs 嘅交易。會唔會入帳？點改？

參考答案：唔會。呢類係 Asset Unlock，type 9，冇 inputs。要按交易類型或輸出掃描，凡係輸出去充值地址而且交易有效，就用 txid + vout 入帳。唔好將 type 8 Asset Lock 嘅 OP_RETURN 當成充值。

**練習 3**：提幣地址係 `7YSaxf6pd7SJ6aWMRy9xp5Jy2qLDBURU41`，同另一個係 `dash1krma5z3ttj75la4m93xcndna9ullamq9y5e9n5rs`。分別點處理？

參考答案：`7YSax…` 係主網 P2SH，格式可以接受，照常做出金地址校驗。`dash1k…` 係 DIP18 Platform 地址；付佢會走 asset lock，而且 version 2 asset lock 目前 non-standard。唔好當普通 `X` 地址直接轉，應拒絕或要求用戶改用 L1 地址。
