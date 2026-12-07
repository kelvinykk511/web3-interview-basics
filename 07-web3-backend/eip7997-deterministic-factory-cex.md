# EIP-7997：確定性 CREATE2 Factory，對 CEX 跨鏈地址／上架／充值

> 銜接：CREATE2 充值地址公式同 salt 風險見 [create2-deposit-addresses.md](./create2-deposit-addresses.md)；未部署都可以收款見 [erc4337-counterfactual-deposit-address.md](./erc4337-counterfactual-deposit-address.md)。今日講協議把一條**已經廣泛使用**嘅 factory 寫成跨鏈要求。唔好當成「Glamsterdam 會喺每條鏈新佈一個 0x12／新地址嘅系統合約」；亦唔好同「同一 0x 地址＝同一個人／同一份 code」畫等號。

官方（以 2026-12-07 文件為準）：[EIP-7997](https://eips.ethereum.org/EIPS/eip-7997)、[EIP-7773 Hardfork Meta](https://eips.ethereum.org/EIPS/eip-7773)、[ethereum.org Glamsterdam](https://ethereum.org/roadmap/glamsterdam/)、[EF 2026-12-01 Hoodi 重排期](https://blog.ethereum.org/2026/12/01/glamsterdam-hoodi-reschedule)。**已列入 Glamsterdam Scheduled for Inclusion**（頁面仍標 Last Call，deadline 2026-11-01）。時間線同其他 Glamsterdam SFI：Sepolia **2026-10-06 13:53:36 UTC** 已激活，Hoodi **2026-12-15 19:12:24 UTC**（epoch 143,616；香港時間 **2026-12-16 03:12:24**），**主網日期未定**。

規格（EIP-7997 原文）：

- `FACTORY_ADDRESS` = `0x4e59b44847b379578588920cA78FbF26c0B4956C`（Arachnid／「Nick's method」keyless 交易嗰條已被廣泛使用嘅 CREATE2 factory，**唔係一條新地址**）。
- 鏈嘅 state **必須**有呢個帳戶：nonce 非 0，runtime code 必須係：

```
0x7fffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffe03601600081602082378035828234f58015156039578182fd5b8082525050506014600cf3
```

- 滿足方式可以係：普通交易部署（包括原先嗰筆 keyless 交易，前提係嗰條鏈嘅 gas 參數仍允許），或者寫入 genesis 且 nonce = 1。無論邊種，結果帳戶都必須係上述 runtime。若鏈已經跑緊、gas 參數令 keyless 交易再亦部署唔到，只剩協調過嘅不規則 state 變更，呢個超出本 EIP 範圍。
- **客戶端喺分叉邊界 MUST NOT 檢查呢個合約在唔在。** 即係：Ethereum 主網升級 **唔會**喺 fork 當日自動「注入」呢個 factory；主網同大多數已有呢條合約嘅鏈，呢條 EIP 係 no-op。
- 行為：用 call 嘅前 32 bytes 做 `salt`，其餘做 init code，`msg.value` 原封轉去 `CREATE2`。calldata 短過 32 bytes 會嘗試複製接近 2^256 bytes，預期 revert。`CREATE2` 失敗（輸出 0）就 revert，return data 為空。成功時 **只回傳剛好 20 bytes 嘅地址，冇 padding**。
- EIP 寫作時：呢條 factory 喺 Ethereum 主網已被用接近 25,000 次、用 keyless 交易部署到數以百計嘅鏈，亦係好多開發工具嘅預設確定性部署 factory。呢個係提案陳述，唔好當成你查庫當日嘅即時計數。

## 人話（從你熟的 CEX）

CEX 已經好熟 CREATE2：地址由 `keccak256(0xff ++ deployer ++ salt ++ initCodeHash)` 事先計出。問題一直係——`deployer` 自己都要喺每條鏈有**同一個地址**，先可以令「應用／智能合約錢包」跨鏈同址。以前靠 keyless 交易去新鏈「補種」呢條 factory，但 gas 表一改，舊交易嘅 gas price／limit 可能變得無效，連 Ethereum 自己嘅 devnet 都開始遇到呢個問題。

7997 要做嘅，係把「呢條大家都用緊嘅 factory 應該存在」寫成 EVM 鏈嘅要求，而唔係發明一條新嘅系統合約地址。對 CEX 最實際嘅唔係主網會多一個新入口，而係跨鏈假設：

- 「呢個合約喺 ETH 主網係呢個地址」**唔等於**「每條 EVM 兼容鏈同一個地址都係同一份 code、同一個 custodial 關係」。只有該鏈**真係有呢條 factory（code 對得上）**，再用同一 `salt + initcode` 部署（或可部署），地址先會一樣。
- 用戶好自然會把「我喺 A 鏈嘅合約錢包地址」抄去 B 鏈充值。B 鏈若無 factory、未部署、或者 factory code 唔同，呢個地址可能只係空帳戶，甚至對唔到你以為嘅嗰個人。入帳仍然只認該鏈實收，唔好用「主網同址」做用戶歸屬。
- CEX 自己嘅 per-user 充值 factory 若唔係呢條官方 factory，計出嚟嘅地址本來就唔會同「用 7997 factory 部署嘅應用」撞公式；鹽同 initcode 都要分開管。
- 調用成功時只回 20 bytes 地址，唔係標準 ABI 嗰種 32-byte 右對齊。解析錯會整錯地址。
- Initcode 若讀 `ORIGIN`／`NUMBER` 等環境，部署可以被搶先、用攻擊者揀嘅參數建出「你以為嘅嗰個地址」。EIP 建議只用來部署**完全確定性**嘅合約。

## 面試短答

EIP-7997 列入 Glamsterdam（Sepolia 已激活，Hoodi 2026-12-15 19:12:24 UTC，主網未排期）：要求 EVM 鏈上存在已廣泛使用嘅 CREATE2 factory `0x4e59b44847b379578588920cA78FbF26c0B4956C`，runtime 同 nonce 都有規定。主網多數情況係 no-op（factory 早已在）；客戶端**唔會**喺分叉邊界檢查或自動部署。跨鏈同址只喺「該鏈有呢條正確 factory ＋ 同一 salt／initcode」時成立。CEX 上架要逐鏈核對 code，入帳只認該鏈實收，唔好把主網同址當成同一用戶或同一代幣；亦唔好把呢條 EIP 講成新嘅系統預置地址。呢條唔改最終性。

## 常見追問（連答案）

**Q1：主網激活當日，CEX 要唔要改充值掃鏈去聽一條新 factory？**  
A：唔需要因為 7997 而加一條新地址。主網若已有呢條 factory（而家就有），升級係 no-op。繼續掃你自己派畀用戶嘅地址同代幣 `Transfer`。要做嘅係：上新鏈／上新幣時，核對該鏈呢個地址嘅 runtime 係唔係規格那一串；唔好假設分叉會幫未有 factory 嘅鏈自動補上。

**Q2：用戶用「我喺以太坊嘅 AA／合約錢包地址」去一條新 L2 充值，可唔可以當同一個人自動入帳？**  
A：唔可以。同址只係公式結果，前提係嗰條鏈有同一個 factory，而且鹽、initcode（因而 code）一致，甚至仲要睇該鏈有冇人已經部署。沒有 factory 或未部署時，呢個地址可以只係普通人對地址。入帳仍按該鏈、該資產、該地址實收；用戶歸屬要用你自己嘅綁定（例如該鏈派址記錄），唔用「主網同址」。呢個同 [counterfactual 收款](./erc4337-counterfactual-deposit-address.md) 一致：未部署可收款，但跨鏈同址唔保證同一人。

**Q3：同 CEX 自己用 CREATE2 派充值地址有衝突嗎？**  
A：公式都係 CREATE2，但 `deployer` 唔同，地址空間就唔同。自己嘅 factory 仍然用自己嘅 salt 規則（`userId`、chain、version）。唔好改用 7997 factory 去「順便」派用戶充值地址，除非產品刻意要同某套公開工具共用公式，而且鹽空間做過防碰撞。7997 解決嘅係應用／智能錢包跨鏈同址嘅 bootstrapping，唔係取代 CEX 內部派址。

**Q4：點解回傳 20 bytes 咁重要？失敗時點排查？**  
A：成功只回 20 bytes、無 padding；用慣 ABI `address`（32 bytes）嘅 decoder 會讀錯。失敗時 EIP 寫明唔傳播 returndata，可能要靠 EVM trace 先見到建構函式嘅錯誤。呢啲係呢條舊 factory 已知缺點，可以用它再部署一條更好嘅 factory；只要新 factory 本身完全確定、permissionless，跨鏈同址仍然成立。

**Q5：同 8246 一齊時有冇額外風險？**  
A：有。8246 令同一筆交易自毀後，非零餘額會留喺淨餘額帳戶，而且 `CREATE2` 仍然可以重建。7997 呢條 factory 係 permissionless，`(sender, salt, initcode)` 公開，任何人都可以重建並取走留低嘅 ETH。監察「空 code 但仍有餘額」嘅地址時，要把呢條公開 factory 當成可能嘅重建入口。

## 小練習（題目 + 參考答案）

**題目：** 產品要上架一條「同以太坊主網同一個合約地址」嘅新 L2 代幣，值班用主網地址做了配置就開充值。第一筆到帳後，有用戶把佢喺主網嘅合約錢包同址抄到呢條 L2 充 ETH，系統因為地址等於佢喺主網綁定嘅錢包，自動記入該用戶。事後發現：該 L2 喺呢個 factory 地址上**冇**規格那份 code（或者根本係另一份），代幣合約雖然地址相同，runtime 對唔上；合約錢包根本未喺呢條 L2 部署。問題喺邊？點改？

**參考答案：**

- **同址唔等於同一份合約：** 7997 只係要求「有呢條 factory 嘅鏈」先可以穩定做出跨鏈同址。L2 沒有正確 factory，或者根本用第二個 deployer 偶然撞址，code 都可以唔同。上架要逐鏈 `getCode` 對 bytecode／代理實作，唔好只抄主網地址。
- **入帳唔能用跨鏈同址做用戶歸屬：** 該 L2 上呢個地址未部署、又無你哋嘅派址記錄，只係一條普通地址。應記成該鏈該地址嘅未歸屬充值（或按該鏈綁定表），唔好因為主網錢包同址就入帳。
- **Factory 要核對 runtime，而唔係只核對地址有 code：** 規格寫死咗 bytecode。有合約但 code 唔同，CREATE2 公式已經唔再保證你以為嘅結果。
- **唔好預期 Glamsterdam 會喺分叉日幫每條 L2 補種 factory：** 客戶端唔喺 fork boundary 檢查或注入。某 L2 要有呢條 factory，靠佢自己部署、genesis 或單獨升級。
- **Playbook：** 新鏈接入清單加一項：核對 `0x4e59…956C` 嘅 code hash 同 nonce；代幣上架逐鏈對 code；充值歸屬只用本鏈派址／本鏈綁定；用戶教育「唔好假設每條 EVM 鏈都可以抄同一個合約地址」。
