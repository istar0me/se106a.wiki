### 今日主題 : 打包與發行
* 教學 npm 發行 (可參考[week9.md.md](./week9.md.md))
* 打包 :
    * 傳統上寫的程式要使用命令列安裝，但打包後的程式會有 Wizard 指引安裝，也能點擊執行檔(`.exe`)開啟

# 雜記
* markdown 可以使用 html 的註解方式 `<!--><-->`
* 打包時 `npm install` 建議改成 `npm install --unsafe-perm=true --allow-root --save-dev` (因為權限問題)