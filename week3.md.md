# 雜記
### [Linux 大老在想什麼？](https://www.ted.com/talks/linus_torvalds_the_mind_behind_linux?language=zh-tw)
* 寫程式不要太拘謹，可以穿著浴袍，但重點是對程式的熱愛
* 開放原始碼
    * 一開始還沒有開放原始碼的概念，僅覺得計畫有進展，你會想向他人炫耀你做的程式
    * 過程中會期待別人給的回饋

### [scrum v.s. kanban](https://www.youtube.com/watch?v=9Jgu1BlTlSc)
* scrum (PM主導)
    * 每兩週繳交一次進度給客戶
    * PM 決定這兩週要做什麼工作
    * 先決定好 backlog(積壓的工作)
* kanban
    * 只有有空閒的人，就把 backlog 丟給他

### lint
* defi. : perform static analysis of source code
* standardJS 為一套限制語法的套件(規則已被決定好了)
* JsHint 與 EsLint 可創建自定義規則來限制語法
* travis-CI 為執行持續整合(Continous Integration)測試的網站
    * 能與 GitHub 搭配
    * 須寫一個 travis.yml 檔案
    * 並在 package.json 描述要使用到的套件

### TDD v.s. BDD
* TDD : 給工程師看
* BDD : 給客戶看
    * 有 should, expect 語法
        * should 會覆蓋物件
    * 如 : chai

* GitHub flow ≠ Git flow

* 在 CSS 與 jQuery 中
    * `#` : id
    * . : class
    * (都沒加) : tag