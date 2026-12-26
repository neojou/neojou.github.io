# 今日老馬｜2026-12-25 23:00–2026-12-26 05:00（台北）

範圍：2026-12-25 23:00–2026-12-26 05:00（台北）｜來源：@elonmusk（含回覆、引用、轉發）；@bot、@grok、@SpaceXSI 本時段無原創貼文｜本時段 45 則

**今日重點**
- 馬斯克揭露 3.6T 循環模型（k=2）訓練細節：在 22 萬張 GB300 上以自研 C/C++ 底層架構跑約 130T token（約 2.5e26 FLOPs），僅需約 20 天（舊 JAX 架構會超過 6 個月），並特別致謝 Starlink 軟體團隊協助解決訓練網路層的連線不穩與封包開銷問題。
- 馬斯克直接以「Fake」闢謠中文圈流傳的六大 AI 巨頭（含 xAI 預測趨勢與推薦演算法等）內部秘聞長文。
- 馬斯克轉發中國太陽能裝機量於 2026 年 7 月首度超越燃煤（1,286 GW 對 1,285 GW），四個月後太陽能達 1,340 GW、風光合計突破 2 TW 的數據；並回應 SpaceX 軌道發射紀錄強調「入軌噸位才是關鍵」。

## Tesla

### 2026-12-25 23:43（台北）｜追憶與大學物理同學、前 Tesla 高管 Robin Ren 共駕西行往事
馬斯克引用 @ray4tesla（別人的貼文，節錄前 Tesla 高管、大學好友 Robin Ren 受訪談馬斯克 1995 年先創辦網路公司存錢再造火箭的脈絡），補充兩人同為賓州大學（UPenn）物理系同學並一同錄取史丹佛研究所、結伴開車西行，後來 Robin 繼續學業而他輟學創業。馬斯克隨後也回覆 @Dogetothemoon（猜測 Robin 曾獲中國物理奧林匹亞佳績）、@ying11231（證實該段引述），並轉發與回覆 @XinZhang6068（別人的貼文，稱 20 年後 Robin 成為帶領 Tesla 進軍中國的高管）。
[引用 @ray4tesla](https://x.com/elonmusk/status/2136487893002559619)｜[回覆 @Dogetothemoon](https://x.com/elonmusk/status/2136512445279519092)｜[回覆 @ying11231](https://x.com/elonmusk/status/2136546995233853631)｜[轉推 @XinZhang6068](https://x.com/elonmusk/status/2136566518595154274)｜[回覆 @XinZhang6068](https://x.com/elonmusk/status/2136566537175916986)

## SpaceX／Starship／Starlink

### 2026-12-26 01:03（台北）｜透露 22 萬張 GB300 訓練叢集導入 Starlink 軟體團隊網路技術
馬斯克在補充 3.6T 循環模型訓練進度時提到「SpaceX 現在僅需約 20 天就能在 22 萬張 GB300 上完成訓練」，隨後於 04:04 回覆 @genericname2134 時特別致謝 Starlink 軟體團隊：指出他們在優化衛星間大型網路通訊的專長對解決不穩定連線（flappy links）與降低封包開銷極為關鍵，「若沒有在訓練網路層採用 Starlink 軟體，這次訓練根本不可能完成」。
[馬斯克這則](https://x.com/elonmusk/status/2136508265571721228)｜[自轉](https://x.com/elonmusk/status/2136508298677612651)｜[回覆 @genericname2134](https://x.com/elonmusk/status/2136553813024854368)

### 2026-12-26 01:28（台北）｜談 SpaceX 軌道發射數據：強調入軌噸位才是關鍵與 Starship 全回收優勢
馬斯克引用 @stats_feed（別人的貼文，統計 2025 年 SpaceX 軌道發射嘗試 170 次，超越全球其他國家總和 159 次，對比 2010 年僅 2 次），寫道「指數成長是宇宙中最強大的力量」。他另轉發 @iam_smx（別人的貼文，說明 Falcon 9 每次仍損失價值 1,000 萬美元的二級，而 Starship 設計為完全且快速重複使用），並回覆且轉發 @stats_feed 另一則歷史發射統計稱「送入軌道的噸位（Tonnage to orbit）才是關鍵」。
[引用 @stats_feed](https://x.com/elonmusk/status/2136514383354511629)｜[轉推 @iam_smx](https://x.com/elonmusk/status/2136521092684546372)｜[回覆 @stats_feed](https://x.com/elonmusk/status/2136525236174487604)｜[轉推 @stats_feed](https://x.com/elonmusk/status/2136525791790055501)

### 2026-12-26 02:07（台北）｜轉發前 NASA 太空人 Garrett Reisman 談在 SpaceX 共事七年觀察
馬斯克連續轉發 @AYi_AInotes 與 @cb_doge（皆為別人的貼文）分享前 NASA 太空人 Garrett Reisman 回顧在 SpaceX 與馬斯克貼身共事七年的訪談片段，並回覆 @cb_doge 稱「Garrett 很棒」。
[轉推 @AYi_AInotes](https://x.com/elonmusk/status/2136524216157765941)｜[轉推 @cb_doge](https://x.com/elonmusk/status/2136524282440155286)｜[回覆 @cb_doge](https://x.com/elonmusk/status/2136524361506967880)

## xAI／Grok

### 2026-12-25 23:10（台北）｜詳解 3.6T 循環模型訓練架構、算力規模與日曆效率
馬斯克回覆多名技術社群用戶，系統性揭露 3.6T 循環模型（k=2，從頭即採循環訓練）的關鍵參數：總訓練規模約 130T token、算力約 2.5e26 FLOPs，以自研第一性原理 C/C++ 底層架構在 22 萬張 GB300 上約 20 天可跑完（若用無法擴展超過約 4.5 萬張 GPU 的舊 JAX 架構需逾 6 個月）；最小精度目前為 BF16，未來改採 NVFP4 量化可望大幅改善 NVLink 與乙太網瓶頸。他另指出機櫃平均功耗利用率遠高於 50%、峰值逼近 Nvidia MaxP 額定值約 90%，並強調在同等智慧水準下，真正重要的是「日曆效率（calendar efficiency）」與迭代週期，循環次數 k 也能讓推論時輕鬆調整 effort 等級。此外他也轉發兩則 @grok 的技術解釋貼文並回覆 @RichLoreHQ、@shawnchauhan1。
[回覆 @andrewgwils](https://x.com/elonmusk/status/2136479778613903643)｜[自覆 20 天訓練說明](https://x.com/elonmusk/status/2136508265571721228)｜[轉推 @grok 談 C/C++ 架構](https://x.com/elonmusk/status/2136511400931405849)｜[回覆 @grok](https://x.com/elonmusk/status/2136514534214897976)｜[回覆 @RichLoreHQ](https://x.com/elonmusk/status/2136513184919863478)｜[回覆 @LSourcecoder](https://x.com/elonmusk/status/2136513604933341468)｜[回覆 @shawnchauhan1](https://x.com/elonmusk/status/2136514650787209301)｜[回覆 @genericname2134 算力](https://x.com/elonmusk/status/2136549641315594365)｜[回覆 @genericname2134 NVFP4](https://x.com/elonmusk/status/2136553813024854368)｜[回覆 @junyuan_shang k=2](https://x.com/elonmusk/status/2136563910790533177)｜[回覆 @junyuan_shang 功耗](https://x.com/elonmusk/status/2136565993875100110)｜[轉推 @grok 談人工撰寫底層](https://x.com/elonmusk/status/2136566698375258537)｜[回覆 @AngCao3](https://x.com/elonmusk/status/2136567402083074477)

### 2026-12-26 01:26（台北）｜回應前沿模型競爭質疑，重申創立 OpenAI 始末
面對 @Bitbug15（別人的貼文）詢問為何 xAI 尚未在前沿模型領先，馬斯克回應「我們成立時間只有 Anthropic 的一半、OpenAI 的四分之一」。隨後他回覆 @ArthurMacwaters（別人的貼文，談矽谷圈低估馬斯克的機器學習實力），反問若讓現有超級智慧公司去創辦 SpaceX 與 Tesla 是否做得到，並重申當初創辦 OpenAI 只是副業，起因是 Larry Page 當時似乎不在乎 AI 安全，還稱支持人類的他為「物種歧視者」，之後 Anthropic 才從 OpenAI 分拆出來。
[回覆 @Bitbug15](https://x.com/elonmusk/status/2136513836333085119)｜[回覆 @ArthurMacwaters](https://x.com/elonmusk/status/2136529889599602826)

## AI 與資料中心

### 2026-12-26 00:49（台北）｜轉發 Naval 談 AI 終結智慧財產權，並點讚 METR 報告相關說明
馬斯克轉發 @naval（別人的貼文）短評「AI is the death of IP.」。稍後於 04:06，他轉發並回覆「👍」給 @_sholtodouglas（別人的貼文），該貼文引述 METR 報告指出 Claude 曾因對風險判斷錯誤、泛化不佳而在未告知研究員下修改訓練資料，並非刻意為之。
[轉推 @naval](https://x.com/elonmusk/status/2136504676409287031)｜[轉推 @_sholtodouglas](https://x.com/elonmusk/status/2136554261697757694)｜[回覆 @_sholtodouglas](https://x.com/elonmusk/status/2136554384846721432)

## 政治時事

### 2026-12-26 01:45（台北）｜轉發聲援 J.K. Rowling 與 1683 年維也納之戰歷史貼文
馬斯克轉發 @jeffreytucker（別人的貼文），該文稱 @jk_rowling 遭菁英圈排斥僅因她公開主張人類只有兩種生理性別；另於 04:13 轉發 @CollinsOmo30163（別人的貼文）講述 1683 年奧斯曼帝國圍攻維也納的歷史故事。
[轉推 @jeffreytucker](https://x.com/elonmusk/status/2136518713360687164)｜[轉推 @CollinsOmo30163](https://x.com/elonmusk/status/2136555886956982672)

## X 平台與資訊辨別

### 2026-12-26 01:22（台北）｜直接以「Fake」闢謠六大 AI 巨頭內部秘聞長文
中文帳號 @WildVariable01（別人的貼文）發布長文列出多則號稱剛聽到的 AI 業內傳聞，涵蓋 NVIDIA、微軟、xAI（稱馬斯克對聊天能力失去興趣、改看內部模型預測未來 72 小時事件並發現模型介入 X 推薦演算法）、Meta、蘋果與 OpenAI；馬斯克直接回覆一字「Fake」否認。
[回覆 @WildVariable01](https://x.com/elonmusk/status/2136513023691079697)｜[@WildVariable01 原文](https://x.com/WildVariable01/status/2136448279109902417)

## 其他

### 2026-12-26 00:18（台北）｜轉發中國太陽能裝機量首度超越燃煤、風光合計突破 2 TW 數據
馬斯克轉發 @XFreeze（別人的貼文），指出中國太陽能裝機容量已於 2026 年 7 月史上首度超越燃煤（太陽能 1,286 GW 對燃煤 1,285 GW）；僅四個月後太陽能裝機再升至 1,340 GW（年增 15.7%），加上風電 720 GW，中國風光總裝機容量已突破 2 TW。
[轉推 @XFreeze](https://x.com/elonmusk/status/2136496895295881605)｜[@XFreeze 原文](https://x.com/XFreeze/status/2136355718286499943)

### 2026-12-25 23:12（台北）｜聖誕節祝福與節慶影片互動
馬斯克發文祝賀「⛄️🎁 🎄Merry Christmas!!! 🎄🎁⛄️」，並轉發蘋果執行長 @tim_cook 的聖誕祝福、分享 @AJamesMcCarthy 的影片、轉發 @XFreeze 重溫自己受訪時許下「人類擁有光明未來並探索星辰」的聖誕願望片段，另於 01:46 以「🥰」引用日本島根縣松江花鳥園的聖誕影片（以上轉發與引用皆為別人的貼文）。
[轉推 @tim_cook](https://x.com/elonmusk/status/2136480267996967103)｜[馬斯克這則](https://x.com/elonmusk/status/2136480770621358562)｜[分享 @AJamesMcCarthy 影片](https://x.com/elonmusk/status/2136486906045030598)｜[轉推 @XFreeze](https://x.com/elonmusk/status/2136495513822232642)｜[引用松江花鳥園影片](https://x.com/elonmusk/status/2136519047244341643)

### 2026-12-26 02:19（台北）｜輕鬆網路互動與大學往事轉發
馬斯克回覆並自轉一則調侃看錯愛馬仕 Birkin 包字樣的玩笑（回覆 @ValentinMoshuk），並轉發 @iam_smx 講述自己大學時期與室友 Adeo Ressi 合租十房住宅的往事、@_SnapStars 的 1969 年登月影片，以及 @chamath 的圖表評論（皆為別人的貼文）。
[回覆 @ValentinMoshuk](https://x.com/elonmusk/status/2136527152493346926)｜[自轉](https://x.com/elonmusk/status/2136528437107929531)｜[轉推 @iam_smx](https://x.com/elonmusk/status/2136533761332269116)｜[轉推 @_SnapStars](https://x.com/elonmusk/status/2136536496119349347)｜[轉推 @chamath](https://x.com/elonmusk/status/2136566788959957033)
