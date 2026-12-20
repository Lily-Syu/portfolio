# 作品集網站｜給 Claude Code 的說明

## 關於這個專案
- 這是 Mio（英文名 Ellie，許雅淨）的 UI/UX 求職作品集網站，目標台北 UI/UX 職缺
- 純 HTML／CSS／JS，沒有建置工具；上傳 GitHub（Lily-Syu/portfolio）後，Cloudflare Workers 會自動部署
- 正式網址：https://portfolio.if113013.workers.dev
- 這個資料夾是網站的最新版本，所有修改都在這裡做

## 回覆方式
- 一律用繁體中文回覆，包含簡短確認和完成說明
- 所有提問、選項（包含跳出來讓 Mio 選的問題視窗）和回覆都用繁體中文，不可用英文
- Mio 是設計師、正在學程式，說明要白話，少用術語
- 做大量修改前，先說明打算怎麼改、預估用量，等 Mio 同意再動手

## 檔案結構
- index.html（首頁）、about.html（關於我）、visual.html（視覺設計頁）
- 案例頁：douzozo.html（都走走）、expense.html（請款系統，已公開）、line-read.html（LINE 已讀）、palace-tea.html、palace-sauerkraut.html（故宮兩件）、bamboo.html（竹編花紋圖鑑）
- yihong.html（宜紅茶苑，視覺作品頁，從視覺設計頁的卡片進入）
- 視覺作品頁的品牌標籤：標題已有品牌名時，品牌標籤只寫作品類型
- bsx.html（BSX 品牌社群製作）、xmas.html（創作插畫 聖誕系列）：視覺作品頁，從視覺設計頁的卡片進入
  - 品牌標籤：bsx「社群圖文設計」、xmas「個人創作」
  - xmas 的例外（Mio 決定）：圖片分開排兩欄、間距 24，699 以下一欄（手機版維持一欄是刻意的，不要改成兩欄）
- bing.html（醫療單位｜動畫教材插畫）、nmmst.html（國立海洋科技博物館｜動畫教材插畫）：根本文創的案子，視覺作品頁，從視覺設計頁的卡片進入；兩頁寫法要一致
  - 兩頁都有品牌標籤「根本文創｜教材動畫」
  - 部分畫面所有寬度都兩欄（含 430 以下）：nmmst 是兩欄三排的組圖；bing 是分開的圖排兩欄，間距照 nmmst 組圖（內容寬 1120 時 32，跟著寬度等比例縮放）
  - 圖片都可點開放大
- anniversary-2023.html、anniversary-2025.html（GIORDANO 百貨週年慶視覺設計 2023／2025）：視覺作品頁，從視覺設計頁的卡片進入
  - 品牌標籤「門市活動視覺」
- xmas-2023.html（GIORDANO 聖誕促銷視覺設計 2023）：視覺作品頁，從視覺設計頁的卡片進入
  - 品牌標籤「門市活動視覺」（同週年慶兩頁）；注意 xmas.html 是另一頁（創作插畫 聖誕系列）
- xinhuisheng.html（新惠生醫院｜導視系統視覺設計 2021，品牌標籤「荔寶文創｜視覺設計」）：視覺作品頁，從視覺設計頁的卡片進入
  - 例外（Mio 決定）：每段都是「設計前／模擬圖 → 實際照」對照的組圖，不另外放「成品」段落
  - 699 以下，嬰兒房牆面、醫生簡介牆兩段改用上下排的組圖（xinhuisheng-02m.jpg、xinhuisheng-03m.jpg），其他 4 段維持並排
- favicon.svg（分頁小圖示，18 頁都有引用）
- images/：各案例圖片，前綴 douzozo-、expense-、lineread-、palace-tea-、sauerkraut-、yihong-（yihong-process.jpg、yihong-machines.jpg、yihong-mockup.jpg、yihong-thumb.jpg）、bamboo-（竹編花紋圖鑑，首頁卡片圖＋案例頁圖）、bsx-（BSX）、bing-（醫療單位，根本文創）、xmas-（聖誕系列）、anniversary-2023-、anniversary-2025-（GIORDANO 週年慶）、xmas-2023-（GIORDANO 聖誕促銷，和聖誕系列的 xmas- 分開）、nmmst-（海科館，根本文創）、xinhuisheng-（新惠生醫院）
- 首頁卡片 2（請款系統）已公開（expense.html）

## 修改規則
- 改文字時只改文字，不動排版和樣式
- 改排版或做新頁面：照現有樣式；改完要檢查電腦版和手機版（559px 以下）
- 新樣式不可蓋掉 CSS 最後的「全站文字規範」區塊
- 不要自行加東西；有自己的判斷先說明，等 Mio 決定
- 刪除任何檔案前，先講清楚要刪哪些
- 同類頁面要一致：一個案例改了樣式，同類案例也要問 Mio 要不要一起改

## 設計重點
- 顏色：主色只用一種綠 #1C7F82；另外照全站設計規範使用標籤文字 #17686B、標籤底色 #E4F6F7、灰字 #557273（圖片檔裡的顏色不用改）；深青綠＝主色 #1C7F82，品牌標籤用這個顏色；#17686B 只用在淺青綠底的小標籤文字
- 字型：Noto Sans TC，只用 400／500／700；全站最小 14px（例外：視覺設計頁 559 以下卡片年份與作品名稱 13／20）
- 斷點：首頁與共用元件 1099／899／699／559／430；案例頁和宜紅頁另有 1199、949、799 的細部調整
- 文字連結滑過／點選時只有文字和圖示變色，不要底色框、不要底線
- 可點的卡片用圓角；視覺作品頁裡的圖片一律直角

## 預覽與上傳
- Mio 用 VS Code 下方的「Go Live」預覽網站
- 改完先讓 Mio 預覽確認；Mio 說「推版」才 commit 並 push 到 GitHub
- commit 訊息用繁體中文，簡短寫改了什麼
