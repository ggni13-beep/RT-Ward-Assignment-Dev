# 部署步驟

## 1. 建立 Firebase 專案
1. Firebase Console 建立或選擇專案。
2. 建立 Web App，複製 `firebaseConfig`。
3. 在 Authentication > Sign-in method 啟用 Google。
4. 在 Firestore Database 建立資料庫。

## 2. 設定前端
開啟 `index.html`，將以下值換成 Firebase Web App 設定：
- `apiKey`
- `authDomain`
- `projectId`
- `appId`

Firebase Web API key 是前端專案識別設定，不是管理者密碼；不要使用服務帳戶私鑰或 Admin SDK 私鑰放入 HTML。

## 3. 發布 Firestore Rules
將 `firestore.rules` 貼到 Firebase Console > Firestore Database > Rules，發布。

## 4. 建立初始資料
在 Firestore 建立 collection `areas`，新增文件 `W1`、`W2`、`W3`、`W4`。
欄位依 `firebase-seed.json`。`staff_codes` 先用空陣列，等授權管理者登入後再輸入代碼。

## 5. 授權管理者
管理者先透過網頁 Google 登入一次。從 Firebase Authentication 使用者清單取得 UID。
在 Firestore 建立 `admins/{UID}`，欄位：
`enabled` (Boolean) = `true`

未建立 admins 文件的登入者仍然只有公開讀取權，不能修改。

## 6. GitHub Pages
將 `index.html` 推送到既有 GitHub Pages repository 的發布分支／資料夾。
若使用根目錄，確認 repository Settings > Pages 的 Source 指向該分支與 `/ (root)`。

## 7. 驗收
- 未登入：可讀取 W1–W4，管理按鈕不會授予寫入權。
- 已登入但未授權：寫入被 Firestore Rules 拒絕。
- 已授權：可修改單一區域代碼，其他區域不變。
- 修改後：其他瀏覽器即時更新。
- auditLogs：產生不可更新、不可刪除的修改紀錄。
