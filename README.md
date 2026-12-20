# 智在看护成本空间（共享版）

公开页面：https://ctfyforever.github.io/zhizai-cost-center/

默认参数文件：`config.json`，页面打开时读取作为默认口径；读取失败时回退页面内置默认值。

## 谁能改
只有仓库协作者（Collaborators）能修改默认参数。公开访客只能查看和在本页临时调整参数，未登录时调整不保存，刷新恢复默认。

## 页内登录编辑（推荐）
1. 生成令牌：GitHub Settings → Developer settings → Fine-grained tokens → Generate new token；Repository access 只选本仓库 `ctfyforever/zhizai-cost-center`；Permissions 里 Contents 选 Read and write，其余不给；Expiration 设过期时间（如 30–90 天）。
2. 打开公开页面，滚到页尾「登录编辑」，粘贴令牌点登录，页面会显示你的 GitHub 用户名。
3. 在页面上调好全部参数（台数、单价、零售价、费率等），点「保存为默认参数并同步」，当前参数即写入仓库 `config.json`。
4. 保存成功后 GitHub Pages 约 1 分钟生效，所有人刷新后按新默认打开。若提示保存冲突（别人刚改过），刷新后重试。
5. 用完点「退出登录」清除令牌。

硬件成本公式：硬件成本 = 硬件生产成本 + 平台成本(生产成本×5%) + 管理成本(生产成本×5%) + 整机备货成本(生产成本×5%) + 税((零售价-生产成本)×15%)。毛利 = 售价 - 硬件成本。

## 安全约定
- 令牌只保存在你当前浏览器会话（sessionStorage），关掉标签页即清除；绝不写进代码/仓库，也不要发给任何人。泄露了立刻去 GitHub 撤销该令牌。
- 不要在文件里写入任何密码、令牌或客户敏感信息。
- 每次保存都有提交记录，可在 Commits 里查看与回滚。

## 兜底：GitHub 网页改文件
登录 GitHub 打开 `config.json`，点铅笔图标改数字后 Commit changes，Pages 约 1 分钟生效。`index.html` 是页面程序与公式，非必要不要改。
