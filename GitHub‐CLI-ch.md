# 为什么推荐用 GitHub CLI，而不仅仅是点网页、鼠标操作？

## CLI 有哪些不可替代的优势？

- **批量和自动化操作更高效**  
  命令行可以一次性下载、同步多个项目，无需反复点鼠标、切换页面。
- **脚本与自动化集成**  
  支持写脚本，自动完成常规操作，比如定时同步、批量处理文件，网页方式无法实现。
- **高级协作和功能**  
  许多团队协作、代码贡献流程都需要命令行，CLI 是进入专业开发和开源协作的必经之路。
- **无界面限制，远程/云端可用**  
  在没有图形界面的服务器或云主机也能用 CLI，网页方式做不到。
- **部分功能只有 CLI 有**  
  如快速创建 Pull Request、同步分支、管理多个仓库等。

---

# GitHub CLI (gh) 新手超简入门教程（适用 Windows / Mac / Linux）

## 1. 安装 GitHub CLI

### Mac 用户
1. 打开“终端”（Terminal）。
2. 输入命令：
   ```bash
   brew install gh
   ```
   如果没有 Homebrew，请先访问 [brew.sh](https://brew.sh/) 按照页面说明安装。

### Windows 用户
1. 打开“命令提示符”（CMD）或“PowerShell”。
2. 输入命令：
   ```powershell
   winget install --id GitHub.cli
   ```
   如果没有 winget，可以在 [微软 winget 官网](https://learn.microsoft.com/zh-cn/windows/package-manager/winget/) 查找安装方法。

### Linux 用户
1. 打开“终端”。
2. 如果是 Debian/Ubuntu 系统，输入：
   ```bash
   sudo apt update
   sudo apt install gh
   ```
   如果是 Fedora，则输入：
   ```bash
   sudo dnf install gh
   ```
   更多 Linux 安装方式见 [官方说明](https://github.com/cli/cli#installation)。

---

## 2. 登录你的 GitHub 账号

1. 安装好 gh 后，在终端或命令提示符输入：
   ```bash
   gh auth login
   ```
2. 按照屏幕提示操作。如果有浏览器弹窗，需要在网页中确认授权。

---

## 3. 下载（克隆）一个仓库

以下载 FigureYa 仓库为例：

1. 在终端或命令提示符输入：
   ```bash
   gh repo clone ying-ge/FigureYa
   ```
2. 稍等片刻，仓库会被下载到你的电脑上，文件夹名一般为“FigureYa”。

---

## 4. 打开和浏览文件

1. 找到刚才下载的“FigureYa”文件夹。
2. HTML 文件可以直接用浏览器打开（如双击 `index.html`）。
3. 其它文件（图片、文档等）可以用电脑自带的软件打开。

---

## 5. 常见问题

- **gh 命令无法识别？**
  - 检查 gh 是否安装成功，或重启终端/电脑。
- **登录遇到问题？**
  - 检查网络是否通畅，或刷新浏览器重试。

---

## 6. 更多资源

- [GitHub CLI 官方文档（中文）](https://cli.github.com/manual/)
- [GitHub 新手教程](https://docs.github.com/zh/get-started/quickstart)
- [Linux 官方安装说明](https://github.com/cli/cli#installation)

---

## 一句话总结

> “只需三步：安装 gh、登录账号、下载仓库，就能用 GitHub CLI 轻松玩转项目！”

---

**遇到问题可以在仓库页面提问，或者联系项目作者哦！**