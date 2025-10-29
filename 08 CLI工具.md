# CLI 工具

子项目 `SpineViewerCLI.csproj`, 目前已进入开发维护状态, 是软件附属的一个命令行工具, 提供一些简单的单模型命令, 例如参数查询和视频导出.

```bash
$ SpineViewerCLI
Description:
  Root Command

Usage:
  SpineViewerCLI [command] [options]

Options:
  -q, --quiet     Suppress console logging (quiet mode).
  -?, -h, --help  Show help and usage information
  --version       Show version information

Commands:
  query <skel>    Query information of single model
  preview <skel>  Preview a model
  export <skel>   Export single model
```

该子项目目前支持 Windows 和 Linux 两个平台, 自 v0.16.10 版本开始在 Releases 界面中提供单独的 Linux 平台二进制文件.

使用该 CLI 工具再结合一些脚本可以较为方便的实现一些批量导出工作, 例如可以通过 `query` 命令先输出固定格式的模型参数信息, 而后利用这些模型参数信息使用 `export` 来批量导出.
