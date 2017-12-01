# 發布 npm 模組
* 操作過程 :
    1. 先到 npm 官網上檢查是否已經有撞名的套件
    2. 檢查是否已經安裝 node.js 與 npm (如果沒有安裝須至官網下載並安裝)
        * `node -v` 查看 node.js 版本
        * `npm -v` 查看 npm 版本
        * 註 : `npm -version` 查看所有已安裝的 npm 套件版本
    3. 在 npm 官網註冊帳號 (或在終端機中輸入`npm adduser`)
    4. 輸入 `npm login` 來登入 npm
    5. 登入完成後，可輸入 `npm config ls` 來查看憑證是否已儲存在客戶端
    6. 發布之前，建議先把 `READMD.md`, `package.json`, `.gitignore` 填寫完成
        * 如何寫 `package.json` ? [package.json | npm Documentation](https://docs.npmjs.com/files/package.json)
        * 新增 `package.json` 最簡單的方法是 `npm init` (填寫表單自動生成)或 `npm init --yes` (自動生成空白 `package.json`檔)
        * 如何寫 `.gitignore`? [Git - 紀錄變更到版本庫中](https://git-scm.com/book/zh-tw/v2/Git-%E5%9F%BA%E7%A4%8E-%E7%B4%80%E9%8C%84%E8%AE%8A%E6%9B%B4%E5%88%B0%E7%89%88%E6%9C%AC%E5%BA%AB%E4%B8%AD)內的「忽略不需要的檔案」一節
    7. 切換到要發布套件的資料夾，輸入 `npm publish` 來發布
    8. 若發布成功，可到 `https://npmjs.com/package/<package>` 檢查是否有發布成功
* 詳細步驟可參考官方文件 : [12 - Publishing npm packages | npm Documentation](https://docs.npmjs.com/getting-started/publishing-npm-packages)

### 更新 npm 模組
> 當我們新增內容，想要發布新版的套件到 npm 時，該怎麼做？
1. 切換到套件的資料夾
2. 輸入 `npm version <update_type>` 來更改版本號
    * `update_type` 可為 major, minor, patch
        * major : change API (backward-incompatible)
        * minor : add features (backward-compatible)
        * patch : fix bug
3. 假設是一個小更新(bug fix)，輸入 `npm version patch`
    * 原本的 v0.0.1 會更新成 v0.0.2
4. 再輸入 `npm publish` 發佈到 npm 上

* 補充 : Semver for consumers
    * 通常用於 `npm install <package_name>@1.x`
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

# 設計模式 (design pattern)
* 推薦四人幫的設計模式一書 : [Design Patterns - Wikiwand](https://www.wikiwand.com/en/Design_Patterns)
* 推薦[博客來-重構：改善既有程式的設計 (二版)](http://www.books.com.tw/products/0010411649)
    * 建議買紙本，因為左右會有新舊程式碼對照
* 推薦[學習物件導向系統開發的六門課 - Google Play 圖書](https://play.google.com/store/books/details/%E6%9B%B9%E6%B0%B8%E5%BF%A0_%E5%AD%B8%E7%BF%92%E7%89%A9%E4%BB%B6%E5%B0%8E%E5%90%91%E7%B3%BB%E7%B5%B1%E9%96%8B%E7%99%BC%E7%9A%84%E5%85%AD%E9%96%80%E8%AA%B2?id=ULJuAgAAQBAJ)

### UML (Uniform Model Language)
UML diagram 可分成兩種 :
* 結構圖(Structural Diagrams) : 偏向資料結構，決定哪些行為要放在哪裡
* 行為圖(Behavioral Diagrams) : 偏向演算法

* 可參考此PPT : [UML (Unified Modeling Language)](https://www.slideshare.net/tuanhaparis/uml-unified-modeling-language-54157690)

### 資料流程圖 (data flow diagram)
* ![](media/20171110_093031.png)

### 流程圖
* [[教學] 流程圖（Flow Chart）常用符號說明](https://free.com.tw/flow-chart-symbols-and-usage/)

# Q&A
* [用十分鐘瞭解JavaScript的模組 -- 《還有關於npm套件管理的那些事情》](https://www.slideshare.net/ccckmit/javascript-npm)
    * 第 81 頁 : 為什麼 `module.exports = jslab` 後面要加 ` = jslab`
    * 第 100 頁 : 為什麼 `npm publish ./` 後面要加 `./`
* `module.exports` v.s. `exports`
    * [Node.js中exports与module.exports的区别](http://weizhifeng.net/node-js-exports-vs-module-exports.html)
* npm scope 所代表的意思?
    * `@somescope/somepackagename`
    * 代表想要創建同名的套件，但因為已經有人先發布了，所以在前面加上自己的username？
    * [scope | npm Documentation](https://docs.npmjs.com/misc/scope)
* GitHub 的 Gist 是什麼？
    * A : 可用來展示 code

# 在 GitHub 上顯示數學表達式
小小研究了一下，發現原來 GitHub 早期有原生支援 LaTex 與 MathJax，但因為[不易維護](https://goo.gl/fwnrfh)而取消這項功能，目前大概有這幾種方法能顯示數學表達式：

1. 轉換成圖片
    1. 透過 codecogs 提供的 [API](https://goo.gl/yoAG3B) 直接轉換成 gif 或 svg **(推薦)**
        * 圖片網址 : `http://latex.codecogs.com/<file_type>.latex?<equation>`
            * `<file_type>` 可為 gif 或 pdf
        * 範例 : `![a^2+b^2=c^2](http://latex.codecogs.com/svg.latex?a^2+b^2=c^2)`
        * 上面的程式碼顯示結果 : ![a^2+b^2=c^2](http://latex.codecogs.com/svg.latex?a^2+b^2=c^2)
    2. 直接將數學表達式轉換成圖片
        * [Online LaTeX Equation Editor](https://goo.gl/1icl5x)
    3. 將數學表達式轉換成向量的 svg 檔案 (不太清楚如何操作)
        * 優點 : 向量圖放大不會失真
        * [ipynb-examples/Typesetting Math Using MathJax.ipynb](https://goo.gl/6Zt5o8)
2. 讓使用者自行解決這個問題... XD
    1. 搭配 Chrome 擴充元件來顯示 mathjax
        * [下載](https://goo.gl/UTN63g) / [測試網站](https://goo.gl/zh2dzt)
        * 安裝後可直接測試下列程式碼是否有轉換成數學表達式
        * $$\sum_{i=0}^n i^2 = \frac{(n^2+n)(2n+1)}{6}$$
    2. 另外一個擴充元件也是新增對 KaTex 的支援，但不知道怎麼安裝...
        * [KaTeXify: WebExtension to add KaTeX to websites like GitHub and Co](https://github.com/FlorianFranzen/KaTeXify)
3. 直接向 GitHub 反映這個問題
    * [Contact GitHub](https://goo.gl/54QUW)
4. 山不轉路轉。棄用 GitHub, 轉換到 GitLab **(推薦)**
    * [數學表達式範例](https://goo.gl/iQhM18) / [兩者比較](https://goo.gl/XejTTO) / [官方文件(Math)](https://goo.gl/Ys8NEp)
    * 註 : GitLab 支援的是 LaTex 的子集 KaTex

# 在 GitHub 上架站 : [RawGit](http://rawgit.com)

剛剛試著要把視窗程式設計的 [Markdown Viewer](https://goo.gl/DyTq6L) 透過 RawGit 轉換成靜態網頁，但發現不論新舊版用瀏覽器都無法正常顯示，只有透過 electron 開啟才會正常顯示

目前已知 electron 是透過 node.js(server-side)，因此能使用 `require` 方法，但瀏覽器不支援 `require`，須改採 `<script src=""></script>`

問題 : 是否能在引用完 browserify 的 js 檔後，引用跨檔案的函數？
* 如下面 index.html 想引用 viewer2.js 內的 md2html 函數

原版 :
```html
<html>

<head>
    <!-- omitted -->
</head>

<body>
    <script>var viewer = require('./viewer');</script>
    <!-- omitted -->
    <script>document.onload = viewer.md2html();</script>
</body>

</html>
```

新版 : 
* 註 : 將 viewer.js 透過 browserify 轉換成 viewer2.js
```html
<html>

<head>
    <!-- omitted -->
</head>

<body>
    <script src="viewer2.js"></script>
    <!-- omitted -->
    <script>document.onload = md2html();</script>
</body>

</html>
```

會出現如下的錯誤訊息 :
```
index.html:127 Uncaught ReferenceError: md2html is not defined
    at index.html:127
```
* solution : viewer.js 內不採用 module.exports 方法，改成直接宣告函數即可
* 註 : 編輯完成仍然須透過 browserify 轉換
```js
// original :
var M = module.exports = {}
M.md2html = function() {
    // omitted
}

// new :
md2html() {
    //omitted
}
```
* [善用RawGit存取GitHub Raw File | 鍵盤自耕農](https://blog.ccjeng.com/2015/07/GitHub-RawGit-Raw-File.html)
* 成果 : [Markdown Viewer](https://goo.gl/oKk1xY)

# 雜記
* 儘管是引用同一資料夾的檔案，`require("./getDetails")`仍然需要加上`./`
* 如果是引用預設的模組或 npm 套件，則不需要加`./`
* 如果需要用到資料庫，須有正規化的觀念