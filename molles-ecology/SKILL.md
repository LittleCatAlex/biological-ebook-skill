---
name: molles-ecology
description: "Comprehensive ecology knowledge base and IBO problem-solving toolkit from \"生態學：概念與應用（第七版）\" (Ecology: Concepts and Applications, 7th Edition) by Manuel C. Molles Jr. (Taiwan translation led by 趙榮台, 金恆鑣). Covers all 7 parts and 24 chapters: natural history & evolution, physiological/behavioral adaptations, population dynamics & life histories, species interactions, communities & ecosystems, landscape/geographic/global ecology, and ecoinformatics in Traditional Chinese (Taiwanese terminology)."
---

<!-- argument-hint: [topic, model name, or chapter number] -->

# 生態學：概念與應用（第七版）知識庫與生奧解題手冊
**作者**：Manuel C. Molles Jr.｜**總召集**：趙榮台、金恆鑣（美商麥格羅・希爾／東華書局，第7版）｜**篇幅**：572+ 頁，7 篇 24 章｜**語系**：繁體中文（台灣生態學標準譯名）

## 使用指引（How to Use）
- **無引數**：載入七大篇核心生態架構與全書 24 章目錄。
- **依主題／章節**：詢問如 `沃爾特氣候圖`、`哈溫定理`、`功能性反應`、`生命表`、`洛特卡－沃爾泰拉`、`營養串聯`、`島嶼生物地理` 或 `生態資訊學`，或指定章節（如 `ch04`、`ch10`、`ch13`、`ch24`），載入對應 `chapters/*.md` 精讀。
- **考前速查**：配合 [cheatsheet.md](cheatsheet.md)（決策準則、公式與統計臨界值）、[patterns.md](patterns.md)（六大生態模型推演範式）與 [glossary.md](glossary.md)（台灣生態學雙語辭典）。

當查詢主題未涵蓋於下方核心架構時，請先讀取對應之 `chapters/*.md` 檔案再作答。

---

## 七大篇核心架構（Core Frameworks）

1. **導論、自然史與演化（Ch 01–04）**：生態學橫跨個體至生物圈八個層級；大氣環流三胞與柯氏力塑造九大陸域生物群集區系，沃爾特氣候圖（$10^\circ\text{C} = 20\text{ mm}$）直觀界定乾季（Ch 02）。水域依水文循環與湖泊 $4^\circ\text{C}$ 季節翻轉運行，河川連續體概念連結上游撕食者至下游收集者（Ch 03）。天擇（穩定／單向／分向擇汰）與遺傳漂變驅動等位基因頻率偏離哈溫平衡，結合共園試驗區辨表型可塑性與遺傳生態型（Ch 04）。
2. **個體對環境的適應（Ch 05–08）**：微氣候決定實際熱／水壓力；熱收支 $H_s = H_m \pm H_{cd} \pm H_{cv} \pm H_r - H_e$ 與水勢梯度調控外溫／內溫動物與 $C_3/C_4/\text{CAM}$ 植物生理策略，$\delta\text{D}$ 追蹤植物根系水源（Ch 05, 06）。功能性反應（I/II/III 型）與最適覓食理論量化捕食者效率（Ch 07）。性擇塑造兩性異形，漢彌爾頓法則（$rB > C$）解釋親緣選擇與真社會性利他行為（Ch 08）。
3. **族群生態學（Ch 09–12）**：基本棲位受種間交互作用壓縮為實現棲位，空間分布由 $s^2/\bar{x}$ 檢定（Ch 09）。統合族群維持區域存續；同齡／靜態生命表算出 $R_0 = \sum l_x m_x$、世代時間 $T$ 與內稟增長率 $r$（Ch 10）。指數成長 $\frac{dN}{dt}=rN$ 受負荷量 $K$ 限制成邏輯斯曲線 $\frac{dN}{dt}=r_{\max}N(1-N/K)$，於 $K/2$ 達最大增速（Ch 11）。生活史受子代數／體型與繁殖／存活權衡約束，分 $r/K$ 與 Grime C-S-R 三策略（Ch 12）。
4. **種間交互作用（Ch 13–15）**：同種單殖林呈 $-3/2$ 自疏律；高斯競爭排斥驅動性狀置換，洛特卡－沃爾泰拉競爭等斜線於種內競爭大於種間競爭時（$K_1/\alpha_{12} > K_2$ 且 $K_2/\alpha_{21} > K_1$）穩定共存（Ch 13）。寄生者操縱宿主行為、捕食者－獵物振盪因空間避難所（Huffaker 實驗）得以維持（Ch 14）。互利共生受成本－收益環境脈絡翻轉控制（Ch 15）。
5. **群集與生態系（Ch 16–20）**：夏農－維納指數 $H' = -\sum p_i \ln p_i$ 整合豐富度與均勻度；中度擾動假說（IDH）維持最高多樣性（Ch 16）。食物網關鍵物種（*Pisaster* 海星）、明顯競爭與由上而下營養串聯（Ch 17）共同調控初級／次級生產量（陸域受 AET 限制、淡水受 P 限制、遠洋受 Fe 限制）（Ch 18）。分解速率受溫濕度與 C:N／木質素比調控，河川養分遵循螺旋長度 $S=S_w+S_b$，演替依促進／忍耐／抑制三模型推進至動態穩定（Ch 19, 20）。
6. **大尺度生態學（Ch 21–23）**：地景嵌塊體形狀決定邊緣效應，廊道提升破碎棲地聯結度（Ch 21）。物種－面積關係 $S = CA^Z$ 與 MacArthur–Wilson 島嶼遷入／滅絕平衡決定島嶼種數與滅絕風險（Ch 22）。聖嬰－南方震盪（ENSO）與人為碳／氮通量變遷重塑全球生物地質化學循環（Ch 23）。
7. **生態學與生態資訊學（Ch 24）**：台灣中文第七版原創收錄之新典範——透過數據生命週期、品管（QA/QC）、**EML 詮釋資料語言**與開放倉儲（DataONE、GBIF、LTER）促成跨時空生態整合分析與數據倫理。

