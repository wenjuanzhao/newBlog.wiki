# 项目实现的功能
1、前台的展示

登录  注册  退出  分类信息(导航)  当前分类信息下的所有文章  所有文章的分页  阅读全文  每篇文章的评论展示 登陆了以后就可以发表评论  留言的分页  

2、后台的管理

管理员的登录  类别的管理（修改 删除 增加）  类别下文章的管理（增加 修改 删除）

# 使用到的框架
bodyParser  解析post请求数据
cookies     读写cookie
ejs         模板引擎
mongoose    操作mongodb数据库
markdown    语法解析  解析html

# 分块模块开发
前台显示模块   
## mian   /

/首页  

/view内容页

## API模块（ajax调用的接口）  /api

/首页

/register  游湖注册

/login   用户登录的接口


/comment   评论获取

/comment/post   评论提交

## 后台管理模块   /admin

/    首页

/category   用户列表

/category/add   分类添加

/category/edit   分类修改

/category/delete   分类删除

文章内容的管理

/article    内容列表

/article/add  内容增加

/article/edit  内容编辑

/article/delete   内容删除

评论管理

/comment   评论列表

/comment/delete   评论删除  