# SHARK-Echelon 电控梯队 GitHub 零基础配置与代码上传指南

欢迎加入 **SHARK-Echelon** 电控梯队代码托管组织！本指南面向零基础、尚未配置过 Git / GitHub 的队员，按以下 **5 个步骤** 操作即可完成环境配置与代码上传（全程约 10 分钟）。

## 组织核心仓库

| 仓库 | 说明 | 地址 |
| :--- | :--- | :--- |
| **BasicFramework_F4** | STM32F407 电控基础框架 | https://github.com/SHARK-Echelon/BasicFramework_F4 |
| **BasicFramework_H7** | STM32H723 电控基础框架 | https://github.com/SHARK-Echelon/BasicFramework_H7 |

---

## 第一步：注册 GitHub 账号并加入组织

1. 访问 https://github.com 点击右上角 **Sign up** 注册账号（建议使用常用邮箱，如 QQ 邮箱）。
2. 注册完成后，将你的 **GitHub 用户名**（主页链接 `github.com/xxx` 中的 `xxx`）发给学长/负责人。
3. 收到邀请后，打开注册邮箱点击 **Join @SHARK-Echelon**，或直接打开 https://github.com/SHARK-Echelon 点击页面顶部的 **Accept invitation** 同意加入。

> [!IMPORTANT]
> 必须先同意加入组织（Accept invitation），后续才拥有向组织仓库推送代码的权限。

---

## 第二步：安装 Git（Windows）

1. 打开下载页面：https://git-scm.com/downloads/win ，下载 **64-bit Git for Windows Setup**。
2. 双击安装包，**保持默认选项一路点击 Next 直到 Install 完成**（不要取消默认的 `Git Credential Manager`，后续浏览器一键授权登录依赖它）。
3. 验证安装：在桌面空白处**右键** → **Open Git Bash here**（Win11 需先点击“显示更多选项”），输入：
   ```bash
   git --version
   ```
   能显示版本号（例如 `git version 2.xx.x`）即表示安装成功。

---

## 第三步：首次全局配置（只需执行一次）

打开 **Git Bash**，将下面两行中的内容替换为你的个人信息后回车执行：

```bash
git config --global user.name "你的GitHub用户名"
git config --global user.email "你的GitHub注册邮箱"
```

### 网络与代理配置

- 如果能够正常访问并克隆 GitHub，可跳过代理配置。
- 如果开启了代理软件（如 Clash / v2rayN），查看软件中的**本地端口号**（常见如 `7890`、`7897`、`10809`），替换为实际端口后执行：
  ```bash
  git config --global http.proxy http://127.0.0.1:7897
  git config --global https.proxy http://127.0.0.1:7897
  ```
- 如果之后关闭代理导致 Git 报错 `Failed to connect to 127.0.0.1`，执行以下命令取消代理即可：
  ```bash
  git config --global --unset http.proxy
  git config --global --unset https.proxy
  ```

---

## 第四步：上传代码（按你的情况二选一）

---

### 情况 A：基于梯队基础框架开发（F4 / H7 模板）

#### 1. 克隆基础框架到本地

在存放代码的目录（**路径不要包含中文**，例如 `D:\RM`）空白处右键 → **Open Git Bash here**，执行其中一条命令：

- 下载 F4 框架：
  ```bash
  git clone https://github.com/SHARK-Echelon/BasicFramework_F4.git
  ```
- 下载 H7 框架：
  ```bash
  git clone https://github.com/SHARK-Echelon/BasicFramework_H7.git
  ```

#### 2. 创建并切换到你自己的开发分支

> [!WARNING]
> **严禁直接向 `main` 分支推送代码或使用 `git push -f`！** `main` 分支作为梯队稳定模板，每位队员统一在自己的分支上开发和提交。

在 Git Bash 中进入下载好的文件夹，并新建个人分支（建议命名格式：`姓名拼音-任务名`，例如 `zhangsan-gimbal`）：

```bash
cd BasicFramework_F4
git checkout -b zhangsan-gimbal
```

#### 3. 提交并上传代码（两种方式任选其一）

**方式一：命令行上传（推荐）**

在项目目录打开 Git Bash（或 VSCode 终端）执行：

```bash
# 1. 添加所有改动
git add .

# 2. 提交到本地并写清楚修改内容
git commit -m "feat: 完成云台双环PID调参"

# 3. 推送个人分支到 GitHub（把分支名换成你刚才建的）
git push -u origin zhangsan-gimbal
```

> [!TIP]
> **首次执行 `git push` 会弹出 GitHub 登录窗口**：点击 **Sign in with your browser** → 在浏览器中点击绿色按钮 **Authorize git-ecosystem** 完成授权即可，之后再推送无需重复登录。

后续在同一分支继续修改上传，只需执行：
```bash
git add .
git commit -m "本次修改说明"
git push
```

**方式二：VSCode 图形界面上传**

