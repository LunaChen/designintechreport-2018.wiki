# 2018 科技中的设计报告 翻译

利用GitHub合作进行翻译管理

（1）repository的区分：
* John Maeda发布的源repository - 发布给大众看到的版本：johnmaeda/designintechreport-2018
* John Maeda发布的源repository的中文branch - 中文版随后并入源文件的分支：feature／chinese
* 中文版的中心远程repository - 所有中文翻译最后并入的文件：LunaChen/designintechreport-2018-Chinese
* 你的工作的本地repository - clone或者download：LunaChen/designintechreport-2018-Chinese

（2）repository的工作关系为：
* 你的工作的本地repository --（Pull request - Merge)--> 
* 中文版的中心远程repository --(Pull request - Merge)--> 
* John Maeda发布的源repository的中文branch --(Merge)--> 
* John Maeda发布的源repository

（3）你的工作流程：
* 在你的工作的本地repository进行翻译（只有你自己可以看到）
* 翻译的部分觉得满意之后进行Pull request更新请求，表示你的这部分翻译希望可以提交到中文版的中心远程repository（luna就能看到）
* luna拿到pull request申请之后会进行文字的校对，如果没有问题或者修改完毕，更新会合并到中文版的中心远程repository（所有人在与远程文件同步后就能看到你的更新）

（4）你的工作准备流程：
* 下载LunaChen/designintechreport-2018-Chinese到你的本地文件夹
* 打开terminal输入：cd （拖入你的文件directory）回车
* 在terminal继续输入：npm install 回车 （等待安装）
* 在terminal继续输入：npm start 回车（等待服务器启动）
* 打开网页浏览器：输入在start之后里面显示的本地服务器地址 http://localhost:3000

（4）你的工作操作流程：
* 找到你本地的LunaChen/designintechreport-2018-Chinese文件
* 下载文本编辑器 https://www.sublimetext.com/
* 将文件夹拖拽到Sublime Text里面
* 找到designintechreport-2018-Chinese >  src > index.md 点击打开
* 在对应英文部分更新中文文本
* 打开网页浏览器看到本地服务器地址：刷新后应该可以看到你的做出的修改
* 输入#后面的数字跳转到不同页码
