# 🎄 Stille Nacht · Schloss Neuschwanstein (1:500)

> **Silent Night, Holy Night — A 1:500 Interactive WebGL Architectural Diorama in the Bavarian Alps.**  
> **平安夜特別典藏 · 巴伐利亞阿爾卑斯 1:500 新天鵝堡互動微縮展台**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Open%20Diorama-c99b49?style=for-the-badge&logo=three.js&logoColor=white)](https://rfc9999.github.io/Stille-Nacht-/)
[![Built with Three.js](https://img.shields.io/badge/Three.js-WebGL-0b1322?style=for-the-badge)](https://threejs.org/)
[![Edition](https://img.shields.io/badge/1sec.Lab-Archive%20No.%2001-1e354d?style=for-the-badge)](#)

<img width="3840" height="2160" alt="preview" src="https://github.com/user-attachments/assets/c9658046-092e-4045-a98d-b883cfc540cb" />

---

## ✨ About This Edition · 平安夜特別企劃

1818 年的平安夜，〈平安夜（*Stille Nacht*）〉在阿爾卑斯山麓的奧地利小鎮誕生；半個世紀後，巴伐利亞國王路德維希二世在同樣群峰環抱的懸崖上築起了新天鵝堡（*Schloss Neuschwanstein*）。

這個專案是一座純以 **Three.js / WebGL 程序化建模** 打造的 1:500 微縮建築展台——在紅磚門樓前的半圓前庭立起一棵點亮金星的聖誕樹，搭配薄雪覆頂的針葉林海、地質層理切面與暮色星辰，將阿爾卑斯冬夜的寧靜收進瀏覽器裡。

---

## 🏰 Highlights · 展台亮點

* **🎄 Stille Nacht 平安夜前庭**：東側半圓堡壘前庭佇立節慶聖誕樹與金星，與紅磚階梯山牆、暮色晚霞與繁星夜空交織出冬夜氛圍。
* **📐 1:500 實景考據建築**：完整刻畫紅磚門樓（*Torbau*）、三連盲拱方形塔（*Viereckturm*）、騎士樓（*Ritterhaus*）、女官樓南崖減壓拱（*Kemenate*）、主宮殿（*Palas*）、南北雙塔與波拉特峽谷上的瑪麗安橋（*Marienbrücke*）。
* **⏳ 4D 歷史版本切換與剖面**：一鍵切換「**1886 現實停工版**」與「**原設計竣工版**（升起未建成的 90 公尺主堡與哥德式禮拜堂）」，並可開啟主宮殿縱剖面一窺王座廳與歌手廳。
* **🌗 一日與一年無縫縮時**：內建 24 小時日照／天色／窗燈／星月循環，以及春、夏、秋、冬四季林海與屋頂漸進積雪。
* **⛰️ 博物館級展台切面**：胡桃木雙層底座搭配多層沉積岩地質剖面、波拉特峽谷瀑布流雲與 Instanced 三色針葉林海。

---

## 🧭 Controls & Shortcuts · 操作與快捷鍵

| 操作 / 按鍵 | 功能說明 |
| :--- | :--- |
| **滑鼠左鍵拖曳 / 單指滑動** | 360° 環繞檢視城堡與峽谷 |
| **滾輪 / 雙指縮放 / `+` `-`** | 拉近特寫建築細節或拉遠俯瞰全展台 |
| **右鍵拖曳** | 平移觀察視角 |
| `H` | 隱藏 / 顯示所有 UI 介面（純淨觀賞模式） |
| `F` | 切換全螢幕模式 |
| `P` | 匯出當前視角高畫質 PNG 截圖 |
| `O` / `Space` | 開啟 / 暫停 360° 自動旋轉展示 |
| `R` | 重置回全景視角 |

---

## 🛠️ Tech Stack · 技術規格

* **Engine**: Three.js (`r160`, ES Modules) — 100% 程序化幾何與 Canvas PBR 貼圖，零外部 3D 模型檔依賴
* **Atmosphere**: 自訂 GLSL 阿爾卑斯大氣散射天空球、動態流雲、星空明月與山嵐雲帶
* **Performance**: `InstancedMesh` 批次繪製高密度阿爾卑斯針葉林海，維持極低 Draw Call

---

<p align="center">
  <em>Frohe Weihnachten &amp; Stille Nacht 🎄✨</em><br/>
  <strong>1sec.Lab · Architectural Archive No. 01</strong>
</p>
