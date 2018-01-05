# P1L1 Introduction and Overview
# 什麼是軟體工程？
* In a nutshell, the art and method to create a large software.

# 軟體工程的訓練
![](media/20170916_194623.png)
* methodology(方法論)
* technique(技巧)
* tools(工具)
* fits budget(符合預算)

# The software crisis
* 從美國1960年代開始
* 原因：
    * rising demand for software
    * hardware -> software
    * development effort is increasing
    ![](media/20170916_200525.png)
        * programming effort : 一人可完成
        * software engineering effort : 需多人分工合作
    * slow developer's productivity growth
    ![](media/20170916_200743.png)

# Study of 9 software developement contracts
![](media/20170916_201429.png)
* 可以看出寫出一個成功的程式不簡單

# Software development
![](media/20170916_202131.png)
* software process : abstract idea -> concrete system
* but the process is too big, we need to break down into several systematic and formal steps.

# Software Process
![](media/20170916_202414.png)
1. waterfall
    * go from one phase to the another in the same way
    * 一步接著一步，遵守嚴謹流程
2. evolutionary prototyping
    * start with an initial prototype and evolve it based on the feedback from the customer
    * 相對於waterfall，演化會隨狀況調整
3. RUP/USP
    * Rational Unified Process, RUP 統一軟體開發過程
    * Unified Softaware Process, USP
    * more formal process
    * heavily use of UML
4. agile(敏捷)
    * sacrifice the discipline a little bit, to be more flexible and able to encounter changes

# Quiz:專業的軟體工程師一天寫幾行程式？
![](media/20170916_204244.png)
* When we developing a system, writing code is not the only thing
* Coding is only one phase in the software

# Software Phases
![](media/20170916_204507.png)
1. Requirement Engineering
    * talk to customer and skateholder(持股者), whoever we build the software for.
    * try to understand what kind of system we want to build
    * 需求分析先不用考慮技術
2. Design
    * high-level strcuture(more detailed)
    * 把需求寫成自然語言(如中文)的usecase，不要先寫程式
        * usecase轉換成程式：
        * 名詞：物件
        * 動詞：物件的方法(函數)
        * 形容詞：欄位
    * 要有實用性，並與競品做出差異性與區隔
3. Implementation
    * coding
4. Verification and Validation(驗證)
    * make sure the code behaviored as intended
5. Maintenance
    * add new functionality
    * fix bug
    * responding to problems that were reported from the field after we released the software (向使用者的錯誤做出回應)

# Tools of the trade
![](media/20170916_205945.png)
* 有了工具，可以把開發者的生產力提高到接近程式的複雜程度
* development : punch card -> IDEs
* language : machine code -> high-level languages
* debugging : print lines -> symbolic debuggers
![](media/20170916_210459.png)
* IDE
    * integrated development environment, IDE
    * write, compile, run, debug and test your code
* VCS(git)
    * save, restore and check the differences versions of the code
* coverage and verification tools
    * It can help during testing

# 軟體開發流程
* Model
* Requirement
* Analysis
* Implementation
* Testing
* Release

* 要找對人，找有相關能力的人

# 雜記
* 如果帳號內有多個organization，Fork時會詢問要選擇哪一個
* Markdown的圖片格式：`![placeholder](photo_url)`
    * photo_url中間不能有空格，且須加上副檔名
* KeJyun學習日誌: [在github建立靜態網站](http://blog.kejyun.com/2013/06/Build-Web-Page-On-Github.html)
    * [自己搭建的 GitHub Page](https://istar0me.github.io/se106a/)
* 老師講解[alltracking](https://github.com/cccnqu/alltracking/wiki)的GitHub project