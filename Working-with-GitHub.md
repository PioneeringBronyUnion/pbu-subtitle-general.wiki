# 如果你已经熟练使用 Git 和 GitHub……
那么你也许不想再去看后面的废话，但是还是请您注意以下事项。  
1. 创建 Repository 时请务必注意将 Repository 的所有人设置为 `PioneeringBronyUnion`。如果您的所有人列表里没有该选项，请联系 BronyDee 添加操作权限。  
2. 除非是在做发布前的最终审核，或者没有进行分人处理，否则请千万不要在 `master` 支线进行操作。  

# 前言  
为了解决日渐严重的 QQ 群文件管理问题和版本冲突问题，管理组决定对利用 GitHub 版本控制进行试点。特编著本说明。  

# 开始之前
1. 阅读 [GitHub Hello World] (https://guides.github.com/activities/hello-world/) 和 [Fadeoc Khaos 的回答](http://www.zhihu.com/question/20070065/answer/30521531)并理解 Repository、Branch、Commit 和 Pull 的具体含义和作用。
2. 确保已正确注册 GitHub 账号并已获得 Pioneering Brony United 组织的邀请邮件，并且可以在组织内创建 Repository。  
3. 安装 [GitHub Desktop] (https://desktop.github.com)，登录，并完成初始设置 (提交者信息设置，若遇到“未发现本地Git仓库设置”错误，请单击 ”Skip” )。  
4. 将 `PioneeringBronyUnion/pbu-subtitle-general` clone 到本地。(请不要将其放置在桌面。通常，为了方便整理文件，我推荐将文件放置在`X:\Documents\PBU Workspace`。)  
5. 安装 `pbu-subtitle-general/Fonts` 下的所有字体，并且将 `pbu-subtitle-general/Style_Sheet/Style_Sheet.ass` 内定义的样式导入到 Aegisub 样式库。

# 创建项目 (开锅)
在 GitHub 上，项目使用 Repository 来描述。可以在线创建 Repository，也可以使用 GitHub 客户端来创建 Repository。
  
### 在线创建 Repository
在线创建 Repository 非常简单，在 Organization Profile 页面点击 New Repository 即可。  
**请务必注意，创建 Repository 前，请确保 Owner 为 `PioneeringBronyUnited` 。以个人名义创建 Repository 将无法使组员参与到翻译中。**

输入 Repository Name (项目名称)、Description (项目描述)，并选择适当的协议 (GNU General Public License v3.0) 后，单击 Create repository。

### 利用 GitHub 客户端创建 Repository
打开 GitHub 客户端，单击左上角的 “+” 图标。选择 Create，输入项目名称 (Name) 和 Local path (项目存储路径)，然后单击 Create repository。完成后，点击右上角 Publish 图标，填写 Description (描述) 后，更改 Owner 为 `PioneeringBronyUnion`，然后单击 Publish 将此 Repository 提交至 GitHub。  

# 创建分支 (分锅)  
利用 Git 的分支功能，可以方便的对任务进行分支处理，而不会造成版本冲突。  

### 在线创建分支
找到 Branch 按钮，输入 Branch 名后按回车键即可创建新 Branch。![查看示例] (https://guides.github.com/activities/hello-world/readme-edits.gif)

### 利用 GitHub 客户端创建分支
单击左上角的 “分支” 图标即可创建新 Branch。创建完成后，请单击右上角的 “Sync” ，将更改同步到 GitHub 上。  

# 将 Repository 中的文件下载到本地
# 编辑并提交文件 (填锅)
编辑文件是 GitHub 的基本功能。**在编辑前，请务必确保已在正确的分支内。如果是分锅的文件，请务必不要在 `master` 分支进行操作，以防止出现版本冲突。``  
### 在线编辑文件
文本类型的文件 (例如 *.txt、*.md、*.sh、*.bat) 可以进行在线编辑。只需要单击文件名打开文件预览，然后单击右侧的 “铅笔” 图标即可打开编辑框。若要保存编辑，请填写 Commit Summary (更改原因) 后，单击 Commit changes 提交更改。![查看示例] (https://guides.github.com/activities/hello-world/commit.png)

### 使用客户端编辑并提交文件
在编辑文件之前，首先需要将 GitHub 下项目的所有文件 clone 到本地