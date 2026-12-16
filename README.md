# my-docs

《开源软件开发》课程实验七：GitHub Actions 自动部署静态文档。

本项目使用 MkDocs 和 Material 主题生成静态文档站点，并通过 GitHub Actions 在推送到 main 分支时自动构建，将构建结果部署到 gh-pages 分支，最终通过 GitHub Pages 发布。

- 仓库地址：https://github.com/longjuanfeng-0328/my-docs
- 网站地址：https://longjuanfeng-0328.github.io/my-docs/

## 目录结构

```text
my-docs/
├── docs/
│   ├── index.md
│   ├── about.md
│   ├── guide.md
│   └── api.md
├── .github/
│   └── workflows/
│       └── deploy.yml
├── mkdocs.yml
└── README.md
```
