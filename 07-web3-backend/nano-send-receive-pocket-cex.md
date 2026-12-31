# Nano：send 確認咗，收款帳戶餘額都未必加咗

> 銜接：你熟 ETH 轉帳。ETH 一筆成功交易會同時扣發送方、加收款方。Nano 唔係咁。每個帳戶有自己一條 account-chain。付款係發送方寫一個 send block；收款方要自己再寫一個 receive block，筆錢先入佢嘅餘額。交易所如果只見到 send 已確認，就當用戶已充值，但自己未 pocket，帳上鏈上餘額會對唔上，之後亦可能漏咗未領取的款。

來源（2026-12-31 讀取）：
- [Nano integration basics](https://docs.nano.org/integration-guides/the-basics/)：Block lattice。每個帳戶有自己的 blockchain，只有私鑰持有人可以喺自己條鏈加 block。Send 同 Receive 係兩種動作。收款方唔使喺 send 當時在線。款項會一直保持 receivable，直到收款方建立 receive。送出之後，發送方不能撤回。
- 同一頁：1 nano = 10^30 raw。RPC 用 raw。地址而家以 `nano_` 開頭；舊版 `xrb_` 前綴可以互換。
- 同一頁：state block 的 `link`，send 時係收款帳戶公鑰；receive 時係對應 send block 的 hash。帳戶第一個 block 必須係收款，用來開戶。

## 今日例子

2026-12-31 早上，公開 RPC `https://rpc.nano.to`：Nano V28.2，network live。block count 約 227796175，cemented 約 227796165。

已完成的一對：

- Send `CA4AE5BE30EF6993A5A1FDBBAF8AC9478A8D888953BC0345A66C54633CBAD96B`
  - 帳戶 `nano_1btsd44qd4oauc7bmwjw6ter41ssi6i6causubau4im6cgisbcsqzyjro8cn`
  - subtype `send`，confirmed true，高度 712
  - 時間 2026-12-30 16:17:58 HKT
  - 金額 10000000000000000000000000000000 raw = 10 XNO
  - 發送後餘額 50 XNO
  - `link_as_account` = `nano_3hn3r6bnnmcy39gu6fgtisgnqh384gmt5mnh71a5xo4cb1d38ps16p8sg5c3`
- Receive `8CC7FCFD51D9E2BF82D00F3561DE97A11CA9733AC2F0A5914E8231B927DA9569`
  - 帳戶 `nano_3hn3r6bnnmcy39gu6fgtisgnqh384gmt5mnh71a5xo4cb1d38ps16p8sg5c3`
  - subtype `receive`，confirmed true，高度 128
  - 時間 2026-12-30 16:18:00 HKT，比 send 遲 2 秒
  - 金額 10 XNO
  - 收款後餘額 11.805113658 XNO
  - `link` = `CA4AE5BE30EF6993A5A1FDBBAF8AC9478A8D888953BC0345A66C54633CBAD96B`，即上面那個 send

未領取的例子：

- 帳戶 `nano_396sch48s3jmzq1bk31pxxpz64rn7joj38emj4ueypkb9p9mzrym34obze6c`
- `account_balance`：balance 1.382990937531093997540043096064 XNO，receivable 0.000224 XNO
- 三筆 confirmed send 仍在 receivable：
  - `7B34CFB32B92096EE9E84EE2D41E2294FCEBB560547457201D817FB7292399F8`，0.0001 XNO，2023-12-06 09:48:12 HKT
  - `B540E6C51903A1839BE7211F5B285692ED3BD9E5B104770D297B6ECF67DE0832`，0.000001 XNO，2026-03-13 08:10:59 HKT
  - `EAB1CC6B3B1DC0D41B27594E33E859F72C057F8D2D678E7D626992B3F43F308E`，0.000123 XNO，2023-12-06 09:48:31 HKT
- 0.0001 + 0.000001 + 0.000123 = 0.000224

## 掃描時容易錯的地方

- 見到 confirmed send，只代表發送方已經扣款，而且對方之後可以領。唔代表收款帳戶的 `balance` 已經增加。
- 交易所要自己掃描派俾用戶的地址的 receivable，再簽名發布 receive block。呢步叫 pocket。未 pocket 之前，錢唔喺可花餘額入面。
- 對帳時把 `balance` 同 `receivable` 分開。用戶充值可以喺 receive 確認、而且達到交易所確認規則之後先入帳；庫存就要知道仲有幾多未領。
- 用 send block hash 做唯一鍵，並連到之後的 receive。唔好把 send 同 receive 當成兩筆充值。
- receive 的 `link` 係 send hash，唔係對方地址。send 的 `link` 先係收款帳戶。
- `nano_` 同舊 `xrb_` 係同一帳戶的兩種前綴，唔好當成兩個地址。
- Nano 冇手續費。唔好用「扣咗 fee」去解釋金額差。
- 金額用整數 raw。1 XNO = 10^30 raw，唔好用浮點數。

## 面試短答

Nano 係 block lattice：每個帳戶自己一條鏈。一筆付款通常有兩個 block。發送方的 send 確認後，款項對收款方係 receivable，要收款方再發布 receive，餘額先增加。CEX 充值掃描要睇派俾用戶的地址有冇 receivable，並由交易所簽名 pocket。send 同對應 receive 係同一筆錢，用 send hash 去重。`account_balance` 的 balance 唔包括未領取的 receivable。

## 常見追問

**問：send 已經 confirmed，可唔可以直接幫用戶入帳？**
答：要先確認呢筆 send 的目的地係交易所派俾用戶的地址，而且交易所已經 pocket，或者至少把「已偵測、未領取」同「已入餘額」分開。只見到 confirmed send，收款帳戶餘額可能仍未增加。入帳規則仍要等交易所自己的確認要求。

**問：點樣知道有錢未領？**
答：對充值地址查 pending／receivable。`account_balance` 會分開回 balance 同 receivable。例子帳戶 balance 約 1.383 XNO，另外有 0.000224 XNO receivable，來自三筆已確認但未 receive 的 send。

**問：send hash 同 receive hash 唔同，會唔會入兩次？**
答：會，如果用各自的 block hash 當兩筆充值。receive 的 link 就係對應 send 的 hash。應該用 send hash 做這筆充值的唯一鍵。

**問：`nano_` 同 `xrb_` 係咪兩個網絡？**
答：唔係。官方寫明兩個前綴可以互換，係同一帳戶。節點而家回 `nano_`。

## 小練習

**題目：** 帳戶 `nano_396sch48…` 的 balance 約 1.383 XNO，receivable 0.000224 XNO。三筆 send 都係 confirmed。如果這是交易所充值地址，可唔可以把 0.000224 當成已經進入熱錢包可花餘額？

**參考答案：** 唔可以當成已經進入 `balance`。三筆 send 已確認，但收款方未寫 receive，所以仍係 receivable。可以記錄為已偵測、待 pocket，但可花鏈上餘額仍係 balance 那一欄。pocket 並確認 receive 之後，先按交易所規則入用戶帳。三筆要分別用各自的 send hash 識別，唔好合成一筆之後失去明細。
