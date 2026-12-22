# Tezos：帳戶模型，新地址要付 allocation burn，未 reveal 嘅地址唔可以轉出，對 CEX 充提／歸集

> 銜接：你熟 EVM 嘅帳戶模型（地址、餘額、nonce）。Tezos 都係帳戶模型，原生幣係 tez（XTZ），1 tez = 1,000,000 mutez。同 EVM 最大分別係：普通用戶地址（implicit account）第一次收到 tez 時，發送方要額外燒一筆 **allocation fee**；而且一個地址喺第一次向外發出操作之前，鏈上未記錄佢嘅公鑰（**未 reveal**），所以新充值地址要先 reveal，先可以歸集或者提幣。

來源（2026-12-22 讀取）：[Octez 文件：Accounts and addresses](https://tezos.gitlab.io/active/accounts.html)、[Tezos 文件：Accounts and addresses](https://docs.tezos.com/architecture/accounts)、[Nomadic Labs：Tallinn is Live](https://research-development.nomadic-labs.com/tallinn-is-live.html)、[Tezos Spotlight：Ushuaia is Live](https://spotlight.tezos.com/ushuaia-is-live/)、[Tezos Agora：Ushuaia2 is live](https://forum.tezosagora.org/t/ushuaia2-is-live-what-changed-and-what-to-check/7279)、[Tezos Stack Exchange：implicit account allocation](https://tezos.stackexchange.com/a/903)。鏈上數據用 TzKT API（api.tzkt.io）同 TzKT 公共 RPC。

## 基本參數

- 出塊：Tallinn（2026-01-24 啟用）將 L1 出塊由 8 秒縮短到 **6 秒**；Nomadic Labs 寫 L1 最終性（兩個塊）約 **12 秒**。
- 今日抽樣最近 200 個塊（level 16344973–16345172），時間跨度 1194 秒，平均 **6.0 秒**一個塊。
- 今日高度：約 **16345311**（10:16 HKT）。
- 現時協議：第 26 號協議，hash 開頭 \`PtUSHuai\`，由 level **16046689**（2026-12-01 09:12 HKT）開始。Nomadic Labs 喺 Agora 寫，呢個係 **Ushuaia2**，經 user-activated upgrade 啟用，冇加新功能，係將 17 個安全問題嘅修補寫入協議。之前 Ushuaia 喺 2026-06-30 啟用。
- 協議常數（今日 RPC）：\`origination_size = 257\`，\`cost_per_byte = 250\` mutez。

## 地址種類

| 前綴 | 種類 |
| --- | --- |
| \`tz1\` | 用戶地址，Ed25519 |
| \`tz2\` | 用戶地址，secp256k1 |
| \`tz3\` | 用戶地址，P-256 |
| \`tz4\` | 用戶地址，BLS（可做原生多重簽名） |
| \`KT1\` | 智能合約（originated account） |
| \`sr1\` | Smart Rollup，唔係可以存 tez 嘅帳戶 |

- Octez 文件：轉帳去一個從未喺鏈上出現過嘅用戶地址都會成功，所以叫 implicit account。
- 所有用戶地址都係 20 bytes，只係簽名方案唔同。

## Allocation burn（開戶費）

- 當轉帳令一個未分配（或者已經清空）嘅用戶地址有餘額，發送方要燒 storage 費用。
- 計算：\`origination_size 257 × cost_per_byte 250 mutez = 64,250 mutez = 0.06425 tez\`。
- 今日抽樣 level 16340000–16343197 之間 10,000 筆交易，有 **319** 筆帶 allocation fee，全部都係 **64,250** mutez。例子：\`ooAYUYB2E8C5XzVUDY385G4iqMRzzv2Yt5628gsBFi78h9Zrokk\`，轉去一個 TzKT 標示為「Exchange 10」嘅 \`tz1\` 地址，allocation fee 64,250。
- 呢筆係 burn（銷毀），唔係俾 baker 嘅 fee。發送方要將 \`storage_limit\` 設到至少 257，否則操作會失敗。
- Tezos Stack Exchange 舊答案（2019 年，protocol 003 時期）講：用戶地址餘額返到零時會被刪除，再收款要重新付 allocation；當時未有退款。呢點係舊資料，今日冇喺鏈上重新驗證，但設計上要預期「清空地址之後再收錢」可能再觸發 allocation。

## Reveal

- Tezos 文件：用戶地址喺第一次發出交易之前係 **unrevealed**；可以收 tez，但部分服務（例如 indexer）可能睇唔到佢。
- Reveal 係將地址對應嘅公鑰寫上鏈。可以專門發一個 reveal 操作，亦可以由該地址發出任何交易時一併完成。
- 今日例子：reveal 操作 \`opFqFnW8P7nPwKhjGQSM4zvTZJ4xMYxKeY6ZssE3Ffm6S2CVC9o\`（level 16344231），sender \`tz1Ng6…USihi\`，公開 \`edpk…\` 公鑰。

## 內部轉帳同 KT1

- 合約（\`KT1\`）可以喺執行期間再轉 tez 去其他地址，呢啲叫 internal operations。
- 今日例子：交易 \`ooDNnP23nQRM1j4oYje4YPkDeC53dA9asKx5eyAhR3KUVeb4qxE\`（level 16344015），發起人 \`tz2EGA…uwf1\`，入面合約 \`KT1XaC…kj1E\` 轉 4,950,000 mutez 去 \`tz1god…pBB\`，同一個操作組入面仲有其他內部轉帳。
- 轉 tez 去 \`KT1\` 係呼叫合約。合約如果唔接受呢種呼叫，交易會失敗。今日例子：\`ooskiLrUzYegpYNg977cHunHtEjSR89CgyT1ePJGKbAEca37iz8\`，帶 10,980,000 mutez 去 \`KT1Hb4…atLdY\`，狀態 failed，錯誤 \`script_rejected\`。

## 對 CEX 充提

1. **充值掃描要包括內部轉帳**：只睇頂層交易嘅 \`target\`，會漏咗合約轉入充值地址嘅 tez。入帳鍵唔可以只用 operation hash，因為一個操作組可以有多筆內部轉帳；要用 operation hash 加內部序號（例如 TzKT 嘅 \`nonce\`）。
2. **新充值地址要預算 allocation**：如果交易所派一個從未用過嘅地址，用戶第一筆充值要付 0.06425 tez allocation，由用戶嗰邊燒。用戶錢包如果 \`storage_limit\` 唔夠，充值會失敗。
3. **歸集前檢查 reveal**：新地址第一次轉出之前要 reveal 公鑰。可以單獨 reveal，或者確保第一次轉出流程會處理 reveal。
4. **提幣地址校驗**：接受 \`tz1\`／\`tz2\`／\`tz3\`／\`tz4\`。用戶填 \`KT1\` 時要提示：轉去合約可能因為合約拒絕而失敗。\`sr1\` 唔係存 tez 嘅帳戶，應拒絕。
5. **操作狀態**：交易可以入塊但狀態係 failed（例如上面 \`script_rejected\`）。只有 \`applied\` 先算成功。
6. **計數器**：Tezos 每個地址用 counter 排序操作，作用類似 EVM nonce；熱錢包出金要自己管理 counter。

## 人話（從你熟的 CEX）

你識 EVM：地址一生成就可以收錢，唔使開戶。Tezos 有少少似「第一次開戶要俾按金」：一個新 \`tz1\` 地址第一次收到 tez，付款嗰個人要額外燒 0.06425 tez。

另外，新地址好似「未登記身份證」。佢可以收錢，但未將公鑰寫上鏈之前，唔可以用佢簽名轉出。所以交易所新開嘅充值地址，歸集之前要先做 reveal。

仲有，錢可以經合約轉入充值地址。如果只睇用戶直接發出嘅交易，就會漏咗呢啲「經合約轉入」嘅充值。

## 面試短答

Tezos 係帳戶模型，原生幣 XTZ。用戶地址係 \`tz1\`／\`tz2\`／\`tz3\`／\`tz4\`，合約係 \`KT1\`。Tallinn 之後約 6 秒一個塊，官方講兩個塊約 12 秒最終性。新用戶地址第一次收到 tez，發送方要燒 allocation fee，今日係 257 × 250 mutez = 0.06425 tez。用戶地址第一次向外操作前未 reveal 公鑰，可以收款但不能轉出。CEX 充值掃描要包括合約產生嘅內部轉帳，並以 applied 狀態為準；歸集前要處理 reveal；提幣去 \`KT1\` 可能因合約拒絕而失敗。

## 常見追問（連答案）

1. **Allocation fee 同交易手續費有咩分別？**
   答：手續費（baker fee）係俾出塊者；allocation fee 係 burn，銷毀，用嚟支付喺鏈上狀態保存帳戶嘅成本。今日金額係 0.06425 tez。

2. **用戶轉 0.05 XTZ 去一個新充值地址，會點？**
   答：如果該地址需要 allocation，發送方要額外燒 0.06425 tez，而且 \`storage_limit\` 要至少 257。唔代表 0.05 一定失敗，但錢包如果冇預留 storage limit，操作會失敗。交易所應喺充值說明提醒。

3. **點解新充值地址收到錢，但歸集交易失敗？**
   答：可能未 reveal。地址未公開公鑰之前，唔可以驗證佢嘅簽名。先 reveal，再轉出。

4. **只掃頂層 transaction 會漏咩？**
   答：會漏合約內部轉帳。例如今日 \`ooDNnP…qxE\`，頂層發起人係 \`tz2EGA…\`，但實際轉 4,950,000 mutez 去 \`tz1god…\` 嘅係合約 \`KT1XaC…\`。

5. **用戶提幣填 KT1，可唔可以直接照轉？**
   答：唔好當普通地址。轉去 KT1 係呼叫合約，合約可以拒絕，交易 failed，tez 唔會轉到。應提示用戶確認，或者按風控規則處理。

## 小練習（題目後即刻有參考答案）

**練習 1**：掃描器只處理每個 operation group 入面頂層 transaction 嘅 target。用戶經合約收款，合約再轉 4.95 XTZ 去佢嘅充值地址。會唔會入帳？點改？

參考答案：唔會，因為頂層 target 係合約，唔係充值地址。要同時掃描 internal operations，搵 target 係充值地址而且狀態 applied 嘅轉帳；入帳鍵用 operation hash 加內部 nonce，避免同一操作組多筆轉帳互相覆蓋。

**練習 2**：新派發嘅充值地址 \`tz1…\` 收到第一筆充值，之後歸集失敗。列出兩個要檢查嘅原因。

參考答案：一，地址未 reveal，要先公開公鑰。二，如果之後地址被清空，再收款可能再涉及 allocation；歸集交易本身亦要檢查 counter、fee 同餘額是否足夠付手續費。今日未重新驗證清空後是否一定再收 allocation，所以上線前要用測試網確認。

**練習 3**：用戶提 XTZ，地址係 \`KT1Hb4pGSB7k9QmW7NPjBd4D18njqh4atLdY\`。點處理？

參考答案：呢個係合約地址。轉帳會變成合約呼叫，合約可以拒絕；今日就有帶金額去呢個地址而 failed、錯誤 \`script_rejected\` 嘅交易。應提示用戶確認地址類型，唔好假設一定成功；如果產品唔支援提去合約，就拒絕並說明。
