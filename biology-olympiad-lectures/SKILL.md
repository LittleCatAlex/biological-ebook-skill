---
name: biology-olympiad-lectures
description: "Knowledge base and IBO problem-solving toolkit from \"高中生物奧賽講義（第五版）\"上／下冊 by 蘇宏鑫 (Su Hongxin). Covers 7 parts, 29 chapters, and chemistry appendix across cell biology, botany, zoology, microbiology, genetics, evolution, ecology, and biotechnology in Traditional Chinese (Taiwanese biological terminology)."
---

<!-- argument-hint: [topic, framework name, or chapter number] -->

# 高中生物奧賽講義（第五版）知識庫與生奧解題手冊
**編著**：蘇宏鑫（浙江大學出版社，第5版）｜**篇幅**：1,031 頁（上／下冊），7 篇 29 章 + 1 附錄｜**語系**：繁體中文（台灣譯名）

## 使用指引（How to Use）
- **無引數**：載入七大篇核心理論架構與總目錄。
- **依主題／章節**：詢問主題（如 `氧化磷酸化`、`光週期`、`動物門分類`、`乳糖操縱組`、`邏輯斯成長`）或指定章節（如 `ch04`、`ch11`、`app01`），載入對應 `chapters/*.md` 精讀。
- **考前速查**：配合 [cheatsheet.md](cheatsheet.md)（決策規則與常數）、[patterns.md](patterns.md)（七大解題範式）與 [glossary.md](glossary.md)（台灣譯名辭典）。

---

## 七大篇核心架構（Core Frameworks）

1. **分子與細胞生物學（Ch 01–05）**：以水氫鍵、胺基酸 $\text{pI}$、酵素雙倒數抑制線與內膜標誌酶為基礎；核心採用 **Mitchell 化學滲透最新計量**——1 對電子經 NADH 泵出 **10 $\text{H}^+$**（2.5 ATP）、經 $\text{FADH}_2$ 泵出 **6 $\text{H}^+$**（1.5 ATP），合成兼轉運 1 ATP 耗 4 $\text{H}^+$，故 1 mol 葡萄糖全氧化淨產 **30 ATP**（甘油-3-磷酸穿梭）或 **32 ATP**（蘋果酸-天冬胺酸穿梭）。CDK–Cyclin 驅動細胞週期，原致癌／抑癌基因共同調控癌變與凋亡。
2. **植物生物學（Ch 06–09）**：單子葉莖維管束散生、雙子葉莖環排具形成層；根部外始式木質部與內皮層卡氏帶阻斷質外體。生活史自蘚苔（配子體優勢）演進至種子植物（孢子體優勢、被子植物雙重受精）。木質部藉蒸散負張力牽引、韌皮部藉孟克壓力流動（$\Psi = \Psi_s + \Psi_p$）；$\text{Auxin}/\text{Cytokinin}$ 高比值生根、低比值長芽；光週期取決於連續暗期長短與最後一道紅光（660 nm → $P_{fr}$）／遠紅光（730 nm → $P_r$）照射。
3. **動物解剖、生理與行為（Ch 10–13）**：動物界十大門依胚層、對稱、體腔（無／假／真／血腔）與原口／後口路徑分化；脊椎動物隨登陸演進單循環→不完全雙循環→完全雙循環與羊膜卵。哺乳類藉波耳效應釋氧、亨氏套逆流倍增濃縮尿液、MHC-I／II 區分內外源抗原呈現。行為遵循先天固定行為模式（FAP）＋後天印痕／制約學習，利他行為受親緣選擇漢彌爾頓法則（$rB > C$）驅動。
4. **微生物學（Ch 14–16）**：涵蓋類病毒、擬病毒、普利昂蛋白等亞病毒與革蘭氏陽／陰性菌壁結構（肽聚醣／LPS）；依能源與碳源劃分四大營養型，細菌對數生長遵守 $N_t = N_0 \cdot 2^n$（代時 $G=t/n$）。
5. **遺傳與演化（Ch 17–21）**：原核操縱組區分反式因子（$lacI$）與順式元件（$lacO/P$），真核採多層次調控與選擇性剪接。三點測交藉最低頻雙交換定位中間基因並計併發係數 $C$ 與干擾值 $I=1-C$；區辨性聯遺傳、母性效應與細胞質遺傳。結合米勒模擬、RNA 世界假說、哈溫平衡、遺傳漂變與中性演化理論詮釋種化與演化速率。
6. **生態學（Ch 22–26）**：李比希最低量律與謝爾福德耐受性定律界定分布，外溫動物發育遵循有效積溫 $K = N(T-C)$。族群邏輯斯成長 $\frac{dN}{dt} = rN(1-\frac{N}{K})$ 於 $N=K/2$ 達最大速率；辛普森指數 $D = 1 - \sum P_i^2$ 量測群集多樣性；生態系遵循林德曼 10% 能量傳遞效率與碳氮磷循環。
7. **生物技術與化學附錄（Ch 27–29, App 01）**：闡述發酵菌種代謝調控（溶氧、pH、生物素對麩胺酸發酵影響）與酵素固定化；附錄系統整理吉布斯自由能 $\Delta G = \Delta H - T\Delta S$ 與緩衝溶液平衡。

