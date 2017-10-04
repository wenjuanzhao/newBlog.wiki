# 报错  当前的origins已经存在
git remote add origin https://github.com/wenjuanzhao/git.git 

这一定是使用https的格式网址，绝对不能使用@类型的额 

关联本地和远程仓库 

如果有 fatal:remote origin already exists.这个错误使用 

使用这个命令 git remote remove origin 

# 使用git名令提交的时候忽略modules文件夹
1、在需要创建 .gitignore 文件的文件夹, 右键选择Git Bash 进入命令行，进入项目所在目录。

2、输入 touch .gitignore ，生成“.gitignore”文件。

3、在”.gitignore” 文件里输入你要忽略的文件夹及其文件就可以了。（注意格式）

我的 .gitignore：

.deploy_git/
node_modules/
public/