# Firestore 遷移前檢查與相容策略

本文件是 RT Ward Assignment 開發分支的遷移安全檢查紀錄。此階段不修改 Firebase 線上資料、不發布 Firestore Rules，也不覆寫既有 areas 文件。

## 1. 已讀取的 GitHub 程式版本

- Branch: development/dynamic-wards-rounds
- index.html blob SHA: 0b525b3eb60211587ffbdf4794b85e48532aca45
- firestore.rules blob SHA: 48d4f4b8c58ccba8fbfd106adfbdec2a07a9c11c
- DYNAMIC_CONFIGURATION_DESIGN.md blob SHA: 49ff8f31d2b5fc086a12a52a9c0ae6e5e68f04c6

## 2. 現況差異

### index.html
- areasMeta 在前端固定列出 W1–W4。
- floors 以字串儲存在前端常數，不是獨立 floors collection。
- onSnapshot 讀取 areas collection，但只保留文件 ID 為 W1、W2、W3、W4 的文件。
- 儲存時以 areas/{area} 作為文件路徑，寫入 area_code、floors 字串及 staff_codes。
- 配置更新與 auditLogs 新增是兩次獨立寫入。
- 登入後前端只顯示帳號；實際寫入權限由 Firestore Rules 判定。

### firestore.rules
- areas 讀寫範圍寫死 W1–W4。
- 尚未包含 floors、roundSchedules、roundExceptions 的規則。
- auditLogs 僅支援目前 update_area 格式。
- admins collection 不允許前端讀寫，應保留此安全原則。

## 3. 線上資料檢查限制

目前沒有可用的 Firebase/Firestore 讀取 connector，因此無法由此工作階段核對線上文件的實際內容。不得將過去對初始資料的描述視為目前線上資料，也不得假設 staff_codes 仍為空陣列。

正式遷移前，需由具備 Firebase Console 權限的人員檢查並備份：
- areas collection 中所有文件 ID。
- 每份文件的 area_code、area_name、floors、staff_codes、updated_at 等欄位。
- admins collection 的管理者 UID 與 enabled 狀態。
- 是否已存在 floors、roundSchedules、roundExceptions、auditLogs collection。

## 4. 相容遷移原則

1. 保留現有 areas/W1、areas/W2、areas/W3、areas/W4 文件，不刪除、不重建。
2. 保留每份文件原有 staff_codes，不以空陣列覆蓋。
3. 初期可將既有文件 ID W1–W4 當作穩定 area_id；日後顯示代碼修改只更新 area_code，不更名文件 ID。
4. 新版程式需兼容舊資料：若尚無 floors collection，先從舊 areas 文件的 floors 欄位讀取；只有管理者明確執行遷移後才建立新 floors 文件。
5. 對舊文件缺少 active、sort_order 等欄位的情況，程式需有明確相容處理；不可直接以只允許 active == true 的公開查詢讀取舊文件，否則可能因欄位缺失而讀取不到。
6. 新版多文件寫入應使用 writeBatch 或 transaction，將資料異動與 audit log 放在同一個原子操作中。
7. Firestore Rules 草案先在本分支審查；不可由 GitHub commit 自動視為已發布至 Firebase。

## 5. 下一階段實作順序

1. 先建立新版資料讀取層，支援舊 areas 文件與新 areas/floors 結構。
2. 新增動態區域管理介面，但先不執行資料遷移。
3. 新增樓層管理介面，確保修改樓層不會覆蓋 staff_codes。
4. 新增查房固定週期及日期例外管理。
5. 加入原子寫入與完整 audit log。
6. 完成 Firestore Rules 草案與前端 query 條件一致性檢查。
7. 由使用者在 Firebase Console 備份及核對線上資料後，再安排遷移與 Rules 發布。

## 6. 本階段未執行項目

- 未讀取或修改 Firebase 線上資料。
- 未發布 Firestore Rules。
- 未修改正式分支 main。
- 未覆寫 development 分支既有 index.html 或 firestore.rules。
