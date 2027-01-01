# Theta：同一個 0x 地址可以同時收 THETA 同 TFUEL，手續費只用 TFUEL

> 銜接：EVM 原生幣通常只有一種，例如 ETH。Theta 原生帳本同一個 `0x` 地址可以同時持有 THETA 同 TFUEL。一筆 Send 的每個 output 都有 `thetawei` 同 `tfuelwei` 兩個金額。手續費在獨立的 `fee` 欄，而且用 TFUEL 支付。如果只讀其中一個金額，或者把手續費當成轉帳，就會漏充值或記錯幣種。

來源（2027-01-01 讀取）：
- Theta 節點 `theta.GetTransaction` 返回 type、status、inputs、outputs 同 fee。
- [ThetaScan 交易頁](https://thetascan.io/)將 type 2 標為 Send。
- [theta-protocol-ledger tx.go](https://github.com/thetatoken/theta-protocol-ledger/blob/master/ledger/types/tx.go)：交易類型包括 CoinbaseTx（區塊獎勵）同 SendTx（轉帳）。1 THETA = 10^18 ThetaWei，1 TFUEL = 10^18 TFuelWei。

## 今日例子

2027-01-01 早上，公開 RPC `https://theta-bridge-rpc.thetatoken.org/rpc`，chain id `mainnet`。

THETA 轉帳 `0xc3dd8adf1b2ca90f0c9df1c069c8ef9583fe876b68af1db2662bc7852632d45d`：
- type 2，status `finalized`
- 區塊 37275438，2027-01-01 09:46:50 HKT
- 區塊 hash `0x6ac90747d1d05df0c7e382db35f292fca06e825a930b7ffc7d929cacee07fc65`
- from `0xf89d7b9c864f589bbf53a82105107622b35eaa40`，sequence 23885
- input：thetawei 24048245776660000000000，tfuelwei 300000000000000000
- output 去 `0xd738a5cf49a58c173850d6a01ac43cc1f2fa4286`：thetawei 24048245776660000000000，即 24048.24577666 THETA；tfuelwei 0
- fee：thetawei 0，tfuelwei 300000000000000000，即 0.3 TFUEL

TFUEL 轉帳 `0x468f4e29e170477bce9fe6ee2833501e6d11150824b76a9ca25d74ed22e6b18d`：
- type 2，status `finalized`
- 區塊 37275435，2027-01-01 09:46:32 HKT
- from `0xb9a9dc1c2f6303c162bfbbd9be73d5e5b0891a07`
- input tfuelwei 600000000000000000，即 0.6 TFUEL；thetawei 0
- output 去 `0xc9cfd00b3bccc4f41e2f276a578910e1f9e26361`：tfuelwei 300000000000000000，即 0.3 TFUEL；thetawei 0
- fee 0.3 TFUEL

多個 output 的 Send `0x75aeef42b3a2faccf49f19034a3dee47ea342bfdd72c3f066f4b0693d89b5894`，區塊 37275447：
- output 0 去 `0x3e4f469d3cae1cc0538bb3717bd5a1d295b625d6`，tfuelwei 2526258860908723140，即 2.52625886090872314 TFUEL
- output 1 去 `0x62a8fe5f12d5b5d622bc755aa44e7b65c08e5314`，tfuelwei 31763741139091276860，即 31.76374113909127686 TFUEL
- fee tfuelwei 3810000000000000000，即 3.81 TFUEL

## 掃描時容易錯的地方

- 同一個地址可以同時收到 THETA 同 TFUEL。每個 output 兩個金額都要看。
- 入帳金額用 output 的 coins，不要用 input。TFUEL 轉帳的 input 可以包含手續費。
- 手續費在 `fee`，用 TFUEL 支付，不會從 THETA 收款金額扣除。
- 只處理 type 2 Send。type 0 係 coinbase 區塊獎勵，可以有多個 TFUEL output，唔好當成用戶充值。
- 一筆 Send 可以有多個 output。唯一鍵用交易 hash 加 output 序號。
- `sequence` 類似帳戶序號，用來防止重放，唔係充值 memo。
- 地址雖然係 `0x`，但這是 Theta 原生帳本，唔好用 Ethereum 的 receipt 或 ERC-20 log 去掃原生 THETA／TFUEL。
- 等交易 status 係 `finalized`，再按交易所確認規則入帳。

## 面試短答

Theta 原生帳本一個地址有兩種原生幣：THETA 同 TFUEL。Send 交易的 output 同時帶 `thetawei` 同 `tfuelwei`。手續費另外記在 `fee`，用 TFUEL。充值掃描要看 type 2 的每個 output，分別判斷兩種幣，並用 hash 加 output 序號防重複。coinbase 獎勵唔好當成用戶充值。

## 常見追問

**問：地址係 0x，可唔可以直接用掃 ETH 的方法？**
答：唔好直接套用。地址外觀相似，但原生 THETA 同 TFUEL 在 Theta 帳本的 Send output 裡，唔係 Ethereum receipt，也唔係 ERC-20 Transfer log。

**問：轉 THETA 時，input 裡有 TFUEL，收款人係咪都收到 TFUEL？**
答：不一定。今日這筆 THETA 轉帳，input 有 0.3 TFUEL，用來付 fee；output 的 tfuelwei 係 0。收款人收到的是 24048.24577666 THETA。

**問：TFUEL 轉帳點解 input 係 0.6，output 係 0.3？**
答：input 包含轉出金額同手續費。收款人收到 output 的 0.3 TFUEL，另外 0.3 TFUEL 係 fee。

**問：一筆交易轉給兩個地址，點樣入帳？**
答：逐個 output 看地址同兩個幣種金額。唯一鍵用交易 hash 加 output 序號。

## 小練習

**題目：** Send `0xc3dd8adf…` 已 finalized。input 有 24048.24577666 THETA 同 0.3 TFUEL，output 去 `0xd738a5cf…` 的 thetawei 對應 24048.24577666 THETA，tfuelwei 係 0，fee 係 0.3 TFUEL。如果 `0xd738a5cf…` 係用戶充值地址，應該入邊種幣、幾多？

**參考答案：** 入 24048.24577666 THETA，唔入 TFUEL。output 的 tfuelwei 係 0，input 裡的 0.3 TFUEL 係手續費，由發送方支付。用交易 hash 加 output 序號防止重複入帳。
