# APOC 主管審核（手機版）

CEVA Logistics Taiwan 內部用：審核主管以手機核准／退回 APOC Trade Vendor Submission Portal 的請款與 JIA 異動。

- 只提供審核，不能送單；僅限主管（需密碼）帳號登入。
- 直接呼叫平台既有的後端函式，與電腦版即時同步；本頁不保存任何單據資料，倉庫內沒有任何金鑰或密碼。
- 頁面中的 Supabase publishable key 依官方設計可公開，資料存取由資料庫函式控管。