---

## 章節總目錄（Chapter Index）

| # | 章節與台灣譯名標題 | 篇別 | 核心主題 |
|---|---|---|---|
| 01 | [生命的分子基礎](chapters/ch01-molecular-basis-of-life.md) | 篇一 | 水無機鹽、醣脂質、蛋白質 pI、核酸、酵素動力學 |
| 02 | [細胞生物學的發展簡史](chapters/ch02-history-of-cell-biology.md) | 篇一 | 細胞學說、電鏡與現代分子細胞生物學演進 |
| 03 | [細胞的結構與功能](chapters/ch03-cell-structure-and-function.md) | 篇一 | 膜系、內膜系統、半自主胞器、骨架、細胞核、標誌酶 |
| 04 | [細胞代謝](chapters/ch04-cellular-metabolism.md) | 篇一 | 跨膜運輸、水勢、30/32 ATP 呼吸、C3/C4/CAM、尿素循環 |
| 05 | [細胞的生命歷程](chapters/ch05-cell-life-cycle.md) | 篇一 | CDK–Cyclin、有絲／減數分裂、幹細胞、凋亡與癌變 |
| 06 | [生物系統學綜述](chapters/ch06-biological-systematics.md) | 篇二 | 生物多樣性、雙名法、支序系統樹與分界 |
| 07 | [種子植物形態與解剖結構](chapters/ch07-seed-plant-morphology-anatomy.md) | 篇二 | 植物組織、根莖葉初／次生構造、卡氏帶、花果 |
| 08 | [植物界的基本類群與分類](chapters/ch08-plant-kingdom-classification.md) | 篇二 | 藻類、地衣、蘚苔、蕨類、裸子與被子植物分類 |
| 09 | [植物的生命活動](chapters/ch09-plant-life-activities.md) | 篇二 | 蒸散與壓力流動、雙重受精、六大激素、光週期、春化 |
| 10 | [人及哺乳動物的形態與解剖結構](chapters/ch10-human-mammal-anatomy.md) | 篇三 | 基本組織與皮膚、運動、循環、消化、呼吸、泌尿、神經感官 |
| 11 | [動物界的基本類群與分類](chapters/ch11-animal-kingdom-classification.md) | 篇三 | 原生、多孔、刺絲胞、扁形、線蟲、環節、軟體、節肢、棘皮、脊索各綱 |
| 12 | [動物體的生命活動](chapters/ch12-animal-physiology.md) | 篇三 | 滑動絲、波耳效應、逆流倍增、動作電位、胚胎發育與免疫 |
| 13 | [動物行為學](chapters/ch13-animal-behavior.md) | 篇三 | FAP 與學習行為、通訊、節律、社群與漢彌爾頓法則 |
| 14 | [微生物的基本類群](chapters/ch14-microbial-groups.md) | 篇四 | 亞病毒（普利昂／類病毒）、革蘭氏菌壁、古菌、真菌 |
| 15 | [微生物的營養與代謝](chapters/ch15-microbial-nutrition-metabolism.md) | 篇四 | 四大營養類型、不產氧光合、初／次級代謝與培養基 |
| 16 | [微生物的生長及其調控](chapters/ch16-microbial-growth-control.md) | 篇四 | 生長曲線、代時計算、滅菌消毒與抗生素靶點 |
| 17 | [遺傳物質的功能單位](chapters/ch17-functional-unit-of-heredity.md) | 篇五 | 順反子、乳糖／色胺酸操縱組、表觀調控、突變與 HGP |
| 18 | [遺傳物質的傳遞規律](chapters/ch18-laws-of-inheritance.md) | 篇五 | 三點測交、性聯遺傳、母性效應、數量性狀、細菌接合 |
| 19 | [遺傳物質的改變](chapters/ch19-changes-in-genetic-material.md) | 篇五 | 染色體缺失重複倒位易位、整倍／非整倍體 |
| 20 | [生命的起源](chapters/ch20-origin-of-life.md) | 篇五 | 化學演化、米勒實驗、RNA 世界、三域系統與內共生 |
| 21 | [生物的演化](chapters/ch21-biological-evolution.md) | 篇五 | 地質年代、演化方向、種化與隔離、哈溫平衡與中性演化 |
| 22 | [生態學概述](chapters/ch22-ecology-overview.md) | 篇六 | 生態學組織層級與研究範疇 |
| 23 | [個體生態學](chapters/ch23-autecology-organismal-ecology.md) | 篇六 | 最低量／耐受性定律、有效積溫 $K=N(T-C)$、種間關係 |
| 24 | [族群生態學](chapters/ch24-population-ecology.md) | 篇六 | 生命表 $R_0$、指數與邏輯斯成長、$r/K$-選擇對策 |
| 25 | [群集生態學](chapters/ch25-community-ecology.md) | 篇六 | 辛普森指數、生態棲位與競爭排斥、島嶼地理、消長 |
| 26 | [生態系生態學](chapters/ch26-ecosystem-ecology.md) | 篇六 | 食物網、林德曼 10% 效率、元素循環、生物群系與優養化 |
| 27 | [生物技術概述](chapters/ch27-biotechnology-overview.md) | 篇七 | 現代生物技術五大工程體系總覽 |
| 28 | [微生物發酵工程簡介](chapters/ch28-microbial-fermentation-engineering.md) | 篇七 | 發酵調控、溶氧 pH 與麩胺酸發酵流程 |
| 29 | [酵素工程簡介](chapters/ch29-enzyme-engineering.md) | 篇七 | 酵素分離純化與固定化技術 |
| App01 | [生物學中的基礎化學](chapters/app01-basic-chemistry-for-biology.md) | 附錄 | 化學鍵結、自由能 $\Delta G$、酸鹼 $\text{pH}$ 與緩衝對 |

