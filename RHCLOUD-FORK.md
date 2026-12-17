# RHCloud1 备份说明

本仓库是 [cedar2025/Xboard-Node](https://github.com/cedar2025/Xboard-Node) 的备份 fork，配合 [RHCloud1/Xboard](https://github.com/RHCloud1/Xboard) 使用。节点代码没有改，只把所有依赖原作者的地址改成了 RHCloud1。

## 相比原项目改了什么

**dev 分支**

| 用途 | 原地址 | 现在 | 文件 |
|---|---|---|---|
| 一键安装脚本下载二进制 | cedar2025/xboard-node releases | RHCloud1/Xboard-Node releases | `install.sh`（`DEFAULT_DOWNLOAD_BASE`） |
| `xbctl` 升级下载二进制 | 同上 | 同上 | `cmd/xbctl/main.go`（`downloadBase`） |
| sing-box 内核源码 | cedar2025/sing-box | RHCloud1/sing-box（同一 commit） | `go.mod` 的 `replace` + `go.sum` |
| Xray 内核源码 | cedar2025/Xray-core | RHCloud1/Xray-core（同一 commit） | `go.mod` 的 `replace` + `go.sum` |
| Docker 镜像 | ghcr.io/cedar2025/xboard-node | ghcr.io/rhcloud1/xboard-node | `.github/workflows/ci.yml`、`Dockerfile` 注释 |
| CI 手动触发 | 无 | 加了 `workflow_dispatch` | `.github/workflows/ci.yml` |
| 文档地址 | cedar2025 | RHCloud1 | `README.md`、systemd 单元里的 `Documentation=` |

**compose 分支**：`compose.yml` 的镜像和 README 改为 RHCloud1。

不用改的：Go 代码里的模块名 `github.com/cedar2025/xboard-node` 只是包名，编译时不联网下载。

## Release

- `v1.0.2`、`v1.10`–`v1.13`：原作者二进制的原样存档（sha256 与原版一致），但里面 `xbctl` 的升级地址仍是 cedar2025。
- `v1.13-rhcloud1`（Latest）：本仓库 CI 从 v1.13 加上述地址修改编译，安装脚本默认装它。
- `dev`：本仓库 CI 编译的开发版。

## 如果把这个项目备份到其他账号或位置

假设新账号叫 `NEWOWNER`：

1. **复制仓库**：本仓库以及 `sing-box`、`Xray-core` 两个内核仓库，所有分支和标签都要推（内核锁定的 commit 必须在某个分支上）。
2. **改地址**：在 dev 分支把上表“文件”一列里的 `RHCloud1` 换成 `NEWOWNER`。镜像地址必须全小写：`ghcr.io/newowner/xboard-node`。
3. **重新生成 go.sum**：`go.mod` 的 `replace` 改成新地址后，执行 `go mod download` 让 `go.sum` 对应的几行更新（模块路径变了，校验值会跟着变）。
4. **compose 分支**：`compose.yml` 的镜像地址同样替换。
5. **出 release**：本仓库和分支/标签复制后，release 不会跟着过去。推送后手动运行 CI（`gh workflow run ci.yml --ref refs/heads/dev`）生成 `dev` release；打一个 `v*` 标签生成正式 release 并设为 Latest，安装脚本才有东西可下。旧版本二进制要存档的话，从 RHCloud1 的 release 下载后上传到新仓库同名 release。
6. **面板那边**：Xboard 的 `MachineController.php` 里的一键安装地址也要改，见 Xboard 的 RHCLOUD-FORK.md。
7. 检查有没有漏改（每个分支都查）：`git grep -n -i rhcloud1`

## 同步原作者更新

```bash
git remote add upstream https://github.com/cedar2025/Xboard-Node
git fetch upstream
git merge upstream/dev        # 冲突只会出现在上表这几处地址，保留 RHCloud1 的写法
git grep -n -i cedar2025      # 除模块名 github.com/cedar2025/xboard-node 外，查到的新地址都要改
git push origin refs/heads/dev:refs/heads/dev   # 分支和标签都叫 dev，必须写全
```

原作者如果更新了 `go.mod` 里的 sing-box / Xray-core 版本，先把对应 commit 同步到 RHCloud1/sing-box、RHCloud1/Xray-core，再改 `replace` 并 `go mod download`。

不要在 GitHub 页面上点 “Sync fork” 的 “Discard commits”，那会丢掉上表的地址修改。
