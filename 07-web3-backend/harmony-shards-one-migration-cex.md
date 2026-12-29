# Harmony：one1 同 0x 係同一個帳戶，但兩個 shard 的餘額要分開計；主網停咗之後 ONE 改做 Ethereum ERC-20

> 銜接：你見過 Sei、Injective、Cronos 同一個帳戶有兩種地址寫法。Harmony 都係咁：`one1` 係 bech32，`0x` 係同一組 20 bytes。另外佢有分片，每個 shard 有自己的塊同狀態。2026-09-10 之後主網已經停咗，ONE 遷移去 Ethereum 做 ERC-20。交易所要分清楚：舊鏈上的 ONE、快照資格、同而家 Ethereum 上的新合約，唔係同一條掃描路徑。

來源（2026-12-29 讀取）：
- [Harmony API](https://docs.harmony.one/home/developers/api)：RPC 前綴 `hmy`／`hmyv2`，亦支援大部分 `eth_`；`one1pdv9lrdwl0rg5vglh4xtyrv3wjk3wsqket7zxy` 等於 `0x0B585F8DaEfBC68a311FbD4cB20d9174aD174016`；交易多兩個欄位 `shardID`、`toShardID`。
- [Sending & Receiving](https://docs.harmony.one/home/general/ecosystem/wallets/browser-extensions-wallets/metamask-wallet/sending-and-receiving)：`one1` 同 `0x` 都可以收款；MetaMask 唔可以直接轉去 `one1`。
- [Sharding](https://docs.harmony.one/home/general/technology/sharding)：每個 shard 有自己的鏈同狀態；跨 shard 交易有 `shard_id` 同 `to_shard_id`。
- [Tokenomics](https://docs.harmony.one/home/general/technology/tokenomics.md)：ONE 有 18 位小數，最小單位叫 Atto。
- [migrate.country](https://migrate.country)：cutoff 係 shard 0 塊 93,623,067、shard 1 塊 95,882,100（2026-09-10 14:00:00 UTC）；門檻係 native claim 加 WONE 合共 1,000 ONE；頁面仍寫 Preview，金額同階段可能再改；Routing status 係 hold。
- [KuCoin 2026-10-14](https://www.kucoin.com/announcement/ph-kucoin-has-completed-the-token-migration-of-harmony-one)：託管 ONE 按 1:1 轉成 Ethereum ERC-20，之後唔再支援 Harmony 主網充提。
- [XT 2026-10-21](https://xtsupport.zendesk.com/hc/en-us/articles/63461991571225-XT-Announcement-on-the-Completion-of-the-Harmony-ONE-Token-Migration)：新合約 `0xFf74317E948695297acb79Cb2De06111F5Cc16b3`，只接受新合約充值。

## 今日鏈上抽樣

2026-12-29 約 09:56 HKT，公開 RPC 仍然答到，但 tip 停喺 2026-09-10：

- `hmyv2_getShardingStructure` 回兩個 shard：shard 0 `https://api.s0.t.hmny.io`，shard 1 `https://api.s1.t.hmny.io`。
- shard 0 tip 高度 93624315，時間 2026-09-10 22:41:43 HKT。
- shard 1 tip 高度 95883681，時間 2026-09-10 22:52:47 HKT。
- 兩個 shard 高度唔同，唔好用一邊的高度去追另一邊。
- 抽樣相隔 200 塊，平均大約 2 秒一塊。
- `eth_chainId` 係 `0x63564c40`，即 1666600000。

快照 cutoff 我對過塊時間：

- shard 0 塊 93623067：2026-09-10 22:00:00 HKT，hash `0x23572e11f6ef9afe4c27ab3102f15b99fd7277ae5f685ccaef0ae571fe7ee0b6`。
- shard 1 塊 95882100：2026-09-10 21:59:59 HKT，hash `0xf801577a5480175c05a63c8e4e5cf3d2623e1a01bdf176e16b46967405ae02ee`。
- cutoff 之後鏈仲出過塊，直到上面的 tip。所以「cutoff 之後、停鏈之前」的轉帳，唔好自動當入咗快照。

文件例子地址兩個 shard 餘額唔同：

- `one1pdv9lrdwl0rg5vglh4xtyrv3wjk3wsqket7zxy` 同 `0x0B585F8DaEfBC68a311FbD4cB20d9174aD174016`，喺 shard 0 用 `hmy_getBalance` 都係 `0x581b77f66e000`。
- `hmyv2_getBalance` 只收地址，唔好再傳 `latest`。
- shard 0 餘額 1,550,000,000,000,000 atto，即 0.00155 ONE。
- shard 1 餘額 4,000,000,000,001 atto，即 0.000004000000000001 ONE。
- 同一個帳戶，兩個 shard 的餘額要加埋先係總額。只掃 shard 0 會漏 shard 1。

同一筆交易有兩個 hash。shard 0 塊 93624315 的交易：

- Harmony hash `0xf4aab66b04c7a1d103e77cac87e7705c13f3fadc1bcce3b8f0883176f0f0b13b`
- ethHash `0x2118dd6912e9b459e2cca9794f47b2f41720d889317123ba2db93d38cdd96153`
- `hmy`／`hmyv2` 查任何一個 hash，回傳的 `hash` 係 Harmony hash，地址係 `one1`。
- `eth_getTransactionByHash` 查任何一個 hash，回傳的 `hash` 係 ethHash，地址係 `0x`。收款 `one1m86tzdh3rs3hgt742hhsre5kxr4rx4jvts0cud` 對應 `0xd9f4b136f11c23742fd555ef01e69630ea33564c`。
- 呢筆 value 係 0，係合約呼叫，唔係 ONE 轉帳。
- receipt status 成功係 1。對帳要用 shard、塊高、同一個 hash 家族，唔好把兩個 hash 當成兩筆充值。

## 遷移之後點樣睇 ONE

Ethereum 上新合約 `0xFf74317E948695297acb79Cb2De06111F5Cc16b3`，今日 `eth_call`：

- name `Harmony`
- symbol `ONE`
- decimals 18
- totalSupply 26,271,000,000 ONE

呢個係合約總供應，唔等於每個持有人已經收到空投。migrate.country 今日仍然寫 Preview，Routing status 係 hold。自動分配有 1,000 ONE 門檻，舊錢包可能要另外簽名確認。交易所內部帳如果已經按公告 1:1 轉咗，同鏈上空投有冇到某個地址，係兩件事。

而家用戶充值 ONE，應該走 Ethereum 上呢個 ERC-20，唔好再開 Harmony 主網充值地址。舊 `one1` 地址唔好直接當成 Ethereum 充值地址派俾用戶；就算 20 bytes 相同，鏈同資產都已經換咗。

## 面試短答

Harmony 的 `one1` 同 `0x` 係同一個帳戶。主網有 shard 0 同 shard 1，餘額分開。掃描要兩個 shard 都睇，並統一 hash：`hmy` 回 Harmony hash，`eth_` 回 ethHash。2026-09-10 快照之後主網停產，ONE 遷移到 Ethereum ERC-20 `0xFf74317E948695297acb79Cb2De06111F5Cc16b3`。CEX 而家應掃呢個合約的 Transfer，唔好再把舊主網入帳當成可提的原生 ONE。快照門檻、預覽狀態同交易所內部轉換要分開核對。

## 常見追問

**問：用戶俾 `one1` 地址，提現系統只識 `0x`，點做？**
答：兩者係同一個 20-byte 帳戶，可以互換。但要先確認而家提現網絡係 Ethereum ERC-20，定舊 Harmony。網絡唔啱，地址格式啱都唔可以出。

**問：只接 shard 0 的 RPC 得唔得？**
答：唔得。`hmyv2_getShardingStructure` 顯示兩個 shard。例子地址喺 shard 0 有 0.00155 ONE，shard 1 有約 0.000004 ONE。只查一邊會少計。

**問：同一個 hash 查兩次，點解回傳唔同？**
答：唔係兩筆交易。`hmy` 系列回 Harmony hash 同 `one1`；`eth_` 系列回 ethHash 同 `0x`。入帳鍵要正規化。

**問：cutoff 之後仲有塊，嗰啲充值計唔計？**
答：唔好自動計入快照。cutoff 係 shard 0 的 93623067 同 shard 1 的 95882100，之後 tip 仲去到 93624315 同 95883681。之後的轉帳要按遷移規則人工核對。

## 小練習

**題目：** 用戶話佢向舊 Harmony 地址充咗 ONE，並提供 ethHash。掃描器只查 shard 0，而且用 `eth_getTransactionByHash` 見到另一個 hash，就當係兩筆。另外佢要求把舊 `one1` 地址直接用嚟收而家的 ONE。點處理？

**參考答案：** 先確認交易喺邊個 shard，兩個 shard 都要查。兩個 hash 係同一筆交易的兩種表示，唔好入兩次帳。如果交易喺 cutoff 之後，唔好自動當快照餘額。而家 ONE 充提應走 Ethereum 合約 `0xFf74317E948695297acb79Cb2De06111F5Cc16b3`，唔好把舊 Harmony 地址直接派做新充值地址。交易所內部如果已 1:1 轉換託管餘額，要同鏈上空投狀態分開對帳。
