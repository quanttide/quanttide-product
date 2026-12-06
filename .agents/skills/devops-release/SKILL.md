---
name: devops-release
description: >
  量潮 DevOps 发布工作流。使用 qtcloud-devops release 命令完成发布，
  并人工校验 CHANGELOG 和 Release 文本质量。
---

# DevOps 发布工作流

## 流程

### Step 1: 检查发布状态

```bash
qtcloud-devops release status
```

检查各 scope 的发布状态：GitHub Release 是否存在、body 是否同步、版本号是否对齐。

### Step 2: 发布

```bash
qtcloud-devops release publish --version <VERSION> --yes
```

做四件事：校验 CHANGELOG → 建 tag → 推到远端 → 建 GitHub Release。

**它不改版本号，也不写 CHANGELOG 条目。** 发前先手工做三件：改版本文件（`VERSION`、各 scope 的 `package.json` / `pubspec.yaml` / `Cargo.toml`）、在对应 `CHANGELOG.md` 顶部写好这一版的条目（`## [x.y.z] - 日期`）、提交推送。`--dry-run` 只打发布状态表，不显示计划。

`--version` 只吃两种写法：`vX.Y.Z` 或 `scope/vX.Y.Z`。本仓根版本标签是不带 `v` 的 `0.1.0-beta.x`，CLI 会报「版本号格式错误」——根发布只能手工：`git tag <版本>` + `git push origin <版本>` + `gh release create`。

已知缺陷（qtcloud-devops 0.11.0）：Release 正文一律从**仓根** `CHANGELOG.md` 按版本号抽段，不看 scope 的 CHANGELOG。于是 scope 发版拿到的是根里同号的那段，根里没同号段就是空正文。源仓已修（改取 scope 的，缺失才回退仓根），但还没发新版——装的仍是 0.11.0 就照样取错。发完逐个人工对一遍，用 `gh release edit <tag> --notes-file` 改对。

### Step 3: 检查发布后状态

```bash
qtcloud-devops release status
```

确认发布后的状态正确。

### Step 4: 校验文本质量

CHANGELOG 与 Release 正文都是人写的（CLI 不生成）。逐条核对：

- `CHANGELOG.md` — 条目是否准确、格式是否规范、有无多余或缺失内容
- GitHub Release 页面 — 正文是否就是该 scope 那一版的内容（见 Step 2 的已知缺陷）

如发现问题，手动修复后执行：

```bash
qtcloud-devops release status
```

确认修复后的状态。
