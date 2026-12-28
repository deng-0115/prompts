# prompts

Prompt 收集站（纯静态单页应用）。

## 数据与权限模型

- **唯一数据源**：GitHub Gist 中的 `prompts.json`，Gist ID 内置于 `index.html` 的 `SITE_GIST_ID` 常量
- **访客**：打开页面自动拉取云端最新数据，免登录、只读（可浏览、搜索、复制，无任何修改入口）
- **站长**：在「数据」面板填入具有 `gist` 权限的 GitHub Token 后即可编辑，修改自动推送云端（退出编辑即回到只读）
- **防覆盖**：推送只发生在本机真实修改过数据之后（dirty 标记持久化）；空数据、纯缓存数据绝不会覆盖云端
- 写保护由 GitHub API 鉴权保证，Token 只保存在站长本机浏览器，页面不泄露任何凭证
- Gist 保持 secret（未列出）即可：知道 Gist ID 的人可读，只有持有 Token 的浏览器可写
