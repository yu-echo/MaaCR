下载与更新方式

### 📥 下载与更新

---

#### 🌐 GitHub Releases（默认）

- 下载地址：[Releases](https://github.com/yu-echo/MaaCR/releases/latest)
  - 图形界面版：`MaaCR-win-x86_64-<版本>-MFAA.zip`，解压后双击 `MFAAvalonia.exe`
  - 命令行版：`MaaCR-win-x86_64-<版本>-PiCLI.zip`，只有 `MaaPiCli.exe`
- 图形界面的「更新源」选 GitHub 时，可以直接检查并更新资源。

#### 🔑 Mirror酱 高速下载

- 已有 Mirror酱 CDK？前往 [Mirror酱 · MaaCR](https://mirrorchyan.com/zh/projects?rid=MaaCR) 高速下载。
- 图形界面版默认更新源就是 **Mirror酱**：在更新设置里填好 CDK，就能一键检查 / 更新资源。
- 查版本不需要 CDK，下载才需要；没有 CDK 不影响使用，GitHub 与 Mirror酱 的包完全一样。

---

#### 🔄 更新后注意

- 新包**覆盖解压**到原目录即可，`config/`（配置）与 `logs/` 会保留。
- 如果新版本要求新的运行库，先跑一次 `install-deps-win.bat` 再启动。
