# 同步上游代码指南

## 首次设置

添加上游 remote（只需执行一次）：

```bash
git remote add upstream https://github.com/dstrml/wu.git
```

验证 remote 配置：

```bash
git remote -v
```

应该看到：
- `origin` → 你的 fork（`TalentSmallPanda/mu`）
- `upstream` → 原项目（`dstrml/wu`）

---

## 同步上游代码

### 步骤 1：获取上游最新代码

```bash
git fetch upstream
```

### 步骤 2：切换到 main 分支

```bash
git checkout main
```

### 步骤 3：合并上游代码

```bash
git merge upstream/main
```

如果有冲突：
1. 解决冲突文件
2. `git add <冲突文件>`
3. `git merge --continue`

### 步骤 4：推送到你的 fork

```bash
git push origin main
```

---

## 常用命令

### 查看上游和本地的差异

```bash
git diff upstream/main..HEAD
```

### 查看上游的提交历史

```bash
git log upstream/main --oneline -10
```

### 强制同步（丢弃本地改动，慎用！）

```bash
git fetch upstream
git checkout main
git reset --hard upstream/main
git push origin main --force
```

---

## 注意事项

1. **同步前先提交本地改动**，避免丢失
2. **如果有冲突**，优先保留上游的改动，你的本地改动记录在 `.github/release/LOCAL_CHANGES.md`
3. **同步后更新 `LOCAL_CHANGES.md`**，记录你的本地改动和上游版本的对应关系


## 打 Tag 触发打包

本项目通过 GitHub Actions 的 `release` 工作流（`.github/workflows/release.yml`）自动打包，触发条件是推送 `v*` 标签。

### 打包流程说明

* **触发条件**：推送 `v*` 标签（如 `v1.29.0`）
* **版本校验**：`check_version` 任务会校验标签必须与 `crates/zed/Cargo.toml` 中的 `version` 字段一致，不一致会直接失败
* **打包平台**：
  * `bundle_mac`：macOS aarch64 + x86_64 双架构（含签名/公证）
  * `bundle_linux`：Linux x86_64 + aarch64
  * `bundle_windows`：Windows x86_64
* **发布**：所有平台打包成功后，`release` 任务汇总产物创建 GitHub Release

### 打 Tag 步骤

```bash
# 1. 确认当前版本号（tag 必须与之匹配）
grep -m1 '^version' crates/zed/Cargo.toml

# 2. 确认 main 已推送到远程
git push origin main

# 3. 打 tag（版本号需与 Cargo.toml 一致）
git tag v1.29.0

# 4. 推送 tag 触发打包
git push origin v1.29.0

# 5. 到 GitHub Actions 页面查看打包进度
#    https://github.com/<你的用户名>/zed/actions
```

### 注意事项

- ⚠️ Tag 名称必须与 `crates/zed/Cargo.toml` 的 `version` 完全一致（如版本为 `1.29.0`，tag 必须是 `v1.29.0`），否则 `check_version` 会失败
- ⚠️ 打 tag 前请确保 main 分支已推送到远程，否则 tag 会指向未推送的提交
- ⚠️ **如果 tag 已存在但需要重新触发打包**：必须先删除远程 tag 再重新推送，否则 `git push origin v1.29.0` 只会显示 "Everything up-to-date"，不会触发新的工作流
- ✅ 打包完成后会自动创建 GitHub Release，产物包含各平台的安装包与 remote-server

### 重新触发打包

如果打包失败需要重新触发，或者 tag 指向的 commit 已经更新：

```bash
# 1. 删除远程 tag
git push --delete origin v1.29.0

# 2. 删除本地 tag
git tag -d v1.29.0

# 3. 重新创建 tag（指向最新的 main）
git tag v1.29.0

# 4. 重新推送触发打包
git push origin v1.29.0
```

或者一条命令完成：
```bash
git tag -d v1.7.0 && git push --delete origin v1.7.0 && git tag v1.7.0 && git push origin v1.7.0
```