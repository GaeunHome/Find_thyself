# Find Thyself - 中原大學60屆攝影社展覽網站

[![HTML](https://img.shields.io/badge/HTML-5-E34F26)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS](https://img.shields.io/badge/CSS-3-1572B6)](https://developer.mozilla.org/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3)](https://getbootstrap.com/)

中原大學第 60 屆攝影社「Find Thyself」展覽網站

因應疫情，本網站用意為展示第 60 屆中原攝影社之展覽「Find Thyself」作品。

🔗 網站：<https://gaeunhome.github.io/Find_thyself/>

本屆展覽分為三期，由中原大學第 60 屆攝影社所有幹部以及三位評審，共同選出每期前三名以及兩名佳作。

> **備註：**
> - 本網站所有作品已經過照片所有人同意上傳至網站上展示！
> - 請勿盜取他人之作品並將其用於個人商業利益！

## 展覽介紹

### 第一期「Find Thyself: Love」

> 因為我們擁有愛之所以為人。
> 從親情乃至白頭偕老的愛情，倚靠著彼此，體會心的溫度。
> 把愛拾起，才能尋覓到真實的自我。

### 第二期「Find Thyself: Remembrance」

> 回憶中的所在佔據了你我心房，可能是曾經征服壯麗山岳的豪情，或是街角咖啡廳的愜意午後。
> 印象，像映著一幀幀回憶，告訴著我們你是誰。

### 第三期「Find Thyself: Nowadays」

> 我們正被時代洪流所吞噬，散落一地的口罩曾遮掩過多少笑容，卻不得不承認，它成為了你我生命中的一部分。

## 活動工作人員

| 角色 | 成員 | 系所 |
|------|------|------|
| **活動總召暨網站架設** | 侯文家 | 資訊管理學系 |
| **活動副召** | 解荃恩 | 應用外國語文學系 |
| **主視覺設計** | 林詩檠 | 商業設計學系 |
| **展覽顧問** | 韓筠青 | 老師 |
| | 金怡馨 | 商業設計學系 |
| **評審** | 韓筠青 | 老師 |
| | 大基 | 老師 |
| | 黃騰緯 | 老師 |

## 網站設計

```
index.html（展覽入口：流星夜空 + 「前往觀看展覽」按鈕）
   └─▶ page/nav.html（主視覺理念）
          ├─ first.html     第一期「Love」得獎作品
          ├─ second.html    第二期「Remembrance」得獎作品
          ├─ third.html     第三期「Nowadays」得獎作品
          ├─ otherwork.html 其餘優良作品
          └─ teach.html     相關指導老師
```

- **展覽入口**：`js/index.js` 以 JavaScript 隨機產生 40 顆流星並錯開動畫延遲，搭配 CSS 動畫營造夜空效果；入口按鈕使用 `js/rippleeffect.js` 的點擊漣漪效果。
- **子頁面**：共用 Bootstrap 5 的導覽列（小螢幕自動收合成選單按鈕），可在各期作品、理念與指導老師頁面之間切換。
- **樣式**：每個頁面有各自的樣式表，第二、三期版面相同，共用 `css_work.css`。
- **部署**：純靜態網站，以 GitHub Pages 發佈，不需要後端。

## 技術資訊

| 項目 | 說明 |
|------|------|
| **前端** | HTML、CSS、JavaScript、Bootstrap 5（CDN） |
| **類型** | 靜態網站（GitHub Pages） |

## 專案結構

```
Find_thyself/
├── index.html              # 展覽入口
├── page/                   # 子頁面
│   ├── nav.html            # 主視覺理念
│   ├── first.html          # 第一期得獎作品
│   ├── second.html         # 第二期得獎作品
│   ├── third.html          # 第三期得獎作品
│   ├── otherwork.html      # 其餘優良作品
│   └── teach.html          # 相關指導老師
├── css/                    # 樣式表
│   ├── css_index.css       # 展覽入口
│   ├── css_nav.css         # 主視覺理念
│   ├── css_work1.css       # 第一期
│   ├── css_work.css        # 第二、三期
│   ├── css_otherwork.css   # 其餘優良作品
│   └── css_teach.css       # 相關指導老師
├── js/
│   ├── index.js            # 入口頁流星效果
│   └── rippleeffect.js     # 按鈕漣漪效果
├── images/                 # 展覽作品與網站圖片
└── README.md
```
