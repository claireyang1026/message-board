# 📨 Django + MySQL 留言板

這是一個使用 **Django** 與 **MySQL** 製作的簡易留言板專案。  
主要練習後端框架與資料庫的整合、表單送出與資料顯示流程。

---

## 🧰 使用技術
- **後端框架**：Django  
- **資料庫**：MySQL  
- **ORM 工具**：Django ORM  
- **開發工具**：VS Code、MySQL Workbench  

---

## ⚙️ 專案流程
1. 建立 Django 專案與留言板應用（`board`）  
2. 在 `settings.py` 設定 MySQL 資料庫連線  
3. 建立 `Message` 模型（包含姓名、內容、建立時間）  
4. 撰寫 View 處理留言新增與資料讀取  
5. 建立模板頁面 (`index.html`) 顯示留言與表單  
6. 使用 Django ORM 自動建立資料表並連線至 MySQL  
7. 啟動本地伺服器查看留言板運作情況  

---

## 💾 功能說明
- 使用者可在前端表單輸入姓名與留言  
- 留言自動儲存至 MySQL 資料庫  
- 最新留言會即時顯示在頁面上  
- 管理者可透過 Django Admin 查看資料

## 圖片展示

-輸入文字
<img width="1632" height="687" alt="image" src="https://github.com/user-attachments/assets/c4621f5a-4608-4b36-bf1c-0cee77b63bef" />
-送出後顯示
<img width="1791" height="847" alt="image" src="https://github.com/user-attachments/assets/cd1a764b-bfe6-45fd-9d1c-b28cebf87ea5" />
-MySQL顯示
<img width="1728" height="963" alt="image" src="https://github.com/user-attachments/assets/a1dce13a-45ab-4611-8f14-512fa8af28fc" />

---

## 🧠 學習重點
- Django MVC 架構（Model、View、Template）  
- 資料庫連線設定與 ORM 操作  
- 前後端資料傳遞與模板渲染  
- 基本伺服器啟動與專案架構建立  

---

## 🪶 備註
此專案僅作為 Django 與 MySQL 的整合練習，  
適合初學者理解完整的資料流與網站架構流程。
