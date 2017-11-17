# 雜記
* 記得到 otrak 資料夾輸入 `npm install`，安裝所需要的套件
    * 註：若要安裝 package.json 檔案中的 devDependencies，需輸入`npm install --dev`
* 須統一的項目
    * 用哪種風格(TDD or BDD)與函式庫(chai等)要事先規定(統一規定)
    * 也要統一是否要使用 GitHub
* package.json 描述專案的名稱、版本、所需的套件等
    * package.json 中的因為有輸入`"test": "mocha"`，因此在cmd中輸入`npm test`(指向mocha), `mocha`皆可執行測試
        * 若只要測試其中一個程式，可以輸入`mocha <path>`，如`mocha test/loginTest.js`
    * 若要執行`try`的 script ，必須要輸入`npm run-script try`或`npm run try` (`npm run-script <script name>`)
    * (註:`npm test`為特別的例子，不用輸入`npm run-sript test`
    * 儘管 otrak 中的 package.json 內有放 license，一般建議還是要額外新增一個 license 檔案
    
    
```
    "scripts": {
    "test": "mocha",
    "try": "mocha"
  }
    "license": "MIT"
```

* otrak 的主程式為 model.js
* 軟體工程架構 : model view controller, MVC
    * model : 
    * view : 前端顯示的部分
    * controller : 結合 model 與 view
* 盡量把程式寫到模組內，方便合作
    * 通常 PM 控管主模組，然後每個人分工寫其中一個模組
    * otrak 中的主模組為 model.js，子模組為 database.js 與 gps.js
    * 模組內若有還沒做的 method，可以在裡面加入 `throw Error`，直接報錯(代表還沒寫)
* 程式還沒寫怎麼先測試?
    * 先寫模擬所需要的東西(mock.js)
    * mock.js : 偽物件, 先將所需要的東西蒐集起來
* node.js 中的能使用記憶體資料庫不大
    * 一般建議使用額外的套件(radius)
    * 但儘做測試時還沒關係
* 單元測試 -> 整合測試
* PM 要提前做下一個期程的測試，並先分配下一個期程要開發的部分(sprial)
* .travis.yml 為 travis 的__檔案
* 兩個人一組，共同開發測試
    * 建議弄兩個題目，每個人都可以當一個主題的 PM，互相監督

# 問題
* Q1 : 儘管 package.json 檔案中有寫 `"script":{"test":"mocha"}`，雖然 cmd 中輸入 mocha 可以使用，但輸入 test 卻不能使用？
* A1 : 已在上方 package.json 中解釋

# 作業
* 流程
    * 先用自然語言寫出來
    * 列出所需要的功能
    * 若確定好功能，再開始寫函數
* 組長 : 寫好 use case
* 成員 : 這週還沒有工作
* 下周要選擇要用 Git flow(沒有pull request) or GitHub flow
    * Git flow
        * ![](media/Screen-shot-2009-12-24-at-11.32.03.png)
        * 適合較嚴謹的分工
    * GitHub flow
        * Fork master 版本
        * branch 一個新分支(不在master開發)
        * 開發到一個段落後，再 pull reqeust 到 master
        * 對方可能會請求修正，若沒問題可能會接受 merge