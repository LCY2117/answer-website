# 网站

Apache Answer 官方网站基于 [Docusaurus](https://docusaurus.io/) 构建，并使用 [pnpm](https://pnpm.io/) 管理依赖。

```txt
# 目录说明
.
├── blog       # 博客文章
├── community  # 社区文档
├── docs       # 使用文档
├── i18n       # 翻译文件
├── plugins    # 插件配置
├── src        # 组件、自定义样式和页面
├── static     # 静态文件
└── ...
```

## 安装

```shell
# pnpm 版本应大于 8
pnpm i
```

## 本地开发

```shell
pnpm start
```

该命令会启动本地开发服务器并自动打开浏览器窗口。大多数改动都会实时生效，无需重启服务。

> [!WARNING]
> 请在 [Draw.io](https://marketplace.visualstudio.com/items?itemName=hediet.vscode-drawio) 编辑器中编辑 `.drawio.svg` 文件，以避免丢失文件图层信息。

## 构建

```shell
pnpm build
```

该命令会将静态内容生成到 `build` 目录中，并可通过任意静态内容托管服务进行部署。

## 更新贡献者数据

```shell
# GitHub 代码贡献者
pnpm contributors
```
