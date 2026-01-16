# Agent Skills 文档

此目录包含 Agent Skills 文档站点的源代码，该站点使用 [Mintlify](https://mintlify.com) 构建。

## 开发

安装 [Mintlify CLI](https://www.npmjs.com/package/mint) 以在本地预览文档更改。要安装，请使用以下命令：

```
npm i -g mint
```

在文档的根目录下（即 `docs.json` 所在的位置）运行以下命令：

```
mint dev
```

在 `http://localhost:3000` 查看本地预览。

## 发布更改

推送到默认分支后，更改将自动部署到生产环境。

## 需要帮助？

### 故障排除

- 如果开发环境未运行：运行 `mint update` 以确保您拥有最新版本的 CLI。
- 如果页面加载为 404：请确保您在包含有效 `docs.json` 的文件夹中运行。

### 资源
- [Mintlify 文档](https://mintlify.com/docs)
