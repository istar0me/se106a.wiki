# Refactoring (重構)
* 上課的投影片 : [Refactoring Tips by Martin Fowler](https://www.slideshare.net/redigon/refactoring-1658371)
* 模組內的內聚力，模組間的耦合力 :
    * 好的程式 : 內聚力高、耦合力低
    * 內聚力(Cohesion) : 模組可以獨立使用，不太需要呼叫其他的模組
    * 耦合力(Coupling) : 程式間互相呼叫的情形
        * 最好的呼叫模式是星狀，最差的是義大利麵模式(代表寫得不好的程式，牽一髮而動全身)
* 適當的程式長度 : 剛好螢幕的一個頁面
* 重構還是需要寫測試檔
* 寫測試 -> 寫程式 -> 重構 -> 改測試 -> 改程式 -> 再重構
* 好的程式碼代表不需要看註解，單看程式本身即可瞭解它的作用
* [BOO入門/鴨子類別型 - 維基教科書，自由的教學讀本](https://zh.wikibooks.org/zh-tw/BOO%E5%85%A5%E9%96%80/%E9%B4%A8%E5%AD%90%E9%A1%9E%E5%88%A5%E5%9E%8B)
* 建議以聚合取代繼承
* 重構可能會讓程式執行較慢，但較好寫程式

### Method
* Extract Method
* Inline Method : 將原本的函數攤平
* Split Temporary Variable

# 雜記
* [上課影片](https://www.youtube.com/watch?v=CSBDYtk9A6E)
* 推薦 : [博客來-重構：改善既有程式的設計 (二版)](http://www.books.com.tw/products/0010411649)
* [istanbul](https://www.npmjs.com/package/istanbul) : 涵蓋度測試
* 期末專案評分關鍵不是寫的程式的好壞，而是有沒有使用到軟體工程的工具
* 寫完的程式碼是否有文件?
    * 如果程式碼內已經有可產生文件的註解，可使用 jsdoc
* 預設都是使用 GitHub 繳交專案

# Q&A
* Q : Windows 環境下不能直接用 `istanbul cover _mocha <test_file_path>` 來查看覆蓋率

```
$ istanbul cover _mocha test/getDetails.js
No coverage information was collected, exit without writing coverage information
C:\Users\lin\AppData\Roaming\npm\_mocha.CMD:1
(function (exports, require, module, __filename, __dirname) { @IF EXIST "%~dp0\node.exe" (
                                                              ^
SyntaxError: Invalid or unexpected token
    at createScript (vm.js:53:10)
    at Object.runInThisContext (vm.js:95:10)
    at Module._compile (module.js:543:28)
    at Object.Module._extensions..js (module.js:580:10)
    at Object.Module._extensions.(anonymous function) [as .js] (C:\Users\lin\AppData\Roaming\npm\node_modules\istanbul\lib\hook.js:109:37)
    at Module.load (module.js:488:32)
    at tryModuleLoad (module.js:447:12)
    at Function.Module._load (module.js:439:3)
    at Function.Module.runMain (module.js:605:10)
    at runFn (C:\Users\lin\AppData\Roaming\npm\node_modules\istanbul\lib\command\common\run-with-cover.js:122:16)
```
* A : `_mocha` 指令僅適用在非 Windows 環境下，若要在 Windows 環境下使用，需先安裝 mocha 到本機端再呼叫
* solution :
    1. `npm install mocha` : 將 mocha 安裝到本機端
    2. `istanbul cover node_modules/mocha/bin/_mocha -- <test_file_path>`
    3. 執行後看見下方內容，代表成功

```
getDetails
    金門大學
      √ getDetails.address('highWall')).to.equal('金大')
      √ getDetails.phone('highWall')).to.equal('0987487987')
      √ getDetails.open_hours('highWall')).to.equal('0~24')


  3 passing (25ms)

=============================================================================
Writing coverage object [C:\Users\lin\GD\1.Class\106-1\軟體工程\gmaps\coverage\coverage.json]
Writing coverage reports at [C:\Users\lin\GD\1.Class\106-1\軟體工程\gmaps\coverage]
=============================================================================

=============================== Coverage summary ===============================
Statements   : 100% ( 14/14 )
Branches     : 50% ( 3/6 )
Functions    : 100% ( 3/3 )
Lines        : 100% ( 14/14 )
================================================================================
```