# ২. পরিবেশ সেটআপ (Environment Setup)

এই পাঠে আমরা শিখব কীভাবে বিভিন্ন operating system এ Node.js install এবং setup করতে হয়।

---

## বিষয়সূচি
- [Windows এ Node.js ইনস্টল](#windows-এ-nodejs-ইনস্টল)
- [macOS এ Node.js ইনস্টল](#macos-এ-nodejs-ইনস্টল)
- [Linux এ Node.js ইনস্টল](#linux-এ-nodejs-ইনস্টল)
- [Node Version Manager (NVM)](#node-version-manager-nvm)
- [ইনস্টলেশন যাচাই](#ইনস্টলেশন-যাচাই)
- [Node.js সংস্করণ বোঝা](#nodejs-সংস্করণ-বোঝা)
- [VS Code সেটআপ](#vs-code-সেটআপ)

---

## Windows এ Node.js ইনস্টল

### Method 1: Official Installer (Recommended for Beginners)

#### ধাপ ১: ডাউনলোড করুন
1. [Node.js Official Website](https://nodejs.org/) এ যান
2. **LTS (Long Term Support)** version ডাউনলোড করুন (recommended: v22.x)
3. `.msi` installer file ডাউনলোড হবে

#### ধাপ ২: ইনস্টল করুন
1. Downloaded `.msi` file এ double-click করুন
2. Installation wizard follow করুন:
   - "Next" ক্লিক করুন
   - License agreement accept করুন
   - Installation path select করুন (default রাখুন)
   - "Automatically install necessary tools" চেক করুন
   - "Install" ক্লিক করুন

#### ধাপ ৩: যাচাই করুন
Command Prompt বা PowerShell খুলুন এবং চালান:

```bash
node --version
# Output: v22.x.x

npm --version
# Output: 10.x.x
```

### Method 2: Chocolatey Package Manager

```powershell
# Chocolatey install করা থাকলে
choco install nodejs-lts -y

# যাচাই করুন
node --version
```

### Method 3: Winget (Windows Package Manager)

```powershell
# Windows 10/11 এ winget built-in
winget install OpenJS.NodeJS.LTS

# যাচাই করুন
node --version
```

---

## macOS এ Node.js ইনস্টল

### Method 1: Official Installer

#### ধাপ ১: ডাউনলোড করুন
1. [Node.js Official Website](https://nodejs.org/) থেকে macOS installer (`.pkg`) ডাউনলোড করুন
2. LTS version (v22.x) select করুন

#### ধাপ ২: ইনস্টল করুন
1. Downloaded `.pkg` file এ double-click করুন
2. Installation wizard follow করুন
3. Admin password দিন যদি চাওয়া হয়

#### ধাপ ৩: যাচাই করুন
Terminal খুলুন:

```bash
node --version
npm --version
```

### Method 2: Homebrew (Recommended)

```bash
# Homebrew install করা না থাকলে প্রথমে install করুন
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Node.js install করুন
brew install node@22

# LTS version link করুন
brew link node@22

# যাচাই করুন
node --version
npm --version
```

### Method 3: MacPorts

```bash
sudo port install nodejs22

# যাচাই করুন
node --version
```

---

## Linux এ Node.js ইনস্টল

### Ubuntu/Debian

#### Method 1: NodeSource Repository (Recommended)

```bash
# Node.js 22.x LTS install করার জন্য
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -

# Install করুন
sudo apt-get install -y nodejs

# Build tools install করুন (optional but recommended)
sudo apt-get install -y build-essential

# যাচাই করুন
node --version
npm --version
```

#### Method 2: Snap

```bash
sudo snap install node --classic --channel=22

# যাচাই করুন
node --version
```

### Fedora/RHEL/CentOS

```bash
# Node.js 22.x repository setup
curl -fsSL https://rpm.nodesource.com/setup_22.x | sudo bash -

# Install করুন
sudo dnf install nodejs -y

# যাচাই করুন
node --version
npm --version
```

### Arch Linux

```bash
# Pacman দিয়ে install
sudo pacman -S nodejs npm

# যাচাই করুন
node --version
npm --version
```

---

## Node Version Manager (NVM)

**NVM** ব্যবহার করে একসাথে একাধিক Node.js version install এবং manage করা যায়। এটি development এর জন্য অত্যন্ত উপযোগী।

### Windows এ NVM

#### NVM for Windows Install করুন:

1. [nvm-windows releases](https://github.com/coreybutler/nvm-windows/releases) থেকে `nvm-setup.exe` ডাউনলোড করুন
2. Installer চালান এবং setup complete করুন

#### Commands:

```powershell
# Available Node.js versions দেখুন
nvm list available

# নির্দিষ্ট version install করুন
nvm install 22.11.0
nvm install 20.18.0

# Installed versions দেখুন
nvm list

# নির্দিষ্ট version use করুন
nvm use 22.11.0

# Current version দেখুন
node --version
```

### macOS/Linux এ NVM

#### Install করুন:

```bash
# NVM install script চালান
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash

# অথবা wget দিয়ে
wget -qO- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash

# Shell configuration reload করুন
source ~/.bashrc  # bash এর জন্য
source ~/.zshrc   # zsh এর জন্য
```

#### Commands:

```bash
# Available Node.js versions দেখুন
nvm ls-remote

# LTS versions দেখুন
nvm ls-remote --lts

# নির্দিষ্ট version install করুন
nvm install 22
nvm install 20
nvm install 18

# Installed versions list করুন
nvm ls

# নির্দিষ্ট version use করুন
nvm use 22

# Default version set করুন
nvm alias default 22

# Current version দেখুন
nvm current
node --version
```

### NVM এর সুবিধা:

✅ একাধিক Node.js version manage করা সহজ  
✅ Project-specific Node.js version use করা যায়  
✅ নতুন version test করা সহজ  
✅ Version switch করা instant  

---

## ইনস্টলেশন যাচাই

### Node.js যাচাই:

```bash
node --version
# Output: v22.11.0 (বা আপনার installed version)

node -v
# Output: v22.11.0
```

### NPM যাচাই:

```bash
npm --version
# Output: 10.x.x

npm -v
# Output: 10.x.x
```

### REPL Test:

```bash
# Node.js REPL খুলুন
node

# এই commands চালান:
> console.log('Hello Node.js!')
# Hello Node.js!

> 2 + 2
# 4

> .exit  # REPL থেকে বের হতে
```

### Simple Script Test:

```bash
# একটি test file তৈরি করুন
echo "console.log('Node.js is working!');" > test.js

# File চালান
node test.js
# Output: Node.js is working!

# File delete করুন
rm test.js
```

---

## Node.js সংস্করণ বোঝা

### LTS (Long Term Support) vs Current

#### LTS Version:
- **Stable** এবং **Production-ready**
- ৩০ মাস support পান
- Bug fixes এবং security updates নিয়মিত
- **Recommended for production applications**
- Current LTS: **v22.x (Jod)**, v20.x (Iron)

#### Current Version:
- **Latest features** include করে
- ৬ মাস পর LTS হয়
- Experimentation এবং testing এর জন্য
- Production এ use করা recommended না
- Current: **v23.x**

### Version Naming:

Node.js version naming scheme:
```
v22.11.0
│  │  └── Patch version (bug fixes)
│  └───── Minor version (new features, backward compatible)
└──────── Major version (breaking changes)
```

### Release Schedule:

```
Year  │ LTS (October)  │ Current (April)
──────┼────────────────┼─────────────────
2022  │ v18 (Hydrogen) │ v19
2023  │ v20 (Iron)     │ v21
2024  │ v22 (Jod)      │ v23
2025  │ v24 (Krypton)  │ v25 (expected)
```

### কোন Version ব্যবহার করবেন?

✅ **Production Applications**: Latest LTS (v22.x)  
✅ **New Projects**: Latest LTS (v22.x)  
✅ **Legacy Projects**: যে version এ built ছিল (v16, v18, v20)  
✅ **Learning**: Latest LTS (v22.x)  
✅ **Experimentation**: Current (v23.x)  

---

## VS Code সেটআপ

### VS Code Install করুন

#### Windows:
1. [VS Code Website](https://code.visualstudio.com/) থেকে installer ডাউনলোড করুন
2. Installer চালান এবং default settings রাখুন
3. "Add to PATH" option enable করুন

#### macOS:
```bash
# Homebrew দিয়ে
brew install --cask visual-studio-code
```

#### Linux:
```bash
# Ubuntu/Debian
sudo snap install code --classic

# অথবা .deb package ডাউনলোড করুন
```

### প্রয়োজনীয় VS Code Extensions

#### 1. **ESLint** (Linting)
```
ext install dbaeumer.vscode-eslint
```
- Code quality check করে
- Errors এবং warnings দেখায়

#### 2. **Prettier** (Code Formatting)
```
ext install esbenp.prettier-vscode
```
- Automatic code formatting
- Consistent code style maintain করে

#### 3. **JavaScript (ES6) code snippets**
```
ext install xabikos.JavaScriptSnippets
```
- Code snippets provide করে
- Fast coding এর জন্য

#### 4. **Path Intellisense**
```
ext install christian-kohler.path-intellisense
```
- File path autocomplete করে

#### 5. **npm Intellisense**
```
ext install christian-kohler.npm-intellisense
```
- NPM packages autocomplete করে

#### 6. **REST Client**
```
ext install humao.rest-client
```
- HTTP requests test করার জন্য

#### 7. **GitLens**
```
ext install eamodio.gitlens
```
- Git integration enhance করে

#### 8. **Node.js Modules Intellisense**
```
ext install leizongmin.node-module-intellisense
```
- Node.js modules autocomplete করে

### VS Code Settings Configure করুন

**Settings.json file open করুন:**
- Windows/Linux: `Ctrl + ,`
- macOS: `Cmd + ,`

**Recommended settings:**

```json
{
  // Editor
  "editor.fontSize": 14,
  "editor.tabSize": 2,
  "editor.insertSpaces": true,
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  
  // Files
  "files.autoSave": "afterDelay",
  "files.autoSaveDelay": 1000,
  "files.exclude": {
    "**/node_modules": true,
    "**/.git": true
  },
  
  // Terminal
  "terminal.integrated.fontSize": 13,
  "terminal.integrated.shell.windows": "C:\\Program Files\\Git\\bin\\bash.exe",
  
  // JavaScript/Node.js
  "javascript.updateImportsOnFileMove.enabled": "always",
  "javascript.suggest.autoImports": true,
  
  // Prettier
  "prettier.singleQuote": true,
  "prettier.semi": true,
  "prettier.trailingComma": "es5"
}
```

---

## Terminal/Shell Configuration

### Windows

#### Option 1: Git Bash (Recommended)
1. [Git for Windows](https://git-scm.com/download/win) install করুন
2. VS Code এ Git Bash set করুন:

```json
{
  "terminal.integrated.defaultProfile.windows": "Git Bash"
}
```

#### Option 2: Windows Terminal
```powershell
# Microsoft Store থেকে install করুন
# "Windows Terminal" search করুন
```

### macOS/Linux

Default terminal ভালো কাজ করে। Optional:

#### Zsh (macOS default):
```bash
# Oh My Zsh install করুন (optional)
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

#### Bash:
```bash
# .bashrc configure করুন
nano ~/.bashrc

# এই lines যোগ করুন:
export PATH="$HOME/.local/bin:$PATH"
alias ni="npm install"
alias nid="npm install --save-dev"
alias nr="npm run"
alias ns="npm start"
```

---

## Project Setup Test

### একটি test project তৈরি করুন:

```bash
# Project folder তৈরি করুন
mkdir my-first-node-app
cd my-first-node-app

# package.json তৈরি করুন
npm init -y

# একটি JavaScript file তৈরি করুন
echo "console.log('Hello from Node.js!');" > index.js

# Code চালান
node index.js
# Output: Hello from Node.js!

# VS Code এ open করুন
code .
```

---

## Common Mistakes & Fixes

### ❌ Mistake 1: Node Not Found After Installation

**Error:**
```bash
'node' is not recognized as an internal or external command
```

**✅ Fix:**
1. Terminal/Command Prompt **restart** করুন
2. Computer **restart** করুন
3. PATH environment variable check করুন:

```bash
# Windows
echo %PATH%

# macOS/Linux
echo $PATH

# Node.js installation path থাকা উচিত
```

### ❌ Mistake 2: Permission Errors (Linux/macOS)

**Error:**
```bash
EACCES: permission denied
```

**✅ Fix:**
```bash
# NPM global directory ownership change করুন
sudo chown -R $USER /usr/local/lib/node_modules

# অথবা NVM use করুন (recommended)
```

### ❌ Mistake 3: Old Node Version

**Check করুন:**
```bash
node --version
# যদি v14.x বা তার চেয়ে কম হয় তাহলে update করুন
```

**✅ Fix:**
```bash
# NVM দিয়ে
nvm install 22
nvm use 22
nvm alias default 22

# অথবা fresh install করুন
```

### ❌ Mistake 4: Multiple Node Installations Conflict

**✅ Fix:**
```bash
# যেকোনো একটি method ব্যবহার করুন:
# 1. NVM (recommended)
# 2. Official installer
# 3. Package manager (brew, apt, etc.)

# অন্য installations uninstall করুন
```

---

## Recommended Folder Structure (Development Setup)

```
~/Development/
├── nodejs-projects/
│   ├── learning/          # Learning projects
│   ├── personal/          # Personal projects
│   └── work/              # Work projects
├── tools/
│   └── scripts/           # Utility scripts
└── notes/
    └── nodejs-notes.md    # Learning notes
```

---

## Quick Reference Commands

```bash
# Version check
node --version
npm --version

# NVM commands
nvm install 22
nvm use 22
nvm ls
nvm current

# NPM commands
npm init -y
npm install package-name
npm install -g package-name
npm list
npm outdated
npm update

# Run Node.js
node script.js
node              # REPL mode

# VS Code
code .            # Open current directory
code file.js      # Open specific file
```

---

## References

### Official Resources:
- [Node.js Downloads](https://nodejs.org/en/download/)
- [Node.js Installation Guide](https://nodejs.org/en/download/package-manager/)
- [NVM GitHub](https://github.com/nvm-sh/nvm)
- [NVM Windows GitHub](https://github.com/coreybutler/nvm-windows)

### VS Code Resources:
- [VS Code Download](https://code.visualstudio.com/)
- [VS Code Node.js Tutorial](https://code.visualstudio.com/docs/nodejs/nodejs-tutorial)
- [VS Code Extensions Marketplace](https://marketplace.visualstudio.com/)

---

## পরবর্তী পাঠ

Setup complete! এখন আমরা Node.js এর basics শিখব।

**Next**: [৩. Node.js বেসিক](./03-nodejs-basics.md)
