# VS Code 项目配置说明

## 📁 文件说明

### `dlut-thesis.code-snippets`
- **功能**：专为DLUT论文模板定制的代码片段
- **包含**：24个专用snippets，覆盖论文写作的各个方面
- **命名规范**：以 `bi` 或 `dlut` 开头，便于识别

### `settings.json`
- **功能**：项目特定的VS Code配置
- **优化项目**：
  - 默认使用XeLaTeX编译
  - 启用snippets支持
  - 禁用编译失败时的自动清理
  - 优化LaTeX Workshop体验

## 🎯 Snippets 命名规律

| 前缀 | 含义 | 示例 |
|------|------|------|
| `dlut` | DLUT特定命令 | `dlutinfo` |
| `bi` | 双语(Bilingual) | `bifig`, `bisec` |
| `bi+环境` | 双语+具体环境 | `bieq`, `bitab` |

## 🚀 开始使用

1. 打开任意 `.tex` 文件
2. 输入snippet前缀（如 `bifig`）
3. 按 `Tab` 键展开
4. 使用 `Tab` / `Shift+Tab` 在占位符间跳转

## 🔧 自定义修改

如需自定义snippets，编辑 `dlut-thesis.code-snippets` 文件即可。

