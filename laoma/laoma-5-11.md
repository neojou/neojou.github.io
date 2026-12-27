# 今日老馬｜2026-12-26 05:00–11:00（台北）

範圍：2026-12-26 05:00–11:00（台北）｜來源：@elonmusk（含回覆、引用、轉發）；@bot、@grok、@SpaceXSI 本時段無原創貼文｜本時段 29 則

**今日重點**
- 馬斯克連續說明 Grok 大型訓練：1.8T 模型正在 RL 階段，3.6T 模型除了規模加倍，資料分布也明顯改善；以日曆時間計的訓練效率自 6 月以來提升約 50 倍。
- 他特別感謝 Starlink 軟體團隊：衛星間網路通訊的優化經驗解決了訓練網路層的「flappy links」，「沒有 Starlink 軟體就不可能完成這次訓練」。
- 馬斯克轉發 SpaceX 已占人類送入軌道總質量 28% 的說法，並回覆「Starship 會完全破表」。

## Tesla

### 2026-12-26 10:57（台北）｜轉發 FSD 15.2「用 Grok 啟動自動駕駛」上線
馬斯克轉發 @wholemars（別人的貼文）說 Tesla Self-Driving 15.2 正推出「用 Grok 啟動自動駕駛」功能。同一時間他也回覆 @wholemars 談電動車睡覺時充電、每月可省 2–4 次加油停靠的貼文，只寫「True」。
[轉推 @wholemars](https://x.com/elonmusk/status/2136657562309464071)｜[回覆 @wholemars](https://x.com/elonmusk/status/2136657657834446916)

## SpaceX／Starship／Starlink

### 2026-12-26 05:23（台北）｜SpaceX 入軌質量占人類總量 28%，「Starship 會破表」
馬斯克轉發 @Big_Picture_89（別人的貼文）：SpaceX 約 15 年送入軌道的噸數已超過美國其他業者與歐洲歷來總和，占人類有史以來入軌總質量的 28%，且只靠 Falcon。之後他又轉發同一帳號的火箭入軌噸數歷史動畫，並回覆「Starship will be absurdly off-scale」（Starship 會完全破表）。
[轉推 @Big_Picture_89](https://x.com/elonmusk/status/2136573486986662172)｜[轉推 @Big_Picture_89 動畫](https://x.com/elonmusk/status/2136617988115841259)｜[回覆 @Big_Picture_89](https://x.com/elonmusk/status/2136618129723654397)

### 2026-12-26 07:58（台北）｜Starlink 軟體團隊撐起 Grok 訓練網路層
馬斯克轉發自己先前的貼文：這次訓練最小單位仍是 BF16，若最佳量化到 NVFP4 會快得多，NVLink 與乙太網路吞吐量才是主要瓶頸（「算力有大量剩餘」），處理掉隊 GPU 也很難；他特別致謝 Starlink 軟體團隊，說他們優化衛星間大量網路通訊的經驗解決了 flappy links、降低封包負擔，「沒有 Starlink 軟體當訓練網路層，這次訓練不可能完成」。他也轉發一則別人的貼文，說 Starlink 團隊的技術幫約 2.5e26 FLOP 的 Grok 訓練打通網路層。
[轉推馬斯克原文](https://x.com/elonmusk/status/2136612528046391688)｜[轉推別人的貼文](https://x.com/elonmusk/status/2136612502897303597)

### 2026-12-26 08:06（台北）｜Starship 被塔臂接住前傾斜是正常操作
馬斯克轉發並回覆 @Stellarixorine（別人的貼文）：Starship 在 Mechazilla 接住前突然向右傾斜是機動與減速程序的一部分，不是失控。馬斯克回覆「Accurate」。
[轉推 @Stellarixorine](https://x.com/elonmusk/status/2136614513986228592)｜[回覆 @Stellarixorine](https://x.com/elonmusk/status/2136614548203503850)

## xAI／Grok

### 2026-12-26 05:06（台北）｜Grok 訓練：迴圈 k>2 尚未有把握、大量新增訓練 token
馬斯克回覆 @bp22 的提問：目前「ladder 實驗」對 k>2 的程式碼還沒有信心，但這次訓練跑完前會解決；另有其他改進進行中，且「我們正取得大量全新、獨特的訓練 token」。他也補充前一則約 2.5e26 FLOP 的估算中，最低精度是 BF16，耗電遠高於 8 或 4 位元。
[回覆 @bp22](https://x.com/elonmusk/status/2136569344268161506)｜[回覆 @genericname2134](https://x.com/elonmusk/status/2136573034790088772)｜[回覆 @wholemars](https://x.com/elonmusk/status/2136568413132845433)

### 2026-12-26 07:51（台北）｜訓練耗電效率逐次改善、日曆效率提升約 50 倍
馬斯克發文附圖說「SpaceX 團隊」每一次訓練都大幅改善訓練算力的耗電。他回覆 @zephyr_z9 時說，以日曆時間算的訓練效率自 6 月以來提升約 50 倍（「雖然起點很弱」），並說已達到過去用任何算力都做不到的 loss 數字。他也回覆 @junyuan_shang 與 @EquityDad：正在 RL 的 1.8T 模型可望達到對方猜的分數（對方猜 49、RL 順利可到 55），3.6T 模型除了規模加倍，資料分布明顯改善，「60 以上很難但並非不可能」...；另回覆 @maciekmikula 稱核心訓練團隊人才密度很高。
[馬斯克這則](https://x.com/elonmusk/status/2136610716605878511)｜[回覆 @zephyr_z9](https://x.com/elonmusk/status/2136619853720994249)｜[回覆 @junyuan_shang](https://x.com/elonmusk/status/2136622744225657059)｜[回覆 @maciekmikula](https://x.com/elonmusk/status/2136611598852845871)｜[轉推自己回覆](https://x.com/elonmusk/status/2136653342780834017)｜[回覆 @junyuan_shang ❤️](https://x.com/elonmusk/status/2136620424402509860)｜[引用徵才說法](https://x.com/elonmusk/status/2136573696277975253)

### 2026-12-26 08:22（台北）｜「把 Grok @Bot 當成剛聘來的聰明員工」
馬斯克引用別人的貼文（作者說用 GrokBot 登入他的 Amex 卡片，自動登記各零售商的限時回饋，並每月列出最值得兌換的回饋），寫道：把最難的問題交給 Grok @Bot，把你的 Bot 想成剛聘來、超聰明又投入的員工，而不是聊天機器人。
[引用別人的貼文](https://x.com/elonmusk/status/2136618679265804741)

## AI 與資料中心

### 2026-12-26 05:33（台北）｜資料中心用水與單次訓練成本估算
馬斯克轉發別人的貼文，引述 Dylan Patel 說「馬斯克所有資料中心用水量少於 3 家 In-N-Out」。他也回覆 @nicbstme（別人的貼文）的估算「Bullseye」：新訓練用 22 萬顆 GB300 跑 20 天，約 1.056 億 GPU 小時，以 SemiAnalysis 估的持有成本每 GPU 小時 2.31 美元約 2.44 億美元，以 Oracle 牌價每小時 18 美元約 19 億美元...
[轉推用水貼文](https://x.com/elonmusk/status/2136576021604552998)｜[回覆 @nicbstme](https://x.com/elonmusk/status/2136653194910367925)

## 政治時事

### 2026-12-26 05:32（台北）｜附和批評教宗的貼文、轉發「Elon v China」圖表
馬斯克回覆 @Cernovich（別人的貼文，批評教宗良十四世從未譴責南非農場謀殺）「Indeed」。他也轉發 @beffjezos 的「Elon v China」視覺化影片。
[回覆 @Cernovich](https://x.com/elonmusk/status/2136575769057079323)｜[轉推 @beffjezos](https://x.com/elonmusk/status/2136612295086346258)

## 其他

### 2026-12-26 07:59（台北）｜節日與個人互動
馬斯克以 😂 回覆 @AutismCapital 關於 J.K. Rowling 的貼文、轉發一則聖誕祝福，並回覆 @agno_three（別人的貼文稱他「骨子裡仍是工程師」）「我熱愛學習新技術」。另以 🚀🚀 回覆 @aanegola。
[回覆 @AutismCapital](https://x.com/elonmusk/status/2136612740097859628)｜[轉推聖誕祝福](https://x.com/elonmusk/status/2136620270450323678)｜[轉推 @agno_three](https://x.com/elonmusk/status/2136657821517181167)｜[回覆 @agno_three](https://x.com/elonmusk/status/2136657894452122062)｜[回覆 @aanegola](https://x.com/elonmusk/status/2136653730183364963)
