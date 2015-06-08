# **Messnote** Web应用建模
* [项目简介](#项目简介)
* [应用建模](#应用建模)
  * [1.功能需求建模](#1.功能需求建模)
    * [1.1 用例图](#1.1 用例图)
    * [1.2 活动图](#1.2 活动图)
  * [2.内容建模](#2.内容建模)
    * [2.1 类图](#2.1 类图)
    * [2.2 状态图](#2.2 状态图)
  * [3.展示建模](#3.展示建模) 
    * [3.1 序列图](#3.1 序列图)

## 项目简介
**Messnote**的主要功能是网页内容过滤提取，另外还支持笔记的管理和获取网页内容的编辑等功能，为我们保存网络上的有价值的资源和信息。  
## 应用建模
### 1.功能需求建模
      1.1 用例图（角色和用例）
         所有用户包括笔记的作者,系统管理人，每个用户都有login , register,comment,search note,browse note的基本功能；
         作者：制作笔记并提交,增删改查笔记。
         系统管理人:网页处理，维护系统，发布信息，更新功能。
         用例图如下：
![用例图](https://github.com/AllaseYo33/uml/blob/master/usecase.png)
      
      1.2 活动图（制作笔记过程）
         通过uml activity进行精化建模
         活动图如下：
![活动图](https://github.com/AllaseYo33/uml/blob/master/activity.png)
### 2.内容建模
      2.1 类图
         内容的结构方面：主要有以下几个类：笔记，分类，用户，评论，收藏，关注；
         类图如下：
![类图](https://github.com/AllaseYo33/uml/blob/master/class.png)

      2.2 状态图
         内容的行为方面：根据Web应用的类型和复杂程度建模
         状态图如下：
![状态图](https://github.com/AllaseYo33/uml/blob/master/state.png)
###3.展示建模
     3.1 序列图
        下面主要展示动态交互建模
        序列图如下：
![序列图](https://github.com/AllaseYo33/uml/blob/master/sequence.JPG)
            