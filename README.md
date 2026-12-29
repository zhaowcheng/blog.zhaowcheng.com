个人博客，使用 [chirpy](https://chirpy.cotes.page/) 模板。

## 更新主题

Dependabot 每周检查一次 `jekyll-theme-chirpy`。有新版本时，它会提交更新依赖的拉取请求。合并前请查看 [Chirpy 发布说明](https://github.com/cotes2020/jekyll-theme-chirpy/releases)，确认是否需要同步修改 `_config.yml` 或自定义模板。

在更新分支上运行 `nix develop` 安装锁定的依赖，再执行 `bash tools/test.sh` 构建站点并检查内部链接。确认通过后再合并。
