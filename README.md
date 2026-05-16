# 即時文字雲

使用 Firebase Firestore 即時同步的文字雲網頁。

## 功能
- 輸入詞彙即時出現在文字雲中
- 詞彙出現次數越多，字體越大
- 多人同時使用，畫面即時更新

## 部署步驟
1. 至 [Firebase Console](https://console.firebase.google.com/) 建立專案並啟用 Firestore
2. 將 `public/index.html` 中的 `firebaseConfig` 換成您的專案設定
3. 將 `.firebaserc` 中的 `YOUR_PROJECT_ID` 換成您的專案 ID
4. `firebase login && firebase deploy`

## 技術棧
- Firebase Firestore（即時資料庫）
- Firebase Hosting（靜態網站托管）
- wordcloud2.js（文字雲渲染）
