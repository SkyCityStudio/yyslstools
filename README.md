# yyslsTools 更新分发仓库

本仓库仅用于托管 yyslsTools 客户端的增量更新运行产物（位于 iles/ 目录），不包含源代码或敏感配置。

- main 分支：维护最新全量发行文件（iles/）与发布元数据（elease_meta.json）。
- manifest 分支：由 GitHub Actions 自动生成的单文件 manifest.json（孤儿分支，约 30 KB，无需手动修改）。