# CSS Grid 完整教學：從入門到實戰（圖文並茂版）

**CSS Grid Layout（網格佈局）** 是 CSS 中最強大的**二維排版系統**。只要透過簡單的容器與項目設定，就能同時精準控制「列（Row）」與「欄（Column）」的尺寸、位置與對齊，輕鬆打造響應式網頁版型。

---

## 目錄

1. [為什麼需要 CSS Grid？（Flexbox vs Grid）](#1-為什麼需要-css-gridflexbox-vs-grid)
2. [Grid 核心名詞與結構圖解](#2-grid-核心名詞與結構圖解)
3. [入門實作：建立你的第一個網格](#3-入門實作建立你的第一個網格)
4. [進階定位：跨欄、跨列與語意化區域排版](#4-進階定位跨欄跨列與語意化區域排版)
5. [對齊全攻略：`justify`、`align` 與 `place`](#5-對齊全攻略justifyalign-與-place)
6. [響應式與高階技巧：`minmax`、`auto-fit` 與 `dense`](#6-響應式與高階技巧minmaxauto-fit-與-dense)
7. [實戰綜合案例（完整 HTML + CSS）](#7-實戰綜合案例完整-html--css)
8. [常見地雷與隨堂練習](#8-常見地雷與隨堂練習)

---

## 1. 為什麼需要 CSS Grid？（Flexbox vs Grid）

在 CSS Grid 出現之前，我們常使用 Flexbox 來排版，但兩者的設計目標其實不同：

| 比較項目 | Flexbox（彈性盒） | CSS Grid（網格佈局） |
| :--- | :--- | :--- |
| **維度** | **一維**（一次處理「一列」或「一欄」） | **二維**（同時處理「多列」與「多欄」） |
| **設計思維** | 由內容決定大小（Content-first） | 由版面結構決定格子（Layout-first） |
| **適用場景** | 導覽列、按鈕群組、單排卡片清單 | 整體網頁骨架、儀表板、Bento Grid、相簿牆 |
| **能否共用** | 適合做內部元件對齊與單軸排列 | 適合做整體大框架，兩者可完美混用 |

### 排版選擇決策圖

```mermaid
flowchart LR
    Start["開始設計網頁排版"] --> Q1{"只需沿著單一方向排列？"}
    Q1 -- "是 (一維：選單、清單)" --> Flex["使用 Flexbox (display: flex)"]
    Q1 -- "否 (二維：多欄多列)" --> Grid["使用 CSS Grid (display: grid)"]
    Grid --> Combine["進階建議：大框架用 Grid，內部元件用 Flexbox"]
```

---

## 2. Grid 核心名詞與結構圖解

開始寫程式前，先看懂 Grid 的 6 個核心概念。想像你在畫一張表格：

```text
          欄線 1        欄線 2        欄線 3        欄線 4   (Grid Lines - Column)
          (-4)          (-3)          (-2)          (-1)
列線 1 ── ┌─────────────┬─────────────┬─────────────┐
(-3)      │  Cell (1,1) │             │             │
          │             │  Grid Area (跨兩欄)       │ ◄── Grid Track (第 1 列軌道)
列線 2 ── ├─────────────┼─────────────┴─────────────┤
(-2)      │             │   ▲ Gap (間距)            │
          │  Cell (2,1) │  Cell (2,2) │  Cell (2,3) │ ◄── Grid Track (第 2 列軌道)
列線 3 ── └─────────────┴─────────────┴─────────────┘
(-1)
          ▲             ▲             ▲
       第1欄軌道     第2欄軌道     第3欄軌道 (Grid Tracks - Column)
```

| 名詞 | 中文說明 | 關鍵重點 |
| :--- | :--- | :--- |
| **Grid Container** | 網格容器 | 設定 `display: grid;` 的父元素。 |
| **Grid Item** | 網格項目 | 容器的**直接子元素**（孫元素不受 Grid 直接控制，除非使用 `subgrid`）。 |
| **Grid Line** | 網格線 | 切割欄與列的線條，從 **1** 開始編號；也可以用負數（從最後一條線 `-1` 往回數）。 |
| **Grid Track** | 網格軌道 | 兩條相鄰網格線之間的空間，也就是「一整列（Row）」或「一整欄（Column）」。 |
| **Grid Cell** | 網格儲存格 | 最小的單一格子（1 列 × 1 欄的交集）。 |
| **Grid Area** | 網格區域 | 由多條線圍成的矩形空間，可包含 1 個或多個儲存格。 |
| **Gap** | 軌道間距 | 格子與格子之間的縫隙（`row-gap` / `column-gap` / `gap`）。 |

---

## 3. 入門實作：建立你的第一個網格

### 3.1 定義欄與列：`grid-template-columns` / `grid-template-rows`

只要在父容器加上 `display: grid;`，並指定每一欄與每一列的尺寸，就完成了基本網格。

```css
.container {
  display: grid;
  grid-template-columns: 200px 200px 200px; /* 3 欄，每欄寬 200px */
  grid-template-rows: 100px 150px;          /* 第 1 列高 100px，第 2 列高 150px */
  gap: 16px;                                /* 欄與列之間都留 16px 間距 */
}
```

### 3.2 彈性比例單位 `fr`（Fraction）與 `repeat()`

實務上很少全部寫死 `px`。CSS Grid 提供了超好用的 **`fr`（剩餘空間等分單位）**，能自動扣除 `gap` 與固定寬度後，按比例分配剩餘空間。

```css
.container {
  display: grid;
  /* 左欄固定 200px，中間佔 2 份剩餘空間，右欄佔 1 份剩餘空間 */
  grid-template-columns: 200px 2fr 1fr;
  gap: 12px;
}
```

**視覺比例示意：**

```text
|<-------------- 容器總寬度 -------------->|
┌──────────┐   ┌──────────────────┐   ┌─────────┐
│  200px   │gap│       2fr        │gap│   1fr   │
└──────────┘   └──────────────────┘   └─────────┘
```

當有多個重複尺寸的軌道時，用 **`repeat(次數, 尺寸)`** 可以大幅精簡寫法：

```css
/* 等同於: 1fr 1fr 1fr 1fr */
grid-template-columns: repeat(4, 1fr);

/* 也可以混合使用：左側 240px，右側 3 個等寬欄 */
grid-template-columns: 240px repeat(3, 1fr);
```

### 3.3 常用 `gap` 寫法

```css
gap: 20px;        /* 上下列間距 20px、左右欄間距 20px */
gap: 16px 24px;   /* 列間距 (row-gap) 16px、欄間距 (column-gap) 24px */
```

> [!TIP]
> `gap` **只會產生在格子與格子之間**，不會加在容器的最外圍邊緣，因此計算寬度時完全不用擔心最右側多出 margin 導致換行破版！

---

## 4. 進階定位：跨欄、跨列與語意化區域排版

### 4.1 用網格線編號控制項目大小（`grid-column` / `grid-row`）

假設我們有一個 3 欄網格（欄線為 1、2、3、4），想讓項目 A 佔滿整排，項目 B 跨兩列：

```text
線 1          線 2          線 3          線 4
  ┌──────────────────────────────────────────┐ 線 1
  │               項目 A (1 / -1)            │
  ├─────────────┬────────────────────────────┤ 線 2
  │             │          項目 C            │
  │  項目 B     ├─────────────┬──────────────┤ 線 3
  │ (row: 2/4)  │   項目 D    │    項目 E    │
  └─────────────┴─────────────┴──────────────┘ 線 4
```

對應的 CSS 寫法：

```css
.item-a {
  /* 從第 1 條欄線跨越到最後一條欄線 (-1) */
  grid-column: 1 / -1;
}

.item-b {
  /* 從第 2 條列線跨到第 4 條列線（也可以寫成 span 2） */
  grid-row: 2 / 4;
}

.item-c {
  /* 從第 2 條欄線開始，往右跨越 2 欄 */
  grid-column: 2 / span 2;
}
```

> [!IMPORTANT]
> **`1 / -1` 是超實用的技巧：** 不管你的網格總共有幾欄，`grid-column: 1 / -1;` 永遠代表「從最左邊一路橫跨到最右邊」（前提是該網格為顯式網格 `grid-template-columns`）。

---

### 4.2 視覺化畫出頁面骨架：`grid-template-areas`

如果覺得數線號太容易眼花，Grid 允許你直接用「文字矩陣」把版型畫出來！這是最具可讀性的排版方式。

**目標版型示意圖：**

```text
┌────────────────────────────────────┐
│               header               │
├──────────┬────────────────┬────────┤
│          │                │        │
│   nav    │      main      │ aside  │
│          │                │        │
├──────────┴────────────────┴────────┤
│               footer               │
└────────────────────────────────────┘
```

**CSS 實作：**

```css
.page-layout {
  display: grid;
  min-height: 100vh;
  gap: 12px;
  grid-template-columns: 200px 1fr 180px;
  grid-template-rows: 64px 1fr 56px;
  grid-template-areas:
    "header  header  header"
    "nav     main    aside"
    "footer  footer  footer";
}

/* 將子元素對應到命名的區域（注意：名稱不加引號） */
.header { grid-area: header; }
.nav    { grid-area: nav; }
.main   { grid-area: main; }
.aside  { grid-area: aside; }
.footer { grid-area: footer; }
```

> [!WARNING]
> **區域命名規則：**
> 1. 每個相同名稱的區域必須連成一個**完整的矩形**（不能畫成 L 形或分開兩塊）。
> 2. 若某格想留白不放任何內容，請用點號 **`.`** 表示（例如 `"header header ."`）。

---

## 5. 對齊全攻略：`justify`、`align` 與 `place`

Grid 的對齊屬性非常規律，只要記住「**方向**」和「**對象**」兩個維度就不會搞混：

### 記憶口訣矩陣

| 對象 \ 方向 | 水平方向（Row 軸） | 垂直方向（Column 軸） | 合併簡寫（垂直 + 水平） |
| :--- | :--- | :--- | :--- |
| **格子內的項目**（容器設定） | `justify-items` | `align-items` | `place-items` |
| **整個網格軌道**（容器設定） | `justify-content` | `align-content` | `place-content` |
| **單一項目覆寫**（項目設定） | `justify-self` | `align-self` | `place-self` |

### 5.1 `*-items` vs `*-content` 的視覺差異

```text
1. place-items: center; （每個項目在「自己的格子內」置中）
┌─────────────┬─────────────┐
│    ┌───┐    │    ┌───┐    │
│    │ 1 │    │    │ 2 │    │
│    └───┘    │    └───┘    │
└─────────────┴─────────────┘

2. place-content: center; （「整組格子」在剩餘容器空間內置中）
┌───────────────────────────┐
│                           │
│       ┌────┬────┐         │
│       │ 1  │ 2  │         │
│       └────┴────┘         │
│                           │
└───────────────────────────┘
```

### 5.2 最強大的置中寫法

想讓子元素在容器內水平垂直雙向置中，只需要 **2 行 CSS**：

```css
.center-box {
  display: grid;
  place-items: center; /* 等同 align-items: center; justify-items: center; */
}
```

---

## 6. 響應式與高階技巧：`minmax`、`auto-fit` 與 `dense`

### 6.1 不用 Media Query 的響應式卡片牆

搭配 `repeat()`、`auto-fit` 與 `minmax()`，只需要一行就能做出自動依螢幕寬度斷行的響應式網格：

```css
.card-grid {
  display: grid;
  gap: 16px;
  /* 每張卡片最小 240px，空間足夠時平均放大 (1fr)，放不下就自動換行 */
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
}
```

#### `auto-fit` vs `auto-fill` 關鍵差異圖解

當容器寬度很大（例如 `1000px`），但項目只有 **2 個**（每個最小 `200px`）時：

```text
使用 auto-fill：會保留空白軌道佔位，項目不會撐滿整行
┌────────┬────────┬────────┬────────┐
│ Item 1 │ Item 2 │ (空軌) │ (空軌) │
└────────┴────────┴────────┴────────┘

使用 auto-fit：會把空白軌道收合為 0，讓現有項目平均撐滿整行
┌─────────────────┬─────────────────┐
│     Item 1      │     Item 2      │
└─────────────────┴─────────────────┘
```

> [!IMPORTANT]
> **防溢位進階寫法：** 如果螢幕寬度小於 `240px`（雖然少見，或是在極窄的側欄中），`minmax(240px, 1fr)` 會造成水平捲軸溢出。改寫成 **`minmax(min(240px, 100%), 1fr)`** 就能徹底避免手機破版！

---

### 6.2 隱式網格與自動補洞：`grid-auto-rows` 與 `dense`

當項目數量超過 `grid-template-rows` 定義的列數時，多出來的列稱為**隱式網格（Implicit Grid）**，可用 `grid-auto-rows` 統一設定高度：

```css
.gallery {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-auto-rows: 120px;   /* 自動產生的每一列高度都為 120px */
  grid-auto-flow: dense;   /* 開啟緊密排列，自動填補前方空洞 */
  gap: 10px;
}
```

**`grid-auto-flow: row`（預設） vs `dense` 效果示意：**

```text
預設 (row)：項目 3 跨兩欄，第一排只剩 1 欄放不下，會跳到第二排並留下空洞
┌───────┬───────┬───────┐
│   1   │   2   │ (空)  │  ◄── 因為項目 3 寬度為 2 欄，擠不進剩下的 1 欄
├───────┴───────┼───────┤
│    項目 3     │   4   │
└───────────────┴───────┘

加上 dense：後面的小項目 4 會自動「往前補洞」
┌───────┬───────┬───────┐
│   1   │   2   │   4   │  ◄── 項目 4 自動補位（注意：僅視覺順序改變）
├───────┴───────┼───────┤
│    項目 3     │  ...  │
└───────────────┴───────┘
```

---

### 6.3 現代進階特性：`subgrid`

過去巢狀子元素無法對齊外層 Grid 的軌道；現在主流瀏覽器皆已支援 `subgrid`，讓卡片內部的標題、內文、按鈕能跨卡片彼此對齊：

```css
.card-list {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

.card {
  display: grid;
  grid-row: span 3;              /* 每張卡片跨 3 列（標題、內容、按鈕） */
  grid-template-rows: subgrid;   /* 直接繼承父層的列軌道高度 */
}
```

---

## 7. 實戰綜合案例（完整 HTML + CSS）

### 案例 A：經典 RWD 響應式網頁骨架（手機單欄 ➔ 桌機三欄）

結合 `grid-template-areas` 與 Media Query，讓手機版自動堆疊，桌機版展開側欄：

```html
<div class="layout">
  <header class="header">Header 導覽列</header>
  <nav class="nav">左側選單</nav>
  <main class="main">主要內容區</main>
  <aside class="aside">右側資訊</aside>
  <footer class="footer">Footer 頁尾</footer>
</div>
```

```css
.layout {
  display: grid;
  min-height: 100vh;
  gap: 12px;
  /* 預設（手機版）：單欄由上往下排 */
  grid-template-columns: 1fr;
  grid-template-rows: auto auto 1fr auto auto;
  grid-template-areas:
    "header"
    "nav"
    "main"
    "aside"
    "footer";
}

/* 平板／桌機版（>= 768px）：切換為三欄聖杯佈局 */
@media (min-width: 768px) {
  .layout {
    grid-template-columns: 200px 1fr 220px;
    grid-template-rows: 64px 1fr 56px;
    grid-template-areas:
      "header  header  header"
      "nav     main    aside"
      "footer  footer  footer";
  }
}

.header { grid-area: header; background: #1e293b; color: #fff; padding: 16px; }
.nav    { grid-area: nav;    background: #e2e8f0; padding: 16px; }
.main   { grid-area: main;   background: #f8fafc; padding: 16px; }
.aside  { grid-area: aside;  background: #e2e8f0; padding: 16px; }
.footer { grid-area: footer; background: #334155; color: #fff; padding: 16px; }
```

---

### 案例 B：現代 Bento Grid（便當盒儀表板排版）

```text
┌───────────────────┬─────────┬─────────┐
│                   │  Card 2 │  Card 3 │
│   Card 1 (2×2)    ├─────────┴─────────┤
│                   │    Card 4 (2×1)   │
└───────────────────┴───────────────────┘
```

```html
<section class="bento">
  <article class="card featured">Card 1：主視覺數據</article>
  <article class="card">Card 2：今日訪客</article>
  <article class="card">Card 3：轉換率</article>
  <article class="card wide">Card 4：近期趨勢圖</article>
</section>
```

```css
.bento {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  grid-auto-rows: 140px;
  gap: 16px;
  max-width: 960px;
  margin: 0 auto;
}

.card {
  background: #f1f5f9;
  border-radius: 12px;
  padding: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 600;
}

/* 2×2 大卡片 */
.featured {
  grid-column: span 2;
  grid-row: span 2;
  background: #dbeafe;
}

/* 2×1 橫向寬卡片 */
.wide {
  grid-column: span 2;
  background: #dcfce7;
}

/* 手機版自動降為 1 欄 */
@media (max-width: 640px) {
  .bento {
    grid-template-columns: 1fr;
    grid-auto-rows: auto;
  }
  .featured,
  .wide {
    grid-column: span 1;
    grid-row: span 1;
  }
}
```

---

## 8. 常見地雷與隨堂練習

### 常見地雷整理

1. **對孫元素設定 `grid-column` 無效**：Grid 只對容器的**第一層直接子元素**生效。
2. **長文字或圖片把 `1fr` 軌道撐爆**：`1fr` 預設最小寬度是 `auto`（內容最小寬）。若裡面有很長的程式碼區塊或 `<pre>`，請將軌道改寫為 **`minmax(0, 1fr)`** 讓它能正常縮放與換行。
3. **`grid-template-areas` 寫錯格數**：每一列引號內的欄位數量必須完全一致，否則整條屬性會失效。

---

### 隨堂練習

#### 題目 1：寫出一段 CSS，建立「4 欄等寬、間距 16px、且第 1 個項目橫跨整排」的網格。

<details>
<summary>點擊查看參考解答</summary>

```css
.grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 16px;
}

.grid > :first-child {
  grid-column: 1 / -1; /* 或 span 4 */
}
```

</details>

#### 題目 2：以下哪個寫法能讓 `.card` 在不寫 Media Query 的情況下自動響應式換行，且當空間足夠時讓現有卡片撐滿整排（不留空白軌道）？
- A. `repeat(auto-fill, minmax(250px, 1fr))`
- B. `repeat(auto-fit, minmax(min(250px, 100%), 1fr))`
- C. `repeat(4, 250px)`

<details>
<summary>點擊查看解答與說明</summary>

**正確答案：B**
- `auto-fit` 會收合空軌道讓現有卡片平均撐滿整排。
- `min(250px, 100%)` 確保即使容器寬度小於 `250px`，卡片也不會超出螢幕造成水平捲軸。

</details>
