# RT Ward Assignment：動態區域與查房排程資料設計

## 1. 設計原則

- 2027 年初始責任區域為 W1、W2、W3、W4；這是初始資料，不是固定清單。
- 管理者可新增、修改區域代碼／名稱、停用或封存區域。
- 區域代碼與樓層／病房分區配置分開管理。
- 樓層可新增、修改、移動、細分；修改樓層時不得清除既有人員代碼。
- 人員配置以責任區域為單位。
- 查房排程獨立於區域樓層配置，支援固定週期與單次例外。
- 異動紀錄保留操作者、時間、動作及必要的前後資料。
- 公開端僅讀取啟用中的區域及其公開配置；管理寫入由 Firestore Rules 的管理者白名單控制。

## 2. Firestore collections

### areas/{areaId}

區域主檔。文件 ID 使用穩定、不重複的 ID，不直接以可修改的顯示代碼作為唯一識別。

欄位：
- area_code: string，例如 W1、W2、W5
- area_name: string，顯示名稱
- active: boolean
- sort_order: number
- staff_codes: string[]
- created_at: timestamp
- updated_at: timestamp
- updated_by: string（Firebase Auth UID）

### floors/{floorId}

樓層／病房分區主檔，與責任區域分開。

欄位：
- floor_label: string，例如 14F、15F(AB)、西址
- area_id: string，對應 areas 文件 ID
- active: boolean
- sort_order: number
- created_at: timestamp
- updated_at: timestamp
- updated_by: string

同一區域可有多個樓層／分區；樓層移動時更新 area_id，不覆寫 areas.staff_codes。

### roundSchedules/{scheduleId}

固定查房規則。

欄位：
- area_id: string
- weekday: number（1–7，星期一至星期日）
- recurrence: string（weekly、biweekly、monthly、custom）
- interval: number
- start_date: string（YYYY-MM-DD）
- end_date: string|null
- physician: string
- planned_time: string（HH:mm）
- active: boolean
- created_at、updated_at: timestamp
- updated_by: string

### roundExceptions/{exceptionId}

特定日期的臨時調整，不改動固定週期。

欄位：
- schedule_id: string|null
- area_id: string
- date: string（YYYY-MM-DD）
- action: string（override、cancel、extra）
- physician: string|null
- planned_time: string|null
- note: string
- created_at、updated_at: timestamp
- updated_by: string

### auditLogs/{logId}

異動稽核紀錄，僅允許管理者讀取；前端只可新增，不可修改或刪除。

欄位至少包含：
- action: string
- entity_type: string（area、floor、roundSchedule、roundException）
- entity_id: string
- actor_uid: string
- created_at: timestamp
- before: map|null
- after: map|null

### admins/{uid}

管理者白名單，由 Firebase Console 管理，不允許前端讀寫。
- enabled: boolean

## 3. 初始資料

初始區域：
- W1：14F
- W2：7F、8F、9F
- W3：5F、6F、11F、13F
- W4：西址、12F、15F

初始人員代碼沿用既有 Firestore areas 文件，不在此文件重設或清空。

## 4. 初始查房排程（待管理者可編輯）

| 區域 | 星期 | 人員 | 時間 |
|---|---|---|---|
| W1 | 星期二 | 郭主任 | 13:30 |
| W2 | 星期三 | 廖醫師 | 14:00 |
| W3 | 星期五 | 廖醫師 | 10:00 |
| W4 | 星期五 | 廖醫師 | 11:00 |

排程顯示格式：
**今日查房｜星期五｜廖醫師｜預計時間10:00**

僅當日有有效查房時顯示；不使用瀏覽器通知。

## 5. 安全與遷移注意事項

1. 不直接刪除現有 W1–W4 Firestore 文件。
2. 先讀取並備份既有 areas 文件，再遷移為新的 areas/floors 結構。
3. 不將管理者權限僅放在前端判斷；所有寫入均由 Firestore Rules 驗證。
4. Firestore Rules 不可依賴前端先查詢後過濾；公開查詢條件必須與 Rules 可證明的條件一致。
5. 多文件異動（例如更新資料並寫 audit log）使用 Firestore writeBatch 或 transaction，避免資料更新成功但稽核紀錄失敗。
6. 新版 HTML 與 Rules 草案先在 development branch 檢查；Rules 由使用者審核後在 Firebase Console 發布。
7. 舊版 HTML 與正式分支 main 不在本階段修改。

## 6. 待實作驗收項目

- 區域新增、改代碼、改名稱、停用／重新啟用。
- 樓層新增、修改、移動、細分、排序。
- 區域人員代碼修改時不影響樓層資料；樓層修改時不影響人員代碼。
- 固定查房週期、單次改期、取消、臨時加開。
- 當日查房提示依台灣日期正確顯示。
- 管理者白名單以外帳號不可寫入。
- 稽核紀錄不可由前端修改或刪除。
- 手機版及桌面版顯示正常。
