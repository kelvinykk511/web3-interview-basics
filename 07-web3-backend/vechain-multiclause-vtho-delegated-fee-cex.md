# VeChainThor：VET 同 VTHO 分開；一筆交易可以有多個 clause；nonce 唔係 Ethereum 帳戶序號

> 銜接：你熟 EVM 掃描，通常一筆交易一個 `to`、一個 `value`，nonce 係帳戶已發出交易數，gas 由發送者用原生幣付。VeChainThor 地址都係 `0x`，但交易模型唔同。原生價值幣係 VET，手續費幣係 VTHO。一筆交易可以帶多個 clause。交易 nonce 由發送者自訂，唔係帳戶序號。手續費亦可以由另一個地址代付。

來源（2026-12-25 讀取）：[Transaction Model](https://docs.vechain.org/core-concepts/transactions/transaction-model)、[Clauses](https://docs.vechain.org/core-concepts/transactions/meta-transaction-features/clauses-multi-task-transaction)、[Transaction Uniqueness](https://docs.vechain.org/core-concepts/transactions/meta-transaction-features/transaction-uniqueness)、[Fee Delegation](https://docs.vechain.org/core-concepts/transactions/meta-transaction-features/fee-delegation)、[VTHO](https://docs.vechain.org/introduction-to-vechain/dual-token-economic-model/vethor-vtho)、[Blocks](https://docs.vechain.org/core-concepts/blocks)。鏈上數據用 `https://mainnet.vechain.org`。

## 基本參數

- 官方寫平均約 **10 秒**一個塊。今日抽樣高度 26762964 往前 200 塊，平均 **10.0 秒**。
- 今日約 10:10 HKT：best 高度 **26763164**，`isFinalized` 為 false。`/blocks/finalized` 高度 **26762760**，`isFinalized` 為 true。相差 **404** 塊、**4040** 秒，約 **67 分鐘**。呢個係當時差距，唔係固定確認數。
- 官方：VIP-220 之後，已取得 finality 嘅塊有絕對安全保證，唔會再被改寫或移除。入帳大額應跟 finalized，唔好只因為塊已經出現就當最終。
- 抽樣交易 `chainTag` 係 **74**。官方定義 chainTag 係 genesis block ID 最後一個 byte，用嚟防止跨鏈重放。
- 2025 年 12 月 Hayabusa 將共識由 KYC 門檻嘅 Proof of Authority 轉為公開 Delegated Proof of Stake。官方其後亦寫，Hayabusa 之後新 VTHO 按鎖定 VET 產生，唔再係單純持有 VET 就產生。

## 兩個幣

- **VET**：原生價值。轉帳出現喺 receipt 的 `outputs[].transfers`，唔係 ERC-20 `Transfer` log。
- **VTHO**：手續費。官方列為 VIP-180，合約地址 `0x0000000000000000000000000000456e65726779`，18 位小數。VIP-180 同 ERC-20 相容，所以 VTHO 轉帳會有同 ERC-20 一樣的 `Transfer` topic `0xddf252ad…`。
- 用戶存 VTHO 入交易所，要掃呢個合約的 `Transfer`，唔好當原生 VET。
- 出金 gas 要準備 VTHO，唔好以為熱錢包有 VET 就付得到手續費。

## 多 clause

官方：`Clauses` 係陣列，每個 clause 有 `To`、`Value`、`Data`。同一筆交易可以送多個 payload 去唔同收款人。clause 按順序執行，而且係原子：全部成功，或者全部失敗。

Receipt 的 `outputs` 同 clause 一一對應。每個 output 可以有 `transfers`（VET）同 `events`（合約事件）。

今日例子 `0x3855d345c9e00107de4de9333c688b628a8c592b8becdb43fe283891672c265f`，高度 26762939：

- origin `0xa5a5b3bbce360f7430514ae9b25c4d0ba0254770`
- **4** 個 clause，receipt **4** 個 output，`reverted` 為 false
- clause 2 的 `value` 係 `0x1f447018f8239548a`，即發送者轉 VET 入合約
- output 3 有一筆內部 VET transfer：`0xd943b2acf4b115c233d70fb1b3eaf5134eb2ca61` → origin，金額 `0xccba6cb03f1f`，約 **0.000225101059473183 VET**。呢筆唔係 clause 自己的 `value` 欄直接寫住的對外轉帳，而係執行結果。

另一筆 `0xad5bfe427fd8cc8aed1ff26d97595c306eaaf23516806ac7b1e67c782bbbd550` 有 **6** 個 clause。其中 output 3 有 VTHO 合約 `Transfer`，output 5 亦有。只睇第一個 clause 會漏。

所以充值掃描要逐個 output 睇 `transfers`，同埋逐個 event 睇係咪 VTHO 或其他 VIP-180。入帳鍵至少用 tx id 加 clause index，內部 transfer 再加序號，避免同一 tx 多筆入帳互相覆蓋。

## 代付手續費

官方有兩種：合約層的 Multi-Party Payment，同交易層的 Designated Gas Payer（VIP-191）。VIP-191 要將 reserved features 設為 1。

今日例子 `0x6943c98f5a555ae5738c1ad9135aba83c35e60a59b595ad96345c953651992f8`，高度 26762964：

- origin `0xf9cb5e0e69cb0280eeae2c5a1caa2cade31f6d89`
- delegator `0xf9563630616fe66c57a9aad3364738b1c84b45d1`
- receipt `gasPayer` 等於 delegator，唔等於 origin
- 一個 clause，轉 **0.01 VET**（`0x2386f26fc10000`）去 `0x9a4f871f547e63b34bdb14cd372cd85787da3ede`
- `expiration` 32，`type` 0

對帳時，VET 由 origin 轉出，VTHO 由 gas payer 支付。唔好用 gas payer 當充值來源，亦唔好因為 origin 冇扣 VTHO 就當交易異常。

## nonce 唔係序號

官方比較：Ethereum 用帳戶 nonce，同一帳戶的交易要按序號執行。VeChain 的交易 nonce 係發送者決定的 64-bit 數，用來令交易內容唔同，從而令 tx id 唯一。重放檢查係睇 tx id 用過未。如果要規定先後，用 `DependsOn` 指向另一筆交易 id。

所以上面代付例子的 nonce 係 `0xbc614e`。另一筆代付 `0xeb45993b…` nonce 係 `0x66b7712fa085`。呢啲唔好當成「呢個地址已經發咗第幾筆」。

CEX 熱錢包如果照 Ethereum 方式分配連續 nonce，會理解錯 VeChain。VeChain 可以並行廣播多筆，只要 tx id 唔重複。要保證順序先設 `DependsOn`。

`BlockRef` 加 `Expiration` 決定交易可以喺邊段高度被打包。過咗就唔會再入塊，唔好無限期當 pending。

## 地址

地址格式係 `0x` 加 20 bytes，同 Ethereum 一樣。同一個 `0x` 可以同時出現喺 Ethereum 同 VeChain，但係兩條鏈、兩份餘額。提幣要靠網絡選擇，唔可以只靠地址外形判斷。

## 對 CEX 充提

1. 分開 VET 同 VTHO 科目。VET 睇 receipt `transfers`；VTHO 睇 energy 合約 `Transfer`。
2. 逐個 clause／output 掃描，唔好只睇第一個。
3. 內部 VET transfer 都要入掃描結果，並確認 receipt 冇 reverted。
4. 代付時來源係 origin，手續費支付者係 `gasPayer`／delegator。
5. 唔好用 Ethereum nonce 模型管理 VeChain 出金。
6. 大額入帳跟 `/blocks/finalized`。今日 finalized 落後 best 大約 67 分鐘，門檻要按當時差距，唔好寫死一個確認數。
7. `0x` 地址要標明網絡係 VeChain。

## 人話

VeChain 地址睇落似 Ethereum，但入面有兩個幣：VET 係資產，VTHO 係油費。

一筆交易唔一定只轉一次。佢可以有幾個 clause，好似一張單入面有幾行轉帳。Receipt 會按行俾結果，有啲 VET 係合約內部再轉出嚟。

有時簽名的人同俾油費的人唔係同一個。

Ethereum 的 nonce 係排隊號碼。VeChain 的 nonce 只係令每筆交易唔重複，唔代表排隊。

## 面試短答

VeChainThor 地址係 `0x`，平均約 10 秒一塊。VET 係原生資產，VTHO 係 VIP-180 手續費幣，合約 `0x0000000000000000000000000000456e65726779`。一筆交易有多個 clause，receipt 的 outputs 逐個對應，VET 轉帳喺 `transfers`，VTHO 轉帳係 energy 合約的 `Transfer`。手續費可以由 delegator 代付，所以 origin 可以唔等於 gasPayer。交易 nonce 唔係帳戶序號；順序用 `DependsOn`。交易仲有 blockRef 同 expiration。最終性可以睇 finalized 塊，唔好把剛出的塊當不可逆。

## 常見追問（連答案）

1. **只掃 VET transfers，會唔會漏 VTHO 充值？**
   答：會。VTHO 係 VIP-180，轉帳記喺 energy 合約事件，唔喺原生 `transfers`。

2. **一筆交易有 4 個 clause，可唔可以只入第一個？**
   答：唔可以。官方話 clause 可以送去唔同收款人。今日例子 receipt 有 4 個 output，後面 output 先有轉返 origin 的內部 VET。

3. **delegator 轉咗手續費，係咪即係佢充值？**
   答：唔係。今日例子 origin 轉出 0.01 VET，delegator 只係 gasPayer。充值來源睇實際轉出資產的地址。

4. **nonce 跳號係咪代表漏交易？**
   答：唔好咁判斷。VeChain nonce 由發送者自訂，唔係連續帳戶序號。漏掃要按塊高同 tx id，唔好按 nonce 連續性。

5. **塊已經出咗，可唔可以即刻當最終？**
   答：唔好。今日 10:10 HKT，best 26763164 未 finalized，finalized 係 26762760，相差 404 塊。官方話取得 finality 之後先有絕對安全保證。

## 小練習（題目後即刻有參考答案）

**練習 1**：掃描只讀每筆交易第一個 clause 的 `value`。一筆交易有 6 個 clause，其中後面先有轉去交易所地址的 VET。會唔會入帳？點改？

參考答案：會漏。要讀 receipt 全部 `outputs`，逐個睇 `transfers`，並確認 `reverted` 為 false。入帳鍵用 tx id 加 clause index，內部多筆再加 transfer 序號。

**練習 2**：用戶轉 VTHO 去交易所。掃描只收集 receipt `transfers`。會唔會見到？

參考答案：唔會。`transfers` 係 VET。VTHO 要睇合約 `0x0000000000000000000000000000456e65726779` 的 `Transfer` 事件。

**練習 3**：熱錢包出金程式按 Ethereum 方式，下一筆 nonce 必須等於上一筆加一。喺 VeChain 應唔應該咁做？

參考答案：唔應該照搬。VeChain nonce 唔係帳戶序號。用唯一 tx id 防止重放；如果業務要規定先後，用 `DependsOn`。同時檢查 blockRef 同 expiration，過期交易唔好一直當 pending。
