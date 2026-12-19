# 個人介紹網站

陳儒紘的個人網站，「一天」敘事：捲動時天色從清晨走到深夜。純靜態，HTML＋CSS＋JS，不用建置。

改版前先讀 `spec_lock.md`，想知道原因讀 `DESIGN.md`。

## 檔案
- `index.html`：全部內容。作品 10 列都是純文字，不開內頁。
- `css/style.css`、`js/main.js`：樣式與互動。
- `js/stars.js`：23:59 星點粒子，捲近才動態載入。
- `vendor/`：gsap 3.13.0、ScrollTrigger、lenis 1.3.4、rough-notation 0.5.1、three 0.160.0（MIT），全在本機，不靠 CDN。
- `tools/build_assets.py`：選照片、轉 webp、清 EXIF。`tools/build_extras.py`：分享預覽圖、小圖示、木工音效。`tools/subset_fonts.py`：改文字後要重跑。
- `_refs/motion-notes.md`：120 風格庫實測的動畫數值。
- `_refs/project-details.html`：取消的 8 個作品內頁全文，`main.before-plain-rows.js`、`style.before-plain-rows.css` 是取消前的版本。
- `_preview/`：選風格時的 4 個樣張，約 84 MB，不部署。

## 線上
- GitHub：https://github.com/Chen-538/chen-ru-hong（公開）
- 網站：https://chen-538.github.io/chen-ru-hong/（GitHub Pages，main 分支根目錄）
- 改完 commit 推上 main 就會更新，約 1 分鐘。

## 本機預覽
`python -m http.server 8933 --bind 127.0.0.1`，開 `http://127.0.0.1:8933/`。

## 進度（2026-11-05）
v1 完成並依使用者回饋改過五輪，只在本機，未部署。最後一輪實測桌機與手機 375px；減少動態模式在早期版本測過，內容調整後沒重測。

使用者已確認：菜名正確、自述句保留、電話不公開、頁尾證照區已刪、接案數字區已刪。

使用者定的規則：
- 作品 10 列只放文字：不浮圖、不開內頁。
- 圓圈游標任何地方都不顯示文字。
- 攝影區不鎖捲動，用箭頭、滑桿瀏覽。
- 料理只放首頁 6 張。

翻頁、方塊轉場與數字跳動已隨內容移除，目前只有攝影大圖用光圈轉場。

## 2026-11-12 加上
- 分享預覽：og 標籤、`assets/og.jpg`（1200×630）、小圖示。
- 其他作品 5 項純文字（貼圖、Claude Code 教學、股票平台、工作流啟動器、AI 影片管線），放在作品列表下方。
- 23:59 星點粒子（Three.js），捲近才載入，滑鼠可推開。
- 木工音效開關，預設關閉。（同日晚上使用者要求整組拿掉：按鈕、JS、`assets/sfx/`、build_extras 的音效段都刪了）
- 改這四項前的版本在 `_refs/*.before-extras`。
- 左上名字、右上「聯絡我」從 `position:fixed` 改 `absolute`：只在頁首，捲動後不跟著，手機上不再壓到內文疊字。

## 2026-11-21
- 專業證照加一行「ITS 國際認證 Network Security」（2026-11-21 考過，981／1000，及格 700；照清單原寫法不寫分數）。

## 2026-12-05
- 2026-12-05：專業證照最上面加「2026 iLink 全國生成式 AI 創意應用大賽　築夢組 亞軍」（獎狀寫「2026 年 iLink 生成式 AI 創意應用大賽」築夢組第二名，「全國」「亞軍」照使用者給的文字）。掃描檔在 `書審資料+接案\2026iLink生成式AI創意應用大賽_築夢組第二名.pdf`。

待決定：網域與主機。

## 同步
進度同步到 Obsidian `C:\Users\USER\ObsidianVault\claude\我的個人資料\個人網站製作.md`（2026-11-21 發現已從 vault 根目錄搬到這裡）。寫 `claude/` 底下的專案筆記時用同一份內容，不要另開一份。

## 待辦完成紀錄（專案總覽）

- [x] 網域與主機待決定（2026-11-12 完成）
- [x] 減少動態模式在內容調整後沒重測（2026-11-12 完成）

## 2026-12-19
- 作品列表加第 11 項「五金行進銷存系統」（PHP · MySQL｜41 項自動測試）；其他作品加「影片剪輯」。已重跑 subset_fonts.py、commit eef1250 推上 main。
- 同日使用者嫌作品區、其他作品、接案區「都是文字沒照片」，要求直接刪掉：已刪 `#works`、其他作品、`#hire`（含右側時間軸 23:00）與對應 CSS，21:00 後直接接 23:59 聯絡。舊內容在 commit eef1250。
- 同日：攝影區照片改成同尺寸（拿掉 tall／low），加 6 張 12 月風景（ph-pavilion、ph-avenue、ph-arch、ph-rainbow、ph-overpass、ph-xmas，來源 `總相簿\風景\`，已記進 build_assets.py）；木工區刪掉文字下方的 wood-saw 照片。
- 同日再刪攝影區 8 張（天黑了、聖誕燈飾、山谷步道、雲後面的光、烏雲河谷、淡水河出海口、金色煙火、紅磚拱門），剩 10 張。
- 同日刪文字：關於我的「預計 2028 年畢業…寫系統，」、木工兩段說明、料理區說明段、所有「往下捲」（含 Hero 底部提示）。
