# What is the software lifecycle?
From Barry Bohem
* What should I do next?
* How long hsould I do it for?
* Sequence of decisions that determine the history of your software
* There are many ways in which you can make these decisions
* It is important to understand which models are good for which situations
* small projects are usually appropriate for agile
* larger projects may require a more rigorous approach
* criticality of the software also plays an important role when choosing a model
* And so deos the expected variability in the requirements

# Requirement Engineering
> RE is the process of establishing the needs of skateholders that are to be saved by software

![](media/20170922_103557.png)
* Process
    * elicitation (引出) : the collection of requirements from skateholder and other sources and can be done in a variety of ways
    * analysis
    * specification
    * validation
    * management
* 過程通常為迭代式(iteration)，而非是線性(lineral)

# Apache 2.0 v.s. MIT
* Apache 2.0 : 
    * react.js 用 apache 2.0
* MIT : 相較於 Apache 2.0 更自由

# node.js 中的測試框架
* TDD, Test-Driven Development
    * defi. : 還沒寫程式前先寫測試
    * e.g. : mocha (有誤?)
    * 特色 : 有 Bug 及早除掉
* BDD, Behavior-Driven Development
    * 特色 : 使用讓客戶比較容易看得懂的語法
    * e.g. : chai

# Standard.js
* 會檢查 code ，可用來統一格式
* 空格統一為 2 個
* funcion() {} 後面的 curly braces 不可省略
* 結尾不可有多餘的空格
* 安裝過程：...

* Eslint : 忽略某些語法規定
* [Configurating ESlint](http://eslint.cn/docs/user-guide/configuring)

# Git flow
* 組長建立一個 develop branch
* 為每個組員分別建立一個功能的 branch
* 再把適合的功能 merge 到 master branch
* master branch : 目前主要開發的分支
    * 主要開發時還是 fork master branch
* release branch : 釋出的分支
* 參考
    * 官方(推薦) ： [Understanding the GitHub Flow
](https://guides.github.com/introduction/flow/)
    * 部落格 : [Git flow 開發流程
](https://ihower.tw/blog/archives/5140)

# 雜記
* 快速原型
    * 等全部東西都載好需要花太多時間，可以先把東西寫死，加快初期開發效率
    * 如 : 若要用後端需要用 SQL, mongodb 等模組寫，這樣會太麻煩，初期可以先寫一個在檔案內的 json
* javascript 中的 `%j`
* `git commit -all` 縮寫為 `git commit -A`
* `npm install` 縮寫為 `npm i`
* 把 gitignore 的檔案儲存為 `.gitignore`