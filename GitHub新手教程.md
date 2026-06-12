# GitHub 新手教程

## 一、GitHub 是什么

GitHub 是一个代码托管平台，你可以把代码存到上面，别人可以看到、使用、提建议。
类似于代码版的"百度网盘"，但功能更强大。

---

## 二、网页上常用的功能

### 1. 仓库页面

打开 https://github.com/zb11111aaa-max/rag 你会看到：

- **Code / Issues / Pull requests** — 顶部标签页
- **README.md** — 项目说明，别人第一眼看到的
- **<> Code（绿色按钮）** — 点击可以复制仓库地址，用于克隆代码

### 2. Issues（问题追踪）

别人发现 Bug 或有建议，可以在这里提：

- 点 **New Issue**
- 写标题和描述
- 提交后你会收到通知

你也可以自己给自己提 Issue，记录要做的事。

### 3. Pull Requests（代码合并请求）

别人改了你的代码，想让你合并进来：

- 他先 **Fork** 你的仓库（复制一份到自己账号）
- 在自己的副本里改代码
- 点 **New Pull Request** 发给你
- 你审核后点 **Merge** 合并

### 4. Fork（复制项目）

别人点 **Fork**，会把你的项目复制到他自己的 GitHub 账号下。
他在自己的副本里随便改，不影响你的原项目。

### 5. Star（收藏）

别人觉得你的项目好，可以点 ⭐ 收藏，类似于"点赞"。

### 6. Watch（关注）

别人点 Watch 后，你仓库有任何更新他都会收到通知。

---

## 三、本地常用命令

### 查看状态

```bash
git status
```

查看哪些文件改了、哪些还没提交。

### 提交代码

```bash
git add .                    # 把所有修改加入暂存区
git commit -m "说明你改了什么" # 提交一个版本
```

### 推送到 GitHub

```bash
git push
```

把本地的提交推到 GitHub 上，别人就能看到了。

### 从 GitHub 拉取最新代码

```bash
git pull
```

如果别人改了代码，你用这个命令把最新版本拉到本地。

### 查看提交历史

```bash
git log --oneline
```

显示每次提交的编号和说明。

---

## 四、分支（Branch）

分支可以让你在不影响主线的情况下开发新功能。

### 查看所有分支

```bash
git branch
```

### 创建新分支

```bash
git checkout -b 新分支名
```

### 切换分支

```bash
git checkout 分支名
```

### 合并分支

```bash
git checkout main      # 先切回主分支
git merge 新分支名     # 把新分支的代码合并进来
```

### 删除分支

```bash
git branch -d 分支名
```

### 使用场景

```bash
# 你要加一个新功能
git checkout -b feature/add-search    # 创建分支
# ... 改代码 ...
git add .
git commit -m "添加搜索功能"
git checkout main                     # 切回主分支
git merge feature/add-search          # 合并
git push                              # 推送
```

---

## 五、常见场景

### 场景一：日常开发

```bash
# 早上开始工作
git pull                  # 拉最新代码

# 写代码...

# 写完一个功能
git add .
git commit -m "完成xxx功能"
git push
```

### 场景二：发现写错了，想撤销

```bash
# 撤销某个文件的修改（还没 git add）
git checkout -- 文件名

# 已经 git add 了，想撤回
git reset HEAD 文件名

# 已经 commit 了，想撤销这次提交（保留修改）
git reset --soft HEAD~1
```

### 场景三：想看某个文件以前的版本

```bash
git log --oneline main.py          # 查看这个文件的提交历史
git show 提交编号:main.py           # 查看那个版本的内容
git checkout 提交编号 -- main.py     # 把文件恢复到那个版本
```

### 场景四：别人提了 Issue，你想修复

```bash
# 1. 创建分支
git checkout -b fix/issue-1

# 2. 修复代码...

# 3. 提交
git add .
git commit -m "修复 #1: 描述问题"
git push

# 4. 去 GitHub 上提 Pull Request，关联 Issue
```

---

## 六、注意事项

| 事项 | 说明 |
|---|---|
| **不要提交敏感信息** | API Key、密码等放在 `.env` 里，不要提交 |
| **提交前先 pull** | 推代码前先拉最新版，避免冲突 |
| **写清楚 commit 说明** | 别写"改了一下"，写"修复登录页面的样式问题" |
| **小步提交** | 每完成一个小功能就提交一次，别攒一大堆 |
| **.gitignore 很重要** | 虚拟环境、IDE 配置等不要提交 |

---

## 七、常用网站

- GitHub 官网：https://github.com
- GitHub 文档：https://docs.github.com
- Git 教程（中文）：https://www.liaoxuefeng.com/wiki/896043488029600
