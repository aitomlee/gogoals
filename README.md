# GoGoals 全年目標規劃

**一眼睇晒成年，平行推進每個目標。**

GoGoals 係一個全年規劃 webapp：成年十二個月、一個月一行咁攤開喺一頁，同一日嘅平行事項自動分 lane 顯示，唔會互相遮住。再加 AI 目標規劃，幫你將目標（例如某日跑馬拉松）按經驗同可用時間拆成分階段計劃，逐項預覽確認先加入日曆。

- 網站：https://gogoals.net/
- 原始碼：https://github.com/aitomlee/gogoals
- 授權：MIT（見 [LICENSE](LICENSE)）

> English summary: GoGoals is a local-first, single-file year-planning web app. The whole year is shown as twelve month rows with parallel Gantt lanes, Hong Kong public holidays and lunar-calendar dates/anniversaries, a Sometime holding area, recurrence, Plan/Reflection, print, JSON import/export, and bring-your-own-key AI goal planning (OpenAI / OpenRouter / Gemini / custom OpenAI-compatible endpoints). No account, no backend, no analytics — all data stays in your browser's localStorage.

## 功能

- **全年 Gantt 視圖**：12 個月行 × 日期欄；平行事項自動分 lane；跨月事項喺下一個月行繼續顯示
- **季度／月份／週視圖**：季度同全年一樣一個月一行，格仔更大
- **拖拉操作**：拖拉新增、改期、拉長；Alt／Option 拖拉複製；觸控裝置點選起訖日期
- **分類**：顏色與圖案、篩選、Ctrl／Cmd 點選只顯示一類；專注／地點顯示模式
- **Sometime 暫存**：未定日期嘅事項按月暫存，可拖去其他月份（包括空月份格）或跨年搬移，之後拖到日期加入日曆
- **重複事項**：每週／隔週／每月
- **Plan／Reflection**：每項事項、全年意向與年度回顧
- **香港公眾假期與農曆**：預載假期同農曆日期／節日；每週由星期日開始
- **農曆紀念日**：記住農曆生日等日子，每年自動換算西曆顯示；支援閏月、農曆三十小月等邊界情況、提前提示、歲數／週年顯示
- **統計與負荷提示**、三款主題（清爽／柔和紙感／深色）
- **列印**：A4／Letter、彩色或黑白、私人事項列印時隱藏
- **JSON 匯出／匯入**：備份同搬移資料（匯出不包含 API key）
- **AI 目標規劃（自備 key）**：支援 OpenAI、OpenRouter、Gemini、自訂 OpenAI-compatible endpoint；先評估可行性，生成分階段計劃，逐項預覽／修改／刪除，確認先加入；之後可重新規劃。冇 key 亦可用本機範本預覽流程

新用戶第一次打開係空白日曆，唔會預載假事項；想睇效果可以撳「資料與私隱」面板入面嘅「載入示範事項」，示範事項可逐項刪除。

## 私隱與資料

- 所有資料只存喺用戶自己瀏覽器嘅 `localStorage`：冇帳戶、冇後端、冇雲端同步、冇分析追蹤
- 清除瀏覽器資料或換裝置，資料就會消失——請定期匯出 JSON 備份
- AI API key 預設只存今次 session（`sessionStorage`）；用戶主動勾選「記住」先存入本機。Key 只會直接傳去用戶揀選嘅 AI 服務商，唔經任何 GoGoals 伺服器
- AI 生成內容僅供參考，唔構成專業意見
- App 內「私隱與使用條款」有完整說明

> 兼容性備註：localStorage key 沿用開發期嘅 `linear-gantt-calendar:v1`（及對應 AI 設定 key），等之前試用版嘅用戶資料唔會因改名而遺失。呢個只係內部識別字，唔影響介面。

## 本機運行

成個 app 係單一 HTML 檔，冇 build step、冇依賴安裝：

```bash
python3 -m http.server 8000
# 然後開 http://localhost:8000/
```

或者直接用瀏覽器打開 `index.html`（AI 功能同部分瀏覽器儲存行為喺 `file://` 下可能受限，建議用上面嘅本機伺服器）。

## 部署（GitHub + Cloudflare Pages）

1. 喺 GitHub 建立 public repo：[`aitomlee/gogoals`](https://github.com/aitomlee/gogoals)（建立時唔好勾選自動加 README／LICENSE，本 repo 已包含）
2. 將本資料夾所有檔案推上 repo 根目錄（`index.html`、`favicon.svg`、`_headers`、`README.md`、`LICENSE`、`.gitignore`）
3. 喺 Cloudflare dashboard 開 **Workers & Pages → Create → Pages → Connect to Git**，揀 `aitomlee/gogoals`；build command 留空，build output directory 填 `/`（根目錄）
4. 部署完成後，喺 Pages 項目 **Custom domains** 加入 `gogoals.net` 同 `www.gogoals.net`（域名已喺 Cloudflare 註冊，DNS 記錄會自動建立；`www` 可喺 Cloudflare 加一條 Redirect Rule 轉去主域名）
5. 之後每次推更新去 GitHub，Cloudflare Pages 會自動重新部署

`_headers` 檔案提供安全標頭（CSP、nosniff、Referrer-Policy、Permissions-Policy、禁止被 iframe 嵌入）。CSP 備註：因為 app 係單檔 inline script/style，`script-src` 同 `style-src` 需要 `'unsafe-inline'`；`connect-src` 容許一般 `https:`，因為用戶可自訂任何 OpenAI-compatible AI endpoint；字體由 Google Fonts 載入。

## 假期資料維護

香港公眾假期需要每年更新：2026、2027 年按政府公布日期預載；**2028 年係按曆法推算嘅預計日期**，政府刊憲後要核對更新 `index.html` 內嘅假期表。農曆按曆表計算，唔使人手更新。

## 授權

MIT License，見 [LICENSE](LICENSE)。軟件按「現況」提供，不附任何保證。
