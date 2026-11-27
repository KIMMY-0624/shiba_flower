# shiba_flower# 柴日花室｜正式網站設定說明

完成後會有兩個網址：

- **顧客訂購網頁**：https://kimmy-0624.github.io/shiba_flower/
- **店家後台**：https://kimmy-0624.github.io/shiba_flower/admin.html

顧客用手機或電腦打開就能下單，不用下載 App、不用註冊帳號。後台和訂購網頁即時同步。

整個設定分成四段，大約 30 分鐘。請用**電腦**操作。

---

## 第一段：建立 Firebase（資料庫＋後台登入）

Firebase 會跟著你的 Google 帳號顯示中文介面。

### 1. 建立專案
1. 打開 https://console.firebase.google.com ，用你的 Gmail 登入。
2. 按「建立專案」（或「開始使用 Firebase 專案」），名稱輸入 `shiba-flower`，按「繼續」。
3. 「Google Analytics」可以關閉，按「建立專案」，等它跑完後按「繼續」。

### 2. 取得網站設定值
1. 在專案首頁，按中間的 **`</>`（網頁）** 圖示。
2. 「應用程式暱稱」輸入 `shiba-flower`，**不用**勾選 Firebase Hosting，按「註冊應用程式」。
3. 畫面會出現一段程式碼，其中有 `const firebaseConfig = { … }`。
4. 用記事本（Mac 用「文字編輯」）打開壓縮檔裡的 **`firebase-config.js`**，把 apiKey、authDomain、projectId、storageBucket、messagingSenderId、appId 這六個值，**分別貼到對應的引號裡**，然後存檔。

   > 這些值本來就會出現在網頁上，不是密碼，公開沒有關係。

### 3. 建立資料庫
1. 左側選單「建構」→「**Firestore Database**」→「建立資料庫」。
2. 位置選 **`asia-east1 (Taiwan)`**，按「下一步」。
3. 選「**以正式版模式啟動**」，按「建立」。
4. 建好後，點上方的「**規則**」分頁，把裡面原本的文字**全部刪掉**。
5. 用記事本打開壓縮檔裡的 **`firestore.rules`**，全選複製後貼上，按「**發布**」。

   > 如果按「發布」後出現紅色錯誤訊息，請截圖給 Claude。

### 4. 開啟後台登入
1. 左側「建構」→「**Authentication**」→「開始使用」。
2. 在「登入方式」選「**電子郵件/密碼**」，把第一個開關打開，按「儲存」。
3. 點上方「**使用者**」分頁 →「新增使用者」，輸入你要用來登入後台的信箱和密碼（至少 6 碼），按「新增使用者」。
4. 列表中會出現這個帳號，**複製「使用者 UID」那一欄**（一串英數字）。
5. 點上方「**設定**」分頁 →「授權網域」→「新增網域」，輸入 `kimmy-0624.github.io`，按「新增」。

### 5. 把自己設成老闆
1. 回到「Firestore Database」→「資料」分頁 →「**開始集合**」。
2. 集合 ID 輸入 `admins`，按「下一步」。
3. 「文件 ID」貼上剛剛複製的**使用者 UID**。
4. 新增兩個欄位（類型都選「string」）：
   - 欄位 `role`，值 `owner`
   - 欄位 `name`，值填你的名字
5. 按「儲存」。

---

## 第二段：把網站檔案放上 GitHub

1. 打開 https://github.com/KIMMY-0624/shiba_flower
2. 按「**Add file**」→「**Upload files**」。
3. 把解壓縮後資料夾裡的**全部內容**拖進網頁，包含：
   - `index.html`、`admin.html`、`firebase-config.js`（已經貼好設定值的那份）、`firestore.rules`、`設定說明.md`
   - `css` 資料夾、`js` 資料夾（整個資料夾直接拖進去）
4. 確認清單裡有 `css/style.css` 和 `js/core.js`，再按最下方綠色的「**Commit changes**」。

> 忘記先改 `firebase-config.js` 也沒關係：上傳後在 GitHub 點這個檔案 → 右上角鉛筆圖示 → 修改 →「Commit changes」。

---

## 第三段：打開網站（GitHub Pages）

1. 在存放庫頁面點上方「**Settings**」（齒輪）。
2. 左側點「**Pages**」。
3. 「Source」選「**Deploy from a branch**」；「Branch」選 **`main`**、資料夾選 **`/ (root)`**，按「**Save**」。
4. 等 1～3 分鐘，重新整理頁面，上方會出現「Your site is live at https://kimmy-0624.github.io/shiba_flower/」。

---

## 第四段：第一次使用後台

1. 打開 **https://kimmy-0624.github.io/shiba_flower/admin.html** ，用第一段第 4 步建立的信箱密碼登入。
2. 到「**商品與設定**」：
   - 商品名稱、價格、說明已經幫你帶入 Claude 版的內容，請確認一下；
   - 「更換相片」重新上傳每一款的照片（舊照片存在 Claude 裡，沒辦法帶過來）；
   - 需要控管數量的款式，在「庫存」填數字；
   - 填好**匯款帳號**；
   - 按最下方「**儲存所有設定**」。**存檔之後顧客才能下單。**
3. 到「**優惠代碼**」重新建立你的代碼。
4. 用手機打開 https://kimmy-0624.github.io/shiba_flower/ 下一筆測試訂單，確認後台會即時出現，再把測試單取消。

---

## 加入店員（營業人員）

1. Firebase →「Authentication」→「使用者」→「新增使用者」，幫店員建立信箱與密碼。
2. 請店員登入後台，畫面會顯示「這個帳號還沒有後台權限」和一串使用者 ID，請他複製給你。
3. 你登入後台 →「**帳號**」→ 貼上 ID、填名稱、角色選「營業人員」→「加入」。

營業人員可以看儀表板、處理訂單（確認入帳、出貨、取消）；不能改商品、價格、匯款帳號和優惠代碼。

---

## 常見問題

**顧客下單後，我怎麼知道？**
打開後台「訂單」頁會即時出現。顧客回報匯款後會標示「待對帳」，核對網銀入帳後按「確認已入帳」。

**要錢嗎？**
Firebase 免費方案和 GitHub Pages 都不用付費、不用綁信用卡。一般小店的訂單量遠低於免費額度。

**顧客會看到別人的訂單嗎？**
不會。每筆訂單都有一串 24 碼的亂碼網址，只有下單的顧客拿得到；後台必須登入才能看。

**價格會被顧客改掉嗎？**
不會。資料庫規則會重新驗算價格、折扣、運費和總額，對不上就拒絕下單。

**Claude 版的舊訂單呢？**
舊網頁的訂單、照片、代碼留在 Claude 那邊，不會自動搬過來。正式網站從零開始記錄。

**想用自己的網域（例如 shibaflower.com）？**
買好網域後，可以在 GitHub Pages 設定「Custom domain」，再到 Firebase「授權網域」加上新網域。需要時請 Claude 協助。
