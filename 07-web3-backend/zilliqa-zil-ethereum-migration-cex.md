# Zilliqa：ZIL 已由 Zilliqa 2 遷去 Ethereum ERC-20，claim 未開，decimals 由 12 變 18

> 銜接：交易所暫停一條鏈的充提，唔等於個幣消失。ZIL 在 2026-12-18 的最終硬分叉後，Zilliqa 2 已凍結。之後 ZIL 以 Ethereum 主網 ERC-20 存在，但持有人要自己 claim，幣唔會自動入錢包。交易所代用戶 claim。今日（2027-01-02）claim 仍未開，官方預計約 2027-01-04。

來源（2027-01-02 讀取）：
- [ZIL migration to Ethereum](https://www.zilliqa.com/zil-migration.md)
- [Exchange migration FAQ](https://www.zilliqa.com/ledger-incident/exchanges-faq/)，頁面寫 Last updated 23 December 2026
- [zil-2-l1 v1.1.1](https://github.com/Zilliqa/zil-2-l1/releases/tag/v1.1.1)
- Ethereum RPC `https://ethereum-rpc.publicnode.com`

## 今日核對

- 最終硬分叉：區塊 42,940,800，2026-12-18 19:40:52 UTC，即香港時間 2026-12-19 03:40:52。
- Zilliqa 2 已凍結：不再處理交易，也不再付質押獎勵。官方叫交易所不要再接受 Zilliqa 2 上的 ZIL 充值。
- 遷移比例 1:1。新 ERC-20 供應固定 210 億。
- 新 ZIL：`0xE733c80e930BB5E6430ed19d7f1D22CaEaFB9A0c`。鏈上 `decimals()` 返回 18，`symbol()` 係 ZIL，`totalSupply()` 係 21000000000。
- 2018 年舊 ERC-20 ZIL：`0x05f4a42e251f2d52b8ed15E9FEdAacFcEF1FAD27`。鏈上 `decimals()` 返回 12，供應約 135161326.84626657。唔好同新合約混用。
- Claim／escrow 合約：`0x2E669BAFbfcD5Ac83DD87C00430d4E3E9CAB4DdD`。官方寫不要向它轉 ZIL 或 ETH。它是 UUPS proxy，目前 implementation `0x110b75b55373d33354d830a913721b6587f131e2`。
- 今日查 escrow：`root()` 係 0，`outstanding()` 係 0，`paused()` 係 false。escrow 持有新 ZIL 21000000000。root 未設定時，Merkle proof claim 會因 RootNotSet 失敗。所以「合約未 pause」唔等於 claim 已開。
- 遷移名單 2026-12-21 公布，1,357,874 筆，合計 20,463,874,221.283906477523325943 ZIL。`snapshot.csv` 第一欄係帳戶 key，即 20-byte 地址的 keccak256，不是地址本身。金額按 Ethereum 的 18 位 wei。
- EVM（0x）地址的 ZIL，claim 後付回 Ethereum 上同一個地址。
- legacy `zil1` 地址沒有對應的 Ethereum key。如果把幣付去它的 0x 寫法，幣會遺失。交易所要先聯絡 Zilliqa，逐個地址證明控制權。
- 硬分叉時仍在智能合約裡的 ZIL，例如 Safe、PlunderSwap、WZIL，不在遷移名單，只能個案處理。
- 交易所庫存由交易所代用戶 claim。用戶在交易所的 ZIL，不需要自己去 claim portal。
- 橋接到 Ethereum 或 BNB Chain 的 bridged ZIL：X-Bridge 仍暫停，官方說會在 claim 開放前公布處理方法。
- Zilliqa Layer 2 on Ethereum 排在 2027 年，不是這次 claim。

## 掃描時容易錯的地方

- 不要再掃 Zilliqa 2 來給用戶入帳。鏈已凍結。
- 重新開放後，ZIL 充值看 Ethereum 上的新合約 `0xE733…9A0c`，decimals 用 18，不要用舊鏈的 12。
- 不要把 2018 年舊 ERC-20 `0x05f4…AD27` 當成這次遷移後的 ZIL。
- 不要把 snapshot 的 32-byte key 當成 Ethereum 地址。key = keccak256(20-byte address)。
- `zil1` 和它的 0x 寫法不是「同一個可在 Ethereum 收款的帳戶」。legacy 地址要走 ZKP 證明，並指定收款地址。
- claim 交易成功之前，不要把 escrow 裡的庫存當成已經可提的用戶餘額入帳。今日 root 仍是 0。
- 合約錢包裡的 ZIL 不在自動名單。

## 面試短答

Zilliqa 2 在 2026-12-18 最終硬分叉後凍結，ZIL 以 1:1 遷到 Ethereum ERC-20。新合約 decimals 是 18，舊 Zilliqa 和 2018 年舊 ERC-20 是 12。餘額記在公開 snapshot，但要 claim 才會到 Ethereum 地址。EVM 地址領回同一個 0x；legacy zil1 沒有 Ethereum 私鑰，不能把幣打去它的 0x 形式。交易所代用戶 claim，並在開放前不要接受 Zilliqa 2 充值。

## 常見追問

**問：snapshot 已經有餘額，可唔可以當已經到帳？**
答：不可以。官方寫明 ZIL 不會自己到錢包，要 claim。今日 escrow 的 Merkle root 仍是 0，claim 未開。

**問：用戶以前的充值地址是 zil1，可唔可以直接轉成 0x 去領？**
答：不可以直接這樣做。zil1 沒有對應的 Ethereum key，付去它的 0x 形式會遺失。要先和 Zilliqa 約定控制權證明。

**問：點樣分辨新舊 Ethereum ZIL？**
答：看合約地址和 decimals。新合約 `0xE733c80e930BB5E6430ed19d7f1D22CaEaFB9A0c` 是 18 位；2018 年舊合約 `0x05f4a42e251f2d52b8ed15E9FEdAacFcEF1FAD27` 是 12 位。

**問：交易所點樣幫用戶處理？**
答：列出硬分叉時持有 ZIL 的地址，並標明是 EVM 0x 還是 legacy zil1。EVM 地址由地址自己領，或由 guardian 用 claimFor 付回同一個地址。legacy 地址要另外證明控制權。用戶在交易所內的餘額由交易所處理。

## 小練習

**題目：** 後台見到一個舊 Zilliqa 充值地址係 `zil1...`，同時資料庫有它轉出來的 0x 寫法。claim 開放後，可唔可以把這筆 ZIL 領到那個 0x 地址？另外，如果用 12 位 decimals 去解讀新 ERC-20 的 Transfer 金額，會怎樣？

**參考答案：** 不可以把 legacy zil1 的 ZIL 領到它的 0x 寫法。那個 0x 沒有對應的 Ethereum 私鑰，幣會遺失，要先向 Zilliqa 證明控制權。新 ERC-20 是 18 位，用 12 位去解讀會把金額放大 10^6 倍。