---

## 章節總目錄（Chapter Index）

| # | 章節連結與標題 | 篇別 | 核心概念與模型 |
|---|---|---|---|
| 01 | [緒論：歷史上的根基與發展中的新領域](chapters/ch01-introduction-historical-foundations.md) | 導論 | 組織八層級、林鶯生態棲位、穩定同位素、樹冠層與古花粉 |
| 02 | [陸域的生命](chapters/ch02-life-on-land.md) | 篇一 | 三胞環流與科氏力、沃爾特氣候圖、土壤剖面、九大群集區系、PDSI |
| 03 | [水中的生命](chapters/ch03-life-in-water.md) | 篇一 | 水文循環、海洋與珊瑚礁、河川連續體概念、湖泊翻轉、IBI 指數 |
| 04 | [族群遺傳學和天擇](chapters/ch04-population-genetics-natural-selection.md) | 篇一 | 共園生態型、哈溫定理、三模式擇汰、遺傳漂變與抗藥性演化 |
| 05 | [生命與溫度的關係](chapters/ch05-temperature-relations.md) | 篇二 | 微氣候、熱適應曲線、熱收支方程、外溫／內溫／蟄伏冬眠 |
| 06 | [生命與水的關係](chapters/ch06-water-relations.md) | 篇二 | VPD 與水勢、陸生水分收支、水生滲透調節、$\delta\text{D}$ 追蹤水源 |
| 07 | [生命與能量、營養的關係](chapters/ch07-energy-and-nutrient-relations.md) | 篇二 | C3/C4/CAM 與化能自營、C:N 比、功能性反應 I/II/III、最適覓食 |
| 08 | [生命與社會的關係](chapters/ch08-social-relations.md) | 篇二 | 性擇與兩性異形、漢彌爾頓法則 $rB>C$、合作繁殖與真社會性 |
| 09 | [族群的分布與豐度](chapters/ch09-population-distribution-abundance.md) | 篇三 | 基本／實現棲位、$s^2/\bar{x}$ 空間格局、體型－密度異速關係、稀有度 |
| 10 | [族群動態](chapters/ch10-population-dynamics.md) | 篇三 | 播遷與統合族群、三型生命表與存活曲線、$R_0$／$T$／$r$ 推導 |
| 11 | [族群成長](chapters/ch11-population-growth.md) | 篇三 | 幾何 $\lambda$ 與指數成長、邏輯斯成長與 $K/2$ 拐點、密度依變調控 |
| 12 | [生活史](chapters/ch12-life-histories.md) | 篇三 | 子代數／體型權衡、GSI 生殖投資、$r/K$、Grime C-S-R 與魚類三策略 |
| 13 | [競爭](chapters/ch13-competition.md) | 篇四 | $-3/2$ 自疏律、競爭排斥、洛特卡－沃爾泰拉等斜線、性狀置換 |
| 14 | [利用對方的交互作用](chapters/ch14-exploitative-interactions.md) | 篇四 | 寄生操縱與防禦、捕食者－獵物振盪模型、Huffaker 避難所、生物防治 |
| 15 | [互利共生](chapters/ch15-mutualism.md) | 篇四 | 菌根機能平衡、蟻－植物、珊瑚蟲黃藻、基勒成本－收益模型 |
| 16 | [物種豐度和多樣性](chapters/ch16-species-abundance-diversity.md) | 篇五 | 對數常態分布、夏農－維納 $H'$、環境異質性、中度擾動假說 IDH |
| 17 | [種間交互作用與群集結構](chapters/ch17-species-interactions-community-structure.md) | 篇五 | 食物網與強弱連結、關鍵物種、明顯競爭與營養串聯 |
| 18 | [初級與次級生產量](chapters/ch18-primary-secondary-production.md) | 篇五 | 陸域 AET 與水域 N/P/Fe 限制、由上而下／由下而上控制、生態效率 |
| 19 | [養分循環與滯留](chapters/ch19-nutrient-cycling-retention.md) | 篇五 | 碳氮磷循環、C:N 與木質素分解、河川養分螺旋、Hubbard Brook 滯留 |
| 20 | [演替與穩定性](chapters/ch20-succession-stability.md) | 篇五 | 初／次生演替、Connell-Slatyer 三模型、抵抗力與恢復力、復育生態 |
| 21 | [地景生態學](chapters/ch21-landscape-ecology.md) | 篇六 | 嵌塊體形狀與邊緣效應、破碎化廊道、生物工程師與都市地景 |
| 22 | [地理生態學](chapters/ch22-geographic-ecology.md) | 篇六 | 物種－面積 $S=CA^Z$、MacArthur-Wilson 島嶼平衡理論、緯度梯度 |
| 23 | [全球生態學](chapters/ch23-global-ecology.md) | 篇六 | 聖嬰－南方震盪 ENSO、全球氮碳循環變遷與森林火生態學 |
| 24 | [生態資訊學：生態研究的新典範](chapters/ch24-ecoinformatics.md) | 篇七 | 生態數據異質性、數據生命週期、EML 詮釋資料、DataONE 與數據倫理 |

