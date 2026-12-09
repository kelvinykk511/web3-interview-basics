# EIP-8045：排除已罰沒驗證者出塊，對 CEX 質押監控／proposer 名單

> 銜接：proposer 名單點樣預先鎖死，見 [eip7917-proposer-lookahead-cex.md](./eip7917-proposer-lookahead-cex.md)；質押產品嘅 slashing 風險見 [eth-staking-product-backend.md](./eth-staking-product-backend.md)。今日講 Glamsterdam 再改一步：計新名單時，**已經 slashed 嘅 validator 唔再入候選池**。佢哋以前仍然可能被抽中，但出嘅塊無效，結果就係 missed slot。

官方（以 2026-12-09 文件為準）：[EIP-8045](https://eips.ethereum.org/EIPS/eip-8045)、[EIP-7773 Hardfork Meta](https://eips.ethereum.org/EIPS/eip-7773)、[Gloas beacon-chain](https://ethereum.github.io/consensus-specs/specs/gloas/beacon-chain/)。**已列入 Glamsterdam Scheduled for Inclusion**（EIP 頁仍標 Last Call，deadline 2026-11-01）。依賴 **EIP-7917**（Fusaka 已上主網）。Sepolia 已於 **2026-10-06 13:53:36 UTC**（香港時間 21:53:36）激活；Hoodi 訂於 **2026-12-15 19:12:24 UTC**（epoch 143,616；香港時間 **2026-12-16 03:12:24**）。主網：EIP-7773 激活表未填；ethereum.org（2026-12-02）仍寫未定；ACDE **2026-12-03** 擬定目標 **2027-01-26**（epoch 505600），條件係 Hoodi 順利，**未鎖定**。

規格要點：

- 改共識函數 `get_beacon_proposer_indices`：候選由「該 epoch 嘅 active validators」改為「active **而且未 slashed**」。
- 過濾發生喺 shuffle **之前**。另一種設計係照用全部 active，抽中之後先踢走 slashed；EIP 揀咗事前過濾。兩者唔係逐格同一結果，但都係喺「active 且未 slashed」入面按餘額加權揀。
- 已經寫入 `proposer_lookahead` 嘅名單**唔會**因為之後有人被 slash 而重寫。EIP 測試要求：有 slashed validator 時仍然生得出完整 lookahead；slash **唔影響現有** lookahead。
- 共識規則向後不兼容，必須跟排定嘅網絡升級一齊激活。

點解以前唔過濾：slashed 嘅塊本身已經無效（`process_block` 會檢查 proposer 未 slashed）。但若果中途踢走佢，未來 proposer 序列會成條變，連 lookahead 窗口入面都變。7917 把未來名單預先寫入 state 之後，**事後** slash 唔會改已存嗰段，先可以安全地喺「下一次新計」時排除 slashed。

## 人話（從你熟的 CEX）

交易所排班表好似值班：有人已經被紀律處分、停咗權，但舊規則仍然把他寫入未來值班。佢到點都交唔到有效嘅班——塊會被協議判無效——於是嗰格空咗。大規模罰沒之後，好多格連續空，鏈變慢，若網絡本身又亂，恢復更難。

8045 唔係取消罰沒，亦唔係即刻把他從已貼出嚟嘅排班表撕走。做法係：**下一次補新嘅未來 epoch 時**，候選池唔再包括 slashed。已存喺 lookahead 入面、涵蓋當前 epoch 加下一個 epoch（約兩個 epoch，從本 epoch 開頭計約 **12.8 分鐘**）嘅格子，維持原樣。所以分叉生效，或者一次 slash 發生之後，**窗口入面已經排咗嘅 slashed proposer 仍可能令嗰格 missed**。新補上嘅再下一個 epoch 先唔會再抽中佢。

對 CEX 質押／節點，三個位：

- **自己嘅 validator 被 slash：** 佢會被強制退出，但喺已鎖定嘅 lookahead 入面仍可能掛住一個未來 slot。嗰格冇有效塊，唔好當節點宕機，亦唔好當 8045 冇生效。
- **監控 missed slot：** 大規模 slash 之後，missed slot 應該隨 lookahead 向前滾而減少，唔係同一秒歸零。對帳「漏塊」要分：missed slot 冇執行塊（同昨日 SLOTNUM 一樣），同掃鏈漏咗一個已存在嘅執行塊，係兩件事。
- **唔改入帳確認：** 排除 slashed 只減少「抽中一個出唔到有效塊嘅人」。最終性、充值確認深度冇變。名單上寫住邊個，仍然唔等於你筆出金會被包容。

Slashed 同「已退出」唔係同一個狀態。被 slash 之後仍然可以暫時留喺 active 集合，直到 exit 生效。過濾條件係 `slashed` 旗標，唔係「已經離開 active」。

## 面試短答

EIP-8045 列入 Glamsterdam（Sepolia 已激活，Hoodi 2026-12-15 19:12:24 UTC；主網目標 2027-01-26 未鎖定），依賴已上線嘅 EIP-7917。它改 `get_beacon_proposer_indices`，喺 shuffle 前剔走 slashed validator，令新計嘅 proposer 只來自 active 且未 slashed。以前 slashed 仍可被抽中，但塊無效，變成 missed slot；大規模罰沒後會拖慢鏈。因為 7917 已把名單寫入 `proposer_lookahead`，事後 slash 唔會改已存窗口，所以可以排除而唔搞亂已公布排班。CEX 要記住：已存 lookahead（約兩個 epoch）入面嘅 slashed proposer 唔會被追溯刪除；missed slot 唔等於掃鏈漏塊；呢條唔縮短充值確認。

## 常見追問（連答案）

**Q1：Slashed validator 出嘅塊而家係咪有效？8045 改咗有效性？**  
A：冇改有效性。`process_block` 早就拒絕 slashed proposer 嘅塊。8045 只改「邊個會被選中」，減少明知無效嘅值班。罰沒本身、強制退出、相關性罰款都唔係呢條 EIP 改嘅。

**Q2：點解要依賴 7917？**  
A：冇預先儲存嘅 lookahead 時，每次 slash 都可能令之後成條 proposer 序列重算，連短期未來都變。7917 把當前加下一個 epoch 嘅名單寫死喺 state。8045 只影響之後新填入 lookahead 嘅那一段，已存格子保持穩定。測試明確要求 slash 唔影響現有 `proposer_lookahead`。

**Q3：分叉一激活，所有已排嘅 slashed proposer 會唔會即刻消失？**  
A：唔會追溯改已存名單。窗口大約係兩個 epoch。已排入呢段嘅 slashed validator 仍可能被列為 proposer，嗰格仍會 missed。之後新補嘅 epoch 先用新過濾。

**Q4：自己台 validator 被 slash，監控見到佢仲係未來 proposer，點處理？**  
A：先對 beacon 狀態：`slashed`、exit epoch。若佢仲喺已存 lookahead，嗰格預期冇有效塊。唔好重啟去「補出塊」，亦唔好當 HA 切錯主。質押帳本：被 slash 要記罰沒同強制退出，唔好繼續當正常賺獎勵。

**Q5：可唔可以因為 missed slot 減少，就縮短充值確認？**  
A：唔可以。確認政策跟最終性（多數 `finalized`，或已啟用嘅 FCR `safe`），唔跟「proposer 係咪可能係 slashed」。知道邊個值班，唔等於塊已出，更唔等於不可逆。

## 小練習（題目 + 參考答案）

**題目：** Glamsterdam 生效後，營運見到一次 slash，未來排班表入面仲有嗰個 validator，於是判斷「8045 冇上線」。另一位同事見到兩個 slot 冇執行塊，準備重放充值掃描，並建議把確認數減半，因為「slashed 唔會再出塊」。問題喺邊？點改？

**參考答案：**

- **已存 lookahead 唔追溯刪：** 排班表仲有 slashed validator，只說明佢喺窗口被寫入之後先被 slash，或者仍喺舊窗口。要睇**之後新補**嘅 epoch 有冇再抽中佢，唔好用舊格子否定 8045。
- **Missed slot 冇執行塊：** slot 跳格唔等於掃鏈漏咗執行塊。用執行塊哈希／塊高檢查連續性，唔好因此重放充值。
- **唔好減確認：** 8045 減少無效 proposer，唔改變最終性。充值確認政策不變。
- **自己被 slash：** 記罰沒、強制退出；lookahead 入面殘留嘅職責唔會產出有效塊。
- **Playbook：** 對 CL 狀態睇 `slashed` 同 lookahead 窗口；EL／CL 一齊跟 Glamsterdam；告警分開「missed slot」同「索引器漏塊」。
