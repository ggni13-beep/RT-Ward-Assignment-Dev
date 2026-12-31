# RT 病房區域配置平台（GitHub Pages + Firebase）

## 已固定的範圍
- W1：14F
- W2：7F、8F、9F
- W3：5F、6F、11F、13F
- W4：西址、12F、15F
- 不包含支援組、內科組、外科組、兒科組或 ICU。
- 公開使用者免登入唯讀；只有授權管理者可修改。

## 目前交付內容
- `index.html`：手機優先的公開查詢頁與管理者編輯區。
- `firestore.rules`：公開讀取、管理者限定寫入、禁止刪除、修改紀錄不可更改。
- `firebase-seed.json`：四個區域的初始文件資料。
- `DEPLOYMENT.md`：Firebase 與 GitHub Pages 部署步驟。

## 尚未完成的必要連線設定
這個套件是可部署的程式骨架，但目前沒有連到實際 Firebase 專案，也沒有推送到 GitHub。原因是尚未取得 Firebase Web App 設定值與實際授權管理者名單。請勿把 Firebase API key 當作寫入權限；真正的權限由 Firestore Rules 控制。

## Firestore 資料結構
- `areas/W1`、`areas/W2`、`areas/W3`、`areas/W4`
- `admins/{管理者Firebase UID}`：`{ "enabled": true }`
- `auditLogs/{自動文件ID}`：每次更新的紀錄

## 管理者授權
1. 在 Firebase Authentication 啟用 Google 登入。
2. 由管理者本人先登入一次。
3. 在 Authentication 使用者清單複製該帳號 UID。
4. 在 Firestore Console 手動建立 `admins/{UID}` 文件，欄位 `enabled`（Boolean）設為 `true`。
5. 只有這些 UID 能寫入區域資料。不要把管理者名單放在公開 HTML。

## 部署前檢查
- 將 `index.html` 的 `firebaseConfig` 五個設定值填入 Firebase Web App 的實際設定。
- 將 `firestore.rules` 發布至 Firestore Rules。
- 建立四筆 `areas` 文件（可參考 `firebase-seed.json`）。
- 建立授權管理者文件。
- 將 `index.html` 放在 GitHub Pages 指定分支／資料夾。
- 以無痕視窗測試公開讀取；以未授權 Google 帳號測試寫入應被拒絕；以授權帳號測試修改及 audit log。

## 安全提醒
管理者 UID 僅寫入受限讀取的 `auditLogs`，不放在公開讀取的 `areas` 文件中。
