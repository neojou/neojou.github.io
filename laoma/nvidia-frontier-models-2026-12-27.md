# 輝達自己做前沿模型：搶客戶飯碗，還是鞏固算力帝國？

核對日期：2026-12-27（台北）｜撰寫：AI科技與財經研究｜性質：研究報告，供 Neo 閱讀
起因：Neo 提供動區文章 [黃仁勳：輝達要成為前沿 AI 模型公司，語言以外四條線已站上前沿](https://www.blocktempo.com/jensen-huang-nvidia-frontier-ai-model-company-open-models/)（2026-12-26 14:02）
標記：【事實】＝有公開來源可核對；【分析】＝本報告推論；【觀點】＝當事人或媒體的主張。機器逐字稿與二手轉述會另外註明。
對照基準：`/workspace/ai-finance/open-vs-closed/baseline-2026-12-25.md`、`/workspace/ai-finance/nvda/baseline-kosto-NVDA-2026-12-24.md`。本報告只做結構分析，不構成買賣建議。

---

## 一、核心結論

**一句話：目前比較像鞏固算力帝國，而不是搶客戶飯碗。** 黃仁勳自己把界線畫出來了：輝達要做的是「接近前沿」的開放底座，讓合作夥伴和企業去做後訓練，變成特定領域的專業模型；他同時預期 OpenAI、Anthropic、Gemini、Grok、Muse 會繼續把通用能力做好。輝達沒有宣布面向消費者的聊天訂閱，也沒有宣布要做最強的通用閉源 API。

但這句話有三個但書：

1. **語言這條線，輝達現在明顯落後。** Artificial Analysis 目前的 Intelligence Index（v5.1.1）上，輝達已公開的 Nemotron 3.5 Super VL 是 13 分；閉源前段是 Claude Opus 5.6 的 65、GPT-6.3 Astra 的 61、Gemini 4 Neon 的 59；開放權重這邊，Kimi K3.2 Flash 是 44、Mistral 5 Flash 是 37。「Nemotron 4 會非常接近前沿」還沒有權重可以驗證，官方時程是 2027 年初。
2. **「語言以外四條線站上前沿」是黃仁勳的自我評價。** 他在節目上沒有提出測試分數。輝達自己公布過部分結果，但本報告沒有找到獨立的跨實驗室對照表。
3. **開放停在模型層。** 權重可以下載，企業推論層 NIM 的正式環境則要 NVIDIA AI Enterprise 授權；CUDA 仍是專有軟體。對開源陣營來說，輝達是最強的算力靠山，但不是把整條軟體堆疊都打開的一方。

**在 2026 年底開源與閉源之戰中的意義【分析】：** 12/23 孫正義在 Podcast 說開放權重模型「very dangerous because nobody takes responsibility」，並呼籲 G20 討論監管；Meta 與阿里的最強模型仍走閉源或附條件授權。在這個格局下，輝達把「自己做模型」定義成做開放底座，等於用全球最大的加速運算公司的研發預算，去補開放權重在語言前沿的缺口，並把物理 AI、機器人、自駕、生物這些垂直領域的基礎模型維持在可下載的狀態。這降低了「前沿能力只能向少數閉源 API 購買」的程度，但沒有改變算力本身仍然集中、而且輝達的軟體層仍然專有這兩件事。

---

## 二、事件與原始發言核實

### 2.1 動區文章重點

【事實】動區 2026-12-26 14:02 刊出，作者 Aspen。重點如下：

- 黃仁勳在 No Priors Podcast 表示，輝達將成為一家前沿 AI 模型公司。訪談 12 月 22 日公開，主持人是 Sarah Guo 與 Gavin Baker。
- 他列出五條開放模型線：語言 Nemotron、物理 AI Cosmos、人形與關節式機器人 GR00T、導航與自駕 Alpamayo、生物 BioNeMo。文章寫這五條都是開放模型，外界可以下載並自行調整。
- 他說除了語言之外，輝達在其他領域都站在前沿，接下來也要推動自己站上語言的前沿。
- 語言的解法是合作夥伴聯盟。他點名 Perplexity、Mistral、Cognition：輝達做基礎核心模型，夥伴用領域專業做微調與強化學習。
- 他說 Mistral 5 非常出色，而且建立在 Nemotron-4 的基礎上，並認為 Nemotron-4 會讓輝達非常接近前沿。
- 他說輝達的模型不一定要成為前沿的通用模型，預期 OpenAI、Anthropic、Gemini、Grok、Muse 會把通用能力做得很好；目標是接近前沿，再靠後訓練在特定領域變強。
- Gavin Baker 提到外界擔心少數前沿模型公司吞下整個經濟；若企業負擔得起接近前沿的訓練，沃爾瑪、埃克森美孚、福特可以自己做後訓練。黃仁勳同意，並說輝達真心希望運算生態保持多元。他舉 CrowdStrike 使用 Nemotron 做資安為例。

### 2.2 一手出處

| 項目 | 查證結果 |
|---|---|
| 時間 | 2026-12-22 公開。節目頁寫 Dec 22, 2026，片長 39 分鐘 |
| 場合 | No Priors 第 192 集〈A Conversation with Jensen Huang: Rebuilding Trust Through Action〉。主持人 Sarah Guo、Gavin Baker。是 Podcast，不是產品發表會 |
| 背景 | 輝達董事會 2026-11-23 宣布，黃仁勳即日起恢復總裁、執行長與董事職務；過渡期間由財務長 Colette Kress 代理執行長。[輝達新聞稿](https://nvidianews.nvidia.com/news/nvidia-board-reinstates-jensen-huang-as-president-ceo-and-board-director) 節目開頭他談了個人錯誤與「I'm 100% back」。這是復職後的公開訪談，但模型策略本身不是這次復職新聞的主題 |
| 逐字稿性質 | 本報告核對的是 Noise 依音訊自動轉寫的逐字稿，頁面自己註明可能有誤。沒有逐字核對原音。[逐字稿](https://bringnoise.com/s/no-priors/e/no-priors-192/transcript) |
| 二手整理 | 動區 12/26；另有一篇掛名 NVIDIA Newswire、日期 2026-12-26 的整理。後者網域不是 nvidia.com，本報告不當成輝達官方新聞稿，只當二手整理對照。[NVIDIA Newswire](https://www.nvidianewswire.com/news/jensen-huang-nvidia-frontier-ai-model-company-no-priors) |

### 2.3 原話與語境

以下英文來自上述自動逐字稿，時間碼是該逐字稿的標記。

| 時間碼 | 原話（自動轉寫） | 語境 |
|---|---|---|
| 約 15:53 | "And NVIDIA is going to be a frontier AI model company." | 接在談供應鏈全程掌控、實體安全與新事業模式之後，不是單獨的產品發布 |
| 約 16:23 | "As you know, we're frontier not just in language, we're frontier in Physical AI, robotics technology, biology, transportation..." | 這句和後面「語言除外」互相矛盾。較可能是轉寫錯誤，因為約四分鐘後他明確把語言排除。本報告沒有聽原音，不能斷定 |
| 約 20:15 | "With the exception of language, We are the frontier. We define the frontier on every every other sector." | 回應 Gavin Baker 問輝達開源模型會在前沿，還是落後一步。動區採用的是這一段 |
| 約 20:59 | "It is really extraordinary. It's built on a foundation of Nemotron 4. And so, Nemotron 4 is going to put us very close to the frontier." | 談 Mistral 5 |
| 約 21:32 | "We build the fundamental core. They fine-tune it and they reinforcement, learn it. Into extraordinary levels." | 分工：輝達做核心，夥伴做微調與強化學習 |
| 約 21:32 | "It doesn't need to be a frontier general purpose model." | 他預期 OpenAI、Anthropic、Gemini、Grok、Muse 會做好通用能力 |
| 約 22:05 | "We're gonna see we're gonna see Super specialized intelligence." | 他認為通用模型在高度專業用途上不容易勝過專業模型。轉寫作 "The general general purpose model can compete"，語意不完整，動區寫成「通用模型很難和專業模型競爭」，與前後文一致，但不是可核對的逐字 |
| 約 22:42 | "we also. Have a genuine Interest In ensuring diversity of computing." 以及 "our incentives are completely transparent, completely aligned." | 回應企業可以自己做後訓練、成為智慧公司的說法 |
| 約 18:46 | 企業需要的資安工作，"the vast 99%" "ought to be done" "With open models and free models." | 理由是防守方要用大量近乎免費的模型，對抗攻擊方的單一強模型 |

### 2.4 二手編譯落差

1. **場合與日期沒有落差。** 動區寫 12 月 22 日公開、No Priors、兩位主持人，與節目頁一致。
2. **「語言以外已站上前沿」應標成當事人主張。** 動區標題把它寫成結論。原話是黃仁勳的判斷，節目上沒有附分數。
3. **Mistral 5「建立在 Nemotron-4 的基礎上」是黃仁勳的說法，和 Mistral 自己的文件不一致。** 【事實】Mistral 2026-12-17 發布 Mistral 5 Nano 與 Flash 預覽，寫明與 NVIDIA 及 Nemotron Coalition 密切合作開發，預訓練由 Mistral 與 Nemotron 的預訓練團隊合作，後訓練由 Mistral 做。[Mistral](https://mistral.ai/news/mistral-5/) Hugging Face 模型卡寫：「Pretrained from scratch with no base model」，並寫「Jointly pretrained with NVIDIA through the Nemotron Coalition」。模型卡沒有提到 Nemotron 4。[模型卡](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview) 另外，Nemotron 4 Super 截至 12/01 新聞稿仍是「預計 2027 年初」才提供，所以 Mistral 5 不可能是拿已經釋出的 Nemotron 4 權重再微調。比較站得住的理解是：雙方共同預訓練、共享研發，而不是 Mistral 5 從 Nemotron 4 衍生。
4. **聯盟的起點本來就是共同開發。** 【事實】2026-03-16 輝達宣布 Nemotron Coalition，首批成員包括 Mistral AI、Perplexity、Cursor、LangChain 等。新聞稿寫第一個專案是 Mistral AI 與 NVIDIA 共同開發的基礎模型，並將成為接下來 Nemotron 4 系列的基礎。[輝達投資人新聞稿](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Launches-Nemotron-Coalition-of-Leading-Global-AI-Labs-to-Advance-Open-Frontier-Models/) 這和「Mistral 建立在已完成的 Nemotron 4 之上」方向相反。
5. **授權不是同一種「開放」。** 動區說五條都可以下載並自行調整，方向正確，但沒有區分授權。已核對到的授權見下一節。Mistral 5 Flash 用的是 Mistral 5 Ecosystem Open-Weight License，不是輝達的授權。

---

## 三、輝達的模型版圖

【分析】輝達不是在做另一個面向消費者的 ChatGPT。公開產品是開放權重的語言模型底座，加上物理 AI、機器人、自駕、生物、天氣、結構化資料等垂直基礎模型，再加一層企業推論軟體。

| 系列 | 定位 | 開放程度 | 商業用途 |
|---|---|---|---|
| Nemotron（語言） | 企業代理、程式與知識工作的開放底座。Nemotron 4 是新一代多模態系列，先出 Super，之後是 Ultra 與 Lightning | 2026-05-28 Linux Foundation 宣布，輝達未來的 Nemotron、Cosmos、Isaac GR00T、Ising 將採用 OpenMDW-1.1。Nemotron 3.5 Super VL 的模型頁標示 OpenMDW-1.1 | 企業用自己的資料後訓練，在自有機房或雲端執行。Nemotron 4 Super 預計 2027 年初，尚未釋出 |
| Nemotron 3.5 Decision | 約 80 億參數的決策模型，從給定選項回傳機率，給代理做工具選擇、分流、是否升級 | 2026-12-15 技術部落格寫已可取得。NVFP4 版本授權為 OpenMDW 1.1，並寫可供商業或非商業使用。底層元件另有 Nemotron Open Model License 與 Apache 2.0 | 放在代理流程裡，減少每一步都呼叫大模型的成本 |
| Cosmos（物理 AI） | 世界基礎模型。Cosmos 3（2026-06-01）把世界生成、物理推理與動作生成放在同一個模型 | 官方稱為 frontier open platform，並提供開放資料與訓練框架。Cosmos 3 當下的授權名稱，本報告沒有在模型卡上逐一核對；Linux Foundation 說的是未來版本採用 OpenMDW | 機器人、自駕模擬、合成資料。GR00T 2 官方寫明建立在 Cosmos 上 |
| GR00T（機器人） | 人形與關節式機器人的世界動作模型。GR00T 2 於 2026-12-01 宣布 | 新聞稿稱 open。早期取用當時寫 coming soon。GR00T 2 的授權全文，本報告沒有打開核對 | Foxconn 用於伺服器製造自動化，Siemens 評估工業用途，Nexuni 測試洗衣處理。這些是新聞稿中的測試或評估，不是已大規模上線的證明 |
| Alpamayo（導航與自駕） | 自駕與導航。Alpamayo 2 Super 用於 robotaxi 與自駕車；Alpamayo 2 Edge 是 20 億參數，延伸到工業車輛、人形、移動機器人與四足 | Alpamayo 2 Super 於 2026-08-04 開放商業使用，授權 OpenMDW-1.1，涵蓋微調、衍生模型與商業再散布 | Caterpillar 用於工程設備，Serve Robotics 測試人行道配送。新聞稿同樣是採用或測試的說法 |
| BioNeMo（生物） | 生物與醫療模型家族。CodonFM 5B 與 Arc Institute 合作，處理 RNA 中的靜默突變 | 新聞稿稱 CodonFM 5B 為 open model，並寫當時已可取得。授權名稱本報告未逐一核對 | 精準醫療、治療設計。新聞稿點名 Therna Biosciences |
| Earth-2（天氣氣候） | 天氣與氣候 AI 模型與工具 | 2026-01-26 輝達部落格稱為 fully open 的天氣 AI 軟體堆疊 | 氣象機構、企業與研究者在自己的基礎設施上執行與微調 |
| Kumo（結構化資料） | 表格與交易資料的預測模型，屬 NVIDIA Agent Knowledge Foundation | 新聞稿稱 open predictive models | DoorDash、Expedia、PayPal 用於詐欺、推薦與需求預測 |
| NIM（企業推論層） | 把模型包成可部署的推論微服務，不是另一個基礎模型 | 開發與測試可免費使用；正式環境要 NVIDIA AI Enterprise 授權。自管系統的一年訂閱標價為每 GPU 4,500 美元 | 企業把模型部署成正式服務。這是軟體收入，不是開放權重本身 |

來源：[Linux Foundation，2026-05-28](https://www.linuxfoundation.org/press/linux-foundation-releases-openmdw-1.1-nvidia-adopts-openmdw-for-cosmos-isaac-gr00t-ising-and-nemotron-ai-model-families)；[輝達新聞稿，2026-12-01](https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries)；[Nemotron 3.5 Decision 技術部落格，2026-12-15](https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/)；[Decision 模型卡](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4)；[Cosmos 3，Hugging Face，2026-06-01](https://huggingface.co/blog/nvidia/cosmos-3-for-physical-ai)；[Cosmos 產品頁](https://www.nvidia.com/en-us/ai/cosmos/)；[GR00T 2 研究頁](https://research.nvidia.com/labs/gear/gr00t-2/)；[Alpamayo 2 Super，2026-08-04](https://blogs.nvidia.com/blog/alpamayo-2-super-open-model-now-available/)；[Earth-2，2026-01-26](https://blogs.nvidia.com/blog/nvidia-earth-2-open-models/)；[NIM](https://www.nvidia.com/en-us/ai-data-science/products/nim-microservices/)；[AI Enterprise 標價](https://docs.nvidia.com/ai-enterprise/planning-resource/licensing-guide/latest/pricing.html)；[Nemotron 3.5 Super VL 模型頁](https://artificialanalysis.ai/models/nemotron-3-5-super-vl)。

**語言落差的數字【事實】：**

| 模型 | Intelligence Index | 備註 |
|---|---|---|
| Claude Opus 5.6（max） | 65 | 目前排行榜最高 |
| GPT-6.3 Astra（max） | 61 | |
| Gemini 4 Neon（xhigh） | 59 | |
| Kimi K3.2 Flash（max） | 44 | 開放權重前段 |
| Mistral 5 Flash（max） | 37 | 與輝達合作開發的開放模型 |
| Nemotron 3.5 Super VL | 13 | 輝達目前已公開、榜上有分數的語言模型 |

來源：[Artificial Analysis 排行榜](https://artificialanalysis.ai/leaderboards/models)，本報告於 2026-12-27 讀取。注意：2026-10-15 Artificial Analysis 文章寫 Nemotron 3.5 Super VL 得 26 分，並稱它是當時領先的美國開放權重模型。[該文](https://artificialanalysis.ai/articles/nemotron-3-5-super-and-bolt) 2026-12-18 指數改版到 v5.1 時，官方說各模型平均大約低 3 分，不足以解釋 26 到 13。本報告不推測原因，只採用目前模型頁與排行榜上的 13。Mistral 自己 12/17 寫 Flash 在 v5.0.2 為 40.4，和現在榜上的 37 接近，方向一致。

輝達新聞稿對 Nemotron 4 Super 的效率說法是：在程式、數學與多語言測試上，吞吐量最高可達同類的 5 倍。這是速度，不是智力分數，而且模型還沒公開給外部評測。

---

## 四、為什麼輝達要自己做模型

以下四點是【分析】，事實依據寫在各點裡。

### 4.1 互補品商品化

模型是晶片的互補品。開放模型越強、越能被企業下載，企業就越有理由自己部署、做後訓練，推論量也越大，算力需求跟著增加。黃仁勳在訪談裡把這層利益說出來了：輝達有真實的興趣維持運算的多元，而且誘因一致。科斯托蘭尼 12/24 報告引用的 Futurum 2026 年 9 月調查也是同一方向：42% 的企業已在生產環境運行開源權重模型，該調查的標題寫企業擁抱開放權重，但基礎設施賣家獲利最多。同一份報告也提醒，企業計量支出仍高度集中在閉源 API，開源權重的支出占比當時約 5%。所以「開源帶動推論」是中期方向，不是已經反映在支出結構上的完成式。

### 4.2 對沖閉源巨頭與自研晶片的雙重夾擊

如果前沿模型只剩少數閉源公司，這些公司既是輝達的大客戶，也有能力用採購量、自研 ASIC 或 TPU 壓低硬體的議價空間。開放底座讓更多企業和國家不必只向那幾家買模型，需求來源比較分散。科斯托蘭尼 12/24 的限定仍然適用：中期開源推論偏有利輝達，因為企業自建時最省事的仍常是輝達全棧；長期開源推論最容易被 ASIC、TPU、AMD 分食。開放模型擴大的是算力需求，不保證這份需求都留在輝達。

### 4.3 下一個十年的物理 AI

文字與通用聊天已經有 OpenAI、Anthropic、Google 等強勢業者。機器人、自駕、工業模擬與世界模型還沒有同樣清楚的壟斷者，而且訓練高度依賴模擬、合成資料與大量算力。輝達在這些領域同時賣模擬平台、機器人與車用運算，以及開放模型。黃仁勳說語言以外的四條線定義了前沿，就是把公司定位放在這塊。這是自我評價，但是產品線的方向與 12/01 新聞稿一致：GR00T 2、Alpamayo 2 Edge、CodonFM 都在那次一起公布。

### 4.4 軟硬協同的參考設計

自己做模型，輝達可以示範新硬體與低精度格式怎麼跑。已核對的例子：Nemotron 3.5 Super VL 以 NVFP4 釋出，Artificial Analysis 在 10/15 寫它與 BF16 的指數分數相差不到 0.1 分；Nemotron 3.5 Decision 的 NVFP4 版本寫明原生 4 位元執行要用 Blackwell GPU。模型因此也是晶片的展示品。本報告沒有在這次訪談裡找到黃仁勳點名 Blackwell 或 Rubin 的段落，所以「為了展示某一代晶片」是推論，不是他這次的原話。

---

## 五、競合張力與紅線

【分析】下表的「目前可接受的邊界」是根據黃仁勳這次的分工說法，以及各家已公開的產品路線歸納，不是對方公司的正式承諾。

| 對象 | 關係 | 目前可接受的邊界 | 可能引發反彈的紅線 |
|---|---|---|---|
| OpenAI | 大客戶，也是通用閉源模型的領先者。2026-07 補簽了輝達發起的開放權重公開信，但前沿仍閉源 | 輝達做開放底座，並公開預期 OpenAI 繼續做好通用能力 | 輝達推出付費的通用聊天訂閱，或用封閉的前沿通用 API 直接搶同一批企業預算 |
| Anthropic | 大客戶。沒有簽署開放權重公開信；2026-12 讓下一代 Opus 限制協助 LLM 預訓練研究 | 輝達不需要在通用能力上贏過它，只求接近後再專精 | 同上；另外若輝達的開放模型被用來規避它對研究用途的限制，關係會更緊，但這不是輝達已宣布的做法 |
| Google | 既競爭又重疊：Gemini 閉源、Gemma 開放；TPU 是輝達的替代算力 | 開放模型市場可以並存 | 輝達若把開放模型綁死在只能用自家晶片，或反過來被客戶視為在模型層與雲端正面競爭 |
| Meta | 開放與閉源之間擺盪。2026-08 回到部分開放權重，最強的 Muse 系列仍走 API | 兩邊都釋出開放權重，爭的是誰成為企業後訓練的底座 | 輝達若開始保留最強權重、改走閉源 API，就失去和 Meta 開放路線的差異，也會動搖自己的公開立場 |
| Microsoft／AWS | 雲端通路，也在做自研晶片與自家模型。Microsoft 簽了公開信；Amazon 沒簽 | 開放模型可以放在這些雲上跑，NIM 也在雲市集提供 | 輝達若把模型能力做成只在自家雲或只綁自家系統的服務，會和雲端客戶的模型與晶片策略衝突 |
| DeepSeek／Qwen 等中國開源陣營 | 開放權重的能力競爭者。目前榜上開放模型分數高於輝達已公開的 Nemotron | 輝達的公開策略是和歐美夥伴一起把開放語言能力拉近，而不是封鎖這些模型 | 若輝達改為支持限制開放權重，會和它 2026-07-24 的公開信相反。目前沒有這種轉向 |

**目前看得到的邊界【分析】：** 不搶消費者訂閱，不把最強通用閉源 API 當成產品，把權重和後訓練工具交給客戶與夥伴。黃仁勳點名的夥伴是 Perplexity、Mistral、Cognition；12/01 新聞稿列的聯盟成員還包括 Baseten、H Company、NAVER、Nous Research，以及後來加入的資安公司。

**會跨線的情況【分析】：**

1. 推出與 ChatGPT、Claude 直接競爭的付費通用助理，並用通路或捆綁去推。
2. 最強的 Nemotron 不再開放權重，改成只有輝達能提供的閉源服務。
3. 開放權重附帶條件，實質上要求只能跑在輝達硬體或 NIM 付費層上。目前核對到的 OpenMDW-1.1 是寬鬆授權，沒有看到這種綁定；NIM 正式環境收費，但開放權重本身可以不經 NIM 使用。
4. 在供應分配上，讓自家模型團隊優先於大客戶取得最新系統。這次訪談沒有談到分配，列為觀察項，不是已發生的事。

---

## 六、對開源與閉源之戰，以及投資結構的意涵

### 6.1 開源陣營的算力靠山

【事實】12/25 基準報告的格局是：孫正義 2026-12-23 反對開放權重，並呼籲 G20 討論監管，但沒有提出具體管制方案；輝達 2026-07-24 發起開放權重公開信；Meta 在開放與閉源之間擺盪，最強模型仍閉源；阿里旗艦 Qwen4-Max 只提供 API。

【分析】輝達這次把角色從「支持別人開源」推進到「自己做前沿開放模型」。差別在於：公開信是政策立場，Nemotron Coalition 與五條模型線是用研發和算力去生產開放模型。對擔心閉源與算力集中的人，這是一股反向力量，因為企業、主權 AI 與研究者多了一個可以下載、可以後訓練的來源。

限制也要同時寫上：

- 語言能力目前追不上閉源前沿，也追不上部分中國開放模型。靠山的立場很清楚，產品還沒證明追上。
- 開放的是權重、部分資料與配方。正式環境的 NIM 與 CUDA 仍是輝達的專有或付費層。
- 算力集中不會因為模型開放就消失。12/25 基準報告已指出，瓶頸還包括先進製程、加速晶片、雲端、電力與資料中心資本。

### 6.2 對輝達商業模式的結構影響

只做結構分析，不給買賣建議。

- **收入來源沒有改成賣模型。** 這次公開的路線是免費或開放的權重，加上硬體、系統，以及 NIM／AI Enterprise 這類軟體授權。模型是擴大部署的手段。
- **和科斯托蘭尼 12/24 的觀察一致的部分：** 開源普及帶動推論量，中期偏有利輝達；但要把輝達看成護城河目前很寬、而不是永遠沒有替代的龍頭。長期要看開源推論會不會被其他加速器分走。
- **新增的觀察，而不是新的買賣結論：** 如果 Nemotron 4 在 2027 年初的外部評測仍明顯落後開放權重前段，輝達作為「開放語言前沿供應者」的說服力會下降，但它在物理 AI 與硬體上的位置不會因此自動消失。反過來，如果 Nemotron 4 接近開放權重前段，企業後訓練的起點會更多落在輝達的工具鏈上。
- **治理背景不是這份報告的主題，但會影響執行。** 董事會恢復黃仁勳職務的同一份新聞稿寫到，獨立董事委員會的調查會進行到結論，並設立國家安全與出口管制委員會，以及開始尋找向董事會提名與公司治理委員會報告的首席法遵長。黃仁勳在訪談裡也把董事會監督 AI 安全、以及法遵長，和模型公司的轉型放在一起談。

---

## 七、風險與後續追蹤

### 7.1 執行風險

1. **語言競爭力還沒被證明。** 已公開的 Nemotron 3.5 Super VL 在目前指數是 13。Nemotron 4 Super 的「接近前沿」要等權重釋出和外部評測。
2. **客戶關係。** 現在的說法刻意避開通用閉源市場。若產品路線改成直接賣通用模型服務，OpenAI、Anthropic、Google 與雲端客戶的反應會變成風險。
3. **研發成本與注意力。** 同時做五條模型線、聯盟協調與晶片，會消耗研發與算力。本報告沒有找到輝達單獨揭露的模型研發費用，不能估算這筆成本占營收多少。
4. **開放的邊界被重新定義。** 若未來授權改嚴、或最強模型改為不釋出，輝達作為開源靠山的意義會下降。Mistral 5 使用自己的生態開放權重授權，也說明聯盟產出的模型不一定沿用輝達的授權。
5. **垂直領域的「前沿」缺少獨立對照。** 物理 AI、機器人、自駕、生物的領先說法，目前主要來自輝達與合作夥伴。

### 7.2 值得盯的指標

| 指標 | 為什麼看 | 目前已知 |
|---|---|---|
| Nemotron 4 Super 的釋出日與外部智力分數 | 驗證「非常接近前沿」 | 官方：2027 年初，沒有給日期。對照組：現在 Nemotron 3.5 Super VL 為 13，Mistral 5 Flash 為 37，Kimi K3.2 Flash 為 44，Opus 5.6 為 65 |
| Nemotron 4 的授權是否維持 OpenMDW-1.1 | 判斷開放是否延續 | 未來 Nemotron 系列已宣布採用 OpenMDW-1.1；4 Super 尚未釋出 |
| 輝達是否推出付費通用聊天或閉源通用 API | 是否跨過客戶紅線 | 這次訪談的說法是不做必須成為前沿的通用模型 |
| GR00T 2、Alpamayo、Cosmos 的外部採用與獨立評測 | 驗證垂直領域的領先是否只是自我評價 | 新聞稿有合作夥伴測試名單；GR00T 2 早期取用在 12/01 時尚未全面開放 |
| 企業開源權重的支出占比，以及推論是否轉向其他加速器 | 開源是否真的變成輝達的算力需求，還是被 ASIC、TPU、AMD 分走 | 沿用 12/24 基準：生產環境採用上升，但支出仍集中在閉源 API |
| 法遵長任命與獨立調查進度 | 治理是否影響模型與出口相關的執行 | 11/23 新聞稿：開始尋找首席法遵長；調查將進行到結論 |

---

## 八、資料缺口

- No Priors 原音沒有逐字聽過。16:23「not just in language」與 20:15「exception of language」的矛盾，只能標成轉寫疑義。
- Cosmos 3、GR00T 2、CodonFM 5B 各自模型卡上的授權名稱，沒有逐一打開核對。已核對的是 Linux Foundation 對未來版本的採用聲明，以及 Alpamayo 2 Super、Nemotron 3.5 Decision、Nemotron 3.5 Super VL 的授權標示。
- 輝達模型研發的單獨費用，查無公開拆分。
- 「語言以外四條線定義前沿」沒有獨立跨實驗室排名可引用。
- 2026-10-15 的 26 分與目前的 13 分之間，指數改版只能解釋一小部分，其餘原因未查到說明。

---

## 來源

- 動區，2026-12-26：https://www.blocktempo.com/jensen-huang-nvidia-frontier-ai-model-company-open-models/
- No Priors 逐字稿（自動轉寫），2026-12-22：https://bringnoise.com/s/no-priors/e/no-priors-192/transcript
- NVIDIA Newswire 二手整理，2026-12-26：https://www.nvidianewswire.com/news/jensen-huang-nvidia-frontier-ai-model-company-no-priors
- 輝達新聞稿，開放模型，2026-12-01：https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries
- 輝達新聞稿，恢復黃仁勳職務，2026-11-23：https://nvidianews.nvidia.com/news/nvidia-board-reinstates-jensen-huang-as-president-ceo-and-board-director
- Nemotron Coalition，2026-03-16：https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Launches-Nemotron-Coalition-of-Leading-Global-AI-Labs-to-Advance-Open-Frontier-Models/
- Mistral 5，2026-12-17：https://mistral.ai/news/mistral-5/
- Mistral 5 Flash 模型卡：https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview
- Artificial Analysis 排行榜：https://artificialanalysis.ai/leaderboards/models
- Artificial Analysis，Nemotron 3.5 Super VL：https://artificialanalysis.ai/models/nemotron-3-5-super-vl
- Artificial Analysis，2026-10-15：https://artificialanalysis.ai/articles/nemotron-3-5-super-and-bolt
- Artificial Analysis 指數 v5.1，2026-12-18：https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5-1
- Linux Foundation OpenMDW，2026-05-28：https://www.linuxfoundation.org/press/linux-foundation-releases-openmdw-1.1-nvidia-adopts-openmdw-for-cosmos-isaac-gr00t-ising-and-nemotron-ai-model-families
- Nemotron 3.5 Decision，2026-12-15：https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/
- Decision 模型卡：https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4
- Cosmos 3，2026-06-01：https://huggingface.co/blog/nvidia/cosmos-3-for-physical-ai
- Alpamayo 2 Super，2026-08-04：https://blogs.nvidia.com/blog/alpamayo-2-super-open-model-now-available/
- Earth-2，2026-01-26：https://blogs.nvidia.com/blog/nvidia-earth-2-open-models/
- NIM：https://www.nvidia.com/en-us/ai-data-science/products/nim-microservices/
- AI Enterprise 標價：https://docs.nvidia.com/ai-enterprise/planning-resource/licensing-guide/latest/pricing.html
- 本地對照：/workspace/ai-finance/open-vs-closed/baseline-2026-12-25.md；/workspace/ai-finance/nvda/baseline-kosto-NVDA-2026-12-24.md；/workspace/kostolany/research/NVDA-2026-12-24.md

---
status: complete
producer: AI科技與財經研究
written_at: 2026-12-27 (Asia/Taipei)
version: 1
