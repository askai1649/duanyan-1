# DUANYAN 两层 git 工作流（开发端 / 发布端）

> 一眼版：**日常备份推开发端，发版才推发布端；绝不 force push。**

DUANYAN 采用"开发 / 发布"两层 git 模型：

- **开发端**（`origin`）= `github.com:askai1649/DUANYAN` —— 日常开发的备份目的地，每完成一个可运行改动即推。
- **发布端**（`release`）= `duanyan-lang/duanyan` —— 对外门面、npm 包 `@duanyan-lang/duanyan` 的绑定仓，只推"可发布"状态。

## 一、两个端、两把钥匙

| | 开发端（日常备份） | 发布端（对外门面） |
|---|---|---|
| remote 名 | `origin` | `release` |
| 地址 | `github.com:askai1649/DUANYAN` | `github-duanyan:duanyan-lang/duanyan` |
| GitHub 账号 | askai1649 | yan-duan |
| SSH key | `~/.ssh/id_ed25519` | `~/.ssh/id_ed25519_duanyan` |
| ssh config Host | `github.com` | `github-duanyan`（别名分流） |
| 推送频率 | 高频（每改必推） | 低频（发版才推） |

key 分流靠 `~/.ssh/config` 的 Host 别名实现，互不干扰：

```
# 发布端专用：duanyan-lang（新 key，账号 yan-duan）
Host github-duanyan
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_duanyan
    IdentitiesOnly yes

# 开发端：askai1649（旧 key，默认）
Host github.com
    User git
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
```

自检：`ssh -T git@github-duanyan` 应回显 `Hi yan-duan!`；`ssh -T git@github.com` 应回显 `Hi askai1649!`。

## 二、日常备份（开发端）

```bash
git add <files>                    # 只加本次改动
git commit -F <utf8临时消息文件>    # 中文提交防乱码，用完删除
git push                           # 默认 origin = 开发端
```

## 三、发版（发布端）

```bash
git fetch release                  # 发布端可能被网页直改，先取回
git merge release/main             # 仅当远端有本地没有的提交；见下"冲突"
git push release main              # 上发布端
git push                           # 可选：同步开发端，保持三方一致
```

**冲突处理**：若 `merge release/main` 报冲突，且远端那次改动其实已包含在本地（常见：老师在网页改的行本地早已改过），用 `git checkout --ours <file>` 取本地版即无损，再 `git add` + `git commit` 完成合并。

## 四、铁律

1. **绝不 force push**；非快进一律 `fetch` + `merge` 集成后再推。
2. 发布端只放"可发布"状态；日常 WIP 只进开发端。
3. key 靠 ssh config 别名分流，勿混用。
4. 多仓项目先提交/推送子仓、后根仓；根仓用显式路径 `git add`，勿 `add -A`。
5. 中文提交信息走 `git commit -F`（UTF-8 临时文件），避免 PowerShell GBK 乱码。
