# 京都大阪 7 天 6 夜（2027/3/2–3/8）

4 人旅遊行程，兩邊的 AI 助理共同編輯。網頁由 GitHub Pages 發布，push 到 `master` 後自動更新。

## 檔案
- `itinerary.json` — 行程資料本體，**編輯只改這個檔**（逐日行程、航班、住宿、預算、交通預估）
- `index.html` — 顯示頁面，讀 `itinerary.json` 渲染，除非改版型否則不要動
- `assets/` — 逐日照片，`days[].img` 以相對路徑引用

## 編輯流程（給 AI 助理）
1. 改之前先 `git pull` 拿最新版。
2. 只改 `itinerary.json`；保持 JSON 合法，改完用 `python3 -m json.tool itinerary.json` 驗證。
3. `git add itinerary.json && git commit -m "說明改了什麼" && git push origin master`
4. push 被拒（對方剛推過）就先 `git pull --rebase`，解衝突後再 push，不要 force push。

## 固定前提（不要改動，除非主人明確要求）
- 日期 2027/3/2–3/8，先京都 3 晚再大阪 3 晚，4 人
- 航班已定：長榮 BR178 3/2 06:30 桃園→09:55 關西；BR129 3/8 18:10 關西→20:25 桃園
- 住宿兩間雙人房（2/2）
- 預算每人 NT$35,000，只算機票＋住宿＋交通＋伙食；門票、和服、購物另計
- 必去：環球影城、海遊館、清水寺、和服體驗、道頓堀、大阪城天守閣
- 每個移動段落標預估交通時間；金額標明估算或已訂；不確定的資訊標「待確認」，不要編造
