# zh-cn-to-tw

## 中文

「劇本殺繁化助手」的總覽 repo，透過 git submodule 把各子系統掛在一起，一次 `clone` 就能拿齊全部程式碼。這個 repo 本身**不會被部署**，各子系統各自部署或在本機打包（見下表）。各子系統的設計與架設步驟，請見各自 repo 的 README。

### 子系統

| 子系統 | Repo | 部署/產出 |
|---|---|---|
| 後端 API | [`zh-cn-to-tw-backend`](https://github.com/beethoreven/zh-cn-to-tw-backend) | Render |
| 前端 | [`zh-cn-to-tw-web`](https://github.com/beethoreven/zh-cn-to-tw-web) | `main` 分支被桌面版 App 內嵌；GitHub Pages 服務的是另一個獨立的 `update-page` 分支（下載頁），兩者沒有共同檔案 |
| macOS 桌面殼 | [`zh-cn-to-tw-mac`](https://github.com/beethoreven/zh-cn-to-tw-mac) | 本機打包成 `.dmg`（11+ 與 10.15 兩包），發布到 GitHub Releases |
| 本機 OCR 服務 | [`zh-cn-to-tw-ocr-service`](https://github.com/beethoreven/zh-cn-to-tw-ocr-service) | 本機打包成獨立執行檔，內嵌進 Mac 11+ 與 Windows 版 |
| Windows 桌面殼 | [`zh-cn-to-tw-windows`](https://github.com/beethoreven/zh-cn-to-tw-windows) | 本機打包成安裝檔 `.exe`，發布到 GitHub Releases |

另外還掛了一個 [`docx-wordcount`](https://github.com/beethoreven/docx-wordcount)，跟這個產品無關，是計算 `.docx` 字數的工具，只是放在這裡一起管理，見該 repo 自己的 README。

根目錄的兩支打包入口：

- `build_mac_dmg.sh`：重新打包 OCR 服務並確認能啟動，再打包 Mac 兩包 DMG。
- `build_app_exe.bat`：在 Windows 上打包安裝檔。

### 使用方式

**第一次拿到全部程式碼：**

```bash
git clone --recurse-submodules https://github.com/beethoreven/zh-cn-to-tw.git
```

`.gitmodules` 裡的子模組網址都是 HTTPS，搭配 `gh auth login` 的 HTTPS 認證，任何機器都能直接用；不要改成只有特定機器才有設定的 SSH host alias。

**已經 clone 過，只是要把子模組抓齊：**

```bash
git submodule update --init --recursive
```

**更新某個子模組到它自己 repo 的最新版本：**

```bash
cd zh-cn-to-tw-backend
git pull origin main
cd ..
git add zh-cn-to-tw-backend
git commit -m "Update zh-cn-to-tw-backend submodule pointer"
```

其他子模組把 `zh-cn-to-tw-backend` 換成該子模組的資料夾名稱。最後的 `git add` + `commit` 不能省：沒做的話，子模組的檔案雖然是新的，這個 repo 記錄的「該指向哪個 commit」還是舊的，別人 `clone` 還是會拿到舊版本。

### 上線 SOP

各子系統互相引用彼此的網址與設定，從零架一套要照這個順序，缺任何一處，登入或 OCR 就會失敗：

1. **Google OAuth**：到 Google Cloud Console 建立「網頁應用程式」類型的 OAuth Client（登入走 `response_type=id_token` 加 `form_post` 回呼，要能登記重新導向 URI），把 `http://127.0.0.1:53682/callback` 加進已授權的重新導向 URI。Client ID 要填在兩個地方：後端的 `GOOGLE_CLIENT_ID` 環境變數，以及兩個桌面殼的 `GoogleDesktopSignIn`（Mac 的 `GoogleDesktopSignIn.swift`、Windows 的 `GoogleDesktopSignIn.cs`）。
2. **後端**：照 `zh-cn-to-tw-backend` 的 README 建 Neon 資料庫、部署到 Render，記下部署網址。
3. **後端網址**：填進 `zh-cn-to-tw-web` 的 `js/core/config.js` 與 `index.html`（CSP 的 `connect-src`）、`zh-cn-to-tw-mac` 的 `ContentView.swift`、`zh-cn-to-tw-windows` 的 `MainWindow.xaml.cs`。
4. **網頁的來源**：桌面殼載入網頁的固定來源（Mac `zhcntotw://app`、Windows `https://zh-cn-to-tw.example`）要同時在後端 `app.py` 與 `zh-cn-to-tw-ocr-service` 的 CORS 允許清單裡。改了其中一個來源，兩邊都要改，所有人的登入狀態也會失效。
5. **強制更新門檻**：在後端資料庫的 `app_versions` 表，替每個分流（`macos/11+`、`macos/10.15`、`windows/default`）各加一列門檻。表裡沒有的分流會被一律要求更新。
6. **打包桌面版**：先照 `zh-cn-to-tw-ocr-service` 的 README 準備好 venv，再用根目錄的 `build_mac_dmg.sh`（Mac）或 `build_app_exe.bat`（Windows）打包。
7. **下載頁**：照 `zh-cn-to-tw-web` 的 README 設定 `update-page` 分支與 GitHub Pages，把安裝檔掛上 GitHub Releases 後，連結填進下載頁。

---

## English

The overview repo for the *Script Murder Mystery Traditionalization Assistant*, tying its subsystems together with git submodules so one `clone` gets the whole codebase. This repo itself **is never deployed**; each subsystem is deployed or packaged locally on its own (see the table). For each subsystem's design and setup steps, see its own README.

### Subsystems

| Subsystem | Repo | Deployment/Output |
|---|---|---|
| Backend API | [`zh-cn-to-tw-backend`](https://github.com/beethoreven/zh-cn-to-tw-backend) | Render |
| Frontend | [`zh-cn-to-tw-web`](https://github.com/beethoreven/zh-cn-to-tw-web) | the `main` branch is embedded in the desktop apps; GitHub Pages serves a separate `update-page` branch (the download page), with no files in common |
| macOS desktop shell | [`zh-cn-to-tw-mac`](https://github.com/beethoreven/zh-cn-to-tw-mac) | packaged locally into `.dmg`s (11+ and 10.15 builds), published to GitHub Releases |
| Local OCR service | [`zh-cn-to-tw-ocr-service`](https://github.com/beethoreven/zh-cn-to-tw-ocr-service) | packaged locally into a standalone executable, embedded in the Mac 11+ and Windows builds |
| Windows desktop shell | [`zh-cn-to-tw-windows`](https://github.com/beethoreven/zh-cn-to-tw-windows) | packaged locally into an installer `.exe`, published to GitHub Releases |

There is also [`docx-wordcount`](https://github.com/beethoreven/docx-wordcount), unrelated to this product: a `.docx` word-count tool that is only managed here; see its own README.

Two packaging entry points live at the root:

- `build_mac_dmg.sh`: repackages the OCR service and checks it starts, then builds both Mac DMGs.
- `build_app_exe.bat`: builds the installer on Windows.

### Usage

**First time cloning everything:**

```bash
git clone --recurse-submodules https://github.com/beethoreven/zh-cn-to-tw.git
```

All submodule URLs in `.gitmodules` are HTTPS, which together with `gh auth login`'s HTTPS auth works on any machine; do not change them to an SSH host alias that only one machine has configured.

**Already cloned, just need the submodules:**

```bash
git submodule update --init --recursive
```

**Updating a submodule to its own repo's latest version:**

```bash
cd zh-cn-to-tw-backend
git pull origin main
cd ..
git add zh-cn-to-tw-backend
git commit -m "Update zh-cn-to-tw-backend submodule pointer"
```

For other submodules, replace `zh-cn-to-tw-backend` with that submodule's folder name. The final `git add` + `commit` cannot be skipped: without it the submodule's files are new, but this repo's record of "which commit to point at" is still old, and anyone who `clone`s gets the old version.

### Setup Guide

The subsystems reference each other's addresses and settings, so a setup from scratch must follow this order; miss any one and sign-in or OCR fails:

1. **Google OAuth**: in Google Cloud Console create an OAuth Client of type "Web application" (sign-in uses `response_type=id_token` with a `form_post` callback, which needs a registered redirect URI) and add `http://127.0.0.1:53682/callback` to the authorised redirect URIs. The Client ID goes in two places: the backend's `GOOGLE_CLIENT_ID` environment variable, and `GoogleDesktopSignIn` in both desktop shells (Mac `GoogleDesktopSignIn.swift`, Windows `GoogleDesktopSignIn.cs`).
2. **Backend**: create the Neon database and deploy to Render as in the `zh-cn-to-tw-backend` README, and note the deploy URL.
3. **Backend URL**: put it in `zh-cn-to-tw-web`'s `js/core/config.js` and `index.html` (the CSP `connect-src`), `zh-cn-to-tw-mac`'s `ContentView.swift`, and `zh-cn-to-tw-windows`'s `MainWindow.xaml.cs`.
4. **The page's origins**: the fixed origins the desktop shells load the page from (Mac `zhcntotw://app`, Windows `https://zh-cn-to-tw.example`) must be in the CORS allow-lists of both the backend's `app.py` and `zh-cn-to-tw-ocr-service`. Changing one of these origins means changing both, and everyone's sign-in is lost.
5. **Forced-update thresholds**: in the backend database's `app_versions` table, add a threshold row for each build (`macos/11+`, `macos/10.15`, `windows/default`). Builds missing from the table are always told to update.
6. **Package the desktop apps**: prepare the venv as in the `zh-cn-to-tw-ocr-service` README, then package with `build_mac_dmg.sh` (Mac) or `build_app_exe.bat` (Windows) at the root.
7. **Download page**: set up the `update-page` branch and GitHub Pages as in the `zh-cn-to-tw-web` README, publish the installers to GitHub Releases, and put their links on the download page.
