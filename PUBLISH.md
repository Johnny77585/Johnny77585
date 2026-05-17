# 如何發布 Profile README

GitHub 會把 **`你的帳號名/你的帳號名`** 這個 repo 裡的 `README.md` 顯示在個人首頁。

## 步驟

1. 到 https://github.com/new 建立新 repo
   - **Repository name**：`Johnny77585`（必須與帳號同名）
   - **Public**
   - 可勾選「Add a README file」或建立後再上傳

2. 將本資料夾的 `README.md` 內容複製到該 repo 的根目錄 `README.md`

3. 或用指令（需已安裝 Git）：

```bash
cd c:\Users\jkuo2\Downloads\github-profile
git init
git add README.md
git commit -m "Add profile README"
git branch -M main
git remote add origin https://github.com/Johnny77585/Johnny77585.git
git push -u origin main
```

4. 打開 https://github.com/Johnny77585 確認首頁已顯示

5. 到 Profile → **Customize your pins**，將 **fit-ai** 釘選到精選專案

## 記得修改

- `README.md` 裡 `<!-- TODO -->` 區塊：學歷、LinkedIn、履歷連結
- GitHub Settings → Profile：上傳頭像、填 Bio（可與 README 呼應）
