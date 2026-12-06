
简介

本仓库记录了从零开始掌握版本控制的过程，包含本地 Git 操作、分支管理、 Pull Request 协作等基础练习，同时存放少量 Python / PHP / HTML 练习代码。

作者：THCZS
创建时间：2026-07-27
默认分支：main

文件说明
 
环境要求

Python 3.6 及以上
PHP 7.0 及以上（可选，仅运行  index.php  时需要）
任意现代浏览器（查看  play.html ）

运行方式

 
# 1. 克隆仓库到本地
git clone https://github.com/THCZS/test.git
cd test

# 2. 运行 Python 脚本
python3 his.py

# 3. 启动 PHP 内置服务器（可选）
php -S localhost:8000
 

浏览器打开  http://localhost:8000/index.php  即可查看 PHP 页面， 或直接双击  play.html  查看静态页面。

Git 工作流程

本项目采用「分支开发 + Pull Request 合并」的模式，标准流程如下：

 
# 1. 从 main 创建并切换到新分支
git checkout -b 分支名

# 2. 修改文件后查看改动
git status
git diff

# 3. 暂存并提交
git add .
git commit -m "简明描述本次改动"

# 4. 推送到远程仓库
git push -u origin 分支名

# 5. 在 GitHub 页面发起 Pull Request，审核无误后合并回 main
 

合并完成后可删除已用分支：

 
git branch -d 分支名                 # 删除本地分支
git push origin --delete 分支名      # 删除远程分支
 

学习进度

[x] 仓库初始化与首次提交
[x] 文件编辑与提交（README.md / his.py）
[x] 分支创建与合并（THCZS-patch-1）
[x] Pull Request 流程（PR #1）
[ ] 合并冲突的处理
[ ] 提交历史的整理（squash / rebase）
[ ] GitHub Actions 自动化
[ ] 版本标签（tag）管理

提交信息规范

提交说明应简洁说明「做了什么」，避免无意义的  o 、 test  等字样。 推荐格式：

 
<动词> <对象>：<补充说明>

示例：
新增 his.py 打印脚本
修复 README.md 拼写错误
更新 index.php 页面样式
 

注意事项

仓库为公开（public）状态，禁止提交任何密码、API Key、Token 或私钥；
代码推送前应先本地运行验证，确保可正常执行；
主分支  main  保持随时可运行状态，实验性改动请走独立分支