# iPhone Duo 規範

iPhone Duo 摺疊手機的畫面尺寸、摺痕、安全區域與元件規格。除了下表列出的例外，數值取自 Apple 官方 Figma 套件「iOS and iPadOS 27 (Community)」。完整出處見[參考來源](#參考來源)。

**單位**：pt。位置一律從畫面左上角算起。

**不是 Apple 官方數值的部分**

| 內容 | 性質 |
| --- | --- |
| [內距 padding-top](#內距自訂) | 自訂規則 |
| [分割鍵盤](#分割鍵盤推測) | 依公開報導推測 |
| [深色色值](#顏色) | 參考值，Figma 只提供淺色 |
| 半開直式的 Large 與 Small Sheet、Alert、Full Screen，以及半開的一般鍵盤 | Figma 沒有範例，沿用展開的同方向畫面 |

## 目錄

1. [三種狀態](#三種狀態)
2. [畫面尺寸](#畫面尺寸)
3. [邊距、安全區域、保留區](#邊距安全區域保留區)
4. [摺痕](#摺痕)
5. [狀態列](#狀態列)
6. [導覽元件](#導覽元件)
7. [Sheet](#sheet)
8. [Alert](#alert)
9. [Full Screen](#full-screen)
10. [鍵盤](#鍵盤)
11. [顏色](#顏色)
12. [參考來源](#參考來源)

## 三種狀態

| 狀態 | 使用的螢幕 | 摺痕 |
| --- | --- | --- |
| 闔上 | 外螢幕 | 無 |
| 展開 | 內螢幕 | 有，不需避讓 |
| 半開 | 內螢幕（Figma 稱 Folded） | 有，需避讓 40 |

## 畫面尺寸

| 畫面 | 尺寸（寬 × 高） | 畫面圓角 |
| --- | --- | --- |
| 闔上直式 | 466 × 678 | 右上、右下 20（左側為轉軸側，直角） |
| 闔上橫式 | 678 × 466 | 左下、右下 20（上側為轉軸側，直角） |
| 展開直式 | 669 × 951 | 四角 20 |
| 展開橫式 | 951 × 669 | 四角 20 |
| 半開直式 | 669 × 951 | 四角 20 |
| 半開橫式 | 951 × 669 | 四角 20 |

## 邊距、安全區域、保留區

- **版面邊距**（Layout Margin）：內容與畫面邊緣的距離。
- **安全區域**（Safe Area Inset）：從該側邊緣往內算，留給狀態列和導覽元件。
- **保留區**（Reserved Region）：留給相機，不放內容。依 [HIG](https://developer.apple.com/design/human-interface-guidelines/designing-for-iphone-duo)，外螢幕相機的保留區一直存在，內螢幕的只在相機啟用時出現。

| 畫面 | 版面邊距 | 安全區域 | 保留區 |
| --- | --- | --- | --- |
| 闔上直式 | 左 20 | 右 84 | 右上 84 × 169（相機） |
| 闔上橫式 | 左 20 | 右 84 | — |
| 展開直式 | 左 20 · 右 20 | 上 84 · 下 95 | 右上 134 × 84（相機） |
| 展開橫式 | 左 20 | 右 84 | 右上 84 × 119（相機） |
| 半開直式 | 左 20 · 右 20 | 上 84 · 下 95 | 右上 134 × 84（相機） |
| 半開橫式 | 左 20 | 上 84（867 寬）· 右 84 | 右上 84 × 119（相機） |

### 內距（自訂）

只用在標準畫面的橫式，從畫面最上方算起。直式、半開和 Sheet 不套用。

| 螢幕 | padding-top |
| --- | --- |
| 外螢幕（闔上橫式） | 32 |
| 內螢幕（展開橫式） | 24 |

## 摺痕

摺痕在內螢幕正中央。只有半開時要避開，避讓區以摺痕為中心，兩側各 20，共 40（Fold Avoidance Region）。

| 畫面 | 摺痕方向 | 中心位置 | 避讓區 |
| --- | --- | --- | --- |
| 展開直式 | 水平 | y 475.5 | 不保留 |
| 展開橫式 | 垂直 | x 475.5 | 不保留 |
| 半開直式 | 水平 | y 475.5 | 455.5–495.5（40） |
| 半開橫式 | 垂直 | x 475.5 | 455.5–495.5（40） |

## 狀態列

| 畫面 | 排列 | 位置 |
| --- | --- | --- |
| 闔上直式 | 直排 | 側欄頂端 |
| 闔上橫式 | 隱藏 | 不顯示 |
| 展開直式 | 橫排 | 頂部工具列右側 |
| 展開橫式 | 直排 | 側欄頂端 |
| 半開直式 | 橫排 | 頂部工具列右側 |
| 半開橫式 | 直排 | 側欄頂端 |

| 項目 | 規格 |
| --- | --- |
| 時間字型 | SF Pro Rounded Bold 16，行高 19 |
| 圖示（訊號、電量、Wi‑Fi） | 46 × 46 |

## 導覽元件

除了展開直式和半開直式，導覽元件主要放在畫面右側的直排側欄。

| 畫面 | 導覽元件 |
| --- | --- |
| 闔上直式 | 側欄：按鈕群組（3 個按鈕）<br>Tab Bar：直排 4 個 Tab<br>搜尋：側欄底部 |
| 闔上橫式 | 側欄：更多（…）<br>Tab Bar：直排 4 個 Tab<br>搜尋：側欄底部 |
| 展開直式 | 頂部工具列：按鈕群組（3 個按鈕）<br>底部 Tab Bar：409 寬 · 4 個 Tab<br>搜尋：Tab Bar 右側 |
| 展開橫式 | 側欄：按鈕群組（3 個按鈕）<br>Tab Bar：直排 4 個 Tab<br>搜尋：側欄底部 |
| 半開直式 | 頂部工具列：按鈕群組（3 個按鈕）<br>底部 Tab Bar：409 寬 · 4 個 Tab<br>搜尋：Tab Bar 右側 |
| 半開橫式 | 頂部工具列：標題「Title」<br>側欄：返回 |

| 元件 | 規格 |
| --- | --- |
| 按鈕 | 48 × 48 |
| 符號 | 36 × 36 |
| 按鈕群組內的符號間距 | 18 |
| 側欄寬 | 84（內距 左 12 · 右 24） |
| 頂部工具列高 | 84（內距 上 24 · 右 24 · 下 12 · 左 20） |
| 工具列標題 | SF Pro Semibold 17，行高 22 |
| 底部 Tab Bar（直式內螢幕） | 寬 409（含內距 上 16 · 左右 25 · 下 25） |

## Sheet

依 [HIG](https://developer.apple.com/design/human-interface-guidelines/sheets)，Sheet 是元件，高度（detent）是它的屬性。系統提供的高度只有 Large 和 Medium，Small 是自訂高度。

### 共通規格

| 項目 | 規格 |
| --- | --- |
| 拉桿 | 60 × 4，距 Sheet 上緣 10 |
| 工具列高 | 76（含拉桿） |
| 工具列高（闔上橫式的 Large、Medium） | 84（標準工具列，沒有拉桿） |
| 側欄寬 | 76（內距 左 12 · 右 16）。闔上橫式在 Figma 的另一處範例是 84，這裡採版面規範的 76 |
| 背景遮罩 | 黑 20% |

背景依高度而不同：

- **Large**：不透明，沒有陰影。
- **Medium、Small**：Liquid Glass，白 70% 加灰 `#bfbfbf` 10%，陰影 0 8 48（黑 25%）。
- **例外**：闔上橫式的 Medium 與 Large 完全相同，也是不透明。

### Large

| 畫面 | 尺寸 | 位置 | 距畫面下緣 | 圓角 | 按鈕 |
| --- | --- | --- | --- | --- | --- |
| 闔上直式 | 450 × 670 | x 8 · y 8 | 0 | 左上 40 · 右上 48 · 右下 20 · 左下 0 | 右側欄：狀態列、關閉、分享 |
| 闔上橫式 | 662 × 458 | x 8 · y 8 | 0 | 左上、右上 40 · 左下、右下 20 | 右側欄：關閉、分享 |
| 展開直式 | 653 × 869 | x 8 · y 82 | 0 | 四角 20 | 左：關閉 · 右：分享 |
| 展開橫式 | 653 × 587 | x 149 · y 82 | 0 | 四角 20 | 左：關閉 · 右：分享 |
| 半開直式 | 653 × 869 | x 8 · y 82 | 0 | 四角 20 | 左：關閉 · 右：分享 |
| 半開橫式 | 468 × 587 | x 8 · y 82 | 0 | 四角 20 | 左：關閉 · 右：分享 |

### Medium

| 畫面 | 尺寸 | 位置 | 距畫面下緣 | 圓角 | 按鈕 |
| --- | --- | --- | --- | --- | --- |
| 闔上直式 | 450 × 356 | x 8 · y 314 | 8 | 左上、右上 40 · 右下 48 · 左下 8 | 右側欄：關閉、分享 |
| 闔上橫式 | 662 × 458 | x 8 · y 8 | 0 | 左上、右上 40 · 左下、右下 20 | 右側欄：關閉、分享 |
| 展開直式 | 653 × 356 | x 8 · y 587 | 8 | 四角 40 | 左：關閉 · 右側欄：分享 |
| 展開橫式 | 653 × 356 | x 149 · y 305 | 8 | 四角 40 | 左：關閉 · 右側欄：分享 |
| 半開直式 | 653 × 356 | x 8 · y 587 | 8 | 四角 40 | 左：關閉 · 右側欄：分享 |
| 半開橫式 | 468 × 356 | x 8 · y 305 | 8 | 四角 40 | 左：關閉 · 右側欄：分享 |

Medium 的邊距與安全區域（從 Sheet 邊緣算起）：

| 畫面 | 邊距 | 安全區域 |
| --- | --- | --- |
| 闔上直式 | 左 16 | 上 76 · 右 76 |
| 闔上橫式 | 左 16 | 上 84 · 右 76 |
| 展開直式 | 左 16 · 右 16 | 上 76 |
| 展開橫式 | 左 16 · 右 16 | 上 76 |
| 半開直式 | 左 16 · 右 16 | 上 76 |
| 半開橫式 | 左 16 · 右 16 | 上 76 |

Large 和 Small 的邊距與安全區域，Figma 沒有另外提供。唯一例外是闔上橫式的 Large，它與 Medium 相同，適用上表。

### Small（自訂）

| 畫面 | 尺寸 | 位置 | 距畫面下緣 | 圓角 | 按鈕 |
| --- | --- | --- | --- | --- | --- |
| 闔上直式 | 410 × 80 | x 28 · y 568 | 30 | 膠囊 100 | 左：關閉 · 右：完成（✓） |
| 闔上橫式 | 410 × 80 | x 114 · y 358 | 28 | 膠囊 100 | 左：關閉 · 右：完成（✓） |
| 展開直式 | 613 × 80 | x 28 · y 843 | 28 | 膠囊 100 | 左：關閉 · 右：完成（✓） |
| 展開橫式 | 653 × 80 | x 149 · y 561 | 28 | 膠囊 100 | 左：關閉 · 右：完成（✓） |
| 半開直式 | 613 × 80 | x 28 · y 843 | 28 | 膠囊 100 | 左：關閉 · 右：完成（✓） |
| 半開橫式 | 653 × 80 | x 149 · y 561 | 28 | 膠囊 100 | 左：關閉 · 右：完成（✓） |

半開橫式的 Small 在 Figma 中置中擺放，會跨過摺痕；Large 和 Medium 則在左半邊，右緣在 x 476，剛好到摺痕中心（x 475.5）。

## Alert

依 [HIG](https://developer.apple.com/design/human-interface-guidelines/alerts)，Alert 是 modal，用來告知需要立刻處理的重要資訊。內容包含標題、可省略的訊息，以及最多三個按鈕，也可以加入輸入欄。以下是 Figma 範例的組合：標題、訊息、兩個輸入欄、兩個按鈕。

### 位置

所有畫面的尺寸都是 320 × 307。高度會隨內容改變，例如沒有輸入欄時會變矮。

| 畫面 | 位置 | 距畫面下緣 | 對齊方式 |
| --- | --- | --- | --- |
| 闔上直式 | x 31 · y 186 | 185 | 內容區置中（不含側欄 84） |
| 闔上橫式 | x 179 · y 80 | 79 | 畫面置中 |
| 展開直式 | x 175 · y 322 | 322 | 畫面置中 |
| 展開橫式 | x 316 · y 181 | 181 | 畫面置中 |
| 半開直式 | x 175 · y 322 | 322 | 沿用展開直式（見下方說明） |
| 半開橫式 | x 77 · y 181 | 181 | 左半邊置中，避開摺痕 |

> Figma 沒有半開直式的 Alert。沿用展開直式的位置會壓在摺痕上，而 [HIG](https://developer.apple.com/design/human-interface-guidelines/designing-for-iphone-duo) 說 Alert 會自動避開摺痕，但沒有提供位置。這一列不是官方數值，正式設計前請再確認。

### 元件規格

| 項目 | 規格 |
| --- | --- |
| 圓角 | 四角 34 |
| 內距 | 14 |
| 背景 | Liquid Glass，白 70% 加灰 `#bfbfbf` 10%，陰影 0 8 48（黑 25%） |
| 背景遮罩 | `#29293a`，不透明度 23%（Overlay - Alerts） |
| 標題 | SF Pro Semibold 17，行高 22 |
| 訊息 | SF Pro Regular 17，行高 22，與標題間距 10 |
| 標題與訊息區 | 內距 上 8 · 左右 8 · 下 24 |
| 輸入欄 | 292 × 104（兩列，每列 52）· 圓角 26 · 左右內距 16 |
| 輸入欄文字 | SF Pro Medium 17，行高 20 |
| 輸入欄與按鈕間距 | 19 |
| 按鈕 | 142 × 48 · 膠囊 · 間距 8 |
| 按鈕文字 | SF Pro Semibold 17，行高 22 |

按鈕並排時，預設按鈕放在右側（trailing），Cancel 放在左側（leading）。

## Full Screen

依 [HIG](https://developer.apple.com/design/human-interface-guidelines/modality)，Full Screen 是另一種 modal 樣式，不是 Sheet 的高度。它直接取代整個畫面，尺寸與圓角同[畫面尺寸](#畫面尺寸)，沒有背景遮罩。半開時與展開的同方向畫面相同。

| 畫面 | 導覽元件 |
| --- | --- |
| 闔上直式 | 頂部工具列：標題「Title」<br>側欄：關閉、分享 |
| 闔上橫式 | 頂部工具列：標題「Title」<br>側欄：關閉、分享 |
| 展開直式 | 頂部工具列：關閉 · 標題「Title」· 分享 |
| 展開橫式 | 頂部工具列：標題「Title」<br>側欄：關閉、分享 |

## 鍵盤

鍵盤貼齊畫面下緣，寬度等於畫面寬。配件列（搜尋欄加關閉按鈕）高 48，在鍵盤上方，相距 10。

### 位置與尺寸

| 畫面 | 鍵盤高 | 鍵盤 y | 背景圓角 | 配件列寬 | 配件列 x |
| --- | --- | --- | --- | --- | --- |
| 闔上直式 | 286 | 392 | 左上、右上 24 · 右下 54 · 左下 5 | 442 | 12 |
| 闔上橫式 | 229.33 | 236.67 | 左上、右上 24 · 下方 54 | 574 | 52 |
| 展開直式 | 360.68 | 590.32 | 左上、右上 32 · 下方 54 | 561 | 54 |
| 展開橫式 | 275.33 | 393.67 | 左上、右上 32 · 下方 54 | 535 | 208 |

### 按鍵

| 畫面 | 字鍵（寬 × 高） | 按鍵圓角 | 橫向鍵距 | 列距 | 第 2 列內縮 | Shift / Delete 寬 | 與字鍵間距 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 闔上直式 | 37.67 × 42 | 10 | 6 | 10.67 | 21.33 | 50.67 | 13.67 |
| 闔上橫式 | 45.4 × 33.33 | 10 | 6.67 | 9 | 26 | 60.33 | 17.67 |
| 展開直式 | 55.27 × 49.67 | 12 | 9 | 14 | 33 | 74.33 | 22 |
| 展開橫式 | 69.1 × 42.33 | 12 | 10 | 13 | 39.67 | 92.67 | 26 |

### 字級

| 畫面 | 字鍵（SF Compact） | 123 / ABC（SF Pro） |
| --- | --- | --- |
| 闔上直式 | 24 | 19 |
| 闔上橫式 | 24 | 19 |
| 展開直式 | 29 | 24 |
| 展開橫式 | 29 | 23 |

### 分割鍵盤（推測）

> Figma 和 HIG 都沒有半開鍵盤的規格。以下依 [TapSmart](https://www.tapsmart.com/tips-and-tricks/iphone-duo-half-fold/)、[KeyboardKit](https://keyboardkit.com/blog/2026/10/14/ios-keyboard-extensions-can-t-detect-the-iphone-duo-fold) 等報導「半開橫拿時，鍵盤沿摺痕分成左右兩半」推測，尺寸由展開橫式的鍵盤換算，正式設計前請再確認。

只用於半開橫式。怎麼觸發分割，報導說法不一：TapSmart 說摺一半就會分開，[MacRumors](https://www.macrumors.com/how-to/iphone-duo-split-keyboard-landscape-mode/) 說要在展開橫式時手動切換。

| 項目 | 數值 |
| --- | --- |
| 左半 | x 85–445.5（寬 360.5） |
| 右半 | x 505.5–866（寬 360.5） |
| 中間 | 摺痕避讓區 455.5–495.5（40），兩側各留 10 |
| 字母鍵 | 57.36 × 42.33 |
| 每列錯位 | 33.68（半格） |
| 鍵盤高 | 275.33（沿用展開橫式） |
| 配件列 | 沿用展開橫式的位置，會跨過摺痕 |

## 顏色

淺色為 Figma 數值。深色是參考值，不是 Figma 提供的，其中鍵盤、Sheet、Alert 等部分為估計。

| 用途 | Figma 名稱 | 淺色 | 深色（參考） |
| --- | --- | --- | --- |
| 畫面背景、不透明 Sheet | Backgrounds/Primary | `#ffffff` | `#000000` |
| 狀態列、按鍵文字 | Labels/Primary | `#000000` | `#ffffff` |
| 標題、圖示 | Labels - Vibrant/Primary | `#1a1a1a` | `#f2f2f2` |
| 選取中的 Tab | Accents/Blue | `#0088ff` | `#0091ff` |
| 選取中的 Tab 底色 | Fills - Vibrant/Tertiary | `#ededed` | `#2c2c2e` |
| Sheet 拉桿 | Fills - Vibrant/Primary | `#cccccc` | `#5b5b5f` |
| Sheet 背景遮罩 | Overlays/Default | 黑 20% | 黑 48% |
| 鍵盤背景 | — | `#e6e9ed` | `#232325` |
| 按鍵（疊色後的結果） | — | `#ffffff` | `#5a5a5e` |
| 搜尋欄提示文字 | Labels - Vibrant/Tertiary | `#bfbfbf` | `#6c6c70` |
| Alert 背景遮罩 | Overlay - Alerts | `#29293a` 23% | 黑 48% |
| Alert 輸入欄、Cancel 按鈕 | Fills/Secondary | `#787880` 16% | `#787880` 32% |
| Alert 輸入欄提示文字 | Labels/Tertiary | `#3c3c43` 30% | `#ebebf5` 30% |
| Alert 預設按鈕 | Accents/Blue | `#0088ff` | `#0091ff` |

## 參考來源

### 官方 Figma

套件：[iOS and iPadOS 27 (Community)](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12892-60611)，Apple 官方 iOS 27 設計套件。Apple 的設計資源都列在 [Apple Design Resources](https://developer.apple.com/design/resources/)。

> 以下連結指向本規範使用的套件檔案，要有該檔案的權限才打得開。打不開時，可以在自己的套件裡用同樣的名稱搜尋。

**Layout Guides 頁**：畫面尺寸、邊距、安全區域、保留區、摺痕、狀態列、導覽元件，以及 Sheet 的邊距與安全區域。

| 畫面 | 標準畫面 | Sheet 版面 |
| --- | --- | --- |
| 闔上直式 | [Standard/Outer - Portrait](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12892-62244) | [Sheets/Outer - Portrait](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12892-62240) |
| 闔上橫式 | [Standard/Outer - Landscape](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12892-62245) | [Sheets/Outer - Landscape](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12892-62241) |
| 展開直式 | [Standard/Inner - Portrait](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12892-62246) | [Sheets/Inner - Portrait](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12892-62242) |
| 展開橫式 | [Standard/Inner - Landscape](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12892-62247) | [Sheets/Inner - Landscape](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12892-62243) |
| 半開直式 | [Standard/Inner - Portrait - Folded](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=13035-1050) | [Sheets/Inner - Portrait - Folded](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=13035-1403) |
| 半開橫式 | [Standard/Inner - Landscape - Folded](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=13035-902) | [Sheets/Inner - Landscape - Folded](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=13035-1548) |

**Examples/Sheets (Modals)**：Sheet 三種高度與 Full Screen。Figma 沒有半開直式。

| 畫面 | Full Screen | Large | Medium | Small |
| --- | --- | --- | --- | --- |
| 闔上直式 | [Full Screen](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12886-17617) | [Large Detent](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12886-17623) | [Medium Detent](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12886-17629) | [Small Detent](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12886-24798) |
| 闔上橫式 | [Full Screen](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12886-23656) | [Large Detent](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12886-23660) | [Medium Detent](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12886-23664) | [Small Detent](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12886-24802) |
| 展開直式 | [Full Screen](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12886-23920) | [Large Detent](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12886-23924) | [Medium Detent](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12886-23928) | [Small Detent](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12886-24794) |
| 展開橫式 | [Full Screen](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12886-24184) | [Large Detent](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12886-24188) | [Medium Detent](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12886-24192) | [Small Detent](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12886-24806) |
| 半開橫式 | [Full Screen](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12886-24448) | [Large Detent](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12886-24452) | [Medium Detent](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12886-24456) | [Small Detent](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12886-24810) |

**Examples/Alerts**：Alert。Figma 沒有半開直式。

| 畫面 | Alert |
| --- | --- |
| 闔上直式 | [Outer, Portrait](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12956-23042) |
| 闔上橫式 | [Outer, Landscape](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12956-22971) |
| 展開直式 | [Inner, Portrait](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12956-22909) |
| 展開橫式 | [Inner, Landscape](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12956-22870) |
| 半開橫式 | [Inner (Folded), Landscape](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12956-22813) |

**Examples/Keyboard**：鍵盤與配件列。Figma 沒有半開。

| 畫面 | 大寫 | 小寫 | 數字 | 符號 |
| --- | --- | --- | --- | --- |
| 闔上直式 | [Uppercase](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12891-50125) | [Lowercase](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12892-52164) | [Numeric](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12892-53697) | [Punctuation](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12892-53710) |
| 闔上橫式 | [Uppercase](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12891-50113) | [Lowercase](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12892-52153) | [Numeric](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12892-53675) | [Punctuation](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12892-53686) |
| 展開直式 | [Uppercase](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12891-50109) | [Lowercase](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12892-52147) | [Numeric](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12892-53663) | [Punctuation](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12892-53669) |
| 展開橫式 | [Uppercase](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12891-50099) | [Lowercase](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12892-52136) | [Numeric](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12892-53641) | [Punctuation](https://www.figma.com/design/2UKcrKa9IvW1BPt6xXiyA1/iOS-and-iPadOS-27--Community-?node-id=12892-53652) |

### Apple 官方文件

| 文件 | 參考的內容 |
| --- | --- |
| [Designing for iPhone Duo](https://developer.apple.com/design/human-interface-guidelines/designing-for-iphone-duo)（HIG） | 雙螢幕、側欄、保留區、半開時的摺痕區 |
| [Sheets](https://developer.apple.com/design/human-interface-guidelines/sheets)（HIG） | 高度（detent）的分類、拉桿 |
| [Modality](https://developer.apple.com/design/human-interface-guidelines/modality)（HIG） | Full Screen 屬於 modal 樣式 |
| [Alerts](https://developer.apple.com/design/human-interface-guidelines/alerts)（HIG） | Alert 的用途、內容與按鈕位置 |
| [Virtual keyboards](https://developer.apple.com/design/human-interface-guidelines/virtual-keyboards)（HIG） | 鍵盤的一般原則，沒有半開的規格 |
| [Preparing your app for iPhone Duo](https://developer.apple.com/documentation/technologyoverviews/preparing-your-app-for-iphone-duo) | 開發文件，版面要避開摺痕區 |
| [A Summary of the iPhone Duo Group Lab](https://developer.apple.com/forums/thread/847644) | 開發者論壇，鍵盤出現時的版面調整 |

這些文件提供的是分類和原則。本規範的尺寸數值來自 Figma，不是來自這些文件。

### 非官方報導

只用於[分割鍵盤](#分割鍵盤推測)的推測。這些報導都沒有提供尺寸。

| 來源 | 內容 |
| --- | --- |
| [TapSmart](https://www.tapsmart.com/tips-and-tricks/iphone-duo-half-fold/) | 半開橫拿時，鍵盤分成左右兩半 |
| [KeyboardKit](https://keyboardkit.com/blog/2026/10/14/ios-keyboard-extensions-can-t-detect-the-iphone-duo-fold) | 系統鍵盤半開時會沿摺痕分開（以模擬器測試） |
| [MacRumors](https://www.macrumors.com/how-to/iphone-duo-split-keyboard-landscape-mode/) | 展開橫式時，可以手動切換成分割鍵盤 |
| [iDevice](https://idevice.com/the-iphone-duo-splits-its-keyboard-under-both-thumbs) | 展開橫拿時，可以把鍵盤分成兩半（轉述） |
