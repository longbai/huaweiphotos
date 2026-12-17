# huaweiphotos

用 Go 开发的华为云图库命令行工具。项目处于设计阶段，以下命令是拟定接口，尚未实现。

核心功能包括浏览相册、组合筛选、查看元数据、查找重复照片、预览路径模板、增量导出与离线校验。人物、地点、标签和动态照片等功能按数据源能力开放。

## 预期用法

云端直连需要先验证登录、分页和下载能力。以一个账号、一个导出目录为例：

```sh
huaweiphotos auth login
huaweiphotos scan
huaweiphotos albums
huaweiphotos query --album '相机' --year 2025 --format jsonl
huaweiphotos export ~/Pictures/Huawei --album '相机' --year 2025 --sidecar json --dry-run
huaweiphotos export ~/Pictures/Huawei --album '相机' --year 2025 --sidecar json --update
huaweiphotos verify ~/Pictures/Huawei
```

以后重复执行 `scan` 和同一条 `export --update` 即可。前者刷新本地索引，后者根据该目录的导出记录补齐文件。查询和校验可以离线运行。

已有官网下载的 ZIP 或手机拷出的目录时，可独立建库，无需登录：

```sh
huaweiphotos --profile offline scan --source ~/Downloads/gallery.zip
huaweiphotos --profile offline info
huaweiphotos --profile offline export ~/Pictures/HuaweiOffline --update
```

设计借鉴 [osxphotos](https://github.com/RhetTbull/osxphotos) 的查询、路径模板和增量导出。首版不上传、不删除、不双向同步，也不改写媒体文件中的 EXIF。

[项目仓库](https://github.com/longbai/huaweiphotos)
