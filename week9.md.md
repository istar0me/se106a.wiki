# 發布 npm 模組
* 操作過程 :
    1. 檢查是否已經安裝 node.js 與 npm (如果沒有安裝須至官網下載並安裝)
        * `node -v` 查看 node.js 版本
        * `npm -v` 查看 npm 版本
        * 註 : `npm -version` 查看所有已安裝的 npm 套件版本
    2. 在 npm 官網註冊帳號 (或在終端機中輸入`npm adduser`)
    3. 輸入 `npm login` 來登入 npm
    4. 登入完成後，可輸入 `npm config ls` 來查看憑證是否已儲存在客戶端
    5. 發布之前，建議先把 `READMD.md`, `package.json`, `.gitignore` 填寫完成
        * 如何寫 `package.json` ? [package.json | npm Documentation](https://docs.npmjs.com/files/package.json)
        * 新增 `package.json` 最簡單的方法是 `npm init` (填寫表單自動生成)或 `npm init --yes` (自動生成空白 `package.json`檔)
        * 如何寫 `.gitignore`? [Git - 紀錄變更到版本庫中](https://git-scm.com/book/zh-tw/v2/Git-%E5%9F%BA%E7%A4%8E-%E7%B4%80%E9%8C%84%E8%AE%8A%E6%9B%B4%E5%88%B0%E7%89%88%E6%9C%AC%E5%BA%AB%E4%B8%AD)內的「忽略不需要的檔案」一節
    6. 切換到要發布套件的資料夾，輸入 `npm publish` 來發布
    7. 若發布成功，可到 `https://npmjs.com/package/<package>` 檢查是否有發布成功
* 詳細步驟可參考官方文件 : [12 - Publishing npm packages | npm Documentation](https://docs.npmjs.com/getting-started/publishing-npm-packages)

### 更新 npm 模組
> 當我們新增內容，想要發布新版的套件到 npm 時，該怎麼做？
1. 切換到套件的資料夾
2. 輸入`npm version <update_type>`
    * `update_type` 可為 major, minor, patch
        * major : change API (backward-incompatible)
        * minor : add features (backward-compatible)
        * patch : fix bug
3. 假設是一個小更新(bug fix)，輸入`npm version patch`
    * 原本的 v0.0.1 會更新成 v0.0.2
4. 再輸入 `npm publish` 發佈到 npm 上

* 補充 : Semver for consumers
    * 通常用於`npm install <package_name>@1.x`
    *  If you were starting with a package 1.0.4, this is how you would specify the ranges:
        * Patch releases: 1.0 or 1.0.x or ~1.0.4
        * Minor releases: 1 or 1.x or ^1.0.4
        * Major releases: * or x
    * 來源 : [13 - Semantic versioning and npm | npm Documentation](https://docs.npmjs.com/getting-started/semantic-versioning)
* 詳細內容可參考官方文件 : [version | npm Documentation](https://docs.npmjs.com/cli/version)

### package.json 中的 repository
* 列出程式碼存放的位置
* 可參考 [package.json | npm Documentation](https://docs.npmjs.com/files/package.json#repository)
```json
"repository" :
  { "type" : "git"
  , "url" : "https://github.com/npm/npm.git"
  }
```

# Q&A
* [用十分鐘瞭解JavaScript的模組 -- 《還有關於npm套件管理的那些事情》](https://www.slideshare.net/ccckmit/javascript-npm)
    * 第 81 頁 : 為什麼 `module.exports = jslab` 後面要加 ` = jslab`
    * 第 100 頁 : 為什麼 `npm publish ./` 後面要加 `./`
* `module.exports` v.s. `exports`
    * [Node.js中exports与module.exports的区别](http://weizhifeng.net/node-js-exports-vs-module-exports.html)
* npm scpoe 所代表的意思?
    * `@somescope/somepackagename`
    * 代表想要創建同名的套件，但因為已經有人先發布了，所以在前面加上自己的username？
    * [scope | npm Documentation](https://docs.npmjs.com/misc/scope)

# 雜記
* 儘管是引用同一資料夾的檔案，`require("./getDetails")`仍然需要加上`./`
* 如果是引用預設的模組或 npm 套件，則不需要加`./`