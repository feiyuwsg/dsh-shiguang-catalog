# dsh-shiguang-catalog

拾光系列七个插件（fold、handover、memory、qq、result、tools-lite、worklog）的 DSH 插件市场索引，format 1。每个版本的安装源固定到 GitHub 上的发布 commit。

## 用法

在 DSH 里打开 **插件 → 发现 → 索引源**，添加：

```
https://raw.githubusercontent.com/feiyuwsg/dsh-shiguang-catalog/main/index.json
```

本机实测 raw 地址可用；如本机访问 raw 不通，可换 jsDelivr（内容相同）：

```
https://cdn.jsdelivr.net/gh/feiyuwsg/dsh-shiguang-catalog@main/index.json
```

本仓库只有索引文件，不含插件代码；插件分别从各自的 GitHub 仓库安装。

生成器：工作区 `tools/build_shiguang_catalog.mjs`。发新版后重跑它，更新 index.json 里的 commit。
