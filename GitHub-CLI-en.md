# Why Use GitHub CLI Instead of Just Clicking on the Website?

## CLI Advantages You Can't Replace

- **Efficient Batch Operations**  
  With the command line, you can download or manage multiple projects with a single command—no need to click around and switch web pages repeatedly.

- **Automation & Scripting**  
  CLI commands can be put into scripts to automate daily tasks (such as auto-syncing or regular downloads), which isn’t possible through the website.

- **Professional Collaboration Experience**  
  Many advanced workflows and team contributions require the command line. CLI is a gateway to deeper open-source and team collaboration.

- **No GUI Limitations**  
  For large projects or complex folders, CLI is more stable and less affected by browser crashes or slowdowns.

- **Remote/Cloud Access**  
  CLI works on remote servers and cloud machines (which often have no graphical interface)—the website cannot.

- **Exclusive Features**  
  Some advanced or batch operations (like fast PR creation, branch syncing, multi-repo management) are only available via CLI commands.

---

# GitHub CLI (gh) Beginner’s Quick Guide (Windows / Mac / Linux)

## 1. Installing GitHub CLI

### Mac
1. Open "Terminal".
2. Enter:
   ```bash
   brew install gh
   ```
   If you don't have Homebrew, go to [brew.sh](https://brew.sh/) for instructions.

### Windows
1. Open "Command Prompt" (CMD) or "PowerShell".
2. Enter:
   ```powershell
   winget install --id GitHub.cli
   ```
   If you don't have winget, check [Microsoft’s winget docs](https://learn.microsoft.com/en-us/windows/package-manager/winget/).

### Linux
1. Open your terminal.
2. For Debian/Ubuntu:
   ```bash
   sudo apt update
   sudo apt install gh
   ```
   For Fedora:
   ```bash
   sudo dnf install gh
   ```
   More options: [official instructions](https://github.com/cli/cli#installation).

---

## 2. Logging in to Your GitHub Account

1. After installing, run:
   ```bash
   gh auth login
   ```
2. Follow the prompts. If your browser opens, just authorize.

---

## 3. Cloning a Repository

For example, to download the FigureYa repository:

1. Enter:
   ```bash
   gh repo clone ying-ge/FigureYa
   ```
2. Wait a moment. The project will be downloaded to your computer, usually as a folder named "FigureYa".

---

## 4. Open and Browse Files

1. Find the "FigureYa" folder you just downloaded.
2. HTML files can be opened directly in your browser (just double-click `index.html`).
3. Other files (images, documents, etc.) can be opened with default apps.

---

## 5. Common Issues

- **gh command not found?**
  - Check if installation was successful, or restart your terminal/computer.
- **Login problems?**
  - Check your internet connection, or refresh your browser and try again.

---

## 6. More Resources

- [GitHub CLI Manual](https://cli.github.com/manual/)
- [GitHub Getting Started Guide](https://docs.github.com/en/get-started/quickstart)
- [Linux Official Installation Instructions](https://github.com/cli/cli#installation)

---

## TL;DR

> “Just three steps: Install gh, log in, clone a repo. With GitHub CLI, you can easily manage projects like a pro!”

---

**Have questions? You can ask on the repo page or contact the project owner!**