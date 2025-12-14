# Git
Git上传github仓库

找到想要上传的文件夹，右键更多选项，点击Git Bash Here
  教程： https://www.bilibili.com/video/BV1d6XVYqEuy?spm_id_from=333.788.videopod.sections&vd_source=fc93d8cbfd4fc49e9266ad3da5e71f6e

# 上传到仓库
##方法一：
1.git init    本地建仓库 → 让文件夹可被 Git 管理；  
2.git remote add origin 仓库链接http         git remote add绑定远程仓库  orign为别名可改为github或gitee  
3.git add *    *代表全部      暂存修改 → 把本地文件的变化「暂存」，准备提交；  
4.git commit -m "first commit"    "first commit"为注释  本地提交 → 把暂存的修改「永久保存」到本地仓库；  
5.git push origin master  把代码上传到origin仓库的master分支（master 是 Git 默认的主分支，新版 Git 也常用 main 作为主分支）    
##方法二：
SSH+秘钥
1.秘钥：ssh-keygen -t rsa -C "你的邮箱地址"
  id_rsa.pub：公钥，根据公钥地址寻找公钥，例：可通过type C:\Users\ASUS\.ssh\id_rsa.pub | clip直接复制到剪切板
  在github的seeting中添加SSH秘钥，绑定
2.将方法1中的git remote add origin 后改为SSH链接

#  把别人的代码下载到本地
git clone http...  
把远程代码拉去到本地    
git pull origin master    

# 分支切换
假设你现在开发新功能，新建了一个 dev 分支：  
1.本地创建并切换到 dev 分支：git checkout -b dev（新版 Git 也可以用 git switch -c dev）；  
2.改代码、暂存、提交：git add . → git commit -m "开发XX功能"；  
3.推送这个分支到远程：git push origin dev。  
这里「推送的分支」就是本地 dev 分支，目标是远程 origin 仓库的 dev 分支 —— 执行后，远程仓库就会新增 / 更新 dev 分支，其他人就能拉取这个分支的代码了。  

git branch 查看当前分支  

<img width="275" height="476" alt="image" src="https://github.com/user-attachments/assets/e6770925-1588-4464-bd4b-f88fc01231d9" />  

# 多人协作实例  
一个项目一般存在两个长期存在的分支：1.保存稳定代码的master分支  2.保存开发代码的develop分支。  
<img width="435" height="293" alt="image" src="https://github.com/user-attachments/assets/c763d3c4-287d-4d8e-866f-a881be15bf1c" />  
一般不能在这两个分支中直接修改，而是基于develop分支创建一个新的分支
  
1.git checkout develop  
2.git checkout -b dianzan  
3.git add *  
4.git commit -m "完成了点赞功能"  
5.git checkout develop  
6.git pull origin develop
7.git merge dianzan
8.git push origin develop


