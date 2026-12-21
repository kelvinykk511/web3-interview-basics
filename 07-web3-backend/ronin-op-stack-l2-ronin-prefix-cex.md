# Ronin：由獨立側鏈變成 OP Stack L2，gas 仍然係 RON，地址由 ronin: 改成 0x

> 銜接：你已經識 EVM 鏈嘅充值掃描（交易、receipt、`Transfer` log），之前亦睇過 [OP Stack 存款交易 type 0x7E](./op-stack-deposit-tx-0x7e-cex.md)。Ronin 係 Sky Mavis 為 Axie Infinity 等遊戲做嘅 EVM 鏈。2026 年 5 月佢由自己一條獨立側鏈，搬咗去做 Ethereum 上面嘅 OP Stack L2。對 CEX 最實際嘅有三點：gas 代幣仍然係 **RON**，唔係 ETH；地址以前寫 `ronin:`，而家寫 `0x`，同 Ethereum 地址一模一樣；同其他 OP Stack 鏈一樣，每個塊第一筆都係系統存款交易 `0x7e`。

來源（2026-12-21 讀取）：[Ronin 官方：Ronin is Home（遷移完成，2026-05-13）](https://blog.roninchain.com/p/ronin-is-home)、[Ronin Docs：Network information](https://docs.roninchain.com/developers/network/)、[Ronin：ronin: 轉 0x 地址格式](https://support.roninchain.com/hc/en-us/articles/22523090608923)、[Ronin：Introducing New 0x Prefixes（2024-02-02）](https://blog.roninchain.com/p/introducing-new-0x-prefixes-for-ronin)、[Ronin Docs：Ronin Bridge](https://docs.roninchain.com/apps/ronin-bridge)、[The Block：Ronin 遷移報道（2026-05-11）](https://www.theblock.co/news/ecosystems/2026-05-11-from-hack-to-op-stack-ronin-to-migrate-from-gaming-sidechain-to-ethereum-layer-2-four-years-after-lazarus-attack-400732)。鏈上數據用 Ronin 公共 RPC `https://api.roninchain.com/rpc`。

## 基本參數

- chainId：**2020**（`0x7e4`）。今日 RPC `eth_chainId` 回傳 `0x7e4`。
- 共識：官方 Network information 寫 **OP Stack**。
- 出塊：官方寫約 **2 秒**。今日抽樣最近 1000 個塊，平均 **2.0 秒**。
- 最終性：官方寫 **約 12 分鐘喺 L1（Ethereum）最終確定**。
- Gas 代幣：**RON**。官方遷移公告寫 Conduit 保留咗 RON 做 gas token。
- 今日高度：約 **65174333**（09:44 HKT）。

## 遷移前後

- 2021 年 2 月主網上線，當時係獨立嘅 EVM 側鏈，自己負責安全同出塊。
- 2022 年 3 月 Ronin 跨鏈橋被盜約 6.25 億美元（ETH 同 USDC），The Block 報道指係 Lazarus Group 所為。
- 2026-05-12 硬分叉遷移，官方 2026-05-13 宣布完成。官方寫技術工作由 Conduit 主導，係由主權 L1 搬去 OP Stack 鏈。
- 同一日 RON 每年排放由 4500 萬降到 500 萬。

## 地址：ronin: 同 0x 係同一個地址

- 2024 年 2 月起，Ronin 將地址顯示由 `ronin:` 改做 `0x`。官方話係**純外觀改變**，唔影響資產，私鑰同助記詞都唔變。
- 官方支援頁：Ronin Wallet 同 dApp 仍然接受 `ronin:` 地址，資產仍然喺同一個地址下面。
- 官方支援頁亦講明：`0xabc123` 喺 Ronin 同 `0xabc123` 喺 Ethereum **係兩個唔同網絡上分開嘅錢包**，要用橋先可以將資產搬過去。
- Ronin Bridge 文件：橋接時收款地址可以填 `0x` 地址，或者 RNS 域名（例如 `example.ron`）。

## 抽樣（2026-12-21 早上）

- 最近 300 個塊：880 筆交易，冇空塊。類型：`0x7e` 300、`0x2` 466、`0x0` 95、`0x1` 19。
- 每個塊第一筆都係 `0x7e`，`from` = `0xdeaddeaddeaddeaddeaddeaddeaddeaddead0001`，`to` = `0x4200000000000000000000000000000000000015`（OP Stack 嘅 L1Block 合約），`value` 0，`mint` 0。
- 擴大到最近 1500 個塊：`0x7e` 只有呢 1500 筆系統交易，冇見到其他 `0x7e`。只係抽樣，唔代表冇用戶經 L1 存款。

## 對 CEX 充提

1. **Gas 係 RON**：熱錢包要留 RON 付 gas，唔好以為 L2 就一定用 ETH。
2. **地址前綴**：用戶提交 `ronin:...` 提幣地址時，將 `ronin:` 換成 `0x` 之後再做 `0x` 地址校驗（長度、hex、EIP-55 checksum），或者提示用戶改用 `0x` 格式。存入資料庫統一用 `0x` 小寫或 checksum 格式。
3. **`0x` 唔代表 Ethereum**：Ronin 地址同 Ethereum 地址寫法一樣，格式校驗分唔到網絡。提幣頁要清楚顯示網絡係 Ronin；如果用戶喺 Ronin 網絡提去一個只喺 Ethereum 用嘅地址，要靠網絡選擇同提示，唔係靠地址格式。
4. **RNS 名唔係地址**：`example.ron` 要先解析先知道地址；交易所提幣唔好直接接受未解析嘅域名，除非系統明確支援並顯示解析結果。
5. **`0x7e` 系統交易**：掃描時每塊第一筆 `0x7e` 係 OP Stack 寫入 L1 資訊嘅系統交易，唔係用戶充值。好似之前 OP Stack `0x7e` 筆記講嘅，原生幣同代幣充值要睇真正轉帳同 `Transfer` log。
6. **確認規則**：塊約 2 秒，但官方寫約 12 分鐘先喺 L1 最終確定。確認數要按 L2 最終性同金額風險定，唔好只睇 L2 出咗幾個塊。
7. **節點**：遷移後 Ronin 係 OP Stack 鏈，節點軟件同 Ethereum L1 資料來源要跟 Ronin 現行文件，升級前喺測試網 Saigon（chainId 202601）驗證。

## 人話（從你熟的 CEX）

Ronin 以前好似一間自己請保安嘅分店，而家搬入 Ethereum 呢座大廈，保安由大廈負責，但收銀仍然收 RON，唔收 ETH。

地址方面，Ronin 以前張門牌寫「ronin:」，而家改寫「0x」，門牌號碼冇變。問題係 Ethereum 門牌都係「0x」，所以淨係睇門牌，分唔出係 Ronin 定 Ethereum。

## 面試短答

Ronin 係 Sky Mavis 嘅 EVM 鏈，chainId 2020。2026 年 5 月由獨立側鏈遷移成 Ethereum 上嘅 OP Stack L2，gas 仍然係 RON，約 2 秒一個塊，官方寫約 12 分鐘喺 L1 最終確定。地址 2024 年起由 `ronin:` 改顯示做 `0x`，係同一個地址，錢包仍接受 `ronin:`。因為 `0x` 同 Ethereum 地址寫法一樣，CEX 要喺提幣時清楚標示網絡，並將 `ronin:` 正規化成 `0x` 再校驗。掃描時每塊第一筆 `0x7e` 係 OP Stack 系統交易，唔好當用戶充值。

## 常見追問（連答案）

1. **Ronin 變咗 L2，gas 係咪變成 ETH？**
   答：唔係。官方遷移公告寫保留 RON 做 gas token，官方網絡資料亦寫貨幣符號係 RON。

2. **用戶畀 `ronin:abc...`，係咪另一個地址？**
   答：唔係。官方話 `ronin:` 改 `0x` 只係外觀改變，資產仍然喺同一個地址。將前綴換成 `0x` 再校驗就可以。

3. **Ronin 地址同 Ethereum 地址一樣，係咪同一個錢包？**
   答：同一個私鑰可以控制兩邊同一個 `0x` 字串，但官方講明兩個網絡上嘅資產係分開嘅。發錯網絡唔係格式錯誤，要靠網絡選擇防止。

4. **Ronin 2 秒一個塊，係咪好快就可以確認充值？**
   答：L2 出塊快唔等於最終。官方寫約 12 分鐘先喺 L1 最終確定，確認政策要考慮呢點。

## 小練習（題目後即刻有參考答案）

**練習 1**：用戶申請提 RON 去 Ronin，填 `ronin:3f5ce5fbfe3e9af3971dd833d26ba9b5c936f0be`。點處理？

參考答案：`ronin:` 同 `0x` 係同一個地址。將前綴換成 `0x`，再檢查長度、hex 同 checksum；合法就可以按 Ronin 網絡出幣，資料庫統一記 `0x` 格式。

**練習 2**：用戶揀 Ronin 網絡提 USDC，填一個 `0x` 地址，話呢個係佢 Ethereum 錢包地址。有咩風險？

參考答案：地址格式喺兩條鏈一樣，校驗唔會報錯。如果用戶控制呢個私鑰，佢可以喺 Ronin 取回；但如果係另一間交易所嘅 Ethereum 充值地址或者合約地址，資產可能拎唔返。提幣頁要清楚顯示 Ronin 網絡，並提示用戶確認收款地址支援 Ronin。

**練習 3**：Ronin 掃描器每個塊都見到第一筆 `0x7e` 交易。要唔要當充值處理？

參考答案：唔好。抽樣入面每塊第一筆 `0x7e` 都係 `0xdead…0001` 發去 L1Block `0x4200…0015` 嘅系統交易，用嚟寫入 L1 資訊，唔係用戶充值。
