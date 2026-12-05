# 投稿与更新 Mod

## 选择分发方式

- **由项目托管**。向本仓库提交作者发布的原 ZIP。实际大小须小于 `5,000,000` 字节，并获得作者允许通过 GitHub 和 jsDelivr 公开分发。代投时，请先确认原作者许可并按作者要求署名。
- **使用作者链接**。通过项目社区把作者允许收录的公开 HTTPS 分享链接和下方作品资料交给维护者，下载仍由作者的分享页提供。达到或超过 5 MB 的 ZIP 可在社区网盘分发。当前小包目录只收录小于 5 MB 的 Mod，网盘链接条目也适用此上限。

## 提交托管包

1. Fork 本仓库，在自己的分支新增 `mods/<id>/<带版本号的文件名>.zip`，例如 `mods/example-mod/example-mod-v1.0.zip`。ID 用小写英文字母、数字和连字符，文件名使用 ASCII。保留作者发布的 ZIP 原字节，兼容已有的 ZIP 结构。
2. 更新时沿用原目录 ID，用新版本文件名新增 ZIP，保留旧版本文件和链接。提交前核对最终 ZIP 的字节数和 SHA-256。Windows PowerShell 可用以下命令，替换为你的文件路径。

   ```powershell
   (Get-Item -LiteralPath 'mods/example-mod/example-mod-v1.0.zip').Length
   (Get-FileHash -LiteralPath 'mods/example-mod/example-mod-v1.0.zip' -Algorithm SHA256).Hash.ToLowerInvariant()
   ```

3. 从 fork 向本仓库的 `main` 发起 Pull Request（PR），在描述中填写下方资料。只提交与本次投稿有关的文件。 [GitHub 的 fork 投稿步骤](https://docs.github.com/en/pull-requests/how-tos/create-pull-requests/creating-a-pull-request-from-a-fork)

### 投稿资料

| 字段 | 填写内容 |
| --- | --- |
| 作品名、公开署名和版本 | 使用作者确认的名称，注明原作者和本次改作者（如有） |
| 目录 ID | 新作品填写建议 ID，更新填写已有 ID |
| 面向玩家的简介和改动 | 由作者定稿，更新时注明这个版本的主要变化 |
| 适用版本及依赖 | 写明适用的 PvZH AM 版本，以及安装或启用所需条件（如有） |
| ZIP 文件名、字节数和 SHA-256 | 填最终发布的 ZIP。走网盘时注明分享页里对应的文件名，字节数和 SHA-256 可由维护者在下载后补齐 |
| 分发许可和来源 | 说明允许项目托管或仅展示作者链接，并附公开来源、分享地址或可公开的授权说明。私聊记录和个人信息请私下提供给维护者 |
| 封面（可选） | 有可公开的封面时交给维护者，由目录服务单独发布 WebP |

### 合并后上架

维护者在合并后用包含 ZIP 的完整提交 SHA 构造两个地址，分别下载并核对字节数和 SHA-256。固定提交的镜像地址可能在目录下架后继续有效。 [jsDelivr 的 GitHub 地址与缓存说明](https://github.com/jsdelivr/jsdelivr#github)

```text
https://raw.githubusercontent.com/Show-o4210/pvzham-mod-downloads/<commit>/mods/<id>/<file>.zip
https://cdn.jsdelivr.net/gh/Show-o4210/pvzham-mod-downloads@<commit>/mods/<id>/<file>.zip
```

文件核验通过后，维护者再更新 ECS 目录，登记新版本、校验值及实际下载入口。使用作者链接的条目走同一目录，保留作者分享地址。修改上线后从公开目录读回并核对。 [PvZH AM Mod 目录](https://showcheer.top/api/pvzh-mods/v1/catalog.json)