1. 用 VSCode 打开 clone 下来的项目文件夹。
2. 确认左下角显示的是**你自己的分支**（若仍是 `main`，点击左下角分支名 → **Create new branch** 新建个人分支）。
3. 点击左侧栏 **源代码管理图标（快捷键 `Ctrl + Shift + G`）**。
4. 在顶部输入框填写本次修改说明（例如 `feat: 新增云台控制代码`）。
5. 点击 **提交（Commit）**（若弹窗提示“是否自动暂存更改”，点击 **是 / Always**）。
6. 提交完成后点击 **发布分支（Publish Branch）** 或 **同步更改（Sync Changes）** 即可上传。

#### 4. 确认上传成功

打开对应仓库页面（如 https://github.com/SHARK-Echelon/BasicFramework_F4 ），点击左上角分支下拉框（默认显示 `main`），能看到你的分支和提交记录即表示上传成功。

---

### 情况 B：上传自己本地已写好的独立代码（新建个人/任务仓库）

如果你自己本地已经写好了工程（例如单片机作业、Keil 工程、模块测试代码等），可以按以下步骤上传到组织：

#### 1. 在组织下新建一个空仓库
1. 打开组织主页 https://github.com/SHARK-Echelon ，点击绿色按钮 **New**（或 **New repository**）。
2. **Repository name（仓库名）** 建议按规范命名，方便区分是谁的代码，例如：`zhangsan-can-motor` 或 `26-zhangsan-task1`（仅支持英文字母、数字和 `-`）。
3. 可见性按负责人要求选择 **Public** 或 **Private**。
4. **不要勾选** `Add a README file` / `.gitignore` / `license`（保持完全空仓库，避免冲突），点击 **Create repository**。
5. 创建后会看到仓库地址，例如：`https://github.com/SHARK-Echelon/你的仓库名.git`。

#### 2. 添加 `.gitignore`（防止把编译垃圾文件传上去）
如果项目根目录还没有 `.gitignore` 文件，建议新建一个名为 `.gitignore` 的文件，贴入以下常用嵌入式忽略规则：
```gitignore
build/
Objects/
Listings/
DebugConfig/
*.o
*.d
*.crf
*.axf
*.elf
*.hex
*.bin
*.map
*.lnp
*.uvguix.*
*.jdebug*
```

#### 3. 将本地代码推送到新建的仓库

**方式一：命令行上传（推荐）**

进入你自己的代码文件夹 → 空白处右键 **Open Git Bash here**，依次执行（把最后两行里的仓库名换成你刚建的）：

```bash
git init -b main
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/SHARK-Echelon/你的仓库名.git
git push -u origin main
```

> [!TIP]
> - 首次 `git push` 会弹出浏览器登录授权窗口，点 **Sign in with your browser** → **Authorize** 即可。
> - 之后代码有更新，只需在项目目录执行 `git add .` → `git commit -m "修改说明"` → `git push`。

**方式二：网页直接拖拽上传（仅适合文件很少的临时作业）**

如果只有几个 `.c`/`.h` 文件且还没来得及装 Git：在新建好的空仓库页面点击 **uploading an existing file**，把源码文件拖进去，写一句说明后点击 **Commit changes** 即可（注意不要拖 `build/`、`Objects/` 等编译目录）。

---

## 第五步：协作规范与常见报错排查

### 必须注意的 3 件事
1. **不要删除 `.gitignore`**：仓库已自动屏蔽 `build/`、`*.o`、`*.elf`、`*.jdebug*` 等编译与调试临时文件，切勿强行上传编译产物。
2. **不要直接改 `main` 分支**：所有个人作业和调试都在自己的分支完成；如需合入主框架，请在 GitHub 网页发起 **Pull Request**。
3. **Commit 信息写清楚改了什么**：推荐简洁前缀 `feat:`（新功能）、`fix:`（修 Bug）、`docs:`（改文档），不要写 `111`、`aaa`。

### 新手常见报错速查

| 报错关键词 | 原因 | 解决方法 |
| :--- | :--- | :--- |
| `Please tell me who you are` | 未配置用户名和邮箱 | 回到**第三步**执行 `git config --global user.name / user.email` |
| `Failed to connect to github.com` / `SSL_connect` / `timed out` | 网络无法直连 GitHub | 开启代理并按**第三步**配置正确的本地代理端口 |
| `Failed to connect to 127.0.0.1` | 之前配置过代理但当前未开代理软件 | 启动代理软件，或按**第三步**执行取消代理命令 |
| `Permission to SHARK-Echelon/... denied` / `403` | 未加入组织，或本机缓存了其他账号 | 确认已点击组织邀请的 **Accept invitation**；检查 Windows“凭据管理器”中保存的 GitHub 账号 |
| `Support for password authentication was removed` | 旧版 Git 尝试使用密码推送 | 按**第二步**安装最新版 Git，使用弹窗中的浏览器授权登录 |
