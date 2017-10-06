# What is the software lifecycle?
From Barry Bohem
* What should I do next?
* How long should I do it for?
* Sequence of decisions that determine the history of your software
* There are many ways in which you can make these decisions
* It is important to understand which models are good for which situations
* approach choosing
    * small projects are usually appropriate for agile
    * larger projects may require a more rigorous approach
* criticality(危急程度) of the software also plays an important role when choosing a model
* And so does the expected variability(可變性) in the requirements

# Requirement Engineering
> RE is the process of establishing the needs of skateholders that are to be saved by software

![](media/20170922_103557.png)
* Process
    * elicitation (引出) : the collection of requirements from skateholder and other sources and can be done in a variety of ways
    * analysis
    * specification
    * validation
    * management
* 過程通常為迭代式(iteration)，而非是線性(linear)

# Design
> Software design is the phase where the software requirements are analyzed in order to produce a description of internal structrue and organization of the system

![](media/20170923_212508.png)

* High level -> Low level (top down)
* Design Activities -> Design Products

# Implementation
> Implementation phase what we do is takeing care of realizing the design of the system that we just created and create an actual software system

### Four principles
![](media/20170923_213743.png)
1. Reduction of complexity
2. Anticipation of diversity : 考慮軟體會隨著時間改變，而要預測可能會演化的結果
3. Structing for validation (desgin for testability)
    * easily testable
4. use of (external) standards
    * e.g. coding standard, naming standard

# Verfication and Validation
> aims to check that the software system meets its specification and fulfills its intended purpose

![](media/20170923_220934.png)
* 雖然兩者中文皆譯成驗證，但意義不同
* Validation : did we build the right system?
    * meet the requirement/specification
* Verification : did we build the system right?
    * fulfuills its intended purpose
    * performed at different levels
        * Unit level : test the individual units
        * Integration level : test the interaction between the different units
        * System testing : test the system at whole
            * we will apply validation and other testing techiques (stress testing or robustness testing)

# Maintenance
![](media/20170923_221752.png)
### Three kind of maintenance activities:
* Corrective maintenance(校正維護) : eliminate problems with the code (fix bug)
* Perfective maintenance(完善性維護) : add features, make it more efficient
* Adaptive maintence(適應維護) : take of environment changes

除了上述的維護，發布新版本時必須注意迴歸測試
* Regression testing(迴歸測試) : 測試修改好的新版本有無問題，避免發布新版本後還要重發修正版

# Softawre Process/Lifecycle Model
![](media/20170924_151129.png)
1. Determine the order
    * What should we do next?
2. Establish the transition criteria(標準)
    * How long should we continue to do it for each activity?
### We are introducing 5 common models:
1. waterfall
2. spiral(螺旋)
3. Evolutionary prototyping
4. Rational Unified Process, RUP
5. Agile

# Waterfall Process
![](media/20170924_152656.png)
* Suitable for the domain is well known and the technologies involved are well understood
* Pros : find errors early
* Cons : not flexible

# Spiral(螺旋) Process
![](media/20170924_152711.png)
* incremental risk-oriented lifecycle model
* 4 main phases :
    1. determine objectives(目標)
    2. identify and resolve risk
    3. development and tests
    4. plan the next iteration
* Pros :
    * risk reduction : extensive(廣泛的) risk analysis does reduce the chances of the project to fail
    * funcionality can be added
    * software produce early
* Cons : 
    * need specific expertise(專業知識)
    * highly dependent on(取決於) risk analysis
    * complex

# Evolutionary Prototyping Process
![](media/20170924_163201.png)
* 4 phases :
    1. initial concept
    2. design and implement initial prototype
    3. refine prototype until acceptable
    4. complete and realease prototype
* the system is continually refined and rebuild
* ideal process when not all requirements are well understood
* Pros :
    * immediate feedback
* Cons :
    * Difficult to plan

# Rational Unified Process, RUP
![](media/20170924_164001.png)
* based on UML
* worked in an iterative way : it perform different iterations, each iteration performs four phases
* 4 phases :
    1. inception(起初)
        * what is the scope of the work/project?
        * what is the domain?
        * perform initial cost and budget estimates
    2. elaboration(細化)
        * focus on the domain analysis
        * define the basic architcture
        * most of analysis and design happens
    3. construction
        * the bulk of development actually occurs
        * most of implementation happens
    4. transistion
        * phase where the system : development -> production
        * most of deployment

# Agile Process
![](media/20170924_172037.png)
* based on highly iterative and incremental development
* Test Driven Development, TDD
    1. RED (fail) : wrtie a test that fails
        * write **test case** that encode requirements
        * haven't writen code yet
    2. GREEN (pass) : make only enoygh code for it to pass
    3. Refactor : improve code quality
        * make it more readable, maintainable

# Choosing a Model
* crucial than any other major planning decision
![](media/20170924_173321.png)

### Consideration Factors
1. Requirements understanding
2. Expected lifetime
3. Risk
    * Do we know the domain very well?
    * Do we know exactly the techonologies involved?
    * true -> traditional ; false -> agile, flexiable
4. Schedule constraints (time & resources)
5. Interaction with management/customers
    * 只有需與客戶持續性互動的產品需要此過程
    * 若沒有這層互動關係，只需要處理initial phase, some checking points
    * 顧客難以親近(inaccessible)，應先遵守流程再考慮顧客的時間
6. Expertise
    * Do we have people that know the technologies we're using?
    * Do we know people that know specific kind or process?

# Quiz : Choosing a model
![](media/20170924_175222.png)

### Q1
* Why?
    * It's a context that where requirements are usually well understood
    * It's a system that we don't expect requirements to change dramatically over time

### Q2
* Both spiral and evolutionary prototyping model will work(兩個答案都對)

# Lifecycle Documents
![](media/20170924_175856.png)
* Documenting the activities carried out during the different phases
* The document we produce are used to :
    * communicative details of the software systems
    * difference the colors, ensure the correct implementation
    * facilitate maintenance
    * ...
* [Standardized document](https://www.udacity.com/wiki/sdp/projects#!#docs)
    * heavyweight : provided by IEEE
    * lightweight : provided by the teachers

# Classic Mistakes: People
![](media/20170929_095959.png)
* heroics(英雄事蹟) : 一人做全部的事
* work environment
* People management : lack of leadership, or leadership is exercised using the wrong means in the wrong way
    * e.g. adding people to a project that is behind schedule

# Classic Mistakes: Process
![](media/20170929_101932.png)
* Scheduling issues : without a realistic schedule, have an overly optimistic schedule
* Planning issues
* (Unforeseen) Failures

# Classic Mistakes: Product
![](media/20170929_102619.png)
* Gold plating of requirements : have more requirements than they actually need
* Feature creep : Adding more and more features that were not initialized planned
* Research ≠ Development

# Classic Mistakes : Technology
* Silver-bullet syndrome : the situation where there is too much reliance on the advertised benefits of some previously unused technology
    * we cannot expect technology alone to solve our software development issues
* switching tools in the middle of a project : it has a steep learning curve
* No version control



<hr>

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