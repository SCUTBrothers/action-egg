# action-egg

一个用于练习 GitHub Actions 的 React + TypeScript 项目，使用 Vite+。首页是一个可点击的计数器。

## 本地开发

安装 [Vite+](https://viteplus.dev/guide/)，在仓库根目录运行：

```bash
vp install   # 安装依赖
vp dev       # 启动开发服务器
vp check     # 检查格式、lint 和类型
vp run build # 运行 TypeScript 检查并构建到 dist/
```

项目通过 `.node-version` 固定 Node.js 版本，通过 `package.json` 固定 npm 版本。若 shell 优先使用其他版本，可以用 `vp env exec --node 24.22.0 --npm 12.2.3 vp install` 执行安装；其他命令也可以用同样的前缀。

## Workflow 练习

从 `.github/workflows/egg.yml` 入手：先检出代码并设置 Vite+，再运行 `vp check` 和 `vp run build`。构建成功后，可以试试把 `dist/` 上传为构建产物。

参考 [Vite+ CI 指南](https://viteplus.dev/guide/ci)。
