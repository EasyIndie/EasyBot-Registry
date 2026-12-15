# EasyBot Plugins — 官方插件市场目录

EasyBot 的官方插件市场索引仓库。本仓库只维护**目录索引**（`catalog.json`）；
每个插件的版本元数据与产物由插件作者自己的仓库通过 **GitHub Releases** 发布
（`easybot-plugin.json` asset），客户端按宿主 target triple 下载并校验
**ed25519 签名**后落位加载。

## catalog.json 格式

```json
{
  "schemaVersion": 1,
  "plugins": [
    {
      "name": "hello-adapter",
      "publisher": "EasyIndie",
      "owner": "EasyIndie",
      "repo": "EasyBot-hello-adapter",
      "displayName": "Hello Adapter",
      "description": "入门示例适配器",
      "tags": ["example"],
      "verified": true
    }
  ]
}
```

| 字段 | 说明 |
|---|---|
| `name` | 插件名（唯一，与 `publisher` 组成 `publisher/name` 限定名） |
| `publisher` | 发布者标识（对应主程序 `trusted_publishers` / 用户 `plugin trust`） |
| `owner` / `repo` | 插件源码仓库（其 Releases 携带 `easybot-plugin.json` 版本元数据） |
| `displayName` / `description` | 市场展示信息 |
| `tags` | 分类标签 |
| `verified` | 官方验证徽标（**只证身份，不证安全**） |

## 插件如何上架

1. **发布插件**：在插件仓库配置 `.github/workflows/plugin-publish.yml`（脚手架
   `easybot plugin new` 已生成），6-target 交叉编译 + gitleaks 扫描 + ed25519
   签名 + 打 tag 推送，Release 即带上 `easybot-plugin.json` 与各平台产物。
2. **登记目录**：向本仓库提 PR，在 `catalog.json` 追加一条目录项
   （`owner`/`repo` 指向插件仓库）。
3. **登记公钥**：把发布者公钥（`easybot-plugin-sign gen-keypair` 输出的
   `PUBLIC_KEY`）通过 PR 提交到 EasyBot 主仓库的 `trusted_publishers`
   （`crates/easybot-core/src/config/mod.rs` 默认配置），maintainer 审核后内置。

客户端即可 `easybot plugin install <publisher>/<name>`。

## 信任模型

- **ed25519 签名只证「作者 + 完整性」，不证代码安全**。插件以宿主权限进程内
  运行、无沙箱——只装可信发布者的插件，生产环境用容器化兜底
  （见 EasyBot `docs/SECURITY.md`）。
- 信任按**发布者**粒度：`--yes` 不自动写入 `.trust`；用户显式
  `easybot plugin trust <publisher> --public-key <k>` 才信任。
- 本目录被篡改不构成信任信号——客户端安装时校验的是下载产物自身的
  sha256 + ed25519 签名（与目录无关）。

## 本仓库维护约定

- `catalog.json` 每次变更保持合法 JSON；`schemaVersion` 恒为 `1`。
- 目录项只读发布者/源码仓库信息，版本相关字段一律放在插件仓库的
  `easybot-plugin.json`（避免本仓库成为发布瓶颈）。
- 欢迎以 PR 提交社区插件；maintainer 审核源码 + 公钥登记后合入。

## revocations.json（官方撤销列表）

`revocations.json` 是由官方发布者私钥（`EasyIndie`，公钥
`rNLowg/ZHXoUKgbHiOfD55PIDT2f0F0EdyUaZnSldtg=`）签名的插件公钥撤销列表，
客户端通过 `plugins.revocationListUrl` 拉取并验签（`easybot plugin revocations-refresh`，
宿主启动后每 6h 自动刷新）：

```json
{
  "schemaVersion": 1,
  "generatedAt": "…",
  "expiresAt": "…",
  "sequenceNumber": 1,
  "records": [
    { "publisher": "…", "keyFingerprint": "…", "revokedAt": "…", "reason": "…" }
  ],
  "signature": "…"
}
```

- `sequenceNumber` 必须单调递增（客户端拒绝序号回滚 / 同序号异内容）；
- `expiresAt` 缺省为签发后 90 天，过期后生产模式拒绝安装（本地已确认撤销永不受影响）；
- 更新流程：编辑 `revocations.source.json`（`records` 与 `sequenceNumber`）→ 触发
  `Sign Revocations List` 工作流（需在本仓库配置 secret `PUBLISHER_PRIVATE_KEY`）→
  工作流签发并提交 `revocations.json`。
