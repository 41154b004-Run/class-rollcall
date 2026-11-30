# Rollcall System Rules / 點名系統規則

本點名系統開發規範遵循以下七大原則：

## 七大規則 / The Seven Rules

1. **單一檔案 (Single File)**
   - 系統僅需單一檔案 `rollcall.html`，HTML、CSS 樣式與 JavaScript 腳本皆整合在該檔案內。
   - *Only one file, `rollcall.html`, is needed.*

2. **無需外部套件 (No External Packages)**
   - 不依賴任何第三方框架或外部套件（如 React, Vue, jQuery, Bootstrap 等），純原生 HTML5 / CSS3 / Vanilla JavaScript 實現。
   - *No external packages are required.*

3. **直接以瀏覽器開啟運作 (Runs Directly in Browser)**
   - 檔案可直接在任何現代網頁瀏覽器（Chrome, Edge, Safari, Firefox）中開啟並完整運作，無需建置工具或本機伺服器。
   - *It should open directly in a browser to function.*

4. **資料常駐瀏覽器 (Data Resides in Browser)**
   - 點名紀錄與名單資料存儲於瀏覽器端（使用 `localStorage`），即使重新整理或關閉分頁後資料仍能保留。
   - *The data resides in the browser.*

5. **無須登入與伺服器連線 (No Login or Server Connection)**
   - 無需帳號認證或登入流程，無需後端資料庫或伺服器連線即可完整操作。
   - *Without login or server connection.*

6. **名單使用 8 位假學生 (8 Mock Students Roster)**
   - 系統預載 8 位模擬學生名單（含學號與姓名），開箱即可直接測試點名與簽到功能。
   - *The roster uses 8 fake students.*

7. **老師端與學生端畫面在同一頁 (Teacher & Student Views on the Same Page)**
   - 老師管理控制台與學生簽到介面整合在同一頁面中，可隨時切換檢視或同步對照。
   - *The teacher and student screens are on the same page.*

## 計分與紀錄規則 / Scoring & Record Rules

- **Rule 1**: 1 point is awarded for each attendance; no points are deducted for absences or lateness.
  - 每次出席加 1 分；缺席或遲到不扣分。
- **Rule 2**: Attendance records are saved in the teacher's and teaching assistant's calculation sheets after daily roll call, and are valid for one month (with a linked spreadsheet for easy review).
  - 每日點名後，出席紀錄會儲存於老師與助教的計算表中，保存期限為一個月（並可連結試算表方便查閱）。
- **Rule 3**: The more attendance records, the higher the ranking.
  - 出席紀錄越多，排名越高。
