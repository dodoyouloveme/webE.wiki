# Web应用建模
## 一.项目简介
    Messnote's main function is to filter the content of web pages.In addition, it supports to manage notes of the page and add related notes we can refer to, save the useful informationg you get from the Internet. The whole project is divided into the following steps, analysising, designing, coding and testing.
## 二.针对项目的建模
### 1.功能需求建模
      1.1用例图（角色和用例）
         所有用户包括笔记的作者,系统管理人，每个用户都有login , register,comment,search note,browse note的基本功能；
         作者：制作笔记并提交,增删改查笔记。
         系统管理人:网页处理，维护系统，发布信息，更新功能。
         用例图如下：
![用例图](https://github.com/AllaseYo33/uml/blob/master/usecase.png)
      
      1.2活动图（制作笔记过程）
         通过uml activity进行精化建模
         活动图如下：
![活动图](https://github.com/AllaseYo33/uml/blob/master/activity.png)
### 2.内容建模
      2.1类图
         内容的结构方面：主要有以下几个类：笔记，分类，用户，评论，收藏，关注；
         类图如下：
![类图](https://github.com/AllaseYo33/uml/blob/master/class.png)

      2.2状态图
         内容的行为方面：根据Web应用的类型和复杂程度建模
         状态图如下：
![状态图](https://github.com/AllaseYo33/uml/blob/master/state.png)
###3.展示建模
     3.1序列图
        下面主要展示动态交互建模
        序列图如下：
![序列图](https://github.com/AllaseYo33/uml/blob/master/sequence.JPG)
            