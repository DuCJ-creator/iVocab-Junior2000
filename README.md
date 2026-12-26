# iVocab Junior 2000 線上繪本 — GitHub 推送包

Grade 7 Short Stories 故事閱讀 / Grade 8 Social Science 社會科學 / Grade 9 Natural Science 自然科學
共 60 課：圖、字、自然朗讀、閱讀理解、單字表、故事句型結構、核心文法。
含 Appendices 附錄：Grammar Index（60 核心文法，關鍵字搜尋）、Sentence Structures（FANBOYS 與從屬連接詞分類）、Vocabulary Index（2,061 字字母序）。

## 結構
- `index.html` — 網站本體（約 1.6 MB）
- `assets/` — 126 個檔案：60 個朗讀音檔（MP3，64 kbps 單聲道）、66 張圖片（WebP）
- 全部相對路徑，沒有任何單檔超過 GitHub 100 MB 上限（最大檔約 2.9 MB），不需要 Git LFS。
- 總大小約 130 MB，在 GitHub Pages 1 GB 上限之內。

## 推送到 GitHub
先在 GitHub 網站建一個空 repo（不要勾 README），然後在本資料夾執行：

```bash
git init
git add .
git commit -m "iVocab Junior 2000 online picture book"
git branch -M main
git remote add origin https://github.com/<你的帳號>/<repo名稱>.git
git push -u origin main
```

## 開啟 GitHub Pages
1. 進 repo 的 **Settings → Pages**
2. Source 選 **Deploy from a branch**
3. Branch 選 **main**、資料夾選 **/ (root)**，按 Save
4. 等一兩分鐘，網址會是 `https://<你的帳號>.github.io/<repo名稱>/`

## 之後更新
改完檔案後：
```bash
git add .
git commit -m "update"
git push
```
Pages 會自動重新部署。

## 本機預覽
```bash
python3 -m http.server 8000
# 開 http://localhost:8000
```
（直接雙擊 index.html 也能開，但建議用上面的方式，音檔載入較穩定。）