---

## 專題快速檢索（Topic Index）
- **pI 與酵素抑制動力學** → [ch01](chapters/ch01-molecular-basis-of-life.md) ｜ **胞器標誌酶與拓撲** → [ch03](chapters/ch03-cell-structure-and-function.md)
- **30/32 ATP、水勢、C3/C4/CAM** → [ch04](chapters/ch04-cellular-metabolism.md) ｜ **細胞週期與凋亡癌變** → [ch05](chapters/ch05-cell-life-cycle.md)
- **單雙子葉解剖與卡氏帶** → [ch07](chapters/ch07-seed-plant-morphology-anatomy.md) ｜ **植物生活史分類** → [ch08](chapters/ch08-plant-kingdom-classification.md)
- **植物六大激素與光週期** → [ch09](chapters/ch09-plant-life-activities.md) ｜ **動物十大門綱演化** → [ch11](chapters/ch11-animal-kingdom-classification.md)
- **哺乳類解剖與器官機能** → [ch10](chapters/ch10-human-mammal-anatomy.md), [ch12](chapters/ch12-animal-physiology.md) ｜ **漢彌爾頓法則** → [ch13](chapters/ch13-animal-behavior.md)
- **亞病毒與細菌代時計算** → [ch14](chapters/ch14-microbial-groups.md), [ch16](chapters/ch16-microbial-growth-control.md) ｜ **操縱組與表觀調控** → [ch17](chapters/ch17-functional-unit-of-heredity.md)
- **三點測交與性聯／母性效應** → [ch18](chapters/ch18-laws-of-inheritance.md) ｜ **倒位易位與哈溫平衡** → [ch19](chapters/ch19-changes-in-genetic-material.md), [ch21](chapters/ch21-biological-evolution.md)
- **積溫、邏輯斯與 10% 定律** → [ch23](chapters/ch23-autecology-organismal-ecology.md)–[ch26](chapters/ch26-ecosystem-ecology.md) ｜ **$\Delta G$ 與緩衝液** → [app01](chapters/app01-basic-chemistry-for-biology.md)

---

## 輔助檔案與範疇限制（Supporting Files & Scope）
- [glossary.md](glossary.md)（台灣譯名辭典）｜[patterns.md](patterns.md)（競賽推導範式）｜[cheatsheet.md](cheatsheet.md)（決策準則與常數表）。
- **範疇說明**：本 Skill 源自蘇宏鑫《高中生物奧賽講義（第五版）》上／下冊雙頁掃描 PDF 經本地 RapidOCR 擷取合成；原書約千餘幅插圖已依圖說與內文重構為文字與比較表，未保留原始影像，全數術語均已依台灣標準譯名校訂。可搭配 [campbell-biology](../campbell-biology/SKILL.md)、[sherwood-human-physiology](../sherwood-human-physiology/SKILL.md) 與 [taiz-plant-physiology](../taiz-plant-physiology/SKILL.md) 交互參考。
