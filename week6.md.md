* 沒有測試就沒有軟體工程
* mocha 也能在瀏覽器裡面跑，但一般不建議用mocha，如果要測試前端瀏覽器建議使用PhantomJS
* headless browser : 沒有 GUI 的瀏覽器，能夠測試
    * PhantomJS 比較複雜，建議可以採用 Google 所開發的 puppeteer
        * 也能用來測試 Server
    * SuperTest : 沒有整合瀏覽器的類型
* koa 為 express 的新版
* jQuery 擅長抓瀏覽器中的物件(但也可以單純用javascript中的queryselector)
* Cheerio :
* 不建議第一次的題目包含 UI
* 作業 : 先寫好package.json，裡面要包含test要執行什麼檔案，寫.travis.yml，丟到travis.ci並測試
* `cat package.json` : 顯示`package.json`的原始碼?
* `npm install --dev` : install devDependencies
* nvm : 能快速切換不同的 node.js 版本測試
* pm 要用持續整合的網站(如travis.ci)
* travis.ci上遇到的問題
    * solution : 在 `.travis.yml` 檔案中新增 `before_script: chmod 0777 ./node_modules/.bin/mocha`
    * 參照：[node.js - Permission denied when running npm test via mocha on Travis-CI - Stack Overflow](https://stackoverflow.com/questions/24364361/permission-denied-when-running-npm-test-via-mocha-on-travis-ci/30141673#30141673)
    * 錯誤訊息
```
npm ERR! Test failed.  See above for more details.
The command "npm test" exited with 1.
Done. Your build exited with 1.
```
