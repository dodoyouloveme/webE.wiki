# 开发规约

## JSON
```
// 用户
user = {
	"userid" : '1',
	"username" : 'x-web',
	"password" : 'password',
	"user_description" : 'xdu',
	"register_date" : '2015-07-05 10:46:00'
}
// 笔记本
notebook = {
	"notebookid" : '1',
	"notebook_name" : 'default',
	"notebook_description" : 'default notebook',
	"create_date" : '2015-07-05 10:46:00',
	"change_date" : '2015-07-05 10:46:00'
}
// 笔记
note = {
	"noteid" : '1',
	"note_title" : 'title',
	"note_content" : 'content',
	"notebookid" : '1',
	"notebook_name" : 'default notebook',
	"username" : 'x-web',
	"create_date" : '2015-07-05 10:46:00',
	"change_date" : '2015-07-05 10:46:00'
}
// 笔记列表
notelist = {
	"noteid" : '1',
	"private" : false,
	"change_date" : '2015-07-05 10:46:00'
	"username" : 'x-web',
	'visits' : 1
}
```

## 功能及URL规则
* 主页
  * '/' (get)
  * 热门文章
  * 网站信息
* 登录
  * '/login' (post)
* 注册
  * '/register' (post)
* 笔记本
  * 添加笔记本 : '/notebook/create' (post)
  * 修改笔记本 : '/notebook/update/:notebookid' (post)
  * 删除笔记本 : '/notebook/delete/:notebookid' (get)
  * 查看笔记本 : '/notebook/read/:notebookid' (get)
* 笔记
  * 查看笔记 : '/note/read/:noteid' (get)
  * 添加笔记 : '/note/create/:notebookid' (post)
  * 修改笔记 : '/note/update/:notebookid/:noteid (post)
  * 删除笔记 : '/note/delete/:noteid' (get)