---

## 專題快速檢索（Topic Index）
- **氣候圖、土壤與陸／水域生物群集區系** → [ch02](chapters/ch02-life-on-land.md), [ch03](chapters/ch03-life-in-water.md)
- **哈溫定理、天擇模式與遺傳漂變** → [ch04](chapters/ch04-population-genetics-natural-selection.md)
- **熱／水分收支、VPD、穩定同位素與最適覓食** → [ch05](chapters/ch05-temperature-relations.md), [ch06](chapters/ch06-water-relations.md), [ch07](chapters/ch07-energy-and-nutrient-relations.md)
- **性擇與漢彌爾頓法則 ($rB>C$)** → [ch08](chapters/ch08-social-relations.md)
- **生命表 ($R_0, T, r$)、邏輯斯成長與 C-S-R 生活史** → [ch09](chapters/ch09-population-distribution-abundance.md)–[ch12](chapters/ch12-life-histories.md)
- **洛特卡－沃爾泰拉競爭與捕食、互利成本收益** → [ch13](chapters/ch13-competition.md), [ch14](chapters/ch14-exploitative-interactions.md), [ch15](chapters/ch15-mutualism.md)
- **夏農 $H'$、IDH、關鍵物種與營養串聯** → [ch16](chapters/ch16-species-abundance-diversity.md), [ch17](chapters/ch17-species-interactions-community-structure.md), [ch18](chapters/ch18-primary-secondary-production.md)
- **養分螺旋、演替三模型與穩定性** → [ch19](chapters/ch19-nutrient-cycling-retention.md), [ch20](chapters/ch20-succession-stability.md)
- **地景邊緣效應、島嶼平衡 $S=CA^Z$、ENSO 與 EML** → [ch21](chapters/ch21-landscape-ecology.md)–[ch24](chapters/ch24-ecoinformatics.md)

---

## 輔助檔案與範疇限制（Supporting Files & Scope）
- [glossary.md](glossary.md)（台灣生態學專有名詞辭典）｜[patterns.md](patterns.md)（六大核心定量推演範式）｜[cheatsheet.md](cheatsheet.md)（決策準則、公式表與附錄 A 統計臨界值）。
- **範疇說明**：本 Skill 源自 Manuel C. Molles Jr.《生態學：概念與應用（第七版）》繁體中文版（全 3 冊掃描 PDF 經 RTX 5060 GPU 雙欄 RapidOCR 辨識合成）；原書圖表與攝影案例已重構為文字、方程式與比較表格，並完整收錄中文版原創之第 24 章與附錄統計臨界值。分子／細胞與生理機制延伸可搭配 [campbell-biology](../campbell-biology/SKILL.md) 與 [biology-olympiad-lectures](../biology-olympiad-lectures/SKILL.md) 使用。
