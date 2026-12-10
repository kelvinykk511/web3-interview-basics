# EIP-8282：Builder 執行請求，對 CEX builder 質押／託管資金鎖定風險

> 銜接：ePBS 入面 builder 係新嘅質押角色，見 [eip7732-epbs-cex-inclusion.md](./eip7732-epbs-cex-inclusion.md)；EL 觸發 validator 退出嘅請求合約見 [eip7002-el-triggerable-withdrawals.md](./eip7002-el-triggerable-withdrawals.md)；部署用嘅 CREATE2 factory 見 [eip7997-deterministic-factory-cex.md](./eip7997-deterministic-factory-cex.md)。今日講 Glamsterdam 再加兩個 predeploy：**builder 專用嘅存款／加注合約同退出合約**。重點係：builder 錢如果打錯合約或者填錯 credential，**本金會永久鎖死**。

官方（以 2026-12-10 文件為準）：[EIP-8282](https://eips.ethereum.org/EIPS/eip-8282)、[EIP-7773 Hardfork Meta](https://eips.ethereum.org/EIPS/eip-7773)。**已列入 Glamsterdam Scheduled for Inclusion**，依賴 EIP-1559、EIP-7685、EIP-7732、EIP-7997。時間線同其他 Glamsterdam 項目一樣：Sepolia 已於 **2026-10-06 13:53:36 UTC** 激活；Hoodi **2026-12-15 19:12:24 UTC**（香港時間 **2026-12-16 03:12:24**）；主網未排期，ACDE 2026-12-03 擬定 **2027-01-26**，**未鎖定**。

規格要點：

| 項目 | 值 |
|------|----|
| Builder 存款合約 | `0x0000bFF46984e3725691FA540a8C7589300D8282` |
| Builder 退出合約 | `0x000064D678505ad48F8cCb093BC65613800E8282` |
| 存款請求類型（EIP-7685） | `0x03` |
| 退出請求類型（EIP-7685） | `0x04` |
| 每塊最多 dequeue 存款／退出 | 64／16 |
| 每塊目標存款／退出（超過 fee 升） | 8／2 |
| 最低請求 fee | 1 wei |
| Builder 最低存款 | 1 ETH |

- 兩個合約都用 EIP-7997 嘅 CREATE2 factory 部署，**必須喺分叉前部署好**。激活後如果任何一個地址冇 code，之後每一塊都無效。
- 機制跟 EIP-7002（EL 觸發退出）同 EIP-7251（合併）：用戶 call 合約排隊，每塊尾由 `SYSTEM_ADDRESS` 系統調用 dequeue，經 `requests_hash` 交去共識層。冇 Solidity ABI，靠 caller 同 calldata 長度分辨動作。
- **存款請求**：call 存款合約，calldata 剛好 **184 bytes** = `pubkey(48) + withdrawal_credentials(32) + amount(8，gwei，大端) + signature(96)`。`withdrawal_credentials` 要以 builder 前綴 **`0xB0`** 開頭，最後 20 bytes 係 `execution_address`。合約要求 `amount ≥ 1 ETH`，`msg.value ≥ amount + fee`。
- **退出請求**：call 退出合約，calldata 剛好 **48 bytes**（builder 嘅 pubkey），`msg.value ≥ fee`。合約記錄 `msg.sender` 做 `source_address`，**唔做其他檢查**。共識層只喺 `source_address` 等於該 builder 嘅 `execution_address`、builder 活躍、而且冇 pending 餘額要提取時，先接受退出；否則**丟棄**，要重新提交。
- **分叉後路徑改變**：7732 原本用 validator 存款合約（credential 帶 `0xB0`）註冊 builder，用 voluntary exit 嘅 builder 分支退出。8282 之後，validator 存款合約嘅存款**一律當普通 validator**；builder 只經新存款合約註冊／加注，只經新退出合約退出。分叉轉換時一次性把已排隊嘅 builder 存款導入 builder registry，呢條保留。

## 鎖錢風險（最重要）

EL 合約**唔驗證** BLS 簽名，亦**唔檢查** credential 前綴。以下情況本金永久鎖喺 predeploy：

- 請求 fee，同多付嘅 value；
- 首次存款嘅 proof-of-possession 無效，共識層忽略；
- 存款或加注嘅 `withdrawal_credentials` 唔係 `0xB0` 開頭，例如填咗 validator 用嘅 `0x01`／`0x02`；
- 分叉後把帶 `0xB0` 嘅存款打去 **validator 存款合約**：會鑄出一個**提取唔到餘額**嘅 validator。

所以提交前要喺鏈下驗 proof-of-possession，同埋檢查前綴係 `0xB0`、目標合約係 builder 存款合約。

## 人話（從你熟的 CEX）

CEX 內部有唔同「開戶入口」：現貨帳戶、合約帳戶、理財帳戶。如果用戶把理財嘅錢打去現貨入口，系統未必識得轉，甚至要人手處理。Builder 同 validator 就係兩個唔同「入口」嘅角色。

以前（7732 原本設計）builder 借用 validator 存款入口，靠 credential 前綴 `0xB0` 分流。8282 開咗 builder 專用入口。分叉後，舊入口唔再分流：**builder 錢打去舊入口，就變成一個提唔到錢嘅 validator**。

交易所如果自己或者同合作方做 builder（例如為咗出金走私有通道、減少審查風險），或者幫機構託管 builder 資金，要記住：

1. **註冊／加注入口**：Glamsterdam 後只可以用 `0x0000…8282` 存款合約，credential 前綴 `0xB0`。內部簽名、構造 calldata 嘅服務要改地址同檢查前綴。
2. **退出授權**：用冷嘅 `execution_address` 做 `msg.sender`，唔使用嚟簽 bid 嘅熱 BLS key。咁樣熱 key 洩露唔可以直接退 builder。
3. **託管分離僵局**：如果出錢方揸 `execution_address`，操作方揸 BLS key 落 bid，每次贏 bid 都會加 pending 餘額；退出要求冇 pending 餘額。操作方持續贏 bid，就可以一直拖住出錢方退出。合作協議要有鏈下約束。
4. **掃鏈／對帳**：轉去呢兩個 predeploy 嘅 ETH 唔係用戶充值，係 builder 質押或者 fee，而且 fee、多付、無效存款會鎖死。要當協議系統合約來源，唔好入用戶帳。
5. **隊列**：每塊最多 dequeue 64 筆存款、16 筆退出；請求多過目標（8／2）fee 會似 1559 指數升，而且同一個塊入面都會升。多付唔退。

## 面試短答

EIP-8282 列入 Glamsterdam，為 EIP-7732 嘅 builder 加兩個 predeploy：builder 存款合約 `0x0000bFF46984e3725691FA540a8C7589300D8282`（請求類型 `0x03`）同 builder 退出合約 `0x000064D678505ad48F8cCb093BC65613800E8282`（`0x04`），跟 EIP-7002／7251 嘅請求隊列模式。分叉後 builder 只經新合約註冊、加注同退出，validator 存款合約唔再按 `0xB0` 分流。EL 合約唔驗 BLS 簽名同 credential 前綴，所以前綴唔係 `0xB0`、簽名無效、或者分叉後把 builder 存款打去 validator 存款合約，本金會鎖死。退出由冷嘅 `execution_address` 授權，而且要求冇 pending 餘額。對 CEX，要改 builder 註冊服務嘅目標合約同前綴檢查，掃鏈唔好把轉去 predeploy 嘅 ETH 當用戶充值。

## 常見追問（連答案）

**Q1：分叉前已經係 builder，會唔會受影響？**  
A：分叉轉換時一次性導入已排隊、帶 builder credential 嘅存款，所以第一個 slot 已經有 builder。之後先改用新合約。已存在嘅 builder 唔使做嘢。

**Q2：點解退出要用 `execution_address`，唔用 BLS key？**  
A：Builder 嘅 BLS key 係熱 key，不停簽 bid，洩露風險高。用冷嘅 `execution_address` 授權退出，同 EIP-7002 validator 嘅做法一致，熱 key 洩露唔可以直接令 builder 退出。

**Q3：退出請求交易成功，係咪即係 builder 已退出？**  
A：唔係。合約只係排隊。共識層會檢查 `source_address` 係咪 `execution_address`、builder 係咪活躍、有冇 pending 餘額；唔符合就丟棄，唔會重新排隊。要用 beacon 狀態確認 builder 狀態。

**Q4：加注可以改 builder 嘅 `execution_address`？**  
A：唔可以。已註冊 pubkey 嘅存款當加注，簽名忽略，`withdrawal_credentials` 只檢查係咪 `0xB0` 開頭，唔會改已登記嘅 `execution_address`。

**Q5：有人可以重放我嘅存款資料？**  
A：存款欄位喺 calldata 公開，第三方可以用自己嘅錢重新提交同一個已註冊 builder 嘅存款。如果前綴啱，就當加注，而 `execution_address` 不變。即係幫 builder 加錢，唔會搶走退出權。

## 小練習（題目 + 參考答案）

**題目：** Glamsterdam 主網激活後，交易所同合作方準備註冊一個 builder。營運用舊流程，把 32 ETH 連 `0xB0` credential 打去 validator 存款合約，交易成功。之後想退出，合作方用簽 bid 嘅 BLS key 提交退出。問題喺邊？點改？

**參考答案：**

- **打錯合約：** 分叉後 validator 存款合約唔再分流 builder，帶 `0xB0` 嘅存款會鑄出一個提取唔到餘額嘅 validator。要即刻停用舊流程，盤點有冇其他同類交易。
- **正確入口：** builder 存款合約 `0x0000bFF46984e3725691FA540a8C7589300D8282`，calldata 184 bytes，credential 前綴 `0xB0`，`amount ≥ 1 ETH`，`msg.value ≥ amount + fee`。
- **鏈下檢查：** 提交前驗 proof-of-possession，檢查前綴同目標合約。EL 唔會幫你擋。
- **退出授權：** 用 builder 退出合約 `0x000064D678505ad48F8cCb093BC65613800E8282`，由 `execution_address` 做 `msg.sender`，唔係用 BLS key。確認冇 pending 餘額。
- **交易成功 ≠ 完成：** 以共識層 builder registry 狀態為準。
- **Playbook：** builder 註冊服務加合約地址白名單、前綴檢查、PoP 驗證；託管分離要寫清楚邊方控制 `execution_address` 同 bid。
